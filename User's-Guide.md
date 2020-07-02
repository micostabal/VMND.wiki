**VMND Module: User's Guide**

The main purpose of this library is to provide an implementation of the VMND (Variable MIP neighborhood descent) according to the work of Larrain et al. 2017 to an arbitrary MIP instance. The combination between Local Search and Branch and Cut (B&C) is proven to be very powerful to reduce execution times.

To succesfully run this heuristic you only need three inputs:
  1. Write model in .mps format (gurobi does this easily too).
  2. Define a separation function.
  3. Define the variables to be fixed in each of the neighborhoods.

<br>
Each of the previous steps are explained in detail in the following document.
<br>

Steps:

1.- __Define Inputs__:

&nbsp;&nbsp; __1.1. Define Initial Model__:
First you need to define a Gurobipy Model() instance, with all the variables, constraints and objective function except for those constriants which should be added as lazy.
It is very important to define each model variable with a good name because in order to add lazy constraints and to declare neighborhoods you will access the variables through them. It is recomended to have a list with all model's names.
Once you define the model, you can use the gurobipy function <code>model.write(path)</code> to create a .mps file with it.

&nbsp;&nbsp;__1.2.-Define Neighborhoods__:
Lcoal search is done by fixing some variables to their last MIP node value. To correctly handle this process the Neighborhood class was created, it handles the saving of the current depth, change it, import neighborhoods, export them as well as randomly generate them. There are three ways to declare neighborhoods for a current model.

&nbsp;&nbsp;&nbsp;&nbsp; __1.2.1. Manually Generate them(recomended)__: Consists of generating an instance of Neighborhoods (see Neighborhoods in Documentation), where the parameter "outerNeighborhoods" has to follow this structure (see the following python code):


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

Here we can see two neighborhoods(numbered from 1 to 2), which must be denoted always as consecutive integers (if there is one missing an error will occur). Also, in each of these neighborhoods we shall find another dictionary whose keys are the neighborhood's parameterizations and whose values are a list of the variable names fixed in that parameterization. As we explain in the Documentation, it suffices for a parameterizaion's name to be hashable (as we see integers 1, 2 and a tuples (1, 2) and (0, 1) ), it is not as strict as in case of the neighborhoods. Of course variable names are to be the same as in the .mps file (and be of string format). The solver is design to foresee when neighborhood variables do not belong to model's, that error will be notified and the execution won't start.<br>

&nbsp;&nbsp;&nbsp;&nbsp;    __1.2.2.- Import them from a .txt file__: The Neighborhood's format page of the documentation contains the detailed information regarding how this txt file should be constructed.<br>
&nbsp;&nbsp;&nbsp;&nbsp;    __1.2.3.- Generate them randomly (not recomended)__ : This is the simplest way, you only need to provide the input <code>keysList</code> which should have all the variables of the model or at least all the variables considered to be fixed during Local Search Phase. Often this won't be very efficient since there will be many variables here, so the sampling and saving process will take much longer than expected.<br>
&nbsp;&nbsp; __1.3.- Define the Lazy Constraints aggregation__: 

In this section, we explain how you can add constraints while branch and cut method is executing. To do this, it is necessary to define a **separation function**, which as input receives a dictionary with the values (and as keys the string with the name of each variable) of the current solution and as output returns a list with the Cut objects that are to be added. This cut objects internally are added as lazy constraints.

These cut object that must be inside the output list of the separation function must contain three different attributes (see also the example below):
<br>
&nbsp;&nbsp;&nbsp;&nbsp;__1.3.1 nonzero__: This attribute must be a dictionary, constaining as keys the string names of the nonzero elements and with the constraint coefficient (int or float) as values.<br>
&nbsp;&nbsp;&nbsp;&nbsp;__1.3.2.- sense__: represents the sense f the constraint, it can be '<=', '>=' or '==' (as string).<br>
&nbsp;&nbsp;&nbsp;&nbsp;__1.3.3.- rhs__ : The right hand side of the constraint, it can be a float or an int.<br>

```
MyCut = Cut(
    {
        'x_0_1' : 1,
        'x_1_1' : 1
    },
    '<=',
    1
)
```

<br>

2.- __Ejecute Model__:

The execution of the VMND heuristic can be done only in certain places of the folder (In the folder __Instances__, in __Main.py__ or in __VMNDproc.py__) as long as you import correctly the **solver** function from the __VMNDproc.py__ file. To successfully run this procedure you must first set a few additional parameters:
  1. <code>path</code>: The path that leads to the .mps file described above.
  2. <code>addLazy</code>: Boolean, indicated whether lazy constraints will be added during B&C.
  3. <code>funLazy</code>: The separation function described above. Only called if the previous argument <code>addLazy</code> is true.
  4. <code>importNeighborhoods</code>: Boolean, if false the neighborhoods will be randomly generated, otherwise the user must provide them.
  5. <code>importedNeighborhoods</code>: A __Neighborhoods__ object, if the <code>importNeighborhoods</code> is true it declares this argument as the neighborhoods used for local search.
  6. <code>funTest</code>: Function used to test the ouput variables or to see the output. The input of this function must be a dictionary with the variable names as keys. It can be None and no final checking procedure will be done.
  7. <code>alpha</code>: Ratio between the time spent in B&C and Local Search phase (it is recomended 2 or 1, see Larrain et al. 2017 to see more values).
  8. <code>callback</code>: 'vmnd' to execute VMND heuristic, for any other string value, the __solver__ function executes pure branch and cut.
  9. <code>verbose</code>: True if you want to see detailed console log of the B&C and Local Search Phase.

3.- __Analize and Visualize results__:

Once executed, <code>solver</code> returns a Gurobipy <code>Model()</code> object. Since any analysis or visualization is case dependent, each case is individually implemented in the __Instances__ folder. In most of the cases a route visualization is made for every period and vehicle.
  * __VRP__: Vehicle Routing Problem (capacitated). The routes of each truck can be visualized in a single matplotlib plot.
  * __IRP__: Inventory Routing Problem (The formulation of [Archetti et al 2017](https://dl.acm.org/doi/10.5555/3215328.3215329)). Each plot represents a pair vehicle, period.
  * __IRPCS__ : Inventory Routing Problem with Stockouts and Cassettes (the instances of [Larrain et al. 2017](https://dl.acm.org/doi/10.1016/j.cor.2017.03.010)). Each plot represents a pair vehicle, period as well.
  * __TSP__ : Traveling Salesman Problem. The routes can be seen through a matplotlib plot.

If this is not clear enough, email me! at micostabal@uc.cl