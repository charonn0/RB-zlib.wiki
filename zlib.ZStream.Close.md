# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).Close

## Method Signature
```realbasic 
 Sub Close()
```

## Remarks
Closes the stream. Any pending compressed output will be flushed with the `Z_FINISH` flag.

## See also
* [CompressedStream.Flush](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Flush)