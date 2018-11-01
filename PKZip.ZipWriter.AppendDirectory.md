# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).AppendDirectory

## Method Signature
```vbnet 
 Sub AppendDirectory(Entry As FolderItem, RelativeRoot As FolderItem = Nil)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Entry|FolderItem|The directory to append to the archive.|
|RelativeRoot|FolderItem|Optional. The root directory of the archive (see remarks).|

## Remarks
Appends a directory structure to the archive.

The `RelativeRoot` parameter is used to generate file paths within the archive. If this parameter is `Nil` then the root directory of the archive is used (i.e. the contents of the `Entry` directory are put into the root instead of a new subdirectory.)