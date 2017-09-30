# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).AppendFile

## Method Signature
```vbnet 
 Function AppendFile(ZipPath As String, FileData As Readable, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION, ResetIndex As Integer = - 1) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ZipPath|String|The path and path of the file entry relative to the archive root.|
|FileData|Readable|The uncompressed file data, or `Nil` if no data (e.g. a directory).|
|CompressionLevel|Integer|Optional. If specified, the compression level to use when zipping the entry. (0=store, 9=best)|
|ResetIndex|Integer|Optional. If specified, the index to move to after adding the file. The default is `-1` which moves to the end/last added entry.|


## Notes
Compresses the `FileData` and appends it as a new file entry in the archive's central directory. To append a directory entry pass `Nil` as the `FileData` parameter. 

Notice: This method does not as yet function correctly. 