Listado de cosas que tengo planeado para las futuras versiones de Emuteca.

## v0.8 ##

Se trata de la que ahora mismo está siendo dessarrollada. El objetivo principal de esta versión consistía en poder listar los juegos según sus etiquetas y el poder listar juegos de varios sistemas.

Esto ha conllevado a varios cambios internos y una reestructuración general del código de las versiones anteriores. Y básicamente rehacer el programa entero.

## v0.9 ##

Para la siguiente versión lo que tengo pensado es:

* Crear un ejecutable aparte para un FrontEnd sin las opciones de edición, es decir que sólo sirva para jugar. Usando los datos creados con el "Editor de Emuteca" (Lo que sería el programa actual).
  * Este ejecutable estaría pensando para su uso nativo con ventanas, aunque facilitando el uso a joysticks y similares.
  * Este nuevo ejecutable tendría nuevas vistas de la lista de juegos (por ejemplo, iconos grandes). Y que sea cirtamente personalizable.
* Volver a integrar Pascal Script con el núcleo Emuteca, es decir exportar sus propiedades y métodos

## v1.0 ##

* Crear otro ejecutable aparte junto a los otros para otro FrontEnd usando SDL, y sea totalmente amigable para su uso con joystick.
  * Que se pueda personalizar algo... etc...

## Misceláneo ##

Lo siguiente son mejoras que me gustaría hacer pero que no son críticas para ser hechas para una versión de Emuteca específica.

De hecho la mayoría están pensadas desde la perspectiva de lo que tenía la versión 0.7

### Sencillo ###
Tonterías que en teoría son poco tiempo que no he hecho por vagueza...

* Mejorar la importación de datos de los juegos de Quickplay. Por el momento solo crea archivos con el apartado "Description"
* Ayuda decente, tanto la wiki como las ayudas emergentes, etc.
* Traducción...

### Medio ###

Tonterías con alguna cosilla complicada y no he hecho por dejadez...

* Arrastrar y soltar en la lista para cambiar de familia un juego.
* Manual decente de su uso...
* Poder reproducir contenido multimedia con un programa externo (o incluso un emulador para los vídeos).

### Complicado ###

Cosas que quedarían muy bonito pero tengo que pensar en como hacerlo de
forma elegante.

* Asistente para la configuración de Emuladores: Sobre todo reconocer cada una de las versiones de cada emulador.
* Poder usar los laterales de las cajas o logos de los títulos como iconos. Necesitaría reestructurar algunas cosillas...

### Cosas que no haré ###

Aunque ha habido cosas en esta lista que he arreglado o se han arreglado solas
XD...

* "Auditar" las ROMS de MAME.