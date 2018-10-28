## Lista de features e historias de usuario identificados de la especificación

- Los soldados atenderán las instrucciones para movvilizarse.
- Los soldados interacturan con el medio.
- El jugador debe recuperar la gema.
- Crear obstaculos en los mapas.
- Diseñar tableros funcionales.
- Crear una base de salida para los soldados.
- Adaptar los tableros a los algoritmos que se deben usar.
Los soldados deben:
- Tener su propio comportamiento.
- Ocupar su propio espacio.
- Responder con el camino más corto hacia un destino.
- Atacar a discreción.
- Utilizar poderes que el usuario seleccionará.
Los enemigos deben:
- Decidir el nivel de dificutad.
- Proteger la gema de forma estratégica.
- Atacar de forma vertical y horizontal.
- Tener una barra de estamina que muestra que se debilita con cada golpe.
 Genéticos:
- Crear parámetros de pregeneración.
- Dar origen a una nueva cepa de ennemigos con mayor fuerza.

## Distribución de historias de usuario por criticalidad

## Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental

## Descomposición de cada user story en tareas.

- Historia: Los soldados atenderán las instrucciones para movilizarse.

Tarea: 

Agregar funciones al soldado cuando se da un ataque.

Detectar cuando se le indica moverse.

- Historia: Los soldados interacturan con el medio.

Tarea: Detectar un enemigo.

Atacar al enemigo.

Detectar una colisión.

- Historia: El jugador debe recuperar la gema.

Tarea:

Detectar la gema.

Tomar la gema.

Desbloquear el algoritmo al tomar la gema.

- Historia: Crear obstaculos en los mapas.

Tarea:

Leer una matriz.

Generar los obstaculos con respecto a lo indicado en la matriz.

- Historia: Diseñar tableros funcionales.

Tarea:

Diseñar tablero con medidas ajustadas a la matriz.

- Historia: Crear una base de salida para los soldados.

Tarea:

Identificar los soldados en la matriz o grafo.

Colocar los soldados en la matriz.

En la interfaz demarcar el espacio inicial de los soldados.

- Historia: Adaptar los tableros a los algoritmos que se deben usar.

Tareas: 

Crear una matriz general para representar el tablero.

Modificar cada uno de los algoritmos, para usar como parámetro la matriz general.

Los soldados deben:

- Historia: Tener su propio comportamiento.

Tareas:

Crear los movimientos independientes de los demás soldados.

Usar ataques seleccionados sólo para ellos.

- Historia: Ocupar su propio espacio.

Tareas:

Mover el soldado y modificar su ubicación actual como una colisión para la vista de los demás soldados.

- Historia: Responder con el camino más corto hacia un destino.

Tareas:

Implementar los atgoritmos Dijkstra, Kruskal, Pathfiding, Prim.

Crear una función que envié una petición para obtener el camino más corto.

Crear una función que responda esta petición y consulte con el algoritmo en el que se encuentre.

- Historia: Atacar a discreción.

Tareas:

Por medio de la matriz detectar los enemigos.

Identificar el ataque seleccionado del soldado.

Atacar continuamente con el ataque seleccionado al enemigo.

- Historia: Utilizar poderes que el usuario seleccionará. 

Tareas:

Crear una barra donde irán los ataques disponibles para el jugador.

Mantener un ataque para todos los soldados al seleccionarlo.

Los enemigos deben:

- Historia: Decidir el nivel de dificutad.

Tareas:

Crear en la interfaz la seleccion de dificutad de los enemigos.

Agregar en las funciones de los enemigos aumentos de dificultad.

- Historia: Proteger la gema de forma estratégica.

Tareas:

Por medio del algoritmo genético tomar las posiciones de los enemigos.

- Historia: Atacar de forma vertical y horizontal.

Tareas:

Usar la matriz para detercar los soldados.

Atacar a los soldados que esten vertical y horizontal.

- Historia: Tener una barra de estamina que muestra que se debilita con cada golpe. 

Tareas:

Detectar los ataques de los soldados.

Conforme al nivel de ataques, restar en la barra de estamina.

Genéticos:
- Historia: Crear parámetros de pregeneración.

Tareas:

Guardar datos que serán afectados en la generación.

Utilizar metodos de mutación para crear la siguiente cepa de enemigos.

- Historia: Dar origen a una nueva cepa de ennemigos con mayor fuerza.

Tareas:

Aumentar los atributos de los enemigos de sus ataques.

Colocar con mayor estratégia los enemigos.

## Asignación de tareas a cada miembro del equipo