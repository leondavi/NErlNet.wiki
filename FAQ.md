# Frequently Asked Questions

You have a question and would rather not read a whole guide to answer it. This page collects the questions people ask most often, each with a short, honest answer and a link to the page that explains more. If something does not work, [Troubleshooting](Troubleshooting) is the faster route.

## Getting started

### What is Nerlnet, in one sentence?
An open-source framework that deploys a distributed machine learning cluster (data sources, routers and neural-network workers) on one machine or many real devices, runs training and prediction on it, and measures both the models and the network. See [Home](Home) and [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained).

### Do I need several machines to try it?
No. Every entity can run on one computer at the address `127.0.0.1`. The [Quick Start](Quick-Start) runs a complete cluster on a laptop in a few minutes. When you are ready, the same experiment files spread over several devices once you give each device its real IPv4 address.

### Which operating systems are supported?
Linux (x86_64 and aarch64; Ubuntu 22.04+ and Debian 12+ with the guided installer, Fedora/RHEL 9+, Arch and openSUSE with a manual install) and macOS 13+ (Apple Silicon; Intel Macs with older libtorch and ONNX Runtime versions). Windows is not supported. See [Installation and Setup](Installation-and-Setup#requirements).

### What is the fastest way to install?
On macOS, Debian and Ubuntu, one line:

```bash
curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
```

It clones Nerlnet into `~/NErlNet`, detects your hardware, recommends a setup, installs and builds everything, and runs `nerlnet doctor`. From a clone, `./NerlnetInstall.sh` runs the same guided setup. See [Installation and Setup](Installation-and-Setup).

### Do I need `sudo` or root?
No. Nerlnet installs per user into `~/.local`. The only step that may need an administrator is installing missing system packages (compiler, CMake, Erlang, Python). On Debian and Ubuntu the installer shows the exact `sudo apt-get` command and runs it only if you say yes; on macOS, Homebrew installs them without `sudo`.

### What happened to `NerlnetBuild.sh`?
It was merged into the installer in 1.7.2, with the same options. Use `nerlnet build` or `./NerlnetInstall.sh build`.

### Do I have to write the JSON files by hand?
No. [NerlDesigner](NerlDesigner) designs clusters, workers and experiment flows visually and validates them as you go. The files stay plain JSON, so you can also edit them by hand or generate them from scripts. [Configuration Files](Network-and-Experiment-Configuration-Json-Files) documents every key.

### Desktop apps, Jupyter or Python: which should I use?
Whichever you like; they read and write the same files. [NerlWorld](NerlWorld) is the easiest way to run, monitor and compare experiments. Jupyter (`nerlnet jupyter`) and the [Python API](Python-API) give full programmatic control and suit scripted studies.

### Why are the entities called `router_1`, `source_1`, `client_1`, `worker_1`?
Readable names make a cluster easier to follow, so the beginner examples use them (plus `fed_server` for the federated server worker), and NerlDesigner names everything it creates the same way: a new project, the FL wizard, and the Add and Duplicate buttons. Older files with short names such as `r1` or `w1` still load and run unchanged; names are free text.

## Models and backends

### Which machine learning libraries do workers use?
Two backends: **libtorch** (the C++ library behind PyTorch) and **ONNX Runtime**. You choose them at install time (`--infra torch|onnx|all`) and per model in the distributed config. See [Workers](Generic-Worker).

### libtorch or ONNX Runtime: which should I choose?
If you are unsure, accept the installer's recommendation. libtorch lets you describe models layer by layer in NerlDesigner and train on CPU, CUDA or Apple MPS, and all but the ONNX examples use it. Choose ONNX Runtime if you already have `.onnx` models, want CoreML on macOS, or run on a small ARM board. On-device training with ONNX Runtime needs a training build (`--onnx-training`, Linux).

### Can I use my own PyTorch model?
Yes, in two ways: describe it in the layer DSL (`torch_model_spec`, which NerlDesigner's layer designer writes for you), or export it from Python as a TorchScript file (`torch.jit.script(model).save("model.pt")`) and reference the file. For ONNX Runtime workers, use an `.onnx` file; NerlDesigner can also export a libtorch model to ONNX. Details: [Workers](Generic-Worker) and the [torchBridge reference](https://github.com/leondavi/NErlNet/blob/master/src_cpp/torchBridge/Readme.md).

### Can workers use a GPU?
Yes. libtorch workers run on CUDA (Linux, with a CUDA build of libtorch) and Apple MPS (Apple Silicon); set `device` in the model's training parameters (`auto`, `cpu`, `cuda`, `cuda:N` or `mps`). ONNX Runtime workers can use CUDA on Linux and CoreML on macOS. The installer detects your hardware and picks matching builds.

### Can I train on images?
Yes. An image travels as one row of pixels in CHW order (channels, then rows, then columns), and the worker reshapes it with `input_tensor_shape`, for example `[50, 1, 28, 28]` for a batch of 50 grey 28x28 images. To split images into tiles that several small workers learn from together, see [Image Tiles and Fusion](Image-Tiles-and-Fusion).

### Can I run Nerlnet on a Raspberry Pi or another ARM board?
Linux on aarch64 is supported, and the installer recommends ONNX Runtime there (it has ready-made aarch64 builds). For libtorch, point the installer at an existing aarch64 libtorch (`--torch-root DIR`) or the one inside an installed Python `torch` (`--torch-from-pip`). The build detects a Raspberry Pi and tunes for it automatically.

### What happened to OpenNN workers?
OpenNN was removed in 1.7.0. Worker definitions written for it keep working: they are converted to libtorch models when the cluster starts. `python3 src_py/autogen/legacy_worker_converter.py convert-dc <dc.json> -o <dc_torch.json>` rewrites a distributed config with native libtorch entries.

## Distributed and federated learning

### Does Nerlnet support federated learning?
Yes, built in. Strategies: FedAvg, FedProx, FedAvgM, FedAdam, FedYogi, FedAdagrad, and robust aggregation (median, trimmed mean, Krum, Multi-Krum). Paradigms: federated (server and clients), hierarchical (edge aggregators), gossip (no server, with an optional final consensus) and fusion (combining predictions). Rounds can be synchronous or, since 1.7.4, buffered and asynchronous (FedBuff), so fast devices never wait for slow ones. Plus local or central differential privacy, compressed updates in both directions, global loss and accuracy per round, and non-IID data partitioning. You declare a collaboration in the distributed config, or let NerlDesigner's wizard create one. See [Federated Learning Explained](Federated-Learning-Explained) and [docs/DistributedLearning.md](https://github.com/leondavi/NErlNet/blob/master/docs/DistributedLearning.md).

### Does FedProx work with libtorch workers?
Yes, since 1.7.2. libtorch workers apply the proximal term on every optimizer update. Before 1.7.2 they ignored `fedprox_mu`, so FedProx behaved exactly like FedAvg; rerun older FedProx comparisons if they used libtorch workers.

### My devices are very uneven. Do the fast ones have to wait for the slowest?
Not since 1.7.4. With `"round": {"mode": "buffered"}` a federated collaboration has no rounds to wait for: every client keeps training, and the server blends every `buffer_size` updates as they arrive, counting stale updates a little less. Deadlines and `min_clients` still help in the default synchronous mode. See [Federated Learning Explained](Federated-Learning-Explained#nobody-waits-buffered-aggregation).

### Do all federated clients end with the same model?
With `round.final_sync: true` (the default), clients whose data ends in the same round end the phase with the same model; a client whose data ends earlier keeps the model of its own final round. In buffered mode, final sync flushes the buffer so every finishing client ends on one model. Gossip peers end on their own models unless you set `topology.final_consensus: "average"` (1.7.4), which makes every peer end with the same model. See [Federated Learning Explained](Federated-Learning-Explained).

### Is the network real or simulated?
Real. Every entity is an HTTP server, and messages really travel between processes and machines. On top of that you can emulate network conditions per link (latency, jitter, bandwidth, loss, queue limits, outages) in the connection map, so you can study poor networks in a lab. See [Transport Layer Explained](Transport-Layer-Explained).

### Can I control how messages are routed?
Yes. Since 1.7.2 each router follows a policy: shortest path or equal-cost multipath (ECMP), with optional link costs, static routes, quality of service and failover around dead links. See [Router Policies](Router-Policies).

### Can I reduce the bandwidth used by data batches?
Yes. Batches (NerlTensors) can travel as `float32`, `float16`, `bfloat16`, `uint8` or `int8`; set the wire type per source in the experiment flow, and workers adapt with `model_dtype`. Federated model updates have their own compression options. See [Quantization and Wire Precision](Quantization-and-Wire-Precision).

### How large can a cluster be?
The repository ships experiments from a single machine up to a 13-device study (`examples/tiles3_mnist_example`). The size is limited by your devices and network, not by a fixed number in Nerlnet. See [Examples](Examples).

## Running experiments

### Do I need to restart Nerlnet between experiments?
No, not since 1.7.2. Each deployment is a *session*. When an experiment ends, the devices tear it down and wait for the next one, so you can run experiment after experiment, or a whole sweep, on one start. NerlWorld ends the session after each run for you; from Python, call `api.end_session()` or `api.set_auto_end_session(True)`. With 1.7.1 devices you still need `nerlnet run daemon restart` between experiments. See [Nerlnet App Flow](Nerlnet-App-Flow).

### Can I run NerlWorld on my laptop while the main server runs somewhere else?
Yes, since 1.7.3. NerlWorld logs in to the main server's host over SSH (with your key, never a password), starts `nerlnet bridge` there, uploads the inputs once and fetches the results back. The run belongs to the host, so it keeps going if your connection drops or you close NerlWorld, and you can reattach later. See [Remote Controller](Remote-Controller).

### Can I save a trained model and continue later?
Yes. `api.save_models()` saves every worker's model on its device and `api.load_models()` loads it back (libtorch workers); the train param `init_checkpoint` starts the workers of a new experiment from saved weights. See [Python API](Python-API#saving-and-loading-models).

### How do the devices know which part of the cluster they are?
Each device looks up its own IPv4 address in the distributed config. Give it with `--device-ip`, or list your network prefix (for example `192.168.`) in `config/subnets.nerlconfig`. For single-machine experiments use `--device-ip 127.0.0.1`.

### Can I find the Nerlnet devices on my network automatically?
Yes. `nerlnet discover` lists the machines running Nerlnet on your LAN with their version, state, session and backends. NerlDesigner has a **Discover hosts** panel, NerlWorld a **Discover & map** step, and the Python API offers `api.discover()`. Discovery needs UDP and TCP port 8484 open between the machines.

### Which ports does Nerlnet use?
Port 8484 on every device: TCP for the device's control endpoint (`/status`, deployments, sessions) and UDP for discovery. Each entity (main server, API endpoint, routers, sources, clients) listens on the port you give it in the distributed config; those ports must be free on their device and reachable from the other devices of the cluster.

### Where do datasets go?
Datasets downloaded with `api.download_dataset()` are stored in `~/.cache/nerlnet/data` (`$NERLNET_DATA_DIR`). In an experiment flow, `csvFilePath` may be relative to the experiment file, start with `~`, or use `$NERLNET_DATA_DIR`. The datasets used in Nerlnet experiments are published on [Hugging Face](https://huggingface.co/Nerlnet).

### What is measured?
Loss per worker and batch; predictions (confusion matrices, accuracy as the share of correctly classified samples, F1 and other per-class statistics, or MSE, RMSE, MAE and R2 for regression); federated rounds; training and prediction time per worker; and communication statistics (messages, bytes, batches sent, received and dropped) for every entity, router and link. See [Statistics and Results](Statistics-and-Results).

### A request to the main server answers `409 Busy`. What does it mean?
Since 1.7.4 the main server refuses, with `409 Busy: main server refused the request, <reason>`, what it cannot do while the sources are casting: a phase update, a data upload or a start of casting. Usually two clients (two notebooks, or a notebook and NerlWorld) drive the same main server at once. Wait for the running phase to finish, or end the session, and try again. See [Troubleshooting](Troubleshooting#running-experiments).

### Can another machine on the network disturb my run?
The API endpoint accepts results from any host by default. On a shared network, set `NERLNET_RECEIVER_ALLOWED_HOSTS=devices` (the device IPs of the current dc file) or a list of addresses and networks before starting Jupyter or NerlWorld (new in 1.7.4). Do not use `devices` when the main server reaches you through NAT or a container bridge. Control requests to the devices have their own token and allow-list. See [Troubleshooting](Troubleshooting#several-machines).

### Do all devices need the same Nerlnet version?
They should run the same release. Nerlnet 1.7 does not work together with 1.6, devices older than 1.7.2 ignore the router-policy settings, and devices older than 1.7.4 cannot decode downlink `delta_int8`. `nerlnet discover` shows each device's version, and the apps flag mismatches.

## Project

### What license is Nerlnet under? Can I use it for research?
Nerlnet is released under the [GNU General Public License v3.0](https://github.com/leondavi/NErlNet/blob/master/LICENSE). Academic researchers can use it for free, provided they cite the repository; GitHub's "Cite this repository" button uses [CITATION.cff](https://github.com/leondavi/NErlNet/blob/master/CITATION.cff).

### Who develops Nerlnet?
David Leon, Dr. Yehuda Ben-Shimol, and the community of Nerlnet open-source contributors. The project is supported by cloud credits from the Amazon Web Services AWSOpen program and Microsoft's Azure credits for open-source projects program.

### How can I get help or contribute?
Ask on [Discord](https://discord.gg/xwBTbzER), report bugs in [GitHub issues](https://github.com/leondavi/NErlNet/issues), and read [Development and Contributing](Development-and-Contributing) before opening a pull request.

## Next steps

- [What's new in 1.7.4](Whats-New)
- [Glossary](Glossary)
- [Troubleshooting](Troubleshooting)
- [Quick Start](Quick-Start)
