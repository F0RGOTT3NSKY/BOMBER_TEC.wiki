## Presentación
Bomber TEC es un juego de arcade-estrategía desarrollado con el lenguaje de programación C# y el motor gráfico Untity
El juego está inspirado en la franquicia de Bomberman.

## Características
* Al iniciar el juego, poseemos una pantalla de menu en donde tenemos la posibilidad de realizar algunos ajustes iniciales. Entre estos ajustes se encuentran la capacidad de elegir el número de jugadores, enemigos y dimensiones del mapa.
* El video juego genera un mapa aleatorio. En este mapa se asignan los espacios correspondientes a la cantidad de personajes ingresados y a las dimensiones que hemos colocado en un principio.
* Los personajes posee un genoma propio con habilidades como numero de vidas, suerte, distancia de exploción, numero de bombas etc. Este genoma se modifica para dar una mejor experiencia de juego.
* Los personaes enemigos tienen la capacidad de seguir a un oponente aleatorio.

## Interfaz
* El juego posee esta conformado por dos escenas, menu y game.
* La escena de menu es en donde realizamos las configuraciones iniciales del juego. Esta posee un boton de inicio el cual carga todas las preferencias a la escena de game y seis botones para aumentar y disminuir el número de jugadores, enemigos y dimensiones del mapa
* La escena de game posee un mapa generado aleatoriamente con tres tipos de bloques: destruibles, fijos y suelo. A los costados del mapa entontramos unas barras que señalan las características brindadas por el genoma.

## Controles
### Jugador 1: 
UP: W   LEFT: A   DOWN: S   RIGHT: D   BOMB: SPACE 
### Jugador 2: 
UP: UpArrow   LEFT: LeftArrow   DOWN: DownArrow   RIGHT: RightArrow   BOMB: Return
### Jugador 3: 
UP: T   LEFT: F   DOWN: G   RIGHT: H   BOMB: Y
### Jugador 4: 
UP: I   LEFT: J   DOWN: K   RIGHT: L   BOMB: O