## Grafo

Un grafo es una estructura de datos no lineal, contiene un conjunto de puntos conocidos como nodos (o vértices) y un conjunto de enlaces conocidos como bordes (o arcos) que conectan los vértices. Una gráfica se define de la siguiente manera:

![GrafoEjemplo](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/GraphExample.png)

Un grado es una colección de vértices y arcos que conecta los vértices en el gráfico. También es una colección de nodos y aristas que conecta nodos en el grafo.

### Terminología de grafos

Usamos los siguientes términos en la estructura de datos de un grafo:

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

## Árboles

En una estructura de datos lineal, los datos se organizan en orden secuencial y en las estructuras de datos no lineales, los datos se organizan en orden aleatorio. Un árbol es una estructura de datos muy popular utilizada en una amplia gama de aplicaciones. Un árbol de datos se puede definir como:

1. Un árbol es una estructura de datos no lineal que organiza los datos en una estructura jerárquica y esta es una definición recursiva.

2. Un árbol es una colección de datos (nodo) que está organizada en una estructura jerárquica y esta es una definición recursiva.

En un árbol, cada elemento individual se llama nodo. El nodo en una estructura de datos del árbol que almacena los datos reales de ese elemento en particular y los vincula al siguiente elemento en la estructura jerárquica.
En un árbol, si tenemos N número de nodos, entonces podemos tener un máximo de N-1 número de enlaces.
Por ejemplo:

![Arbol](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Tree.png)

### Terminología 

En una estructura de datos de un árbol, se usa la siguiente terminología:

1. Raíz

Al primer nodo de un árbol se le llama nodo raíz. Cada árbol debe tener nodo raíz. Podemos decir que el nodo raíz es el origen de la estructura de datos del árbol. En cualquier árbol, solo debe haber un nodo raíz. Nunca tenemos múltiples nodos raíz en un árbol.

![Root](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Tree.png)

2. Borde 

Un borde es el enlace de conexión entre dos nodos cualesquiera. En un árbol con 'N' número de nodos habrá un máximo de 'N-1' número de aristas.

![Edge](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Edge.png)

3. Padre
 
En un árbol, el nodo que es el antecesor de cualquier nodo se llama como NODO PADRE. En palabras simples, el nodo padre también se puede definir como "el nodo que tiene hijos/hijos".

![Parent](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Parent.png)

4. Hijo 

El nodo que es descendiente de cualquier nodo se llama como nodo HIJO. En palabras simples, el nodo que tiene un enlace desde su nodo primario se llama como nodo secundario. Cualquier nodo padre puede tener cualquier número de nodos hijos. En un árbol, todos los nodos, excepto la raíz, son nodos secundarios.

![Child](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Child.png)

5. Hermanos 

En una estructura de datos de árbol, los nodos que pertenecen a un mismo padre se llaman como HERMANOS. En palabras simples, los nodos con el mismo padre se llaman como nodos hermanos.

![Siblings](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Siblings.png)

6. Hoja 

El nodo que no tiene al menos un hijo se llama como nodo HOJA. En palabras simples, una hoja es un nodo sin hijo. Los nodos hoja también se denominan nodos externos. El nodo externo es también un nodo sin hijo. En un árbol, el nodo hoja también se llama nodo 'Terminal'.

![Leaf](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Leaf.png)

7. Nodos internos 

El nodo que tiene al menos un hijo se llama nodo INTERNO. En palabras simples, un nodo interno es un nodo con al menos un hijo. En una estructura de datos de árbol, los nodos distintos de los nodos hoja se denominan nodos internos. También se dice que el nodo raíz es un nodo interno si el árbol tiene más de un nodo. Los nodos internos también se denominan nodos "no terminales".

![Internal](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Internal.png)

8. Grado 

El número total de hijos de un nodo se llama como GRADO de ese nodo. En palabras simples, el grado de un nodo es el número total de hijos que tiene. El grado más alto de un nodo entre todos los nodos de un árbol se denomina "Grado del árbol".

![Degree](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Degree.png)

9. Nivel 

Se dice que el nodo raíz está en el nivel 0 y los hijos del nodo raíz están en el nivel 1 y los hijos de los nodos que están en el nivel 1 estarán en el nivel 2 y así sucesivamente. En palabras simples, en un árbol, cada paso de arriba a abajo se llama como Nivel y el conteo de Nivel comienza con '0' y se incrementa en uno en cada nivel.

![Level](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Levels.png)

10. Altura 

El número total de bordes desde el nodo hoja a un nodo particular en la ruta más larga se denomina ALTURA de ese nodo. En un árbol, se dice que la altura del nodo raíz es la altura del árbol. En un árbol, la altura de todos los nodos de hoja es '0'.

![Height](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Height.png)

11. Profundidad 

El número total de bordes desde el nodo raíz a un nodo en particular se llama como PROFUNDIDAD de ese nodo. En un árbol, se dice que la profundidad del árbol es el número total de bordes desde el nodo raíz a un nodo hoja en la ruta más larga. En palabras simples, se dice que la profundidad más alta de cualquier nodo hoja en un árbol es la profundidad de ese árbol. En un árbol, la profundidad del nodo raíz es '0'.

![Depth](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Depth.png)

12. Ruta 

La secuencia de Nodos y Bordes de un nodo a otro nodo se llama como RUTA entre esos dos nodos. La longitud de una ruta es el número total de nodos en esa ruta. En el siguiente ejemplo, la ruta A - B - E - J tiene una longitud 4.


![Path](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Path.png)

13. Subárbol 

Cada elemento secundario de un nodo forma un subárbol de forma recursiva. Cada nodo secundario formará un subárbol en su nodo principal.

![Subtree](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Subtree.png)