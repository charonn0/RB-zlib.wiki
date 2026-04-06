# zlib

## Module declaration
```realbasic
 Protected Module zlib
```

## Remarks

Contains all methods, properties, classes, etc. relating to zlib.

##  Classes

* [Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor)
* [Decompressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor)
* [zlibException](https://github.com/charonn0/RB-zlib/wiki/zlib.zlibException)
* [CompressedStream](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressedStream)


##  Methods

* [Adler32](https://github.com/charonn0/RB-zlib/wiki/zlib.Adler32)
* [Adler32Combine](https://github.com/charonn0/RB-zlib/wiki/zlib.Adler32Combine)
* [~~Compress~~](https://github.com/charonn0/RB-zlib/wiki/zlib.Compress)
* [CompressBound](https://github.com/charonn0/RB-zlib/wiki/zlib.CompressBound)
* [CRC32](https://github.com/charonn0/RB-zlib/wiki/zlib.CRC32)
* [CRC32Combine](https://github.com/charonn0/RB-zlib/wiki/zlib.CRC32Combine)
* [Deflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflate)
* [GUnZip](https://github.com/charonn0/RB-zlib/wiki/zlib.GUnZip)
* [GZip](https://github.com/charonn0/RB-zlib/wiki/zlib.GZip)
* [Inflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflate)
* [IsAvailable](https://github.com/charonn0/RB-zlib/wiki/zlib.IsAvailable)
* [IsDeflated](https://github.com/charonn0/RB-zlib/wiki/zlib.IsDeflated)
* [IsGZipped](https://github.com/charonn0/RB-zlib/wiki/zlib.IsGZipped)
* [~~Uncompress~~](https://github.com/charonn0/RB-zlib/wiki/zlib.Uncompress)
* [Version](https://github.com/charonn0/RB-zlib/wiki/zlib.Version)

## Constants
### Stream encoding
Used in creating or opening a compressed stream to indicate the type of stream.
  * `DEFLATE_ENCODING` Deflated data in a zlib wrapper.
  * `GZIP_ENCODING` Deflated data in a gzip wrapper.
  * `RAW_ENCODING` Deflated data with no wrapper.
  * `Z_DETECT` Try them all.

### Compression level
Used in creating a compressed stream to indicate the compression level.
  * `Z_BEST_COMPRESSION=9`
  * `Z_BEST_SPEED=1`
  * `Z_DEFAULT_COMPRESSION=-1` (equivalent to level 6)
  * `Z_NO_COMPRESSION=0`

### Compression strategies
Used in creating a compressed stream to indicate the compression strategy. See: [Compressor.Strategy](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Strategy)
  * `Z_DEFAULT_STRATEGY`
  * `Z_FILTERED`
  * `Z_FIXED`
  * `Z_HUFFMAN_ONLY`
  * `Z_RLE`

### Flush modes
Used in writing a compressed stream to indicate whether and how pending output should be flushed. See: [Compressor.Deflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Deflate)
  * `Z_FINISH`
  * `Z_BLOCK`
  * `Z_FULL_FLUSH`
  * `Z_NO_FLUSH`
  * `Z_PARTIAL_FLUSH`
  * `Z_SYNC_FLUSH`
  * `Z_TREES`

### Datatype guesses
Indicates zlib's guess as to the kind of data being processed. See: [Compressor.DataType](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.DataType)
  * `Z_ASCII`
  * `Z_BINARY`
  * `Z_TEXT`
  * `Z_UNKNOWN`
  
### Miscellaneous
  * `DEFAULT_MEM_LVL` See: [Compressor.Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor.Constructor)
  * `Z_DEFLATED` See: `Compressor.Constructor`
  * `Z_NEED_DICT` See: [Decompressor.Dictionary](https://github.com/charonn0/RB-zlib/wiki/zlib.Decompressor.Dictionary)

