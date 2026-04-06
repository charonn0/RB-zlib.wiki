# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).ReadAll

## Method Signature
```realbasic 
 Function ReadAll(encoding As TextEncoding = Nil) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

## Return value
The entirety of the decompressed stream. If the entire decompressed stream will not fit in memory then an `OutOfMemoryException` will be raised.

## Remarks
Reads and decompresses the stream from the current position until [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.EOF).

## See also
* [CompressedStream.Read](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Read)
* [CompressedStream.ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.ReadLine)
* [CompressedStream.Open](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Open)
