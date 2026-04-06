# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor).CompressBound

## Method Signature
```realbasic 
 Function CompressBound(DataLength As UInt32) As UInt32
```

## Remarks
Computes the upper bound of the compressed size after deflation of `DataLength` bytes given the current state and options of the compressor. This allows you to determine the maximum number of bytes that the algorithm *might* produce in a worst-case scenario.

## See also
* [zlib.CompressBound](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressBound)