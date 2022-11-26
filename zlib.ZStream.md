# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).ZStream

## Class Declaration
```realbasic
 Protected Class ZStream
 Implements Readable,Writeable
```

## Remarks
A ZStream is a compressed data stream. Depending on the initialization options it can read or write DEFLATE-compressed streams, with or without zlib or gzip style headers/footers.

Instances of ZStream can be created directly from a `BinaryStream` or `MemoryBlock` by passing it to the `Constructor()` method, or from other kinds of objects through the `Open()` and `Create()` shared methods.

A ZStream has a reference to a `Writeable` object to which all compressed output is ultimately written; this is the "output stream". Another reference is held to a `Readable` object which is the ultimate source for all compressed input; this is the "input stream". Typically, when compressing you only specify the output stream and when decompressing only the input stream.

This class implements the [Readable](http://docs.xojo.com/index.php/Readable) and [Writeable](http://docs.xojo.com/index.php/Writeable) class interfaces.

## Methods
* [Close](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Close)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Constructor)
* [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.EOF)
* [Flush](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Flush)
* [Lookahead](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Lookahead)
* [Read](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Read)
* [ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadAll)
* [ReadError](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadError)
* [ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.ReadLine)
* [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Reset)
* [Sync](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Sync)
* [Write](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Write)
* [WriteError](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.WriteError)
* [WriteLine](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.WriteLine)

## Properties
* [BufferedReading As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.BufferedReading)
* [Deflater As zlib.Deflater](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Deflater)
* [Dictionary As MemoryBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Dictionary)
* [Encoding As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Encoding)
* [Inflater As zlib.Inflater](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Inflater)
* [IsReadable As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.IsReadable)
* [IsWriteable As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.IsWriteable)
* [LastError As Int32](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.LastError)
* [Level As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Level)
* [Ratio As Single](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Ratio)
* [Strategy As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Strategy)
* [TotalIn As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.TotalIn)
* [TotalOut As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.TotalOut)

## Shared Methods
* [Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Create)
* [Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Open)

## Example
This example creates an in-memory compression stream by calling [Constructor(MemoryBlock)](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Constructor), and writes some data that will be compressed using GZip at maximum compression:

```realbasic
  Dim output As New MemoryBlock(0)
  Dim compressor As New zlib.ZStream(output, zlib.Z_BEST_COMPRESSION, zlib.GZIP_ENCODING)
  compressor.Write("Hello, world!")
  compressor.Close
```

This example reads raw compressed bytes from a `BinaryStream` that also has sections of uncompressed bytes. `BufferedReading` is set to `False` because we need the `ZStream` to read exactly the number of bytes we tell it to. 

```realbasic
  Dim binstream As BinaryStream = BinaryStream.Open(GetOpenFolderItem(""))
  Dim decompressor As zlib.ZStream = zlib.ZStream.Open(binstream, zlib.RAW_ENCODING)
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