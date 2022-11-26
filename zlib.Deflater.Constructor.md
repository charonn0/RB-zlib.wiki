# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Deflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater).Constructor

## Method Signatures
```realbasic 
 Sub Constructor(CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION, CompressionStrategy As Integer = zlib.Z_DEFAULT_STRATEGY, Encoding As Integer = zlib.DEFLATE_ENCODING, MemoryLevel As Integer = zlib.DEFAULT_MEM_LVL)
 Sub Constructor(CopyStream As zlib.Deflater)
```

## Parameters
### `Constructor(Integer, Integer, Integer, Integer)`
|Name|Type|Comment|
|----|----|-------|
|CompressionLevel|Integer|Optional. The compression level for the output. Valid levels are `0` (none), or `1`(fast) to `9`(best)|
|[CompressionStrategy](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Strategy)|Integer|Optional. The compression strategy for the output.|
|Encoding|Integer|Optional. The type of compression.|
|MemoryLevel|Integer|Optional. The memory level.|

### `Constructor(zlib.Deflater)`
|Name|Type|Comment|
|----|----|-------|
|CopyStream|zlib.Deflater|An instance of Deflater to duplicate|

## Remarks
Constructs a new Deflater, or [duplicates](http://www.gzip.org/zlib/manual.html#deflateCopy) an existing Deflater.
