# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader).LastError

## Property Declaration
```realbasic 
 Dim LastError As Int32
```

## Remarks
Returns the most recent error while reading the archive. Check this value if [MoveNext](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.MoveNext) returns `False`.

## See also
* [List of error numbers](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarException#error-numbers)