# Installation and Setup

You want Nerlnet running: maybe on your laptop to try the examples, maybe on three Raspberry Pis and a desktop to run a real cluster. Either way, the steps are the same on each machine, and this page walks you through them.

For a first experiment, one computer is enough. Later, install Nerlnet on every device that will host part of a cluster.

A few things to know before you start:

- Nerlnet installs **for your user only**. Everything goes under your home directory, Nerlnet itself never needs `sudo`, and one command removes it all again.
- The installer looks at your machine and recommends what to install, so you do not need to know libtorch from ONNX Runtime yet.
- Most of a first install is spent downloading libtorch (and ONNX Runtime, if you choose it) and building Nerlnet. Re-running it later is quick, because finished steps are skipped.

> The complete reference for the installer (every option, environment variable and file) is [docs/Install.md](https://github.com/leondavi/NErlNet/blob/master/docs/Install.md). This page is the friendly walk-through.

## Contents

- [The short version](#the-short-version)
- [Requirements](#requirements)
- [Option A: one-line install](#option-a-one-line-install)
- [Option B: install from a clone](#option-b-install-from-a-clone)
- [What the guided setup does](#what-the-guided-setup-does)
- [Choosing worker backends](#choosing-worker-backends)
- [System packages](#system-packages)
- [Putting `nerlnet` on your PATH](#putting-nerlnet-on-your-path)
- [Checking the installation](#checking-the-installation)
- [The `nerlnet` command](#the-nerlnet-command)
- [Building Nerlnet](#building-nerlnet)
- [Starting Nerlnet on a device](#starting-nerlnet-on-a-device)
- [Finding devices on your network](#finding-devices-on-your-network)
- [Where Nerlnet puts files](#where-nerlnet-puts-files)
- [Useful installer options](#useful-installer-options)
- [Upgrading](#upgrading)
- [Uninstalling](#uninstalling)
- [Migrating from Nerlnet 1.6 and older](#migrating-from-nerlnet-16-and-older)
- [Docker](#docker)

## The short version

On macOS, Ubuntu or Debian, open a terminal and run:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
```

1. The script clones Nerlnet into `~/NErlNet` and starts the guided setup.
2. The setup shows what it detected on your machine and what it recommends. Press Enter to accept, or pick another option.
3. It installs and builds everything under `~/.local`, then runs `nerlnet doctor`.

**What you'll see:** numbered steps with elapsed time, then a final summary listing what was installed and the next commands to run, and `nerlnet doctor` reporting PASS for every check. Continue with the [Quick Start](Quick-Start).

**If something looks off:** if the installer stops and prints a command (usually `sudo apt-get ...` or `brew install ...`), some system packages are missing. Run that command, then run the same install line again. See [System packages](#system-packages).

The rest of this page explains each step and the options you have. You can stop reading here if everything worked.

## Requirements

In short: **macOS 13+ on Apple Silicon, or Ubuntu 22.04+ / Debian 12+**, with enough free disk for the backends you choose (the installer's plan screen shows how much). Other Linux distributions work with a manual install.

You do not need to install anything else by hand first. The installer checks the tools below by what they can do (not by package name, so a toolchain you built yourself is fine) and tells you exactly what is missing.

<details>
<summary><b>Full requirements</b></summary>

| | Linux | macOS |
|---|---|---|
| OS and CPU | **Ubuntu 22.04+ and Debian 12+** (one-line install and guided setup); Fedora/RHEL 9+, Arch, openSUSE with a manual install (best effort, package hints); x86_64 or aarch64 | macOS 13+ on Apple Silicon (Intel Macs: libtorch 2.2.2 and ONNX Runtime 1.23.2) |
| Compiler | g++ 10.3+ or clang with C++17 | Apple clang (Xcode Command Line Tools: `xcode-select --install`) |
| Build tools | make, CMake 3.16.3 or newer (3.26+ recommended, 4.x supported), git, curl, unzip, tar, pkg-config | the same, from Homebrew |
| Erlang/OTP | 25 or newer with development headers (`erl_nif.h`); **28 recommended** | `brew install erlang` |
| Python | 3.8+ with `venv` (for the Python API, Jupyter and tests) | `brew install python` |
| Optional | Rust (rustup) for the NerlDesigner and NerlWorld desktop apps; graphviz | the same |

</details>

## Option A: one-line install

This is the easiest way on macOS, Debian and Ubuntu. You paste one line, answer one question, and wait:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
```

What happens:

1. It checks the system and that git is available. On Debian and Ubuntu it offers to install git with `sudo apt-get` and asks first; on macOS git comes with the Xcode Command Line Tools.
2. It clones Nerlnet with its submodules into `~/NErlNet` at the **latest release**, or updates an existing clone there. A clone with local changes is never touched.
3. It runs the guided installer (`./NerlnetInstall.sh install`) and reads your answers from the terminal, even though the script arrived through a pipe.
4. It runs `nerlnet doctor`.

If it stops (for example with exit code 2 because system packages are missing), fix what it printed and run the same line again: finished steps are skipped. The script sends no telemetry; its only network calls are a query for the latest release and `git clone`.

Options go after `bash -s --`:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash -s -- --yes                # recommended setup, no questions
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash -s -- --yes --infra onnx   # ONNX Runtime only
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash -s -- --version v1.7.2     # a specific release
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash -s -- --branch master      # the development branch
```

| Option of `install.sh` | Meaning |
|---|---|
| `--dir DIR` | where to clone (default `~/NErlNet`, or `$NERLNET_DIR`) |
| `--version TAG` | a release such as `v1.7.2` (default: the latest release) |
| `--branch NAME` | a branch instead of a release |
| `--repo URL` | another git URL (a fork or a mirror) |
| `--no-doctor` | skip the final `nerlnet doctor` |
| `-n`, `--dry-run` | show what would happen (also passed to the installer) |
| anything else | passed to `NerlnetInstall.sh` (`--yes`, `--infra`, `--no-apps`, `--modify-path yes`, ...) |

If you prefer to read a script before running it, download it first:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh -o nerlnet-install.sh
less nerlnet-install.sh
bash nerlnet-install.sh
```

## Option B: install from a clone

Use this on other Linux distributions, if you want the checkout (your copy of the repository) somewhere else, or if you plan to work on Nerlnet itself:

```bash
git clone --recurse-submodules https://github.com/leondavi/NErlNet.git
cd NErlNet
./NerlnetInstall.sh          # the same guided setup: shows a plan, asks once, installs into ~/.local, builds Nerlnet
nerlnet doctor               # checks everything (add --deep for a real native-library load)
```

That is all most users need. Continue with the [Quick Start](Quick-Start), or read on to understand what happened.

## What the guided setup does

Why does an installer need to look at your hardware? Because the right build of a machine learning library depends on it: an Apple Silicon Mac wants the Metal (MPS) build, a Linux box with an NVIDIA card wants a CUDA build that matches its driver, and a Raspberry Pi has no official libtorch at all. Getting that wrong is the most common way installs go sideways, so the installer makes the choice for you and shows its reasoning.

`./NerlnetInstall.sh` (and therefore the one-line install) starts by looking at your machine. It detects the OS and version, CPU, memory, free disk, Apple Silicon or Intel (and warns if your terminal runs under Rosetta), NVIDIA GPUs with the CUDA version their driver supports, Jetson and Raspberry Pi boards, any libtorch or ONNX Runtime you already have, Erlang, CMake, the compiler and Rust.

Then it shows what it found and what it recommends. On an Apple Silicon Mac it looks like this (trimmed):

```text
Recommended for this machine
  libtorch       libtorch 2.5.1 (Apple GPU / MPS) - 60 MB download, 280 MB on disk
  ONNX Runtime   ONNX Runtime 1.32.0 (CoreML + CPU) - 36 MB download, 110 MB on disk

How do you want to install Nerlnet?
  [1] Recommended (libtorch + ONNX Runtime, libtorch mps, ONNX Runtime coreml)
  [2] libtorch only (training + inference; CPU, CUDA or Apple MPS)
  [3] ONNX Runtime only (smallest; runs exported .onnx models)
  [4] Both libtorch and ONNX Runtime
  [5] Customize (choose each build)
Choice [1-5, default 1]:
```

What it recommends, in short:

| Your machine | Recommendation |
|---|---|
| Apple Silicon Mac | libtorch with MPS (the Apple GPU) and ONNX Runtime with CoreML |
| Intel Mac | libtorch 2.2.2 CPU and ONNX Runtime 1.23.2 CPU (the last releases for Intel Macs) |
| Linux with an NVIDIA GPU | the newest pinned libtorch CUDA build your driver supports (cu124, cu121 or cu118); ONNX Runtime CUDA 12 when the CUDA runtime and cuDNN are installed, else ONNX Runtime CPU |
| Linux without a GPU | libtorch CPU and ONNX Runtime CPU |
| Raspberry Pi, Jetson and other aarch64 boards | ONNX Runtime (there is no official libtorch download for aarch64) |
| Little memory or disk | ONNX Runtime only |

After your choice it asks about a few extras (the Python environment with JupyterLab, the desktop apps NerlDesigner and NerlWorld when Rust is installed, and whether to add `~/.local/bin` to your `PATH`), shows a plan with the disk space needed, and changes nothing until you confirm.

The installation then runs as numbered steps with elapsed time and download progress:

1. checks system packages (see [System packages](#system-packages));
2. downloads libtorch and/or ONNX Runtime and verifies every archive against pinned SHA-256 checksums;
3. creates a Python virtual environment for the Python API and Jupyter;
4. installs the `nerlnet` command into `~/.local/bin` and, with Rust available, builds the **NerlDesigner** and **NerlWorld** desktop apps (menu entries on Linux, `~/Applications/*.app` on macOS);
5. builds Nerlnet (the Erlang application and the native libraries).

It ends with a summary and the next commands to run. The installer never runs `sudo` on its own, refuses to run as root or under `sudo` (outside a container), records every file it creates, and is safe to re-run: unchanged steps are skipped.

Handy flags: `--yes` accepts the recommendation without questions, `--print-detection` only prints what it detected and recommends, and `--dry-run` shows the plan without changing anything.

## Choosing worker backends

Workers are the parts of a cluster that hold neural-network models and learn. A **backend** is the library a worker uses to do the maths. Nerlnet has two; you can install one or both.

If you are unsure, take the recommendation. Nothing is final: you can add the other backend later by re-running `./NerlnetInstall.sh --infra all`.

| Choice | Option | Choose it when |
|---|---|---|
| libtorch | `--infra torch` | You want to describe models layer by layer in NerlDesigner or the layer DSL, use TorchScript files, or train on CPU, CUDA or Apple MPS. All bundled examples except the ONNX ones use it. |
| ONNX Runtime | `--infra onnx` | You already have `.onnx` models, want CoreML on macOS, run on a small board, or want lightweight inference. On-device training needs an ONNX Runtime training build (`--onnx-training`, Linux). |
| Both | `--infra all` | You want to compare backends or run the ONNX examples too. |

<details>
<summary><b>Picking a specific build yourself</b></summary>

The default `auto` chooses for you. To override it:

| Backend | Option | Values |
|---|---|---|
| libtorch | `--torch` | `auto`, `cpu`, `cuXXX` (a Linux x86_64 CUDA build; for libtorch 2.5.1: `cu118`, `cu121`, `cu124`), `mps` (Apple Silicon) |
| ONNX Runtime | `--onnx` | `auto`, `cpu`, `coreml` (macOS), `cuda`, `cuda12`, `cuda13` (Linux) |

Platform support at a glance:

| | Linux x86_64 | Linux aarch64 | macOS Apple Silicon | macOS Intel |
|---|:---:|:---:|:---:|:---:|
| libtorch workers | CPU, CUDA 11.8 / 12.1 / 12.4 | an existing libtorch (`--torch-root`) or `torch` from pip | CPU, MPS | CPU (libtorch 2.2.2) |
| ONNX Runtime workers | CPU, CUDA 12 / 13, training build | CPU, training build | CPU, CoreML | CPU (1.23.2) |

Default versions: libtorch 2.5.1 and ONNX Runtime 1.32.0. Examples:

```bash
./NerlnetInstall.sh --infra all                   # libtorch + ONNX Runtime
./NerlnetInstall.sh --infra onnx --onnx coreml    # ONNX Runtime only, CoreML provider (macOS)
./NerlnetInstall.sh --torch cu124                 # a specific CUDA build of libtorch
./NerlnetInstall.sh --torch-root ~/libtorch       # use a libtorch you already have
```

</details>

## System packages

System packages are the general tools Nerlnet builds on: a C++ compiler, CMake, Erlang and Python. Installing them is the only part that may need administrator rights, so the installer checks them first, before it changes anything, and never installs them behind your back.

- **macOS.** Install the Xcode Command Line Tools once (`xcode-select --install`). The installer then offers to run `brew install ...` for anything missing (no `sudo`). If Homebrew itself is missing, it prints Homebrew's official install command and stops; installing Homebrew is up to you.
- **Debian and Ubuntu.** In a terminal, the installer shows the exact command and asks before running it:

  ```text
  They can be installed with this command (the only step of the installation that uses sudo):

      sudo apt-get update && sudo env DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends build-essential cmake pkg-config erlang-nox erlang-dev python3-venv

  Install the missing packages with sudo apt-get? (sudo asks for your password) [Y/n]
  ```

  Only after you answer yes does it run that command, then it checks again. Without a terminal (CI, `ssh host cmd`), or when you answer no, it prints the command and exits with code 2. Run it yourself (or ask your administrator), then run the installer again.
- **Ubuntu older than 24.04 and Debian older than 12** ship an Erlang that is too old. The installer explains this and offers to build Erlang/OTP from source into your prefix (`--erlang-from-source`), or prints the commands for a newer Erlang from a third-party repository.
- **Fedora/RHEL, Arch, openSUSE.** The installer prints the `dnf`, `pacman` or `zypper` command and exits with code 2.

`./NerlnetInstall.sh --system-deps print` prints only that one command (useful in Dockerfiles); `--system-deps skip` skips the check.

## Putting `nerlnet` on your PATH

`PATH` is the list of folders your shell searches for commands. The `nerlnet`, `nerldesigner` and `nerlworld` commands live in `~/.local/bin`. Many Linux distributions already have it on `PATH`. If your shell says `nerlnet: command not found`:

- open a new terminal (if you let the installer edit your shell startup file), or
- run `eval "$(~/.local/bin/nerlnet env)"` (fish: `nerlnet env --shell fish | source`), or
- re-run the installer with `--modify-path yes`. It adds one clearly marked block to `~/.zshrc`, `~/.bashrc` (Linux), `~/.bash_profile` (macOS) or the fish configuration, and `nerlnet uninstall` removes it again.

The scripts in the checkout (`./NerlnetRun.sh` and the others) work without `PATH` changes.

## Checking the installation

Run this whenever something feels wrong. It is the quickest way to find out whether the problem is the installation or your experiment:

```bash
nerlnet doctor          # toolchain, backends, Python environment, build, ports
nerlnet doctor --deep   # also loads the native libraries in a real Erlang VM
nerlnet status          # short summary: version, checkout, backends, PATH
```

**What you'll see:** every check prints PASS, INFO, WARN or FAIL, and every problem comes with the command that fixes it. A WARN means "works, but could be better", for example "OTP 25 works; 28 is recommended". Only FAIL lines need fixing before you run an experiment. `doctor` exits with code 3 when something is wrong, so you can use it in scripts. `nerlnet --version` prints the version and release name, for example `nerlnet 1.7.4 (Serotonin)`. If a check fails, see [Troubleshooting](Troubleshooting).

## The `nerlnet` command

`nerlnet` is your everyday entry point. It knows which checkout it belongs to, so it works from any folder. Each command maps to a script in the checkout, so `nerlnet run` and `./NerlnetRun.sh` are the same thing.

Day to day you will mostly type four commands: `nerlnet run daemon start`, `nerlnet world`, `nerlnet designer` and, when something is off, `nerlnet doctor`.

<details>
<summary><b>Every command</b></summary>

| Command | What it does |
|---|---|
| `nerlnet install` | install or repair (guided, safe to re-run) |
| `nerlnet doctor [--deep] [--json]` | check the installation and print a fix for every problem |
| `nerlnet status` | show what is installed and where |
| `nerlnet upgrade [--to TAG]` | update the checkout and re-run install and build |
| `nerlnet build` | build the native libraries |
| `nerlnet run ...` | run Nerlnet on this device (`nerlnet run daemon start`) |
| `nerlnet discover` | find the Nerlnet devices on your LAN |
| `nerlnet bridge` | the NerlWorld bridge on this host: NerlWorld starts it over SSH when the main server runs here ([Remote Controller](Remote-Controller)); `nerlnet bridge probe --json` prints what NerlWorld checks |
| `nerlnet world [folder]` | open NerlWorld |
| `nerlnet designer [folder]` | open NerlDesigner |
| `nerlnet jupyter` | launch JupyterLab with the Nerlnet API |
| `nerlnet test` | run the test suite |
| `nerlnet uninstall`, `prune`, `env`, `migrate` | remove, free disk space, print the PATH setup, clean up a 1.6 install |

</details>

`nerlnet --help` lists them all, and `nerlnet <command> --help` shows the options of one command.

## Building Nerlnet

The installer builds Nerlnet at the end (unless you pass `--no-build`), so after a normal install there is nothing more to do. You only build again after pulling new code, changing native code or switching backends:

```bash
nerlnet build                     # the last backend choice, else libtorch
nerlnet build --infra all -j 8    # libtorch and ONNX Runtime workers
nerlnet build --rebuild --yes     # clean, then build
nerlnet build --clean             # remove the build outputs
```

`nerlnet build` is the same as `./NerlnetInstall.sh build`. **Changed in 1.7.2:** `NerlnetBuild.sh` was merged into the installer with the same options. If you have scripts that call `./NerlnetBuild.sh ...`, change them to `./NerlnetInstall.sh build ...`. `nerlnet build --help` lists every build option.

## Starting Nerlnet on a device

Think of this as switching a machine on for Nerlnet. Every device that hosts part of a cluster runs Nerlnet in the background (a "daemon"), waiting for experiments. When you send one, each device looks itself up in the distributed config (the `dc_*.json` file) by its IPv4 address and starts the parts that belong to it.

```bash
# one machine: everything on 127.0.0.1
nerlnet run daemon start --device-ip 127.0.0.1

# several machines: each device matches its address against config/subnets.nerlconfig
nerlnet run daemon start                 # or: --device-ip <this machine's IPv4>

nerlnet run daemon status                # running or stopped, PID, ports, log file
nerlnet run daemon logs -f               # follow the log
nerlnet run daemon stop
nerlnet run daemon enable                # start at login / boot (launchd or a systemd user unit)
```

How a device finds itself, in order: `--device-ip` (or the `NERLNET_DEVICE_IP` environment variable), then the first local IPv4 address that matches a prefix in `config/subnets.nerlconfig` (one prefix per line, for example `192.168.`). For single-machine experiments use `--device-ip 127.0.0.1`; no file needs editing.

**One start, many experiments.** Since 1.7.2 a running Nerlnet accepts one experiment after another. Each deployment is a *session*; when an experiment ends, the device tears it down and waits for the next one, so you no longer restart the daemon between runs. See [Nerlnet App Flow](Nerlnet-App-Flow) for how sessions work.

**Running on several devices:**

Say you have three Raspberry Pis and a laptop on the same Wi-Fi. This is the order that works:

1. On every device, install the same Nerlnet version (the one-line install with `--version vX.Y.Z`, or a clone and `./NerlnetInstall.sh`), then run `nerlnet doctor`. **What you'll see:** PASS everywhere.
2. Start Nerlnet on each device with `nerlnet run daemon start` (add `--device-ip` if the subnet match is ambiguous).
3. From your own computer, run `nerlnet discover`. **What you'll see:** one line per device, with its version and state `waiting_init`. If a device is missing, see [Troubleshooting](Troubleshooting#several-machines).
4. Design the cluster in [NerlDesigner](NerlDesigner): one device per machine (its IPv4 address) and the entities it hosts. The **Discover hosts** panel can add the machines it finds as devices. Ports must be free on their device.
5. Run the experiment from [NerlWorld](NerlWorld) (which can also start devices over SSH) or from the [Python API](Python-API) on the machine that hosts the main server and its API endpoint.

## Finding devices on your network

Typing IP addresses by hand is error-prone, and on a busy network you may not even know them. **New in 1.7.2:** `nerlnet discover` asks the local network which machines are running Nerlnet and prints one line per device:

```text
HOST       IP             VERSION  RELEASE    STATE         SESSION                       DEVICE    BACKENDS
lab-node1  192.168.1.20   1.7.4    Serotonin  running       api-4f1c.. (mnist) deployed   device_1  torch,onnx
lab-node2  192.168.1.21   1.7.4    Serotonin  waiting_init  -                             -         torch
```

It sends a UDP broadcast on port 8484 and, when nobody answers, sweeps your local /24 network over TCP. Useful variations:

```bash
nerlnet discover --timeout 3             # wait longer for replies (default 1.5 s)
nerlnet discover --sweep 10.0.4.0/24     # sweep another subnet over TCP
nerlnet discover --host 192.168.1.30     # ask one address directly
nerlnet discover --json                  # machine-readable output
```

Discovery needs UDP and TCP port 8484 open between the machines; devices answer only requests from private addresses. NerlDesigner (**Discover hosts**) and NerlWorld (**Discover & map**) use the same protocol. Details, the security model and firewall notes: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

## Where Nerlnet puts files

Nothing is written to `/usr/local`, `/opt` or any other system directory. The three places you are most likely to look:

- **Your experiment files and settings:** `~/.nerlnet/`
- **The daemon log:** `~/.local/state/nerlnet/` (or just run `nerlnet run daemon logs`)
- **Downloaded datasets:** `~/.cache/nerlnet/data`

<details>
<summary><b>Everything, with the default prefix <code>~/.local</code></b></summary>

| What | Where |
|---|---|
| Commands | `~/.local/bin/nerlnet`, `nerldesigner`, `nerlworld` |
| libtorch, ONNX Runtime | `~/.local/lib/nerlnet/libtorch/<version>-<variant>/`, `~/.local/lib/nerlnet/onnxruntime/<version>-<variant>/` |
| Python virtual environment | `~/.local/lib/nerlnet/venv/` |
| Desktop apps | `~/.local/lib/nerlnet/apps/`; Linux menu entries in `~/.local/share/applications/`; macOS `~/Applications/NerlDesigner.app` and `NerlWorld.app` |
| Install record (every created file) | `~/.local/share/nerlnet/manifest.tsv` |
| Your settings and JSON directories | `~/.nerlnet/` (`settings.json`, `json/`, `install.conf`) |
| Daemon PID and log | `~/.local/state/nerlnet/` |
| Downloads and datasets | `~/.cache/nerlnet/` (datasets in `data/`) |
| Runtime files of a running cluster | `~/.cache/nerlnet/run` (Linux) or `~/Library/Caches/nerlnet/run` (macOS) |
| Build outputs | `<checkout>/build/` |

</details>

The runtime directory holds the received JSON files, uploaded models, results and logs while a cluster runs. It is private to your user (mode `0700`). Use `--prefix DIR` to install elsewhere. The full table, including environment variables such as `NERLNET_PREFIX`, `NERLNET_USER_DIR` and `NERLNET_RUNTIME_DIR`, is in [docs/Install.md](https://github.com/leondavi/NErlNet/blob/master/docs/Install.md#what-goes-where).

## Useful installer options

You can ignore these on a first install: the guided setup asks for everything that matters. They are useful for scripts, CI and unusual machines. `./NerlnetInstall.sh --help` lists all of them.

<details>
<summary><b>The options people reach for most</b></summary>

| Option | Meaning |
|---|---|
| `-i`, `--infra torch\|onnx\|all` | worker backends |
| `-t`, `--torch auto\|cpu\|cuXXX\|mps`, `--torch-version V` | libtorch build and version |
| `--torch-root DIR`, `--torch-from-pip` | use an existing libtorch (never deleted by uninstall) |
| `-o`, `--onnx auto\|cpu\|coreml\|cuda\|cuda12\|cuda13`, `--onnx-training` | ONNX Runtime build |
| `--onnx-root DIR`, `--onnx-from-brew` | use an existing ONNX Runtime |
| `--apps` / `--no-apps` | build NerlDesigner and NerlWorld (default: when Rust's `cargo` is found) |
| `--no-python`, `--extras jupyter,torch,onnx,dev` | Python environment |
| `--no-build`, `--build-dir DIR` | skip the build at the end, or build somewhere else |
| `--system-deps check\|print\|install\|skip` | how to handle missing system packages |
| `--erlang-from-source`, `--cmake-binary` | build Erlang/OTP or fetch CMake into your prefix (no root) |
| `--print-detection` | print the hardware detection and recommendation, then exit |
| `--modify-path ask\|yes\|no` | edit your shell startup file |
| `--prefix DIR` | install somewhere other than `~/.local` |
| `-y`, `--yes` / `-n`, `--dry-run` | no questions / show the plan only |

</details>

Exit codes: `0` success, `1` error, `2` system packages missing (command printed), `3` `doctor` found problems.

## Upgrading

Upgrading is one command per device. Do every device of a cluster, because they should all run the same release:

```bash
nerlnet upgrade                 # git pull (fast-forward) + submodules, re-install, rebuild, doctor
nerlnet upgrade --to v1.7.2     # a specific tag or branch
```

`upgrade` refuses to run on a checkout with local changes. New libtorch or ONNX Runtime versions are installed side by side. To free disk space afterwards: `nerlnet prune --unused-deps` removes old backend versions, `nerlnet prune --rust-target` removes the Rust build cache (several GB), and `nerlnet prune` alone shows what can be freed.

Every device of a cluster should run the same release. Devices older than 1.7.2 ignore the new routing keys and reject `linksProperties.<link>.outages` (see [Router Policies](Router-Policies#mixed-versions-and-limits)), and devices older than 1.7.4 cannot decode the downlink `delta_int8` of a federated collaboration.

## Uninstalling

If you want to remove Nerlnet, nothing is left behind except what you choose to keep:

```bash
nerlnet uninstall                    # everything the installer created; keeps ~/.nerlnet, state and cache
nerlnet uninstall --keep-deps        # keep libtorch / ONNX Runtime for a faster reinstall
nerlnet uninstall --component onnx   # only some parts: torch,onnx,python,apps,desktop,tools,path,core
nerlnet uninstall --purge            # also ~/.nerlnet, state, cache and the runtime directory (asks first)
nerlnet uninstall --purge-build      # also <checkout>/build
```

Uninstall removes exactly the files listed in the manifest. A file you edited after the install is kept (with a warning) unless you add `--force`, and a libtorch or ONNX Runtime you adopted with `--torch-root` or `--onnx-root` is never deleted. The checkout itself is left alone (`~/NErlNet` if you used the one-line install); delete it yourself if you no longer need it.

## Migrating from Nerlnet 1.6 and older

Earlier versions linked the checkout to `/usr/local/lib/nerlnet-lib/NErlNet` with `sudo` (and often `/usr/local/bin/rebar3`). Nerlnet 1.7 does not use that link at all. `./NerlnetInstall.sh` (or `nerlnet migrate`) detects it: if the link directory is writable by you it offers to remove it, otherwise it prints the commands to run yourself:

```bash
sudo rm -f /usr/local/lib/nerlnet-lib/NErlNet && sudo rm -rf /usr/local/lib/nerlnet-lib/log && sudo rmdir /usr/local/lib/nerlnet-lib
sudo rm /usr/local/bin/rebar3     # only if it is a symlink into your Nerlnet checkout
```

Check with `ls -l /usr/local/bin/rebar3` first. Leaving the old link in place is harmless; `nerlnet doctor` only warns about it.

Other changes to be aware of:

- Runtime files moved from `/tmp/nerlnet` to the private runtime directory. Downloaded datasets now go to `~/.cache/nerlnet/data`; experiment files that still say `/tmp/nerlnet/data/...` are mapped there automatically.
- The Python virtual environment moved to `~/.local/lib/nerlnet/venv`.
- Single-machine runs no longer need `127.0.0.1` in `config/subnets.nerlconfig`: use `--device-ip 127.0.0.1`.
- `./NerlnetBuild.sh` is gone: use `nerlnet build` or `./NerlnetInstall.sh build`.
- OpenNN worker definitions are converted to libtorch automatically (see [Workers](Generic-Worker)).
- All devices of a cluster must run Nerlnet 1.7; mixed 1.6 and 1.7 clusters are not supported.

## Docker

The repository's `Dockerfile` builds a development image (Ubuntu 24.04, build tools, Erlang/OTP 28, rebar3) with the checkout copied in and an unprivileged `nerlnet` user. It does not install Nerlnet itself; inside the container run:

```bash
./NerlnetInstall.sh --infra all --torch cpu --onnx cpu --system-deps skip --yes
nerlnet doctor
```

## Next steps

- [Quick Start](Quick-Start): run your first experiment on this computer.
- [Troubleshooting](Troubleshooting): when a check fails or something does not start.
- [NerlDesigner](NerlDesigner) and [NerlWorld](NerlWorld): the desktop apps.
- [What's new in 1.7.4](Whats-New), [FAQ](FAQ) and [Glossary](Glossary).
