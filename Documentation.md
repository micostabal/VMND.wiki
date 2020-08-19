Modules
=======

## Connected Components(ConComp)
This module contains three functions:
1. <code>graphMaker</code>: Given a list of tuple (of length two containing each of the graph edges) and the number of nodes, creates the incidence matrix (i.e a list of lists containing 1 if an edge exists).
2. <code>getSubsets</code>: Receives two arguments, a list of tuples containing the edges of the graph and an integer that represents the number of nodes of the graph. Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase.
3. <code>MFComponents</code>: Same input parameters as the previous function. Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase, this function is different from getSubsets() since it return all connected compenents and uses the maximum flow algorithm to get connected components.
<br>
There are a few examples of their usage in the __init__.
<br>

## Cuts
This module contains the class <code>Cut</code> and a few other functions involving Lazy constraint creation.
<br>

**Attributes**
  * nonzero: Describes the nonzero coefficients that exist in a lazy constraint added by user. It should be a dictionary whose keys are the model variables defined in the .mps file and the values are the nonzero coefficients from the constraint.
  * sense: can de '<=' or '==' or '>='.
  * rhs: Float or int, is the right hand side of the constraint.

<br>

**Methods**
  * __str__ : Prints in console the constraint.

<br>

The following functions are used to generate lazy constraints to the problems in the Instances folder.
<br>
1. <code>genSubTourLazy</code>: Returns a function that given a dictionary of the solution variables checks if satisfies the subtour elimination constraints of the routing variables. The inputs are the number <code>n</code> of nodes (or retailers), the number of periods <code>H</code> and the number of vehicles <code>K</code>. The arguments <code>mainStVarName</code> and <code>secondStVarName</code> are used to declarate the name that the subtour and visit variables have in the model (for example in IRPCS subtour variables are <code>x</code> and visit variables are <code>y</code>).

2. <code>SubtourElim</code>: Is the classic Gurobi Callback function used to add Lazy Constraints.

3. <code>getCheckSubtour</code>: Has the same arguments as <code>genSubTourLazy</code>, it checks for extra connected components and returns True or False, printing existing subtour. The purpose of this function is Testing.

## Functions

The first important function in this module is <code>powerset</code> which generates a python generator of all subsets contained in a sequence, was previously used as an option to generate all posible cuts.

There are as well plenty of functions that transform the keys of the dictionary of variales into tuples in order to identify the subindexes and add cuts. Some of this functions are <code>transformKey</code>, <code>IRPCStransformKey</code>, <code>keyOpVRP</code>, <code>keyOpTSP</code>, which transform the string keys of each problem to a tuple consisting of the the variable name (<code>y</code>, <code>x</code> or <code>z</code>) and the subindexes as integers.

Finally, there are some functionas that get the variables and constraints from a gurobipy model. This functions are the generators <code>get_expr_coos</code>, <code>get_matrix_coos</code>, <code>get_expr_coos_new</code>, <code>get_matrix_coos_new</code>. The function <code>VisualizeNonZeros</code> Generates a matplotlib plot that visualizes the nonzero elements of the matrix.

The most important function is <code>genClusterNeighborhoods</code>, which uses <code>genAffinityMatrix</code>. This function is used to compute the labels of the variables when created from the constraint-variable cluster.

## Neighborhoods
This module contains the Neighborhood class, which handles the changes, import, export and logging of local search depths (depth and neighborhood are synonyms and these words are used interchangeably).
### Neighborhood Class: 


**Attributes**
  * <code>lowest</code>: (integer) Lowest possible neighborhood number.
  * <code>highest</code>: (integer) Highest possible neighborhood number.
  * <code>depth</code>: (integer) Current depth  of the local search phase.
  * <code>keysList</code>:(list of strings) List containing the model variable's names.
  * <code>neighborhoods</code>:  Description of the instance neighborhoods, parameterizations and fixed variables. Given by the input <code>outerNeighborhoods</code>, which can be either:
    * A dictionary of dictionaries whose keys are the integers associated to each depth and the values are other dictionaries whose keys are the names of the parameterizations and its values are lists or tuples containing the names of the variables fixed in that state. This type of input is used for __Physical Neighborhoods__.
    * A dictionary whose keys are the integers associated to each depth and the values are lists or tuples containing the names of the parameterizations. This type of input is used for __Functional Neighborhoods__.
    
    Each of the keys of this dictionary are the neighborhood numbers, they need to be consecutive integers, otherwise an error occurs. In each of the values of this dictionary there is another dictionary, containing as keys the parameterizations of each of the neighborhoods. The keys of the parameterizations need not to be integers, it suffices to be a hashable Python object (tuple, int, etc...). In the case of __Physical Neighborhoods__ the value asociated to each parameterization is supposed to be a list of strings, each one representing the variable that is fixed in each parameterization.
  
  * <code>useFunction</code>: Indicates if a function will be used to determine when a variable is fixed, i.e if you are using __Functional Neighborhoods__.
  * <code>funNeighborhoods</code>: The function used to determine when a variables is fixed in Local Search. This will only be used if the parameter <code>useFunction</code> is true.

As it is described in [the user's guide](User's-Guide.md), neighborhoods can be given by the user, created or set randomly and in this document you can find many examples to get acquainted with the methods.

**Methods**
  * <code>depth</code> : getter and setter methods.
  * <code>canTncNeigh</code> : Returns boolean indicating whether neighborhood can be increased.
  * <code>resetDepth</code> : changes current depth to the lowest possible, printing a reset message on console.
  * <code>createRandomNeighborhoods</code> : Sets neighborhoods randomly, according to input <code>keysList</code>.
  * <code>importNeighborhood</code>: Sets neighborhoods according to outer dictionary given.
  * <code>exportNeighborhood</code>: Writes current neighborhood in a .txt file (the format is also explained in the other page of the wiki).


<br>
Also this three functions help to build the <code>outerNeighborhoods</code> parameter.

  * <code>importNeighborhoods</code> : Imports neighborhoods from a txt file.
  * <code>genIRPNeighborhoods</code> : Builds the <code>outerNeighborhoods</code> parameter for an IRP instance, provided  the number of nodes <code>n</code>, the number of periods <code>H</code> and the number of vehicles <code>K</code> are given.
  * <code>genIRPNeighborhoods</code> : Builds the <code>outerNeighborhoods</code> parameter for an IRP instance, provided  the number of nodes <code>n</code>, the number of periods <code>H</code> and the number of vehicles <code>K</code> are given, this time with a string key format.

## Others

Contains the function <code>loadMPS</code>, which accepts as input a string containing the path of the mps file. This function was required since some constraints or bounds can be modified to be used by Gurobi. For example, integer variables from the mps model that are bounded in [0, 1] are declared as GRB.BINARY in the gurobi model.

## Testing

This folder contains the file __Test.py__ and a Folder __Logs__ constaining **.testlog** files.

### Test.py

Module designed to check the execution of the heuristic and to output warnings and the succesfull neighborhood explorations.

The file type **.testlog** was created to report the overall process (similar to Gurobi log, but way more succint), the automatic creation of this file can be enabled by setting the parameter __writeTestLog__ of the solver function (in __VMND.py__ file). Once the execution of the heuristic is over, the file is saved in the __Logs__ folder and the testing can be performed. To run the test procedure the following command has to be executed from the windows CMD or anaconda prompt:
```
python Test.py testfile.testlog
```
of course, the file __testfile.testlog__ must be already in the folder.

### The Log Class

The log class is designed to process the __.testlog__ files, it has the followign methods:
* <code>\_\_init\_\_</code>: It takes as parameter a string, which should be the path of the __.testlog__ file.
* <code>run</code>: It processes the input file. A boolean parameter <code>printState</code> can enable a debug step-by-step console print.
* <code>printResults</code>: Prints a summary of the general process: neighborhoods explored and number of succesfull explorations. Also prints warnings if something unexpected occurs.

## VMND

This module contains the implementations of the heuristic. The main funcins are: 
  * <code>testLogUpdate</code>: Function taking as input two parameters, the path and the new Log (both strings). It writes the new Log into the file.
  * <code>gapTimesPlot</code>: Takes as input the gaps times list (of tuples of floats), an attribute of the model instance (<code>model._gapsTimes</code>) and shows its matplotlib plot. 
  * <code>checkVariables</code>: Internal usage. Checks whether all variables in the neighborhoods belong to the loaded mps model.
  * <code>SubtourElimCallback</code>: This is a classic Gurobi subtour elimination Callback. This version includes the separation procedure given by the user through the lazy constraint function. The solver function uses this callback if set for.
  * <code>VMNDCallback</code>: As every valid Gurobi Callback, the arguments of this function are <code>model</code> and <code>where</code>. A very detailed explanation of this function can be found on the section [A detailed Diagram of the callback VMND](Diagrams).
  * <code>localSearch</code>: The input of this function is a gurobipy. <code>Model()</code> object. It modifies internally the attributes of the model accoriding to the result of the local search problems. The local search model is loaded from the .mps file and the lazy constraints are added inmediatly. Afterwards, the variables are fixed iteratively by adding constraints to each variable. Finally, the improved solutions if found are stored in an internal parameter of the model. A very detailed explanation of this function can be found on the section [A detailed Diagram of the callback VMND](Diagrams).
  * <code>solver</code>: It executes the heuristic for a given input model in mps format, its neighborhoods and the separation function. The inputs are the followiing:

    * <code>path</code> : The path where the mps model is located.
    * <code>addLazy</code> : Indicates whether the user will add a separation function to add additional constraints.
    * <code>funLazy</code> : The separation function to be used, if previous argument <code>addLazy</code> is True. 
    * <code>importNeighborhoods</code> : Indicates whether the user will his own neighborhoods or not.
    * <code>importedNeighborhoods</code> : The neighborhoods to be used, if previous argument <code>importNeighborhoods</code> is True.
    * <code>funTest</code> : A function used to corroborate that output valriables meet the expecteed results, in most cases to check subtour errors.
    * <code>callback</code> : The heuristic which is to be used. For VMND heuristic use 'vmnd'. For any other input string pure B&C will be used. 
    * <code>verbose</code> : If true, prints in console the local search and branch and cut log.
    * <code>minBCTime</code> : A float indicating the minimum amount of time that should be spent on Branch and Cut on each iteration of VMND.
    * <code>timeLimitSeconds</code> : A float indicating the time limit executing the model. If this is not desired, this input should be <code>None</code>.
    * <code>writeTestLog</code> : A boolean which enables the creation of a __.testlog__ file, with a summary of the execution of the Heuristic. The summary can be processed by running the __Test.py__ file (in the __Testing__ folder). 
    * <code>plotGapsTime</code> : A boolean that activates the storage of gaps and times every 5 seconds. A plot showing the evolution of the MIPGAP through time is shown at the end of the execution.

  * <code>creator</code>: Loads model from given path.
  
  * <code>compareGaps</code>: This function is not yet ready. Its purpose is to plot and save the perfomance (MIPGap vs time) of both pure B&C and VMND.
