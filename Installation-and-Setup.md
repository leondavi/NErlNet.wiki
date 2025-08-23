<p align="center"><img src="https://github.com/leondavi/NErlNet/blob/master/NerlnetLogo.png" width="150" title="NerlNet"></p>

# Installation and Setup

This guide provides the steps to install and set up the NErlNet framework. These steps should be performed on <font color='red'>**every device**</font> that will host entities of the NErlNet cluster.

## Prerequisites

-   **Erlang/OTP:** Version `25` or newer (tested with 24, 25, 26, 28).
-   **CMake:** Version `3.26` or newer.
-   **GCC/G++:** Version `10.3.0` or newer.
-   **Python:** Version `3.8` or newer.

The `NerlnetInstall.sh` script can automatically install Erlang and CMake from source if they are not already present on your system.

## Installation Steps

1.  **<font color='blue'>Clone the Repository</font>**

    Clone the NErlNet repository and its submodules:
    ```bash
    git clone --recurse-submodules https://github.com/leondavi/NErlNet.git
    ```

2.  **<font color='blue'>Run the Installation Script</font>**

    The installation script, `NerlnetInstall.sh`, prepares the environment.
    ```bash
    sudo ./NerlnetInstall.sh
    ```
    -   Use the `-i` flag to build and install Erlang and CMake from source. This is useful if you don't have the required versions.
        ```bash
        sudo ./NerlnetInstall.sh -i
        ```
    -   Upon successful installation, the `NErlNet` directory will be accessible at `/usr/local/lib/nerlnet-lib`.

3.  **<font color='blue'>Build NErlNet</font>**

    Compile the project using the build script:
    ```bash
    ./NerlnetBuild.sh
    ```

4.  **<font color='blue'>Run Tests</font>**

    After a successful build, it's recommended to run the full flow test to ensure everything is working correctly:
    ```bash
    ./tests/NerlnetFullFlowTest.sh
    ```

5.  **<font color='blue'>Configure Your Experiment</font>**

    NErlNet uses `JSON` files to configure the distributed cluster, the connections between entities, and the experiment flow.
    -   `dc_<name>.json`: Distributed Configuration
    -   `conn_<name>.json`: Connection Map
    -   `exp_<name>.json`: Experiment Flow

    You can create these files manually or use the **NerlPlanner** tool. To launch NerlPlanner, run:
    ```bash
    ./NerlPlanner.sh
    ```
    For more details on configuration, see the [Configuration Files](https://github.com/leondavi/NErlNet/wiki/Network-and-Experiment-Configuration-Json-Files) and [NerlPlanner](https://github.com/leondavi/NErlNet/wiki/NerlPlanner) pages.

6.  **<font color='blue'>Run NErlNet</font>**

    Once the configuration files are ready, you can start the NErlNet application:
    ```bash
    ./NerlnetRun.sh
    ```

7.  **<font color='blue'>Launch the Python API Server</font>**

    On the device designated as the API Server, launch a Jupyter Lab environment to interact with the NErlNet cluster:
    ```bash
    ./NerlnetJupyterLaunch.sh
    ```
    From the Jupyter notebook, you can use the Python API to control the experiment, collect data, and analyze results. Refer to the [Examples](https://github.com/leondavi/NErlNet/wiki/Examples) for more information on using the API.
