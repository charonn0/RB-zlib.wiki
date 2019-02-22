# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader).MoveNext

## Method Signature
```vbnet 
 Function MoveNext(ExtractTo As Writeable = Nil) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExtractTo|Writeable|The stream to extract the current item into. To skip extracting the current item, or if the current item is a directory, pass `Nil`.|

## Return value
Returns `True` if extraction succeeded and the next item is ready. The last entry will return `False` and set `TarReader.LastError` to `ERR_END_ARCHIVE`.

## Remarks
Advances to the next entry in the archive. If there are no more entries then this method returns False. If a non-Nil writeable stream is specified by the parameters then the data is extracted. Pass `Nil` to skip the current item.