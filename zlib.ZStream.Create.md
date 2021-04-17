# [zlib](https://github.com/charonn0/RB-zlib/wiki/zlib).[ZStream](https://github.com/charonn0/RB-zlib/wiki/zlib.ZStream).Create

## Method Signatures
```vbnet 
 Shared Function Create(OutputStream As Writeable, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION, CompressionStrategy As Integer = zlib.Z_DEFAULT_STRATEGY, Encoding As Integer = zlib.DEFLATE_ENCODING, MemoryLevel As Integer = zlib.DEFAULT_MEM_LVL) As zlib.ZStream
 Shared Function Create(OutputStream As FolderItem, CompressionLevel As Integer = zlib.Z_DEFAULT_COMPRESSION, CompressionStrategy As Integer = zlib.Z_DEFAULT_STRATEGY, Overwrite As Boolean = False, Encoding As Integer = zlib.DEFLATE_ENCODING, MemoryLevel As Integer = zlib.DEFAULT_MEM_LVL) As zlib.ZStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OutputStream|`Writeable`, `FolderItem`|Compressed output will be written to this object|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are `1`(fast) to `9`(best)|
|Overwrite|Boolean|Optional. If `True`, the `OutputStream` FolderItem is overwritten if it exists.|
|[CompressionStrategy](https://github.com/charonn0/RB-zlib/wiki/zlib.Deflater.Strategy)|Integer|Optional. The compression strategy for the stream.|
|Encoding|Integer|Optional. The [type](https://github.com/charonn0/RB-zlib/wiki/zlib#stream-encoding) of compression.|
|MemoryLevel|Integer|Optional. The memory level.|

## Return value
A new instance of ZStream, or Nil on error

## Remarks
Creates a new deflate stream for writing. Compressed data will be written to the `OutputStream` object.

## Example
This example demonstrates how to use the `ZStream.Open` and `ZStream.Create` shared methods in concert with the built-in `BinaryStream` class to read and write a gzip-compressed text file on the user's desktop.

```xojo
  Dim output As FolderItem = SpecialFolder.Desktop.Child("hello.txt.gz")
  Dim stream As BinaryStream = BinaryStream.Create(output)
  Dim z As zlib.ZStream = zlib.ZStream.Create(stream, zlib.Z_DEFAULT_COMPRESSION, zlib.Z_DEFAULT_STRATEGY, zlib.GZIP_ENCODING)
  z.Write("This text will be compressed using gzip!")
  z.Close()
  stream.Close()
  
  stream = BinaryStream.Open(output)
  z = zlib.ZStream.Open(stream, zlib.GZIP_ENCODING)
  Dim s As String
  Do Until z.EOF
    s = z.Read(1024 * 64)
  Loop
  z.Close
  stream.Close
  
  MsgBox(s)
```


