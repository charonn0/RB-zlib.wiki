# PKZip

## Module declaration
```realbasic
 Protected Module PKZip
```

## Remarks

Contains all methods, properties, classes, etc. relating to zip archives. (The "PK" in "PKZip" refers to the format's creator, Phil Katz.)

This module can be used by itself or in concert with one or more compression modules. 

|Compression module|Enabler|Default|Comment|
|----|----|----|-------|
|[zlib](https://github.com/charonn0/RB-zlib/wiki/zlib) (part of _this_ project)|`PKZip.USE_ZLIB`|`True`|For deflate compression.|
|[BZip2](https://github.com/charonn0/RB-bzip2) (maintained separately)|`PKZip.USE_BZIP2`|`False`|For BZip2 compression.|

To enable a compression module set its "enabler" constant to `True` and import the module into your project along with this module. 

To use this module by itself without compression set all "enabler" constants to `False`.

##  Classes

* [ZipException](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipException)
* [ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader)
* [ZipWriter](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipWriter)

##  Methods

* [IsZipped](https://github.com/charonn0/RB-zlib/wiki/PKZip.IsZipped)
* [ListZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.ListZip)
* [ReadZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.ReadZip)
* [RepairZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.RepairZip)
* [TestZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.TestZip)
* [WriteZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.WriteZip)


----

PKZIP is a registered trademark of PKWARE, Inc. in the United States and elsewhere. https://support.pkware.com/display/PKZIP/APPNOTE