# Configuration Files: DC, Connection Map and Experiment Flow

You opened a `dc_*.json` file and wondered what a key does. Or you want to change one setting without opening an app. Or a colleague sent you three JSON files and you want to understand the experiment before you run it. This page is for those moments.

Every Nerlnet experiment is described by three small JSON files. Together they answer three questions:

- *What runs where?* The **distributed configuration** (DC).
- *Who talks to whom?* The **connection map** (conn).
- *Which data goes where, and when?* The **experiment flow** (exp).

Because an experiment is just these files, it is easy to share, version and reproduce. Most people create them with [NerlDesigner](NerlDesigner) and open them only to check or tweak a value. You do not need to learn every key: each section below starts with what you usually need, and the full reference sits in collapsible blocks.

**What you will learn**

- What each of the three files describes and how they fit together
- Every section and key of the DC file, including the advanced transport, results and routing settings
- How to wire entities and emulate network links in the connection map
- How to describe phases, source pieces and non-IID data partitioning in the experiment flow
- How images and image tiles are described (fusion collaborations with a `tiles` section)

> This page documents Nerlnet 1.7.4. Keys marked **New in 1.7.2** are ignored by devices running 1.7.1, with one exception (`linksProperties.<link>.outages`, which they refuse). Keys marked **New in 1.7.4** (buffered rounds, downlink `delta_int8`, gossip `final_consensus`) are not known to older devices. The simple rule: run the same release on every device.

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
  - [Image input](#image-input)
  - [collaborations](#collaborations) (including [image tiles](#tiles-image-tiles-on-a-fusion-collaboration))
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

The smallest complete set lives in [examples/local_single_machine](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine): one device at `127.0.0.1` with one router (`router_1`), two sources (`source_1`, `source_2`), two clients (`client_1`, `client_2`) and four libtorch workers (`worker_1` to `worker_4`). Open it next to this page; every section below has a counterpart in those files.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/network-and-experiment-configuration-json-files-1-dark.png">
  <img src="images/figures/network-and-experiment-configuration-json-files-1-light.png" alt="dc_*.json and conn_*.json are read by the ApiServer or NerlWorld and sent to every device; exp_*.json stays with the ApiServer, which turns it into data pieces and phase commands.">
</picture>

*Three files: two for the devices, one for the run.*

**How the three files work together, for one batch.** The experiment flow says that in the training phase, `source_1` streams rows 0 to 5,999 to `worker_1` and `worker_2`. The DC file says `source_1` lives on device `local` at port 8087, sends 100 batches per second in round robin, and that `worker_1` sits inside `client_1`. The connection map says `source_1` and `client_1` both plug into `router_1`. So every batch leaves `source_1`, passes `router_1` and reaches `client_1`, which hands it to `worker_1` or `worker_2` in turn.

## General rules

- **Names** of devices and entities are lower-case-first identifiers. They become Erlang atoms, so they must be unique across the whole file. `mainServer` and `apiServer` are reserved names. The examples and NerlDesigner use self-explanatory names (`device_1`, `router_1`, `source_1`, `client_1`, `worker_1`, `fed_server`); older files use short names (`r1`, `s1`, `c1`, `w1`), which work exactly the same.
- **Numbers** may be JSON numbers (`50`) or numeric strings (`"50"`). Files written by older tools use strings everywhere; both work.
- **Booleans** may be `true` / `false` or `"true"` / `"false"`.
- **Comma-separated lists** are used in a few DC fields (`"entities": "router_1,client_1,source_1"`, `"workers": "worker_1,worker_2"`).
- **Comments**: keys that start with `_doc_` (for example `"_doc_infraType"`) are ignored. Use them to annotate a file.
- **Unknown keys** in `nerlnetSettings` are ignored, so a file written by a newer tool keeps working on an older device.

---

## Distributed configuration (dc_*.json)

The distributed configuration (DC) is the map of your cluster: the devices, the entities each device runs, and the model of every worker. Here is a skeleton with every top-level section:

```json
{
  "nerlnetSettings": { "frequency": 100, "batchSize": 50 },
  "mainServer": { "port": "8081", "args": "" },
  "apiServer":  { "port": "8082", "args": "" },
  "devices":  [ { "name": "local", "ipv4": "127.0.0.1", "entities": "mainServer,apiServer,router_1,source_1,client_1" } ],
  "routers":  [ { "name": "router_1", "port": "8086", "policy": "0" } ],
  "sources":  [ { "name": "source_1", "port": "8087", "frequency": "100", "policy": "0", "epochs": "1", "type": "0" } ],
  "clients":  [ { "name": "client_1", "port": "8083", "workers": "worker_1,worker_2" } ],
  "workers":  [ { "name": "worker_1", "model_sha": "mlp" }, { "name": "worker_2", "model_sha": "mlp" } ],
  "model_sha": { "mlp": { "infraType": "torch", "torch_model_spec": "...", "train_params": { } } },
  "collaborations": [ ]
}
```

`collaborations` is optional; every other section is required (lists may be empty where noted).

### nerlnetSettings

Cluster-wide settings. **What you usually need** is two keys:

```json
"nerlnetSettings": { "frequency": 100, "batchSize": 50 }
```

Everything else has a sensible default and can be left out. Come back to the groups below when you want to change how messages travel (`transport`), slow sources down for slow workers (`flowControl`), tune how results come back (`results`) or adjust routing (`routing`). NerlDesigner shows them under **Configuration > Advanced settings**.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `frequency` | positive integer | required | Cluster-wide sending rate in batches per second. Each source also has its own `frequency`, which is the rate it actually sends at. |
| `batchSize` | positive integer | required | Samples per batch, for every source and worker. Must equal `batchSize` in the experiment flow. |
| `workerBatchTimeoutMs` | integer >= 0 | `120000` | If a worker's backend returns no result for a batch within this time, the worker counts a timeout (`nif_timeouts`) and moves on in degraded mode instead of waiting forever. `0` disables the timeout. |
| `transport` | object | see below | How entities exchange messages. |
| `flowControl` | object | see below | Credit-based back-pressure from clients to sources. |
| `results` | object | see below | How the main server returns phase results to the API endpoint. |
| `routing` | object | see below | Cluster-wide routing settings (frame time-to-live, route statistics, failover timing). **New in 1.7.2** |

<details>
<summary><b>Reference: transport, flowControl, results and routing</b></summary>

**`transport`**

| Key | Values | Default | Meaning |
|---|---|---|---|
| `wire` | `"frame"`, `"legacy"` | `"frame"` (since 1.7.2) | `legacy`: one HTTP request per message (`/unicast`, `/broadcast`, `/<action>`). `frame`: binary NerlFrames on `/nerlFrame`, coalesced and chunked, forwardable by any entity. Messages to the API endpoint always use the legacy wire, and a peer that does not know `/nerlFrame` is downgraded automatically. |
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
| `ttl` | integer 2..255 | `16` | Initial time-to-live of frames. Validation rejects a value below the longest forwarding path in hops. With failover on (frame wire), a value below the longest path with one failover detour gives a warning (**New in 1.7.4**, see [Router Policies](Router-Policies)). |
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

</details>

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

The **main server** orchestrates the cluster. The **API endpoint** (`apiServer`) is the Python process (Jupyter, scripts or NerlWorld) through which you talk to the main server. Think of them as one unit: put both on the same device and list both in that device's `entities`. NerlDesigner and NerlWorld draw them as one Main Server node with its API endpoint docked to it, and moving one moves both. The file format is unchanged: the `apiServer` section and its port stay as they are, and the Python `ApiServer` still runs as its own process. A file that puts the API endpoint on another device still loads, and validation offers to move it next to the main server.

### devices

```json
"devices": [
  { "name": "device_1", "ipv4": "192.168.1.20", "entities": "mainServer,apiServer,router_1,source_1" },
  { "name": "device_2", "ipv4": "192.168.1.31", "entities": "router_2,client_1" }
]
```

| Key | Meaning |
|---|---|
| `name` | Device name (lower-case first letter). |
| `ipv4` | The device's IPv4 address. Use `127.0.0.1` for single-machine experiments. |
| `entities` | Comma-separated names of the entities this device hosts. Every entity must appear on exactly one device. |

When Nerlnet starts on a machine, it works out "which device am I" by IP address: `--device-ip` / `NERLNET_DEVICE_IP` first, otherwise the first local address that matches a prefix in `config/subnets.nerlconfig`. See [Installation and Setup](Installation-and-Setup). Ports must be free on their device; two entities on different devices may use the same port.

Not sure which addresses your machines have? `nerlnet discover` lists every machine on your network that runs Nerlnet, with its address, and the **Discover hosts** panel of NerlDesigner adds them as devices for you.

### routers

A router forwards messages between entities, like a post office. **What you usually need** is a name and a port: `{ "name": "router_1", "port": "8086" }`. The other keys tune how it picks paths and handles congestion; they are all new in 1.7.2.

```json
"routers": [
  { "name": "router_1", "port": "8086", "policy": "1", "failover": true,
    "qos": { "classWeights": { "control": 8, "fl": 4, "data": 2, "bulk": 1 },
             "dropPolicy": { "data": "head" }, "maxQueueDelayMs": { "data": 200 } } }
]
```

| Key | Values | Default | Meaning |
|---|---|---|---|
| `name` | identifier | required | Router name. |
| `port` | integer | required | HTTP port. |
| `policy` | `0` shortest path, `1` equal-cost multipath (ECMP) | `0` | How the router picks the next hop. An unknown code runs as `0` with a warning. |
| `failover` | boolean | `false` | Detour frames around a dead link through a precomputed loop-free alternate. Frame wire only. |
| `qos.classWeights` | `{control, fl, data, bulk}` integers 1..64 | `8, 4, 2, 1` | Weighted round robin between the router's outgoing traffic classes. |
| `qos.dropPolicy` | `{data, bulk}`: `"tail"` or `"head"` | `"tail"` | When a queue is full, drop the new item (`tail`) or the oldest one (`head`). |
| `qos.maxQueueDelayMs` | `{data, bulk}`: integer >= 0 | `0` (off) | Drop items that waited longer than this. |

Control and fl messages are never dropped, so `dropPolicy` and `maxQueueDelayMs` accept only `data` and `bulk`. Details and validation messages: [Router Policies](Router-Policies).

### sources

```json
"sources": [
  { "name": "source_1", "port": "8087", "frequency": "100", "policy": "1", "epochs": "1", "type": "0" },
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
  { "name": "client_1", "port": "8083", "workers": "worker_1,worker_2" }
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
  { "name": "worker_1", "model_sha": "local_mlp_torch" },
  { "name": "worker_2", "model_sha": "local_mlp_torch" }
]
```

| Key | Meaning |
|---|---|
| `name` | Worker name. |
| `model_sha` | Key of the worker's model in the `model_sha` section. Many workers may share one model definition; each worker still gets its own copy of the weights. |

### model_sha

A map from a model key to its definition. Think of it as a small model library: you define a model once, and any number of workers point to it by its key. The key is any unique string (older tools generated a hash, hence the name). A worker's backend is chosen by `infraType`.

**Common keys**

| Key | Values | Meaning |
|---|---|---|
| `infraType` | `"torch"` (code `"2"`), `"onnx"` (code `"3"`) | Backend. Legacy `"opennn"` / `"0"` definitions are converted to libtorch automatically when the model is loaded. |
| `distributedSystemType` | `"0"` | Keep `"0"`: the role of a worker in federated learning comes from the `collaborations` section. Legacy codes `1`..`6` (FedClientAvg, FedServerAvg, ...) are still read and converted into collaborations. Legacy `7` ("tiles") keeps working as before: offline tiles combined by the `ApiServer` after the phase; new configurations use a fusion collaboration with a `tiles` section instead (see [collaborations](#collaborations)). |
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

<details>
<summary><b>Legacy OpenNN keys</b></summary>

Keys written for the removed OpenNN backend (`modelType`, `modelArgs`, `layersSizes`, `layerTypesList`, `layers_functions`, `lossMethod`, `lossArgs`, `lr`, `epochs`, `optimizer`, `optimizerArgs`) are still accepted: such definitions run on libtorch after automatic conversion. To rewrite a file with native entries: `python3 src_py/autogen/legacy_worker_converter.py convert-dc dc.json -o dc_torch.json`.

</details>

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

### Image input

Images travel as ordinary rows: one sample per row, its pixels in **CHW order** (channel, then row, then column), followed by its labels. The worker reshapes each row to its model's input with `input_tensor_shape` (batch first). A 1x28x28 grayscale CNN with 10 classes and batches of 50 takes:

```json
"train_params": { "input_tensor_shape": [50, 1, 28, 28], "labels_shape": [50, 10] }
```

In a CSV, flatten each image in CHW order (`image.reshape(-1)` of a `(C, H, W)` array) and set `numOfFeatures` to C x H x W. Camera sources send CHW by default. Details on every image source: [Sensors and Data Sources](Sensors-and-Data-Sources) and [docs/ImageTiles.md](https://github.com/leondavi/NErlNet/blob/master/docs/ImageTiles.md).

### collaborations

Optional list that makes workers learn together: a federated, hierarchical, gossip or fusion collaboration. Leave it out and every worker learns on its own.

**What you usually need** is a name, a paradigm, the roles and a strategy. Every other field has a default:

```json
"collaborations": [
  { "name": "fedLocal", "paradigm": "federated",
    "roles": { "server": ["fed_server"], "clients": ["worker_1", "worker_2", "worker_3"] },
    "strategy": { "name": "fedavg" } }
]
```

The full example below, from `examples/local_single_machine/fedavg`, shows every group with its value:

```json
"collaborations": [
  {
    "name": "fedLocal",
    "paradigm": "federated",
    "roles": { "server": ["fed_server"], "clients": ["worker_1", "worker_2", "worker_3"] },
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

<details>
<summary><b>Reference: every collaboration field</b></summary>

| Field | Values (default first where one applies) |
|---|---|
| `name` | required, unique |
| `paradigm` | `federated`, `hierarchical`, `gossip`, `fusion` |
| `token` | shared string; default: first 5 hex characters of sha256(name) |
| `roles` | `federated`: `server`, `clients` · `hierarchical`: `server`, `aggregators` (`{agg: [clients]}`) · `gossip`: `peers` · `fusion`: `members`, `fuser` |
| `strategy.name` | `fedavg`, `fedavgm`, `fedprox`, `fedadam`, `fedyogi`, `fedadagrad`, `median`, `trimmed_mean`, `krum`, `multi_krum` (fusion: `sum_prob`, `majority`) |
| `strategy.params` | `server_lr`, `momentum`, `beta1`, `beta2`, `tau`, `mu`, `beta`, `f`, `m` (`server_lr` of `fedavg` / `fedprox` is read in buffered mode only, default 1.0) |
| `round` | `local_steps` (50), `weighting` (`num_samples`, `uniform`, `label_counts`), `final_sync` (true), `on_wait` (`buffer`, `block`, `continue`), `buffer_batches` (64), `mode` (`sync`, `buffered`; **New in 1.7.4**, federated only) and for `buffered`: `buffer_size` (2), `max_staleness` (20), `staleness_weighting` (`polynomial`, `constant`, `hinge`), `staleness_alpha` (0.5), `staleness_hinge` (4) |
| `participation` | `fraction` (1.0), `min_clients` (1), `deadline_ms` (30000), `seed` (7), `unselected` (`train`, `idle`, `rebase`, `discard`) |
| `privacy` | `mode` (`none`, `central`, `local`), `clip_norm` (1.0), `noise_multiplier` (0.0) |
| `compression` | `uplink` (`none`, `float16`, `bfloat16`, `int8`, `int8_stochastic`, `topk`, `randk`, `delta_int8`), `downlink` (`none`, `float16`, `bfloat16`, `delta_int8`; `delta_int8` **New in 1.7.4**), `delta` (false), `ratio` (0.01), `errorFeedback` |
| `topology` | gossip: `graph` (`ring`, `full`, `k_regular`, `connection_map`), `degree` (2), `mix_every_steps` (20), `connections`, `final_consensus` (`none`, `average`; **New in 1.7.4**) with `consensus_tol` (0.001), `consensus_max_rounds` (100), `consensus_timeout_ms` (60000) |
| `evaluation` | `eval_model` (`global`, `local`) |
| `tiles` | fusion only, **New in 1.7.2**: `image`, `grid`, `overlap`, `assignment` (see [tiles](#tiles-image-tiles-on-a-fusion-collaboration)) |

</details>

A buffered collaboration (**New in 1.7.4**) differs from the example above only in its `round` block; the meaning of every key is on [Federated Learning, Explained](Federated-Learning-Explained#nobody-waits-buffered-aggregation):

```json
"round": { "mode": "buffered", "local_steps": 10, "buffer_size": 2, "max_staleness": 20,
           "staleness_weighting": "polynomial", "staleness_alpha": 0.5, "staleness_hinge": 4 }
```

The round keys are checked in every mode: a bad `buffer_size` is an error even with `mode: sync`. A `buffer_size` larger than the number of clients gives a warning.

A worker takes part in at most one collaboration. Workers of a collaboration may share one `model_sha` with `distributedSystemType` `"0"`. Validation runs on every device when the DC is loaded and names the collaboration and field on error. FedProx (`strategy.params.mu`) is applied by libtorch workers since 1.7.2; before, libtorch workers ignored it and FedProx behaved like FedAvg.

#### tiles: image tiles on a fusion collaboration

**New in 1.7.2.** A fusion collaboration can cut every image into a grid of **tiles**. Each member worker learns from one tile, so it is a small model on a small input that a weak edge device can run. The source sends each member only its tile, and the fuser combines the members' predictions into one prediction that sees the whole image. The friendly explanation is on [Image Tiles and Fusion](Image-Tiles-and-Fusion).

```json
"collaborations": [{
  "name": "quadrantTiles",
  "paradigm": "fusion",
  "roles": { "members": ["tile_0", "tile_1", "tile_2", "tile_3"], "fuser": ["fuser"] },
  "strategy": { "name": "sum_prob" },
  "tiles": { "image": "1x16x16", "grid": "2x2", "overlap": 0 }
}]
```

| Field | Values | Meaning |
|---|---|---|
| `image` | `"CxHxW"`, `"HxW"` (C = 1) or a list | Size of one sample's image: the first C x H x W values of every row. |
| `grid` | `"RowsxCols"` or a list | Number of tile rows and columns. |
| `overlap` | integer >= 0, default 0 | Pixels shared by neighbouring tiles (context across tile borders). |
| `assignment` | `{member: tile index}`, optional | Which tile each member takes. Default: member *i* of `roles.members` takes tile *i*. Several members may share a tile. |

All tiles have the same size, so all members can share one model. A 16x16 image in a 2x2 grid gives four 8x8 tiles, so each member model takes `"input_tensor_shape": [batch, 1, 8, 8]`, as in [examples/tiles_fusion_synthetic](https://github.com/leondavi/NErlNet/tree/master/examples/tiles_fusion_synthetic). Tiles are numbered row-major (`index = row x Cols + col`).

<details>
<summary><b>Tile geometry and validation rules</b></summary>

- Tile height `TH = ceil((H + (Rows - 1) x overlap) / Rows)` (width likewise). Tile row *r* starts at `round_half_up(r x (H - TH) / (Rows - 1))`, so the tiles are spread evenly and together cover every pixel. Examples: a 28x28 image in a 2x2 grid gives four 14x14 tiles; in 3 rows, three 10x28 strips starting at rows 0, 9 and 18; a 16x16 image in a 2x2 grid with `overlap: 2` gives four 9x9 tiles starting at 0 and 7.
- A tile keeps the CHW order: `[C x TH x TW tile | labels]`.
- Errors (the main server on every device, and `ApiServer.validate_jsons()` before deployment): unknown keys, non-positive sizes, a grid larger than the image, an overlap without several tiles, a members count that differs from the number of tiles (without `assignment`), assignment indices out of range or naming non-members, and `tiles` in a paradigm other than `fusion`.
- Warning: a member whose `input_tensor_shape` does not match its tile.
- Workers outside the collaboration receive the whole batch. A source whose rows are shorter than C x H x W does not send the batch to the member and logs the error.

</details>

The concepts are explained in [Federated Learning Explained](Federated-Learning-Explained); the exhaustive reference with update rules is [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md).

### nerlnetSession

**New in 1.7.2.** Optional object `{"id": "...", "name": "..."}` that names the session a deployment starts. You normally do not write it: the Python `ApiServer` sends the session id and name with every deployment. See [Nerlnet App Flow](Nerlnet-App-Flow#sessions-several-experiments-per-start).

---

## Connection map (conn_*.json)

The connection map says which entity plugs into which router, and optionally how each link behaves. A single router with everything attached looks like this:

```json
{
  "connectionsMap": { "router_1": ["mainServer", "source_1", "source_2", "client_1", "client_2"] },
  "linksProperties": { "default": { "latencyMs": 0 }, "router_1->client_2": { "latencyMs": 20, "jitterMs": 5 } },
  "routing": { "linkCosts": { "default": 1 } }
}
```

### connectionsMap

Required. A map from each router to the list of entities it is directly connected to.

- Every listed entity is connected to the router **in both directions**; you list a link once.
- Routers are connected to each other by listing one router in another's list (`"router_1": ["router_2"]`).
- Listing `mainServer` also connects the router to `apiServer`.
- The resulting graph must be **strongly connected** (every entity can reach every other entity), otherwise deployment fails with "not all entities connected".

A ring of four routers (from [examples/routing_ring](https://github.com/leondavi/NErlNet/tree/master/examples/routing_ring)): the main server and `source_1` sit on `router_1`, both clients on `router_3`, so traffic can go either way around the ring.

```json
"connectionsMap": {
  "router_1": ["mainServer", "source_1", "router_2"],
  "router_2": ["router_3"],
  "router_3": ["client_1", "client_2", "router_4"],
  "router_4": ["router_1"]
}
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/network-and-experiment-configuration-json-files-2-dark.png">
  <img src="images/figures/network-and-experiment-configuration-json-files-2-light.png" alt="The connectionsMap of examples/routing_ring next to the graph it describes: router_1 to router_4 in a ring, mainServer and source_1 on router_1, client_1 and client_2 on router_3.">
</picture>

*A ring of four routers, from the connection map to the graph.*

### linksProperties

Optional per-link network emulation. Say you want to know how your federated experiment copes with a 1 Mbit/s link that drops 5 % of the data, but you only have a laptop. `linksProperties` lets you describe that link, and every message on it is then delayed, throttled or lost as you asked.

Latency, jitter, bandwidth, loss, queue limits and outages are applied by the sending side of each link. Keys are `"default"` (applies to every link not listed), `"A->B"` (one direction) or `"A<->B"` (both directions). The two entities must be adjacent in the connection map. Most experiments only need `latencyMs`, `bandwidthKbps` and `lossPct`.

| Property | Unit | Default | Meaning |
|---|---|---|---|
| `latencyMs` | ms | `0` | Added one-way delay. |
| `jitterMs` | ms | `0` | Uniform random variation of the delay (the link stays first-in first-out). |
| `bandwidthKbps` | kbit/s | `0` (unlimited) | Token-bucket bandwidth limit. |
| `lossPct` | percent 0..100 | `0` | Probability that a message is lost. |
| `queuePkts` | messages | `0` (unlimited) | Emulated queue limit of the link. |
| `lossClasses` | list of `control`, `fl`, `data`, `bulk` | `["data"]` | Traffic classes subject to emulated loss. |
| `outages` | `[[startMs, endMs], ...]` | none | **New in 1.7.2.** Windows during which the link is down (useful to test failover), in milliseconds from the moment the transport is configured. Windows satisfy `0 <= startMs < endMs`, any order, no overlap. While a window is open every request on the link fails as `connect_failed` without being sent. |

Values are numbers or numeric strings, all >= 0. `"default"` overrides the built-in defaults, and each link entry overrides the resulting default.

```json
"linksProperties": {
  "default":  { "latencyMs": 2 },
  "router_1<->router_2":  { "bandwidthKbps": 1000, "latencyMs": 30, "jitterMs": 5 },
  "router_2->client_1":   { "lossPct": 5, "lossClasses": ["data"] },
  "router_2->router_1":   { "outages": [[20000, 35000]] }
}
```

> **Mixed versions.** Devices older than 1.7.2 refuse a conn file that uses `outages` (`unknown_property`). Deploy the same release on every device when you use it.

How emulation fits into the transport is explained in [Transport Layer Explained](Transport-Layer-Explained).

### routing

**New in 1.7.2.** Optional rules for choosing paths: make some links more expensive, or pin the route to one destination. You need this section only when you have several routers and want traffic to avoid a link or follow a fixed path. Older devices ignore it.

| Key | Values | Default | Meaning |
|---|---|---|---|
| `linkCosts` | `{"default" \| "A->B" \| "A<->B": 1..65535}` | every link 1 (hop count) | Cost per directed link. With costs present both policies use Dijkstra with transit through routers only. |
| `staticRoutes` | `{router: {destination: nextHop}}` | none | Overrides the router's policy for one destination. The next hop must be a neighbour of the router and either a router or the destination itself. |
| `nextHopWeights` | `{router: {neighbour: 1..100}}` | none | Validated only; not applied yet (equal weights are used). |

```json
"routing": {
  "linkCosts":    { "default": 1, "router_1<->router_2": 2, "router_1<->router_4": 2 },
  "staticRoutes": { "router_3": { "mainServer": "router_4", "apiServer": "router_4" } }
}
```

See [Router Policies](Router-Policies) for how next hops are chosen and validated.

---

## Experiment flow (exp_*.json)

The experiment flow is the script of your experiment, like a lesson plan: which dataset to use, which phases to run (training, prediction) and, in each phase, which rows each source streams to which workers. It is read by the Python `ApiServer` (and NerlWorld) and never reaches the devices: the `ApiServer` cuts the dataset into one piece per source and phase and sends each piece to its source.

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
| `experimentType` | `"classification"` in every bundled example; confusion matrices, accuracy and the per-class metrics require it. For a regression model use `"regression"` and read the errors with `Stats.get_predict_regression_stats()` (MSE, RMSE, MAE, R2); loss curves work for both. |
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
      { "sourceName": "source_1", "startingSample": "0",    "numOfBatches": "120", "workers": "worker_1,worker_2", "nerltensorType": "float" },
      { "sourceName": "source_2", "startingSample": "6000", "numOfBatches": "60",  "workers": "worker_3,worker_4", "nerltensorType": "float" }
    ]
  },
  {
    "phaseName": "prediction_phase",
    "phaseType": "prediction",
    "sourcePieces": [
      { "sourceName": "source_2", "startingSample": "9000", "numOfBatches": "60", "workers": "worker_1,worker_2,worker_3,worker_4", "nerltensorType": "float" }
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

One CSV holds all the data of an experiment, training and prediction rows alike. Each row is one sample: `numOfFeatures` feature values followed by `numOfLabels` label values (one-hot for classification). For images, the features are the pixels in CHW order (see [Image input](#image-input)). Values are numeric; a first row with a non-numeric cell is detected as a header row and skipped.

```
0.4758,-0.5753,1.5795,2.1448,0.9589,1,0,0
-1.0876,-1.4644,0.9377,1.2615,0.6525,1,0,0
```

Datasets of the Nerlnet Hugging Face organization can be downloaded with `ApiServer.download_dataset(i)` into `$NERLNET_DATA_DIR` (default `~/.cache/nerlnet/data`). See [Python API](Python-API).

---

## Checking a configuration

Catching a mistake before deployment saves you a failed run. You have four places that check the files, and they use the same rules:

- **NerlDesigner** validates the cluster live while you edit it, with one-click fixes for many messages.
- **Python**: `ApiServer.validate_jsons(dc, conn)` checks `linksProperties`, all routing keys and the image `tiles` with the same messages the main server uses, and `ApiServer.initialization()` runs it first (errors raise `NerlnetConfigError`).
- **Command line**: print every router's routing table and all messages:

```bash
python3 src_py/apiServer/router_policies.py dc_mine.json conn_mine.json
```

- **On the devices**: each device parses the files at deployment and refuses an invalid `nerlnetSettings`, `linksProperties`, routing (`invalid_routing`) or collaboration configuration (including `tiles`), logging the reason.

## If something looks off

- **"not all entities connected" at deployment.** The connection map leaves an entity unreachable. Every entity must be listed under some router, and routers must be linked to each other.
- **A `batchSize` error.** `batchSize` in the experiment flow must equal `nerlnetSettings.batchSize` in the DC file.
- **A device says it cannot find itself.** No device in the DC file has this machine's address. Start Nerlnet with `--device-ip`, or fix `ipv4`.
- **An entity cannot open its port.** Two entities on the same device share a port, or another program uses it. NerlDesigner flags port conflicts.
- **A worker reports a shape error.** `input_tensor_shape` does not match `numOfFeatures`, or, for a tile member, the tile size. See [Workers](Generic-Worker).
- **Files with short names such as `r1` or `w1`.** They work exactly like `router_1` or `worker_1`; names are free text.

## Where files live

- The `ApiServer`, NerlDesigner and NerlWorld list every `dc_*`, `conn_*` and `exp_*` file under the **JSON directories**: by default the repository's `inputJsonsFiles` and `~/.nerlnet/json`. The list is shared in `~/.nerlnet/settings.json` (`ApiServer.add_json_dir(path)`, `get_json_dirs()`).
- An example folder (such as `examples/local_single_machine`) can hold all three files plus its CSV; paths inside are relative to the files.
- At deployment the DC and conn files are copied to each device's private runtime directory (`jsons/dc.json`, `jsons/conn.json`).

## Next steps

- [NerlDesigner](NerlDesigner): build these files visually
- [Workers](Generic-Worker): `train_params`, the layer DSL and ONNX models
- [Image Tiles and Fusion](Image-Tiles-and-Fusion): one image, several small models
- [Sensors and Data Sources](Sensors-and-Data-Sources): source types, policies and live sensors
- [Router Policies](Router-Policies): ECMP, link costs, static routes, QoS and failover
- [Nerlnet App Flow](Nerlnet-App-Flow): what happens to these files at runtime
- [Examples](Examples): complete file sets you can copy
