# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).ReadAll

## Method Signature
```vbnet 
 Function ReadAll(encoding As TextEncoding = Nil) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

## Return value
The entirety of the decompressed stream. If the entire decompressed stream will not fit in memory then an `OutOfMemoryException` will be raised.

## Remarks
Reads and decompresses the stream from the current position until [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.EOF).

## See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Read)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.ReadLine)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Open)
