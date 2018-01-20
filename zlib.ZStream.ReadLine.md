# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).ReadLine

## Method Signature
```vbnet 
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
Reads one line of decompressed text from the compressed stream. [ZStream.BufferedReading](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.BufferedReading) MUST be `True` otherwise an `IOException` will be raised.

## See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadAll)
