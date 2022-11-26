# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[FlateEngine](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine).Total_Out

## Method Signature
```realbasic 
 Function Total_Out() As UInt32
```

## Remarks
Returns the total number of output bytes emitted so far. This value will overflow on streams that are larger than 4GB, however this will not affect compression/decompression.