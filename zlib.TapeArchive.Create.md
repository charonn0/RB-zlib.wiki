# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).Create

## Method Signature
```vbnet 
  Shared Function Create(TARFile As FolderItem, OverWrite As Boolean = False) As zlib.TapeArchive
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TARFile|FolderItem|The archive file to create.|
|OverWrite|Boolean|Optional. If specified, whether or not to overwrite an existing `TARFile`.|

## Remarks
Creates a new empty TAR archive and returns it.

## See also
* [TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive.Open)
