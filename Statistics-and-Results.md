# Statistics and Results

Your first run just finished. The loss curves went down, a table of accuracies appeared, and now you want to know what those numbers really say. Did every worker learn? Did every batch arrive? Which link was the bottleneck?

Nerlnet measures two things for you: how well the models learned, and what the network went through while they learned. This page explains what is measured, how the numbers reach you, and how to read them from Python or NerlWorld. Come back to it whenever a result looks surprising: most surprises have a counter that explains them.

**What you will learn**

- How phase results travel back to you, and what a "partial" result means
- How to read loss curves, accuracy, confusion matrices and regression errors
- How fused predictions of a collaboration appear next to the workers
- What the communication, routing and performance statistics tell you
- Where Nerlnet saves files

---

## The short version

```python
train_stats, prediction_stats = api.run_all_experiment_phases()

train_stats.get_loss_ts(plot=True)                                   # did the loss go down?
_, cm = prediction_stats.get_confusion_matrices(plot=True)          # what did each worker predict?
prediction_stats.get_accuracy_per_worker(cm)                         # share of correctly classified samples per worker
prediction_stats.get_missed_batches()                                # did every batch arrive?
train_stats.get_link_stats()                                         # what happened on each link?
```

Each call is explained below. You do not need Python to read them: in NerlWorld, the same numbers appear on the **Results** step (Overview, Training, Prediction, Communication and Federated tabs).

**What you'll see after a first run of the single-machine example:** one falling loss curve per worker (`worker_1` to `worker_4`), an accuracy of about 91.5 % to 93 % for each worker (the example README lists the measured values), and no missed batches. `worker_3` and `worker_4` show identical results, because they start from the same weights and receive the same batches.

## How results travel

Every worker sends its results (a loss value per training batch, a prediction per prediction batch) to the main server, which passes them on to the API endpoint, where your script or NerlWorld collects them. After the phase, the API endpoint also asks every entity for its counters.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/statistics-and-results-1-dark.png">
  <img src="images/figures/statistics-and-results-1-light.png" alt="During the phase: workers to clients to mainServer to the API endpoint as NRES chunks, into a Stats object per phase. After the phase: the API endpoint requests statistics and mainServer returns the counters of every entity and link.">
</picture>

*How results and statistics reach you.*

<details>
<summary><b>Details: NRES chunks, phase tags and partial results</b></summary>

- **Phase results** are collected by the main server. Each record is keyed by worker, source, batch id, batch timestamp, compute time and wire type.
- They reach the API endpoint as **NRES v1** chunks, a compact binary format. A chunk is flushed every `results.chunkBytes` bytes (default 4 MiB) or every `results.flushIntervalMs` (default 2 s), and the last chunk is sent right before the "phase done" acknowledgement. Each phase run carries a tag chosen by the `ApiServer`, so chunks from an earlier run are never mixed in. Older main servers send one JSON message instead; the format is negotiated every phase (`nerlnetSettings.results.format`: `auto`, `json`, `nres1`).
- **Communication statistics** are requested by the `ApiServer` after each phase: every entity reports its counters through the routers to the main server, which forwards them.
- **Delivery.** Since 1.7.4 the main server retries every ack and results chunk for up to 15 s, so an `ApiServer` that restarts or is briefly unreachable loses nothing; retries carry the same sequence number, and duplicates are dropped. Results chunks also decode about 3x faster, and phase results take about 60 % less memory.
- **Partial results.** If a results chunk never arrives, the phase is still processed with what was received. The `Stats` object is flagged (`stats.results_partial`, with the chunk numbers in `stats.missing_results_chunks`) and the missing batches are counted as missed. NerlWorld shows such runs as partial.

</details>

## Getting a Stats object

You get one `Stats` object per phase. Most methods work on either phase; loss methods need a training phase and prediction metrics need a prediction phase.

```python
all_stats = api.run_all_experiment_phases()       # one Stats per phase, in phase order
train_stats, prediction_stats = all_stats
train_stats.get_name(), train_stats.get_phase()   # ('training_phase', 'training')
```

If you step through phases yourself with `run_current_experiment_phase()`, call `api.get_experiment_flow(name).generate_stats()`. See [Python API](Python-API).

## Model metrics

### Training loss

The loss curve is the first thing to look at: a curve that goes down means the worker is learning.

```python
loss_df = train_stats.get_loss_ts(plot=True, smoothing=True)   # DataFrame: one column per worker, one row per batch
train_stats.get_min_loss()                                     # lowest loss of each worker
```

- Each value is the loss the backend reports for one received batch: with the defaults (`batch_size` 0, `epochs` 1) the mean loss of the batch; with mini-batches or several local epochs, the loss of the last mini-batch in the last epoch.
- `smoothing=True` returns and plots a rolling mean (window `smoothing_window`, default 5 batches). The raw values stay in `train_stats.loss_ts_pd`.
- Workers with fewer batches are padded with NaN. A non-finite loss is reported as `nan` and counted in the worker's `nan_loss_count`.
- Loss curves work for classification and regression experiments alike.

### Accuracy and confusion matrices (classification)

For a classification experiment (`experimentType: "classification"`), start with the accuracy of each worker, then look at the confusion matrices to see which classes it mixes up.

```python
cm_by_source, cm_by_worker = prediction_stats.get_confusion_matrices(plot=True)
prediction_stats.get_accuracy_per_worker(cm_by_worker)               # {worker: share of correctly classified samples}
perf = prediction_stats.get_model_performence_stats(cm_by_worker, show=True, saveToFile=True)
```

**Accuracy means the share of samples a worker classified correctly.** If `worker_1` saw 1,000 prediction samples and got 940 right, its accuracy is 0.94. This is the number in the experiment summary (Min. and Avg. Accuracy over the workers) and in NerlWorld. It matches scikit-learn's `accuracy_score`.

**Reading your first confusion matrix.** A confusion matrix answers "when the true class was X, what did the worker say?". Nerlnet gives you one small matrix per class, one class against all the others:

```
                predicted: not class 2   predicted: class 2
true: not 2           TN = 650               FP = 20
true: class 2         FN = 40                TP = 290
```

Read it row by row. Of the 330 samples that really were class 2, the worker found 290 (TP) and missed 40 (FN). It also wrongly called 20 other samples class 2 (FP). If one class has many FN, the worker struggles to recognise it; if it has many FP, the worker over-uses it. These four numbers feed precision, recall and F1 below. (The numbers in this sketch are made up for illustration.)

`get_confusion_matrices()` returns one-vs-rest matrices (`[[TN, FP], [FN, TP]]` for "this class" against "every other class"), keyed by (source, worker, class) and by (worker, class). `get_model_performence_stats()` turns the per-worker matrices into a table with TN, FP, FN, TP, Accuracy, Balanced Accuracy, Precision, Recall, True Negative Rate, Informedness and F1 for each worker and class.

> The **Accuracy** column of `get_model_performence_stats()` is per class, one against the rest. It is always high when there are many classes (a worker that never predicts class 7 is still "right" about class 7 for most samples), so the mean of that column overstates the real accuracy. Use `get_accuracy_per_worker()` for the overall number.

<details>
<summary><b>How labels and predictions are turned into classes</b></summary>

These rules match scikit-learn and were checked against it in 1.7.2.

| Your data | How the true class is read | How the predicted class is read |
|---|---|---|
| One label column, one model output (binary) | positive when the label is above 0.5 | positive when the output is above `threshold` (default 0.5; pass `threshold=0.0` for models that output logits, for example trained with `bce_logits`) |
| One label column, K > 1 outputs | the label is the class index 0..K-1 (classes are named "0".."K-1") | arg max of the outputs |
| One-hot label columns | arg max of the labels | arg max of the outputs |

- A label row with no class (all values equal, for example all zeros) is left out. It is no longer counted as class 0.
- A prediction whose values are all NaN predicts no class, so it counts as wrong instead of failing the computation.
- On a tie, every tied class is predicted; a sample whose tied predictions include its class counts as correct.
- Balanced accuracy of a class that never appears in the labels follows the scikit-learn convention.
- Multi-label (multi-hot) targets are scored as single label (arg max).

</details>

### Regression errors

For a regression experiment, use the error metrics instead of confusion matrices:

```python
prediction_stats.get_predict_regression_stats(plot=True)
```

You get one row per worker with `Samples`, `NaN Predictions`, `MSE`, `RMSE`, `MAE` and `R2` (computed with scikit-learn; several label columns are averaged uniformly). Samples whose prediction contains a NaN are counted in `NaN Predictions` and left out of the errors. Lower MSE, RMSE and MAE are better; R2 close to 1 means the predictions follow the labels closely.

### Fused predictions of a collaboration

In a **fusion** collaboration, a fuser worker combines the predictions of several member workers. Nerlnet reports the fuser like any other worker: it appears in `get_confusion_matrices()`, `get_accuracy_per_worker()`, `get_model_performence_stats()`, `get_predict_regression_stats()` and in NerlWorld, next to the members. That makes the gain of fusion easy to see. In the tiles example, each tile member classifies about half of the samples correctly and the fuser classifies all of them. See [Image Tiles and Fusion](Image-Tiles-and-Fusion).

<details>
<summary><b>Legacy offline tiles (distributedSystemType 7)</b></summary>

Configurations that still use `distributedSystemType: "7"` combine the tiles' predictions offline, after the phase:

```python
tiles_stats = api.get_experiment_flow(name).generate_stats_tiles()
tiles_stats.get_confusion_matrices_tiles()        # hard voting: a strict majority of the token's workers
tiles_stats.get_confusion_matrices_tiles_new()    # soft voting: arg max of the summed predictions
```

In 1.7.2 these statistics no longer count samples twice when a token has several streams, no longer depend on the `s<tile>_<stream>` source naming (descriptive names are grouped correctly; pass `source_groups={source: stream}` to either method to set streams explicitly; both also take a `threshold` for single-output models), keep the batches after a missing one, and plot a single token. The runtime tiles path above is the recommended replacement.

</details>

### Did every batch arrive?

When accuracy looks wrong, check delivery before you blame the model. A worker that never received half its batches cannot learn from them. Missed batches reveal drops on emulated links, full queues, flow-control timeouts or workers in degraded mode.

```python
prediction_stats.get_recieved_batches()     # {"phase:<phase>,<source>-><worker>": [batch ids]}
prediction_stats.get_missed_batches()       # batches a worker should have received but did not (not computed for random-policy sources)
prediction_stats.plot_batches_status(plot=True)
```

## Communication statistics

Every entity counts what it sends and receives. Use these numbers to answer questions like "which source sent the most?" or "did the router drop anything?". Since 1.7.2, sources, routers and the main server count bytes too (they reported 0 before).

Each method returns a dictionary keyed by entity name:

| Method | Returns |
|---|---|
| `get_communication_stats_workers()` | `{worker: {...}}` |
| `get_communication_stats_clients()` | `{client: {...}}` |
| `get_communication_stats_sources()` | `{source: {...}}` |
| `get_communication_stats_routers()` | `{router: {...}}` |
| `get_communication_stats_main_server()` | `{...}` |
| `get_total_bytes()` | bytes sent and received by clients, sources, routers and the main server, summed |
| `get_actual_frequencies_of_sources()` | `{source: batches per second achieved}` |

**Every entity** reports `messages_received`, `messages_sent`, `messages_dropped`, `bytes_received`, `bytes_sent` and `bad_messages`. A rising `bad_messages` count means an entity received messages it could not decode; since 1.7.2 entities count and drop such messages instead of stopping.

**Clients** add `batches_received`, `batches_dropped`, `batches_sent`. **Sources** add `batches_sent`, `actual_frequency`.

**Workers** report what reached them and how long their native code worked. What you usually need: `batches_received_train` against `batches_dropped_train` (did the data arrive?) and `average_time_training` (how long one batch took).

<details>
<summary><b>Reference: every worker statistic</b></summary>

| Statistic | Meaning |
|---|---|
| `batches_received_train`, `batches_received_predict` | Batches that reached the worker |
| `batches_dropped_train`, `batches_dropped_predict` | Batches dropped (worker busy with `on_wait: block`, buffer full, degraded mode) |
| `batches_sent_train`, `batches_sent_predict` | Results sent |
| `empty_batches` | Empty batches received |
| `acc_time_training`, `average_time_training`, `acc_time_prediction`, `average_time_prediction` | Native compute time in total and per batch (reported since 1.7.2; they were always 0 before) |
| `nan_loss_count` | Non-finite losses |
| `fl_bytes_sent`, `fl_bytes_received`, `fl_messages_sent`, `fl_messages_received`, `batches_buffered` | Federated-learning traffic and buffering (0 when not reported) |

</details>

The robustness counters of the worker state machine (`nif_timeouts`, `late_nif_results`, `batches_dropped_degraded`) are explained in [Workers](Generic-Worker#the-generic-worker-state-machine).

### Link statistics

A **link** is one direction between two entities, for example `source_1 -> router_1`. The sending entity measures each link, so you see one row per direction:

```python
links = train_stats.get_link_stats()     # DataFrame
links[["entity", "peer", "msgs_sent", "bytes_sent", "dropped_queue", "retries"]]
```

What you usually need: `bytes_sent` to see where the traffic went, `dropped_loss` and `dropped_queue` to find where messages were lost, and `retries` and `failed` to find unhealthy links.

<details>
<summary><b>Reference: every link column</b></summary>

| Column | Meaning |
|---|---|
| `entity`, `peer` | The link `entity -> peer` |
| `msgs_sent`, `bytes_sent` | Messages and bytes sent on the link |
| `dropped_loss` | Messages lost by link emulation (`lossPct`) |
| `dropped_queue` | Messages dropped because a queue was full |
| `failed`, `retries` | Failed requests and retries |
| `queue_max` | Longest queue seen |
| `send_us_total` | Total time spent sending, in microseconds |
| `emu_delay_us_total` | Total emulated delay added, in microseconds |
| `down`, `down_events` | Link currently down (1/0) and transitions to down |
| `dropped_head`, `dropped_stale` | Router QoS drops (`dropPolicy: "head"`, `maxQueueDelayMs`) |
| `detoured` | Items handed to a failover alternate |

</details>

Missing statistics are 0 and unknown ones become extra columns, so the same notebook works across versions.

### Routing statistics

Routers report how they forwarded traffic, so you can check that the cluster routes as you designed it:

- `get_router_stats()`: per router, the effective `policy`, `forwarded`, `no_route`, `ttl_expired`, `detours`, `detour_dropped` and `failover_coverage_pct`.
- `get_route_stats()`: messages forwarded per router, destination and next hop (on ECMP routers, or on any router with `nerlnetSettings.routing.routeStats: true`).

With equal-cost multipath (ECMP), every destination has exactly one row per router, because each destination keeps one fixed next hop. NerlWorld shows the same numbers live on its network map. See [Router Policies](Router-Policies#statistics).

## Performance statistics

Say you plan to move a worker from your laptop to a Raspberry Pi. Before you do, you want to know how much CPU and memory it needs. Each client reports how hard its Nerlnet virtual machine worked during the phase: CPU, memory and the time spent in native training and prediction.

```python
train_stats.get_performance_stats_clients()   # {client: {...}}
```

What you usually need: `time_train_active` against `time_train_total` (how much of the phase the workers spent computing) and `memory_train_peak_usage` (will this fit on a smaller device?).

<details>
<summary><b>Reference: every performance statistic</b></summary>

| Statistic | Meaning |
|---|---|
| `time_train_active`, `time_predict_active` | Microseconds the workers spent in native train / predict calls |
| `time_train_total`, `time_predict_total` | Microseconds of the phase |
| `memory_train_ema_usage`, `memory_predict_ema_usage` | Resident memory of the VM in bytes (moving average of the samples) |
| `memory_train_peak_usage`, `memory_predict_peak_usage` | Peak resident memory of the VM in the phase |
| `num_of_cores` | Logical processors of the machine |
| `cpu_train_util_per_core`, `cpu_predict_util_per_core` | VM CPU time / (phase time x cores) x 100; summed and divided by 100, it gives the number of cores the VM kept busy |
| `average_gpu_usage_train`, `average_gpu_memory_usage_predict` | Reserved (currently 0) |

</details>

Since 1.7.2 these values measure the Nerlnet VM (the Erlang process with its native threads), not the whole machine, so other programs on the device no longer inflate them. Clients that share a VM report the same values.

## Federated learning

Every round, the server of a collaboration posts a record to the API endpoint: participants, stragglers, samples, bytes up and down, update norms, strategy, mean loss, global loss and, since 1.7.4, global accuracy, how the round closed and whether it was skipped. In [buffered mode](Federated-Learning-Explained#nobody-waits-buffered-aggregation) every aggregation posts such a record. Gossip peers report every mix.

```python
train_stats.get_fl_rounds_df()                      # one row per (collaboration, round)
train_stats.get_fl_communication_cost(plot=True)    # bytes per round and cumulative
train_stats.get_fl_participation()                  # per round and worker: participated or straggler
train_stats.get_gossip_mixes_df()                   # gossip: one row per mix of a peer (1.7.4)
train_stats.get_gossip_consensus(plot=True)         # gossip: how far the peers still disagree (1.7.4)
```

<details>
<summary><b>Columns of get_fl_rounds_df()</b></summary>

collaboration, round, version, strategy, server, t_start_us, t_end_us, duration_ms, num_participants, num_stragglers, participation_rate, samples, bytes_up, bytes_down, bytes_total, mean_update_norm, max_update_norm, skipped, phase, mean_loss, global_loss, global_accuracy, client_loss, closed_by, pseudo_gradient_norm.

Buffered collaborations (1.7.4) add mode, buffer_size, buffered_updates, staleness_mean, staleness_max and dropped_stale (empty for synchronous rounds). With downlink `delta_int8` the round record also carries `downlink_full`, the number of clients that got the full model instead of the change.

</details>

**`global_loss` and `global_accuracy`.** Both come from the same forward pass: the first batch each client trains on a new global model, measured before the optimizer step, averaged by the server weighted by samples. `global_accuracy` (new in 1.7.4) is reported for classification models on libtorch and ONNX Runtime workers; a regression model, or a round where no client reported one, leaves it empty. `closed_by` says how a round ended: `complete`, `deadline` or `phase_end`, and in buffered mode also `buffer_full`.

<details>
<summary><b>Columns of get_gossip_mixes_df()</b></summary>

kind (`mix` while training, `consensus` for a round of the final consensus, `final` at the end of a peer's final consensus), step, mix, round, rounds, num_neighbours, num_mixed, mixed, silent, consensus_distance (the L2 distance between the peer's model and the average of the neighbour models it mixed; 0 means it agrees with them), agreed, leader and timeouts (final consensus), phase.

</details>

Background: [Federated Learning Explained](Federated-Learning-Explained).

## Data partitioning

To confirm that a non-IID split (`partitioning` in the experiment flow) did what you expected, plot how many samples of each class every source streamed:

```python
train_stats.get_partition_histograms_df(plot=True)   # label counts per source (stacked bars)
```

## Where files are saved

Files go to the private runtime directory: `$NERLNET_RUNTIME_DIR`, else `~/.cache/nerlnet/run` on Linux and `~/Library/Caches/nerlnet/run` on macOS.

| What | Where |
|---|---|
| Plots and tables saved with `saveToFile=True` (for example `model_perf.csv`, `regression_stats.csv`) | `results/`, one folder per experiment flow and phase |
| Source pieces of the dataset generated for a run | `temp_data/` |
| Device logs | `logs/`; the daemon log with `nerlnet run daemon logs` |

NerlWorld keeps its own record of every run in its workspace (configs as sent, a manifest, results and figures) and can compare runs and export them; see [NerlWorld](NerlWorld).

## If something looks off

- **If accuracy is much lower than you expect**, it usually means batches never reached the worker. Check `get_missed_batches()` and the `dropped_*` columns of `get_link_stats()`.
- **If the per-class Accuracy column looks great but the model is not**, you are reading one-vs-rest scores. Use `get_accuracy_per_worker()`.
- **If every prediction of a binary model counts as class 0**, the model probably outputs logits. Pass `threshold=0.0` to `get_confusion_matrices()`.
- **If a worker's accuracy is NaN**, it had no prediction samples. Check that the experiment flow sends prediction data to it.
- **If `stats.results_partial` is true**, a results chunk was lost on the way to the API endpoint. The numbers cover only what arrived.
- **If accuracy is lower than an older release reported for the same run**, that is expected: before 1.7.2 the summary averaged the one-vs-rest class accuracies, which reads higher.
- **If `average_time_training` is 0**, the device runs a release older than 1.7.2, where this counter was never filled.

## Next steps

- [Python API](Python-API): every method in context
- [Image Tiles and Fusion](Image-Tiles-and-Fusion): fused predictions explained
- [Transport Layer Explained](Transport-Layer-Explained): what links, queues and drops mean
- [Router Policies](Router-Policies): routing and its statistics
- [Quantization and Wire Precision](Quantization-and-Wire-Precision): reading bytes and accuracy together
- [NerlWorld](NerlWorld): results charts and run comparison
