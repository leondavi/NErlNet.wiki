# Statistics and Results

Nerlnet measures both the **model** and the **network**. After every phase you get the training loss of every worker, predictions you can turn into confusion matrices and accuracy, and a detailed account of the communication: messages, bytes, drops and retries for every entity and every link, plus CPU, memory and compute time of each device. This page explains what is measured, how results travel back to you, and how to read them from Python or NerlWorld.

**What you will learn**

- How phase results reach the API endpoint (NRES chunks) and what "partial" means
- The model metrics: loss curves, confusion matrices, per-class performance
- The communication statistics of workers, clients, sources, routers, the main server and links
- Performance statistics of the devices, federated-learning round records and data histograms
- Where files are saved

---

## How results travel

```mermaid
flowchart LR
  W["Workers"] -->|"loss values, predictions"| C["Clients"]
  C -->|"batched reports"| MS["Main server"]
  MS -->|"NRES chunks during the phase"| API["API endpoint<br/>(ApiServer)"]
  API -->|"statistics request after the phase"| MS
  MS -->|"statistics of every entity"| API
  API --> ST["Stats object per phase"]
```

- **Phase results** (one loss value per training batch, one prediction tensor per prediction batch) are collected by the main server. Each record is keyed by worker, source, batch id, batch timestamp, compute time and wire type.
- They reach the API endpoint as **NRES v1** chunks, a compact binary format: a chunk is flushed every `results.chunkBytes` bytes (default 4 MiB) or `results.flushIntervalMs` (default 2 s), and the last chunk is sent right before the "phase done" acknowledgement. Each phase run carries a tag chosen by the `ApiServer`, so chunks of an earlier run are never mixed in. Older main servers send one JSON message instead; the format is negotiated every phase (`nerlnetSettings.results.format`: `auto`, `json`, `nres1`).
- **Communication statistics** are requested by the `ApiServer` after each phase: every entity reports its counters through the routers to the main server, which forwards them.
- **Partial results.** If a results chunk never arrives, the phase is still processed with what was received; the `Stats` object is flagged (`stats.results_partial`), and the missing batches are counted as missed. NerlWorld shows such runs as partial.

## Getting a Stats object

```python
all_stats = api.run_all_experiment_phases()       # one Stats per phase, in phase order
train_stats, prediction_stats = all_stats
train_stats.get_name(), train_stats.get_phase()   # ('training_phase', 'training')
```

Or after `run_current_experiment_phase()`: `api.get_experiment_flow(name).generate_stats()`. See [Python API](Python-API).

## Model metrics

### Training loss

```python
loss_df = train_stats.get_loss_ts(plot=True, smoothing=True)   # DataFrame: one column per worker, one row per batch
train_stats.get_min_loss()                                     # minimum loss per worker
```

`smoothing=True` returns and plots a rolling mean (window `smoothing_window`, default 5 batches); the raw values stay in `train_stats.loss_ts_pd`. Workers with fewer batches are padded with NaN. A non-finite loss is reported as `nan` and counted in the worker's `nan_loss_count`. Loss helpers require `experimentType: "classification"`.

### Predictions

```python
cm_by_source, cm_by_worker = prediction_stats.get_confusion_matrices(normalize=False, plot=True)
perf = prediction_stats.get_model_performence_stats(cm_by_worker, show=True, saveToFile=True)
```

`get_confusion_matrices()` returns two dictionaries of one-vs-rest confusion matrices, keyed by (source, class) and by (worker, class). `get_model_performence_stats()` turns the per-worker matrices into a DataFrame with, for each worker and class: TN, FP, FN, TP, Accuracy, Balanced Accuracy, Precision, Recall, True Negative Rate, Informedness and F1.

### Batch delivery

```python
prediction_stats.get_recieved_batches()     # {"phase:<phase>,<source>-><worker>": [batch ids]}
prediction_stats.get_missed_batches()       # batches a worker should have received but did not (not computed for random-policy sources)
prediction_stats.plot_batches_status(plot=True)
```

Missed batches are the first thing to check when accuracy looks wrong: they reveal drops on emulated links, full queues, flow-control timeouts or workers in degraded mode.

## Communication statistics

Every entity counts what it sends and receives. Since **1.7.2** sources, routers and the main server also count bytes (they reported 0 before).

| Method | Returns |
|---|---|
| `get_communication_stats_workers()` | `{worker: {...}}` |
| `get_communication_stats_clients()` | `{client: {...}}` |
| `get_communication_stats_sources()` | `{source: {...}}` |
| `get_communication_stats_routers()` | `{router: {...}}` |
| `get_communication_stats_main_server()` | `{...}` |
| `get_total_bytes()` | sum of bytes sent and received by clients, sources, routers and the main server |
| `get_actual_frequencies_of_sources()` | `{source: batches per second achieved}` |

**Every entity**: `messages_received`, `messages_sent`, `messages_dropped`, `bytes_received`, `bytes_sent`, `bad_messages`.

**Clients** add `batches_received`, `batches_dropped`, `batches_sent`. **Sources** add `batches_sent`, `actual_frequency`.

**Workers**:

| Statistic | Meaning |
|---|---|
| `batches_received_train`, `batches_received_predict` | Batches that reached the worker |
| `batches_dropped_train`, `batches_dropped_predict` | Batches dropped (worker busy with `on_wait: block`, buffer full, degraded mode) |
| `batches_sent_train`, `batches_sent_predict` | Results sent |
| `empty_batches` | Empty batches received |
| `average_time_training`, `average_time_prediction`, `acc_time_training`, `acc_time_prediction` | Native compute time per batch and in total |
| `nan_loss_count` | Non-finite losses |
| `fl_bytes_sent`, `fl_bytes_received`, `fl_messages_sent`, `fl_messages_received`, `batches_buffered` | Federated-learning traffic and buffering (0 when not reported) |

The robustness counters of the worker state machine (`nif_timeouts`, `late_nif_results`, `batches_dropped_degraded`) are explained in [Workers](Generic-Worker#the-generic-worker-state-machine).

### Link statistics

The transport reports one row per directed link, measured by the sending entity:

```python
links = train_stats.get_link_stats()     # DataFrame
links[["entity", "peer", "msgs_sent", "bytes_sent", "dropped_queue", "retries"]]
```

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
| `down`, `down_events` | **New in 1.7.2.** Link currently down (1/0) and transitions to down |
| `dropped_head`, `dropped_stale` | **New in 1.7.2.** Router QoS drops (`dropPolicy: "head"`, `maxQueueDelayMs`) |
| `detoured` | **New in 1.7.2.** Items handed to a failover alternate |

Missing statistics are 0 and unknown ones become extra columns, so the same notebook works across versions.

### Routing statistics

**New in 1.7.2.** `get_router_stats()` (policy, forwarded, no_route, ttl_expired, detours, detour_dropped, failover_coverage_pct) and `get_route_stats()` (messages per entity, destination and next hop). See [Router Policies](Router-Policies#statistics).

## Performance statistics

Each client reports the performance of the Erlang VM it runs in, sampled during the phase:

```python
train_stats.get_performance_stats_clients()   # {client: {...}}
```

| Statistic | Meaning |
|---|---|
| `time_train_active`, `time_predict_active` | Microseconds the workers spent in native train / predict calls |
| `time_train_total`, `time_predict_total` | Microseconds of the phase |
| `memory_train_ema_usage`, `memory_predict_ema_usage` | Resident memory of the VM in bytes (moving average of the samples) |
| `memory_train_peak_usage`, `memory_predict_peak_usage` | Peak resident memory of the VM in the phase |
| `num_of_cores` | Logical processors of the machine |
| `cpu_train_util_per_core`, `cpu_predict_util_per_core` | VM CPU time / (phase time x cores) x 100; summed / 100 gives the number of cores the VM kept busy |
| `average_gpu_usage_train`, `average_gpu_memory_usage_predict` | Reserved (currently 0) |

**New in 1.7.2:** these values measure the Nerlnet VM (the Erlang process with its native threads) instead of the whole machine. Clients that share a VM report the same values.

## Federated learning

Every round, the server of a collaboration posts a record to the API endpoint (`/flRound`): participants, stragglers, samples, bytes up and down, update norms, strategy, mean loss and whether the round was skipped.

```python
train_stats.get_fl_rounds_df()                      # one row per (collaboration, round)
train_stats.get_fl_communication_cost(plot=True)    # bytes per round and cumulative
train_stats.get_fl_participation()                  # per round and worker: participated or straggler
```

`get_fl_rounds_df()` columns: collaboration, round, version, strategy, server, t_start_us, t_end_us, duration_ms, num_participants, num_stragglers, participation_rate, samples, bytes_up, bytes_down, bytes_total, mean_update_norm, max_update_norm, skipped, phase. Background: [Federated Learning Explained](Federated-Learning-Explained).

## Data partitioning

```python
train_stats.get_partition_histograms_df(plot=True)   # label counts per source (stacked bars)
```

Shows how many samples of each class every source streamed in the phase, useful to confirm a non-IID split (`partitioning` in the experiment flow).

## Where files are saved

| What | Where |
|---|---|
| Plots and tables saved with `saveToFile=True` (for example `model_perf.csv`) | `results/` in the private runtime directory (`$NERLNET_RUNTIME_DIR`, else `~/.cache/nerlnet/run` on Linux, `~/Library/Caches/nerlnet/run` on macOS), one folder per experiment flow and phase |
| Source pieces of the dataset generated for a run | `temp_data/` in the runtime directory |
| Device logs | `logs/` in the runtime directory; daemon log via `nerlnet run daemon logs` |

NerlWorld keeps its own record of every run in its workspace and can compare runs and export results; see [NerlWorld](NerlWorld).

## See also

- [Python API](Python-API)
- [Transport Layer Explained](Transport-Layer-Explained): what links, queues and drops mean
- [Router Policies](Router-Policies)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision): reading bytes and accuracy together
- [NerlWorld](NerlWorld): results charts and run comparison
