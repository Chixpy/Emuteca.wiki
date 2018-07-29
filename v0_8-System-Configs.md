Cada sistema es un mundo, y como tal para su emulación se requieren un tratamiento y estructura distinto para cada uno de ellos, lo cuál dificulta la tarea de hacer una generalización sencilla a través de un interfaz para gestionarlos todos como es la intención de Emuteca.

No es lo mismo la configuración necesaria para una consola que usa cartuchos que para MAME o un ordenador que usa cassettes. Por tanto, voy comentar cual creo que es la mejor forma de tratar cada tipo de sistema para su uso con Emuteca.

En esta página se intentará explicar el funcionamiento genéral de Emuteca. Para más detalles sobre las particularidades de cada tipo de sistema puedes visitar las siguientes páginas:

* [Sistemas de cartuchos](v0_8-Cart-Config): Atari 2600, NES, MegaDrive, etc.
* [Sistemas de disco o cassete](v0_8-Disk-Config): Spectrum, Commodore 64, etc.
* [Sistemas de disco óptico](v0_8-CD-Config): PSX, Dreamcast, PS2, Wii, etc.
* [Juegos de Windows](v0_8-Windows-Config).
* [Arcade (MAME)](v0_8-Arcade-Config): Ciertamente es aplicable, en parte, a Final Burn Alpha y otros emuladores.
* [Mapas de Doom](v0_8-Doom-Config): Aplicable también sus derivados Doom II, Heretic, Hexxen y Strife.
* [Mapas de Quake](v0_8-Quake-Config): Quake tiene una forma diferente de funcionar de Doom. 
* [Mapas de Duke Nukem 3D](v0_8-Duke-Nukem-3D-Config).
* [Flash Player](v0_8-Flash-Player-Config).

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

Lo único destacable por el momento es que para ejecutar las mesas se hace con los parámetros: `-play -"%ROM%"`.

A partir de la versión 9, el ejecutable requiere derechos de administrador, saltando el UAC. Esto inicialmente impide que pueda ser usado por Emuteca, a no ser que se ejecute con dichos derechos.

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