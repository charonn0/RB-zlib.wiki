# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Inflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater).Dictionary

## Property declaration
```realbasic 
 Dim Dictionary As MemoryBlock
 ```

## Remarks
Gets and sets the compression dictionary as an uncompressed byte sequence. May only be set immediately after the Constructor() or a call to Reset(), but before the first call to Inflate(). The compressor and decompressor must use exactly the same dictionary (see [Deflater.Dictionary](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Dictionary)).
