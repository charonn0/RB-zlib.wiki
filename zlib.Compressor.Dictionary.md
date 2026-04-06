# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor).Dictionary

## Property declaration
```realbasic 
 Dim Dictionary As MemoryBlock
 ```

## Remarks
Sets the compression dictionary from the given uncompressed byte sequence, or returns the previously set byte sequence. May only be set after the `Constructor()` or a call to `Reset()` and before subsequent calls to `Process()`. The compressor and decompressor must use exactly the same dictionary (see [Decompressor.Dictionary](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.Dictionary)).

