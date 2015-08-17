#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Flush

##Method Signature
```vbnet 
 Sub Flush()
```

##Notes
All pending compression output is flushed to the output buffer, but the output is not aligned to a byte boundary. This completes the current deflate block and follows it with an empty fixed codes block that is 10 bits long.

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Write)