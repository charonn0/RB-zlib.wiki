# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Deflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater).SetHeader

## Method Signatures
```realbasic 
 Function SetHeader(HeaderStruct As zlib.gz_headerp) As Boolean
```

## Remarks
Provides gzip header information for when a gzip stream is requested. This method may be called after the constructor or a call to [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Reset), but before the first call to [deflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Deflate)