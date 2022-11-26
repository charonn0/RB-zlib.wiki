# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).SetEntryCompressionMethod

## Method Signature
```realbasic 
 Sub SetEntryCompressionMethod(Path As String, CompressionMethod As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to modify.|
|CompressionMethod|Integer|The [compression method](https://github.com/charonn0/RB-zlib/wiki/PKZip#remarks) to use on the entry.|

## Remarks
Sets the compression method to use on the entry specified by `Path`. This overrides [ZipWriter.CompressionMethod](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter.CompressionMethod). Supported methods are:

* `METHOD_NONE`(0)
* `METHOD_DEFLATE`(8) (zlib required)
* `METHOD_BZIP2`(12) ([bzip2](https://github.com/charonn0/RB-bzip2) required)