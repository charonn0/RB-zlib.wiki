# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor).Prime

## Method Signatures
```realbasic 
 Function Prime(Bits As Integer, Value As Integer) As Boolean
```

## Remarks
Inserts bits in the deflate output stream. The intent is that this function is used to start off the deflate output with the bits leftover from a previous deflate stream when appending to it. As such, this function can only be used for raw deflate, and must be used before the first [Process](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Process) call (or after [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Reset)). 

`Bits` must be less than or equal to 16, and that many of the least significant bits of `Value` will be inserted in the output.