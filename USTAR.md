# USTAR

## Module declaration
```realbasic
 Protected Module USTAR
```

## Remarks

Contains all methods, properties, classes, etc. for handling _Unix Standard TAR_ (USTAR) archives.

This module can be used by itself or in concert with one or more compression modules. 

|Compression module|Enabler|Default|Comment|
|----|----|----|-------|
|[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib) (part of _this_ project)|`USTAR.USE_ZLIB`|`True`|For gzip or deflate compression.|
|[BZip2](https://github.com/charonn0/RB-bzip2) (maintained separately)|`USTAR.USE_BZIP`|`False`|For BZip2 compression|
|[LZMA](https://github.com/charonn0/RB-liblzma) (maintained separately)|`USTAR.USE_LZMA`|`False`|For XZ compression.|

To enable a compression module set its "enabler" constant to `True` and import the module into your project along with this module. 

To use this module by itself without compression set all "enabler" constants to `False`.

##  Classes

* [TarException](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarException)
* [TarReader](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader)
* [TarWriter](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter)

##  Methods

* [IsTarred](https://github.com/charonn0/RB-zlib/wiki/USTAR.IsTarred)
* [ListTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.ListTar)
* [ReadTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.ReadTar)
* [TestTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.TestTar)
* [WriteTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.WriteTar)


##  Enumerations

* [EntryType](https://github.com/charonn0/RB-zlib/wiki/USTAR.EntryType)
