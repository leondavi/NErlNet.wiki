# Router Policies

**New in 1.7.2.** Routers forward every message that is not addressed to an entity on their own HTTP endpoint: data batches from sources to workers, federated-learning updates and global models, statistics and results on their way to the main server. A **router policy** decides which neighbour a message goes to next. Nerlnet 1.7.2 adds a choice of policies (shortest path or equal-cost multipath), link costs, static routes, a configurable TTL, router quality of service and failover around dead links, all declared in the DC and connection-map files and checked before anything is deployed. This page explains the ideas with examples; the normative reference with every validation message is [docs/Routing.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Routing.md).

**What you will learn**

- How Nerlnet builds its communication graph and picks a next hop
- When to use policy 0 (shortest path) or policy 1 (ECMP)
- How to steer traffic with link costs and static routes
- What QoS and failover do, and how to emulate a link failure
- How to validate a configuration and read the routing statistics

---

## Status

Router policies are delivered in steps during the 1.7.2 cycle.

| Part | State |
|---|---|
| Routing engine: policies 0 and 1, link costs, static routes, loop and reachability checks, TTL check, loop-free alternates | implemented |
| Python validation with the same messages (`ApiServer.validate_jsons()`, run by `initialization()`; CLI `router_policies.py`) | implemented |
| Python statistics parsers (`get_router_stats()`, `get_route_stats()`, new `link.*` columns) | implemented |
| Runtime wiring (routers forward by the policy tables, `routing.ttl` applied), QoS and failover in the transport | delivered in the next steps of 1.7.2 |

Until the runtime wiring is part of your build, every router forwards by the shortest path in hops (exactly policy 0 without link costs), whatever its configured policy. The authoritative, up-to-date table is [Status in this release](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Routing.md#status-in-this-release) in docs/Routing.md.

---

## The communication graph

At deployment every device builds the same directed graph from the connection map (`connectionsMap`):

- every entity listed under a router is connected to that router in both directions;
- a router listed under another router is connected to it in both directions;
- a router connected to `mainServer` is also connected to `apiServer`.

The graph must be strongly connected. Its vertices are **routers** (the DC `routers` entries) and **endpoints** (main server, API endpoint, clients, sources). Only routers forward legacy-wire messages; with the frame wire (`transport.wire: "frame"`) any entity can forward, but a route through a client or the main server is almost always a topology mistake, and validation warns about it.

```mermaid
flowchart LR
  s1 --- r1
  mainServer --- r1
  r1 --- r2
  r1 --- r4
  r2 --- r3
  r4 --- r3
  r3 --- c1
  r3 --- c2
```

*The ring of `examples/routing_ring`: `c1` and `c2` are two router hops away from `r1` in both directions.*

## Policy 0: shortest path

`"policy": "0"` (the default) keeps **one next hop per destination**. Without link costs this is exactly the routing of every earlier release: a breadth-first search over the graph in the order the connection map lists the links. With link costs it is Dijkstra with transit through routers only, and ties go to the neighbour with the smallest name.

On the ring above, policy 0 on `r1` sends everything for `c1` and `c2` through `r2`; the `r1`-`r4` link carries no data.

## Policy 1: equal-cost multipath (ECMP)

`"policy": "1"` spreads destinations over the neighbours that lie on an equal-cost shortest path. For router S and destination D the candidates are the neighbours N with `cost(S,N) + dist(N,D) == dist(S,D)`. Destinations are assigned to candidates **deterministically and in balance**: destinations are taken in name order and a round robin runs over each distinct candidate set.

The key property: **each (router, destination) pair has one fixed next hop** for the whole run. ECMP never sprays one destination's messages over several paths, so per-destination order holds and the chunks of a large message stay on one path. The benefit is load spread for *different* destinations.

On the ring, `r1` with policy 1 sends `c1` traffic through `r2` and `c2` traffic through `r4`:

| Destination (from r1) | Policy 0 next hop | Policy 1 next hop | Candidates |
|---|---|---|---|
| c1 | r2 | r2 | r2, r4 |
| c2 | r2 | **r4** | r2, r4 |
| r3 | r2 | r2 | r2, r4 |

A source dealing batches round robin over `w1`..`w4` (on `c1` and `c2`) therefore uses both halves of the ring. The trade-off: a message addressed to several destinations may split at a router into one copy per next hop (visible in `link.<peer>.bytes_sent`). Validation reports an info when ECMP cannot change anything on a router.

Policies can be mixed per router. Validation simulates forwarding from every entity to every destination along every ECMP candidate and rejects combinations that could loop.

## Link costs and static routes

Both live in the connection map, next to `connectionsMap`:

```json
"routing": {
  "linkCosts":    { "default": 1, "r1<->r2": 2, "r1->r4": 2 },
  "staticRoutes": { "r3": { "mainServer": "r4", "apiServer": "r4" } }
}
```

- **`linkCosts`**: an integer 1..65535 per directed link. Keys as in `linksProperties`: `"A->B"`, `"A<->B"`, or `"default"` for every other link (default 1, which makes cost equal hop count). The link must exist. Use costs to prefer fast or cheap links, or to get a name-ordered tie break that does not depend on the order of the connection map.
- **`staticRoutes`**: `{router: {destination: nextHop}}`. The next hop must be a neighbour of the router and either a router or the destination itself. A static route overrides the policy for that destination on that router only; the rest of the path follows the other routers' tables. Per-class routes are not supported (they would break per-destination ordering).

Validation follows every path, rejects loops and unreachable destinations, and reports an info when a static route is longer than the shortest path.

## Ordering and TTL

The transport keeps per-destination first-in first-out order on every link. Because every policy gives each (origin, destination) pair one fixed path, **per-destination order holds end to end**, for policy 0, ECMP and static routes alike. Every hop strictly decreases the distance to the destination, so routes are loop free.

Frames carry a TTL. A forwarder drops a frame that arrives with `ttl <= 1` (statistic `ttl_expired`) and forwards it with `ttl - 1` otherwise. Validation computes the longest forwarding path over every origin, destination and ECMP branch and rejects `nerlnetSettings.routing.ttl` below it. The default is 16. Legacy-wire messages have no TTL.

## Router QoS

A `qos` object in a DC router entry tunes the router's outgoing links:

```json
{ "name": "r1", "port": "8086", "policy": "0",
  "qos": { "classWeights":   { "control": 8, "fl": 4, "data": 2, "bulk": 1 },
           "dropPolicy":     { "data": "head" },
           "maxQueueDelayMs": { "data": 200 } } }
```

| Key | Values | Default | Effect |
|---|---|---|---|
| `classWeights` | `{control, fl, data, bulk}`, 1..64 each | `8, 4, 2, 1` | Weighted round robin between the four traffic-class queues. |
| `dropPolicy` | `{data, bulk}`: `"tail"` or `"head"` | `"tail"` | When a queue is full: drop the new item (`tail`) or the oldest queued one (`head`, keeps data fresh). |
| `maxQueueDelayMs` | `{data, bulk}`: integer >= 0 | `0` (off) | Drop items that waited longer than this. |

Control and federated-learning (`fl`) messages are never dropped; naming them in `dropPolicy` or `maxQueueDelayMs` is a validation error. See [Transport Layer Explained](Transport-Layer-Explained) for the traffic classes.

## Failover and link outages

A router with `"failover": true` watches its links. After `failThreshold` consecutive hard connection failures a link is considered down, and the frames queued for it are handed to a precomputed **loop-free alternate**: a neighbour from which every forwarding path to the destination avoids this router (RFC 5286, checked on the real forwarding graph). An alternate is *node protecting* when its paths also avoid the failed next hop, otherwise *link protecting*. Each frame may take one detour (it is flagged as rerouted), which keeps detours loop free.

Limits: frames only (legacy-wire messages are never detoured, and validation warns that failover has no effect with the legacy wire), and destinations with a static route at that router are never failed over.

Settings live in the DC file:

```json
"nerlnetSettings": {
  "frequency": 100, "batchSize": 50,
  "transport": { "wire": "frame" },
  "routing": { "failover": { "failThreshold": 3, "holdDownMs": 5000, "revert": "never", "revertQuietMs": 1000 } }
},
"routers": [ { "name": "r2", "port": "8088", "policy": "0", "failover": true } ]
```

`revert: "never"` (default) stays on the alternate until the next deployment; `"auto"` probes the primary every `holdDownMs` and returns once it answers and the alternate's queues stayed empty for `revertQuietMs`.

To test failover without pulling cables, emulate an outage in the connection map. During each window the link refuses every request (`connect_failed`), measured from the moment the transport is configured:

```json
"linksProperties": { "r2->r1": { "outages": [[20000, 35000]] } }
```

Validation reports, for every router with failover on, the share of destinations that have an alternate (`router R: failover covers P% of destinations (C of T)`).

## Validating a configuration

Before a run, `ApiServer.initialization()` validates the DC / conn pair and raises `NerlnetConfigError` on errors. You can also check by hand:

```bash
python3 src_py/apiServer/router_policies.py \
    examples/routing_ring/dc_ring4_ecmp.json examples/routing_ring/conn_ring4.json
```

The tool prints errors, warnings and infos first, then the routing table of every router (destination, next hop, cost, candidates, alternate). The exit status is 1 when the configuration is invalid.

```python
from apiServer import ApiServer
report = ApiServer.validate_jsons("dc.json", "conn.json")   # {"errors": [...], "warnings": [...], "infos": [...]}
```

Typical messages (the Erlang engine, the Python validator and NerlDesigner produce the same texts):

| Kind | Example |
|---|---|
| error | `no route from s1 to c3` |
| error | `static route r1 → c2 via r3: r3 is not a neighbour of r1` |
| error | `nerlnetSettings.routing.ttl 3 must be at least the longest forwarding path (4 hops: apiServer → … → c1)` |
| warning | `router r2: unknown policy 7, using 0 (shortest path)` |
| warning | `router r1: failover has no effect with transport wire legacy (frames only)` |
| info | `router r4: ECMP has no effect (no destination has two equal-cost next hops)` |

The full catalogue is in [Validation messages](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Routing.md#validation-messages).

## Statistics

Routing statistics arrive with the communication statistics of each phase and are parsed by the Python `Stats` object:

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

Missing keys are reported as 0, so the same notebook works with builds that do not report them yet.

```python
routes = train_stats.get_route_stats()                 # entity, dest, hop, messages
routes.groupby(["entity", "hop"])["messages"].sum()    # load per outgoing link of each router
train_stats.get_router_stats()
train_stats.get_link_stats()[["entity", "peer", "msgs_sent", "bytes_sent"]]
```

With ECMP on the ring, `r1` should report `route.c1.r2` and `route.c2.r4`, and `link.r2.bytes_sent` should be close to `link.r4.bytes_sent`.

## Try it: the ring example

[examples/routing_ring](https://github.com/leondavi/NErlNet/tree/release/1.7.2/examples/routing_ring) runs everything on one machine with the small MLP of `examples/local_single_machine`:

| File | Purpose |
|---|---|
| `conn_ring4.json` | ring r1-r2-r3-r4-r1; `mainServer` and `s1` on r1, `c1` and `c2` on r3 |
| `dc_ring4_ecmp.json` | every router with policy `1`, `routeStats` on |
| `dc_ring4_policy0.json` | the same cluster with policy `0` |
| `exp_ring4.json` | training (120 batches) and prediction (60 batches), `s1` round robin over w1..w4 |

```python
from apiServer import ApiServer
api = ApiServer()
ex = "examples/routing_ring"
api.initialization("ring4", f"{ex}/dc_ring4_ecmp.json", f"{ex}/conn_ring4.json", f"{ex}/exp_ring4.json",
                   "examples/local_single_machine/data/local_blobs_5f_3c.csv")
api.send_jsons_to_devices()
train_stats, prediction_stats = api.run_all_experiment_phases()
```

A larger example with mixed policies, link costs and static routes: `inputJsonsFiles/DistributedConfig/dc_mnist_4w_5d_4r_4s_routing.json` with `inputJsonsFiles/ConnectionMap/conn_4Router4Client4S_routing.json`.

## Mixed versions and limits

- Devices older than 1.7.2 ignore the conn `routing` section, the router `failover` / `qos` keys and `nerlnetSettings.routing`, and run policy `1` as shortest path. They **reject** `linksProperties.<link>.outages`. Use the same release on every device.
- Policies are per router; endpoints always use policy 0.
- No per-message, per-class or per-source path choice: ordering comes first.
- `nextHopWeights` (weighted ECMP) is validated but not applied yet.
- The connection-map order rule of policy 0 holds for up to 32 routers listed in `connectionsMap`; use link costs on larger maps for an order-independent tie break.

## See also

- [Transport Layer Explained](Transport-Layer-Explained): links, traffic classes, ordering, back-pressure
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): every DC and conn key
- [Statistics and Results](Statistics-and-Results): all statistics and where they come from
- [Python API](Python-API): `validate_jsons()` and the `Stats` methods
- [docs/Routing.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Routing.md): the normative reference
