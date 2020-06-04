
#Instance Class and Documentation

## <code>Instance</code> Class 
The abstract class <code>Instance</code> provides a template for a proper execution of the __VMND__ heuristic for a type of problem. All these methods are already implemented for this instances (except for __VRP__ whichs the two last are in process of completion).
  * <code>\_\_init\_\_</code> : Constructor, can require a path if it created from a txt file, usually with the help some other (parsing) function. The attributes of the instance must have instance features, as the number of vehicles, number of nodes or retailers, number of periods, among others.
  * <code>createInstance</code> : Returns a gurobipy <code>Model()</code> with the instance already loaded.
  * <code>exportMPS</code> : Requires a path to write the .mps model.
  * <code>genNeighborhoods</code> : Returns a <code>Neighborhoods</code> object with all its features already loaded.
  * <code>genLazy</code> : Returns a separation function.
  * <code>genTestFunction</code> :
  * <code>run</code> : Makes sure the model is already written in .mps format and invokes the <code>solver</code> function from __VMNDproc.py__ , running the desired heuristic.
  * <code>analyzeRes</code> : Expected to go after <code>run</code>, prints or saves the desired feature (instance dependent).
  * <code>visualizeRes</code> : It generates a __matplotlib__ <code>plot</code> with the routes of the output.