# Federated Learning, Explained

Federated learning (FL) lets many devices train one shared model **without sending their raw data anywhere**. Each device learns locally and only shares what it learned: model weights or the change in weights. This page explains rounds, aggregation strategies, uneven (non-IID) data, privacy and compression in everyday terms, and then maps every idea to the `collaborations` section of a Nerlnet distributed config, so you know exactly which key to turn.

**What you will learn**

- How a federated round works, step by step.
- What the aggregation strategies do (FedAvg, FedProx, FedAdam, median, Krum and friends) and when to pick each one.
- Why uneven data across devices matters, and how to reproduce it on purpose in Nerlnet.
- How Nerlnet handles slow devices, privacy and bandwidth.
- Which JSON keys control all of this, and which examples to run.

---

## The idea in one picture

Picture a chain of bakeries that wants the best possible bread recipe. Every branch bakes with its own local flour, oven and customers. Instead of sending all their customer feedback to headquarters, each branch tweaks the recipe a little, and every week sends **only its tweaked recipe** to the head baker. The head baker blends the recipes into a new master recipe and sends it back to every branch. Next week, everyone starts from the new master recipe.

- The branches are **clients** (devices with private data).
- The head baker is the **server** (it never sees the customers, only recipes).
- A week is a **round**.
- Blending recipes is **aggregation**.

```mermaid
sequenceDiagram
    participant S as Server worker
    participant A as Client w1
    participant B as Client w2
    S->>A: global model, version 1
    S->>B: global model, version 1
    Note over A,B: each client trains on its own batches for local_steps batches
    A->>S: update from w1
    B->>S: update from w2
    Note over S: aggregate, for example a weighted average
    S->>A: global model, version 2
    S->>B: global model, version 2
```

---

## How Nerlnet runs a round

In Nerlnet the server and the clients are ordinary **workers**. You declare who plays which role in the `collaborations` list of the distributed config (DC) file:

```json
"collaborations": [{
  "name": "fedA", "paradigm": "federated",
  "roles": {"server": ["ws"], "clients": ["w1", "w2", "w3", "w4"]},
  "strategy": {"name": "fedavg", "params": {}},
  "round": {"local_steps": 20, "weighting": "num_samples", "final_sync": true, "on_wait": "buffer", "buffer_batches": 64},
  "participation": {"fraction": 1.0, "min_clients": 3, "deadline_ms": 30000, "seed": 7}
}]
```

This is an excerpt of the FedAvg example `inputJsonsFiles/DistributedConfig/dc_fl_fedavg_1d_3c_4s_5w.json`. Only `name` and `roles` are required; everything else has defaults. Workers that collaborate can share one model definition with `distributedSystemType` `"0"`: the role comes from `collaborations`, not from the model.

What happens at run time:

1. **Join.** Each client joins when its first data stream arrives. The server sends every client the initial global model, so all start from the same weights.
2. **Train locally.** Every `round.local_steps` batches (default 50), a client sends its update to the server.
3. **Wait for the new model.** While a client waits, new batches keep arriving. `round.on_wait` decides what happens to them: `buffer` keeps up to `buffer_batches` and trains on them afterwards (default, no data loss), `block` drops them, `continue` keeps training and applies the global model at the next batch boundary.
4. **Aggregate.** When every sampled client has reported, the server combines the updates with the chosen strategy and sends back the new global model.
5. **Finish together.** With `round.final_sync: true` (default), a client whose data ran out sends a final update and waits for the final global model, so every member ends the phase with the same model.

How much each client counts in averaging is set by `round.weighting`: `num_samples` (clients that trained on more samples weigh more, classic FedAvg), `uniform` (everyone equal) or `label_counts` (labelled samples reported by the backend).

### Slow and missing devices

Edge devices are not equally fast, and some disappear. Waiting for the slowest one every round would stall everybody. The `participation` block handles this:

| Key | Plain meaning |
|---|---|
| `fraction` | Share of the active clients asked to report in each round (sampled deterministically from `seed`). The others keep training locally. |
| `deadline_ms` | How long the server waits for a round. `0` disables the deadline. |
| `min_clients` | If at least this many updates arrived by the deadline, the round aggregates without the stragglers. Otherwise the round is skipped and the current model is sent again, so nobody blocks. |

A cohort member that misses three rounds in a row is removed from the cohort until it reports again. The per-round record lists participants and stragglers, so you can see exactly who was late.

---

## Aggregation strategies in plain words

All strategies are set with `strategy.name` and tuned with `strategy.params`. Aggregation is computed in double precision.

| Strategy | Everyday picture | When to use it | Params (defaults) |
|---|---|---|---|
| `fedavg` | Average the recipes, giving bigger branches a bigger say. | The default; start here. | none |
| `fedprox` | FedAvg, plus a leash: each client is gently pulled back toward the global model while it trains, so it cannot drift too far on its own data. | Very uneven data or very different devices. | `mu` (0.01) |
| `fedavgm` | FedAvg with momentum at the server: keep moving in the direction of recent rounds. | Smoother progress, hierarchical setups. | `server_lr` (1.0), `momentum` (0.9) |
| `fedadam`, `fedyogi`, `fedadagrad` | The server treats the average change as a gradient and applies an adaptive optimizer to it. | When FedAvg converges slowly. | `server_lr` (0.01), `beta1` (0.9), `beta2` (0.99), `tau` (1e-3) |
| `median` | For every weight, take the middle value of all clients. One wild value cannot drag it. | Some clients may send bad updates. | none |
| `trimmed_mean` | Drop the most extreme values on both sides, average the rest. | Same, with a tunable amount of trimming. | `beta` (0.1) |
| `krum`, `multi_krum` | Choose the update (or the `m` updates) that agrees best with its nearest neighbours. | Defending against a known number `f` of malicious clients. | `f` (1), `m` (N - f) |

Robust strategies (`median`, `trimmed_mean`, `krum`, `multi_krum`) count every update once and ignore `weighting`. Krum needs more than 2f + 2 updates; otherwise the round falls back to the median and says so in the report.

**FedProx and backends.** The proximal "leash" is applied inside libtorch workers through the train parameter `fedprox_mu`, which the client sets from `strategy.params.mu`. **New in 1.7.2:** FedProx is effective in libtorch workers; before 1.7.2 libtorch workers ignored `fedprox_mu`, so FedProx behaved exactly like FedAvg. ONNX Runtime workers train with plain FedAvg (validation warns about this).

The exact update rules and paper references are in [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#aggregation-strategies).

---

## Uneven data: the non-IID problem

In textbooks, every client sees a random, representative sample of the data (IID: independent and identically distributed). On real edge devices this is rarely true. A camera at a highway sees mostly cars, one near a school sees mostly pedestrians. When clients train on skewed data, each local model pulls the global model in its own direction, and the federation learns more slowly or settles on a worse model.

Nerlnet lets you **create this skew on purpose** so you can study it. Add a `partitioning` object to the experiment flow (exp file), at the top level or inside a phase:

```json
"partitioning": {"method": "dirichlet", "alpha": 0.1, "label_columns": "auto", "seed": 7}
```

| Method | What each source receives |
|---|---|
| `contiguous` | Its own row range, as written in the experiment flow (default). |
| `iid` | A shuffled, even share. |
| `dirichlet` | Label skew drawn from a Dirichlet distribution. Small `alpha` (for example 0.1): each source sees few classes. Large `alpha`: close to IID. |
| `shards` | Rows sorted by label and cut into shards; each source gets `shards_per_source` random shards. |

Give every client its own source (one source piece per client worker) to reproduce the classical federated setting. The label histogram per source is stored with the experiment (`get_partition_histograms_df()`).

**What skew does, measured.** The `fedavg/` variant of the single-machine example (server worker `ws`, three client workers, Dirichlet partitioning) shows the effect clearly. With `alpha` 1.0, every client trains on a skewed label mix and the global model still reaches 93.2 % accuracy ([example README](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md#expected-results)). In the federated sweep documented on the [NerlWorld page of the website](https://leondavi.github.io/NErlNet/nerlworld.html#example-sweep), `alpha` 0.1 starves one client (the clients receive 96, 82 and 1 batches), most rounds run with two clients and the global model stops at 64.1 % with FedAvg (64.0 % with median). Those numbers come from one Apple Silicon Mac with CPU workers; your results will differ a little from run to run.

---

## Privacy: what FL protects and what it does not

Keeping raw data on the device is a big step, but a model update can still reveal something about the data it came from. **Differential privacy (DP)** adds carefully sized noise so that no single sample can be confidently inferred. Nerlnet offers two modes in `privacy.mode`:

- `local`: each client clips its update to a maximum size (`clip_norm`) and adds Gaussian noise (`noise_multiplier`) before sending. The server never sees a clean update.
- `central`: a trusted server clips every client update, averages them and adds noise to the new global model (DP-FedAvg).

The noise comes from a secret, cryptographically random seed on the worker that adds it, so neither the server nor a reader of the configuration can regenerate and remove it. Runs with noise are therefore not bit-reproducible.

Be aware of the limits, as documented in [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#limitations-and-roadmap):

- Nerlnet does not track a privacy budget (epsilon, delta). Compute it offline from the noise multiplier, the sampling fraction and the number of rounds.
- Secure aggregation is not implemented, and messages travel as plain HTTP inside the Nerlnet network. Run clusters on networks you trust.

---

## Bandwidth: sending less

Every round, each client sends a full model's worth of numbers, and the server sends the global model back. On slow edge links this dominates the run time. The `compression` block shrinks these messages:

- `uplink` (client to server): `none`, `float16`, `bfloat16`, `int8`, `int8_stochastic`, `delta_int8`, `topk`, `randk`.
- `downlink` (server to client): `none`, `float16`, `bfloat16` (16-bit only, so every client rebuilds the same model).
- `delta: true` sends the change from the global model instead of the full weights, which compresses much better.

For example, `"compression": {"uplink": "topk", "ratio": 0.01}` sends only the largest 1 % of the changes, about 50 times fewer bytes than float32 deltas, and keeps the rest for the next round (error feedback). The full explanation, with a table of bytes per codec, is in [Quantization and Wire Precision](Quantization-and-Wire-Precision).

---

## Beyond one server

A single server with many clients (a star) is the classic picture, but the edge often calls for other shapes. Nerlnet supports four paradigms with the same `collaborations` section:

| Paradigm | Roles | Picture |
|---|---|---|
| `federated` | `server`, `clients` | The bakery chain with one head baker. |
| `hierarchical` | `server`, `aggregators: {agg: [clients]}` | Regional managers blend their branches' recipes first; only the regional blends travel to headquarters. |
| `gossip` | `peers` | No head baker: every few batches, neighbours swap and mix recipes. |
| `fusion` | `members`, `fuser` | Every branch keeps its own recipe; at tasting time a judge combines their opinions. |

These shapes, and how to place them on real devices, are the subject of [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

---

## Watching the federation learn

Every round, the server sends a record to the API endpoint. In the Python `Stats` object:

- `get_fl_rounds_df()`: one row per round with duration, participants, stragglers, samples, bytes and update norms.
- `get_fl_communication_cost()`: bytes up and down per round, and cumulative.
- `get_fl_participation()`: who participated and who straggled, per round.
- `get_partition_histograms_df()`: the label histogram of each source.

In NerlWorld, the Results step has a **Federated** tab with rounds, participation and bytes per round (**New in 1.7.2:** it also shows the global model's accuracy from the server worker's prediction phase), and Compare overlays several runs. See [NerlWorld](NerlWorld) and [Statistics and Results](Statistics-and-Results).

---

## Coming from older Nerlnet configurations

Configurations without `collaborations` keep working: models with `distributedSystemType` 1 to 6 are converted automatically into a federated collaboration per token (named `legacy_<token>`). To migrate, set every worker model to `distributedSystemType` `"0"` and add an equivalent `collaborations` entry. The conversion table is in [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#legacy-configurations-migration).

---

## Try it yourself

| Example | What it shows |
|---|---|
| [examples/local_single_machine/fedavg](https://github.com/leondavi/NErlNet/tree/master/examples/local_single_machine/fedavg) | FedAvg with one server worker and three clients on your computer; opens directly in NerlWorld (`./NerlWorld.sh examples/local_single_machine/fedavg`). |
| `inputJsonsFiles/*/*_fl_fedavg_1d_3c_4s_5w.json` | FedAvg, one server and four clients, Dirichlet alpha 0.1, deadline and `min_clients: 3`. |
| `inputJsonsFiles/*/*_fl_hierarchical_1d_3c_4s_7w.json` | Two tiers with FedAvgM and float16 compression. |
| `inputJsonsFiles/*/*_fl_gossip_ring_1d_2c_4s_4w.json` | Four gossip peers on a ring. |
| `inputJsonsFiles/*/*_fl_fusion_1d_2c_3s_4w.json` | Three members and a soft-voting fuser. |

Ideas for experiments: change `strategy.name` from `fedavg` to `median` and compare; lower `partitioning.alpha` from 1.0 to 0.1; set `participation.fraction` to 0.5. In NerlWorld, the Variants step can override the strategy and the Dirichlet alpha per run, and (**New in 1.7.2**) run a whole sweep unattended with `nerlworld --sweep --quit-when-done <workspace>`.

## See also

- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge)
- [Distributed Machine Learning, Explained](Distributed-Machine-Learning-Explained)
- [Quantization and Wire Precision](Quantization-and-Wire-Precision)
- [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files)
- Full reference: [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md)
