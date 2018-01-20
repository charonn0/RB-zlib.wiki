# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).EOF

## Method Signature
```vbnet 
 Function EOF() As Boolean Implements Readable.EOF
```

## Return value
Returns `True` if the compressed stream has no more data. If the stream is not opened for reading/deflation then this method will always return `False`.

## Remarks
This method is aggregated from `Readable.EOF`.