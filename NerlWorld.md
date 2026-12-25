# NerlWorld

You have an experiment, maybe one of the examples, maybe one you designed, and you want to run it, watch it, and find out what happened. Perhaps you also want to run it five times with different settings and compare. NerlWorld is the desktop app for that.

It opens a folder of experiment files, starts Nerlnet on every machine (this one, or others over SSH), runs the experiment with live progress, and keeps every run with its results so you can compare them later. Use it whenever you want to run an experiment without writing code; use [NerlDesigner](NerlDesigner) when you want to change what the experiment is.

Since 1.7.3 the main server can also run on another host while NerlWorld stays on your computer; that has its own page, [Remote Controller](Remote-Controller). Since 1.7.4, when that host is busy with another run, NerlWorld offers the ways forward as buttons (see [When the host is busy](#when-the-main-server-host-is-busy)).

This page follows the app from left to right: preparing a run, executing it, and reading the results. If you only want to run something now, [Your first run in four steps](#your-first-run-in-four-steps) is all you need.

Under the hood, NerlWorld never re-implements the experiment protocol: for every run it drives the maintained Python ApiServer through a small bridge, exactly as the example notebooks do, and stores the configs, results and a reproducibility manifest of each run. It is written in Rust (egui), runs on Linux and macOS, and its source is in [src_rs/nerl_world](https://github.com/leondavi/NErlNet/tree/master/src_rs/nerl_world). NerlWorld replaces the removed NerlMonitor.

![NerlWorld: the single-machine example on the Setup step](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-setup.webp)

## Contents

- [Install and launch](#install-and-launch)
- [Your first run in four steps](#your-first-run-in-four-steps)
- [The window: Prepare, Execution, Results](#the-window-prepare-execution-results)
- [Prepare: Workspace](#prepare-workspace)
- [Prepare: Setup](#prepare-setup)
- [Prepare: Variants and sweeps](#prepare-variants-and-sweeps)
- [Prepare: Doctor](#prepare-doctor)
- [Execution: Cluster and sessions](#execution-cluster-and-sessions)
- [Execution: Machines and network](#execution-machines-and-network)
- [Execution: Run and Monitor](#execution-run-and-monitor)
- [Results: Runs, Results, Compare, Export](#results-runs-results-compare-export)
- [Status LEDs and hover cards](#status-leds-and-hover-cards)
- [Command line and automation](#command-line-and-automation)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [If something goes wrong](#if-something-goes-wrong)

## Install and launch

The Nerlnet installer builds NerlWorld when a Rust toolchain is available (see [Installation and Setup](Installation-and-Setup)). Any of these opens it:

```bash
nerlnet world examples/local_single_machine   # through the nerlnet command
nerlworld [workspace_dir]                     # the installed app (~/.local/bin)
./NerlWorld.sh [workspace_dir]                # from a checkout; rebuilds when the sources changed
nerlworld --page results my_experiment        # open on a given step
```

- **No folder given?** NerlWorld reopens the most recent workspace. A workspace with all three configs opens on the Setup step.
- **Building by hand:** `cd src_rs && cargo build --release -p nerl_world`, then `src_rs/target/release/nerlworld [WORKSPACE_DIR]`.
- **Python.** NerlWorld picks the Nerlnet virtual environment automatically (in order: `$NERLNET_VENV_PATH`, the venv recorded in `~/.nerlnet/install.conf`, `~/.local/lib/nerlnet/venv`, `<repo>/.venv`, `$NERLNET_PYTHON`, `python3`). Choose another interpreter in **Doctor › Settings**, or pass `--python <path>` for one session.

### What is a workspace?

A workspace is simply a folder that holds one experiment, plus everything NerlWorld remembers about running it. It contains:

| File | Purpose |
|---|---|
| `dc_*.json`, `conn_*.json`, `exp_*.json` | the distributed config, connection map and experiment flow (see [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files)) |
| `nerlworld.json` | workspace settings: which files to use, a CSV override, how each device is launched, which discovered host each device maps to, run options, variants, sweep and alert rules. Without it the first files found are used |
| `results/` | one folder per run |

A NerlDesigner project folder works as a workspace as it is.

## Your first run in four steps

The single-machine example ships a ready `nerlworld.json`, so it runs with one click. This takes a couple of minutes, most of it reading the screens. NerlWorld also guides you through it: the Workspace step shows a **Your first experiment** checklist (Nerlnet is installed, open the example, run it, read the results) that ticks itself as you go, with a button for each step.

1. Start Nerlnet as device `127.0.0.1`, or skip this step: when Nerlnet is not running yet, the checklist's **Start Nerlnet & run** (and **Run experiment** itself) starts it on the devices NerlWorld manages first, with a progress card and Cancel:

   ```bash
   nerlnet run daemon start --device-ip 127.0.0.1
   ```

2. Open the example:

   ```bash
   nerlnet world examples/local_single_machine
   ```

   **What you'll see:** the Setup step shows the three files loaded and "ready to run".
3. Press **Run experiment** (`Cmd+Enter`).

   **What you'll see:** the Run step shows the phases advancing, the live cluster map with particles flowing along the links, and the loss of `worker_1` to `worker_4` falling.
4. When the run finishes, open **Results**.

   **What you'll see:** accuracy around 92 percent, confusion matrices per worker, and the bytes each entity sent.

To run it again, or to run another example, just press **Run experiment** again: Nerlnet keeps running and takes the next experiment directly. For a slower walk-through, see [Quick Start](Quick-Start).

### What happens when you press Run experiment

It helps to know what NerlWorld is doing while the timeline moves, because that is also how you will read an error if one appears.

1. NerlWorld makes a new run folder and copies your three files into it, with any variant applied. Your own files are never touched.
2. It starts the Python ApiServer (the main server's API endpoint) and sends the copied files to every device. Each device starts a new **session**: it builds the entities that belong to it and reports back.
3. For each phase, the sources receive their slice of the data and start streaming batches. You see this as particles on the map and as falling loss curves.
4. When a phase ends, the workers' results and the communication statistics travel back to the main server, and NerlWorld turns them into tables and charts.
5. After the last phase, NerlWorld ends the session on every device (unless you turned that off), so the devices are ready for your next run.

If a step fails, the timeline stops on it and the error card says which step and, usually, what to try.

## The window: Prepare, Execution, Results

NerlWorld follows the life of an experiment: you prepare it, execute it, then look at the results. Once you see that, the window stops looking busy. That is why the window has three sections of four steps each, always in the same order. Every section and step has a status LED.

| Section | Steps |
|---|---|
| **1 Prepare** | Workspace · Setup · Variants · Doctor |
| **2 Execution** | Cluster · Machines & network · Run · Monitor |
| **3 Results** | Runs · Results · Compare · Export |

- **Section chips** at the top show each section's LED and "n/4" steps done. Click a chip to open the section.
- **Step list** (left) mirrors the same grouping; a check mark means the step is done.
- **Step bar** shows the four steps of the current section and "Step N of 4 · purpose".
- **Back / Next step** buttons move through the steps; steps stay freely clickable.
- **Machine strip** in the header shows "x/y machines up"; while a run is active the header also shows its progress and state.
- **Run experiment** (`Cmd+Enter`) prepares a run folder and starts the experiment.

The layout fits small windows: cards, status bars and the sidebar shrink to fit, and long names and chart legends are shortened with an ellipsis.

## Prepare: Workspace

Open a folder, create an empty workspace, or start from an example or your library. On a fresh start this step also shows the **Your first experiment** checklist; hide it with **Hide**, and bring it back from the command palette (**Show the first-experiment checklist**).

- **Open folder…** opens an existing workspace; **Create in…** with a name creates a new empty one.
- **Start from an example** lists every folder under `examples/` (two levels deep) that holds a complete set, with the title from each example's README; the single-machine example carries a start-here badge. **Use →** copies its three JSON files into a new workspace under `~/NerlWorld`, so the repository stays clean.
- **Your library** lists the complete folders found in your library folders (`json_dirs` in `~/.nerlnet/settings.json`, shared with NerlDesigner and the Python API server). Folders inside the checkout are copied first (**Use →**); others open in place (**Open →**).

**Keep the example's settings.** **Use →** copies only the JSON files, not `nerlworld.json` or `data/`. To keep the launch mode and the CSV override of the single-machine example, open its folder directly: `nerlnet world examples/local_single_machine` (runs go to its git-ignored `results/`).

![Workspace: open, create or start from an example](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-workspace.webp)

## Prepare: Setup

Setup is where you adjust what matters for running the experiment, such as addresses, the dataset or the batch size, without opening a full designer. It has five tabs:

| Tab | What you edit |
|---|---|
| **Files & dataset** | the distributed config, connection map and experiment flow (state pills: loaded, edited, invalid, missing; `{ }` previews the JSON); `csvFilePath`, features, labels, header names and type; the Batches card writes the batch size to both the DC and the experiment; run-time overrides pick another CSV and the experiment name used for run folders |
| **Devices** | each machine's IPv4 (**this host** fills in this computer's address) and the entity placement; **Place everything on one device** is handy for a single-machine run |
| **Sources** | type, policy, frequency and epochs per source, plus driver arguments for live sensors |
| **Workers & models** | which model each worker runs and its backend |
| **Phases & data slices** | the slices of every phase with their wire type; **Lay out back-to-back** fixes overlapping ranges |

- **Save to files** writes your edits back; **Revert** reloads from disk.
- **Runs never modify your files.** Unsaved edits and variants are applied to a copy inside the run folder.
- **Open in NerlDesigner** opens the files for deep editing (layers, topology, entities). Press **Revert** here after saving there.
- **Validation** shows "ready to run", or the errors and warnings with hints.

**The main server's device must be this computer.** NerlWorld hosts the main server's API endpoint (the Python ApiServer) itself, so validation reports an error if the main server's device is not this machine. Port 8484 is reserved on every device for the Nerlnet initiator; an entity on 8484 is an error.

The Devices tab lists the API endpoint as part of the main server ("mainServer + API"). A DC file that places it on another device is flagged, with a **Move it to the main server's device** button.

![Setup in the light theme](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-setup-light.webp)

## Prepare: Variants and sweeps

A variant is a "what if" applied to a copy of the configs for one run: what if the sources sent half-precision (FP16) numbers, what if the clients used a different federated strategy? A sweep runs several variants back to back so you can compare them. Your files stay unchanged. This step is optional; skip it until you have a question to ask.

### Precision

- **Wire type for all pieces** sets the NerlTensor type the sources transmit (FP32, FP16, BF16, UINT8, INT8, INT16, INT32 or FP64), or set it per source piece.
- **Model dtype** (auto, float32, float16, bfloat16, match_input) sets what workers compute in.
- NerlWorld shows the estimated wire volume and its reduction.

With compact wire types and float32 compute, inputs are dequantized on arrival; choose `match_input` to compute in the wire precision. The 8-bit types carry integers only, so the dataset must already be quantized. Background: [Quantization and Wire Precision](Quantization-and-Wire-Precision).

### Federated learning and partitioning

For a DC with collaborations: strategy (fedavg, fedavgm, fedprox, fedadam, fedyogi, fedadagrad, median, trimmed_mean, krum), local steps, client fraction, minimum clients, round deadline, privacy (central or local differential privacy), compression and data partitioning (contiguous, iid, dirichlet, shards). The compression lists offer exactly the runtime's codecs: since 1.7.4 the downlink list is `none`, `float16`, `bfloat16` and `delta_int8`, without the uplink-only codecs it used to show. Background: [Federated Learning Explained](Federated-Learning-Explained).

### Sweep

1. Tick several wire types, strategies, Dirichlet α values or seeds.
2. Press **Run sweep (N runs)**.

   **What you'll see:** the runs execute back to back on fresh copies of the configs. Between runs, NerlWorld ends the session on every device and Nerlnet stays up for the next variant (see [sessions](#sessions-several-experiments-without-restarting)).
3. Compare opens with the sweep pre-selected.

The sweep is saved in `nerlworld.json`, for example:

```json
"sweep": { "wires": ["float", "float16", "bfloat16"] }
"sweep": { "strategies": ["fedavg", "median"], "alphas": "0.1, 1.0" }
```

![Variants: precision and federated overrides](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-variants.webp)

## Prepare: Doctor

Doctor answers one question: is everything ready to run? When a run will not start, look here first. It holds the **Ready to run?** checklist and every environment check.

**Ready to run?** checks that a workspace is open; the DC, connection map and experiment flow are loaded; there are no validation errors; Nerlnet listens on every device; and the environment checks pass. **Go to Execution** continues to Run when all devices are ready, otherwise to Cluster.

**Environment checks** are grouped as follows. Look for red rows first; each one shows the command that fixes it.

| Group | Checks |
|---|---|
| Nerlnet | checkout, install |
| Erlang | OTP 25+, rebar3 |
| Build | worker backends, source and NerlTensor NIFs, the Erlang release |
| Python | interpreter, ApiServer requirements, optional PyTorch |
| Network | `subnets.nerlconfig`, init port 8484, ssh, ping |
| Tools | NerlDesigner (for deep editing of configs) |

Tick **problems only** to hide the checks that pass. The fix commands use the per-user installer (`./NerlnetInstall.sh`, no sudo). The command-line equivalent is `nerlnet doctor` (see [Troubleshooting](Troubleshooting)).

**Main server connection** chooses where the main server and its API endpoint run: **This computer** (the default) or **SSH host**, with **Test connection** and the **Remote controller** checks. See [Remote Controller](Remote-Controller).

**Settings:** the NErlNet repository, the Python interpreter for the bridge, **Reduce motion** (no glow pulses or moving particles) and the theme (Dark / Light).

![Doctor: Ready to run? and settings](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-doctor.webp)

## Execution: Cluster and sessions

Before an experiment can run, Nerlnet must be running on every device of the cluster. On one machine that is a single command; on five machines it is five terminals, which is why NerlWorld can do it for you. The Cluster step starts it for you or checks that it is up, and lets you manage **sessions**.

### Bring the devices up

Each device card has a launch mode:

| Mode | What NerlWorld does |
|---|---|
| **Manual** (default) | nothing: run `nerlnet run` (or `./NerlnetRun.sh`) on the device yourself, then press **Check** |
| **This machine** | runs `NerlnetRun.sh` with the device's run arguments (default `--run-mode release`) as a managed process with a live log |
| **SSH** | connects with key-based login (no password prompts) and runs Nerlnet on the device. Leave **remote NErlNet** empty to run the device's per-user `nerlnet run` command (`~/.local/bin/nerlnet`), or give a checkout folder to run its `./NerlnetRun.sh`. Closing the connection stops the remote process |

Use **Launch managed**, **Stop managed** and **Check all**. If a device already answers on port 8484, NerlWorld does not start a second instance.

- **Single-machine runs:** when the mode is **This machine** and the device's IPv4 is `127.0.0.1`, NerlWorld appends `--device-ip 127.0.0.1` automatically (the **bind IP** field reads "127.0.0.1 (auto)"), so no `subnets.nerlconfig` entry is needed. You can set a different bind IP per device.
- **Remote devices** must already have the same Nerlnet version installed. NerlWorld copies no files; the ApiServer sends the configs at run time.
- **Readiness:** a device is ready when its init port 8484 opens. Device states: not checked, offline, reachable · Nerlnet not running, starting Nerlnet…, ready, running an experiment, failed.

![Cluster: the single-machine device set to This machine](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-cluster.webp)

### Sessions: several experiments without restarting

Earlier releases needed a restart of Nerlnet on every device between experiments, which made sweeps slow and fragile. Since 1.7.2, every time the configs are sent to the devices, a new **session** starts. Ending a session tears the experiment down (entities, models, links) while Nerlnet itself keeps running and waits for the next experiment. So you can run one experiment after another, or a whole sweep, without restarting Nerlnet in between.

The **Session** card on the Cluster step shows what runs on the devices, for example "No session runs: the devices wait for configs" or "Session s-… on 2 of 2 devices", and marks sessions started elsewhere (by a notebook or another NerlWorld). Its buttons:

| Button | What it does |
|---|---|
| **New session** | sends the configs to every device and stops before the first phase (step mode); continue on the Run step |
| **End session** | ends the session on every device (`POST /session/end`); Nerlnet keeps running and waits for the next run. You can choose to end only NerlWorld's sessions or every session |
| **Reset** | tears the deployment down on every device (`POST /reset`), whatever session runs |
| **Restart managed** | the recovery step: restarts Nerlnet on the devices NerlWorld manages, when a device does not recover from End session or Reset |

Devices running a Nerlnet release older than 1.7.2 have no sessions; the card marks them "unsupported" and NerlWorld restarts them between runs instead. The HTTP details are in [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md#sessions).

## Execution: Machines and network

This step answers "is everything talking to everything?": whether every machine and link is healthy, and which real machine each device runs on. It has three tabs: **Machines**, **Network map** and **Discover & map**.

### Machines

Each machine is reachable, degraded (init port closed, some entity ports closed, or median latency above 250 ms), unreachable or unknown. Each row shows the Nerlnet version, the `/status` state, entities, open ports, p50 latency and the last error, with **Reset**, **Restart**, **Stop**, **Start**, **Logs** and **Probe**. `F5` probes now.

![Machines: the local node with all entity ports open](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-machines.webp)

### Network map

The network map draws the cluster on the same bubble canvas as NerlDesigner: each entity is a half-transparent bubble sphere grouped inside its device, with its name inside (a name too long for its sphere sits beside it in a small glass label, as in [NerlDesigner](NerlDesigner#how-the-canvas-draws-a-cluster)), the main server is the crimson sphere with its API endpoint docked as a satellite, and links are tubes. On top of that it shows what is happening right now:

- **Live health** of every node and link: links are coloured by state (both ends up, waiting for configs, an end is down), waiting links are dimmer and down links dashed.
- **Live traffic** as soft particles with short trails moving along the tubes; more particles mean more bytes. With **Reduce motion** on, a static chevron shows the direction instead.
- **Routes**: click a source or a client to highlight the hops its messages take, computed by the same routing engine as the runtime. Under ECMP both equal-cost paths are drawn. Click empty space to clear.
- **Router statistics** from the running cluster: hover a router to see its policy and its forwarded, no-route and detour counts, and the per-hop counts of each route. A router with dropped messages or a link down is marked.
- **Link emulation**: the line under the toolbar summarises the `linksProperties` of the connection map.

The fuser of a fusion collaboration reads "fused" on the network, Monitor and Run maps. The default layout places sources and clients under the router they link to, so links stay short. Drag nodes, scroll or pinch to zoom, **Auto layout**, **Fit**, and hide link labels as needed. The compact maps on the Run and Monitor steps keep the device colours and show health on each node's status light.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-network.webp" width="900" alt="NerlWorld network map of the routing ring during a run: four routers in a ring inside device local, message and byte counts on every link, live traffic towards client_1 and client_2, and the legend for links, link down, routes and live traffic"></p>

*The network map of the routing ring mid-run: per-link counts and live traffic on the tubes.*

### Discover & map

Say your DC file was written for the lab, but today you are running on three different machines at home. The addresses in the DC file must match the real machines, and editing the file every time is tedious. **Discover & map** finds every machine on your network that runs Nerlnet and lets you map each DC device to one of them for your runs.

1. Open Machines & network › **Discover & map** and press **Discover Nerlnet hosts** (`nerlworld --page hosts` opens this tab and starts a discovery).

   **What you'll see:** a table of hosts with host name, address, Nerlnet version and release, state, session, backends, system and how each was found.
2. Check the second table, **DC devices and the hosts they run on**. Every DC device is matched to the host that answers at its address.

   **What you'll see:** each row shows the device, its DC address, the host, the **Address for runs**, whether it is reachable, its Nerlnet version and its session. Version mismatches and sessions started elsewhere are flagged.
3. If a device should run on another machine, point it at another host or type an address.

   **What you'll see:** runs use that address in their **copy** of the DC. The mapping is saved as `host_map` in `nerlworld.json`; your DC file is not changed.

Discovery sends a UDP broadcast on port 8484 and sweeps the local /24 networks over TCP when nothing answers. Tick **Also sweep the local network (TCP)** to sweep anyway, and add **Other subnets** for machines behind a router (addresses are asked directly, ranges are swept). For a host with several network interfaces, pick the address the cluster uses. The protocol is described in [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerlworld-2-dark.png">
  <img src="images/figures/nerlworld-2-light.png" alt="Three panels: NerlWorld broadcasts on UDP 8484; lab-pc-1, lab-pc-2 and jetson-1 answer with address, version and state; the DC devices are mapped to their addresses for runs in the run copy, and dc_*.json is not changed.">
</picture>

*Discover & map: find the machines, then map the DC devices to them.*

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-hosts.webp" width="900" alt="NerlWorld Discover and map tab: DC device local at 127.0.0.1 matched to a discovered host, reachable, Nerlnet 1.7.2, no session; below, the Nerlnet hosts on the network with version, state, session, backends, system and how each was found"></p>

*Discover & map in the app: each DC device matched to a host (top), every Nerlnet host that answered (bottom). Host names are blurred here.*

## Execution: Run and Monitor

### Run

1. Check **Ready to run?** on the Run step.
2. Open **Run options** if needed:
   - **Step mode (pause after each phase)**;
   - **Check devices before starting**;
   - **End the session after each run**: after the last phase the devices end the session and wait for the next run, so sweeps and repeated runs need no restart;
   - **Restart managed devices when needed between sweep runs**: the recovery step, used after a failed or cancelled run, or when the devices do not support sessions;
   - **Config delivery timeout [s]** and **Phase timeout [s] (0 = none)**.
3. Press **Run experiment**.

   **What you'll see:** the timeline advances: start ApiServer → send configs to devices → for each phase: ship data to sources, set phase on clients, stream batches, collect results, communication statistics, compute metrics → export results.

Tiles show elapsed time, phase, active entities, mean loss, accuracy and wire volume (plus FL round and stragglers for federated runs), with a full-width live cluster map, the training-loss chart and a filterable console. A run warns when a device runs a session started elsewhere, because the run replaces it.

**The run map shows everything in full (1.7.4).** At normal window sizes the cluster map on the Run step shows names and counters whole, for example "mainServer" and "293 msgs in · 302 out" instead of "main…ver" and "293 m…out". The map takes the full width with the timeline below it, the capsules grow with their column and never overlap, a long counter breaks onto a second line, and the map grows with its tallest column. With several collaborations, the live federated rounds no longer skip or repeat rounds.

- **Cancel** stops the run.
- In step mode use **Run next phase** or **Finish & export**.
- If devices do not answer on port 8484 before the start, choose **Open Cluster**, **Run anyway** or **Abort**.

#### When the main server host is busy

With the main server on another host ([Remote Controller](Remote-Controller)), only one run can hold that host at a time. If someone else's run is already going, NerlWorld (since 1.7.4) tells you who started it and when, in a dialog titled *The main server host is busy*, and gives you the ways forward as buttons:

| Button | What it does |
|---|---|
| **Reattach to the running experiment** | follow the run that holds the host (offered when it was started from this workspace) |
| **Stop the run on the host…** | stops the other run; it asks first |
| **Retry** | try again once the other run is done |
| **Details** | the refusal exactly as the host sent it, with a link to Runs › Remote runs |

The same buttons stay on the failed run's card on the Run page after you close the dialog, so you can decide later. `nerlworld --dialog remote-busy` shows the dialog with a sample, if you want to see it before you need it.

![Run: the checklist before the first run](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-run.webp)

### Monitor

Monitor keeps an eye on the cluster while it runs, which matters most for long runs on real machines where something can go quiet without failing. It probes every 1–30 s (default 3 s) and can **Record metrics** and events next to the current run's results. Its tabs:

| Tab | Contents |
|---|---|
| **Events** | device and entity state changes, run messages, errors and alerts |
| **Alerts** | rules: entity or device down for longer than N s, batch drop rate, stragglers per FL round, main-server errors, worker NIF timeouts, optional desktop notifications |
| **Daemon logs** | fetch or follow a device's log |
| **Controls** | daemon status/start/restart/stop per device, reset the cluster, collect statistics in step mode, stop the run |

![Monitor: the live cluster during a run](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-monitor.webp)

## Results: Runs, Results, Compare, Export

### Runs

Every run of the workspace: when, experiment, variant, status (running, on the host, not finished, completed, failed), duration and wire format, with **Open**, **+ Compare** and the run folder. A **Partial results** badge marks runs where a results chunk never reached the API server; the statistics then use the received batches only, and the Results LED turns amber.

**Remote runs.** When the main server runs on another host, **Runs › Remote runs** lists that host's runs (**Check the host**), so you can reattach to one, fetch its results or stop it, also after NerlWorld restarted. See [Remote Controller](Remote-Controller).

![Runs: the three runs of the example sweep](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-runs.webp)

### Results

This is the payoff. Pick a run (the newest is selected automatically). Each tab answers one question:

| Tab | Contents |
|---|---|
| **Overview** | duration, phases, accuracy, final loss, wire volume, precision, FL rounds |
| **Training** | loss per worker, batches received / dropped |
| **Prediction** | performance per worker and class, confusion matrices |
| **Communication** | the communication statistics of each entity group, per phase, including bytes for sources, routers and the main server |
| **Federated** | rounds, participation, samples, update norm, bytes and duration per round; global accuracy and loss per round when the backend reports them (libtorch and ONNX Runtime classification models since 1.7.4), otherwise the global model's accuracy from the server worker's prediction. Gossip runs (also gossip-only runs, since 1.7.4) get a gossip section: peers, mixes, neighbours mixed, the last consensus distance, whether the final consensus agreed, and consensus distance charts |
| **Reproducibility** | manifest, configs used, precision and federated settings |

**Accuracy** is the share of prediction samples a worker classifies correctly (all classes together), averaged over the workers. The per-class one-vs-rest accuracy stays in the Prediction table. For a binary model (one label column), accuracy counts true negatives as well: (TP + TN) / N. In a fusion collaboration (for example [image tiles](Image-Tiles-and-Fusion)), the Prediction tab lists the members, each with its tile when the collaboration is tiled, and the fuser with a **fused** badge, each with its accuracy, so you can see at a glance how much the fusion adds. In the performance table the fuser's rows are marked "(fused)".

**Charts** share one toolbar: smoothing (raw, EMA, moving window), log scale, series selection, reset view, and export of that chart to PNG, SVG or CSV.

![Results: the Overview tab](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-results.webp)

![Results: training loss per worker](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-results-training.webp)

![Results: the Federated tab of a FedAvg run](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-results-federated-light.webp)

### Compare

Add a sweep or single runs (or press **Compare the latest N runs**) and set a target accuracy. Compare shows bars for accuracy, bytes on the wire and duration, plus training-loss and federated overlays (global accuracy per round when reported, otherwise the mean update norm). **Export CSV…** saves the table.

![Compare: the precision sweep side by side](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-compare.webp)

### Export

Re-export figures and tables, save a window PNG, open the run folder, export a comparison table.

### A run folder

Each run is stored in `results/<date-time>_<name>[_variant]`:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerlworld-1-dark.png">
  <img src="images/figures/nerlworld-1-light.png" alt="A run folder: configs/, manifest.json, results.json, phase*_*.csv, fl_rounds_tidy.csv, figures/*.svg, monitor/ and nerlworld_console.log, each with what it holds.">
</picture>

*What a run folder holds: results/<date-time>_<name>[_variant].*

See [Statistics and Results](Statistics-and-Results) for what each statistic means.

### Example: two sweeps of the single-machine example

Here is what a real comparison looks like, so you know what to expect from your own. These sweeps of [examples/local_single_machine](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine) were saved on the Variants step and run with `nerlworld --sweep --quit-when-done` (Nerlnet 1.7.2). NerlWorld started Nerlnet on **This machine** (`--device-ip 127.0.0.1`), and ran each variant on a fresh copy of the configs. Measured on an Apple Silicon Mac with CPU workers.

**Precision sweep** — 4 workers, 9,000 training rows, 3,000 held-out rows, float32 compute (compact inputs are dequantized on arrival). Look at the last column: FP16 and BF16 almost halve the bytes while the accuracy stays the same.

| Wire type | Run | Phases | Loss first → last | Accuracy | Macro F1 | Received by clients (training) |
|---|---|---|---|---|---|---|
| FP32 | 6.4 s | 4.05 s | 0.92 → 0.23 | 92.09 % | 0.921 | 417 kB |
| FP16 | 6.0 s | 4.07 s | 0.92 → 0.23 | 92.08 % | 0.921 | 226 kB |
| BF16 | 6.0 s | 4.06 s | 0.92 → 0.23 | 92.11 % | 0.921 | 226 kB |

**Federated sweep** — the `fedavg/` variant: server worker `fed_server`, 3 client workers, one source per client, Dirichlet label partitioning. Look at how the global model depends on α, the label skew:

| Strategy | Dirichlet α | Rounds | Loss first → last | Global model (fed_server) | Mean of workers | Macro F1 |
|---|---|---|---|---|---|---|
| fedavg | 0.1 | 10 | 0.84 → 0.44 | 64.1 % | 62.4 % | 0.504 |
| median | 0.1 | 10 | 0.84 → 0.44 | 64.0 % | 62.9 % | 0.512 |
| fedavg | 1.0 | 7 | 0.91 → 0.17 | 93.2 % | 93.1 % | 0.931 |
| median | 1.0 | 7 | 0.91 → 0.17 | 93.0 % | 93.1 % | 0.931 |

"Run" is the whole run including the ApiServer start; "Phases" is the training plus prediction phases. Loss is the mean of the first and last 10 % of each worker's training batches; accuracy is the share of held-out samples classified correctly.

What this shows: FP16 and BF16 almost halve what the clients receive while the accuracy stays within 0.03 points of FP32. With α = 1.0 the global model reaches 93 % although every client trains on a skewed label mix. With α = 0.1 one client receives a single batch (the clients get 96, 82 and 1), most rounds run with two clients and the global model stops at 64 %.

![Compare: the federated sweep](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-compare-fl.webp)

## Status LEDs and hover cards

Every section and step carries an LED, so you can see at a glance where attention is needed. Hover it for details; click it (or press `Enter` / `Space` on a focused LED) to pin its card.

| LED | Meaning |
|---|---|
| Grey | idle, nothing to show yet |
| Green | OK (pulsing: running) |
| Blue | starting |
| Teal | finished |
| Amber | attention: warnings, partial results, some devices down |
| Red | problem: errors, a failed run or device |

Cards show the title, the state, how long it has been in that state and a tip. Section cards list their steps as links. The Prepare card adds configuration findings, environment checks and the variant; Execution adds machines (name, IP, latency, state), entities up, the run's phase, progress and ETA, the last error and active alerts; Results adds the selected run, which result groups exist, partial-results reasons and the export status. A step is marked done when its LED is green or teal. Pulsing respects **Reduce motion**.

![The Prepare card](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-card-prepare.webp)

## Command line and automation

NerlWorld can run unattended, which is handy for long sweeps or for scripted screenshots. The one command most people need is:

```bash
nerlworld --sweep --quit-when-done my_workspace
```

<details>
<summary><b>Every command-line option</b></summary>

```text
nerlworld [--page PAGE] [--tab TAB] [--card SECTION] [--run | --sweep] [--quit-when-done]
          [--python PATH] [--controller ssh://[USER@]HOST[:PORT]] [--size WxH] [--theme dark|light]
          [--dialog about|shortcuts|palette|stop-on-host|remote-busy]
          [--screenshot FILE.png [--screenshot-after SECS]] [WORKSPACE_DIR]
```

| Option | Meaning |
|---|---|
| `--page PAGE` | start on a step: `workspace`, `setup`, `variants`, `doctor`, `cluster`, `machines`, `network`, `hosts` (Discover & map, starts a discovery), `run`, `monitor`, `runs`, `results`, `compare`, `export` |
| `--tab TAB` | Results tab: `overview`, `training`, `prediction`, `communication`, `federated`, `reproducibility` |
| `--card SECTION` | open the status card of `prepare`, `execution` or `results` |
| `--run` | start a run of the workspace right away |
| `--sweep` | run the workspace's saved sweep (Variants step); starts its managed devices first, then ends the session between runs (or restarts the devices when sessions are not available) |
| `--quit-when-done` | close NerlWorld once the `--run` / `--sweep` has finished |
| `--python PATH` | bridge interpreter for this session |
| `--controller URL` | run the bridge and the main server's API on another host over SSH for this session (`ssh://[user@]host[:port]`, see [Remote Controller](Remote-Controller)) |
| `--size WxH` | initial window size (default 1440x900) |
| `--theme dark\|light` | theme for this session (not saved) |
| `--dialog NAME` | open a window at start-up: `about`, `shortcuts`, `palette`, `stop-on-host` or `remote-busy` (the busy-host dialog with a sample, new in 1.7.4) |
| `--screenshot FILE` | render the start page, save a PNG and exit; `--screenshot-after SECS` waits that long first |

</details>

Examples:

```bash
nerlworld --sweep --quit-when-done examples/local_single_machine/fedavg
nerlworld --sweep --page monitor --screenshot monitor.png --screenshot-after 12 my_workspace
```

To script experiments without the GUI, use the Python ApiServer directly; see [Python API](Python-API).

## Keyboard shortcuts

`Cmd` is `Ctrl` on Linux. The one to remember is `Cmd+Enter`, which runs the experiment from any step. Two more save you hunting through menus: `Cmd+K` opens the **command palette** (run, start Nerlnet on the devices, open the beginner example, re-check the environment, jump to any step), and `Cmd+/` shows every shortcut.

<details>
<summary><b>All shortcuts</b></summary>

| Keys | Action |
|---|---|
| `Cmd+1` · `Cmd+2` · `Cmd+3` | first step of Prepare · Execution · Results |
| `Cmd+[` · `Cmd+]` | previous · next step (crosses sections) |
| `Cmd+Enter` | Run experiment (needs a workspace, complete configs and no run in progress) |
| `Cmd+K` | command palette |
| `Cmd+/` | the shortcuts window |
| `F5` | probe now (Machines & network) |
| `Enter` / `Space` on a focused LED | pin its card |
| `Esc` or click | skip the splash screen |

</details>

## If something goes wrong

Most problems show up as an amber or red LED before or during a run. Hover it first: the card usually says what is wrong. These are the common cases:

- If a device never becomes ready, Nerlnet is usually not running there or port 8484 is blocked. Use **Check all**, open **Logs** on the Machines tab, and on that machine run `nerlnet run daemon status`.
- If validation says the main server's device is not this computer, NerlWorld cannot host the API endpoint. Move the main server to this machine's device in Setup › Devices.
- If the Session card says a session was "started elsewhere", a notebook or another NerlWorld deployed the cluster. Your next run replaces it; use **End session** first if you want to end it cleanly.
- If a device is marked "unsupported" for sessions, it runs a release older than 1.7.2. Upgrade it (`nerlnet upgrade`), or leave **Restart managed devices when needed between sweep runs** ticked.
- If **Discover Nerlnet hosts** finds nothing, a firewall may block UDP or TCP port 8484, or the network drops broadcasts. Tick **Also sweep the local network (TCP)**, or add the machine's address under **Other subnets**.
- If a remote run is refused because *The main server host is busy*, use the dialog's buttons: **Reattach**, **Stop the run on the host…** or **Retry** (see [When the main server host is busy](#when-the-main-server-host-is-busy)).
- If a phase stops with "the session ended on device …", the session was ended or reset on that device while the phase ran (since 1.7.4 the phase stops at once instead of waiting forever). See [Troubleshooting](Troubleshooting#running-experiments).
- If a run shows **Partial results**, some results never reached the API server. The statistics use the batches that arrived; a slow or lossy link is the usual cause.
- If NerlWorld reports a Python problem, open **Doctor**; each failing check shows its fix command.

[Troubleshooting](Troubleshooting) covers more cases.

## Next steps

- [NerlDesigner](NerlDesigner) — change the topology, the models and the phases.
- [Examples](Examples) — federated, routing, image tiles, ONNX, FP16 and multi-device configurations to run next.
- [Remote Controller](Remote-Controller) — NerlWorld here, the main server on another host.
- [Python API](Python-API) — the same flow from a script or notebook.
- [Statistics and Results](Statistics-and-Results) — what the numbers in Results mean.
- [Troubleshooting](Troubleshooting) — devices that never become ready, ports in use, Python problems.
- Website guide: [NerlWorld, step by step](https://leondavi.github.io/NErlNet/nerlworld.html).
