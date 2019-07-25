# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader).Constructor

## Method Signature
```vbnet 
 Sub Constructor(TARStream As Readable)
 Sub Constructor(TarStream As FolderItem)
 Sub Constructor(TarStream As MemoryBlock)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TARStream|Readable, FolderItem, or MemoryBlock|The archive stream to read from.|

## Remarks
Constructs a TARStream from a file, memory block, or any Readable object.