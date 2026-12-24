# What's new in Nerlnet 1.7.2

You used Nerlnet 1.7.1, or you are about to try Nerlnet for the first time, and you want to know what this release changes for you. In short: Nerlnet 1.7.2 "Serotonin" is easier to install, lets one running cluster take experiment after experiment, puts routing under your control, teaches fusion to work with image tiles, and makes the numbers in your results match the textbook definitions.

Each section below says what changed, why it matters, and where to read more.

If you are upgrading from 1.7.1, read [Upgrading from 1.7.1](#upgrading-from-171) at the end: there is one renamed script and one change in how accuracy is computed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/whats-new-1-dark.png">
  <img src="images/figures/whats-new-1-light.png" alt="Six tiles: one-line install, sessions and discovery, router policies on a ring, image tiles with fusion, correct results, redesigned apps with bubble spheres.">
</picture>

*Nerlnet 1.7.2 at a glance.*

## Installing in one line

Installing Nerlnet used to mean cloning, reading options and choosing backends yourself, and guessing which libtorch build matches your GPU. Now one command does it on macOS, Debian and Ubuntu:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
```

- **It looks at your machine first.** The guided setup detects the OS, CPU, memory and disk, Apple Silicon or Intel, NVIDIA GPUs and the CUDA version the driver supports, Jetson and Raspberry Pi boards, and any libtorch or ONNX Runtime you already have. It then recommends a setup (for example libtorch with MPS and ONNX Runtime with CoreML on Apple Silicon) with download and disk sizes, and offers a short menu.
- **One script installs and builds.** `NerlnetBuild.sh` is merged into the installer: use `nerlnet build` or `./NerlnetInstall.sh build`, with the same options.
- **System packages with your consent.** On Debian and Ubuntu the installer shows the exact `sudo apt-get` command and runs it only after you say yes. On macOS it offers `brew install`.
- **The `nerlnet` command** gathers everything: `install`, `doctor`, `status`, `upgrade`, `build`, `run`, `discover`, `test`, `jupyter`, `designer`, `world` and more.

Read more: [Installation and Setup](Installation-and-Setup).

## Many experiments on one start, and finding devices on your LAN

Before 1.7.2, a running Nerlnet took one experiment; for the next one you restarted it on every device. With five devices and a sweep of ten variants, that was a lot of restarting. Now each deployment is a **session**. When an experiment ends, the devices tear it down (entities, links, models) and wait for the next one, while Nerlnet keeps running.

- NerlWorld ends the session after every run by default, so sweeps go from variant to variant without restarts. Its Cluster step has **New session**, **End session** and **Reset** buttons and shows the session of every device.
- From Python: `api.end_session()`, `api.set_auto_end_session(True)` and `api.device_sessions()`.
- New JSONs sent to a running cluster redeploy it, and the previous experiment's native models are released.

**Finding devices.** `nerlnet discover` lists the machines running Nerlnet on your LAN, with their version, state, current session and backends. NerlDesigner's **Discover hosts** panel adds them as devices of your cluster, and NerlWorld's **Discover & map** step points each device of the DC file at a discovered host for a run, without changing the file. Devices answer only requests from private addresses.

The API endpoint is now shown as part of the main server in both apps: placing or moving one moves both. The file format is unchanged.

Read more: [Nerlnet App Flow](Nerlnet-App-Flow), [Python API](Python-API), [Troubleshooting](Troubleshooting#several-machines).

## Router policies

With several routers there are often several paths between a source and a worker. Until now every router sent everything down the shortest one, so a parallel link could sit idle and one broken cable could stall a run. Each router now follows a **policy** you choose, and the runtime forwards by it:

- **Shortest path** (policy 0, the default, the same routes as earlier releases) or **equal-cost multipath** (policy 1, ECMP), which spreads destinations over parallel paths while keeping one fixed path per destination, so messages stay in order.
- **Link costs** and **static routes** in the connection map, to prefer some links or pin a path.
- A configurable **TTL** (hop limit) for frames.
- **Router QoS**: class weights and drop policies per router.
- **Failover** to precomputed loop-free alternates when a link dies, and **outage windows** to rehearse a failure on a lab bench.
- **Statistics** per router, route and link: what was forwarded, through which neighbour, and what was detoured or dropped. NerlWorld shows them live on its network map.

Everything is validated before deployment, with the same messages in the Erlang runtime, the Python API and NerlDesigner. The new example `examples/routing_ring` puts four routers in a ring and shows ECMP using both halves of it. Weighted ECMP (`nextHopWeights`) is planned; it is validated but not applied yet.

Read more: [Router Policies](Router-Policies).

## Image tiles on fusion collaborations

Say a camera image is too much for one small board, but you have four boards. A fusion collaboration can now cut every image into **tiles**. Each member worker learns from one tile, so a small device runs a small model on a small input, and the fuser combines the members' predictions into one that sees the whole image. The source cuts the tiles for every sending policy and for CSV as well as live camera sources. The fused prediction appears in the results as a regular worker.

The new example `examples/tiles_fusion_synthetic` cuts 16x16 images into four tiles: each member is right about half of the time, the fuser every time. NerlDesigner edits the tiles with a live preview, and NerlWorld shows the members and the fused prediction side by side. Older offline tile setups (`distributedSystemType` 7) keep working, their statistics were fixed, and NerlDesigner can convert them to fusion with tiles.

Read more: [Image Tiles and Fusion](Image-Tiles-and-Fusion).

## Results you can trust

If you report Nerlnet results in a paper or a thesis, this section matters most. The prediction statistics were checked against scikit-learn and corrected where they differed:

- **Accuracy** is the share of correctly classified samples. The experiment summary's minimum and average accuracy use it; before, they averaged the one-vs-rest accuracies of the classes, which reads higher.
- Balanced accuracy of a class absent from the labels follows scikit-learn; all-NaN predictions count as wrong instead of failing; label rows without any class are no longer counted as class 0; single-output models take a `threshold` (0.0 for logits).
- **Regression** experiments report their training loss and `get_predict_regression_stats()`: MSE, RMSE, MAE and R2.
- **Worker timing** (`acc_time_training`, `average_time_training` and the prediction pair) is reported; it was always 0.
- **Communication statistics** count bytes for sources, routers and the main server (they reported 0), and client performance statistics measure the Nerlnet VM instead of the whole machine.

Read more: [Statistics and Results](Statistics-and-Results).

## Federated learning

- **FedProx works with libtorch workers.** The proximal term is applied on every optimizer update. Before 1.7.2, libtorch workers ignored `fedprox_mu`, so FedProx behaved exactly like FedAvg; rerun older FedProx comparisons if they used libtorch workers.
- Federated messages that are malformed or carry non-finite numbers are rejected instead of crashing the coordinator or a client.

Read more: [Federated Learning Explained](Federated-Learning-Explained).

## Redesigned desktop apps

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

## Faster and sturdier

Most of this work is invisible, which is the point: you should notice fewer surprises on long or busy runs.

- **Transport performance.** A backed-up link no longer re-examines every held request on each new message, responses are parsed in process, and legacy routers forward message bodies without decoding them. In the project's flood benchmark this raised throughput from about 66,000 to 287,000 messages per second and cut the 99th-percentile latency of control messages from 18 ms to 5 ms.
- **Robustness.** Two reviews of the Erlang runtime fixed 36 validated defects. In practice: a malformed message (bad body, unknown worker, bad CSV, broken federated update) is counted and dropped instead of crashing the entity that received it; unexpected calls get an answer instead of leaving the caller waiting; acknowledgements are counted once; failover also reroutes frames held inside link emulation; and five sessions in a row on one node leave no processes or tables behind.
- `NerlnetRun.sh` can start right after a previous node stopped (only a listening socket counts as "port in use").

Read more: [Transport Layer Explained](Transport-Layer-Explained).

## Upgrading from 1.7.1

Upgrading takes a few minutes per device. The steps below are in the order you will meet them.

1. Update every device: `nerlnet upgrade` (or the one-line install with `--version v1.7.2`). Expected: `nerlnet --version` prints `nerlnet 1.7.2 (Serotonin)`.
2. Replace `./NerlnetBuild.sh ...` in your scripts with `./NerlnetInstall.sh build ...` (or `nerlnet build ...`).
3. Expect lower accuracy numbers than 1.7.1 reported for the same predictions: accuracy now means the share of correctly classified samples.
4. If you compared FedProx with FedAvg on libtorch workers, rerun the comparison.
5. Drop daemon restarts between experiments from your scripts; end the session instead (`api.end_session()`), or let NerlWorld do it.

Devices older than 1.7.2 ignore the new routing settings and reject link outage windows, so run the same release everywhere. The complete list of changes is in the [changelog](https://github.com/leondavi/NErlNet/blob/master/docs/CHANGELOG.md).

## Next steps

- [Quick Start](Quick-Start): try 1.7.2 on your own computer
- [Router Policies](Router-Policies) and [Image Tiles and Fusion](Image-Tiles-and-Fusion): the two largest new features
- [Home](Home)
