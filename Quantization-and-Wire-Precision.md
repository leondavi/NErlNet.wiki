# Quantization and Wire Precision

Every number that travels through a Nerlnet cluster, whether a sensor reading, a pixel or a model weight, takes up bytes on the wire. Storing numbers with less precision (**quantization**) can halve or quarter those bytes, which matters on slow edge links. This page explains number precision in plain terms, then shows the three places where Nerlnet lets you choose it (data batches, model compute and federated updates), with the exact JSON keys and a measured example.

**What you will learn**

- What float32, float16, bfloat16 and 8-bit integers are, in everyday terms.
- How to send data batches in a compact type (`nerltensorType`).
- How workers decide what precision to compute in (`model_dtype`).
- How federated updates are compressed (`compression`).
- What a precision sweep measured on a real run, and how to choose.

---

## Precision in everyday terms

Think of a ruler. A ruler with millimetre marks measures more finely than one with only centimetre marks, but you need more digits to write down each measurement. A number format is a ruler for the computer: more bits give finer marks and a longer ruler, fewer bits give a smaller message.

Another way to see it: a photo saved at full quality versus a compressed one. Most of the time you cannot tell the difference, and the file is much smaller. Sometimes, in fine detail, you can.

| Format | Bytes per value | Everyday picture | Good to know |
|---|---|---|---|
| `float` (float32, FP32) | 4 | The full-quality original | Nerlnet's default |
| `float16` (FP16) | 2 | Fine marks, short ruler | About three significant decimal digits; largest value about 65,504, so very large numbers overflow |
| `bfloat16` (BF16) | 2 | Coarse marks, long ruler | Same range as float32 but fewer significant digits (about two to three) |
| `uint8` / `int8` | 1 | Whole numbers only: 0 to 255, or -128 to 127 | Natural for pixels and already-quantized sensors |

For training neural networks, small rounding errors in the **inputs** are usually harmless: the network learns patterns, not the fifth decimal place. Precision of the **model's own arithmetic** is more delicate, which is why Nerlnet keeps the two choices separate.

---

## Where Nerlnet lets you choose precision

```mermaid
flowchart LR
    SRC["Source<br/>nerltensorType"] -->|"data batches"| W["Worker<br/>model_dtype"]
    W -->|"FL update, uplink"| SRV["Server worker"]
    SRV -->|"global model, downlink"| W
```

1. **Data on the wire**: the type a source uses for each batch (`nerltensorType` in the experiment flow).
2. **Model compute**: the precision a worker trains and predicts in (`model_dtype` in the worker's train parameters).
3. **Federated updates**: how model weights or deltas are encoded between collaborating workers (`compression` in a collaboration).

---

## 1. Data batches: `nerltensorType`

Batches travel as **NerlTensors**, Nerlnet's binary tensor format. Each source piece of an experiment flow (exp file) can pick its wire type:

```json
"sourcePieces": [{
  "sourceName": "s1",
  "startingSample": "0",
  "numOfBatches": "200",
  "workers": "w1,w2,w3,w4",
  "nerltensorType": "float16"
}]
```

This excerpt is from [examples/torch/s1_w4_spec_fp16](https://github.com/leondavi/NErlNet/blob/master/examples/torch/s1_w4_spec_fp16/README.md), which streams batches as float16, half the float32 bytes on the wire.

| Wire type | Bytes per value | Layout |
|---|---|---|
| `float`, `double`, `int32`, `int16` | 4, 8, 4, 2 | Legacy layout: three dimension values stored in the element type, then the data |
| `float16`, `bfloat16`, `uint8`, `int8` | 2, 2, 1, 1 | Compact layout: three dimensions as 32-bit unsigned integers (a 16-bit float cannot hold a dimension like 224 x 224 x 3 exactly), then the data |

All layouts are little endian. Details are in [src_cpp/nerltensor/NerlTensorCodec.h](https://github.com/leondavi/NErlNet/blob/master/src_cpp/nerltensor/NerlTensorCodec.h) and on the [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation) page.

**How the conversion works.** The source reads float32 values and converts each batch before sending. Conversion to float16 and bfloat16 rounds to the nearest representable value (ties to even). Conversion to integer types rounds half to even and **saturates** (a value below 0 becomes 0 for `uint8`). The source does not rescale, so the 8-bit types make sense only when the dataset already holds integers, such as raw pixels from 0 to 255. On the worker, `input_scale` (for example `"1/255"`) multiplies integer inputs back into a useful range; labels are not scaled.

Live sensors can do the same: a sensor that produces FP32 can be transmitted as float16. See [Sensors and Data Sources](Sensors-and-Data-Sources).

---

## 2. Model compute: `model_dtype`

The wire type says how data **travels**. `model_dtype`, a worker train parameter, says what the model **computes** in.

**libtorch workers** ([src_cpp/torchBridge/Readme.md](https://github.com/leondavi/NErlNet/blob/master/src_cpp/torchBridge/Readme.md#quantized-inputs)):

| `model_dtype` | Model parameters |
|---|---|
| `auto` (default) | float32 on CPU; on CUDA or Apple MPS the model switches to half precision when the batches are float16 or bfloat16 |
| `match_input` | Follows the batches: float16 or bfloat16 batches put the model in that type, any other type gives float32 |
| `float32`, `float16`, `bfloat16` | Fixed; batches are converted to it |

Safety rails: losses are always computed in float32, Adam's epsilon is raised to at least 1e-4 for float16 models, and a precision switch moves the model and resets the optimizer state (logged once). On CPUs, float16 is mainly a bandwidth and memory saving, since float32 arithmetic is usually as fast; that is why `auto` keeps float32 there. If you see `nan` losses with float16 batches, try `model_dtype: float32`, a lower learning rate or gradient clipping.

**ONNX Runtime workers** ([src_cpp/onnxBridge/README.md](https://github.com/leondavi/NErlNet/blob/master/src_cpp/onnxBridge/README.md#quantized-inputs)) accept `auto`, `float32`, `float16` and `match_input`. `float16` runs a separate float16 model file (`onnx_fp16_path`, created with `export_torch_to_onnx.py --fp16`); `match_input` runs the float16 model for float16 or bfloat16 batches and the float32 model otherwise. When batch and model types already match, the batch is fed without an intermediate copy.

**Predictions.** `output_type` sets the NerlTensor type of predictions, for example `float16` to halve the size of results sent back to the main server.

| Combination | What happens |
|---|---|
| float16 batches, float32 model | Half the bytes on the wire, full-precision compute: inputs are converted on arrival |
| float16 batches, `match_input` | Half the bytes and half-precision compute, end to end |
| uint8 batches with `input_scale` | A quarter of the float32 bytes for integer data such as images |

---

## 3. Federated updates: `compression`

In a collaboration, clients send model updates and the server sends global models back. Models are much larger than a batch, so this traffic often dominates. Each collaboration has a `compression` block ([docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md#privacy-and-compression)):

| `uplink` codec | What is sent | Bytes for n weights | Notes |
|---|---|---|---|
| `none` | float32 weights or delta | 4n | |
| `float16`, `bfloat16` | 16-bit weights or delta | 2n | |
| `int8` | 8-bit values in chunks of 256, one float32 scale per chunk | about n | Round to nearest; combine with `delta: true` |
| `int8_stochastic` | Same format as `int8` | about n | Unbiased random rounding: client errors average out at the server |
| `delta_int8` | 8-bit change from the global model | about n | Always a delta |
| `topk` | The `ratio` x n largest changes | 8 x ratio x n | Index plus float32 value per kept coordinate |
| `randk` | `ratio` x n randomly chosen changes | 8 x ratio x n | Seeded, reproducible |

- `downlink` (server to clients) supports `none`, `float16` and `bfloat16` only, so every client rebuilds exactly the same model.
- `delta: true` sends "new weights minus global weights" instead of full weights. Changes are small numbers, so they survive coarse formats much better; it is needed for meaningful int8.
- `topk` and `randk` keep what they did not send and add it to the next update (**error feedback**, on by default), so every change is eventually transmitted. `"compression": {"uplink": "topk", "ratio": 0.01}` sends 1 % of the coordinates, about 50 times fewer bytes than float32 deltas.
- `delta_int8`, `topk` and `randk` need a global model to refer to, so they are rejected for gossip collaborations.
- Bytes per round are reported as `bytes_up` and `bytes_down` (`Stats.get_fl_communication_cost()`).

Workers accept weights in any floating type (`float`, `double`, `float16`, `bfloat16`), so a float16 global model can be loaded directly.

---

## A measured example: FP32 versus FP16 versus BF16

The [NerlWorld page of the website](https://leondavi.github.io/NErlNet/nerlworld.html#example-sweep) documents a precision sweep of [examples/local_single_machine](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md): 4 workers, 9,000 training rows, 3,000 held-out rows, **float32 compute** (compact inputs converted on arrival), run on an Apple Silicon Mac with CPU workers.

| Wire type | Run | Phases | Loss first to last | Accuracy | Macro F1 | Received by clients (training) |
|---|---|---|---|---|---|---|
| FP32 | 6.4 s | 4.05 s | 0.92 to 0.23 | 92.09 % | 0.921 | 417 kB |
| FP16 | 6.0 s | 4.07 s | 0.92 to 0.23 | 92.08 % | 0.921 | 226 kB |
| BF16 | 6.0 s | 4.06 s | 0.92 to 0.23 | 92.11 % | 0.921 | 226 kB |

FP16 and BF16 almost halve what the clients receive, while accuracy stays within 0.03 points of FP32. On this small dataset on one machine the run time barely changes, since a local network is rarely the bottleneck; on a slow edge link, halving the bytes matters much more. You can see the effect by emulating a slow link with `linksProperties` (see [Transport Layer, Explained](Transport-Layer-Explained#rehearsing-bad-networks-link-emulation)).

---

## Choosing a precision

| Situation | Suggested setting |
|---|---|
| First run, or debugging | Keep `float` everywhere |
| Slow links, sensor or tabular data | `nerltensorType: "float16"` or `"bfloat16"`, model in float32 |
| GPU workers (CUDA or MPS) | float16 batches with `model_dtype: auto` or `match_input` for half-precision compute |
| Values with a very large range | Prefer `bfloat16` over `float16` (float16 overflows above about 65,504) |
| Images or integer sensor data | `uint8` batches with `input_scale` on the worker |
| Large models in a federation | `compression.uplink: "float16"` with `delta: true`; for much smaller updates, `int8_stochastic` or `topk` |
| Unstable training (`nan` losses) | Go back to float32 compute first, then reintroduce compact types one at a time |

Always compare against a float32 baseline: a sweep makes this a one-click job.

---

## Precision in the apps

- **NerlWorld**, Variants step: *Wire type for all pieces* (FP32, FP16, BF16, UINT8, INT8, INT16, INT32 or FP64), per-piece overrides and *Model dtype*, with the estimated wire volume and its reduction. Tick several wire types to run a sweep; Compare then shows accuracy, bytes on the wire and duration side by side. **New in 1.7.2:** run a saved sweep unattended with `nerlworld --sweep --quit-when-done <workspace>`. See [NerlWorld](NerlWorld).
- **NerlDesigner**: precision settings of each worker, including ONNX float16 model files. See [NerlDesigner](NerlDesigner).

---

## Try it yourself

| Example | What it shows |
|---|---|
| [examples/torch/s1_w4_spec_fp16](https://github.com/leondavi/NErlNet/blob/master/examples/torch/s1_w4_spec_fp16/README.md) | float16 batches with `model_dtype: match_input` on libtorch workers |
| [examples/onnx/s1_w4_synthetic](https://github.com/leondavi/NErlNet/blob/master/examples/onnx/s1_w4_synthetic/README.md) | ONNX Runtime workers on float16 batches: `w1`, `w2` compute with the float32 model, `w3`, `w4` (`match_input` with `onnx_fp16_path`) switch to the float16 model |
| [examples/local_single_machine](https://github.com/leondavi/NErlNet/blob/master/examples/local_single_machine/README.md) | Open it in NerlWorld and sweep FP32, FP16 and BF16 |
| `inputJsonsFiles/*/*_fl_hierarchical_1d_3c_4s_7w.json` | float16 delta uplink and float16 downlink in a federation |

## See also

- [Transport Layer, Explained](Transport-Layer-Explained)
- [Federated Learning, Explained](Federated-Learning-Explained)
- [Generic Worker](Generic-Worker) (worker train parameters)
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation)
- [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files)
