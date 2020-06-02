Manual de Utilización "VMND Module"

Esta librería tiene por objetivo implementar la heurística VMND según el trabajo de Larraín et al. 2017 a un MIP arbitrario. La combinación entre local search y B&C puede ser sumamente útil para reducr los tiempos de ejecución.

Ejecutar de buena forma esta librería es muy sencillo, se requieren tres inputs:
1.- Definir el modelo y escribirlo en formato ".mps" (se puede hacer con gurobi).
2.- Definir una función separadora.
3.- Definir las variables que se fijan en cada vecindad.
Cada uno de estos pasos se explican en detalle en la siguiente documentación.

Pasos:
1.- Definir Inputs
1.1.- Definir Modelo:
Se necesita primero definir una instancia Model() de gurobipy la cual tenga incorporadas todas las variables, restricciones(salvo las Lazy Constraints) y función objetivo.
Es de suma importancia definir las variables con nombres de tipo string (y buenos nombres), ya que estos nombres serán guardados en el archivo ".mps" y a partir de estos nombres las vecindades y las funciones de agregación de cortes (separación) podrán acceder a estas variables. Se recomienda tener una lista a mano de los nombres de estas variables.
Una vez definido el modelo, este debe ser escrito en formato ".mps" mediante el método de gurobi ".write(path)", donde path es la dirección de la carpeta en donde se guardará este archivo.
1.2.- Definir Vecindades:
La búsqueda local se realiza en base a fijar ciertas variables en cada una de las vecindades para cada una de las parametrizaciones. Para ésto se construyó la clase Neighborhoods, las cuales se hacen cargo tanto de guardar y cambiar los niveles de profundidad de estas como de importarlas, exportarlas o generarlas de manera aleatoria. Existen tres formas de establecer vecindades para un modelo.
1.2.1.- Generarlas manualmente (recomendada): Consiste en generar un instancia de Neighborhoods (ver Documentación de Neighborhoods), donde el diccionario "outer" que hay que entregarle debe tener la siguiente forma (esto es código de python):
<code>outerExample = {
1: {
	1 : ['var1', 'var2', 'var3'],
	2 : ['var4', 'var5', 'var6']
},
2: {
	(0, 1) : ['var7', 'var8', 'var9'],
	(1, 2) : ['var10', 'var11', 'var12']
}
} </code>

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

Acá se pueden ver dos vecindades (numeradas desde el 1 hasta el 2), las cuales siempre deben ser enteros sucesivos (si falta un entero hay error). Por otro lado, en cada una de esas vecindades hay otro diccionario el cual tiene las parametrizaciones de cada una de las vecindades. Cada una de las parametrizaciones puede tener cualquier nombre (no hay un tipo asociado, como en el caso de las vecindades, en el ejemplo se puede ver tanto 1 o 2 (int) como (0, 1) o (1, 2) (tuplas) ), y tienen como valor una lista de las variables del modelo que se tienen que fijar. Como se dijo antes estas variables tienen formato string y deben haber estado en el archivo ".mps" del modelo. El solver se diseñó para poder prever ese tipo de errores, así que si llega a haber una variable en la vecindad que no esta en el modelo, el error es notificado debidamente y no comienza la ejecución del algoritmo VMND.

1.2.2.- Importarlas desde un archivo .txt (poco recomendado): El archivo format.txt ubicado en la carpeta Neighborhoods contiene en formato que tienen estas para ser importadas por este tipo de archivos.
1.2.3.- Generarlas de manera Aleatoria (poco recomendada): Esta forma es la más sencilla, ya que solo se necesita una lista con los nombres de las variables y setear el método a setRandom = True. Es poco recomendada ya que el método esta diseñado para escoger grandes cantidades de variables a fijar, lo que podría hacer más lenta la inicialización de las vecindades y la fase de búsqueda local.

1.3.- Definir si se agregan Lazy Constraints:
En esta sección se explica la forma de generar restricciones a medida que el método B&C se esta ejecutando. Para hacer ésto es necesario definir una función "Separadora" que en base a las variables del modelo y sus valores (ver Cut en documentación) .

Esta función separadora se define asumiendo que se le entregará un diccionario el cual sus "keys" son los nombres de las variables y sus values son valores de las variables en el momento de haber encontrado una solución entera. Esta debe entregar una lista de objetos Cut, los cuales internamente generan las restricciones Lazy.

Estos objetos Cut que deben estar dentro de la lista del output de la función separadora deben contener:
1.3.1.- nonzero (dictionary (string, float)): Este diccionario representa los elementos no nulos de la restricción, deben tener como key (llave) el nombre en el modelo de la variable y como valor el coeficiente que ella ocupa en la restricción.
1.3.2.- sense (string): Simboliza el sentido de la restricción, puede ser '<=', '>=' o '=='.
1.3.3.- rhs (float) : Argumento del lado derecho de la restricción, debe ser un número real.


2.- Ejecutar modelo:

La ejecución del modelo se puede hacer en cualquier lugar, siempre y cuando se importe la función "solver" del archivo VMNDproc.py. Para ejecutar la heursítica se deben definir algunos parámetros adicionales:

1.- path (string): La dirección del archivo .mps que contiene el modelo.
2.- addLazy (bool): Si se van a agregar restricciones Lazy al modelo.
3.- funLazy (function): Función separadora, recibe las varaibles del modelo y entrega una lista de Cuts, posiblemente vacía (es la descrita en la sección 1.3).
4.- importNeighborhoods (bool): Si las Neighborhoods van a ser provistas por el usuario (si es False, se generan de manera random).
5.- importedNeighborhoods (function): Vecindades importadas, debe ser obviamente un objeto del tipo Neighborhoods.
6.- funTest (function): Función para testear el resultado y ver el output (puede ser None y no se hace nada).
7.- alpha (float > 0): Ratio entre tiempo en B&C y tiempo en Local_Search (se recomienda 2 o 1, ver Larraín et al. 2017).
8.- callback (string): 'vmnd' para aplicar VMND, para culquier otro valor se utiliza B&C puro.
9.- verbose (bool): Si se imprime el log interno, tanto de B&C como de Local Search Phase.

3.- Analizar y Visualizar resultados:

La función solver una vez ejecutada retorna un objeto Model de Gurobipy. Si se quiere, se pueden visualizar las rutas generadas por el modelo.

Típicamente se pueden querer visualizar las rutas para cada uno de los períodos o vehículos, también puede ser interesante ver cómo evolucionó el GAP a medida que transcurren los minutos durante la ejecución.