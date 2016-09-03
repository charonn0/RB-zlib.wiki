#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).ReadZip

##Method Signature
```vbnet
 Protected Function ReadZip(ZipFile As FolderItem, ExtractTo As FolderItem, Overwrite As Boolean = False) As FolderItem()
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The archive file to read|
|ExtractTo|FolderItem|The directory to extract into|
|Overwrite|Boolean|If `True`, existing local files will be overwritten.|

##Return value
Returns an array of FolderItems corresponding to the extracted files.

##See also
* [zlib.ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive)