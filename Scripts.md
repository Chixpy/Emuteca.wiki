Bien, aquí se pretende explicar un poco el funcionamiento de los scripts con los
los que poder realizar operaciones con ellos. Estos permiten de forma flexible
realizar operaciones con los datos usados por Emuteca.

**ATENCIÓN**: Como todo lenguaje de programación, los scripts pueden ser usados
para dañar tanto los datos de Emuteca como el contenido del ordenador en sí.
Emuteca no ejerce ningún tipo de control al respecto, es decir si por ejemplo
existe una órden que borre todos los archivos esta será ejecutada.

Por el momento, los scripts están _limitados_ a ser llamados manualmente desde
el gestor de Scripts. En otras palabras, no se puede crear un script asociado
a un sistema/emulador y que se ejecute cuando se quiera poner en funcionamiento
un juego, por ejemplo, u otro evento del programa. (Aunque todo se andará)

## ¿Por qué Pascal Script? ##
Bueno, podía haber usado otros lenguajes con más renombre para esta función
(por ejemplo [LUA](http://www.lua.org/), [Python](http://www.python.org/),
[VBScript](http://es.wikipedia.org/wiki/VBScript), &c). Pero ya que Emuteca está
hecho con Object Pascal pues para no estar mezclando lenguajes y dar un
empujocillo a este lenguaje que me parece maltratado
"por su supuesta antiguedad".

Esto no quiere decir que posiblemente que fuera más sencillo usar cualquiera de
los anteriores o que sea más cómodo para quién quiera crear scripts.

## Cómo se hace un script en Pascal Script ##
Pues exactamente igual que programar en Pascal "real", posiblemente esté algo
limitado pero esencialmente es igual.

Entre los intérpretes de Pascal Script existente, se ha elegido
Pascal Script de RemObjects por funcionar con Lazarus (además de Delphi) y
además ser gratis.

Según la propia documentación de Pascal Script soporta las siguientes
características:
  * Variables, Constantes
  * Contrucciones estándar del lenguaje Pascal:
    * Begin/End
    * If/Then/Else
    * For/To/Downto/Do
    * Case x Of
    * Repeat/Until
    * While
    * Uses
    * Exit
    * Continue
    * Break
  * Definición de funciones dentro del script.
  * Llamadas a funciones de una DLL externa (sin requerir definiciones de funciones especiales de dichas funciones).
  * Llamadas a metodos externos registrados.
  * Todos los tipos de datos comunes: Byte, Shortint, Char, Word, SmallInt, Cardinal, LongInt, Integer, String, Real, Double, Single, Extended, Boolean, Array, Record, Enumeraciones, Variants.
  * Permite la importación y uso de clases, con eventos, propiedades, métodos y constructores.
  * Permite la importación y uso de interfaces y sus miembros.
  * Permite la invocación de métodos dinámicos IDispatch a través del tipo Variant
  * Asignación de funciones a eventos de Delphi/Lazarus
  * Usa un formato `byte code` como intermediario, permitiendo el guardado y la recarga de los script compilados.
  * Soporta la posibilidad de incluir ficheros.
  * Soporta la posibilidad de añadir {$DEFINE} para usarse en tiempo de compilación.
Es decir excepto sobrecargar funciones, y otros detalles no menos importantes,
permite hacer casi cualquier cosa habitual de Pascal y otras más avanzadas.

Para Emuteca, además se requiere una especie de cabecera en forma de comentario
que indica el tipo de script que se trata y otros datos que realmente no son
tan importantes :P

Obviamente, esta ayuda **no pretende ser un tutorial de Object Pascal** ni tampoco
de Pascal Script; sino una referencia de como interactuar con los datos de
Emuteca.

Añadir que en principio, no se va añadir un entorno de depuración de los
scripts... más que nada por vagueza XD, así que hay que hacerlos a pelo.

### Estructura básica de un script ###
La estructura básica de un script para Emuteca sería la siguiente:
```
{
[ScriptData]
Author = Nombre del autor
Version = VV.vv
Date = YYYYMMDD
Description =
~begin~
  Descripción del script.
~end~
Changes =
~begin~
  VV.vv - YYYYMMDD:
    + Añadido en esta versión
    - Quitado en esta versión
    c Cambiado en esta versión
    f Arreglado en esta versión
  VV.vv - YYYYMMDD:
    + Añadido en esta versión
    - Quitado en esta versión
    c Cambiado en esta versión
    f Arreglado en esta versión
~end~
}

program Test;
begin
  // Código del script
end.
```

Como se puede observar hay dos partes diferencias: la Cabecera para Emuteca y
el script propiamente dicho.

#### Cabecera ####
Realmente la cabecera es una sugerencia de presentación más que un
requerimiento. Puesto que los campos son opcionales.

También añadir que si se quiere hacer que el contenido de un campo sea
multilínea se debe usar `~begin~` y `~end~` para enmarcarlo. La marca
`~begin~` puede estar tanto en la misma línea del parametro como en la
siguiente.

  * `Author`
    * Autor o autores del script
  * `Version`
    * Numero de versión de script
  * `Date`
    * Fecha del la versión del script, preferiblemente en formato YYYYMMDD (YYYY= Año, MM = Mes, DD= Día)
  * `Description`
    * Descripción de qué hace el script.
  * `Changes`
    * Lista de cambios realizados en el script. No tiene porqué tener un formato especial, pero el formato puesto en el ejemplo es bastante claro y legible.
El `[ScriptData]`, por ahora, tampoco tiene ningún
significado especial ya que la búsqueda de los parámetros se realiza de una
forma poco "elegante".

Otro detalle es que si hay duplicado algún parámetro tan solo se tendrá en
cuenta el primero de ellos (es decir, parámetro encontrado = no buscar más).

#### El script ####
Pues como ya se ha dicho, es básicamente como cualquier programa de Pascal
con su `program X`, `begin` inicial y `end.` final. Se pueden
definir funciones, incluir librerías (`uses`) o directamente otros archivos
(` {$Include X} `).

Además de las palabras reservadas por Pascal Script y las comunes de Pascal,
Emuteca añade otras cuantas funciones y variables para el manejo de los datos.
Como pueden ser: una redefinición de `WriteLn` y `ReadLn`, o la
variable `GameManager`.

## Índice
[Index](PS/Index.md)

## Tipos, variables y funciones ##
Descripción básica de las variables y funciones añadidas por Emuteca en los
script.

### Tipos ###

#### UTF8String ####
**type UTF8String = UTF8String;**
(La segunda se refiere al tipo UTF8String de FreePascal)

Apaño cutre porque Pascal Script no reconoce ese tipo de cadenas. Realmente
se trata de una AnsiString normal, y está en caso de que cambie la
implementacion de dicho tipo en FreePascal/Lazarus.

Supuestamente contienen cadenas UTF8 y supuestamente se pueden manejar como
si de cualquier otra String o AnsiString se tratara.

#### cGame ####
**type cGame = class ...**

Clase que representa un juego en si mismo.


Para ver las propiedades y métodos de la clase cGameGroup diríjase a
[su página correspondiente (cGame)](cGame).

#### cGameGroup ####
**type cGameGroup = class ...**

Clase que representa un grupo o familia de juegos. Nota: Solo representa al
grupo y sus datos, y no "contiene" los juegos que pertenecen a dicho grupo.

Para ver las propiedades y métodos de la clase cGameGroup diríjase a
[su página correspondiente (cGameGroup)](cGameGroup).

### Variables ###

#### GameManager ####
**var GameManager: cGameManager;**

Esta variable contiene el _Gestor de Juegos_ desde el cuál se puede acceder a
todas sus funciones y propiedades.

Independientemente del tipo de script, esta variable esta definida y asignada
al gestor real dentro de Emuteca de forma directa y sin ningún tipo de control.

Para ver las propiedades y métodos de la clase cGameManager diríjase a
[su página correspondiente](cGameManager).

### Funciones ###
#### WriteLn ####
**procedure WriteLn(s: UTF8String);**

Muestra una cadena de caracteres en la pestaña "Output" del gestor de Scripts que actúa como pseudo-consola. Así de sencillo y sin dolor.

Parámetros:
  * `s`: Cadena de caracteres a mostrar.

Tiene varias limitaciones respecto al WriteLn normal de Pascal:
  * Solo acepta un parámetro.
  * Las variables numéricas y otras deben ser convertidas al tipo String primero.

### ReadLn ###
**function ReadLn(s: UTF8String; def: UTF8String): UTF8String;**

Realiza una pregunta a usuario y espera que el usuario introduzca la respuesta.
Esto se realiza mostrando una ventana de diálogo.

Parámetros:
  * `s`: Texto a mostrar en la ventana.
  * `def`: Valor inicial o por defecto de la respuesta.
  * Resultado: Cadena introducida por el usuario.

## StrReplace ##
**function StrReplace(const aString, aSearch, aReplace: UTF8String): UTF8String;**

Reemplaza una subcadena por otra (insensible a las mayúculas).

Parámetros:
  * `aString`: Cadena original.
  * `aSearch`: Subcadena a sustituir.
  * `aReplace`: Subcadena nueva.
  * Resultado: Cadena cambiada.

## StrReplaceCS ##
**function !StrReplaceCS(const aString, aSearch, aReplace: UTF8String): UTF8String;**

Reemplaza una subcadena por otra (sensible a las mayúculas).

Parámetros:
  * `aString`: Cadena original.
  * `aSearch`: Subcadena a sustituir.
  * `aReplace`: Subcadena nueva.
  * Resultado: Cadena cambiada.