Los algoritmos ávidos también conocidos como algoritmos voraces, son estrategias de búsqueda por la cual se sigue una heurística consistente en elegir la opción óptima en cada paso local con la esperanza de llegar a una solución óptima general.

Dado un conjunto finito de entradas C, un algoritmo voraz devuelve un conjunto S tal que S⊆C que además cumple con las restricciones del problema inicial.


Un árbol de expansión mínima, es un árbol compuesto por todos los vértices y algunas (quizá todas) de las aristas. Informalmente, un árbol de expansión es una selección de aristas que forman un árbol que cubre todos los vértices. Esto quiere decir que cada vértice está en el árbol, pero no hay ciclos. 

Un árbol de expansión puede ser también definido como el mayor conjunto de aristas que no contiene ciclos, o como el mínimo conjunto de aristas que conecta todos los vértices.

## PRIM

El algoritmo incrementa continuamente el tamaño de un árbol, comenzando por un vértice inicial al que se le van agregando sucesivamente vértices cuya distancia a los anteriores es mínima. Esto significa que en cada paso, las aristas a considerar son aquellas que inciden en vértices que ya pertenecen al árbol.

El árbol recubridor mínimo está completamente construido cuando no quedan más vértices por agregar.

El algoritmo podría ser informalmente descrito siguiendo los siguientes pasos:

1. Inicializar un árbol con un único vértice, elegido arbitrariamente del grafo.
2. Aumentar el árbol por un lado. Llamamos lado a la unión entre dos vértices: de las posibles uniones que pueden conectar el árbol a los vértices que no están aún en el árbol, encontrar el lado de menor distancia y unirlo al árbol.
3. Repetir el paso 2 (hasta que todos los vértices pertenezcan al árbol).

![PRIM](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Prim.png)

## KRUSKAL

Por cada iteración buscamos la arista con el valor más pequeño, se revisa que esta arista no sea parte de un ciclo, y además el algoritmo se debe asegurar que los nodos no se encuentren ya en la lista de nodos visitados, el algoritmo sigue hasta que recorramos todas las aristas  que no provoquen algún problema.

Al acabar el algoritmo, el bosque tiene un solo componente, el cual forma un árbol de expansión mínimo del grafo. En un árbol de expansión mínimo se cumple: la cantidad de aristas del árbol es la cantidad de nodos menos uno.

## DIJKSTRA

El algoritmo de Dijkstra consiste en determinar la ruta más corta entre un nodo origen hacia los demás nodos. 
Para realizar este algoritmo, primero se marcan todos los vértices como no visitados. Se ingresa un vértice como el nodo origen, a partir de ese vértice todos los demás adyacentes se evalúan siguiendo un principio “greedy”, el cual asume que todos los caminos son óptimos. Entre todos los demás adyacentes, buscamos el más cercano a nuestro vértice origen, lo tomamos como punto intermedio y vemos si podemos llegar más rápido a través de este vértice a los demás. Después escogemos el siguiente más cercano con las distancias actualizadas y repetimos el proceso. Esto se repite hasta que el vértice no utilizado más cercano sea el destino. Al proceso de actualizar las distancias se les conoce como relajación.

Dijkstra tiene dos condiciones:

1. Si los pesos de las aristas son de valor 1, se utiliza el algoritmo de Breadth-First Search.
2. Si los pesos son negativos, no se utiliza Dijkstra, sino el algoritmo de Bellman-Ford.

![Dijkstra](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Dijkstra.gif)

## PATHFINDING

Son algoritmos para búsquedas de caminos, por lo que no hay una solución única y dependerá mucho del problema. Se aplican principalmente en juegos.

### Basic Pathfinding

Mover un objeto desde una posición inicial hasta una posición deseada.
para hacer un movimiento más natural se utilizan algoritmos línea-vista, por ejemplo Bresenham. Estos algoritmos no consideran obstáculos.

* Random movement obstacle avoidance

Es simple y efectivo en ambientes con pocos obstaculos para evadir obstaculos dispersos.

Si en la línea desde el origen hasta el destino no hay obstaculos, la sigue, sino se mueve de forma aleatoria hasta encontrar una que si lo permita.

* Tracing around obstacles

El personaje se mueve utilizando línea-vista hasta encontrarse con un obstaculo, una vez encontrado se cambia a modo "trace" donde procede a seguir el borde del obstaculo. Este proceso se detiene cuando se cruza con la línea desde el origen hasta el destino que se calculo al inicio.

### Breadcrumb Pathfinding

### Wall tracing