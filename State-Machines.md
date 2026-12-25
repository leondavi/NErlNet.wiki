# State Machines

You pressed **Run experiment**, and the progress bar has been sitting on "phase 1" for longer than you expected. Is a worker still training? Is a source waiting for something? Or is a message lost? This page helps you answer questions like that.

Every Nerlnet entity is a small Erlang process, and at any moment it is in exactly one **state**: waiting, loading data, streaming, training, waiting for a model. A state tells you what the entity is doing right now and what it is waiting for next. Once you know the states, logs, timeouts and NerlWorld's progress indicators start to read like a story.

You do not need this page to run experiments. It is for the moment you want to understand what is going on underneath. Every figure is drawn from the code of release 1.7.2; the 1.7.3 and 1.7.4 changes did not add states (1.7.4's buffered aggregation reuses the federated server's states, see [below](#the-federated-server)).

Prefer to watch it move? The website has an [interactive version](https://leondavi.github.io/NErlNet/state-machines.html): one phase across the main server, source, client and worker on a shared timeline that you can play or step through, with the real message names.

**What you will find here**

- How the main server, sources, clients and workers move together through one phase
- The story of each entity: what it does in each state and which message moves it on
- What happens on the slow and unhappy paths: timeouts, degraded mode, failed links, failed deployments
- Where each machine lives in the code, if you want to read further

**How to read the figures.** Glassy pills are the main states; dashed pills are short in-between states (a barrier, a wait). Arrows carry the real message that triggers them, as it appears in the code, for example `{training}` or `{sample, …}`. Crimson arrows are commands, dark arrows are replies and results, grey dashed arrows are timeouts, and crimson dashed arrows are error paths.

---

## The big picture: one phase, entity by entity

Think of a phase as a short play with four actors. The main server is the director, the sources hand out the material, the clients manage small teams, and the workers do the learning. Each actor keeps track of its own part; a handful of messages keep them in step.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-overview-dark.png">
  <img src="images/figures/state-overview-light.png" alt="Timeline of one training phase: the main server is idle, then casting, then idle; the source is idle, then castingData, then idle; the client goes idle, waitforWorkers, training, waitforWorkers, idle; the worker goes idle, train, then alternates train and wait for every batch, then idle.">
</picture>

*One training phase, entity by entity. Messages such as `clientReady` and `sourceDone` keep everyone in step.*

Here is the play, act by act:

1. **Setting the stage.** The API endpoint asks the main server to start a phase (`clientsPhaseUpdate`). Each client passes the news to its workers and then waits, in `waitforWorkers`, until every one of them has really switched to `train`. Only then does the client say `clientReady`.
2. **The performance.** When every client is ready, `startCasting` sends the main server to `casting` and the sources to `castingData`. Batches start to flow. Each batch takes a worker from `train` to `wait` while the backend is busy, and back to `train` when it is done.
3. **Curtain.** A source that has sent everything goes back to `idle` and reports `sourceDone`. After the last one, the main server sends `clientIdle`. Each client waits for its workers once more, goes `idle`, and the main server reports the phase as done.

The sections below follow each actor more closely.

---

## Sessions: the life of a device

Before any phase can run, the device has to have an experiment at all. Since 1.7.2 each deployment is a **session**: it starts when the experiment files arrive and ends when the experiment is torn down. Nerlnet itself keeps running in between.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-session-dark.png">
  <img src="images/figures/state-session-light.png" alt="Session states no_session, deploying and deployed. POST /sendJsons goes from no_session to deploying; deploy ok to deployed; deploy failed back to no_session; POST /session/end, POST /reset or a new /sendJsons from deployed back to no_session; a new /sendJsons redeploys. Each state shows the device phase: waiting_init, deploying, running.">
</picture>

*Every deployment is a session. Ending it tears the experiment down while Nerlnet keeps running.*

Each device runs one Erlang VM with a small web server on port 8484, the **initiator**. The initiator remembers two closely related things: the **session** (`no_session`, `deploying`, `deployed`) and the **device phase** that `GET /status` and `nerlnet discover` show (`waiting_init`, `deploying`, `running`, `resetting`).

Here is the story of one device:

- **Waiting** (`no_session`, phase `waiting_init`). Nerlnet is up and idle, waiting for an experiment.
- **Deploying** (`deploying`). `POST /sendJsons` arrives. The device reads the files, configures its transport and starts its entities.
- **Running** (`deployed`, phase `running`). Every local entity is up. Phases can run, one after another.
- **Back to waiting.** When you end the session (`POST /session/end`, `POST /reset`, or NerlWorld's **End session**), the device tears the experiment down (phase `resetting`) and returns to `no_session`, ready for the next one. Sending new experiment files to a running device does the same and then deploys them straight away.

**If something goes wrong while deploying** (bad JSON, a busy port, a model that does not build), the device tears down whatever it had started and goes back to `no_session`. The reason is kept in `lastError`, which NerlWorld's Machines view and `GET /status` show.

Two small safety details: `/session/end` on a device without a session simply answers `no_session`, and asking to end a session other than the current one leaves it running (`session_mismatch`). That way you never end someone else's experiment by accident.

In the code: [nerlnetInitiator.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/nerlnetInitiator.erl) and [nerlnetDeploy.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/nerlnetDeploy.erl). The HTTP contract is in [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/master/docs/Discovery.md#sessions).

---

## Main server: one phase, step by step

The main server is the conductor. It does one thing at a time, and while it waits it keeps a list of who has not answered yet. When the list is empty, it moves on.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-maingenserver-dark.png">
  <img src="images/figures/state-maingenserver-light.png" alt="The main server waits for every device, then is idle. From idle it goes to loading data (updateCSV, back on the last dataReady), phase update (clientsPhaseUpdate, back on the last clientReady), statistics (getStatistics, back when every entity replied) and casting (startCasting, only when the waiting lists are empty). In casting it stores losses and predictions as NRES chunks; the last sourceDone leads to closing phase, and the last clientReady back to idle.">
</picture>

*The main server's own state is `idle` or `casting`; its waiting lists act as short states in between.*

A typical phase, from the main server's point of view:

1. It waits until every device confirms it received the experiment files (`/jsonReceived`), then answers `received_jsons_done`.
2. It hands each source its piece of the CSV (`updateCSV`) and waits for every `dataReady`.
3. It tells the clients the new phase (`clientsPhaseUpdate`) and waits for every `clientReady`.
4. It starts casting (`startCasting`). It refuses to start while anything above is still pending, so a phase never begins half-prepared.
5. While casting, it collects every loss value and prediction and passes them to the API endpoint in chunks called NRES: one every 4 MiB (`results.chunkBytes`) or every 2 s (`results.flushIntervalMs`), whichever comes first.
6. When the last source reports `sourceDone`, it sends `clientIdle` to every client, waits for every `clientReady`, sends the last NRES chunk and answers `start_casting_done`.

Statistics work the same way: `getStatistics` goes out to every entity, and one combined report goes back to the API endpoint once all have replied.

<details>
<summary><b>The steps as a table</b></summary>

| Step | Starts with | Waits for | Then answers |
|---|---|---|---|
| Devices | deployment | `/jsonReceived` from every device | `received_jsons_done` |
| Loading data | `updateCSV` (one piece per source) | `dataReady` from every source | `update_csv_done` |
| Phase update | `clientsPhaseUpdate` (training or prediction) | `clientReady` from every client | `update_phase_done` |
| Casting | `startCasting`, accepted only when nothing is pending | `sourceDone` from every source | sends `clientIdle` to every client |
| Closing phase | the last `sourceDone` | `clientReady` from every client | the last NRES chunk, then `start_casting_done` |
| Statistics | `getStatistics` | the statistics of every entity | one report to the API endpoint |

</details>

**If something looks off.** A phase that never starts usually means the main server is still waiting for someone: a source that never sent `dataReady`, or a client that never sent `clientReady`. If casting is refused for that reason, the main server's log says `There are Sources and Clients that are still waiting!` followed by their names (`nerlnet run daemon logs` on the main server's device).

In the code: [mainGenserver.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/MainServer/mainGenserver.erl).

---

## Client: keeping every worker in step

A client is like a team lead. Its main job is to make sure every worker on its team is ready before it tells the main server "we are ready", and that nobody is cut off mid-batch when a phase ends.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-clientstatem-dark.png">
  <img src="images/figures/state-clientstatem-light.png" alt="clientStatem: idle goes to waitforWorkers on {training} or {predict}. waitforWorkers goes to training or predict when the last worker sends {stateChange, W}, or back to idle when the next state is idle. training and predict go back to waitforWorkers on {idle} once every worker stream has ended. Self-loops relay samples, streams, losses and predictions.">
</picture>

*The client never acknowledges a phase until every one of its workers has really switched.*

The story of `client_1` during one training phase:

- **`idle`.** Between phases. Nothing to do.
- **`waitforWorkers`.** `{training}` arrives. The client tells `worker_1` and `worker_2` and waits for each of them to answer `{stateChange, Worker}`. When the last answer arrives, it sends `clientReady` to the main server and moves on. This barrier is what keeps a fast worker from starting before a slow one is ready.
- **`training`.** Batches arrive, and the client hands each one to its worker. Loss values come back; the client collects them and sends them to the main server in small groups (every 16 reports or every 500 ms), so the network is not flooded with tiny messages.
- **`predict`.** The same, but with predictions, each forwarded to the main server.

When the sources are done, `{idle}` arrives. If some worker streams are still running, the client does not cut them off: it checks again every 10 ms until they have all ended, then goes back through `waitforWorkers` to `idle`.

One rule keeps phases clean: a client never jumps from `training` straight to `predict` (or back). Every phase passes through `idle`.

In the code: [clientStatem.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/Client/clientStatem.erl).

---

## Source: idle until it casts

A source has a simple life: it gets its data, waits for the signal, and streams. The actual sending is done by a separate helper process, the **transmitter**, so the source itself can keep answering messages while batches go out.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-sourcestatem-dark.png">
  <img src="images/figures/state-sourcestatem-light.png" alt="sourceStatem: idle loops on {batchList, …} (CSV piece parsed, dataReady). {startCasting, Body} spawns the transmitter and moves to castingData; {finishedCasting, N} returns to idle and replies sourceDone. {stopCasting} makes the transmitter stop early. The transmitter sends start_stream, the batches, waits for credits if flow control is on, sends end_stream and casts {finishedCasting, N}.">
</picture>

*The source has two states; the transmitter does the sending.*

The story of `source_1`:

- **`idle`.** Its piece of the CSV arrives (`{batchList, …}`). The source cuts it into batches right away and answers `dataReady`. Then it waits.
- **`castingData`.** `{startCasting, …}` arrives, and the source starts a transmitter. The transmitter sends `start_stream` to every target worker, then the batches, following the sending policy (broadcast, round robin or random) at the source's frequency, then `end_stream`. In a tiled fusion collaboration it sends each member only its tile.
- **Back to `idle`.** The transmitter reports `{finishedCasting, N}`, and the source tells the main server `sourceDone`.

With flow control on, the transmitter pauses when it runs out of credits and waits for the clients to hand some back (up to `creditWaitMs`, 5000 ms by default). `{stopCasting}` ends a stream early, with the same clean ending: `end_stream`, then `sourceDone`.

In the code: [sourceStatem.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/Source/sourceStatem.erl).

---

## Worker: one batch at a time

The worker is where learning happens. It works on one batch at a time, and while a batch is in the backend it still listens for messages, so it never goes deaf.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-workergeneric-dark.png">
  <img src="images/figures/state-workergeneric-light.png" alt="workerGeneric: idle goes to train on {training} and to predict on {predict}; {idle} returns. A {sample, …} in train or predict hands the batch to the backend and moves to wait with a timer armed. {loss, …} returns to train, or to fl_sync when post_train asks to synchronise; {predictRes, …} returns to predict. Stream events and federated messages can move train to fl_sync; {fl, fl_global | fl_join_ack} or a sync timeout resume training. A batch timeout returns with degraded mode on.">
</picture>

*Both backends, libtorch and ONNX Runtime, run inside this same state machine.*

The story of `worker_1` in a training phase:

- **`idle`.** Between phases. When `{training}` arrives it moves to `train` and tells its client `{stateChange}` (it does so every time it leaves `idle`).
- **`train`.** Ready for the next batch. A batch (`{sample, …}`) arrives.
- **`wait`.** The worker hands the batch to the backend through a small helper process and starts a timer. While it waits, it keeps receiving messages. Federated messages are held until the batch is done, so the model's weights are never read or replaced in the middle of a training step.
- **Back to `train`.** The loss comes back (`{loss, …}`). The worker reports it and is ready for the next batch. In a `predict` phase the same loop runs with `{predictRes, …}`.
- **`fl_sync`** (federated workers only). Every few batches the worker sends its update and waits here for the new global model, or for the server to accept it into the federation.

**When a batch arrives during `wait`**, the worker's `on_wait` policy decides what to do: `block` drops it (the default for plain workers), `buffer` keeps it and trains on it afterwards (the default for federated clients).

**When the backend is slow.** Each batch starts a timer of `workerBatchTimeoutMs` (120000 ms by default; `0` turns it off). If the timer fires, the worker adds one to `nif_timeouts` and goes back to `train` or `predict` in **degraded mode**: it drops new batches (counted as `batches_dropped_degraded`) until the late result finally arrives. That result is counted in `late_nif_results`, discarded, and ends degraded mode. Degraded mode is a flag on the worker, not a separate state. If your statistics show `nif_timeouts`, the backend is too slow for the source's frequency; lower the frequency or use a smaller model.

**In `fl_sync`**, a phase change (`{idle}`, `{predict}`) waits until the model has arrived, and a repeated `{training}` is ignored.

In the code: [workerGeneric.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/Bridge/onnWorkers/workerGeneric.erl). More about workers: [Workers](Generic-Worker).

---

## Federated learning: server and client

In federated learning, workers take turns training on their own data and sharing what they learned through a server worker (in the examples, `fed_server`). Two machines tell the story: the server's, and each client's.

### The federated server

The server works in **rounds**. A round opens, the clients send their updates, the server blends them into a new global model, sends it back, and opens the next round.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-nerlfedserver-dark.png">
  <img src="images/figures/state-nerlfedserver-light.png" alt="nerlFedServer: registering goes to collecting on {fl, fl_join} (round opened). collecting loops on fl_update and fl_leave and on the deadline; phase_end or no active clients returns to registering. Aggregators only: joining_parent retries the join until the parent's fl_join_ack, awaiting_parent waits for the parent's fl_global or its timeout.">
</picture>

*The server collects updates for a round, aggregates them, broadcasts the new model and opens the next round.*

The story of `fed_server`:

- **`registering`.** No round is open yet. The first allowed `fl_join` from a client opens round 1.
- **`collecting`.** Round R is open. The server records each `fl_update` (or `fl_leave` from a client that is finished). When every member of the round has reported, it aggregates, broadcasts `fl_global` and opens round R+1. When the phase ends, or no client is active any more, it goes back to `registering`.

Aggregators in a hierarchy are servers with a parent of their own, so they have two extra states:

- **`joining_parent`.** The aggregator keeps asking its parent to let it join, until the parent answers.
- **`awaiting_parent`.** The aggregator's blended update went up; it waits for the parent's global model.

**Slow devices do not hold everyone back.** At the round's **deadline** (`deadline_ms`, 30000 ms by default), the round closes anyway if at least `min_clients` updates arrived. Otherwise the round is skipped and the current model is sent again. A member that misses three rounds in a row is dropped from the cohort until it reports again.

**Buffered mode uses the same states (1.7.4).** With `round.mode: "buffered"` there is no cohort and nobody waits. In `collecting` the server keeps one open buffer; every accepted `fl_update` may close it, when it holds updates of `buffer_size` different clients (`buffer_full`) or when every active client sent its final update (`complete`). The deadline closes it with at least `min_clients` clients or a final update. The new model goes to the clients whose updates were aggregated; the others keep training. See [Federated Learning, Explained](Federated-Learning-Explained#nobody-waits-buffered-aggregation).

### The federated client

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-federated-client-dark.png">
  <img src="images/figures/state-federated-client-light.png" alt="Federated client protocol: not joined goes to awaiting join on start_stream (fl_join), then to training on fl_join_ack. Every local_steps batches it sends fl_update and waits in awaiting global until fl_global or the sync timeout, then trains again. The join is retried every 2 seconds.">
</picture>

*The client's protocol rides on the worker: "awaiting" here means the worker sits in `fl_sync`.*

The story of `worker_1` as a federated client:

1. Its first stream starts, so it asks to join (`fl_join`) and waits. It asks again every 2 seconds until the server answers `fl_join_ack`.
2. It trains `local_steps` batches on its own data.
3. It sends its update (`fl_update`) and waits for the global model.
4. The global model arrives (`fl_global`); it continues from there. Back to step 2.

If the global model never comes, a sync timeout (`max(60 s, 3 × deadline_ms)`) lets the worker continue training on its own, so a lost message never freezes it. After its last stream it sends a final update and, with `final_sync` on, waits for the global model of that round; if the phase ends first, it says goodbye with `fl_leave`. In buffered mode the client never waits between updates, only for its join and its final update.

In the code: [nerlFedServer.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/Bridge/Federated/nerlFedServer.erl), [workerFederatedClient.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/Bridge/onnWorkers/workerFederatedClient.erl). The ideas behind rounds are on [Federated Learning, Explained](Federated-Learning-Explained).

---

## Links: health and failover

Every link between two entities has a sender process that watches it. Most of the time the link is simply up. This section tells what happens when it is not.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-nerllinksender-dark.png">
  <img src="images/figures/state-nerllinksender-light.png" alt="Link health: up loops on hard failures below failThreshold. failThreshold hard failures go to down when failover is off (any HTTP answer brings it back up), or to draining when failover is on with the frame wire. draining goes to shim (frames detoured) when no requests are in flight. With revert auto, a probe is sent every holdDownMs; a failed probe is re-armed; a successful probe and quiet queues for revertQuietMs return to up.">
</picture>

*Every link sender watches its own link and, on routers with failover, detours traffic around a dead one.*

Say the cable between `router_1` and `router_2` is pulled in the middle of training. The sender on `router_1` goes through these states:

- **`up`.** The link works. Each hard failure (the connection fails, drops or a send fails) is counted; any answer from the peer resets the count to zero.
- **`down`** (failover off). After `failThreshold` failures in a row (3 by default), the link is marked down. It comes back up as soon as the peer answers again.
- **`draining`** (failover on). The router lets the requests already on their way finish first.
- **`shim`.** Now every held, queued and new frame for that link goes to a precomputed **loop-free alternate**: a neighbour, here `router_4`, whose paths to the destination never come back through `router_1`. Training continues on the detour.
- **`probe`** (only with `revert: "auto"`). Every `holdDownMs` (5000 ms by default), the router sends a test request on the old link. When it succeeds and the detour queues have been quiet for `revertQuietMs`, the link is `up` again and traffic returns.

With `revert: "never"` (the default) the detour stays until the next deployment. Detours need the frame wire (the default) and `"failover": true` on the router. More on [Router Policies](Router-Policies#failover-and-link-outages).

In the code: [nerlLinkSender.erl](https://github.com/leondavi/NErlNet/blob/master/src_erl/NerlnetApp/src/nerlLinkSender.erl).

---

## Next steps

- [Nerlnet App Flow](Nerlnet-App-Flow): the same flow from the API endpoint's point of view
- [Nerlnet Design](Nerlnet-Design): entities, processes and the supervision tree
- [Workers](Generic-Worker): models, backends and controllers
- [Router Policies](Router-Policies): routing, ECMP and failover
- [Troubleshooting](Troubleshooting): what to check when a phase does not finish
