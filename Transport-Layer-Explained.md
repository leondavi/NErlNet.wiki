# Transport Layer, Explained

Your experiment finished, but one worker received fewer batches than the others, or a phase took twice as long as you expected. Or you want to know how your federated setup would behave on a slow wireless link before you buy the boards. Both questions lead here.

Every number a Nerlnet worker learns from, and every model update that collaborating workers exchange, crosses the network as a message. The **transport layer** is the part of Nerlnet that carries those messages. It decides which way they go, which ones go first when a link is busy, what happens when a link is slow or broken, and what gets counted along the way.

You do not need any of this to run your first experiment: the defaults are sensible. Come back when you want to explain a result or rehearse a poor network. The page starts with a postal-service picture and then describes precisely what Nerlnet does, with the JSON keys that control it.

**What you will learn**

- How entities, routers and links fit together, and how a route is chosen.
- The two wire formats (legacy requests and NerlFrame) and when to use each.
- The four traffic classes, their priorities and the ordering guarantees.
- What back-pressure and credits are, and why they keep a cluster healthy.
- How to emulate a slow, lossy edge network on one computer.
- Which statistics tell you what happened on each link, and how router policies choose the path.
- How the API endpoint and the main server talk to each other, and what changed there in 1.7.4.

---

## The postal-service picture

Imagine a town:

- Every **entity** (main server, router, source, client) is a **house with an address**: an IP address and a port. Each house has a letterbox, an HTTP server.
- **Routers** are **post offices**. They do not write letters; they forward them toward the destination.
- For every road from one house to its neighbour there is **one delivery van** (a link sender). The van has **four lanes** of parcels, from urgent to bulky.
- The **connection map** is the road map: which house is connected to which post office.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/transport-layer-explained-1-dark.png">
  <img src="images/figures/transport-layer-explained-1-light.png" alt="source_1 sends a batch through router_1 and router_2 to client_1 in three hops; client_2 is on router_2 and mainServer on router_1. Inset: one link sender per road with four lanes (control, fl, data, bulk) served by weighted round robin over one keep-alive connection.">
</picture>

*Houses, post offices and one van per road.*

When `source_1` sends a batch to a worker on `client_1`, the message goes to its post office `router_1`, then to `router_2`, then to `client_1`, which hands it to the worker. Every hop is an HTTP POST from one entity to its neighbour.

---

## Entities, links and routes

**Entities are HTTP servers.** Each entity runs as an Erlang process with a [Cowboy](https://github.com/ninenines/cowboy) HTTP listener on its own port. Messages are HTTP POST requests. Many entities can share one device (one machine), each on its own port.

**Links.** For every directed pair "local entity → next hop", Nerlnet starts one sender process on demand. It owns one persistent (keep-alive) HTTP/1.1 connection to the peer and four queues, one per traffic class. An idle connection is closed after 4 seconds, before the peer would close it.

**Routes.** The main server builds a graph from `connectionsMap` in the conn file: every listed entity is connected to its router in both directions, and the router attached to `mainServer` is also connected to the API endpoint (`apiServer`). The graph must be strongly connected, so every entity can reach every other one. Each entity then sends a message to the **next hop** on the path to its destination. By default this is the next hop of the shortest path in hops, the routing of every earlier release; each router can follow another policy (see [Router policies](#router-policies) below).

**One message, many destinations.** A message for several destinations is grouped per next hop, so a router sends one copy toward each neighbour instead of one per destination. Federated global models use this: one multicast message that routers split per next hop.

**Shortcut on the same machine.** With `nerlnetSettings.transport.localFastPath` set to `true` (default `false`), a destination that lives in the same Nerlnet VM receives the message directly, without HTTP, unless `linksProperties` emulate a link on the path. Messages between workers of the **same client** never use the network in any case.

---

## Two wire formats: legacy and NerlFrame

How a message is written onto a link is chosen per cluster with `nerlnetSettings.transport.wire`.

| | `legacy` | `frame` (default) |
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

**Which one should I use?** Keep the default, `frame`. It is several times faster, keeps control messages flowing while large models are chunked, saves requests by coalescing small messages, and router failover only works with it. Choose `legacy` only when your cluster includes devices older than Nerlnet 1.7, which do not understand frames.

---

## Four traffic classes: who goes first

Not all messages are equally urgent. A "start training" command should not wait behind a 50 MB model. Nerlnet sorts every message into one of four **traffic classes**, from the action it carries.

In short: **control** messages (commands) go first and are never dropped; **fl** messages (federated updates and models) come next and are never dropped either; **data** batches follow and may be dropped if a queue stays full; **bulk** (statistics and results) goes last. The table has the details:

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

**A short story.** Say the link from `router_1` to `router_2` is emulated at 1000 kbit/s, and `source_1` sends batches faster than that. The data queue on `router_1`'s van to `router_2` fills up. The next batch from `source_1` arrives at `router_1`, which waits for room before it answers `source_1`. So `source_1` slows down too, instead of batches silently piling up and vanishing. Only if the queue stays full for the whole wait does `router_1` drop the batch, and it counts the drop so you can see it afterwards.

The precise rules: when an entity sends, the call returns as soon as the message is queued on the right link, so entities keep working while the network catches up. If that queue is full, the sender **waits** for room (up to 60 seconds for an entity's own messages). A router that forwards a message waits up to 5 seconds for room on the next link **before it answers the previous hop**, so a congested link slows the senders upstream instead of losing messages silently. Only when the wait runs out are data and bulk messages dropped (and counted); FL messages are accepted anyway.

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

Flow control is off by default. Turn it on when workers are slower than the source (a big model on a small board) and you would rather pace the source than lose batches.

---

## Rehearsing bad networks: link emulation

Edge links are slow, jittery and lossy. Instead of finding such a network, you can describe one in the conn file with `linksProperties`, next to `connectionsMap`:

```json
"linksProperties": {
  "default": {"latencyMs": 0, "jitterMs": 0, "bandwidthKbps": 0, "lossPct": 0, "queuePkts": 0, "lossClasses": ["data"]},
  "router_1->client_1":   {"latencyMs": 20, "jitterMs": 5},
  "router_1<->router_2": {"bandwidthKbps": 1000, "lossPct": 1}
}
```

The four priority queues of a link then feed an emulated bottleneck:

- **Bandwidth** (`bandwidthKbps`, kilobits per second): a token bucket. The next message leaves the queues only when the bucket holds enough bytes for it. `0` means unlimited.
- **Loss** (`lossPct`): each departing message is lost with this probability, but only for the classes in `lossClasses` (default `["data"]`). A chunked message is lost as a whole.
- **Delay** (`latencyMs` plus a uniform random `jitterMs` either way): messages are delayed but never reordered; the link stays first in, first out.
- **Queue size** (`queuePkts`): data and bulk messages beyond this many queued are dropped. `0` means unlimited.

While a link is emulated, it sends one message (or chunk) per request.

Keys: `"A->B"` for one direction, `"A<->B"` for both, `"default"` for every other link. The endpoints must be neighbours in the connection map. The random generator is seeded from `nerlnetSettings.transport.seed` and the two endpoints, so **runs are reproducible**. Emulation counters: `dropped_loss`, `dropped_queue`, `emu_delay_us_total`.

**Outages** rehearse a broken link: `outages` is a list of `[startMs, endMs]` windows (measured from the moment the transport is configured) during which the link refuses every request, for example `"router_2->router_1": {"outages": [[20000, 35000]]}`. Pair it with router failover to watch traffic take a detour. Devices older than 1.7.2 reject this key, so deploy the same release everywhere when you use it.

NerlDesigner edits these properties per link and NerlWorld shows link status on its network map; see [NerlDesigner](NerlDesigner) and [NerlWorld](NerlWorld).

---

## What gets counted

After a run you will want to know what each link carried and lost. Every sending entity keeps per-link counters named `link.<peer>.<stat>`, collected by the main server with the other communication statistics. Start with `bytes_sent` and the two `dropped_*` counters; the rest helps when you dig deeper.

| Counter | Meaning |
|---|---|
| `msgs_sent`, `bytes_sent` | What left on this link |
| `retries`, `failed` | Requests sent again, requests that failed for good |
| `dropped_queue`, `dropped_loss` | Dropped by a full queue, lost by emulation |
| `queue_max` | Deepest queue seen |
| `send_us_total`, `emu_delay_us_total` | Time spent sending, delay added by emulation |

With router QoS and failover, links also report `down` and `down_events` (link state), `dropped_head` and `dropped_stale` (QoS drops) and `detoured` (items handed to an alternate). Transport-wide counters include `ttl_expired`, `frames_malformed`, `reassembly_timeouts` and `link_downgrades`, and routers report `router.forwarded`, `router.no_route` and `route.<dest>.<hop>`. In Python, `Stats.get_link_stats()` returns one row per (entity, peer). See [Statistics and Results](Statistics-and-Results).

---

## Router policies

With several routers there is often more than one way from a source to a worker. Each router follows a **policy** that picks the next hop, and since 1.7.2 the runtime forwards by it. A short tour:

- **Policy `"0"`, shortest path** (default): one next hop per destination, the routing of every earlier release.
- **Policy `"1"`, equal-cost multipath (ECMP)**: when two neighbours are equally good, different destinations are spread over both, deterministically. Each destination still has one fixed path, so ordering holds. On a ring of four routers, two clients on the far side are reached through both halves.
- **Link costs** (`routing.linkCosts` in the conn file): make a slow link expensive so traffic avoids it. Costs are directed, so uplink and downlink can differ.
- **Static routes** (`routing.staticRoutes`): pin the next hop of one destination on one router.
- **TTL** (`nerlnetSettings.routing.ttl`): the hop limit new frames start with; validation rejects a TTL shorter than the longest forwarding path. Since 1.7.4, with failover on, it also warns when a frame rerouted around a failed link could run out of hops on the longer detour, and names the minimum TTL.
- **Router QoS** (`qos` on a router: class weights, head-drop, maximum queueing delay) and **failover** (detour around a dead link through a precomputed loop-free alternate, frame wire only).

```json
"routing": {
  "linkCosts":    {"default": 1, "router_1<->router_2": 2, "router_1->router_4": 2},
  "staticRoutes": {"router_3": {"mainServer": "router_4", "apiServer": "router_4"}}
}
```

Validation runs before every deployment, with the same messages in the runtime, the Python API (`python3 src_py/apiServer/router_policies.py dc.json conn.json` prints every routing table) and NerlDesigner. Weighted ECMP (`nextHopWeights`) is planned: validated, not applied yet. The whole story, with a worked example: [Router Policies](Router-Policies).

---

## Between the API endpoint and the main server

The entities talk to each other over the links described above. One conversation is different: the Python `ApiServer` (the API endpoint) uploads the source data to the main server, tells it which phase to run, and receives every ack and every chunk of results back. Release 1.7.4 reviewed this link end to end, with a benchmark and fault injection on a real node. You change nothing to benefit; here is what it does now.

- **Faster uploads.** Each source's CSV piece is compressed with zlib level 1 by default, and the next piece is read and compressed in the background while the current one is sent. 201 MB over 1 Gb/s took about 10 s in 1.7.3 and takes under 2 s in 1.7.4. On a link slower than about 1 MB/s, a higher level saves more: set `NERLNET_CSV_ZLIB_LEVEL` (0 to 9; 6 was the old default) before you start Python or NerlWorld, or pass `Transmitter(csv_zlib_level=...)`. Every Nerlnet version decompresses any level.
- **Connections that stay open.** The `ApiServer` reuses one connection to the main server and opens a fresh one after 4 s without requests, so a request never meets a connection the main server is closing for idleness. Its receiver keeps the main server's connection open (HTTP keep-alive) instead of opening a TCP connection per message, which could use up the ports of a single host. On Linux this raised acks from 1,672 to 5,809 per second and 4 MB results chunks from 133 to 263 MB/s; results chunks also decode about 3x faster.
- **Nothing lost when the ApiServer blinks.** Every ack and results chunk is retried for up to 15 s (7 attempts, backoff from 250 ms doubling up to 4 s), and retries carry the same sequence number, so the `ApiServer` drops duplicates. An `ApiServer` that restarts or is unreachable for a few seconds no longer loses results or the ack that ends a phase. Once the `ApiServer` is clearly gone, later messages are tried once until it answers again.
- **A clear "busy" instead of silence.** While the sources are casting, a phase update, a data upload or a `startCasting` that cannot run is answered `409 Busy: main server refused the request, <reason>`, instead of being dropped and leaving the caller waiting. See [Troubleshooting](Troubleshooting#running-experiments).
- **A phase fails fast when its session goes away.** While a phase waits for the sources, the `ApiServer` polls `GET /status` of the devices every 2 s. If the session ended or was reset, another session replaced it, or a device stopped answering for 60 s, the phase raises `NerlnetMainServerError` with the reason. Before, it waited forever.
- **Control messages retry longer.** Messages such as `clientIdle` and `sourceDone` are retried for about 5.5 s instead of about 300 ms, so a short burst of failed connects no longer hangs a run.
- **Lighter results.** Legacy json results are written about 30x faster with the same bytes (a 20,000-result prediction phase in 0.7 s instead of 17 to 29 s), phase results take about 60 % less memory, and the end-of-phase statistics are several times faster with many workers (320,000 results: decode 2.77 s to 1.22 s, peak memory 398 MB to 132 MB), with the same values.

The `ApiServer`'s receiver accepts results from any host by default. On a shared network you can limit it with `NERLNET_RECEIVER_ALLOWED_HOSTS`; see [Troubleshooting](Troubleshooting#several-machines) and [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md). The reference for this link is [docs/DataPath.md](https://github.com/leondavi/NErlNet/blob/master/docs/DataPath.md#between-the-apiserver-and-the-main-server).

---

## Faster and sturdier in 1.7.2

You do not need to change anything to benefit from these:

- **Throughput.** A backed-up link no longer re-examines every held request on each new message, link responses are parsed in process, link sockets use a 64 KiB buffer, and legacy routers forward message bodies without decoding and re-encoding them. In the project's flood benchmark, throughput rose from about 66,000 to 287,000 messages per second, and the 99th-percentile latency of control messages fell from 18 ms to 5 ms.
- **Malformed input is contained.** Action names must match `[A-Za-z0-9_.-]`, so a crafted action can no longer inject a second HTTP request at the next hop. A malformed batch, stream message, CSV, result record or federated update is counted and dropped instead of crashing the entity that received it.
- **Failures are seen sooner.** A peer that closes the connection without answering counts as a hard failure for failover, retried control and federated messages keep their order on emulated links too, and failover also reroutes frames held inside link emulation.
- **Counting is complete.** Frame-wire routers count the bytes they receive and send, and sources, routers and the main server report bytes in the communication statistics.

---

## A complete transport block

All keys are optional except `batchSize` and `frequency`; the values below are the defaults.

```json
"nerlnetSettings": {
  "batchSize": "50",
  "frequency": "100",
  "transport": {
    "wire": "frame",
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

Each step takes a few minutes, and Nerlnet keeps running between them.

1. Run the single-machine example ([Quick Start](Quick-Start)) and look at `Stats.get_link_stats()` to see bytes and messages on each link.

   **What you'll see:** one row per (entity, peer), for example `source_1` to `router_1`, with `msgs_sent` close to the number of batches it sent and zero drops.
2. Add `"linksProperties": {"default": {"latencyMs": 20, "bandwidthKbps": 2000}}` to its conn file and run again.

   **What you'll see:** phases take longer, but nothing is lost; `emu_delay_us_total` grows.
3. Add `"lossPct": 5` and compare `dropped_loss` with the batches each worker received.

   **What you'll see:** roughly one data batch in twenty lost per link, the same ones on every rerun with the same seed.
4. Switch `transport.wire` to `"frame"` and compare `msgs_sent` per link.
5. Try the ring example [examples/routing_ring](https://github.com/leondavi/NErlNet/blob/master/examples/routing_ring/README.md), which compares ECMP with shortest path, and read `get_route_stats()` to see which path each destination took.

**If something looks off:** a validation error about `linksProperties` usually means the two names in a key are not neighbours in the connection map; a link from a source to a client that sits behind another router does not exist. If drops appear without any emulation, a queue limit was reached: lower the source `frequency` or turn on flow control.

## Next steps

- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision)
- [Router Policies](Router-Policies)
- [Nerlnet Design](Nerlnet-Design)
- [Statistics and Results](Statistics-and-Results)
