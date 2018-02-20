Cada sistema es un mundo, y como tal para su emulación se requieren un tratamiento y estructura distinto para cada uno de ellos, lo cuál dificulta la tarea de hacer una generalización sencilla a través de un interfaz para gestionarlos todos como es la intención de Emuteca.

No es lo mismo la configuración necesaria para una consola que usa cartuchos que para MAME o un ordenador que usa cassettes. Por tanto, voy comentar cual creo que es la mejor forma de tratar cada tipo de sistema para su uso con Emuteca.

En esta página se intentará explicar el funcionamiento genéral de Emuteca. Para más detalles sobre las particularidades de cada tipo de sistema puedes visitar las siguientes páginas:

* [Sistemas de cartuchos](v0_8-Cart-Config)
* [Sistemas de disco o cassete](v0_8-Cart-Config)
* [Arcade (MAME)](v0_8-Arcade-Config)
* [Mapas de Doom (II) / Heretic / Hexxen / Strife](v0_8-Doom-Config)
* [Mapas de Quake](v0_8-Quake-Config)

## Emuladores ##

Aunque esta pagina sea para explicar las generalidades de los sistemas, antes vamos a tocar un poco el concepto de los emuladores.

Para Emuteca, un emulador es una orden a ejecutar para arrancar el juego. Para no liarnos vamos a llamar "emulador" a cada entrada del gestor de emuladores y "programa" al ejecutable del emulador en sí mismo.

El caso más sencillo es..., que no haya programa, por ejemplo con el sistema y emulador Windows. Dicho de otra forma, que Emuteca diga al S.O. que ejecute o abra el archivo del juego con la aplicación asociada. Pero esto es una excepción.

Lo normal es que se cree un emulador en Emuteca para cada programa diferente que se vaya a usar. De forma general, se configura el ejecutable con los parámetros que hay que pasarle para que autoarranque el juego y to correcto. Sin embargo, se nos puede plantear un problema: Que el programa soporte varios sistemas (Mednafen) o que requiera unos parámetros diferentes para cada tipo de soporte diferente (Amstrad CPC) que tiene el sistema emulado.

En este caso, a no ser que el propio programa tenga un sistema de autodetección, hay que tratar cada uno de los casos como si se tratasen emuladores diferentes, aunque el ejecutable sea el mismo diferenciandose sólamente en los parámetros.

Esto de entrada, nos pone una especie de limitación en los sistemas: Si un sistema tiene varios tipos de soporte (p.e. Amstrad CPC+: Cartucho, Cassete y disco), el sistema hay que dividirlo por cada tipo de soporte. Esta limitación sólo puede ser evitada si el programa usa los mismos parámetros para todos los tipos de archivos... 

Para poder eliminar esa limitación, en un futuro, se quiere que Emuteca pueda asociar unas extensiones específicas para cada emulador y si el que está seleccionado no las soporta elija uno de los que sí. Aunque no está implementado.

## Sistemas ##

En general, y para todos los sistemas, lo más recomendable es tener separados los programas emuladores respecto a los datos y juegos de los sistemas. De esta forma se pueden varios emuladores para un mismo sistema de forma independiente que puedan acceder a esos datos y juegos.

Debido a lo explicado en el apartado anterior de emuladores, si un sistema tiene varios tipos de soporte es recomendable crear varios sistemas diferentes para cada tipo de soporte (Por ejemplo, *MSX (CAS)*, *MSX (ROM)*), cada uno soportando sus extensiones específicas para poder definir sus emuladores por separado. Aunque se pueden compartir los mismos directorios comunes para imágenes y demás.

En algunos casos, también se pueden separar en sistemas diferentes a gusto del usuario. Hay gente que le gusta tener la Game Boy y la Game Boy Color por separado, por ejemplo... aunque Emuteca vienen unidos como uno solo.




## Ordenadores, sistemas de disco o casetes ##
Bueno, comienzan los problemas, pero no son muy serios. Para empezar, aclarar
que no me refiero a CD-ROM (Eso lo vamos a dar de comer aparte).

Un juego deja de ser necesariamente un único archivo:
  * Un juego: 1 o más discos/casetes (a partir de ahora solo diré "discos")
  * Un disco: 1 o 2 caras = 1 o 2 archivos
  * Guardar partidas: 1 o más discos, cabiendo la posibilidad de que se modifique el contenido de los discos del juego
  * Si el juego se compone de varios discos puede que solo uno sea diferente en una versión distinta (por ejemplo, si tiene un "trainer" o crack puede que solo cambie el primero)
La consistencia de este tipo de imágenes me deja serias dudas pero vamos a
suponerla, lo mejor es usar GoodTools (o TOSEC + ClrMAMEPro) + GoodMerge. GoodMerge habiendo usado TOSEC + ClrMAMEPro no es tan efectivo juntando
versiones (si cambian el título) pero ayuda bastante y en general debería ir
bien todo.

Las partidas guardadas serían el único pero ya que si modifican algún disco
del juego en sí además de que el CRC32 haya cambiado si es un archivo que ha
sido descomprimido Emuteca lo borrará..., por tanto hay que guardarlo en otra
carpeta ("Guardadas"). El cómo hacerlo mientras está ejecutándose el emulador
dependerá de la situación. :P

Por lo demás no debería haber ningún problema, excepto que el número de juegos
será incorrecto ya que cuenta cada archivo como un juego.

## Sistemas que usan CD-ROM/DVD ##
Bien, aquí se nos plantean dos problemas:
  * El tamaño de archivos
  * Los .cue y .mds no son nada consistentes en CRC32 (dependen del nombre del .bin o .mdf asociado)
Y aún así los .iso, .bin y .mdf tampoco los veo tan consistentes...

El tamaño. Bueno, pues como Emuteca está escrita en Delphi 7 lee mal el
tamaño de cualquier archivo de más de 2GB (y no sé si con más de 4GB
morirá...), pero esto no es una cosa que os interese inicialmente, sino que al
actualizar la lista de archivos se puede tirar un par de eternidades en hallar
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

## Ejecutables MSDOS (DosBox/Aeon/ScummVM) ##
Se puede hacer algo pero hay que prepararlo bien y mirar cada caso...
### DOSBox ###
Una idea:
  1. Configurar DosBox para que use una carpeta como base.
  1. Comprimir el juego **ya instalado**, más bien la carpeta dónde se instala.
  1. Hacer que Emuteca descomprima el juego en la carpeta configurada para DosBox y lo ejecute.
Problemas:
  * Hay que ejecutar el juego desde DosBox a mano
  * La decisión de borrar o no borrar los juegos ya descomprimidos al salir (para no perder las partidas guardadas), pero si no se borran puede que Emuteca las pise al descomprimirlos cuando se vuelvan a ejecutar...

## Pinball ##
### Visual Pinball ###
Esto... es un caos, versiones, versiones de versiones, librerías comunes, plugins por aquí, música por allá, PinMAME, etc...

Lo único es ejecutar las mesas con `-play -"%ROM%"`.

### Future Pinball ###
Estos en principio parece más organizado (al menos las que he visto), tratándose simplemente de un único fichero para cada mesa.

## Sistemas que no son emuladores ni simuladores ##
Pues eso... programas para los que Emuteca puede hacer de frontend.

### OpenBOR ###
Con OpenBOR la verdad depende de gustos y hay varias posibilidades; cada una con sus ventajas e inconvenientes:

#### Cada .pak con su ejecutable correspondiente ####

#### Un ejecutable y los .pak descomprimidos en su carpeta ####

#### Un ejecutable y los .pak comprimidos ####

## Ejecutables Windows ##
Sip, no es un emulador pero puedes usar Emuteca como Front-End para los juegos
aunque claro siguiendo las reglas generales de Emuteca.
  * Todos los juegos dentro de una misma carpeta y solo debería tener juegos (ni se te ocurra usar "Archivos de programa" XD XD XD)
  * Usar un "emulador" especial, debido a la forma en que se ejecutan los procesos desde Emuteca varía un poco entre versiones:
    * En **versiones 0.6 y anteriores** era posible usar un "emulador" sin ruta a ningún ejecutable y como párámetros `"%ROM%"`, de esta forma la ROM se ejecutaba con el programa por defecto asignado para dicha extensión o directamente si se trataba de un ejecutable, .BAT o enlace directo.
    * En versiones 0.7 en caso de no usarse directamente los `.exe/.com` de los juegos, tras cambiar a Lazurus al usar su forma mas portable de los juegos para ejecutar procesos en Windows debe especificarse como ejecutable `cmd.exe` (normalmente en `c:\Windows\System32\cmd.exe`) para obtener el mismo resultado. Además es interesante usar los parametros `/C "%ROM%"`
  * Respecto a los demás archivo (imágenes, sonidos, texto, etc.), se puede usar una carpet como si se tratara un emulador común.

Hay dos perspectivas, sobre como manejarlo:
  * Por una parte, buscar los "exe", se puede poner CRC32 pudiéndose usar una base de datos para autorreconocerlos y rellenar sus datos... El problema es que habrá muchos ejecutables que son de desinstalación, actualización, y otros que son auxiliares.
  * Buscar "bat", "pif" o "lnk", aunque tendrás que crearlos a mano. Lo de CRC32 no funciona pero a cambio se pueden definir parámetros personalizados para cada juego y además se crearía una lista "más limpia".

Hala, interfaz para ejecutar juegos de Windows lista... Y que te diviertas
editando la información de lo que tengas XD XD

NOTA: Para Nintendo Game & Watch esto es útil.