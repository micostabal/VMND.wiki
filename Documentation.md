# Modules:

## Connected Components(ConComp)
This module contains three functions:
1. <code>graphMaker </code>: Given a list of tuple (of length two containing each of the graph edges) and the number of nodes, creates the incidence matrix.
2. <code>getSubsets </code>: Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase.
3. <code>MFComponents </code>: Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase, this function is differnet from getSubsets() since it return all connected compenents and uses the maximum flow algorithm to get connected components.
## Cuts

## Functions

## Main

## Neighborhoods

## Others

## Test

## VMNDproc

## Visualizations