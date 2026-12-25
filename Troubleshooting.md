# Troubleshooting

Something did not work, and you want to get back to your experiment. This page helps you find out why and fix it. Most problems have a short, boring cause (a port in use, an address that does not match, a missing package), and the tools usually tell you which one. Entries are grouped by when the problem shows up (installing, starting a device, running an experiment, the desktop apps, several machines), and each one follows the same pattern: what you see, what it usually means, and what to try.

## Start with three commands

Most problems are found by one of these:

```bash
nerlnet doctor --deep         # checks the installation; every failure prints the command that fixes it
nerlnet run daemon status     # is Nerlnet running on this device? PID, ports, log file
nerlnet run daemon logs -f    # follow the Nerlnet log (Ctrl+C stops following)
```

The daemon log lives in `~/.local/state/nerlnet/nerlnet.log` (or `$NERLNET_STATE_DIR`). When Nerlnet runs as a systemd user service, use `journalctl --user -u nerlnet`.

## Installation

<details>
<summary><b>The installer asks to run a <code>sudo apt-get ...</code> command, or prints one and stops</b></summary>

This usually means some system packages (compiler, CMake, Erlang, Python) are missing. It is the only step that needs administrator rights.

- In a terminal on Debian or Ubuntu, the installer shows the exact command and runs it only if you answer yes. `sudo` then asks for your password.
- Without a terminal (CI, `ssh host cmd`), when you answer no, or on Fedora, Arch or openSUSE, it prints the command and exits with code 2. Run the command yourself (or ask your administrator), then run the installer again.
- On macOS, the installer offers `brew install ...` (no `sudo`). If Homebrew itself is missing, it prints Homebrew's official install command; install Homebrew, then run the installer again.

</details>

<details>
<summary><b>The installer refuses to run as root or with <code>sudo</code></b></summary>

That is on purpose: running it as root would put files owned by root into your home directory. Run `./NerlnetInstall.sh` (or the one-line install) as your normal user. Inside a container root is allowed; elsewhere `--allow-root` overrides the check (not recommended).

</details>

<details>
<summary><b>"Erlang/OTP is too old"</b> (Ubuntu 22.04 ships OTP 24)</summary>

Nerlnet needs OTP 25 or newer; 28 is recommended. Ubuntu 24.04 and Debian 12 are recent enough. On older releases the guided setup explains this and offers two ways out, neither touching system directories:

- build OTP from source into `~/.local/lib/nerlnet/tools` (`./NerlnetInstall.sh --erlang-from-source`; it lists the extra build packages it needs, such as `libncurses-dev libssl-dev`), or
- install a newer Erlang from your distribution's backports or a third-party repository (the installer prints the commands), then re-run the installer.

</details>

<details>
<summary><b><code>erl_nif.h</code> not found while building</b></summary>

The Erlang development headers are missing. Debian and Ubuntu: `erlang-dev`; Fedora/RHEL: `erlang` (from EPEL/CRB on RHEL); Arch: `erlang`; macOS: `brew install erlang`. The build uses the `erl` on your `PATH`, so check with `which erl` that it is the Erlang you intend to use.

</details>

<details>
<summary><b>The installer recommends CPU builds although you have a GPU</b></summary>

- **NVIDIA:** the recommendation follows the CUDA version your *driver* supports (`nvidia-smi`). A driver older than CUDA 11.8 gets CPU builds with a hint to update the driver. ONNX Runtime CUDA additionally needs the CUDA 12 runtime and cuDNN 9 libraries installed.
- **Apple Silicon:** if your terminal runs under Rosetta, the installer sees an Intel Mac and warns you. Open a native terminal (`uname -m` should print `arm64`) and run it again.
- You can always override the choice: `--torch cu124`, `--onnx cuda12`, or **Customize** in the menu. `./NerlnetInstall.sh --print-detection` shows what was detected.

</details>

<details>
<summary><b>libtorch architecture or ABI mismatch</b></summary>

- **macOS:** the libtorch architecture must match the machine. On Apple Silicon, a terminal running under Rosetta reports `x86_64` (check with `uname -m`); open a native terminal and reinstall.
- **Linux:** Nerlnet uses the `cxx11-abi` libtorch builds. A libtorch you adopt with `--torch-root` must be a cxx11-ABI build of the same major version as the Python `torch` you use to export models.
- **CUDA builds** also need a matching NVIDIA driver.
- `nerlnet doctor` shows the detected libtorch version and variant and any libraries that cannot be resolved.

</details>

<details>
<summary><b>A download fails or a checksum does not match</b></summary>

Downloads are verified against pinned SHA-256 checksums, and a corrupted archive is deleted. Run the installer again; finished steps are skipped. Without network access, `--offline` installs from archives already in the download cache under `~/.cache/nerlnet` (`--keep-downloads` keeps them there), and `--torch-root` or `--onnx-root` adopt a libtorch or ONNX Runtime you already have.

</details>

<details>
<summary><b><code>./NerlnetBuild.sh: No such file or directory</code></b></summary>

The build script was merged into the installer in 1.7.2. Use `nerlnet build` or `./NerlnetInstall.sh build` with the same options (`--infra`, `-j`, `--rebuild`, `--clean`, ...).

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
<summary><b>The disk is filling up</b></summary>

`nerlnet prune` shows what can be freed: unused libtorch and ONNX Runtime versions (`--unused-deps`), the Rust build cache of several GB (`--rust-target`) and cached archives (`--downloads`).

</details>

## Starting Nerlnet on a device

<details>
<summary><b>"Could not find this device in the distributed config"</b></summary>

This usually means none of this machine's IPv4 addresses matches a device in the `dc_*.json` file. Start Nerlnet with the address the file uses:

```bash
nerlnet run daemon restart --device-ip 127.0.0.1      # single-machine experiments
nerlnet run daemon restart --device-ip 192.168.1.20   # this machine's address in the DC file
```

or add your network prefix (for example `192.168.`) to `config/subnets.nerlconfig`. The error lists the local addresses that were tried. The address must belong to this machine (or be `127.0.0.1`).

</details>

<details>
<summary><b>"port 8484 (Nerlnet initiator) is already in use"</b></summary>

Nerlnet is probably already running on this machine. Check with `nerlnet run daemon status` and stop it with `nerlnet run daemon stop`. If an old Erlang VM was left behind, `nerlnet run daemon start --beam-kill` kills your stale `beam.smp` processes before starting. Since 1.7.2 only a *listening* socket counts as "in use", so you can start again right after a previous node stopped.

</details>

<details>
<summary><b>An entity cannot open its port</b></summary>

Every entity in the distributed config listens on its own port, which must be free on its device. Pick other ports in [NerlDesigner](NerlDesigner) (its validation reports port conflicts and offers fixes), or stop the program that uses the port.

</details>

<details>
<summary><b><code>daemon start</code> times out</b></summary>

Every start first builds the Erlang release, which takes longest the first time. Follow the log with `nerlnet run daemon logs -f` to see where it stops, and give it more time with `--timeout <seconds>` (default 90). If the native libraries are missing, run `nerlnet doctor` and then `nerlnet build`.

</details>

<details>
<summary><b>"unsafe runtime directory"</b></summary>

The runtime directory (or a directory below it) is writable by group or others, is a symlink, or belongs to another user. Fix the permissions (`chmod 700 <dir>`) or point `NERLNET_RUNTIME_DIR` to a fresh directory you own.

</details>

## Running experiments

<details>
<summary><b>The second experiment fails, or you are asked to restart between runs</b></summary>

Since 1.7.2 a running Nerlnet accepts one experiment after another: each deployment is a session, and new JSONs end the previous session and redeploy. If the second run still misbehaves:

- Check that every device runs 1.7.2 (`nerlnet discover` shows the versions). A 1.7.1 device still needs `nerlnet run daemon restart` between experiments.
- End the previous session cleanly before the next one: in NerlWorld, **End session** on the Cluster step (it is done for you after each run by default); from Python, `api.end_session()`, or `api.set_auto_end_session(True)` once.
- As a last resort, `nerlnet run daemon restart` (with the same `--device-ip` you started with) always gives a fresh start.

</details>

<details>
<summary><b><code>end_session()</code> reports <code>mismatch</code> for a device</b></summary>

Another session runs on that device, started by someone else or by an earlier notebook. Nerlnet leaves it running on purpose, so you do not end someone else's experiment by mistake. If you know it is yours (for example a notebook that crashed), end it anyway with `api.end_session(session_id=None)`. `api.device_sessions()` shows what runs where. A result of `unsupported` means the device runs a release older than 1.7.2.

</details>

<details>
<summary><b>A phase starts but never finishes</b></summary>

Usually one entity is still waiting for something. Common causes:

- *A worker's backend is too slow for the source's frequency.* The statistics show `nif_timeouts` and `batches_dropped_degraded` for that worker. Lower the source `frequency`, use a smaller model or batch, or give the worker a faster device.
- *A message is stuck behind a broken link.* `nerlnet run daemon logs` on the devices shows connection failures; NerlWorld's network map shows the link as down. Fix the link, or use router failover with the frame wire.
- *Casting was refused.* The main server's log says `There are Sources and Clients that are still waiting!` with their names: an earlier step (loading data or the phase update) did not complete on those entities.

Since 1.7.4 a phase no longer waits forever when its session goes away: if the session ends, the device is reset or a device stops answering for 60 s, the phase stops with `NerlnetMainServerError` (see the next entry). A phase that still hangs without such an error is almost always one of the causes above.

[State Machines](State-Machines) shows what each entity waits for in each state, which makes the log much easier to read.

</details>

<details>
<summary><b>A phase stops with <code>NerlnetMainServerError</code>: "the session ended on device ..."</b></summary>

While a phase waits for the sources to finish, the Python `ApiServer` asks every device for its `GET /status` every 2 s (new in 1.7.4). When the session the phase belongs to is gone, it stops the phase at once with the reason, instead of waiting forever:

| The message says | What happened | What to do |
|---|---|---|
| `the session ended on device 192.168.1.20 (<reason>)`, or `device 192.168.1.20 runs no session (...)` | The session was ended or reset on that device, for example with **End session** or **Reset** in NerlWorld, or `api.end_session()` from another notebook | Find out who ended it (the reason in brackets helps), then deploy again with `initialization()` and rerun the phase |
| `device 192.168.1.20 runs another session (...): session ... was replaced` | Someone deployed new JSON files to that device while your phase ran | Coordinate with the other user; only one experiment can run on a device at a time |
| `device 192.168.1.20 stopped answering (no GET /status for 60 s)` | The device or its Nerlnet node died, or the network to it is down | Check the device (`nerlnet status`, `nerlnet run daemon logs -n 200` on it), restart Nerlnet there, then deploy again |

Devices that never answered `GET /status` (no route to port 8484) and devices older than 1.7.2 (no sessions) are not watched.

</details>

<details>
<summary><b>A request fails with <code>409 Busy: main server refused the request, ...</code></b></summary>

The main server answers `409 Busy` (new in 1.7.4) when it is asked for something it cannot do while the sources are casting: a phase update, a data upload (`updateCSV`) or a `startCasting` that cannot run. In Python it surfaces as `NerlnetHttpError ... answered HTTP 409: Busy: main server refused the request, <reason>`. Before 1.7.4 such a request could corrupt the running phase or leave the caller waiting forever; now it is refused at once and the running phase is not affected.

It usually means two clients drive the same main server at the same moment (two notebooks, or a notebook and NerlWorld), or a notebook cell started the next phase while the previous one was still casting (for example after an interrupted cell). Wait for the running phase to finish, or end the session (`api.end_session()`, or **End session** in NerlWorld), then send the request again. A phase update is still accepted once casting ends, even if a client never reported the end of its phase, so you can always move on from a phase whose client did not answer.

</details>

<details>
<summary><b>Uploading the data to the sources is slow on a slow link</b></summary>

Since 1.7.4 each source's data is compressed with zlib level 1 by default, which is the fastest choice on a LAN (201 MB over 1 Gb/s in under 2 s). Over a link slower than about 1 MB/s, a stronger level sends fewer bytes: set `NERLNET_CSV_ZLIB_LEVEL=6` (any value 0 to 9) in the environment before starting Jupyter or NerlWorld. Every Nerlnet version decompresses any level. See [Transport Layer Explained](Transport-Layer-Explained#between-the-api-endpoint-and-the-main-server).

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
<summary><b><code>NerlnetConfigError</code> or validation errors before deployment</b></summary>

Nerlnet checks the distributed config and the connection map before deploying: `initialization()` in the Python API (and `ApiServer.validate_jsons()`) runs the same checks as the main server, including router policies and image tiles. The message names the entity, router or key at fault, for example `no route from source_1 to client_3`. Opening the files in [NerlDesigner](NerlDesigner) is usually the fastest fix: its **Validation** page lists every issue, a click jumps to it, and many come with a one-click fix. For routing messages, see [Router Policies](Router-Policies#validating-a-configuration); for tiles, [Image Tiles and Fusion](Image-Tiles-and-Fusion).

</details>

<details>
<summary><b>Loss does not decrease, or accuracy stays at chance level</b></summary>

Check the basics first: the number of features and labels in the experiment flow match the CSV, the label columns are one-hot and come after the features, the model's input and output sizes match, and the phase row ranges point at the rows you expect. For image models, check that the pixels are in CHW order and that `input_tensor_shape` matches the image (or the tile). The [Quick Start](Quick-Start) example is a known-good reference to compare with.

</details>

<details>
<summary><b>Accuracy differs from what an older release reported</b></summary>

Since 1.7.2, accuracy is the share of correctly classified samples, the same as scikit-learn's `accuracy_score`. Earlier releases averaged the one-vs-rest accuracies of the classes, which gives a higher number. Prediction rows whose labels are all zeros are no longer counted as class 0, and all-NaN predictions count as wrong. See [Statistics and Results](Statistics-and-Results).

</details>

## Uploads and access control

<details>
<summary><b>Sending the experiment files fails with <code>409 upload_in_progress</code></b></summary>

Another upload to the same device was still running: since 1.7.3 a device accepts one `/sendJsons` at a time, so two experiments can never mix their files. This usually means two notebooks, or a notebook and NerlWorld, deployed at the same moment. Wait for the other upload to finish (or stop that client), then send again. The running session is not affected: uploads are staged and installed only when complete.

</details>

<details>
<summary><b>Sending the experiment files fails with <code>413</code></b></summary>

The upload is larger than the device allows. The limits are 256 parts and 16 GiB per request (`NERLNET_UPLOAD_MAX_PARTS`, `NERLNET_UPLOAD_MAX_TOTAL_MB`), 8 GiB per model file (`NERLNET_UPLOAD_MAX_FILE_MB`), 16 MiB per dc or conn JSON and 64 KiB per other form field. A huge model or a very large DC file is the usual cause. If the size is expected, the device's owner can raise the limits in the environment Nerlnet is started with; a rejected upload leaves the running session's files in place.

</details>

<details>
<summary><b>Every control request answers <code>401 {"error":"token_required"}</code></b></summary>

The device protects its control requests (`/sendJsons`, `/reset`, `/session/end`, the main server's `/restart`) with a shared token, and the request did not carry the right one. Check, in order:

- The ApiServer or NerlWorld has the same secret: `NERLNET_TOKEN` in the environment of the Python process, or the token file in NerlWorld's Doctor settings.
- The token file is readable and its **first line** holds the secret. Since 1.7.3, a token file that is empty, unreadable or starts with a blank line makes the device refuse every control request instead of silently switching the check off. The device log says `holds no usable secret` in that case.
- A secret is compared as bytes, with blanks around it removed. Secrets up to 4096 bytes work.

`403 {"error":"source_not_allowed"}` instead means the request came from an address outside `NERLNET_CONTROL_ALLOW`. Details: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

</details>

<details>
<summary><b>"frequency must be a positive integer"</b></summary>

A source in the DC file has a `frequency` of 0, a negative number or text. Since 1.7.3 this is refused when the file is checked (it used to crash the source when it started). Give every source a positive number of batches per second.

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

<details>
<summary><b>The NerlWorld network map shows no traffic on router links</b></summary>

Per-link and router counters arrive with the communication statistics the main server reports. Check that every device runs 1.7.2, and remember that `route.*` counters are kept only on routers with policy 1 (ECMP) or with `nerlnetSettings.routing.routeStats` set to true. See [Router Policies](Router-Policies#statistics).

</details>

<details>
<summary><b>NerlWorld with the main server on another host: the connection fails, or a run is "busy"</b></summary>

Open Doctor › Main server connection and press **Test connection**: each failed check shows its fix. The common cases: *refused the SSH login* (run `ssh-copy-id user@host`), *Nerlnet was not found* or *no remote-controller support* (install Nerlnet 1.7.3 or newer on the host, or `nerlnet upgrade` it), *API endpoint … not an address of the host* (give the main server's device the host's IPv4 address), and *busy: run X started at T from H*. Since 1.7.4 a busy host opens *The main server host is busy*, with buttons for the ways forward: **Reattach to the running experiment** (when that run was started from this workspace), **Stop the run on the host…** (it asks first), **Retry** once the other run is done, and **Details** with the exact refusal. The same buttons stay on the failed run's card on the Run page; from a shell, `nerlnet bridge kill X` on the host stops the other run. If the Run page says *Connection lost – reconnecting*, the run goes on on the host and NerlWorld reconnects by itself. See [Remote Controller](Remote-Controller).

</details>

## Several machines

<details>
<summary><b>Devices cannot reach each other</b></summary>

- Every device must run the same Nerlnet version (all 1.7, ideally the same release; mixed 1.6 and 1.7 clusters are not supported).
- Each device must be started with its own address (`--device-ip <its IPv4>` or a matching prefix in `config/subnets.nerlconfig`).
- Firewalls must allow TCP port 8484 and every entity port of the distributed config. Opening ports needs administrator rights; the Nerlnet tools never change firewall settings.

</details>

<details>
<summary><b><code>nerlnet discover</code> finds nothing, or misses a device</b></summary>

Discovery asks with a UDP broadcast on port 8484, then sweeps your local /24 network over TCP when nobody answers. If a device is missing, it usually means one of these:

- **The broadcast did not reach it.** Broadcasts do not cross routers, and some Wi-Fi networks (guest or client isolation) drop them. Try `nerlnet discover --sweep` for a TCP sweep, `nerlnet discover --sweep 10.0.4.0/24` for another subnet, or `nerlnet discover --host 192.168.1.30` for one address.
- **A firewall blocks port 8484.** Allow UDP and TCP port 8484 from your network on the devices. On macOS, allow incoming connections for `beam.smp` (the first start may ask); with "Block all incoming connections" or stealth mode on, only `--sweep` works. On Linux with ufw: `ufw allow from 192.168.1.0/24 to any port 8484 proto udp` (and `proto tcp`).
- **The request comes from a non-private address** (a VPN or CGNAT range such as `100.64.0.0/10`). Devices answer private addresses only; prefer `--host` or `--sweep`, or start the device with `NERLNET_DISCOVERY_ALLOW=any`.
- **Discovery is turned off** on the device (`NERLNET_DISCOVERY=off`). `--sweep` still finds it.
- **The device runs a release before 1.7.2.** A sweep still finds it, marked as legacy.

Details: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md#firewall-notes).

</details>

<details>
<summary><b>Which ports must be open?</b></summary>

| Port | Protocol | Used for |
|---|---|---|
| 8484 | TCP | each device's control endpoint: deployments, `/status`, sessions, discovery sweeps |
| 8484 | UDP | discovery requests and replies |
| every entity port in the DC file | TCP | traffic between the main server, API endpoint, routers, sources and clients |

Keep port 8484 inside your cluster network: whoever can reach it can deploy to and reset the device.

</details>

<details>
<summary><b>Keeping other hosts from failing or stopping a run (<code>NERLNET_RECEIVER_ALLOWED_HOSTS</code>)</b></summary>

The Python `ApiServer` receives results and acks from the main server. By default it accepts them from any host, so another machine on the network could post `main_server_error` (which fails the current run) or `/terminate`. On a shared network, set `NERLNET_RECEIVER_ALLOWED_HOSTS` (new in 1.7.4, optional) on the machine that runs the `ApiServer`, before starting Jupyter or NerlWorld:

```bash
export NERLNET_RECEIVER_ALLOWED_HOSTS=devices                    # the device IPs of the current dc file
export NERLNET_RECEIVER_ALLOWED_HOSTS=10.0.4.0/24,192.168.1.20   # or addresses and networks
```

Loopback is always allowed; any other host gets `403`.

**NAT and containers.** Do not use `devices` when the main server reaches the `ApiServer` through NAT or a container bridge (Docker, a VM with NAT networking): its posts then come from another address, and a refused message is not retried, so results never arrive. List that address or network instead. An invalid list refuses every request and logs an error, so if results stop arriving right after you set the variable, check its spelling first. Details: [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

</details>

## Still stuck?

1. Run `nerlnet doctor --deep` and `nerlnet status`, and copy their output.
2. Copy the last part of the log: `nerlnet run daemon logs -n 200`.
3. Note your OS, Nerlnet version (`nerlnet --version`) and the experiment files you used.
4. Ask on [Discord](https://discord.gg/xwBTbzER) or open a [GitHub issue](https://github.com/leondavi/NErlNet/issues) with that information.

The full installer troubleshooting reference is in [docs/Install.md](https://github.com/leondavi/NErlNet/blob/master/docs/Install.md#troubleshooting).

## Next steps

- [Installation and Setup](Installation-and-Setup)
- [Quick Start](Quick-Start)
- [FAQ](FAQ)
- [NerlWorld](NerlWorld)
