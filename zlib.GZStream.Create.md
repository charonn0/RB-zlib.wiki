# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).Create

## Method Signature
```vbnet 
 Shared Function Create(OutputFile As FolderItem, Append As Boolean = False, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION, CompressionStrategy As Integer = zlib.Z_DEFAULT_STRATEGY) As zlib.GZStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OutputFile|FolderItem|Compressed data will be written to this file|
|Append|Boolean|Optional. If `True` data will be appended to an existing `OutputFile`. If `False` (default) then an existing `OutputFile` is overwritten|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are `1`(fast) to `9`(best)|
|[CompressionStrategy](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Strategy)|Integer|Optional. The compression strategy for the stream.|

## Remarks
Creates a new gzip file and opens it for writing. 

## See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Write)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Open)
