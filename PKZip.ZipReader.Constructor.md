# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader).Constructor

## Method Signatures
```vbnet 
 Sub Constructor(ZipStream As BinaryStream, Force As Boolean = False)
 Sub Constructor(ZipStream As FolderItem, Force As Boolean = False)
```

## Parameters
### `Constructor(BinaryStream, Boolean)`
|Name|Type|Comment|
|----|----|-------|
|ZipStream|BinaryStream|The zip archive to read from.|
|Force|Boolean|Optional. If `True`, then the archive is forcibly read.|


### `Constructor(FolderItem, Boolean)`
|Name|Type|Comment|
|----|----|-------|
|ZipStream|FolderItem|The zip archive to read from.|
|Force|Boolean|Optional. If `True`, then the archive is forcibly read.|

## Remarks
Opens the archive for reading. If `Force=True` then more forgiving and error-tolerant techniques are used.