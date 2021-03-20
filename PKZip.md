# PKZip

## Module declaration
```vbnet
 Module PKZip
```

## Remarks

Contains all methods, properties, classes, etc. relating to zip archives.

This module can be used by itself or in conjunction with one or more compression modules. Currently supported compression modules are [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib) (which is _this_ project) and BZip2 (which is [maintained separately](https://github.com/charonn0/RB-bzip2).) To enable zlib set the `PKZip.USE_ZLIB` constant to `True`; to enable bzip2 set the `PKZip.USE_BZIP2` constant to `True`. In both cases the corresponding compression module(s) must be imported into your project along with this module. To use this module by itself without compression set both constants to `False`.

##  Classes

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