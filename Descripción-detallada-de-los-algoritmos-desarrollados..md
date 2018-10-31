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

![PRIM](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Prim.gif)

![PRIM](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Prim.png)

## KRUSKAL

Por cada iteración buscamos la arista con el valor más pequeño, se revisa que esta arista no sea parte de un ciclo, y además el algoritmo se debe asegurar que los nodos no se encuentren ya en la lista de nodos visitados, el algoritmo sigue hasta que recorramos todas las aristas  que no provoquen algún problema.

Al acabar el algoritmo, el bosque tiene un solo componente, el cual forma un árbol de expansión mínimo del grafo. En un árbol de expansión mínimo se cumple: la cantidad de aristas del árbol es la cantidad de nodos menos uno.

![Kruskal](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Kruskal.gif)

## DIJKSTRA

El algoritmo de Dijkstra consiste en determinar la ruta más corta entre un nodo origen hacia los demás nodos. 
Para realizar este algoritmo, primero se marcan todos los vértices como no visitados. Se ingresa un vértice como el nodo origen, a partir de ese vértice todos los demás adyacentes se evalúan siguiendo un principio “greedy”, el cual asume que todos los caminos son óptimos. Entre todos los demás adyacentes, buscamos el más cercano a nuestro vértice origen, lo tomamos como punto intermedio y vemos si podemos llegar más rápido a través de este vértice a los demás. Después escogemos el siguiente más cercano con las distancias actualizadas y repetimos el proceso. Esto se repite hasta que el vértice no utilizado más cercano sea el destino. Al proceso de actualizar las distancias se les conoce como relajación.

Dijkstra tiene dos condiciones:

1. Si los pesos de las aristas son de valor 1, se utiliza el algoritmo de Breadth-First Search.
2. Si los pesos son negativos, no se utiliza Dijkstra, sino el algoritmo de Bellman-Ford.

![Dijkstra](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Dijkstra.gif)

## PATHFINDING

Son algoritmos para búsquedas de caminos, por lo que no hay una solución única y dependerá mucho del problema. Se aplican principalmente en juegos.

![Pathfinding](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/Pathfinding.png)

### Basic Pathfinding

Mover un objeto desde una posición inicial hasta una posición deseada.
para hacer un movimiento más natural se utilizan algoritmos línea-vista, por ejemplo Bresenham. Estos algoritmos no consideran obstáculos.

* Random movement obstacle avoidance

Es simple y efectivo en ambientes con pocos obstáculos para evadir obstáculos dispersos.

Si en la línea desde el origen hasta el destino no hay obstáculos, la sigue, sino se mueve de forma aleatoria hasta encontrar una que sí lo permita.

* Tracing around obstacles

El personaje se mueve utilizando línea-vista hasta encontrarse con un obstáculo, una vez encontrado se cambia a modo "trace" donde procede a seguir el borde del obstáculo. Este proceso se detiene cuando se cruza con la línea desde el origen hasta el destino que se calculo al inicio.

### Breadcrumb Pathfinding

Breadcrumb pathfinding puede hacer que los personajes controlados por computadora parezcan muy inteligentes porque el jugador está creando, sin saberlo, la ruta para el personaje controlado por computadora. Cada vez que el jugador da un paso, deja un marcador invisible, o migajas, en el mundo del juego. Cuando un personaje del juego entra en contacto con una ruta de navegación, la ruta de navegación simplemente comienza a seguir el rastro. El personaje del juego seguirá los pasos del jugador hasta que alcance al jugador. La complejidad del camino y la cantidad de obstáculos en el camino son irrelevantes. El jugador ya ha creado el camino, por lo que no se necesitan cálculos serios.

El método de navegación también es un método eficaz y eficiente para mover grupos de personajes controlados por computadora. En lugar de que cada miembro de un grupo utilice un algoritmo de búsqueda de rutas costoso y que requiere mucho tiempo, simplemente puede hacer que cada miembro siga las rutas de navegación del líder.

### Path following

Path following, a menudo se piensa únicamente en el problema de pasar de un punto de partida a un punto de destino deseado. Muchas veces, sin embargo, es necesario mover a los personajes controlados por computadora en el entorno del juego de una manera realista, incluso aunque no tengan un destino final.

### Wall tracing

Otro método de búsqueda de rutas que es muy útil en el desarrollo de juegos es el rastreo de muros. Al igual que el seguimiento de ruta, este método no calcula una ruta desde un punto de inicio hasta un punto final. El trazado de paredes es más una técnica de exploración.

### Waypoint navigation

Pathfinding puede ser una operación que consume mucho tiempo y consume mucha CPU. Una forma de reducir este problema es precalcular las rutas siempre que sea posible. La navegación de Waypoint reduce este problema al colocar con cuidado los nodos en el entorno del juego y luego utilizar rutas precalculadas o métodos de búsqueda de rutas económicos para moverse entre cada nodo.

## A*

Un A* es uno de los mejores y más populares técnicas utilizadas en la búsqueda de caminos y recorridos de grafos.

Hablando de manera informal, los algoritmos A *, a diferencia de otras técnicas transversales, tienen "cerebros". Lo que significa es que realmente es un algoritmo inteligente que lo separa de los otros algoritmos convencionales. Este hecho se borra en detalle en las siguientes secciones. Y también vale la pena mencionar que muchos juegos y mapas basados en la web utilizan este algoritmo para encontrar el camino más corto de manera muy eficiente.

![A*](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/AStar.gif)

## DIVIDE AND CONQUER

Consiste en descomponer un problema en un conjunto de subproblemas y luego se combinan las soluciones para así obtener la solución al problema original.
Se divide en 3 etapas:

1. Dividir el problema en subproblemas pequeños.
2. Conquista los problemas pequeños resolviendolos recursivamente.
3. Combina las soluciones para obtener la solución global.

Si el subproblema es grande se hace recursión, si el problema es suficientemente pequeño se trata como caso base.

![Conquer](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/DivideConquer.png)