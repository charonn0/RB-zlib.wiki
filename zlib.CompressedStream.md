# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).CompressedStream

## Class Declaration
```realbasic
 Global Class CompressedStream
 Implements Readable,Writeable
```

## Remarks
A CompressedStream is a compressed data stream. Depending on the initialization options it can read or write DEFLATE-compressed streams, with or without zlib or gzip style headers/footers.

Instances of CompressedStream can be created directly from a `BinaryStream` or `MemoryBlock` by passing it to the `Constructor()` method, or from other kinds of objects through the `Open()` and `Create()` shared methods.

A CompressedStream has a reference to a `Writeable` object to which all compressed output is ultimately written; this is the "output stream". Another reference is held to a `Readable` object which is the ultimate source for all compressed input; this is the "input stream". Typically, when compressing you only specify the output stream and when decompressing only the input stream.

This class implements the [Readable](https://documentation.xojo.com/api/files/readable.html) and [Writeable](https://documentation.xojo.com/api/files/writeable.html) class interfaces.

## Methods
* [Close](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Close)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Constructor)
* [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.EOF)
* [Flush](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Flush)
* [Lookahead](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Lookahead)
* [Read](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Read)
* [ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.ReadAll)
* [ReadError](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.ReadError)
* [ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.ReadLine)
* [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Reset)
* [Sync](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Sync)
* [Write](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Write)
* [WriteError](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.WriteError)
* [WriteLine](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.WriteLine)

## Properties
* [BufferedReading As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.BufferedReading)
* [Deflater As zlib.Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Deflater)
* [Dictionary As MemoryBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Dictionary)
* [Encoding As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Encoding)
* [Inflater As zlib.Decompressor](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Inflater)
* [IsReadable As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.IsReadable)
* [IsWriteable As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.IsWriteable)
* [LastError As Int32](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.LastError)
* [Level As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Level)
* [Ratio As Single](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Ratio)
* [Strategy As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Strategy)
* [TotalIn As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.TotalIn)
* [TotalOut As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.TotalOut)

## Shared Methods
* [Create](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Create)
* [Open](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Open)

## Example
This example creates an in-memory compression stream by calling [Constructor(MemoryBlock)](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream.Constructor), and writes some data that will be compressed using GZip at maximum compression:

```realbasic
  Dim output As New MemoryBlock(0)
  Dim compressor As New CompressedStream(output, zlib.GZIP_ENCODING)
  compressor.Write("Hello, world!")
  compressor.Close
```

This example reads raw compressed bytes from a `BinaryStream` that also has sections of uncompressed bytes. `BufferedReading` is set to `False` because we need the `CompressedStream` to read exactly the number of bytes we tell it to. 

```realbasic
  Dim binstream As BinaryStream = BinaryStream.Open(GetOpenFolderItem(""))
  Dim decompressor As CompressedStream = CompressedStream.Open(binstream, zlib.RAW_ENCODING)
  decompressor.BufferedReading = False
  
  Dim uncompressedpart1, uncompressedpart2, compressedpart1, compressedpart2 As String
  ' read raw bytes
  uncompressedpart1 = binstream.Read(LengthOfUncompressedPart1)
  ' read compressed bytes
  compressedpart1 = decompressor.Read(LengthOfCompressedPart1)
  ' read some more raw bytes
  uncompressedpart2 = binstream.Read(LengthOfUncompressedPart2)
  ' read some more compressed bytes
  compressedpart2 = decompressor.Read(LengthOfCompressedPart2)
  'etc.
```