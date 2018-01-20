# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).Test

## Method Signature
```vbnet 
 Function Test() As Boolean
```

## Remarks
Reads the entire archive, validating the CRC32 checksum for each entry. If no errors were encountered then this method returns `True`. Check `LastError` for details if this method returns `False`.
