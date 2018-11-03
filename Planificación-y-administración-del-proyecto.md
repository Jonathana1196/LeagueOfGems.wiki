## Lista de features

- Los soldados atenderán las instrucciones para movilizarse.
- Los soldados interactúan con el medio.
- El jugador debe recuperar la gema.
- Existencia de obstáculos en los mapas.
- Existencia de una base de salida para los soldados.
- Existencia de una barra de estamina en los soldados y enemigos.

__Los soldados deben:__
- Tener comportamiento individual.
- Responder con el camino más corto hacia un destino.
- Atacar los enemigos.
- Utilizar poderes que el usuario seleccionará.

__Los enemigos deben:__
- Proteger la gema de forma estratégica.
- Atacar de forma vertical y horizontal.

__Genéticos:__
- Crear parámetros de pregeneración.
- Enemigos con mayor fuerza al avanzar de nivel.

## Historias de usuario

![Historias de Usuario](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/StoriesUser.png)

## Distribución de historias de usuario por criticalidad

![Criticalidad](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/CriticalidadSecuenciaUso.png)

## Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental

![Plan Iteraciones](https://github.com/Jonathana1196/LeagueOfGems/blob/master/Resources/PlanIteraciones.png)

## Descomposición de cada user story en tareas.

- Historia: Los soldados atenderán las instrucciones para movilizarse.

Tarea: 

Agregar funciones al soldado cuando se da un ataque.

Detectar cuando se le indica moverse.

- Historia: Los soldados interactúan con el medio.

Tarea: Detectar un enemigo.

Detectar una colisión.

- Historia: El jugador debe recuperar la gema.

Tarea:

Detectar la gema.

Tomar la gema.

Desbloquear el algoritmo al tomar la gema.

- Historia: Existencia de obstáculos en los mapas.

Tarea:

Leer una matriz.

Generar los obstáculos con respecto a lo indicado en la matriz.

- Historia: Existencia de una base de salida para los soldados.

Tarea:

Identificar los soldados en la matriz o grafo.

Colocar los soldados en la matriz.

En la interfaz demarcar el espacio inicial de los soldados.

- Historia: Existencia de una barra de estamina en los soldados y enemigos.

Tareas:

Detectar los ataques de los contrincantes.

Conforme al nivel de ataques, restar en la barra de estamina.

__Los soldados deben:__

- Historia: Tener comportamiento individual.

Tareas:

Crear los movimientos independientes de los demás soldados.

Usar ataques seleccionados sólo para ellos.

- Historia: Responder con el camino más corto hacia un destino.

Tareas:

Implementar los algoritmos Prim, Kruskal, Dijkstra, Pathfinding.

Crear una función que envié una petición para obtener el camino más corto.

Crear una función que responda esta petición y consulte con el algoritmo en el que se encuentre.

- Historia: Atacar los enemigos.

Tareas:

Por medio de la matriz detectar los enemigos.

Identificar el ataque seleccionado del soldado.

Atacar continuamente con el ataque seleccionado al enemigo.

- Historia: Utilizar poderes que el usuario seleccionará. 

Tareas:

Crear una barra donde irán los ataques disponibles para el jugador.

Mantener un ataque para todos los soldados al seleccionarlo.

__Los enemigos deben:__

- Historia: Proteger la gema de forma estratégica.

Tareas:

Por medio del algoritmo genético tomar las posiciones de los enemigos.

- Historia: Atacar de forma vertical y horizontal.

Tareas:

Usar la matriz para detercar los soldados.

Atacar a los soldados que esten vertical y horizontal.

__Genéticos:__
- Historia: Crear parámetros de pregeneración.

Tareas:

Guardar datos que serán afectados en la generación.

Utilizar metodos de mutación para crear la siguiente cepa de enemigos.

- Historia: Enemigos con mayor fuerza al avanzar de nivel

Tareas:

Aumentar los atributos de los enemigos de sus ataques.

Colocar con mayor estratégia los enemigos.

## Asignación de tareas a cada miembro del equipo

Jonathan:

    Agregar funciones al soldado cuando se da un ataque. 

    Atacar al enemigo. 

    Generar los obstaculos con respecto a lo indicado en la matriz. 

    Crear una matriz general para representar el tablero. Elías

    Usar ataques seleccionados sólo para ellos. 

    Implementar los atgoritmos Dijkstra, Kruskal, Pathfiding, Prim. Elías

    Identificar el ataque seleccionado del soldado. 

    Atacar continuamente con el ataque seleccionado al enemigo. 

    Crear una barra donde irán los ataques disponibles para el jugador. Greivin

    Mantener un ataque para todos los soldados al seleccionarlo. 

    Agregar en las funciones de los enemigos aumentos de dificultad. 

    Atacar a los soldados que esten vertical y horizontal. Elías

    Detectar los ataques de los soldados. Elías

    Conforme al nivel de ataques, restar en la barra de estamina. 

    Aumentar los atributos de los enemigos de sus ataques. Greivin

    Colocar con mayor estratégia los enemigos. Greivin


Greivin:

    Diseñar tablero con medidas ajustadas a la matriz. 

    En la interfaz demarcar el espacio inicial de los soldados. 

    Crear una barra donde irán los ataques disponibles para el jugador. Jonathan

    Crear en la interfaz la seleccion de dificutad de los enemigos. 

    Guardar datos que serán afectados en la generación. Elías

    Utilizar metodos de mutación para crear la siguiente cepa de enemigos. Elías

    Aumentar los atributos de los enemigos de sus ataques. Jonathan

    Colocar con mayor estratégia los enemigos. Jonathan


Elías:

    Detectar cuando se le indica moverse. 

    Detectar un enemigo. 

    Detectar una colisión. 

    Detectar la gema. 

    Tomar la gema. 

    Desbloquear el algoritmo al tomar la gema. 

    Leer una matriz. 

    Identificar los soldados en la matriz o grafo. 

    Colocar los soldados en la matriz. 

    Crear una matriz general para representar el tablero. Jonathan

    Modificar cada uno de los algoritmos, para usar como parámetro la matriz general. 

    Crear los movimientos independientes de los demás soldados. 

    Mover el soldado y modificar su ubicación actual como una colisión para la vista de los demás soldados. 

    Implementar los atgoritmos Dijkstra, Kruskal, Pathfiding, Prim. Jonathan

    Crear una función que envié una petición para obtener el camino más corto. 

    Crear una función que responda esta petición y consulte con el algoritmo en el que se encuentre. 

    Por medio de la matriz detectar los enemigos. 

    Por medio del algoritmo genético tomar las posiciones de los enemigos. 

    Usar la matriz para detercar los soldados. 

    Atacar a los soldados que esten vertical y horizontal. Jonathan

    Detectar los ataques de los soldados. Jonathan

    Guardar datos que serán afectados en la generación. Greivin

    Utilizar metodos de mutación para crear la siguiente cepa de enemigos. Greivin
