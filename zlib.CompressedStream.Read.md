# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).Read

## Method Signature
```vbnet 
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String Implements Readable.Read
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|Integer|The number of compressed bytes to read|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

## Return value
The decompressed data. 

## Remarks
This method is aggregated from `Readable.Read`. Reads `Count` bytes from the compressed stream. The data are decompressed and then returned.