# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Decompressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor).Reset

## Method Signature
```realbasic 
 Sub Reset(Encoding As Integer = 0)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Encoding|`Integer`|Optional. If specified, a new encoding to be used.|

## Remarks
Reinitializes the decompressor but does not free and reallocate all the internal decompression state. The stream will keep the attributes that may have been set by the constructor.