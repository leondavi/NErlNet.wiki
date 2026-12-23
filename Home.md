<p align="center">
  <img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/src_rs/assets/nerlnet_logo_card.png" width="190" alt="Nerlnet">
</p>

<h3 align="center">Distributed machine learning on the edge</h3>

<p align="center">
  <a href="https://leondavi.github.io/NErlNet/">Website</a> ·
  <a href="https://github.com/leondavi/NErlNet">Repository</a> ·
  <a href="https://github.com/leondavi/NErlNet/releases/tag/v1.7.1">Latest release (1.7.1)</a> ·
  <a href="https://github.com/leondavi/NErlNet/blob/master/docs/CHANGELOG.md">Changelog</a> ·
  <a href="https://discord.gg/xwBTbzER">Discord</a>
</p>

# Welcome to the Nerlnet wiki

Nerlnet is an open-source framework for researching and deploying **distributed machine learning on IoT and edge devices**. You describe a cluster (devices, data sources, routers, and the neural-network workers they host) and Nerlnet deploys it on one machine or many, streams data through it, trains and predicts on every worker, and reports what happened: loss, accuracy, messages, throughput and drops, per worker and per link. This wiki explains how to install Nerlnet, run your first experiment, design your own clusters, and understand the ideas behind distributed and federated learning.

This wiki documents **Nerlnet 1.7 "Serotonin"**. The released version is 1.7.1. Features that arrive with the upcoming 1.7.2 are marked **New in 1.7.2**.

## Who Nerlnet is for

| You are... | Nerlnet gives you... |
|---|---|
| A **student** learning distributed systems or machine learning | A complete distributed ML system that runs on one laptop and then spreads over a classroom of devices. |
| A **researcher** | Federated and collaborative learning under real network conditions: stragglers, Byzantine clients, quantized and compressed communication, non-IID data, edge-versus-cloud trade-offs. Every experiment is three JSON files, so it is reproducible and easy to vary. |
| An **engineer** prototyping on-device learning | A way to size links and devices before deployment, with live sensors (cameras, robots, any data producer) streaming into the cluster. |

## What makes it different

- **Real devices, not only simulation.** The same experiment files run on a laptop (`127.0.0.1`), a lab of edge boards or cloud VMs. Move entities between devices and nothing else changes.
- **The network is an experimental variable.** Per-link statistics, network emulation (latency, jitter, bandwidth, loss) and quantized wire formats are built in.
- **Federated learning built in.** FedAvg, FedProx, FedAdam and robust aggregation, with hierarchical, gossip and fusion topologies, differential privacy, compression and non-IID partitioning, all declared in JSON.
- **From design to results without glue code.** NerlDesigner designs and validates the cluster, NerlWorld runs it and compares results, and the Python API exposes every statistic.
- **Installs per user.** No `sudo`, no system directories.

## Start in three steps

1. **Install.** On Linux or macOS, follow [Installation and Setup](Installation-and-Setup). In short:

   ```bash
   git clone --recurse-submodules https://github.com/leondavi/NErlNet.git && cd NErlNet
   ./NerlnetInstall.sh        # guided, per-user install (no sudo)
   nerlnet doctor             # checks that everything works
   ```

   **New in 1.7.2:** a single command installs Nerlnet on macOS, Debian and Ubuntu:
   `curl -fsSL https://leondavi.github.io/NErlNet/install.sh | bash`

2. **Run your first experiment.** The [Quick Start](Quick-Start) runs a small cluster (one router, two sources, four workers) on your own computer in a few minutes:

   ```bash
   nerlnet run daemon start --device-ip 127.0.0.1
   nerlnet world examples/local_single_machine     # press "Run experiment"
   ```

3. **Make it yours.** Open the example in [NerlDesigner](NerlDesigner), change the model, the data or the topology, and run it again in [NerlWorld](NerlWorld).

## How Nerlnet fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-dark.svg">
  <img alt="Nerlnet architecture: NerlDesigner writes the dc, conn and exp JSON files; NerlWorld or Jupyter talk to the main server through its API endpoint; sources stream NerlTensor batches through routers to clients, whose workers train and predict; statistics flow back to the main server." src="https://raw.githubusercontent.com/leondavi/NErlNet/master/docs/assets/nerlnet-architecture-light.svg" width="100%">
</picture>

- The communication layer is written in **Erlang/OTP**. Every entity (main server, router, source, client) is an HTTP server.
- **Workers** train and predict with **libtorch** or **ONNX Runtime** through native code.
- Experiments are driven from **NerlWorld**, **Jupyter** or a **Python** script, through the main server's API endpoint.
- An experiment is described by three JSON files: the distributed config (`dc_*.json`), the connection map (`conn_*.json`) and the experiment flow (`exp_*.json`).

New to the vocabulary? The [Glossary](Glossary) explains every term in one or two sentences.

## Map of this wiki

### Start here
| Page | Read it when you want to... |
|---|---|
| [Installation and Setup](Installation-and-Setup) | install, check, upgrade or remove Nerlnet |
| [Quick Start](Quick-Start) | run a complete experiment on one computer |
| [Troubleshooting](Troubleshooting) | fix an installation or run that does not work |
| [FAQ](FAQ) | get short answers to common questions |
| [Glossary](Glossary) | look up a Nerlnet term |

### Using Nerlnet
| Page | Read it when you want to... |
|---|---|
| [NerlDesigner](NerlDesigner) | design clusters, workers and experiments visually, with validation |
| [NerlWorld](NerlWorld) | run experiments locally or over SSH, monitor them and compare results |
| [Examples](Examples) | pick a ready-made experiment to start from |
| [Python API](Python-API) | drive experiments from a script or notebook |

### Concepts, explained for humans
| Page | Read it when you want to... |
|---|---|
| [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained) | understand why and how learning is spread over many machines |
| [Federated Learning Explained](Federated-Learning-Explained) | understand rounds, aggregation, non-IID data and privacy |
| [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge) | see how models on different devices cooperate in Nerlnet |
| [Transport Layer Explained](Transport-Layer-Explained) | understand how messages travel between entities |
| [Quantization and Wire Precision](Quantization-and-Wire-Precision) | trade precision for bandwidth on the wire |
| [Nerlnet Design](Nerlnet-Design) | learn the architecture and components |
| [Nerlnet App Flow](Nerlnet-App-Flow) | follow an experiment from start to results |

### Reference
| Page | Contents |
|---|---|
| [Configuration Files](Network-and-Experiment-Configuration-Json-Files) | every section and key of the dc, conn and exp files |
| [Workers](Generic-Worker) | libtorch and ONNX Runtime workers, training parameters |
| [Sensors and Data Sources](Sensors-and-Data-Sources) | CSV sources, source policies, live sensors |
| [Statistics and Results](Statistics-and-Results) | what is measured and where results go |
| [Router Policies](Router-Policies) | ECMP, link costs, static routes, QoS, failover (**New in 1.7.2**) |

### Development
| Page | Contents |
|---|---|
| [Development and Contributing](Development-and-Contributing) | building from source, tests, code layout, pull requests |
| [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation) | the native layer: NerlTensor, the libtorch and ONNX Runtime bridges |
| [External Libraries](External-Libraries) | the libraries Nerlnet builds on |

### Legacy
| Page | Contents |
|---|---|
| [NerlPlanner](NerlPlanner) | the former Python planner (deprecated) and how to move to NerlDesigner |

## Coming from an older version?

- **NerlPlanner** is deprecated: `./NerlnetPlanner.sh` now opens NerlDesigner. See [NerlPlanner](NerlPlanner).
- **NerlMonitor** was removed: NerlWorld monitors running experiments.
- **OpenNN workers** were removed: legacy worker definitions are converted to libtorch models automatically. See [Workers](Generic-Worker).
- The **system-wide link** under `/usr/local/lib/nerlnet-lib` is no longer used and nothing needs `sudo`. See [Installation and Setup](Installation-and-Setup#migrating-from-nerlnet-16-and-older).
- All devices of a cluster must run Nerlnet 1.7. Mixed 1.6 and 1.7 clusters are not supported.

## Community and citation

- Questions and discussion: [Discord](https://discord.gg/xwBTbzER). Bugs and proposals: [GitHub issues](https://github.com/leondavi/NErlNet/issues).
- Contributions are welcome: read [CONTRIBUTING.md](https://github.com/leondavi/NErlNet/blob/master/docs/CONTRIBUTING.md) and [Development and Contributing](Development-and-Contributing).
- Datasets used in Nerlnet experiments: [Hugging Face](https://huggingface.co/Nerlnet).
- Academic researchers can use Nerlnet for free, provided they cite the repository. GitHub's "Cite this repository" button uses [CITATION.cff](https://github.com/leondavi/NErlNet/blob/master/CITATION.cff):

  ```bibtex
  @software{Leon_NErlNet,
    author  = {Leon, David and Ben-Shimol, Yehuda},
    title   = {{NErlNet}},
    url     = {https://github.com/leondavi/NErlNet}
  }
  ```

Nerlnet is developed by **David Leon**, **Dr. Yehuda Ben-Shimol**, and the community of Nerlnet open-source contributors. It is supported by cloud credits from the Amazon Web Services **AWSOpen** program (2025 to 2027) and Microsoft's **Azure credits for open-source projects** program (2024 to 2025). Nerlnet is released under the [GNU General Public License v3.0](https://github.com/leondavi/NErlNet/blob/master/LICENSE).

## Next steps

- [Installation and Setup](Installation-and-Setup)
- [Quick Start](Quick-Start)
- [Distributed Machine Learning Explained](Distributed-Machine-Learning-Explained)
