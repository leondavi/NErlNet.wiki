# What's new in Nerlnet

You used an earlier Nerlnet, or you are about to try it for the first time, and you want to know what the latest releases change for you. This page starts with **1.7.4**, then **1.7.3**, and then walks through **1.7.2**, the larger release they build on. Each section says what changed, why it matters, and where to read more.

The complete list of changes is in the [changelog](https://github.com/leondavi/NErlNet/blob/master/docs/CHANGELOG.md).

## Nerlnet 1.7.4

1.7.4 "Serotonin" completes the federated learning roadmap, makes the link between the API endpoint and the main server faster and much harder to break, teaches the routing check about failover detours, and puts every entity's name inside its sphere in both apps. Your experiment files keep working exactly as before: every new feature is one setting you turn on when you want it.

### Federated learning that keeps up with real devices

Real fleets are uneven: some devices are fast, some are slow, and links are never free. Five additions are built for exactly that.

- **Nobody waits for the slowest device.** With `"round": {"mode": "buffered"}` a federated collaboration stops working in rounds (FedBuff). Clients keep training, and the server builds a new global model as soon as it holds updates from `buffer_size` clients, counting stale updates a little less and dropping those older than `max_staleness` versions. It works with FedAvg, FedProx, the server optimizers, every compression codec and differential privacy. The default stays `sync`.
- **Accuracy, round by round.** Every round now reports `global_accuracy` next to `global_loss`, measured in the same forward pass, on data the new global model has not trained on yet, at no extra cost. libtorch and ONNX Runtime workers report it for classification models, and NerlWorld charts it.
- **Gossip you can watch, and a final agreement.** Every gossip mix reports which neighbours were mixed and how far the peers still disagree. Add `"final_consensus": "average"` to the topology and every peer ends the phase with exactly the same model, on any connected graph.
- **Four times lighter downloads.** `"compression": {"downlink": "delta_int8"}` sends only the int8 change of the global model, and every client rebuilds the server's model bit for bit. In the FedAvg example the downlink carried 3.9x fewer bytes with the same loss curve. Clients that are behind get the full model automatically.
- **Robust aggregation in constant memory.** Median, trimmed mean and Krum no longer copy every update to double precision: 64 updates of a 1M-weight model need about 4 MB of extra memory instead of 524 MB, Krum is about 3x faster, the median and trimmed mean give exactly the same results as before, and Krum distances are now identical on every platform.

We also corrected how `round.final_sync` was described: clients whose data ends in the same round end on the same model, while a client whose data ends earlier keeps the model of its own final round.

Read more: [Federated Learning Explained](Federated-Learning-Explained#nobody-waits-buffered-aggregation), [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge#pattern-3-gossip-no-server-at-all), [Quantization and Wire Precision](Quantization-and-Wire-Precision#reference-downlink-codecs), [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md).

### A faster, sturdier link between the API endpoint and the main server

Your notebook or NerlWorld talks to the main server all the time: it uploads the data, starts every phase and receives every result. This link got a full review with a benchmark and fault injection on a real node.

- **Uploads are 3 to 6 times faster.** 201 MB over 1 Gb/s now takes under 2 s instead of about 10 s. On a slow link, `NERLNET_CSV_ZLIB_LEVEL` trades speed for fewer bytes.
- **Connections stay open** (about 3x more messages per second on Linux), large json results are written about 30x faster, and phase results take about 60 % less memory.
- **Nothing lost when the API endpoint blinks.** If it restarts or is unreachable for a few seconds, the main server retries for up to 15 s, so no results and no end-of-phase ack go missing.
- **Clear answers instead of waiting forever.** A request the main server cannot serve while casting gets `409 Busy` at once, and a phase whose session ends, whose device is reset or whose node dies stops with a clear `NerlnetMainServerError` ("the session ended on device ...").
- **Optional allow-list.** `NERLNET_RECEIVER_ALLOWED_HOSTS` keeps other hosts on a shared network from failing or stopping your run.

Read more: [Transport Layer Explained](Transport-Layer-Explained#between-the-api-endpoint-and-the-main-server), [Troubleshooting](Troubleshooting#running-experiments), [Python API](Python-API).

### A routing check that covers failover detours

A frame rerouted around a failed link keeps its hop limit, and the detour can be longer than the normal path. Before, such a frame could expire without notice. Now, with failover on, validation also computes the longest path with one detour, and if `nerlnetSettings.routing.ttl` is too small for it you get a warning that names the path and the minimum TTL. NerlDesigner's *Raise the frame hop limit* quick fix handles it in one click. Configurations without failover validate exactly as before.

Read more: [Router Policies](Router-Policies#ordering-and-ttl).

### Names inside the spheres

In NerlDesigner, in NerlWorld's network map and in the SVG export, every entity sphere now shows its name inside, in high contrast, and grows to fit it, while spheres of one role keep one size so rows stay even. A name too long even for the largest sphere goes beside it in a small glass label with a dot in the sphere's colour, placed clear of everything else and shortened in the middle so `worker_12` stays `worker_12`. NerlWorld's run map now shows names and counters in full ("mainServer", "293 msgs in · 302 out") at normal window sizes.

Read more: [NerlDesigner](NerlDesigner#how-the-canvas-draws-a-cluster), [NerlWorld](NerlWorld#run).

### Friendlier apps and a clearer light theme

- **A plain New cluster wizard** in NerlDesigner (`Shift+Cmd+N`): four short steps (devices, workers and model, data flow, review) to a first cluster that passes validation as created.
- **Bundled examples stay as shipped.** An example opens as *Example (read-only)*; edit freely, and your first change or **Save a copy…** keeps your version as a copy in `~/.nerlnet/json`. Nothing is ever written into the examples, so they are always there to start over from.
- **A busy remote host offers a way forward.** When the main server's host is running someone else's experiment, NerlWorld shows *The main server host is busy* with **Reattach to the running experiment**, **Stop the run on the host…**, **Retry** and **Details**.
- **Clearer controls in the light theme:** checkboxes with a visible edge and an accent check mark, and visible edges on radio buttons, buttons and fields.
- NerlDesigner's collaboration inspector edits the buffered round and final consensus settings, and both apps offer exactly the runtime's compression codecs.

The website also has a [60-second Nerlnet film](https://leondavi.github.io/NErlNet/) on its home page, and a "Federated learning that keeps up with real devices" card.

Read more: [NerlDesigner](NerlDesigner#the-new-cluster-wizard), [NerlWorld](NerlWorld#when-the-main-server-host-is-busy), [Remote Controller](Remote-Controller#one-run-per-host).

### Upgrading from 1.7.3

1. Update every device: `nerlnet upgrade` (or the one-line install with `--version v1.7.4`). **What you'll see:** `nerlnet --version` prints `nerlnet 1.7.4 (Serotonin)`.
2. Nothing in your experiment files needs to change. Synchronous rounds, gossip without consensus and the existing compression settings behave as before.
3. If you use downlink `delta_int8`, run 1.7.4 on every device of the collaboration: older devices cannot decode downlink deltas.
4. If you run an ONNX Runtime federated client and want `global_accuracy`, regenerate its training artifacts with `src_py/onnxTools/generate_training_artifacts.py` (they now include the predictions output; older artifacts keep working without accuracy).
5. Optional, on a shared network: set `NERLNET_RECEIVER_ALLOWED_HOSTS` on the machine that runs the API endpoint (not `devices` behind NAT or a container bridge).

---

## Nerlnet 1.7.3

1.7.3 "Serotonin" lets you run NerlWorld on your computer while the main server runs on another host, makes the control plane and uploads much harder to break, and fixes a set of data-path, federated and transport problems found by reviewing the runtime. The apps also get friendlier for your first experiment.

### NerlWorld with the main server on another host

Say the devices and a strong machine sit in a lab, and you sit at home. NerlWorld can now run on your laptop while the main server and its API endpoint run on that machine, reached over SSH. NerlWorld starts `nerlnet bridge` on the host, uploads the models and the dataset once (cached by sha256, resumable, verified), streams the run to your screen and fetches the results into your local run folder, so Results, Compare and Export work unchanged.

- **Runs survive the connection.** On the host each run belongs to a *run host* started detached from your SSH login. If your Wi-Fi drops, the run goes on; NerlWorld reconnects by itself (2 s up to 60 s between tries, for 30 minutes) and replays the events it missed.
- **Detach, Reattach, Stop on host** on the Run page, and **Runs › Remote runs** after a restart, also for runs started from another computer.
- **The Doctor helps you set it up:** Doctor › Main server connection › Test connection checks the login, Nerlnet and Python on the host, the main server address, the API port and a bridge round trip, and turns ssh errors into fixes.
- Logins use your SSH keys only (`BatchMode=yes`); no password is asked or stored, and no secret goes on a command line.

Read more: [Remote Controller](Remote-Controller).

### Safer control plane and uploads

- **Uploads cannot disturb a running session.** Experiment files and models sent to a device are received into a private staging folder and installed only when complete. A rejected or interrupted upload leaves the running session's files in place.
- **One upload at a time** per device: a second one at the same moment gets `409 upload_in_progress`. A request may hold at most 256 parts and 16 GiB (`NERLNET_UPLOAD_MAX_PARTS`, `NERLNET_UPLOAD_MAX_TOTAL_MB`); above that the device answers `413`.
- **The token fails closed.** If you protect a cluster with a token file and that file is empty or its first line is blank, the device now refuses control requests instead of quietly turning the check off. Secrets are compared as bytes and whole; a token file other users can read is reported.
- **Remote input no longer crashes the main server**, logs cut a message at 64 K characters so a payload is never logged whole, error replies no longer show local paths, and a deployment message of a session that already ended no longer reaches the next session.
- A source `frequency` of 0, a negative number or text is refused when the DC file is checked, instead of crashing the source when it starts.

Read more: [Troubleshooting](Troubleshooting), [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

### Data path, federated learning and transport fixes

- **Timeouts no longer hang a phase or leak credits.** A prediction batch that timed out no longer stops the worker's buffer, and its flow-control credit is returned once (each timeout used to cost the source a credit for good).
- **Safer checkpoints.** A save is atomic, a checkpoint that does not fit the model leaves the model untouched, and a save or load requested while a worker is in degraded mode waits instead of blocking it.
- **Federated parameters are checked before deploy.** Strategy parameters (for example FedProx `mu`, FedAvgM `momentum`, trimmed mean `beta`, Krum `f`, Multi-Krum `m`) and participation numbers are validated by the main server and the Python API with the same messages; a parameter the strategy does not use gets a warning. Bad values used to crash the coordinator or a client during the run.
- **Federated, fusion and tiles fixes.** Hierarchical updates are rebuilt on the right base model, central differential privacy clips relative to the round base, hierarchical round records keep their role, FedProx keeps the right anchor after a rebase, and a fuser or gossip peer ignores predictions or models with other dimensions instead of crashing.
- **Frame wire fixes for large and slow messages.** A large chunked message that is still arriving after 30 s is delivered instead of dropped, a router waits at most 5 s per forwarded request, failover also works on emulated links, and idle deliverers release their memory.

Read more: [Federated Learning Explained](Federated-Learning-Explained), [Transport Layer Explained](Transport-Layer-Explained).

### Friendlier apps

- **NerlWorld:** a "Your first experiment" checklist on the Workspace step that ticks itself as you go; **Start Nerlnet & run** starts Nerlnet on the managed devices when they are not running yet; a command palette (`Cmd+K`, `Ctrl+K` on Linux) and a shortcuts window (`Cmd+/`); Results opens the newest run, and Compare offers "Compare the latest N runs".
- **NerlDesigner:** a first-cluster checklist, **Run in NerlWorld** first on the Run page and after a clean validation, and a Help menu that links this wiki.
- **Both apps:** small help buttons that explain a setting on hover and open the matching wiki page.
- **Fixed:** NerlDesigner offered federated strategy parameter names the runtime never reads (`server_momentum`, `trim_ratio`, `multi_k`). It now writes `momentum`, `beta` and `m`, renames the old names when it loads a file (with a note), and validates strategy and participation parameters with the runtime's rules.

The website also has a new interactive [state machines page](https://leondavi.github.io/NErlNet/state-machines.html): one phase across the main server, source, client and worker on a shared timeline you can play or step through.

Read more: [NerlWorld](NerlWorld), [NerlDesigner](NerlDesigner).

### Upgrading from 1.7.2

1. Update every device: `nerlnet upgrade` (or the one-line install with `--version v1.7.3`). **What you'll see:** `nerlnet --version` prints `nerlnet 1.7.3 (Serotonin)`.
2. If NerlDesigner wrote your collaborations, open and save them once: the strategy parameter names are corrected for you. Check the validation warnings for parameters a strategy does not use.
3. If you use a token file, make sure its first line holds the secret: an empty file now refuses control requests.
4. Check that every source has a positive `frequency`.

---

## Nerlnet 1.7.2

1.7.2 "Serotonin" is easier to install, lets one running cluster take experiment after experiment, puts routing under your control, teaches fusion to work with image tiles, and makes the numbers in your results match the textbook definitions. Late in the release it also made the faster frame wire the default and reworked the data path.

If you are upgrading from 1.7.1, read [Upgrading from 1.7.1](#upgrading-from-171) at the end: there is one renamed script and one change in how accuracy is computed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/whats-new-1-dark.png">
  <img src="images/figures/whats-new-1-light.png" alt="Six tiles: one-line install, sessions and discovery, router policies on a ring, image tiles with fusion, correct results, redesigned apps with bubble spheres.">
</picture>

*Nerlnet 1.7.2 at a glance.*

### Installing in one line

Installing Nerlnet used to mean cloning, reading options and choosing backends yourself, and guessing which libtorch build matches your GPU. Now one command does it on macOS, Debian and Ubuntu:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
```

- **It looks at your machine first.** The guided setup detects the OS, CPU, memory and disk, Apple Silicon or Intel, NVIDIA GPUs and the CUDA version the driver supports, Jetson and Raspberry Pi boards, and any libtorch or ONNX Runtime you already have. It then recommends a setup (for example libtorch with MPS and ONNX Runtime with CoreML on Apple Silicon) with download and disk sizes, and offers a short menu.
- **One script installs and builds.** `NerlnetBuild.sh` is merged into the installer: use `nerlnet build` or `./NerlnetInstall.sh build`, with the same options.
- **System packages with your consent.** On Debian and Ubuntu the installer shows the exact `sudo apt-get` command and runs it only after you say yes. On macOS it offers `brew install`.
- **The `nerlnet` command** gathers everything: `install`, `doctor`, `status`, `upgrade`, `build`, `run`, `discover`, `test`, `jupyter`, `designer`, `world` and more.

Read more: [Installation and Setup](Installation-and-Setup).

### Many experiments on one start, and finding devices on your LAN

Before 1.7.2, a running Nerlnet took one experiment; for the next one you restarted it on every device. With five devices and a sweep of ten variants, that was a lot of restarting. Now each deployment is a **session**. When an experiment ends, the devices tear it down (entities, links, models) and wait for the next one, while Nerlnet keeps running.

- NerlWorld ends the session after every run by default, so sweeps go from variant to variant without restarts. Its Cluster step has **New session**, **End session** and **Reset** buttons and shows the session of every device.
- From Python: `api.end_session()`, `api.set_auto_end_session(True)` and `api.device_sessions()`.
- New JSONs sent to a running cluster redeploy it, and the previous experiment's native models are released.

**Finding devices.** `nerlnet discover` lists the machines running Nerlnet on your LAN, with their version, state, current session and backends. NerlDesigner's **Discover hosts** panel adds them as devices of your cluster, and NerlWorld's **Discover & map** step points each device of the DC file at a discovered host for a run, without changing the file. Devices answer only requests from private addresses.

The API endpoint is now shown as part of the main server in both apps: placing or moving one moves both. The file format is unchanged.

Read more: [Nerlnet App Flow](Nerlnet-App-Flow), [Python API](Python-API), [Troubleshooting](Troubleshooting#several-machines).

### Router policies

With several routers there are often several paths between a source and a worker. Until now every router sent everything down the shortest one, so a parallel link could sit idle and one broken cable could stall a run. Each router now follows a **policy** you choose, and the runtime forwards by it:

- **Shortest path** (policy 0, the default, the same routes as earlier releases) or **equal-cost multipath** (policy 1, ECMP), which spreads destinations over parallel paths while keeping one fixed path per destination, so messages stay in order.
- **Link costs** and **static routes** in the connection map, to prefer some links or pin a path.
- A configurable **TTL** (hop limit) for frames.
- **Router QoS**: class weights and drop policies per router.
- **Failover** to precomputed loop-free alternates when a link dies, and **outage windows** to rehearse a failure on a lab bench.
- **Statistics** per router, route and link: what was forwarded, through which neighbour, and what was detoured or dropped. NerlWorld shows them live on its network map.

Everything is validated before deployment, with the same messages in the Erlang runtime, the Python API and NerlDesigner. The new example `examples/routing_ring` puts four routers in a ring and shows ECMP using both halves of it. Weighted ECMP (`nextHopWeights`) is planned; it is validated but not applied yet.

Read more: [Router Policies](Router-Policies).

### Image tiles on fusion collaborations

Say a camera image is too much for one small board, but you have four boards. A fusion collaboration can now cut every image into **tiles**. Each member worker learns from one tile, so a small device runs a small model on a small input, and the fuser combines the members' predictions into one that sees the whole image. The source cuts the tiles for every sending policy and for CSV as well as live camera sources. The fused prediction appears in the results as a regular worker.

The new example `examples/tiles_fusion_synthetic` cuts 16x16 images into four tiles: each member is right about half of the time, the fuser every time. NerlDesigner edits the tiles with a live preview, and NerlWorld shows the members and the fused prediction side by side. Older offline tile setups (`distributedSystemType` 7) keep working, their statistics were fixed, and NerlDesigner can convert them to fusion with tiles.

Read more: [Image Tiles and Fusion](Image-Tiles-and-Fusion).

### Results you can trust

If you report Nerlnet results in a paper or a thesis, this section matters most. The prediction statistics were checked against scikit-learn and corrected where they differed:

- **Accuracy** is the share of correctly classified samples. The experiment summary's minimum and average accuracy use it; before, they averaged the one-vs-rest accuracies of the classes, which reads higher.
- Balanced accuracy of a class absent from the labels follows scikit-learn; all-NaN predictions count as wrong instead of failing; label rows without any class are no longer counted as class 0; single-output models take a `threshold` (0.0 for logits).
- **Regression** experiments report their training loss and `get_predict_regression_stats()`: MSE, RMSE, MAE and R2.
- **Worker timing** (`acc_time_training`, `average_time_training` and the prediction pair) is reported; it was always 0.
- **Communication statistics** count bytes for sources, routers and the main server (they reported 0), and client performance statistics measure the Nerlnet VM instead of the whole machine.

Read more: [Statistics and Results](Statistics-and-Results).

### Federated learning

- **FedProx works with libtorch workers.** The proximal term is applied on every optimizer update. Before 1.7.2, libtorch workers ignored `fedprox_mu`, so FedProx behaved exactly like FedAvg; rerun older FedProx comparisons if they used libtorch workers.
- Federated messages that are malformed or carry non-finite numbers are rejected instead of crashing the coordinator or a client.

Read more: [Federated Learning Explained](Federated-Learning-Explained).

### Redesigned desktop apps

NerlDesigner and NerlWorld share a new look for the cluster:

- Every entity is a **half-transparent bubble** whose size follows its role, with the main server in Nerlnet crimson and the API endpoint as a small satellite docked to it. Workers hang below their client, and labels sit on plates outside the bubbles. Entity colours stay distinct for the common kinds of colour blindness.
- **Links are tubes** that pass behind the bubbles. In NerlWorld, live traffic flows along them as soft particles (a static marker with reduced motion).
- NerlDesigner adds a **router inspector** (policy, failover coverage, traffic shaping, static routes, the predicted routing table, one-click fixes), link costs and outages, a **Routes** overlay that draws every next hop towards one destination, and the **Discover hosts** panel.
- NerlWorld draws the routes of a selected source or client (both equal-cost paths under ECMP), shows live router statistics, and adds **Discover & map** and the session controls. `--sweep` and `--quit-when-done` run a saved sweep unattended.
- **Readable names**: a new project, the FL wizard and the Add and Duplicate buttons name everything they create `device_N`, `router_N`, `source_N`, `client_N`, `worker_N` and `fed_server`. The beginner examples were renamed the same way; files with short names still load.
- **Image tiles in the apps**: NerlDesigner has an **Image tiles** editor with a live preview in the collaboration inspector, an **Image tiles · fusion** wizard recipe and a **Convert legacy tiles → fusion with tiles** action; NerlWorld shows fusion members and the fuser side by side, the fuser with a **fused** badge.
- **Arrange** places sources and clients under the router they link to, so links stay short.
- Text always fits its shape, and the layouts fit small windows.

Read more: [NerlDesigner](NerlDesigner), [NerlWorld](NerlWorld).

### Faster and sturdier

Most of this work is invisible, which is the point: you should notice fewer surprises on long or busy runs.

- **Transport performance.** A backed-up link no longer re-examines every held request on each new message, responses are parsed in process, and legacy routers forward message bodies without decoding them. In the project's flood benchmark this raised throughput from about 66,000 to 287,000 messages per second and cut the 99th-percentile latency of control messages from 18 ms to 5 ms.
- **Robustness.** Two reviews of the Erlang runtime fixed 36 validated defects. In practice: a malformed message (bad body, unknown worker, bad CSV, broken federated update) is counted and dropped instead of crashing the entity that received it; unexpected calls get an answer instead of leaving the caller waiting; acknowledgements are counted once; failover also reroutes frames held inside link emulation; and five sessions in a row on one node leave no processes or tables behind.
- `NerlnetRun.sh` can start right after a previous node stopped (only a listening socket counts as "port in use").

Read more: [Transport Layer Explained](Transport-Layer-Explained).

### The frame wire by default, and a faster data path

- **The frame wire is the default.** A DC file without a `transport.wire` setting now sends binary NerlFrames: small messages are coalesced, large ones are chunked so control messages are not stuck behind them, and any entity can forward. In the transport benchmark it carried 9.6x more 1 KB messages per second than the legacy wire, and router failover works without further settings. Set `"transport": {"wire": "legacy"}` to keep the old behaviour; only clusters with devices older than 1.7 need it.
- **Sources keep their frequency.** 100 Hz is now 100.0 Hz (it was 91 Hz), and 1000 Hz is 1000 Hz (it was 500 Hz).
- **Flow control that follows the workers.** With `flowControl.enabled`, a client returns credits when its workers are done with a batch, so no batch is dropped and the source slows to what the workers can do. It stays off by default; turn it on for CSV sources.
- **Several torch workers on one node share the CPU** fairly: 1.4x to 2.8x more samples per second with 4 to 8 workers.
- **Model checkpoints.** `api.save_models()` and `api.load_models()` save and load the workers' models on their devices; the train param `init_checkpoint` starts a worker from saved weights.
- **Shuffle each epoch.** `nerlnetSettings.shuffleEachEpoch` sends a CSV source's batches in a new, reproducible order every training epoch.
- **Errors you can act on.** Configuration mistakes are reported with their JSON path before deploying, a failed deployment raises `NerlnetMainServerError` at once instead of after a timeout, and `GET /status` reports `health`.
- **Safer on a shared LAN.** Optional token and allow-list for control requests, upload size limits, and a cap on names per deployment.

Read more: [Transport Layer Explained](Transport-Layer-Explained), [Python API](Python-API), [docs/DataPath.md](https://github.com/leondavi/NErlNet/blob/master/docs/DataPath.md).

### Upgrading from 1.7.1

Upgrading takes a few minutes per device. The steps below are in the order you will meet them.

1. Update every device: `nerlnet upgrade` (or the one-line install with `--version v1.7.2`). Expected: `nerlnet --version` prints `nerlnet 1.7.2 (Serotonin)`.
2. Replace `./NerlnetBuild.sh ...` in your scripts with `./NerlnetInstall.sh build ...` (or `nerlnet build ...`).
3. Expect lower accuracy numbers than 1.7.1 reported for the same predictions: accuracy now means the share of correctly classified samples.
4. If you compared FedProx with FedAvg on libtorch workers, rerun the comparison.
5. Drop daemon restarts between experiments from your scripts; end the session instead (`api.end_session()`), or let NerlWorld do it.

Devices older than 1.7.2 ignore the new routing settings and reject link outage windows, so run the same release everywhere.

## Next steps

- [Quick Start](Quick-Start): try Nerlnet on your own computer
- [Federated Learning Explained](Federated-Learning-Explained) and [Transport Layer Explained](Transport-Layer-Explained): the largest changes in 1.7.4
- [Remote Controller](Remote-Controller): the largest change in 1.7.3
- [Router Policies](Router-Policies) and [Image Tiles and Fusion](Image-Tiles-and-Fusion): the largest changes in 1.7.2
- [Home](Home)
