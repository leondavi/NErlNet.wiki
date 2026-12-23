# Nerlnet App Flow

This page follows one experiment from start to finish: Nerlnet starting on each device, the cluster being deployed from the JSON files, data reaching the sources, the training and prediction phases, and the results and statistics coming back. It also covers **sessions** (**New in 1.7.2**), which let you run one experiment after another on the same running devices. Knowing this flow makes logs, timeouts and NerlWorld's progress indicators much easier to read.

**What you will learn**

- What a device does between `nerlnet run` and the first batch
- What `initialization()`, `send_jsons_to_devices()` and `run_all_experiment_phases()` do under the hood
- The message sequence of a phase
- How results and statistics reach you
- How sessions end an experiment without restarting Nerlnet

---

## Overview

```mermaid
flowchart LR
  A["1. Install and build"] --> B["2. Start Nerlnet on every device"]
  B --> C["3. Prepare the experiment<br/>(ApiServer.initialization)"]
  C --> D["4. Deploy the cluster<br/>(send_jsons_to_devices)"]
  D --> E["5. Run the phases<br/>(training, prediction)"]
  E --> F["6. Results and statistics"]
  F --> G["7. End the session or stop"]
  G -. "next experiment (1.7.2)" .-> C
```

NerlWorld runs exactly these steps when you press **Run experiment**; Jupyter and scripts call them through the [Python API](Python-API).

## 1. Install and build

Every device needs the same Nerlnet version, installed and built: see [Installation and Setup](Installation-and-Setup). `nerlnet doctor` checks the toolchain, the backends and the build.

## 2. Start Nerlnet on every device

```bash
nerlnet run daemon start                       # same as ./NerlnetRun.sh daemon start
nerlnet run daemon start --device-ip 127.0.0.1 # single machine: no config file to edit
```

This starts one Erlang VM with the `nerlnetApp` application. Nothing experiment-specific runs yet: the **initiator** listens on HTTP port **8484** and the device waits in state `waiting_init`. Useful endpoints on 8484:

| Request | Purpose |
|---|---|
| `GET /status` | Lifecycle state (`waiting_init`, `deploying`, `running`, `resetting`), version and, in 1.7.2, host and session fields |
| `POST /sendJsons` | Deploy a cluster from the DC and conn files (sent by the API endpoint) |
| `POST /reset` | Tear the deployment down and go back to `waiting_init` |
| `GET /session`, `POST /session/end` | **New in 1.7.2.** Session object; end the current experiment (see [Sessions](#sessions-new-in-172)) |

Other daemon actions: `nerlnet run daemon status`, `logs [-f]`, `stop`, `restart`, and `enable` to start Nerlnet at login or boot (launchd on macOS, a systemd user unit on Linux). **New in 1.7.2:** `nerlnet discover` lists every running Nerlnet device on the LAN (UDP broadcast on port 8484, with a TCP sweep fallback).

## 3. Prepare the experiment

```python
from apiServer import ApiServer
api = ApiServer()
api.initialization("my_experiment", "dc_x.json", "conn_x.json", "exp_x.json")   # optional 5th arg: CSV path
```

`initialization()` runs on your machine and touches no device yet:

1. **Validates** the DC / conn pair (**New in 1.7.2**: `linksProperties` and all routing keys, with the same messages the main server uses); errors raise `NerlnetConfigError`.
2. **Reads the DC file**: the devices, the main server address, the batch size.
3. **Parses the experiment flow**: checks that its `batchSize` matches the DC, resolves the CSV path, applies the optional partitioning, and cuts the dataset into one CSV piece per source and phase.
4. **Starts the receiver**: a small HTTP server on the `apiServer` port that will receive acknowledgements, results and statistics from the main server.

## 4. Deploy the cluster

```python
api.send_jsons_to_devices()
```

```mermaid
sequenceDiagram
  participant API as API endpoint
  participant MD as Main server device (8484)
  participant OD as Other devices (8484)
  participant MS as Main server
  API->>MD: POST /sendJsons (dc, conn, model files)
  MD->>MD: parse, configure transport, start local entities
  MD->>OD: forward dc, conn, model files (in parallel)
  OD->>OD: parse, configure transport, start local entities
  OD->>MS: /jsonReceived (ready)
  MD->>MS: /jsonReceived (ready)
  MS->>API: all devices ready
```

On each device the deployment:

1. stores the files in the private runtime directory (`jsons/dc.json`, `jsons/conn.json`, uploaded `.pt` / `.onnx` models);
2. parses them into the `nerlnet_data` table and builds the communication graph from the connection map (it must be strongly connected);
3. validates and stores `nerlnetSettings`, then configures the transport: link senders, link emulation from `linksProperties`, and the routing tables;
4. finds itself in the DC file by IP address and starts **only its own entities**: clients (each creating its workers and loading their models into libtorch or ONNX Runtime), routers, sources and, on one device, the main server, each with its own HTTP listener;
5. reports ready to the main server.

The device is now `running`. Deployment errors (bad JSON, invalid settings, a busy port, a model that fails to build) are logged and returned by `GET /status` as `lastError`.

## 5. Run the phases

```python
all_stats = api.run_all_experiment_phases()   # one Stats object per phase
```

Phases run in the order of the experiment flow. Each phase follows the same sequence:

```mermaid
sequenceDiagram
  participant API as API endpoint
  participant MS as Main server
  participant S as Sources
  participant C as Clients and workers
  API->>MS: updateCSV (one data piece per source)
  MS->>S: forward each piece
  S-->>MS: dataReady
  API->>MS: clientsPhaseUpdate (training or prediction)
  MS->>C: set phase
  C-->>MS: clientReady (all workers ready)
  API->>MS: startCasting
  MS->>S: start casting
  S->>C: batches through routers, at the source frequency
  C->>MS: loss values (training) or predictions (prediction)
  S-->>MS: sourceDone
  MS->>API: results (NRES chunks), then phase done
  API->>MS: statistics
  MS-->>API: statistics of every entity
```

1. **Data to sources.** The `ApiServer` sends each source its piece of the CSV through the main server (compressed). CSV sources parse it natively into batches of the wire type chosen in the experiment flow (`nerltensorType`). Live sensor sources ignore the CSV and take data from their driver.
2. **Phase change.** The main server tells every client the phase. Each client puts its workers into `train` or `predict` and acknowledges only when all of them are ready. The results format (NRES or JSON) is negotiated here.
3. **Casting.** The sources stream their batches at their `frequency` (batches per second) to their target workers, following their policy (casting, round robin or random). In training phases a CSV source repeats its data `epochs` times; prediction phases always send one epoch.
4. **Compute.** Each batch reaches a worker through routers and its client. The worker trains (and reports the loss) or predicts (and reports the prediction). If the backend does not answer within `workerBatchTimeoutMs`, the worker moves on in degraded mode. Federated workers also exchange weights during training (see [Federated Learning Explained](Federated-Learning-Explained)).
5. **End of phase.** Each source reports when it has sent everything. The main server sends the remaining results to the API endpoint (the last NRES chunk right before the "phase done" acknowledgement), and the `ApiServer` then asks every entity for its communication statistics.

If a results chunk is lost, the phase is still processed with what arrived and flagged as partial (`stats.results_partial`). With `run_all_experiment_phases(stop_on_error=True)` (the default) a failing phase raises `NerlnetPhaseError`, which carries the statistics of the phases that completed.

You can also run phases one at a time:

```python
while api.experiment_phase_is_valid():
    api.run_current_experiment_phase()
    stats = api.get_experiment_flow("my_experiment").generate_stats()
    api.next_experiment_phase()
```

## 6. Results and statistics

Each completed phase becomes a `Stats` object: loss curves of every worker (training), confusion matrices and accuracy, precision, recall and F1 (prediction), received and missed batches, communication statistics of every entity and link, client performance (CPU, memory, train and predict time), and federated-learning round records. Plots and tables you save (`saveToFile=True`) are written under the runtime directory's `results/` folder. See [Statistics and Results](Statistics-and-Results).

## 7. End the session or stop

### Sessions (New in 1.7.2)

Every deployment (`/sendJsons`) is a **session** with an id and a name. Ending a session tears the experiment down on the device (entities, listeners, transport links, models, staged model files) while the Erlang VM and the initiator on port 8484 keep running, ready for the next deployment. Experiments, sweeps and repeated runs no longer need a daemon restart in between.

```
no_session --/sendJsons--> deploying --ok--> deployed
     ^                         | error           | POST /session/end, POST /reset,
     +-------------------------+<----------------+ or a new /sendJsons (redeploy)
```

```python
api.initialization("mnist-lr-0.01", dc, conn, exp)
api.send_jsons_to_devices()            # new session: api.session_id, name = the experiment name
stats = api.run_all_experiment_phases()
api.end_session()                      # every device of the DC file; only the session this ApiServer started

api.set_auto_end_session(True)         # end the session after every completed run_all_experiment_phases()
api.device_sessions()                  # {ip: {"reachable", "state", "session", ...}}
```

`end_session()` returns one result per device: `ended`, `no_session`, `mismatch` (another session runs there and is left untouched), `unsupported` (a device older than 1.7.2), `unreachable` or `error`. Sending new JSONs while a session is deployed also works: it ends the previous session (reason `redeploy`) and starts a new one. Details and the HTTP contract: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Discovery.md#sessions).

### Stopping Nerlnet

```bash
nerlnet run daemon stop
```

On 1.7.1, run `nerlnet run daemon restart` (or `POST /reset`) between experiments that use different JSON files.

## Where things are on disk

| What | Where |
|---|---|
| Received JSON files, uploaded models, temporary data, results, logs | the private runtime directory: `$NERLNET_RUNTIME_DIR`, else `~/.cache/nerlnet/run` (Linux) or `~/Library/Caches/nerlnet/run` (macOS) |
| Daemon PID file and log | `~/.local/state/nerlnet/` (`nerlnet run daemon logs`) |
| Datasets | `$NERLNET_DATA_DIR`, default `~/.cache/nerlnet/data` |

## Legacy / migration

Older versions of this page described sensors reading CSV files themselves and a `/tmp/nerlnet` shared directory. Since 1.7.0 the `ApiServer` ships the data, transient files live in the private runtime directory, and mixed 1.6 / 1.7 clusters are not supported.

## See also

- [Nerlnet Design](Nerlnet-Design): the components behind each step
- [Python API](Python-API): every method used above
- [Statistics and Results](Statistics-and-Results)
- [Troubleshooting](Troubleshooting): what to do when a step stalls
- [NerlWorld](NerlWorld): the same flow with a desktop app
