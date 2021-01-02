## Bloques del escenario
El escenario está construido con tres tipos de bloques
* Bloques Destruibles
* Bloques Fijos
* Bloques de Piso
Cada uno de estos bloques esta identificado con un número flotante
Estos números flotantes están almacenados en una matriz de dos dimenciones map[,]

## Lista de Personajes
Los personajes controlados por la computadores están almacenados en una clase List<GameObject>
Esta lista enlazada almacena objetos de tipo <GameObject> los cuales entran en funcionamiento con forme vaya avanzando los cuadros por segundo

## Lista de Genomas
Los genomas están almacenados en una lista enlazada de tipo List<nodeGenoma>

## Lista Simple
Lista enlazada en una sola direccion usada por la clase AStar para almacenar las posiciones por visitar (Lista abierta) y las posiciones ya visitadas (Lista Cerrada). Contiene _NodosLista_ que tienen como dato la posicion en la matriz y sus respectivos valores de _F, H y G_. 