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
Sets the compression level to use on the entry specified by `Path`. This can be `METHOD_NONE`(0) or `METHOD_DEFLATE`(8) (zlib required). Other methods supported by the zip format are not implemented here (see also [RB-bzip2](https://github.com/charonn0/RB-bzip2)).