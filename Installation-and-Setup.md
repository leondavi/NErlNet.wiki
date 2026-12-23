# Installation and Setup

**What you will learn:** how to install Nerlnet on Linux or macOS for your user (no `sudo`), how the guided setup picks the right worker backend for your hardware, how to check the installation with `nerlnet doctor`, how to start Nerlnet on a device, and how to upgrade, uninstall or migrate from an older version. Most of a first install is spent downloading libtorch (and ONNX Runtime, if you choose it) and building Nerlnet.

Install Nerlnet on **every device** that will host part of a cluster. For a first experiment, one computer is enough.

> The complete reference for the installer (every option, environment variable and file) is [docs/Install.md](https://github.com/leondavi/NErlNet/blob/master/docs/Install.md) in the repository. This page is the friendly walk-through.

## Contents

- [Requirements](#requirements)
- [Option A: one-line install (New in 1.7.2)](#option-a-one-line-install-new-in-172)
- [Option B: install from a clone](#option-b-install-from-a-clone)
- [What the guided setup does](#what-the-guided-setup-does)
- [Choosing worker backends](#choosing-worker-backends)
- [System packages](#system-packages)
- [Putting `nerlnet` on your PATH](#putting-nerlnet-on-your-path)
- [Checking the installation](#checking-the-installation)
- [Building Nerlnet](#building-nerlnet)
- [Starting Nerlnet on a device](#starting-nerlnet-on-a-device)
- [Where Nerlnet puts files](#where-nerlnet-puts-files)
- [Useful installer options](#useful-installer-options)
- [Upgrading](#upgrading)
- [Uninstalling](#uninstalling)
- [Migrating from Nerlnet 1.6 and older](#migrating-from-nerlnet-16-and-older)
- [Docker](#docker)

## Requirements

| | Linux | macOS |
|---|---|---|
| OS and CPU | Ubuntu 22.04+, Debian 12+, Fedora/RHEL 9+, Arch, openSUSE (hints only); x86_64 or aarch64 | macOS 13+ on Apple Silicon (Intel Macs: libtorch 2.2.2 and ONNX Runtime 1.23.2) |
| Compiler | g++ 10.3+ or clang with C++17 | Apple clang (Xcode Command Line Tools: `xcode-select --install`) |
| Build tools | make, CMake 3.16.3 or newer (3.26+ recommended, 4.x supported), git, curl, unzip, tar, pkg-config | the same, from Homebrew |
| Erlang/OTP | 25 or newer with development headers (`erl_nif.h`); **28 recommended** | `brew install erlang` |
| Python | 3.8+ with `venv` (for the Python API, Jupyter and tests) | `brew install python` |
| Optional | Rust (rustup) for the NerlDesigner and NerlWorld desktop apps; graphviz | the same |

You do not need to install these by hand first: the installer checks them by capability (not by package name, so a toolchain you built yourself is fine) and tells you exactly what is missing.

## Option A: one-line install (New in 1.7.2)

**New in 1.7.2.** On macOS, Debian and Ubuntu, one command fetches Nerlnet and starts the guided setup:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
```

It runs the same per-user installer as Option B, so everything on this page (backends, `nerlnet doctor`, upgrade, uninstall) applies to it as well. Afterwards, `nerlnet status` shows where the Nerlnet checkout is; run the [Quick Start](Quick-Start) commands from that folder.

If you prefer to read a script before running it, download it first:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh -o nerlnet-install.sh
less nerlnet-install.sh
bash nerlnet-install.sh
```

Until 1.7.2 is released, use Option B.

## Option B: install from a clone

This works for 1.7.1 and later, on every supported Linux distribution and on macOS.

```bash
git clone --recurse-submodules https://github.com/leondavi/NErlNet.git
cd NErlNet
./NerlnetInstall.sh          # guided: shows a plan, asks once, installs into ~/.local, builds Nerlnet
nerlnet doctor               # checks everything (add --deep for a real native-library load)
```

To install the released 1.7.1 exactly, clone with `--branch v1.7.1`.

That is all most users need. Continue with the [Quick Start](Quick-Start), or read on to understand what happened.

## What the guided setup does

Running `./NerlnetInstall.sh` without options walks you through the installation:

1. **Checks system packages** (compiler, CMake, Erlang, Python). If any are missing it stops with exit code 2 and prints the one command that installs them. See [System packages](#system-packages).
2. **Detects your hardware.** An NVIDIA driver selects a CUDA build of libtorch; Apple Silicon selects the MPS (Apple GPU) build of libtorch and the CoreML build of ONNX Runtime; otherwise the CPU builds are used.
3. **Asks which worker backends to install**: libtorch (the default), ONNX Runtime, or both. See [Choosing worker backends](#choosing-worker-backends).
4. **Shows a plan** (what it will install, with a disk-space check) and asks once before changing anything.
5. **Downloads** libtorch and/or ONNX Runtime and verifies every archive against pinned SHA-256 checksums.
6. **Creates a Python virtual environment** for the Python API and Jupyter.
7. **Installs the `nerlnet` command** into `~/.local/bin` and, when a Rust toolchain is available, builds and installs the **NerlDesigner** and **NerlWorld** desktop apps (menu entries on Linux, `~/Applications/*.app` on macOS).
8. **Builds Nerlnet** (the Erlang application and the native libraries).

The installer never runs `sudo`, refuses to run as root or under `sudo` (outside a container), records every file it creates, and is safe to re-run: unchanged steps are skipped.

**New in 1.7.2:** the setup is fully guided and hardware-aware. It explains what it detected (CPU architecture, NVIDIA GPU and CUDA, Apple Silicon) and suggests the matching libtorch or ONNX Runtime builds before asking. Building is also part of the installer itself (see [Building Nerlnet](#building-nerlnet)).

To see the plan without changing anything:

```bash
./NerlnetInstall.sh --dry-run
```

## Choosing worker backends

Workers are the entities that hold neural-network models. Nerlnet has two worker backends; you can install one or both.

| Choice | Option | Choose it when |
|---|---|---|
| libtorch (default) | `--infra torch` | You want to describe models layer by layer in NerlDesigner or the layer DSL, use TorchScript files, or train on CPU, CUDA or Apple MPS. All bundled examples except the ONNX ones use it. |
| ONNX Runtime | `--infra onnx` | You already have `.onnx` models, want CoreML on macOS, or want lightweight inference. On-device training needs an ONNX Runtime training build (`--onnx-training`, Linux). |
| Both | `--infra all` | You want to compare backends or run the ONNX examples too. |

Hardware variants (the default `auto` picks one for you):

| Backend | Option | Values |
|---|---|---|
| libtorch | `--torch` | `auto`, `cpu`, `cuXXX` (a Linux x86_64 CUDA build; for libtorch 2.5.1: `cu118`, `cu121`, `cu124`), `mps` (Apple Silicon) |
| ONNX Runtime | `--onnx` | `auto`, `cpu`, `coreml` (macOS), `cuda`, `cuda12`, `cuda13` (Linux) |

Platform support at a glance:

| | Linux x86_64 | Linux aarch64 | macOS Apple Silicon | macOS Intel |
|---|:---:|:---:|:---:|:---:|
| libtorch workers | CPU, CUDA 11.8 / 12.1 / 12.4 | an existing libtorch (`--torch-root`) | CPU, MPS | CPU (libtorch 2.2.2) |
| ONNX Runtime workers | CPU, CUDA 12 / 13, training build | CPU, training build | CPU, CoreML | CPU (1.23.2) |

Default versions: libtorch 2.5.1 and ONNX Runtime 1.32.0. Examples:

```bash
./NerlnetInstall.sh --infra all                   # libtorch + ONNX Runtime
./NerlnetInstall.sh --infra onnx --onnx coreml    # ONNX Runtime only, CoreML provider (macOS)
./NerlnetInstall.sh --torch cu124                 # a specific CUDA build of libtorch
./NerlnetInstall.sh --torch-root ~/libtorch       # use a libtorch you already have
```

You can change your mind later: re-run `./NerlnetInstall.sh --infra all` to add a backend.

## System packages

Installing system packages is the only step that may need administrator rights, and Nerlnet never does it for you on Linux. When something is missing, the installer prints the exact command and exits with code 2. Run the command yourself (or ask your administrator), then run `./NerlnetInstall.sh` again.

**Ubuntu and Debian.** The printed command looks like this:

```bash
sudo apt-get update && sudo env DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends build-essential cmake pkg-config erlang-nox erlang-dev python3-venv
```

Ubuntu 22.04 ships Erlang/OTP 24, which is too old. Either let the installer build OTP into your prefix (`./NerlnetInstall.sh --erlang-from-source`; it lists the extra build packages it needs) or install a newer Erlang from a third-party repository, then re-run the installer.

**Fedora/RHEL, Arch, openSUSE.** The installer prints the `dnf`, `pacman` or `zypper` command for your distribution. To print it without installing anything:

```bash
./NerlnetInstall.sh --system-deps print
```

**macOS.** Install the Xcode Command Line Tools once, then let the installer add missing packages with Homebrew (no `sudo`):

```bash
xcode-select --install
./NerlnetInstall.sh --system-deps install
```

## Putting `nerlnet` on your PATH

The `nerlnet`, `nerldesigner` and `nerlworld` commands are installed in `~/.local/bin`. Many Linux distributions already have it on `PATH`. If `nerlnet` is not found:

- open a new terminal (if you let the installer edit your shell startup file), or
- run `eval "$(~/.local/bin/nerlnet env)"` (fish: `nerlnet env --shell fish | source`), or
- re-run the installer with `--modify-path yes`, which adds one clearly marked block to `~/.zshrc`, `~/.bashrc` (Linux), `~/.bash_profile` (macOS) or the fish configuration. `nerlnet uninstall` removes it again.

The scripts in the checkout (`./NerlnetRun.sh` and the others) work without `PATH` changes. `nerlnet <command>` and the matching script are interchangeable, for example `nerlnet run` is `./NerlnetRun.sh`.

## Checking the installation

```bash
nerlnet doctor          # toolchain, backends, Python environment, build, ports
nerlnet doctor --deep   # also loads the native libraries in a real Erlang VM
nerlnet status          # short summary: version, checkout, backends, PATH
```

Every check prints PASS, WARN or FAIL, and every problem comes with the command that fixes it. `doctor` exits with code 3 when something is wrong, so you can use it in scripts. If a check fails, see [Troubleshooting](Troubleshooting).

## Building Nerlnet

The installer builds Nerlnet at the end (unless you pass `--no-build`), so after a normal install there is nothing more to do. You need to build again after changing native code or switching backends.

| Version | Command |
|---|---|
| 1.7.1 | `nerlnet build` or `./NerlnetBuild.sh` (for example `./NerlnetBuild.sh --infra all`, `./NerlnetBuild.sh --rebuild`) |
| **New in 1.7.2** | `nerlnet build` or `./NerlnetInstall.sh build`. `NerlnetBuild.sh` is folded into the installer, so one script installs and builds. |

`nerlnet build --help` lists the build options of your version.

## Starting Nerlnet on a device

Every device that hosts entities runs Nerlnet as a background service (a "daemon"). Each device finds "which device am I" in the distributed config by its IPv4 address.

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

`config/subnets.nerlconfig` lists network prefixes (one per line, for example `192.168.`). For single-machine experiments use `--device-ip 127.0.0.1`; no file needs to be edited.

**Running on several devices:**

1. On every device: clone the same Nerlnet version, run `./NerlnetInstall.sh` and `nerlnet doctor`.
2. Design the cluster with [NerlDesigner](NerlDesigner): one device per machine (its IPv4 address) and the entities it hosts. Ports must be free on their device.
3. Start Nerlnet on each device with `nerlnet run daemon start`. [NerlWorld](NerlWorld) can also start devices for you over SSH.
4. Run the experiment from NerlWorld or the [Python API](Python-API) on the machine that hosts the main server and its API endpoint.

**New in 1.7.2:** `nerlnet discover` lists the Nerlnet devices running on your LAN (version, state, session, backends). It needs UDP and TCP port 8484 open between the machines. See [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Discovery.md).

## Where Nerlnet puts files

Nothing is written to `/usr/local`, `/opt` or any other system directory. With the default prefix `~/.local`:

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

Use `--prefix DIR` to install elsewhere. The full table, including environment variables such as `NERLNET_PREFIX`, `NERLNET_USER_DIR` and `NERLNET_RUNTIME_DIR`, is in [docs/Install.md](https://github.com/leondavi/NErlNet/blob/master/docs/Install.md#what-goes-where).

## Useful installer options

`./NerlnetInstall.sh --help` lists all of them.

| Option | Meaning |
|---|---|
| `-i`, `--infra torch\|onnx\|all` | worker backends |
| `-t`, `--torch auto\|cpu\|cuXXX\|mps`, `--torch-version V` | libtorch build and version |
| `--torch-root DIR`, `--torch-from-pip` | use an existing libtorch (never deleted by uninstall) |
| `-o`, `--onnx auto\|cpu\|coreml\|cuda\|cuda12\|cuda13`, `--onnx-training` | ONNX Runtime build |
| `--onnx-root DIR`, `--onnx-from-brew` | use an existing ONNX Runtime |
| `--apps` / `--no-apps` | build NerlDesigner and NerlWorld (default: when Rust's `cargo` is found) |
| `--no-python`, `--extras jupyter,torch,onnx,dev` | Python environment |
| `--no-build` | skip the build at the end |
| `--system-deps check\|print\|install\|skip` | how to handle missing system packages |
| `--erlang-from-source`, `--cmake-binary` | build Erlang/OTP or fetch CMake into your prefix (no root) |
| `--modify-path ask\|yes\|no` | edit your shell startup file |
| `--prefix DIR` | install somewhere other than `~/.local` |
| `-y`, `--yes` / `-n`, `--dry-run` | no questions / show the plan only |

Exit codes: `0` success, `1` error, `2` system packages missing (command printed), `3` `doctor` found problems.

## Upgrading

```bash
nerlnet upgrade                 # git pull (fast-forward) + submodules, re-install, rebuild, doctor
nerlnet upgrade --to v1.7.1     # a specific tag or branch
```

`upgrade` refuses to run on a checkout with local changes. New libtorch or ONNX Runtime versions are installed side by side; `nerlnet prune --unused-deps` removes the old ones, `nerlnet prune --rust-target` removes the Rust build cache (several GB), and `nerlnet prune` alone shows what can be freed.

Every device of a cluster should run the same release.

## Uninstalling

```bash
nerlnet uninstall                    # everything the installer created; keeps ~/.nerlnet, state and cache
nerlnet uninstall --keep-deps        # keep libtorch / ONNX Runtime for a faster reinstall
nerlnet uninstall --component onnx   # only some parts: torch,onnx,python,apps,desktop,tools,path,core
nerlnet uninstall --purge            # also ~/.nerlnet, state, cache and the runtime directory (asks first)
nerlnet uninstall --purge-build      # also <checkout>/build
```

Uninstall removes exactly the files listed in the manifest. A file you edited after the install is kept (with a warning) unless you add `--force`, and a libtorch or ONNX Runtime you adopted with `--torch-root` or `--onnx-root` is never deleted. The checkout itself is left alone; delete it yourself if you no longer need it.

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
- `./NerlnetPlanner.sh` opens NerlDesigner (see [NerlPlanner](NerlPlanner)), and OpenNN worker definitions are converted to libtorch (see [Workers](Generic-Worker)).
- All devices of a cluster must run Nerlnet 1.7.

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
- [FAQ](FAQ) and [Glossary](Glossary).
