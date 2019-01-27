# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).Inflater

## Class Declaration
```vbnet
 Protected Class Inflater
```

## Remarks
This class performs decompression of a `deflate` stream. If you don't need low-level control over the decompression process then the easier to use [ZStream class](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream) should be preferred.

## Methods
* [Avail_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_In)
* [Avail_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Avail_Out)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Constructor)
* [Inflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Inflate)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.LastError)
* [SyncToNextFlush](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.SyncToNextFlush)
* [Total_In](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_In)
* [Total_Out](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.Total_Out)

## Properties
* [DataType](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.DataType)
* [Dictionary](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Dictionary)
* [Encoding](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Encoding)
* [IsOpen](https://github.com/charonn0/RB-zlib/wiki/zlib.FlateEngine.IsOpen)

## Example
This example gunzips a string:

```vbnet
  Dim gzstring As String ' assume a gzipped string 
  Dim inf As New zlib.Inflater(zlib.GZIP_ENCODING)
  Dim uncompressed As String = inf.Inflate(gzstring)
```