# Remote Controller: NerlWorld here, the main server there

Say your cluster lives in a lab: a few devices on the lab network, and a strong machine there that should run the main server. You want to design, start and watch experiments from your laptop at home, without copying files around and without keeping a terminal open on the lab machine. That is what the remote controller is for.

With it, NerlWorld runs on your computer while the main server and its API endpoint run on another host that you reach over SSH. NerlWorld uploads what the run needs, streams the run's progress to your screen as if it were local, and copies the results back into your workspace. Results, Compare and Export then work exactly as for a local run.

**New in 1.7.3.** You only need this page if the main server should run somewhere other than the computer in front of you. For everything on one machine, or a cluster on your own LAN, the normal [NerlWorld](NerlWorld) setup is simpler.

**What you will learn**

- When the remote controller helps, and what you need before you start
- How to set it up, step by step, with what you will see at each step
- How runs survive a dropped connection, and how to detach and reattach
- What stays on the host, and how it is cleaned up
- The limits, and what to do when something goes wrong

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/remote-controller-1-dark.png">
  <img src="images/figures/remote-controller-1-light.png" alt="NerlWorld on this computer talks over an SSH channel to nerlnet bridge on the main server host. On the host, a detached run host keeps every event in events.ndjson and the ApiServer drives the main server, which talks to router_1, client_1 and worker_1 on the cluster network. Inputs are uploaded once; results come back to the local run folder. When the connection drops, the run goes on, NerlWorld reconnects after 2, 4, 8 up to 60 seconds for 30 minutes, and the missed events are replayed.">
</picture>

*Only small protocol lines and the inputs (once) cross the SSH connection; the data stream stays on the cluster network.*

---

## When you would want it

- **The devices are far away, the main server should be near them.** During a run the API endpoint talks to every device directly. Running it on a host on the cluster's network keeps that traffic local; only small event lines (a few hundred bytes each) travel to your laptop.
- **You want to close your laptop.** The run belongs to the host, not to your SSH session. Detach, close NerlWorld, and reattach later, from the same computer or another one.
- **You run long sweeps.** Inputs are cached on the host by content, so a sweep of ten variants uploads its dataset and models once.

Why not just forward a port over SSH? The API endpoint must listen on the main server device's address from the DC file, it talks to every device during the run, and a tunnel would have to carry the whole data stream. Running the bridge on the host avoids all three.

## What you need

1. **Nerlnet 1.7.3 or newer on the host**, installed for your user like on any device. Use the same minor version on both computers: the Doctor warns about a different patch version and fails on a different minor version.
2. **Key-based SSH login** from your computer to the host. NerlWorld runs `ssh` with `BatchMode=yes`: it never asks for a password and never stores one.
3. **The main server device on the host's address.** In your DC file, the device that hosts the main server (its API endpoint moves with it) must have the host's IPv4 address.
4. **A local NErlNet checkout** on your computer, as for any NerlWorld use: your configs and relative model paths resolve there.

## Set it up

1. **Install Nerlnet on the host** and check it:

   ```bash
   curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
   nerlnet bridge probe --json
   ```

   **What you'll see:** one line of JSON with the facts NerlWorld checks: the Nerlnet and Python versions, the host's addresses, whether the work directory is writable, and more.

2. **Make sure you can log in without a password:**

   ```bash
   ssh-copy-id user@host          # or: ssh-add ~/.ssh/id_ed25519
   ssh user@host true             # must return at once, without a prompt
   ```

   **What you'll see:** the second command prints nothing and returns immediately. If it asks for a password, NerlWorld cannot log in yet.

3. **Place the main server on the host.** In NerlWorld, open Setup › Devices and give the main server's device the host's IPv4 address. (In NerlDesigner, the same address goes on the device in the inspector.)

   **What you'll see:** NerlWorld no longer complains that the address is not one of this computer's; in SSH mode the Doctor checks it against the host's addresses instead.

4. **Point NerlWorld at the host.** Open **Doctor** › **Main server connection**, choose **SSH host**, and fill in the host, port and user. Leave fields empty to use the main server device's SSH settings from the Cluster step, then your SSH config and agent. Press **Test connection**.

   <p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-remote-controller.webp" width="900" alt="NerlWorld Doctor, Main server connection card with SSH host selected: host gpu-box, port 22, user lab, key from the agent or SSH config, no jump host, the installed nerlnet command, host key policy accept new, dataset uploaded from this computer, keep the run going when the connection drops, end an idle run host after 30 minutes, and keep 10 runs, 14 days and a 10 GiB cache on the host"></p>

   *Doctor › Main server connection.*

   **What you'll see:** the **Remote controller** checks run one by one: the ssh client and settings, the SSH port, the login, Nerlnet and Python on the host, the work directory, the main server address, the API port, and a full round trip through the bridge. Each failed check comes with its fix.

5. **Run as usual.** Press **Run experiment**.

   **What you'll see:** the Run page shows *Connecting to the main server host*, then *Uploading inputs* with a progress bar, then the run itself with its timeline and charts, and finally *Fetching results*. The results land in your local run folder.

For a single session, or for automation, the command line overrides the workspace setting:

```bash
nerlworld --controller ssh://user@host:2222 --run --quit-when-done my_workspace
```

<details>
<summary><b>Light theme</b></summary>

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-remote-controller-light.webp" width="900" alt="The Main server connection card of the NerlWorld Doctor in the light theme"></p>

</details>

## Running: Detach, Reattach, Stop on host

While a run is on the host, the Run page offers three buttons:

- **Detach** lets go of the run. It keeps going on the host; you can close NerlWorld.
- **Reattach** connects again, after a detach or when automatic reconnecting gave up. You see the run's state replayed, then the live stream.
- **Stop on host** cancels the run and ends its run host. NerlWorld asks you to confirm first.

After NerlWorld restarts, a notice points you to **Runs › Remote runs**. There, **Check the host** lists the host's runs. For each one you can **Reattach** (replay its state and follow it to the end), **Fetch results** of a finished run (also of a run started from another computer; its configs come along into a new run folder), or **Stop on host**.

## When the connection drops

Here is what happens if your Wi-Fi drops in the middle of phase 2:

1. **The run goes on.** On the host the run belongs to a *run host*, a process started detached from your SSH login. It never cancels a run because a client went away, and it writes every event, numbered, to `events.ndjson`.
2. **NerlWorld notices.** SSH keepalives notice a dead link in about a minute (a closed connection at once). The Run page shows *Connection lost – reconnecting*.
3. **NerlWorld reconnects by itself,** after 2, 4, 8 … up to 60 seconds between tries, for 30 minutes. You can press **Reattach** to try right away.
4. **Nothing is lost or done twice.** NerlWorld attaches from the last event it has; the host replays what you missed, then the live stream continues. Commands that did not reach the host are resent with their ids, and the host ignores an id it has already handled. If the run finished meanwhile, the results are fetched as usual.

If you prefer the old behaviour, untick **keep the run going when the connection drops** (`"detach": false`). The run is then tied to the connection, and a dropped connection cancels it, like closing NerlWorld during a local run.

## One run per host

Each run takes a lock on the host. A second run on the same host is refused with *busy: run X started at T from H*. Since 1.7.4 NerlWorld turns that refusal into a dialog, *The main server host is busy*, that says who started the other run and when, and offers the ways forward as buttons:

- **Reattach to the running experiment**, when that run was started from this workspace: you follow it as if you had started it.
- **Stop the run on the host…** stops the other run. It asks first, because the run may be someone else's.
- **Retry** starts your run again once the other one is done.
- **Details** shows the refusal exactly as the host sent it, with a link to Runs › Remote runs.

The same actions stay on the failed run's card on the Run page after you close the dialog. `nerlworld --dialog remote-busy` shows the dialog with a sample. From a shell, `nerlnet bridge kill X` on the host stops run X.

## What stays on the host, and how it is cleaned up

Everything lives below the host's private runtime directory (`~/.cache/nerlnet/run` on Linux, `~/Library/Caches/nerlnet/run` on macOS, every directory mode 0700), in a `nerlworld/` folder:

- `cache/` holds the uploaded inputs, named by their sha256. A file is uploaded once, in resumable chunks, and verified on the host.
- `runs/<run id>/` is one run's work directory: the configs as sent, the inputs (hard links into the cache), the results, `events.ndjson`, and the run host's own log `host.log`.

Before each run NerlWorld removes old work directories and unused cached inputs. By default it keeps at most 10 runs, none older than 14 days, and at most 10 GiB of cached inputs that no kept run uses (**Keep on the host** in the Doctor). A work directory whose run host is still alive is always kept. A run host whose run finished ends by itself after 30 minutes without NerlWorld attached (**end an idle run host after**).

If your dataset is already on the host, choose **already on the host** under Dataset: the experiment's `csvFilePath` is then used on the host as written (use an absolute path, `~` or `$NERLNET_DATA_DIR`).

## The cluster token (optional)

If your devices protect their control requests with a shared token (see [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md)), set the token file in NerlWorld's Doctor settings as usual. NerlWorld sends the token to the host over the SSH channel's standard input, never on a command line, and the API endpoint on the host uses it for the run.

## Security in short

- NerlWorld uses your SSH client, config, agent and `known_hosts`, with `BatchMode=yes`: no password prompts, ever.
- The connection is hardened: no terminal, no X11, no agent forwarding, no port forwarding.
- Host keys: **accept new** trusts a host seen for the first time, like your first `ssh` in a terminal; **known hosts only** requires it to be in `known_hosts`. A changed key always fails.
- Nothing new listens on either computer. The run host listens only on a private unix socket on the host.

## Limits

- The Cluster, Machines and Monitor steps still probe the devices from your computer, and LAN discovery sees your computer's network.
- One run per host at a time.
- Each NerlWorld session opens its own SSH connections; one shared connection (multiplexing) is not implemented yet.
- Reattaching after a restart needs the run's folder (or the host's run list); a run in step mode cannot be paused again after you reattach.
- NerlWorld still needs a local NErlNet checkout.

## If something looks off

The Doctor and the Run page translate ssh's messages into fixes. The common ones:

- *refused the SSH login* usually means your key is not on the host. Run `ssh-copy-id user@host`, or `ssh-add` your key.
- *the host key changed* means the host's identity is different from last time. If the host was reinstalled, verify the new key and run `ssh-keygen -R host`; otherwise do not connect.
- *timed out* or *no route* points at the network: check the VPN, the SSH port, or set a jump host.
- *Nerlnet was not found* on the host: install it, or point NerlWorld at it under **Nerlnet on the host**.
- *no remote-controller support*: run `nerlnet upgrade` on the host (1.7.3 or newer).
- *API endpoint … not an address of the host*: give the main server's device the host's IPv4 address (Setup › Devices).
- *busy: run X started at T from H* (*The main server host is busy*): another run holds the host. Use the dialog's buttons: **Reattach to the running experiment** (a run started from this workspace), **Stop the run on the host…**, or **Retry** once it finished; from a shell, `nerlnet bridge kill X` on the host. See [One run per host](#one-run-per-host).
- *the run host … ended before the run finished*: it was stopped or crashed. Look at `host.log` in the run's work directory on the host.

Run `nerlnet bridge probe --json` on the host to see what NerlWorld sees. The full reference, including the settings and the protocol, is [docs/RemoteController.md](https://github.com/leondavi/NErlNet/blob/master/docs/RemoteController.md).

## Next steps

- [NerlWorld](NerlWorld): every step of the app
- [Installation and Setup](Installation-and-Setup): installing Nerlnet on the host
- [Troubleshooting](Troubleshooting): more fixes
- [docs/RemoteController.md](https://github.com/leondavi/NErlNet/blob/master/docs/RemoteController.md): the reference
