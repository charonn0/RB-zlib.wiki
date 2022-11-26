# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).ListZip

## Method Signature
```realbasic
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
* [PKZip.ReadZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.ReadZip)
* [PKZip.ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader)