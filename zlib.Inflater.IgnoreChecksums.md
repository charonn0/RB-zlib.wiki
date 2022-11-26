# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Inflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater).IgnoreChecksums

## Property declaration
```realbasic 
 Dim IgnoreChecksums As Boolean
 ```

## Remarks
When set to `True`, corrupt or invalid compressed input will not be considered a fatal error meaning you can keep providing more input in the hopes of finding a valid compressed stream. The default is `False`, which treats all errors as fatal.