# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Deflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater).Reset

## Method Signatures
```realbasic 
 Sub Reset()
```

## Remarks
Reinitializes the compressor but does not free and reallocate all the internal compression state. The stream will keep the same compression level and any other attributes that may have been set by the constructor.