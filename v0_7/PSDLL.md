> [!warning]
> Esta ayuda es para la versión 0.7. Está obsoleta e incompleta.

~~~pascal
  cs.OnExternalProc := DllExternalProc;
  cs.AddFunction('procedure UnloadDll(s: string)');
  cs.AddFunction('function DLLGetLastError: Longint'); 
~~~