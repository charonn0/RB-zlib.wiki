# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).Create

## Method Signature
```vbnet 
 Shared Function Create(ZipFile As FolderItem, Items() As FolderItem, RootDirectory As FolderItem = Nil, Overwrite As Boolean = False, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION) As Boolean
 Shared Function Create(ZipFile As FolderItem, RootDirectory As FolderItem, Overwrite As Boolean = False, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION) As Boolean

```

## Parameters
### `Create(FolderItem, FolderItem(), FolderItem, Boolean, Integer)`
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The archive file to create.|
|Items|FolderItem array|An array of FolderItems to be archived.|
|RootDirectory|FolderItem|Optional. The directory that items in the archive are relative to.|
|Overwrite|Boolean|Optional. If `True`, the `ZipFile` is overwritten if it exists.|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are `0`(none) to `9`(best)|


### `Create(FolderItem, FolderItem, Boolean, Integer)`
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The archive file to create.|
|RootDirectory|FolderItem|The directory to be recursively archived.|
|Overwrite|Boolean|Optional. If `True`, the `ZipFile` is overwritten if it exists.|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are `0`(none) to `9`(best)|

## Remarks
Creates a new zip archive, optionally preserving the directory structure.

## See also
* [zlib.WriteZip](https://github.com/charonn0/RB-zlib/wiki/zlib.WriteZip)
