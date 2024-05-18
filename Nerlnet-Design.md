Add here image of nerlnet structure

## Components:

### API Server:
An API that communicates with Nerlnet main server.  
It gives the user control over the Nerlnet cluster and the experiment flow of it.  
The API Server is a python module that can be used also from a Jupyter notebook.  
The script of [NerlnetJupyterLaunch.sh](https://github.com/leondavi/NErlNet/blob/master/NerlnetJupyterLaunch.sh) opens an environment to use API Server to conduct an Erlang experiment.  
See the help menu from an instance of an APIServer by calling the help method:  
```
   from apiServer import *
   api_server_inst = ApiServer()
   api_server_inst.help()
```

### Main Server:
TODO

### Router:
TODO

### Source:
TODO

### Client:
TODO

### Workers State Machine:  
Worker is an entity in Nerlnet that manages the ML model on the edge.  
The worker has NIF functions that bridges Erlang with Cpp libraries for efficient NN implementation.  
The worker behaving as a state machine with 4 states: Init -> Idle <-> Train <-> Idle <-> Predict.  
The communication of worker with other entities and vice versa is managed by its host client.  

### OpenNN Bridge (NIF):
TODO
Contains:
NerlNIF.cpp - The NIF itself. Converts Erlang commands to C++. Opens new threads for train/predict functions. Creates new modules and maintains the bridgeController singleton.
bridgeController.h - Singleton. Maintains all the modules and their MID in a map.
nifpp.h - External library for that wraps erlang nif with C++ abilities.
erlModule.erl - Erland side of the NerlNIF. Contains train/predict/create functions calls from the Erlang side.