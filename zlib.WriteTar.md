# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).WriteTar

## Method Signature
```vbnet
 Protected Function WriteTar(ToArchive() As FolderItem, OutputFile As FolderItem) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ToArchive|FolderItem array|A list of files to be appended to the archive|
|OutputFile|FolderItem|The archive file to which files should be appended.|

## Return value
Returns `True` if the operation was successful.

## Remarks
Creates or opens `OutputFile` as a [TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive) and appends the files specified by `ToArchive`.

## See also
* [zlib.ReadTar](https://github.com/charonn0/RB-zlib/wiki/zlib.ReadTar)
