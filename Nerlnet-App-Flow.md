# Nerlnet App Flow

You pressed **Run experiment**, and for a few seconds nothing seemed to happen. Then loss curves appeared. What went on in between? This page follows one experiment from start to finish, so you know what is happening behind each button in NerlWorld or each call in a notebook. Logs, timeouts and progress indicators become much easier to read once you know the steps.

You will see Nerlnet start on each device, the cluster being deployed from the JSON files, data reaching the sources, the training and prediction phases, and the results coming back. It also covers **sessions**, which let you run one experiment after another on the same running devices.

**What you will learn**

- What a device does between `nerlnet run` and the first batch
- What `initialization()`, `send_jsons_to_devices()` and `run_all_experiment_phases()` do under the hood
- The message sequence of a phase
- How results and statistics reach you
- How sessions end an experiment without restarting Nerlnet

---

## Overview

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerlnet-app-flow-1-dark.png">
  <img src="images/figures/nerlnet-app-flow-1-light.png" alt="Seven steps: install and build, start Nerlnet on every device, then for every experiment prepare (initialization), deploy (send_jsons_to_devices), run the phases, read the results, end the session; the next experiment loops back to step 3.">
</picture>

*From install to results. Since 1.7.2 the next experiment reuses the running devices.*

NerlWorld runs exactly these steps when you press **Run experiment**; Jupyter and scripts call them through the [Python API](Python-API).

## 1. Install and build

Every device needs the same Nerlnet version, installed and built: see [Installation and Setup](Installation-and-Setup). `nerlnet doctor` checks the toolchain, the backends and the build.

## 2. Start Nerlnet on every device

```bash
nerlnet run daemon start                       # same as ./NerlnetRun.sh daemon start
nerlnet run daemon start --device-ip 127.0.0.1 # single machine: no config file to edit
```

This starts one Erlang virtual machine (VM) with the `nerlnetApp` application. Nothing experiment-specific runs yet. Two small services are up:

- the **initiator**, an HTTP server on port **8484** that waits for a cluster to deploy (state `waiting_init`);
- the **discovery responder** (`nerlDiscovery`, new in 1.7.2), which answers discovery requests on UDP port 8484 so that `nerlnet discover`, NerlDesigner and NerlWorld can find this device. It answers only private network addresses and never reveals paths, user names or data; `NERLNET_DISCOVERY=off` turns it off.

Useful endpoints on 8484:

| Request | Purpose |
|---|---|
| `GET /status` | Lifecycle state (`waiting_init`, `deploying`, `running`, `resetting`), version, host name, addresses, backends and the current session |
| `POST /sendJsons` | Deploy a cluster from the DC and conn files (sent by the API endpoint) |
| `POST /reset` | Tear the deployment down and go back to `waiting_init` |
| `GET /session`, `POST /session/end` | The session object (new in 1.7.2); end the current experiment and stay ready for the next one (see [Sessions](#sessions-several-experiments-per-start)) |

Other daemon actions: `nerlnet run daemon status`, `logs [-f]`, `stop`, `restart`, and `enable` to start Nerlnet at login or boot (launchd on macOS, a systemd user unit on Linux).

To check which devices are ready, run `nerlnet discover` on any machine of the network:

```
HOST       IP             VERSION  RELEASE    STATE         SESSION  DEVICE  BACKENDS
lab-node1  192.168.1.20   1.7.4    Serotonin  waiting_init  -        -       torch,onnx
lab-node2  192.168.1.21   1.7.4    Serotonin  waiting_init  -        -       torch
```

Every device should show the same version and `waiting_init` before you deploy.

## 3. Prepare the experiment

```python
from apiServer import ApiServer
api = ApiServer()
api.initialization("my_experiment", "dc_x.json", "conn_x.json", "exp_x.json")   # optional 5th arg: CSV path
```

`initialization()` runs on your machine and touches no device yet:

1. **Validates** the DC / conn pair: `linksProperties`, all routing keys and the image `tiles` of fusion collaborations, with the same messages the main server uses. Errors raise `NerlnetConfigError`.
2. **Reads the DC file**: the devices, the main server address, the batch size.
3. **Parses the experiment flow**: checks that its `batchSize` matches the DC, resolves the CSV path, applies the optional partitioning, and cuts the dataset into one CSV piece per source and phase.
4. **Starts the receiver**: a small HTTP server on the `apiServer` port that will receive acknowledgements, results and statistics from the main server.

## 4. Deploy the cluster

```python
api.send_jsons_to_devices()
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerlnet-app-flow-2-dark.png">
  <img src="images/figures/nerlnet-app-flow-2-light.png" alt="Sequence: the API endpoint posts /sendJsons to the main server's device, which starts its entities and forwards the files to the other devices; every device reports /jsonReceived to mainServer, which tells the API endpoint that all devices are ready.">
</picture>

*Deploying the cluster with one request.*

Each call starts a new **session** (see [step 7](#7-end-the-session-or-stop)). On each device the deployment:

1. stores the files in the private runtime directory (`jsons/dc.json`, `jsons/conn.json`, uploaded `.pt` / `.onnx` models);
2. parses them into the `nerlnet_data` table and builds the communication graph from the connection map (it must be strongly connected);
3. validates and stores `nerlnetSettings`, then configures the transport: link senders, link emulation from `linksProperties`, and the routing tables of every router's policy (an invalid routing configuration is refused as `invalid_routing`);
4. finds itself in the DC file by IP address and starts **only its own entities**: clients (each creating its workers and loading their models into libtorch or ONNX Runtime), routers, sources and, on one device, the main server, each with its own HTTP listener;
5. reports ready to the main server.

The device is now `running`.

**What you'll see:** in NerlWorld, the Cluster step shows every device with a running session; `nerlnet discover` shows state `running` and the session name. The network map of the Machines & network step shows every entity as reachable.

Deployment errors (bad JSON, invalid settings, a busy port, a model that fails to build) are logged and returned by `GET /status` as `lastError`.

## 5. Run the phases

```python
all_stats = api.run_all_experiment_phases()   # one Stats object per phase
```

Phases run in the order of the experiment flow. Each phase follows the same sequence:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerlnet-app-flow-3-dark.png">
  <img src="images/figures/nerlnet-app-flow-3-light.png" alt="The messages of one phase in five stages: data to sources (updateCSV, dataReady), phase change (clientsPhaseUpdate, clientReady), casting (startCasting, batches, losses or predictions), end of phase (sourceDone, clientIdle, clientReady, NRES chunks) and statistics.">
</picture>

*One phase, message by message.*

1. **Data to sources.** The `ApiServer` sends each source its piece of the CSV through the main server (compressed with zlib level 1 by default since 1.7.4, `NERLNET_CSV_ZLIB_LEVEL` to change it; the next piece is compressed while the current one is sent). CSV sources parse it natively into batches of the wire type chosen in the experiment flow (`nerltensorType`). Live sensor sources ignore the CSV and take data from their driver.
2. **Phase change.** The main server tells every client the phase. Each client puts its workers into `train` or `predict` and acknowledges only when all of them are ready. The results format (NRES or JSON) is negotiated here.
3. **Casting.** The sources stream their batches at their `frequency` (batches per second) to their target workers, following their policy (casting, round robin or random). In training phases a CSV source repeats its data `epochs` times; prediction phases always send one epoch. Members of a tiled fusion collaboration receive only their tile of each image. Each router forwards a batch to the next hop chosen by its policy (shortest path or ECMP; see [Router Policies](Router-Policies)).
4. **Compute.** Each batch reaches a worker through routers and its client. The worker trains (and reports the loss) or predicts (and reports the prediction). If the backend does not answer within `workerBatchTimeoutMs`, the worker moves on in degraded mode. Federated workers also exchange weights during training (see [Federated Learning Explained](Federated-Learning-Explained)); the fuser of a fusion collaboration combines its members' predictions and reports the fused prediction. How each entity moves between its states is drawn on [State Machines](State-Machines).
5. **End of phase.** Each source reports when it has sent everything. The main server sends the remaining results to the API endpoint (the last NRES chunk right before the "phase done" acknowledgement), and the `ApiServer` then asks every entity for its communication statistics.

**What you'll see:** during training, one loss curve per worker grows in NerlWorld's Run and Monitor steps; after a prediction phase, accuracy and confusion matrices appear on the Results step.

If a results chunk is lost, the phase is still processed with what arrived and flagged as partial (`stats.results_partial`). With `run_all_experiment_phases(stop_on_error=True)` (the default) a failing phase raises `NerlnetPhaseError`, which carries the statistics of the phases that completed.

You can also run phases one at a time:

```python
while api.experiment_phase_is_valid():
    api.run_current_experiment_phase()
    stats = api.get_experiment_flow("my_experiment").generate_stats()
    api.next_experiment_phase()
```

## 6. Results and statistics

Each completed phase becomes a `Stats` object: loss curves of every worker (training), confusion matrices, accuracy (the share of correctly classified samples), precision, recall and F1, or MSE, RMSE, MAE and R2 for regression (prediction), fused predictions next to the members, received and missed batches, communication statistics of every entity and link, client performance (CPU, memory, train and predict time), and federated-learning round records. Plots and tables you save (`saveToFile=True`) are written under the runtime directory's `results/` folder. See [Statistics and Results](Statistics-and-Results).

## 7. End the session or stop

### Sessions: several experiments per start

You start Nerlnet once and run as many experiments as you like (since 1.7.2). Every deployment (`/sendJsons`) is a **session** with an id and a name. Ending a session tears the experiment down on the device (entities, listeners, transport links, models, staged model files) while the Erlang VM and the initiator on port 8484 keep running, ready for the next deployment. Experiments, sweeps and repeated runs no longer need a daemon restart in between. In NerlWorld, the session card of the **Cluster** step has **New session**, **End session** and **Reset** buttons, and runs end their session automatically.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-session-dark.png">
  <img src="images/figures/state-session-light.png" alt="Session states no_session, deploying and deployed with the device phase of each; POST /sendJsons deploys, a failed deployment returns to no_session, and /session/end, /reset or a new /sendJsons end the session.">
</picture>

*The session lifecycle of a device. The VM and the initiator on port 8484 keep running.*

```python
api.initialization("mnist-lr-0.01", dc, conn, exp)
api.send_jsons_to_devices()            # new session: api.session_id, name = the experiment name
stats = api.run_all_experiment_phases()
api.end_session()                      # every device of the DC file; only the session this ApiServer started

api.set_auto_end_session(True)         # end the session after every completed run_all_experiment_phases()
api.device_sessions()                  # {ip: {"reachable", "state", "session", ...}}
```

`end_session()` returns one result per device: `ended`, `no_session`, `mismatch` (another session runs there and is left untouched), `unsupported` (a device older than 1.7.2), `unreachable` or `error`. Sending new JSONs while a session is deployed also works: it ends the previous session (reason `redeploy`) and starts a new one. Details and the HTTP contract: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md#sessions).

### Stopping Nerlnet

```bash
nerlnet run daemon stop
```

Devices still on 1.7.1 have no sessions: run `nerlnet run daemon restart` (or `POST /reset`) between experiments that use different JSON files.

## Where things are on disk

| What | Where |
|---|---|
| Received JSON files, uploaded models, temporary data, results, logs | the private runtime directory: `$NERLNET_RUNTIME_DIR`, else `~/.cache/nerlnet/run` (Linux) or `~/Library/Caches/nerlnet/run` (macOS) |
| Daemon PID file and log | `~/.local/state/nerlnet/` (`nerlnet run daemon logs`) |
| Datasets | `$NERLNET_DATA_DIR`, default `~/.cache/nerlnet/data` |

## When a step stalls

Most stalls have a simple cause. These are the ones people meet most often:

- **If `send_jsons_to_devices()` times out**, a device of the DC file is not running Nerlnet or cannot be reached. Run `nerlnet discover` and compare the addresses with the DC file; read `lastError` in `GET /status` of the device.
- **If a phase never ends**, a source is still waiting (for credit, or for a live stream to end) or a worker is stuck in its backend. The worker's batch timeout (`workerBatchTimeoutMs`) eventually moves it on; the device log (`nerlnet run daemon logs`) says which.
- **If a phase stops with `NerlnetMainServerError` "the session ended on device …"**, the session was ended or reset on that device while the phase ran, another session replaced it, or the device stopped answering for 60 s. Since 1.7.4 the `ApiServer` checks `GET /status` of the devices every 2 s during a phase and stops it at once instead of waiting forever. Deploy again and rerun the phase.
- **If a request answers `409 Busy: main server refused the request, …`**, the main server is casting a phase and cannot take a phase update, a data upload or a new `startCasting` now (since 1.7.4 it says so instead of dropping the request). Usually two clients drive the same main server; wait for the phase to end or end the session.
- **If the next experiment answers `mismatch`**, another session runs on that device, probably started from another notebook. End it with `api.end_session(session_id=None)`.

## How Nerlnet stays up when something goes wrong

A long experiment should not fail because one message was malformed. In 1.7.2 every entity was reviewed for that:

- Malformed or unexpected messages (a broken batch, an unknown worker, a CSV the parser cannot handle, a bad federated update) are counted (`bad_messages`) and dropped instead of crashing the entity.
- Unexpected requests get an answer, so a caller is never left blocked.
- Duplicate acknowledgements and statistics replies are counted once, and an unknown phase no longer blocks the next one.
- The transport treats a peer that closes without answering as a failure (so failover reacts), keeps the order of retried messages, and refuses a link configuration older than the last reset.
- Five sessions in a row on one device keep the same process and memory-table counts, so nothing leaks between experiments.

1.7.4 hardened the link between the `ApiServer` and the main server: acks and results chunks are retried for up to 15 s, so an `ApiServer` that restarts for a few seconds loses nothing; control messages between entities (`clientIdle`, `sourceDone`, …) are retried for about 5.5 s instead of about 300 ms; and a phase update during casting can no longer corrupt the running phase. See [Transport Layer Explained](Transport-Layer-Explained#between-the-api-endpoint-and-the-main-server).

## Legacy / migration

Older versions of this page described sensors reading CSV files themselves and a `/tmp/nerlnet` shared directory. Since 1.7.0 the `ApiServer` ships the data, transient files live in the private runtime directory, and mixed 1.6 / 1.7 clusters are not supported.

## Next steps

- [Nerlnet Design](Nerlnet-Design): the components behind each step
- [State Machines](State-Machines): the state machines of workers, sources, clients and the main server
- [Python API](Python-API): every method used above
- [Statistics and Results](Statistics-and-Results)
- [Troubleshooting](Troubleshooting): what to do when a step stalls
- [NerlWorld](NerlWorld): the same flow with a desktop app
