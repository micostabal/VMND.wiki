Modules:
1.- ConComp.py: This module contains two functions:
	- graphMaker(list<tuple<int, int>> edges, int n): Given a list of tuple (of length two containing each of the graph edges) and the number of nodes, creates the incidence matrix.
	- getSubsets(list<tuple<int, int>>, int): Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase.
	- MfComponents(list<tuple<int, int>>, int): Returns a list of lists, each one representing the connected components of the graph that don't contain the zero vertex or the "depot". This is used to obtain how many cuts are needed in the B&C phase, this function is differnet from getSubsets() since it return all connected compenents and uses the maximum flow algorithm to get connected components.

There are a few example in the __min__.

2.- Cuts.py: contains the Cut class and the function genSubTourLazy.

Cut:
Attributes:
	- nonzero(dictionary<string : float>): Describes the nonzero coefficients that exist in a lazy constraint added by user.
	- sense (string): can de '<=' or '==' or '>='.
	- rhs (float) the right hand side of the constraint.
Methods:
	- __str__(void): prints in console the constraint.

genSubTourLazy((int) n, (int) H, (int) K) Returns a function that given a dictionary of the solution variables checks if satisfies the subtour elimination constraints of the routing variables.

3.- Functions.py: ---- 0 ----

3.- Main.py: ---- 0 ----

5.- Neighborhoods.py: This module contains the Neighborhoods class and several functions.
--
Neighborhoods(class):
Attributes:
	- (int) lowest: Lowest possible neighborhood number.
	- (int) highest: Highest possible neighborhood number.
	- (int) depth: Current depth of the local search phase.
	- (list of strings) keysList: List containing the model variable's names.
	- (dictionary) neighborhoods <(int) number of neighborhood, (dictionary) <(string) parametrization , (list of ints) fixed model varaibles> >: Description of the instance neighborhoods, parametrizations and fixed varaibles.
Methods:
	- getdepth() and setdepth((int) newdepth)
	- resetDepth() sets the current depth to the minimum.
	- createRandomNeighborhoods(): sets neighborhoods attribute to random given the keysList.
	- importNeighborhoods(outerNeighborhoods on): sets the nneighborhood's descpription to the one recieved by the user.
	- exportNeighborhoods((string) name): Writes the neighborhood object as a .txt file with the format given by Format.txt
---
importNeighborhood((string) path): Return a Neighborhoods instance of the .txt file in path if it has the format given by Format.txt

6.- Others.py: Contains the function loadMPS().
loadMPS((string)path) Returns the gurobi model of the path.


7.- Test.py: ---- 0 ----

8.- VMNDproc.py: ---- 0 ----

9.- Visualizations.py: ---- 0 ----