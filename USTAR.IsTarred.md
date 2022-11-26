# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).IsTarred

## Method Signature
```realbasic
 Function IsTarred(Extends TargetFile As FolderItem) As Boolean
 Function IsTarred(Extends Target As MemoryBlock) As Boolean
```

## Parameters
### `IsTarred(FolderItem)`
|Name|Type|Comment|
|----|----|-------|
|TargetFile|FolderItem|The file to examine.|

### `IsTarred(MemoryBlock)`
|Name|Type|Comment|
|----|----|-------|
|Target|MemoryBlock|The memory block to examine|

## Return value
Returns `True` if the file or memory block is likely a tape archive. 

## See also
* [USTAR.ReadTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.ReadTar)
* [USTAR.TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader)
