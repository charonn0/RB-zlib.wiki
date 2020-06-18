# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).ZipReader

## Class Declaration
```vbnet
 Protected Class ZipReader
```

## Remarks
_Note: For basic archive reading/writing see the [ReadZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.ReadZip) and [WriteZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.WriteZip) utility methods._

This class reads a Zip archive. To create a new instance pass a MemoryBlock, BinaryStream, or FolderItem containing the archive to the `Constructor` method. The archive is processed one entry at a time, from the first entry to the last.

Create a new instance, and access the "Current*" properties to read metadata of the current item in the archive.

Call the `MoveNext` method to process the current item and then advance the selection to the next item in the archive. `MoveNext` will return True until an error occurs; note that reaching the end of the archive is technically an error, so check `LastError` for details.

### Example
This example extracts a single file from an archive:
```vbnet
  Dim zipfile As FolderItem = GetOpenFolderItem("")
  Dim zip As New PKZip.ZipReader(zipfile)
  Dim outputfile As FolderItem = SpecialFolder.Desktop.Child("file.txt")
  Dim output As BinaryStream = BinaryStream.Create(outputfile)
  Do 
    If zip.CurrentName = "path/to/the/file.txt" Then
      Call zip.MoveNext(output)
      Exit Do
    End If
  Loop Until Not zip.MoveNext(Nil)
  output.Close
  zip.Close
```

## Methods
* [Close](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.Close)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.Constructor)
* [MoveNext](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.MoveNext)
* [Reset](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.Reset)

## Properties
* [ArchiveComment](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.ArchiveComment)
* [CompressionLevel](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.CompressionLevel)
* [Count](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.Count)
* [CurrentIndex](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.CurrentIndex)
* [CurrentMethod](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.CurrentMethod)
* [CurrentModificationDate](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.CurrentModificationDate)
* [CurrentName](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.CurrentName)
* [CurrentSize](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.CurrentSize)
* [CurrentUncompressedSize](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.CurrentUncompressedSize)
* [LastError](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.LastError)
* [ValidateChecksums](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.ValidateChecksums)

## Shared Methods
* [RepairZip](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader.RepairZip)