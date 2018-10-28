# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).ZipArchive ([Deprecated](https://github.com/charonn0/RB-zlib/wiki/PKZip))

## Class Declaration
```vbnet
 Protected Class ZipArchive
```

## Remarks
This class has been deprecated in favor of the [PKZip module](https://github.com/charonn0/RB-zlib/wiki/PKZip).

This class represents a Zip archive (.zip) file. You can use this class to enumerate and extract zip archives.

## Methods
* [Close](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Close)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Constructor)
* [CurrentExtra](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.CurrentExtra)
* [CurrentIndex](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.CurrentIndex)
* [CurrentModificationDate](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.CurrentModificationDate)
* [CurrentName](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.CurrentName)
* [CurrentSize](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.CurrentSize)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.LastError)
* [MoveNext](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.MoveNext)
* [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Reset)
* [Test](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Test)

## Properties
* [CompressionLevel As Integer](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.CompressionLevel)
* [IsEncrypted As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.IsEncrypted)
* [ValidateChecksums As Boolean](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.ValidateChecksums)


## Shared Methods
* [Create](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Create)
* [Open](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Open)

## Examples
### Extract an entire archive
This example loops over a zip archive, extracting each file into the target directory. (Note: this example does not handle archives that contain directories; the [zlib.ReadZip](https://github.com/charonn0/RB-zlib/wiki/zlib.ReadZip) utility method will correctly extract such archives.)

```vbnet
  Dim zipfile As FolderItem = GetOpenFolderItem(FileTypes1.ApplicationZip)
  Dim extractto As FolderItem = SelectFolder()
  Dim zip As zlib.ZipArchive = zlib.ZipArchive.Open(zipfile)
  Dim extracted() As FolderItem
  ' the first zipped file is now queued for extraction
  Dim ok As Boolean
  Do
    Dim f As FolderItem = ExtractTo.Child(zip.CurrentName)
    Dim outstream As BinaryStream = BinaryStream.Create(f, True)
    ok = zip.MoveNext(outstream) ' extract and advance
    outstream.Close
    extracted.Append(f)
  Loop Until Not ok
  If zip.LastError <> zlib.ERR_END_ARCHIVE Then MsgBox("Extract error!")
  zip.Close
```


### Extract a single file
This example loops over a zip archive until the desired file is queued up, then extracts it.
```vbnet
  Dim zipfile As FolderItem = GetOpenFolderItem(FileTypes1.ApplicationZip)
  Dim extractto As FolderItem = SelectFolder()
  Dim zip As zlib.ZipArchive = zlib.ZipArchive.Open(zipfile)
  Do Until zip.CurrentName = "Filename.ext"
    If Not zip.MoveNext(Nil) Then ' skip forward
      If zip.LastError <> zlib.ERR_END_ARCHIVE Then MsgBox("Seek error!")
      Exit Do
    End If
  Loop
  ' the file is now queued for extraction
  If Not zip.MoveNext(extractto, True) And zip.LastError <> zlib.ERR_END_ARCHIVE Then MsgBox("Extract error!")
  zip.Close
```

If you already know the index of the file you want, you can use the [Reset](https://github.com/charonn0/RB-zlib/wiki/zlib.ZipArchive.Reset) method to seek directly to it:
```vbnet
  Dim zipfile As FolderItem = GetOpenFolderItem(FileTypes1.ApplicationZip)
  Dim extractto As FolderItem = SelectFolder()
  Dim zip As zlib.ZipArchive = zlib.ZipArchive.Open(zipfile)
  If Not zip.Reset(5) Then MsgBox("Seek error!") ' skip to the 6th item
  If Not zip.MoveNext(extractto, True) And zip.LastError <> zlib.ERR_END_ARCHIVE Then MsgBox("Extract error!")
  zip.Close
```

### Zip a directory
This example creates a new zip archive by recursively compressing a directory structure:
```vbnet
  Dim zipfile As FolderItem = GetSaveFolderItem(FileTypes1.ApplicationZip, "") ' the zip file
  Dim target As FolderItem = SelectFolder() '  the target folder
  If Not zlib.ZipArchive.Create(zipfile, target) Then MsgBox("Zip error!")
```

## See also
* [zlib.ReadZip](https://github.com/charonn0/RB-zlib/wiki/zlib.ReadZip)
