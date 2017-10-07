# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).Constructor

## Method Signatures
```vbnet 
 Protected Sub Constructor(ArchiveStream As BinaryStream)
 Protected Sub Constructor(ArchiveStream As BinaryStream, CompressionLevel As Integer)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ArchiveStream|BinaryStream|A stream containing zip data.|
|CompressionLevel|Integer|Optional. If specified, the default compression level for new entries.|

## Notes
Creates a new instance of ZipArchive using the stream specified as `ZipStream` as the archive. If a `CompressionLevel` is specified then the stream is opened for writing as well as reading.

## See also
* [ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).[Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Create)
* [ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Open)
