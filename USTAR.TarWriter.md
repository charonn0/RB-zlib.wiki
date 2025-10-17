# [USTAR](https://github.com/charonn0/RB-zlib/wiki/USTAR).TarWriter

## Class Declaration
```realbasic
 Protected Class TarWriter
```

## Remarks
This class is used to create tape archives.

Create a new instance, and then use the `AppendDirectory` and/or `AppendEntry` methods to build the archive. When ready, call the `Commit` method to generate the archive and write it to a file or memory stream.

## Example
```realbasic
  Dim tar As New USTAR.TarWriter()
  
  ' Add a file to the archive root
  Dim file As FolderItem = GetOpenFolderItem("")
  Call tar.AppendEntry(file)
  
  ' recursively add contents of directory to archive root
  Dim dir As FolderItem = SelectFolder()
  tar.AppendDirectory(dir)
  
  ' recursively add a directory and its contents to archive root
  tar.AppendDirectory(dir, dir.Parent)
  
  ' delete a file
  tar.DeleteEntry("path/to/be/deleted.txt")
  
  ' delete a directory and its contents
  tar.DeleteEntry("path/to/be/deleted/")
  
  ' finish
  Dim output As FolderItem = SpecialFolder.Desktop.Child("test.tar")
  tar.Commit(output)
```

## Methods
* [AppendDirectory](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.AppendDirectory)
* [AppendEntry](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.AppendEntry)
* [Commit](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.Commit)
* [Constructor](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.Constructor)
* [DeleteEntry](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.DeleteEntry)
* [SetEntryMode](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.SetEntryMode)
* [SetEntryModificationDate](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.SetEntryModificationDate)

## Properties
* [LastError](https://github.com/charonn0/RB-zlib/wiki/USTAR.TarWriter.LastError)

## See also
* [USTAR.WriteTar](https://github.com/charonn0/RB-zlib/wiki/USTAR.WriteTar)