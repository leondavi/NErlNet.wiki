## Setting an Experiment
When first cloning the repository, only Nerlnet code is copied. This means that additional setup scripts must be run.  
The ```NerlnetBuild.sh``` script will automatically create and get data from the NerlnetData repo into the inputDataDir. This includes synthetic normal dist. / health / MNist data.

### Reading Data
Nerlnet currently uses 3 data files to run experiments: ```<DATA>_training.csv, <DATA>_prediction.csv, and <DATA>_prediction_test.csv```.  
the training and prediction_test data includes features + labels, while prediction only has the labels.

## Configuring NerlNet

There are 3 kinds of files that a Nerlnet experiment demands.  
```arch_<file name>.json``` defines the network and device architecture.  
```conn_<file name>.json``` defines the connection mapping between entities.  
```exp_<file name>.json``` defines the experiment flow / what data is in the experiment.

### Architecture Json

Architecture Json files define the hardware devices that participate Nerlnet experiment.<br>
An example for such files can be found in path [inputJsonFiles](https://github.com/leondavi/NErlNet/tree/master/inputJsonFiles)/[Architecture](https://github.com/leondavi/NErlNet/tree/master/inputJsonFiles/Architecture)/[jsonArch2PC2Workers1Source.json](https://github.com/leondavi/NErlNet/blob/master/inputJsonFiles/Architecture/jsonArch2PC2Workers1Source.json)<br>
The fields of the Architecture Json file are:

> 1. NerlnetSettings
>> 1. frequency - defines the frequency that sensors stream data to Nerlnet network.
>> 2. batchSize - The number of samples that a sensor send in a single packet. 
> 2. devices - a list of devices
>> 1. host - device ip address or DNS name. 
>> 2. entities - A string list of comma separated names of entities that are hosted by the host (e.g. "c1,r1,s1"). 
>>> Options for entities are: mainServer, clients (by their names e.g., "c1") and sources (by their names, e.g., "s1")
> 3. serverAPI - A single apiServer that communicates with the mainServer
>> 1. host - IP of serverAPI (Deprecated)
>> 2. port - port number 
>> 3. args - ? 
> 4. mainServer - The main server of Nerlnet 
>> 1. port - port number
>> 2. args - ? 
> 5. workers - List of workers [{\<w1\>},{\<w2\>},...]
>> 1. name - the name of the worker, e.g. "w1"
>> 2. modelId - Deprecated
>> 3. modelType - Neural Network model type: CustomNN, Classification etc.***
>> 4. Scaling Method - select scaling method of the input layer*** 
>> 5. layerTypesList - Define the type of each layer*** 
>> 6. layerSizes - Define the size of each layer
>> 7. FederatedMode - ? 
>> 8. countLimit - ?
>> 9. lossMethod - Define the loss method*** 
>> 10. learningRate - Define the optimizer learning rate
>> 11. optimizer - Select which optimizer should be used***
>> 12. features - ? 
>> 13. labels - ?
>>> *** Enums of openNN fields can be found in: [src_cpp](https://github.com/leondavi/NErlNet/tree/master/src_cpp)/[opennnBridge](https://github.com/leondavi/NErlNet/tree/master/src_cpp/opennnBridge)/[definitionsNN.h](https://github.com/leondavi/NErlNet/blob/master/src_cpp/opennnBridge/definitionsNN.h)
> 6. clients - define the client, a layer of communication that hosts workers 
>> 1. name - name of client
>> 2. port - port number
>> 3. workers - a string list of comma separated names of workers, e.g. "w1,w2,w3"
>> 4. federated - ? 
> 7. sources - List of sources [{\<s1\>},{\<s2\>},...], sources (aka sensors) generates stream of data into Nerlnet Network
>> 1. name - name of source
>> 2. port - port number of source
> 8. routers - List of routers [{\<r1\>},{\<r2\>},...]
>> 1. name - name of router
>> 2. port - port number of router


### ConnectionMap Json
 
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