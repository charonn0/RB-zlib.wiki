# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).AppendFile

## Method Signatures
```vbnet 
 Function AppendFile(File As FolderItem) As Boolean
 Function AppendFile(FileName As String, FileData As Readable) As Boolean
```

## Parameters
### `AppendFile(FolderItem)`

|Name|Type|Comment|
|----|----|-------|
|File|FolderItem|The file to append to the archive.|

### `AppendFile(String, Readable)`

|Name|Type|Comment|
|----|----|-------|
|FileName|String|The name of the file to append to the archive.|
|FileData|Readable|A readable object that provides the data to be appended under `FileName`.|

## Remarks
Appends a file to the archive.

## See also
* [TapeArchive](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive).[AppendFile](https://github.com/charonn0/RB-zlib/wiki/zlib.TapeArchive.AppendDirectory)
