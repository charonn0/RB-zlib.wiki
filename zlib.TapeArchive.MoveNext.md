# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).MoveNext

## Method Signatures
```vbnet 
 Function MoveNext(ExtractTo As FolderItem) As Boolean
 Function MoveNext(ExtractTo As Writeable = Nil) As Boolean
```

## Parameters
### `MoveNext(FolderItem)`

|Name|Type|Comment|
|----|----|-------|
|ExtractTo|FolderItem|The local file to extract the current item into.|

### `MoveNext(Readable)`

|Name|Type|Comment|
|----|----|-------|
|ExtractTo|Writeable|Optional. If specified, the stream to extract the current item into.|

## Remarks
Advances to the next file in the archive. If there are no more files then this method returns False. If a file or writeable stream is specified by the parameters then the data is extracted. Pass `Nil` to skip the current item.

