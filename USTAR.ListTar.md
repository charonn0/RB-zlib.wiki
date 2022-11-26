# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).ListTar

## Method Signature
```realbasic
 Protected Function ListTar(TarFile As FolderItem) As String()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TarFile|FolderItem|The archive file to read|

## Return value
An array of zero or more strings corresponding to the path & name of all files and directories in the tar archive.

## Remarks
This method enumerates the specified tar archive and returns a list of file paths.

## See also
* [USTAR.ReadTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.ReadTar)
* [USTAR.TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader)