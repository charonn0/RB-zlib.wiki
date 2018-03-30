# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Sync

## Method Signature
```vbnet 
 Function Sync(MaxCount As Integer = -1) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|MaxCount|Integer|Optional. The maximum number of compressed bytes to read.|

## Return value
Returns `True` if a possible flush point was detected.

## Remarks
This method reads compressed bytes from the input BinaryStream until a possible full flush point is detected. If a flush point was found then decompressor switches to `RAW_ENCODING`, the `Position` property of the input BinaryStream is moved to the flush point, and this method returns True.

## See also
* [Inflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater).[SyncToNextFlush](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.SyncToNextFlush)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Flush](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Flush)
