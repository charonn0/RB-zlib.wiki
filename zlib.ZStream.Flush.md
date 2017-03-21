# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Flush

## Method Signature
```vbnet 
 Private Sub Flush() Implements Writeable.Flush
 Sub Flush(Flushing As Integer)
```

## Notes
Flushes the compression stream according to the `Flushing` parameter. If called on the `Writeable` interface, all pending compression output is flushed to the output buffer and the output is aligned to a byte boundary. 

The `Flushing` parameter may be one of the following:

|Name|Comment|
|----|-------|
|`Z_NO_FLUSH`|Allows zlib to decide how much data to accumulate before producing output.|
|`Z_SYNC_FLUSH`|All pending output is flushed to the output buffer and the output is aligned on a byte boundary.|
|`Z_PARTIAL_FLUSH`|All pending output is flushed to the output buffer, but the output is not aligned to a byte boundary.|
|`Z_BLOCK`|A deflate block is completed and emitted, but the output is not aligned on a byte boundary.|
|`Z_FULL_FLUSH`|Like `Z_SYNC_FLUSH`, and the compression state is reset so that decompression can restart from this point.|
|`Z_FINISH`|Processing is finished and flushed.|

## See also
* [ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).[Write](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream.Write)