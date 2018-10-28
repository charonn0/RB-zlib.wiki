# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader).MoveNext

## Method Signature
```vbnet 
 Function MoveNext(ExtractTo As Writeable) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ExtractTo|Writeable|The stream to extract the current item into. To skip extracting the current item, or if the current item is a directory, pass `Nil`.|

## Return value
Returns `True` if extraction succeeded and the next item is ready. The last entry will return `False` and set `ZipReader.LastError` to `ERR_END_ARCHIVE`.

## Remarks
Advances to the next entry in the archive. If there are no more entries then this method returns False. If a file or writeable stream is specified by the parameters then the data is extracted. Pass `Nil` to skip the current item.