# Nerlnet Design

You have run an experiment or two, and now you want to know what is actually happening underneath. Maybe a log line mentioned `clientStatem` or `nerlLinkSender`, or you are about to read the code. This page gives you a mental map of the system: which parts exist, what each one does, and how they talk to each other.

Nerlnet is built from three layers that each do one job well: an **Erlang/OTP communication layer** where every entity of the cluster is a small HTTP server, a **native C++ layer** that runs the neural networks (libtorch or ONNX Runtime) and handles tensors and sensors, and a **control layer** of Python and desktop apps from which you design, run and analyse experiments. If you are new to the vocabulary, the [Glossary](Glossary) and [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained) are good companions.

**What you will learn**

- The three layers and the languages behind them
- What each entity (main server, API endpoint, router, source, client, worker) does
- How entities talk to each other
- How a device organises its Erlang processes, and where the native code plugs in

---

## The big picture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-dark.svg">
  <img alt="Nerlnet architecture: NerlDesigner writes the dc, conn and exp JSON files. NerlWorld, the experiment runner, opens them, starts the devices locally or over SSH, discovers Nerlnet hosts on the LAN, monitors the cluster and compares results; it drives the main server through its API endpoint, as Jupyter notebooks can. In the cluster, four routers (router_1 to router_4) form a ring; sources and clients hang off the routers, and every message travels router to router, each hop chosen by the router policy. Inside each client, workers call through the NIF bridge into libtorch or ONNX Runtime; FedAvg clients exchange weights with the fed_server worker. Results and statistics flow back to the main server." src="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-light.svg" width="100%">
</picture>

*Dashed crimson: control (the main server orchestrates every entity). Solid teal: data batches (sources to routers to clients to workers). Dark: results (loss, predictions, statistics). Dotted teal: federated weight exchange. Gray: router links from the connection map. Data from `source_1` reaches `client_2` router to router, for example through `router_2` and `router_3`.*

| Layer | Language | Lives in | Responsibilities |
|---|---|---|---|
| Communication and orchestration | Erlang/OTP (Cowboy HTTP servers) | `src_erl/NerlnetApp` | Entities, routing, transport, phases, statistics, federated-learning protocols |
| Native compute | C++17 (Erlang NIFs) | `src_cpp` | libtorch and ONNX Runtime workers, the NerlTensor codec and tensor math, the source and sensor drivers |
| Control and tools | Python, Rust | `src_py`, `src_rs` | The `ApiServer` (Python API and Jupyter), NerlDesigner and NerlWorld desktop apps |

**Why Erlang?** Distributed ML on the edge is mostly a communication problem: many small devices, unreliable links, many concurrent streams. Erlang was built for exactly that. Its lightweight processes, supervision trees and "let it crash" error handling make each entity cheap, isolated and restartable.

**Why C++ for the models?** Because the numbers have to be fast. The heavy numerical work is handed to native libraries through NIFs (Native Implemented Functions, Erlang's way of calling C and C++). It runs on separate "dirty" schedulers, so a long training step never blocks the messages around it.

## Entities

A Nerlnet cluster is a set of **entities** placed on **devices** (machines identified by an IPv4 address). The distributed configuration file decides which entity runs where; see [Configuration Files](Network-and-Experiment-Configuration-Json-Files). Here is what each one spends its day doing.

### Main server

The orchestrator, like a conductor in front of an orchestra. There is exactly one per cluster. It receives commands from the API endpoint (send data to sources, set the phase on clients, start casting, collect statistics), drives every phase, gathers loss values, predictions and statistics from the entities and returns them to the API endpoint as compact NRES chunks. The main server must be reachable from every entity through the routers.

### API endpoint (apiServer)

The door between you and the cluster. It is the Python `ApiServer` process (in a script, a Jupyter notebook or behind NerlWorld) that runs on the main server's device and listens on the `apiServer` port of the DC file for results. Since 1.7.2, NerlDesigner and NerlWorld draw it as a small endpoint docked to the Main Server node, and moving one moves both; the file format and runtime are unchanged (the `ApiServer` still runs as its own Python process). See [Python API](Python-API).

### Router

Connects entities. Every message between two entities travels through routers along a path computed from the connection map. Each router picks the next hop by its policy: shortest path, or equal-cost multipath (ECMP), which spreads different destinations over parallel paths. Routers also honour link costs and static routes, prioritise traffic classes (QoS) and fail over around dead links. All of this runs in the runtime since 1.7.2. See [Router Policies](Router-Policies).

### Source

Feeds data, like a dealer at a card table. A source streams batches (NerlTensors) to its target workers at a configured frequency, with a policy that decides which worker gets each batch (casting to all, round robin, or random). Sources either receive their piece of a CSV dataset from the API endpoint, generate a synthetic stream, or take live data from sensors (cameras, robots, any program) through drivers. For members of a tiled fusion collaboration, the source cuts each image and sends every member only its tile. It is a state machine with two states, `idle` and `castingData`. See [Sensors and Data Sources](Sensors-and-Data-Sources).

### Client

The host of workers, like a landlord who passes on the mail. A client is an HTTP server that hosts one or more workers, receives their batches, forwards their results and messages, and keeps them in step with the phase the main server announces. Its state machine (`idle`, `training`, `waitforWorkers`, predict) makes sure every worker is ready before it acknowledges a phase change. Clients also report performance statistics of their Nerlnet VM (CPU, memory, train and predict time).

### Worker

The learner, the reason everything else exists. A worker owns one neural network on a native backend (libtorch or ONNX Runtime) and trains or predicts on every batch it receives. It is a state machine (`idle`, `train`, `predict`, `wait`, `fl_sync`) whose distributed behaviour (plain worker, federated client or server, gossip peer, fusion member or fuser) is plugged in as a controller. See [Workers](Generic-Worker).

The states of the source, client, worker and main server, and what moves them from one state to the next, are drawn on [State Machines](State-Machines).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerlnet-design-1-dark.png">
  <img src="images/figures/nerlnet-design-1-light.png" alt="Control: the API endpoint (Python ApiServer). Cluster: mainServer and source_1 connected to router_1, router_1 to router_2, router_2 to client_1, which hosts worker_1 and worker_2.">
</picture>

*Entities and how they connect; every link works in both directions.*

## How entities communicate

- **Every entity is an HTTP server** (Cowboy) with its own port. Messages are HTTP requests; each entity exposes the routes it handles (for example a client handles `/batch`, `/clientTraining`, `/clientPredict`, `/statistics`; a source handles `/updateCSV`, `/startCasting`, `/stopCasting`, `/pushSamples`).
- **Entities hand messages to the transport**, which picks the next hop by the router policy, queues the message on the link to that neighbour and returns at once. One sender process per directed link owns a keep-alive connection and four queues, one per traffic class: `control`, `fl` (federated learning), `data` and `bulk`, served by weighted round robin.
- **Two wire formats.** The `frame` wire, the default since 1.7.2, sends binary NerlFrames on `/nerlFrame`: messages are coalesced, large ones are chunked, and any entity can forward them. The `legacy` wire (`nerlnetSettings.transport.wire: "legacy"`) sends one HTTP request per message; use it for clusters that include devices older than 1.7. The legacy wire is the default; messages to the API endpoint always use it.
- **Guarantees.** Messages to the same destination keep their order on every link, retries never reorder, control and fl messages are never dropped, and data queues apply back-pressure. Optional credit-based flow control lets clients slow sources down.
- **Network emulation.** Links can be given latency, jitter, bandwidth, loss, queue limits and outage windows in the connection map, so the network itself becomes an experimental variable.
- **Robust by default.** Since 1.7.2, a malformed or unexpected message is counted and dropped instead of crashing the entity that received it, and every request gets an answer, so no caller is left waiting.
- **Fast.** The 1.7.2 transport work roughly quadrupled throughput on the project's flood benchmark (details below).
- **Same-device shortcut.** With `localFastPath` on, entities on the same device can exchange messages without HTTP.

<details>
<summary><b>The 1.7.2 transport performance numbers</b></summary>

A backed-up link now checks a held request in constant time (from about 5,800 to 112 reductions per message), parses HTTP responses in process, and lets legacy routers forward a message body without decoding it (from 131,500 to 372 reductions for a 4 MiB message). On the flood benchmark, throughput went from 66k to 287k messages per second and the control-message p99 latency from 18 to 5 ms. A reduction is Erlang's unit of work, so fewer reductions means less CPU per message.

</details>

The friendly explanation, with diagrams, is [Transport Layer Explained](Transport-Layer-Explained).

## Process model on a device

Each device runs one Erlang VM with the `nerlnetApp` application (started by `NerlnetRun.sh` / `nerlnet run`). Inside it, processes are arranged in a supervision tree: each supervisor watches the processes below it and restarts them if they fail. You only need this picture when you read logs or code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerlnet-design-2-dark.png">
  <img src="images/figures/nerlnet-design-2-light.png" alt="Supervision tree: nerlnetApp_sup (rest_for_one) over nerlTransportSup, nerlnetEntitiesSup, nerlnetInitiator and nerlDiscovery; the transport supervises the link registry, the frame reassembler and one nerlLinkSender per link; the entities supervisor runs mainGenserver, routerGenserver, sourceStatem and clientStatem, and each client starts its workerGeneric processes.">
</picture>

*The processes of one device and who supervises whom.*

- **`nerlnetInitiator`** owns port 8484 and the device's lifecycle: `waiting_init` until a deployment arrives on `POST /sendJsons`, then `deploying`, `running`, and back. It also serves `GET /status`, `POST /reset` and, since 1.7.2, the session endpoints (`GET /session`, `POST /session/end`): ending a session tears the experiment down while the VM and the initiator keep running, so the next experiment needs no restart.
- **Deployment** (`nerlnetDeploy`): parse the DC and conn files into the `nerlnet_data` table, validate and configure the transport (links, link emulation, the routing tables of every router's policy), start every entity of this device with its Cowboy listener, and on the main server's device forward the files to the other devices and wait until every device reports ready.
- **`nerlDiscovery`** (new in 1.7.2) answers LAN discovery requests (`nerlnet discover`, `ApiServer.discover()`, the Discover panels of the apps) on UDP port 8484: host name, addresses, version, state, session and backends. It answers private addresses only, is rate limited, and reveals no paths, user names or data.
- **`nerlTransportSup`** supervises the link senders that every entity uses.
- **Entity processes** are `gen_server` / `gen_statem` processes. A worker's train and predict calls go through small *negotiator* processes that call the native code, so the worker stays responsive while a batch trains.

## The native layer

Native code is loaded as Erlang NIF libraries from the build directory (`build/release` by default):

| Library | Erlang module | Purpose |
|---|---|---|
| `libnerlnet_torch.so` | `nerlTorchNIF` | libtorch workers: layer-spec DSL or TorchScript models, training, prediction, weights exchange; CPU, CUDA, Apple MPS |
| `libnerlnet_onnx.so` | `nerlOnnxNIF` | ONNX Runtime workers: CPU, CoreML, CUDA / TensorRT; on-device training with training builds |
| `libnerltensor_nif.so` | `nerlTensorNIF` | NerlTensor encoding, quantization (float16, bfloat16, int8), aggregation and compression kernels for federated learning |
| `libsource_nif.so` | `sourceNIF` | CSV parsing into batches and the live sensor drivers (TCP, UDP, HTTP push, plugin, camera, synthetic, CSV replay) |

Every NIF that does real work runs on a dirty scheduler, and every NIF body is wrapped in an exception barrier: bad input raises `badarg`, everything else returns `{error, Message}`, and the VM never crashes. Details in [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation).

## The control layer

- **Python `ApiServer`** (`src_py/apiServer`): loads the three JSON files, validates them, sends them to the devices, ships data to sources, runs phases and returns `Stats` objects with loss curves, confusion matrices, communication and performance statistics. Usable from scripts and Jupyter (`nerlnet jupyter`). See [Python API](Python-API).
- **NerlDesigner** (Rust, `src_rs/nerl_designer`): designs clusters, workers, connection maps, experiment flows and collaborations visually, with live validation, router inspector and routes overlay, and a Discover hosts panel. See [NerlDesigner](NerlDesigner).
- **NerlWorld** (Rust, `src_rs/nerl_world`): prepares and runs experiments locally or over SSH, discovers hosts, manages sessions, monitors runs live (with live traffic and router statistics on the network map) and compares results. It drives the cluster through a Python bridge (`src_py/nerlWorldBridge`). See [NerlWorld](NerlWorld).
- Both apps share `nerl_model` (the data model, validation and the routing engine, which mirrors the Erlang one) and `nerl_theme` (the look: entities as half-transparent spheres connected by tubes).
- **Autogenerated definitions** (`src_py/autogen`): the single source of truth for the JSON keys and codes (source policies and types, router policies, worker codes, collaboration enums), exported to Erlang headers (`*_ag.hrl`) and C++ headers.

## Design principles

- **Same files, any scale.** The experiment that runs on `127.0.0.1` runs on a lab of devices by changing the IP addresses in the DC file.
- **Communication is measurable.** Every entity counts messages and bytes; every link reports its own statistics; links can be emulated.
- **Never block, never crash.** Native compute runs on dirty schedulers behind exception barriers; workers have a batch timeout (`workerBatchTimeoutMs`) and fall back to a degraded mode instead of waiting forever.
- **Per user, no root.** Everything installs into the user's home; transient files live in a private runtime directory.

## Legacy / migration

Pages written before 1.7 described an OpenNN bridge and the NerlMonitor app. Both are gone: OpenNN was removed in 1.7.0 (legacy worker definitions are converted to libtorch automatically), and NerlWorld replaces NerlMonitor. To design clusters, use [NerlDesigner](NerlDesigner).

## Next steps

- [Nerlnet App Flow](Nerlnet-App-Flow): the lifecycle of an experiment, step by step
- [State Machines](State-Machines): the entity and worker state machines as figures
- [Workers](Generic-Worker): the worker state machine and backends
- [Transport Layer Explained](Transport-Layer-Explained)
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation)
- [Development and Contributing](Development-and-Contributing): code layout and tests
