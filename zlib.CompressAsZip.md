# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).CompressAsZip

## Method Signature
```realbasic
 Function CompressAsZip(Extends Root As FolderItem, Optional OutputFile As FolderItem) As FolderItem
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Root|FolderItem|The root of the directory to zip|
|OutputFile|FolderItem|Optional. The path to create the zip file at|

## Return value
The resulting zip file, or `Nil` on error.

## Remarks
Compresses a directory into a zip file, including all subdirectories and files.

## See also
* [zlib.ReadZip](https://github.com/charonn0/RB-zlib/wiki/zlib.ReadZip)