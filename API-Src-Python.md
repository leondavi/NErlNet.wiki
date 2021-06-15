## Python Modules 

### BuildScript.py
Builds all the project and creates shared file.
It has 1 argument with 2 options:
build_cpp_f = False (default)
clean_f = False (default)
if arg (the argument for the script) is cpp=True or cpp=1, then build_cpp_f = true and it's starts to compile the files.
if arg (the argument for the script) is clean or clean=True or clean=1, then clean_f = true and it's starts to clean all the compiled files tree.

#### Build Cpp
Compiles all the C++ files in our project and creates libNerlNIF.so file.
Uses scons to compile the files.

#### Build Erlang
Compiles all the Erlang files in our project using rebar3 (parameters are in rebar.config file).

##### rebar.config
NErlNet/src_erl/Communication_Layer/http_Nerlserver/rebar.config
Defines cowboy path: from git://github.com/ninenines/cowboy.git
And defines the path for erlang files.


### NerlNetController.py
A test file to start our project. Define parameters and actions that are sent to the server.
Actions:

#### init1 - updateCSVtrain
Sends http request to the server (by ip address and port number) with the following information: CSV file path for the train process, workers and sources names.

#### init2 - updateCSVpredict
Sends http request to the server (by ip address and port number) with the following information: CSV file path for the predict process, workers and sources names.

#### training - clientsTraining
Sends http request to the server (by ip address and port number) with a train request.

#### predict - clientsPredict
Sends http request to the server (by ip address and port number) with a predict request.

#### start Casting - startCasting
Sends http request to the server (by ip address and port number) with a start Casting request for specified sources.
Then the sources should start sending the data from the csv file to the workers threw the routers in a specified frequency and number of samples each time.

#### stop Casting - stopCasting
Sends http request to the server (by ip address and port number) with a stop Casting request for specified sources.
Then the sources should stop sending the data from the csv file to the workers threw the routers.


### SConstruct
Defines the parameters and flags for the compiling procces of C++ files. Compiles in optimised mode -O2.
We can set a debug mode (CPPFLAGS = '-g') to compile with debug information.

