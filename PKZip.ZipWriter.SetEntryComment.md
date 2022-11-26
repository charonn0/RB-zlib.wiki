# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).SetEntryComment

## Method Signature
```realbasic 
 Sub SetEntryComment(Path As String, Comment As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to be commented upon.|
|Comment|String|The comment. To remove a previously set comment pass the empty string.|

## Remarks
Adds or updates the entry comment string. Comments must not exceed 64KB in length. 