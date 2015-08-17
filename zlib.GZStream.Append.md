#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).Append

##Method Signature
```vbnet 
 Shared Function Append(GzipFile As FolderItem, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION) As zlib.GZStream
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|GzipFile|FolderItem|The existing gzip file to append to|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are from `0` (no compression) to `9` (best compression)|

##Notes
Opens an existing gzip file for writing. New data is appended to the file.

##See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Write)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Create](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Create)
