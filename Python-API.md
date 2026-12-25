# Python API

You want to run the same experiment twenty times with different learning rates, overnight, and get one tidy table at the end. Or you want your results in a pandas DataFrame, ready for your own plots. That is what the Python API is for.

The `ApiServer` class lets you drive Nerlnet from a script or a Jupyter notebook. NerlWorld runs the same code behind its buttons, so anything you can do in the app you can also do here. If you prefer clicking to coding, NerlWorld is the easier start; come back here when you want to automate.

**What you will learn**

- How to open the API in Jupyter or a script
- The three calls that run every experiment, with a complete example
- How to check a configuration before you deploy it
- How to find devices on your network and run several experiments without restarting Nerlnet
- How to read results, and what errors and timeouts mean

---

## Why an API, and where it runs

Nerlnet's main server orchestrates the cluster, but it needs someone to tell it what to run. That someone is the **API endpoint** (`apiServer` in the configuration files): a Python process that runs next to the main server, on the same device.

The API endpoint loads your experiment files, sends them to the devices, feeds data to the sources, and collects the results. The `ApiServer` class is that endpoint, and you control it from Python. So run your script or notebook on the machine that hosts the main server.

## Getting started

The API lives in `src_py/apiServer`. The easiest way to use it is the bundled Jupyter environment, whose kernel already finds the Nerlnet modules:

```bash
nerlnet jupyter          # same as ./NerlnetJupyterLaunch.sh
```

In your own script, put `src_py/apiServer` and `src_py` on `sys.path` and use the Nerlnet virtual environment (`~/.local/lib/nerlnet/venv` by default), which has the packages of `src_py/requirements.txt`.

Before you run an experiment, start Nerlnet on every device of the distributed configuration: `nerlnet run daemon start` (add `--device-ip 127.0.0.1` on a single machine). See [Quick Start](Quick-Start).

## A complete experiment

This example runs the single-machine example: one router (`router_1`), two sources (`source_1`, `source_2`) and four workers (`worker_1` to `worker_4`) on two clients, all on your computer.

```python
from apiServer import ApiServer

api = ApiServer()                     # a singleton: every ApiServer() returns the same object
ex = "examples/local_single_machine"
api.initialization("local_blobs",                         # experiment name
                   f"{ex}/dc_local_1d_2s_2c_4w.json",     # distributed configuration
                   f"{ex}/conn_local_1d_2s_2c_4w.json",   # connection map
                   f"{ex}/exp_local_1d_2s_2c_4w.json",    # experiment flow
                   f"{ex}/data/local_blobs_5f_3c.csv")    # optional: overrides csvFilePath
api.send_jsons_to_devices()                               # deploy the cluster (starts a session)
train_stats, prediction_stats = api.run_all_experiment_phases()   # one Stats object per phase

train_stats.get_loss_ts(plot=True, smoothing=True)                      # loss per worker
_, cm_per_worker = prediction_stats.get_confusion_matrices(plot=True)   # confusion matrices
prediction_stats.get_accuracy_per_worker(cm_per_worker)                 # {"worker_1": ..., "worker_2": ...}
prediction_stats.get_model_performence_stats(cm_per_worker, show=True)  # precision, recall, F1 per class
```

**What you'll see:** log lines for each step, a loss plot that goes down for every worker, one confusion matrix per worker and class, and an accuracy of about 0.92 per worker. The whole run takes well under a minute on a laptop.

**If something looks off:** an error right after `initialization()` is a configuration problem (see [Checking a configuration](#checking-a-configuration)). A `NerlnetTimeoutError` during `send_jsons_to_devices()` usually means Nerlnet is not running on a device, or it was started with another `--device-ip`.

Here is what each call does:

| Call | What it does |
|---|---|
| `initialization(name, dc, conn, exp, csv_path="")` | Checks the configuration (see [Checking a configuration](#checking-a-configuration)), reads the experiment flow, cuts the dataset into one piece per source and phase, and starts listening for results on the `apiServer` port. Nothing is sent to the devices yet. |
| `send_jsons_to_devices(session_name=None)` | Sends the configuration files (and any `.pt` / `.onnx` model files) to the main server's device, which deploys every device. Each call starts a new **session** (`api.session_id`); the session name defaults to the experiment name. |
| `run_all_experiment_phases(stop_on_error=True)` | Runs every phase in order and returns a list of `Stats` objects. With `stop_on_error=True`, a failing phase raises `NerlnetPhaseError`, whose `partial_stats` holds the phases that completed; with `False`, the error is logged and the next phase runs. |
| `help()` | Prints the full command list. |

What happens on the cluster during these calls is described in [Nerlnet App Flow](Nerlnet-App-Flow).

### Running phases one at a time

If you want to inspect results between phases, step through them yourself:

```python
while api.experiment_phase_is_valid():
    api.run_current_experiment_phase()
    stats = api.get_experiment_flow("local_blobs").generate_stats()
    print(stats.get_name(), stats.get_phase())
    api.next_experiment_phase()        # returns the next phase type, or None after the last phase
```

## Checking a configuration

A mistake in the configuration files is much cheaper to find before deployment than halfway through a run. `validate_jsons()` checks a distributed configuration (DC) and connection map (conn) pair with the same rules and messages as the main server:

- link emulation (`linksProperties`, including `outages`),
- every routing key (router `policy`, `qos`, `failover`, the conn `routing` section, `nerlnetSettings.routing`),
- the image `tiles` of fusion collaborations.

It accepts paths, JSON strings or decoded dicts, and returns a report:

```python
report = ApiServer.validate_jsons("dc_mine.json", "conn_mine.json")
report["errors"], report["warnings"], report["infos"]
```

Errors make the configuration invalid; warnings and infos are advice. `initialization()` runs this check first and raises `NerlnetConfigError` if there are errors. To also print every router's routing table, use the command-line version: `python3 src_py/apiServer/router_policies.py dc.json conn.json`. See [Router Policies](Router-Policies) and [Image Tiles and Fusion](Image-Tiles-and-Fusion).

## Devices and sessions

**New in 1.7.2.** Say you have three Raspberry Pis on your desk, each running Nerlnet. Two things make working with them easier: you can ask the network which devices are there, and a running Nerlnet accepts one experiment after another.

### Finding devices

Every machine that runs `NerlnetRun.sh` answers discovery requests on port 8484. Ask who is out there:

```python
hosts = api.discover()                                   # UDP broadcast, TCP sweep if nobody answers
hosts = api.discover(sweep="192.168.1.0/24", timeout=3)  # also sweep this range
for h in hosts:
    print(h["hostname"], h["ip"], h["version"], h["state"], h["session"])
```

Each host tells you its name, address, Nerlnet version, state (for example `waiting_init` or `running`), the session it runs and its backends (`torch`, `onnx`). From a shell, `nerlnet discover` prints the same as a table.

### Sessions: several experiments per start

Every `send_jsons_to_devices()` starts a **session** on the devices. Ending the session tears the experiment down but keeps Nerlnet running, ready for the next one. You no longer need to restart Nerlnet between experiments.

```python
for lr in ["0.01", "0.001"]:
    # dc_for(lr): your own helper that writes a DC variant with this learning rate
    api.initialization(f"mlp-lr-{lr}", dc_for(lr), conn, exp)
    api.send_jsons_to_devices()
    stats = api.run_all_experiment_phases()
    api.end_session()            # every device of the DC file is ready for the next experiment
```

The session helpers:

| Call | What it does |
|---|---|
| `end_session()` | Ends the session this `ApiServer` started, on every device of the DC file. |
| `end_session(session_id=None)` | Ends whatever session runs, for example one left behind by a crashed notebook. |
| `end_session(devices=["192.168.1.20"])` | Only these devices. |
| `set_auto_end_session(True)` | Ends the session automatically after every completed `run_all_experiment_phases()` (off by default). |
| `device_sessions()` | `{ip: {"reachable", "state", "session", "status"}}` for the devices of the DC file. |

`end_session()` returns `{ip: {"result": ...}}` for each device. The result is one of:

- `ended`: the session was ended;
- `no_session`: nothing was running;
- `mismatch`: another session runs there, and it was left running;
- `unsupported`: the device runs a release older than 1.7.2;
- `unreachable` or `error`: the device could not be asked.

After the sessions ended, call `send_jsons_to_devices()` before the next run. A second `initialization()` in the same process starts the new experiment at its first phase.

The same helpers exist without an `ApiServer`, using only the Python standard library: `nerl_discovery.discover()`, `nerl_discovery.device_status(ip)` and `nerl_discovery.end_session(ip, port=8484, session_id=None)`. Protocol details: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

## Experiment files and datasets

The `ApiServer`, NerlDesigner and NerlWorld share a list of **JSON directories**, saved in `~/.nerlnet/settings.json` (defaults: the repository's `inputJsonsFiles` and `~/.nerlnet/json`). Every `dc_*`, `conn_*` and `exp_*` file below them is listed. This is handy when you keep many configurations and want to pick them by number:

```python
api.showJsons()
api.setJsons(0, 0, 0)
dc, conn, exp = api.getUserJsons()
api.initialization("from_dirs", dc, conn, exp)
```

<details>
<summary><b>All file and dataset methods</b></summary>

| Method | Purpose |
|---|---|
| `showJsons()` | List the files of every JSON directory, numbered per kind. |
| `setJsons(dc_num, conn_num, exp_num)` / `getUserJsons()` | Pick files by number; `getUserJsons()` returns the three paths for `initialization()`. |
| `get_json_dirs()` | The JSON directories, highest priority first. |
| `add_json_dir(path, position=None, create=False)` | Add a directory (saved for every Nerlnet tool). |
| `remove_json_dir(path)` | Remove a directory from the list (files are not touched). |
| `refresh_jsons()` | Rescan after saving new files (for example from NerlDesigner). |
| `set_json_dir(path)` | This session only: use just this directory. |
| `printArchParams(num)` | Print a summary of a DC file. |
| `list_datasets()` | List the datasets of the [Nerlnet organization on Hugging Face](https://huggingface.co/Nerlnet). |
| `download_dataset(idx, download_dir_path=None)` | Download a dataset (default: below the data directory, `$NERLNET_DATA_DIR` or `~/.cache/nerlnet/data`). |
| `add_repo_to_datasets_list(repo, name, description)` | Add a Hugging Face repository to the dataset list. |

</details>

## Results and statistics

Each `Stats` object covers one phase. What you usually need is four calls:

```python
train_stats.get_loss_ts(plot=True)                          # did each worker learn?
_, cm = prediction_stats.get_confusion_matrices()
prediction_stats.get_accuracy_per_worker(cm)                # how often was each worker right?
prediction_stats.get_missed_batches()                       # did every batch arrive?
```

[Statistics and Results](Statistics-and-Results) explains every number.

<details>
<summary><b>Reference: the Stats methods you will use most</b></summary>

| Method | Returns |
|---|---|
| `get_name()`, `get_phase()` | Phase name and type |
| `get_loss_ts(plot=False, smoothing=False)` | Training loss per worker (one column per worker, one row per batch) |
| `get_min_loss()` | Lowest loss of each worker |
| `get_confusion_matrices(normalize=False, plot=False, threshold=0.5)` | One-vs-rest confusion matrices per source and per worker (`threshold=0.0` for binary models that output logits) |
| `get_accuracy_per_worker(confusion_matrix_worker_dict=None)` | `{worker: share of correctly classified samples}` |
| `get_model_performence_stats(cm_per_worker, show=False)` | Per worker and class: TP, TN, FP, FN, accuracy, balanced accuracy, precision, recall, F1, ... |
| `get_predict_regression_stats(plot=False)` | Regression experiments: per worker MSE, RMSE, MAE, R2 |
| `get_recieved_batches()`, `get_missed_batches()`, `plot_batches_status()` | Batch delivery |
| `get_communication_stats_workers()` / `_clients()` / `_sources()` / `_routers()` / `_main_server()` | Messages, bytes, drops per entity |
| `get_link_stats()` | Per-link transport statistics (DataFrame) |
| `get_router_stats()`, `get_route_stats()` | How routers forwarded traffic |
| `get_performance_stats_clients()` | CPU, memory, train and predict time of each client's Nerlnet VM |
| `get_actual_frequencies_of_sources()` | Measured sending rate of each source |
| `get_total_bytes()` | Bytes sent and received by every entity |
| `get_fl_rounds_df(collaboration=None)`, `get_fl_communication_cost()`, `get_fl_participation()` | Federated-learning rounds: one row per round with participants, bytes, `mean_loss`, `global_loss`, `global_accuracy` (1.7.4) and, for buffered collaborations, `mode`, `buffer_size`, `buffered_updates`, `staleness_mean`, `staleness_max`, `dropped_stale` |
| `get_gossip_mixes_df(collaboration=None, kind=None)`, `get_gossip_consensus(collaboration=None, plot=False)` | Gossip (1.7.4): one row per mix (neighbours mixed and silent, consensus distance; `kind` is `mix`, `consensus` or `final`) and the consensus distance over time |
| `get_partition_histograms_df(plot=False)` | Label distribution per source |

</details>

`ExperimentFlow.get_fl_rounds_df()` and `ExperimentFlow.get_gossip_mixes_df()` cover every phase of an experiment at once. The meaning of each federated column is on [Federated Learning Explained](Federated-Learning-Explained#watching-the-federation-learn).

The fuser of a fusion collaboration appears in these results like any other worker. For legacy offline tiles (`distributedSystemType` 7), use `api.get_experiment_flow(name).generate_stats_tiles()`.

## Saving and loading models

Say you trained for an hour and want to keep the result, or start the next experiment from it instead of from scratch. Every worker can save its model on its own device and load it back:

```python
report = api.save_models()                                  # every worker -> <runtime>/checkpoints/<experiment>/<worker>.pt
api.save_models(["worker_1"], directory="exp1")             # one worker  -> <runtime>/checkpoints/exp1/worker_1.pt
api.load_models(directory="exp1")                           # load the saved weights back (libtorch workers)
```

**What you'll see:** a report per call, `{"request", "op", "dir", "results": {worker: {"ok": True, "path": ...} | {"ok": False, "error": ...}}, "missing": [...]}`. `missing` lists workers that did not answer in time; with no report at all you get `NerlnetTimeoutError`.

A few things to know:

- A worker saves or loads between two batches, so during a phase the request waits for the batch in progress.
- libtorch workers write `<worker>.pt` and can load it back. ONNX Runtime workers write `<worker>.onnx` with the trained weights; to use it, start the worker from that file with `model_path`.
- The optimizer state is not saved, so the optimizer starts fresh after a load.
- To start the workers of a **new** experiment from saved weights, set the train param `init_checkpoint`, for example `"init_checkpoint": "exp1/worker_1.pt"`. A worker whose checkpoint cannot be read does not start.
- Each device decides where files may go: a relative `directory` lands under its `<runtime>/checkpoints`; an absolute one only below the runtime or state directory, or a directory the device's owner listed in `NERLNET_CHECKPOINT_DIRS`. Anything else is refused.
- Saves are atomic, and a checkpoint that does not fit the model leaves the model untouched (since 1.7.3).

Details: [docs/DataPath.md](https://github.com/leondavi/NErlNet/blob/master/docs/DataPath.md#model-checkpoints).

## Timeouts, errors and stopping

Every wait of the API has a timeout. Raise one when a step legitimately takes long (for example sending a large dataset):

```python
api.set_timeouts({"update_csv": 1800, "start_casting": None})   # seconds; None waits forever
api.terminate()      # abort pending waits, stop the receiver, close the transmitter
api.reset()          # forget every experiment and start fresh
```

Timeout event names: `send_jsons`, `update_csv`, `update_phase`, `start_casting`, `communication_stats`, `terminate`, `results`, `restart`.

Errors are subclasses of `NerlnetError` (`src_py/apiServer/nerl_errors.py`). When you see one, it usually means:

| Exception | What happened, and what to try |
|---|---|
| `NerlnetConfigError` | `initialization()` found configuration errors. Read the attached report; each message names the key to fix. |
| `NerlnetPhaseError` | A phase failed in `run_all_experiment_phases()`. `partial_stats` holds the phases that completed; check the device logs (`nerlnet run daemon logs`). |
| `NerlnetTimeoutError` | A step did not complete in time. Check that every device runs Nerlnet, or raise the timeout with `set_timeouts()`. |
| `NerlnetMainServerError` | The main server reported an error, for example a device that failed to deploy or could not be reached during `send_jsons_to_devices()`. The message names the device and the reason, at once instead of after a timeout. Since 1.7.4 a running phase also fails with it when its session goes away: "the session ended on device …", another session replaced it, or a device stopped answering for 60 s (see [Troubleshooting](Troubleshooting#running-experiments)). |
| `NerlnetAbortedError` | A wait was aborted by `terminate()`. |
| `NerlnetTransportError`, `NerlnetHttpError` | The main server or a device could not be reached, or answered with an HTTP error. Check addresses, ports and firewalls (port 8484 and the entity ports). `HTTP 409: Busy: main server refused the request, …` (1.7.4) means the main server is casting a phase and cannot take this request now; wait for the phase to finish or end the session, then retry. |

If a results chunk is lost, the phase is processed with what arrived and flagged (`stats.results_partial`), and the missing batches are counted as missed. Since 1.7.4 that is rare: the main server retries every ack and results chunk for up to 15 s, so an `ApiServer` that is briefly unreachable loses nothing.

### Faster uploads and a sturdier link (1.7.4)

The link between the `ApiServer` and the main server was reviewed in 1.7.4. You change nothing to benefit:

- **Uploads are 3 to 6 times faster.** Each source's data is compressed with zlib level 1 by default, and the next source is compressed while the current one is sent. On a link slower than about 1 MB/s, a stronger level sends fewer bytes: set `NERLNET_CSV_ZLIB_LEVEL` (0 to 9; 6 was the old default) before starting Python, or set it on the transmitter: `api.getTransmitter().csv_zlib_level = 6`.
- **The receiver keeps connections open** instead of one TCP connection per message, and results chunks decode about 3x faster. Phase results take about 60 % less memory, and the end-of-phase statistics are several times faster with many workers, with the same values.
- **Optional allow-list for the receiver.** `NERLNET_RECEIVER_ALLOWED_HOSTS=devices` (or a list such as `10.0.4.0/24,192.168.1.20`) keeps other hosts from posting results, errors or `/terminate` to your `ApiServer`. Loopback is always allowed. Do not use `devices` behind NAT or a container bridge; see [Troubleshooting](Troubleshooting#several-machines).

The details are on [Transport Layer Explained](Transport-Layer-Explained#between-the-api-endpoint-and-the-main-server).

<details>
<summary><b>Protocol notes (for debugging)</b></summary>

Phase results arrive as compact NRES v1 chunks when the main server supports them (negotiated every phase; older main servers send one JSON message), and data goes to sources as compressed CSV. For debugging, you can force the legacy formats on the transmitter:

```python
api.getTransmitter().results_format = "json"   # legacy JSON results
api.getTransmitter().csv_wire = "v1"           # legacy updateCSV body
```

The main server can force a format with `nerlnetSettings.results.format` in the DC file.

</details>

## Next steps

- [Quick Start](Quick-Start): your first experiment
- [Statistics and Results](Statistics-and-Results): what every number means
- [Nerlnet App Flow](Nerlnet-App-Flow): what happens on the cluster during each call
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): the three JSON files
- [NerlWorld](NerlWorld): the same workflow in a desktop app
