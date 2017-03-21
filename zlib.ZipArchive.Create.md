# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).Create

## Method Signature
```vbnet 
 Shared Function Create(ZipFile As FolderItem, Overwrite As Boolean = False, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION) As zlib.ZipArchive
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The archive file to create.|
|Overwrite|Boolean|Optional. If specified, whether the `ZipFile` will be overwritten if it exists.|
|CompressionLevel|Integer|Optional. If specified, the default compression level to use when zipping new entries. (0=store, 9=best)|

## Notes
Creates a new Zip archive and returns it.

## See also
* [ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Open)

