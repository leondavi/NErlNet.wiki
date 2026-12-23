# Python API

The Python `ApiServer` is the programmable way to drive Nerlnet. From a script or a Jupyter notebook it loads the three experiment files, sends them to the devices, ships data to the sources, runs the training and prediction phases and hands you `Stats` objects with loss curves, confusion matrices, accuracy and communication statistics. It is the API endpoint of the main server: NerlWorld uses the same code behind its buttons. This page walks through a complete session, then lists the methods by task.

**What you will learn**

- How to open the API in Jupyter or a script
- The four calls of every experiment
- How to manage experiment files and datasets
- How to validate a configuration, discover devices and run several experiments per start (1.7.2)
- How errors and timeouts are reported

---

## Getting started

The API lives in `src_py/apiServer`. The easiest way to use it is the bundled Jupyter environment, whose kernel already has the right `PYTHONPATH`:

```bash
nerlnet jupyter          # same as ./NerlnetJupyterLaunch.sh
```

In your own script, put `src_py/apiServer` and `src_py` on `sys.path` and use the Nerlnet virtual environment (`~/.local/lib/nerlnet/venv` by default), which has the packages of `src_py/requirements.txt`.

Before running an experiment, start Nerlnet on every device of the DC file (`nerlnet run daemon start`, or `--device-ip 127.0.0.1` on a single machine). See [Quick Start](Quick-Start).

## A complete experiment

```python
from apiServer import ApiServer

api = ApiServer()                     # a singleton: every ApiServer() returns the same object
ex = "examples/local_single_machine"
api.initialization("local_blobs",                         # experiment name
                   f"{ex}/dc_local_1d_2s_2c_4w.json",     # distributed configuration
                   f"{ex}/conn_local_1d_2s_2c_4w.json",   # connection map
                   f"{ex}/exp_local_1d_2s_2c_4w.json",    # experiment flow
                   f"{ex}/data/local_blobs_5f_3c.csv")    # optional: overrides csvFilePath
api.send_jsons_to_devices()                               # deploy the cluster
all_stats = api.run_all_experiment_phases()               # one Stats object per phase
train_stats, prediction_stats = all_stats

train_stats.get_loss_ts(plot=True, smoothing=True)                    # loss per worker
_, cm_per_worker = prediction_stats.get_confusion_matrices(plot=True) # confusion matrices
prediction_stats.get_model_performence_stats(cm_per_worker, show=True)  # accuracy, F1, ...
```

| Call | What it does |
|---|---|
| `initialization(name, dc, conn, exp, csv_path="")` | Validates the DC / conn pair, parses the experiment flow, cuts the dataset into one piece per source and phase, and starts the receiver on the `apiServer` port. Nothing is sent to the devices yet. |
| `send_jsons_to_devices(session_name=None)` | Sends the DC and conn files (and any `.pt` / `.onnx` model files) to the main server's device, which deploys every device. **New in 1.7.2:** starts a new session (`api.session_id`; the name defaults to the experiment name). |
| `run_all_experiment_phases(stop_on_error=True)` | Runs every phase in order and returns a list of `Stats` objects. With `stop_on_error=True` a failing phase raises `NerlnetPhaseError`, whose `partial_stats` holds the phases that completed; with `False` the error is logged and the next phase runs. |
| `help()` | Prints the full command list. |

What happens on the cluster during these calls is described in [Nerlnet App Flow](Nerlnet-App-Flow).

### Running phases one at a time

```python
while api.experiment_phase_is_valid():
    api.run_current_experiment_phase()
    stats = api.get_experiment_flow("local_blobs").generate_stats()
    print(stats.get_name(), stats.get_phase())
    api.next_experiment_phase()        # returns the next phase type, or None after the last phase
```

## Experiment files and datasets

The `ApiServer`, NerlDesigner and NerlWorld share a list of **JSON directories** saved in `~/.nerlnet/settings.json` (defaults: the repository's `inputJsonsFiles` and `~/.nerlnet/json`). Every `dc_*`, `conn_*` and `exp_*` file below them is listed.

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

```python
api.showJsons()
api.setJsons(0, 0, 0)
dc, conn, exp = api.getUserJsons()
api.initialization("from_dirs", dc, conn, exp)
```

## Validating a configuration

**New in 1.7.2.** `validate_jsons()` checks a DC / conn pair with the same validators and messages the main server uses: `linksProperties` (including `outages`) and every routing key (router policies, `qos`, `failover`, conn `routing`, `nerlnetSettings.routing`). It accepts paths, JSON strings or decoded dicts, and returns a report:

```python
report = ApiServer.validate_jsons("dc_mine.json", "conn_mine.json")
report["errors"], report["warnings"], report["infos"]
```

`initialization()` runs it first and raises `NerlnetConfigError` on errors. The command-line version also prints every router's table: `python3 src_py/apiServer/router_policies.py dc.json conn.json`. See [Router Policies](Router-Policies).

## Devices and sessions

**New in 1.7.2.** Find the devices of your LAN and run one experiment after another without restarting Nerlnet:

```python
hosts = api.discover()                                   # UDP broadcast on port 8484, TCP sweep fallback
hosts = api.discover(sweep="192.168.1.0/24", timeout=3)
for h in hosts:
    print(h["hostname"], h["ip"], h["version"], h["state"], h["session"])

api.device_sessions()            # {ip: {"reachable", "state", "session", "status"}} of the DC devices
api.end_session()                # end the session this ApiServer started, on every DC device
api.end_session(session_id=None) # end whatever session runs (for example one left by a crashed notebook)
api.end_session(devices=["10.0.0.9"])
api.set_auto_end_session(True)   # end the session after every completed run_all_experiment_phases()
```

`end_session()` returns `{ip: {"result": ...}}` with `ended`, `no_session`, `mismatch` (another session runs there and is left running), `unsupported` (a device older than 1.7.2), `unreachable` or `error`. After the sessions ended, call `send_jsons_to_devices()` before the next run. A second `initialization()` in the same process starts the new experiment at its first phase.

```python
for lr in ["0.01", "0.001"]:
    # dc_for(lr): your own helper that writes a DC variant with this learning rate
    api.initialization(f"mlp-lr-{lr}", dc_for(lr), conn, exp)
    api.send_jsons_to_devices()
    stats = api.run_all_experiment_phases()
    api.end_session()
```

The same helpers exist without an `ApiServer`, using only the standard library: `nerl_discovery.discover()`, `nerl_discovery.device_status(ip)`, `nerl_discovery.end_session(ip, port=8484, session_id=None)`. From a shell: `nerlnet discover [--timeout S] [--sweep [CIDR]] [--host IP] [--json]`. Protocol details: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Discovery.md).

## Results and statistics

Each `Stats` object covers one phase. The most used methods:

| Method | Returns |
|---|---|
| `get_name()`, `get_phase()` | Phase name and type |
| `get_loss_ts(plot=False, smoothing=False)` | Training loss per worker (one column per worker, one row per batch) |
| `get_min_loss()` | Minimum loss per worker |
| `get_confusion_matrices(normalize=False, plot=False)` | Confusion matrices per source and per worker |
| `get_model_performence_stats(cm_per_worker, show=False)` | Per worker and class: TP, TN, FP, FN, accuracy, balanced accuracy, precision, recall, F1, ... |
| `get_recieved_batches()`, `get_missed_batches()`, `plot_batches_status()` | Batch delivery |
| `get_communication_stats_workers()` / `_clients()` / `_sources()` / `_routers()` / `_main_server()` | Messages, bytes, drops per entity |
| `get_link_stats()` | Per-link transport statistics (DataFrame) |
| `get_router_stats()`, `get_route_stats()` | Routing statistics (**New in 1.7.2**) |
| `get_performance_stats_clients()` | CPU, memory, train and predict time of each client's VM |
| `get_actual_frequencies_of_sources()` | Measured sending rate of each source |
| `get_total_bytes()` | Bytes sent and received by every entity |
| `get_fl_rounds_df()`, `get_fl_communication_cost()`, `get_fl_participation()` | Federated-learning rounds |
| `get_partition_histograms_df(plot=False)` | Label distribution per source |

Every statistic is explained in [Statistics and Results](Statistics-and-Results).

## Timeouts, errors and stopping

```python
api.set_timeouts({"update_csv": 1800, "start_casting": None})   # seconds; None waits forever
api.terminate()      # abort pending waits, stop the receiver, close the transmitter
api.reset()          # forget every experiment and start fresh
```

Timeout event names: `send_jsons`, `update_csv`, `update_phase`, `start_casting`, `communication_stats`, `terminate`, `results`, `restart`.

Errors are subclasses of `NerlnetError` (`src_py/apiServer/nerl_errors.py`):

| Exception | Raised when |
|---|---|
| `NerlnetConfigError` | `initialization()` found configuration errors (the report is attached). |
| `NerlnetPhaseError` | A phase failed in `run_all_experiment_phases()`; `partial_stats` holds the completed phases. |
| `NerlnetTimeoutError` | An event did not complete within its timeout. |
| `NerlnetMainServerError` | The main server reported an error. |
| `NerlnetAbortedError` | A wait was aborted (`terminate()`). |
| `NerlnetTransportError`, `NerlnetHttpError` | The main server or a device could not be reached, or answered with an HTTP error. |

If a results chunk is lost, the phase is processed with what arrived and flagged (`stats.results_partial`), and the missing batches are counted as missed.

## Protocol notes

Phase results arrive as compact NRES v1 chunks when the main server supports them (negotiated every phase; older main servers send one JSON message), and data goes to sources as compressed CSV. For debugging, the legacy formats can be forced on the transmitter:

```python
api.getTransmitter().results_format = "json"   # legacy JSON results
api.getTransmitter().csv_wire = "v1"           # legacy updateCSV body
```

The main server can force a format with `nerlnetSettings.results.format` in the DC file.

## See also

- [Quick Start](Quick-Start): your first experiment
- [Statistics and Results](Statistics-and-Results)
- [Nerlnet App Flow](Nerlnet-App-Flow)
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files)
- [NerlWorld](NerlWorld): the same workflow in a desktop app
