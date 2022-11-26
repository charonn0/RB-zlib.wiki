# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader).RepairZip

## Method Signature
```realbasic
 Protected Shared Function RepairZip(ZipFile As FolderItem, RecoveryFile As FolderItem, Optional LogFile As FolderItem) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipFile|FolderItem|The zip archive to repair.|
|RecoveryFile|FolderItem|A file or directory to save recovered files in.|
|LogFile|FolderItem|Optional. A file to write a recovery log to.|

## Return value
Returns `True` if the operation was successful.

## Remarks
This method extracts the `ZipFile` using less-efficient and/or more resilient and forgiving techniques. If the `RecoveryFile` is a directory then the archive is extracted to that directory. Otherwise the archive is extracted to a temporary folder and then re-zipped into a new archive.
