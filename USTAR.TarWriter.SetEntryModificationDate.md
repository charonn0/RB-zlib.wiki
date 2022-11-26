# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarWriter](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter).SetEntryModificationDate

## Method Signature
```realbasic 
 Sub SetEntryModificationDate(Path As String, ModDate As Date)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to modify.|
|ModDate|Date|The modification date for the entry.|

## Remarks
Sets the modification date for the entry. When not specified the modification date will be the current date.