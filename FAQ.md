# Frequently Asked Questions

Short answers to the questions new users ask most often, with links to the pages that explain more. If your question is about something that does not work, see [Troubleshooting](Troubleshooting) first.

## Getting started

### What is Nerlnet, in one sentence?
An open-source framework that deploys a distributed machine learning cluster (data sources, routers and neural-network workers) on one machine or many real devices, runs training and prediction on it, and measures both the models and the network. See [Home](Home) and [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained).

### Do I need several machines to try it?
No. Every entity can run on one computer, using the address `127.0.0.1`. The [Quick Start](Quick-Start) runs a complete cluster on a laptop in a few minutes. When you are ready, the same experiment files spread over several devices by giving each device its real IPv4 address.

### Which operating systems are supported?
Linux (x86_64 and aarch64; Ubuntu 22.04+, Debian 12+, Fedora/RHEL 9+, Arch, openSUSE) and macOS 13+ (Apple Silicon; Intel Macs with older libtorch and ONNX Runtime versions). Windows is not a supported platform. See [Installation and Setup](Installation-and-Setup#requirements).

### Do I need `sudo` or root?
No. Nerlnet 1.7 installs per user into `~/.local` and never runs `sudo`. The only step that may need an administrator is installing missing system packages (compiler, CMake, Erlang, Python); the installer prints the exact command and lets you decide. On macOS, Homebrew installs them without `sudo`.

### What is the fastest way to install?
From a clone: `./NerlnetInstall.sh`, then `nerlnet doctor`. **New in 1.7.2:** on macOS, Debian and Ubuntu, `curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash` does it in one line. See [Installation and Setup](Installation-and-Setup).

### Do I have to write the JSON files by hand?
No. [NerlDesigner](NerlDesigner) designs clusters, workers and experiment flows visually and validates them as you go. The files stay plain JSON, so you can also edit them by hand or generate them from scripts. The [Configuration Files](Network-and-Experiment-Configuration-Json-Files) page documents every key.

### Desktop apps, Jupyter or Python: which should I use?
Whichever you like; they read and write the same files. [NerlWorld](NerlWorld) is the easiest way to run, monitor and compare experiments. Jupyter (`nerlnet jupyter`) and the [Python API](Python-API) give full programmatic control and are convenient for scripted studies.

## Models and backends

### Which machine learning libraries do workers use?
Two backends: **libtorch** (the C++ library behind PyTorch) and **ONNX Runtime**. You choose them at install time (`--infra torch|onnx|all`) and per model in the distributed config. See [Workers](Generic-Worker).

### libtorch or ONNX Runtime: which should I choose?
Start with libtorch (the default): you can describe models layer by layer in NerlDesigner, train on CPU, CUDA or Apple MPS, and all but the ONNX examples use it. Choose ONNX Runtime if you already have `.onnx` models or want CoreML on macOS. On-device training with ONNX Runtime needs a training build (`--onnx-training`, Linux).

### Can I use my own PyTorch model?
Yes, in two ways: describe it in the layer DSL (`torch_model_spec`, which NerlDesigner's layer designer writes for you), or export it from Python as a TorchScript file (`torch.jit.script(model).save("model.pt")`) and reference the file. For ONNX Runtime workers, use an `.onnx` file; NerlDesigner can also export a libtorch model to ONNX. Details: [Workers](Generic-Worker) and the [torchBridge reference](https://github.com/leondavi/NErlNet/blob/master/src_cpp/torchBridge/Readme.md).

### Can workers use a GPU?
Yes. libtorch workers run on CUDA (Linux, with a CUDA build of libtorch) and Apple MPS (Apple Silicon); set `device` in the model's training parameters (`auto`, `cpu`, `cuda`, `cuda:N` or `mps`). ONNX Runtime workers can use CUDA on Linux and CoreML on macOS. The installer detects your hardware and picks matching builds.

### Can I run Nerlnet on a Raspberry Pi or another ARM board?
Linux on aarch64 is supported. ONNX Runtime has ready-made aarch64 builds; for libtorch, point the installer at an existing aarch64 libtorch (`--torch-root DIR`) or the one inside an installed Python `torch` (`--torch-from-pip`). The build detects a Raspberry Pi and tunes for it automatically.

### What happened to OpenNN workers?
OpenNN was removed in 1.7.0. Worker definitions written for it keep working: they are converted to libtorch models when the cluster starts. `python3 src_py/autogen/legacy_worker_converter.py convert-dc <dc.json> -o <dc_torch.json>` rewrites a distributed config with native libtorch entries.

## Distributed and federated learning

### Does Nerlnet support federated learning?
Yes, built in. Strategies: FedAvg, FedProx, FedAvgM, FedAdam, FedYogi, FedAdagrad, and robust aggregation (median, trimmed mean, Krum, Multi-Krum). Paradigms: federated (server and clients), hierarchical (edge aggregators), gossip (no server) and fusion (combining predictions). Plus local or central differential privacy, compressed updates and non-IID data partitioning. You declare a collaboration in the distributed config, or let NerlDesigner's wizard create one. See [Federated Learning Explained](Federated-Learning-Explained) and [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md).

### Is the network real or simulated?
Real. Every entity is an HTTP server, and messages really travel between processes and machines. On top of that, you can emulate network conditions per link (latency, jitter, bandwidth, loss, queue limits) in the connection map, so you can study poor networks in a lab. See [Transport Layer Explained](Transport-Layer-Explained).

### Can I reduce the bandwidth used by data batches?
Yes. Batches (NerlTensors) can travel as `float32`, `float16`, `bfloat16`, `uint8` or `int8`; set the wire type per source in the experiment flow, and workers adapt with `model_dtype`. Federated model updates have their own compression options. See [Quantization and Wire Precision](Quantization-and-Wire-Precision).

### How large can a cluster be?
The repository ships experiments from a single machine up to 13-device studies (for example `examples/tiles3_mnist_example`). The size is limited by your devices and network, not by a fixed number in Nerlnet. See [Examples](Examples).

## Running experiments

### Do I need to restart Nerlnet between experiments?
In 1.7.1, yes: `nerlnet run daemon restart` (with the same `--device-ip` you started with). **New in 1.7.2:** no. Each deployment is a session, and a running Nerlnet accepts one experiment after another; `api.end_session()` ends the current session on every device. See [docs/Discovery.md](https://github.com/leondavi/NErlNet/blob/release/1.7.2/docs/Discovery.md#sessions).

### How do the devices know which part of the cluster they are?
Each device looks up its own IPv4 address in the distributed config. Give it with `--device-ip`, or list your network prefix (for example `192.168.`) in `config/subnets.nerlconfig`. For single-machine experiments use `--device-ip 127.0.0.1`.

### Can I find the Nerlnet devices on my network automatically?
**New in 1.7.2:** yes, `nerlnet discover` lists the machines running Nerlnet on your LAN with their version, state, session and backends. The Python API offers the same with `api.discover()`.

### Where do datasets go?
Datasets downloaded with `api.download_dataset()` are stored in `~/.cache/nerlnet/data` (`$NERLNET_DATA_DIR`). In an experiment flow, `csvFilePath` may be relative to the experiment file, start with `~`, or use `$NERLNET_DATA_DIR`. The datasets used in Nerlnet experiments are published on [Hugging Face](https://huggingface.co/Nerlnet).

### What is measured?
Loss per worker and batch, predictions (confusion matrices, accuracy, F1 and other model performance statistics), federated rounds, and communication statistics (messages, bytes, batches sent, received and dropped) for every entity and link. See [Statistics and Results](Statistics-and-Results).

### Do all devices need the same Nerlnet version?
Yes, they should run the same release. Nerlnet 1.7 does not work together with 1.6.

## Project

### Is NerlPlanner still available?
NerlPlanner is deprecated and replaced by NerlDesigner: `./NerlnetPlanner.sh` opens NerlDesigner, and `./NerlnetPlanner.sh --classic` keeps the classic planner only for legacy OpenNN-format files. See [NerlPlanner](NerlPlanner).

### What license is Nerlnet under? Can I use it for research?
Nerlnet is released under the [GNU General Public License v3.0](https://github.com/leondavi/NErlNet/blob/master/LICENSE). Academic researchers can use it for free, provided they cite the repository; GitHub's "Cite this repository" button uses [CITATION.cff](https://github.com/leondavi/NErlNet/blob/master/CITATION.cff).

### Who develops Nerlnet?
David Leon, Dr. Yehuda Ben-Shimol, and the community of Nerlnet open-source contributors. The project is supported by cloud credits from the Amazon Web Services AWSOpen program and Microsoft's Azure credits for open-source projects program.

### How can I get help or contribute?
Ask on [Discord](https://discord.gg/xwBTbzER), report bugs in [GitHub issues](https://github.com/leondavi/NErlNet/issues), and read [Development and Contributing](Development-and-Contributing) before opening a pull request.

## See also

- [Glossary](Glossary)
- [Troubleshooting](Troubleshooting)
- [Quick Start](Quick-Start)
