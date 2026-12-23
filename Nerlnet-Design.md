# Nerlnet Design

Nerlnet is built from three layers that each do one job well: an **Erlang/OTP communication layer** where every entity of the cluster is a small HTTP server, a **native C++ layer** that runs the neural networks (libtorch or ONNX Runtime) and handles tensors and sensors, and a **control layer** of Python and desktop apps from which you design, run and analyse experiments. This page describes the components, how they are wired, and how the Erlang processes are organised on each device. If you are new to the vocabulary, the [Glossary](Glossary) and [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained) are good companions.

**What you will learn**

- The three layers and the languages behind them
- What each entity (main server, API endpoint, router, source, client, worker) does
- How entities talk to each other
- How a device organises its Erlang processes, and where the native code plugs in

---

## The big picture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-dark.svg">
  <img alt="Nerlnet architecture: NerlDesigner writes the dc, conn and exp JSON files; NerlWorld or Jupyter talks to the main server through its API endpoint. In the cluster, sources stream NerlTensor batches through routers to clients, whose workers (libtorch or ONNX Runtime) train and predict. Results and statistics flow back to the main server." src="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-light.svg" width="100%">
</picture>

*Dashed crimson: control (the main server orchestrates every entity). Solid teal: data batches (sources to routers to clients to workers). Dark: results (loss, predictions, statistics). Dotted teal: federated weight exchange. Gray: router links from the connection map.*

| Layer | Language | Lives in | Responsibilities |
|---|---|---|---|
| Communication and orchestration | Erlang/OTP (Cowboy HTTP servers) | `src_erl/NerlnetApp` | Entities, routing, transport, phases, statistics, federated-learning protocols |
| Native compute | C++17 (Erlang NIFs) | `src_cpp` | libtorch and ONNX Runtime workers, the NerlTensor codec and tensor math, the source and sensor drivers |
| Control and tools | Python, Rust | `src_py`, `src_rs` | The `ApiServer` (Python API and Jupyter), NerlDesigner and NerlWorld desktop apps |

Why Erlang? Distributed ML on the edge is mostly a communication problem: many small devices, unreliable links, many concurrent streams. Erlang's lightweight processes, supervision trees and "let it crash" error handling make each entity cheap, isolated and restartable. The heavy numerical work is delegated to native libraries through NIFs, where it runs on dirty schedulers so it never blocks the communication layer.

## Entities

A Nerlnet cluster is a set of **entities** placed on **devices** (machines identified by an IPv4 address). The distributed configuration file decides which entity runs where; see [Configuration Files](Network-and-Experiment-Configuration-Json-Files).

### Main server

The orchestrator. There is exactly one per cluster. It receives commands from the API endpoint (send data to sources, set the phase on clients, start casting, collect statistics), drives every phase, gathers loss values, predictions and statistics from the entities and returns them to the API endpoint as compact NRES chunks. The main server must be reachable from every entity through the routers.

### API endpoint (apiServer)

The door between you and the cluster. It is the Python `ApiServer` process (in a script, a Jupyter notebook or behind NerlWorld) that runs on the main server's device and listens on the `apiServer` port of the DC file for results. In NerlDesigner and NerlWorld it is drawn as part of the Main Server node (**New in 1.7.2**: the API endpoint is presented as part of the main server; the file format and runtime are unchanged). See [Python API](Python-API).

### Router

Connects entities. Every message between two entities travels through routers along a path computed from the connection map. Routers can choose between policies (shortest path, and **New in 1.7.2** ECMP), honour link costs and static routes, prioritise traffic classes and fail over around dead links. See [Router Policies](Router-Policies).

### Source

Feeds data. A source streams batches (NerlTensors) to its target workers at a configured frequency, with a policy that decides which worker gets each batch (casting to all, round robin, or random). Sources either receive their piece of a CSV dataset from the API endpoint, generate a synthetic stream, or take live data from sensors (cameras, robots, any program) through drivers. It is a state machine with two states, `idle` and `castingData`. See [Sensors and Data Sources](Sensors-and-Data-Sources).

### Client

The envelope of workers. A client is an HTTP server that hosts one or more workers, receives their batches, forwards their results and messages, and keeps them in step with the phase the main server announces. Its state machine (`idle`, `training`, `waitforWorkers`, predict) makes sure every worker is ready before it acknowledges a phase change. Clients also report per-VM performance statistics (CPU, memory, train and predict time).

### Worker

The model on the edge. A worker owns one neural network on a native backend (libtorch or ONNX Runtime) and trains or predicts on every batch it receives. It is a state machine (`idle`, `train`, `predict`, `wait`, `fl_sync`) whose distributed behaviour (plain worker, federated client or server, gossip peer, fusion member) is plugged in as a controller. See [Workers](Generic-Worker).

```mermaid
flowchart LR
  subgraph Control
    API["API endpoint<br/>(Python ApiServer)"]
  end
  subgraph Cluster
    MS["Main server"]
    R1["Router r1"]
    R2["Router r2"]
    S1["Source s1"]
    C1["Client c1"]
    W1["Worker w1"]
    W2["Worker w2"]
  end
  API <--> MS
  MS <--> R1
  S1 <--> R1
  R1 <--> R2
  R2 <--> C1
  C1 --- W1
  C1 --- W2
```

## How entities communicate

- **Every entity is an HTTP server** (Cowboy) with its own port. Messages are HTTP requests; each entity exposes the routes it handles (for example a client handles `/batch`, `/clientTraining`, `/clientPredict`, `/statistics`; a source handles `/updateCSV`, `/startCasting`, `/stopCasting`, `/pushSamples`).
- **Entities hand messages to the transport**, which picks the next hop on the path, queues the message on the link to that neighbour and returns at once. One sender process per directed link owns a keep-alive connection and four queues, one per traffic class: `control`, `fl` (federated learning), `data` and `bulk`, served by weighted round robin.
- **Two wire formats.** The `legacy` wire sends one HTTP request per message. The `frame` wire (`nerlnetSettings.transport.wire: "frame"`) sends binary NerlFrames on `/nerlFrame`: messages are coalesced, large ones are chunked, and any entity can forward them. The legacy wire is the default; messages to the API endpoint always use it.
- **Guarantees.** Messages to the same destination keep their order on every link, retries never reorder, control and fl messages are never dropped, and data queues apply back-pressure. Optional credit-based flow control lets clients slow sources down.
- **Network emulation.** Links can be given latency, jitter, bandwidth, loss, queue limits and (**New in 1.7.2**) outage windows in the connection map, so the network itself becomes an experimental variable.
- **Same-device shortcut.** With `localFastPath` on, entities on the same device can exchange messages without HTTP.

The friendly explanation, with diagrams, is [Transport Layer Explained](Transport-Layer-Explained).

## Process model on a device

Each device runs one Erlang VM with the `nerlnetApp` application (started by `NerlnetRun.sh` / `nerlnet run`). Its supervision tree:

```mermaid
flowchart TD
  SUP["nerlnetApp_sup"] --> TS["nerlTransportSup<br/>link senders"]
  SUP --> ES["nerlnetEntitiesSup<br/>entities of the deployment"]
  SUP --> INIT["nerlnetInitiator<br/>HTTP port 8484, deployment lifecycle"]
  SUP --> DISC["nerlDiscovery<br/>UDP 8484 responder (1.7.2)"]
  ES --> MSP["mainGenserver"]
  ES --> RP["routerGenserver"]
  ES --> SP["sourceStatem"]
  ES --> CP["clientStatem"]
  CP -. starts .-> WP["workerGeneric (one per worker)"]
```

- **`nerlnetInitiator`** owns port 8484 and the device's lifecycle: `waiting_init` until a deployment arrives on `POST /sendJsons`, then `deploying`, `running`, and back. It also serves `GET /status`, `POST /reset` and, **New in 1.7.2**, the session endpoints (`GET /session`, `POST /session/end`).
- **Deployment** (`nerlnetDeploy`): parse the DC and conn files into the `nerlnet_data` table, configure the transport (links, link emulation, routing tables), start every entity of this device with its Cowboy listener, and on the main server's device forward the files to the other devices and wait until every device reports ready.
- **`nerlDiscovery`** (**New in 1.7.2**) answers LAN discovery requests (`nerlnet discover`, `ApiServer.discover()`) on UDP port 8484.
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
- **NerlDesigner** (Rust, `src_rs/nerl_designer`): designs clusters, workers, connection maps, experiment flows and collaborations visually, with live validation. See [NerlDesigner](NerlDesigner).
- **NerlWorld** (Rust, `src_rs/nerl_world`): prepares and runs experiments locally or over SSH, monitors them live and compares results. It drives the cluster through a Python bridge (`src_py/nerlWorldBridge`). See [NerlWorld](NerlWorld).
- **Autogenerated definitions** (`src_py/autogen`): the single source of truth for the JSON keys and codes (source policies and types, router policies, worker codes, collaboration enums), exported to Erlang headers (`*_ag.hrl`) and C++ headers.

## Design principles

- **Same files, any scale.** The experiment that runs on `127.0.0.1` runs on a lab of devices by changing the IP addresses in the DC file.
- **Communication is measurable.** Every entity counts messages and bytes; every link reports its own statistics; links can be emulated.
- **Never block, never crash.** Native compute runs on dirty schedulers behind exception barriers; workers have a batch timeout (`workerBatchTimeoutMs`) and fall back to a degraded mode instead of waiting forever.
- **Per user, no root.** Everything installs into the user's home; transient files live in a private runtime directory.

## Legacy / migration

Pages written before 1.7 described an OpenNN bridge and the NerlMonitor app. Both are gone: OpenNN was removed in 1.7.0 (legacy worker definitions are converted to libtorch automatically), and NerlWorld replaces NerlMonitor. NerlPlanner is deprecated in favour of NerlDesigner; see [NerlPlanner](NerlPlanner).

## See also

- [Nerlnet App Flow](Nerlnet-App-Flow): the lifecycle of an experiment, step by step
- [Workers](Generic-Worker): the worker state machine and backends
- [Transport Layer Explained](Transport-Layer-Explained)
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation)
- [Development and Contributing](Development-and-Contributing): code layout and tests
