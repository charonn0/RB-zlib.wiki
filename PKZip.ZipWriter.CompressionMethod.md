# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).CompressionMethod

## Property Declaration
```vbnet 
 Dim CompressionMethod As Integer
```

## Remarks
Sets the default compression method to use when writing the archive. This can be `METHOD_NONE`(0) or `METHOD_DEFLATE`(8) (zlib required). Other methods supported by the zip format are not implemented here (see also [RB-bzip2](https://github.com/charonn0/RB-bzip2)).

## See also
* [ZipWriter.SetEntryCompressionMethod](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter.SetEntryCompressionMethod)