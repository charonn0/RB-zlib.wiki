#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).Compress

##Method Signature
```vbnet
 Protected Function Compress(Data As MemoryBlock, CompressionLevel As Integer = Z_DEFAULT_COMPRESSION) As MemoryBlock
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Data|MemoryBlock|The data to be compressed|
|CompressionLevel|Integer|Optional. The level of compression (fast=`1`, best=`9`)|

##Return value
The compressed data.

##Notes
Compresses the passed MemoryBlock. 

##See also
* [zlib.Uncompress](https://github.com/charonn0/RB-zlib/wiki/zlib.Uncompress)