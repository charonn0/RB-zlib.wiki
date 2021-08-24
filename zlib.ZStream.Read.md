# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Read

## Method Signature
```xojo 
 Function Read(Count As Integer, encoding As TextEncoding = Nil) As String Implements Readable.Read
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Count|Integer|The number of bytes to read (see remarks)|
|encoding|TextEncoding|Optional. The encoding of the decompressed data|

## Return value
The decompressed data. 

## Remarks
This method reads from the compressed stream. 

If [`BufferedReading`](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.BufferedReading) is `True` (the default) then this method will read as many compressed bytes as are necessary  to produce exactly `count` decompressed bytes (or until [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF) if there are fewer than `count` decompressed bytes remaining in the stream). 

If `BufferedReading` is `False` then exactly `count` compressed bytes are read and fed into the decompressor. Any decompressed output is returned: depending on the size of the read request and the state of the decompressor this method might return zero bytes. A zero-length return value does not indicate an error or the end of the stream; continue to `Read` from the stream until [EOF=True](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF).

## See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadLine)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadAll)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Lookahead](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Lookahead)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF)
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Open)
