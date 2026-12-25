# Glossary

You are reading a page and meet a word like "source piece", "fuser" or "ECMP". This page explains each Nerlnet term in a sentence or two, in plain words, and points to the page that covers it in depth. Keep it open in a tab while you read the rest of the wiki.

Terms are grouped by topic; within each group they are in alphabetical order. In examples, entities have readable names such as `router_1`, `source_1`, `client_1`, `worker_1` and `fed_server`.

**Jump to:** [The cluster](#the-cluster) · [Experiment files](#experiment-files) · [Data and training](#data-and-training) · [Images and tiles](#images-and-tiles) · [Collaboration and federated learning](#collaboration-and-federated-learning) · [Network and routing](#network-and-routing) · [Results](#results) · [Tools](#tools) · [Installation and runtime](#installation-and-runtime)

## The cluster

| Term | Meaning |
|---|---|
| **API endpoint** (`apiServer`) | The doorway through which you control an experiment. It is part of the main server: a Python process with its own port on the main server's device, used by NerlWorld, Jupyter and scripts. In the DC file it keeps its own `apiServer` section; NerlDesigner and NerlWorld draw it as a small satellite docked to the main server, and placing or moving one moves both. See [Nerlnet Design](Nerlnet-Design). |
| **ApiServer** | The Python class (`src_py/apiServer`) that drives a cluster from a script or notebook: validate, deploy, run phases, collect statistics, end sessions. See [Python API](Python-API). |
| **Client** | An entity that hosts one or more workers and handles their communication with the rest of the cluster. It keeps its workers in step through each phase. |
| **Cluster** | Everything one experiment deploys: the devices and all the entities they host. |
| **Device** | A machine (laptop, edge board, cloud VM) that runs Nerlnet and hosts entities. In the DC file a device has a name, an IPv4 address and a list of entities. |
| **Entity** | A Nerlnet component with its own name and port: the main server (with its API endpoint), routers, sources and clients. Every entity is an HTTP server. Workers live inside clients. |
| **Main server** (`mainServer`) | The orchestrator. It deploys the cluster from the DC file, tells sources and clients which phase to run, and gathers results and statistics. |
| **Router** | An entity that forwards messages between other entities. Routers are connected according to the connection map, and each one chooses the next hop of a message by its router policy. See [Router Policies](Router-Policies). |
| **Source** | An entity that streams data to workers in batches: from a CSV file shipped by the API endpoint, a synthetic stream, or a live sensor. See [Sensors and Data Sources](Sensors-and-Data-Sources). |
| **Worker** | The entity that holds a neural-network model and trains or predicts with it, using libtorch or ONNX Runtime. Several workers can share one model definition. See [Workers](Generic-Worker). |

## Experiment files

| Term | Meaning |
|---|---|
| **Connection map** (`conn_*.json`) | Which entity is connected to which router, plus optional per-link network emulation (`linksProperties`) and routing settings (`routing`: link costs, static routes). |
| **DC file** / **distributed config** (`dc_*.json`) | The devices and their entities, the ports, the workers each client hosts, the model definitions, cluster-wide settings and collaborations. |
| **Experiment flow** (`exp_*.json`) | The dataset, the phases, and which rows each source streams to which workers in each phase. |
| **JSON directories** | The folders where NerlDesigner, NerlWorld and the Python API look for experiment files: `<checkout>/inputJsonsFiles`, `~/.nerlnet/json`, and any you add (stored in `~/.nerlnet/settings.json`). |
| **`model_sha`** | The section of the DC file that holds model definitions under a key; each worker refers to one key, so workers can share a model. |
| **`nerlnetSettings`** | Cluster-wide settings in the DC file, such as the default `frequency` and `batchSize`, the transport and the routing settings (`routing`: TTL, route statistics, failover timing). |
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
| **Checkpoint** | A worker's saved model: `api.save_models()` writes it on the worker's device, `api.load_models()` or the train param `init_checkpoint` loads it. See [Python API](Python-API#saving-and-loading-models). |
| **Loss** | The training error a worker reports for each batch (the loss of its last mini-batch); NerlWorld and the Python API plot it per worker. |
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

## Images and tiles

| Term | Meaning |
|---|---|
| **CHW** | The pixel order Nerlnet expects in an image row: all of channel 0 (row by row), then channel 1, and so on. `image.reshape(-1)` of a `(C, H, W)` array gives it. |
| **Fuser** | The worker of a fusion collaboration that combines the members' predictions of each batch into one fused prediction. It holds a model but never trains, and it appears in the results like any other worker. |
| **`input_tensor_shape`** | A training parameter that tells a worker how to reshape each row before the forward pass, batch first, for example `[50, 1, 28, 28]` for 50 grey 28x28 images. |
| **Legacy tiles** (`distributedSystemType` 7) | The older way to tile images: the dataset is cut offline, one source per tile, and predictions are combined after the run (`StatsTiles`). Still supported. |
| **Tile** | One rectangular piece of an image. In a tiled fusion collaboration each member worker learns from one tile, and the source sends it only that piece. |
| **`tiles` section** | The part of a fusion collaboration that describes the image size, the grid of tiles, the overlap and which member takes which tile. See [Image Tiles and Fusion](Image-Tiles-and-Fusion). |

## Collaboration and federated learning

| Term | Meaning |
|---|---|
| **Aggregation strategy** | How a federated server combines client models: `fedavg`, `fedprox`, `fedavgm`, `fedadam`, `fedyogi`, `fedadagrad`, or the robust `median`, `trimmed_mean`, `krum`, `multi_krum`. |
| **Buffered aggregation** (FedBuff) | A federated round mode (`round.mode: "buffered"`, 1.7.4) in which no client waits: the server aggregates as soon as it holds updates from `buffer_size` clients, weighting each update by its staleness. See [Federated Learning Explained](Federated-Learning-Explained#nobody-waits-buffered-aggregation). |
| **Collaboration** | A group of workers that learn together, declared in the `collaborations` section of the DC file: a paradigm, roles, a strategy and options such as rounds, privacy and compression. |
| **Consensus distance** | For a gossip peer, how far its model is from the average of the neighbour models it mixed; 0 means it agrees with its neighbourhood. Reported for every mix (1.7.4). |
| **Differential privacy** | Adding calibrated noise (locally on clients or centrally on the server) so that model updates reveal less about individual samples. |
| **Federated learning** | Clients train on their own data and periodically send model updates to a server, which aggregates them into a global model and sends it back. The data never leaves the clients. See [Federated Learning Explained](Federated-Learning-Explained). |
| **FedProx** | FedAvg plus a proximal term that keeps each client's model close to the global model of the round. libtorch workers apply it on every optimizer update (since 1.7.2). |
| **Final consensus** | An optional last step of a gossip collaboration (`topology.final_consensus: "average"`, 1.7.4): the peers average until they agree within `consensus_tol`, then all adopt the same model. |
| **Fusion** | A paradigm where members train independently and a fuser combines their predictions of each batch. With a `tiles` section, each member sees only its tile of the image. |
| **Global accuracy** | The accuracy of the forward pass that gives a round's `global_loss`: each client's first batch on a new global model, before the optimizer step, averaged by samples (`global_accuracy`, 1.7.4). |
| **Gossip** | A serverless paradigm: peers periodically exchange models with their neighbours and mix them. |
| **Hierarchical** | A two-tier paradigm: clients report to edge aggregators, which report to a global server. See [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge). |
| **Non-IID data** | Data that is not spread evenly: each client sees a different mix of labels. Nerlnet can create such splits on purpose (`partitioning`: Dirichlet or shards) to study it. |
| **Round** | One cycle of federated learning: clients train locally for a number of batches, send updates, and receive the new global model. In buffered mode, each aggregation is reported as a round. |
| **Staleness** | In buffered aggregation, how many model versions passed between the model an update was computed on and the current one. Stale updates count less; updates older than `max_staleness` are dropped. |

## Network and routing

| Term | Meaning |
|---|---|
| **ECMP** (equal-cost multipath) | Router policy `"1"`: destinations are balanced over next hops of equal cost, with one fixed path per destination so ordering holds. See [Router Policies](Router-Policies). |
| **Failover** | A router switching the frames for a dead link to a loop-free alternate next hop, so traffic keeps flowing. |
| **Frame wire** / **legacy wire** | The two message formats between entities (`transport.wire`). Frames carry a TTL and can be failed over; legacy messages are the format of earlier releases. See [Transport Layer Explained](Transport-Layer-Explained). |
| **Link** | A connection between an entity and a router, or between two routers, as listed in the connection map. |
| **Link cost** | A number per directed link (`routing.linkCosts`) that routers minimise instead of the hop count, to prefer fast or cheap links. |
| **Link emulation** (`linksProperties`) | Per-link network conditions set in the connection map: latency, jitter, bandwidth, loss, queue limits and outage windows, to imitate real networks on a lab bench. |
| **Loop-free alternate** | A precomputed backup next hop whose paths to the destination never come back through the router; used by failover. |
| **Outage** | A time window during which an emulated link refuses every request (`linksProperties.<link>.outages`), to rehearse a link failure. |
| **QoS** | Router quality-of-service settings (`qos`): how a router shares its outgoing links between the traffic classes and which queued data it drops first under load. Control and federated messages are never dropped. |
| **Router policy** | How a router chooses the next hop: `"0"` shortest path (the default), `"1"` ECMP. |
| **Routing table** | The table each router builds from the connection map, giving the next hop towards every entity. NerlDesigner shows the predicted table in the router inspector. |
| **Static route** | A next hop pinned by hand for one destination on one router (`routing.staticRoutes`). |
| **Traffic class** | The kind of a message: control, federated (`fl`), data or bulk. The transport treats the classes differently for retries, ordering and priority (control first, bulk last). See [Transport Layer Explained](Transport-Layer-Explained). |
| **TTL** (time to live) | The hop limit a frame carries (`nerlnetSettings.routing.ttl`, default 16). Each forwarder lowers it by one and drops a frame that runs out. Validation checks it against the longest path, and since 1.7.4 also against the longest failover detour (warning). |

## Results

| Term | Meaning |
|---|---|
| **Accuracy** | The share of prediction samples a worker classified correctly, the same as scikit-learn's `accuracy_score`. |
| **Communication statistics** | Per-entity and per-link counters: messages and bytes sent and received, batches, drops, and router and route counters. |
| **Confusion matrix** | For each class, how many samples were predicted correctly or confused with other classes; the basis for per-class precision, recall and F1. |
| **Regression metrics** | For models that predict numbers: MSE, RMSE, MAE and R2 (`get_predict_regression_stats()`). |
| **Run folder** | Where NerlWorld keeps one run: the configs as sent, a reproducibility manifest, results, tables and figures. |

See [Statistics and Results](Statistics-and-Results).

## Tools

| Term | Meaning |
|---|---|
| **Discover hosts** / **Discover & map** | The panels of NerlDesigner and NerlWorld that find the Nerlnet machines on your LAN; NerlWorld maps each DC device to a discovered host for a run. |
| **NerlDesigner** | The desktop app for designing clusters, workers, collaborations and experiment flows, with live validation. See [NerlDesigner](NerlDesigner). |
| **New cluster wizard** | NerlDesigner's four-step wizard for a plain (non-federated) first cluster that passes validation as created (1.7.4). |
| **NerlWorld** | The desktop app for preparing, running, monitoring and comparing experiments, locally or over SSH. See [NerlWorld](NerlWorld). |
| **`nerlnet` command** | The command-line entry point: `install`, `doctor`, `status`, `upgrade`, `build`, `run`, `discover`, `test`, `jupyter`, `designer`, `world`, `uninstall`, `prune`, `env`, `migrate`. |
| **Remote controller** | NerlWorld running on your computer while the main server and its API endpoint run on another host reached over SSH (1.7.3). See [Remote Controller](Remote-Controller). |
| **Routes overlay** | A view in NerlDesigner that draws every entity's next hop towards one destination: solid next hops, dashed equal-cost candidates, dotted failover alternates. |
| **Sweep** / **variant** | In NerlWorld, a variant is a copy of the experiment with some settings changed (for example wire precision or federated strategy); a sweep runs several variants one after another so you can compare them. |

## Installation and runtime

| Term | Meaning |
|---|---|
| **Checkout** | Your clone of the Nerlnet repository; `NERLNET_HOME` points at it. The one-line install puts it in `~/NErlNet`. |
| **Daemon** | Nerlnet running in the background on a device: `nerlnet run daemon start`, `status`, `logs`, `stop`. |
| **Device IP** | The IPv4 address with which a device finds itself in the DC file: `--device-ip`, `NERLNET_DEVICE_IP`, or a prefix match in `config/subnets.nerlconfig`. |
| **Discovery** | Finding the Nerlnet devices of a LAN with `nerlnet discover`, `api.discover()` or the apps. Devices answer on UDP port 8484, to private addresses only. |
| **`doctor`** | `nerlnet doctor`: checks the installation and prints a fix for every problem. |
| **Guided setup** | What `./NerlnetInstall.sh` (and the one-line install) shows first: what it detected on your machine, a recommended set of backends and a short menu. |
| **Initiator** | The small HTTP server every running Nerlnet listens with on port 8484; it receives the experiment files, reports the device's status and ends sessions. |
| **NIF** | Native Implemented Function: the Erlang mechanism Nerlnet uses to call its C++ code (libtorch, ONNX Runtime, NerlTensor). See [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation). |
| **Prefix** | Where the installer puts its files; `~/.local` by default (`--prefix`, `NERLNET_PREFIX`). |
| **Run host** | On the main server's host, the process that owns a remote run. It is started detached from the SSH login, keeps every event in `events.ndjson`, and lets NerlWorld reattach after a dropped connection. |
| **Runtime directory** | A private folder for the transient files of a running cluster (received JSON files, uploaded models, results, logs): `~/.cache/nerlnet/run` on Linux, `~/Library/Caches/nerlnet/run` on macOS, or `NERLNET_RUNTIME_DIR`. |
| **Session** | One deployment of an experiment on the devices. Ending a session (NerlWorld's **End session**, `api.end_session()`, `POST /session/end`) tears the experiment down and leaves Nerlnet running, ready for the next one. |

## Next steps

- [Home](Home)
- [Nerlnet Design](Nerlnet-Design)
- [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained)
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files)
