Cada sistema es un mundo, y como tal para su emulación se requieren un tratamiento y estructura distinto para cada uno de ellos, lo cuál dificulta la tarea de hacer una generalización sencilla a través de un interfaz para gestionarlos todos como es la intención de Emuteca.

No es lo mismo la configuración necesaria para una consola que usa cartuchos que para MAME o un ordenador que usa cassettes o disquetes. Por tanto, voy comentar cual creo que es la mejor forma de tratar cada tipo de sistema para su uso con Emuteca.

En esta página se intentará explicar el funcionamiento genéral de Emuteca. Para más detalles sobre las particularidades de cada tipo de sistema puedes visitar las siguientes páginas:

* [Sistemas de cartuchos](v0_8-Cart-Config): Atari 2600, NES, MegaDrive, etc.
* [Sistemas de disco o cassete](v0_8-Disk-Config): Spectrum, Commodore 64, etc.
* [Sistemas de disco óptico](v0_8-CD-Config): PSX, Dreamcast, PS2, Wii, etc.
* [Juegos de Windows](v0_8-Windows-Config). (Aplicable a las versiones de Game&Watch de Madrigal )
* [Arcade (MAME)](v0_8-Arcade-Config): Ciertamente es aplicable, en parte, a Final Burn Alpha y otros emuladores.
* [Mapas de Doom](v0_8-Doom-Config): Aplicable también sus derivados Doom II, Heretic, Hexxen y Strife.
* [Mapas de Quake](v0_8-Quake-Config): Quake tiene una forma diferente de funcionar de Doom. 
* [Mapas de Duke Nukem 3D](v0_8-Duke-Nukem-3D-Config).
* [Flash Player](v0_8-Flash-Player-Config).

Esbozos e ideas no desarrolladas:
* [DOSBox](v0_8-DOSBox-Config)
* [Visual Pinball](v0_8-VisualPinball-Config)
* [Acorn Archimedes](v0_8-Acorn_Archimedes)


## Emuladores ##

Aunque esta pagina sea para explicar las generalidades de los sistemas, antes vamos a tocar un poco el concepto de los emuladores.

Para Emuteca, un emulador es una orden a ejecutar para arrancar el juego. Para no liarnos vamos a llamar "emulador" a cada entrada del gestor de emuladores y "programa" al ejecutable del emulador en sí mismo.

El caso más sencillo es..., que no haya programa, por ejemplo con el sistema y emulador Windows. Dicho de otra forma, que Emuteca diga al S.O. que ejecute o abra el archivo del juego con la aplicación asociada. Pero esto es una excepción.

Lo normal es que se cree un emulador en Emuteca para cada programa diferente que se vaya a usar. De forma general, se configura el ejecutable con los parámetros que hay que pasarle para que autoarranque el juego. Sin embargo, se nos puede plantear dos problemas:

* Que el programa soporte varios sistemas (p.ej., Mednafen)
  * En este caso, a no ser que el propio programa tenga un sistema de autodetección, hay que tratar cada uno de los casos como si se tratasen emuladores diferentes, aunque el ejecutable sea el mismo diferenciandose sólamente en los parámetros.
* Que requiera unos parámetros diferentes para cada tipo de soporte diferente que tiene el sistema emulado (p.ej., Amstrad CPC).
  * Esto nos presenta una limitación en la creación de los sistemas: Si un sistema tiene varios tipos de soporte (p.e. Amstrad CPC+: Cartucho, Cassete y disco), el sistema hay que dividirlo por cada tipo de soporte. Esta limitación sólo puede ser evitada si el programa usa los mismos parámetros para todos los tipos de archivos... 
  * Para poder eliminar esa limitación, *en un futuro*, se quiere que Emuteca pueda asociar unas extensiones específicas para cada emulador y si el que está seleccionado no las soporta elija uno de los que sí. Aunque esto no está implementado.

## Sistemas ##

En general, y para todos los sistemas, lo más recomendable es tener separados los programas emuladores respecto a los datos y juegos de los sistemas. De esta forma se pueden varios emuladores para un mismo sistema de forma independiente que puedan acceder a esos datos y juegos.

Debido a lo explicado en el apartado anterior de emuladores, si un sistema tiene varios tipos de soporte es recomendable crear varios sistemas diferentes para cada tipo de soporte (Por ejemplo, *MSX (CAS)*, *MSX (ROM)*), cada uno soportando sus extensiones específicas para poder definir sus emuladores por separado. Aunque se pueden compartir los mismos directorios comunes para imágenes y demás.

En algunos casos, también se pueden separar en sistemas diferentes a gusto del usuario. Por ejemplo, hay gente que le gusta tener Game Boy y Game Boy Color por separado, aunque en Emuteca por defecto se consideran como el mismo sistema.

También hay que entender que algunos *sistemas* en realidad son *motores* (Doom, Pinball, OpenBOR), que realmente no son sistemas físicos.

## Juegos / Programas (Software de los sistemas) ##

Antes de nada, un *juego* no tiene porqué ser un *juego* 😵; los términos más correctos serían *Software* o *Programa* del sistema emulado; ya que se trata de programas para usar en el sistema emulado. De hecho en los sistemas que son realmente *motores* tampoco son programas 😵🤬, sino que son ficheros de datos para su funcionamiento.

Internamente Emuteca identifica un juego con un archivo *principal*, no se pueden añadir *carpetas* propiamente dichas.

Esto es válido para la mayoría de sistemas habituales en las que un juego es un archivo, aunque en otros puede darse el caso de que un juegos sean varias *caras de disco* o se requieran una serie de archivos adicionales de datos junto al archivo principal. Las particularidades de cada caso son tratadas en los enlaces iniciales de esta misma página.

Por otra parte, para la importación de los datos de los juegos se pueden usar varias formas de identificación, siendo la más común usar el SHA1 del archivo principal. En caso de que el SHA1 no sea consistente, también se puede usar el nombre del archivo si el sistema tiene una forma bastante establecida en el nombrado (p.ej. MAME). En otros casos... ya es más complicado.

## Grupos ##

El concepto de *Grupo* es muy similar al usado por *MAME* y sus *parents*. Aunque no es exactamente igual puesto que un *grupo*, a diferencia de un *padre*, no es un juego en si mismo.

Al igual que hace GoodMerge, agrupa todas las versiones y derivados de un mismo juego.

Este sistema es usado sobre todo en la búsqueda de material relacionado de un juego. Por ejemplo, cuando no se encuentra específicamente la imagen de un juego en concreto, se pasa a buscar la del grupo al que pertenece.

