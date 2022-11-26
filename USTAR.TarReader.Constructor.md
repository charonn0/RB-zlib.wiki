# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader).Constructor

## Method Signatures
```realbasic 
 Sub Constructor(TarStream As Readable)
 Sub Constructor(TarStream As FolderItem)
 Sub Constructor(TarStream As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TarStream|Readable, FolderItem, or MemoryBlock|The archive stream to read from.|

## Remarks
Constructs a TARStream from a file, memory block, or any Readable object.