#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Open

##Method Signature
```vbnet 
 Shared Function Create(InputStream As Readable, WindowBits As Integer = zlib.Z_DETECT) As zlib.ZStream
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|InputStream|Readable|The existing deflate stream to open|
|WindowButs|Integer|Optional. The type of compression.|

##Notes
Opens an existing compressed stream for reading.

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Create)
