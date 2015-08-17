#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).Create

##Method Signature
```vbnet 
 Shared Function Create(OutputFile As FolderItem, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION) As zlib.GZStream
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OutputFile|FolderItem|The file to be created|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are from `0` (no compression) to `9` (best compression)|

##Notes
Creates a new gzip file and opens it for writing. 

##See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Write)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Append](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Append)
