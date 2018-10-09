# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).WriteZip

## Method Signatures
```vbnet
 Protected Function WriteZip(ToArchive() As FolderItem, OutputFile As FolderItem) As Boolean
 Protected Function WriteZip(ToArchive As FolderItem, OutputFile As FolderItem) As Boolean
End Function

```

## Parameters
### `WriteZip(FolderItem(), FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|ToArchive|FolderItem array|A list of files and folders to be archived.|
|OutputFile|FolderItem|The archive file.|


### `WriteZip(FolderItem, FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|ToArchive|FolderItem|The directory to be recursively archived.|
|OutputFile|FolderItem|The archive file.|

## Return value
Returns `True` if the operation was successful.

## Remarks
Creates the `OutputFile` as a Zip archive containing the files specified by `ToArchive`.

## See also
* [zlib.ReadZip](https://github.com/charonn0/RB-zlib/wiki/zlib.ReadZip)
* [zlib.ZipArchive.Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Create)
