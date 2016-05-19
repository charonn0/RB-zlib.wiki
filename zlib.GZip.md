#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).GZip

##Method Signature
```vbnet
 Protected Function GZip(InputStream As Readable, OutputFile As FolderItem, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION, Strategy As Integer = zlib.Z_DEFAULT_STRATEGY) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|InputStream|Readable|The stream to be compressed|
|OutputFile|FolderItem|The file to which compressed data should be written|
|CompressionLevel|Integer|Optional. If specified, the GZip compression level to use (0-9)|
|Strategy|Integer|Optional. If specified, the GZip compression strategy to use|

##Return value
Returns `True` if there were no errors.

##Notes
Compresses a stream into a gzip file.

##See also
* [zlib.GUnZip](https://github.com/charonn0/RB-zlib/wiki/zlib.GUnZip)