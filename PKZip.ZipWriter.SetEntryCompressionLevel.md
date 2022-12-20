# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).SetEntryCompressionLevel

## Method Signature
```realbasic 
 Sub SetEntryCompressionLevel(Path As String, CompressionLevel As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to modify.|
|CompressionLevel|Integer|The compression level to use on the entry.|

## Remarks
Sets the compression level to use on the specified entry, overriding [ZipWriter.CompressionLevel](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter.CompressionLevel). 0=none; 1=fastest; 9=best. 