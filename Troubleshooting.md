# Troubleshooting

**What you will learn:** how to find out what went wrong and fix the most common problems with installing Nerlnet, starting it on a device, running experiments, the desktop apps, and clusters of several machines. Each entry gives the symptom, the likely cause and the fix.

## First, three commands

Most problems are found by one of these:

```bash
nerlnet doctor --deep         # checks the installation; every failure prints the command that fixes it
nerlnet run daemon status     # is Nerlnet running on this device? PID, ports, log file
nerlnet run daemon logs -f    # follow the Nerlnet log (Ctrl+C stops following)
```

The daemon log lives in `~/.local/state/nerlnet/nerlnet.log` (or `$NERLNET_STATE_DIR`). When Nerlnet runs as a systemd user service, use `journalctl --user -u nerlnet`.

## Installation

<details>
<summary><b>The installer stops and prints a <code>sudo apt-get ...</code> (or dnf, pacman, zypper) command</b></summary>

This is expected: some system packages (compiler, CMake, Erlang, Python) are missing, and Nerlnet never runs `sudo` for you. The installer exits with code 2 and prints the one command that installs them. Run it yourself (or ask your administrator), then run `./NerlnetInstall.sh` again. On macOS, `./NerlnetInstall.sh --system-deps install` installs them with Homebrew without `sudo`.

</details>

<details>
<summary><b>The installer refuses to run as root or with <code>sudo</code></b></summary>

Running it as root would put files owned by root into your home directory. Run `./NerlnetInstall.sh` as your normal user. Inside a container root is allowed; elsewhere `--allow-root` overrides the check (not recommended).

</details>

<details>
<summary><b>Erlang/OTP is too old</b> (Ubuntu 22.04 ships OTP 24)</summary>

Nerlnet needs OTP 25 or newer; 28 is recommended. Without touching system directories:

- `./NerlnetInstall.sh --erlang-from-source` builds OTP into `~/.local/lib/nerlnet/tools` (it lists the extra build packages it needs, such as `libncurses-dev libssl-dev` on Debian and Ubuntu), or
- install a newer Erlang from your distribution's backports or a third-party repository, then re-run the installer.

</details>

<details>
<summary><b><code>erl_nif.h</code> not found while building</b></summary>

The Erlang development headers are missing. Debian and Ubuntu: `erlang-dev`; Fedora/RHEL: `erlang` (from EPEL/CRB on RHEL); Arch: `erlang`; macOS: `brew install erlang`. The build uses the `erl` on your `PATH`, so check with `which erl` that it is the Erlang you intend to use.

</details>

<details>
<summary><b>libtorch architecture or ABI mismatch</b></summary>

- **macOS:** the libtorch architecture must match the machine. On Apple Silicon, a Terminal running under Rosetta reports `x86_64` (check with `uname -m`); open a native terminal and reinstall.
- **Linux:** Nerlnet uses the `cxx11-abi` libtorch builds. A libtorch you adopt with `--torch-root` must be a cxx11-ABI build of the same major version as the Python `torch` you use to export models.
- **CUDA builds** also need a matching NVIDIA driver.
- `nerlnet doctor` shows the detected libtorch version and variant and any libraries that cannot be resolved.

</details>

<details>
<summary><b>A download fails or a checksum does not match</b></summary>

Downloads are verified against pinned SHA-256 checksums, and a corrupted archive is deleted. Run the installer again; interrupted downloads resume. Without network access, `--offline` installs from archives already in the download cache under `~/.cache/nerlnet` (`--keep-downloads` keeps them there), and `--torch-root` or `--onnx-root` adopt a libtorch or ONNX Runtime you already have.

</details>

<details>
<summary><b><code>nerlnet: command not found</code></b></summary>

`~/.local/bin` is not on your `PATH`. Open a new terminal if you let the installer edit your shell startup file, run `eval "$(~/.local/bin/nerlnet env)"`, or re-run the installer with `--modify-path yes`. The scripts in the checkout (`./NerlnetRun.sh` and the others) work without it.

</details>

<details>
<summary><b>The checkout moved or was deleted</b></summary>

The commands in `~/.local/bin` point at the checkout they were installed from. Run `./NerlnetInstall.sh` from the new location; it updates `~/.nerlnet/install.conf` and the commands.

</details>

<details>
<summary><b>The desktop apps were not installed</b></summary>

NerlDesigner and NerlWorld are built only when a Rust toolchain (`cargo`) is found. Install Rust with [rustup](https://rustup.rs/) and run `./NerlnetInstall.sh --apps`. On Linux the apps also need the usual windowing libraries (`libxkbcommon`, `libwayland` or `libx11`, and `libgtk-3` for file dialogs).

</details>

<details>
<summary><b>Disk space</b></summary>

`nerlnet prune` shows what can be freed: unused libtorch and ONNX Runtime versions (`--unused-deps`), the Rust build cache of several GB (`--rust-target`) and cached archives (`--downloads`).

</details>

## Starting Nerlnet on a device

<details>
<summary><b>"Could not find this device in the distributed config"</b></summary>

None of this machine's IPv4 addresses matched a device in the `dc_*.json` file. Start Nerlnet with `--device-ip <its IPv4>` (or `127.0.0.1` for single-machine experiments):

```bash
nerlnet run daemon restart --device-ip 127.0.0.1
```

or add your network prefix (for example `192.168.`) to `config/subnets.nerlconfig`. The error lists the local addresses that were tried. The address must belong to this machine (or be `127.0.0.1`).

</details>

<details>
<summary><b>"port 8484 (Nerlnet initiator) is already in use"</b></summary>

Nerlnet is probably already running. Check with `nerlnet run daemon status`, and stop it with `nerlnet run daemon stop`. If an old Erlang VM was left behind, `nerlnet run daemon start --beam-kill` kills your stale `beam.smp` processes before starting.

</details>

<details>
<summary><b>An entity cannot open its port</b></summary>

Every entity in the distributed config listens on its own port, which must be free on its device. Pick other ports in [NerlDesigner](NerlDesigner) (its validation reports port conflicts and offers fixes), or stop the program that uses the port.

</details>

<details>
<summary><b><code>daemon start</code> times out</b></summary>

Every start first builds the Erlang release (`rebar3 release`), which takes longest the first time. Follow the log with `nerlnet run daemon logs -f` to see where it stops. `--timeout <seconds>` (default 90) waits longer. If the native libraries are missing, run `nerlnet doctor` and rebuild (see [Installation and Setup](Installation-and-Setup#building-nerlnet)).

</details>

<details>
<summary><b>"unsafe runtime directory"</b></summary>

The runtime directory (or a directory below it) is writable by group or others, is a symlink, or belongs to another user. Fix the permissions (`chmod 700 <dir>`) or point `NERLNET_RUNTIME_DIR` to a fresh directory you own.

</details>

## Running experiments

<details>
<summary><b>The second experiment fails or behaves strangely</b></summary>

In 1.7.1, Nerlnet runs one experiment per start: restart it between experiments with `nerlnet run daemon restart` (add the same `--device-ip` you started with). **New in 1.7.2:** new JSONs redeploy the cluster, so several experiments per start are supported; call `api.end_session()` between runs, or `api.set_auto_end_session(True)` once, to tidy up every device.

</details>

<details>
<summary><b>The dataset file is not found</b></summary>

`csvFilePath` in the experiment flow may be relative to the experiment file's folder, start with `~`, or use `$NERLNET_DATA_DIR`. In the Python API you can also pass the CSV path as the last argument of `initialization()`. Files downloaded with `api.download_dataset()` are stored in `~/.cache/nerlnet/data`, and old files that still say `/tmp/nerlnet/data/...` are mapped there automatically.

</details>

<details>
<summary><b>The Python API cannot be imported (<code>ModuleNotFoundError: apiServer</code>)</b></summary>

Use the Nerlnet Python environment with the API on the module path. `nerlnet jupyter` sets this up for every notebook. For a script, run it from the checkout:

```bash
PYTHONPATH=src_py/apiServer:src_py:src_py/nerlPlanner ~/.local/lib/nerlnet/venv/bin/python my_script.py
```

</details>

<details>
<summary><b>Validation errors before deployment</b></summary>

NerlDesigner validates every file as you edit. **New in 1.7.2:** the Python API also validates the distributed config and connection map in `initialization()` (and `ApiServer.validate_jsons()`), with the same messages as the Erlang side. Read the message: it names the entity, router or key at fault. Opening the files in [NerlDesigner](NerlDesigner) and using its **Validation** page is usually the fastest way to fix them; click an issue to jump to it.

</details>

<details>
<summary><b>Loss does not decrease, or accuracy stays at chance level</b></summary>

Check the basics first: the number of features and labels in the experiment flow match the CSV, the label columns are one-hot and come after the features, the model's input and output sizes match, and the phase row ranges point at the rows you expect. The [Quick Start](Quick-Start) example is a known-good reference to compare with.

</details>

## Desktop apps

<details>
<summary><b>macOS blocks NerlDesigner or NerlWorld ("cannot be opened")</b></summary>

The apps are built on your machine and signed ad hoc, which macOS accepts for locally built apps. If an app was copied from another machine or downloaded, macOS quarantines it: remove the flag with `xattr -dr com.apple.quarantine ~/Applications/NerlWorld.app` (or `NerlDesigner.app`), or re-run `./NerlnetInstall.sh --apps` to rebuild and re-sign it.

</details>

<details>
<summary><b>NerlWorld does not find my experiment files</b></summary>

The tools list the `dc_*.json`, `conn_*.json` and `exp_*.json` files found under the JSON directories: `<checkout>/inputJsonsFiles`, `~/.nerlnet/json`, and any directory you add (stored in `~/.nerlnet/settings.json` and shared by all tools). You can also open an example folder directly: `nerlnet world examples/local_single_machine`.

</details>

## Several machines

<details>
<summary><b>Devices cannot reach each other</b></summary>

- Every device must run the same Nerlnet version (all 1.7; mixed 1.6 and 1.7 clusters are not supported).
- Each device must be started with its own address (`--device-ip <its IPv4>` or a matching prefix in `config/subnets.nerlconfig`).
- Firewalls must allow TCP to port 8484 and to every entity port of the distributed config. Opening ports needs administrator rights; the Nerlnet tools never change firewall settings.

</details>

<details>
<summary><b><code>nerlnet discover</code> finds nothing</b> (New in 1.7.2)</summary>

Discovery uses UDP broadcasts on port 8484. Broadcasts do not cross routers, and some Wi-Fi networks drop them. Try `nerlnet discover --sweep` (a TCP sweep of your local network), `nerlnet discover --sweep 10.0.4.0/24` for another subnet, or `nerlnet discover --host <IP>`. On the devices, allow UDP and TCP port 8484 in the firewall (on macOS, allow incoming connections for `beam.smp`). Details: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Discovery.md#firewall-notes).

</details>

## Still stuck?

1. Run `nerlnet doctor --deep` and `nerlnet status`, and copy their output.
2. Copy the last part of the log: `nerlnet run daemon logs -n 200`.
3. Note your OS, Nerlnet version (`nerlnet --version`) and the experiment files you used.
4. Ask on [Discord](https://discord.gg/xwBTbzER) or open a [GitHub issue](https://github.com/leondavi/NErlNet/issues) with that information.

The full installer troubleshooting reference is in [docs/Install.md](https://github.com/leondavi/NErlNet/blob/master/docs/Install.md#troubleshooting).

## See also

- [Installation and Setup](Installation-and-Setup)
- [Quick Start](Quick-Start)
- [FAQ](FAQ)
- [NerlWorld](NerlWorld)
