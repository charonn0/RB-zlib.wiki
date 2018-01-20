# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).Open

## Method Signature
```vbnet 
 Shared Function Open(ZipFile As FolderItem, Readwrite As Boolean = False, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION) As zlib.ZipArchive
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The archive file to open.|
|ReadWrite|Boolean|Optional. If `True`, the archive is opened for writing/appending.|
|CompressionLevel|Integer|Optional. If `ReadWrite=True` then this is the default compression level for new entries.|

## Remarks
Opens an existing Zip archive and returns it.

## See also
* [ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).[Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Create)
