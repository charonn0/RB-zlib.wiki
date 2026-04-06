# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor).SetHeader

## Method Signatures
```realbasic 
 Function SetHeader(HeaderStruct As zlib.gz_headerp) As Boolean
```

## Remarks
Provides gzip header information for when a gzip stream is requested. This method may be called after the constructor or a call to [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Reset), but before the first call to [Process](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Process)