#[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZipArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive).MoveNext

##Method Signatures
```vbnet 
 Function MoveNext(ExtractTo As FolderItem, Overwrite As Boolean) As Boolean
 Function MoveNext(ExtractTo As Writeable) As Boolean
```

##Parameters
###`MoveNext(FolderItem)`

|Name|Type|Comment|
|----|----|-------|
|ExtractTo|FolderItem|The local file to extract the current item into.|
|Overwrite|Boolean|If `True`, existing local files will be overwritten.|

###`MoveNext(Readable)`

|Name|Type|Comment|
|----|----|-------|
|ExtractTo|Writeable|The stream to extract the current item into. If the current item is a directory pass `Nil`.|

##Notes
Advances to the next file in the archive. If there are no more files then this method returns False. If a file or writeable stream is specified by the parameters then the data is extracted. Pass `Nil` to skip the current item.

