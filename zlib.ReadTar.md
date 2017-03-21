# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).ReadTar

## Method Signature
```vbnet
 Protected Function ReadTar(TarFile As FolderItem, ExtractTo As FolderItem) As FolderItem()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TarFile|FolderItem|The archive file to read|
|ExtractTo|FolderItem|The directory to extract into|

## Return value
Returns an array of FolderItems corresponding to the extracted files.

## See also
* [zlib.WriteTar](https://github.com/charonn0/RB-zlib/wiki/zlib.WriteTar)
* [zlib.TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive)