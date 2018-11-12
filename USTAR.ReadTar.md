# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).ReadTar

## Method Signature
```vbnet
 Protected Function ReadTar(TarFile As FolderItem, ExtractTo As FolderItem, Overwrite As Boolean = False) As FolderItem()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TarFile|FolderItem|The archive file to read|
|ExtractTo|FolderItem|The directory to extract into|
|Overwrite|Boolean|Optional. If `True`, the the the `ExtractTo` file is overwritten if it exists.|

## Return value
Returns an array of FolderItems corresponding to the extracted files.

## See also
* [USTAR.WriteTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.WriteTar)