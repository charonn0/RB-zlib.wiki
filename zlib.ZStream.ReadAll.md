# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).ReadAll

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
Reads and decompresses the stream from the current position until [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF).

## See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadLine)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Open)
