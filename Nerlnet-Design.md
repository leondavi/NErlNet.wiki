Add here image of nerlnet structure

## Components:

### Python Server:
An interactive programmable UI to construct experiments.

### Main Server:
The interaction point of NerlNet with the python UI / API.

### Router:
A simple Erlang gen_server that gets messages, decodes them, and passes them on as needed.

### Source:
A data source/sensor. At setup it gets the data that is to be transferred during the experiment, and does so according to the system parameters.

### ClientStatem:

### nerlNetStatem:
The state machine of the worker. Gets train/predict/create commands from the main server and calls erlModule functions accordingly sends back the results threw client Statem.

### ErlBridge (NIF):
Contains:
NerlNIF.cpp - The NIF itself. Converts Erlang commands to C++. Opens new threads for train/predict functions. Creates new modules and maintains the bridgeController singleton.
bridgeController.h - Singleton. Maintains all the modules and their MID in a map.
nifpp.h - External library for that wraps erlang nif with C++ abilities.
erlModule.erl - Erland side of the NerlNIF. Contains train/predict/create functions calls from the Erlang side.