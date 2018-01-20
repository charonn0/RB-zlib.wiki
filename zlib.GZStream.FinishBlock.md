# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).FinishBlock

## Method Signature
```vbnet 
 Sub FinishBlock()
```

## Remarks
All remaining data is written and the gzip stream is completed in the output. If [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Write) is called again, a new gzip stream will be started in the output. [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Read) is able to read such concatenated gzip streams.

## See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Flush](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Flush)