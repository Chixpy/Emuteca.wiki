~~~delphi
CL.AddConstantN('kw7zCacheFileExt','String').SetString( '.txt');
  CL.AddClassN(CL.FindClass('TOBJECT'),'w7zException');
 CL.AddDelphiFunction('Procedure w7zListFiles( const aFilename : string; PackedFiles : TStrings; const OnlyPaths : boolean; const UseCache : boolean; const Password : string)');
 CL.AddDelphiFunction('Function w7zExtractFile( const a7zArchive : string; const aFileMask : string; aFolder : string; const ShowProgress : boolean; const Password : string) : integer');
 CL.AddDelphiFunction('Function w7zCompressFile( const a7zArchive : string; aFileList : TStrings; const ShowProgress : boolean; const CompType : string) : integer');
~~~