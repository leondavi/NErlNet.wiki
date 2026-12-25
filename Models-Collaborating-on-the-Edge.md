# Models Collaborating on the Edge

Say you have a farm with three barns. Each barn has a camera and a small board next to it, and the barns are joined by a slow wireless link. Each board sees only its own barn, and none of them is powerful. Alone, each one learns a narrow model. Together, they can learn something much better, as long as they do not drown the slow link in messages.

This page helps you choose how your models should cooperate. It explains, with everyday pictures, the four shapes Nerlnet offers (a federated star, a hierarchy, gossip and prediction fusion), how to choose between them, and how to place them on real devices so that the network helps instead of hurting. It assumes you have read [Federated Learning, Explained](Federated-Learning-Explained) or at least its first section.

**What you will learn**

- What makes the edge different from a data centre.
- The four collaboration patterns in Nerlnet, when each one shines, and the JSON that declares it.
- How to place servers, aggregators and workers on devices and routers.
- How to rehearse a real edge network on one computer before deploying.

---

## What makes the edge different

| In a data centre | On the edge |
|---|---|
| Fast, reliable links between machines | Slow, shared, sometimes lossy links |
| Identical servers | Devices of very different speed |
| Data can be gathered in one place | Data is spread out and often private |
| Machines rarely disappear | Devices go to sleep, move or lose power |

Because of this, a good edge collaboration **exchanges little**, **does not wait for the slowest device** and **keeps traffic local** where it can. Every pattern below makes a different trade-off between these goals. None of them is best everywhere; the [Choosing a pattern](#choosing-a-pattern) table at the end of the four patterns helps you decide.

In Nerlnet, collaborating models are ordinary **workers** hosted by **clients** on **devices**. You choose a pattern by adding one entry to the `collaborations` list of the distributed config (DC) file. A worker can take part in at most one collaboration, and collaborating workers can share one model definition (`distributedSystemType` `"0"`).

---

## Pattern 1: the federated star

**Picture:** a teacher collecting homework. Every student (client) works on their own exercises, hands in their work every few pages, and the teacher returns a corrected master copy to everyone.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/models-collaborating-on-the-edge-1-dark.png">
  <img src="images/figures/models-collaborating-on-the-edge-1-light.png" alt="The server worker ws in the middle exchanges models with four client workers w1 to w4: updates go up, the global model comes back down.">
</picture>

*Pattern 1, the federated star: every client talks to one server worker. Names as in the JSON below.*

```json
{"name": "fedA", "paradigm": "federated",
 "roles": {"server": ["ws"], "clients": ["w1", "w2", "w3", "w4"]},
 "strategy": {"name": "fedavg", "params": {}}}
```

**Good for:** a modest number of devices that can all reach one server. Simple to reason about, and the server always holds the global model, so you can evaluate the federation by predicting with it.

**Watch out for:** all updates converge on one place, so the server's links carry the most traffic. Rounds, strategies and deadlines are explained in [Federated Learning, Explained](Federated-Learning-Explained).

**Fast and slow devices in one star?** With `"round": {"mode": "buffered"}` (new in 1.7.4) nobody waits for a round: the server blends every `buffer_size` updates as they arrive, and `"compression": {"downlink": "delta_int8"}` makes each global model about 4x lighter on the way down. See [Federated Learning, Explained](Federated-Learning-Explained#nobody-waits-buffered-aggregation).

---

## Pattern 2: the hierarchy (edge aggregators)

**Picture:** a company with regional managers. Branch reports go to the regional manager first; the regional manager summarises them and sends one report to headquarters. Headquarters' decisions come back down the same way.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/models-collaborating-on-the-edge-2-dark.png">
  <img src="images/figures/models-collaborating-on-the-edge-2-light.png" alt="The global server wg above two aggregators, aggA on client c1 with w1 and w2, and aggB on client c2 with w3 and w4. Updates go up level by level and the global model comes back down.">
</picture>

*Pattern 2, the hierarchy: one aggregated update per site crosses the core. Names as in the JSON below.*

```json
{"name": "hierEdge", "paradigm": "hierarchical",
 "roles": {"server": ["wg"], "aggregators": {"aggA": ["w1", "w2"], "aggB": ["w3", "w4"]}},
 "strategy": {"name": "fedavgm", "params": {"server_lr": 1.0, "momentum": 0.5}},
 "compression": {"uplink": "float16", "downlink": "float16", "delta": true}}
```

Each aggregator aggregates its children, sends the sample-weighted result to the global server, and forwards the global model back down. An aggregator compresses its own uplink with its parent's settings.

**Good for:** devices grouped by site (a building, a farm, a rack), where links inside a site are cheap and links to the core are expensive. Only one aggregated update per site crosses the core instead of one per device.

**The trick is placement.** On the farm, each barn would be a site with its own aggregator. In the example `inputJsonsFiles/DistributedConfig/dc_fl_hierarchical_1d_3c_4s_7w.json`, client `c1` hosts `w1`, `w2` **and** their aggregator `aggA`, and client `c2` hosts `w3`, `w4` and `aggB`. Messages between workers of the same client are delivered inside that client, without touching the network at all. See [Placing models on devices](#placing-models-on-devices) below.

---

## Pattern 3: gossip (no server at all)

**Picture:** neighbours chatting over the fence. Nobody is in charge, yet news spreads through the whole street. Every few batches, each peer sends its model to its neighbours and blends its own model with the latest models it heard from them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/models-collaborating-on-the-edge-3-dark.png">
  <img src="images/figures/models-collaborating-on-the-edge-3-light.png" alt="Four peers p1 to p4 in a ring exchange models with their neighbours every mix_every_steps batches, with no server.">
</picture>

*Pattern 3, gossip: models spread one hop per exchange. Names as in the JSON below.*

```json
{"name": "gossipRing", "paradigm": "gossip", "roles": {"peers": ["p1", "p2", "p3", "p4"]},
 "topology": {"graph": "ring", "mix_every_steps": 20}, "compression": {"uplink": "bfloat16"}}
```

- `topology.graph` picks who talks to whom: `ring`, `full` (everyone), `k_regular` (each peer has `degree` neighbours) or `connection_map` (you list the neighbours explicitly; the list is made symmetric).
- `topology.mix_every_steps` sets how many local batches pass between two exchanges.
- Mixing uses Metropolis weights and is asynchronous: a slow peer never blocks a fast one; a neighbour that sent nothing since the last mix simply does not count this time.

**Ending in agreement (new in 1.7.4).** By default each peer ends the phase on its own model, so four peers give you four slightly different models. Add `"final_consensus": "average"` to the topology and they agree on one before the phase ends:

```json
"topology": {"graph": "ring", "mix_every_steps": 20, "final_consensus": "average", "consensus_tol": 0.001}
```

When a peer's data ends, it runs as many synchronous averaging rounds with its neighbours as the topology needs to shrink their disagreement below `consensus_tol` (every peer computes the same number from the shared graph, on any connected graph, at most `consensus_max_rounds`, default 100). Then the first peer of `roles.peers` sends its model through the graph, losslessly, and every peer adopts it. So all peers end bit for bit on the same model, within `consensus_tol` of the exact average. A neighbour that stays silent for `consensus_timeout_ms` (default 60000) is mixed without and no longer waited for. Peers should end their data within that time of each other: a peer that ends much later adopts the agreed model without the training it did meanwhile, and its report says so (`late: true`, `late_batches`). `average` on a disconnected graph is refused before the run.

**Watching gossip.** Every mix is reported to the API endpoint: which neighbours were mixed in, which stayed silent, and the **consensus distance**, how far the peer's model was from the average of its neighbours' (0 means it agrees with them). In Python, `Stats.get_gossip_mixes_df()` lists every mix and `get_gossip_consensus(plot=True)` charts the distance; in NerlWorld the Federated results tab shows a gossip section, also for gossip-only runs. Details: [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#gossip-final-consensus).

**Good for:** networks without a reliable central point, peer-to-peer deployments, and studies of decentralised learning.

**Watch out for:** knowledge spreads one hop per exchange, so a sparse graph (a long ring) converges more slowly than a dense one. Mixing is not weighted by data size. Codecs that need a shared global model (`delta_int8`, `topk`, `randk`) are rejected for gossip.

---

## Pattern 4: prediction fusion (a panel of experts)

**Picture:** a panel of judges. Each judge trained on their own experience and never compares notes during training. On competition day, every judge scores the same performance and the chair combines the scores.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/models-collaborating-on-the-edge-4-dark.png">
  <img src="images/figures/models-collaborating-on-the-edge-4-light.png" alt="Members m1, m2 and m3 send their predictions to the fuser f, which reports one fused prediction per batch; optionally each member receives only one tile of the image.">
</picture>

*Pattern 4, prediction fusion: only predictions travel, only at prediction time. Names as in the JSON below.*

```json
{"name": "fusionVote", "paradigm": "fusion",
 "roles": {"members": ["m1", "m2", "m3"], "fuser": ["f"]}, "strategy": {"name": "sum_prob"}}
```

Members train independently. At prediction time, every member sends its prediction of each batch to the fuser, which combines the predictions of the same batch as they arrive and reports the result as its own predictions (to the API endpoint, the fuser looks like a regular worker):

- `sum_prob` averages the members' outputs (soft voting).
- `majority` takes a per-sample majority vote of the members' top classes and reports one-hot rows.

A member that sends nothing in a phase is waited for 30 seconds, then the batches are fused without it, so a missing member never blocks the phase.

**Good for:** devices that see different views of the same scene (several cameras, several sensor types), and situations where weights must never leave a device. Only predictions travel, and only at prediction time.

**Tiles: one image, several small members.** Add a `tiles` section to a fusion collaboration and the source cuts every image into a grid of tiles, sending each member only its piece. Each member is then a small model on a small input, which suits weak edge devices, and the fuser's prediction sees the whole image. In the bundled example each of four members is right about half of the time and the fuser every time. This replaces the older offline "tiles" mode (`distributedSystemType` 7), which still works. See [Image Tiles and Fusion](Image-Tiles-and-Fusion).

---

## Choosing a pattern

| You care most about | Consider |
|---|---|
| Simplicity, one global model to evaluate | `federated` |
| Many devices grouped by site, expensive core links | `hierarchical` |
| No central server, resilience to a single failure | `gossip` (with `final_consensus: average` to end on one model) |
| Very uneven device speeds, nobody should wait | `federated` with `round.mode: buffered` |
| No weight sharing at all, combining different views | `fusion` |
| Images too large for one small device | `fusion` with `tiles` |
| Devices that disagree a lot (non-IID data) | `federated` or `hierarchical` with `fedprox`, or `fusion` |
| Possibly faulty or malicious devices | `federated` with `median`, `trimmed_mean` or `krum` |

Whatever you choose, the same strategies, compression, privacy and partitioning options described in [Federated Learning, Explained](Federated-Learning-Explained) apply where they make sense.

---

## Placing models on devices

Where a worker lives decides which links its messages cross. A few rules of thumb:

1. **Think of a router as a site.** Attach the clients of one building, rack or farm to the same edge router. Messages between them then cross only that router.
2. **Keep partners together.** Workers that exchange messages often, such as clients and their aggregator, belong on the same client or on clients behind the same router. Messages between workers of the same client never leave it.
3. **Put the global server near the core.** In a hierarchy, place the global server on a client attached to the core router, next to the main server when it is central.
4. **Give every federated client its own source** when you want the classical federated setting (each device sees only its own data).

Collaboration messages travel in their own traffic class (`fl`) on every link, with a higher priority than data batches. They are retried on failure, and queue limits never drop them. The details are in [Transport Layer, Explained](Transport-Layer-Explained).

**Steer the traffic with router policies.** Routers forward by the policy you choose: you can steer collaboration traffic with link costs, static routes and equal-cost multipath (ECMP), let routers fail over around a dead link, and check the resulting paths before running:

```bash
python3 src_py/apiServer/router_policies.py dc.json conn.json
```

It prints, per router, the next hop and path cost of every destination, so you can confirm that each aggregator is one hop from its children's router. NerlDesigner shows the same tables in its router inspector and draws them on the canvas with the **Routes** overlay. After a run, `get_route_stats()` tells you which path each destination really took, and you can compare `get_fl_communication_cost()` (bytes per round) with `get_link_stats()` (bytes per link): core links should carry about one update per aggregator per round. See [Router Policies](Router-Policies) and the "FL traffic and routing" section of [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#fl-traffic-and-routing).

---

## Rehearse the edge on one computer

You do not need a lab full of boards to see how a collaboration behaves on a poor network. The connection map accepts a `linksProperties` section that emulates latency, jitter, bandwidth, loss, queue size and outage windows per link:

```json
"linksProperties": {
  "default": {"latencyMs": 0, "jitterMs": 0, "bandwidthKbps": 0, "lossPct": 0, "queuePkts": 0, "lossClasses": ["data"]},
  "router_1->client_1":   {"latencyMs": 20},
  "router_1<->router_2": {"bandwidthKbps": 1000}
}
```

- `"A->B"` describes one direction, `"A<->B"` both. The two entities must be neighbours in the connection map.
- `0` means unlimited for `bandwidthKbps` and `queuePkts`.
- Emulated loss applies only to the traffic classes listed in `lossClasses` (by default only data batches).
- Runs are reproducible: the random generator is seeded from `nerlnetSettings.transport.seed` and the link's endpoints.

NerlDesigner edits these properties per link; see [NerlDesigner](NerlDesigner). How the emulation works is explained in [Transport Layer, Explained](Transport-Layer-Explained#rehearsing-bad-networks-link-emulation).

Once the rehearsal looks right, move entities to real devices:

1. Install the same Nerlnet release on each machine and start it with `nerlnet run daemon start`.
2. Run `nerlnet discover` from your computer. Expected: one line per machine, with its address and version.
3. Give each device its real IPv4 address in the DC file. NerlDesigner's **Discover hosts** panel can add or assign the machines it finds; NerlWorld's **Discover & map** step can point the devices of a run at discovered hosts without changing the file.
4. Run the experiment. A running device accepts one experiment after another without a restart, so you can repeat the run or sweep its settings straight away.

See [Installation and Setup](Installation-and-Setup#finding-devices-on-your-network) and [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md).

---

## Try it yourself

All four examples run on one machine (`127.0.0.1`) with libtorch workers on a synthetic dataset. Move entities to other devices by editing `devices`.

| Example (dc / conn / exp files in `inputJsonsFiles/`) | Pattern |
|---|---|
| `*_fl_fedavg_1d_3c_4s_5w.json` | Federated star, FedAvg, Dirichlet alpha 0.1 |
| `*_fl_hierarchical_1d_3c_4s_7w.json` | Two tiers, FedAvgM, float16 delta uplink |
| `*_fl_gossip_ring_1d_2c_4s_4w.json` | Gossip ring, bfloat16 messages, shards partitioning |
| `*_fl_fusion_1d_2c_3s_4w.json` | Fusion with soft voting |

For image tiles, run [examples/tiles_fusion_synthetic](https://github.com/leondavi/NErlNet/tree/master/examples/tiles_fusion_synthetic) (see [Image Tiles and Fusion](Image-Tiles-and-Fusion)).

**What you'll see:** for the three learning patterns, the Federated tab in NerlWorld (or `get_fl_rounds_df()` in Python) shows one row per round; for fusion, the fuser appears in the results next to its members, with its own accuracy.

**If something looks off:** a collaboration that never starts usually means a worker named in `roles` does not exist or already belongs to another collaboration; validation names it. Rounds that crawl on an emulated link are expected: that is the cost you are measuring.

Things to try:

- Add a `linksProperties` entry with `"bandwidthKbps": 1000` on the link to the global server in the hierarchical example, and compare round durations with and without `compression`.
- Change the gossip `topology.graph` from `ring` to `full` and watch how fast the peers agree.
- Switch the fusion `strategy.name` from `sum_prob` to `majority`.

## Next steps

- [Federated Learning, Explained](Federated-Learning-Explained)
- [Transport Layer, Explained](Transport-Layer-Explained)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision)
- [Router Policies](Router-Policies)
- [Examples](Examples)
- Full reference: [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md)
