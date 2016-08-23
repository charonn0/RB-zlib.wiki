#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Constructor

##Method Signatures
```vbnet 
 Sub Constructor(Source As MemoryBlock, CompressionLevel As Integer, CompressionStrategy As Integer, WindowBits As Integer, MemoryLevel As Integer)
 Sub Constructor(Source As BinaryStream, CompressionLevel As Integer, CompressionStrategy As Integer, WindowBits As Integer, MemoryLevel As Integer)
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|Source|`MemoryBlock`, `BinaryStream`|A zero-length MemoryBlock or BinaryStream to use for output, or a >0 length MemoryBlock or BinaryStream to use for input|
|CompressionLevel|Integer|Optional. The compression level for the output. Valid levels are `1`(fast) to `9`(best)|
|CompressionStrategy|Integer|Optional. The compression strategy for the output.|
|WindowBits|Integer|Optional. The type of compression.|
|MemoryLevel|Integer|Optional. The memory level.|

##Notes
Constructs a ZStream from the `Source` MemoryBlock or BinaryStream. It the `Source` has a length of zero then compressed data will be written to the `Source`; otherwise, the `Source` will be used as input to be decompressed.
