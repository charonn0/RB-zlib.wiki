# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarWriter](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter).Commit

## Method Signatures
```realbasic 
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
Writes all entries to the archive file or stream. When writing to a FolderItem the archive is not compressed. Pass an instance of [CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream) (typically configured to use GZip encoding) to compress the archive.