# Configuration Files: DC, Connection Map and Experiment Flow

Every Nerlnet experiment is described by three JSON files: a **distributed configuration** (`dc_<name>.json`) that says which devices exist and which entities and models they host, a **connection map** (`conn_<name>.json`) that says how the entities are wired through routers, and an **experiment flow** (`exp_<name>.json`) that says which data is streamed to which workers in each phase. This page is the complete reference for all three: every section, every key, its default and a small example. Most users create these files with [NerlDesigner](NerlDesigner) and only open them to check or tweak a value; the reference is here for when you do.

**What you will learn**

- What each of the three files describes and how they fit together
- Every section and key of the DC file, including the advanced transport, results and routing settings
- How to wire entities and emulate network links in the connection map
- How to describe phases, source pieces and non-IID data partitioning in the experiment flow

> Features marked **New in 1.7.2** are in the upcoming 1.7.2 release (branch `release/1.7.2`). Devices running 1.7.1 ignore new DC and conn keys they do not know, with one exception noted below (`linksProperties.<link>.outages`).

---

## Contents

- [The three files at a glance](#the-three-files-at-a-glance)
- [General rules](#general-rules)
- [Distributed configuration (dc_*.json)](#distributed-configuration-dc_json)
  - [nerlnetSettings](#nerlnetsettings)
  - [mainServer and apiServer](#mainserver-and-apiserver)
  - [devices](#devices)
  - [routers](#routers)
  - [sources](#sources)
  - [clients](#clients)
  - [workers](#workers)
  - [model_sha](#model_sha)
  - [collaborations](#collaborations)
  - [nerlnetSession](#nerlnetsession)
- [Connection map (conn_*.json)](#connection-map-conn_json)
  - [connectionsMap](#connectionsmap)
  - [linksProperties](#linksproperties)
  - [routing](#routing)
- [Experiment flow (exp_*.json)](#experiment-flow-exp_json)
  - [Top-level keys](#top-level-keys)
  - [Phases and source pieces](#phases-and-source-pieces)
  - [partitioning](#partitioning)
  - [The dataset CSV](#the-dataset-csv)
- [Checking a configuration](#checking-a-configuration)
- [Where files live](#where-files-live)
- [Next steps](#next-steps)

---

## The three files at a glance

| File | Describes | Read by |
|---|---|---|
| `dc_<name>.json` | Devices (by IPv4 address) and the entities each one hosts: the main server with its API endpoint, routers, sources, clients and the workers each client hosts; the model of every worker; collaborations (federated learning) | every device (sent by the API endpoint at deployment) and the Python `ApiServer` |
| `conn_<name>.json` | Which entities are connected to which router, optional per-link network emulation, optional routing rules | every device and the Python `ApiServer` |
| `exp_<name>.json` | The dataset (one CSV), the phases (training / prediction) and, per phase, which rows each source streams to which workers | the Python `ApiServer` and NerlWorld only (devices never see it) |

The smallest complete set lives in [examples/local_single_machine](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine): one device at `127.0.0.1`, one router, two sources, two clients and four libtorch workers.

```mermaid
flowchart LR
  DC["dc_*.json<br/>devices, entities, models"] --> Cluster["Nerlnet cluster"]
  CONN["conn_*.json<br/>wiring, link emulation"] --> Cluster
  EXP["exp_*.json<br/>dataset and phases"] --> API["ApiServer / NerlWorld"]
  API -->|"sends DC + conn, then data and phase commands"| Cluster
```

## General rules

- **Names** of devices and entities are lower-case-first identifiers (`r1`, `c1`, `s1`, `w1`, `pc_lab`). They become Erlang atoms, so they must be unique across the whole file. `mainServer` and `apiServer` are reserved names.
- **Numbers** may be JSON numbers (`50`) or numeric strings (`"50"`). Files written by older tools use strings everywhere; both work.
- **Booleans** may be `true` / `false` or `"true"` / `"false"`.
- **Comma-separated lists** are used in a few DC fields (`"entities": "r1,c1,s1"`, `"workers": "w1,w2"`).
- **Comments**: keys that start with `_doc_` (for example `"_doc_infraType"`) are ignored. Use them to annotate a file.
- **Unknown keys** in `nerlnetSettings` are ignored, so a file written by a newer tool keeps working on an older device.

---

## Distributed configuration (dc_*.json)

Skeleton of a DC file, with every top-level section:

```json
{
  "nerlnetSettings": { "frequency": 100, "batchSize": 50 },
  "mainServer": { "port": "8081", "args": "" },
  "apiServer":  { "port": "8082", "args": "" },
  "devices":  [ { "name": "local", "ipv4": "127.0.0.1", "entities": "mainServer,apiServer,r1,s1,c1" } ],
  "routers":  [ { "name": "r1", "port": "8086", "policy": "0" } ],
  "sources":  [ { "name": "s1", "port": "8087", "frequency": "100", "policy": "0", "epochs": "1", "type": "0" } ],
  "clients":  [ { "name": "c1", "port": "8083", "workers": "w1,w2" } ],
  "workers":  [ { "name": "w1", "model_sha": "mlp" }, { "name": "w2", "model_sha": "mlp" } ],
  "model_sha": { "mlp": { "infraType": "torch", "torch_model_spec": "...", "train_params": { } } },
  "collaborations": [ ]
}
```

`collaborations` is optional; every other section is required (lists may be empty where noted).

### nerlnetSettings

Cluster-wide settings. Only `frequency` and `batchSize` are required; everything else has a default and can be left out. NerlDesigner shows the optional groups under **Configuration > Advanced settings**.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `frequency` | positive integer | required | Cluster-wide sending rate in batches per second. Each source also has its own `frequency`, which is the rate it actually sends at. |
| `batchSize` | positive integer | required | Samples per batch, for every source and worker. Must equal `batchSize` in the experiment flow. |
| `workerBatchTimeoutMs` | integer >= 0 | `120000` | If a worker's backend returns no result for a batch within this time, the worker counts a timeout (`nif_timeouts`) and moves on in degraded mode instead of waiting forever. `0` disables the timeout. |
| `transport` | object | see below | How entities exchange messages. |
| `flowControl` | object | see below | Credit-based back-pressure from clients to sources. |
| `results` | object | see below | How the main server returns phase results to the API endpoint. |
| `routing` | object | see below | Router-wide routing settings. **New in 1.7.2** |

**`transport`**

| Key | Values | Default | Meaning |
|---|---|---|---|
| `wire` | `"legacy"`, `"frame"` | `"legacy"` | `legacy`: one HTTP request per message (`/unicast`, `/broadcast`, `/<action>`). `frame`: binary NerlFrames on `/nerlFrame`, coalesced and chunked, forwardable by any entity. Messages to the API endpoint always use the legacy wire, and a peer that does not know `/nerlFrame` is downgraded automatically. |
| `localFastPath` | boolean | `false` | Deliver messages between entities of the same device (same Erlang VM) without HTTP. Links with emulated properties (`linksProperties`) still go through HTTP. |
| `maxChunkBytes` | positive integer | `1048576` | Messages above this size travel as chunks, so control messages can interleave with a large transfer (frame wire). |
| `queueLimits` | object `{control, fl, data, bulk}` | `0`, `64`, `256`, `16` | Queue length per traffic class on every link. `0` means unbounded. Data and bulk queues drop the newest item when full; control and federated-learning (`fl`) messages are never dropped. |
| `pipelining` | positive integer | `2` | Requests in flight on one link connection. Only data / bulk requests are pipelined; control and fl requests wait until nothing else is in flight, so a retry can never be overtaken. `1` sends one request at a time. |
| `seed` | integer >= 0 | `0` | Seed of the link-emulation random generator (jitter, loss). Runs with the same seed are reproducible. |

**`flowControl`**

| Key | Default | Meaning |
|---|---|---|
| `enabled` | `false` | Turn credit-based flow control on. |
| `initialCredits` | `8` | Batches a source may send to a worker before it needs credit back. |
| `creditBatch` | `4` | A client returns this many credits to a source after consuming this many of its batches. |
| `creditWaitMs` | `5000` | A CSV source without credit waits up to this long, then sends anyway (counted as `credit_timeouts`). A live sensor stream drops the batch instead (`batches_dropped_no_credit`). |

**`results`**

| Key | Values | Default | Meaning |
|---|---|---|---|
| `format` | `"auto"`, `"json"`, `"nres1"` | `"auto"` | `auto` negotiates the compact binary NRES v1 chunks with the API endpoint every phase and falls back to one JSON message for old clients. `json` and `nres1` force a format. |
| `chunkBytes` | positive integer | `4194304` | An NRES chunk is flushed when it reaches this size... |
| `flushIntervalMs` | positive integer | `2000` | ...or after this time. |

**`routing`** (**New in 1.7.2**, see [Router Policies](Router-Policies))

| Key | Values | Default | Meaning |
|---|---|---|---|
| `ttl` | integer 2..255 | `16` | Initial time-to-live of frames. Validation rejects a value below the longest forwarding path in hops. |
| `routeStats` | boolean | `false` | Keep per-destination `route.<dest>.<hop>` statistics on policy 0 routers too (policy 1 routers always keep them). |
| `failover.failThreshold` | integer >= 1 | `3` | Consecutive hard connection failures before a link is considered down. |
| `failover.holdDownMs` | integer >= 0 | `5000` | With `revert: "auto"`, how often the primary link is probed. |
| `failover.revert` | `"never"`, `"auto"` | `"never"` | Stay on the alternate until the next deployment, or return to the primary once it answers. |
| `failover.revertQuietMs` | integer >= 0 | `1000` | With `revert: "auto"`, how long the alternate's queues must stay empty before switching back. |

Example with every optional group:

```json
"nerlnetSettings": {
  "frequency": 100,
  "batchSize": 50,
  "workerBatchTimeoutMs": 120000,
  "transport": { "wire": "frame", "localFastPath": true, "maxChunkBytes": 1048576,
                 "queueLimits": { "control": 0, "fl": 64, "data": 256, "bulk": 16 },
                 "pipelining": 2, "seed": 0 },
  "flowControl": { "enabled": true, "initialCredits": 8, "creditBatch": 4, "creditWaitMs": 5000 },
  "results": { "format": "auto", "chunkBytes": 4194304, "flushIntervalMs": 2000 },
  "routing": { "ttl": 16, "routeStats": true,
               "failover": { "failThreshold": 3, "holdDownMs": 5000, "revert": "never", "revertQuietMs": 1000 } }
}
```

An invalid value stops the deployment with a message that names the key, for example `{invalid_nerlnet_settings, {[transport, queueLimits, fl], {negative, -1}}}`.

### mainServer and apiServer

```json
"mainServer": { "port": "8081", "args": "" },
"apiServer":  { "port": "8082", "args": "" }
```

| Key | Meaning |
|---|---|
| `port` | TCP port. The main server's HTTP server listens on its port; the Python `ApiServer` receives results on the `apiServer` port. |
| `args` | Reserved for extra arguments. Leave it as `""`. |

The **main server** orchestrates the cluster. The **API endpoint** (`apiServer`) is the Python process (Jupyter, scripts or NerlWorld) through which you talk to the main server. Put both on the same device and list both in that device's `entities`. Since 1.7.2 NerlDesigner and NerlWorld draw them as one Main Server node with its API endpoint, and moving one moves both; the file format is unchanged (the `apiServer` section and port stay as they are). A file that puts the API endpoint on another device still loads, and validation offers to move it next to the main server.

### devices

```json
"devices": [
  { "name": "pc1", "ipv4": "192.168.1.20", "entities": "mainServer,apiServer,r1,s1" },
  { "name": "pi1", "ipv4": "192.168.1.31", "entities": "r2,c1" }
]
```

| Key | Meaning |
|---|---|
| `name` | Device name (lower-case first letter). |
| `ipv4` | The device's IPv4 address. Use `127.0.0.1` for single-machine experiments. |
| `entities` | Comma-separated names of the entities this device hosts. Every entity must appear on exactly one device. |

When Nerlnet starts on a machine it finds "which device am I" by IP address: `--device-ip` / `NERLNET_DEVICE_IP` first, otherwise the first local address that matches a prefix in `config/subnets.nerlconfig`. See [Installation and Setup](Installation-and-Setup). Ports must be free on their device; two entities on different devices may use the same port.

### routers

```json
"routers": [
  { "name": "r1", "port": "8086", "policy": "1", "failover": true,
    "qos": { "classWeights": { "control": 8, "fl": 4, "data": 2, "bulk": 1 },
             "dropPolicy": { "data": "head" }, "maxQueueDelayMs": { "data": 200 } } }
]
```

| Key | Values | Default | Meaning |
|---|---|---|---|
| `name` | identifier | required | Router name. |
| `port` | integer | required | HTTP port. |
| `policy` | `0` shortest path, `1` ECMP (**New in 1.7.2**) | `0` | How the router picks the next hop. An unknown code runs as `0` with a warning. |
| `failover` | boolean | `false` | **New in 1.7.2.** Detour frames around a dead link through a precomputed loop-free alternate. Frame wire only. |
| `qos.classWeights` | `{control, fl, data, bulk}` integers 1..64 | `8, 4, 2, 1` | **New in 1.7.2.** Weighted round robin between the router's outgoing traffic classes. |
| `qos.dropPolicy` | `{data, bulk}`: `"tail"` or `"head"` | `"tail"` | **New in 1.7.2.** When a queue is full, drop the new item (`tail`) or the oldest one (`head`). |
| `qos.maxQueueDelayMs` | `{data, bulk}`: integer >= 0 | `0` (off) | **New in 1.7.2.** Drop items that waited longer than this. |

Control and fl messages are never dropped, so `dropPolicy` and `maxQueueDelayMs` accept only `data` and `bulk`. Details, validation messages and the delivery status of each feature: [Router Policies](Router-Policies).

### sources

```json
"sources": [
  { "name": "s1", "port": "8087", "frequency": "100", "policy": "1", "epochs": "1", "type": "0" },
  { "name": "cam", "port": "8090", "frequency": "15", "policy": "0", "epochs": "1",
    "type": "2", "args": "driver=tcp;port=5555;shape=1x64x64" }
]
```

| Key | Values | Meaning |
|---|---|---|
| `name` | identifier | Source name. |
| `port` | integer | HTTP port. |
| `frequency` | positive integer | Batches per second this source sends. |
| `policy` | `0` casting, `1` round robin, `2` random | How batches are spread over the source's target workers: `0` sends every batch to every target worker, `1` sends each batch to the next worker in turn, `2` sends each batch to one worker picked at random. |
| `epochs` | integer >= 0 | How many times a CSV source repeats its data in a training phase. Prediction phases always send one epoch. |
| `type` | `0` csv, `1` camDummy, `2` sensor | `0`: data shipped by the API endpoint from the experiment CSV (default). `1`: synthetic stream (test signals, camera stand-in). `2`: live stream from a sensor driver configured by `args`. |
| `args` | `key=value;key=value` | Optional. Driver of a sensor source, for example `driver=tcp;port=5555;shape=6`. |

Drivers, the sensor SDK and the frame format are described in [Sensors and Data Sources](Sensors-and-Data-Sources).

### clients

```json
"clients": [
  { "name": "c1", "port": "8083", "workers": "w1,w2" }
]
```

| Key | Meaning |
|---|---|
| `name` | Client name. |
| `port` | HTTP port. |
| `workers` | Comma-separated names of the workers this client hosts. A client is the envelope that gives its workers an address on the network; every worker belongs to exactly one client. |

### workers

```json
"workers": [
  { "name": "w1", "model_sha": "local_mlp_torch" },
  { "name": "w2", "model_sha": "local_mlp_torch" }
]
```

| Key | Meaning |
|---|---|
| `name` | Worker name. |
| `model_sha` | Key of the worker's model in the `model_sha` section. Many workers may share one model definition; each worker still gets its own copy of the weights. |

### model_sha

A map from a model key to its definition. The key is any unique string (older tools generated a hash, hence the name). A worker's backend is chosen by `infraType`.

**Common keys**

| Key | Values | Meaning |
|---|---|---|
| `infraType` | `"torch"` (code `"2"`), `"onnx"` (code `"3"`) | Backend. Legacy `"opennn"` / `"0"` definitions are converted to libtorch automatically when the model is loaded. |
| `distributedSystemType` | `"0"` | Keep `"0"`: the role of a worker in federated learning comes from the `collaborations` section. Legacy codes `1`..`6` (FedClientAvg, FedServerAvg, ...) are still read and converted into collaborations; `7` is "tiles". |
| `distributedSystemArgs` | string | Arguments of a legacy distributed system type. Usually `""`. |
| `distributedSystemToken` | string | Token of a legacy distributed system type. Usually `"none"`. |
| `train_params` | object | Backend parameters: shapes, optimizer, loss, device, precision and more. String values; JSON numbers and arrays are accepted. See [Workers](Generic-Worker). |

**libtorch models** (`"infraType": "torch"`), one of:

| Key | Meaning |
|---|---|
| `torch_model_spec` | Layer-spec DSL, for example `"linear(in=5,out=32); relu(); linear(in=32,out=3)"`. No file needed; this is what NerlDesigner writes. Wins over `pt_path` when both are present. |
| `pt_path` | Path of a TorchScript file (`torch.jit.script(model).save(...)`). The API endpoint ships the file to the devices. Relative paths are resolved against the DC file's folder first. |
| `pt_format` | `"torchscript"` (default). |
| `pt_checksum` | Optional SHA-256 of the file. |
| `pt_description` | Optional free text. |

**ONNX Runtime models** (`"infraType": "onnx"`)

| Key | Meaning |
|---|---|
| `onnx_path` | The inference model (`.onnx`), shipped to the devices. |
| `onnx_fp16_path` | Optional float16 variant, used with `model_dtype` `float16` / `match_input`. |
| `onnx_checksum` | SHA-256 of `onnx_path` (`src_py/onnxTools/inspect_onnx.py` prints it). |
| `onnx_training_artifacts` | Optional object with `training_model`, `eval_model`, `optimizer_model`, `checkpoint` paths (on-device training with a training build of ONNX Runtime), or a directory path. |

**Legacy keys** written by NerlPlanner for the removed OpenNN backend (`modelType`, `modelArgs`, `layersSizes`, `layerTypesList`, `layers_functions`, `lossMethod`, `lossArgs`, `lr`, `epochs`, `optimizer`, `optimizerArgs`) are still accepted: such definitions run on libtorch after automatic conversion. To rewrite a file with native entries: `python3 src_py/autogen/legacy_worker_converter.py convert-dc dc.json -o dc_torch.json`.

Example (from `examples/local_single_machine`):

```json
"model_sha": {
  "local_mlp_torch": {
    "infraType": "torch",
    "distributedSystemType": "0",
    "distributedSystemArgs": "",
    "distributedSystemToken": "none",
    "torch_model_spec": "linear(in=5,out=32); relu(); linear(in=32,out=16); relu(); linear(in=16,out=3); log_softmax(dim=1)",
    "train_params": {
      "lr": "0.01", "epochs": "1", "optimizer": "adam", "loss": "nll", "batch_size": "50",
      "input_tensor_shape": [50, 5], "labels_shape": [50, 3], "labels_offset": "default",
      "seed": "7", "device": "cpu", "num_threads": "1"
    }
  }
}
```

### collaborations

Optional list that turns workers into a federated, hierarchical, gossip or fusion collaboration. Every field except `name` and `roles` is optional.

```json
"collaborations": [
  {
    "name": "fedLocal",
    "paradigm": "federated",
    "roles": { "server": ["ws"], "clients": ["w1", "w2", "w3"] },
    "strategy": { "name": "fedavg", "params": {} },
    "round": { "local_steps": 10, "weighting": "num_samples", "final_sync": true,
               "on_wait": "buffer", "buffer_batches": 64 },
    "participation": { "fraction": 1.0, "min_clients": 3, "deadline_ms": 30000, "seed": 7 },
    "privacy": { "mode": "none", "clip_norm": 1.0, "noise_multiplier": 0.0 },
    "compression": { "uplink": "none", "downlink": "none", "delta": false },
    "evaluation": { "eval_model": "global" }
  }
]
```

| Field | Values (default first where one applies) |
|---|---|
| `name` | required, unique |
| `paradigm` | `federated`, `hierarchical`, `gossip`, `fusion` |
| `token` | shared string; default: first 5 hex characters of sha256(name) |
| `roles` | `federated`: `server`, `clients` · `hierarchical`: `server`, `aggregators` (`{agg: [clients]}`) · `gossip`: `peers` · `fusion`: `members`, `fuser` |
| `strategy.name` | `fedavg`, `fedavgm`, `fedprox`, `fedadam`, `fedyogi`, `fedadagrad`, `median`, `trimmed_mean`, `krum`, `multi_krum` (fusion: `sum_prob`, `majority`) |
| `strategy.params` | `server_lr`, `momentum`, `beta1`, `beta2`, `tau`, `mu`, `beta`, `f`, `m` |
| `round` | `local_steps` (50), `weighting` (`num_samples`, `uniform`, `label_counts`), `final_sync` (true), `on_wait` (`buffer`, `block`, `continue`), `buffer_batches` (64) |
| `participation` | `fraction` (1.0), `min_clients` (1), `deadline_ms` (30000), `seed` (7) |
| `privacy` | `mode` (`none`, `central`, `local`), `clip_norm` (1.0), `noise_multiplier` (0.0) |
| `compression` | `uplink` (`none`, `float16`, `bfloat16`, `int8`, `int8_stochastic`, `topk`, `randk`, `delta_int8`), `downlink` (`none`, `float16`, `bfloat16`), `delta` (false), `ratio` (0.01), `errorFeedback` |
| `topology` | gossip: `graph` (`ring`, `full`, `k_regular`, `connection_map`), `degree` (2), `mix_every_steps` (20), `connections` |
| `evaluation` | `eval_model` (`global`, `local`) |

A worker takes part in at most one collaboration. Workers of a collaboration may share one `model_sha` with `distributedSystemType` `"0"`. Validation runs on every device when the DC is loaded and names the collaboration and field on error. FedProx (`strategy.params.mu`) is applied by libtorch workers since 1.7.2 (**New in 1.7.2**: before, libtorch workers ignored it and FedProx behaved like FedAvg).

The concepts are explained in [Federated Learning Explained](Federated-Learning-Explained); the exhaustive reference with update rules is [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md).

### nerlnetSession

**New in 1.7.2.** Optional object `{"id": "...", "name": "..."}` that names the session a deployment starts. You normally do not write it: the Python `ApiServer` sends the session id and name with every deployment. See [Nerlnet App Flow](Nerlnet-App-Flow#sessions-new-in-172).

---

## Connection map (conn_*.json)

```json
{
  "connectionsMap": { "r1": ["mainServer", "s1", "s2", "c1", "c2"] },
  "linksProperties": { "default": { "latencyMs": 0 }, "r1->c2": { "latencyMs": 20, "jitterMs": 5 } },
  "routing": { "linkCosts": { "default": 1 } }
}
```

### connectionsMap

Required. A map from each router to the list of entities it is directly connected to.

- Every listed entity is connected to the router **in both directions**; you list a link once.
- Routers are connected to each other by listing one router in another's list (`"r1": ["r2"]`).
- Listing `mainServer` also connects the router to `apiServer`.
- The resulting graph must be **strongly connected** (every entity can reach every other entity), otherwise deployment fails with "not all entities connected".

A ring of four routers (from `examples/routing_ring`, **New in 1.7.2**):

```json
"connectionsMap": {
  "r1": ["mainServer", "s1", "r2"],
  "r2": ["r3"],
  "r3": ["c1", "c2", "r4"],
  "r4": ["r1"]
}
```

```mermaid
flowchart LR
  mainServer --- r1
  s1 --- r1
  r1 --- r2
  r2 --- r3
  r3 --- r4
  r4 --- r1
  r3 --- c1
  r3 --- c2
```

### linksProperties

Optional per-link network emulation: latency, jitter, bandwidth, loss and queue limits, applied by the sending side of each link. Keys are `"default"` (applies to every link not listed), `"A->B"` (one direction) or `"A<->B"` (both directions). The two entities must be adjacent in the connection map.

| Property | Unit | Default | Meaning |
|---|---|---|---|
| `latencyMs` | ms | `0` | Added one-way delay. |
| `jitterMs` | ms | `0` | Uniform random variation of the delay (the link stays first-in first-out). |
| `bandwidthKbps` | kbit/s | `0` (unlimited) | Token-bucket bandwidth limit. |
| `lossPct` | percent 0..100 | `0` | Probability that a message is lost. |
| `queuePkts` | messages | `0` (unlimited) | Emulated queue limit of the link. |
| `lossClasses` | list of `control`, `fl`, `data`, `bulk` | `["data"]` | Traffic classes subject to emulated loss. |
| `outages` | `[[startMs, endMs], ...]` | none | **New in 1.7.2.** Windows during which the link is down, in milliseconds from the moment the transport is configured. Windows satisfy `0 <= startMs < endMs`, any order, no overlap. While a window is open every request on the link fails as `connect_failed` without being sent. |

Values are numbers or numeric strings, all >= 0. `"default"` overrides the built-in defaults, and each link entry overrides the resulting default.

```json
"linksProperties": {
  "default":  { "latencyMs": 2 },
  "r1<->r2":  { "bandwidthKbps": 1000, "latencyMs": 30, "jitterMs": 5 },
  "r2->c1":   { "lossPct": 5, "lossClasses": ["data"] },
  "r2->r1":   { "outages": [[20000, 35000]] }
}
```

> **Mixed versions.** Devices older than 1.7.2 refuse a conn file that uses `outages` (`unknown_property`). Deploy the same release on every device when you use it.

How emulation fits into the transport is explained in [Transport Layer Explained](Transport-Layer-Explained).

### routing

**New in 1.7.2.** Optional rules for choosing paths. Ignored by older devices.

| Key | Values | Default | Meaning |
|---|---|---|---|
| `linkCosts` | `{"default" \| "A->B" \| "A<->B": 1..65535}` | every link 1 (hop count) | Cost per directed link. With costs present both policies use Dijkstra with transit through routers only. |
| `staticRoutes` | `{router: {destination: nextHop}}` | none | Overrides the router's policy for one destination. The next hop must be a neighbour of the router and either a router or the destination itself. |
| `nextHopWeights` | `{router: {neighbour: 1..100}}` | none | Validated only; not applied yet (equal weights are used). |

```json
"routing": {
  "linkCosts":    { "default": 1, "r1<->r2": 2, "r1<->r4": 2 },
  "staticRoutes": { "r3": { "mainServer": "r4", "apiServer": "r4" } }
}
```

See [Router Policies](Router-Policies) for how next hops are chosen and validated.

---

## Experiment flow (exp_*.json)

The experiment flow is read by the Python `ApiServer` (and NerlWorld). It never reaches the devices: the `ApiServer` cuts the dataset into one piece per source and phase and sends each piece to its source.

### Top-level keys

```json
{
  "experimentName": "local_blobs_mlp",
  "experimentType": "classification",
  "batchSize": 50,
  "csvFilePath": "data/local_blobs_5f_3c.csv",
  "numOfFeatures": "5",
  "numOfLabels": "3",
  "headersNames": "class_0,class_1,class_2",
  "partitioning": { "method": "iid", "seed": 7 },
  "Phases": [ ]
}
```

| Key | Meaning |
|---|---|
| `experimentName` | Name of the experiment (used in result folders and as the default session name). |
| `experimentType` | `"classification"` in every bundled example. Loss curves, confusion matrices and model metrics require it. |
| `batchSize` | Samples per batch. Must equal `nerlnetSettings.batchSize` of the DC file; a mismatch is an error. |
| `csvFilePath` | The dataset. Accepts `~`, environment variables such as `$NERLNET_DATA_DIR`, and paths relative to the experiment file's folder. The legacy `/tmp/nerlnet/data/...` prefix maps to the data directory. `ApiServer.initialization(..., csv_path)` can override it. |
| `numOfFeatures` | Number of feature columns (the first columns of each row). |
| `numOfLabels` | Number of label columns (the columns after the features). |
| `headersNames` | Comma-separated names of the label columns. |
| `partitioning` | Optional. How the phase rows are split between sources (see below). |
| `Phases` | Ordered list of phases. |

### Phases and source pieces

```json
"Phases": [
  {
    "phaseName": "training_phase",
    "phaseType": "training",
    "sourcePieces": [
      { "sourceName": "s1", "startingSample": "0",    "numOfBatches": "120", "workers": "w1,w2", "nerltensorType": "float" },
      { "sourceName": "s2", "startingSample": "6000", "numOfBatches": "60",  "workers": "w3,w4", "nerltensorType": "float" }
    ]
  },
  {
    "phaseName": "prediction_phase",
    "phaseType": "prediction",
    "sourcePieces": [
      { "sourceName": "s2", "startingSample": "9000", "numOfBatches": "60", "workers": "w1,w2,w3,w4", "nerltensorType": "float" }
    ]
  }
]
```

| Key | Meaning |
|---|---|
| `phaseName` | Unique name of the phase. |
| `phaseType` | `"training"` or `"prediction"`. |
| `partitioning` | Optional per-phase partitioning (overrides the top-level object field by field). |
| `sourcePieces` | One entry per source that streams in this phase. |
| `sourcePieces[].sourceName` | A source of the DC file. |
| `sourcePieces[].startingSample` | First row (0-based) of this piece in the CSV. |
| `sourcePieces[].numOfBatches` | Batches the source streams: the piece is `numOfBatches x batchSize` rows. For live sensor sources, `0` means "until the phase is stopped or the stream ends". |
| `sourcePieces[].workers` | Comma-separated target workers. The source's `policy` decides how batches are spread over them. |
| `sourcePieces[].nerltensorType` | Wire type of the batches: `float`, `double`, `int32`, `int16`, or the compact types `float16`, `bfloat16`, `uint8`, `int8`. See [Quantization and Wire Precision](Quantization-and-Wire-Precision). |

Phases run in the order listed. A source may appear in several phases; each appearance gets its own piece of the data.

### partitioning

Optional object (or a string shortcut such as `"partitioning": "iid"`) that controls how the rows of a phase are spread between its sources, for non-IID federated-learning experiments.

| Field | Values | Default | Meaning |
|---|---|---|---|
| `method` | `contiguous`, `iid`, `dirichlet`, `shards` | `contiguous` | `contiguous`: each piece reads its own row range (classic behaviour). `iid`: shuffle and split evenly. `dirichlet`: label skew, per class proportions drawn from Dir(alpha). `shards`: sort by label, cut into shards, give each source `shards_per_source` random shards. |
| `alpha` | > 0 | `0.5` | Dirichlet concentration. Small alpha means each source sees few classes. |
| `shards_per_source` | integer >= 1 | `2` | For `shards`. |
| `label_columns` | `"auto"` or a list of column indices / label names | `"auto"` | Which columns are the class labels. |
| `seed` | integer | random, recorded | Seed of the split; drawn and recorded when absent so a run can be reproduced. |
| `apply_to` | `"training"`, `"all"` | `"training"` | Top level only: which phase types inherit the object. |
| `keep_order` | boolean | `false` | Each source keeps its rows in CSV order. |

A phase's own `partitioning` wins over the top-level one; without either, the phase is contiguous. Give every client worker its own source to reproduce the classical federated setting. The per-source label histograms are available from `Stats.get_partition_histograms_df()` (see [Statistics and Results](Statistics-and-Results)).

### The dataset CSV

One CSV holds all the data of an experiment, training and prediction rows alike. Each row is one sample: `numOfFeatures` feature values followed by `numOfLabels` label values (one-hot for classification). Values are numeric; a first row with a non-numeric cell is detected as a header row and skipped.

```
0.4758,-0.5753,1.5795,2.1448,0.9589,1,0,0
-1.0876,-1.4644,0.9377,1.2615,0.6525,1,0,0
```

Datasets of the Nerlnet Hugging Face organization can be downloaded with `ApiServer.download_dataset(i)` into `$NERLNET_DATA_DIR` (default `~/.cache/nerlnet/data`). See [Python API](Python-API).

---

## Checking a configuration

- **NerlDesigner** validates the cluster live while you edit it and before you save.
- **Python** (**New in 1.7.2**): `ApiServer.validate_jsons(dc, conn)` checks `linksProperties` and all routing keys with the same messages the main server uses, and `ApiServer.initialization()` runs it first (errors raise `NerlnetConfigError`).
- **Command line** (**New in 1.7.2**): print every router's table and all messages:

```bash
python3 src_py/apiServer/router_policies.py dc_mine.json conn_mine.json
```

- **On the devices**: each device parses the files at deployment and refuses an invalid `nerlnetSettings`, `linksProperties` or collaboration configuration, logging the reason. Once the routing runtime of 1.7.2 is active (see [Router Policies](Router-Policies#status)), an invalid routing configuration is refused the same way.

## Where files live

- The `ApiServer`, NerlDesigner and NerlWorld list every `dc_*`, `conn_*` and `exp_*` file under the **JSON directories**: by default the repository's `inputJsonsFiles` and `~/.nerlnet/json`. The list is shared in `~/.nerlnet/settings.json` (`ApiServer.add_json_dir(path)`, `get_json_dirs()`).
- An example folder (such as `examples/local_single_machine`) can hold all three files plus its CSV; paths inside are relative to the files.
- At deployment the DC and conn files are copied to each device's private runtime directory (`jsons/dc.json`, `jsons/conn.json`).

## Next steps

- [NerlDesigner](NerlDesigner): build these files visually
- [Workers](Generic-Worker): `train_params`, the layer DSL and ONNX models
- [Sensors and Data Sources](Sensors-and-Data-Sources): source types, policies and live sensors
- [Router Policies](Router-Policies): ECMP, link costs, static routes, QoS and failover
- [Nerlnet App Flow](Nerlnet-App-Flow): what happens to these files at runtime
- [Examples](Examples): complete file sets you can copy
