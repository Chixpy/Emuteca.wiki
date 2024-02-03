> [!warning]
> Esta ayuda es para la versión 0.7. Está obsoleta e incompleta.

## Métodos

### w7zListFiles

~~~pascal
Procedure w7zListFiles(const aFilename : string; PackedFiles : TStrings;
  const OnlyPaths : boolean; const UseCache : boolean; const Password : string);
~~~

### w7zExtractFile

~~~pascal
Function w7zExtractFile(const a7zArchive : string; const aFileMask : string;
  aFolder : string; const ShowProgress : boolean; const Password : string
  ) : integer;
~~~

### w7zCompressFile

~~~pascal
Function w7zCompressFile(const a7zArchive : string; aFileList : TStrings;
  const ShowProgress : boolean; const CompType : string) : integer;
~~~

## Don't care

### Contantes

#### kw7zCacheFileExt

~~~pascal
kw7zCacheFileExt = '.txt'
~~~

Extensión de los ficheros usados como caché por la unidad.

### Clases

#### w7zException

Excepción usada cuando se produce un error.