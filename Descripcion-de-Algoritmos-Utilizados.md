## Backtracking
Para conseguir que los personajes puedan moverse de un punto a otro se utiliza un algoritmo de backtraking empleados en laberinto.
Consiste en señalar un punto de inicio A y un punto de final B
El algoritmo realiza busqueda cuadro por cuadro desde su posición en sentido norte, sur, este y oeste. Al encontrar camino cerrado decide retornar hasta un punto en donde pueda encontrar un nuevo camino.
En dado caso que no exista un camino para ir del punto A al punto B, entonces el algorimo genera su propio camino para conseguir llegar hasta el punto final.
El propósito de este algorimo es que permita que los personajes se comuniquen los unos entre los otros.

## createMap
Este algomritmo se divide en tres partes
* Crea una matriz de dos dimensiones con bloques aleatorios con los valores de largo y ancho que decida el usuario
* Actualiza la matriz con espacios en blanco en donde los personajes van a aparecer
* Renderiza en bloques tridimensionales con ayuda del motor gráfico de Unity

## Algoritmo de Pathfinding A*
Es parte escencial de la inteligencia artificial de los enemigos
Este algoritmo se encarga de seleccionar el punto más cercano en donde se encuentra un personaje enemigo para poder realizar un ataque.
Tambien es el encargado encontrar la ruta más corta a una zona segura para no ser alcanzado por las bombas enemigas.

## Algorimto Genético
El algoritmo genético permite asignar un genoma de habilidades a los personajes enemigos que controla la computadora.
Primero empieza con una población aleatoria con cierto número de genes tales como velocidad, numero de vidas, cantidad de bombas etc
Estos genes pasa por un proceso de evaluación en donde se toman los mejores genes para realizar un proceso de combinación
El proceso de combinación consiste en tomar cieto número de bits de cada gen para obtener un nuevo y mejorado gen.
Proximamente, este gen pasa por un proceso de mutación para aumentar su cualidad y obtener un nuevo genoma.
Con un cierto número de genomas obtenidos; se obtiene una nueva población, la cual pasa por este mismo proceso un par de veces hasta obtener los genomas que formarán parte de los objetos enemigos del juego
