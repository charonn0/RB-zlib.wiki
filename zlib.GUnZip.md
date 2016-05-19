#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).GUnZip

##Method Signature
```vbnet
 Protected Function GUnZip(InputFile As FolderItem, OutputStream As Writeable) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|InputFile|FolderItem|The GZipped file to decompress|
|OutputStream|Writeable|The stream to which uncompressed data should be written|

##Return value
Returns `True` if there were no errors.

##Notes
Decompresses a GZipped file.

##See also
* [zlib.GZip](https://github.com/charonn0/RB-zlib/wiki/zlib.GZip)