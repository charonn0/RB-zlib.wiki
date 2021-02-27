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
Adds the directory represented by the `Entry` parameter to the archive. If `RelativeRoot` is specified then the `Entry` and all subdirectories and files within it will be stored as a sub directory (named as `Entry.Name`) of the archive root. If `RelativeRoot` is not specified then all subdirectories and files within the `Entry` directory are added to the archive root rather than in a subdirectory.

For example, assume you have a directory with four items:

    Root
     |-SubDir
       |-File1
       |-File2
       |-File3

Calling `AppendDirectory(SubDir)` will add `File1`, `File2`, and `File3` to the root of the zip archive. Calling `AppendDirectory(SubDir, Root)` will add a directory, named "Subdir" and containing the three files, to the root of the zip archive.