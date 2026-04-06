# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Decompressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor).Dictionary

## Property declaration
```realbasic 
 Dim Dictionary As MemoryBlock
 ```

## Remarks
Gets and sets the compression dictionary as an uncompressed byte sequence. May only be set after the `Constructor()` or a call to `Reset()` and before a subsequent call to `Inflate()`. The compressor and decompressor must use exactly the same dictionary (see [Compressor.Dictionary](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Dictionary)).
