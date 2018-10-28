# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).AppendDirectory

## Method Signature
```vbnet 
 Function AppendDirectory(Entry As FolderItem, Recursive As Boolean = True) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Entry|FolderItem|The directory to append to the archive.|
|Recursive|Boolean|Optional. If `True`, then sub-directories and files within the `Entry` directory will be appended too.|

## Return value
Returns the path of the directory within the archive.

## Remarks
Appends a directory structure to the archive.