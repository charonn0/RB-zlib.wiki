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
The decompressed data. If [`BufferedReading`](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.BufferedReading) is `False` the the returned data may be significantly larger (or smaller, including zero) than `count`.

##Notes
Reads `Count` bytes from the compressed stream. The data are decompressed and then returned.

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadLine)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadAll)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Open)
