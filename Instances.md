As you have probably seen throughout this repository, several instances have been implemented in the __Instances__ folder. Also, in many of them we have provided some of its data files, which can be accessed from the [OR Brescia Instance Compilation](http://or-brescia.unibs.it/instances). These are:
  * __VRP__: The Capacitated Vehicle Routing Problem.
  * __IRP__: Inventory Routing Problem, the formulation and instances come from [Archetti et al 2017](https://dl.acm.org/doi/10.5555/3215328.3215329) .
  * __IRPCS__ : Inventory Routing Problem with Stockouts and Cassettes (the instances of [Larrain et al. 2017](https://dl.acm.org/doi/10.1016/j.cor.2017.03.010)).
  * __TSP__ : Traveling Salesman Problem. This is an exception, it was taken from the [gurobi Example's webpage](https://www.gurobi.com/documentation/9.0/examples/tsp_py.html).
  * __MVRPD__: Multi-period vehicle routing problem with due dates. Formulation and instances from [Larrain et al. 2019](https://www.researchgate.net/publication/333450328_Exact_solution_methods_for_the_multi-period_vehicle_routing_problem_with_due_dates)).
  * __OISRC__ : The Optimal Interval Scheduling with Resource Constraints by [Angelelli](https://research.vu.nl/en/publications/optimal-interval-scheduling-with-a-resource-constraint).

 To implement this instances, an abstract class was designed to cover the common needs and methods. A brief but thorough description of its methods can be found below.

## <code>Instance</code> Class 
The abstract class <code>Instance</code> provides a template for a proper execution of the __VMND__ heuristic for a type of problem. All these methods are already implemented for this instances (there are a few exceptions, but they can all be properly loaded and executed).
  * <code>\_\_init\_\_</code> : Constructor, can require a path if it is created from a txt (or .dat) file, usually with the help some other (parsing) function. The attributes of the instance must have instance features, as the number of vehicles, number of nodes or retailers, number of periods, among others.
  * <code>createInstance</code> : Returns a gurobipy <code>Model()</code> with the instance already loaded.
  * <code>exportMPS</code> : Requires a path to write the .mps model.
  * <code>genNeighborhoods</code> : Returns a <code>Neighborhoods</code> object with all its features already loaded.
  * <code>genLazy</code> : Returns a separation function.
  * <code>genTestFunction</code> : This method generates a function that tests the solutions given by the output model of the <code>run</code> method. Typically subtour, numerical of inventory errors.
  * <code>run</code> : Makes sure the model is already written in .mps format and invokes the <code>solver</code> function from __VMNDproc.py__ , running the desired heuristic.
  * <code>analyzeRes</code> : Expected to go after <code>run</code>, prints or saves the desired feature (instance dependent).
  * <code>visualizeRes</code> : Also instance dependent. It generates a __matplotlib__ <code>plot</code> with the desired output feature (see [User's Guide](User's-Guide.md)).
