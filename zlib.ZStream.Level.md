#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Level

##Property declaration
```vbnet 
 Dim Level As Integer
 ```

##Notes
Gets and sets the compression level for the stream. Valid levels are `Z_BEST_SPEED`(1) to `Z_BEST_COMPRESSION`(9). `0` means no compression. Specify `Z_DEFAULT_COMPRESSION`(-1) to use the default level, which is equivalent to level `6`.

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Strategy](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Strategy)