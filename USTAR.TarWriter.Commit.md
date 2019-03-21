# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarWriter](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter).Commit

## Method Signatures
```vbnet 
 Sub Commit(WriteTo As Writeable)
 Sub Commit(WriteTo As FolderItem, Overwrite As Boolean = False)
```

## Parameters
### `Commit(Writeable)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|Writeable|The stream to write the archive to.|


### `Commit(FolderItem, Boolean)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|FolderItem|The file to write the archive to.|
|Overwrite|Boolean|Optional. If `True`, then the `WriteTo` FolderItem is overwritten if it exists.|

## Remarks
Writes all entries to the archive file or stream. Pass an instance of ZStream to compress the archive.