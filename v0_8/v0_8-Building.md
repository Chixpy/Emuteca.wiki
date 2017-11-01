Herramientas usadas para compilar Emuteca v0.8 ([Ver otras versiones](Building)).

# Desde Emuteca v0.8.0.104 #

## Lazarus ##
[Página principal de Lazarus](http://www.lazarus.freepascal.org/)

La versiones usada de Lazarus es la 1.8.0RC5, aunque puede que sea actualizada mientras desarrollo.

## VirtualTreeView ##
[Versión 5 portada a Lazarus](https://github.com/blikblum/VirtualTreeView-Lazarus.git), la rama lazarus_v5. La versión exacta usada está añadida como submódulo de sólo lectura (Check-Out) en la carpeta `VirtualTreeView`.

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

## Pascal Script ##
[Extraida del repositorio oficial](https://github.com/remobjects/pascalscript.git). La versión exacta usada está añadida como submódulo de sólo lectura (Check-Out) en la carpeta `PascalScript`.

Lazarus incluye una versión antigua de Pascal Script, por que la necesita para ciertos componentes que trae por defecto.

Esto complica la instalación dentro de Lazarus, así que este paquete es usado directamente desde el proyecto de Emuteca y desde el mismo directorio donde se encuentra el submódulo de GIT.

Esto tiene un problema; y es que al intentar mostrar un formulario por primera vez, Lazarus muestra un aviso indicando una duplicidad de componentes y que si se quiere instalar. Ante esto tan solo hay indicarle que **no queremos instalarlo** y que continue cargando el formlario. Por suerte, este aviso *solamente* aparece una o dos veces por formulario y no vuelve a aparecer.

## PasDoc ##
[Página principal de PasDoc](http://pasdoc.sipsolutions.net/)
> (C) Richard B. Winston (rbwinst@usgs.gov), U.S. Geological Survey (USGS) and Michalis Kamburelis.
> [GNU Lesser General Public License 2.1](http://www.gnu.org/licenses/lgpl-2.1.html)

Al igual que a partir de la v0.7 es utilizado para la documentación técnica de código fuente. No interviene en el proceso de compilación, pero explica el porqué del formato usado en los comentarios.

# Un poco de historia #
Si quieres conocer un poco la historia de todos estos cambios y la motivación visita: [Historia de compilado](Building-History)