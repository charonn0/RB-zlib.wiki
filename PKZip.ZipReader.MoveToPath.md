# [PKZip](https://github.com/charonn0/RB-zlib/wiki/PKZip).[ZipReader](https://github.com/charonn0/RB-zlib/wiki/PKZip.ZipReader).MoveToPath

## Method Signature
```xojo 
 Function MoveToPath(PathName As String, Index As Integer = 0) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|PathName|String|The archive path of the entry to seek to.|
|Index|Integer|Optional. If the archive contains more than one entry with the same `PathName` then this parameter indicates which one you're referring to.|

## Return value
Returns `True` if the `PathName` was found.

## Remarks
Finds the `PathName` in the archive and positions the reader to extract it. If the archive contains more than one item that matches the `PathName` then you may use the `Index` parameter to access them all.

If the `PathName` was not found then the reader's position is returned to where it started.

## Example
This example extracts a specific file from an archive and writes it to the user's desktop:

```xojo
  Dim z As New PKZip.ZipReader(SpecialFolder.Desktop.Child("file.zip"))
  If z.MoveToPath("path/to/the/file.txt") Then
    Dim bs As BinaryStream = BinaryStream.Create(SpecialFolder.Desktop.Child("file.txt"))
    If Not z.MoveNext(bs) Then MsgBox("Error!")
    bs.Close
  End If
```