# External Libraries

Your security team asked what Nerlnet depends on, or you saw `cowboy` in a log and wondered why it is there. This page answers both. Nerlnet stands on the shoulders of excellent open-source projects; here is each one, what it does for Nerlnet, and how it reaches your machine.

The good news: you rarely install any of these by hand. the guided installer (`./NerlnetInstall.sh`, or the one-line install) detects what your machine already has, recommends what is missing, downloads pinned and checksum-verified archives, and fetches the git submodules.

**What you will learn**

- Which external libraries each Nerlnet layer depends on
- Which versions the installer pins by default
- Which libraries are no longer used

---

## Communication layer (Erlang)

| Library | Role in Nerlnet | How it is obtained |
|---|---|---|
| [Erlang/OTP](https://www.erlang.org/) | Runtime of the whole communication layer: every entity is an Erlang process with its own HTTP server. OTP 25 or newer with development headers (`erl_nif.h`); **28 recommended**. | System package (the installer prints the command), Homebrew on macOS, or `--erlang-from-source` |
| [Cowboy](https://github.com/ninenines/cowboy) | Small, fast HTTP server. Every entity (main server, routers, sources, clients) and the device initiator on port 8484 run a Cowboy listener. Pinned to tag 2.13.0. | rebar3 dependency (`src_erl/NerlnetApp/rebar.config`) |
| [jsx](https://github.com/talentdeficit/jsx) | JSON encoding and decoding of the DC and conn files and of status replies. Tag v3.1.0. | rebar3 dependency |
| [Rebar3](https://github.com/erlang/rebar3) | Erlang build tool: compiles `nerlnetApp`, builds the release, runs the EUnit tests. | git submodule `src_erl/rebar3` (bootstrapped by the installer when no rebar3 is on PATH) |

## Native layer (C++)

| Library | Role in Nerlnet | How it is obtained |
|---|---|---|
| [LibTorch](https://docs.pytorch.org/cppdocs/index.html) | The C++ core of PyTorch: the primary worker backend (layer-spec DSL and TorchScript models, training and prediction on CPU, CUDA and Apple MPS). Default version 2.5.1 (2.2.2 on Intel Macs). | `./NerlnetInstall.sh` detects your hardware and recommends a variant (CPU; the newest pinned CUDA build your NVIDIA driver supports: 12.4, 12.1 or 11.8; MPS on Apple Silicon), downloads it and verifies its pinned SHA-256; or reuse an existing install, including a Python `torch` (`--torch-root`, `--torch-from-pip`) |
| [ONNX Runtime](https://onnxruntime.ai/) | Second worker backend: runs `.onnx` models on CPU, CoreML (Apple), CUDA / TensorRT (NVIDIA); on-device training with the dedicated training packages. Default version 1.32.0 (1.23.2 on Intel Macs, 1.19.2 for training builds). | recommended by the installer where it fits (with CoreML on Apple Silicon, CUDA 12 when the CUDA runtime is installed, on aarch64 boards, or alone on low memory or disk); `./NerlnetInstall.sh --infra onnx` or `--infra all` (pinned SHA-256), `--onnx-root`, or `--onnx-from-brew` on macOS |
| [nifpp](https://github.com/goertzenator/nifpp) | C++ wrapper of the Erlang NIF API: converts between Erlang terms and C++ types (vectors, tuples, maps, binaries) instead of the C-style API. Used by every Nerlnet NIF. | git submodule `src_cpp/nifpp` |
| [Simple Cpp Logger](https://github.com/nadrino/simple-cpp-logger) | Lightweight logger of the native code. | git submodule `src_cpp/simple-cpp-logger` |
| [OpenCV](https://opencv.org/) (optional) | `VideoCapture` for the `camera` sensor driver of the source NIF. Built only when found (`-DNERL_OPENCV=AUTO`, the default) or forced with `ON`. | system package |
| [CMake](https://cmake.org/) | Build system of the native libraries. 3.16.3 or newer (3.26+ recommended, 4.x supported). | system package, or `--cmake-binary` (official binary into your prefix) |

## Control layer (Python)

The Python virtual environment (`~/.local/lib/nerlnet/venv`) is created by the installer from `src_py/requirements.txt`:

| Library | Role in Nerlnet |
|---|---|
| [Flask](https://flask.palletsprojects.com/), Flask-RESTful | The `ApiServer` receiver: the HTTP server on the `apiServer` port that receives acknowledgements, results and statistics from the main server |
| [requests](https://requests.readthedocs.io/), urllib3 | The `ApiServer` transmitter: commands to the main server and `/sendJsons` to the devices |
| [NumPy](https://numpy.org/), [pandas](https://pandas.pydata.org/) | Datasets, partitioning, results and statistics tables |
| [scikit-learn](https://scikit-learn.org/) | Confusion matrices and model metrics |
| [Matplotlib](https://matplotlib.org/), [seaborn](https://seaborn.pydata.org/) | Plots of loss curves, confusion matrices, batch status |
| [NetworkX](https://networkx.org/) | Graph utilities (cluster visualization) |
| [huggingface_hub](https://github.com/huggingface/huggingface_hub) | `ApiServer.list_datasets()` / `download_dataset()` from the [Nerlnet organization](https://huggingface.co/Nerlnet) on Hugging Face |
| [IPython](https://ipython.org/), ipywidgets, comm, [JupyterLab](https://jupyter.org/) | Notebooks (`nerlnet jupyter`) |

Device discovery (`nerlnet discover`, `src_py/apiServer/nerl_discovery.py`) needs only the Python standard library, so it runs with any `python3`, without the virtual environment. PyTorch itself is not required by the `ApiServer`; install it (extra `torch`) only to build or export models in Python. The ONNX tools in `src_py/onnxTools` use `onnx`, `onnxruntime` and `onnxscript` when you export models.

## Desktop apps (Rust)

NerlDesigner and NerlWorld are built with [Rust](https://www.rust-lang.org/) (installed with rustup; the installer builds the apps when a toolchain is present) and the immediate-mode GUI library [egui](https://github.com/emilk/egui) with eframe, plus crates such as egui_plot, serde and serde_json. On Linux they need the usual GUI system libraries (X11 / Wayland, GTK for file dialogs).

## Tests and CI

[GitHub Actions](https://github.com/features/actions) runs the CI on Ubuntu 24.04 (Erlang/OTP 28) and macOS 14; Python tests use [pytest](https://pytest.org/); Rust tests use `cargo test` and `cargo clippy`. See [Development and Contributing](Development-and-Contributing).

## No longer used

| Library | Status |
|---|---|
| [OpenNN](https://github.com/Artelnics/opennn) | Removed in Nerlnet 1.7.0. Worker definitions written for it are converted to libtorch models automatically. |
| [cppSANN](https://github.com/leondavi/cppSANN) | Deprecated long before 1.7; not used. |
| Python GUI stack of NerlMonitor | NerlMonitor was removed; NerlWorld replaces it. |

## Next steps

- [Installation and Setup](Installation-and-Setup): how the installer obtains and verifies these libraries
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation): how the native libraries are used
- [Development and Contributing](Development-and-Contributing)
