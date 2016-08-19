# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).Inflater

##Class Declaration
```vbnet
 Public Class Inflater
```

##Notes
This class performs decompression of a `deflate` stream.

##Methods
* [Avail_In](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Avail_In)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Constructor)
* [Inflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.Inflate)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater.LastError)

##Example
This example gunzips a string:

```vbnet
  Dim gzstring As String ' assume a gzipped string 
  Dim inf As New zlib.Inflater(zlib.GZIP_ENCODING)
  Dim uncompressed As String = inf.Inflate(gzstring)
```