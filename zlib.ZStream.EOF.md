# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).EOF

## Method Signatures
```realbasic 
 Function EOF() As Boolean Implements Readable.EOF
 Private Function EndOfFile() As Boolean Implements Readable.EndOfFile ' Xojo 2019r2 and newer
```

## Return value
Returns `True` if the compressed stream has no more data. If the stream is not opened for reading/decompression then this method will always return `False`.

## See also
* [CompressedStream.Read](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Read)