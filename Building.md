Este es el listado de las utilidades, librerías y componentes usados para
compilar _Emuteca_

# Emuteca 0.7.0.46 - x.x (alphas) #
## Lazarus CodeTyphon ##
[Página principal de CodeTyphon](http://www.pilotlogic.com/sitejoom/index.php/codetyphon)

Quitando el _JclCompression_, incluye todos los componentes que había que
instalar con el Lazarus normal. Pero como finalmente se ha eliminado
el uso de dicha librería por hacer llamadas a las versiones ejecutables
de 7z, en otras palabras se ejecuta el propio ejecutable incluido en
una carpeta, por tanto **ya no es necesario instalar ningún otro componente**.

La única diferencia es que no reconoce algunas dependencias ya que tienen
distinto nombre:
  * pascalscript 0.0.0.1 -> pl\_pascalscript 1.0.0.1
  * virtualtreeview\_package 4.8.6 -> pl\_virttualtrees 4.8.6

## PasDoc ##
[Página principal de PasDoc](http://pasdoc.sipsolutions.net/)
> (C) Richard B. Winston (rbwinst@usgs.gov), U.S. Geological Survey (USGS) and Michalis Kamburelis.
> [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Utilizado para la documentación técnica de código fuente y no interviene
en el proceso de compilación, pero explica el porqué del formato de los
comentarios.

Desde la versión 0.7

# Emuteca 0.7.0.39 - 0.7.0.45 (alphas) #
## Lazarus ##
[Página principal de Lazarus](http://www.lazarus.freepascal.org/)
La versiones usadas de Lazarus varían entre 0.9.28 y 0.9.31 SVN con
FreePascal 2.2.X y 2.4.4 que han sido actualizados periódicamente

## JCL ##
[Página principal de JCL](http://jcl.delphi-jedi.org/)
> © Project JEDI
> [Mozilla Public License 1.1](http://www.mozilla.org/MPL/MPL-1.1.html) o [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

En realidad no es todo el paquete, sino solo lo necesario para que funcione
_JclCompression_, además de los apaños que he tenido que hacer para que
funcione con Lazarus/FPC. Por esta razón, las unidades usadas de este proyecto
están incluidas con el código fuente de Emuteca.

Debido a la cantidad de dependencias, duplicidad de estructuras básicas y su
gran tamaño, unas 300.000 líneas, ya tenía planeado sustituir este componente
para la versión 0.8. Pero un día dije: "Hoy es un bonito día, para quitarlo",
y lo quité.

Usado desde la versión 0.7.0.39 hasta la 0.7.0.45

## VirtualTreeView ##
Versión 4.8.6 portada a Lazarus

Usado desde la versión 0.7.0.39 hasta la 0.7.0.45

## TurboPowerIPro ##
Paquete que viene con Lazarus pero que hay que instalar de forma separada.

Con él se podía visualizar !HTML, pero al luego sustituí los visualizadores
de texto por TMemo normales.

Usado en alguna versión entre 0.7.0.39 y 0.7.0.45

## Pascal Script ##
[Página principal de Pascal Script](http://www.remobjects.com/ps.aspx)

Usado desde la versión 0.7.0.39 hasta la 0.7.0.45

# Emuteca 0.2-0.6 #
## Delphi 7 ##
Bueno, puede que alguna versión haya sido compilada con Delphi 200X...

## JCL ##
[Página principal de JCL](http://jcl.delphi-jedi.org/)
> © Project JEDI
> [Mozilla Public License 1.1](http://www.mozilla.org/MPL/MPL-1.1.html) o [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Usado desde la versión 0.5

La actualizaba mediante SVN de vez en cuando así que no puedo saber que
versión exacta usé en cada momento.

## JVCL ##
[Página principal de JVCL](http://jvcl.delphi-jedi.org/)
> (c) JVCL Team
> [Mozilla Public License 1.1](http://www.mozilla.org/MPL/MPL-1.1.html) o [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Usado desde la versión 0.5

Además hacer especial incapié en que desde la versión 0.6.2 añado la carpeta
`devtools/MakePNG` a los directorios de librería para poder añadir la unidad `pngimage`.

También actualizada medinte SVN de vez en cuando.

## CRC32.PAS ##
> (C) Copyright 2002-2007 Wolfgang Ehrhardt

Usado desde la versión 0.1

Ninguna licencia en especial, pero indica que se puede hacer lo que se quiera
con tal de que no diga que lo he hecho yo, en caso de modificacion indicarlo
(no lo he hecho) y que deje la nota que tiene en el código fuente (po's vale,
la dejo).

Creo que la robé directamente de las fuentes de
[PeaZip](http://peazip.sourceforge.net/) aunque no recuerdo exactamente.

Como es de suponer es usada para hallar el CRC32 de los ficheros. Si los
descompresores que uso pueden obtener otro tipo de comprobación Hash/CRC
posiblemente esta unidad sea sustituida.

## Fast Memory Manager ##
[Página principal de Fast Memory Manager](http://sourceforge.net/projects/fastmm/)
> (C) Professional Software Development / Pierre le Riche
> [Mozilla Public License 1.1](http://www.mozilla.org/MPL/MPL-1.1.html) o [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Usado desde la versión 0.3

Gestor interno de memoria en teoría más rápido y que lo uso básicamente para
comprobar que no ocurren pérdidas (o leaks).

Actualizada con SVN.

## VirtualTreeView ##
[Página principal de VirtualTreeView](http://www.soft-gems.net/VirtualTreeview/)
> (C) Mike Lischke
> [Mozilla Public License 1.1](http://www.mozilla.org/MPL/MPL-1.1.html) o [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Actualizado con SVN... (vaya pues si que saco provecho de Subversion XD)

# Cosas usadas alguna vez #
## JADD - DelphiDocs ##
[JADD - DelphiDocs](http://delphidoc.sourceforge.net/)
> (C) Gerold Veith

Versiones: 0.1 a 0.6

Programas y librerías para documentar fuentes y crear manuales de usuario,
similar a JavaDoc pero aplicado a Delphi

Aunque la verdad es que no subía los archivos generados... ni tampoco hice
el manual de ayuda...

## Delphi interface to 7-zip32.dll v1.01 - SEVENZIP.PAS ##
> (C) Dominic Dumée

Versiones: 0.1 a 0.4

Era usada para poder usar la librería
[7-zip32.dll](http://www.csdinc.co.jp/archiver/lib/7-zip32.html) que permite
comprimir/descomprimir archivos zip y 7z.

Fue sustituida por los componentes _TJclDecompressArchive_ y
_TJclCompressArchive_ de JCL que usan la librería 7z.dll propia de
[7-zip](http://www.7-zip.org/) lo que añade infinidad de tipos de ficheros.

## Graphic Ex ##
Versiones: 0.1 a 0.2/0.3

[Página principal de Graphic Ex](http://www.soft-gems.net/index.php?option=com_content&task=view&id=13&Itemid=33)
> (C) Mike Lischke
> [Mozilla Public License 1.1](http://www.mozilla.org/MPL/MPL-1.1.html)

Librería usada para soportar la lectura de archivos PNG, sustituida TNGImage 1.2
porque no conseguía eliminar unos leaks en memoria (¿Fallo de la librería?).
Lamentablemente tampoco dejaba grabar nada más que en formato Targa.

## TNGImage 1.2 ##
Versiones: 0.3 a 0.6.1

[Página principal de TNGImage](http://www.libmng.com/download.html?cat=5)
> (C) 2001,2002 Gerard Juyn, Scott Price
> [GNU General Public License 3](http://www.gnu.org/copyleft/gpl.html)

Esta unidad me permitía usar la librería
[libmng](http://sourceforge.net/projects/libmng/) con Delphi

Lamentablemente, las imágenes con fondo transparente se veían con fondo negro
así que al final la tuve que elegir otra opción (quitando el soporte para los
.mng y .jng)

## Vampire Imaging Library ##
Usada solo en la [revisión 162](http://code.google.com/p/emuteca/source/detail?r=162) (Beta de 0.6.2)

[Página principal](http://imaginglib.sourceforge.net)
> (c) Marek Mauder
> [Mozilla Public License 1.1](http://www.mozilla.org/MPL/MPL-1.1.html) o [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Usada para probar una nueva librería para los gráficos sustituyendo TNGImage 1.2

# Un poco de historia:#

Emuteca está principalmete desarrollado en Object Pascal. Aunque a lo largo
del tiempo se han ido usando distintos compiladores.

Inicialmente en su versión 0.1pre se hizo con
[Lazarus](http://www.lazarus.freepascal.org/) pero el componente estrella, el
[VirtualTreeView](http://www.vclcomponents.com/Delphi/Common_Controls/Virtual_Treeview-info.html),
no estaba totalmente portado a Lazarus y tenía algunos errores... así que acabé
pasando el código a Delphi 2006. A partir de la versión 0.5, ya no es tan
estrella puesto que pasó de ser la "estructura organizadora" a ser "solo"
un componente para visualizar los datos.

Una vez, ya con Delphi 2006, al ver que no funcionaba en Win9X/Me
entonces di marcha atrás hasta Delphi 7 (En otras palabras, había desinstalado
WinXP, para instalar WinME y no podía ni ejecutar mi propio programa ni seguir
desarrollándolo).

Con la versión 0.5, hubo un intento de volver a Delphi 2006... (vuelvo a tener
XP, por la necesidad de usar [un programa](http://staruml.sourceforge.net/))
aunque me retracté, y quise mantener la compatibilidad con Win9X.

Continué con Delphi 7 hasta la versión 0.6, y para la versión 0.7 tenía
pensado darle otra oportunidad a Lazarus pero el problema del Win32Induc
aceleró y ratificó de forma definitiva que usaría este último compilador a
partir de ese momento

La verdad, es que inicialmente como el VirtualTreeView había dejado de ser la
parte más importante, decidí sustituirlo por dos TListView (una para grupos y
otra para las versiones), aunque finalmente se volvió a poner el
VirtualTreeView que ya era bastante funcional en Lazarus.

Sorprendentemente además conseguí "solucionar" el otro detalle importante que
preocupaba: las librerías [JCL](http://jcl.delphi-jedi.org/) y
[JVCL](http://jvcl.delphi-jedi.org/) puesto que las usaba para descomprimir
archivos. Las otras soluciones no me terminaban de convencer y se me ocurrió
probar a ver si eran compatibles con Lazarus... en un principio añadí todas
las dependencias de _JclCompression_ (¡Una burrada de código!), corregí los
errores de compilación (más bien la puse entre comentarios, y resultó que
no se usaba esa parte de código), recompile los .o necesarios porque !FPC
usa otro formato (vaya, esto no tiraba, bueno los 7z sí, pero zip no),
cambié los .inc para que usaran zlib1.dll y ¡Tachán! como la seda. Aunque
es una pena la necesidad de 300.000 líneas para manejar ficheros comprimidos
con un montón de estructuras y cosas repetidas...

Posteriormente, de casualidad, conocí el Lazarus con esteroides CodeTyphon y
que además incluía básicamente todos los componentes añadidos, excepto el
_JclCompression_ (y bueno, versiones más antiguas de VirtualTreeView y
Pascal Script que usaba). Me gustó y me quedé con él.

Ya solo quedada una espina clavada del cambio desde Delphi a Lazarus...
las ¡300.000 líneas! Con Delphi las daba algo más de uso, pero es que
con Lazarus era un derroche... Pero seguía sin encontrar algo que me
convenciera para sustituirlo. Así día me levanté y me puse a hacer
una interfaz simple y cutre que realice llamadas a 7z.exe y 7zG.exe para quitar
todo ese código desaprovechado.
