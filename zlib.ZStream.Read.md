#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Read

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
The decompressed data, which will be larger than `count`.

##Notes
Reads `count` bytes from the compressed stream. The data is decompressed and then returned.

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Open)
