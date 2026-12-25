# Router Policies

Say your cluster has grown to several routers, one per room of a lab, wired in a ring. Now there are two ways around the ring, and you would like both to carry traffic. You might also want training to keep going when someone unplugs a cable. That is what this page is about.

Every message in a Nerlnet cluster travels router to router until it reaches the entity it is addressed to. A **router policy** decides which neighbour a router hands the message to next. If your cluster has a single router, you can skip this page: there is only one path, and the defaults are right.

**New in 1.7.2.** Routers forward by the policy you choose. You can pick shortest path or equal-cost multipath (ECMP), give links costs, pin static routes, set the hop limit (TTL), shape traffic per router (QoS) and fail over around dead links. All of it is declared in the DC and connection-map files and checked before anything is deployed. The normative reference, with every validation message, is [docs/Routing.md](https://github.com/leondavi/NErlNet/blob/master/docs/Routing.md).

**What you will learn**

- How Nerlnet picks the next hop of a message, and why it matters
- When to use policy 0 (shortest path) and when policy 1 (ECMP)
- How to steer traffic with link costs and static routes
- What QoS and failover do, and how to rehearse a link failure
- How to validate a configuration and read the routing statistics

---

## Why routing matters

With a single router, every message takes the only path there is. Add routers and links, and there are suddenly several ways from a source to a worker. If every router sends everything down the same path, one link carries all the data while a parallel link sits idle, and a single broken cable stops the experiment.

Router policies let you decide how that traffic flows, and the routing statistics let you check afterwards that it flowed the way you expected. Because the network is part of a Nerlnet experiment, the routing choice is one more variable you can measure and compare.

## A worked example: four routers in a ring

The [routing_ring example](https://github.com/leondavi/NErlNet/tree/master/examples/routing_ring) puts four routers in a ring on one machine. The source sits on one side, two clients on the other:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/router-policies-1-dark.png">
  <img src="images/figures/router-policies-1-light.png" alt="Two copies of the routing_ring example. Policy 0: router_1 sends the batches for client_1 and client_2 through router_2 and the router_1 to router_4 link carries no data. Policy 1 (ECMP): client_1 through router_2, client_2 through router_4.">
</picture>

*The ring of `examples/routing_ring`: `client_1` and `client_2` are reached from `router_1` through `router_2` or through `router_4`, at the same cost.*

`source_1` deals training batches round robin to four workers: `worker_1` and `worker_2` on `client_1`, `worker_3` and `worker_4` on `client_2`. What happens at `router_1` depends on its policy:

| Destination (from router_1) | Policy 0 next hop | Policy 1 next hop | Equal-cost candidates |
|---|---|---|---|
| client_1 | router_2 | router_2 | router_2, router_4 |
| client_2 | router_2 | **router_4** | router_2, router_4 |
| router_3 | router_2 | router_2 | router_2, router_4 |

- With **policy 0** everything for the far side leaves through `router_2`. The `router_1`–`router_4` link carries no data.
- With **policy 1** (ECMP) `client_1`'s batches leave through `router_2` and `client_2`'s through `router_4`. Both halves of the ring carry data.

Measured on one machine with the example's two DC files, the ECMP run sent equal bytes on both links, and the policy 0 run sent everything through `router_2`. The [Try it](#try-it-run-the-ring-example) section below shows how to run it yourself.

## The communication graph

At deployment every device builds the same directed graph from the connection map (`connectionsMap`):

- every entity listed under a router is connected to that router in both directions;
- a router listed under another router is connected to it in both directions;
- a router connected to `mainServer` is also connected to `apiServer` (the main server's API endpoint).

The graph must be strongly connected: every entity must be able to reach every other one. Its vertices are **routers** (the DC `routers` entries) and **endpoints** (main server, API endpoint, clients, sources).

Only routers forward messages on the legacy wire. With the frame wire (the default) any entity can forward, but a route through a client or the main server is almost always a topology mistake, and validation warns about it. The [Transport Layer Explained](Transport-Layer-Explained) page explains the two wires.

## Policy 0: shortest path

`"policy": "0"` is the default. Each router keeps **one next hop per destination**.

- Without link costs, it is exactly the routing of earlier releases: a breadth-first search over the graph, in the order the connection map lists the links.
- With link costs, it is Dijkstra's algorithm with transit through routers only. Ties go to the neighbour with the smallest name.

Use policy 0 when there is only one sensible path, or when you want the behaviour of earlier releases.

## Policy 1: equal-cost multipath (ECMP)

`"policy": "1"` spreads destinations over the neighbours that lie on an equal-cost shortest path.

For router S and destination D, the candidates are the neighbours N with `cost(S,N) + dist(N,D) == dist(S,D)`. Destinations are assigned to candidates **deterministically and in balance**: they are taken in name order, and a round robin runs over each distinct set of candidates.

The key property: **each (router, destination) pair has one fixed next hop** for the whole run. ECMP never sprays one destination's messages over several paths. That keeps per-destination order intact and keeps the chunks of a large message together. The gain is load spread across *different* destinations.

Two things to know:

- A message addressed to several destinations may split at a router into one copy per next hop. You can see this in `link.<peer>.bytes_sent`.
- If ECMP cannot change anything on a router (no destination has two equal-cost next hops), validation tells you with an info message.

You can mix policies, router by router. Validation simulates forwarding from every entity to every destination along every ECMP candidate and rejects any combination that could loop.

## Link costs and static routes

Sometimes hop count is not the whole story: one link is a fast cable, another a slow wireless hop. Link costs and static routes let you say so. Both live in the connection map, next to `connectionsMap`:

```json
"routing": {
  "linkCosts":    { "default": 1, "router_1<->router_2": 2, "router_1->router_4": 2 },
  "staticRoutes": { "router_3": { "mainServer": "router_4", "apiServer": "router_4" } }
}
```

- **`linkCosts`** gives each directed link an integer cost from 1 to 65535. Keys follow `linksProperties`: `"A->B"` for one direction, `"A<->B"` for both, `"default"` for every other link (default 1, so cost equals hop count). The link must exist. Use costs to prefer fast or cheap links, or to get a tie break by name that does not depend on the order of the connection map.
- **`staticRoutes`** pins a next hop: `{router: {destination: nextHop}}`. The next hop must be a neighbour of the router and either a router or the destination itself. A static route overrides the policy for that destination on that router only; the rest of the path follows the other routers' tables. Per-class routes are not supported, because they would break per-destination ordering.

Validation follows every path, rejects loops and unreachable destinations, and adds an info when a static route is longer than the shortest path.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-link-routing.webp" width="900" alt="NerlDesigner link inspector for router_1 to router_2 on the routing ring: per-direction link cost with a From latency button, then latency, jitter, bandwidth, packet loss, queue length and lossy traffic classes"></p>

*In NerlDesigner, select a link to set its cost per direction (or derive it from the emulated latency) next to its network emulation.*

## Ordering and TTL

**Ordering.** The transport keeps first-in, first-out order per destination on every link. Because every policy gives each (origin, destination) pair one fixed path, **per-destination order holds end to end**, for policy 0, ECMP and static routes alike. Every hop strictly decreases the distance to the destination, so routes are loop free.

**TTL (time to live).** Frames carry a hop limit. A forwarder drops a frame that arrives with `ttl <= 1` (statistic `ttl_expired`) and forwards it with `ttl - 1` otherwise. New frames start with `nerlnetSettings.routing.ttl` (default 16). Validation computes the longest forwarding path over every origin, destination and ECMP branch, and rejects a TTL below it. Legacy-wire messages have no TTL.

**TTL and failover detours (new in 1.7.4).** A frame that takes a failover detour keeps its TTL, and the detour can be longer than the normal path. In a ring of four routers with one leaf each, every normal path is at most 4 hops, but the longest detour is 5. So when at least one router has failover on and the wire is the default `frame`, validation also computes the **longest path with one detour** (one, because a frame is detoured at most once; statically routed destinations are left out, because they are never detoured). If `ttl` covers every normal path but not that one, you get a **warning** that names the path and the minimum TTL:

```
nerlnetSettings.routing.ttl 4 should be at least 5, the longest path with one failover detour (apiServer → r1 → r4 → r3 → r2 → s1, detour at r1 via r4); frames on that detour would expire
```

It is a warning, not an error: the run deploys, because frames take that path only after a link fails. But if the link does fail, frames on the detour are dropped as `ttl_expired`, so raise `ttl` to the number given; NerlDesigner's quick fix *Raise the frame hop limit to H* does it in one click. The default of 16 covers both. The check is static and errs on the safe side: it assumes any failover router can lose its primary link (it does not read `linksProperties.outages`) and, for ECMP routers, counts the alternate's longest branch. Before 1.7.4 a detoured frame could expire without notice. Without failover, or with the legacy wire, the check is the same as before.

## Router QoS

Quality of service (QoS) decides what a busy router sends first and what it drops when a queue overflows. A `qos` object in a DC router entry tunes the router's outgoing links:

```json
{ "name": "router_1", "port": "8086", "policy": "0",
  "qos": { "classWeights":    { "control": 8, "fl": 4, "data": 2, "bulk": 1 },
           "dropPolicy":      { "data": "head" },
           "maxQueueDelayMs": { "data": 200 } } }
```

The table lists each key and what it changes; the defaults reproduce the behaviour without `qos`.

| Key | Values | Default | Effect |
|---|---|---|---|
| `classWeights` | `{control, fl, data, bulk}`, 1..64 each | `8, 4, 2, 1` | Weighted round robin between the four traffic-class queues. |
| `dropPolicy` | `{data, bulk}`: `"tail"` or `"head"` | `"tail"` | When a queue is full: drop the new item (`tail`) or the oldest queued one (`head`, keeps data fresh). |
| `maxQueueDelayMs` | `{data, bulk}`: integer >= 0 | `0` (off) | Drop items that waited longer than this. |

Control and federated-learning (`fl`) messages are never dropped; naming them in `dropPolicy` or `maxQueueDelayMs` is a validation error. See [Transport Layer Explained](Transport-Layer-Explained) for the traffic classes.

## Failover and link outages

Real networks lose links. With failover on, a router notices a dead link and sends the waiting frames around it instead of letting the experiment stall.

**What a router does when a link dies.** Picture the ring again, with failover on at `router_1`, the frame wire, and shortest-path routing, so `router_1` sends everything for `client_1` through `router_2`. Before the run starts, `router_1` has already worked out a backup for every destination: for `client_1` it is `router_4`, because the path `router_4` → `router_3` → `client_1` never comes back through `router_1`. Mid-run, the link to `router_2` stops answering. After three failed attempts in a row (the default `failThreshold`), `router_1` marks the link down and hands every frame waiting for `router_2` to `router_4` instead. Each of those frames is flagged as rerouted, so it can never take a second detour and loop. Training goes on; your statistics show the detours (`router.detours`) and the dead link (`link.router_2.down` = 1). With the default `revert: "never"`, `router_1` keeps using `router_4` until the next deployment.

The precise rules follow.

**How it works.** A router with `"failover": true` watches its links. After `failThreshold` consecutive hard connection failures (a peer that closes without answering counts too), it considers the link down and hands the frames queued for it to a precomputed **loop-free alternate**: a neighbour from which every forwarding path to the destination avoids this router (RFC 5286, checked on the real forwarding graph). An alternate is *node protecting* when its paths also avoid the failed next hop, otherwise *link protecting*. Each frame may take one detour (it is flagged as rerouted), which keeps detours loop free.

Limits: frames only. Frames are the default wire; if you set `transport.wire: "legacy"`, messages are never detoured (validation warns that failover has no effect with the legacy wire), and destinations with a static route at that router are never failed over.

Settings live in the DC file:

```json
"nerlnetSettings": {
  "frequency": 100, "batchSize": 50,
  "routing": { "failover": { "failThreshold": 3, "holdDownMs": 5000, "revert": "never", "revertQuietMs": 1000 } }
},
"routers": [ { "name": "router_2", "port": "8088", "policy": "0", "failover": true } ]
```

`revert: "never"` (default) stays on the alternate until the next deployment. `"auto"` probes the primary every `holdDownMs` and returns once it answers and the alternate's queues stayed empty for `revertQuietMs`.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-routing-advanced.webp" width="900" alt="NerlDesigner Configuration page of the routing ring: the Routing settings (frame hop limit, per-route statistics) and Router failover settings (failures before a link is down, hold-down time, return to the primary link, quiet time), above the routers list with ECMP selected"></p>

*The same settings as forms: Configuration › advanced cluster settings, with the routers below.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-nerllinksender-dark.png">
  <img src="images/figures/state-nerllinksender-light.png" alt="Link health states: up, down without failover, draining and shim (frames detoured) with failover, and the probe that returns the link to up when revert is auto.">
</picture>

*The states of one link, from the code of the link sender. More on [State Machines](State-Machines#links-health-and-failover).*

**Rehearse a failure without pulling cables.** Emulate an outage in the connection map. During each window the link refuses every request (`connect_failed`). Times are milliseconds from the moment the sender's transport is configured:

```json
"linksProperties": { "router_2->router_1": { "outages": [[20000, 35000]] } }
```

Validation reports, for every router with failover on, how many destinations have an alternate: `router R: failover covers P% of destinations (C of T)`.

## Validating a configuration

You do not need to deploy a cluster to find a routing mistake. `ApiServer.initialization()` validates the DC and connection map first and raises `NerlnetConfigError` if something is wrong. NerlDesigner shows the same messages live, in the router inspector and on the Validation page.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-router-inspector.webp" width="900" alt="NerlDesigner with the routing ring: router_2 selected, its inspector showing routing Equal-cost multipath, failover on with 87 % of destinations covered by an alternate, and custom traffic shaping with class weights and drop rules"></p>

*The router inspector: policy, failover coverage and traffic shaping in one place, with the predicted routing table and any routing messages further down.*

To check by hand and print every routing table:

```bash
python3 src_py/apiServer/router_policies.py \
    examples/routing_ring/dc_ring4_ecmp.json examples/routing_ring/conn_ring4.json
```

You see errors, warnings and infos first, then the table of every router (destination, next hop, cost, candidates, alternate). The exit status is 1 when the configuration is invalid.

From Python:

```python
from apiServer import ApiServer
report = ApiServer.validate_jsons("dc.json", "conn.json")   # {"errors": [...], "warnings": [...], "infos": [...]}
```

The Erlang runtime, the Python validator and NerlDesigner produce the same texts. Errors stop the deployment; warnings and infos do not. A few typical ones:

| Kind | Example | What it usually means |
|---|---|---|
| error | `no route from source_1 to client_3` | A link is missing in the connection map. |
| error | `static route router_1 → client_2 via router_3: router_3 is not a neighbour of router_1` | The pinned next hop is not directly connected. |
| error | `nerlnetSettings.routing.ttl 3 must be at least the longest forwarding path (4 hops: apiServer → … → client_1)` | Raise `ttl` or shorten the path. |
| warning | `nerlnetSettings.routing.ttl 4 should be at least 5, the longest path with one failover detour (…)` | Frames rerouted around a failed link would run out of hops; raise `ttl` (new in 1.7.4). |
| warning | `router router_2: unknown policy 7, using 0 (shortest path)` | A typo in `policy`. |
| warning | `router router_1: failover has no effect with transport wire legacy (frames only)` | Set `transport.wire` to `"frame"`. |
| info | `router router_4: ECMP has no effect (no destination has two equal-cost next hops)` | Nothing to balance on this router. |

The full catalogue is in [Validation messages](https://github.com/leondavi/NErlNet/blob/master/docs/Routing.md#validation-messages).

## Statistics

Routers report what they did with the communication statistics of each phase, and the Python `Stats` object turns them into tables. NerlWorld shows the same counters live on its network map. The most useful starting point is `route.<dest>.<hop>`: it tells you which neighbour each router actually used for each destination.

| Key | Meaning | `Stats` method |
|---|---|---|
| `router.policy` | effective policy (0 / 1) | `get_router_stats()` |
| `router.forwarded` | messages forwarded | `get_router_stats()` |
| `router.no_route` | messages dropped for lack of a route | `get_router_stats()` |
| `ttl_expired` | frames dropped because their TTL ran out | `get_router_stats()` |
| `router.detours`, `router.detour_dropped` | frames handed to an alternate / dropped by the one-detour rule | `get_router_stats()` |
| `router.failover_coverage_pct` | share of destinations with an alternate | `get_router_stats()` |
| `route.<dest>.<hop>` | messages forwarded towards `dest` through `hop` (policy 1, or `routeStats: true`) | `get_route_stats()` |
| `link.<peer>.down`, `.down_events` | link currently down (1/0), transitions to down | `get_link_stats()` |
| `link.<peer>.dropped_head`, `.dropped_stale` | QoS drops | `get_link_stats()` |
| `link.<peer>.detoured` | items handed to an alternate | `get_link_stats()` |

Missing keys read as 0, so the same notebook also works with older devices.

```python
routes = train_stats.get_route_stats()                 # entity, dest, hop, messages
routes.groupby(["entity", "hop"])["messages"].sum()    # load per outgoing link of each router
train_stats.get_router_stats()
train_stats.get_link_stats()[["entity", "peer", "msgs_sent", "bytes_sent"]]
```

With ECMP on the ring, `router_1` should report `route.client_1.router_2` and `route.client_2.router_4`, and `link.router_2.bytes_sent` should be close to `link.router_4.bytes_sent`.

## Try it: run the ring example

The example runs everything on one machine with the small MLP and dataset of `examples/local_single_machine`.

| File | Purpose |
|---|---|
| `conn_ring4.json` | ring router_1–router_2–router_3–router_4–router_1; `mainServer` and `source_1` on router_1, `client_1` and `client_2` on router_3 |
| `dc_ring4_ecmp.json` | every router with policy `1`, `routeStats` on |
| `dc_ring4_policy0.json` | the same cluster with policy `0` |
| `exp_ring4.json` | training (120 batches) and prediction (60 batches), `source_1` round robin over worker_1..worker_4 |

1. Start Nerlnet on your machine: `nerlnet run daemon start --device-ip 127.0.0.1`.
2. Print the predicted tables with `router_policies.py` (see above). You should see the table from the worked example.
3. Run the experiment, either in NerlWorld (`nerlnet world examples/routing_ring`, then **Run experiment**) or from Python:

   ```python
   from apiServer import ApiServer
   api = ApiServer()
   ex = "examples/routing_ring"
   api.initialization("ring4", f"{ex}/dc_ring4_ecmp.json", f"{ex}/conn_ring4.json", f"{ex}/exp_ring4.json",
                      "examples/local_single_machine/data/local_blobs_5f_3c.csv")
   api.send_jsons_to_devices()
   train_stats, prediction_stats = api.run_all_experiment_phases()
   ```

4. Read `train_stats.get_route_stats()`. With ECMP, `router_1` uses both `router_2` and `router_4`.
5. Run again with `dc_ring4_policy0.json`. The running Nerlnet accepts the new experiment without a restart; this time every route from `router_1` goes through `router_2`.

In NerlDesigner, open the example, select `router_1` and choose **Show the routes** to see the same next hops drawn on the canvas.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-routes-overlay.webp" width="900" alt="NerlDesigner Routes overlay towards client_2 on the routing ring: solid green arrows for the next hops in use, dashed lines for equal-cost candidates and dotted amber lines for failover alternates"></p>

*The Routes overlay towards `client_2`. Solid: the next hop each entity uses. Dashed: an equal-cost candidate. Dotted amber: the failover alternate.*

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nw-network.webp" width="900" alt="NerlWorld network map of the routing ring during a run: four routers in a ring with message and byte counts on every link and live traffic moving towards client_1 and client_2"></p>

*During the run, NerlWorld's network map (Execution › Machines & network) shows the same routes with live traffic and per-link counts. Click a source or client to highlight its routes.*

A larger example with mixed policies, link costs and static routes: `inputJsonsFiles/DistributedConfig/dc_mnist_4w_5d_4r_4s_routing.json` with `inputJsonsFiles/ConnectionMap/conn_4Router4Client4S_routing.json`.

<details>
<summary><b>JSON reference: every routing key</b></summary>

All keys are optional. Integers may be JSON numbers or numeric strings; booleans may be `true` / `false` or `"true"` / `"false"`.

**DC router entry** (`routers[]`):

| Key | Values | Default |
|---|---|---|
| `policy` | `0` shortest path, `1` ECMP | `0` |
| `failover` | boolean | `false` |
| `qos.classWeights` | `{control, fl, data, bulk}` integers 1..64 | `8, 4, 2, 1` |
| `qos.dropPolicy` | `{data, bulk}`: `"tail"` / `"head"` | `"tail"` |
| `qos.maxQueueDelayMs` | `{data, bulk}`: integer >= 0 (0 = off) | `0` |

**DC `nerlnetSettings.routing`**:

| Key | Values | Default |
|---|---|---|
| `ttl` | integer 2..255; at least the longest forwarding path (error) and, with failover on, the longest path with one detour (warning) | `16` |
| `routeStats` | boolean: keep `route.<dest>.<hop>` statistics on policy 0 routers too | `false` |
| `failover.failThreshold` | integer >= 1 | `3` |
| `failover.holdDownMs` | integer >= 0 | `5000` |
| `failover.revert` | `"never"` / `"auto"` | `"never"` |
| `failover.revertQuietMs` | integer >= 0 | `1000` |

**Connection map `routing`**:

| Key | Values | Default |
|---|---|---|
| `linkCosts` | `{"default" \| "A->B" \| "A<->B": 1..65535}` | every link 1 (hop count) |
| `staticRoutes` | `{router: {destination: nextHop}}` | none |
| `nextHopWeights` | `{router: {neighbour: 1..100}}`, planned: validated, not applied yet | none |

**Connection map `linksProperties.<link>`**: `outages` `[[startMs, endMs], ...]`, windows with `0 <= startMs < endMs`, in any order, not overlapping.

</details>

## Mixed versions and limits

- Devices older than 1.7.2 ignore the connection-map `routing` section, the router `failover` / `qos` keys and `nerlnetSettings.routing`, and run policy `1` as shortest path. They **reject** `linksProperties.<link>.outages`. Use the same release on every device.
- Policies are per router; endpoints always use policy 0.
- There is no per-message, per-class or per-source path choice: ordering comes first.
- `nextHopWeights` (weighted ECMP) is planned: it is validated (with an info message) but not applied yet.
- The connection-map order rule of policy 0 holds for up to 32 routers listed in `connectionsMap`. On larger maps, use link costs for a tie break that does not depend on the order.

## Next steps

- [Transport Layer Explained](Transport-Layer-Explained): links, traffic classes, ordering, back-pressure
- [NerlDesigner](NerlDesigner): the router inspector and the Routes overlay
- [State Machines](State-Machines#links-health-and-failover): the link health and failover states as a figure
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): every DC and connection-map key
- [Statistics and Results](Statistics-and-Results): all statistics and where they come from
- [Python API](Python-API): `validate_jsons()` and the `Stats` methods
- [docs/Routing.md](https://github.com/leondavi/NErlNet/blob/master/docs/Routing.md): the normative reference
