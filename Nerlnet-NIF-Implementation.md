# Nerlnet NIF Implementation

Nerlnet's communication layer is Erlang, but neural networks, tensor math and sensor drivers need native speed. The bridge between the two is a set of **NIF libraries** (Native Implemented Functions): C++ code loaded into the Erlang VM and called like ordinary Erlang functions. This page explains which native libraries exist, how a worker's train and predict calls travel through them, the binary NerlTensor format that every library shares, and the rules that keep native code from ever blocking or crashing the VM. It is aimed at contributors and curious users; you do not need it to run experiments.

**What you will learn**

- The four native libraries and their Erlang modules
- The path of a training batch from the worker state machine into libtorch and back
- The NerlTensor binary layout, including the compact quantized types
- How libraries are located and loaded
- The rules to follow when you add a NIF

---

## The native libraries

| Library (`build/release/`) | Erlang module | Built when | Source |
|---|---|---|---|
| `libnerlnet_torch.so` | `nerlTorchNIF` | `-DNERLTORCH=ON` (libtorch backend) | `src_cpp/torchBridge` |
| `libnerlnet_onnx.so` | `nerlOnnxNIF` | `-DNERLONNX=ON` (ONNX Runtime backend) | `src_cpp/onnxBridge` |
| `libnerltensor_nif.so` | `nerlTensorNIF` | always | `src_cpp/nerltensor` |
| `libsource_nif.so` | `sourceNIF` | always | `src_cpp/source` |

Shared code lives in `src_cpp/common` (the worker registry `BridgeController`, the `NerlWorker` base class, the exception barrier `nif_guard`, generated worker definitions) and in two submodules: [nifpp](https://github.com/goertzenator/nifpp) (C++ wrappers for the Erlang NIF API) and [simple-cpp-logger](https://github.com/nadrino/simple-cpp-logger). NIF modules always end in `.so`, also on macOS, where they are linked with `-undefined dynamic_lookup` so the `enif_*` symbols resolve from the running VM.

```mermaid
flowchart LR
  subgraph BEAM["Erlang VM"]
    WG["workerGeneric"] --> NEG["train / predict negotiators"]
    NEG --> TNIF["nerlTorchNIF / nerlOnnxNIF"]
    SRC["sourceStatem"] --> SNIF["sourceNIF"]
    FED["federated server / client"] --> NTNIF["nerlTensorNIF"]
  end
  TNIF --> TL["libnerlnet_torch.so / libnerlnet_onnx.so"]
  SNIF --> SL["libsource_nif.so"]
  NTNIF --> NL["libnerltensor_nif.so"]
  TL --> CODEC["NerlTensor codec (src_cpp/nerltensor)"]
  SL --> CODEC
  NL --> CODEC
```

## Design rules

These hold for every Nerlnet NIF:

- **Never block a normal scheduler.** Every NIF that does real work is registered on a dirty scheduler (`DIRTY_CPU`, or `DIRTY_IO` for file access such as checkpoints) and returns its result directly.
- **Never crash the VM.** Every NIF body runs inside `nif_guard`, an exception barrier: malformed Erlang terms raise `badarg`; any other C++ exception (unknown model id, bad tensor, shape mismatch, libtorch or ONNX Runtime errors) becomes `{error, <<"message">>}`. A failed train step reaches the worker as a `nan` loss and a failed prediction as an error result, so the worker never waits forever.
- **Zero copy where possible.** Batches are decoded straight over the Erlang binary (`torch::from_blob`, ONNX Runtime IoBinding), after the NerlTensor header and size were validated.
- **Thread safe.** `BridgeController`, the process-wide map from model id to worker, is guarded by a shared mutex; each worker has its own mutex, so calls on one worker are serialized while different workers run in parallel. Each NIF module accepts only its own workers ("model id N belongs to another infrastructure").
- **Fail fast.** Worker parameters and the model are validated when the worker is created (`new_nerlworker_nif`); a layer-spec model is shape-checked with a dry forward pass.

## From a batch to a loss value

```mermaid
sequenceDiagram
  participant W as workerGeneric (train state)
  participant N as train negotiator process
  participant NIF as nerlTorchNIF:train_nif/3 (dirty CPU)
  participant T as NerlWorkerTorch (libtorch)
  W->>N: call_to_train(ModelId, {Binary, Type}, BatchId, Source)
  W->>W: enter wait state (batch timer armed)
  N->>NIF: train_nif(ModelId, Binary, Type)
  NIF->>T: decode NerlTensor, split inputs and labels, forward, loss, backward, step
  T-->>NIF: loss tensor, time
  NIF-->>N: {nerlnif, LossBinary, float, TimeUs}
  N->>W: cast {loss, ...}
  W->>W: post_train hook, next state
```

1. **Worker creation.** The client creates each worker process and calls `new_nerlworker_nif(ModelId, DistributedSystemType, DistributedSystemArgs, TrainParams)`. `TrainParams` is a map of strings built from the DC model entry (`train_params`, plus `model_spec` from `torch_model_spec`, `model_path` from `pt_path` / `onnx_path`, and collaboration parameters such as `seed` and `fedprox_mu`). The C++ side builds the model and registers it in `BridgeController`.
2. **Negotiators.** Each worker starts a train negotiator and a predict negotiator: small Erlang processes that call the NIF, wait for it and cast the result back to the worker. The worker itself never blocks inside native code, so it can keep receiving messages (end of stream, phase changes, federated messages) while a batch trains.
3. **Train.** `train_nif/3` returns `{nerlnif, LossBinary, float, TimeUs}`, `{nerlnif, nan, TimeUs}` for a non-finite loss, or `{error, Message}`. The negotiator turns it into the worker's `{loss, ...}` cast.
4. **Predict.** `predict_nif/3` returns `{nerlnif, PredBinary, PredType, TimeUs}` or `{error, Message}`, cast as `{predictRes, ...}`.
5. **Removal.** When the session ends or the cluster is redeployed, the native models are released (`remove_nerlworker_nif/1`).

If no result arrives within `nerlnetSettings.workerBatchTimeoutMs`, the worker moves on in degraded mode (see [Workers](Generic-Worker#the-generic-worker-state-machine)).

## Worker NIF API

`nerlTorchNIF` and `nerlOnnxNIF` implement the same contract, so the worker and the federated-learning code do not care which backend runs underneath.

| Function | Result |
|---|---|
| `new_nerlworker_nif(ModelId, DsType, DsArgs, TrainParams)` | `ok` or `{error, Msg}` |
| `test_nerlworker_nif(ModelId, DsType, DsArgs, TrainParams)` | validates (build and shape check) without registering |
| `remove_nerlworker_nif(ModelId)` | `ok` or `{error, Msg}` |
| `update_nerlworker_train_params_nif(ModelId, Lr, Epochs, Optimizer, OptimizerArgs, Loss)` | change training parameters at runtime (`""` keeps a value) |
| `train_nif(ModelId, Binary, Type)` | see above |
| `predict_nif(ModelId, Binary, Type)` | see above |
| `get_weights_nif(ModelId)` | `{Binary, float}`: all weights as one flat float32 NerlTensor |
| `set_weights_nif(ModelId, Binary, Type)` | `ok` or `{error, Reason}`; any float type; size and finiteness checked, model unchanged on error |
| `get_param_count_nif(ModelId)` | number of trainable parameters |
| `get_distributed_system_train_labels_count_nif(ModelId)` | per-class label counts of the last batch (weighted averaging) |
| `save_model_nif(ModelId, Path)`, `load_model_nif(ModelId, Path)` | checkpoints |
| `get_model_info_nif(ModelId)` | map: device, dtype, optimizer, loss, lr, schedule, parameter count, layers, ... |
| `get_torch_info_nif()` / `get_onnx_info_nif()` | library version and available devices / execution providers |
| `encode_nif/2`, `decode_nif/2`, `nerltensor_sum_nif/3`, `nerltensor_scalar_multiplication_nif/3` | NerlTensor helpers |

The weights functions are what federated learning uses: a client reads its weights after local steps, the server aggregates them with `nerlTensorNIF` and sends the global model back, which the client applies with `set_weights_nif`.

## The NerlTensor format

A NerlTensor travels between entities as `{Binary, TypeAtom}`. The binary holds three dimensions followed by the data, little endian:

| Family | Types | Header | Bytes per value |
|---|---|---|---|
| Legacy | `float`, `double`, `int32`, `int16` | 3 dimensions stored as elements of the type itself | 4, 8, 4, 2 |
| Compact (quantized) | `float16`, `bfloat16`, `uint8`, `int8` | 3 dimensions as `uint32` | 2, 2, 1, 1 |

The compact types store their dimensions as `uint32` because a 16-bit float cannot hold large dimensions exactly (for example 224 x 224 x 3). Every dimension product computed from untrusted input is checked for overflow before it is used. Conversions round half to even and saturate for integer types; float16 and bfloat16 use IEEE round to nearest even.

One codec (`src_cpp/nerltensor/NerlTensorCodec.h`) is shared by the source NIF, `nerlTensorNIF` and both worker bridges, and Python has a matching codec (`src_py/apiServer/nerltensor_codec.py`). Each backend then maps NerlTensor types to its own tensor types (`TorchTensorCodec` for `torch::Tensor`, `OnnxTensorCodec` for ONNX Runtime element types). Before a tensor is returned to Erlang it is moved to the CPU and made contiguous. Very long weight vectors (more than 2^24 values) are folded into `[X, Y, 1]` so float headers stay exact.

How the wire types are chosen and what they cost in accuracy: [Quantization and Wire Precision](Quantization-and-Wire-Precision).

## nerlTensorNIF: tensor math for every backend

`libnerltensor_nif.so` is always built, so conversions and federated aggregation work with libtorch workers, ONNX workers or both. It provides:

- **Conversions**: `encode_nif`, `decode_nif`, `convert_nif` and the Erlang helpers `convert/3`, `quantize/2`, `dequantize/2`, for example `{Bin16, float16} = nerlTensorNIF:convert(Bin32, float, float16)`.
- **Aggregation**: `sum_nif`, `weighted_sum_nif`, `scalar_multiplication_nif`, `axpby_nif`, `average/1`, `coord_median_nif`, `trimmed_mean_nif`, `l2_norm_nif`, `pairwise_sq_dist_nif` (Krum).
- **Privacy and compression**: `gaussian_noise_nif`, `quantize_int8_nif`, `quantize_int8_stochastic_nif`, `delta_int8_nif`, `topk_nif`, `randk_nif`, `sparse_to_dense_nif`, `ef_compress_nif` (error feedback).
- **Streaming accumulator** (server memory independent of the number of clients): `acc_new_nif`, `acc_add_nif`, `acc_add_int8_nif`, `acc_add_sparse_nif`, `acc_result_nif`, `acc_reset_nif`, `acc_count_nif`.

They run on dirty CPU schedulers with double-precision accumulation; the compression and accumulator kernels also have a pure Erlang fallback with identical results. A throughput benchmark is built with `cmake --build build/release --target nerltensor_bench`.

## sourceNIF: CSV and sensors

The source NIF parses CSV pieces into batches natively and runs the live sensor drivers on their own C++ threads with a bounded ring buffer:

```erlang
{ok, Src} = sourceNIF:set_source_nif(sensor, float, BatchSize, "driver=tcp;port=5555;shape=6"),
ok = sourceNIF:source_start_nif(Src),
ok = sourceNIF:source_set_output_nif(Src, float16, BatchSize),           % wire type per phase
{ok, Batches, more | eos} = sourceNIF:source_get_batches_nif(Src, MaxBatches, TimeoutMs),
{ok, Batches, SampleSize, NumSamples} = sourceNIF:parse_csv(CsvBinary, BatchSize, float).
```

Drivers and the sensor SDK are described in [Sensors and Data Sources](Sensors-and-Data-Sources).

## How libraries are found

No system-wide link is used. A NIF library is loaded from `$NERLNET_BUILD_DIR` when it is set, otherwise from `<home>/build/release`, where `<home>` is the first of `$NERLNET_HOME`, `$NERLNET_PATH`, the checkout that contains the loaded beam files, and `NERLNET_HOME` in `~/.nerlnet/install.conf`. `NerlnetRun.sh --build-dir DIR` and the test scripts set `NERLNET_BUILD_DIR` for you. libtorch and ONNX Runtime are found at run time through an rpath embedded at build time, so no `LD_LIBRARY_PATH` or `DYLD_LIBRARY_PATH` is needed. Details: [docs/Install.md, Path resolution](https://github.com/leondavi/NErlNet/blob/master/docs/Install.md#path-resolution).

## Building the native layer

`nerlnet build` (or `./NerlnetInstall.sh build`, **New in 1.7.2**, which folds the former `NerlnetBuild.sh` into the installer) configures CMake with the backends chosen at install time and builds everything. By hand:

```bash
source build/torch_env.sh            # written by the installer
cmake -S . -B build/release -DNERLTORCH=ON -DNERLONNX=OFF -DTORCH_ROOT=$TORCH_ROOT
cmake --build build/release --target nerlnet_torch nerltensor_nif source_nif
```

| CMake option | Meaning |
|---|---|
| `NERLTORCH` | Build the libtorch bridge (`TORCH_ROOT` / `Torch_DIR` locate libtorch). |
| `NERLONNX` | Build the ONNX Runtime bridge (`ONNXRUNTIME_ROOT`). |
| `NERL_OPENCV` | `AUTO`, `ON`, `OFF`: the OpenCV camera driver of the source NIF. |
| `NERL_RASPI`, `NERL_NATIVE` | Raspberry Pi tuning; optimize for the build machine. |
| `USE_OpenMP` | Off by default (libtorch bundles its own OpenMP runtime on macOS). |
| `NERLONN` | Removed backend (OpenNN); must stay `OFF`. |

## Extending a NIF safely

1. Register the function in the module's `nif_funcs` table with the exact Erlang name and arity, on a dirty scheduler if it does real work.
2. Wrap the body in `nif_guard`; validate every Erlang term first and raise `badarg` for malformed input.
3. Use the shared NerlTensor codec for every tensor that crosses the boundary; never trust dimensions without the checked product.
4. Keep the result contract the negotiators expect (`{nerlnif, ...}` / `{error, Msg}`).
5. Return CPU, contiguous tensors to Erlang.
6. Add native tests and an Erlang NIF test (see below) before opening a pull request.

## Testing

```bash
./build/release/src_cpp/torchBridge/torch_bridge_tests      # native libtorch tests (after building target torch_bridge_tests)
./tests/NerlnetNIFTorchTest.sh                              # Erlang NIF tests of nerlTorchNIF
./tests/NerlnetNIFOnnxTest.sh                               # Erlang NIF tests of nerlOnnxNIF
./tests/NerlnetSourceNifTest.sh                             # source NIF, nerlTensorNIF and the sensor SDK
./tests/NerlnetLegacyModelTest.sh                           # legacy (OpenNN style) models on libtorch
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `failed_to_load_torch_nif ... image not found` / `cannot open shared object` | Rebuild after moving libtorch (the rpath points to the old place), or check `NERLNET_BUILD_DIR`. `nerlnet doctor --deep` performs a real NIF load. |
| `libtorch not found` at configure time | `./NerlnetInstall.sh --torch`, or pass `-DTORCH_ROOT=<libtorch>` / `-DTorch_DIR=<.../share/cmake/Torch>`. |
| Crash in `libomp` or `OMP: Error #15` on macOS | Two OpenMP runtimes in one process; build with `-DUSE_OpenMP=OFF`. |
| `badarg` from `encode_nif` / `decode_nif` | Check the type atom and that the dimensions match the payload length. |
| ONNX worker answers `inference-only` | Use an ONNX Runtime training build with `onnx_training_artifacts`, or `infraType: torch`. |

## Legacy / migration

Before 1.7.0 this page described the OpenNN bridge (`libnerlnet_onn.so`, `NerlWorkerOpenNN`, `nerlNIF`) and native threads created per call. OpenNN was removed; `nerlNIF` remains only as a deprecated facade that forwards NerlTensor helpers to `nerlTensorNIF` and answers worker calls with `{error, opennn_removed}`. Legacy worker definitions are converted to libtorch by `nerlLegacyModel`. Train and predict calls now run on dirty schedulers and return directly instead of creating a thread per call.

## See also

- [Workers](Generic-Worker): train parameters and the worker state machine
- [External Libraries](External-Libraries)
- [torchBridge Readme](https://github.com/leondavi/NErlNet/blob/master/src_cpp/torchBridge/Readme.md), [onnxBridge README](https://github.com/leondavi/NErlNet/blob/master/src_cpp/onnxBridge/README.md), [source README](https://github.com/leondavi/NErlNet/blob/master/src_cpp/source/README.md)
- [Development and Contributing](Development-and-Contributing)
- Erlang NIF documentation: https://www.erlang.org/doc/apps/erts/erl_nif.html
