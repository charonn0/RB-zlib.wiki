# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).ZStream

## Class Declaration
```vbnet
 Protected Class ZStream
 Implements zlib.CompressedStream
```

## Remarks
This represents a deflate stream. Depending on the initialization options this class can read/write streams compressed using DEFLATE(with or without header/footer) or GZIP.

A ZStream has a reference to a `Writeable` object to which all compressed output is ultimately written; this is the "output stream". A corresponding `Readable` object is the ultimate source for all compressed input; this is the "input stream".

Typically, when compressing you only specify the output stream and when decompressing only the input stream. However both may be used simultaneously. This can be useful if you need to read and write both compressed and uncompressed bytes from a single stream (e.g. a zip stream), or to create one end of a (de)compressed "pipe" by using two distinct streams.

This class implements the [CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream), [Readable](http://docs.xojo.com/index.php/Readable), and [Writeable](http://docs.xojo.com/index.php/Writeable) class interfaces.

## Methods
* [Close](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Close)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Constructor)
* [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF)
* [Flush](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Flush)
* [IsReadable](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.IsReadable)
* [IsWriteable](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.IsWriteable)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.LastError)
* [Lookahead](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Lookahead)
* [Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
* [ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadAll)
* [ReadError](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadError)
* [ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadLine)
* [Sync](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Sync)
* [Write](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Write)
* [WriteError](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.WriteError)
* [WriteLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.WriteLine)

## Properties
* [BufferedReading As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.BufferedReading)
* [Dictionary As MemoryBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Dictionary)
* [Encoding As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Encoding)
* [Level As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Level)
* [Ratio As Single](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Ratio)
* [Strategy As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Strategy)
* [TotalIn As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.TotalIn)
* [TotalOut As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.TotalOut)

## Shared Methods
* [Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Create)
* [CreatePipe](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.CreatePipe)
* [Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Open)

## Example
This example creates an in-memory compression stream by calling [Constructor(MemoryBlock)](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Constructor), and writes some data that will be compressed using GZip at maximum compression:

```vbnet
  Dim output As New MemoryBlock(0)
  Dim compressor As New zlib.ZStream(output, zlib.Z_BEST_COMPRESSION, zlib.Z_DEFAULT_STRATEGY, zlib.GZIP_ENCODING)
  compressor.Write("Hello, world!")
  compressor.Close
```

## See also
* [CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream)