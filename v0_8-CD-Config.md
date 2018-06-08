Con los sistema que usan esta forma se nos plantean dos problemas:
  * El tamaño de archivos
  * Los .cue y .mds no son nada consistentes en CRC32 (dependen del nombre del .bin o .mdf asociado)
  
El tamaño. se puede tirar un par de eternidades en hallar
en CRC32 (aunque a partir de 0.6 se puede decidir el tamaño a partir del cual
no calcular el CRC32), y un rato en la descompresión del archivo. Por tanto, no
usar CRC32 y pensarse si tener los juegos comprimidos merece la pena (y ya nos
da igual si los cue o los mds son inconsistentes). Eso sí, cada juego en su
propio comprimido si no quieres celebrar 3 Navidades antes de poder empezar a
jugar...

Por tanto, lo ideal sería que el nombre del ficheros sea lo que tenga
consistencia y aquí cada uno puede optar o por usar un nombre clave (por
ejemplo para la PlayStation, llamarlos SLESXXXX) o usar un nombre descriptivo.
OJO al modificar el nombre de un .bin o un .mdf, ya que entonces hay que editar
el .cue o el .mds asociado (el .cue no creo que haya problema con el Bloc de
Notas vale, pero el mds...)

Teóricamente las extensiones a buscar deberían ser .cue, .mds e .iso, y por
tanto los .bin o .mdf no haría falta cabiarle el nombre (por si tienes miedo
a estropearlo) pero lamentablemente algunos emuladores solo reconocen los .bin
o .mdf a pelo...