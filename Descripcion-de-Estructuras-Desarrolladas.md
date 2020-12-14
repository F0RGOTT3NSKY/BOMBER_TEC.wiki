## Bloques del escenario
El escenario está construido con tres tipos de bloques
* Bloques Destruibles
* Bloques Fijos
* Bloques de Piso
Cada uno de estos bloques esta identificado con un número flotante
Estos números flotantes están almacenados en una matriz de dos dimenciones map[,]

## Lista de Enemigos
Los personajes controlados por la computadores están almacenados en una clase List<Enemy>
Esta lista enlazada almacena objetos de tipo <Enemy> los cuales entran en funcionamiento con forme vaya avanzando los cuadros por segundo

## Lista de Genomas
Los genomas están almacenados en una lista enlazada de tipo List<nodeGenoma>