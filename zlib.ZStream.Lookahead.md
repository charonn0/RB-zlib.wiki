# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Lookahead

## Method Signature
```vbnet 
 Function Lookahead(encoding As TextEncoding = Nil) As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

## Return value
The decompressed data that is still in the read buffer.

## Remarks
This method returns the contents of the read buffer if [`BufferedReading`](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.BufferedReading) is `True` (the default). If the read buffer has fewer than two bytes remaining in it then a new chunk of data is read into the buffer.

## See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
