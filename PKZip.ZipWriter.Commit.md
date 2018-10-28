# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).Commit

## Method Signatures
```vbnet 
 Sub Commit(WriteTo As BinaryStream)
 Sub Commit(WriteTo As FolderItem, Overwrite As Boolean = False)
```

## Parameters
### `AppendEntry(BinaryStream)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|Writeable|The stream to write the archive to.|


### `AppendEntry(String, Readable, UInt32, Date)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|FolderItem|The file to write the archive to.|
|Overwrite|Boolean|Optional. If `True`, then the `WriteTo` FolderItem is overwritten if it exists.|

## Remarks
Writes all entries to the archive file or stream.