# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter).SetEntryContent

## Method Signatures
```realbasic 
 Sub SetEntryContent(Path As String, Content As FolderItem)
 Sub SetEntryContent(Path As String, Content As MemoryBlock)
 Sub SetEntryContent(Path As String, Content As Readable, Length As UInt32)
```

## Parameters
### `SetEntryContent(String, FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to be commented upon.|
|Content|FolderItem|The FolderItem to read file content from.|

### `SetEntryContent(String, MemoryBlock)`
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to be commented upon.|
|Content|MemoryBlock|The new file content of the entry.|

### `SetEntryContent(String, Readable, UInt32)`
|Name|Type|Comment|
|----|----|-------|
|Path|String|The entry to be commented upon.|
|Content|Readable|The stream to read file content from.|
|Length|UInt32|The purported length in bytes of the file content.|

## Remarks
Sets the file contents for the entry, overwriting the previous content. The path of the entry does not change, only the contents.
