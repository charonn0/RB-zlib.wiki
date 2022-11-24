# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader).CurrentLinkTarget

## Property Declaration
```xojo 
 Dim CurrentLinkTarget As String
```

## Remarks
If the [CurrentType](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentType) is `SYMTYPE` then this property will return the path of the file or directory being symlinked to.