Herramientas usadas para compilar Emuteca v0.8.0.104 en adelante ([Ver para otras versiones anteriores](Building)).

## Lazarus ##

[Página principal de Lazarus](http://www.lazarus.freepascal.org/)

La versión de Lazarus fue inicialmentefue la 1.8.0RC5, aunque se ha ido actualizando mientras desarrollo. 

* A 17 de abril de 2018 se está usando la versión 1.8.2
* 26 de julio de 2018 se ha actualizado a 1.8.4

### VirtualTreeView ###

[Versión 5 portada a Lazarus](https://github.com/blikblum/VirtualTreeView-Lazarus.git), la rama lazarus_v5. 

La versión exacta usada está añadida como submódulo de sólo lectura (Check-Out) en la carpeta `VirtualTreeView`.

El paquete debe ser instalado en Lazarus. 

Para poder instalar este paquete además se necesita tener el paquete [LCL Extensions de LuiPack](https://github.com/blikblum/luipack/tree/master/lclextensions). Y básicamente se tienen dos opciones:

* Bajarse los archivos uno a uno manteniendo la estructura del directorio `lclextensions`, o
* [Bajarse todo el repositorio](https://github.com/blikblum/luipack/archive/master.zip) y extraer solamente la carpeta `lclextensions`.

Una vez se tienen los dos paquetes para poder intalar VirtualTreeView, hay que hacer lo siguiente:

1. Copiar los archivos de los paquetes donde se quieran tener (puesto que se van a instalar de forma global para Lazarus)
2. Preferiblemente en un proyecto nuevo.
3. Abrir el paquete de LCL Extensions.
4. `Añadir al proyecto` (en el menú `Usar`).
5. Abrir el paquete de VirtualTreeView.
6. `Instalar` (en el menú `Usar`).
7. Recompilar Lazarus. 

Cuando termine tendrás la nueva paleta de componentes de VirtualTreeView.

NOTA: Posblemente cuando se actualice Lazarus para que use FPC 3.1, este componente se actualizará a la version 6.

### TMPlayerControl ###

**A partir del 8 de junio de 2018**

[Página principal de TMPlayerControl](http://wiki.freepascal.org/TMPlayerControl)

> (C) Mattias Gaertner (package maintainer), Michael Koecher, Mike Thompson
> [Modified](http://svn.freepascal.org/svn/lazarus/trunk/COPYING.modifiedLGPL.txt) [LGPL](http://svn.freepascal.org/svn/lazarus/trunk/COPYING.LGPL.txt) (La misma que  FPC RTL y Lazarus LCL).

Descargada directamente del SVN [Lazarus-CCR en SourceForge](https://sourceforge.net/projects/lazarus-ccr/). Y debe ser insatlado en Lázarus.

Para instalarlo:

1. Copiar los archivos de los paquetes donde se quieran tener (puesto que se van a instalar de forma global para Lazarus).
2. Preferiblemente crear un proyecto nuevo.
3. Abrir el paquete de `mplayercontrollaz.lpk`.
6. `Instalar` (en el menú `Usar`).
7. Recompilar Lazarus. 

Cuando termine tendrás TMPlayerControl en la pestaña Multimedia.

Por otra parte, aunque no tenga que ver con el proceso de compilado, indicar que es usado el Mplayer oficial y tiene sus propias licencias (GPL pricipalmente).

NOTA: Tal vez en un futuro cree un componente propio que realice la misma tarea pero de forma personalizada.

### PasDoc ###

[Página principal de PasDoc](http://pasdoc.sipsolutions.net/)

> (C) Richard B. Winston (rbwinst@usgs.gov), U.S. Geological Survey (USGS) and Michalis Kamburelis.
> [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Al igual que a partir de la v0.7 es utilizado para la documentación técnica de código fuente. No interviene en el proceso de compilación, pero explica el porqué del formato usado en los comentarios.

## Cosas que dejaros de ser necesarias ##

### Pascal Script ###

Se sigue usando, pero era usada como dependencia externa hasta el 17 de abril de 2018, cuando se ha cambiado a Lazarus 1.8.2 en el cual se ha actualizado a la versión de GIT.

[Extraida del repositorio oficial](https://github.com/remobjects/pascalscript.git). 

La versión exacta usada estaba añadida como submódulo de sólo lectura (Check-Out) en la carpeta `PascalScript`.

Lazarus incluía una versión antigua de Pascal Script, porque la necesita para ciertos componentes que trae por defecto.

Esto complicaba la instalación dentro de Lazarus, así que este paquete es usado directamente desde el proyecto de Emuteca y desde el mismo directorio donde se encuentra el submódulo de GIT.

Esto tenía un problema; y es que al intentar mostrar un formulario por primera vez, Lazarus muestra un aviso indicando una duplicidad de componentes y que si se quiere instalar. Ante esto tan solo hay indicarle que **no queremos instalarlo** y que continue cargando el formulario. Esto sucedía cada vez que abrimos un formulario.

## Un poco de historia ##
Si quieres conocer un poco la historia de todos estos cambios y la motivación visita: [Historia de compilado](Building-History)
