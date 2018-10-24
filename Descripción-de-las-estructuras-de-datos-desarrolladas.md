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

* Gráfico no dirigido

Un grafo con solo bordes no dirigidos se dice que es una grafo no dirigido.

* Gráfico dirigido

Un grafo con solo bordes dirigidos se dice que es una grafo dirigido.

* Gráfico mixto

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

