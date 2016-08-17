#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Constructor

##Method Signatures
```vbnet 
 Sub Constructor(Source As MemoryBlock, CompressionLevel As Integer, CompressionStrategy As Integer, WindowBits As Integer, MemoryLevel As Integer)
```

##Notes
Constructs a ZStream from the passed `MemoryBlock`. It the `MemoryBlock` has a length of zero then compressed data will be written to the `MemoryBlock`; otherwise, the `MemoryBlock` will be used as input to be decompressed.
