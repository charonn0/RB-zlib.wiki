# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream).BufferedReading

## Property declaration
```realbasic 
 Dim BufferedReading As Boolean
 ```

## Remarks
When `False`, [CompressedStream.Read(Count)](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Read) will read `Count` **compressed** bytes and return zero or more (possibly _a lot_ more) **decompressed** bytes. The decompressor will emit zero bytes if no output can be generated without further input; users should continue reading until [`EOF=True`](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.EOF) even if zero bytes are returned.

When `True` (default), `CompressedStream.Read(Count)` will return either exactly `Count` **decompressed** bytes, buffering any leftovers in memory until the next call to `CompressedStream.Read(Count)`; or, fewer than `Count` bytes if there is not enough bytes left to read from the stream.

## See also
* [CompressedStream.Lookahead](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Lookahead)