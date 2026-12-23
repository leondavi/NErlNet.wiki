# Distributed Machine Learning, Explained

Distributed machine learning means training and running a model on several machines that each do part of the work and talk to each other over a network. This page explains the idea in plain language first, with everyday analogies and small diagrams, and then shows exactly how Nerlnet turns the idea into a cluster you can run on one laptop or on many edge devices.

**What you will learn**

- Why anyone would spread learning over many machines, and what it costs.
- The main ways to split the work, and which of them Nerlnet supports.
- The Nerlnet vocabulary (device, source, router, client, worker, main server) and how a batch of data travels through a cluster.
- Where to go next to try it yourself.

---

## Why spread learning over many machines?

Imagine a city with a thousand traffic cameras. You want a model that recognises congestion. The classic approach is to copy every video frame to one big server and train there. That works on paper, but in practice:

- **The data is born at the edge.** Cameras, phones, robots and sensors produce data far from the data centre. Shipping all of it costs bandwidth, money and time.
- **Some data should not move.** Medical records, factory telemetry or home sensors may be private or regulated.
- **One machine is not enough.** Training can be too slow for a single computer, and a single server is a single point of failure.
- **Decisions are needed locally.** A robot that waits for a round trip to the cloud reacts late.

Distributed machine learning answers these problems by **bringing the computation to the data**: many small machines each learn from what they see, and they cooperate by exchanging messages.

### An everyday analogy: a study group

Think of four students preparing for the same exam.

- If each student reads **different chapters** and they meet to share notes, they cover the book faster. That is **data parallelism**: same task, different data.
- If they agree to meet every evening and merge their notes into one master copy, they are doing something close to **federated learning**: local work, periodic averaging.
- If they never meet as a group but each one phones a neighbour now and then, knowledge still spreads. That is **gossip learning**.
- If each student studies alone, and on exam day they vote on every answer, that is **prediction fusion** (an ensemble).

All four patterns exist in Nerlnet. The study group also shows the price: meetings take time. In distributed learning the meetings are network messages, and **communication is usually the bottleneck**, not computation.

---

## The main ways to split the work

| Pattern | What is split | What is exchanged | In Nerlnet |
|---|---|---|---|
| Independent workers | The data stream | Nothing between workers; results go to the main server | Yes: every worker trains its own model on the batches it receives |
| Data parallel, centralised (federated) | The data | Model weights or updates, through a server | Yes: `federated` collaborations, see [Federated Learning, Explained](Federated-Learning-Explained) |
| Hierarchical | The data, grouped by site | Updates go to a local aggregator, then to a global server | Yes: `hierarchical` collaborations |
| Decentralised (gossip) | The data | Models between neighbours, no server | Yes: `gossip` collaborations |
| Ensemble (fusion) | The data | Predictions, combined by a fuser | Yes: `fusion` collaborations |
| Model parallel / split learning | The layers of one model | Activations and gradients | Not implemented; split learning is on the roadmap in [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#limitations-and-roadmap) |

```mermaid
flowchart LR
    subgraph Independent
        A1["worker"]
        A2["worker"]
    end
    subgraph Federated
        S["server"] --- B1["client"]
        S --- B2["client"]
        S --- B3["client"]
    end
    subgraph Gossip
        G1["peer"] --- G2["peer"]
        G2 --- G3["peer"]
        G3 --- G1
    end
```

### Things that make distributed learning hard

- **Bandwidth and latency.** A model update can be megabytes; edge links can be slow, far away or shared. See [Quantization and Wire Precision](Quantization-and-Wire-Precision) for how Nerlnet shrinks messages.
- **Stragglers.** The slowest device can hold everyone back if the protocol waits for it. Nerlnet's federated rounds have deadlines and minimum participation for this reason.
- **Non-IID data.** Each device sees a different slice of the world (one camera sees a highway, another a school street). Models trained on skewed data disagree. Nerlnet can create such skew on purpose so you can study it.
- **Failures and messy networks.** Messages can be delayed, reordered or lost. The [Transport Layer](Transport-Layer-Explained) explains what Nerlnet guarantees and how to emulate bad links.
- **Privacy.** Keeping raw data local helps, but model updates can still leak information. Nerlnet offers differential privacy for collaborations.

---

## How Nerlnet models a distributed system

Nerlnet describes a cluster with a small set of building blocks called **entities**. Each entity is a small HTTP server (written in Erlang/OTP on top of Cowboy) with its own port, and every entity lives on a **device**, which is simply a machine identified by its IPv4 address. Many entities can share one device, so the whole cluster can run on `127.0.0.1` for development and later spread over real machines without changing the model.

| Entity | Role in plain words |
|---|---|
| **Main server** (with its **API endpoint**) | The conductor. It deploys the cluster, starts and stops phases, and collects losses, predictions and statistics. The API endpoint (`apiServer`) is how NerlWorld, Jupyter or your Python script talk to it. |
| **Router** | The post office. It forwards messages between entities according to the connection map. |
| **Source** | The data feeder. It receives a slice of a CSV file (or reads a live sensor) and streams it as batches to its target workers. |
| **Client** | The host of workers on a device. It receives batches and hands them to its workers. |
| **Worker** | The learner. A neural network running in libtorch or ONNX Runtime that trains on batches and produces predictions. |

```mermaid
flowchart LR
    API["API endpoint<br/>NerlWorld / Jupyter"] <--> MS["Main server"]
    MS <--> R1["Router r1"]
    S1["Source s1"] --> R1
    S2["Source s2"] --> R1
    R1 --> C1["Client c1<br/>workers w1, w2"]
    R1 --> C2["Client c2<br/>workers w3, w4"]
```

This is the exact shape of the single-machine example: one router, two sources and two clients with two workers each, all on one computer. The README of [examples/local_single_machine](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md) shows the same picture.

### Three files describe an experiment

| File | Answers the question |
|---|---|
| `dc_<name>.json` (distributed config) | Which devices exist, which entities live on each device, which workers each client hosts, the model definitions and any collaborations. |
| `conn_<name>.json` (connection map) | Which entity is attached to which router, and optional per-link network emulation (`linksProperties`). |
| `exp_<name>.json` (experiment flow) | The dataset, the phases (training and prediction) and which rows each source streams to which workers. |

You can write them by hand, but most people design them in [NerlDesigner](NerlDesigner) and run them in [NerlWorld](NerlWorld). Every key is documented in [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files).

### The life of a batch

1. You start Nerlnet on every device and send the three JSON files from NerlWorld or the Python `ApiServer`. The main server deploys the entities on their devices.
2. A **phase** begins, for example training. The API endpoint ships each source its part of the CSV.
3. Each source cuts its rows into batches and packs every batch as a **NerlTensor**, Nerlnet's compact binary tensor format (float32 by default, or float16, bfloat16, uint8 and others, see [Quantization and Wire Precision](Quantization-and-Wire-Precision)).
4. The batch travels source → router (→ more routers) → client. The client hands it to the target worker.
5. The worker trains on it (libtorch or ONNX Runtime) and reports the loss, which travels back to the main server.
6. When every source is done, the main server ends the phase. A prediction phase works the same way, but workers return predictions instead of losses.
7. Statistics (messages, bytes, drops per entity and per link, timing) are collected and the API endpoint turns them into tables and plots.

### How a source shares its data

A source decides which of its target workers gets each batch through its **policy**: send every batch to all targets (broadcast, policy `"0"`), deal batches in turn (round robin, `"1"`) or pick a random target (`"2"`). In the single-machine example, `s1` deals batches round robin to `w1` and `w2`, so they learn from different halves, while `s2` broadcasts, so `w3` and `w4` receive identical batches and, with the same seed, end with identical results.

### Independent learners versus collaborating learners

Out of the box, every worker learns alone: same model architecture, different data, no weight exchange. That is already a useful experiment, for example to compare what each edge device learns from its own view.

When you want workers to **learn together**, you add a `collaborations` section to the distributed config. The same workers can then form a federated star, a two-tier hierarchy, a gossip ring or a voting ensemble, without changing the model itself. These patterns are explained in [Federated Learning, Explained](Federated-Learning-Explained) and [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

---

## What you can measure

Nerlnet is built for research, so every run reports what happened, not only the final accuracy:

- Loss per worker over time and prediction quality per worker and class (confusion matrices, accuracy, F1).
- Communication per entity: messages and bytes sent and received, drops. **New in 1.7.2:** sources, routers and the main server report byte counts too (earlier releases reported 0 for them), and client performance statistics measure the Nerlnet VM rather than the whole machine.
- Per-link counters such as `bytes_sent`, `retries` and drops (`Stats.get_link_stats()`).
- For collaborations: one record per round with participants, stragglers, samples, bytes up and down, and update norms.

See [Statistics and Results](Statistics-and-Results) and the [Python API](Python-API).

---

## Try it yourself

1. Install Nerlnet: [Installation and Setup](Installation-and-Setup).
2. Run the single-machine example: [Quick Start](Quick-Start). It takes a few seconds and every entity runs on your computer.
3. Compare `w1`/`w2` (round robin) with `w3`/`w4` (broadcast) in the results: the README of [examples/local_single_machine](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md) lists the expected numbers.
4. Run its `fedavg/` variant to see workers learn together.

## See also

- [Federated Learning, Explained](Federated-Learning-Explained)
- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge)
- [Transport Layer, Explained](Transport-Layer-Explained)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision)
- [Nerlnet Design](Nerlnet-Design) and [Glossary](Glossary)
