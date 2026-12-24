# Quick Start: your first experiment on one machine

You have just installed Nerlnet and you want to see it do something real. This page gets you there in about ten minutes: a small cluster of four learning workers, running entirely on your own computer, trained and tested on a real dataset.

You need no network and no second machine. Every part of the cluster runs at `127.0.0.1`, the address your computer uses to talk to itself. Later, the same files can spread over several machines with only the addresses changed.

Here is the plan:

1. Start Nerlnet in the background.
2. Run the experiment, from the **NerlWorld** desktop app, from **Jupyter**, or from a plain **Python** script. All three do the same thing, so pick the one you like.
3. Read the results and see what they tell you.
4. Run the federated version of the same experiment, without restarting anything.

## Before you start

You need a working installation. If you have not installed Nerlnet yet, one command does it on macOS, Debian and Ubuntu:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
```

The installer clones Nerlnet into `~/NErlNet`, detects your hardware, recommends a backend, builds everything and runs a health check. [Installation and Setup](Installation-and-Setup) has the details and the other ways to install.

Then check that everything works:

```bash
cd ~/NErlNet
nerlnet doctor
```

**What you'll see:** a list of checks marked PASS. A few WARN lines are fine. If you see `nerlnet: command not found`, open a new terminal or run `eval "$(~/.local/bin/nerlnet env)"`.

The NerlWorld path also needs the desktop apps, which the installer builds when Rust is available. The Jupyter and Python paths need only the Python environment, which the installer creates unless you turned it off.

## The example cluster

The experiment is the repository's [single-machine example](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine). It is small, but it has every part a real cluster has: a main server that runs the show, one router that passes messages, two data sources that feed data, and two clients that host four learning workers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/quick-start-1-dark.png">
  <img src="images/figures/quick-start-1-light.png" alt="The example cluster on device local, 127.0.0.1: the API endpoint drives mainServer; source_1 deals round robin to worker_1 and worker_2 on client_1, source_2 broadcasts to worker_3 and worker_4 on client_2, all through router_1.">
</picture>

*The example cluster: one machine, every entity.*

If a role is new to you, the table explains it in one line each. The [Glossary](Glossary) has short definitions of every term.

| Part | What it does |
|---|---|
| Device `local` (`127.0.0.1`) | the only machine; it hosts every entity |
| `mainServer` and its API endpoint | run the experiment and collect the results |
| Router `router_1` | passes every message between the other entities |
| Sources `source_1`, `source_2` | stream batches of 50 rows from a CSV file. `source_1` deals batches round robin, so `worker_1` and `worker_2` train on different batches. `source_2` broadcasts, so `worker_3` and `worker_4` receive identical batches |
| Clients `client_1`, `client_2` | host the workers |
| Workers `worker_1` to `worker_4` | each trains a small libtorch network: 5 inputs, hidden layers of 32 and 16, 3 outputs; Adam optimizer, learning rate 0.01 |

The dataset (`data/local_blobs_5f_3c.csv`, 12,000 rows) has three overlapping clusters of points in 5 dimensions. Because the clusters overlap, a good model reaches about 92 to 94 percent accuracy rather than a trivial 100 percent. The experiment has a **training phase** on rows 0 to 8,999 and a **prediction phase** on the held-out rows 9,000 to 11,999.

### The journey of one batch

It helps to follow one piece of data through the cluster before you run it.

When training starts, `source_1` takes the next 50 rows of the CSV and packs them into one **batch**, a small block of rows sent and processed together. It addresses the batch to `worker_1` and hands it to `router_1`. The router looks up where `worker_1` lives, sees that it is on `client_1`, and forwards the batch there. `client_1` gives it to `worker_1`, which runs one training step and sends its loss (how wrong it still is) back through `router_1` to the main server. The next batch from `source_1` goes to `worker_2`, the one after that to `worker_1` again, and so on: that is what round robin means.

Every one of those hops is a real HTTP message between processes on your computer, and Nerlnet counts each one. That is why, at the end, you get not only accuracy but also messages and bytes per link.

### Three files describe it all

Three JSON files in the example folder describe the whole cluster:

| File | Describes |
|---|---|
| `dc_local_1d_2s_2c_4w.json` | distributed config: devices, entities, ports, the model and its training parameters |
| `conn_local_1d_2s_2c_4w.json` | connection map: which entity talks to which router |
| `exp_local_1d_2s_2c_4w.json` | experiment flow: the dataset, the phases and which rows each source streams to which workers |

## Step 1: start Nerlnet as device 127.0.0.1

Nerlnet runs as a background service on every machine of a cluster. When it starts, it needs to know which device of the cluster it is. The example's only device is `127.0.0.1`, so tell Nerlnet that this machine is that device:

```bash
nerlnet run daemon start --device-ip 127.0.0.1
```

**What you'll see:** the command returns once Nerlnet listens on port 8484 (the first start builds the Erlang release and takes a little longer). Nerlnet now waits in the background for an experiment. Two companions are useful:

```bash
nerlnet run daemon status      # is it running? which ports?
nerlnet run daemon logs -f     # follow the log (Ctrl+C stops following)
```

If you plan to use NerlWorld (Step 2, option A), you can skip this step: the example's workspace lets NerlWorld start and stop Nerlnet on this machine for you.

## Step 2: run the experiment

### Option A: NerlWorld (desktop app)

1. Open the example:

   ```bash
   nerlnet world examples/local_single_machine
   ```

   **What you'll see:** NerlWorld opens on the Setup step with the experiment files, the dataset and the device already filled in, and validation reads "ready to run".

   <p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-setup.webp" width="900" alt="NerlWorld on the Setup step of the single-machine example, Files and dataset tab: the three experiment files loaded, the 12,000-row dataset with 5 features and 3 labels, and validation marked ready to run"></p>

   *The Setup step: files loaded, validation says ready to run.*


2. Press **Run experiment** (`Cmd+Enter`, `Ctrl+Enter` on Linux).

   **What you'll see:** NerlWorld starts Nerlnet if needed, sends the three files, and switches to the Run step. A timeline marks the training and prediction phases, the cluster map lights up as batches flow, and a loss curve per worker drops as the workers learn. Once Nerlnet is up, both phases take a few seconds.

   <p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-run.webp" width="900" alt="NerlWorld Run step during a run: status tiles for elapsed time, phase, mean loss, accuracy and wire volume, a progress ring, the live cluster map and the step timeline"></p>

   *The Run step during a run (this capture shows the routing ring example; yours shows the single-machine cluster).*


3. When the run finishes, open **Results**.

   **What you'll see:** the Overview tab shows the accuracy, the final loss and the bytes sent on the wire; the Prediction tab has a confusion matrix per worker (a grid of which class each sample was predicted as, against its real class).

   <p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-results.webp" width="900" alt="NerlWorld Results step, Overview tab of a single-machine run: duration, two phases, accuracy 0.921, F1, final loss, wire volume and the phases table"></p>

   *Results › Overview after a run of this example (this capture is a BF16 variant; your numbers will be close).*

<p align="center">
  <img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-monitor.webp" width="80%" alt="NerlWorld Monitor step during a run: the cluster drawn as connected bubble spheres with live traffic on the links">
</p>

The [NerlWorld](NerlWorld) page explains every screen.

### Option B: Jupyter

1. From the checkout, start JupyterLab on the example folder:

   ```bash
   nerlnet jupyter -d examples/local_single_machine
   ```

   **What you'll see:** JupyterLab opens in your browser with the Nerlnet API ready to import. Without `-d` it serves `JupyterLabDir` in the checkout.
2. Open `local_single_machine.ipynb` and run all cells.

   **What you'll see:** the notebook shows the dataset, runs both phases and plots the loss curves and the confusion matrices.

### Option C: a Python script

Save this as `run_local.py` in the checkout:

```python
from apiServer import ApiServer

api = ApiServer()
ex = "examples/local_single_machine"
api.initialization("local", f"{ex}/dc_local_1d_2s_2c_4w.json", f"{ex}/conn_local_1d_2s_2c_4w.json",
                   f"{ex}/exp_local_1d_2s_2c_4w.json", f"{ex}/data/local_blobs_5f_3c.csv")
api.send_jsons_to_devices()                                      # deploy the cluster (starts a session)
train_stats, prediction_stats = api.run_all_experiment_phases()  # training, then prediction

train_stats.get_loss_ts(plot=True)                               # loss per worker
_, cm_per_worker = prediction_stats.get_confusion_matrices(plot=True)
prediction_stats.get_model_performence_stats(cm_per_worker, show=True)  # accuracy, F1, ...
```

Run it with the Nerlnet Python environment and the API on the module path:

```bash
PYTHONPATH=src_py/apiServer:src_py:src_py/nerlPlanner ~/.local/lib/nerlnet/venv/bin/python run_local.py
```

**What you'll see:** a loss plot per worker, confusion matrices and a table of accuracy and F1 per worker. `api.help()` lists everything the API can do, and the [Python API](Python-API) page explains it.

## Step 3: read the results

Here is what one run looked like, so you know what "normal" is. These results were measured on an Apple Silicon laptop with CPU workers, one thread each; both phases take a few seconds. "Loss: first to last" is the mean over the first and last 10 percent of each worker's batches. Accuracy is the share of the 3,000 held-out rows that the worker classifies correctly.

| Worker | Source | Batches | Loss: first to last | Accuracy |
|---|---|---|---|---|
| worker_1 | source_1, round robin | 60 | 0.92 to 0.24 | 91.5 % |
| worker_2 | source_1, round robin | 60 | 0.90 to 0.15 | 92.9 % |
| worker_3 | source_2, broadcast | 60 | 0.92 to 0.25 | 92.0 % |
| worker_4 | source_2, broadcast | 60 | 0.92 to 0.25 | 92.0 % |

Two things are worth noticing:

- **worker_3 and worker_4 are identical.** They start from the same weights and receive the same batches (broadcast), so they learn exactly the same model.
- **worker_1 and worker_2 differ.** Round robin gives each of them a different half of `source_1`'s rows, so they learn different models from different data. This is the heart of distributed learning: each worker sees only part of the data.

Your numbers will differ slightly between runs, because batches can arrive in a different order and threads are timed differently.

**If something looks off:** accuracy near 33 percent means the workers are guessing among the three classes. That usually points to a changed dataset or model size rather than to Nerlnet itself; compare your files with the example's.

## Step 4: try federated learning

So far each worker learned alone. In **federated learning**, workers train on their own data and regularly combine their models into one shared model, without ever exchanging the data itself. The `fedavg` folder holds the same kind of cluster with a **collaboration**: one server worker (`fed_server`) and three client workers (`worker_1` to `worker_3`) that average their models with FedAvg. Each client gets a label-skewed slice of the data (a Dirichlet split), which is exactly the situation federated learning is designed for.

You do not need to restart Nerlnet first. A running Nerlnet accepts one experiment after another: each deployment is a **session**, and sending new configs ends the previous one.

- NerlWorld: `nerlnet world examples/local_single_machine/fedavg`, then **Run experiment**.
- Jupyter: set `VARIANT = "fedavg"` in the first code cell of the notebook and run all cells.

**What you'll see:** in the measured run, the global model reaches 93.2 percent accuracy and the clients 92.8 to 93.2 percent, although every client trained on a skewed mix of labels. [Federated Learning Explained](Federated-Learning-Explained) tells the story behind these numbers.

**Tidy up between runs (optional).** From Python, `api.end_session()` ends the session on every device and leaves Nerlnet ready for the next experiment. NerlWorld does this for you after each run when **End the session after each run** is ticked in the Run options.

## Step 5: stop Nerlnet

```bash
nerlnet run daemon stop
```

**What you'll see:** `nerlnet run daemon status` reports that Nerlnet is stopped. You can also leave it running if you plan to try more examples: it waits for the next experiment.

## If something does not work

Most first-run problems are one of these three:

- If `nerlnet run daemon start` says port 8484 is already in use, another Nerlnet is probably still running. Check with `nerlnet run daemon status`, then stop it with `nerlnet run daemon stop`.
- If sending the configs to the devices fails or times out, Nerlnet is usually not running as device `127.0.0.1`. Restart it with `nerlnet run daemon restart --device-ip 127.0.0.1`.
- If NerlWorld reports a Python problem, open **Doctor**: every failing check shows the command that fixes it.

[Troubleshooting](Troubleshooting) covers many more cases.

## Make it yours

You have a working baseline now, which is the best place to start changing things. Change one thing at a time and compare with the numbers above.

- **Open it in NerlDesigner:** `nerlnet designer examples/local_single_machine` shows the cluster on a canvas and edits every setting with live validation. See [NerlDesigner](NerlDesigner).
- **Use your own data:** point `csvFilePath` in the experiment flow at a numeric CSV (features first, then one-hot label columns, no header row). Then update the number of features and labels, the phase row ranges and the model's input and output sizes. NerlDesigner checks all of this for you.
- **Add workers** to a client and list them in a source's targets in the experiment flow.
- **Move to several machines:** give each machine a device with its real IPv4 address, move entities between devices, and start Nerlnet on each one. `nerlnet discover` lists the machines of your LAN that run Nerlnet. See [Installation and Setup](Installation-and-Setup#starting-nerlnet-on-a-device).
- **Keep your experiment files where every tool finds them:** NerlDesigner, NerlWorld and the Python API all search `~/.nerlnet/json`.
- **Rebuild after pulling changes:** `nerlnet build` rebuilds the native libraries (it replaces the old `NerlnetBuild.sh`).

## Next steps

- [Examples](Examples): more experiments, from FP16 and ONNX workers to router policies and image tiles.
- [NerlWorld](NerlWorld) and [NerlDesigner](NerlDesigner): the desktop apps in depth.
- [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained): the ideas behind what you just ran.
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): every key of the three JSON files.
- [What's new in Nerlnet 1.7.2](Whats-New): sessions, discovery, router policies and more.
