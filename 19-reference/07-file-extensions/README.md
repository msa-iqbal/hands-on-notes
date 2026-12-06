# File Extensions

File extensions are suffixes added to filenames to indicate the type, format, or intended use of a file. They help operating systems, applications, developers, and users recognize files and determine which software may be used to open or process them.

A file extension usually appears after the final period (`.`) in a filename.

Example:

```text
report.pdf
```

In this example:

* Filename: `report`
* Extension: `.pdf`
* Common file format: Portable Document Format

File extensions are widely used in software development, system administration, web development, database management, document processing, and digital media.

# 🗁 Purpose of File Extensions

File extensions provide useful information about files.

Common purposes include:

* Identifying file formats.
* Associating files with applications.
* Helping operating systems select default programs.
* Organizing files by type.
* Supporting development tools and build systems.
* Identifying executable scripts and programs.
* Helping users distinguish documents, images, archives, and media.
* Supporting file upload validation and processing workflows.

A file extension is a naming convention, not proof of the file's actual contents.

For example, renaming:

```text
document.txt
```

to:

```text
document.pdf
```

does not convert the text file into a valid PDF document.

# 🗁 File Extension Structure

A filename can contain multiple periods.

Example:

```text
backup.database.sql.gz
```

Possible components:

| Component | Value |
|---|---|
| Filename | `backup.database.sql.gz` |
| Final extension | `.gz` |
| Previous suffix | `.sql` |
| Base name without final extension | `backup.database.sql` |

Common examples:

```text
index.html
style.css
app.js
server.ts
database.sql
backup.tar.gz
profile.jpeg
report.docx
```

Some formats use compound extensions such as:

* `.tar.gz`
* `.tar.bz2`
* `.tar.xz`
* `.d.ts`
* `.module.css`

Applications may interpret compound extensions differently. The final extension is not always sufficient to identify the complete format.

# 🗁 File Extension vs MIME Type vs File Signature

These three concepts are related but serve different purposes.

| Concept | Description | Example |
|---|---|---|
| File extension | Filename suffix | `.pdf` |
| MIME type | Media type identifying a representation | `application/pdf` |
| File signature | Byte pattern used to identify a format | PDF files commonly begin with `%PDF-` |

Example:

```text
report.pdf
```

Its extension suggests PDF format.

A MIME type lookup may return:

```text
application/pdf
```

A file inspection tool may examine its contents and identify the PDF signature.

These values can disagree if a file has been renamed or incorrectly generated.

# 🗁 File Extensions Directory Structure

This section organizes file extensions into practical categories.

```text
07-FILE-EXTENSIONS/
│
├── README.md
│
├── 01-TEXT-FILES.md
├── 02-SOURCE-CODE.md
├── 03-CONFIGURATION-FILES.md
├── 04-DOCUMENTS.md
├── 05-IMAGES.md
├── 06-AUDIO.md
├── 07-VIDEO.md
├── 08-ARCHIVES.md
├── 09-DATABASES.md
└── 10-EXECUTABLE-FILES.md
```

# 🗁 File Extension Categories

| Category | Purpose | Common Extensions |
|---|---|---|
| Text files | Store plain or structured text | `.txt`, `.md`, `.log`, `.csv` |
| Source code | Store programming language source files | `.js`, `.ts`, `.py`, `.java`, `.go` |
| Configuration files | Store application and system settings | `.json`, `.yaml`, `.toml`, `.ini` |
| Documents | Store formatted documents and publications | `.pdf`, `.docx`, `.odt`, `.rtf` |
| Images | Store raster and vector graphics | `.jpg`, `.png`, `.svg`, `.webp` |
| Audio | Store sound and music data | `.mp3`, `.wav`, `.flac`, `.ogg` |
| Video | Store video and multimedia containers | `.mp4`, `.mkv`, `.webm`, `.mov` |
| Archives | Package or compress files | `.zip`, `.tar`, `.gz`, `.7z` |
| Databases | Store database files and data | `.db`, `.sqlite`, `.sql`, `.mdb` |
| Executables | Store programs and executable packages | `.exe`, `.dll`, `.so`, `.bin` |

# 🗁 File Extensions in Operating Systems

Different operating systems use file extensions in different ways.

**Windows**

Windows commonly associates filename extensions with registered file types and default applications.

Examples:

```text
notepad.exe
report.pdf
document.docx
script.ps1
```

Windows can hide extensions for known file types in File Explorer. Enabling extension visibility helps users inspect complete filenames.

**Linux**

Linux does not generally require file extensions to identify executable files or determine file types.

File permissions and file contents are important.

Examples:

```bash
./script
python3 application.py
file report.pdf
```

The `file` command examines file contents to identify formats.

**macOS**

macOS uses filename extensions, file metadata, and Launch Services associations to identify applications and file types.

Examples:

```text
application.app
document.pages
archive.dmg
image.heic
```

# 🗁 Inspecting File Extensions

**Linux**

List files:

```bash
ls -lah
```

Display file types:

```bash
file *
```

Inspect a particular file:

```bash
file report.pdf
```

Find files by extension:

```bash
find . -type f -name "*.pdf"
```

Find files without extensions:

```bash
find . -type f ! -name "*.*"
```

**Windows PowerShell**

Get a file extension:

```powershell
[System.IO.Path]::GetExtension("report.pdf")
```

Get file information:

```powershell
Get-Item "report.pdf" |
    Select-Object Name, Extension, Length
```

Find all PDF files:

```powershell
Get-ChildItem -Path . -Filter "*.pdf" -Recurse
```

Find files by extension:

```powershell
Get-ChildItem -Path . -Recurse -File |
    Where-Object { $_.Extension -eq ".pdf" }
```

**macOS**

Inspect file type:

```bash
file report.pdf
```

List files with a particular extension:

```bash
find . -type f -name "*.pdf"
```

# 🗁 File Extensions in Programming

Programming languages provide functions and libraries for working with filename extensions.

**JavaScript**

Use the Node.js path module:

```javascript
import path from "node:path";

const filename = "/projects/application/server.js";

console.log(path.extname(filename));
```

Output:

```text
.js
```

Get the filename without its final extension:

```javascript
console.log(path.basename(filename, path.extname(filename)));
```

Output:

```text
server
```

**Python**

Use the `pathlib` module:

```python
from pathlib import Path

filename = Path("/projects/application/server.py")

print(filename.suffix)
```

Output:

```text
.py
```

Get all suffixes:

```python
print(filename.suffixes)
```

For a compound filename:

```python
filename = Path("backup.tar.gz")

print(filename.suffix)
print(filename.suffixes)
```

Output:

```text
.gz
['.tar', '.gz']
```

# 🗁 File Extension Security

File extensions can be misleading, particularly when applications accept uploaded files or execute downloaded content.

Example:

```text
invoice.pdf.exe
```

A filename may appear to be a PDF document while its actual final extension identifies an executable.

Important security practices:

* Do not trust file extensions alone.
* Validate file signatures and actual content.
* Use allowlists for accepted upload formats.
* Reject unexpected or dangerous file types.
* Apply file-size and processing limits.
* Store untrusted uploads outside executable directories.
* Avoid executing downloaded or uploaded files automatically.
* Generate safe server-side filenames.
* Restrict permissions on uploaded files.
* Use malware scanning when appropriate.
* Prevent path traversal during file processing.
* Set correct MIME types when serving files over HTTP.

# 🗁 Common File Extension Mistakes

| Mistake | Explanation |
|---|---|
| Assuming an extension proves file format | Extensions can be changed without converting content |
| Confusing `.tar.gz` with `.gz` | TAR is an archive format; GZIP is compression |
| Treating `.js` and `.mjs` as identical in every environment | Module interpretation depends on runtime and package configuration |
| Assuming Linux requires `.exe` for executables | Linux commonly uses executable permissions and binary formats |
| Assuming all `.xml` files use the same application format | XML is a markup syntax used by many different formats |
| Trusting uploaded filenames | User-provided names and extensions can be manipulated |
| Removing an extension to convert a file | Renaming does not change the underlying file format |

# 🗁 Best Practices

* Use descriptive filenames.
* Choose extensions that accurately represent file contents.
* Follow the naming conventions of the target operating system.
* Use consistent extensions within projects.
* Preserve compound extensions where relevant.
* Avoid ambiguous or misleading filenames.
* Validate uploaded files independently of their extensions.
* Keep file-format dependencies and parsers updated.
* Document custom file extensions used by applications.
* Use version control for source code and configuration files.
* Separate generated files, source files, and application data.
* Avoid using executable extensions for ordinary documents.

# 🗁 Related References

| Reference | Description |
|---|---|
| `01-TEXT-FILES.md` | Text and markup file extensions |
| `02-SOURCE-CODE.md` | Programming language source files |
| `03-CONFIGURATION-FILES.md` | Application and system configuration formats |
| `04-DOCUMENTS.md` | Office documents and electronic publications |
| `05-IMAGES.md` | Raster and vector image formats |
| `06-AUDIO.md` | Audio file formats |
| `07-VIDEO.md` | Video file formats |
| `08-ARCHIVES.md` | Archive and compression formats |
| `09-DATABASES.md` | Database files and data formats |
| `10-EXECUTABLE-FILES.md` | Executable programs, libraries, and packages |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 6838 – Media Type Specifications and Registration Procedures](https://www.rfc-editor.org/rfc/rfc6838)
* [MDN – MIME Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)
* [Linux – file Command Manual](https://man7.org/linux/man-pages/man1/file.1.html)
* [GNU Findutils – find Manual](https://www.gnu.org/software/findutils/manual/)
* [Node.js – Path Module](https://nodejs.org/api/path.html)
* [Python – pathlib Documentation](https://docs.python.org/3/library/pathlib.html)
* [Microsoft – File Name Extensions](https://learn.microsoft.com/en-us/windows/win32/shell/fa-file-types)
* [OWASP – File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
