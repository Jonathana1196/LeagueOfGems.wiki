## Grafo

Un grafo es una estructura de datos no lineal, contiene un conjunto de puntos conocidos como nodos (o vértices) y un conjunto de enlaces conocidos como bordes (o arcos) que conectan los vértices. Una gráfica se define de la siguiente manera:

![GrafoEjemplo](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/GraphExample.png)

Un grado es una colección de vértices y arcos que conecta los vértices en el gráfico. También es una colección de nodos y aristas que conecta nodos en el grafo.

### Terminología de grafos

Usamos los siguientes términos en la estructura de datos del gráfico ...

* Vértice

Un elemento de datos individual de un grafo se llama vértice. Un vértice (vertex) también se conoce como nodo. En el grafo anterior, A, B, C, D y E se conocen como vértices.

* Borde

Un borde (edge) es un enlace de conexión entre dos vértices. Un borde también se conoce como arco. Un borde se representa como (startingVertex, endingVertex). En el grafo anterior, el enlace entre los vértices A y B se representa como (A, B). En el grafo anterior, hay 7 bordes, es decir: (A, B), (A, C), (A, D), (B, D), (B, E), (C, D), (D , I).

Los bordes son tres tipos.

1. Borde no dirigido: un borde no dirigido es un borde bidireccional. Si hay un borde no dirigido entre los vértices A y B, entonces el borde (A, B) es igual al borde (B, A).
2. Borde dirigido: un borde dirigido es un borde unidireccional. Si hay un borde dirigido entre los vértices A y B, entonces el borde (A, B) no es igual al borde (B, A).
3. Borde ponderado: un borde ponderado es un borde con costo.

* Grafo no dirigido

Un grafo con solo bordes no dirigidos se dice que es una grafo no dirigido.

* Grafo dirigido

Un grafo con solo bordes dirigidos se dice que es una grafo dirigido.

* Grafo mixto

Un grafo con bordes no dirigidos y dirigidos se dice que es un grafo mixto.

* Adyacente

Si hay un borde entre los vértices A y B, se dice que tanto A como B son adyacentes. En otras palabras, se dice que dos vértices A y B son adyacentes si hay un borde cuyos vértices finales son A y B.

* Incidente

Se dice que un borde incide en un vértice si el vértice es uno de los puntos finales de ese borde.

* Borde saliente

Se dice que un borde dirigido es un borde saliente en su vértice original.

* Borde entrante

Se dice que un borde dirigido es un borde entrante en su vértice de destino.

* Degree

El número total de bordes conectados a un vértice se dice que es el grado de ese vértice.

* Indegree

El número total de aristas entrantes conectadas a un vértice se dice que está sin grado de ese vértice.

* Bordes paralelos o bordes múltiples

Si hay dos bordes no dirigidos para tener los mismos vértices finales, y para que dos bordes dirigidos tengan el mismo origen y el mismo destino. Tales bordes se llaman bordes paralelos o bordes múltiples.

* Auto-bucle

Un borde (no dirigido o dirigido) es un bucle automático si sus dos puntos finales coinciden.

* Camino

Una ruta es una secuencia de vértices y bordes alternos que comienza en un vértice y termina en un vértice de tal manera que cada borde incide en su vértice predecesor y sucesor.


La estructura de datos del gráfico se representa mediante:

1. Matriz de adyacencia 
2. Matriz de incidencia 
3. Lista de adyacencia 

### Matriz de adyacencia 

En esta representación, el grafo se puede representar mediante una matriz del tamaño del número total de vértices por el número total de vértices. Eso significa que un grafo con 4 vértices puede representarse usando una matriz de clase 4X4. En esta matriz, tanto las filas como las columnas representan vértices. Esta matriz se rellena con 1 o 0. Aquí, 1 representa un borde desde el vértice de la fila al vértice de la columna y 0 representa que no hay borde desde el vértice de la fila al vértice de la columna. Por ejemplo:

![Grafo No Dirigido](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/GrafoND.jpg)

### Matriz de incidencia

En esta representación, el grafo se puede representar utilizando una matriz de un tamaño igual a el número total de vértices por el número total de bordes. Eso significa que un grafo con 4 vértices y 6 aristas se puede representar usando una matriz de clase 4X6. En esta matriz, las filas representan los vértices y las columnas representan los bordes. Esta matriz se rellena con 0 o 1 o -1. Aquí, 0 representa que el borde de la fila no está conectado al vértice de la columna, 1 representa que el borde de la fila está conectado como el borde saliente al vértice de la columna y -1 representa que el borde de la fila está conectado como el borde entrante al vértice de la columna. Por ejemplo:

![Matriz de incidencia](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/MatrizIncidencia.jpg)

### Lista de adyacencia

En esta representación, cada vértice del grafo contiene una lista de sus vértices adyacentes. Por ejemplo:

![Lista de adyacencia](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/ListaAdyacencia.jpg)