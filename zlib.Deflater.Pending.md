# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Compressor](https://github.com/charonn0/RB-zlib/wiki/zlib.Compressor).Pending

## Property declaration
```realbasic 
 Dim Pending As Single
 ```

## Remarks
Gets the number of bytes and bits of output that have been generated, but not yet provided in the available output. The bytes not provided would be due to the available output space being consumed. The number of bits of output not provided are between 0 and 7, where they await  more bits to join them in order to fill out a full byte.