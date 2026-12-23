# Transport Layer, Explained

Every number a Nerlnet worker learns from, and every model update that collaborating workers exchange, crosses the network as a message. The **transport layer** is the part of Nerlnet that carries those messages: it decides which way they go, which ones go first when a link is busy, what happens when a link is slow or broken, and what gets counted along the way. This page explains it with a postal-service analogy first and then describes precisely what Nerlnet does, with the JSON keys that control it.

**What you will learn**

- How entities, routers and links fit together, and how a route is chosen.
- The two wire formats (legacy requests and NerlFrame) and when to use each.
- The four traffic classes, their priorities and the ordering guarantees.
- What back-pressure and credits are, and why they keep a cluster healthy.
- How to emulate a slow, lossy edge network on one computer.
- Which statistics tell you what happened on each link, and what router policies add in 1.7.2.

---

## The postal-service picture

Imagine a town:

- Every **entity** (main server, router, source, client) is a **house with an address**: an IP address and a port. Each house has a letterbox, an HTTP server.
- **Routers** are **post offices**. They do not write letters; they forward them toward the destination.
- For every road from one house to its neighbour there is **one delivery van** (a link sender). The van has **four lanes** of parcels, from urgent to bulky.
- The **connection map** is the road map: which house is connected to which post office.

```mermaid
flowchart LR
    S1["source s1"] --> R1["router r1"]
    R1 --> R2["router r2"]
    R2 --> C1["client c1"]
    R2 --> C2["client c2"]
    R1 <--> MS["main server"]
```

When source `s1` sends a batch to a worker on client `c1`, the message goes to `s1`'s post office `r1`, then to `r2`, then to `c1`, which hands it to the worker. Every hop is an HTTP POST from one entity to its neighbour.

---

## Entities, links and routes

**Entities are HTTP servers.** Each entity runs as an Erlang process with a [Cowboy](https://github.com/ninenines/cowboy) HTTP listener on its own port. Messages are HTTP POST requests. Many entities can share one device (one machine), each on its own port.

**Links.** For every directed pair "local entity → next hop", Nerlnet starts one sender process on demand. It owns one persistent (keep-alive) HTTP/1.1 connection to the peer and four queues, one per traffic class. An idle connection is closed after 4 seconds, before the peer would close it.

**Routes.** The main server builds a graph from `connectionsMap` in the conn file: every listed entity is connected to its router in both directions, and the router attached to `mainServer` is also connected to the API endpoint (`apiServer`). The graph must be strongly connected, so every entity can reach every other one. Each entity then sends a message to the **next hop** on the path to its destination. By default this is the next hop of the shortest path in hops, the routing every Nerlnet release uses.

**One message, many destinations.** A message for several destinations is grouped per next hop, so a router sends one copy toward each neighbour instead of one per destination. Federated global models use this: one multicast message that routers split per next hop.

**Shortcut on the same machine.** With `nerlnetSettings.transport.localFastPath` set to `true` (default `false`), a destination that lives in the same Nerlnet VM receives the message directly, without HTTP, unless `linksProperties` emulate a link on the path. Messages between workers of the **same client** never use the network in any case.

---

## Two wire formats: legacy and NerlFrame

How a message is written onto a link is chosen per cluster with `nerlnetSettings.transport.wire`.

| | `legacy` (default) | `frame` |
|---|---|---|
| Request | One HTTP request per message, on paths such as `/unicast`, `/broadcast` or `/<action>` | `POST /nerlFrame` carrying one or more binary **NerlFrames** |
| Batching | One message per request | Up to 512 frames per request (coalescing) |
| Large messages | Sent whole | Cut into chunks of `maxChunkBytes` (default 1048576 bytes), so urgent frames can slip in between the chunks of a big model |
| Forwarding | Only routers forward | Any entity can forward; routers read only the header and pass the payload through untouched |
| Hop limit | None | A TTL in every frame (default 16); a frame that runs out is dropped and counted as `ttl_expired` |

A NerlFrame starts with a fixed 32-byte header (magic `NRLF`, version, flags, traffic class, TTL, message id, chunk index and count, total length), then the action name, the source and the list of destinations, then the payload.

Compatibility rules keep mixed setups working:

- Messages to the API endpoint (the Python `apiServer`) always use legacy requests.
- If a peer answers `404` on `/nerlFrame`, that link falls back to legacy for good, and queued frames are converted.

**Which one should I use?** Keep `legacy` unless you have a reason to change. Try `frame` when you send large models over slow links (chunking keeps control messages flowing) or many small messages (coalescing saves requests). Some 1.7.2 router features, such as failover, work with frames only.

---

## Four traffic classes: who goes first

Not all messages are equally urgent. A "start training" command should not wait behind a 50 MB model. Nerlnet sorts every message into one of four **traffic classes**, from the action it carries:

| Class | What travels in it | Share when the link is busy (weight) | Retries on failure | Queue limit (default) | When the queue is full |
|---|---|---|---|---|---|
| `control` | Phase and casting commands, readiness and done signals, stream start and end, credits | 8 | 2 | unbounded | Never dropped |
| `fl` | Worker-to-worker messages: federated updates and global models, gossip, fusion, round reports | 4 | 2 | 64 items | Sender waits; accepted even after the wait, never dropped |
| `data` | Data batches (`batch`, `batchMulti`) | 2 | 0 | 256 items | Sender waits, then the new batch is dropped |
| `bulk` | Everything else, such as statistics and results | 1 | 0 | 16 items | Sender waits, then dropped |

The queues are served by **smooth weighted round robin**: picture a toll booth that lets 8 cars from the control lane through for every 4 from the FL lane, 2 from the data lane and 1 from the bulk lane, interleaved rather than in blocks. An empty lane gives its turns to the others. Each class queue also has a byte budget of 64 MiB (except control). Queue limits are set in `nerlnetSettings.transport.queueLimits`.

A failed request in a retried class is sent again after a short pause (100 ms times the attempt number).

### Ordering guarantees

Reordering would be confusing (a "done" signal overtaking the last batch, an old model overtaking a new one), so the transport promises:

- **Messages to the same destination keep their order** on a link, whatever their class. A message whose destination still has messages queued waits behind them.
- **Barrier actions** wait for everything queued before them on the link. `sourceDone` is one: a source reports it only after its last batch, and the main server reacts by moving the clients to idle.
- **Retries never reorder.** Failed requests are sent again in their original order, before anything else.
- **Pipelining is careful.** A link keeps up to `pipelining` requests in flight (default 2), but only requests holding data or bulk messages that the receiver cannot reorder are pipelined. A request with control or FL messages goes out alone.

Because every route gives each (origin, destination) pair one fixed path, per-destination order also holds end to end.

---

## Back-pressure: slowing down instead of overflowing

**Picture:** a kitchen where the waiter stops taking orders when the pass is full, rather than piling plates on the floor.

When an entity sends, the call returns as soon as the message is queued on the right link, so entities keep working while the network catches up. If that queue is full, the sender **waits** for room (up to 60 seconds for an entity's own messages). A router that forwards a message waits up to 5 seconds for room on the next link **before it answers the previous hop**, so a congested link slows the senders upstream instead of losing messages silently. Only when the wait runs out are data and bulk messages dropped (and counted); FL messages are accepted anyway.

### Credits: flow control between sources and clients

Back-pressure protects links. **Credits** protect workers that cannot train as fast as a source sends. Think of a cloakroom with numbered tickets: the source may only send a batch to a client if it holds a ticket, and the client hands tickets back as it consumes batches.

```json
"nerlnetSettings": {
  "batchSize": "50", "frequency": "100",
  "flowControl": {"enabled": true, "initialCredits": 8, "creditBatch": 4, "creditWaitMs": 5000}
}
```

- Every batch a source sends to a client takes one credit; each casting starts with `initialCredits` per client.
- After every `creditBatch` batches, the client sends `creditBatch` credits back to that source (a control message).
- A CSV source without credit waits up to `creditWaitMs` and then sends anyway (counted as `credit_timeouts`); a live sensor stream drops the batch instead (`batches_dropped_no_credit`).

Flow control is off by default.

---

## Rehearsing bad networks: link emulation

Edge links are slow, jittery and lossy. Instead of finding such a network, you can describe one in the conn file with `linksProperties`, next to `connectionsMap`:

```json
"linksProperties": {
  "default": {"latencyMs": 0, "jitterMs": 0, "bandwidthKbps": 0, "lossPct": 0, "queuePkts": 0, "lossClasses": ["data"]},
  "r1->c1":  {"latencyMs": 20, "jitterMs": 5},
  "r1<->r2": {"bandwidthKbps": 1000, "lossPct": 1}
}
```

The four priority queues of a link then feed an emulated bottleneck:

- **Bandwidth** (`bandwidthKbps`, kilobits per second): a token bucket. The next message leaves the queues only when the bucket holds enough bytes for it. `0` means unlimited.
- **Loss** (`lossPct`): each departing message is lost with this probability, but only for the classes in `lossClasses` (default `["data"]`). A chunked message is lost as a whole.
- **Delay** (`latencyMs` plus a uniform random `jitterMs` either way): messages are delayed but never reordered; the link stays first in, first out.
- **Queue size** (`queuePkts`): data and bulk messages beyond this many queued are dropped. `0` means unlimited.

While a link is emulated, it sends one message (or chunk) per request.

Keys: `"A->B"` for one direction, `"A<->B"` for both, `"default"` for every other link. The endpoints must be neighbours in the connection map. The random generator is seeded from `nerlnetSettings.transport.seed` and the two endpoints, so **runs are reproducible**. Emulation counters: `dropped_loss`, `dropped_queue`, `emu_delay_us_total`.

**New in 1.7.2:** `outages`, a list of `[startMs, endMs]` windows (measured from the moment the transport is configured) during which the link is down, for example `"r2->r1": {"outages": [[20000, 35000]]}`. Devices running older releases reject this key, so deploy the same release everywhere when you use it.

NerlDesigner edits these properties per link and NerlWorld shows link status on its network map; see [NerlDesigner](NerlDesigner) and [NerlWorld](NerlWorld).

---

## What gets counted

Every sending entity keeps per-link counters named `link.<peer>.<stat>`, collected by the main server with the other communication statistics:

| Counter | Meaning |
|---|---|
| `msgs_sent`, `bytes_sent` | What left on this link |
| `retries`, `failed` | Requests sent again, requests that failed for good |
| `dropped_queue`, `dropped_loss` | Dropped by a full queue, lost by emulation |
| `queue_max` | Deepest queue seen |
| `send_us_total`, `emu_delay_us_total` | Time spent sending, delay added by emulation |

Transport-wide counters include `ttl_expired`, `frames_malformed`, `reassembly_timeouts` and `link_downgrades`. In Python, `Stats.get_link_stats()` returns one row per (entity, peer). See [Statistics and Results](Statistics-and-Results).

---

## Router policies (New in 1.7.2)

Release 1.7.2 adds **router policies**, which let you choose how routers pick the next hop. A short tour:

- **Policy `"0"`, shortest path** (default): one next hop per destination, as in every release.
- **Policy `"1"`, equal-cost multipath (ECMP)**: when two neighbours are equally good, different destinations are spread over both, deterministically. Each destination still has one fixed path, so ordering holds. On a ring of four routers, two clients on the far side are reached through both halves.
- **Link costs** (`routing.linkCosts` in the conn file): make a slow link expensive so traffic avoids it. Costs are directed, so uplink and downlink can differ.
- **Static routes** (`routing.staticRoutes`): pin the next hop of one destination on one router.
- **TTL** (`nerlnetSettings.routing.ttl`): validation rejects a TTL shorter than the longest forwarding path.
- **Router QoS** (`qos` on a router: class weights, head-drop, maximum queueing delay) and **failover** (detour around a dead link through a precomputed loop-free alternate, frame wire only).

```json
"routing": {
  "linkCosts":    {"default": 1, "r1<->r2": 2, "r1->r4": 2},
  "staticRoutes": {"r3": {"mainServer": "r4", "apiServer": "r4"}}
}
```

These features are being delivered in steps: the routing engine and the validation (also in Python, `python3 src_py/apiServer/router_policies.py dc.json conn.json`) come first, and the reference lists which parts are applied at runtime in your release. Read [Router Policies](Router-Policies) and the status table in [docs/Routing.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Routing.md#status-in-this-release) before relying on a feature.

---

## A complete transport block

All keys are optional except `batchSize` and `frequency`; the values below are the defaults.

```json
"nerlnetSettings": {
  "batchSize": "50",
  "frequency": "100",
  "transport": {
    "wire": "legacy",
    "localFastPath": false,
    "maxChunkBytes": 1048576,
    "queueLimits": {"control": 0, "fl": 64, "data": 256, "bulk": 16},
    "pipelining": 2,
    "seed": 0
  },
  "flowControl": {"enabled": false, "initialCredits": 8, "creditBatch": 4, "creditWaitMs": 5000}
}
```

Numbers may be JSON numbers or numeric strings, and unknown keys are ignored, so newer tools keep working with older devices. Every key is documented in [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files).

---

## Try it yourself

1. Run the single-machine example ([Quick Start](Quick-Start)) and look at `Stats.get_link_stats()` to see bytes and messages on each link.
2. Add `"linksProperties": {"default": {"latencyMs": 20, "bandwidthKbps": 2000}}` to its conn file and run again: phases take longer, but nothing is lost.
3. Add `"lossPct": 5` and compare `dropped_loss` with the batches each worker received.
4. Switch `transport.wire` to `"frame"` and compare `msgs_sent` per link.
5. With 1.7.2, try the ring example [examples/routing_ring](https://github.com/leondavi/NErlNet/blob/release/1.7.2/examples/routing_ring/README.md), which compares ECMP with shortest path.

## See also

- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision)
- [Router Policies](Router-Policies)
- [Nerlnet Design](Nerlnet-Design)
- [Statistics and Results](Statistics-and-Results)
