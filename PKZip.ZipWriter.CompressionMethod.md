# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).CompressionMethod

## Property Declaration
```realbasic 
 Dim CompressionMethod As Integer
```

## Remarks
Sets the default [compression method](https://github.com/charonn0/RB-zlib/wiki/PKZip#remarks) to use when writing the archive. Supported methods are:

* `METHOD_NONE`(0)
* `METHOD_DEFLATE`(8) (zlib required)
* `METHOD_BZIP2`(12) ([bzip2](https://github.com/charonn0/RB-bzip2) required)

## See also
* [ZipWriter.SetEntryCompressionMethod](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter.SetEntryCompressionMethod)