# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor).Constructor

## Method Signatures
```realbasic 
 Sub Constructor(CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION, CompressionStrategy As Integer = zlib.Z_DEFAULT_STRATEGY, Encoding As Integer = zlib.DEFLATE_ENCODING, MemoryLevel As Integer = zlib.DEFAULT_MEM_LVL)
 Sub Constructor(CopyStream As zlib.Compressor)
```

## Parameters
### `Constructor(Integer, Integer, Integer, Integer)`
|Name|Type|Comment|
|----|----|-------|
|CompressionLevel|Integer|Optional. The compression level for the output. Valid levels are `0` (none), or `1`(fast) to `9`(best)|
|[CompressionStrategy](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Strategy)|Integer|Optional. The compression strategy for the output.|
|Encoding|Integer|Optional. The type of compression.|
|MemoryLevel|Integer|Optional. The memory level.|

### `Constructor(zlib.Compressor)`
|Name|Type|Comment|
|----|----|-------|
|CopyStream|zlib.Compressor|An instance of Compressor to duplicate|

## Remarks
Constructs a new Compressor, or [duplicates](http://www.gzip.org/zlib/manual.html#deflateCopy) an existing Compressor.
