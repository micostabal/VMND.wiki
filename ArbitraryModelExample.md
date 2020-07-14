
To give a much more arbitrary example, we will use [binkar10_1.mps](https://miplib.zib.de/instance_details_binkar10_1.html), and solve it with VMND with both user-given neighborhoods and automatically created neighborhoods.

## Creation of the MPS File
First we put the downloaded mps file inside the MIPLIB folder and declare a string variable to this path.
```
path = os.path.join( os.path.pardir, 'MIPLIB', 'binkar10_1.mps' )
```


## Creation on the Neighborhoods

### Cluster Neighborhoods
First we will explain the __Cluster Neighbrohoods__, which creates automatically neighborhoods given a mps file. 


### Neighborhoods created by the user
```
nbhs = varClusterFromMPS(path, numClu = 5, varFilter = None)
```

```
m = read(path)
klist = list( map( lambda var: var.VarName, m.getVars() ) )
```

```
outerNbhs = {
    i : (0, ) for i in range(1, 6)
}
```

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



