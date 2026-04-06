# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).ReadLine

## Method Signature
```realbasic 
 Function ReadLine(encoding As TextEncoding = Nil, EOL As String = "") As String
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|
|EOL|String|Optional. The EOL character sequence to use in lieu of the target platform sequence|

## Return value
The next line of decompressed text, including the EOL sequence.

## Remarks
Reads one line of decompressed text from the compressed stream. [CompressedStream.BufferedReading](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.BufferedReading) MUST be `True` otherwise an `IOException` will be raised.

## See also
* [CompressedStream.Read](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Read)
* [CompressedStream.ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.ReadAll)
