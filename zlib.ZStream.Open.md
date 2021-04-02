# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Open

## Method Signatures
```vbnet 
 Shared Function Open(InputStream As Readable,   Encoding As Integer = zlib.Z_DETECT) As zlib.ZStream
 Shared Function Open(InputStream As FolderItem, Encoding As Integer = zlib.Z_DETECT) As zlib.ZStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputStream|Readable, FolderItem|The existing deflate stream to open|
|Encoding|Integer|Optional. The [type](https://github.com/charonn0/RB-zlib/wiki/zlib#stream-encoding) of compression.|

## Return value
A new instance of ZStream, or Nil on error

## Remarks
Opens an existing compressed file or readable stream for decompression.

## See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Create)
