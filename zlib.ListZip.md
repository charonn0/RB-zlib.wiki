# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).ListZip

## Method Signature
```vbnet
 Protected Function ListZip(ZipFile As FolderItem) As String()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The archive file to read|

## Return value
An array of zero or more strings corresponding to the path & name of all files and directories in the zip archive.

## Remarks
This method enumerates the specified zip archive and returns a list of file paths.

## See also
* [zlib.ReadZip](https://github.com/charonn0/RB-zlib/wiki/zlib.ReadZip)
* [zlib.ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive)