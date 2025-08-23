## Components:
### Overview 
Nerlnet is implemented using 3 different languages and 3 main layers as follows:
<p align="left"> <img src="https://github.com/leondavi/NErlNet/assets/18975070/4d046b07-b0ee-424d-9171-1b2b1f0c16f0" width="750"></p>  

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
The Main-Server is a Cowboy HTTP server.
The Main-Server is the orchestrator of Nerlnet. It generates Nerlnet cluster from a distributed configuration (DC json).  Main-Server is controlled by the API server, receiving inputs from user and gathers results of phases (Training/Predictions).  
The main server must be connected with all entities of Nerlnet through its router.  

### Router:
Router is an entity in Nerlnet that connects between entities:
Clients, Sensors, other routers, the main-server and API-server.
The router uses a static routing table that is generated based on graph topology given by user (communication map json) on NerlnetApp initialization stage.
The router communicates with other entities through HTTP protocol.  It is a Cowboy HTTP server.

### Source:
Source streams data to its target workers. It is a state machine with two states: Idle and Casting.
It streams batches in a predefined policy and frequency and batch size (# of samples).
Policies are:  Broadcast, Round-Robin, Random.
Source types are:  
-CSV.  
-USB Camera (not implemented yet).  

![image](https://github.com/leondavi/NErlNet/assets/18975070/19fa3f95-e349-4b58-9027-90cd59463f55)


### Client:
The client is an envelope of workers that allows them communication with other entities or workers.  When worker action requires sending data, it is forwarded to the  client which sends it to the target Nerlnet entity through routers path.
The client is an HTTP Cowboy server and a state machine.
Its state machine syncs workers jobs in each phase and  validates that workers behavior is normal.  
![image](https://github.com/leondavi/NErlNet/assets/18975070/1874c64c-0d78-4883-82a9-a54f033f1441)


### Worker State Machine:  
Worker is an entity in Nerlnet that manages the ML model on the edge. 
The worker has NIF functions that bridges Erlang with Cpp libraries for efficient NN implementation.  
The worker behaving as a state machine with 4 states: Init -> Idle <-> Train <-> Idle <-> Predict.  
The communication of worker with other entities and vice versa is managed by its host client. 
Train/Predict states execute learning/prediction computation and return results to FSM on wait state.   
During wait (train or predict) states new messages are rejected.
![image](https://github.com/leondavi/NErlNet/assets/18975070/298070fb-5c46-4103-b6b6-e6355eaf261c)

#### Controller Function
The worker's behavior can be customized through controller functions (hooks) that are executed at different points in the state machine's lifecycle. These hooks allow for the implementation of custom logic without altering the core worker implementation. Key hooks include:
-   **`Pre-Idle` / `Post-Idle`**: Executed before and after the worker enters the Idle state.
-   **`Pre-Train` / `Post-Train`**: Executed before and after the training phase.
-   **`Pre-Predict` / `Post-Predict`**: Executed before and after the prediction phase.

This allows for flexible and powerful customizations, such as implementing different distributed learning algorithms (e.g., Federated Learning).

#### Streams
Workers process data in streams provided by Sources. The client manages the stream lifecycle:
-   **`Start Stream`**: The client receives a notification to start a stream and forwards it to the relevant worker.
-   **`End Stream`**: When a source finishes sending data, it notifies the client, which in turn informs the worker that the stream has ended.

### OpenNN Bridge (NIF):
The OpenNN Bridge is a core component of NErlNet that connects the Erlang-based distributed system with the high-performance OpenNN C++ library for neural network operations. This is achieved using Erlang's Native Implemented Functions (NIFs).

The bridge is responsible for:
-   Translating commands from Erlang to C++.
-   Managing the lifecycle of neural network models.
-   Executing training and prediction tasks in separate threads to avoid blocking the Erlang scheduler.
-   Converting data structures between Erlang and C++.

Key components of the NIF bridge include:
-   **`NerlNIF.cpp`**: The main NIF file that exposes functions to Erlang and handles the conversion of data types.
-   **`bridgeController.h`**: A singleton that manages all active ML models (workers).
-   **`NerlWorker`**: A class that defines the API between the NIF and the underlying C++ ML library.
-   **`NerlWorkerOpenNN`**: An implementation of `NerlWorker` specifically for the OpenNN library.
-   **`erlModule.erl`**: The Erlang module that calls the NIF functions.