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
1. <code>genSubTourLazy</code>: Returns a function that given a dictionary of the solution variables checks if satisfies the subtour elimination constraints of the routing variables. The inputs are the number <code>n</code> of nodes (or retailers), the number of periods <code>H</code> and the number of vehicles <code>K</code>. The arguments <code>mainStVarName</code> and <code>secondStVarName</code> are used to declarate the name that the subtour and visit variables have in the model (for example in IRPCS subtour variables are <code>x</code> and visit varaibles are <code>y</code>).

2. <code>SubtourElim</code>: Is the classic Gurobi Callback function used to add Lazy Constraints.

3. <code>getCheckSubtour</code>: Has the same arguments as <code>genSubTourLazy</code>, it checks for extra connected components and return True or False, printing existing subtour. The purpose of this function is checking.

## Functions

The first important function in this module is <code>powerset</code> which generates a list of all subsets contained in a sequence, was previously used as an option to generate all posible cuts.

There are as well plenty of functions that transform the keys of the dictionary of variales into tuples in order to identify the subindexes and add cuts. Some of this functions are <code>transformKey</code>, <code>IRPCStransformKey</code>, <code>keyOpVRP</code>, <code>keyOpTSP</code>, which transform the string keys of each problem to a tuple consisting of the the variable name (<code>y</code>, <code>x</code> or <code>z</code>) and the subindexes as integers.

Finally, there are some functionas that get the varaibles and constraints from a gurobipy model. This functions are the generators <code>get_expr_coos</code>, <code>get_matrix_coos</code>, <code>get_expr_coos_new</code>, <code>get_matrix_coos_new</code>. The function <code>VisualizeNonZeros</code> Generates a matplotlib plot that visualizes the nonzero elements of the matrix.

The most important function is <code>genClusterNeighborhoods</code>, which uses <code>genAffinityMatrix</code>. This function is used to compute the labels of the variables when created from the constraint-variable cluster.

## Main

Contains just an example of the usage of the VMND heuristic on an IRP instance. To successfully run this module, instances of IRP must be loaded from [OS Brescia](http://or-brescia.unibs.it/instances) IRP instance library and put in the folder DATFiles, since the format of those files is .dat .

## Neighborhoods
This module contains the Neighborhood class, which handles the changes and notifications, import and export of local depth searches (depth and neighborhood are synonyms and these words are used interchangeably).
<br>

### Neighborhood Class: 


**Attributes**
  * <code>lowest</code>: (integer) Lowest possible neighborhood number.
  * <code>highest</code>: (integer) Highest possible neighborhood number.
  * <code>depth</code>: (integer) Current depth of the local search phase.
  * <code>keysList</code>:(list of strings) List containing the model variable's names.
  * <code>neighborhoods</code>:  Description of the instance neighborhoods, parameterizations and fixed variables. Given by the input <code>outerNeighborhoods</code>. Can be either:
    * A dictionary of dictionaries whose keys are the integers associated to each depth and the values are other dictionaries whose keys are the names of the parameterizations and its values are lists or tuples containing the names of the variables fixed in that state. This type of input is used for __Physical Neighborhoods__.
    * A dictionary whose keys are the integers associated to each depth and the values are lists or tuples containing the names of the parameterizations. This type of input is used for __Functional Neighborhoods__.
  * <code>useFunction</code>: Indicates if a function will be used to determine when a variable is fixed.
  * <code>funNeighborhoods</code>: The function used to determine when a varaibles is fixed in Local Search. This will only be used if the parameter <code>useFunction</code> is True.


As it is described in User's Guide, neighborhoods can be given by the user, created or set randomly.

<br>
The <code>neighborhoods</code> attribute requires an additional explanation (see example below). Each of the keys of this dictionary are the neighborhood numbers, they need to be consecutive integers, otherwise an error occurs. In each of the values of this dictionary there is another dictionary, containing as keys the parameterizations of each of the neighborhoods. Notice that in the example below, the keys of the parameterizations need not to be integers (in the second neighborhood the keys are are tuples), it suffices to be hashable. The value asociated to each parameterization is supposed to be a list of strings, each one representing the varaible that is fixed in each parameterization. 


```
outerExample = {
1: {
    1 : ['var1', 'var2', 'var3'],
    2 : ['var4', 'var5', 'var6']
},
2: {
    (0, 1) : ['var7', 'var8', 'var9'],
    (1, 2) : ['var10', 'var11', 'var12']
   }
}
```

<br>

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

## Test

This module is still being constructed, it has a <code>unittest</code> for the correctness of subtour elimination of the IRP instance.

## VMNDproc

This module contains the implementations of the heuristic. The termination *proc* indicates this is a *procedural* version of this code. Another OOP version was also developed and a proper comparison of the execution times will soon be made in order to discard a significant worse version.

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

  * <code>creator</code>: Loads model from given path.
  
  * <code>compareGaps</code>: This function is not yet ready. Its purpose is to plot and save the perfomance (MIPGap vs time) of both pure B&C and VMND.
