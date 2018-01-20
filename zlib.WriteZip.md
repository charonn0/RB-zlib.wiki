# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).WriteZip

## Method Signature
```vbnet
 Protected Function WriteZip(RelativeRoot As FolderItem = Nil, ToArchive() As FolderItem, OutputFile As FolderItem) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|RelativeRoot|FolderItem|The common root directory of all the files to be zipped.|
|ToArchive|FolderItem array|A list of files to be appended to the archive|
|OutputFile|FolderItem|The archive file to which files should be appended.|

## Return value
Returns `True` if the operation was successful.

## Remarks
Creates the `OutputFile` as a [ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive) and appends the files specified by `ToArchive`.

NOTE: This function currently does not create valid zip files. Some archivers will still be able to read the resulting archive, including this project's unzip features. This will be fixed before long.

## See also
* [zlib.ReadZip](https://github.com/charonn0/RB-zlib/wiki/zlib.ReadZip)
