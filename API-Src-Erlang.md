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
This function is called to perform train action with the following parameters:
Rows, Col, Labels - "int". Number of rows and columns of the matrix.
Data_Label_mat - list.  The data and label matrix together as a list.
ModelId - MID number.
ClientPid - Client process id. So we can send back the result (loss function and time).
This function converts the data label list to a list of doubles before sending it to train.
The function cast back to the nerl statem the loss value and the time it takes to perform train.

##### train_predict_create(1, _Rows, _Cols, _Labels, _Data_Label_mat, _ModelId) 
Called by train2double. This function implemented in C++ in the NIF. Perform the training.

##### Predict:

##### predict2double(Data_mat, Rows, Cols, ModelId, ClientPid,CSVname,BatchID)
train_predict_create - mode: 0 - model creation, 1 - train, 2 - predict
This function is called to perform predict action with the following parameters:
Rows, Cols - "int". Number of rows and columns of the matrix.
Data_mat- list. The data matrix as a list.
ModelId - MID number.
ClientPid - Client process id. So we can send back the result (loss function and time).
CSVname - Name of the CSV file from which we got the samples for prediction.
BatchID - ID that represents the number of the current samples batch.
This function converts the data list to a list of doubles before sending it to predict.
The function cast back to the nerl statem the result and the time it takes to perform predict.

##### train_predict_create(2, _Data_mat, _rows, _cols, _ModelId)
Called by predict2double. This function implemented in C++ in the NIF. Perform the prediction.
_Rows, _Col, _ModelId - "ints"
_Data_mat - list

##### set_weights(2, _Matrix, _Bias) 
Set the new weights
_Matrix, _Bias - lists

##### get_weights(0)
Get the weights

##### There are more functions for testing popruses.

#### startMod.erl
Contains test functions.

#### NerlStateM
The state machine of the worker. Called by clientStatem. Calls erlModule that in turns calls the NerlNIF.

-record(nerlNetStatem_state, {clientPid, features, labels, myName, modelId, nextState, missedSamplesCount = 0, missedTrainSamples= []}).

##### init({ClientPID, MyName, {Layers_sizes, Learning_rate, ActivationList, Optimizer, ModelId, Features, Labels}})
Initialization of the stateM and module creation.
The init process parameters:
ClientPID - Client PID, the calling process.
MyName - Name of the stateM.
Layers_sizes - List of layers sizes.
Learning_rate - Number (0-1). Usually 1/number_of_samples.
ActivationList - List of activation functions: enum: ACT_NONE - 0, ACT_IDENTITY - 1, ACT_SIGMOID - 2, ACT_RELU - 3, ACT_LEAKY_RELU - 4, ACT_SWISH - 5, ACT_ELU - 6,
ACT_TANH - 7, ACT_GAUSSIAN - 8, ACT_TOTAL - 9
Optimizer - enum: OPT_NONE - 0, OPT_SGD - 1, OPT_MINI_BATCH_SGD - 2, OPT_MOMENTUM - 3, OPT_NAG -4, OPT_ADAGRAD - 5, OPT_ADAM -6
ModelId - Model ID number.
Features - Number of features in the data set.
Labels - Number of labels in the data set.

##### State idle
In this state we wait for an action:
{training} - Go from idle to train.
{predict} - Go from idle to predict.
Else - Same state idle.

##### State wait
Waiting for receiving results or loss function. We need this state because we cannot continue to train or predict the same module while we perform actions on it.
If we get nan or inf from loss function - Error, loss function too big for double. Means that we our not converging with the current parameters.
If we get another command while we in this state. We put it to our nextState parameter in our record. So we can go to this state after finishing the last action. If we got a new sample, we count it as missed one.

##### State train
{sample, SampleListTrain} - In this state we get the samples list and send it to train in a new process.
{idle} - Go from train to idle.
{predict} - Go from train to predict.
Else - Same state train, not supposed to be.

##### State predict
{sample,CSVname, BatchID, SampleListPredict} - In this state we get the samples list and send it to predict in a new process.
CSVname - Name of the CSV file from which we got the samples for prediction.
BatchID - ID that represents the number of the current samples batch.
{idle} - Go from predictto idle.
{training} - Go from predict to train.
Else - Same state predict.





