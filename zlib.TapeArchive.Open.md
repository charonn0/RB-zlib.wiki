# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).Open

## Method Signature
```vbnet 
 Shared Function Open(TARFile As FolderItem, ReadWrite As Boolean = True) As zlib.TapeArchive
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TARFile|FolderItem|The archive file to open.|
|ReadWrite|Boolean|Optional. If specified, whether or not to open `TARFile` for writing.|

## Remarks
Opens an existing TAR archive and returns it.

## See also
* [TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).[Create](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive.Create)
