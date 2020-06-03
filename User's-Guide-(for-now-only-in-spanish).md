VMND Module: User's Guide

The main purpose of this library is to provide an implementation of the VMND (Variable MIP neighborhood descent) according to the work of Larraín et al. 2017 to an arbitrary MIP instance. The combination between Local Search and Branch and Cut (B&C) is proven to be very powerful to reduce execution times.

To succesfully run this heuristic you only need three inputs:
  1. Write model in ".mps" format (gurobi does this easily too).
  2. Define a separation function.
  3. Define the variables to be fixed in each of the neighborhoods.

<br>
Each of the previous steps are explained in detail in the following document.

<br>

Steps:

1.- Definir Inputs:

<br>
&nbsp;&nbsp; 1.1.-Definir Modelo:
Se necesita primero definir una instancia Model() de gurobipy la cual tenga incorporadas todas las variables, restricciones(salvo las Lazy Constraints) y función objetivo.
Es de suma importancia definir las variables con nombres de tipo string (y buenos nombres), ya que estos nombres serán guardados en el archivo ".mps" y a partir de estos nombres las vecindades y las funciones de agregación de cortes (separación) podrán acceder a estas variables. Se recomienda tener una lista a mano de los nombres de estas variables.
Una vez definido el modelo, este debe ser escrito en formato ".mps" mediante el método de gurobi ".write(path)", donde path es la dirección de la carpeta en donde se guardará este archivo.

&nbsp;&nbsp; 1.2.-Definir Vecindades:
La búsqueda local se realiza en base a fijar ciertas variables en cada una de las vecindades para cada una de las parametrizaciones. Para ésto se construyó la clase Neighborhoods, las cuales se hacen cargo tanto de guardar y cambiar los niveles de profundidad de estas como de importarlas, exportarlas o generarlas de manera aleatoria. Existen tres formas de establecer vecindades para un modelo.
&nbsp;&nbsp;&nbsp;&nbsp; 1.2.1.- Generarlas manualmente (recomendada): Consiste en generar un instancia de Neighborhoods (ver Documentación de Neighborhoods), donde el diccionario "outer" que hay que entregarle debe tener la siguiente forma (esto es código de python):

<br>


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

Acá se pueden ver dos vecindades (numeradas desde el 1 hasta el 2), las cuales siempre deben ser enteros sucesivos (si falta un entero hay error). Por otro lado, en cada una de esas vecindades hay otro diccionario el cual tiene las parametrizaciones de cada una de las vecindades. Cada una de las parametrizaciones puede tener cualquier nombre (no hay un tipo asociado, como en el caso de las vecindades, en el ejemplo se puede ver tanto 1 o 2 (int) como (0, 1) o (1, 2) (tuplas) ), y tienen como valor una lista de las variables del modelo que se tienen que fijar. Como se dijo antes estas variables tienen formato string y deben haber estado en el archivo ".mps" del modelo. El solver se diseñó para poder prever ese tipo de errores, así que si llega a haber una variable en la vecindad que no esta en el modelo, el error es notificado debidamente y no comienza la ejecución del algoritmo VMND.<br>
&nbsp;&nbsp;&nbsp;&nbsp;    **1.2.2.- Importarlas desde un archivo .txt (poco recomendado) **: El archivo format.txt ubicado en la carpeta Neighborhoods contiene en formato que tienen estas para ser importadas por este tipo de archivos.<br>
&nbsp;&nbsp;&nbsp;&nbsp;    **1.2.3.- Generarlas de manera Aleatoria (poco recomendada) **: Esta forma es la más sencilla, ya que solo se necesita una lista con los nombres de las variables y setear el método a setRandom = True. Es poco recomendada ya que el método esta diseñado para escoger grandes cantidades de variables a fijar, lo que podría hacer más lenta la inicialización de las vecindades y la fase de búsqueda local.<br>
&nbsp;&nbsp; * 1.3.- Definir si se agregan Lazy Constraints:
En esta sección se explica la forma de generar restricciones a medida que el método B&C se esta ejecutando. Para hacer ésto es necesario definir una función "Separadora" que en base a las variables del modelo y sus valores (ver Cut en documentación) .

Esta función separadora se define asumiendo que se le entregará un diccionario el cual sus "keys" son los nombres de las variables y sus values son valores de las variables en el momento de haber encontrado una solución entera. Esta debe entregar una lista de objetos Cut, los cuales internamente generan las restricciones Lazy.

Estos objetos Cut que deben estar dentro de la lista del output de la función separadora deben contener:

    * 1.3.1.- nonzero (dictionary (string, float)): Este diccionario representa los elementos no nulos de la restricción, deben tener como key (llave) el nombre en el modelo de la variable y como valor el coeficiente que ella ocupa en la restricción.

    * 1.3.2.- sense (string): Simboliza el sentido de la restricción, puede ser '<=', '>=' o '=='.
1.3.3.- rhs (float) : Argumento del lado derecho de la restricción, debe ser un número real.


2.- Ejecutar modelo:

La ejecución del modelo se puede hacer en cualquier lugar, siempre y cuando se importe la función "solver" del archivo VMNDproc.py. Para ejecutar la heursítica se deben definir algunos parámetros adicionales:
  1. path (string): La dirección del archivo .mps que contiene el modelo.
  2. addLazy (bool): Si se van a agregar restricciones Lazy al modelo.
  3. funLazy (function): Función separadora, recibe las varaibles del modelo y entrega una lista de Cuts, posiblemente vacía (es la descrita en la sección 1.3).
  4. importNeighborhoods (bool): Si las Neighborhoods van a ser provistas por el usuario (si es False, se generan de manera random).
  5. importedNeighborhoods (function): Vecindades importadas, debe ser obviamente un objeto del tipo Neighborhoods.
  6. funTest (function): Función para testear el resultado y ver el output (puede ser None y no se hace nada).
  7. alpha (float > 0): Ratio entre tiempo en B&C y tiempo en Local_Search (se recomienda 2 o 1, ver Larraín et al. 2017).
  8. callback (string): 'vmnd' para aplicar VMND, para culquier otro valor se utiliza B&C puro.
  9. verbose (bool): Si se imprime el log interno, tanto de B&C como de Local Search Phase.

3.- Analizar y Visualizar resultados:

La función solver una vez ejecutada retorna un objeto Model de Gurobipy. Si se quiere, se pueden visualizar las rutas generadas por el modelo.

Típicamente se pueden querer visualizar las rutas para cada uno de los períodos o vehículos, también puede ser interesante ver cómo evolucionó el GAP a medida que transcurren los minutos durante la ejecución.
