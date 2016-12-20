# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).GZStream

##Class Declaration
```vbnet
 Public Class GZStream
 Implements Readable, Writeable
```

##Notes
This represents a gzip stream. Each instance may be used either for reading(decompression) or writing(compression) but not both. This class permits [seeking](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Position) within gzip files, a feature not available from the otherwise superior [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream) class.

##Methods
* [Close](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Close)
* [EOF](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.EOF)
* [FinishBlock](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.FinishBlock)
* [Flush](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Flush)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.LastError)
* [Level](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Level)
* [Read](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Read)
* [ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.ReadLine)
* [ReadError](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.ReadError)
* [Strategy](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Strategy)
* [Write](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Write)
* [WriteLine](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.WriteLine)
* [WriteError](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.WriteError)

##Properties
* [Level](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Level)
* [Position](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Position)
* [Strategy](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Strategy)

##Shared Methods
* [Create](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Create)
* [Open](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Open)
