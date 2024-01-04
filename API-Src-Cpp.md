### Compilation Procedure
Generating shared library (so).
We need to run ./build.sh to start compiling NerlNIF.
build.sh - Runs a python script - BuildScript.py
BuildScript.py - Build Cpp part of the script compiles all the cpp files including this ones.

### NerlNIF: 
Converts Erlang terms to C++ type terms. Adding a cross API between an Erlang module to cppSANN AI library.
(future support is planned for Openn and ONNX models transfer).

### bridgeController.h:
cppBridgeController  - A singleton that contains a map with all the models created and their MID.

static cppBridgeController *instance - This is the only instance in our NIF.

std::unordered_map<unsigned long, std::shared_ptr<SANN::Model>> _MidNumModel; // <Mid,Model struct>

MID - Model ID. Identifies the model in the map. This is the key to access the models.

We can get/create first instance. We can add modules to the map and run operation on models by their MID number.


### NerlNIF.cpp

#### nifpp.h
Include file that extend the ability of a NIF to use C++ type conversions

#### Important functions and structs:

#### Struct CreateModelParam
Contains all the parameters of a Model:
 Optimizer (optional) - default ADAM
 Learning_rate - number (0-1). Usually 1/number_of_samples
 Train_set_size - percentage number. Usually 70%-80%. Represents the portion of the data that we train. not in use.
 Activation_list (optional) - list
 layers_sizes - list in erlang. represents the layers sizes of the neural network

#### Struct TrainParam 
Contains all the parameters to train a Model:
 rows, col - Represents the rows and columns of the data matrix
 labels - Represents the label portion of the label matrix from the data_label matrix
 mid - model id number
 data_Label_mat - list in erlang. Represents tha data and the label matrix (last columns) together
 tid - unique thread identification
 pid - unique erlang process identification

#### struct PredictParam
Contains all the parameters for the prediction action:
 Predict mode parameters struct
 rows, col - Represents the rows and columns of the data matrix
 mid - model id number
 data_mat - The data matrix without the labels
 tid - unique thread identification
 pid - unique erlang process identification

#### Get weights
static ERL_NIF_TERM get_weights_nif(ErlNifEnv* env, int argc, const ERL_NIF_TERM argv[])
returns the weights of the model as a list.

#### Set weights
static ERL_NIF_TERM set_weights_nif(ErlNifEnv* env, int argc, const ERL_NIF_TERM argv[])
set new weights to the model.

#### ----- Threaded functions -----

#### static void* predictFun(void *arg)
Predict function - runs on a separate thread (thread_create).
This function performs the predict operation. It gets:
PredictParam* predictPtr - Which is a struct with all the needed parameters for the prediction operation.
It sends back (enif_send) to the calling process in erlang a tuple: the prediction result as a list and the time took for predicting in cppSANN in mili seconds.

#### static void* trainFun(void *arg)
Train function - runs on a separate thread (thread_create).
This function performs the train operation.
TrainParam* trainPtr - Which is a struct with all the needed parameters for the train operation.
It gets as a parameter a list from erlang as a vector in C++ and converts it to MATRIXXD (from Eigen library), Which then is used for training in cppSANN.
For this conversion we use Map function from Eigen library to make it more efficient, without copying the data again.
It sends back (enif_send) to the calling process in erlang a tuple: the loss value as a double and the time took for training in cppSANN in mili seconds.

#### ----------------

#### static ERL_NIF_TERM train_predict_create_nif(ErlNifEnv* env, int argc, const ERL_NIF_TERM argv[])
The main NIF function (The NIF starts executing here).
All terms of type ERL_NIF_TERM belong to an environment of type ErlNifEnv.
The lifetime of a term is controlled by the lifetime of its environment object.
All API functions that read or write terms has the environment that the term belongs to as the first function argument.
It gets a few parameters:
mode = 0 - model creation, 1 - train, 2 - predict
For each mode there are more parameters according to train/predict/create structs. It converts them to the appropriate types and start the train/predict threads or create function for module train/predict/creation and returns to the calling process from erlang.

#### ErlNifFunc nif_funcs
Describes a NIF by its name in erlang, arity, implementation in c/c++ (ERL_NIF_TERM) and dirty nif flag.
```
static ErlNifFunc nif_funcs[] = {
    {"train_predict_create", 6, train_predict_create_nif,ERL_NIF_DIRTY_JOB_CPU_BOUND}, // For train
    {"train_predict_create", 5, train_predict_create_nif,ERL_NIF_DIRTY_JOB_CPU_BOUND}, // For predict
    {"create_module", 6, train_predict_create_nif, ERL_NIF_DIRTY_JOB_CPU_BOUND}, // For module create. scheduler
    {"cppBridgeControllerDeleteModel", 1, cppBridgeControllerDeleteModel_nif}, // Delete model by mid
    {"get_weights", 1, get_weights_nif}, // Get weights
    {"set_weights", 3, set_weights_nif} // Set weights
};
```





### Erlang NIF and nifpp Explanation

Nerlnet NIF is based on [nifpp wraper](https://github.com/goertzenator/nifpp) that wraps [Erlang NIF](https://www.erlang.org/doc/tutorial/nif.html).

Several functions, and explanation about them, that appear in Nerlnet NIF implementation: 

``` static int load(ErlNifEnv* env, void** priv, ERL_NIF_TERM load_info) ```. 
This function is not in use.  
load_info is the second argument to erlang:load_nif/2.
*priv_data can be set to point to some private data if the library needs to keep a state between NIF calls.
enif_priv_data returns this pointer. *priv_data is initialized to NULL when load is called.
The library fails to load if load returns anything other than 0. load can be NULL if initialization is not needed.


``` int enif_thread_create((char*) name, char* tid, void* func, void* args, void* opts) ```. 
Start a thread with trainFun function to train the model in a separate thread
int enif_thread_create(char *name, ErlNifTid *tid, void * (*func)(void *), void *args, ErlNifThreadOpts *opts)
name - A string (array of chars) that identifies the created thread.  
       It is used to identify the thread in planned future debug functionality.
tid - A pointer to a thread identifier variable.
func - A pointer to a function to execute in the created thread.
arg - A pointer to argument to the func function.
opts - A pointer to thread options to use or NULL.
Returns 0 on success, otherwise an errno value is returned to indicate the error.
The newly created thread begins executing in the function pointed to by func, and func is passed arg as argument.
When erl_drv_thread_create returns, the thread identifier of the newly created thread is available in *tid.
opts can be either a NULL pointer, or a pointer to an ErlDrvThreadOpts structure.
If opts is a NULL pointer (0), default options are used, otherwise the passed options are used.
            
``` ERL_NIF_INIT(erlModule, nif_funcs, load, NULL, NULL, NULL) ```.  
This is the magic macro to initialize a NIF library.  It is to be evaluated in global file scope.
ERL_NIF_INIT(MODULE, ErlNifFunc funcs[], load, NULL, upgrade, unload)
MODULE -  The first argument must be the name of the Erlang module as a C-identifier. It will be stringified by the macro.
ErlNifFunc - The second argument is the array of ErlNifFunc structures containing name, arity, and function pointer of each NIF.
load -  is called when the NIF library is loaded and no previously loaded library exists for this module.
NULL - The fourth argument NULL is ignored. It was earlier used for the deprecated reload callback which is no longer supported since OTP 20.
The remaining arguments are pointers to callback functions that can be used to initialize the library.
They are not used in this simple example, hence they are all set to NULL.

## Refrences  
- [Erlang NIF Functions Explanation]( https://manpages.ubuntu.com/manpages/trusty/man3/erl_nif.3erl.html)
