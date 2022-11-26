# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).SetEntryExtraData

## Method Signature
```realbasic 
 Sub SetEntryExtraData(Path As String, Extra As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to modify.|
|Extra|MemoryBlock|The extra data for the entry.|

## Remarks
Sets the custom extra data for the entry. The extra data may be no longer than 64KB