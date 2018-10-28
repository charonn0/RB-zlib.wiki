# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).SetEntryCompressionMethod

## Method Signature
```vbnet 
 Sub SetEntryCompressionMethod(Path As String, CompressionMethod As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to modify.|
|CompressionMethod|Integer|The compression method to use on the entry.|

## Remarks
Sets the compression level to use on the current entry. 0=none; 8=deflate