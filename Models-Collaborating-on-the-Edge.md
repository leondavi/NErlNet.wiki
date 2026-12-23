# Models Collaborating on the Edge

Edge devices, such as sensors, cameras, robots, gateways and small boards, each see only a small part of the world and have limited compute and bandwidth. Alone, each one learns a narrow model. Together, they can learn something much better. This page explains, with everyday pictures, the four ways models cooperate in Nerlnet (a federated star, a hierarchy, gossip and prediction fusion), how to choose between them, and how to place them on real devices so that the network helps instead of hurting.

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

Because of this, a good edge collaboration **exchanges little**, **does not wait for the slowest device** and **keeps traffic local** where it can. Every pattern below makes a different trade-off between these goals.

In Nerlnet, collaborating models are ordinary **workers** hosted by **clients** on **devices**. You choose a pattern by adding one entry to the `collaborations` list of the distributed config (DC) file. A worker can take part in at most one collaboration, and collaborating workers can share one model definition (`distributedSystemType` `"0"`).

---

## Pattern 1: the federated star

**Picture:** a teacher collecting homework. Every student (client) works on their own exercises, hands in their work every few pages, and the teacher returns a corrected master copy to everyone.

```mermaid
flowchart TB
    S["server worker ws"]
    S <--> W1["client w1"]
    S <--> W2["client w2"]
    S <--> W3["client w3"]
    S <--> W4["client w4"]
```

```json
{"name": "fedA", "paradigm": "federated",
 "roles": {"server": ["ws"], "clients": ["w1", "w2", "w3", "w4"]},
 "strategy": {"name": "fedavg", "params": {}}}
```

**Good for:** a modest number of devices that can all reach one server. Simple to reason about, and the server always holds the global model, so you can evaluate the federation by predicting with it.

**Watch out for:** all updates converge on one place, so the server's links carry the most traffic. Rounds, strategies and deadlines are explained in [Federated Learning, Explained](Federated-Learning-Explained).

---

## Pattern 2: the hierarchy (edge aggregators)

**Picture:** a company with regional managers. Branch reports go to the regional manager first; the regional manager summarises them and sends one report to headquarters. Headquarters' decisions come back down the same way.

```mermaid
flowchart TB
    G["global server wg"]
    G <--> A["aggregator aggA"]
    G <--> B["aggregator aggB"]
    A <--> W1["w1"]
    A <--> W2["w2"]
    B <--> W3["w3"]
    B <--> W4["w4"]
```

```json
{"name": "hierEdge", "paradigm": "hierarchical",
 "roles": {"server": ["wg"], "aggregators": {"aggA": ["w1", "w2"], "aggB": ["w3", "w4"]}},
 "strategy": {"name": "fedavgm", "params": {"server_lr": 1.0, "momentum": 0.5}},
 "compression": {"uplink": "float16", "downlink": "float16", "delta": true}}
```

Each aggregator aggregates its children, sends the sample-weighted result to the global server, and forwards the global model back down. An aggregator compresses its own uplink with its parent's settings.

**Good for:** devices grouped by site (a building, a farm, a rack), where links inside a site are cheap and links to the core are expensive. Only one aggregated update per site crosses the core instead of one per device.

**The trick is placement.** In the example `inputJsonsFiles/DistributedConfig/dc_fl_hierarchical_1d_3c_4s_7w.json`, client `c1` hosts `w1`, `w2` **and** their aggregator `aggA`, and client `c2` hosts `w3`, `w4` and `aggB`. Messages between workers of the same client are delivered inside that client, without touching the network at all. See [Placing models on devices](#placing-models-on-devices) below.

---

## Pattern 3: gossip (no server at all)

**Picture:** neighbours chatting over the fence. Nobody is in charge, yet news spreads through the whole street. Every few batches, each peer sends its model to its neighbours and blends its own model with the latest models it heard from them.

```mermaid
flowchart LR
    P1["peer p1"] <--> P2["peer p2"]
    P2 <--> P3["peer p3"]
    P3 <--> P4["peer p4"]
    P4 <--> P1
```

```json
{"name": "gossipRing", "paradigm": "gossip", "roles": {"peers": ["p1", "p2", "p3", "p4"]},
 "topology": {"graph": "ring", "mix_every_steps": 20}, "compression": {"uplink": "bfloat16"}}
```

- `topology.graph` picks who talks to whom: `ring`, `full` (everyone), `k_regular` (each peer has `degree` neighbours) or `connection_map` (you list the neighbours explicitly; the list is made symmetric).
- `topology.mix_every_steps` sets how many local batches pass between two exchanges.
- Mixing uses Metropolis weights and is asynchronous: a slow peer never blocks a fast one; a neighbour that sent nothing since the last mix simply does not count this time.

**Good for:** networks without a reliable central point, peer-to-peer deployments, and studies of decentralised learning.

**Watch out for:** knowledge spreads one hop per exchange, so a sparse graph (a long ring) converges more slowly than a dense one. Mixing is not weighted by data size. Codecs that need a shared global model (`delta_int8`, `topk`, `randk`) are rejected for gossip.

---

## Pattern 4: prediction fusion (a panel of experts)

**Picture:** a panel of judges. Each judge trained on their own experience and never compares notes during training. On competition day, every judge scores the same performance and the chair combines the scores.

```mermaid
flowchart LR
    M1["member m1"] --> F["fuser f"]
    M2["member m2"] --> F
    M3["member m3"] --> F
    F --> OUT["fused prediction<br/>per batch"]
```

```json
{"name": "fusionVote", "paradigm": "fusion",
 "roles": {"members": ["m1", "m2", "m3"], "fuser": ["f"]}, "strategy": {"name": "sum_prob"}}
```

Members train independently. At prediction time, every member sends its prediction of each batch to the fuser, which combines the predictions of the same batch as they arrive and reports the result as its own predictions (to the API endpoint, the fuser looks like a regular worker):

- `sum_prob` averages the members' outputs (soft voting).
- `majority` takes a per-sample majority vote of the members' top classes and reports one-hot rows.

A member that sends nothing in a phase is waited for 30 seconds, then the batches are fused without it, so a missing member never blocks the phase.

**Good for:** devices that see different views of the same scene (several cameras, several sensor types), and situations where weights must never leave a device. Only predictions travel, and only at prediction time. Fusion generalises the older "tiles" mode.

---

## Choosing a pattern

| You care most about | Consider |
|---|---|
| Simplicity, one global model to evaluate | `federated` |
| Many devices grouped by site, expensive core links | `hierarchical` |
| No central server, resilience to a single failure | `gossip` |
| No weight sharing at all, combining different views | `fusion` |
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

**New in 1.7.2: router policies.** You can steer collaboration traffic with link costs, static routes and equal-cost multipath (ECMP), and check the resulting paths before running:

```bash
python3 src_py/apiServer/router_policies.py dc.json conn.json
```

It prints, per router, the next hop and path cost of every destination, so you can confirm that each aggregator is one hop from its children's router. After a run, compare `get_fl_communication_cost()` (bytes per round) with `get_link_stats()` (bytes per link): core links should carry about one update per aggregator per round. See [Router Policies](Router-Policies) and the "FL traffic and routing" section of [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/DistributedLearning.md#fl-traffic-and-routing).

---

## Rehearse the edge on one computer

You do not need a lab full of boards to see how a collaboration behaves on a poor network. The connection map accepts a `linksProperties` section that emulates latency, jitter, bandwidth, loss and queue size per link:

```json
"linksProperties": {
  "default": {"latencyMs": 0, "jitterMs": 0, "bandwidthKbps": 0, "lossPct": 0, "queuePkts": 0, "lossClasses": ["data"]},
  "r1->c1":  {"latencyMs": 20},
  "r1<->r2": {"bandwidthKbps": 1000}
}
```

- `"A->B"` describes one direction, `"A<->B"` both. The two entities must be neighbours in the connection map.
- `0` means unlimited for `bandwidthKbps` and `queuePkts`.
- Emulated loss applies only to the traffic classes listed in `lossClasses` (by default only data batches).
- Runs are reproducible: the random generator is seeded from `nerlnetSettings.transport.seed` and the link's endpoints.

NerlDesigner edits these properties per link; see [NerlDesigner](NerlDesigner). How the emulation works is explained in [Transport Layer, Explained](Transport-Layer-Explained#rehearsing-bad-networks-link-emulation).

Once the rehearsal looks right, move entities to real devices: give each device its real IPv4 address in the DC file and start Nerlnet on each machine. **New in 1.7.2:** `nerlnet discover` lists the Nerlnet devices on your LAN, and a running device accepts one experiment after another without a restart (sessions). See [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Discovery.md).

---

## Try it yourself

All four examples run on one machine (`127.0.0.1`) with libtorch workers on a synthetic dataset. Move entities to other devices by editing `devices`.

| Example (dc / conn / exp files in `inputJsonsFiles/`) | Pattern |
|---|---|
| `*_fl_fedavg_1d_3c_4s_5w.json` | Federated star, FedAvg, Dirichlet alpha 0.1 |
| `*_fl_hierarchical_1d_3c_4s_7w.json` | Two tiers, FedAvgM, float16 delta uplink |
| `*_fl_gossip_ring_1d_2c_4s_4w.json` | Gossip ring, bfloat16 messages, shards partitioning |
| `*_fl_fusion_1d_2c_3s_4w.json` | Fusion with soft voting |

Things to try:

- Add a `linksProperties` entry with `"bandwidthKbps": 1000` on the link to the global server in the hierarchical example, and compare round durations with and without `compression`.
- Change the gossip `topology.graph` from `ring` to `full` and watch how fast the peers agree.
- Switch the fusion `strategy.name` from `sum_prob` to `majority`.

## See also

- [Federated Learning, Explained](Federated-Learning-Explained)
- [Transport Layer, Explained](Transport-Layer-Explained)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision)
- [Router Policies](Router-Policies)
- [Examples](Examples)
- Full reference: [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md)
