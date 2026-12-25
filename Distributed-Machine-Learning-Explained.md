# Distributed Machine Learning, Explained

You have heard that machine learning can be "distributed", and you want to know what that really means before you touch any configuration file. Maybe you have a few small boards on your desk, maybe only a laptop. Either way, this page is the place to start.

We explain the idea in plain language first, with an everyday analogy, and then follow one batch of data through a real Nerlnet cluster that runs on a single computer. By the end you will know the vocabulary the rest of the wiki uses, and you will be ready for the [Quick Start](Quick-Start).

**What you will learn**

- Why anyone would spread learning over many machines, and what it costs.
- The main ways to split the work, and which of them Nerlnet supports.
- The Nerlnet building blocks (device, source, router, client, worker, main server) and how a batch of data travels through them.
- What a run reports, and how to try it yourself.

---

## Why spread learning over many machines?

Imagine a city with a thousand traffic cameras. You want a model that recognises congestion.

The classic approach is to copy every video frame to one big server and train there. That works on paper. In practice it runs into four walls:

- **The data is born at the edge.** Cameras, phones, robots and sensors produce data far from the data centre. Shipping all of it costs bandwidth, money and time.
- **Some data should not move.** Medical records, factory telemetry or home sensors may be private or regulated.
- **One machine is not enough.** Training can be too slow for a single computer, and a single server is a single point of failure.
- **Decisions are needed locally.** A robot that waits for a round trip to the cloud reacts late.

Distributed machine learning gets around these walls by **bringing the computation to the data**. Many small machines each learn from what they see, and they cooperate by exchanging messages.

### An everyday analogy: a study group

Think of four students preparing for the same exam.

- Each student reads **different chapters**, and they meet to share notes. They cover the book faster. That is **data parallelism**: same task, different data.
- They meet every evening and merge their notes into one master copy. That is close to **federated learning**: local work, periodic averaging.
- They never meet as a group, but each one phones a neighbour now and then. Knowledge still spreads. That is **gossip learning**.
- Each student studies alone, and on exam day they vote on every answer. That is **prediction fusion**, also called an ensemble.

All four patterns exist in Nerlnet.

The study group also shows the price: meetings take time. In distributed learning the meetings are network messages, and **communication is usually the bottleneck**, not computation. That is why Nerlnet measures the network as carefully as the models.

---

## The main ways to split the work

The figure shows the five patterns side by side. In every one of them the data is split; what changes is what the machines send each other.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/distributed-machine-learning-explained-1-dark.png">
  <img src="images/figures/distributed-machine-learning-explained-1-light.png" alt="Five panels: independent workers exchange nothing; federated clients send updates to a server; hierarchical workers report to aggregators and a global server; gossip peers exchange models with neighbours; fusion members send predictions to a fuser.">
</picture>

*The main ways to split the work. Every pattern except split learning is a Nerlnet collaboration.*

The table says what is split, what travels, and how you get each pattern in Nerlnet. If you only remember one row, remember the first: by default every worker learns on its own, and you add collaboration when you want it.

| Pattern | What is split | What is exchanged | In Nerlnet |
|---|---|---|---|
| Independent workers | The data stream | Nothing between workers; results go to the main server | Yes: every worker trains its own model on the batches it receives |
| Data parallel, centralised (federated) | The data | Model weights or updates, through a server | Yes: `federated` collaborations, in synchronous rounds or buffered (asynchronous), see [Federated Learning, Explained](Federated-Learning-Explained) |
| Hierarchical | The data, grouped by site | Updates go to a local aggregator, then to a global server | Yes: `hierarchical` collaborations |
| Decentralised (gossip) | The data | Models between neighbours, no server | Yes: `gossip` collaborations, optionally ending in an exact consensus |
| Ensemble (fusion) | The data, or the pixels of each image (tiles) | Predictions, combined by a fuser | Yes: `fusion` collaborations, optionally with [image tiles](Image-Tiles-and-Fusion) |
| Model parallel / split learning | The layers of one model | Activations and gradients | Not implemented; split learning is on the roadmap in [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#limitations-and-roadmap) |

### What makes it hard

It is worth being honest about the difficulties, because they are exactly what Nerlnet helps you study:

- **Bandwidth and latency.** A model update can be megabytes, and edge links can be slow, far away or shared. [Quantization and Wire Precision](Quantization-and-Wire-Precision) shows how Nerlnet shrinks messages.
- **Stragglers.** The slowest device can hold everyone back if the protocol waits for it. Nerlnet's federated rounds have deadlines and a minimum participation for this reason, and buffered aggregation (1.7.4) does away with waiting altogether.
- **Non-IID data.** Each device sees a different slice of the world: one camera sees a highway, another a school street. Models trained on such skewed data disagree. Nerlnet can create skew on purpose so you can study it.
- **Failures and messy networks.** Messages can be delayed or lost, and links break. [Transport Layer, Explained](Transport-Layer-Explained) covers what Nerlnet guarantees and how to emulate bad links; [Router Policies](Router-Policies) shows how routers spread traffic and detour around a dead link.
- **Privacy.** Keeping raw data local helps, but model updates can still leak information. Nerlnet offers differential privacy for collaborations.

---

## How Nerlnet models a distributed system

Nerlnet builds a cluster out of a few building blocks called **entities**. An entity is a small HTTP server (written in Erlang/OTP on top of Cowboy) with its own name and port. Every entity lives on a **device**, which is simply a machine identified by its IPv4 address.

Many entities can share one device. That is the trick that lets you develop the whole cluster on `127.0.0.1` and later spread it over real machines without touching the model.

Here are the five kinds of entity, in plain words. The [Glossary](Glossary) has one-line definitions of every other term you meet.

| Entity | Its job, in plain words |
|---|---|
| **Main server** (with its **API endpoint**) | The conductor. It deploys the cluster, starts and stops phases, and collects losses, predictions and statistics. The API endpoint (`apiServer`) is the door through which NerlWorld, Jupyter or your Python script talk to it. |
| **Router** | The post office. It forwards messages between entities along the links of the connection map. |
| **Source** | The data feeder. It receives a slice of a CSV file (or reads a live sensor) and streams it to its target workers in batches. |
| **Client** | The host of workers on a device. It receives batches and hands them to its workers. |
| **Worker** | The learner. A neural network running in libtorch or ONNX Runtime that trains on batches and produces predictions. |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/distributed-machine-learning-explained-2-dark.png">
  <img src="images/figures/distributed-machine-learning-explained-2-light.png" alt="The single-machine example: the API endpoint drives mainServer; router_1 connects mainServer, source_1, source_2, client_1 and client_2; client_1 hosts worker_1 and worker_2, client_2 hosts worker_3 and worker_4; all on device local, 127.0.0.1.">
</picture>

*The five building blocks in the single-machine example: conductor, post office, data feeders, hosts and learners.*

This is the exact shape of the single-machine example you will run in the [Quick Start](Quick-Start): one router, two sources, and two clients with two workers each, all on one computer.

### Three files describe an experiment

You never program these entities directly. You describe the experiment in three JSON files, and Nerlnet does the rest:

| File | Answers the question |
|---|---|
| `dc_<name>.json` (distributed config) | Which devices exist, which entities live on each device, which workers each client hosts, the model definitions and any collaborations. |
| `conn_<name>.json` (connection map) | Which entity is attached to which router, optional per-link network emulation (`linksProperties`) and routing options (`routing`). |
| `exp_<name>.json` (experiment flow) | The dataset, the phases (training and prediction) and which rows each source streams to which workers. |

You can write them by hand, but most people design them in [NerlDesigner](NerlDesigner) and run them in [NerlWorld](NerlWorld). Every key is documented in [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files).

### The journey of one batch

Let us follow one batch through the single-machine example. Its dataset has 5 features and 3 classes, and batches hold 50 rows.

1. **Deployment.** You start Nerlnet on your computer and press **Run experiment** in NerlWorld (or call `send_jsons_to_devices()` from Python). The main server reads the distributed config and brings up `router_1`, `source_1`, `source_2`, `client_1` and `client_2`, with their four workers.
2. **The phase starts.** The main server announces the training phase. The API endpoint ships `source_2` its slice of the CSV: 60 batches' worth of rows, meant for `worker_3` and `worker_4`.
3. **Packing.** `source_2` cuts its next 50 rows into a batch and packs it as a **NerlTensor**, Nerlnet's compact binary tensor format. It is float32 by default; float16, bfloat16, uint8 and int8 save bandwidth (see [Quantization and Wire Precision](Quantization-and-Wire-Precision)).
4. **Travel.** The batch goes from `source_2` to its post office, `router_1`. The router looks up the next hop for `client_2` and hands the batch on. In a bigger cluster it might cross several routers, each choosing the next hop by its [router policy](Router-Policies).
5. **Learning.** `client_2` gives the batch to `worker_3`. The worker runs one training step and reports its loss, which travels back through `router_1` to the main server. NerlWorld draws it as one more point on `worker_3`'s loss curve.
6. **The phase ends.** When every source has sent its last batch, the main server closes the phase. A prediction phase works the same way, except that workers return predictions instead of losses.
7. **Results.** The main server collects the statistics (messages, bytes, drops per entity and per link, timing), and the API endpoint turns them into tables and plots.
8. **The session ends.** The devices tear the experiment down but keep Nerlnet running, ready for your next experiment.

**What you'll see:** in NerlWorld, four loss curves falling during training, then accuracy and a confusion matrix per worker after the prediction phase.

### How a source shares its data

A source chooses which of its target workers gets each batch. That choice is its **policy**:

- **broadcast** (policy `"0"`): every batch to every target;
- **round robin** (`"1"`): the targets take turns;
- **random** (`"2"`): a random target per batch.

The single-machine example uses two of them on purpose. `source_1` deals batches round robin to `worker_1` and `worker_2`, so they learn from different halves of its data. `source_2` broadcasts, so `worker_3` and `worker_4` receive identical batches and, with the same seed, end with identical results. Comparing the two pairs is a nice first experiment.

### Learning alone, or learning together

Out of the box, every worker learns alone: same model architecture, different data, no weight exchange. That is already useful, for example to compare what each edge device learns from its own view.

When you want workers to **learn together**, you add a `collaborations` section to the distributed config (or let NerlDesigner's wizard do it). The same workers can then form a federated star, a two-tier hierarchy, a gossip ring or a voting ensemble, without changing the model itself. A voting ensemble can even split each image into tiles, one per worker; see [Image Tiles and Fusion](Image-Tiles-and-Fusion).

These patterns get their own pages: [Federated Learning, Explained](Federated-Learning-Explained) and [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

---

## What you can measure

Nerlnet is built for research, so every run tells you what happened, not only the final accuracy. You can ignore most of this on your first run and come back when you have a question:

- **How well the models learned:** loss per worker over time, and prediction quality per worker and class (confusion matrices, accuracy as the share of correctly classified samples, F1), or MSE, RMSE, MAE and R2 for regression.
- **How long it took:** training and prediction time per worker.
- **What the network carried:** messages and bytes sent and received, and drops, for every source, router, client and the main server. Client performance statistics measure the Nerlnet VM rather than the whole machine.
- **Which way traffic went:** per router, what it forwarded and through which neighbour (`get_router_stats()`, `get_route_stats()`), and per link, counters such as `bytes_sent`, `retries` and drops (`Stats.get_link_stats()`).
- **How a collaboration went:** one record per round with participants, stragglers, samples, bytes up and down, and update norms.

See [Statistics and Results](Statistics-and-Results) and the [Python API](Python-API).

---

## Try it yourself

1. Install Nerlnet: [Installation and Setup](Installation-and-Setup).
2. Run the single-machine example: [Quick Start](Quick-Start). Every entity runs on your computer; on a laptop both phases take a few seconds, plus the time Nerlnet needs to start.

   **What you'll see:** loss curves for `worker_1` to `worker_4`, then accuracy around 92 to 94 % on the held-out rows.
3. Compare `worker_1`/`worker_2` (round robin) with `worker_3`/`worker_4` (broadcast). The README of [examples/local_single_machine](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md) lists the expected numbers.
4. Run its `fedavg/` variant to watch workers learn together. You do not need to restart Nerlnet in between.

**If something looks off:** if a worker's loss does not fall at all, compare your files with the example; the [Troubleshooting](Troubleshooting) page lists the usual causes.

## Next steps

- [Federated Learning, Explained](Federated-Learning-Explained)
- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge)
- [Transport Layer, Explained](Transport-Layer-Explained)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision)
- [Nerlnet Design](Nerlnet-Design) and [Glossary](Glossary)
