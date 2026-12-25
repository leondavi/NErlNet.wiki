# Quantization and Wire Precision

Say your sensors sit at the end of a slow wireless link, or your federated updates take longer to travel than to compute. You want to send fewer bytes without hurting what the models learn. This page shows you how.

Every number that travels through a Nerlnet cluster, whether a sensor reading, a pixel or a model weight, takes up bytes on the wire. Storing numbers with less precision is called **quantization**. It can halve or quarter those bytes. We start with what precision means in everyday terms, then show the three places where Nerlnet lets you choose it, with the exact JSON keys and a measured run.

You can skip this page on your first experiments: the default (`float`, 4 bytes per value) always works. Come back when bandwidth starts to matter.

**What you will learn**

- What float32, float16, bfloat16 and 8-bit integers are, in plain words.
- How to send data batches in a compact type (`nerltensorType`).
- How workers decide what precision to compute in (`model_dtype`).
- How federated updates are compressed (`compression`).
- What a precision sweep measured on a real run, and how to choose.

---

## Precision in everyday terms

Think of a ruler. A ruler with millimetre marks measures more finely than one with only centimetre marks, but you need more digits to write each measurement down. A number format is a ruler for the computer. More bits give finer marks and a longer ruler; fewer bits give a smaller message.

Or think of a photo saved at full quality next to a compressed copy. Most of the time you cannot tell them apart, and the compressed file is much smaller. Sometimes, in fine detail, you can.

Here are the formats Nerlnet can put on the wire, and what each one is like:

| Format | Bytes per value | Everyday picture | Good to know |
|---|---|---|---|
| `float` (float32, FP32) | 4 | The full-quality original | Nerlnet's default |
| `float16` (FP16) | 2 | Fine marks, short ruler | About three significant decimal digits; largest value about 65,504, so very large numbers overflow |
| `bfloat16` (BF16) | 2 | Coarse marks, long ruler | Same range as float32 but fewer significant digits (about two to three) |
| `uint8` / `int8` | 1 | Whole numbers only: 0 to 255, or -128 to 127 | Natural for pixels and already-quantized sensors |

Why does this work for machine learning? Small rounding errors in a network's **inputs** are usually harmless: the network learns patterns, not the fifth decimal place. The precision of the **model's own arithmetic** is more delicate. That is why Nerlnet keeps the two choices separate.

### What float16 saves, on one batch

Take one training batch from the single-machine example: 50 rows, each with 5 features and 3 labels. That is 400 numbers.

- As `float`, the data part of the batch is 1,600 bytes.
- As `float16`, it is 800 bytes.
- As `uint8`, it would be 400 bytes (only sensible if the values are whole numbers).

A small header with the batch's dimensions comes on top. Multiply by every batch of a phase and every link it crosses, and you see why halving each value adds up.

---

## Where Nerlnet lets you choose precision

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/quantization-and-wire-precision-1-dark.png">
  <img src="images/figures/quantization-and-wire-precision-1-light.png" alt="Source to worker carries data batches (choice 1, nerltensorType); the worker computes in model_dtype (choice 2); worker and server worker exchange updates and global models encoded by compression (choice 3).">
</picture>

*Three precision choices, each set on its own.*

1. **Data on the wire**: the type a source uses for each batch (`nerltensorType` in the experiment flow).
2. **Model compute**: the precision a worker trains and predicts in (`model_dtype` in the worker's train parameters).
3. **Federated updates**: how model weights or their changes are encoded between collaborating workers (`compression` in a collaboration).

You can change one without touching the others. A common first step is to change only the first.

---

## 1. Data batches: `nerltensorType`

Batches travel as **NerlTensors**, Nerlnet's compact binary tensor format (see the [Glossary](Glossary)). Each source piece of an experiment flow (the exp file) picks its own wire type:

```json
"sourcePieces": [{
  "sourceName": "s1",
  "startingSample": "0",
  "numOfBatches": "200",
  "workers": "w1,w2,w3,w4",
  "nerltensorType": "float16"
}]
```

This excerpt comes from [examples/torch/s1_w4_spec_fp16](https://github.com/leondavi/NErlNet/blob/master/examples/torch/s1_w4_spec_fp16/README.md), which streams its batches as float16: half the float32 bytes on the wire.

**What happens to your numbers.** The source reads float32 values and converts each batch just before sending it:

- To `float16` and `bfloat16`, every value is rounded to the nearest representable value (ties to even).
- To the integer types, values are rounded half to even and **saturated**: a value below 0 becomes 0 for `uint8`, a value above 255 becomes 255.

The source does not rescale. So the 8-bit types only make sense when your dataset already holds whole numbers, such as raw pixels from 0 to 255. On the worker, `input_scale` (for example `"1/255"`) multiplies integer inputs back into a useful range. Labels are never scaled.

Live sensors work the same way: a sensor that produces FP32 can be transmitted as float16. See [Sensors and Data Sources](Sensors-and-Data-Sources).

<details>
<summary><b>Reference: wire types and byte layouts</b></summary>

| Wire type | Bytes per value | Layout |
|---|---|---|
| `float`, `double`, `int32`, `int16` | 4, 8, 4, 2 | Legacy layout: three dimension values stored in the element type, then the data |
| `float16`, `bfloat16`, `uint8`, `int8` | 2, 2, 1, 1 | Compact layout: three dimensions as 32-bit unsigned integers (a 16-bit float cannot hold a dimension like 224 x 224 x 3 exactly), then the data |

All layouts are little endian. Details are in [src_cpp/nerltensor/NerlTensorCodec.h](https://github.com/leondavi/NErlNet/blob/master/src_cpp/nerltensor/NerlTensorCodec.h) and on the [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation) page.

</details>

---

## 2. Model compute: `model_dtype`

The wire type says how data **travels**. `model_dtype`, a worker train parameter, says what the model **computes** in. Most people leave it at `auto`.

**libtorch workers** ([src_cpp/torchBridge/Readme.md](https://github.com/leondavi/NErlNet/blob/master/src_cpp/torchBridge/Readme.md#quantized-inputs)):

| `model_dtype` | Model parameters |
|---|---|
| `auto` (default) | float32 on CPU; on CUDA or Apple MPS the model switches to half precision when the batches are float16 or bfloat16 |
| `match_input` | Follows the batches: float16 or bfloat16 batches put the model in that type, any other type gives float32 |
| `float32`, `float16`, `bfloat16` | Fixed; batches are converted to it |

Why does `auto` keep float32 on a CPU? On CPUs, float32 arithmetic is usually as fast as float16, so float16 there mainly saves bandwidth and memory, not time.

Nerlnet adds a few safety rails for half precision: losses are always computed in float32, Adam's epsilon is raised to at least 1e-4 for float16 models, and a precision switch moves the model and resets the optimizer state (logged once).

**ONNX Runtime workers** ([src_cpp/onnxBridge/README.md](https://github.com/leondavi/NErlNet/blob/master/src_cpp/onnxBridge/README.md#quantized-inputs)) accept `auto`, `float32`, `float16` and `match_input`. `float16` runs a separate float16 model file (`onnx_fp16_path`, created with `export_torch_to_onnx.py --fp16`). `match_input` runs the float16 model for float16 or bfloat16 batches and the float32 model otherwise. When batch and model types already match, the batch is fed without an extra copy.

**Predictions.** `output_type` sets the NerlTensor type of predictions, for example `float16` to halve the size of the results sent back to the main server.

How the pieces combine in practice:

| Combination | What happens |
|---|---|
| float16 batches, float32 model | Half the bytes on the wire, full-precision compute: inputs are converted on arrival |
| float16 batches, `match_input` | Half the bytes and half-precision compute, end to end |
| uint8 batches with `input_scale` | A quarter of the float32 bytes for integer data such as images |

**If something looks off:** `nan` losses with float16 batches usually mean the model's arithmetic overflowed. Try `model_dtype: float32` first, then a lower learning rate or gradient clipping.

---

## 3. Federated updates: `compression`

In a collaboration, clients send model updates and the server sends global models back. A model is much larger than a batch, so this traffic often dominates. Each collaboration has a `compression` block ([docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#privacy-and-compression)).

**What you usually need:**

```json
"compression": {"uplink": "float16", "delta": true}
```

- `uplink` is what clients send to the server. `float16` halves it.
- `delta: true` sends the *change* ("new weights minus global weights") instead of the full weights. Changes are small numbers, so they survive coarse formats much better. It is needed for meaningful int8.
- `downlink` (server to clients) supports `none`, `float16`, `bfloat16` and, since 1.7.4, `delta_int8`. Every option leaves all clients with exactly the same model (see [the downlink table](#reference-downlink-codecs) below).

For much smaller updates, `int8_stochastic` or `topk` go further. `"compression": {"uplink": "topk", "ratio": 0.01}` sends 1 % of the coordinates, about 50 times fewer bytes than float32 deltas. `topk` and `randk` keep what they did not send and add it to the next update (**error feedback**, on by default), so every change is eventually transmitted.

Bytes per round are reported as `bytes_up` and `bytes_down` (`Stats.get_fl_communication_cost()`), so you can measure the saving. Workers accept weights in any floating type (`float`, `double`, `float16`, `bfloat16`), so a float16 global model loads directly.

<details>
<summary><b>Reference: every uplink codec</b></summary>

| `uplink` codec | What is sent | Bytes for n weights | Notes |
|---|---|---|---|
| `none` | float32 weights or delta | 4n | |
| `float16`, `bfloat16` | 16-bit weights or delta | 2n | |
| `int8` | 8-bit values in chunks of 256, one float32 scale per chunk | about n | Round to nearest; combine with `delta: true` |
| `int8_stochastic` | Same format as `int8` | about n | Unbiased random rounding: client errors average out at the server |
| `delta_int8` | 8-bit change from the global model | about n | Always a delta |
| `topk` | The `ratio` x n largest changes | 8 x ratio x n | Index plus float32 value per kept coordinate |
| `randk` | `ratio` x n randomly chosen changes | 8 x ratio x n | Seeded, reproducible |

`delta_int8`, `topk` and `randk` need a global model to refer to, so they are rejected for gossip collaborations.

</details>

### Reference: downlink codecs

| `downlink` codec | What is sent | Bytes for n weights | Notes |
|---|---|---|---|
| `none` | float32 global model | 4n | Default |
| `float16`, `bfloat16` | 16-bit global model | 2n | Every client gets the same rounded model |
| `delta_int8` | 8-bit change of the global model since the version the client holds | about n | **New in 1.7.4.** Clients hold the server's model bit for bit |

**How `delta_int8` stays exact.** The server keeps the model every in-sync client holds. When a round produces a new global model, it sends the int8 change and applies the same reconstruction to its own copy, so server and clients stay identical. What the int8 step could not deliver is kept on the server and sent with the next change (error feedback), so the model never drifts more than one quantization step from the aggregated one. A change is only sent to a client that holds the version it applies to; a client that joined late, rejoined or missed a model gets the full float32 model instead, and the round record counts those in `downlink_full`. Hierarchical aggregators re-encode the changes for their own children. Devices older than 1.7.4 cannot decode downlink deltas, so run the same release everywhere.

`"compression": {"uplink": "delta_int8", "downlink": "delta_int8"}` sends int8 changes in both directions, about 4x fewer bytes than float32 models each way. In the FedAvg example the downlink carried 3.9x fewer bytes with the same loss curve. Downlink `delta_int8` also works with [buffered aggregation](Federated-Learning-Explained#nobody-waits-buffered-aggregation): a client holding the previous version gets the change, a client several versions behind the full model.

---

## A measured example: FP32 versus FP16 versus BF16

Does any of this cost accuracy? Here is one real answer. The [NerlWorld page of the website](https://leondavi.github.io/NErlNet/nerlworld.html#example-sweep) documents a precision sweep of [examples/local_single_machine](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md): 4 workers, 9,000 training rows, 3,000 held-out rows, **float32 compute** (compact inputs converted on arrival), on an Apple Silicon Mac with CPU workers.

Accuracy here is the share of correctly classified prediction samples. Look at the last column first: that is what the network had to carry.

| Wire type | Run | Phases | Loss first to last | Accuracy | Macro F1 | Received by clients (training) |
|---|---|---|---|---|---|---|
| FP32 | 6.4 s | 4.05 s | 0.92 to 0.23 | 92.09 % | 0.921 | 417 kB |
| FP16 | 6.0 s | 4.07 s | 0.92 to 0.23 | 92.08 % | 0.921 | 226 kB |
| BF16 | 6.0 s | 4.06 s | 0.92 to 0.23 | 92.11 % | 0.921 | 226 kB |

FP16 and BF16 almost halve what the clients receive, while accuracy stays within 0.03 points of FP32. The run time barely changes here, because a network inside one machine is rarely the bottleneck. On a slow edge link, halving the bytes matters much more. You can feel the difference on one computer by emulating a slow link with `linksProperties` (see [Transport Layer Explained](Transport-Layer-Explained#rehearsing-bad-networks-link-emulation)).

---

## Choosing a precision

Start from your situation:

| Situation | Suggested setting |
|---|---|
| First run, or debugging | Keep `float` everywhere |
| Slow links, sensor or tabular data | `nerltensorType: "float16"` or `"bfloat16"`, model in float32 |
| GPU workers (CUDA or MPS) | float16 batches with `model_dtype: auto` or `match_input` for half-precision compute |
| Values with a very large range | Prefer `bfloat16` over `float16` (float16 overflows above about 65,504) |
| Images or integer sensor data | `uint8` batches with `input_scale` on the worker |
| Large models in a federation | `compression.uplink: "float16"` with `delta: true`; for much smaller updates, `int8_stochastic` or `topk` |
| Unstable training (`nan` losses) | Go back to float32 compute first, then bring back compact types one at a time |

Whatever you choose, compare against a float32 baseline. In NerlWorld that is one sweep.

---

## Precision in the apps

- **NerlWorld**, Variants step: *Wire type for all pieces* (FP32, FP16, BF16, UINT8, INT8, INT16, INT32 or FP64), per-piece overrides and *Model dtype*, with the estimated wire volume and its reduction. Tick several wire types to run a sweep; Compare then shows accuracy, bytes on the wire and duration side by side. To run a saved sweep unattended: `nerlworld --sweep --quit-when-done <workspace>`. See [NerlWorld](NerlWorld).
- **NerlDesigner**: the precision settings of each worker, including ONNX float16 model files. See [NerlDesigner](NerlDesigner).

---

## Try it yourself

1. Open `examples/local_single_machine` in NerlWorld (`nerlnet world examples/local_single_machine`).
2. On the Variants step, tick FP32, FP16 and BF16 as wire types, then run the sweep.
3. **What you'll see:** three runs on the Runs step. On Compare, accuracy stays almost the same while the bytes received by the clients drop by about half for FP16 and BF16.

More examples to read or run:

| Example | What it shows |
|---|---|
| [examples/torch/s1_w4_spec_fp16](https://github.com/leondavi/NErlNet/blob/master/examples/torch/s1_w4_spec_fp16/README.md) | float16 batches with `model_dtype: match_input` on libtorch workers |
| [examples/onnx/s1_w4_synthetic](https://github.com/leondavi/NErlNet/blob/master/examples/onnx/s1_w4_synthetic/README.md) | ONNX Runtime workers on float16 batches: `w1`, `w2` compute with the float32 model, `w3`, `w4` (`match_input` with `onnx_fp16_path`) switch to the float16 model |
| `inputJsonsFiles/*/*_fl_hierarchical_1d_3c_4s_7w.json` | float16 delta uplink and float16 downlink in a federation |

## Next steps

- [Transport Layer Explained](Transport-Layer-Explained): what happens to the bytes on the way
- [Federated Learning Explained](Federated-Learning-Explained): why updates dominate the traffic
- [Workers](Generic-Worker#precision-and-quantized-batches): `model_dtype` and `input_scale`
- [Statistics and Results](Statistics-and-Results): read bytes and accuracy together
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): `nerltensorType` and `compression`
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation): the quantization kernels
