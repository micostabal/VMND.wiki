
To give a much more arbitrary example, we will use [binkar10_1.mps](https://miplib.zib.de/instance_details_binkar10_1.html), and solve it with VMND with both user-given neighborhoods and automatically created neighborhoods. This code can be copy/pasted or can be found in the Instances folder __ArbitraryMIPExample.py__.

## Boilerplate code and Imports

As we saw in the previous example, we will asume we are in the Instances folder (otherwise path should be modified relatively), and we must import the parent directory with the modules __VMNDproc__ and __Neighborhood__. Also, we need the functions <code>read</code> and the <code>Model</code> class from <code>gurobipy</code>.

```
import sys
import os
sys.path.append(os.path.pardir)
from VMNDproc import solver
from Neighborhood import Neighborhoods, varClusterFromMPS
from gurobipy import *
```

## Creation of the MPS File
First we put the downloaded mps file inside the MIPLIB (__binkar10_1.mps__ is already inside) folder and declare a string variable to this path.
```
path = os.path.join( os.path.pardir, 'MIPLIB', 'binkar10_1.mps' )
```


## Creation on the Neighborhoods

### Cluster Neighborhoods
First we will explain the __Cluster Neighbrohoods__, which automatically creates neighborhoods given a mps file. To use this function <code>varClusterFromMPS</code> must be imported from the __Neighborhood__ module. This function loads the mps and creates a graph whose nodes are the model's variables and its edges are weighted with the amount of common constraints of both variables. Once this graph is built, we use the function <code>SpectralClustering</code> from __sklearn__ to create a given number of clusters (given by <code>numClu</code>) with the weights of the graph, which can be interpreted as an "affinity matrix" of the nodes. Finally, the labels of each node induce the neighborhoods, so in each depth of Local Search we set free just one cluster of variables and fix the rest of the graph. Because of this design, each neighborhood has just one parameterization.
```
nbhs = varClusterFromMPS(path, numClu = 5, varFilter = None)
```
The input <code>varFilter</code> is a function which (if given) filters the varaibles that the graph considers while reading the mps file. As this is a very expensive algorithm (the spectral clustering is cuadratic in memory), it is recomended to define wisely this parameter.

### Neighborhoods created by the user: Functional Neighborhoods
If a user wishes to build neighborhoods of its own for a mps model this is a very practical way of doing this. Firstly we need to load the model and get its list of varaibles:
```
m = read(path)
klist = list( map( lambda var: var.VarName, m.getVars() ) )
```
If you print this list, you shall get:
```
['C0001', ..., 'C2298']
```
Once we have all the names of the varaibles on <code>klist</code>, we declare the <code>outerNeighborhoods</code> parameter, which in the case of __Functional Neighborhoods__, it consists of a dictionary whose keys are the consecutive integers corresponding to each neighborhood and the values are tuples who contain the names of that depth's parameterizations.

```
outerNbhs = {
    i : (0, ) for i in range(1, 6)
}
```
The final argument of the <code>Neighborhoods</code> parameterization is the function to be used. In this case we defined 5 neighborhoods, with only one parameterization each. We can see in this function how the variable <code>num</code> stores the number of the varaible (the name without the prefix <code>'C'</code> as an integer) and the if/else sentences return True if the varaible is be fixed.
```
def funNbhs(varName, depth, param):
    num = int(varName.lstrip('C'))
    if depth == 1:
        # Free if lower or equal than 500
        return num > 500
    elif depth == 2:
        # Free from 501 to 1000
        return depth < 501 or depth > 1000
    elif depth == 3:
        # Free from 1001 to 1500
        return  depth < 1001 or depth > 1500
    elif depth == 4:
        # Free from 1501 to 2000
        return  depth < 1501 or depth > 2000
    elif depth == 5:
        # Free from 2001 to 2298
        return depth < 2001
    else:
        # An error is raised if varaible is not in the correct format.
        print('Error, this name does not exist!')
        return 0
```



```
nbhs = Neighborhoods(
    lowest = 1,
    highest = 5,
    keysList= klist,
    randomSet= False, 
    outerNeighborhoods= outerNbhs,
    useFunction=True,
    funNeighborhoods= funNbhs
```

### Neighborhoods created by the user: Functional Neighborhoods

```
outerNbhs = {
    1 : {
        0 : [element for element in klist if int(element.lstrip('C')) > 500 ]
    },
    2 : {
        0 : [element for element in klist if int(element.lstrip('C')) <= 500 or int(element.lstrip('C')) >= 1001 ]
    },
    3 : {
        0 : [element for element in klist if int(element.lstrip('C')) <= 1000 or int(element.lstrip('C')) >= 1501 ]
    },
    4 : {
        0 : [element for element in klist if int(element.lstrip('C')) <= 1500 or int(element.lstrip('C')) >= 2001 ]
    },
    5 : {
        0 : [element for element in klist if int(element.lstrip('C')) <= 2000 ]
    }
}
```


```
nbhs = Neighborhoods(
    lowest = 1,
    highest = 5,
    keysList= None,
    randomSet= False, 
    outerNeighborhoods= outerNbhs,
    useFunction=False,
    funNeighborhoods= None
)

```


## Executing the VMND Heuristic


```
solver(
    path,
    verbose = True,
    addlazy= False,
    funlazy = None,
    importNeighborhoods=True,
    importedNeighborhoods= nbhs,
    funTest= None,
    callback = 'vmnd',
    alpha = 2,
    minBCTime= 10,
    timeLimitSeconds= 300
)
```



