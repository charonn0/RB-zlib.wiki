# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).Flush

## Method Signature
```vbnet 
 Sub Flush()
```

## Remarks
All pending compression output is flushed to the output buffer, but the output is not aligned to a byte boundary. This completes the current deflate block and follows it with an empty fixed codes block that is 10 bits long.

## See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Write)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[FinishBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.FinishBlock)