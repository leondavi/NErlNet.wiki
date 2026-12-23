# NerlDesigner

**What you will learn:** how to design a complete Nerlnet experiment in NerlDesigner, the native desktop app for Nerlnet. You will build a cluster of devices, routers, sources, clients and workers on a canvas, generate a federated cluster with the FL wizard, design worker models (libtorch or ONNX Runtime), plan the experiment phases, emulate network conditions on links, validate everything and hand the project to [NerlWorld](NerlWorld) to run it. NerlDesigner reads and writes the same `dc_`, `conn_`, `exp_` and `worker_` JSON files as the rest of Nerlnet, so anything you design here also works from Python and Jupyter.

NerlDesigner is written in Rust (egui) and runs on Linux and macOS. Its source is in [src_rs/nerl_designer](https://github.com/leondavi/NErlNet/tree/master/src_rs/nerl_designer). It replaces the deprecated Python NerlPlanner (see [NerlPlanner (legacy)](NerlPlanner)).

![NerlDesigner: the single-machine example on the Cluster page](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nd-cluster.webp)

## Contents

1. [Install and launch](#1-install-and-launch)
2. [The window, projects and library folders](#2-the-window-projects-and-library-folders)
3. [Build the cluster on the canvas](#3-build-the-cluster-on-the-canvas)
4. [Generate a federated cluster with the FL wizard](#4-generate-a-federated-cluster-with-the-fl-wizard)
5. [Configuration: every field as a form](#5-configuration-every-field-as-a-form)
6. [Design worker models](#6-design-worker-models)
7. [Plan the experiment flow](#7-plan-the-experiment-flow)
8. [Emulate the network on each link](#8-emulate-the-network-on-each-link)
9. [Validate and save](#9-validate-and-save)
10. [Run in NerlWorld](#10-run-in-nerlworld)
11. [Keyboard shortcuts](#11-keyboard-shortcuts)

## 1. Install and launch

The Nerlnet installer builds NerlDesigner when a Rust toolchain is available, and adds a menu entry on Linux or an app bundle on macOS (see [Installation and Setup](Installation-and-Setup)).

Any of these commands opens NerlDesigner:

```bash
nerlnet designer examples/local_single_machine   # through the nerlnet command
nerldesigner [project_dir | file.json ...]       # the installed app (~/.local/bin)
./NerlDesigner.sh                                # from a checkout; rebuilds when the sources changed
nerldesigner exp_my.json --focus exp_my.json     # start on the page that matches the file
```

| Argument | What happens |
|---|---|
| a folder | opened as the project; the app starts on the Cluster page |
| a JSON file | imported into the current project |
| `--focus <file>` | picks the start page from the file prefix: `conn_` opens Cluster, `exp_` opens Experiment, `worker_` opens Workers |

**Installed apps.** Linux: `~/.local/share/applications/org.nerlnet.NerlDesigner.desktop`. macOS: `~/Applications/NerlDesigner.app`. The macOS app is ad-hoc signed; if Gatekeeper blocks a copied app, run:

```bash
xattr -dr com.apple.quarantine ~/Applications/NerlDesigner.app
```

**Building by hand.** `cd src_rs && cargo build --release` produces `src_rs/target/release/nerldesigner`. It needs Rust 1.85 or newer; Linux also needs `libxkbcommon`, the Wayland or X11 libraries and GTK 3 (for file dialogs). See [src_rs/README.md](https://github.com/leondavi/NErlNet/blob/master/src_rs/README.md).

**Coming from NerlPlanner?** `./NerlnetPlanner.sh` and `nerlnet planner` print a deprecation note and open NerlDesigner. See [NerlPlanner (legacy)](NerlPlanner) for the migration steps.

## 2. The window, projects and library folders

A **project** is a folder of Nerlnet JSON files. NerlDesigner uses one `dc_`, one `conn_` and one `exp_` file per folder (the first by name) plus every `worker_` file.

### Pages

The window is organised as **Design** pages followed by **Check & run** pages. Switch with `Cmd+1` to `Cmd+7` (Ctrl on Linux), the View menu or the page list on the left.

| # | Page | What you do there |
|---|---|---|
| 1 | Overview | project files, counts, issues, bundled examples, recent projects |
| 2 | Cluster | the visual cluster designer (devices, entities, router links, collaborations) |
| 3 | Configuration | every field of the distributed config as forms, with a JSON preview |
| 4 | Workers | worker models: libtorch, ONNX Runtime, legacy conversion, templates |
| 5 | Experiment | dataset, data split, phases, review |
| 6 | Validation | every check across all files, with an error/warning count bubble |
| 7 | Run | build and run Nerlnet, launch JupyterLab, probe ports, console |

### Parts of the Cluster page

- **Top bar** — the project name (a dot marks unsaved changes), undo/redo, **Save**, **Run in NerlWorld**, the validation badge and the theme button.
- **Cluster toolbar** — **Add**, **FL wizard**, **Link mode**, **Arrange**, **Fit**, **Place all on one device**, **Auto-link (star)**; **View** and **Export** on the right.
- **Device boxes** — each device with its IPv4; the entities placed on it live inside the box.
- **Router links** — the connection map, drawn between entities and routers.
- **Worker chips** — workers hosted by a client. Drag a chip onto another client to re-host it; double-click to edit its model.
- **Inspector** — the properties of the selection (device, entity, worker, link or collaboration).
- **Minimap and legend** — click or drag the minimap to move the view; the **LEGEND** pill shows the role colours.

### Opening and saving

1. **Open a project** with `Cmd+O` (File › **Open project folder…**), from File › **Open recent**, from a bundled example on the Overview page, or by dropping a folder on the window. Dropping JSON files imports them (File › **Import JSON files…**, `Cmd+I`).
2. **Start a new project** with `Cmd+N`. It begins as a single-machine cluster: device `pc1` at `127.0.0.1`, the main server on port 8081 with its API endpoint on 8082, client `c1` with worker `w1`, source `s1` and router `r1`.
3. **Save** with `Cmd+S`, or **Save to folder…** with `Shift+Cmd+S`. A project that was never saved asks for a folder (starting in `~/.nerlnet/json`).

![Overview page: project files, counts and bundled examples](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-overview.webp)

### The Library and library folders

The **Library** (`Cmd+L`, File › **Library…**) lists every Nerlnet file in your library folders. By default these are `<repo>/inputJsonsFiles` and `~/.nerlnet/json`. Add more folders on its **Library folders** tab. The list is stored in `~/.nerlnet/settings.json` (key `json_dirs`) and is shared with NerlWorld and the Python API server, so a folder you add here also appears in `api.showJsons()`.

### Command palette

`Cmd+K` opens a fuzzy search over pages and commands, including the FL wizard and Run in NerlWorld.

## 3. Build the cluster on the canvas

The Cluster page edits two files at once: the **distributed config** (devices and entities) and the **connection map** (router links). If the entity roles are new to you, read [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained) and the [Glossary](Glossary) first.

### Add devices and entities

1. Choose **Add › Device** to create `pcN`.
2. Select a device, then **Add › Router**, **Source**, **Client** or **Worker**. The new entity is placed on the selected device and gets the next free port. New entities are linked to the first router automatically.
3. `mainServer` and `apiServer` are reserved names and cannot be deleted.

**The main server and its API endpoint.** The API endpoint (`apiServer`, the address the Python ApiServer uses) is part of the main server. **New in 1.7.2:** the canvas shows it as an **API** pill docked under the Main Server node, and moving the main server to another device moves its API endpoint with it. The file format is unchanged: `apiServer` keeps its own section and port in the DC file, and the Python ApiServer still runs as its own process. A file that places the API endpoint on another device is kept as written; validation warns and offers **Move the API endpoint to the main server's device**.

### Arrange and move

- Drag an entity into another device box to move it there; drag a device by its header.
- **Arrange** lays the cluster out **By device** or **By topology** (columns by hop distance from the main server).
- **Fit** (`F`) frames everything.
- **Place all on one device** runs the whole cluster on the first device, which is handy for testing on one machine.

### Draw router links

Use any of these:

- `Shift`-drag between two entities;
- drag from the handle on an entity's right edge;
- turn on **Link mode** (`L`) and click two entities.

One end of every link must be a router. The API endpoint is part of the main server and needs no link of its own. **Auto-link (star)** replaces all links with one router connected to everything.

### Edit in the inspector

Select anything to edit it.

- **Entities** have a name, a port, a device and router links. Names must start with a lower-case letter, because they become Erlang atoms.
- **Sources** add a type (CSV file, synthetic stream, live sensor), a sending policy (broadcast, round robin, random), a rate and epochs. See [Sensors and Data Sources](Sensors-and-Data-Sources).
- **Routers** have a routing policy. NerlDesigner offers the default routing-table policy (`0`); the router policies of 1.7.2 (ECMP, link costs, static routes) are set in the JSON files, see [Router Policies](Router-Policies).
- An entity without a link shows "not linked — it cannot reach the main server".

### Device addresses, LAN scan and port conflicts

| Tool | Where | What it does |
|---|---|---|
| **This host** | device inspector | sets the device's IPv4 to the address of this machine (reads "no network" when only loopback is available). For a single-machine run keep `127.0.0.1`. |
| **Scan the LAN for hosts** | device inspector | pings a CIDR range (default: this machine's /24; /16 to /32 allowed, large ranges ask first) and offers "use for this device" for every host that answers |
| **Use free port** | device and entity inspectors | two entities on the same port of a device are flagged; one click moves the clashing entity to the next port no entity of the cluster uses |

Placeholder addresses such as `x.x.x.x` are accepted, but shown in amber and warned about until you set a real address.

![Device inspector: This host, port conflicts and LAN scan](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-this-host.webp)

![Entity inspector: one click moves a clashing entity to a free port](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-port-conflict.webp)

### Export the drawing

**Export › Graphviz DOT…** or **SVG image…** saves the cluster drawing for papers and slides.

## 4. Generate a federated cluster with the FL wizard

The **FL wizard** (Cluster toolbar, or the command palette) builds a complete, validated federated, hierarchical, gossip or fusion cluster in seven steps. For the ideas behind each paradigm see [Federated Learning Explained](Federated-Learning-Explained) and [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

| Step | Choices |
|---|---|
| 1. Paradigm | start from a recipe — **FedAvg · 4 clients**, **FedAdam · non-IID**, **Robust · median**, **DP-FedAvg**, **Hierarchical · edge → cloud**, **Gossip · ring**, **Fusion · ensemble** — or choose federated, hierarchical, gossip or fusion and name the collaboration |
| 2. Strategy | FedAvg, FedAvg with momentum, FedProx, FedAdam, FedYogi, FedAdagrad, coordinate-wise median, trimmed mean, Krum or Multi-Krum. Fusion uses soft or majority voting; gossip has no server strategy |
| 3. Topology | clients (1–64), workers per client, aggregators (hierarchical), devices (1–32) with the first device IP, star or two-level tree routers, and the first port; ports are handed out so none conflict |
| 4. Data | contiguous slices, IID shuffle, non-IID Dirichlet (α) or label shards; the CSV file, features and labels; an illustrative preview of the label mix per source |
| 5. Model | the model all members share |
| 6. Rounds & privacy | round, participation, privacy, compression and evaluation options |
| 7. Review | the per-file diff and validation; press **Apply to project** |

Applying replaces the DC, the connection map and the experiment of the project (standalone worker files are kept). Undo (`Cmd+Z`) brings the old project back.

**What the wizard creates:** devices `pc1…pcN`, router `r1` (plus one per extra device for a tree), a coordinator client `cs` hosting the server worker `ws` (`wg` for hierarchical, `wf` for fusion), clients `c1…cN` with their workers and sources `s1…sN`, one collaboration, and an experiment with a training and a prediction phase.

The collaboration is drawn as a hull around its members; select it to edit it in the inspector. You can also add collaborations by hand with **Add › Collaboration**. When a project still uses legacy distributed-system types, **Convert legacy FL → collaborations** appears in the toolbar.

![Result of the "FedAvg · 4 clients" recipe](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-fl-cluster.webp)

## 5. Configuration: every field as a form

The Configuration page shows the whole distributed config, section by section, with a filter box and a live JSON preview. The header holds the DC file name and links to the sections: **Cluster**, **Devices**, **Routers**, **Sources**, **Clients**, **Workers**, **Models**, **Collaborations**, **JSON**.

- **Cluster** sets the default sending rate (batches per second) and batch size for every source and worker.
- **Main Server** has its port and extra arguments, and an **API endpoint** section with the port and arguments of the Python ApiServer that talks to it (presented this way since 1.7.2).
- Every section has **+ Add**. Rows with a validation problem get a red or amber border and show the messages on hover.

Unknown keys in your files are preserved. For the meaning of every key, see [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files).

### Advanced cluster settings

Also available from the settings panel of the cluster inspector. All keys live under `nerlnetSettings`. Leave a field empty to use the default shown in grey; each field has a reset button ("Back to the default"), and the header counts changed and invalid fields.

| Group | Fields (default) |
|---|---|
| Workers | Worker batch timeout (120000 ms) |
| Transport | Wire format (legacy HTTP per message, or frames: chunked, with traffic classes) · Local fast path (off) · Largest chunk (1048576 bytes) · Requests in flight (2) · Random seed (0) |
| Queue limits per traffic class | Control (0) · Federated updates (64) · Data batches (256) · Bulk transfers (16) messages |
| Flow control | Credit-based flow control (off) · Initial credits (8) · Credit batch (4) · Credit wait (5000 ms) |
| Results | Results format (automatic, JSON, binary NRES v1) · Results chunk size (4194304 bytes) · Flush interval (2000 ms) |

What these knobs do is explained in [Transport Layer Explained](Transport-Layer-Explained) and [Statistics and Results](Statistics-and-Results).

![Advanced cluster settings](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-config-advanced.webp)

## 6. Design worker models

The Workers page designs the model each worker trains: a libtorch model from the layer designer or a TorchScript file, or an ONNX Runtime model. The full worker reference is in [Workers (Generic Worker)](Generic-Worker).

### Pick or create a model

1. The left panel lists **Cluster models** (grouped by model ID, with a libtorch, ONNX or legacy badge) and **Standalone worker files**.
2. Workers that share a model share one model ID. Edits apply to all of them by default ("apply edits to all N workers sharing this model").
3. **New model from template…** offers 26 templates. The 13 libtorch templates are: MLP classifier, CNN image classifier, LSTM forecaster, GRU sequence classifier, Transformer encoder classifier, Deep CNN (CIFAR-10), MobileNet-style depthwise CNN, 1-D CNN time series, Sensor transformer, LSTM sequence autoencoder, Autoencoder, Federated client and Federated server. The other 13 are legacy OpenNN templates, converted to libtorch when applied.
4. Choose the backend: **libtorch** (`infraType: torch`) or **ONNX Runtime** (`onnx`). Legacy OpenNN workers load with a badge and convert with **Convert to torch**.

### Edit a libtorch architecture

1. Set the input tensor shape (for example `50x5`).
2. Click or drag layers from the palette: Linear, Convolution, Pooling, Normalization, Dropout, Reshape, Embedding, Recurrent, Attention & Transformers, Activations.
3. Read the diagram: it shows the shape after every layer, parameter counts and a memory estimate.
4. Right-click a layer to insert, move, duplicate or remove it.
5. **</> Code view** shows the layer spec as text (the `torch_model_spec` DSL), for example `linear(in=5,out=32); relu(); linear(in=32,out=3)`.

![The libtorch layer designer with shape inference](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-workers.webp)

### Training, precision and devices

| Setting | Choices |
|---|---|
| Optimizer | SGD, Adam, AdamW, RMSprop, Adagrad, L-BFGS, Adamax, NAdam, RAdam, Adadelta, Lion |
| Learning-rate schedule | constant, step, multi-step, exponential, cosine annealing, cosine with warm restarts, one-cycle, reduce on plateau, linear warm-up; stepped every batch or every epoch, with a preview curve |
| Loss | MSE, L1, Smooth L1, Huber, cross-entropy, binary cross-entropy (with or without logits), negative log-likelihood, KL divergence |
| Precision (`model_dtype`) | Auto, Float32, Float16, BFloat16, "Match the incoming data" (`match_input`) |
| Compute device | Auto, CPU, CUDA GPU (0 / 1), Apple GPU (MPS) |
| Regularization | label smoothing, class weights, weight decay, gradient clipping, gradient accumulation, weight initialization |

How compute precision interacts with the wire precision is explained in [Quantization and Wire Precision](Quantization-and-Wire-Precision).

![Training tab: optimizer, schedule, loss, precision and device](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-training.webp)

### ONNX models and FP16 artifacts

- **Model file** — the ONNX model, an optional half-precision (FP16) ONNX model, a SHA-256 checksum (compute) and **Inspect model** (IR, producer, opset, inputs and outputs).
- **Training artifacts** (optional) — a directory with `training_model.onnx`, `eval_model.onnx`, `optimizer_model.onnx` and `checkpoint`, or explicit files. Without artifacts the worker is inference only: it skips training phases and only predicts.
- **Runtime** — execution provider (Auto, CPU, Apple CoreML, NVIDIA CUDA, NVIDIA TensorRT), graph optimization level, threads and model precision.
- **Export to ONNX…** converts a libtorch layer-spec model with `src_py/onnxTools/export_torch_to_onnx.py`.

## 7. Plan the experiment flow

The Experiment page has four steps, each with a status line in the step bar: **Dataset**, **Data split**, **Phases** and **Review**.

### Step 1: Dataset

- Experiment name and type (classification, regression, autoencoder, autoencoder classifier, forecasting, function approximation).
- Batch size, with **Use cluster value** when it differs from the DC.
- The CSV file (a relative path is resolved against the project folder), features and labels per sample, and the label column names.
- The first rows of the CSV are previewed. If the file is not on this computer, type the number of rows instead.

![Dataset step: the CSV is scanned and previewed](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-experiment.webp)

### Step 2: Data split (optional)

Split the rows of each phase between its sources: contiguous slices, IID shuffle, non-IID Dirichlet (α) or label shards, with a seed, for "training phases only" or "all phases".

### Step 3: Phases

1. Add training and prediction phases on the timeline; reorder or duplicate them.
2. Add **slices** to a phase: a source, the first row, the number of batches, the transmission precision (Float32 by default; also Float64, Int32, Int16, Float16, BFloat16, UInt8, Int8) and the target workers.
3. Connect sources to target workers in a matrix or on a canvas, with **Connect all**, **One source per client** or **Mirror previous phase**.
4. Check the **Dataset map**: one lane per phase that marks training rows reused for prediction (leakage), overlaps, rows past the end of the file and unused rows.

![Phases: slices per source, precision and target workers](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-experiment-phases.webp)

**Auto-plan…** builds a training and a prediction phase over consecutive, non-overlapping rows made of whole batches. Set the data rows, rows to skip, the training/prediction split (70/30, 80/20, 90/10 or a slider), which sources feed which workers and the precision; preview, then **Replace phases** (undo with `Cmd+Z`).

### Step 4: Review

Per-phase and per-worker tables (batches, samples, estimated time, bytes on the wire) and a list of clickable checks, or "Everything looks good — ready to run."

## 8. Emulate the network on each link

Select a router link on the canvas. The inspector edits the latency, bandwidth and loss that the Nerlnet runtime adds on that link, so you can study how a model behaves on a slow or lossy edge network without real hardware.

| Field | Unit | JSON key |
|---|---|---|
| Latency | ms | `latencyMs` |
| Jitter | ms | `jitterMs` |
| Bandwidth | kbit/s (0 = unlimited) | `bandwidthKbps` |
| Packet loss | % (0–100) | `lossPct` |
| Queue length | messages (0 = unlimited) | `queuePkts` |
| Lossy traffic | control · federated updates · data batches · bulk | `lossClasses` |

Choose **Both directions**, `a → b` or `b → a`. Empty fields inherit the defaults ("inherits N"); **Defaults for every link** edits the default entry. Everything is stored in the connection map under `linksProperties`, with keys `a<->b`, `a->b` or `default`. See [Transport Layer Explained](Transport-Layer-Explained).

![Network emulation for one link](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-link.webp)

## 9. Validate and save

All documents are checked together whenever the project changes:

- the **DC** (settings, ports, unique and reserved names, IPs and placeholders, placement, per-device port conflicts);
- **collaborations** (including whether members share an architecture);
- the **connection map** (every entity must reach the cluster graph);
- the **experiment** (batch size against the DC, whether the CSV exists, phases and slices);
- every **worker file**.

**Where problems appear:** the top-bar badge, the count bubble on Validation, row borders on Configuration, the Overview error list, Model checks on Workers, the Experiment step bar and Review.

**The Validation page** filters errors, warnings and notes. Each message names its document (DC, Links, Experiment, Worker file) and jumps to the element when clicked. With no issues it reads "Everything checks out — the project is ready to run."

**Saving.** `Cmd+S` writes every document into the project folder. The DC and experiment file names are edited in the Configuration and Experiment headers. File › **Export single file** writes one document. Edit › **Write _doc_ fields in worker JSON** controls whether documentation keys are written.

![Validation: a clean project](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-validation.webp)

## 10. Run in NerlWorld

1. Press **Run in NerlWorld** in the top bar (also in the File menu and the command palette). The project is saved first; a never-saved project asks for a folder.
2. NerlWorld opens the project folder as its workspace in a separate process, so closing NerlDesigner does not close it. Continue with the [NerlWorld](NerlWorld) guide.
3. **Edit while you run.** NerlWorld's Setup step has **Open in NerlDesigner**. After saving in NerlDesigner, press **Revert** in NerlWorld to reload the files.

**The Run page** offers the same building blocks without NerlWorld: the Nerlnet folder (**Detect**), **Build** (runs `NerlnetBuild.sh` in that folder), **Run Nerlnet** (`NerlnetRun.sh`), **Launch JupyterLab**, **Save project into inputJsonsFiles/**, a TCP probe of every entity port and a console for each started process.

## 11. Keyboard shortcuts

`Cmd` is `Ctrl` on Linux. `F1` shows the list in the app (also Help › **Keyboard shortcuts**).

| Keys | Action |
|---|---|
| `Cmd+N` · `Cmd+O` · `Cmd+I` | new project · open folder · import JSON |
| `Cmd+S` · `Shift+Cmd+S` | save · save to folder |
| `Cmd+Z` · `Shift+Cmd+Z` or `Cmd+Y` | undo · redo (up to 200 steps) |
| `Cmd+1` … `Cmd+7` | Overview, Cluster, Configuration, Workers, Experiment, Validation, Run |
| `Cmd+K` · `Cmd+L` | command palette · Library |
| `F1` | show or hide the shortcuts |

On the Cluster canvas (while the pointer is over the canvas and no text field has focus):

| Keys | Action |
|---|---|
| `L` | toggle link mode |
| `F` | fit the view |
| `Esc` | leave link mode, clear the selection |
| `Delete` / `Backspace` | delete the selection |
| `Shift` + drag | draw a router link |
| scroll or pinch · drag the background | zoom (20–250 %) · pan |

**Appearance.** The View menu has **Dark theme**, **Cluster minimap**, **Cluster legend**, **Reduce motion (no pulses / particles)** and a **UI scale** slider; these are remembered between sessions.

![NerlDesigner in the light theme](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-cluster-light.webp)

## Next steps

- [NerlWorld](NerlWorld) — run, monitor and compare the experiment you designed.
- [Examples](Examples) — open a ready-made project and change it.
- [Quick Start](Quick-Start) — your first experiment on one machine.
- [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files) — every key NerlDesigner edits.
- [Workers (Generic Worker)](Generic-Worker) — libtorch and ONNX Runtime workers in depth.
- [Federated Learning Explained](Federated-Learning-Explained) — what the FL wizard builds and why.
- Website guide: [NerlDesigner, step by step](https://leondavi.github.io/NErlNet/nerldesigner.html).
