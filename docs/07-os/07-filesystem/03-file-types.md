# File Types

A filesystem stores different kinds of objects. Although users commonly think of files as documents, images, programs, and other data, operating systems distinguish several filesystem object types with different behaviors and purposes.

Understanding file types is important for filesystem administration, application development, security, storage management, and troubleshooting.

# 🗁 File Type Fundamentals

### 🖆 What Is a File Type?

A file type describes the nature or behavior of a filesystem object.

The meaning of file type depends on the context:

* **Filesystem object type:** How the operating system represents and handles an object.
* **Content format:** How data inside a file is structured, such as JSON, PNG, or PDF.
* **File extension:** A name suffix commonly used to indicate a file's content format or intended application.

These concepts are related but are not interchangeable.

For example, `report.pdf` is usually a regular filesystem file containing data in the PDF format. Its filesystem object type is regular file, while its content format is PDF.

### 🖆 Filesystem Object Types

Common Unix-like filesystem object types include:

| Object type | Description |
|---|---|
| Regular file | Stores ordinary data |
| Directory | Contains directory entries |
| Symbolic link | References another path |
| Character device | Provides character-oriented device access |
| Block device | Provides block-oriented device access |
| FIFO | Provides named-pipe communication |
| Socket | Supports local or network-oriented communication |

Windows has different filesystem and object models. It commonly exposes files, directories, symbolic links, junctions, and other reparse-point types.

### 🖆 File Type vs File Extension

A file extension is part of a file name, usually appearing after the final dot.

Examples:

```text
report.pdf
image.png
application.exe
configuration.json
```

Extensions help applications and users recognize file formats, but they do not reliably prove the actual content of a file.

For example, renaming:

```text
image.png
```

to:

```text
image.txt
```

does not convert the image data into text.

### 🖆 File Type Identification

Operating systems and applications can identify file formats using several methods:

* File extensions.
* File signatures or magic numbers.
* MIME types.
* Internal format metadata.
* Application-specific parsing.

On Linux, the `file` command examines file content and reports its likely type.

```bash
file report.pdf
file image.png
file application
```

A file signature is often more reliable than an extension, but it is not a guarantee that a file is valid or safe.

# 🗁 Regular Files

### 🖆 What Is a Regular File?

A regular file is a filesystem object used to store ordinary data.

Examples include:

* Text documents.
* Source-code files.
* Images.
* Audio and video files.
* Executable programs.
* Configuration files.
* Database files.
* Compressed archives.

Regular files are the most familiar filesystem objects.

### 🖆 Regular File Characteristics

* Store data as a sequence of bytes.
* Have a logical size.
* Can usually be read, written, and modified.
* May contain text, binary data, or structured formats.
* Can have metadata such as ownership and permissions.
* May be sparse, compressed, encrypted, or otherwise specially stored.

### 🖆 Creating Regular Files on Linux

Create an empty file:

```bash
touch notes.txt
```

Write content:

```bash
echo "Operating System Notes" > notes.txt
```

Append content:

```bash
echo "Filesystem documentation" >> notes.txt
```

Display content:

```bash
cat notes.txt
```

Inspect the file:

```bash
ls -l notes.txt
file notes.txt
stat notes.txt
```

### 🖆 Creating Regular Files on Windows

Command Prompt:

```cmd
type nul > notes.txt
echo Operating System Notes > notes.txt
type notes.txt
dir notes.txt
```

PowerShell:

```powershell
New-Item notes.txt -ItemType File
Set-Content notes.txt "Operating System Notes"
Get-Content notes.txt
Get-Item notes.txt
```

### 🖆 Text Files

A text file stores data represented using character encodings.

Common examples:

| Extension | Typical purpose |
|---|---|
| `.txt` | Plain text |
| `.md` | Markdown |
| `.csv` | Comma-separated values |
| `.json` | JSON data |
| `.xml` | XML documents |
| `.yaml` | YAML configuration |
| `.log` | Log records |

Text files can use encodings such as UTF-8 and UTF-16.

### 🖆 Binary Files

A binary file stores data that is not intended to be interpreted directly as ordinary text.

Examples:

* Images.
* Executable binaries.
* Audio files.
* Video files.
* Compiled object files.
* Database storage files.

Inspecting a binary file with a text editor may produce unreadable characters because the bytes represent structured binary data.

# 🗁 Directories

### 🖆 What Is a Directory?

A directory is a filesystem object that organizes and references other filesystem objects.

It provides a hierarchical structure for grouping files and subdirectories.

Example:

```text
projects/
├── frontend/
│   ├── index.html
│   └── styles.css
├── backend/
│   ├── server.js
│   └── package.json
└── README.md
```

### 🖆 Directory Characteristics

* Organize filesystem objects.
* Contain directory entries that associate names with objects.
* Support hierarchical navigation.
* Have metadata and access permissions.
* Can contain other directories.
* Are traversed by filesystem operations.

A directory entry is a name-to-object association. Its internal representation varies by filesystem.

### 🖆 Creating Directories

Linux:

```bash
mkdir projects
mkdir -p projects/frontend/src
```

Windows PowerShell:

```powershell
New-Item projects -ItemType Directory
New-Item projects\frontend\src -ItemType Directory -Force
```

### 🖆 Listing Directory Contents

Linux:

```bash
ls
ls -l
ls -la
```

Windows PowerShell:

```powershell
Get-ChildItem
Get-ChildItem -Force
```

### 🖆 Directory Permissions

On Unix-like systems, directory permissions have distinct meanings:

| Permission | Meaning |
|---|---|
| Read (`r`) | List directory entries |
| Write (`w`) | Create, remove, or rename entries, subject to other restrictions |
| Execute (`x`) | Traverse or access entries through the directory |

Directory permissions are not identical to regular-file permissions.

# 🗁 Symbolic Links

### 🖆 What Is a Symbolic Link?

A symbolic link is a filesystem object that references another path.

It behaves like a reference to a target rather than storing an independent copy of the target's contents.

Example:

```text
documents/
├── report.txt
└── latest-report -> report.txt
```

Accessing `latest-report` normally follows the link to `report.txt`.

### 🖆 Symbolic Link Characteristics

* Store a target path.
* Can reference files or directories.
* Can point to targets on another filesystem.
* Can become dangling when the target is removed or moved.
* May reference another symbolic link.
* Can create cycles that prevent successful resolution.

### 🖆 Creating Symbolic Links on Linux

Create a symbolic link to a file:

```bash
ln -s report.txt latest-report
```

Create a symbolic link to a directory:

```bash
ln -s /var/log application-logs
```

Inspect symbolic links:

```bash
ls -l
readlink application-logs
```

### 🖆 Creating Symbolic Links on Windows

PowerShell:

```powershell
New-Item -ItemType SymbolicLink `
  -Path latest-report `
  -Target report.txt
```

For a directory:

```powershell
New-Item -ItemType SymbolicLink `
  -Path application-logs `
  -Target C:\Logs
```

Creating symbolic links on Windows depends on system policy, privileges, and developer-mode configuration.

### 🖆 Dangling Symbolic Links

A dangling symbolic link points to a target that cannot be found.

Example:

```text
latest-report -> missing-report.txt
```

The link exists, but accessing its target fails.

On Linux:

```bash
ls -l latest-report
readlink latest-report
```

# 🗁 Hard Links

### 🖆 What Is a Hard Link?

A hard link is another directory entry that references the same underlying filesystem object as an existing file.

On traditional Unix filesystems, multiple hard links refer to the same inode.

Example:

```text
documents/
├── report.txt
└── report-copy.txt
```

Both names can reference the same underlying file data.

### 🖆 Hard Link Characteristics

* Multiple names refer to the same filesystem object.
* Changes through one name are visible through the other.
* Removing one name does not necessarily remove the underlying data.
* The object remains accessible while at least one hard link exists.
* Traditional hard links generally cannot cross filesystem boundaries.
* Hard links to directories are normally restricted to protect filesystem hierarchy integrity.

### 🖆 Creating Hard Links on Linux

```bash
ln report.txt report-copy.txt
```

Inspect inode numbers:

```bash
ls -li report.txt report-copy.txt
```

Both names should display the same inode number on a filesystem supporting traditional hard links.

### 🖆 Hard Link vs Symbolic Link

| Feature | Hard link | Symbolic link |
|---|---|---|
| References | Same underlying filesystem object | Another path |
| Inode | Same inode on traditional Unix filesystems | Separate link object |
| Cross-filesystem reference | Generally not supported | Supported |
| Target removal | Other hard links remain usable | Link may become dangling |
| Directory links | Normally restricted | Supported |
| Stores target path | No | Yes |

# 🗁 Device Files

### 🖆 What Is a Device File?

A device file is a special filesystem object used to provide access to a device through the operating system's device interface.

On Linux, device files are commonly found in:

```text
/dev
```

Applications can interact with supported devices through file-like operations.

### 🖆 Character Device Files

A character device provides a character-oriented interface.

Data is typically transferred as a stream of bytes.

Examples include:

```text
/dev/tty
/dev/zero
/dev/null
```

Inspect character devices:

```bash
ls -l /dev/tty
stat /dev/tty
```

### 🖆 Block Device Files

A block device provides access to storage using block-oriented operations.

Examples include:

```text
/dev/sda
/dev/sda1
/dev/nvme0n1
```

Actual device names depend on hardware, drivers, and system configuration.

Inspect block devices:

```bash
lsblk
ls -l /dev
```

### 🖆 Device Major and Minor Numbers

On Unix-like systems, device nodes commonly contain major and minor device numbers.

* Major number identifies the device driver or device class association.
* Minor number identifies a particular device or instance managed by that driver.

Example:

```bash
ls -l /dev/null
```

A typical device listing includes two numbers separated by a comma in the device-number field.

# 🗁 Named Pipes

### 🖆 What Is a FIFO?

A FIFO (First In, First Out) is a named pipe represented by a filesystem object.

It allows processes to exchange data through a pipe that has a filesystem name.

Unlike an ordinary file, a FIFO does not generally store persistent data on disk.

### 🖆 FIFO Characteristics

* Provides inter-process communication.
* Transfers data in FIFO order.
* Has a name in the filesystem namespace.
* Supports communication between unrelated processes.
* Uses pipe semantics rather than ordinary file-storage semantics.
* Can block when a process opens or reads from it, depending on the access mode and participating processes.

### 🖆 Creating a FIFO on Linux

```bash
mkfifo application-pipe
```

Inspect it:

```bash
ls -l application-pipe
file application-pipe
```

### 🖆 FIFO Communication Example

Open a reader in one terminal:

```bash
cat application-pipe
```

Write data from another terminal:

```bash
echo "Message from another process" > application-pipe
```

The reader receives the message through the FIFO.

# 🗁 Socket Files

### 🖆 What Is a Socket File?

A Unix domain socket is a communication endpoint that can be represented by a filesystem pathname.

It allows local processes to communicate using socket APIs.

Example:

```text
/run/application.sock
```

### 🖆 Socket Characteristics

* Supports inter-process communication.
* Can provide stream or datagram communication.
* Uses socket APIs rather than ordinary file-reading semantics.
* Can enforce access through filesystem permissions.
* Commonly used by local services and system daemons.

### 🖆 Inspecting Socket Files

Linux:

```bash
ss -xl
```

List filesystem socket entries:

```bash
find /run -type s
```

Inspect a particular socket:

```bash
ls -l /run/application.sock
```

### 🖆 Socket vs FIFO

| Feature | FIFO | Unix domain socket |
|---|---|---|
| Communication model | Pipe | Socket |
| Data direction | Commonly one-way stream | Supports bidirectional communication |
| Connection model | Open and use | Socket connection or datagram model |
| Message boundaries | Stream-like | Depends on socket type |
| Common use | Simple process pipelines | Local client-server communication |

# 🗁 File Formats and Extensions

### 🖆 What Is a File Format?

A file format defines how information is encoded and organized inside a file.

A format may specify:

* Data structure.
* Encoding.
* Metadata.
* Compression.
* Checksums.
* Version information.
* Application-specific interpretation.

### 🖆 Common Text Formats

| Format | Extension | Purpose |
|---|---|---|
| Plain text | `.txt` | Human-readable text |
| Markdown | `.md` | Structured documentation |
| JSON | `.json` | Structured data exchange |
| XML | `.xml` | Structured markup |
| YAML | `.yaml`, `.yml` | Configuration and data serialization |
| CSV | `.csv` | Tabular data exchange |
| TOML | `.toml` | Configuration data |

### 🖆 Common Image Formats

| Format | Extension | Typical characteristics |
|---|---|---|
| JPEG | `.jpg`, `.jpeg` | Lossy photographic compression |
| PNG | `.png` | Lossless compression and transparency |
| GIF | `.gif` | Indexed-color images and animation |
| WebP | `.webp` | Modern image compression |
| SVG | `.svg` | Vector graphics using XML-based markup |
| TIFF | `.tif`, `.tiff` | Flexible image storage |

### 🖆 Common Audio Formats

| Format | Extension | Typical characteristics |
|---|---|---|
| MP3 | `.mp3` | Lossy audio compression |
| WAV | `.wav` | Common audio container format |
| FLAC | `.flac` | Lossless audio compression |
| AAC | `.aac` | Lossy audio coding |
| OGG | `.ogg` | Multimedia container format |

### 🖆 Common Video Formats

| Format | Extension | Typical characteristics |
|---|---|---|
| MP4 | `.mp4` | Multimedia container |
| MKV | `.mkv` | Flexible multimedia container |
| AVI | `.avi` | Multimedia container |
| MOV | `.mov` | QuickTime multimedia container |
| WebM | `.webm` | Web-oriented multimedia container |

### 🖆 Common Executable and Program Files

| Format | Extension | Purpose |
|---|---|---|
| Windows executable | `.exe` | Windows executable program |
| Windows library | `.dll` | Dynamic-link library |
| Linux shared object | `.so` | Shared library |
| macOS application bundle | `.app` | Application package |
| Java archive | `.jar` | Java class and resource archive |
| Python source | `.py` | Python source code |
| JavaScript source | `.js` | JavaScript source code |
| Object file | `.o`, `.obj` | Compiled object code |

# 🗁 MIME Types

### 🖆 What Is a MIME Type?

A MIME type identifies the media type and optional subtype of content.

MIME types are widely used in web applications, email systems, APIs, and content negotiation.

Examples:

| MIME type | Content |
|---|---|
| `text/plain` | Plain text |
| `text/html` | HTML document |
| `application/json` | JSON data |
| `application/pdf` | PDF document |
| `image/png` | PNG image |
| `image/jpeg` | JPEG image |
| `audio/mpeg` | MPEG audio |
| `video/mp4` | MP4 video |

### 🖆 MIME Type Structure

A MIME type commonly follows this structure:

```text
type/subtype
```

Examples:

```text
text/html
application/json
image/png
```

Optional parameters can provide additional information.

Example:

```text
text/html; charset=utf-8
```

### 🖆 MIME Types in Web Development

HTTP responses commonly use the `Content-Type` header to identify the representation being returned.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

The header informs the client how the response body should be interpreted.

### 🖆 Detecting MIME Types on Linux

Use the `file` command:

```bash
file --mime-type report.pdf
file --mime-type image.png
```

Some systems also provide the `mimetype` utility:

```bash
mimetype report.pdf
```

MIME detection is an identification mechanism, not a security guarantee.

# 🗁 File Metadata

### 🖆 What Is File Metadata?

Metadata describes properties of a filesystem object or its contents.

Common filesystem metadata includes:

* File type.
* File size.
* Owner and group.
* Permissions.
* Timestamps.
* Inode number on Unix-like filesystems.
* Link count.
* Device information.

### 🖆 Inspecting Metadata on Linux

Use `stat`:

```bash
stat report.txt
```

Use `ls`:

```bash
ls -l report.txt
ls -li report.txt
```

### 🖆 Inspecting Metadata on Windows

PowerShell:

```powershell
Get-Item report.txt | Format-List *
```

Inspect selected properties:

```powershell
$item = Get-Item report.txt

$item.Name
$item.Length
$item.CreationTime
$item.LastWriteTime
$item.Attributes
```

### 🖆 File Timestamps

Common timestamps include:

| Timestamp | Meaning |
|---|---|
| Creation time | When the object was created, where supported |
| Modification time | When file contents were last modified |
| Access time | When the file was last accessed, where tracked |
| Change time | When inode metadata last changed on Unix-like filesystems |

Timestamp availability and semantics vary by filesystem and operating system.

# 🗁 File Type Detection

### 🖆 Detecting Types Using Linux Commands

Identify a file:

```bash
file report.pdf
```

Display MIME type:

```bash
file --mime-type report.pdf
```

Inspect the first bytes:

```bash
od -An -tx1 -N16 report.pdf
```

### 🖆 Detecting Types Using Windows Commands

PowerShell can inspect file names and metadata:

```powershell
Get-Item report.pdf
```

Inspect initial bytes:

```powershell
Format-Hex -Path report.pdf
```

The bytes can be compared with known file signatures when investigating an unknown format.

### 🖆 File Signatures

Many file formats begin with recognizable byte sequences.

Examples:

| Format | Common signature |
|---|---|
| PNG | `89 50 4E 47 0D 0A 1A 0A` |
| JPEG | `FF D8 FF` |
| PDF | `25 50 44 46` |
| ZIP | `50 4B 03 04` |
| GIF | `47 49 46 38` |

These signatures help identify formats, but files can be malformed, truncated, or deliberately crafted to mislead simple detection tools.

# 🗁 File Types and Security

### 🖆 Extension Spoofing

Extension spoofing occurs when a file is given a misleading extension.

Example:

```text
malicious-program.exe
```

Renamed as:

```text
invoice.pdf
```

The extension does not change the underlying executable content.

Applications should not rely exclusively on extensions when processing untrusted files.

### 🖆 Executable Files

Executable files contain code that can be run by an operating system, runtime, or interpreter.

Examples:

```text
program.exe
application
script.sh
script.py
```

Execution depends on the operating system, file permissions, executable format, interpreter, and security policy.

### 🖆 Safe File Handling

Applications processing uploaded or externally supplied files should:

* Validate file content rather than trusting extensions alone.
* Restrict permitted file formats.
* Enforce file-size limits.
* Store uploads outside executable application directories where appropriate.
* Generate controlled server-side file names.
* Prevent path traversal.
* Apply restrictive filesystem permissions.
* Avoid executing uploaded content.
* Use safe parsers and processing libraries.
* Separate file validation from file execution.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Filesystem Object Types

Create several filesystem objects on Linux:

```bash
mkdir filesystem-lab
cd filesystem-lab

touch regular.txt
mkdir documents
ln -s regular.txt symbolic-link
ln regular.txt hard-link
mkfifo named-pipe
```

Inspect them:

```bash
ls -l
file *
stat regular.txt
```

Identify the differences between the objects.

### 🖆 Exercise: Compare Hard Links and Symbolic Links

Create two links:

```bash
echo "Original content" > original.txt

ln original.txt hard-link.txt
ln -s original.txt symbolic-link.txt
```

Inspect inode numbers:

```bash
ls -li
```

Modify the original file:

```bash
echo "Updated content" >> original.txt
```

Read both links:

```bash
cat hard-link.txt
cat symbolic-link.txt
```

Remove the original name:

```bash
rm original.txt
```

Check whether each link still provides access to the underlying content.

### 🖆 Exercise: Identify File Formats

Create sample files:

```bash
echo "Hello World" > sample.txt
echo '{"name":"Linux"}' > sample.json
```

Inspect them:

```bash
file sample.txt
file sample.json
file --mime-type sample.json
```

Compare the extension with the detected content type.

### 🖆 Exercise: Inspect Device Files

On Linux:

```bash
ls -l /dev/null
ls -l /dev/zero
lsblk
```

Identify character and block device entries.

### 🖆 Exercise: Explore Named Pipes

Terminal 1:

```bash
mkfifo message-pipe
cat message-pipe
```

Terminal 2:

```bash
echo "Hello from another process" > message-pipe
```

Observe how the processes exchange data through the named pipe.

### 🖆 Exercise: Inspect File Metadata

Linux:

```bash
touch metadata.txt
stat metadata.txt
ls -li metadata.txt
```

Windows PowerShell:

```powershell
New-Item metadata.txt -ItemType File
Get-Item metadata.txt | Format-List *
```

Compare the metadata available on each operating system.

# 🗁 Key Takeaways

* Filesystems contain several object types, not just ordinary data files.
* Regular files store ordinary data as byte sequences.
* Directories organize filesystem objects through directory entries.
* Symbolic links reference paths, while hard links reference the same underlying filesystem object.
* Character and block device files provide access to device interfaces on Unix-like systems.
* FIFOs and sockets support inter-process communication.
* File extensions indicate intended formats but do not prove actual content.
* MIME types describe media types used by applications and network protocols.
* File signatures help identify file formats.
* Metadata describes filesystem object properties.
* Secure applications validate file content and handle paths carefully.
