# NerlDesigner

You have an idea for an experiment: maybe two Raspberry Pis that each learn from their own sensor, a laptop that averages their models, and a slow Wi-Fi link in between. You could write the three JSON files by hand, but it is easy to get a port, a name or a row range wrong, and you only find out when the run fails.

NerlDesigner is the desktop app for that job. You draw the machines and what runs on each one, design the models the workers train, and plan which data each phase uses. It checks everything as you go and tells you, in plain words, what is missing. When the design is ready, it hands the project to [NerlWorld](NerlWorld) to run.

This page shows you around the app, from a first look at an example to routing and multi-machine setups. You do not need to read it top to bottom: the first two sections are enough to start, and the rest is there when you need it.

NerlDesigner reads and writes the same `dc_`, `conn_`, `exp_` and `worker_` JSON files as the rest of Nerlnet, so anything you design here also works from Python and Jupyter. It is written in Rust (egui), runs on Linux and macOS, and its source is in [src_rs/nerl_designer](https://github.com/leondavi/NErlNet/tree/master/src_rs/nerl_designer).

![NerlDesigner: the single-machine example on the Cluster page, drawn as connected bubble spheres inside a device frame](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-cluster.webp)

## Contents

- [Install and launch](#install-and-launch)
- [A first look: open an example](#a-first-look-open-an-example)
- [The window, projects and library folders](#the-window-projects-and-library-folders)
- [Build the cluster on the canvas](#build-the-cluster-on-the-canvas)
- [Find your machines with Discover hosts](#find-your-machines-with-discover-hosts)
- [Router policies and the Routes overlay](#router-policies-and-the-routes-overlay)
- [Generate a federated cluster with the FL wizard](#generate-a-federated-cluster-with-the-fl-wizard)
- [Configuration: every field as a form](#configuration-every-field-as-a-form)
- [Design worker models](#design-worker-models)
- [Plan the experiment flow](#plan-the-experiment-flow)
- [Shape each link: network emulation, cost and outages](#shape-each-link-network-emulation-cost-and-outages)
- [Validate and save](#validate-and-save)
- [Run in NerlWorld](#run-in-nerlworld)
- [Keyboard shortcuts and appearance](#keyboard-shortcuts-and-appearance)
- [If something looks wrong](#if-something-looks-wrong)

## Install and launch

The Nerlnet installer builds NerlDesigner when a Rust toolchain is available, and adds a menu entry on Linux or an app bundle on macOS (see [Installation and Setup](Installation-and-Setup)).

Any of these commands opens NerlDesigner:

```bash
nerlnet designer examples/local_single_machine   # through the nerlnet command
nerldesigner [project_dir | file.json ...]       # the installed app (~/.local/bin)
./NerlDesigner.sh                                # from a checkout; rebuilds when the sources changed
nerldesigner exp_my.json --focus exp_my.json     # start on the page that matches the file
```

<details>
<summary>What you pass decides where NerlDesigner starts</summary>

| Argument | What happens |
|---|---|
| a folder | opened as the project; the app starts on the Cluster page |
| a JSON file | imported into the current project |
| `--focus <file>` | picks the start page from the file prefix: `conn_` opens Cluster, `exp_` opens Experiment, `worker_` opens Workers |

</details>

<details>
<summary>Installed app locations, Gatekeeper and building by hand</summary>

**Installed apps.** Linux: `~/.local/share/applications/org.nerlnet.NerlDesigner.desktop`. macOS: `~/Applications/NerlDesigner.app`. The macOS app is ad-hoc signed; if Gatekeeper blocks a copied app, run:

```bash
xattr -dr com.apple.quarantine ~/Applications/NerlDesigner.app
```

**Building by hand.** `cd src_rs && cargo build --release` produces `src_rs/target/release/nerldesigner`. It needs Rust 1.85 or newer; Linux also needs `libxkbcommon`, the Wayland or X11 libraries and GTK 3 (for file dialogs). See [src_rs/README.md](https://github.com/leondavi/NErlNet/blob/master/src_rs/README.md).

</details>


## A first look: open an example

The quickest way to learn NerlDesigner is to open a working project and poke at it. You cannot break anything: since 1.7.4 a bundled example opens read-only, and your changes become a copy of your own the moment you keep them (see [Bundled examples stay as shipped](#bundled-examples-stay-as-shipped)).

On a fresh start, the Overview page shows a **Your first cluster** checklist that ticks itself as you go: place devices, entities and workers (open an example, use the FL wizard, or add them by hand); describe the experiment; fix what validation finds; save and run it in NerlWorld. Each item has a button that takes you there. Hide it when you no longer need it; the View menu brings it back.

1. Run `nerlnet designer examples/local_single_machine`.

   **What you'll see:** the Cluster page shows one device frame, `local` at `127.0.0.1`, holding the main server, `router_1`, `source_1`, `source_2`, `client_1` and `client_2`, with four small worker spheres under the clients. Every sphere carries its name inside, and the top bar says *Example (read-only)*.
2. Click `router_1`.

   **What you'll see:** the inspector on the right shows its port, its links and its routing settings.
3. Open the **Validation** page (`Cmd+6`).

   **What you'll see:** "Everything checks out — the project is ready to run."
4. Press **Run in NerlWorld** in the top bar.

   **What you'll see:** NerlWorld opens the same folder, ready to run.

That is the whole loop: design, check, run. Everything below adds detail to one of those three steps.

**Help is never far.** Many settings have a small help button: hover it for a short explanation, click it to open the matching page of this wiki. The **Help** menu links the wiki and the command palette.

## The window, projects and library folders

A **project** is simply a folder of Nerlnet JSON files; there is no hidden project format. NerlDesigner uses one `dc_`, one `conn_` and one `exp_` file per folder (the first by name) plus every `worker_` file.

### Pages

The window has **Design** pages followed by **Check & run** pages. Switch with `Cmd+1` to `Cmd+7` (Ctrl on Linux), the View menu or the page list on the left.

| # | Page | What you do there |
|---|---|---|
| 1 | Overview | project files, counts, issues, bundled examples, recent projects |
| 2 | Cluster | the visual cluster designer (devices, entities, router links, collaborations, routes) |
| 3 | Configuration | every field of the distributed config as forms, with a JSON preview |
| 4 | Workers | worker models: libtorch, ONNX Runtime, legacy conversion, templates |
| 5 | Experiment | dataset, data split, phases, review |
| 6 | Validation | every check across all files, with an error/warning count bubble |
| 7 | Run | build and run Nerlnet, launch JupyterLab, probe ports, console |

The pages scroll in both directions and fit small windows (down to about 980 x 640 pixels). Long names are shortened with an ellipsis and shown in full when you hover them.

### Parts of the Cluster page

- **Top bar** — the project name (a dot marks unsaved changes; *Example (read-only)* for a bundled example), undo/redo, **Save** (**Save a copy…** for an example), **Run in NerlWorld**, the validation badge and the theme button.
- **Cluster toolbar** — **Add**, **FL wizard**, **Link mode**, **Arrange**, **Fit**, **Routes**, **Hosts**, **Place all on one device**, **Auto-link (star)**; **Export** and **View** on the right, next to the zoom level. On a narrow window the right-hand group moves to its own row.
- **Device frames** — each device with its name and IPv4 in the header; the entities placed on it sit inside the frame. After a discovery, a light at the right end of the header shows whether the machine is online, busy or offline.
- **Entities** — every main server, router, source and client is a half-transparent bubble sphere with its name inside (see [How the canvas draws a cluster](#how-the-canvas-draws-a-cluster)).
- **Router links** — the connection map, drawn as tubes between entities and routers.
- **Workers** — small spheres on a comb under the client that hosts them. Drag one onto another client to re-host it; double-click to edit its model.
- **Inspector** — the properties of the selection (device, entity, worker, link or collaboration).
- **Minimap and legend** — the minimap appears when part of the cluster is out of view; click or drag it to move the view. The **LEGEND** pill shows the colour of every kind.

### Opening and saving

1. **Open a project** with `Cmd+O` (File › **Open project folder…**), from File › **Open recent**, from a bundled example on the Overview page, or by dropping a folder on the window. Dropping JSON files imports them (File › **Import JSON files…**, `Cmd+I`).
2. **Start a new project** with `Cmd+N`. It begins as a small single-machine cluster you can run straight away: device `device_1` at `127.0.0.1`, the main server on port 8081 with its API endpoint on 8082, router `router_1`, source `source_1` and client `client_1` with worker `worker_1`. Everything you add afterwards with **Add**, **Duplicate** or the FL wizard gets a readable name too, such as `router_2` or `worker_2` (see below). For anything bigger, the [New cluster wizard](#the-new-cluster-wizard) asks a few plain questions and builds it for you.
3. **Save** with `Cmd+S`, or **Save to folder…** with `Shift+Cmd+S`. A project that was never saved asks for a folder (starting in `~/.nerlnet/json`).

### The New cluster wizard

**New in 1.7.4.** Not every first cluster is federated, and the FL wizard asks a lot of questions you may not have answers for yet. **New cluster…** is the plain alternative. Open it from the Overview page, File › **New cluster…**, `Shift+Cmd+N` or the command palette, and answer four short steps:

| Step | What you choose |
|---|---|
| 1. Devices | a name for the cluster, how many devices and the first IPv4 address |
| 2. Workers and model | workers per device and the one model they all train (the new-project MLP or a libtorch template) |
| 3. Data flow | sources, clients and routers, and optionally a CSV file |
| 4. Review | what will be created, with the live validation result |

**What you'll see:** the new cluster opens on the Cluster page with readable names (`device_N`, `router_N`, `source_N`, `client_N`, `worker_N`, ports from 8083) and it passes validation as created, so you can press **Run in NerlWorld** straight away. Want federated learning instead? That is the [FL wizard](#generate-a-federated-cluster-with-the-fl-wizard).

### Bundled examples stay as shipped

**New in 1.7.4.** The examples that ship with Nerlnet (the `examples/` folder and `inputJsonsFiles/debug` and `inputJsonsFiles/vision` of the checkout) are always there to start over from. Open one from the Overview page, the Library or a folder, and the top bar shows *Example (read-only)*. Explore and edit as much as you like: your first change, or **Save a copy…**, offers to keep your version as `<example>_copy` in your workspace, `~/.nerlnet/json` (or **Change…** for another folder).

- An existing folder is never replaced without your consent.
- A relative dataset path becomes absolute in the copy, so the copy still finds the example's data.
- From then on the copy is an ordinary project. Nothing is ever written into the bundled folders.

![Overview page: project files, counts and bundled examples](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-overview.webp)

### The Library and library folders

The **Library** (`Cmd+L`, File › **Library…**) lists every Nerlnet file in your library folders. By default these are `<repo>/inputJsonsFiles` and `~/.nerlnet/json`; add more folders on its **Library folders** tab. The list is stored in `~/.nerlnet/settings.json` (key `json_dirs`) and is shared with NerlWorld and the Python API server, so a folder you add here also appears in `api.showJsons()`.

### Command palette

`Cmd+K` opens a fuzzy search over pages and commands, including **New cluster…**, the FL wizard and Run in NerlWorld.

## Build the cluster on the canvas

This is where you spend most of your time. The Cluster page edits two files at once: the **distributed config** (devices and the entities on them) and the **connection map** (which entity is linked to which router). You never have to think about the files while you draw. If the entity roles are new to you, read [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained) and the [Glossary](Glossary) first.

### How the canvas draws a cluster

We call it the bubble canvas, and it is meant to be read at a glance. Each kind of entity has its own colour, every sphere carries its name inside, and its size says how central it is: the main server is the biggest bubble, workers the smallest.

| What you see | What it means |
|---|---|
| The largest sphere, in crimson | the **main server**. Its **API endpoint** is the small "API" satellite docked to it |
| Large spheres | **routers** |
| Medium spheres | **clients** (a deeper blue) and **sources** |
| Small spheres on a comb under a client | the **workers** that client hosts |
| Violet rings | federated roles in a collaboration |
| Tubes | router links. They pass behind the bubbles and plug into the glass rim, and bend only when a sphere is in the way |
| Tinted hull and dashed violet edges | a collaboration and its sync edges (turn them on or off in **View**) |
| Warning circle or error diamond on a sphere | a validation warning or error for that entity |
| A glass label beside a sphere, with a dot in the sphere's colour | a name too long to fit inside that sphere |

The spheres are half transparent, like soap bubbles, so links and the canvas show through them. The colours were chosen to stay distinct for the common forms of colour blindness, and **Export › SVG image…** draws the same bubbles layer for layer.

**Names inside the spheres (new in 1.7.4).** Every sphere shows its name inside, on a dense coloured core with at least 4.5:1 contrast, so you can read the cluster without hovering. A sphere grows to fit its name, but all spheres of one role share one size and one font, so rows stay even: short names are drawn a little larger, slightly long ones a little smaller. A name too long even for the role's largest sphere keeps the role icon inside, and the name goes beside the sphere in a small glass label with a dot in the sphere's colour. That label is placed clear of other spheres, tubes, worker combs, sync arcs and labels, and a name that is still too long is shortened in the middle, so the trailing index (`worker_12`, `client_3`) stays readable. Selection, device frames, **Arrange** and the SVG export all use the new sizes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerldesigner-1-dark.png">
  <img src="images/figures/nerldesigner-1-light.png" alt="A device frame with the crimson main server sphere and its API satellite, a router, a source with a warning badge, a client with three workers on a comb, tubes, label plates and a violet federated ring, each numbered and explained.">
</picture>

*Reading the bubble canvas: each number points at one kind of thing you will meet on the Cluster page. This figure was drawn before 1.7.4, when names sat on plates below the spheres (9); today each name sits inside its sphere, or in a glass side label when it is too long.*

### Add devices and entities

1. Choose **Add › Device** to create a device (`device_1`, `device_2`, …).
2. Select a device, then **Add › Router**, **Source** or **Client**, or **Add › Worker**. New entities get readable names (`router_N`, `source_N`, `client_N`, `worker_N`), are placed on the selected device with the next free port, and are linked to the first router automatically. A new worker joins the selected client (or the first client).
3. `mainServer` and `apiServer` are reserved names and cannot be deleted.

You can rename anything in the inspector. Names must start with a lower-case letter, because they become Erlang atoms (fixed symbols inside the runtime). Files with short names such as `r1` or `w1` load and work exactly as before.

**The main server and its API endpoint.** The API endpoint (`apiServer`, the address the Python ApiServer uses) is part of the main server. The canvas draws it as a satellite docked to the main server, and moving the main server to another device moves its API endpoint with it. The file format is unchanged: `apiServer` keeps its own section and port in the DC file, and the Python ApiServer still runs as its own process. A file that places the API endpoint on another device is kept as written; validation warns and offers **Move the API endpoint to the main server's device**.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-api-endpoint.webp" width="900" alt="NerlDesigner with the single-machine example: the main server selected, its inspector showing port 8081, the device and an API endpoint box with API port 8082; on the canvas the API endpoint is a small satellite docked to the crimson main server"></p>

*Select the main server to edit its API endpoint in the same inspector.*

### Arrange and move

- Drag an entity into another device frame to move it there; drag a device by its header.
- **Arrange** lays the cluster out **By device** (devices on a grid, entities grouped by role) or **By topology** (columns by hop distance from the main server). Routers are ordered along their links, so a ring of four routers is drawn as a square, and each router's sources and clients sit right under it, so links stay short and straight.
- **Fit** (`F`) frames everything.
- **Place all on one device** runs the whole cluster on the first device, which is handy for testing on one machine.

### Draw router links

Use any of these:

- `Shift`-drag between two entities;
- drag from the handle on an entity's edge;
- turn on **Link mode** (`L`) and click two entities.

One end of every link must be a router. The API endpoint is part of the main server and needs no link of its own. **Auto-link (star)** replaces all links with one router connected to everything.

### Edit in the inspector

Select anything to edit it.

- **Entities** have a name, a port, a device and router links.
- **Sources** add a type (CSV file, synthetic stream, live sensor), a sending policy (broadcast, round robin, random), a rate and epochs. See [Sensors and Data Sources](Sensors-and-Data-Sources).
- **Routers** have a routing policy, failover, traffic shaping and static routes. See [Router policies and the Routes overlay](#router-policies-and-the-routes-overlay).
- **Workers** show the model they run and, after a discovery, which backends (torch, onnx) their host has loaded.
- An entity without a link shows "not linked — it cannot reach the main server".

### Device addresses, LAN scan and port conflicts

These tools in the inspectors save you from typing addresses and ports by hand:

| Tool | Where | What it does |
|---|---|---|
| **This host** | device inspector | sets the device's IPv4 to the address of this machine (reads "no network" when only loopback is available). For a single-machine run keep `127.0.0.1` |
| **Discover hosts** | toolbar **Hosts**, device inspector | finds the machines of the LAN that run Nerlnet; see [Find your machines with Discover hosts](#find-your-machines-with-discover-hosts) |
| **Scan the LAN for hosts** | device inspector | pings a CIDR range (default: this machine's /24; /16 to /32 allowed, large ranges ask first) and offers "use for this device" for every host that answers, whether or not it runs Nerlnet |
| **Use free port** | device and entity inspectors | two entities on the same port of a device are flagged; one click moves the clashing entity to the next port no entity of the cluster uses |

Placeholder addresses such as `x.x.x.x` are accepted, but shown in amber and warned about until you set a real address.

![Device inspector: This host, port conflicts and LAN scan](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-this-host.webp)

![Entity inspector: one click moves a clashing entity to a free port](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-port-conflict.webp)

### Export the drawing

**Export › Graphviz DOT…** or **SVG image…** saves the cluster drawing for papers and slides. The SVG keeps the bubble look and embeds the glyphs as paths, so it renders the same everywhere.

## Find your machines with Discover hosts

Say you have three Raspberry Pis on your desk, each running Nerlnet, and you do not remember which address belongs to which. Each device in your design needs the address of a real machine. Instead of looking addresses up, let NerlDesigner ask the network who is there.

1. Start Nerlnet on each machine (`nerlnet run daemon start`).
2. Press **Hosts** in the Cluster toolbar.

   **What you'll see:** the **Discover Nerlnet hosts** window lists every machine that answered, with its host name, address (a choice for machines with several network interfaces), Nerlnet version, state and session, the worker backends it has loaded, and its system. Versions that differ from yours are flagged.
3. For each host, choose **Add as device** (a new device named after the host, at the chosen address) or **Assign to** an existing device (sets that device's address).

   **What you'll see:** the device frames on the canvas get a presence light: **online**, **busy** (a session runs there) or **offline**. The worker inspector shows whether the worker's host has the torch or onnx backend.

Discovery sends a UDP broadcast on port 8484 and, when nothing answers, sweeps the local network over TCP. Tick **Also sweep the local network** to sweep anyway, and use **Other subnets** for machines behind a router (addresses are asked directly, ranges are swept). The Hosts toolbar button shows how many hosts were found. The same protocol runs behind `nerlnet discover` and NerlWorld's Discover & map step; details are in [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

**If something looks off:** if no host appears, a firewall usually blocks UDP or TCP port 8484 on the machines, or the network drops broadcasts (guest Wi-Fi often does). Try **Other subnets** with the machine's address, and see [Troubleshooting](Troubleshooting).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-discover-hosts.webp" width="900" alt="NerlDesigner Discover Nerlnet hosts window over the routing ring: four hosts found with address, version, state and backends; one host already assigned to device local, others offering Add as device and Assign to, a version mismatch flagged and a pre-1.7.2 host marked"></p>

*The **Discover Nerlnet hosts** window. Hosts that run another Nerlnet version are flagged, and a host already used by a device shows that device.*

## Router policies and the Routes overlay

You only need this section if your cluster has more than one router. Routers pass messages between sources, clients and the main server; when there are two ways to the same place, a **router policy** decides which neighbour a message goes to next. NerlDesigner lets you choose policies, see the routes they produce before you run anything, and fix routing problems with one click. The ideas are explained in [Router Policies](Router-Policies); this section shows where they live in the app.

### The router inspector

Select a router to see its **Routing** section:

| Control | What it does |
|---|---|
| **Routing** | the policy: **Shortest path (routing table)** (`0`) or **Equal-cost multipath (ECMP)** (`1`), which spreads destinations over equally good next hops |
| **Failover** | detour frames over a precomputed loop-free alternate when a link goes down (frame wire only). Shows the share of destinations that have an alternate |
| **Traffic shaping** | **Class weights** (control, federated updates, data batches, bulk transfers), **When a queue is full** (drop the newest or the oldest) and **Oldest message kept** (drop data waiting longer than this) |
| **Static routes** | pin the next hop for one destination; the next hops offered are the router's neighbours. Press **Pin** to add one |
| **Routing table (predicted)** | every destination with its next hop, the other equal-cost candidates and the failover alternate (node or link protecting) |
| **Show the routes to …** | draws every entity's next hop towards this router on the canvas |
| **Hop limit and failover timing** | jumps to the cluster-wide routing settings on the Configuration page |

Routing messages (errors, warnings and notes) appear in the inspector and on the Validation page, many with a one-click fix. They are the same messages the main server and the Python validator produce, because NerlDesigner runs the same routing algorithms (checked against shared test vectors).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-router-inspector.webp" width="900" alt="NerlDesigner router inspector for router_2 on the routing ring: Equal-cost multipath, failover on with 87 % of destinations covered, and custom traffic shaping"></p>

*The router inspector on the routing ring example.*

### The Routes overlay

Routing is hard to picture from a table, so NerlDesigner draws it. Pick a destination in the **Routes** menu of the toolbar (or press **Show the routes to …** in an inspector) to see how every entity reaches it:

- **solid arrows** are the next hops in use;
- **dashed arrows** are the other equal-cost candidates of ECMP routers;
- **dotted arrows** are failover alternates.

Choose **Off** or press `Esc` to close it. Try it on [examples/routing_ring](https://github.com/leondavi/NErlNet/tree/master/examples/routing_ring): with ECMP, the two clients on the far side of the ring are reached through different halves of the ring.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-routes-overlay.webp" width="900" alt="NerlDesigner Routes overlay towards client_2 on the routing ring, dark theme: solid green next hops, dashed equal-cost candidates, dotted amber failover alternates"></p>

*The Routes overlay towards `client_2`, as it looks in the app.*

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-routes-overlay-light.webp" width="900" alt="The same Routes overlay in the light theme"></p>

*The same view in the light theme.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/nerldesigner-2-dark.png">
  <img src="images/figures/nerldesigner-2-light.png" alt="Routes to client_2 on the ECMP ring: solid arrows for the next hops in use, a dashed arrow for router_1's other equal-cost candidate router_2, a dotted arrow for its failover alternate.">
</picture>

*The Routes overlay: solid next hops, dashed equal-cost candidates, dotted failover alternates.*

## Generate a federated cluster with the FL wizard

Building a federated cluster by hand means many entities, many ports and settings that must match. It is the most error-prone thing you can do in a text editor, which is exactly why the wizard exists. The **FL wizard** (Cluster toolbar, or the command palette) builds a complete, validated federated, hierarchical, gossip or fusion cluster in seven steps. For the ideas behind each paradigm see [Federated Learning Explained](Federated-Learning-Explained) and [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

You answer seven short questions; for a first try, pick a recipe in step 1 and accept the defaults.

<details>
<summary><b>The seven steps and their choices</b></summary>

| Step | Choices |
|---|---|
| 1. Paradigm | start from a recipe — **FedAvg · 4 clients**, **FedAdam · non-IID**, **Robust · median**, **DP-FedAvg**, **Hierarchical · edge → cloud**, **Gossip · ring**, **Fusion · ensemble**, **Image tiles · fusion** — or choose federated, hierarchical, gossip or fusion and name the collaboration |
| 2. Strategy | FedAvg, FedAvg with momentum, FedProx, FedAdam, FedYogi, FedAdagrad, coordinate-wise median, trimmed mean, Krum or Multi-Krum. Fusion uses soft or majority voting; gossip has no server strategy |
| 3. Topology | clients (1–64), workers per client, aggregators (hierarchical), devices (1–32) with the first device IP, star or two-level tree routers, and the first port; ports are handed out so none conflict |
| 4. Data | contiguous slices, IID shuffle, non-IID Dirichlet (α) or label shards; the CSV file, features and labels; an illustrative preview of the label mix per source |
| 5. Model | the model all members share |
| 6. Rounds & privacy | round, participation, privacy, compression and evaluation options |
| 7. Review | the per-file diff and validation; press **Apply to project** |

</details>

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-wizard.webp" width="900" alt="NerlDesigner FL wizard, step 1: recipe cards FedAvg 4 clients, FedAdam non-IID, Robust median, DP-FedAvg, Hierarchical edge to cloud, Gossip ring, Image tiles fusion and Fusion ensemble, then the paradigm choice"></p>

*Step 1 of the wizard: start from a recipe or choose a paradigm.*

Applying replaces the DC, the connection map and the experiment of the project (standalone worker files are kept). That sounds drastic, but undo (`Cmd+Z`) brings the old project back, so you can experiment freely.

**What the wizard creates**, with readable names: devices `device_1…device_N`; router `router_1` (plus `router_2…` for a two-level tree); a client `server_client` hosting the coordinator worker (`fed_server` for federated, `global_server` for hierarchical, `fuser` for fusion); clients `client_1…client_N` with their workers (`worker_1…`, or `worker_1_1…` with several workers per client); sources `source_1…source_N`; for hierarchical, `aggregator_1…` on `aggregator_client_1…`; one collaboration; and an experiment with a training and a prediction phase.

**Strategy parameters** use the names the runtime reads: `server_lr` and `momentum` (FedAvgM), `beta` (trimmed mean), `f` (Krum), `f` and `m` (Multi-Krum), `server_lr`, `beta1`, `beta2` and `tau` (FedAdam, FedYogi, FedAdagrad) and `mu` (FedProx). NerlDesigner validates them, and the participation numbers, with the runtime's rules and messages. Older files written with `server_momentum`, `trim_ratio` or `multi_k`, names the runtime never read, are renamed when you open them, with a note.

The collaboration is drawn as a hull around its members; select it to edit it in the inspector. You can also add collaborations by hand with **Add › Collaboration**.

**New collaboration settings in 1.7.4.** The collaboration inspector edits the newest federated options with the runtime's own rules and messages:

- **Round mode** (`round.mode`): synchronous rounds, or buffered asynchronous aggregation (FedBuff) with **Buffer size**, **Maximum staleness**, **Staleness weighting**, **Staleness exponent** and **Staleness hinge**. See [Federated Learning Explained](Federated-Learning-Explained#nobody-waits-buffered-aggregation).
- **Final consensus** for gossip collaborations (`topology.final_consensus`), with its tolerance, maximum rounds and timeout. An `average` consensus on a disconnected graph is flagged before you run.
- **Compression** lists exactly the codecs the runtime accepts: the uplink list now includes `int8_stochastic`, `topk`, `randk` and `delta_int8`, and the downlink list offers `none`, `float16`, `bfloat16` and `delta_int8`. When a project still uses legacy distributed-system types, **Convert legacy FL → collaborations** appears in the toolbar.

**Image tiles.** The **Image tiles · fusion** recipe builds one shared source, four members that each learn from an 8x8 tile, and a fuser. For any fusion collaboration, the inspector has an **Image tiles** group: you set the image size (C×H×W), the grid (rows × columns), the overlap and, if you like, which tile each member takes. It shows the tile size, the `input_tensor_shape` each member should have, and a live preview of the tiles over the image, with each member's name on its tile. A tile no member takes is drawn in amber, and if the section is invalid you see the validation message right there. The experiment plan counts only the tile each member receives, so the planned bytes shrink accordingly. A project that still uses the older offline tiles (`distributedSystemType` 7) gets a toolbar action, **Convert legacy tiles → fusion with tiles**, which turns each tile group into a fusion collaboration with a generated fuser and, when the tile shape is known, a `tiles` section. The ideas: [Image Tiles and Fusion](Image-Tiles-and-Fusion).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-tiles-fusion.webp" width="900" alt="NerlDesigner collaboration inspector for the quadrantTiles fusion collaboration: members tile_0 to tile_3, the fuser, soft voting and round settings, with the Image tiles group below"></p>

*A tiled fusion collaboration selected; the **Image tiles** group is at the bottom of the inspector.*

![Result of the "FedAvg · 4 clients" recipe](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-fl-cluster.webp)

## Configuration: every field as a form

The Configuration page shows the whole distributed config, section by section, with a filter box and a live JSON preview. Use it when you know which setting you want and would rather find it in a form than on the canvas. The header holds the DC file name and links to the sections: **Cluster**, **Devices**, **Routers**, **Sources**, **Clients**, **Workers**, **Models**, **Collaborations**, **JSON**.

- **Cluster** sets the default sending rate (batches per second) and batch size for every source and worker.
- **Main Server** has its port and extra arguments, and an **API endpoint** section with the port and arguments of the Python ApiServer that talks to it.
- **Routers** include the policy and failover of each router.
- Every section has **+ Add**. Rows with a validation problem get a red or amber border and show the messages on hover.

Unknown keys in your files are preserved. For the meaning of every key, see [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-config.webp" width="900" alt="NerlDesigner Configuration page: every section of the distributed config as forms, with section links, a filter box and the file name"></p>

*The Configuration page.*

### Advanced cluster settings

These settings tune the transport, the results and the routing of the whole cluster. You can safely ignore them for your first experiments; the defaults are what the examples use. They are also available from the settings panel of the cluster inspector, and all of them live under `nerlnetSettings`. Leave a field empty to use the default shown in grey; each field has a reset button ("Back to the default"), and the header counts changed and invalid fields.

<details>
<summary><b>Every advanced setting and its default</b></summary>

| Group | Fields (default) |
|---|---|
| Workers | Worker batch timeout (120000 ms) |
| Transport | Wire format (frames by default: chunked, with traffic classes; or legacy HTTP per message) · Local fast path (off) · Largest chunk (1048576 bytes) · Requests in flight (2) · Random seed (0) |
| Queue limits per traffic class | Control (0) · Federated updates (64) · Data batches (256) · Bulk transfers (16) messages |
| Flow control | Credit-based flow control (off) · Initial credits (8) · Credit batch (4) · Credit wait (5000 ms) |
| Results | Results format (automatic, JSON, binary NRES v1) · Results chunk size (4194304 bytes) · Flush interval (2000 ms) |
| Routing | Frame hop limit (16 hops) · Per-route statistics (always on with ECMP) |
| Router failover | Failures before a link is down (3) · Hold-down time (5000 ms) · Return to the primary link (never) · Quiet time before returning (1000 ms) |

</details>

What these knobs do is explained in [Transport Layer Explained](Transport-Layer-Explained), [Router Policies](Router-Policies) and [Statistics and Results](Statistics-and-Results).

![Advanced cluster settings](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-config-advanced.webp)

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-routing-advanced.webp" width="900" alt="NerlDesigner Configuration page of the routing ring: Routing settings (frame hop limit 8, per-route statistics on) and Router failover settings (failures before a link is down, hold-down time, return to the primary link automatically, quiet time), with the routers list set to ECMP below"></p>

*The routing and router failover settings of the routing ring example.*

## Design worker models

A worker is only as good as its model. The Workers page designs the model each worker trains: a libtorch model from the layer designer or a TorchScript file, or an ONNX Runtime model. The full worker reference is in [Workers (Generic Worker)](Generic-Worker).

### Pick or create a model

1. The left panel lists **Cluster models** (grouped by model ID, with a libtorch, ONNX or legacy badge) and **Standalone worker files**.
2. Workers that share a model share one model ID. Edits apply to all of them by default ("apply edits to all N workers sharing this model").
3. **New model from template…** offers 26 templates. The 13 libtorch templates are: MLP classifier, CNN image classifier, LSTM forecaster, GRU sequence classifier, Transformer encoder classifier, Deep CNN (CIFAR-10), MobileNet-style depthwise CNN, 1-D CNN time series, Sensor transformer, LSTM sequence autoencoder, Autoencoder, Federated client and Federated server. The other 13 are legacy OpenNN templates, converted to libtorch when applied.
4. Choose the backend: **libtorch** (`infraType: torch`) or **ONNX Runtime** (`onnx`). Legacy OpenNN workers load with a badge and convert with **Convert to torch**.

### Edit a libtorch architecture

1. Set the input tensor shape (for example `50x5`; for images, batch, channels, height and width such as `50x1x28x28`).
2. Click or drag layers from the palette: Linear, Convolution, Pooling, Normalization, Dropout, Reshape, Embedding, Recurrent, Attention & Transformers, Activations.
3. Read the diagram: it shows the shape after every layer, parameter counts and a memory estimate.
4. Right-click a layer to insert, move, duplicate or remove it.
5. **</> Code view** shows the layer spec as text (the `torch_model_spec` DSL), for example `linear(in=5,out=32); relu(); linear(in=32,out=3)`.

![The libtorch layer designer with shape inference](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-workers.webp)

### Training, precision and devices

The Training tab gathers everything about how a model learns. If you are unsure, start with Adam, a constant learning rate and the loss the template suggests; change one thing at a time.

<details>
<summary><b>Every training choice</b></summary>

| Setting | Choices |
|---|---|
| Optimizer | SGD, Adam, AdamW, RMSprop, Adagrad, L-BFGS, Adamax, NAdam, RAdam, Adadelta, Lion |
| Learning-rate schedule | constant, step, multi-step, exponential, cosine annealing, cosine with warm restarts, one-cycle, reduce on plateau, linear warm-up; stepped every batch or every epoch, with a preview curve |
| Loss | MSE, L1, Smooth L1, Huber, cross-entropy, binary cross-entropy (with or without logits), negative log-likelihood, KL divergence |
| Precision (`model_dtype`) | Auto, Float32, Float16, BFloat16, "Match the incoming data" (`match_input`) |
| Compute device | Auto, CPU, CUDA GPU (0 / 1), Apple GPU (MPS) |
| Regularization | label smoothing, class weights, weight decay, gradient clipping, gradient accumulation, weight initialization |

</details>

How compute precision interacts with the wire precision is explained in [Quantization and Wire Precision](Quantization-and-Wire-Precision).

![Training tab: optimizer, schedule, loss, precision and device](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-training.webp)

### ONNX models and FP16 artifacts

- **Model file** — the ONNX model, an optional half-precision (FP16) ONNX model, a SHA-256 checksum (compute) and **Inspect model** (IR, producer, opset, inputs and outputs).
- **Training artifacts** (optional) — a directory with `training_model.onnx`, `eval_model.onnx`, `optimizer_model.onnx` and `checkpoint`, or explicit files. Without artifacts the worker is inference only: it skips training phases and only predicts.
- **Runtime** — execution provider (Auto, CPU, Apple CoreML, NVIDIA CUDA, NVIDIA TensorRT), graph optimization level, threads and model precision.
- **Export to ONNX…** converts a libtorch layer-spec model with `src_py/onnxTools/export_torch_to_onnx.py`.

## Plan the experiment flow

The Experiment page decides which data each worker sees, and when. Getting this right matters more than it looks: a worker tested on rows it trained on will report a flattering accuracy, and the page warns you when that happens. It has four steps, each with a status line in the step bar: **Dataset**, **Data split**, **Phases** and **Review**.

### Step 1: Dataset

- Experiment name and type (classification, regression, autoencoder, autoencoder classifier, forecasting, function approximation).
- Batch size, with **Use cluster value** when it differs from the DC.
- The CSV file (a relative path is resolved against the project folder), features and labels per sample, and the label column names.
- The first rows of the CSV are previewed. If the file is not on this computer, type the number of rows instead.

![Dataset step: the CSV is scanned and previewed](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-experiment.webp)

### Step 2: Data split (optional)

Split the rows of each phase between its sources: contiguous slices, IID shuffle, non-IID Dirichlet (α) or label shards, with a seed, for "training phases only" or "all phases".

### Step 3: Phases

1. Add training and prediction phases on the timeline; reorder or duplicate them.
2. Add **slices** to a phase: a source, the first row, the number of batches, the transmission precision (Float32 by default; also Float64, Int32, Int16, Float16, BFloat16, UInt8, Int8) and the target workers.
3. Connect sources to target workers in a matrix or on a canvas, with **Connect all**, **One source per client** or **Mirror previous phase**.
4. Check the **Dataset map**: one lane per phase that marks training rows reused for prediction (leakage), overlaps, rows past the end of the file and unused rows.

![Phases: slices per source, precision and target workers](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-experiment-phases.webp)

**Auto-plan…** builds a training and a prediction phase over consecutive, non-overlapping rows made of whole batches. Set the data rows, rows to skip, the training/prediction split (70/30, 80/20, 90/10 or a slider), which sources feed which workers and the precision; preview, then **Replace phases** (undo with `Cmd+Z`).

### Step 4: Review

Per-phase and per-worker tables (batches, samples, estimated time, bytes on the wire) and a list of clickable checks, or "Everything looks good — ready to run."

## Shape each link: network emulation, cost and outages

Real edge networks are slow, lossy and sometimes down, and a model that trains well on a fast desk network may behave very differently on one. Select a router link on the canvas to make the Nerlnet runtime behave like such a network on that link, so you can study your model under those conditions without special hardware. The same inspector sets the link's routing cost.

A good start is two fields: **Latency** (how long each message takes) and **Bandwidth** (how much fits through per second).

<details>
<summary><b>Every link field</b></summary>

| Field | Unit | JSON key |
|---|---|---|
| Latency | ms | `latencyMs` |
| Jitter | ms | `jitterMs` |
| Bandwidth | kbit/s (0 = unlimited) | `bandwidthKbps` |
| Packet loss | % (0–100) | `lossPct` |
| Queue length | messages (0 = unlimited) | `queuePkts` |
| Lossy traffic | control · federated updates · data batches · bulk | `lossClasses` |
| Outages | windows in ms from the moment the transport starts (**Add outage**) | `outages` |
| Link cost | routing cost, default 1; higher costs steer traffic away (**from latency** derives one per started 10 ms of emulated latency) | `routing.linkCosts` |

</details>

Choose **Both directions**, `a → b` or `b → a`. Empty fields inherit the defaults ("inherits N"); **Defaults for every link** edits the default entry. Emulation settings are stored in the connection map under `linksProperties` (keys `a<->b`, `a->b` or `default`), and link costs under `routing.linkCosts`. Outages need Nerlnet 1.7.2 on every device. See [Transport Layer Explained](Transport-Layer-Explained) and [Router Policies](Router-Policies).

![Network emulation for one link](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-link.webp)

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-link-routing.webp" width="900" alt="NerlDesigner link inspector for router_1 to router_2: link cost per direction with From latency, then latency, jitter, bandwidth, packet loss, queue length and lossy traffic classes"></p>

*A router link on the routing ring: its routing cost sits above the emulation fields.*

## Validate and save

NerlDesigner checks all documents together whenever the project changes, so you find mistakes before a run instead of during one:

- the **DC** (settings, ports, unique and reserved names, IPs and placeholders, placement, per-device port conflicts);
- **collaborations** (including whether members share an architecture);
- **routing** (policies, link costs, static routes, loops, reachability, the hop limit, failover; since 1.7.4 the hop limit is also checked against failover detours, with the *Raise the frame hop limit to H* quick fix for that warning too);
- the **connection map** (every entity must reach the cluster graph);
- the **experiment** (batch size against the DC, whether the CSV exists, phases and slices);
- every **worker file**.

**Where problems appear:** the top-bar badge, the count bubble on Validation, warning and error badges on the canvas spheres, row borders on Configuration, the Overview error list, Model checks on Workers, the Experiment step bar and Review.

**The Validation page** filters errors, warnings and notes. Each message names its document (DC, Links, Experiment, Worker file) and jumps to the element when clicked; many offer a one-click fix. With no issues it reads "Everything checks out — the project is ready to run."

**Saving.** `Cmd+S` writes every document into the project folder. The DC and experiment file names are edited in the Configuration and Experiment headers. File › **Export single file** writes one document. Edit › **Write _doc_ fields in worker JSON** controls whether documentation keys are written.

![Validation: a clean project](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-validation.webp)

## Run in NerlWorld

1. Press **Run in NerlWorld** in the top bar (also in the File menu, the command palette, first on the Run page, and in the Validation page once everything checks out). The project is saved first; a never-saved project asks for a folder.

   **What you'll see:** NerlWorld opens the project folder as its workspace in a separate process, so closing NerlDesigner does not close it. Continue with the [NerlWorld](NerlWorld) guide.
2. **Edit while you run.** NerlWorld's Setup step has **Open in NerlDesigner**. After saving in NerlDesigner, press **Revert** in NerlWorld to reload the files.

**The Run page** offers the same building blocks without NerlWorld: the Nerlnet folder (**Detect**), **Build (NerlnetInstall.sh build)**, **Run Nerlnet** (`NerlnetRun.sh`), **Launch JupyterLab**, **Save project into inputJsonsFiles/**, a TCP probe of every entity port and a console for each started process.

## Keyboard shortcuts and appearance

`Cmd` is `Ctrl` on Linux. `F1` shows the list in the app (also Help › **Keyboard shortcuts**). The three worth learning on day one: `Cmd+S` to save, `Cmd+Z` to undo, and `F` to fit the canvas to the window.

<details>
<summary><b>All shortcuts</b></summary>

| Keys | Action |
|---|---|
| `Cmd+N` · `Shift+Cmd+N` · `Cmd+O` · `Cmd+I` | new project · New cluster wizard · open folder · import JSON |
| `Cmd+S` · `Shift+Cmd+S` | save · save to folder |
| `Cmd+Z` · `Shift+Cmd+Z` or `Cmd+Y` | undo · redo (up to 200 steps) |
| `Cmd+1` … `Cmd+7` | Overview, Cluster, Configuration, Workers, Experiment, Validation, Run |
| `Cmd+K` · `Cmd+L` | command palette · Library |
| `F1` | show or hide the shortcuts |

On the Cluster canvas (while the pointer is over the canvas and no text field has focus):

| Keys | Action |
|---|---|
| `L` | toggle link mode |
| `F` | fit the view |
| `Esc` | close the Routes overlay, leave link mode, clear the selection |
| `Delete` / `Backspace` | delete the selection |
| `Shift` + drag | draw a router link |
| scroll or pinch · drag the background | zoom (20–250 %) · pan |

</details>

**Appearance.** The View menu has **Dark theme**, **Cluster minimap**, **Cluster legend**, **Reduce motion (no pulses / particles)** and a **UI scale** slider; these are remembered between sessions. Text that does not fit its shape is shortened with an ellipsis and shown in full on hover, and labels too small to read at low zoom are hidden until you zoom in. In the light theme, checkboxes have a clearly visible box edge (3:1 contrast) and an accent check mark, and radio buttons, buttons and fields get a visible edge on white (1.7.4).

![NerlDesigner in the light theme](https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-cluster-light.webp)

## If something looks wrong

Most problems in NerlDesigner show up as a badge or a coloured border long before a run. Here is what the common ones mean:

- If an entity shows "not linked — it cannot reach the main server", it has no router link. Shift-drag from it to a router, or press **Auto-link (star)** for a quick star topology.
- If a device address is amber, it is still a placeholder such as `x.x.x.x`. Press **This host** for a single-machine run, or use **Hosts** to pick a real machine.
- If two entities are flagged for the same port, press **Use free port** on one of them.
- If the router inspector says "Fix the routing errors to see the table.", the routing configuration is invalid (for example a loop or an unreachable destination). Open the Validation page; many routing messages have a one-click fix.
- If **Hosts** finds nothing, the machines may not run Nerlnet yet, or a firewall blocks port 8484. Start Nerlnet on them and try **Other subnets** with an address.
- If **Save** offers **Save a copy…** instead of saving, you opened a bundled example; it stays read-only, and your work goes into the copy. See [Bundled examples stay as shipped](#bundled-examples-stay-as-shipped).
- If a copied macOS app will not open, Gatekeeper is blocking it; see [Install and launch](#install-and-launch).

## Next steps

- [NerlWorld](NerlWorld) — run, monitor and compare the experiment you designed.
- [Examples](Examples) — open a ready-made project and change it.
- [Quick Start](Quick-Start) — your first experiment on one machine.
- [Router Policies](Router-Policies) — what the router inspector's settings do.
- [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files) — every key NerlDesigner edits.
- [Workers (Generic Worker)](Generic-Worker) — libtorch and ONNX Runtime workers in depth.
- Website guide: [NerlDesigner, step by step](https://leondavi.github.io/NErlNet/nerldesigner.html).
