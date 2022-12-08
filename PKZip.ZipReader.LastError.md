# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader).LastError

## Property Declaration
```realbasic 
 Dim LastError As Int32
```

## Remarks
Returns the most recent error while reading the archive. Check this value if [MoveNext](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.MoveNext) or [Reset](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.Reset) return `False`.

## See also
* [List of error numbers](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipException#error-numbers)