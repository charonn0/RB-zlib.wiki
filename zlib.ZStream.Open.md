#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Open

##Method Signatures
```vbnet 
 Shared Function Create(InputStream As Readable, WindowBits As Integer = zlib.Z_DETECT) As zlib.ZStream
 Shared Function Open(Source As FolderItem, WindowBits As Integer = zlib.Z_DETECT) As zlib.ZStream
```

##Parameters
###`Open(Readable, Integer)`
|Name|Type|Comment|
|----|----|-------|
|InputStream|Readable|The existing deflate stream to open|
|WindowBits|Integer|Optional. The type of compression.|

###`Open(FolderItem, Integer)`
|Name|Type|Comment|
|----|----|-------|
|Source|FolderItem|A compressed file to open|
|WindowButs|Integer|Optional. The type of compression.|

##Notes
Opens an existing compressed file or readable stream for decompression.

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Create)
