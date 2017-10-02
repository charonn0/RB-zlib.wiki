# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).ReadZip

## Method Signature
```vbnet
 Protected Function ReadZip(ZipFile As FolderItem, ExtractTo As FolderItem, Overwrite As Boolean = False) As FolderItem()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The archive file to read|
|ExtractTo|FolderItem|The directory to extract into|
|Overwrite|Boolean|If `True`, existing local files will be overwritten.|

## Return value
An array of zero or more FolderItems corresponding to the extracted files & directories. 

## Remarks
This method extracts the specified zip archive into the output directory. The directory structure of the archive is preserved and missing subdirectories of the target directory will be created automatically. If `Overwrite` is `False` and an existing _file_ is encountered then an IOException will be raised.

## See also
* [zlib.ListZip](https://github.com/charonn0/RB-zlib/wiki/zlib.ListZip)
* [zlib.ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive)