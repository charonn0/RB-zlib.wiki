# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).ReadLine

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
Reads one line of decompressed text from the compressed stream.

## See also
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[Read](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Read)
* [GZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream).[ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.ReadAll)
