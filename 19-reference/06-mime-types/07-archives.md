# Archive MIME Types

Archive MIME types identify files that package multiple files, directories, or data streams into a single container. Archive formats are commonly used for software distribution, backups, file transfers, application deployment, and data storage.

An archive may combine files without compression, apply compression to the entire archive, or compress individual entries.

Common archive formats include:

* ZIP
* TAR
* GZIP
* BZIP2
* XZ
* 7-Zip
* RAR
* Zstandard
* CAB
* AR
* CPIO
* ISO disk images

The MIME type identifies the format of the resource. It does not necessarily indicate whether the archive is compressed, encrypted, or safe to extract.

# 🗁 Common Archive MIME Types

| MIME Type | File Extension | Description |
|---|---|---|
| `application/zip` | `.zip` | ZIP archive |
| `application/gzip` | `.gz` | Gzip-compressed data |
| `application/x-tar` | `.tar` | TAR archive |
| `application/x-7z-compressed` | `.7z` | 7-Zip archive |
| `application/vnd.rar` | `.rar` | RAR archive |
| `application/x-bzip2` | `.bz2` | Bzip2-compressed data |
| `application/x-xz` | `.xz` | XZ-compressed data |
| `application/zstd` | `.zst` | Zstandard-compressed data |
| `application/x-compress` | `.Z` | Unix compress format |
| `application/vnd.ms-cab-compressed` | `.cab` | Microsoft Cabinet archive |
| `application/x-archive` | `.a` | Unix archive |
| `application/x-cpio` | `.cpio` | CPIO archive |
| `application/x-iso9660-image` | `.iso` | ISO 9660 disk image |
| `application/epub+zip` | `.epub` | EPUB publication package |
| `application/x-lzh-compressed` | `.lzh`, `.lha` | LHA/LZH archive |
| `application/x-arj` | `.arj` | ARJ archive |
| `application/x-ace-compressed` | `.ace` | ACE archive |
| `application/x-stuffit` | `.sit` | StuffIt archive |
| `application/x-apple-diskimage` | `.dmg` | Apple disk image |

Some entries use historical or vendor-specific MIME mappings rather than universally registered media types. MIME databases can therefore differ between operating systems, programming languages, and server configurations.

# 🗁 ZIP Archive — application/zip

ZIP is a widely supported archive format that stores one or more files and directories in a single container.

File extension:

```text
.zip
```

MIME type:

```text
application/zip
```

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Disposition: attachment; filename="project.zip"
```

Create an archive on Linux:

```bash
zip -r project.zip project/
```

Extract an archive:

```bash
unzip project.zip
```

List archive contents:

```bash
unzip -l project.zip
```

Common use cases:

* Software distribution.
* Document packaging.
* Project backups.
* Multiple-file downloads.
* Cross-platform file exchange.

ZIP supports several compression methods and can also store entries without compression.

# 🗁 TAR Archive — application/x-tar

TAR stands for Tape Archive.

It combines multiple files and directories into one archive. The TAR format itself does not necessarily compress the archived content.

File extension:

```text
.tar
```

Common MIME type:

```text
application/x-tar
```

Create a TAR archive:

```bash
tar -cvf project.tar project/
```

Extract a TAR archive:

```bash
tar -xvf project.tar
```

List archive contents:

```bash
tar -tvf project.tar
```

Common use cases:

* Linux software packaging.
* Source-code distribution.
* System backups.
* Deployment artifacts.
* Container image layers.

# 🗁 GZIP — application/gzip

GZIP is a compression format commonly used on Linux and Unix systems.

File extension:

```text
.gz
```

MIME type:

```text
application/gzip
```

GZIP compresses a data stream. It is commonly used to compress individual files and TAR archives.

Compress a file:

```bash
gzip database.sql
```

Decompress a file:

```bash
gunzip database.sql.gz
```

Keep the original file when compressing:

```bash
gzip -k database.sql
```

Inspect compressed data:

```bash
gzip -l database.sql.gz
```

A TAR archive compressed with GZIP commonly uses:

```text
.tar.gz
.tgz
```

Example:

```bash
tar -czvf backup.tar.gz project/
```

Extract:

```bash
tar -xzvf backup.tar.gz
```

Important distinction:

* `.tar` is an archive container.
* `.gz` is a compression format.
* `.tar.gz` is a TAR archive compressed using GZIP.

# 🗁 BZIP2 — application/x-bzip2

BZIP2 is a block-sorting compression format commonly used in Unix and Linux environments.

File extension:

```text
.bz2
```

Common MIME type:

```text
application/x-bzip2
```

Compress a file:

```bash
bzip2 database.sql
```

Decompress:

```bash
bunzip2 database.sql.bz2
```

Create a TAR archive compressed with BZIP2:

```bash
tar -cjvf backup.tar.bz2 project/
```

Extract:

```bash
tar -xjvf backup.tar.bz2
```

Common combined extensions:

```text
.tar.bz2
.tbz2
.tbz
```

# 🗁 XZ — application/x-xz

XZ is a compression format commonly used for distributing Linux software packages and source archives.

File extension:

```text
.xz
```

Common MIME type:

```text
application/x-xz
```

Compress a file:

```bash
xz database.sql
```

Decompress:

```bash
unxz database.sql.xz
```

Create a TAR archive compressed with XZ:

```bash
tar -cJvf backup.tar.xz project/
```

Extract:

```bash
tar -xJvf backup.tar.xz
```

Common combined extensions:

```text
.tar.xz
.txz
```

XZ often provides strong compression ratios but may require more processing time than faster compression methods.

# 🗁 7-Zip — application/x-7z-compressed

7-Zip is an archive format commonly associated with the 7-Zip utility.

File extension:

```text
.7z
```

Common MIME type:

```text
application/x-7z-compressed
```

Create an archive:

```bash
7z a project.7z project/
```

Extract:

```bash
7z x project.7z
```

List contents:

```bash
7z l project.7z
```

Common use cases:

* High-ratio compression.
* Large file collections.
* Software distribution.
* Backup storage.
* Archive encryption.

# 🗁 RAR — application/vnd.rar

RAR is a proprietary archive format commonly used for distributing compressed files.

File extension:

```text
.rar
```

MIME type:

```text
application/vnd.rar
```

List archive contents:

```bash
unrar l archive.rar
```

Extract an archive:

```bash
unrar x archive.rar
```

Create a RAR archive using an appropriate RAR utility:

```bash
rar a project.rar project/
```

Common use cases:

* Multi-part archives.
* Compressed file distribution.
* Recovery-record support.
* Encrypted archives.

RAR creation and extraction support depends on the installed software and licensing conditions.

# 🗁 Zstandard — application/zstd

Zstandard, commonly called Zstd, is a compression format designed for fast compression and decompression.

File extension:

```text
.zst
```

MIME type:

```text
application/zstd
```

Compress a file:

```bash
zstd database.sql
```

Decompress:

```bash
zstd -d database.sql.zst
```

Create a TAR archive compressed with Zstandard:

```bash
tar --zstd -cvf backup.tar.zst project/
```

Extract:

```bash
tar --zstd -xvf backup.tar.zst
```

Common combined extension:

```text
.tar.zst
```

Zstandard is useful for backups, application data, software distribution, and systems where compression speed is important.

# 🗁 Unix Compress — application/x-compress

Unix compress is a historical compression format used by older Unix systems.

File extension:

```text
.Z
```

Common MIME type:

```text
application/x-compress
```

Decompress:

```bash
uncompress archive.Z
```

The format is largely legacy but may still appear in older software distributions and archived datasets.

# 🗁 Microsoft Cabinet — application/vnd.ms-cab-compressed

CAB, or Cabinet, is an archive format developed by Microsoft.

File extension:

```text
.cab
```

MIME type:

```text
application/vnd.ms-cab-compressed
```

CAB archives are commonly used in:

* Windows installation packages.
* Driver distribution.
* Software deployment.
* System update packages.

Inspect a CAB archive on Windows:

```powershell
expand -D archive.cab
```

Extract its contents:

```powershell
expand archive.cab -F:* C:\ExtractedFiles
```

# 🗁 Unix AR Archive — application/x-archive

AR is a simple archive format commonly used in Unix-like systems.

File extension:

```text
.a
```

Common MIME type:

```text
application/x-archive
```

AR archives are especially common in static library files used by compilers and linkers.

Create an archive:

```bash
ar rcs libexample.a file1.o file2.o
```

List archive contents:

```bash
ar t libexample.a
```

Extract archive members:

```bash
ar x libexample.a
```

Common use cases:

* Static libraries.
* Object-file packaging.
* Unix software development.

# 🗁 CPIO — application/x-cpio

CPIO stands for Copy In and Out.

It is an archive format used in Unix and Linux environments.

File extension:

```text
.cpio
```

Common MIME type:

```text
application/x-cpio
```

Create an archive:

```bash
find project/ -type f | cpio -o -H newc > project.cpio
```

Extract an archive:

```bash
cpio -idmv < project.cpio
```

CPIO is commonly encountered in:

* Linux initramfs images.
* System boot processes.
* Package management.
* Unix backup workflows.

# 🗁 ISO Disk Image — application/x-iso9660-image

ISO disk images represent optical disc filesystem contents, commonly using the ISO 9660 filesystem standard.

File extension:

```text
.iso
```

Common MIME type:

```text
application/x-iso9660-image
```

Common use cases:

* Operating system installation media.
* Software distribution.
* Bootable installation images.
* Optical disc backups.

Inspect an ISO file:

```bash
file ubuntu.iso
```

Mount an ISO image on Linux:

```bash
sudo mkdir -p /mnt/iso
sudo mount -o loop ubuntu.iso /mnt/iso
```

Unmount:

```bash
sudo umount /mnt/iso
```

# 🗁 LHA and LZH — application/x-lzh-compressed

LHA and LZH are archive formats historically used on DOS, Windows, and other platforms.

Common extensions:

```text
.lha
.lzh
```

Common MIME type:

```text
application/x-lzh-compressed
```

These formats are mostly encountered in legacy archives and older software collections.

# 🗁 ARJ — application/x-arj

ARJ is a historical archive format used primarily in DOS and early Windows environments.

File extension:

```text
.arj
```

Common MIME type:

```text
application/x-arj
```

ARJ files are mainly relevant when working with legacy software and archived data.

# 🗁 ACE — application/x-ace-compressed

ACE is a proprietary archive format.

File extension:

```text
.ace
```

Common MIME type:

```text
application/x-ace-compressed
```

It is mostly encountered in older archive collections. Modern systems generally prefer more widely supported archive formats.

# 🗁 StuffIt — application/x-stuffit

StuffIt is a legacy archive format historically associated with Macintosh systems.

File extension:

```text
.sit
```

Common MIME type:

```text
application/x-stuffit
```

It may be encountered when accessing older Mac software and archived files.

# 🗁 Apple Disk Image — application/x-apple-diskimage

DMG is a disk image format commonly used to distribute macOS applications and software packages.

File extension:

```text
.dmg
```

Common MIME type:

```text
application/x-apple-diskimage
```

Common use cases:

* macOS application distribution.
* Software installation.
* Disk image backups.
* Mounted filesystem images.

On macOS, inspect an image:

```bash
hdiutil imageinfo application.dmg
```

Mount:

```bash
hdiutil attach application.dmg
```

Unmount:

```bash
hdiutil detach /Volumes/Application
```

# 🗁 EPUB — application/epub+zip

EPUB is a digital publication format packaged using ZIP-based structures.

File extension:

```text
.epub
```

MIME type:

```text
application/epub+zip
```

EPUB files may contain:

* XHTML content.
* CSS stylesheets.
* Images.
* Fonts.
* Metadata.
* Navigation documents.

Although EPUB uses ZIP packaging, its MIME type identifies the EPUB publication format rather than a generic ZIP archive.

# 🗁 Archive Format vs Compression Format

An archive format and a compression format serve different purposes.

| Concept | Purpose | Examples |
|---|---|---|
| Archive | Combines multiple files into one container | TAR, ZIP, CPIO, AR |
| Compression | Reduces the size of data | GZIP, BZIP2, XZ, Zstandard |
| Archive with compression | Combines files and compresses the resulting data or entries | `.tar.gz`, `.tar.xz`, `.tar.zst`, `.zip` |

Some formats, such as ZIP and 7z, combine archive and compression capabilities in one container.

Conceptual workflow for TAR and GZIP:

```mermaid
flowchart TD
    A["Multiple Files"] --> B["TAR Archive"]
    B --> C["GZIP Compression"]
    C --> D["backup.tar.gz"]
    D --> E["GZIP Decompression"]
    E --> F["TAR Extraction"]
    F --> G["Original Files"]
```

# 🗁 Common Archive File Extensions

| Extension | Format | Typical MIME Type |
|---|---|---|
| `.zip` | ZIP | `application/zip` |
| `.tar` | TAR | `application/x-tar` |
| `.gz` | GZIP | `application/gzip` |
| `.tgz` | TAR + GZIP | `application/gzip` |
| `.tar.gz` | TAR + GZIP | `application/gzip` |
| `.bz2` | BZIP2 | `application/x-bzip2` |
| `.tbz2` | TAR + BZIP2 | `application/x-bzip2` |
| `.tar.bz2` | TAR + BZIP2 | `application/x-bzip2` |
| `.xz` | XZ | `application/x-xz` |
| `.txz` | TAR + XZ | `application/x-xz` |
| `.tar.xz` | TAR + XZ | `application/x-xz` |
| `.7z` | 7-Zip | `application/x-7z-compressed` |
| `.rar` | RAR | `application/vnd.rar` |
| `.zst` | Zstandard | `application/zstd` |
| `.tar.zst` | TAR + Zstandard | `application/zstd` |
| `.Z` | Unix compress | `application/x-compress` |
| `.cab` | Microsoft Cabinet | `application/vnd.ms-cab-compressed` |
| `.cpio` | CPIO | `application/x-cpio` |
| `.a` | Unix AR | `application/x-archive` |
| `.iso` | ISO disk image | `application/x-iso9660-image` |
| `.dmg` | Apple disk image | `application/x-apple-diskimage` |
| `.epub` | EPUB | `application/epub+zip` |
| `.lzh` | LHA/LZH | `application/x-lzh-compressed` |
| `.arj` | ARJ | `application/x-arj` |
| `.ace` | ACE | `application/x-ace-compressed` |
| `.sit` | StuffIt | `application/x-stuffit` |

For combined extensions, the listed MIME type commonly describes the outermost compression format. The exact mapping can vary by MIME database and server configuration.

# 🗁 Detecting Archive MIME Types on Linux

The `file` command can inspect archive files and identify their formats.

Check one file:

```bash
file backup.tar.gz
```

Display MIME type:

```bash
file --mime-type backup.tar.gz
```

Inspect multiple files:

```bash
file --mime-type *
```

Example output:

```text
project.zip: application/zip
backup.tar.gz: application/gzip
archive.7z: application/x-7z-compressed
disk.iso: application/x-iso9660-image
```

The `file` command uses file signatures and detection rules. Its output can differ from a filename-extension lookup.

# 🗁 Detecting Archive MIME Types with Python

Python's `mimetypes` module maps filenames to MIME types.

Example:

```python
import mimetypes

archives = [
    "project.zip",
    "backup.tar.gz",
    "database.tar.bz2",
    "source.tar.xz",
    "archive.7z",
    "documents.rar",
    "backup.tar.zst",
    "system.iso"
]

for filename in archives:
    mime_type, encoding = mimetypes.guess_type(filename)
    print(f"{filename}: {mime_type}")
```

The returned values depend on the operating-system MIME database and Python version.

For actual archive inspection, use format-specific libraries or tools rather than relying only on filename extensions.

# 🗁 Detecting Archive MIME Types with Node.js

The `mime-types` package can map archive extensions to MIME types.

Install:

```bash
npm install mime-types
```

Example:

```javascript
import mime from "mime-types";

const archives = [
    "project.zip",
    "backup.tar.gz",
    "archive.7z",
    "documents.rar",
    "system.iso"
];

for (const filename of archives) {
    console.log(filename, mime.lookup(filename));
}
```

A lookup based on a filename does not verify that the file actually contains the corresponding archive format.

# 🗁 MIME Types in Nginx

Nginx uses MIME mappings to assign `Content-Type` headers to static files.

Example configuration:

```nginx
http {
    include /etc/nginx/mime.types;

    types {
        application/zip zip;
        application/gzip gz;
        application/x-tar tar;
        application/x-7z-compressed 7z;
        application/vnd.rar rar;
        application/x-bzip2 bz2;
        application/x-xz xz;
        application/zstd zst;
        application/vnd.ms-cab-compressed cab;
        application/x-cpio cpio;
        application/x-iso9660-image iso;
        application/epub+zip epub;
    }

    default_type application/octet-stream;
}
```

Check the existing MIME configuration before adding custom mappings. Avoid duplicate entries.

Validate:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

Inspect a response:

```bash
curl -I https://example.com/downloads/backup.tar.gz
```

# 🗁 MIME Types in Apache

Apache HTTP Server can map archive extensions using `mod_mime`.

Example:

```apache
AddType application/zip .zip
AddType application/gzip .gz
AddType application/x-tar .tar
AddType application/x-7z-compressed .7z
AddType application/vnd.rar .rar
AddType application/x-bzip2 .bz2
AddType application/x-xz .xz
AddType application/zstd .zst
AddType application/vnd.ms-cab-compressed .cab
AddType application/x-cpio .cpio
AddType application/x-iso9660-image .iso
AddType application/epub+zip .epub
```

These directives can be configured in the main Apache configuration or an appropriate `.htaccess` file when overrides are enabled.

# 🗁 Serving Archive Downloads over HTTP

Use an appropriate MIME type and `Content-Disposition` header when delivering archive files.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Disposition: attachment; filename="project.zip"
Content-Length: 1048576
X-Content-Type-Options: nosniff
```

The `Content-Disposition: attachment` directive suggests that the browser download the archive rather than display it inline.

Example HTML:

```html
<a href="/downloads/project.zip">
    Download Project Archive
</a>
```

Example JavaScript:

```javascript
async function downloadArchive() {
    const response = await fetch("/downloads/project.zip");

    if (!response.ok) {
        throw new Error(`Download failed: ${response.status}`);
    }

    const blob = await response.blob();

    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");

    link.href = url;
    link.download = "project.zip";
    link.click();

    URL.revokeObjectURL(url);
}
```

For large downloads, a direct browser navigation to the download URL is often more memory-efficient than loading the entire file into a JavaScript `Blob`.

# 🗁 Archive Upload Validation

Applications should not trust archive filenames, extensions, or client-provided MIME types.

A secure archive upload process should include:

* Extension allowlists.
* Server-side format detection.
* File signature inspection.
* Maximum upload size.
* Maximum extracted size.
* Maximum number of archive entries.
* Maximum directory depth.
* Safe extraction paths.
* Compression-ratio limits.
* Protection against symbolic-link abuse.
* Malware scanning where appropriate.
* Access control for uploaded content.

Archive extraction requires particular care because compressed files can expand dramatically or contain paths that escape the intended extraction directory.

# 🗁 Archive Security Risks

**Path traversal**

An archive may contain entries such as:

```text
../../etc/config
```

Extracting such entries without validating their paths can overwrite files outside the intended destination.

**Zip bombs**

A small compressed archive may expand into an extremely large amount of data.

Limit:

* Total extracted size.
* Individual file size.
* Number of entries.
* Compression ratio.
* Extraction time.

**Malicious symbolic links**

Archive entries may contain symbolic links pointing outside the extraction directory.

Validate links and extraction targets before writing files.

**Nested archives**

An archive may contain other archives, increasing processing complexity and resource consumption.

Set limits on nested archive processing.

**Encrypted archives**

Encryption does not prove that an archive is safe. Apply the same validation and resource limits after decryption.

# 🗁 Archive Extraction Best Practices

* Extract into a dedicated temporary directory.
* Validate every archive entry before writing it.
* Normalize paths and reject traversal attempts.
* Enforce file-count and extraction-size limits.
* Avoid extracting files as privileged users.
* Do not execute extracted files automatically.
* Check symbolic links and special file entries.
* Scan files when required by the application.
* Clean up temporary files after processing.
* Restrict access to uploaded archives.
* Use maintained archive-processing libraries.

# 🗁 Troubleshooting Archive MIME Types

**Problem: Browser opens an archive instead of downloading it**

Check the response headers:

```bash
curl -I https://example.com/downloads/backup.zip
```

Verify:

```http
Content-Type: application/zip
Content-Disposition: attachment; filename="backup.zip"
```

**Problem: Browser downloads an archive with an incorrect filename**

Check:

```http
Content-Disposition: attachment; filename="backup.zip"
```

Ensure the filename is correctly encoded when it contains non-ASCII characters.

**Problem: Archive cannot be extracted**

Possible causes:

* Corrupted archive.
* Incomplete download.
* Unsupported archive format.
* Incorrect compression method.
* Missing extraction utility.
* Incorrect password for an encrypted archive.

Check ZIP integrity:

```bash
unzip -t backup.zip
```

Check GZIP integrity:

```bash
gzip -t backup.tar.gz
```

Inspect TAR contents:

```bash
tar -tzf backup.tar.gz
```

**Problem: Server returns application/octet-stream**

This may be intentional when the server uses a generic default type or has no matching extension mapping.

Check the server MIME configuration and add a correct mapping if needed.

**Problem: Archive upload is rejected**

Possible causes:

* File extension not allowed.
* File signature mismatch.
* Upload-size limit exceeded.
* Archive contains too many entries.
* Extracted size exceeds limits.
* Archive parser reports corruption.
* Security validation rejects an entry.

Inspect the file:

```bash
file --mime-type uploaded-archive
```

Then validate it using the appropriate archive utility.

# 🗁 Archive MIME Type Best Practices

* Use the correct MIME type for the actual archive format.
* Prefer registered media types where available.
* Treat `application/x-*` mappings as conventions when they are not registered standards.
* Distinguish archive formats from compression formats.
* Use `Content-Disposition: attachment` for downloadable archives.
* Configure server MIME mappings consistently.
* Validate uploaded archives using file signatures and parsers.
* Never rely solely on file extensions.
* Protect extraction processes against path traversal.
* Limit extracted size and archive entry counts.
* Keep archive-processing libraries updated.
* Avoid extracting untrusted archives with elevated privileges.

# 🗁 Quick Reference

| Format | Extension | MIME Type |
|---|---|---|
| ZIP | `.zip` | `application/zip` |
| TAR | `.tar` | `application/x-tar` |
| GZIP | `.gz` | `application/gzip` |
| BZIP2 | `.bz2` | `application/x-bzip2` |
| XZ | `.xz` | `application/x-xz` |
| 7-Zip | `.7z` | `application/x-7z-compressed` |
| RAR | `.rar` | `application/vnd.rar` |
| Zstandard | `.zst` | `application/zstd` |
| Unix Compress | `.Z` | `application/x-compress` |
| Cabinet | `.cab` | `application/vnd.ms-cab-compressed` |
| AR | `.a` | `application/x-archive` |
| CPIO | `.cpio` | `application/x-cpio` |
| ISO | `.iso` | `application/x-iso9660-image` |
| EPUB | `.epub` | `application/epub+zip` |
| LHA/LZH | `.lha`, `.lzh` | `application/x-lzh-compressed` |
| ARJ | `.arj` | `application/x-arj` |
| ACE | `.ace` | `application/x-ace-compressed` |
| StuffIt | `.sit` | `application/x-stuffit` |
| Apple Disk Image | `.dmg` | `application/x-apple-diskimage` |

# 🗁 Official References

* [IANA – Media Types Registry](https://www.iana.org/assignments/media-types/media-types.xhtml)
* [RFC 2046 – MIME Part Two: Media Types](https://www.rfc-editor.org/rfc/rfc2046)
* [RFC 1952 – GZIP File Format Specification](https://www.rfc-editor.org/rfc/rfc1952)
* [RFC 8878 – Zstandard Compression and the Application/Zstd Media Type](https://www.rfc-editor.org/rfc/rfc8878)
* [PKWARE – ZIP Application Note](https://pkware.cachefly.net/webdocs/casestudies/APPNOTE.TXT)
* [7-Zip – Documentation](https://www.7-zip.org/)
* [GNU Tar – Manual](https://www.gnu.org/software/tar/manual/)
* [GNU Gzip – Manual](https://www.gnu.org/software/gzip/manual/)
* [GNU Bzip2 – Documentation](https://sourceware.org/bzip2/)
* [XZ Utils – Documentation](https://tukaani.org/xz/)
* [Zstandard – GitHub Repository](https://github.com/facebook/zstd)
* [MDN – MIME Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types)
* [OWASP – File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
