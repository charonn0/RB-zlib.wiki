# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).[TarWriter](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter).DeleteEntry

## Method Signature
```realbasic 
 Sub DeleteEntry(Path As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Path|String|The path to be deleted.|

## Remarks
Deletes the archive entry. If the entry was a directory then all entries within the directory are also deleted.