# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarWriter](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter).AppendDirectory

## Method Signature
```realbasic 
 Sub AppendDirectory(Entry As FolderItem, RelativeRoot As FolderItem = Nil)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Entry|FolderItem|The directory to append to the archive.|
|RelativeRoot|FolderItem|Optional. The root directory of the archive (see remarks).|

## Remarks
Adds the directory represented by the `Entry` parameter to the archive. If `RelativeRoot` is specified then the `Entry` and all subdirectories and files within it will be stored as a sub directory (named as `Entry.Name`) of the archive root. If `RelativeRoot` is not specified then all subdirectories and files within the `Entry` directory are added to the archive root rather than in a subdirectory.