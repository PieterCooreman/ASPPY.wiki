

## What is ASP4?

ASP4 is a **Classic ASP/VBScript to Python transpiler and runtime**. It allows you to run legacy VBScript-based ASP applications on a modern Python environment without rewriting your code. ASP4 provides:

- **Full VBScript compatibility** — Most built-in VBScript functions (strings, arrays, dates, math, formatting) work out of the box
- **Classic ASP Object Model** — Request, Response, Session, Application, and Server objects behave as expected
- **COM Component Support** — Replacements for common Windows COM objects like Scripting.Dictionary, FileSystemObject, ADODB, MSXML2, CDO, and VBScript.RegExp
- **Cross-platform** — Runs on Windows, Linux, and macOS

## What ASP4 is NOT

ASP4 is **not** a full Windows IIS replacement. It does not aim to replicate every behavior of IIS/ASP exactly. Some edge cases and legacy quirks may differ. It is also **not** a migration tool — it does not automatically convert VBScript to Python; instead, your existing `.asp` files run directly.

## Unsupported COM Modules

Certain Windows COM objects are **not supported** and will throw errors if used:

| COM Object | Status |
|------------|--------|
| `WScript.Shell` | Not supported |
| `Shell.Application` | Not supported |
| `WScript.Network` | Not supported |

Attempting to create these objects via `Server.CreateObject()` will fail.

## Extended Features

Beyond classic ASP, ASP4 adds useful extensions:

### File Uploads — `Request.Files`

Handle multipart form file uploads easily:

```vbscript
For Each file In Request.Files
    Response.Write file.FileName
    file.SaveAs Server.MapPath("/uploads/" & file.FileName)
Next
```

### File Serving — `Response.File`

Serve files directly from disk:

```vbscript
Response.File "/path/to/file.pdf"      ' Download
Response.File "/path/to/image.png", True  ' Inline display
```

### PDF Generation — `ASP4.Pdf`

Create PDFs using the FPDF library:

```vbscript
Set pdf = ASP4.Pdf.New()
pdf.add_page
pdf.set_font "Arial", "B", 16
pdf.cell 40, 10, "Hello World"
pdf.output "output.pdf"
```

### Cryptography — `ASP4.Crypto`

Password hashing with bcrypt:

```vbscript
hashed = ASP4.Crypto.Hash("mypassword")
If ASP4.Crypto.Verify("mypassword", hashed) Then
    Response.Write "Match!"
End If
```

### ZIP Archives — `ASP4.Zip`

Create and extract ZIP files:

```vbscript
ASP4.Zip.Zip "/folder/to/compress"
ASP4.Zip.Unzip "/archive.zip", "/destination"
```

### JSON Handling — `ASP4.JSON`

Encode and decode JSON:

```vbscript
json = ASP4.JSON.Encode(myObject)
Set obj = ASP4.JSON.Decode(json)
```

### Image Processing — `ASP4.Image`

Manipulate images using Pillow:

```vbscript
Set img = ASP4.Image.open("/photo.jpg")
img.resize 800, 600
img.save "/photo_small.jpg"

Set draw = ASP4.ImageDraw.Draw(img)
draw.rectangle [10, 10, 100, 100], outline="red"
```
