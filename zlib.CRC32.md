#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).CRC32

##Method Signature
```vbnet
 Protected Function CRC32(NewData As MemoryBlock, LastCRC As UInt32) As UInt32
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|NewData|MemoryBlock|The next chunk of data to process|
|LastCRC|UInt32|The previous hash value|

##Return value
The running hash value. Pass this value as `LastCRC` on the next call.

##Notes
This function computes a CRC32 checksum.

You must call this method once with NIL to initialize, and then pass back the returned value to each pass.
```vbnet
 Dim CRC As UInt32 = zlib.CRC32(Nil, 0) //initialize
 While True
   CRC = zlib.CRC32(NextInputData, CRC)
 Wend
```

##See also
* [zlib.CRC32](https://github.com/charonn0/RB-zlib/wiki/zlib.Adler32)