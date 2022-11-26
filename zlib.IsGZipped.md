# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).IsGZipped

## Method Signatures
```realbasic
 Function IsGZipped(Extends TargetFile As FolderItem) As Boolean
 Function IsGZipped(Extends Target As MemoryBlock) As Boolean
```

## Parameters
### `IsGZipped(FolderItem) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|TargetFile|FolderItem|The file to examine|

### `IsGZipped(MemoryBlock) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|Target|MemoryBlock|The memory to examine|

## Return value
Returns `True` if the file/memory is likely gzipped.

## See also
* [zlib.IsDeflated](https://github.com/charonn0/RB-zlib/wiki/zlib.IsDeflated)
* [zlib.GUnZip](https://github.com/charonn0/RB-zlib/wiki/zlib.GUnZip)
* [zlib.GZip](https://github.com/charonn0/RB-zlib/wiki/zlib.GZip)