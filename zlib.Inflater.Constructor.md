# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[Inflater](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflater).Constructor

## Method Signature
```vbnet 
 Sub Constructor(Encoding As Integer = zlib.DEFLATE_ENCODING)
 Sub Constructor(CopyStream As zlib.Inflater)
```

## Parameters
### `Constructor(Integer)`
|Name|Type|Comment|
|----|----|-------|
|Encoding|Integer|Optional. The type of compression.|

### `Constructor(zlib.Inflater)`
|Name|Type|Comment|
|----|----|-------|
|CopyStream|zlib.Inflater|An instance of Inflater to duplicate|

## Remarks
Constructs a new Inflater, or duplicates an existing Inflater.
