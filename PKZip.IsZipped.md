# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).IsZipped

## Method Signature
```realbasic
 Function IsZipped(Extends TargetFile As FolderItem, ScanStructure As Boolean = False) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TargetFile|FolderItem|The file to examine|
|ScanStructure|Boolean|Optional. If `True` then the archive is [checked for consistency](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.Reset). This does not verify the contents of the archive, only the structure of the archive itself.|

## Return value
Returns `True` if the file is likely a Zip archive. 

## See also
* [PKZip.ReadZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.ReadZip)
* [PKZip.ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader)
