# Quick Start: your first experiment on one machine

**What you will learn:** how to run a complete distributed machine learning experiment on your own computer, read its results, and run the federated version of the same experiment. Every Nerlnet entity (main server, router, two data sources, two clients with four workers) runs on `127.0.0.1`, so you need no network and no second machine. It takes a few minutes once Nerlnet is installed.

The experiment is the repository's [single-machine example](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine). You will run it three ways: in the **NerlWorld** desktop app, in **Jupyter**, and from a plain **Python** script. Pick the one you like; they do the same thing.

## Before you start

You need a working installation. If you have not installed Nerlnet yet, follow [Installation and Setup](Installation-and-Setup). Then, in the Nerlnet checkout:

```bash
nerlnet doctor
```

Every check should pass (warnings are fine). If `nerlnet` is not found, open a new terminal or run `eval "$(~/.local/bin/nerlnet env)"`.

The NerlWorld path needs the desktop apps, which the installer builds when Rust is available. The Jupyter and Python paths need only the Python environment, which the installer always creates.

## The example cluster

```mermaid
flowchart LR
    API["API endpoint<br/>(NerlWorld / Jupyter / script)"] <--> MS[mainServer]
    MS <--> R1((r1))
    S1["s1<br/>round robin"] --> R1
    S2["s2<br/>broadcast"] --> R1
    R1 --> C1["c1<br/>workers w1, w2"]
    R1 --> C2["c2<br/>workers w3, w4"]
```

| Part | What it is |
|---|---|
| Device `local` (`127.0.0.1`) | the only machine; it hosts every entity |
| `mainServer` and its API endpoint | orchestrate the experiment and collect results |
| Router `r1` | every entity is connected through it |
| Sources `s1`, `s2` | stream batches of 50 rows from a CSV file. `s1` deals batches round robin (w1 and w2 train on different batches), `s2` broadcasts (w3 and w4 receive identical batches) |
| Clients `c1`, `c2` | host the workers |
| Workers `w1` to `w4` | each trains a small libtorch network: 5 inputs, hidden layers of 32 and 16, 3 outputs; Adam optimizer, learning rate 0.01 |

The dataset (`data/local_blobs_5f_3c.csv`, 12,000 rows) has three overlapping clusters of points in 5 dimensions, so a good model reaches about 92 to 94 percent accuracy rather than a trivial 100 percent. The experiment has a **training phase** (rows 0 to 8,999) and a **prediction phase** on held-out rows (9,000 to 11,999).

The whole cluster is described by three files in the example folder:

| File | Describes |
|---|---|
| `dc_local_1d_2s_2c_4w.json` | distributed config: devices, entities, ports, the model and its training parameters |
| `conn_local_1d_2s_2c_4w.json` | connection map: which entity talks to which router |
| `exp_local_1d_2s_2c_4w.json` | experiment flow: the dataset, the phases and which rows each source streams to which workers |

## Step 1: start Nerlnet as device 127.0.0.1

The example's only device is `127.0.0.1`, so tell Nerlnet that this machine is that device:

```bash
nerlnet run daemon start --device-ip 127.0.0.1
```

This starts Nerlnet in the background and waits until it listens on port 8484. Useful companions:

```bash
nerlnet run daemon status      # is it running? which ports?
nerlnet run daemon logs -f     # follow the log (Ctrl+C to stop following)
```

If you use NerlWorld (Step 2, option A) you may skip this step: the example's workspace is set up so that NerlWorld can start and stop Nerlnet on this machine for you.

## Step 2: run the experiment

### Option A: NerlWorld (desktop app)

```bash
nerlnet world examples/local_single_machine
```

NerlWorld opens with the experiment files, the dataset and the device already set. Then:

1. Press **Run experiment**.
2. Follow the progress and the loss of every worker on the **Monitor** page.
3. When the run finishes, open **Results** for accuracy, confusion matrices and the other statistics.

<p align="center">
  <img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-monitor.webp" width="80%" alt="NerlWorld Monitor page showing a run in progress">
</p>

The [NerlWorld](NerlWorld) page explains every screen.

### Option B: Jupyter

From the checkout, start JupyterLab on the example folder:

```bash
nerlnet jupyter -d examples/local_single_machine
```

JupyterLab opens in your browser with the Nerlnet API ready to import (without `-d` it serves `JupyterLabDir` in the checkout). Open `local_single_machine.ipynb` and run all cells. The notebook shows the dataset, runs both phases and plots the loss curves and confusion matrices.

### Option C: a Python script

Save this as `run_local.py` in the checkout:

```python
from apiServer import ApiServer

api = ApiServer()
ex = "examples/local_single_machine"
api.initialization("local", f"{ex}/dc_local_1d_2s_2c_4w.json", f"{ex}/conn_local_1d_2s_2c_4w.json",
                   f"{ex}/exp_local_1d_2s_2c_4w.json", f"{ex}/data/local_blobs_5f_3c.csv")
api.send_jsons_to_devices()                                   # deploy the cluster
train_stats, prediction_stats = api.run_all_experiment_phases()  # training, then prediction

train_stats.get_loss_ts(plot=True)                               # loss per worker
_, cm_per_worker = prediction_stats.get_confusion_matrices(plot=True)
prediction_stats.get_model_performence_stats(cm_per_worker, show=True)  # accuracy, F1, ...
```

Run it with the Nerlnet Python environment and the API on the module path:

```bash
PYTHONPATH=src_py/apiServer:src_py:src_py/nerlPlanner ~/.local/lib/nerlnet/venv/bin/python run_local.py
```

`api.help()` lists everything the API can do; the [Python API](Python-API) page explains it.

## Step 3: read the results

These results were measured on an Apple Silicon laptop (CPU workers, one thread each); both phases take a few seconds. Training loss is the mean over the first and last 10 percent of each worker's batches; accuracy is on the 3,000 held-out rows.

| Worker | Source | Batches | Loss: first to last | Accuracy |
|---|---|---|---|---|
| w1 | s1, round robin | 60 | 0.92 to 0.24 | 91.5 % |
| w2 | s1, round robin | 60 | 0.90 to 0.15 | 92.9 % |
| w3 | s2, broadcast | 60 | 0.92 to 0.25 | 92.0 % |
| w4 | s2, broadcast | 60 | 0.92 to 0.25 | 92.0 % |

What to notice:

- **w3 and w4 are identical.** They start from the same weights and receive the same batches (broadcast), so they learn exactly the same model.
- **w1 and w2 differ.** Round robin gives each of them a different half of `s1`'s rows, so they learn different models from different data. This is the essence of distributed learning: each worker sees only part of the data.

Your numbers will differ slightly between runs (batch arrival order, thread timing).

## Step 4: try federated learning

The `fedavg` folder holds the same kind of cluster with a **collaboration**: one server worker (`ws`) and three client workers that train on their own data and periodically average their models (FedAvg). Each client gets a label-skewed slice of the data (a Dirichlet split), the situation federated learning is designed for.

- NerlWorld: `nerlnet world examples/local_single_machine/fedavg`
- Jupyter: set `VARIANT = "fedavg"` in the first code cell of the notebook.

In the measured run, the global model reaches 93.2 percent accuracy and the clients 92.8 to 93.2 percent, although every client trained on a skewed mix of labels. [Federated Learning Explained](Federated-Learning-Explained) tells the story behind these numbers.

**Running another experiment.** In 1.7.1, restart Nerlnet between experiments: `nerlnet run daemon restart --device-ip 127.0.0.1`. **New in 1.7.2:** a running Nerlnet accepts one experiment after another (each deployment is a *session*), so no restart is needed; `api.end_session()` tidies up the devices between runs.

## Step 5: stop Nerlnet

```bash
nerlnet run daemon stop
```

## Make it yours

- **Open it in NerlDesigner:** `nerlnet designer examples/local_single_machine` shows the cluster on a canvas and edits every setting with live validation. See [NerlDesigner](NerlDesigner).
- **Use your own data:** point `csvFilePath` in the experiment flow to a numeric CSV (features first, then one-hot label columns, no header row) and update the number of features and labels, the phase row ranges and the model's input and output sizes. NerlDesigner does this with validation.
- **Add workers** to a client and list them in a source's targets in the experiment flow.
- **Move to several machines:** give each machine a device with its real IPv4 address, move entities between devices, and start Nerlnet on each one. See [Installation and Setup](Installation-and-Setup#starting-nerlnet-on-a-device).
- **Put your experiment files where every tool finds them:** `~/.nerlnet/json` is searched by NerlDesigner, NerlWorld and the Python API.

If something did not work, see [Troubleshooting](Troubleshooting).

## Next steps

- [Examples](Examples): more experiments, from FP16 and ONNX workers to 13-device studies.
- [NerlWorld](NerlWorld) and [NerlDesigner](NerlDesigner): the desktop apps in depth.
- [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained): the ideas behind what you just ran.
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): every key of the three JSON files.
