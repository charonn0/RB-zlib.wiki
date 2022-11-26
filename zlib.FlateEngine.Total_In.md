# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[FlateEngine](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine).Total_In

## Method Signature
```realbasic 
 Function Total_In() As UInt32
```

## Remarks
Returns the total number of input bytes processed so far. This value will overflow on streams that are larger than 4GB, however this will not affect compression/decompression.