## Nerlnet NIF Implementation (with Torch/libtorch)

This page explains how Nerlnet integrates Erlang with native C++ workers through NIFs, with focus on the Torch bridge (`torchBridge`) and its libtorch-based flow.

---

## 1) High-level architecture

Nerlnet uses Erlang NIF modules as a thin runtime boundary between BEAM processes and C++ ML workers.

Core pieces:

1. **Erlang side** (`nerlTorchNIF.erl`)  
    - Loads the shared library (`libnerlnet_torch.so`).  
    - Exposes public Erlang API (`new_nerlworker_nif/4`, `train_nif/3`, `predict_nif/3`, tensor encode/decode helpers).  
    - Uses negotiator processes to serialize train/predict request handling per worker phase.

2. **NIF registration/entry** (`torchNIF.cpp` + `torchNIF.h`)  
    - Registers all exported native functions via `ERL_NIF_INIT(nerlTorchNIF, nif_funcs, ...)`.  
    - Converts Erlang terms to C++/Torch objects and back.  
    - Spawns native threads for train/predict operations and returns results via message passing.

3. **Torch worker implementation** (`NerlWorkerTorch.*`)  
    - Holds model state (TorchScript module, optimizer, cached layout/params).  
    - Performs `train_batch()` / `predict_batch()` using libtorch.

4. **Bridge controller** (`BridgeController`)  
    - Singleton map from `model_id -> NerlWorker` pointer.  
    - Used by all NIF calls to resolve the target model instance.

5. **Tensor codec** (`TensorCodec.*` + `nifppNerlTensorTorch.h`)  
    - Encodes/decodes Nerlnet tensor binary format into `torch::Tensor`.  
    - Handles dtype selection and CPU/contiguous memory normalization before sending data back to Erlang.

---

## 2) Build and load path for Torch NIF

Torch support is compiled only when `NERLTORCH=ON` in CMake:

- Root CMake creates `nerlnet_torch` from the `torchBridge` object target.
- `src_cpp/torchBridge/CMakeLists.txt` runs `find_package(Torch REQUIRED CONFIG)` and links `${TORCH_LIBRARIES}`.

At runtime, `nerlTorchNIF:init/0` loads the NIF using:

- `NERLNET_PATH` (default macro path from `nerlTensor.hrl`)  
- `NERL_BUILD_TYPE` (default `/build/release`)  
- `NERLTORCH_LIB` (default `libnerlnet_torch`)

Final resolved load path is effectively:

`$NERLNET_PATH$NERL_BUILD_TYPE/$NERLTORCH_LIB`

If loading fails, Erlang logs the reason and raises `{failed_to_load_torch_nif, Path, Reason}`.

---

## 3) NIF function registration and mapping

Torch NIF functions are registered in `nif_funcs` (C++), then called from Erlang by name/arity.

Main registered functions:

- `get_active_models_ids_list/0`
- `encode_nif/2`, `decode_nif/2`
- `nerltensor_sum_nif/3`, `nerltensor_scalar_multiplication_nif/3`
- `train_nif/3`, `predict_nif/3`
- `new_nerlworker_nif/4`, `test_nerlworker_nif/4`
- `update_nerlworker_train_params_nif/6` (currently stub)
- `remove_nerlworker_nif/1`

NIF module initialization:

`ERL_NIF_INIT(nerlTorchNIF, nif_funcs, load, NULL, NULL, NULL)`

`load()` currently returns `0` and does not initialize private state.

---

## 4) End-to-end train/predict flow

### 4.1 Worker creation (`new_nerlworker_nif/4`)

Erlang passes:

- `ModelId`
- `DistributedSystemType` (string/int-like text)
- `DistributedSystemArgs` (serialized string)
- `TrainParams` (map of string→string)

C++ creates `NerlWorkerTorch` and stores it in `BridgeController` under `ModelId`.

### 4.2 Train request path

1. Erlang negotiator receives `{start_train, ...}` and calls `train_nif/3`.
2. `train_nif` decodes:
    - `ModelId`
    - Binary Nerlnet tensor -> `torch::Tensor` via `TensorCodec::decode`
    - Return tensor type atom -> torch dtype mapping
3. `train_nif` creates a native thread (`enif_thread_create`) running `train_threaded_function`.
4. Thread resolves worker from `BridgeController`, calls `worker->train_batch(...)`, encodes returned loss tensor, and sends message:

`{nerlnif, LossTensorBinary, LossTensorType, TrainTimeMicros}`

5. Erlang negotiator receives this and forwards to worker state machine (`gen_statem:cast`).

### 4.3 Predict request path

Equivalent pattern using `predict_nif/3` and `predict_threaded_function`, returning:

`{nerlnif, PredictionTensorBinary, PredictionTensorType, PredictTimeMicros}`

### 4.4 Error path

On C++ exceptions in thread handlers, the NIF sends:

`{nerlnif, error, Message}`

and logs details via C++ logger.

---

## 5) Nerlnet tensor ABI used by Torch bridge

Nerlnet tensor binary format includes:

1. First 3 values = dimensions (`x, y, z`)  
2. Remaining values = flattened tensor payload

`TensorCodec` supports multiple scalar types (`float`, `double`, `int32`, `int64`, `int16`, `uint8`, `int8`, `bool`) depending on call direction and requested type.

Important behavior:

- Before encoding to Erlang, tensors are forced to **CPU** and **contiguous** memory layout.
- `encode_nif/2` and `decode_nif/2` also support list↔binary conversion for compatible dtypes.
- List types are represented in Erlang as `erl_float` / `erl_int`; binary types include `float`, `double`, `int32`, `int16`, etc.

---

## 6) Relation between `NerlTensor` and `NerlTensorTorch`

`NerlTensor` and `NerlTensorTorch` are not two unrelated formats; they are two layers of the same contract:

1. **`NerlTensor` (base, framework-agnostic contract)**  
     Defined in common headers (`nerltensor.h`) and Erlang-side conventions. It specifies:
     - canonical tensor envelope shape (3 dims + flattened payload),
     - type atom families (`float`, `double`, `int32`, `int16`, `uint8`, etc.),
     - cross-bridge compatibility expectations (same binary transport semantics for OpenNN and Torch paths).

2. **`NerlTensorTorch` (Torch specialization of that contract)**  
     Implemented by `torchBridge` (`nerltensorTorchDefs.h`, `nifppNerlTensorTorch.h`, `TensorCodec.*`). It adds:
     - alias `TorchTensor = torch::Tensor`,
     - mapping from Nerlnet type atoms to `c10::ScalarType`,
     - concrete decode/encode logic between binary payload and live libtorch tensor.

Practical relation:

- **Same wire format, different in-memory tensor type.**  
    Over the Erlang boundary, both bridges rely on Nerlnet binary layout. Inside C++, Torch uses `torch::Tensor` while other backends use their native tensor objects.

- **`NerlTensorTorch` includes and extends `NerlTensor` definitions.**  
    `nerltensorTorchDefs.h` explicitly includes `nerltensor.h`, then layers Torch dtype mapping and Torch-friendly helpers.

- **Conversion boundary is centralized in `TensorCodec`.**  
    `TensorCodec::decode()` consumes Nerlnet binary + requested dtype and constructs a `torch::Tensor`; `TensorCodec::encode()` performs the inverse and normalizes tensor memory (CPU + contiguous) before serialization.

- **Dimension semantics are preserved end-to-end.**  
    `nifppNerlTensorTorch.h` reads/writes the first three dimension fields and reconstructs Torch tensor rank/shape from those values, then copies payload bytes accordingly.

In short: `NerlTensor` is the platform ABI; `NerlTensorTorch` is the Torch/libtorch runtime implementation of that ABI.

---

## 7) `torchBridge` implementation details

### 7.1 `NerlWorkerTorch` initialization

When created, the worker:

1. Loads TorchScript module from `train_params["model_path"]` (if provided).
2. Reads training config:
    - `lr` / `learning_rate`
    - `epochs`
    - `optimizer` / `optim` (`sgd` or `adam`)
    - `w_init_rand`
3. Parses batch metadata:
    - `input_tensor_shape`
    - `labels_shape`
    - optional `labels_offset`
4. Creates optimizer from module named parameters.

If required metadata/module/optimizer is missing, worker keeps running with fallback behavior (placeholder outputs instead of hard crash).

### 7.2 Training (`train_batch`)

`train_batch()` pipeline:

1. Ensures numeric dtype is trainable (`float`/`double`, otherwise casts to float).
2. Splits flattened batch into input and label tensors using derived layout.
3. Runs forward pass through TorchScript module.
4. Aligns prediction dtype/shape to labels.
5. Computes MSE loss (`torch::mse_loss`).
6. Backpropagates and performs optimizer step.
7. Returns detached loss tensor.

If training cannot proceed (bad layout, missing model/optimizer, forward failure), it logs warning and returns deterministic fallback tensors.

### 7.3 Prediction (`predict_batch`)

`predict_batch()`:

1. Normalizes input dtype.
2. Runs TorchScript `forward` in eval mode when module exists.
3. Falls back to cloned input if model is unavailable or forward output is non-tensor.

---

## 8) Concurrency and lifecycle notes

- Each train/predict NIF call currently creates a native thread and then joins it before returning `ok` to caller.
- Actual result is delivered asynchronously via Erlang message from the thread function.
- Worker objects remain in `BridgeController` until `remove_nerlworker_nif/1` is called.

Operational implication: model state is long-lived across batches for a given `ModelId`.

---

## 9) Extending Torch NIF safely

When adding new NIFs or worker behavior:

1. Register function in `nif_funcs` with exact Erlang name/arity.
2. Validate all Erlang input terms early; return `badarg` on malformed payloads.
3. Keep heavy compute in worker/native thread path, not in lightweight argument parsing.
4. Preserve message contract to Erlang negotiators (`{nerlnif, ...}` tuples).
5. Ensure tensors sent back to Erlang are CPU + contiguous.
6. Add tests under Torch NIF test flows before merging.

---

## 10) Quick troubleshooting checklist

- **NIF not loading**: verify `NERLNET_PATH`, `NERL_BUILD_TYPE`, `NERLTORCH_LIB`, and library existence.
- **Torch CMake failure**: verify `Torch_DIR` / `TORCH_ROOT` so `find_package(Torch)` can resolve.
- **Badarg in encode/decode**: check dtype atom and tensor dimension metadata (`x*y*z == payload length`).
- **No training effect**: confirm `model_path`, shape metadata, optimizer/lr params are present in `TrainParams`.
- **Unexpected fallback outputs**: inspect logs for module load or forward/optimizer warnings.

---

## References

- Erlang NIF docs: https://www.erlang.org/doc/tutorial/nif.html
- Erlang NIF C API reference: https://www.erlang.org/doc/apps/erts/erl_nif.html
- nifpp wrapper: https://github.com/goertzenator/nifpp



