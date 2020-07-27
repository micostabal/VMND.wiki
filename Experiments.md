## Experiments Folder and Module

In this page, we explain the module __Experiments.py__ located in the __Instances__ folder. Also, the __Experiments__ folder contains the files associated to each experiment.

## Experiments


## The Experiment Folder and Files

In the __Experiments__ folder, two files can be seen:
  * exptest.txt
  * testbed1.txt

both files have the following line structure:

<code>PTYPE    FOLDER    FILENAME</code>

where:
  *  <code>PTYPE</code>: Stands for the type of problem, this can be __IRP__, __VRP__, __IRPCS__, __MVRPD__ or __OISRC__. 
  * <code>FOLDER</code>: This is the folder containing the <code>.dat</code> file (the file containing the data of the instance), see the folders inside the __Instances__ folder (for example __IRPCSInstances__).
  * <code>FILENAME</code>: The name of the data file (<code>inst1.txt</code> in the __IRPCSInstances__ of the previous example).

To execute any of these files, you can run from console the following command:

<code>python Experiments.py exptest.txt</code>

