# NerlWorld

**What you will learn:** how to run Nerlnet experiments with NerlWorld, the native desktop runner. You will open a workspace, check your environment, bring Nerlnet up on every device (on this machine or over SSH), run the experiment with live progress, monitor the cluster, and read, compare and export the results. You will also learn how to run variants and sweeps (wire precision, federated strategy, data partitioning) and how to automate them from the command line.

NerlWorld is written in Rust (egui) and runs on Linux and macOS. It never re-implements the experiment protocol: for every run it drives the maintained Python ApiServer through a small bridge, exactly as the example notebooks do, and keeps every run with its configs, results and a reproducibility manifest. Its source is in [src_rs/nerl_world](https://github.com/leondavi/NErlNet/tree/master/src_rs/nerl_world). NerlWorld replaces the removed NerlMonitor.

![NerlWorld: the single-machine example on the Setup step](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-setup.webp)

## Contents

1. [Install and launch](#1-install-and-launch)
2. [Your first run in four steps](#2-your-first-run-in-four-steps)
3. [The window: Prepare, Execution, Results](#3-the-window-prepare-execution-results)
4. [Prepare: Workspace](#4-prepare-workspace)
5. [Prepare: Setup](#5-prepare-setup)
6. [Prepare: Variants and sweeps](#6-prepare-variants-and-sweeps)
7. [Prepare: Doctor](#7-prepare-doctor)
8. [Execution: Cluster (local and SSH devices)](#8-execution-cluster-local-and-ssh-devices)
9. [Execution: Machines and network](#9-execution-machines-and-network)
10. [Execution: Run and Monitor](#10-execution-run-and-monitor)
11. [Results: Runs, Results, Compare, Export](#11-results-runs-results-compare-export)
12. [Status LEDs and hover cards](#12-status-leds-and-hover-cards)
13. [Command line and automation](#13-command-line-and-automation)
14. [Keyboard shortcuts](#14-keyboard-shortcuts)

## 1. Install and launch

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

A workspace is a folder with:

| File | Purpose |
|---|---|
| `dc_*.json`, `conn_*.json`, `exp_*.json` | the distributed config, connection map and experiment flow (see [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files)) |
| `nerlworld.json` | workspace settings: which files to use, a CSV override, how each device is launched, run options, variants, sweep and alert rules. Without it the first files found are used |
| `results/` | one folder per run |

A NerlDesigner project folder works as a workspace as it is.

## 2. Your first run in four steps

The single-machine example ships a ready `nerlworld.json`, so it runs with one click:

1. Start Nerlnet as device `127.0.0.1` (or skip this and let NerlWorld start it, see [step 8](#8-execution-cluster-local-and-ssh-devices)):

   ```bash
   nerlnet run daemon start --device-ip 127.0.0.1
   ```

2. Open the example:

   ```bash
   nerlnet world examples/local_single_machine
   ```

3. Press **Run experiment** (`Cmd+Enter`).
4. Follow the loss on **Run** and **Monitor**, then read the accuracy on **Results**.

For a slower walk-through, see [Quick Start](Quick-Start).

## 3. The window: Prepare, Execution, Results

NerlWorld has three sections of four steps each, always in the same order. Every section and step has a status LED.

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

## 4. Prepare: Workspace

Open a folder, create an empty workspace, or start from an example or your library.

- **Open folder…** opens an existing workspace; **Create in…** with a name creates a new empty one.
- **Start from an example** lists every folder under `examples/` (two levels deep) that holds a complete set. **Use →** copies its three JSON files into a new workspace under `~/NerlWorld`, so the repository stays clean.
- **Your library** lists the complete folders found in your library folders (`json_dirs` in `~/.nerlnet/settings.json`, shared with NerlDesigner and the Python API server). Folders inside the checkout are copied first (**Use →**); others open in place (**Open →**).

**Keep the example's settings.** **Use →** copies only the JSON files, not `nerlworld.json` or `data/`. To keep the launch mode and the CSV override of the single-machine example, open its folder directly: `nerlnet world examples/local_single_machine` (runs go to its git-ignored `results/`).

![Workspace: open, create or start from an example](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-workspace.webp)

## 5. Prepare: Setup

Everything that decides how the experiment executes, in five tabs:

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

**New in 1.7.2:** the Devices tab lists the API endpoint as part of the main server ("mainServer + API"). A DC file that places it on another device is flagged, with a **Move it to the main server's device** button.

![Setup in the light theme](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-setup-light.webp)

## 6. Prepare: Variants and sweeps

Variants are optional overrides applied to a copy of the configs for each run. Your files stay unchanged.

### Precision

- **Wire type for all pieces** sets the NerlTensor type the sources transmit (FP32, FP16, BF16, UINT8, INT8, INT16, INT32 or FP64), or set it per source piece.
- **Model dtype** (auto, float32, float16, bfloat16, match_input) sets what workers compute in.
- NerlWorld shows the estimated wire volume and its reduction.

With compact wire types and float32 compute, inputs are dequantized on arrival; choose `match_input` to compute in the wire precision. The 8-bit types carry integers only, so the dataset must already be quantized. Background: [Quantization and Wire Precision](Quantization-and-Wire-Precision).

### Federated learning and partitioning

For a DC with collaborations: strategy (fedavg, fedavgm, fedprox, fedadam, fedyogi, fedadagrad, median, trimmed_mean, krum), local steps, client fraction, minimum clients, round deadline, privacy (central or local differential privacy), compression and data partitioning (contiguous, iid, dirichlet, shards). Background: [Federated Learning Explained](Federated-Learning-Explained).

### Sweep

1. Tick several wire types, strategies, Dirichlet α values or seeds.
2. Press **Run sweep (N runs)**.
3. Runs execute back to back on fresh copies of the configs; managed devices are restarted between them (an option on the Run step).
4. Compare opens with the sweep pre-selected.

The sweep is saved in `nerlworld.json`, for example:

```json
"sweep": { "wires": ["float", "float16", "bfloat16"] }
"sweep": { "strategies": ["fedavg", "median"], "alphas": "0.1, 1.0" }
```

![Variants: precision and federated overrides](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-variants.webp)

## 7. Prepare: Doctor

The Doctor step holds the **Ready to run?** checklist and every environment check.

**Ready to run?** checks that a workspace is open; the DC, connection map and experiment flow are loaded; there are no validation errors; Nerlnet listens on every device; and the environment checks pass. **Go to Execution** continues to Run when all devices are ready, otherwise to Cluster.

**Environment checks** are grouped as:

| Group | Checks |
|---|---|
| Nerlnet | checkout, install |
| Erlang | OTP 25+, rebar3 |
| Build | worker backends, source and NerlTensor NIFs, the Erlang release |
| Python | interpreter, ApiServer requirements, optional PyTorch |
| Network | `subnets.nerlconfig`, init port 8484, ssh, ping |
| Tools | NerlDesigner (for deep editing of configs) |

Every failing check comes with a fix command; tick **problems only** to hide the rest. The command-line equivalent is `nerlnet doctor` (see [Troubleshooting](Troubleshooting)).

**Settings:** the NErlNet repository, the Python interpreter for the bridge, **Reduce motion** (no glow pulses or particles) and the theme (Dark / Light).

![Doctor: Ready to run? and settings](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-doctor.webp)

## 8. Execution: Cluster (local and SSH devices)

Bring Nerlnet up on every device and confirm it listens before running. Each device card has a launch mode:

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

## 9. Execution: Machines and network

Machine reachability and the connection map, probed continuously.

**Machines.** Each machine is reachable, degraded (init port closed, some entity ports closed, or median latency above 250 ms), unreachable or unknown. Each row shows the Nerlnet version, entities, open ports, p50 latency and the last error, with **Reset**, **Restart**, **Stop**, **Start**, **Logs** and **Probe**. `F5` probes now.

**Network map.** Drag nodes, scroll or pinch to zoom, **Auto layout**, **Fit**, hide link labels. Links are coloured by state (both ends up, waiting for configs, an end is down). Click a source to highlight its routes. The line under the toolbar summarises the link emulation from the connection map (`linksProperties`). **New in 1.7.2:** the API endpoint is drawn as part of the main server node.

![Machines: the local node with all entity ports open](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-machines.webp)

![Network map: click a source to highlight its routes](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-network.webp)

## 10. Execution: Run and Monitor

### Run

1. Check **Ready to run?** on the Run step.
2. Open **Run options** if needed:
   - **Step mode (pause after each phase)**;
   - **Check devices before starting**;
   - **Restart managed devices between sweep runs** (optional: since 1.7.2 a running Nerlnet redeploys on new configs; a restart gives every run a fresh start);
   - **Config delivery timeout [s]** and **Phase timeout [s] (0 = none)**.
3. Press **Run experiment**.
4. Follow the timeline: start ApiServer → send configs to devices → for each phase: ship data to sources, set phase on clients, stream batches, collect results, communication statistics, compute metrics → export results.

Tiles show elapsed time, phase, active entities, mean loss, accuracy and wire volume (plus FL round and stragglers for federated runs), next to a live cluster map, the training-loss chart and a filterable console.

- **Cancel** stops the run.
- In step mode use **Run next phase** or **Finish & export**.
- If devices do not answer on port 8484 before the start, choose **Open Cluster**, **Run anyway** or **Abort**.

![Run: the checklist before the first run](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-run.webp)

### Monitor

Monitor probes every 1–30 s (default 3 s) and can **Record metrics** and events next to the current run's results. Its tabs:

| Tab | Contents |
|---|---|
| **Events** | device and entity state changes, run messages, errors and alerts |
| **Alerts** | rules: entity or device down for longer than N s, batch drop rate, stragglers per FL round, main-server errors, worker NIF timeouts, optional desktop notifications |
| **Daemon logs** | fetch or follow a device's log |
| **Controls** | daemon status/start/restart/stop per device, reset the cluster, collect statistics in step mode, stop the run |

![Monitor: the live cluster during a run](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-monitor.webp)

## 11. Results: Runs, Results, Compare, Export

### Runs

Every run of the workspace: when, experiment, variant, status, duration and wire format, with **Open**, **+ Compare** and the run folder. A **Partial results** badge marks runs where a results chunk never reached the API server; the statistics then use the received batches only, and the Results LED turns amber.

![Runs: the three runs of the example sweep](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-runs.webp)

### Results

Pick a run (the newest is selected automatically). Tabs:

| Tab | Contents |
|---|---|
| **Overview** | duration, phases, accuracy, final loss, wire volume, precision, FL rounds |
| **Training** | loss per worker, batches received / dropped |
| **Prediction** | performance per worker and class, confusion matrices |
| **Communication** | the communication statistics of each entity group, per phase |
| **Federated** | rounds, participation, samples, update norm, bytes and duration per round; global accuracy and loss per round when the backend reports them, otherwise the global model's accuracy from the server worker's prediction (1.7.2) |
| **Reproducibility** | manifest, configs used, precision and federated settings |

**Accuracy** is the share of prediction samples a worker classifies correctly (all classes together), averaged over the workers (1.7.2; the per-class one-vs-rest accuracy stays in the Prediction table).

**Charts** share one toolbar: smoothing (raw, EMA, moving window), log scale, series selection, reset view, and export of that chart to PNG, SVG or CSV.

![Results: the Overview tab](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-results.webp)

![Results: training loss per worker](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-results-training.webp)

![Results: the Federated tab of a FedAvg run](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-results-federated-light.webp)

### Compare

Add a sweep or single runs and set a target accuracy. Compare shows bars for accuracy, bytes on the wire and duration, plus training-loss and federated overlays (global accuracy per round when reported, otherwise the mean update norm). **Export CSV…** saves the table.

![Compare: the precision sweep side by side](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-compare.webp)

### Export

Re-export figures and tables, save a window PNG, open the run folder, export a comparison table.

### A run folder

Each run is stored in `results/<date-time>_<name>[_variant]`:

```
results/20261223-101000_mnist_fp16/
├── configs/                 dc/conn/exp exactly as sent (variant applied)
├── manifest.json            versions, git commit, host, python, config hashes,
│                            precision, federated overrides, collaborations, status, errors
├── results.json             every phase: loss, confusion, performance, communication, fl_rounds, warnings
├── phase*_*.csv             loss / performance / batches / communication / frequencies / fl rounds
├── fl_rounds_tidy.csv       run,collaboration,round,client,metric,value
├── figures/*.svg            loss curves, confusion matrices, FL accuracy when reported
├── monitor/                 monitoring recordings made during the run
└── nerlworld_console.log
```

See [Statistics and Results](Statistics-and-Results) for what each statistic means.

### Example: two sweeps of the single-machine example

These sweeps of [examples/local_single_machine](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine) were saved on the Variants step and run with `nerlworld --sweep --quit-when-done` (Nerlnet 1.7.2). NerlWorld started Nerlnet on **This machine** (`--device-ip 127.0.0.1`), ran each variant on a fresh copy of the configs and restarted Nerlnet between runs. Measured on an Apple Silicon Mac with CPU workers.

**Precision sweep** — 4 workers, 9,000 training rows, 3,000 held-out rows, float32 compute (compact inputs are dequantized on arrival):

| Wire type | Run | Phases | Loss first → last | Accuracy | Macro F1 | Received by clients (training) |
|---|---|---|---|---|---|---|
| FP32 | 6.4 s | 4.05 s | 0.92 → 0.23 | 92.09 % | 0.921 | 417 kB |
| FP16 | 6.0 s | 4.07 s | 0.92 → 0.23 | 92.08 % | 0.921 | 226 kB |
| BF16 | 6.0 s | 4.06 s | 0.92 → 0.23 | 92.11 % | 0.921 | 226 kB |

**Federated sweep** — the `fedavg/` variant: server worker `ws`, 3 client workers, one source per client, Dirichlet label partitioning:

| Strategy | Dirichlet α | Rounds | Loss first → last | Global model (ws) | Mean of workers | Macro F1 |
|---|---|---|---|---|---|---|
| fedavg | 0.1 | 10 | 0.84 → 0.44 | 64.1 % | 62.4 % | 0.504 |
| median | 0.1 | 10 | 0.84 → 0.44 | 64.0 % | 62.9 % | 0.512 |
| fedavg | 1.0 | 7 | 0.91 → 0.17 | 93.2 % | 93.1 % | 0.931 |
| median | 1.0 | 7 | 0.91 → 0.17 | 93.0 % | 93.1 % | 0.931 |

"Run" is the whole run including the ApiServer start; "Phases" is the training plus prediction phases. Loss is the mean of the first / last 10 % of each worker's training batches; accuracy is the share of held-out samples classified correctly.

What this shows: FP16 and BF16 almost halve what the clients receive while the accuracy stays within 0.03 points of FP32. With α = 1.0 the global model reaches 93 % although every client trains on a skewed label mix. With α = 0.1 one client receives a single batch (the clients get 96, 82 and 1), most rounds run with two clients and the global model stops at 64 %.

![Compare: the federated sweep](https://raw.githubusercontent.com/leondavi/NErlNet/release/1.7.2/website/assets/shots/nw-compare-fl.webp)

## 12. Status LEDs and hover cards

Every section and step carries an LED. Hover it for details; click it (or press `Enter` / `Space` on a focused LED) to pin its card.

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

## 13. Command line and automation

```text
nerlworld [--page PAGE] [--tab TAB] [--card SECTION] [--run | --sweep] [--quit-when-done]
          [--python PATH] [--size WxH] [--screenshot FILE.png [--screenshot-after SECS]] [WORKSPACE_DIR]
```

| Option | Meaning |
|---|---|
| `--page PAGE` | start on a step: `workspace`, `setup`, `variants`, `doctor`, `cluster`, `machines`, `network`, `run`, `monitor`, `runs`, `results`, `compare`, `export` |
| `--tab TAB` | Results tab: `overview`, `training`, `prediction`, `communication`, `federated`, `reproducibility` (**New in 1.7.2**) |
| `--card SECTION` | open the status card of `prepare`, `execution` or `results` |
| `--run` | start a run of the workspace right away |
| `--sweep` | run the workspace's saved sweep (Variants step); starts its managed devices first and restarts them between runs (**New in 1.7.2**) |
| `--quit-when-done` | close NerlWorld once the `--run` / `--sweep` has finished (**New in 1.7.2**) |
| `--python PATH` | bridge interpreter for this session |
| `--size WxH` | initial window size (default 1440x900) |
| `--screenshot FILE` | render the start page, save a PNG and exit; `--screenshot-after SECS` waits that long first (**New in 1.7.2**) |

Examples:

```bash
nerlworld --sweep --quit-when-done examples/local_single_machine/fedavg
nerlworld --sweep --page monitor --screenshot monitor.png --screenshot-after 12 my_workspace
```

To script experiments without the GUI, use the Python ApiServer directly; see [Python API](Python-API).

## 14. Keyboard shortcuts

`Cmd` is `Ctrl` on Linux.

| Keys | Action |
|---|---|
| `Cmd+1` · `Cmd+2` · `Cmd+3` | first step of Prepare · Execution · Results |
| `Cmd+[` · `Cmd+]` | previous · next step (crosses sections) |
| `Cmd+Enter` | Run experiment (needs a workspace, complete configs and no run in progress) |
| `F5` | probe now (Machines & network) |
| `Enter` / `Space` on a focused LED | pin its card |
| `Esc` or click | skip the splash screen |

## Next steps

- [NerlDesigner](NerlDesigner) — change the topology, the models and the phases.
- [Examples](Examples) — federated, ONNX, FP16 and multi-device configurations to run next.
- [Python API](Python-API) — the same flow from a script or notebook.
- [Statistics and Results](Statistics-and-Results) — what the numbers in Results mean.
- [Troubleshooting](Troubleshooting) — devices that never become ready, ports in use, Python problems.
- Website guide: [NerlWorld, step by step](https://leondavi.github.io/NErlNet/nerlworld.html).
