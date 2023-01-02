# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Deflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater).Dictionary

## Property declaration
```realbasic 
 Dim Dictionary As MemoryBlock
 ```

## Remarks
Sets the compression dictionary from the given uncompressed byte sequence, or returns the previously set byte sequence. May only be set after the `Constructor()` or a call to `Reset()` and before subsequent calls to `Deflate()`. The compressor and decompressor must use exactly the same dictionary (see [Inflater.Dictionary](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Dictionary)).

