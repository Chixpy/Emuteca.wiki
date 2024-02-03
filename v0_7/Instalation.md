> [!warning]
> Esta ayuda es para la versión 0.7. Está obsoleta e incompleta.

En esta página se describen los procesos de instalación, desinstalación y actualización. Así como los ficheros relacionados con el programa.

## Instalación

La instalación de Emuteca consiste simplemente en descomprimir el fichero .7z en la carpeta que se prefiera. La carpeta debe ser editable por el programa ya que Emuteca creará y modificará ficheros dentro de dicha carpeta.

No hay versión con instalador, así que tienes la libertad de hacer un acceso directo al programa dónde más te guste.

Si no sabes como descomprimir un archivo .7z ~~cómprate una máquina de escribir~~ prueba a usar [7-zip](http://www.7-zip.org), [PeaZip](http://peazip.sourceforge.net) o WinRar para descomprimirlo.

Si no sabes hacer un acceso directo, ahora sí, cómprate una máquina de escribir y déjame en paz.

## Desinstalación

Para desinstalar el programa simplemente borra la carpeta dónde _instalaste_ Emuteca... Aseguraté de que no guardaste ahí algo importate que quisieras mantener como por ejemplo los datos exportados de los sistemas.

El programa por sí mismo no _debería_ haber creado ningún archivo fuera de su directorio durante su uso (excepto de forma temporal o se le indique explicitamente para otras cosas), tampoco modifica el registro de Windows.

## Actualización ##

Debido a que el programa está madurándose, es posible (mejor dicho, casi seguro) que los datos de las lista de juegos sea incompatible entre versiones. Hasta tal punto que en la versión 0.4 solo se usa un fichero y en la versión 0.5 se usan dos.

La versión 0.7 vuelve a romper con cualquier compatibilidad incluso con los ficheros exportados... esperemos, que en las siguientes esto no sea así XD...

## Ficheros

Esto es una descripción de los distintos tipos de ficheros manejados por Emuteca y que se pueden encontrar en la carpeta del programa.

  - **Config**: Directorio dónde se guardan las configuracions y las listas.
    - **Emuladores.ini**: Archivo donde se guarda la lista de emuladores y sus configuraciones.
    - **Sistema.ini**: Fichero donde se guarda la lista de sistemas y sus configuraciones.
    - **`*`.cvs**: Datos de la lista de juegos del sistema.
    - **`*`.egl**: Datos de la lista de familias del sistema.
  - **Help**: Directorio dónde habrá algo de ayuda y sobre la licencia, supongo.
  - **Images**: Directorio con las imágenes usadas por Emuteca.
    - **Default**: Iconos e imágenes por defecto para juegos, sistemas y emuladores.
    - **Flag**: Banderas para los iconos de la zona. Lee el archivo _readme.txt_ para obtener más información sobre ellos.
    - **Icons**: Directorio donde poner los iconos para las barras de herramientas y menús. Lee el archivo _Iconos.txt_ para tener más información sobre ellos.
    - **VerInfo**: Imagenes para los flags de los juegos: Volcado verificado o incorrecto, hackeado, traducido, etc.
  - **i18n**: Directorio dónde se encuentran las traducciones de la interfaz.
  - **Scripts**: Directorio dónde se encuentran los scripts, para su respectivo gestor.
  - **LazEmuteca.exe**: Un fichero que no sirve para nada, lo puedes borrar ;P
  - **`*`.ini**: Archivos para configurar los diferentes aspectos de Emuteca.

Además Emuteca maneja archivos **`*`.edb** y  que son los usados para la importación/exportación de los datos, internamente usa **`*`.fam** y **`*`.gam**. Además el árbol de juegos se pueden exportar en archivos HTML, CSV y otros.