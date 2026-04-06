# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).Decompressor

## Class Declaration
```realbasic
 Protected Class Decompressor
```

## Remarks
This class represents a decompression stream. If you don't need low-level control over the decompression process then the easier to use [CompressedStream class](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream) should be preferred.

## Methods
* [Avail_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_In)
* [Avail_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_Out)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.Constructor)
* [InflateMark](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.InflateMark)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.LastError)
* [Process](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.Process)
* [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.Reset)
* [SyncToNextFlush](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.SyncToNextFlush)
* [Total_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_In)
* [Total_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_Out)

## Properties
* [DataType As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.DataType)
* [Dictionary As MemoryBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.Dictionary)
* [Encoding As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.Encoding)
* [IgnoreChecksums As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.IgnoreChecksums)
* [IsOpen As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.IsOpen)

## Example
This example gunzips a string:

```realbasic
  Dim gzstring As String ' assume a gzipped string 
  Dim inf As New zlib.Decompressor(zlib.GZIP_ENCODING)
  Dim uncompressed As String = inf.Process(gzstring)
```