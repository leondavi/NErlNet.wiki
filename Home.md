<p align="center">
  <img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/src_rs/assets/nerlnet_logo_card.png" width="190" alt="Nerlnet">
</p>

<h3 align="center">Distributed machine learning on the edge</h3>

<p align="center">
  <a href="https://leondavi.github.io/NErlNet/">Website</a> ·
  <a href="https://github.com/leondavi/NErlNet">Repository</a> ·
  <a href="https://github.com/leondavi/NErlNet/releases/latest">Latest release</a> ·
  <a href="https://github.com/leondavi/NErlNet/blob/master/docs/CHANGELOG.md">Changelog</a> ·
  <a href="https://discord.gg/xwBTbzER">Discord</a>
</p>

# Welcome to the Nerlnet wiki

Say you have a few small devices (a laptop, two Raspberry Pis, a camera board) and you wonder how well they could learn together. How much data would cross the network? What happens when one link is slow, or one device sees mostly one kind of example? Nerlnet is built to answer questions like these.

You describe a cluster: the devices, the data sources, the routers between them and the neural-network workers each device hosts. Nerlnet deploys it on one laptop or on many real machines, streams data through it, trains and predicts on every worker, and then shows you what happened: how well each model learned, and what the network carried along the way, per worker and per link.

This wiki takes you from installing Nerlnet to running your first experiment in a few minutes, then to designing your own clusters and understanding the ideas behind distributed and federated learning. You do not need to know Erlang, and you do not need several machines to start.

This wiki documents **Nerlnet 1.7.4 "Serotonin"**. New here after an upgrade? Start with [What's new](Whats-New).

## Who Nerlnet is for

Find yourself in the left column:

| You are... | Nerlnet gives you... |
|---|---|
| A **student** learning distributed systems or machine learning | A complete distributed ML system that runs on one laptop and then spreads over a classroom of devices. |
| A **researcher** | Federated and collaborative learning under real network conditions: stragglers, Byzantine clients, quantized and compressed communication, non-IID data, routing and link failures, edge-versus-cloud trade-offs. Every experiment is three JSON files, so it is reproducible and easy to vary. |
| An **engineer** prototyping on-device learning | A way to size links and devices before deployment, with live sensors (cameras, robots, any data producer) streaming into the cluster. |

## What makes it different

- **Real devices, not only simulation.** The same experiment files run on a laptop (`127.0.0.1`), a lab of edge boards or cloud VMs. Move entities between devices and nothing else changes.
- **The network is an experimental variable.** Per-link statistics, network emulation (latency, jitter, bandwidth, loss, outages), router policies and quantized wire formats are built in.
- **Federated learning built in.** FedAvg, FedProx, FedAdam and robust aggregation, in synchronous rounds or buffered so nobody waits (FedBuff), with hierarchical, gossip and fusion topologies (including image tiles), differential privacy, compression in both directions, global loss and accuracy per round, and non-IID partitioning, all declared in JSON.
- **From design to results without glue code.** NerlDesigner designs and validates the cluster, NerlWorld finds your devices, runs experiments and compares results, and the Python API exposes every statistic.
- **Installs in one line, per user.** No root for Nerlnet itself, no system directories.

## Start in three steps

1. **Install.** On macOS, Ubuntu or Debian:

   ```bash
   curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash
   ```

   The guided setup looks at your machine, recommends the right backends, installs everything under `~/.local` and checks the result. Most of the time goes into downloading and building.

   **What you'll see:** a short summary of what was installed, then `nerlnet doctor` reporting PASS for every check. Other systems and every option: [Installation and Setup](Installation-and-Setup).

2. **Run your first experiment.** The [Quick Start](Quick-Start) runs a small cluster (one router, two sources, four workers) on your own computer in a few minutes:

   ```bash
   cd ~/NErlNet
   nerlnet run daemon start --device-ip 127.0.0.1
   nerlnet world examples/local_single_machine     # press "Run experiment"
   ```

   **What you'll see:** NerlWorld draws the cluster as bubbles joined by tubes, batches flow along the links, each worker's loss curve falls, and at the end you get accuracy and confusion matrices for every worker.

3. **Make it yours.** Open the example in [NerlDesigner](NerlDesigner), change the model, the data or the topology, and run it again in [NerlWorld](NerlWorld). The running Nerlnet takes the new experiment without a restart, so trying an idea costs you a minute, not a reinstall.

If anything looks off along the way, [Troubleshooting](Troubleshooting) is organised by the moment problems appear.

## How Nerlnet fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-dark.svg">
  <img alt="Nerlnet architecture: NerlDesigner writes the dc, conn and exp JSON files; NerlWorld or Jupyter talk to the main server through its API endpoint; four routers in a ring carry NerlTensor batches from sources to clients, each hop chosen by the router policy; workers train and predict through libtorch or ONNX Runtime; statistics flow back to the main server." src="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-light.svg" width="100%">
</picture>

- The communication layer is written in **Erlang/OTP**. Every entity (main server, router, source, client) is an HTTP server, and messages travel router to router, each hop chosen by the router policy.
- **Workers** train and predict with **libtorch** or **ONNX Runtime** through native code.
- Experiments are driven from **NerlWorld**, **Jupyter** or a **Python** script, through the main server's API endpoint.
- An experiment is described by three JSON files: the distributed config (`dc_*.json`), the connection map (`conn_*.json`) and the experiment flow (`exp_*.json`).

New to the vocabulary? The [Glossary](Glossary) explains every term in a sentence or two.

## Map of this wiki

Pick the row that matches what you want to do.

### Start here
| Page | Read it when you want to... |
|---|---|
| [What's new](Whats-New) | see what changed in 1.7.4, 1.7.3 and 1.7.2, and how to upgrade |
| [Installation and Setup](Installation-and-Setup) | install, check, upgrade or remove Nerlnet |
| [Quick Start](Quick-Start) | run a complete experiment on one computer |
| [Troubleshooting](Troubleshooting) | fix an installation or run that does not work |
| [FAQ](FAQ) | get short answers to common questions |
| [Glossary](Glossary) | look up a Nerlnet term |

### Using Nerlnet
| Page | Read it when you want to... |
|---|---|
| [NerlDesigner](NerlDesigner) | design clusters, workers, routing and experiments visually, with validation |
| [NerlWorld](NerlWorld) | find your devices, run experiments locally or over SSH, monitor them and compare results |
| [Remote Controller](Remote-Controller) | run NerlWorld on your computer while the main server runs on another host |
| [Examples](Examples) | pick a ready-made experiment to start from |
| [Python API](Python-API) | drive experiments from a script or notebook |

### Concepts, explained for humans
| Page | Read it when you want to... |
|---|---|
| [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained) | understand why and how learning is spread over many machines |
| [Federated Learning Explained](Federated-Learning-Explained) | understand rounds, aggregation, non-IID data and privacy |
| [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge) | see how models on different devices cooperate in Nerlnet |
| [Image Tiles and Fusion](Image-Tiles-and-Fusion) | let several small workers learn from pieces of one image |
| [Transport Layer Explained](Transport-Layer-Explained) | understand how messages travel between entities |
| [Quantization and Wire Precision](Quantization-and-Wire-Precision) | trade precision for bandwidth on the wire |

### Reference
| Page | Contents |
|---|---|
| [Configuration Files](Network-and-Experiment-Configuration-Json-Files) | every section and key of the dc, conn and exp files |
| [Workers](Generic-Worker) | libtorch and ONNX Runtime workers, training parameters |
| [Sensors and Data Sources](Sensors-and-Data-Sources) | CSV sources, source policies, live sensors, image layout |
| [Router Policies](Router-Policies) | shortest path, ECMP, link costs, static routes, QoS, failover |
| [Statistics and Results](Statistics-and-Results) | what is measured, how it is computed and where results go |

### Architecture and internals
| Page | Contents |
|---|---|
| [Nerlnet Design](Nerlnet-Design) | the architecture and its components |
| [Nerlnet App Flow](Nerlnet-App-Flow) | an experiment from deployment to results, and sessions |
| [State Machines](State-Machines) | the state machines of the entities and workers, as figures |
| [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation) | the native layer: NerlTensor, the libtorch and ONNX Runtime bridges |

### Development
| Page | Contents |
|---|---|
| [Development and Contributing](Development-and-Contributing) | building from source, tests, code layout, pull requests |
| [External Libraries](External-Libraries) | the libraries Nerlnet builds on |

### Legacy
| Page | Contents |
|---|---|

## Coming from an older version?

- **From 1.7.3:** nothing to change in your files. You get buffered federated rounds, downlink int8 deltas, global accuracy, gossip consensus, a routing check that covers failover detours, names inside the spheres, and a faster, sturdier link between the API endpoint and the main server. See [What's new](Whats-New#upgrading-from-173).
- **From 1.7.2:** NerlWorld can drive a main server on another host over SSH, uploads and tokens are stricter, and NerlDesigner writes the federated parameter names the runtime reads. See [What's new](Whats-New#upgrading-from-172).
- **From 1.7.1:** `NerlnetBuild.sh` is now `nerlnet build`, accuracy is the share of correctly classified samples, and Nerlnet no longer needs a restart between experiments. See [What's new](Whats-New#upgrading-from-171).
- **NerlMonitor** was removed: NerlWorld monitors running experiments.
- **OpenNN workers** were removed: legacy worker definitions are converted to libtorch models automatically. See [Workers](Generic-Worker).
- The **system-wide link** under `/usr/local/lib/nerlnet-lib` is no longer used, and Nerlnet itself never needs `sudo`. See [Installation and Setup](Installation-and-Setup#migrating-from-nerlnet-16-and-older).
- All devices of a cluster must run Nerlnet 1.7, ideally the same release. Mixed 1.6 and 1.7 clusters are not supported.

## Community and citation

- Questions and discussion: [Discord](https://discord.gg/xwBTbzER). Bugs and proposals: [GitHub issues](https://github.com/leondavi/NErlNet/issues).
- Contributions are welcome: read [CONTRIBUTING.md](https://github.com/leondavi/NErlNet/blob/master/docs/CONTRIBUTING.md) and [Development and Contributing](Development-and-Contributing).
- Datasets used in Nerlnet experiments: [Hugging Face](https://huggingface.co/Nerlnet).
- Academic researchers can use Nerlnet for free, provided they cite the repository. GitHub's "Cite this repository" button uses [CITATION.cff](https://github.com/leondavi/NErlNet/blob/master/CITATION.cff):

  ```bibtex
  @software{Leon_NErlNet,
    author  = {Leon, David and Ben-Shimol, Yehuda},
    title   = {{NErlNet}},
    version = {1.7.4},
    year    = {2026},
    url     = {https://github.com/leondavi/NErlNet}
  }
  ```

Nerlnet is developed by **David Leon**, **Dr. Yehuda Ben-Shimol**, and the community of Nerlnet open-source contributors. It is supported by cloud credits from the Amazon Web Services **AWSOpen** program (2025 to 2027) and Microsoft's **Azure credits for open-source projects** program (2024 to 2025). Nerlnet is released under the [GNU General Public License v3.0](https://github.com/leondavi/NErlNet/blob/master/LICENSE).

## Next steps

- [Installation and Setup](Installation-and-Setup)
- [Quick Start](Quick-Start)
- [What's new](Whats-New)
- [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained)
