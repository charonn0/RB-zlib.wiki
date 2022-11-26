# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).TestTar

## Method Signature
```realbasic
 Protected Function TestTar(TarFile As FolderItem) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TarFile|FolderItem array|The archive to be tested.|

## Return value
Returns `True` if the test operation completed with no errors.

## Remarks
Extracts the archive while discarding all output. If the operation completes without error then the archive is not corrupt. 
