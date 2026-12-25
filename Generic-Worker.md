# Workers: Models on the Edge

You have a model in mind: a small MLP for sensor readings, a CNN for camera frames, maybe a model you already trained in PyTorch. You want Nerlnet to run it on your devices. This page shows you how.

In Nerlnet, the part that learns is called a **worker** (see the [Glossary](Glossary)). Each worker owns one neural network, runs it on a native backend (**libtorch** or **ONNX Runtime**), and trains or predicts on every batch a source sends it.

**One batch, from the worker's point of view.** A batch of 50 rows arrives from `source_1`. The worker splits each row into inputs and labels, reshapes the inputs to the shape your model expects, runs a training step, and sends one loss value back to the main server. Then it waits for the next batch. In a prediction phase it does the same, but sends back its predictions instead of a loss. That is the whole job; everything on this page is about configuring those steps.

Workers live inside clients. Many workers can share one model definition, and any worker can take part in federated or collaborative learning. (This page was called "Generic Worker"; the file name is kept so old links still work.)

**What you will learn**

- How a worker is declared in the DC file
- How to describe a libtorch model with the layer-spec DSL or a TorchScript file, and which `train_params` exist
- How to run an ONNX model, on which accelerators, and when ONNX workers can train
- How image models receive their input
- How `model_dtype` adapts a model to float16 / bfloat16 / int8 batches
- How the worker state machine works and how distributed behaviours plug into it

---

## Declaring a worker

Three sections of the distributed configuration (DC) work together: the client lists its workers, each worker points to a model, and the model is defined once in `model_sha`.

```json
"clients":  [ { "name": "client_1", "port": "8083", "workers": "worker_1,worker_2" } ],
"workers":  [ { "name": "worker_1", "model_sha": "mlp" }, { "name": "worker_2", "model_sha": "mlp" } ],
"model_sha": {
  "mlp": {
    "infraType": "torch",
    "distributedSystemType": "0", "distributedSystemArgs": "", "distributedSystemToken": "none",
    "torch_model_spec": "linear(in=5,out=32); relu(); linear(in=32,out=3); log_softmax(dim=1)",
    "train_params": { "lr": "0.01", "optimizer": "adam", "loss": "nll",
                      "input_tensor_shape": [50, 5], "labels_shape": [50, 3], "seed": "7" }
  }
}
```

`worker_1` and `worker_2` share the definition, but each has its own weights and learns from its own batches. The easiest way to write these entries is the worker designer of [NerlDesigner](NerlDesigner) (layer graph, shape inference, parameter counts). Every key of `model_sha` is listed in [Configuration Files](Network-and-Experiment-Configuration-Json-Files#model_sha).

## Choosing a backend

If you are not sure, start with libtorch: it trains on every platform and needs no model file. Pick ONNX Runtime when you already have an `.onnx` model, or when a small device only needs to predict.

| | libtorch (`"infraType": "torch"`) | ONNX Runtime (`"infraType": "onnx"`) |
|---|---|---|
| Model source | layer-spec DSL (no file) or a TorchScript file | any `.onnx` file (PyTorch, TensorFlow via tf2onnx, scikit-learn via skl2onnx, ...) |
| Training | always | only with a training build of ONNX Runtime and training artifacts; otherwise inference only |
| Accelerators | CPU, NVIDIA CUDA, Apple MPS | CPU, CoreML (Apple), CUDA / TensorRT (NVIDIA) |
| Federated learning | yes (weights exchange, FedProx) | yes (weights exchange) |
| Quantized batches | float16, bfloat16, uint8, int8 | float16, bfloat16, uint8, int8 |

Both backends implement the same worker API, so one cluster can mix them (for example, libtorch workers train while an ONNX worker on a small device serves predictions). The installer detects your hardware and recommends which backends to install (for example libtorch with MPS and ONNX Runtime with CoreML on Apple Silicon); see [Installation and Setup](Installation-and-Setup).

---

## libtorch workers

### The layer-spec DSL

`torch_model_spec` describes a sequential network as text, one layer after another, separated by `;` or new lines. `#` starts a comment.

```text
layer(key=value, key=value); layer(); ...
```

Names and keys are case-insensitive. Shapes and lists use `x` (`shape=1x28x28`). Every layer is batch first: dense `(N, F)`, images `(N, C, H, W)`, sequences `(N, S, E)`.

| Category | Layers |
|---|---|
| Dense and convolution | `linear`, `bilinear`, `conv1d`, `conv2d`, `conv3d`, `conv_transpose1d`, `conv_transpose2d` |
| Pooling | `maxpool1d/2d/3d`, `avgpool1d/2d/3d`, `adaptive_avgpool1d/2d`, `adaptive_maxpool1d/2d` |
| Normalization and regularization | `batchnorm1d/2d/3d`, `layernorm`, `groupnorm`, `instancenorm1d/2d`, `dropout`, `dropout2d`, `alpha_dropout` |
| Shape | `flatten`, `unflatten`, `reshape`, `permute` |
| Sequence models | `embedding`, `lstm`, `gru`, `rnn`, `multihead_attention`, `positional_encoding`, `transformer_encoder`, `seq_pool` |
| Activations | `relu`, `relu6`, `leaky_relu`, `prelu`, `elu`, `selu`, `celu`, `gelu`, `silu`, `mish`, `sigmoid`, `tanh`, `hardtanh`, `hardswish`, `hardsigmoid`, `softplus`, `softsign`, `tanhshrink`, `softmax`, `log_softmax`, `identity` |
| Legacy (converted OpenNN models) | `scaling`, `unscaling`, `bounding` |

Examples:

```text
# MLP classifier
linear(in=8,out=64); relu(); dropout(p=0.2); linear(in=64,out=3)

# CNN on flattened 28x28 images
reshape(shape=1x28x28); conv2d(in=1,out=16,k=3,padding=1); batchnorm2d(features=16); relu(); maxpool2d(k=2);
conv2d(in=16,out=32,k=3,padding=1); relu(); adaptive_avgpool2d(out=1); flatten(); linear(in=32,out=10)

# LSTM over 20 time steps x 3 sensor channels (rows of 60 values)
reshape(shape=20x3); lstm(in=3,hidden=32,layers=2,dropout=0.1,out=last); linear(in=32,out=4)

# Transformer encoder over token ids
embedding(num=1000,dim=64); positional_encoding(dim=64,max_len=256);
transformer_encoder(d_model=64,nhead=4,ff=128,layers=2,activation=gelu,norm_first=1); seq_pool(mode=mean); linear(in=64,out=2)
```

The spec is validated when the worker is created. Mistakes are reported with the layer, line and column (`linear (layer 2, line 1, column 31): unknown key 'outs' (allowed: in, out, bias)`), and with `input_tensor_shape` set, a dry forward pass checks every shape. Every key and default of every layer: [torchBridge Readme, layer-spec DSL reference](https://github.com/leondavi/NErlNet/blob/master/src_cpp/torchBridge/Readme.md#layer-spec-dsl-reference).

### TorchScript models

Export a model from Python with `torch.jit.script(model).save("model.pt")` and point to it:

```json
"perceptron": {
  "infraType": "torch",
  "pt_path": "models/synthetic_torch_example.pt",
  "pt_format": "torchscript",
  "train_params": { "lr": "0.001", "input_tensor_shape": [50, 5], "labels_shape": [50, 3] }
}
```

The API endpoint ships the file to every device that hosts a worker using it. When both `torch_model_spec` and `pt_path` are present, the spec wins.

### train_params

`train_params` are the training settings of a model. What you usually need is a handful:

```json
"train_params": { "lr": "0.01", "optimizer": "adam", "loss": "nll",
                  "input_tensor_shape": [50, 5], "labels_shape": [50, 3], "seed": "7", "device": "auto" }
```

- `lr`, `optimizer`, `loss`: how the model learns, with PyTorch's names.
- `input_tensor_shape`, `labels_shape`: the shape of one batch's inputs and labels, batch first. Setting them also turns on a shape check when the worker starts, which catches most mistakes early.
- `seed`: workers with the same seed start from identical weights. Set it when you compare workers or use federated learning.
- `device`: `auto` picks CUDA, then Apple MPS, then CPU.

All values are strings in the DC file (JSON numbers and arrays are accepted). Lists use `x` (`1.0x2.0`); `key=value` lists are separated by commas.

<details>
<summary><b>Reference: every libtorch train_params key</b></summary>

| Key | Default | Meaning |
|---|---|---|
| `lr` (`learning_rate`) | `0.001` | Learning rate (base lr of a schedule). |
| `epochs` | `1` | Local passes over every received batch. |
| `optimizer` (`optim`) | `adam` | `sgd`, `adam`, `adamw`, `rmsprop`, `adagrad`, `lbfgs`, `adamax`, `nadam`, `radam`, `adadelta`, `lion`. |
| `optimizer_args` | | `key=value` hyper-parameters, for example `weight_decay=0.05,betas=0.9x0.98`. |
| `loss` (`loss_method`) | `mse` | `mse`, `l1`, `smooth_l1`, `huber`, `cross_entropy`, `bce`, `bce_logits`, `nll`, `kl_div`. |
| `label_smoothing`, `class_weights`, `huber_delta` | | Loss options. |
| `grad_clip` (`max_grad_norm`) | `0` (off) | Gradient clipping by global L2 norm. |
| `grad_accum_steps` | `1` | Micro-batches accumulated per optimizer update. |
| `batch_size` | `0` (whole batch) | Mini-batch size inside a received Nerlnet batch. |
| `shuffle` | `false` | Shuffle samples before mini-batching. |
| `input_tensor_shape` | | `[batch, d1, ...]`: each sample is reshaped to `[d1, ...]`. Enables the shape check. |
| `labels_shape` | model output | `[batch, l1, ...]`. |
| `labels_offset` | `default` | Column where labels start (`default`: right after the inputs). |
| `init` | `default` | Weight initialization: `xavier_uniform`, `xavier_normal`, `kaiming_uniform`, `kaiming_normal`, `orthogonal`, `zeros`. |
| `seed` | | Workers with the same seed start from identical weights (important for federated learning). |
| `device` | `cpu` | `auto` (CUDA, then MPS, then CPU), `cpu`, `cuda`, `cuda:N`, `mps`. |
| `num_threads` | libtorch default | Intra-op threads of this worker; set it when several workers share a small CPU. |
| `model_dtype` | `auto` | Model precision, see [Precision](#precision-and-quantized-batches). |
| `input_scale` | `1` | Multiplies integer inputs, for example `1/255` for pixels. |
| `output_type` | `float` | NerlTensor type of predictions (for example `float16`). |
| `lr_scheduler`, `lr_scheduler_args`, `warmup_steps`, `lr_scheduler_step` | `none` | Learning-rate schedules: `step`, `multistep`, `exponential`, `cosine`, `cosine_warm_restarts`, `onecycle`, `plateau`, `linear_warmup`. |
| `fl_include_buffers` | `true` | Weights exchange includes buffers such as BatchNorm statistics. |
| `fl_reset_optimizer` | `false` | Reset the optimizer state when federated weights arrive. |
| `fedprox_mu` | `0` | FedProx proximal coefficient, set automatically for clients of a `fedprox` collaboration. The proximal term mu x (w - w_global) is applied at every optimizer update, where w_global is the model received at the start of the round. **New in 1.7.2**: earlier libtorch workers ignored it, so FedProx behaved exactly like FedAvg. |

Optimizers and schedules follow PyTorch semantics and are tested step by step against PyTorch reference trajectories. Every optimizer hyper-parameter and schedule formula: [train_params reference](https://github.com/leondavi/NErlNet/blob/master/src_cpp/torchBridge/Readme.md#train_params-reference).

</details>

**Batch layout.** A Nerlnet batch is a matrix with one sample per row, `[inputs | labels]`. Training splits each row at `labels_offset`; prediction accepts rows of inputs only or full rows (the labels are dropped). `cross_entropy` and `nll` accept one-hot rows or class indices. A non-finite loss skips the optimizer step and is reported as a `nan` loss.

**The reported loss.** For each received batch the worker reports one loss value. With the defaults (`batch_size` 0, `epochs` 1) it is the mean loss of the batch; with mini-batches or several local epochs it is the loss of the last mini-batch in the last epoch.

### Image models

Images arrive as ordinary rows: the pixels of one sample in **CHW order** (channel, row, column), then its labels. Set `input_tensor_shape` to `[batch, C, H, W]` and the worker reshapes each row to an image before the forward pass; ONNX Runtime workers do the same (NCHW). A grayscale 28x28 classifier with 10 classes and batches of 50:

```json
"train_params": { "input_tensor_shape": [50, 1, 28, 28], "labels_shape": [50, 10] }
```

In a tiled fusion collaboration each member receives only its tile, so its `input_tensor_shape` is the tile size: four 8x8 tiles of a 16x16 image give `[50, 1, 8, 8]`. Validation warns when a member's shape does not match its tile. See [Image Tiles and Fusion](Image-Tiles-and-Fusion).

---

## ONNX Runtime workers

```json
"mnist_cnn_onnx": {
  "infraType": "onnx",
  "distributedSystemType": "0", "distributedSystemArgs": "", "distributedSystemToken": "none",
  "onnx_path": "models/mnist_cnn.onnx",
  "onnx_fp16_path": "models/mnist_cnn_fp16.onnx",
  "onnx_checksum": "<sha256 of onnx_path>",
  "train_params": {
    "execution_provider": "auto", "intra_op_threads": "2", "graph_optimization": "all",
    "input_tensor_shape": [64, 1, 28, 28], "labels_shape": [64, 10], "model_dtype": "match_input"
  }
}
```

| `train_params` key | Default | Meaning |
|---|---|---|
| `execution_provider` | `auto` | `auto` (CoreML on macOS, else CUDA, else CPU), `cpu`, `coreml`, `cuda`, `tensorrt`. A provider that is missing or fails falls back to CPU with a warning. |
| `device_id` | `0` | CUDA / TensorRT device. |
| `intra_op_threads`, `inter_op_threads` | `0` (ONNX Runtime default) | Thread pools. |
| `graph_optimization` | `all` | `all`, `extended`, `basic`, `disabled`. |
| `input_name`, `output_name` | first input / output | Which model IO to use. |
| `input_tensor_shape`, `labels_shape`, `labels_offset` | from the model | Batch layout, as for libtorch. |
| `model_dtype` | `auto` | `auto`, `float32`, `float16`, `match_input`. |
| `input_scale`, `output_type` | `1`, `float` | As for libtorch. |
| `lr`, `epochs`, `batch_size` | | Training (training builds only). |
| `fl_trainable_only` | `true` | Training workers exchange trainable parameters only. |

**Getting a model in.** `src_py/onnxTools` has the tools:

```bash
# export a DSL model, a TorchScript file or your own nn.Module to ONNX (+ an optional float16 variant)
python3 src_py/onnxTools/export_torch_to_onnx.py --spec "linear(in=5,out=16); relu(); linear(in=16,out=3)" \
    --input-shape 5 --output models/mlp.onnx --fp16
# print the inputs, outputs, opset and a ready-to-paste DC entry
python3 src_py/onnxTools/inspect_onnx.py models/mlp.onnx --batch-size 50 --pretty
```

**Training on the device.** Only the dedicated `onnxruntime-training` packages contain the Training API (Linux; install with `./NerlnetInstall.sh --onnx --onnx-training`). Generate the four artifacts with `src_py/onnxTools/generate_training_artifacts.py` and list them in `onnx_training_artifacts`. Since 1.7.4 the training model it writes also outputs the predictions, so a federated client can report `global_accuracy`; `--no-predictions-output` writes the older loss-only model (older artifacts keep working, without accuracy). Without the Training API an ONNX worker is inference only and `train` returns a clear error; use libtorch for training on macOS. Inference-only ONNX workers still accept aggregated weights from a federated server.

Full reference: [onnxBridge README](https://github.com/leondavi/NErlNet/blob/master/src_cpp/onnxBridge/README.md). A complete example: [examples/onnx/s1_w4_synthetic](https://github.com/leondavi/NErlNet/tree/master/examples/onnx/s1_w4_synthetic).

---

## Precision and quantized batches

Sources can transmit batches in compact types to save bandwidth (`nerltensorType` in the experiment flow): `float16`, `bfloat16`, `uint8`, `int8`, besides `float` (the default) and the legacy `double`, `int32`, `int16`. The worker adapts its model with `model_dtype`:

| `model_dtype` | libtorch | ONNX Runtime |
|---|---|---|
| `auto` (default) | float32 on CPU; on CUDA / MPS the model switches to half precision when batches are float16 / bfloat16 | the `onnx_path` model |
| `match_input` | follows the batches: float16 / bfloat16 batches run a model in that type, others float32 | float16 / bfloat16 batches run `onnx_fp16_path`, others the float32 model |
| `float32`, `float16`, `bfloat16` (libtorch) / `float16` (ONNX) | fixed; batches are cast | fixed |

Integer batches are converted to float and multiplied by `input_scale`. Losses are always computed in float32. On CPUs float16 mainly saves bandwidth and memory, which is why `auto` keeps float32 there. The concepts and trade-offs are explained in [Quantization and Wire Precision](Quantization-and-Wire-Precision).

---

## The generic worker state machine

You do not need this section to run experiments. Read it when you want to know why a worker dropped or buffered batches, or when you develop a new distributed behaviour.

Both backends run inside the same Erlang state machine (`gen_statem`), `workerGeneric`. Its distributed behaviour is a pluggable **controller**, so the same worker can be a plain learner, a federated client or server, a gossip peer or a fusion member without changing the core. Figures of this and the other state machines, derived from the code, are on [State Machines](State-Machines).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/state-workergeneric-dark.png">
  <img src="images/figures/state-workergeneric-light.png" alt="workerGeneric states idle, train, predict, wait and fl_sync with the messages that move between them: {training}, {predict}, {idle}, {sample, …}, {loss, …}, {predictRes, …}, {fl, …}, and the batch timeout that returns in degraded mode.">
</picture>

*The worker state machine, drawn from workerGeneric.erl. More state machines are on [State Machines](State-Machines).*

Here is the story of one worker through a phase:

- **`idle`**: nothing is happening; the worker waits for the main server to start a phase.
- **`train`** or **`predict`**: the phase has started, and the worker waits for its next batch.
- **`wait`**: a batch arrived and the backend is computing on it. Federated messages that come in now are held back, so weights are only read or replaced between batches, never in the middle of one.
- **`fl_sync`**: only in collaborations. The worker has sent its update and waits for the new global model before it trains on.

When the phase ends, the worker goes back to `idle`.

**What about batches that arrive while the worker is busy?** They follow the `on_wait` policy set by the controller: `block` drops them (default for plain workers), `buffer` keeps up to `buffer_batches` and trains them afterwards in order (default for federated clients), `continue` never stops training while a round is open. Dropped batches are counted.

**Batch timeout.** Each batch handed to the backend arms a timer of `nerlnetSettings.workerBatchTimeoutMs` (default 120000 ms, `0` disables). If no result arrives in time, the worker counts `nif_timeouts`, handles pending end-of-stream events and moves on in **degraded mode**: incoming batches are dropped (`batches_dropped_degraded`) while the backend is still busy. The late result is counted as `late_nif_results`, discarded, and ends degraded mode. Since 1.7.2, a worker in degraded mode goes on with the rest of its buffer after dropping a batch, so a buffered end-of-stream no longer leaves the phase hanging.

### Controller hooks

A controller is a function `controller(Hook, {WorkerEts, WorkerData})` that the state machine calls at fixed points:

| Hook | Called |
|---|---|
| `init` | once, when the worker starts |
| `pre_idle`, `post_idle` | around entering `idle` (a phase ended) |
| `pre_train`, `post_train` | around every training batch; `post_train` returns the next state, or `fl_sync` to wait |
| `pre_predict`, `post_predict` | around every prediction batch |
| `start_stream`, `end_stream` | when a source starts or finishes streaming to this worker |
| `fl`, `fl_timeout` | a collaborative-learning message or timer; may answer `resume` or `fl_sync` |

The plain controller (`workerNN`) does nothing at these hooks. The worker's role comes from the DC `collaborations` section:

| Role | Controller |
|---|---|
| none (or legacy `distributedSystemType` 7 tiles) | `workerNN` |
| federated / hierarchical `client` | `workerFederatedClient` |
| `server`, hierarchical `aggregator` | `workerFederatedServer` |
| gossip `peer` | `nerlFedPeer` |
| fusion `member`, `fuser` (with or without `tiles`) | `nerlFedFusion` |

Workers of one collaboration get the same seed (derived from the collaboration token unless the model sets one), so they start from identical weights. Worker-to-worker messages go through each worker's `w2wCom` process and its client (`/worker_to_worker_msg`). How the protocols work: [Federated Learning Explained](Federated-Learning-Explained) and [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge).

### Worker statistics

Each worker reports, per phase: batches received, dropped and sent (training and prediction), empty batches, bytes, average and accumulated train and predict time (`average_time_training`, `acc_time_training` and the prediction pair, reported since 1.7.2; they were always 0 before), `nan_loss_count`, federated-learning bytes and messages, buffered batches and the robustness counters above. See [Statistics and Results](Statistics-and-Results).

---

## Legacy / migration

Worker definitions written for the removed OpenNN backend (`layersSizes`, `layerTypesList`, `layers_functions`, `infraType` `"opennn"` or `"0"`) keep working: they are converted to libtorch models when the cluster starts. To rewrite a DC file with native entries:

```bash
python3 src_py/autogen/legacy_worker_converter.py convert-dc dc_old.json -o dc_torch.json
python3 src_py/autogen/legacy_worker_converter.py show dc_old.json     # print the conversion of every legacy model
```

Legacy `distributedSystemType` codes 1 to 6 (FedClientAvg, FedServerAvg, ...) are converted into collaborations; prefer the `collaborations` section in new files.

## If something looks off

- **If you see `unknown layer` or `unknown key` when the worker is created**, the `torch_model_spec` has a typo. The message names the layer, line and column; fix that spot.
- **If you see `shape check failed at <layer>`**, it usually means `input_tensor_shape` does not match the first layer, or a layer's `in` does not match the previous layer's output. The worker designer of NerlDesigner shows the shape after every layer.
- **If you see `train batch with N elements ... is not a whole number of samples`**, the batch width differs from inputs + labels. Check `input_tensor_shape`, `labels_shape`, `labels_offset` and `numOfFeatures` / `numOfLabels` of the experiment flow. For tiled members, the input is the tile, not the whole image.
- **If you see `device 'cuda' requested but CUDA is not available`**, install a CUDA build of libtorch or use `"device": "auto"`.
- **If the losses are `nan`**, try a lower `lr`, set `max_grad_norm`, add `warmup_steps`, or use `model_dtype: float32` with float16 batches.
- **If an ONNX worker says it `is inference-only`**, you need a training build with `onnx_training_artifacts`, or switch to `infraType: torch`.

More in [Troubleshooting](Troubleshooting).

## Next steps

- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): every key of `model_sha`
- [NerlDesigner](NerlDesigner): the visual worker designer
- [Image Tiles and Fusion](Image-Tiles-and-Fusion): small models on image tiles
- [State Machines](State-Machines): the worker and entity state machines as figures
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation): how workers call the native code
- [Examples](Examples): torch, ONNX and federated examples
