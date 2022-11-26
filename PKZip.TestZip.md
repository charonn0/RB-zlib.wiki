# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).TestZip

## Method Signature
```realbasic
 Protected Function TestZip(ZipFile As FolderItem) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The zip archive to test.|

## Return value
Returns `True` if the operation was successful.

## Remarks
Extracts the archive while discarding all output. If the operation completes without error then the archive is not corrupt.