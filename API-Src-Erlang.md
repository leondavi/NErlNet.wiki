### Build Process of Erlang 

## NerlServer 

### MainServer

### Router

### Client 

#### erlModule.erl
The file that connects erlang to the NIF.

##### -on_load(init/0).
on_load directive is used get function init called automatically when the module is loaded

##### Functions:

##### init()
Function init in turn calls erlang:load_nif/2 which loads the NIF library and replaces the erlang functions with its native implementation in C++. Uses a relative path for libNerlNIF file (src_cpp/cppBridge/libNerlNIF). This file and the proper path to it are very important for erlang to know where to find the NIF.

##### dList(List)
Makes a double list from integers/doubles. It's important for proper executing train/predict operations.

##### Create module:
For creating a new model
##### module_create(Layers_sizes, Learning_rate, Activation_list, Optimizer, ModelId)
Parameters:
layers_sizes - list
Learning_rate - number (0-1). Usually 1/number_of_samples
Activation_list - list of activation functions for the layers:
enum: ACT_NONE - 0, ACT_IDENTITY - 1, ACT_SIGMOID - 2, ACT_RELU - 3, ACT_LEAKY_RELU - 4, ACT_SWISH - 5, ACT_ELU - 6,
ACT_TANH - 7, ACT_GAUSSIAN - 8, ACT_TOTAL - 9
Optimizer (optional) - default ADAM :
enum: OPT_NONE - 0, OPT_SGD - 1, OPT_MINI_BATCH_SGD - 2, OPT_MOMENTUM - 3, OPT_NAG -4, OPT_ADAGRAD - 5, OPT_ADAM -6
ModelId - MID number

create_module(0, _Layers_sizes, _Learning_rate, _ModelId, _Activation_list, _Optimizer) ->
	exit(nif_library_not_loaded).

This function converts to NIF function (train_predict_create_nif) and implemented their. 

##### Train:

##### train2double(Rows, Cols, Labels, Data_Label_mat, ModelId, ClientPid)

train_predict_create - mode: 0 - model creation, 1 - train, 2 - predict
Rows, Col, Labels - "int". Number of rows and columns of the matrix,
Data_Label_mat - list.  The data and label matrix together as a list.



#### nerlNetStatem.erl

### startMod.erl
Contains test functions.

### ErlBridge

### NerlStateM