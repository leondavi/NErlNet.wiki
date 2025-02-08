## Setting an Experiment
When first cloning the repository, only Nerlnet code is copied. This means that additional setup scripts must be run.  
The ```NerlnetBuild.sh``` script will automatically create and get data from the NerlnetData repo into the inputDataDir. This includes synthetic normal dist. / health / MNist data.

### Reading Data
Nerlnet currently uses 3 data files to run experiments: ```<DATA>_training.csv, <DATA>_prediction.csv, and <DATA>_prediction_test.csv```.  
the training and prediction_test data includes features + labels, while prediction only has the labels.

## Configuring NerlNet

There are 3 kinds of files that a Nerlnet experiment demands.  
```dc_<file name>.json``` Distributed configuration json file, defines the network and device architecture.  
```conn_<file name>.json``` Connection map json file, defines the connection mapping between entities.  
```exp_<file name>.json``` Experiment Flow json file, defines experiment phases (train/predict) and how data is spread across sources.

## Distributed Configuration Json

Distributed Configuration (DC) files define the hardware devices and entities that are hosted on them.  
Entities form a Nerlnet cluster.  
An example for such files can be found in [DistributedConfig](https://github.com/leondavi/NErlNet/tree/master/inputJsonsFiles/DistributedConfig) Directory on repository root folder.

To fill out a distributed configuration file (dc) for NErlNet, it's helpful to break down the structure and purpose of each section.

### 1. NErlNet Settings
This section includes the general settings for the NErlNet system.
```
"nerlnetSettings": {
  "frequency": "50",
  "batchSize": "20"
}
```
* frequency: The frequency at which the system operates.
* batchSize: The size of data batches processed.

### 2. Main Server and API Server
```
"mainServer": {
  "port": "8080",
  "args": ""
},
"apiServer": {
  "port": "8081",
  "args": ""
}
```
* port: The port on which the server operates.
* args: Any additional arguments needed for the server.

### 3. Devices
In NErlNet, "devices" refer to the hardware units or virtual machines that host and run the different entities of the NErlNet cluster. Each device in the network is identified by a unique name and IP address, and it can host one or more entities, such as the main server, API server, clients, routers, and sources.
```
"devices": [
  {"name": "vm1", "ipv4": "10.0.0.6", "entities": "mainServer,apiServer"},
  {"name": "vm2", "ipv4": "10.0.0.16", "entities": "c1,r1,s1"},
  {"name": "vm3", "ipv4": "10.0.0.15", "entities": "c2,s2,r2"},
  {"name": "vm4", "ipv4": "10.0.0.13", "entities": "c3,r3,s3"},
  {"name": "vm5", "ipv4": "10.0.0.7", "entities": "c4,r4,s4"}
]
```
name: The name of the device (starting with small case letter).
ipv4: The IP address of the device.
entities: The components hosted on the device.

### 4. Routers
```
"routers": [
  {"name": "r1", "port": "8090", "policy": "0"},
  {"name": "r2", "port": "8091", "policy": "0"},
  {"name": "r3", "port": "8092", "policy": "0"},
  {"name": "r4", "port": "8093", "policy": "0"}
]
```
* name: The name of the router.
* port: The port on which the router operates.
* policy: The routing policy.

### 5. Sources
```
"sources": [
  {"name": "s1", "port": "8086", "frequency": "30", "policy": "0", "epochs": "1", "type": "0"},
  {"name": "s2", "port": "8087", "frequency": "30", "policy": "0", "epochs": "1", "type": "0"},
  {"name": "s3", "port": "8088", "frequency": "30", "policy": "0", "epochs": "1", "type": "0"},
  {"name": "s4", "port": "8089", "frequency": "30", "policy": "0", "epochs": "1", "type": "0"}
]
```
* name: The name of the source.
* port: The port on which the source operates.
* frequency: The frequency of data generation.
* policy: The policy of sending data to workers (Random, Round Robin, Broadcast).
* epochs: The number of epochs.
* type: The type of source.

## ConnectionMap Json
 
The connectionMap Json file defines the graph of Nerlnet Network.
An example is located in: [inputJsonFiles](https://github.com/leondavi/NErlNet/tree/master/inputJsonFiles)/[ConnectionMap](https://github.com/leondavi/NErlNet/tree/master/inputJsonFiles/ConnectionMap)  

> ConnectionMap - defined as follows
>> \<routerX\> : "List,of,comma,separated,entities,that,are,connected,to,this,router"

### Experiment Flow
Describes the data that the experiment will use. Includes path to data, size of batch, how many batches to send, etc..
CSV Path should describe the data type be followed by ```_train / _predict```

> 1. Batches per source
>> 1. Training: number of batches a source will send to workers during training phase
>> 2. Prediction: number of batches a source will send to workers during prediction phase
> 2. Training: array of sources:
>> 1. source name: which source sends this data
>> 2. workers: which workers this source is responsible for
>> 3. CSV path: the data to send
> 3. Prediction...... same as training
> 4. Statistics

Will soon migrate to be fully controlled in the python Jupyter API.