# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Decompressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor).SyncToNextFlush

## Method Signature
```realbasic 
 Function SyncToNextFlush(ReadFrom As Readable, MaxCount As Integer = -1) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ReadFrom|[`Readable`](http://docs.xojo.com/index.php/Readable)|The stream from which to read compressed data.|
|MaxCount|`Integer`|Optional. If specified, the maximum number of compressed bytes to read.|

## Remarks
This method reads compressed bytes from `ReadFrom` until a possible full flush point is detected. If a flush point is detected then this method returns `True` and the [`Total_In`](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_In) method will reflect the point in the input where it was detected.