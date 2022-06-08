### Architecture Json

Architecture Json files define the hardware devices that participate Nerlnet experiment.<br>
An example for such files can be found in path [NErlNet](https://github.com/leondavi/NErlNet)/[inputJsonFiles](https://github.com/leondavi/NErlNet/tree/master/inputJsonFiles)/[Architecture](https://github.com/leondavi/NErlNet/tree/master/inputJsonFiles/Architecture)/[jsonArch2PC2Workers1Source.json](https://github.com/leondavi/NErlNet/blob/master/inputJsonFiles/Architecture/jsonArch2PC2Workers1Source.json) <br>
The fields the Architecture Json file are:

> 1. NerlnetSettings
>> 1. frequency - defines the frequency that sensors stream data to Nerlnet network.
>> 2. batchSize - The number of samples that a sensor send in a single packet. 
> 2. devices - a list of devices
>> 1. host - device ip address or DNS name. 
>> 2. entities - Names of entities that are hosted by the host. 
>>> Options for entities are: mainServer, clients (by their names e.g., "c1") and sources (by their names, e.g., "s1")
> 3. serverAPI - A single apiServer that communicates with the mainServer
>> 1. host - IP of serverAPI
>> 2. port - port number 
>> 3. args - ? 
> 4. mainServer - The main server of Nerlnet 
>> 1. port - port number
>> 2. args - ? 
> 5. workers
>> 1. name - the name of the worker, e.g. "w1"
>> 2. modelId - ?
>> 3. modelType - ?
>> 4. Scaling Method - select scaling method of the input layer 
>> 5. layerTypesList - Define the type of each layer 
>> 6. layerSizes - Define the size of each layer
>> 7. FederatedMode - ? 
>> 8. 
>>> Definitions for openNN model are located in: [NErlNet](https://github.com/leondavi/NErlNet)/[src_cpp](https://github.com/leondavi/NErlNet/tree/master/src_cpp)/[opennnBridge](https://github.com/leondavi/NErlNet/tree/master/src_cpp/opennnBridge)/[definitionsNN.h](https://github.com/leondavi/NErlNet/blob/master/src_cpp/opennnBridge/definitionsNN.h)


### ConnectionMap Json