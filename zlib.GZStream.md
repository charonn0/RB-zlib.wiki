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
* [ReadAll](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.ReadAll)
* [ReadError](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.ReadError)
* [ReadLine](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.ReadLine)
* [Strategy](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Strategy)
* [Write](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Write)
* [WriteError](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.WriteError)
* [WriteLine](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.WriteLine)

##Properties
* [Level](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Level)
* [Position](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Position)
* [Strategy](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Strategy)

##Shared Methods
* [Create](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Create)
* [Open](https://github.com/charonn0/RB-zlib/wiki/zlib.GZStream.Open)
