# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Deflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater).Strategy

## Property declaration
```vbnet 
 Dim Strategy As Integer
 ```

## Remarks
Gets and sets the compression Strategy for the stream. Can be changed at any time. The compression strategy can be one of these constants:

|Name|Comment|
|----|-------|
|Z_DEFAULT_STRATEGY|The default strategy. Suitable for general purposes.|
|Z_FILTERED|Emphasize Huffman Encoding over string-matching. Suitable for data containing mostly small values with a uniform distribution.|
|Z_HUFFMAN_ONLY|Force Huffman Encoding only.|