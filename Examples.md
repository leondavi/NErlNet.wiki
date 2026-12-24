# Examples

You have Nerlnet installed and you want to see what it can do, or you have an idea for an experiment and want something close to start from. Either way, a ready-made example saves you an afternoon of writing JSON.

Nerlnet ships with experiments you can run as they are, study, and copy. This page tells you what each one shows, what it needs, and what results to expect, so you can tell a good run from a broken one.

**Not sure where to start?** Run the [single-machine example](#single-machine-baseline) first: it works out of the box and the [Quick Start](Quick-Start) walks through it step by step. Then pick by curiosity: the FedAvg variant for federated learning, the routing ring for networks, the tiles example for images. Each runs on one computer in minutes.

Every example is a folder with three JSON files: a distributed config (`dc_`, the devices and what runs on them), a connection map (`conn_`, who talks to which router) and an experiment flow (`exp_`, the data and the phases). Read together, they describe one experiment completely, which is what makes it easy to share and repeat. All examples live in [examples/](https://github.com/leondavi/NErlNet/tree/master/examples) in the repository. The website has the same catalogue with pictures: [Examples](https://leondavi.github.io/NErlNet/examples.html).

## Pick an example

Use the last column to see how much setup an example needs before it runs. "Yes" means you can run it right after installing. The multi-device studies at the bottom are honest about their cost: they need real machines, and are mostly worth reading for their configurations and notebooks.

| Example | Folder | What it shows | Devices | Ready out of the box |
|---|---|---|---|---|
| [Single-machine baseline](#single-machine-baseline) | `examples/local_single_machine/` | the whole flow, source policies, a model written as layers | 1 | yes |
| [Federated averaging on one machine](#federated-averaging-on-one-machine) | `examples/local_single_machine/fedavg/` | FedAvg, non-IID (Dirichlet) data | 1 | yes |
| [Routing on a ring](#routing-on-a-ring-ecmp-vs-shortest-path) | `examples/routing_ring/` | router policies, ECMP, route statistics | 1 | yes (uses the single-machine dataset) |
| [Image tiles with prediction fusion](#image-tiles-with-prediction-fusion) | `examples/tiles_fusion_synthetic/` | one image split into tiles, each learned by its own worker, then fused | 1 | yes (generates its dataset) |
| [libtorch layer spec with FP16 batches](#libtorch-layer-spec-with-fp16-batches) | `examples/torch/s1_w4_spec_fp16/` | advanced training parameters, FP16 on the wire | 1 | set the IP, download the dataset |
| [TorchScript model workers](#torchscript-model-workers) | `examples/torch/s1_w4_syntetic/` | loading a TorchScript `.pt` | 1 | set the IP, download the dataset, generate the model |
| [ONNX Runtime workers with FP16](#onnx-runtime-workers-with-fp16) | `examples/onnx/s1_w4_synthetic/` | ONNX Runtime backend, FP16 models | 1 | set the IP, download the dataset, ONNX build |
| [Four federated paradigms](#four-federated-paradigms-on-one-host) | `inputJsonsFiles/` (`fl_*`) | FedAvg, hierarchical, gossip, fusion | 1 | download the dataset |
| [8 devices, 6-router ring](#8-devices-6-router-ring) | `examples/syntetic_norm/8DevicesTest/` | multi-hop routing over real machines | 8 | needs 8 machines |
| [Tiles MNIST on 13 devices](#tiles-mnist-on-13-devices) | `examples/tiles3_mnist_example/` | the legacy offline tiles path | 13 | needs 13 machines |
| [Research notebooks](#research-notebooks) | `examples/syntetic_norm/`, `examples/AEC/` | the analysis API on earlier studies | many | reference only |

**About entity names.** The beginner examples (single machine, its FedAvg variant, the routing ring and the tiles example) use self-explanatory names: `router_1`, `source_1`, `client_1`, `worker_1` and `fed_server` for the federated server worker. Older configurations still use short names such as `r1`, `s1`, `c1` and `w1`. Both work the same way; `mainServer` and `apiServer` are fixed names in every cluster.

## How to run an example

Install Nerlnet once ([Installation and Setup](Installation-and-Setup)), then choose a route. All three routes run the same experiment.

### Route 1: NerlWorld (recommended)

1. Start Nerlnet as device `127.0.0.1`:

   ```bash
   nerlnet run daemon start --device-ip 127.0.0.1
   ```

2. Open the example as a workspace:

   ```bash
   nerlnet world examples/local_single_machine
   ```

3. Press **Run experiment**.

**What you'll see:** NerlWorld validates the files, runs every phase with live progress on its bubble canvas and writes the results under the workspace's `results/` folder. A running Nerlnet takes the next experiment directly, so you can open another example and run it without restarting anything. See [NerlWorld](NerlWorld).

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

`nerlnet jupyter` opens JupyterLab with the Nerlnet environment. Datasets hosted on Hugging Face download with `api.download_dataset(i)` into `~/.cache/nerlnet/data` (`$NERLNET_DATA_DIR`). Between experiments, `api.end_session()` ends the running session on every device. See [Python API](Python-API).

### Route 3: explore in NerlDesigner

```bash
nerlnet designer examples/local_single_machine
```

The Overview page of NerlDesigner also lists the bundled examples. **Run in NerlWorld** saves the project and opens it there. See [NerlDesigner](NerlDesigner).

### Running an example whose address is `x.x.x.x`

Some examples ship with the placeholder address `x.x.x.x` instead of a real one. To run them on your computer:

1. Set the device `ipv4` to `127.0.0.1`. NerlDesigner's device inspector has a **This host** button, and NerlWorld's Setup › Devices tab edits it too.
2. Start Nerlnet with `--device-ip 127.0.0.1`.
3. If the example uses the synthetic dataset, download it once: `api.download_dataset(2)` (`synthetic_norm`: 5 features, 3 labels).

## Start here: single machine

### Single-machine baseline

**Folder:** [examples/local_single_machine/](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine) · libtorch · 1 device · round robin and broadcast

The smallest complete Nerlnet experiment, and the one to run first. Every entity runs on this computer (`127.0.0.1`): a router, two CSV sources and two clients hosting four libtorch workers that share one model. Use it to check an installation, to learn how an experiment flows, and as a template for your own.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-local-single-machine.webp" width="900" alt="NerlDesigner showing the single-machine example: device local at 127.0.0.1 with the crimson main server and its docked API endpoint, router_1, source_1 and source_2, and client_1 and client_2 hosting worker_1 to worker_4; client_1 is selected in the inspector"></p>

*What you see when you open the example in NerlDesigner: everything on one device, every entity a bubble, links as tubes. Selecting client_1 shows its workers and its router link.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/examples-1-dark.png">
  <img src="images/figures/examples-1-light.png" alt="Everything on this computer, device local at 127.0.0.1: the ApiServer drives mainServer; router_1 connects source_1 (round robin) and source_2 (broadcast) to client_1 with worker_1 and worker_2 and client_2 with worker_3 and worker_4.">
</picture>

*The single-machine baseline: 1 device, 1 router, 2 sources, 2 clients, 4 workers.*

The table sums up what is inside:

| | |
|---|---|
| Topology | 1 device · 1 router · 2 sources · 2 clients · 4 workers |
| Model | `linear(in=5,out=32); relu(); linear(in=32,out=16); relu(); linear(in=16,out=3); log_softmax(dim=1)` · Adam, learning rate 0.01, `nll` loss, batches of 50 |
| Dataset | three Gaussian blobs in 5 dimensions, 12,000 rows, committed (`generate_dataset.py` re-creates it) |
| Phases | training on rows 0–8,999 · prediction on held-out rows 9,000–11,999 |
| Needs | the default install (libtorch); no download |
| Files | `dc_local_1d_2s_2c_4w.json`, `conn_local_1d_2s_2c_4w.json`, `exp_local_1d_2s_2c_4w.json`, `nerlworld.json`, `local_single_machine.ipynb` |

**What to look at:** `source_1` deals its batches round robin, so `worker_1` and `worker_2` train on different batches. `source_2` broadcasts, so `worker_3` and `worker_4` receive identical batches and, starting from the same seed, produce identical curves.

**Run it:**

```bash
nerlnet run daemon start --device-ip 127.0.0.1
nerlnet world examples/local_single_machine     # NerlWorld: press "Run experiment"
# or: nerlnet jupyter -d examples/local_single_machine, open local_single_machine.ipynb, run all cells
```

**What you'll see** (from the example README; Apple Silicon laptop, CPU workers, one thread each; both phases take a few seconds). Loss is the mean of the first and last 10 % of each worker's batches; accuracy is the share of the 3,000 held-out samples classified correctly:

| Worker | Source | Batches | Loss first → last | Accuracy |
|---|---|---|---|---|
| worker_1 | source_1, round robin | 60 | 0.92 → 0.24 | 91.5 % |
| worker_2 | source_1, round robin | 60 | 0.90 → 0.15 | 92.9 % |
| worker_3 | source_2, broadcast | 60 | 0.92 → 0.25 | 92.0 % |
| worker_4 | source_2, broadcast | 60 | 0.92 → 0.25 | 92.0 % |

Small differences between runs are normal. **If something looks off:** accuracy near 33 % (chance for three classes) usually means the dataset or the model sizes were changed; compare with the files in the repository. The README also explains how to adapt the example to your own data, more workers and several machines: [examples/local_single_machine/README.md](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md).

### Federated averaging on one machine

**Folder:** [examples/local_single_machine/fedavg/](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine/fedavg) · FedAvg · non-IID (Dirichlet α = 1.0) · 1 device

The same model, now learning together. Three client workers each train on their own label-skewed share of the data, as if each sat on a different device that sees mostly some classes. Every few batches they send their models to a server worker (`fed_server`), which averages them into one global model and sends it back. The global model is then tested on the server worker.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-fedavg.webp" width="900" alt="NerlDesigner showing the FedAvg variant: three sources and two clients, with the fedLocal collaboration drawn as a violet hull around worker_1, worker_2, worker_3 and fed_server; the inspector shows strategy FedAvg and the round settings"></p>

*The FedAvg variant: the violet hull is the collaboration. Select it to see the server (fed_server), the clients, the strategy and the round settings.*

| | |
|---|---|
| Topology | 1 device · 1 router · 3 sources · 2 clients · 4 workers (client_1: worker_1, worker_2 · client_2: worker_3, fed_server) |
| Collaboration | `fedLocal` · paradigm `federated` · strategy `fedavg` · 10 local steps · weighting by number of samples · at least 3 clients |
| Data | the base example's CSV, partitioned per source with Dirichlet α = 1.0 (seed 2026) |
| Phases | training: source_1 → worker_1, source_2 → worker_2, source_3 → worker_3 · prediction: source_1 → worker_1, worker_2, worker_3, fed_server |

**Run it:**

```bash
nerlnet run daemon start --device-ip 127.0.0.1
nerlnet world examples/local_single_machine/fedavg
# Jupyter: local_single_machine.ipynb with VARIANT = "fedavg"
```

**What you'll see** (from the example README): 7 recorded FL rounds; the global model (`fed_server`) reaches 93.2 % accuracy and the clients 92.8–93.2 %, although every client trained on a skewed label mix. Inspect the rounds with `train_stats.get_fl_rounds_df()` and the label mix with `get_partition_histograms_df()`. To learn what is happening, read [Federated Learning Explained](Federated-Learning-Explained).

## Routing

### Routing on a ring: ECMP vs shortest path

**Folder:** [examples/routing_ring/](https://github.com/leondavi/NErlNet/tree/master/examples/routing_ring) · router policies · 1 device · **New in 1.7.2**

When there are two equally good paths through a network, should a router always use the same one, or spread the traffic? This example lets you see the difference. Four routers form a ring, with one source on one side and two clients on the opposite side. Every client is two router hops away from the source in both directions, so there are two equal-cost paths.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-routing-ring.webp" width="900" alt="NerlDesigner showing the routing ring with the Routes overlay towards client_2: solid green next hops, a dashed equal-cost candidate and dotted amber failover alternates; router_2 is selected with ECMP, failover and traffic shaping in its inspector"></p>

*The ring with the Routes overlay set to client_2: solid lines are the next hops in use, dashed lines equal-cost candidates, dotted amber lines failover alternates. The inspector shows router_2's policy, failover coverage and traffic shaping.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/examples-2-dark.png">
  <img src="images/figures/examples-2-light.png" alt="Four routers in a ring on one machine: mainServer with its API endpoint and source_1 on router_1, client_1 (worker_1, worker_2) and client_2 (worker_3, worker_4) on router_3, two hops away in both directions.">
</picture>

*The routing_ring topology: two equal-cost paths from router_1 to the clients.*

The example compares router policy `"0"` (shortest path: one fixed next hop per destination) with policy `"1"` (equal-cost multipath, ECMP: destinations are spread over the equal-cost next hops). It reuses the model and the dataset of the single-machine example.

| File | Purpose |
|---|---|
| `conn_ring4.json` | the ring router_1–router_2–router_3–router_4–router_1; `mainServer` and `source_1` on router_1, `client_1` and `client_2` on router_3 |
| `dc_ring4_ecmp.json` | every router with `"policy": "1"`, `nerlnetSettings.routing.routeStats` on |
| `dc_ring4_policy0.json` | the same cluster with `"policy": "0"` |
| `exp_ring4.json` | training (120 batches) and prediction (60 batches), `source_1` round robin over worker_1–worker_4 |

**Try it in three steps:**

1. Print the routing tables without running anything:

   ```bash
   python3 src_py/apiServer/router_policies.py examples/routing_ring/dc_ring4_ecmp.json examples/routing_ring/conn_ring4.json
   ```

   **What you'll see:** with ECMP, router_1 sends traffic for `client_1` through router_2 and traffic for `client_2` through router_4. With policy 0 (`dc_ring4_policy0.json`), both go through router_2.
2. Run it like the single-machine example, with `ApiServer.initialization("ring4", ...)` and these files. `initialization()` validates the routing configuration first.
3. Read the routes the routers actually took with `train_stats.get_route_stats()`.

**Measured result** (from the example README, one machine): with `dc_ring4_ecmp.json`, router_1 sent client_1's traffic via router_2 and client_2's via router_4, with equal bytes on both links. With `dc_ring4_policy0.json`, all traffic went via router_2 and the router_1–router_4 link carried no batches. In NerlWorld, click `source_1` on the network map to see both equal-cost paths drawn.

Details: [Router Policies](Router-Policies) and [the example README](https://github.com/leondavi/NErlNet/blob/master/examples/routing_ring/README.md).

## Images

### Image tiles with prediction fusion

**Folder:** [examples/tiles_fusion_synthetic/](https://github.com/leondavi/NErlNet/tree/master/examples/tiles_fusion_synthetic) · libtorch · fusion collaboration with `tiles` · 1 device · **New in 1.7.2**

A small edge device may be too weak to look at a whole image, but it can look at a piece of it. In this example, every 16x16 image is cut into a 2x2 grid of 8x8 tiles. Four member workers (`tile_0` to `tile_3`) each learn from one tile only, and a fuser worker (`fuser`) combines their predictions into one answer that sees the whole image. The friendly explanation is in [Image Tiles and Fusion](Image-Tiles-and-Fusion).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-tiles-fusion-synthetic.webp" width="900" alt="NerlDesigner showing the tiles example: source_1, router_1, client_1 and client_2, and the quadrantTiles fusion collaboration around tile_0 to tile_3 and the fuser; the inspector lists the members, the fuser and soft voting"></p>

*The tiles example: four tile members and the fuser inside the quadrantTiles collaboration. Further down, the inspector's Image tiles group previews the 2x2 grid over the image.*

| | |
|---|---|
| Topology | 1 device (`127.0.0.1`) · 1 router · 1 source · 2 clients · 4 tile members and 1 fuser |
| Data | 6,000 synthetic 1x16x16 images; the class (0–3) is the quadrant that holds a bright 4x4 blob on gaussian noise |
| Collaboration | `quadrantTiles` · paradigm `fusion` · strategy `sum_prob` · `"tiles": {"image": "1x16x16", "grid": "2x2", "overlap": 0}` |
| Model | one small CNN shared by all workers, `input_tensor_shape [50, 1, 8, 8]`; the fuser holds the same model and never trains |
| Phases | 100 training batches, 20 prediction batches |
| Needs | a libtorch build (`nerlnet build --infra torch` or `all`) |

**Run it:**

```bash
nerlnet run daemon start --device-ip 127.0.0.1
~/.local/lib/nerlnet/venv/bin/python examples/tiles_fusion_synthetic/run_tiles_fusion.py --check   # the Nerlnet Python environment
nerlnet run daemon stop
```

The script generates the dataset when it is missing, runs both phases and prints the accuracy of every member and of the fuser. With `--check` it fails unless every member and the fuser predicted every batch, the fuser's prediction equals the mean of the members' predictions, and the fuser classifies at least 90 % of the samples and beats the best member.

**What you'll see** (one run on one device, 5,000 training and 1,000 prediction samples). A member sees only its own quadrant, so it is right about half of the time; the fused prediction sees the whole image:

| Worker | Tile | Accuracy |
|---|---|---|
| tile_0 | rows 0-7, cols 0-7 | 0.505 |
| tile_1 | rows 0-7, cols 8-15 | 0.481 |
| tile_2 | rows 8-15, cols 0-7 | 0.487 |
| tile_3 | rows 8-15, cols 8-15 | 0.481 |
| fuser | whole image (fused) | 1.000 |

The fuser appears in the statistics and in NerlWorld's Results like any other worker. Reference: [the example README](https://github.com/leondavi/NErlNet/blob/master/examples/tiles_fusion_synthetic/README.md) and [docs/ImageTiles.md](https://github.com/leondavi/NErlNet/blob/master/docs/ImageTiles.md).

## Backends and precision

Three single-device configurations with the same shape (a router, a source, two clients, four workers `w1` to `w4`) that differ in the worker backend and the wire precision. Their device address is the placeholder `x.x.x.x` and they read the downloaded synthetic dataset; see [Running an example whose address is x.x.x.x](#running-an-example-whose-address-is-xxxx).

### libtorch layer spec with FP16 batches

**Folder:** [examples/torch/s1_w4_spec_fp16/](https://github.com/leondavi/NErlNet/tree/master/examples/torch/s1_w4_spec_fp16) · libtorch · `float16` on the wire · `model_dtype: match_input`

The source streams `float16` batches, which take half the bytes of FP32 on the wire, while the workers train a layer-spec model with advanced parameters. The workers use `model_dtype: match_input`, so the model computes in FP16 (losses are computed in float32).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-torch-s1-w4-spec-fp16.webp" width="900" alt="NerlDesigner showing the FP16 layer-spec example: device pc1 with the main server, router r1, source s1, clients c1 and c2 and libtorch workers w1 to w4"></p>

*One source, one router, two clients with two workers each. This older example keeps short names (r1, s1, c1, w1).*

| | |
|---|---|
| Model | `linear(in=5,out=32); relu(); dropout(p=0.1); linear(in=32,out=16); relu(); linear(in=16,out=3)` |
| Training | AdamW (weight decay 1e-4), learning rate 0.005, cross-entropy with label smoothing 0.05, cosine schedule with 10 warm-up steps, gradient clipping 1.0, Kaiming initialization |
| Phases | training: 200 batches to w1–w4 · prediction: 200 batches from row 20,000 |
| Needs | the libtorch build (default), dataset index 2 |

Background: [Quantization and Wire Precision](Quantization-and-Wire-Precision).

### TorchScript model workers

**Folder:** [examples/torch/s1_w4_syntetic/](https://github.com/leondavi/NErlNet/tree/master/examples/torch/s1_w4_syntetic) · libtorch · TorchScript `.pt`

libtorch workers that load a TorchScript file (`pt_path`, `pt_format: torchscript`) instead of a layer spec. Use this pattern when you already have a model trained in PyTorch. The model file is not committed: the first cell of `TorchS1W4Synthetic.ipynb` generates `models/synthetic_torch_example.pt` (an MLP 5 → 30 → 5 → 3).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-torch-s1-w4-syntetic.webp" width="900" alt="NerlDesigner showing the TorchScript example: device pc1 with the main server, router r1, source s1, clients c1 and c2 and workers w1 to w4"></p>

*The same shape as the FP16 example; the difference is inside the workers, which load a TorchScript file.*

| | |
|---|---|
| Training | Adam, learning rate 0.001, 3 epochs per batch, batch 50 |
| Phases | training: 200 batches to w1–w4 · prediction: 200 batches from row 20,000 |
| Needs | Python with PyTorch (to generate the `.pt`), dataset index 2 |

### ONNX Runtime workers with FP16

**Folder:** [examples/onnx/s1_w4_synthetic/](https://github.com/leondavi/NErlNet/tree/master/examples/onnx/s1_w4_synthetic) · ONNX Runtime · `float16` on the wire · CoreML, CUDA or CPU

ONNX Runtime workers fed `float16` batches. `w1` and `w2` run an FP32 model and convert the input; `w3` and `w4` run the FP16 model (`onnx_fp16_path`, `model_dtype: match_input`). The execution provider is chosen automatically: CoreML on Apple Silicon, CUDA when available, otherwise CPU.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-onnx-s1-w4-synthetic.webp" width="900" alt="NerlDesigner showing the ONNX Runtime example: device pc1 with router r1, source s1, clients c1 and c2 and ONNX workers w1 to w4"></p>

*The same shape again, with ONNX Runtime workers (marked onnx under each worker).*

| | |
|---|---|
| Models | `models/synthetic_mlp.onnx` and `synthetic_mlp_fp16.onnx` (5 → 16 → 3, exported from the layer-spec DSL) |
| Phases | training and prediction, 200 `float16` batches each |
| Needs | an ONNX Runtime install and build: `./NerlnetInstall.sh --infra onnx` (or `all`), or `nerlnet build --infra onnx` on an existing install; dataset index 2 |
| Files | `dc_onnx_s1_w4.json` (inference), `dc_onnx_training_s1_w4.json` (on-device training), `conn_onnx_s1_w4.json`, `exp_onnx_s1_w4.json` |

**This example shows the flow, not accuracy:** the shipped weights are untrained. Inference-only ONNX Runtime builds answer training batches with an error, reported as a `nan` loss, while prediction runs normally. On-device training (Linux) needs training artifacts generated with `src_py/onnxTools/generate_training_artifacts.py`, an install with `--onnx-training`, and `dc_onnx_training_s1_w4.json`. Every step is in [the example README](https://github.com/leondavi/NErlNet/blob/master/examples/onnx/s1_w4_synthetic/README.md); the worker options are in [Workers (Generic Worker)](Generic-Worker).

## Federated paradigms

### Four federated paradigms on one host

Single-host (`127.0.0.1`) libtorch configurations in [inputJsonsFiles/](https://github.com/leondavi/NErlNet/tree/master/inputJsonsFiles) (`DistributedConfig/dc_fl_*`, `ConnectionMap/conn_fl_*`, `experimentsFlow/exp_fl_*`), documented in [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md). They are a quick way to compare the ways models can work together. Run them like any other experiment and read the per-round metrics with `get_fl_rounds_df()`.

| Files (`dc_` / `conn_` / `exp_`) | Paradigm and roles | Strategy and options | Partitioning |
|---|---|---|---|
| `fl_fedavg_1d_3c_4s_5w` | federated · server `ws`, clients w1–w4 | FedAvg, 20 local steps, at least 3 clients | Dirichlet α 0.1 |
| `fl_hierarchical_1d_3c_4s_7w` | hierarchical · global `wg` ← aggregators `aggA`, `aggB` | FedAvgM; float16 delta uplink, float16 downlink | IID |
| `fl_gossip_ring_1d_2c_4s_4w` | gossip · peers p1–p4 on a ring | bfloat16 uplink | shards, 2 per source |
| `fl_fusion_1d_2c_3s_4w` | fusion · members m1–m3, fuser `f` | soft voting (`sum_prob`) | IID |

**Dataset path.** These files point at `/tmp/nerlnet/data/.../synthetic_norm/synthetic_full.csv`, an old prefix that Nerlnet maps to the data directory. Download the dataset (index 2), then choose the CSV in NerlWorld's Setup step (run-time override) or edit `csvFilePath` if it is not found.

**Prefer building your own?** NerlDesigner's [FL wizard](NerlDesigner#generate-a-federated-cluster-with-the-fl-wizard) generates a complete federated cluster from a recipe. The ideas behind the four paradigms are explained in [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

## Multi-device studies

These configurations were recorded on clusters of virtual machines (`10.0.0.x`). Reproducing them takes real effort: as many machines as devices, the same Nerlnet release on each, and open ports between them. If you only want to learn from them, reading the files and notebooks is a fine use. To reproduce them:

1. Install the same Nerlnet version on every machine and start Nerlnet on each one.
2. Run `nerlnet discover` on one of them. **What you'll see:** a table with one row per machine running Nerlnet, with its address and version.
3. Give each device of the DC file the address of one of your machines. NerlDesigner's **Hosts** toolbar button (the Discover Nerlnet hosts window) can do this for you (**Assign to**), and NerlWorld's Machines & network › **Discover & map** maps devices to hosts for a run without changing the file.
4. Run the experiment. NerlWorld can also start Nerlnet on the machines over SSH, see [NerlWorld](NerlWorld#execution-cluster-and-sessions).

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

**Folder:** [examples/tiles3_mnist_example/](https://github.com/leondavi/NErlNet/tree/master/examples/tiles3_mnist_example) · 13 devices · legacy tiles (`distributedSystemType` 7) · CNN

The original way of training on image tiles, kept working unchanged. The MNIST dataset is tiled offline into strips of 9 × 28 pixels, one source per tile, and 12 CNN workers in four groups (grouped by `distributedSystemToken`) train on them across 13 machines. The apiServer combines their predictions afterwards with tile-aware statistics (`experiment_flow.generate_stats_tiles()`). For new work, a fusion collaboration with a `tiles` section (see [Image tiles with prediction fusion](#image-tiles-with-prediction-fusion)) cuts the tiles at the source and fuses the predictions while the experiment runs.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-tiles3-mnist.webp" width="900" alt="NerlDesigner showing the 13-device legacy tiles example: device frames with routers r1 to r4 and many clients, sources and workers; the toolbar offers Convert legacy tiles to fusion with tiles"></p>

*Thirteen devices in NerlDesigner. Because this example uses the legacy tiles (distributedSystemType 7), the toolbar offers Convert legacy tiles → fusion with tiles.*

| | |
|---|---|
| Topology | 13 devices · 4 routers · 4 round-robin sources · 12 clients with one worker each |
| Model | reshape 1×9×28 → 2 convolution layers → 3 linear layers → log-softmax · Adam, `nll` |
| Phases | three training phases and one prediction phase, 500 batches per source piece |
| Note | the notebook selects JSON files by index and its dataset folder name predates the current Hugging Face list; check the CSV path |
| Notebook | `tiles_3_multiple_training.ipynb` |

## Research notebooks

These notebooks are kept for reference. They show the analysis API at work on clusters of virtual machines, select configurations from `inputJsonsFiles/` by index and contain the outputs of their original runs.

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

The best experiments usually start as a copy of a working one. Change one thing at a time, so that when a number moves you know why.

1. Copy an example folder, or open it in NerlWorld with **Use →**, which copies it into `~/NerlWorld`.
2. Open it in NerlDesigner and change the dataset (Experiment › Dataset), the model (Workers) and the topology (Cluster). Validation tells you what else must change, such as the model's input size or the phase row ranges.
3. Save, press **Run in NerlWorld**, and compare your runs on the Results › Compare step.

## Next steps

- [Quick Start](Quick-Start) — the single-machine example, step by step.
- [NerlWorld](NerlWorld) — run, monitor and compare.
- [NerlDesigner](NerlDesigner) — design your own experiment.
- [Image Tiles and Fusion](Image-Tiles-and-Fusion) — how tiled images and fused predictions work.
- [Router Policies](Router-Policies) — the ideas behind the ring example.
- [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files) — what each file in an example contains.
- [Python API](Python-API) — run examples from scripts and notebooks.
