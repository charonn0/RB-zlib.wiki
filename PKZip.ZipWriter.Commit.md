# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).Commit

## Method Signatures
```realbasic 
 Sub Commit(WriteTo As BinaryStream)
 Sub Commit(WriteTo As FolderItem, Overwrite As Boolean = False)
```

## Parameters
### `Commit(BinaryStream)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|BinaryStream|The stream to write the archive to.|


### `Commit(FolderItem, Boolean)`
|Name|Type|Comment|
|----|----|-------|
|WriteTo|FolderItem|The file to write the archive to.|
|Overwrite|Boolean|Optional. If `True`, then the `WriteTo` FolderItem is overwritten if it exists.|

## Remarks
Writes all entries to the archive file or stream.

Note: If you passed a `Readable` object to the [`AppendEntry`](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter.AppendEntry) method then you must remember to rewind the stream if you intend to call `Commit` more than once (unless it was a `BinaryStream`, which will be rewound automatically.)