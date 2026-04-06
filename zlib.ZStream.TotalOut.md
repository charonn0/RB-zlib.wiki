# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).TotalOut

## Property declaration
```realbasic 
 Dim TotalOut As UInt32
 ```

## Remarks
Gets the total number of output bytes so far. This value will overflow on streams that are larger than 4GB, however this will not affect compression/decompression.

