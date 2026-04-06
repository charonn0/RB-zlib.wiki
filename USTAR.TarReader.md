# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).TarReader

## Class Declaration
```realbasic
 Protected Class TarReader
```

## Remarks
_Note: For basic archive reading/writing see the [ReadTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.ReadTar) and [WriteTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.WriteTar) utility methods._

This class reads a tape archive. To create a new instance pass a `Readable` object containing the archive to the `Constructor` method. The archive is processed one entry at a time, from the first entry to the last.

Create a new instance, and access the "Current*" properties to read metadata of the current item in the archive.

Call the `MoveNext` method to process the current item and then advance the selection to the next item in the archive. `MoveNext` will return True until an error occurs; note that this includes reaching the end of the archive, so check `LastError` for details.

### Example
This example scans through the archive until it finds a file with a specific name and then it extracts only that file:
```realbasic
  Dim tarfile As FolderItem = GetOpenFolderItem("") ' the tape archive to read
  Dim ts As BinaryStream = BinaryStream.Open(tarfile) ' can also be a CompressedStream for gzipped archives
  Dim tar As New USTAR.TarReader(ts)
  Dim outputfile As FolderItem = SpecialFolder.Desktop.Child("file.txt")
  Dim output As BinaryStream = BinaryStream.Create(outputfile)
  Do 
    If tar.CurrentName = "path/to/the/file.txt" Then
      ' we found the file. Extract it into the output stream
      Call tar.MoveNext(output)
      Exit Do ' done
    End If
  Loop Until Not tar.MoveNext(Nil) ' skip extraction and load the next entry
  output.Close
  tar.Close
```

## Methods
* [Close](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.Close)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.Constructor)
* [MoveNext](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.MoveNext)

## Properties
* [~~CurrentFileSize~~](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentFileSize)
* [CurrentGroup](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentGroup)
* [CurrentLinkTarget](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentLinkTarget)
* [CurrentMode](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentMode)
* [CurrentModificationDate](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentModificationDate)
* [CurrentName](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentName)
* [CurrentOwner](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentOwner)
* [CurrentSize](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentSize)
* [CurrentType](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.CurrentType)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.LastError)
* [ValidateChecksums](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarReader.ValidateChecksums)
