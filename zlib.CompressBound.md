# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).CompressBound

## Method Signatures
```vbnet 
 Function CompressBound(DataLength As UInt64) As UInt32
```

## Notes
Computes the upper bound of the compressed size after deflation of `DataLength` bytes. This allows you to determine the maximum number of bytes that the algorithm *might* produce in a worst-case scenario. 

## See also
* [Deflater.CompressBound](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.CompressBound)