#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Read

##Method Signature
```vbnet 
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|Integer|The number of bytes to read|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

##Return value
The decompressed data. 

##Notes
This method reads from the compressed stream. If [`BufferedReading`](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.BufferedReading) is `True` (the default) then this method will read as many compressed bytes as are necessary to produce `count` decompressed bytes. Otherwise, exactly `count` compressed bytes are read and decompressed.

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadLine)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadAll)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Open)
