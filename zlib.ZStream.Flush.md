#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Flush

##Method Signature
```vbnet 
 Private Sub Flush() Implements Writeable.Flush
 Sub Flush(Flushing As Integer)
```

##Notes
Flushes the compression stream according to the `Flushing` parameter. If called on the `Writeable` interface, all pending compression output is flushed to the output buffer and the output is aligned to a byte boundary. 

##See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Write)