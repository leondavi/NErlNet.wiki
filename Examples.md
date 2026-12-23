# Examples

**What you will learn:** which ready-made experiments ship with Nerlnet, what each one demonstrates, and how to run it in NerlWorld, from Python or Jupyter, or open it in NerlDesigner to explore and change it. Every example is a folder with three JSON files: a distributed config (`dc_`), a connection map (`conn_`) and an experiment flow (`exp_`). Start with the single-machine example; it is complete out of the box, with a committed dataset, a NerlWorld workspace file and measured results.

All examples live in [examples/](https://github.com/leondavi/NErlNet/tree/master/examples) in the repository. The website has the same catalogue with pictures: [Examples](https://leondavi.github.io/NErlNet/examples.html).

## Overview

| Example | Folder | Shows | Devices | Ready out of the box |
|---|---|---|---|---|
| [Single-machine baseline](#single-machine-baseline) | `examples/local_single_machine/` | the whole flow, source policies, layer-spec model | 1 | yes |
| [Federated averaging on one machine](#federated-averaging-on-one-machine) | `examples/local_single_machine/fedavg/` | FedAvg, non-IID (Dirichlet) data | 1 | yes |
| [libtorch layer spec with FP16 batches](#libtorch-layer-spec-with-fp16-batches) | `examples/torch/s1_w4_spec_fp16/` | advanced training parameters, FP16 on the wire | 1 | set the IP, download the dataset |
| [TorchScript model workers](#torchscript-model-workers) | `examples/torch/s1_w4_syntetic/` | loading a TorchScript `.pt` | 1 | set the IP, download the dataset, generate the model |
| [ONNX Runtime workers with FP16](#onnx-runtime-workers-with-fp16) | `examples/onnx/s1_w4_synthetic/` | ONNX Runtime backend, FP16 models | 1 | set the IP, download the dataset, ONNX build |
| [Routing on a ring](#routing-on-a-ring-ecmp-vs-shortest-path) (**New in 1.7.2**) | `examples/routing_ring/` | router policies, ECMP, route statistics | 1 | yes (uses the single-machine dataset) |
| [Four federated paradigms](#four-federated-paradigms-on-one-host) | `inputJsonsFiles/` (`fl_*`) | FedAvg, hierarchical, gossip, fusion | 1 | download the dataset |
| [8 devices, 6-router ring](#8-devices-6-router-ring) | `examples/syntetic_norm/8DevicesTest/` | multi-hop routing over real machines | 8 | needs 8 machines |
| [Tiles MNIST on 13 devices](#tiles-mnist-on-13-devices) | `examples/tiles3_mnist_example/` | spatially partitioned CNN training | 13 | needs 13 machines |
| [Research notebooks](#research-notebooks) | `examples/syntetic_norm/`, `examples/AEC/` | analysis API on earlier studies | many | reference only |

## How to run an example

Install Nerlnet once ([Installation and Setup](Installation-and-Setup)), then choose a route.

### Route 1: NerlWorld (recommended)

```bash
nerlnet run daemon start --device-ip 127.0.0.1    # start Nerlnet as device 127.0.0.1
nerlnet world examples/local_single_machine       # then press "Run experiment"
```

NerlWorld opens the folder as a workspace, validates it, runs every phase with live progress and writes the results under the workspace's `results/`. Since 1.7.2 a running Nerlnet takes the next experiment directly: sending new configs redeploys the cluster, with no restart needed. See [NerlWorld](NerlWorld).

### Route 2: Python or Jupyter

```python
from apiServer import ApiServer

api = ApiServer()
ex = "examples/local_single_machine"
api.initialization("local", f"{ex}/dc_local_1d_2s_2c_4w.json", f"{ex}/conn_local_1d_2s_2c_4w.json",
                   f"{ex}/exp_local_1d_2s_2c_4w.json", f"{ex}/data/local_blobs_5f_3c.csv")
api.send_jsons_to_devices()
train_stats, prediction_stats = api.run_all_experiment_phases()
train_stats.get_loss_ts(plot=True)
```

`nerlnet jupyter` opens JupyterLab with the Nerlnet environment. Datasets hosted on Hugging Face download with `api.download_dataset(i)` into `~/.cache/nerlnet/data` (`$NERLNET_DATA_DIR`). See [Python API](Python-API).

### Route 3: explore in NerlDesigner

```bash
nerlnet designer examples/local_single_machine
```

The Overview page of NerlDesigner also lists the bundled examples. **Run in NerlWorld** saves the project and opens it there. See [NerlDesigner](NerlDesigner).

### Running an example on one machine

Examples whose device address is the placeholder `x.x.x.x` need a real address before they run:

1. Set the device `ipv4` to `127.0.0.1` (NerlDesigner's device inspector has a **This host** button; NerlWorld's Setup › Devices tab edits it too).
2. Start Nerlnet with `--device-ip 127.0.0.1`.
3. If the example uses the synthetic dataset, download it once: `api.download_dataset(2)` (`synthetic_norm`: 5 features, 3 labels).

## Start here: single machine

### Single-machine baseline

**Folder:** [examples/local_single_machine/](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine) · libtorch · 1 device · round robin and broadcast

The smallest complete Nerlnet experiment. Every entity runs on this computer (`127.0.0.1`): a router, two CSV sources and two clients hosting four libtorch workers that share one model.

```
                 ┌──────────── this computer (device "local", 127.0.0.1) ────────────┐
 ApiServer ◄────►│ mainServer ── r1 ──┬── s1 (round robin) ──┐                        │
 (notebook /     │                    ├── s2 (broadcast) ────┼─► c1: w1, w2            │
  NerlWorld)     │                    │                      └─► c2: w3, w4            │
                 └───────────────────────────────────────────────────────────────────┘
```

| | |
|---|---|
| Topology | 1 device · 1 router · 2 sources · 2 clients · 4 workers |
| Model | `linear(in=5,out=32); relu(); linear(in=32,out=16); relu(); linear(in=16,out=3); log_softmax(dim=1)` · Adam, learning rate 0.01, `nll` loss, batches of 50 |
| Dataset | three Gaussian blobs in 5 dimensions, 12,000 rows, committed (`generate_dataset.py` re-creates it) |
| Phases | training on rows 0–8,999 · prediction on held-out rows 9,000–11,999 |
| Needs | the default install (libtorch); no download |
| Files | `dc_local_1d_2s_2c_4w.json`, `conn_local_1d_2s_2c_4w.json`, `exp_local_1d_2s_2c_4w.json`, `nerlworld.json`, `local_single_machine.ipynb` |

**What to look at:** `s1` deals its batches round robin, so `w1` and `w2` train on different batches; `s2` broadcasts, so `w3` and `w4` receive identical batches and, starting from the same seed, produce identical curves.

**Run it:**

```bash
nerlnet run daemon start --device-ip 127.0.0.1
nerlnet world examples/local_single_machine     # NerlWorld: press "Run experiment"
# or: nerlnet jupyter, open local_single_machine.ipynb, run all cells
```

**Expected results** (from the example README; Apple Silicon laptop, CPU workers, one thread each; both phases take a few seconds):

| Worker | Source | Batches | Loss first → last | Accuracy |
|---|---|---|---|---|
| w1 | s1, round robin | 60 | 0.92 → 0.24 | 91.5 % |
| w2 | s1, round robin | 60 | 0.90 → 0.15 | 92.9 % |
| w3 | s2, broadcast | 60 | 0.92 → 0.25 | 92.0 % |
| w4 | s2, broadcast | 60 | 0.92 → 0.25 | 92.0 % |

Loss is the mean of the first / last 10 % of each worker's batches; accuracy is on the 3,000 held-out samples. Small differences between runs are normal. The README also explains how to adapt the example to your own data, more workers and several machines: [examples/local_single_machine/README.md](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md).

### Federated averaging on one machine

**Folder:** [examples/local_single_machine/fedavg/](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine/fedavg) · FedAvg · non-IID (Dirichlet α = 1.0) · 1 device

The same model as a federated collaboration: a server worker `ws` and three client workers, one source per client, with label-skewed data from Dirichlet partitioning. The global model is evaluated on the server worker.

| | |
|---|---|
| Topology | 1 device · 1 router · 3 sources · 2 clients · 4 workers (c1: w1, w2 · c2: w3, ws) |
| Collaboration | `fedLocal` · paradigm `federated` · strategy `fedavg` · 10 local steps · weighting by number of samples · at least 3 clients |
| Data | the base example's CSV, partitioned per source with Dirichlet α = 1.0 (seed 2026) |
| Phases | training: s1 → w1, s2 → w2, s3 → w3 · prediction: s1 → w1, w2, w3, ws |

**Run it:**

```bash
nerlnet run daemon start --device-ip 127.0.0.1
nerlnet world examples/local_single_machine/fedavg
# Jupyter: local_single_machine.ipynb with VARIANT = "fedavg"
```

**Expected results** (from the example README): 7 recorded FL rounds; the global model (`ws`) reaches 93.2 % accuracy and the clients 92.8–93.2 %, although every client trained on a skewed label mix. Inspect the rounds with `train_stats.get_fl_rounds_df()` and the label mix with `get_partition_histograms_df()`. To learn what is happening, read [Federated Learning Explained](Federated-Learning-Explained).

## Backends and precision

Three single-device configurations with the same shape (a router, a source, two clients, four workers) that differ in the worker backend and the wire precision. Their device address is the placeholder `x.x.x.x` and they read the downloaded synthetic dataset; see [Running an example on one machine](#running-an-example-on-one-machine).

### libtorch layer spec with FP16 batches

**Folder:** [examples/torch/s1_w4_spec_fp16/](https://github.com/leondavi/NErlNet/tree/master/examples/torch/s1_w4_spec_fp16) · libtorch · `float16` on the wire · `model_dtype: match_input`

A layer-spec model trained with advanced parameters while the source streams `float16` batches, half the FP32 bytes on the wire. The workers use `model_dtype: match_input`, so the model computes in FP16 (losses are computed in float32).

| | |
|---|---|
| Model | `linear(in=5,out=32); relu(); dropout(p=0.1); linear(in=32,out=16); relu(); linear(in=16,out=3)` |
| Training | AdamW (weight decay 1e-4), learning rate 0.005, cross-entropy with label smoothing 0.05, cosine schedule with 10 warm-up steps, gradient clipping 1.0, Kaiming initialization |
| Phases | training: 200 batches to w1–w4 · prediction: 200 batches from row 20,000 |
| Needs | the libtorch build (default), dataset index 2 |

Background: [Quantization and Wire Precision](Quantization-and-Wire-Precision).

### TorchScript model workers

**Folder:** [examples/torch/s1_w4_syntetic/](https://github.com/leondavi/NErlNet/tree/master/examples/torch/s1_w4_syntetic) · libtorch · TorchScript `.pt`

libtorch workers that load a TorchScript file (`pt_path`, `pt_format: torchscript`) instead of a layer spec. The model file is not committed: the first cell of `TorchS1W4Synthetic.ipynb` generates `models/synthetic_torch_example.pt` (an MLP 5 → 30 → 5 → 3).

| | |
|---|---|
| Training | Adam, learning rate 0.001, 3 epochs per batch, batch 50 |
| Phases | training: 200 batches to w1–w4 · prediction: 200 batches from row 20,000 |
| Needs | Python with PyTorch (to generate the `.pt`), dataset index 2 |

### ONNX Runtime workers with FP16

**Folder:** [examples/onnx/s1_w4_synthetic/](https://github.com/leondavi/NErlNet/tree/master/examples/onnx/s1_w4_synthetic) · ONNX Runtime · `float16` on the wire · CoreML, CUDA or CPU

ONNX Runtime workers fed `float16` batches. `w1` and `w2` run an FP32 model and convert the input; `w3` and `w4` run the FP16 model (`onnx_fp16_path`, `model_dtype: match_input`). The execution provider is chosen automatically: CoreML on Apple Silicon, CUDA when available, otherwise CPU.

| | |
|---|---|
| Models | `models/synthetic_mlp.onnx` and `synthetic_mlp_fp16.onnx` (5 → 16 → 3, exported from the layer-spec DSL) |
| Phases | training and prediction, 200 `float16` batches each |
| Needs | an ONNX Runtime install and build: `./NerlnetInstall.sh --infra onnx` (or `all`) and `nerlnet build --infra onnx`; dataset index 2 |
| Files | `dc_onnx_s1_w4.json` (inference), `dc_onnx_training_s1_w4.json` (on-device training), `conn_onnx_s1_w4.json`, `exp_onnx_s1_w4.json` |

**This example shows the flow, not accuracy:** the shipped weights are untrained. Inference-only ONNX Runtime builds answer training batches with an error, reported as a `nan` loss, while prediction runs normally. On-device training (Linux) needs training artifacts generated with `src_py/onnxTools/generate_training_artifacts.py`, an install with `--onnx-training`, and `dc_onnx_training_s1_w4.json`. Every step is in [the example README](https://github.com/leondavi/NErlNet/blob/master/examples/onnx/s1_w4_synthetic/README.md); the worker options are in [Workers (Generic Worker)](Generic-Worker).

## Routing

### Routing on a ring: ECMP vs shortest path

**New in 1.7.2.** **Folder:** [examples/routing_ring/](https://github.com/leondavi/NErlNet/tree/release/1.7.2/examples/routing_ring) · router policies · 1 device

Four routers on a ring, one source on one side and two clients on the opposite side. Every client is two router hops away from the source in both directions, so there are two equal-cost paths. The example compares router policy `"0"` (shortest path) with policy `"1"` (equal-cost multipath, ECMP) and shows how to read the `route.*` statistics.

| File | Purpose |
|---|---|
| `conn_ring4.json` | ring r1–r2–r3–r4–r1; `mainServer` and `s1` on r1, `c1` and `c2` on r3 |
| `dc_ring4_ecmp.json` | every router with `"policy": "1"`, `nerlnetSettings.routing.routeStats` on |
| `dc_ring4_policy0.json` | the same cluster with `"policy": "0"` |
| `exp_ring4.json` | training (120 batches) and prediction (60 batches), `s1` round robin over w1–w4 |

It reuses the model and the dataset of the single-machine example. Print the routing tables without running anything:

```bash
python3 src_py/apiServer/router_policies.py examples/routing_ring/dc_ring4_ecmp.json examples/routing_ring/conn_ring4.json
```

Run it like the single-machine example, with `ApiServer.initialization("ring4", ...)` and these files; `initialization()` validates the routing configuration first. **Status in 1.7.2:** the routing engine and validation are implemented; routers forward by the policy tables once the runtime wiring lands, so until then both DC files run with shortest-path routes. Details: [Router Policies](Router-Policies) and [the example README](https://github.com/leondavi/NErlNet/blob/release/1.7.2/examples/routing_ring/README.md).

## Federated paradigms

### Four federated paradigms on one host

Single-host (`127.0.0.1`) libtorch configurations in [inputJsonsFiles/](https://github.com/leondavi/NErlNet/tree/master/inputJsonsFiles) (`DistributedConfig/dc_fl_*`, `ConnectionMap/conn_fl_*`, `experimentsFlow/exp_fl_*`), documented in [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md). Run them like any other experiment and read the per-round metrics with `get_fl_rounds_df()`.

| Files (`dc_` / `conn_` / `exp_`) | Paradigm and roles | Strategy and options | Partitioning |
|---|---|---|---|
| `fl_fedavg_1d_3c_4s_5w` | federated · server `ws`, clients w1–w4 | FedAvg, 20 local steps, at least 3 clients | Dirichlet α 0.1 |
| `fl_hierarchical_1d_3c_4s_7w` | hierarchical · global `wg` ← aggregators `aggA`, `aggB` | FedAvgM; float16 delta uplink, float16 downlink | IID |
| `fl_gossip_ring_1d_2c_4s_4w` | gossip · peers p1–p4 on a ring | bfloat16 uplink | shards, 2 per source |
| `fl_fusion_1d_2c_3s_4w` | fusion · members m1–m3, fuser `f` | soft voting (`sum_prob`) | IID |

**Dataset path.** These files point at `/tmp/nerlnet/data/.../synthetic_norm/synthetic_full.csv`, an old prefix that Nerlnet maps to the data directory. Download the dataset (index 2), then choose the CSV in NerlWorld's Setup step (run-time override) or edit `csvFilePath` if it is not found.

**Prefer building your own?** NerlDesigner's [FL wizard](NerlDesigner#4-generate-a-federated-cluster-with-the-fl-wizard) generates a complete federated cluster from a recipe. The ideas behind the four paradigms are explained in [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

## Multi-device studies

Configurations recorded on clusters of virtual machines (`10.0.0.x`). To reproduce them, give each device the IPv4 of one of your machines (NerlDesigner's Cluster page or NerlWorld's Setup › Devices), install the same Nerlnet version everywhere and start Nerlnet on each device (NerlWorld can do this over SSH, see [NerlWorld](NerlWorld#8-execution-cluster-local-and-ssh-devices)).

### 8 devices, 6-router ring

**Folder:** [examples/syntetic_norm/8DevicesTest/](https://github.com/leondavi/NErlNet/tree/master/examples/syntetic_norm/8DevicesTest) · 8 devices · multi-hop routing · libtorch

A plain distributed run (no federated learning) where sources sit several router hops away from their workers: two training phases and a cross-source prediction phase over 8 workers.

| | |
|---|---|
| Topology | 8 devices · 6 routers in a ring · 4 sources · 4 clients · 8 workers |
| Model | `linear(in=5,out=16); elu(); linear(in=16,out=8); elu(); linear(in=8,out=3); hardsigmoid()` · Adam, MSE |
| Phases | `training_phase1`, `training_phase2`, `prediction_phase` (200 batches per source piece) |
| Note | its CSV path uses a `synthetic/` folder; the downloaded dataset is in `synthetic_norm/` |
| Notebook | `8DevicesExperimentNotebook.ipynb` |

### Tiles MNIST on 13 devices

**Folder:** [examples/tiles3_mnist_example/](https://github.com/leondavi/NErlNet/tree/master/examples/tiles3_mnist_example) · 13 devices · tiles · CNN

Spatially partitioned training (distributed system type `tiles`): each MNIST image is split into tiles of 9 × 28 pixels, and 12 CNN workers in four groups train on them across 13 machines, with tile-aware prediction statistics.

| | |
|---|---|
| Topology | 13 devices · 4 routers · 4 round-robin sources · 12 clients with one worker each |
| Model | reshape 1×9×28 → 2 convolution layers → 3 linear layers → log-softmax · Adam, `nll` |
| Phases | three training phases and one prediction phase, 500 batches per source piece |
| Note | the notebook selects JSON files by index and its dataset folder name predates the current Hugging Face list; check the CSV path |
| Notebook | `tiles_3_multiple_training.ipynb` |

## Research notebooks

Kept for reference: they show the analysis API at work on clusters of virtual machines, select configurations from `inputJsonsFiles/` by index and contain the outputs of their original runs.

- **Synthetic-data cluster studies** — [examples/syntetic_norm/](https://github.com/leondavi/NErlNet/tree/master/examples/syntetic_norm). A workspace folder for JupyterLab; start each notebook with `import set_jupyter_env`. Notebooks: `14DevicesDistributed` (15 machines, routing and dropped-batch analysis), `14DeviceDistFedExp` (the same cluster with federated averaging), `12DevicesFederatedTestExp`, `12DevicesTestFed` and `NerlnetExampleSynt.ipynb`, which explains sources, routers, clients and workers alongside communication, loss and confusion statistics.
- **Autoencoder anomaly detection** — [examples/AEC/AEC_Exp.ipynb](https://github.com/leondavi/NErlNet/blob/master/examples/AEC/AEC_Exp.ipynb). An unsupervised autoencoder used as an anomaly detector on the Forest Cover dataset (Hugging Face): reconstruction-loss boundaries, false-alarm, detection and missed-alarm rates and per-sample loss histograms (`generate_stats_aec`, `get_aec_loss`, `get_aec_boundaries`).
- **EEG valence recognition** — `inputJsonsFiles/` (`dc_EEG_*`). 1-D CNN configurations for EEG valence recognition on the DEAP dataset (70 features, 9 labels) for 1 and 8 devices. The dataset is not public and the experiment files point at private paths; NerlDesigner's worker templates include a "1-D CNN (EEG)" model to start from.

## Where Nerlnet looks for experiment files

NerlDesigner, NerlWorld and the ApiServer (`showJsons()` / `setJsons()`) list every `dc_*.json`, `conn_*.json`, `exp_*.json` and `worker_*.json` found (recursively) under the JSON directories: `<repo>/inputJsonsFiles` and `~/.nerlnet/json` by default, plus any directory you add. The list is stored in `~/.nerlnet/settings.json` (`json_dirs`) and shared by all tools:

```python
api.add_json_dir("examples/local_single_machine")   # saved for every tool
api.showJsons()                                      # numbered per kind, grouped by directory
```

In NerlDesigner use the Library (`Cmd+L`) › **Library folders** tab.

## Make it your own

1. Copy an example folder (or open it in NerlWorld with **Use →**, which copies it into `~/NerlWorld`).
2. Open it in NerlDesigner and change the dataset (Experiment › Dataset), the model (Workers) and the topology (Cluster). Validation tells you what else must change, such as the model's input size or the phase row ranges.
3. Save, press **Run in NerlWorld**, and compare your runs on the Results › Compare step.

## Next steps

- [Quick Start](Quick-Start) — the single-machine example, step by step.
- [NerlWorld](NerlWorld) — run, monitor and compare.
- [NerlDesigner](NerlDesigner) — design your own experiment.
- [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files) — what each file in an example contains.
- [Federated Learning Explained](Federated-Learning-Explained) — the ideas behind the federated examples.
- [Python API](Python-API) — run examples from scripts and notebooks.
