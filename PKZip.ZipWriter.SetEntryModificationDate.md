# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).SetEntryModificationDate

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
Sets the modification date for the entry. When not specified the modification date will be the current date. The zip date format has a year range of 1980-2099, a resolution of 2 seconds, and no time zone.