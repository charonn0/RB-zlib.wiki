# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).Inflater

## Class Declaration
```realbasic
 Protected Class Inflater
```

## Remarks
This class represents a decompression stream. If you don't need low-level control over the decompression process then the easier to use [CompressedStream class](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream) should be preferred.

## Methods
* [Avail_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_In)
* [Avail_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_Out)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Constructor)
* [Inflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Inflate)
* [InflateMark](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.InflateMark)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.LastError)
* [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Reset)
* [SyncToNextFlush](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.SyncToNextFlush)
* [Total_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_In)
* [Total_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_Out)

## Properties
* [DataType As UInt32](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.DataType)
* [Dictionary As MemoryBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Dictionary)
* [Encoding As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Encoding)
* [IgnoreChecksums As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.IgnoreChecksums)
* [IsOpen As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.IsOpen)

## Example
This example gunzips a string:

```realbasic
  Dim gzstring As String ' assume a gzipped string 
  Dim inf As New zlib.Inflater(zlib.GZIP_ENCODING)
  Dim uncompressed As String = inf.Inflate(gzstring)
```