# Modules:

## Connected Components(ConComp)
This module contains three functions:
1. <code>graphMaker</code>: Given a list of tuple (of length two containing each of the graph edges) and the number of nodes, creates the incidence matrix (i.e a list of lists containing 1 if an edge exists).
2. <code>getSubsets</code>: Receives two arguments, a list of tuples containing the edges of the graph and an integer that represents the number of nodes of the graph. Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase.
3. <code>MFComponents</code>: Same input parameters as the previous function. Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase, this function is differnet from getSubsets() since it return all connected compenents and uses the maximum flow algorithm to get connected components.
<br>
There are a few examples of their usage in the __init__.
<br>

## Cuts
This module contains the class <code>Cut</code> and a few other functions involving Lazy constraint creation.


## Functions



## Main



## Neighborhoods



## Others



## Test



## VMNDproc



## Visualizations

Not available yet, but in the Instance module there are implementations for each particular instance.
