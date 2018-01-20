# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).Reset

## Method Signature
```vbnet 
 Sub Reset(MoveToEnd As Boolean = False)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|MoveToEnd|Boolean|Optional. If `True` then the archive will reset to the last entry instead of the first.|

## Remarks
Resets the archive and moves the current index to the first entry or last entry according to the `MoveToEnd` parameter.
