# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).Deflater

## Class Declaration
```realbasic
 Protected Class Deflater
```

## Remarks
This class represents a compression stream. If you don't need low-level control over the compression process then the easier to use [CompressedStream class](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream) should be preferred.

## Methods
* [Avail_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_In)
* [Avail_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_Out)
* [CompressBound](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.CompressBound)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Constructor)
* [Deflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Deflate)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.LastError)
* [Prime](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Prime)
* [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Reset)
* [SetHeader](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.SetHeader)
* [Total_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_In)
* [Total_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_Out)
* [Tune](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Tune)

## Properties
* [DataType As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.DataType)
* [Dictionary As MemoryBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Dictionary)
* [Encoding As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Encoding)
* [IsOpen As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.IsOpen)
* [Level As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Level)
* [Pending As Single](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Pending)
* [Strategy As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Strategy)

## Example
This example gzips a string:

```realbasic
  Dim def As New zlib.Deflater(zlib.Z_BEST_COMPRESSION, zlib.Z_DEFAULT_STRATEGY, zlib.GZIP_ENCODING, zlib.DEFAULT_MEM_LVL)
  Dim compressed As String = def.Deflate("Hello, world!", zlib.Z_FINISH)
```
This example uses a very short input string, so short that compressing happens in one call to `Deflate`. However, `Deflate` does not necessarily consume compressed data immediately. The "sliding window" determines the size of the compression buffer, and the size of the compression buffer determines how many uncompressed bytes have to be consumed in order to emit one or more compressed bytes.

In the above example we are passing `Z_FINISH` to `Deflate`, which tells the decompressor that no more data is coming and it should emit everything it has left in the buffer. You must always do this when you're finished compressing otherwise the uncompressed bytes still in the buffer will be lost. Refer to the zlib documentation on the various ways you can flush the compression buffer short of `Z_FINISH`.