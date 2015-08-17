#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).Read

##Method Signature
```vbnet 
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|Integer|The number of compressed bytes to read|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

##Return value
The decompressed data, which will usually be larger than `count`.

##Notes
Reads `count` bytes from the compressed stream. The data is decompressed and then returned.

##See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.EOF)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Open)
