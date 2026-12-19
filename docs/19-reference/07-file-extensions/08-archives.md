# Archive File Extensions

Archive files combine multiple files and directories into a single package. Depending on the format, they may also compress data to reduce storage requirements and transmission time.

Archives are widely used in software distribution, backups, file sharing, application deployment, operating system packages, and data storage.

Common archive file extensions include:

* `.zip`
* `.rar`
* `.7z`
* `.tar`
* `.gz`
* `.tgz`
* `.tar.gz`
* `.bz2`
* `.tar.bz2`
* `.xz`
* `.tar.xz`
* `.zst`
* `.tar.zst`
* `.lz`
* `.lzma`
* `.lz4`
* `.cab`
* `.ar`
* `.cpio`
* `.iso`
* `.dmg`
* `.deb`
* `.rpm`
* `.jar`
* `.war`
* `.ear`
* `.apk`
* `.whl`
* `.crx`
* `.pak`
* `.7zip`

# 🗁 Archive Format Categories

Archive formats can be divided into several categories.

| Category | Description | Examples |
|---|---|---|
| Compressed archives | Combine files and reduce their size | ZIP, 7Z, RAR |
| Archive containers | Combine files without necessarily compressing them | TAR, CPIO, AR |
| Compression streams | Compress individual data streams | GZIP, BZIP2, XZ, Zstandard |
| Disk images | Represent storage media or filesystem contents | ISO, DMG |
| Software packages | Package applications and installation files | DEB, RPM, APK |
| Application archives | Package application resources and executable components | JAR, WAR, EAR |
| Browser extensions | Package browser extension resources | CRX, XPI |

An important distinction is that an archive format and a compression format are not always the same thing.

For example:

* TAR combines files into an archive but does not inherently compress them.
* GZIP compresses a data stream but does not independently provide a general multi-file archive structure.
* TAR combined with GZIP creates a compressed TAR archive.

# 🗁 Common Archive File Extensions

| Extension | Format | Description |
|---|---|---|
| `.zip` | ZIP | Compressed archive format |
| `.rar` | RAR | Archive format developed by RARLAB |
| `.7z` | 7-Zip | Archive format supporting multiple compression methods |
| `.tar` | Tape Archive | Archive format that combines files |
| `.gz` | GZIP | Compression format |
| `.gzip` | GZIP | Alternative GZIP extension |
| `.tgz` | TAR + GZIP | Compressed TAR archive |
| `.tar.gz` | TAR + GZIP | TAR archive compressed using GZIP |
| `.bz2` | BZIP2 | Compression format |
| `.tbz` | TAR + BZIP2 | Compressed TAR archive |
| `.tbz2` | TAR + BZIP2 | Compressed TAR archive |
| `.tar.bz2` | TAR + BZIP2 | TAR archive compressed using BZIP2 |
| `.xz` | XZ | Compression format |
| `.txz` | TAR + XZ | Compressed TAR archive |
| `.tar.xz` | TAR + XZ | TAR archive compressed using XZ |
| `.zst` | Zstandard | Compression format |
| `.tzst` | TAR + Zstandard | Compressed TAR archive |
| `.tar.zst` | TAR + Zstandard | TAR archive compressed using Zstandard |
| `.lz` | Lzip | Compression format |
| `.lzma` | LZMA | Compression format |
| `.lz4` | LZ4 | Compression format |
| `.lzop` | LZO | Compression format |
| `.cab` | Microsoft Cabinet | Microsoft archive format |
| `.ar` | Unix Archive | Archive format used in Unix systems |
| `.cpio` | CPIO | Archive format |
| `.iso` | ISO image | Optical disc image |
| `.dmg` | Apple Disk Image | macOS disk image |
| `.img` | Disk image | Raw or filesystem image, depending on context |
| `.udf` | Universal Disk Format | Optical media filesystem image or volume |
| `.deb` | Debian Package | Debian software package |
| `.rpm` | RPM Package Manager | Linux software package |
| `.jar` | Java Archive | Java application and library archive |
| `.war` | Web Application Archive | Java web application package |
| `.ear` | Enterprise Application Archive | Java enterprise application package |
| `.apk` | Android Package | Android application package |
| `.aab` | Android App Bundle | Android application publishing format |
| `.whl` | Python Wheel | Python distribution package |
| `.egg` | Python Egg | Legacy Python distribution format |
| `.crx` | Chromium Extension | Chromium-based browser extension package |
| `.xpi` | Cross-Platform Installer | Mozilla extension package |
| `.pak` | Package archive | Extension used by various application and game package formats |
| `.nupkg` | NuGet Package | .NET package format |
| `.vsix` | Visual Studio Extension | Visual Studio and VS Code extension package |
| `.gem` | RubyGem | Ruby package format |
| `.phar` | PHP Archive | PHP application archive |

# 🗁 ZIP Archives

ZIP is one of the most widely supported archive formats.

Extension:

| Extension | Description |
|---|---|
| `.zip` | ZIP archive |

Example:

```text
project.zip
documents.zip
backup.zip
website-source.zip
```

**Characteristics**

* Combines multiple files and directories.
* Supports compression and uncompressed storage.
* Supports individual file entries.
* Supports archive metadata.
* Widely supported across Windows, Linux, and macOS.
* Supports encryption features, depending on the implementation and archive configuration.

Common ZIP compression methods include:

* Stored (no compression).
* Deflate.
* Deflate64.
* BZIP2.
* LZMA.

Not every ZIP utility supports every compression method or encryption variant.

Create a ZIP archive:

```bash
zip -r project.zip project/
```

Extract a ZIP archive:

```bash
unzip project.zip
```

List archive contents:

```bash
unzip -l project.zip
```

Extract into a specific directory:

```bash
unzip project.zip -d extracted/
```

# 🗁 RAR Archives

RAR is a proprietary archive format developed by RARLAB.

Extension:

| Extension | Description |
|---|---|
| `.rar` | RAR archive |

Example:

```text
backup.rar
software.rar
large-archive.rar
```

**Characteristics**

* Supports compression.
* Supports multi-volume archives.
* Supports recovery records in supported configurations.
* Supports encryption.
* Commonly used for distributing large collections of files.
* Requires compatible software for extraction and creation.

Extract a RAR archive using `unrar`:

```bash
unrar x archive.rar
```

List archive contents:

```bash
unrar l archive.rar
```

Test archive integrity:

```bash
unrar t archive.rar
```

# 🗁 7Z Archives

7Z is the native archive format associated with 7-Zip.

Extension:

| Extension | Description |
|---|---|
| `.7z` | 7-Zip archive |

Example:

```text
backup.7z
source-code.7z
large-files.7z
```

**Characteristics**

* Supports high compression ratios.
* Supports multiple compression algorithms.
* Supports solid compression.
* Supports AES-256 encryption in supported configurations.
* Supports large archives.
* Commonly used for software distribution and backups.

Common compression methods include:

* LZMA.
* LZMA2.
* PPMd.
* BZip2.
* Deflate.
* Copy (no compression).

Create a 7Z archive:

```bash
7z a backup.7z backup/
```

Extract a 7Z archive:

```bash
7z x backup.7z
```

List archive contents:

```bash
7z l backup.7z
```

Test archive integrity:

```bash
7z t backup.7z
```

# 🗁 TAR Archives

TAR stands for Tape Archive.

It is commonly used in Unix-like operating systems to combine files and directories into one archive.

Extension:

| Extension | Description |
|---|---|
| `.tar` | TAR archive |

Example:

```text
source.tar
website-backup.tar
project-files.tar
```

**Characteristics**

* Combines multiple files and directories.
* Preserves filesystem-related metadata supported by the TAR implementation and format variant.
* Does not inherently compress data.
* Commonly used in Linux software distribution and backups.
* Can be combined with compression formats.

Create a TAR archive:

```bash
tar -cvf archive.tar project/
```

Extract a TAR archive:

```bash
tar -xvf archive.tar
```

List archive contents:

```bash
tar -tvf archive.tar
```

Extract into a specific directory:

```bash
tar -xvf archive.tar -C extracted/
```

# 🗁 GZIP Archives

GZIP is a compression format commonly used in Linux and Unix environments.

Extension:

| Extension | Description |
|---|---|
| `.gz` | GZIP-compressed data |
| `.gzip` | Alternative GZIP extension |

GZIP normally compresses a single data stream. It is frequently combined with TAR to package multiple files.

Example:

```text
access.log.gz
database.sql.gz
backup.tar.gz
```

Compress a file:

```bash
gzip access.log
```

Decompress a file:

```bash
gzip -d access.log.gz
```

Display compressed file contents:

```bash
zcat access.log.gz
```

Create a compressed TAR archive:

```bash
tar -czvf backup.tar.gz project/
```

Extract a compressed TAR archive:

```bash
tar -xzvf backup.tar.gz
```

# 🗁 BZIP2 Archives

BZIP2 is a block-sorting compression format commonly used for distributing and compressing files.

Extension:

| Extension | Description |
|---|---|
| `.bz2` | BZIP2-compressed data |
| `.tbz` | TAR archive compressed with BZIP2 |
| `.tbz2` | TAR archive compressed with BZIP2 |
| `.tar.bz2` | TAR archive compressed with BZIP2 |

Example:

```text
database.sql.bz2
backup.tar.bz2
```

Compress a file:

```bash
bzip2 database.sql
```

Decompress a file:

```bash
bunzip2 database.sql.bz2
```

Create a compressed TAR archive:

```bash
tar -cjvf backup.tar.bz2 project/
```

Extract a compressed TAR archive:

```bash
tar -xjvf backup.tar.bz2
```

# 🗁 XZ Archives

XZ is a compression format commonly used in Linux software distribution.

Extension:

| Extension | Description |
|---|---|
| `.xz` | XZ-compressed data |
| `.txz` | TAR archive compressed with XZ |
| `.tar.xz` | TAR archive compressed with XZ |

Example:

```text
kernel-source.tar.xz
backup.tar.xz
package.xz
```

**Characteristics**

* Commonly uses LZMA2 compression.
* Often provides high compression ratios.
* Supports integrity checking.
* Common in Linux source and package distribution.
* Compression can require substantial processing time.

Compress a file:

```bash
xz database.sql
```

Decompress a file:

```bash
xz -d database.sql.xz
```

Create a compressed TAR archive:

```bash
tar -cJvf backup.tar.xz project/
```

Extract a compressed TAR archive:

```bash
tar -xJvf backup.tar.xz
```

# 🗁 Zstandard Archives

Zstandard, commonly called Zstd, is a compression format designed for high performance and efficient compression.

Extension:

| Extension | Description |
|---|---|
| `.zst` | Zstandard-compressed data |
| `.tzst` | TAR archive compressed with Zstandard |
| `.tar.zst` | TAR archive compressed with Zstandard |

Example:

```text
database.sql.zst
backup.tar.zst
```

**Characteristics**

* Provides fast compression and decompression.
* Supports configurable compression levels.
* Supports dictionary-based compression.
* Suitable for software packages and backups.
* Commonly used in modern Linux ecosystems.

Compress a file:

```bash
zstd database.sql
```

Decompress a file:

```bash
zstd -d database.sql.zst
```

Create a compressed TAR archive:

```bash
tar --zstd -cvf backup.tar.zst project/
```

Extract a compressed TAR archive:

```bash
tar --zstd -xvf backup.tar.zst
```

# 🗁 Other Compression Formats

| Extension | Format | Description |
|---|---|---|
| `.lz` | Lzip | Compression format |
| `.lzma` | LZMA | Compression format |
| `.lz4` | LZ4 | Fast compression format |
| `.lzop` | LZO | Compression format |
| `.z` | Compress | Legacy Unix compression format |
| `.Z` | Compress | Legacy Unix compressed file extension |
| `.br` | Brotli | Compression format commonly used for web assets |
| `.sz` | Snappy | Extension sometimes used for Snappy-compressed data |
| `.deflate` | DEFLATE | Raw or implementation-specific DEFLATE data |

Example:

```text
javascript.js.br
styles.css.br
database.lz4
archive.lzma
```

These formats are not necessarily multi-file archive containers.

# 🗁 CAB Archives

CAB stands for Microsoft Cabinet.

Extension:

| Extension | Description |
|---|---|
| `.cab` | Microsoft Cabinet archive |

Example:

```text
drivers.cab
windows-update.cab
installation-files.cab
```

**Characteristics**

* Developed for Microsoft Windows environments.
* Supports compressed file collections.
* Supports multiple compression methods.
* Can be split across multiple cabinet files.
* Used in Windows installation and software distribution.

Inspect CAB contents:

```powershell
expand.exe -D drivers.cab
```

Extract CAB contents:

```powershell
expand.exe -F:* drivers.cab extracted\
```

# 🗁 CPIO Archives

CPIO stands for Copy In and Out.

It is an archive format commonly used in Unix-like environments.

Extension:

| Extension | Description |
|---|---|
| `.cpio` | CPIO archive |

Example:

```text
initramfs.cpio
backup.cpio
```

**Characteristics**

* Stores multiple files and directories.
* Supports file metadata.
* Commonly used in Linux initramfs workflows.
* Can be combined with compression formats.

Create a CPIO archive:

```bash
find project/ -print | cpio -o -H newc > project.cpio
```

Extract a CPIO archive:

```bash
mkdir extracted
cd extracted
cpio -idmv < ../project.cpio
```

# 🗁 AR Archives

AR is a simple archive format commonly used in Unix-like environments.

Extension:

| Extension | Description |
|---|---|
| `.ar` | Unix archive |

Example:

```text
libexample.a
objects.a
archive.ar
```

Static libraries on Unix-like systems commonly use the AR archive format with a `.a` extension.

Create an archive:

```bash
ar rcs libexample.a object1.o object2.o
```

List archive contents:

```bash
ar -t libexample.a
```

Extract archive contents:

```bash
ar -x libexample.a
```

# 🗁 ISO Disk Images

ISO images commonly represent optical disc contents using filesystem structures such as ISO 9660.

Extension:

| Extension | Description |
|---|---|
| `.iso` | ISO disc image |

Example:

```text
ubuntu.iso
windows.iso
installation-media.iso
```

**Characteristics**

* Represents optical disc data.
* Commonly used for operating system installation media.
* Can contain bootable filesystems.
* Can be mounted as a virtual disc.
* May contain additional filesystem extensions such as Joliet or Rock Ridge.

Inspect an ISO image on Linux:

```bash
file ubuntu.iso
```

Mount an ISO image:

```bash
sudo mkdir -p /mnt/iso
sudo mount -o loop ubuntu.iso /mnt/iso
```

Unmount:

```bash
sudo umount /mnt/iso
```

# 🗁 DMG Disk Images

DMG stands for Apple Disk Image.

Extension:

| Extension | Description |
|---|---|
| `.dmg` | Apple Disk Image |

Example:

```text
application.dmg
macos-installer.dmg
software-package.dmg
```

**Characteristics**

* Commonly used to distribute macOS applications.
* Can contain filesystems and compressed data.
* Supports encryption in appropriate image configurations.
* Can be mounted as a virtual disk.
* May contain application installers and packages.

Inspect a DMG on macOS:

```bash
hdiutil imageinfo application.dmg
```

Attach a DMG:

```bash
hdiutil attach application.dmg
```

Detach a mounted image:

```bash
hdiutil detach /Volumes/Application
```

# 🗁 Linux Software Package Archives

Linux distributions use package formats to distribute applications, libraries, and system components.

| Extension | Package Format | Common Distribution |
|---|---|---|
| `.deb` | Debian Package | Debian, Ubuntu |
| `.rpm` | RPM Package | Fedora, RHEL, openSUSE |
| `.pkg.tar.zst` | Arch Package | Arch Linux |
| `.apk` | Alpine Package | Alpine Linux |

These packages may contain:

* Application binaries.
* Libraries.
* Configuration files.
* Installation metadata.
* Dependency information.
* Pre-installation and post-installation scripts.

Inspect a Debian package:

```bash
dpkg-deb -I package.deb
```

List Debian package contents:

```bash
dpkg-deb -c package.deb
```

Extract Debian package contents:

```bash
dpkg-deb -x package.deb extracted/
```

Inspect an RPM package:

```bash
rpm -qpi package.rpm
```

List RPM package contents:

```bash
rpm -qpl package.rpm
```

Extract an RPM package using RPM utilities:

```bash
rpm2cpio package.rpm | cpio -idmv
```

# 🗁 Application Archive Formats

Some programming platforms use archive-based formats to package applications and libraries.

| Extension | Format | Description |
|---|---|---|
| `.jar` | Java Archive | Java libraries and applications |
| `.war` | Web Application Archive | Java web application |
| `.ear` | Enterprise Application Archive | Java enterprise application |
| `.apk` | Android Package | Android application |
| `.aab` | Android App Bundle | Android application publishing package |
| `.whl` | Python Wheel | Python distribution package |
| `.egg` | Python Egg | Legacy Python distribution package |
| `.gem` | RubyGem | Ruby package |
| `.phar` | PHP Archive | PHP application archive |
| `.nupkg` | NuGet Package | .NET package |
| `.vsix` | Visual Studio Extension | Editor extension package |
| `.crx` | Chromium Extension | Chromium browser extension |
| `.xpi` | Mozilla Extension | Firefox extension package |

These formats may contain compressed files, manifests, metadata, signatures, and executable components.

# 🗁 Java Archive Formats

Java applications commonly use ZIP-based archive formats.

| Extension | Description |
|---|---|
| `.jar` | Java Archive |
| `.war` | Web Application Archive |
| `.ear` | Enterprise Application Archive |

Inspect a JAR archive:

```bash
jar tf application.jar
```

Create a JAR archive:

```bash
jar cf application.jar -C build/ .
```

Extract a JAR archive:

```bash
jar xf application.jar
```

A JAR file can contain a manifest and executable application classes, libraries, and resources.

# 🗁 Python Package Archives

Python applications and libraries commonly use distribution package formats.

| Extension | Format | Description |
|---|---|---|
| `.whl` | Wheel | Standard built distribution format |
| `.egg` | Egg | Legacy Python distribution format |
| `.tar.gz` | Source distribution | Common source package format |
| `.tar.bz2` | Source distribution | Alternative source package format |
| `.zip` | Source distribution | ZIP-based source package |

Install a Wheel package:

```bash
python -m pip install package.whl
```

Inspect a Wheel archive:

```bash
python -m zipfile -l package.whl
```

A Wheel file is a ZIP-format archive with a defined package structure and metadata.

# 🗁 Archive Structure and Compression

Archive processing commonly involves two separate operations:

1. Collecting files into an archive.
2. Compressing the archive data.

Example TAR plus GZIP workflow:

```mermaid
flowchart TD
    A["Files and Directories"] --> B["TAR Archiving"]
    B --> C["Uncompressed TAR Archive"]
    C --> D["GZIP Compression"]
    D --> E["Compressed TAR.GZ File"]
    E --> F["GZIP Decompression"]
    F --> G["TAR Extraction"]
    G --> H["Original Files and Directories"]
```

Example:

```text
project/
├── README.md
├── src/
│   ├── main.py
│   └── utils.py
└── config/
    └── settings.json
```

After archiving:

```text
project.tar
```

After compression:

```text
project.tar.gz
```

# 🗁 Inspecting Archive Files

**Linux**

Identify file types:

```bash
file archive.zip
file backup.tar.gz
file package.7z
```

List ZIP contents:

```bash
unzip -l archive.zip
```

List TAR contents:

```bash
tar -tvf archive.tar
```

List 7Z contents:

```bash
7z l archive.7z
```

List RAR contents:

```bash
unrar l archive.rar
```

Inspect GZIP metadata:

```bash
gzip -l archive.gz
```

Check supported archive information with libarchive tools:

```bash
bsdtar -tf archive.zip
```

**Windows PowerShell**

List archive files:

```powershell
Get-ChildItem -Path . -Recurse -File |
    Where-Object {
        $_.Extension -in ".zip", ".rar", ".7z",
        ".tar", ".gz", ".bz2", ".xz", ".cab"
    }
```

Inspect file properties:

```powershell
Get-Item .\archive.zip |
    Select-Object Name, Extension, Length, LastWriteTime
```

Extract a ZIP archive:

```powershell
Expand-Archive `
    -Path .\archive.zip `
    -DestinationPath .\extracted
```

# 🗁 Creating and Extracting Archives

Common archive operations:

| Operation | ZIP | TAR | 7Z | GZIP |
|---|---|---|---|---|
| Create | `zip -r` | `tar -cf` | `7z a` | `gzip` |
| Extract | `unzip` | `tar -xf` | `7z x` | `gzip -d` |
| List | `unzip -l` | `tar -tf` | `7z l` | `gzip -l` |
| Test | `unzip -t` | Depends on archive and tool | `7z t` | `gzip -t` |

Create a ZIP archive:

```bash
zip -r project.zip project/
```

Test a ZIP archive:

```bash
unzip -t project.zip
```

Create a TAR archive:

```bash
tar -cf project.tar project/
```

Create a TAR.GZ archive:

```bash
tar -czf project.tar.gz project/
```

Create a TAR.XZ archive:

```bash
tar -cJf project.tar.xz project/
```

Create a TAR.ZST archive:

```bash
tar --zstd -cf project.tar.zst project/
```

Extract a TAR archive:

```bash
tar -xf project.tar
```

Extract a TAR.GZ archive:

```bash
tar -xzf project.tar.gz
```

# 🗁 Archive Compression Comparison

Compression performance depends on the data, algorithm, compression level, and implementation.

| Format | Compression Characteristics | Typical Use |
|---|---|---|
| ZIP | Balanced speed and compatibility | General file sharing |
| RAR | Compression with recovery and multi-volume features | Large file collections |
| 7Z | Often high compression ratios | Storage and distribution |
| GZIP | Fast and widely supported | Logs and TAR archives |
| BZIP2 | Block-based compression | Legacy compressed archives |
| XZ | High compression ratio | Linux source distribution |
| Zstandard | Fast compression and decompression | Modern backups and packages |
| LZ4 | Very fast compression and decompression | Performance-sensitive workloads |
| Brotli | Effective compression for web content | HTTP asset delivery |

There is no universally best compression format. Choose according to compatibility, speed, storage, and application requirements.

# 🗁 Archive File Security

Archives can introduce security risks when they contain malicious files, misleading filenames, unexpected directory paths, or extremely large decompressed data.

Important security practices:

* Inspect archives before extracting unknown files.
* Avoid executing extracted files automatically.
* Verify checksums or digital signatures when available.
* Use trusted archive utilities.
* Keep extraction software updated.
* Validate file paths before extracting uploaded archives.
* Prevent path traversal attacks.
* Enforce compressed and decompressed size limits.
* Limit the number of archive entries.
* Restrict nested archive processing.
* Scan extracted files when appropriate.
* Protect encrypted archives and their passwords.
* Avoid exposing sensitive files through public download links.

**Path traversal example**

A malicious archive might contain a filename such as:

```text
../../../../etc/passwd
```

An unsafe extraction process could write files outside the intended destination directory.

A secure extraction implementation must verify that every resolved destination path remains inside the designated extraction directory.

# 🗁 Archive Bombs

An archive bomb is a specially constructed archive that expands to an extremely large amount of data or consumes excessive processing resources.

Potential effects:

* Disk exhaustion.
* Memory exhaustion.
* CPU exhaustion.
* Application crashes.
* Denial of service.

Mitigation:

* Set maximum decompressed size.
* Limit archive entry counts.
* Limit nested archive depth.
* Enforce extraction timeouts.
* Monitor resource consumption.
* Reject suspicious compression ratios when appropriate.

# 🗁 Common Archive Extension Mistakes

| Mistake | Explanation |
|---|---|
| Renaming `.zip` to `.rar` | Changing the extension does not convert the archive |
| Treating TAR as compression | TAR combines files but does not inherently compress them |
| Treating GZIP as a general archive | GZIP compresses a data stream |
| Confusing `.tar.gz` with `.gz` | TAR.GZ contains a TAR archive compressed with GZIP |
| Assuming ZIP always uses Deflate | ZIP supports multiple compression methods |
| Assuming every ZIP utility supports AES encryption | Encryption support varies between tools |
| Treating ISO as a compressed archive | ISO normally represents optical disc contents |
| Treating DMG as a normal ZIP archive | DMG is an Apple disk image format |
| Assuming DEB and RPM are generic archives | They are structured software package formats |
| Treating JAR as a video or audio format | JAR packages Java resources and classes |
| Assuming a file extension proves its format | Extensions can be renamed or misleading |
| Extracting untrusted archives without validation | Archives may contain malicious paths or dangerous files |

# 🗁 Choosing the Appropriate Archive Format

| Requirement | Recommended Format |
|---|---|
| General file sharing | ZIP |
| High-compression file storage | 7Z |
| Linux directory backups | TAR.GZ, TAR.XZ, or TAR.ZST |
| Fast compression and decompression | Zstandard or LZ4 |
| Legacy Windows compatibility | ZIP or CAB |
| Unix static libraries | AR |
| Linux initramfs | CPIO |
| Optical disc distribution | ISO |
| macOS application distribution | DMG |
| Debian-based software distribution | DEB |
| RPM-based software distribution | RPM |
| Java application packaging | JAR, WAR, or EAR |
| Python application distribution | Wheel |
| Android application distribution | APK or AAB |

# 🗁 Best Practices

* Select archive formats based on platform compatibility.
* Use ZIP for general-purpose file sharing.
* Use TAR with an appropriate compression algorithm for Linux backups.
* Use 7Z when high compression is important.
* Use Zstandard when compression speed and decompression performance matter.
* Preserve original files before modifying important archives.
* Verify archive integrity after creation and transfer.
* Use checksums for file verification.
* Encrypt archives containing sensitive information.
* Store encryption keys and passwords securely.
* Validate archive contents before extraction.
* Protect extraction processes against path traversal.
* Apply storage and processing limits to uploaded archives.
* Maintain multiple backups of important data.

# 🗁 Official References

* [7-Zip Documentation](https://www.7-zip.org/)
* [RARLAB](https://www.rarlab.com/)
* [Info-ZIP](https://infozip.sourceforge.net/)
* [GNU TAR Manual](https://www.gnu.org/software/tar/manual/)
* [GNU GZIP Manual](https://www.gnu.org/software/gzip/manual/)
* [BZIP2](https://sourceware.org/bzip2/)
* [XZ Utils](https://tukaani.org/xz/)
* [Zstandard](https://github.com/facebook/zstd)
* [LZ4](https://github.com/lz4/lz4)
* [libarchive](https://www.libarchive.org/)
* [Microsoft Cabinet Documentation](https://learn.microsoft.com/en-us/windows/win32/cabinet/cabinet-file-format)
* [Debian Package Documentation](https://www.debian.org/doc/debian-policy/)
* [RPM Documentation](https://rpm.org/documentation.html)
* [Python Packaging User Guide](https://packaging.python.org/)
* [Java Archive Documentation](https://docs.oracle.com/en/java/javase/)
