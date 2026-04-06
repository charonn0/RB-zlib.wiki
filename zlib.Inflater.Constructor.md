# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Decompressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor).Constructor

## Method Signature
```realbasic 
 Sub Constructor(Encoding As Integer = zlib.DEFLATE_ENCODING)
 Sub Constructor(CopyStream As zlib.Decompressor)
```

## Parameters
### `Constructor(Integer)`
|Name|Type|Comment|
|----|----|-------|
|Encoding|Integer|Optional. The type of compression.|

### `Constructor(zlib.Decompressor)`
|Name|Type|Comment|
|----|----|-------|
|CopyStream|zlib.Decompressor|An instance of Decompressor to duplicate|

## Remarks
Constructs a new Decompressor, or duplicates an existing Decompressor. Duplication can be useful when randomly accessing a long stream. The first pass through the stream can periodically record a duplicate of the inflate state, allowing restarting inflate at those points when randomly accessing the stream.
