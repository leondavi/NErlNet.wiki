# Glossary

Nerlnet uses a small vocabulary of its own on top of the usual machine learning and networking terms. This page explains each term in a sentence or two and points to the page that covers it in depth. Terms are grouped by topic; within each group they are in alphabetical order.

**Jump to:** [The cluster](#the-cluster) · [Experiment files](#experiment-files) · [Data and training](#data-and-training) · [Collaboration and federated learning](#collaboration-and-federated-learning) · [Network and transport](#network-and-transport) · [Tools](#tools) · [Installation and runtime](#installation-and-runtime)

## The cluster

| Term | Meaning |
|---|---|
| **API endpoint** (`apiServer`) | The doorway through which you control an experiment. It is part of the main server: a Python process with its own port on the main server's device, used by NerlWorld, Jupyter and scripts. In the DC file it keeps its own `apiServer` section. **New in 1.7.2:** NerlDesigner and NerlWorld draw it as one node together with the main server. See [Nerlnet Design](Nerlnet-Design). |
| **ApiServer** | The Python class (`src_py/apiServer`) that drives a cluster from a script or notebook: deploy, run phases, collect statistics. See [Python API](Python-API). |
| **Client** | An entity that hosts one or more workers and handles their communication with the rest of the cluster. It keeps its workers in step through each phase. |
| **Cluster** | Everything one experiment deploys: the devices and all the entities they host. |
| **Device** | A machine (laptop, edge board, cloud VM) that runs Nerlnet and hosts entities. In the DC file a device has a name, an IPv4 address and a list of entities. |
| **Entity** | A Nerlnet component with its own name and port: the main server (with its API endpoint), routers, sources and clients. Every entity is an HTTP server. Workers live inside clients. |
| **Main server** (`mainServer`) | The orchestrator. It deploys the cluster from the DC file, tells sources and clients which phase to run, and gathers results and statistics. |
| **Router** | An entity that forwards messages between other entities. Routers are connected according to the connection map and compute routes over that graph. See [Transport Layer Explained](Transport-Layer-Explained). |
| **Source** | An entity that streams data to workers in batches: from a CSV file shipped by the API endpoint, a synthetic stream, or a live sensor. See [Sensors and Data Sources](Sensors-and-Data-Sources). |
| **Worker** | The entity that holds a neural-network model and trains or predicts with it, using libtorch or ONNX Runtime. Several workers can share one model definition. See [Workers](Generic-Worker). |

## Experiment files

| Term | Meaning |
|---|---|
| **Connection map** (`conn_*.json`) | Which entity is connected to which router, and optionally per-link network emulation (`linksProperties`). **New in 1.7.2:** also routing settings (link costs, static routes). |
| **DC file** / **distributed config** (`dc_*.json`) | The devices and their entities, the ports, the workers each client hosts, the model definitions, cluster-wide settings and collaborations. |
| **Experiment flow** (`exp_*.json`) | The dataset, the phases, and which rows each source streams to which workers in each phase. |
| **JSON directories** | The folders where NerlDesigner, NerlWorld and the Python API look for experiment files: `<checkout>/inputJsonsFiles`, `~/.nerlnet/json`, and any you add (stored in `~/.nerlnet/settings.json`). |
| **`model_sha`** | The section of the DC file that holds model definitions under a key; each worker refers to one key, so workers can share a model. |
| **`nerlnetSettings`** | Cluster-wide settings in the DC file, such as the default `frequency` and `batchSize`. |
| **Source piece** | One entry of a phase in the experiment flow: a source, its starting row, the number of batches, the target workers and the wire type. |

All three files are documented key by key in [Configuration Files](Network-and-Experiment-Configuration-Json-Files).

## Data and training

| Term | Meaning |
|---|---|
| **Batch** | A group of samples (rows) sent and processed together; `batchSize` sets how many. Sources send data one batch at a time. |
| **Casting** | A source streaming its batches during a phase; the main server tells sources to start casting. |
| **Epoch** | One pass over a source's data. A CSV source's `epochs` sets how many times it repeats its data in a training phase. |
| **Frequency** | How many batches per second a source sends. |
| **`infraType`** | The worker backend of a model definition: `torch` (libtorch) or `onnx` (ONNX Runtime). |
| **libtorch** | The C++ library behind PyTorch; one of the two worker backends. |
| **Loss** | The training error a worker reports for each batch; NerlWorld and the Python API plot it per worker. |
| **`model_dtype`** | A training parameter that decides the precision of a worker's model parameters relative to the incoming data (for example `float32`, `float16`, `match_input`). See [Quantization and Wire Precision](Quantization-and-Wire-Precision). |
| **NerlTensor** | Nerlnet's compact binary tensor format for batches, predictions and model weights, in `float32`, `float16`, `bfloat16`, `uint8` or `int8`. See [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation). |
| **ONNX Runtime** | A runtime for models in the ONNX format; the second worker backend. Training builds also train on the device. |
| **Phase** | One stage of an experiment: a **training** phase (workers learn from batches) or a **prediction** phase (workers predict on batches, usually held-out rows). Phases run in the order of the experiment flow. |
| **Source policy** | How a source distributes its batches among its target workers: `0` broadcast (every batch to every worker), `1` round robin (batches take turns), `2` random (a random worker per batch). |
| **Source type** | Where a source's data comes from: `0` CSV (shipped by the API endpoint), `1` synthetic stream, `2` live sensor (TCP, UDP, HTTP push, C plugin or camera). |
| **`torch_model_spec`** | A one-line description of a libtorch model in Nerlnet's layer DSL, for example `linear(in=5,out=32); relu(); linear(in=32,out=3)`. NerlDesigner's layer designer writes it for you. |
| **TorchScript** | A saved PyTorch model file (`.pt`) that a libtorch worker can load instead of a `torch_model_spec`. |
| **Train params** (`train_params`) | A model's training settings: optimizer, loss, learning rate, batch size, input and label shapes, device, seed and more. |
| **Wire type** / **wire precision** (`nerltensorType`) | The number format a source uses to send a batch, for example `float` or `float16`. Lower precision means fewer bytes on the network. |

## Collaboration and federated learning

| Term | Meaning |
|---|---|
| **Aggregation strategy** | How a federated server combines client models: `fedavg`, `fedprox`, `fedavgm`, `fedadam`, `fedyogi`, `fedadagrad`, or the robust `median`, `trimmed_mean`, `krum`, `multi_krum`. |
| **Collaboration** | A group of workers that learn together, declared in the `collaborations` section of the DC file: a paradigm, roles, a strategy and options such as rounds, privacy and compression. |
| **Differential privacy** | Adding calibrated noise (locally on clients or centrally on the server) so that model updates reveal less about individual samples. |
| **Federated learning** | Clients train on their own data and periodically send model updates to a server, which aggregates them into a global model and sends it back. The data never leaves the clients. See [Federated Learning Explained](Federated-Learning-Explained). |
| **Fusion** | A paradigm where members train independently and a fuser combines their predictions of each batch. |
| **Gossip** | A serverless paradigm: peers periodically exchange models with their neighbours and mix them. |
| **Hierarchical** | A two-tier paradigm: clients report to edge aggregators, which report to a global server. See [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge). |
| **Non-IID data** | Data that is not spread evenly: each client sees a different mix of labels. Nerlnet can create such splits on purpose (`partitioning`: Dirichlet or shards) to study it. |
| **Round** | One cycle of federated learning: clients train locally for a number of batches, send updates, and receive the new global model. |

## Network and transport

| Term | Meaning |
|---|---|
| **ECMP** (equal-cost multipath) | **New in 1.7.2.** Router policy `"1"`: destinations are balanced over next hops of equal cost, with one fixed path per destination so ordering holds. See [Router Policies](Router-Policies). |
| **Failover** | **New in 1.7.2.** Routers switching to a loop-free alternate next hop when a link goes down. |
| **Link** | A connection between an entity and a router, or between two routers, as listed in the connection map. |
| **Link emulation** (`linksProperties`) | Per-link network conditions set in the connection map: latency, jitter, bandwidth, loss and queue limits, to imitate real networks on a lab bench. |
| **QoS** | **New in 1.7.2.** Router quality-of-service settings (`qos`): how a router shares its outgoing links between the traffic classes and which queued data it drops first under load. Control and federated messages are never dropped. |
| **Router policy** | How a router chooses the next hop: `"0"` shortest path from the routing table; **New in 1.7.2:** `"1"` ECMP. |
| **Routing table** | The table each router builds from the connection map, giving the next hop towards every entity. |
| **Traffic class** | The kind of a message: control, federated (`fl`), data or bulk. The transport treats the classes differently for retries, ordering and priority (control first, bulk last). See [Transport Layer Explained](Transport-Layer-Explained). |

## Tools

| Term | Meaning |
|---|---|
| **NerlDesigner** | The desktop app for designing clusters, workers, collaborations and experiment flows, with live validation. See [NerlDesigner](NerlDesigner). |
| **NerlWorld** | The desktop app for preparing, running, monitoring and comparing experiments, locally or over SSH. See [NerlWorld](NerlWorld). |
| **`nerlnet` command** | The command-line entry point: `install`, `doctor`, `status`, `upgrade`, `uninstall`, `prune`, plus `run`, `build`, `test`, `designer`, `world`, `jupyter`. **New in 1.7.2:** `discover`. |
| **NerlPlanner** | The former Python planner, now deprecated; `./NerlnetPlanner.sh` opens NerlDesigner. See [NerlPlanner](NerlPlanner). |
| **Sweep** / **variant** | In NerlWorld, a variant is a copy of the experiment with some settings changed (for example wire precision or federated strategy); a sweep runs several variants one after another so you can compare them. |

## Installation and runtime

| Term | Meaning |
|---|---|
| **Checkout** | Your clone of the Nerlnet repository; `NERLNET_HOME` points at it. |
| **Daemon** | Nerlnet running in the background on a device: `nerlnet run daemon start`, `status`, `logs`, `stop`. |
| **Device IP** | The IPv4 address with which a device finds itself in the DC file: `--device-ip`, `NERLNET_DEVICE_IP`, or a prefix match in `config/subnets.nerlconfig`. |
| **Discovery** | **New in 1.7.2.** Finding the Nerlnet devices of a LAN with `nerlnet discover` or `api.discover()`. |
| **`doctor`** | `nerlnet doctor`: checks the installation and prints a fix for every problem. |
| **Initiator** | The small HTTP server every running Nerlnet listens with on port 8484; it receives the experiment files and reports the device's status. |
| **NIF** | Native Implemented Function: the Erlang mechanism Nerlnet uses to call its C++ code (libtorch, ONNX Runtime, NerlTensor). See [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation). |
| **Prefix** | Where the installer puts its files; `~/.local` by default (`--prefix`, `NERLNET_PREFIX`). |
| **Runtime directory** | A private folder for the transient files of a running cluster (received JSON files, uploaded models, results, logs): `~/.cache/nerlnet/run` on Linux, `~/Library/Caches/nerlnet/run` on macOS, or `NERLNET_RUNTIME_DIR`. |
| **Session** | **New in 1.7.2.** One deployment of an experiment on the devices. Ending a session (`api.end_session()`, `POST /session/end`) gets the devices ready for the next experiment without restarting Nerlnet. |

## See also

- [Home](Home)
- [Nerlnet Design](Nerlnet-Design)
- [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained)
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files)
