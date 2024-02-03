## Métodos

### w7zListFiles

~~~fpc
Procedure w7zListFiles(const aFilename : string; PackedFiles : TStrings;
  const OnlyPaths : boolean; const UseCache : boolean; const Password : string);
~~~

### w7zExtractFile

~~~fpc
Function w7zExtractFile(const a7zArchive : string; const aFileMask : string;
  aFolder : string; const ShowProgress : boolean; const Password : string
  ) : integer;
~~~

### w7zCompressFile

~~~fpc
Function w7zCompressFile(const a7zArchive : string; aFileList : TStrings;
  const ShowProgress : boolean; const CompType : string) : integer;
~~~

## Don't care

### Contantes

#### kw7zCacheFileExt

~~~fpc
`kw7zCacheFileExt = '.txt'`
~~~

Extensión de los ficheros usados como caché por la unidad.

### Clases

#### w7zException

Excepción usada cuando se produce un error.