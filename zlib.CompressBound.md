# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).CompressBound

## Method Signatures
```realbasic 
 Function CompressBound(DataLength As UInt32) As UInt32
```

## Remarks
Computes the upper bound of the compressed size after deflation of `DataLength` bytes. This allows you to determine the maximum number of bytes that the algorithm *might* produce in a worst-case scenario. 

## See also
* [Compressor.CompressBound](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.CompressBound)