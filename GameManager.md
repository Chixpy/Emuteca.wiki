El gestor de videojuegos es el formulario principal de Emuteca y el único
creado inicialmente cuando se ejecuta el programa.

Desde este formulario se accede a la lista de juegos y fichero asociados a
dichos juegos
![http://wiki.emuteca.googlecode.com/git/images/0_7/GameManager%200_7_0.png](http://wiki.emuteca.googlecode.com/git/images/0_7/GameManager%200_7_0.png)

Inicialmente está divido en tres partes diferentes:
![http://code.google.com/p/emuteca/source/browse/wiki/images/0_7/GameManager%200_7_0.png](http://code.google.com/p/emuteca/source/browse/wiki/images/0_7/GameManager%200_7_0.png)

  * En la parte izquierda se encuentra la imagen y el texto de información del sistema y el emulador, y el editor de los datos básicos del juego o grupo seleccionado en sus respectivas pestañas.
  * En la parte central se encuentra la propia lista de juegos en sí, así como el la barra de herramientas, dónde se encuentra el menú principal; además de los campos para seleccionar sistema y realizar búsquedas.
  * En la parte derecha se encuentra dividido en tres pestañas: en la primera se encuentran las imágenes y textos asociados al juego seleccionado; en la segunda, todos los archivos encontrados que guardan relación con el juego seleccionado; y en la tercera, otro editor con otra información sobre la versión del juego.

Aunque no sea visible, hay splitters para redimensionar las distintas zonas
(aunque todavía no se guarda entre sesiones).

## Panel izquierdo ##
### Pestaña de sistema ###

Como ya se ha dicho esta pestaña muestra lo relacionado con el sistema
seleccionado. Y aquí se puede encontrar la imagen y el texto, asignados al
sistema.

#### Imagen del sistema ####
Se trata de una previsualización de la imagen correspondiente al sistema.

Haciendo doble click sobre ella (o pulsando el botón correspondiente de la
barra inmediatamente debajo de ella) se abrirá con el Visor de Imágenes.

Pulsando botón derecho se puede pegar una imagen guardada en el portapapeles
para asignarla al sistema.

### Pestaña del emulador ###
Hay que hacerla funcional...

### Pestaña del editor ###
Aquí se puede cambiar la información básica del juego o del grupo. Resumiendo:
  * Zona(s): http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2
  * Año: YYYY/MM/DD

## Panel central ##
### Barra de herramientas ###
En la barra de herramientas se encuentra los botones para realizar las acciones
más comunes como ejecutar el juego seleccionado o abrir los diferentes gestores.

Además a la izquierda del todo se encuentra el botón con el que se puede
abrir el menú principal.

### ComboBox del sistema ###
En esta ComboBox se puede elegir el sistema al que se quiere acceder.

Al seleccionar un sistema aparecerá una barra de progreso para calmar (o terminar
de sacar de quicio) a los impacientes. Se rellena **5** veces, a saber:
  * Guardar grupos del sistema anterior.
  * Guardar juegos del sistema anterior.
  * Leer grupos del sistema seleccionado.
  * Leer juegos del sistema seleccionado.
  * Organizar el árbol de juegos (y desesperar al personal XD )

### Caja de búsqueda ###
En la caja de búsqueda se puede usar para buscar y filtrar juegos que contengan
la cadena a buscar.

Con la ComboBox que se encuentra su derecha se puede elegir en que propiedad
del juego se quiere buscar la cadena de texto.

### Lista de juegos ###
Listado de juegos del sistema seleccionado

## Panel derecho ##
### Pestaña de imágenes y textos ###
### Pestaña de otros archivos ###
Por ahora no es funcional. La idea es hacer un árbol con los archivos
relacionados con el juego seleccionado.
### Pestaña del editor de propiedades ###
En esta pestaña se puede cambiar las propiedades del juego.