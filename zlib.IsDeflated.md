# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).IsDeflated

## Method Signature
```realbasic
 Function IsDeflated(Extends TargetFile As FolderItem) As Boolean
```

## Parameters

### `IsDeflated(FolderItem) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|TargetFile|FolderItem|The file to examine|

### `IsDeflated(MemoryBlock) As Boolean`
|Name|Type|Comment|
|----|----|-------|
|Target|MemoryBlock|The memory to examine|

## Return value
Returns `True` if the file/memory is likely deflated.

## See also
* [zlib.IsGZipped](https://github.com/charonn0/RB-zlib/wiki/zlib.IsGZipped)
* [zlib.Inflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Inflate)
* [zlib.Deflate](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflate)