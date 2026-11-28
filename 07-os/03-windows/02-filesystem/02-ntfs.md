# NTFS (New Technology File System)

NTFS (New Technology File System) is the primary filesystem used by modern Windows operating systems. It was introduced with Windows NT and designed to provide improved reliability, security, scalability, and storage management compared with older filesystems such as FAT16 and FAT32.

NTFS is commonly used for Windows system partitions, application installations, internal hard drives, SSDs, and Windows file servers.

It supports advanced features such as access control lists, journaling, file compression, encryption, disk quotas, hard links, symbolic links, and alternate data streams.

# 🗁 NTFS Architecture

NTFS organizes a volume using metadata structures that describe files, directories, storage allocation, and filesystem configuration.

One of its most important structures is the Master File Table (MFT).

The MFT contains records describing files and directories stored on an NTFS volume. Each file has an MFT record containing metadata and references to its data.

A simplified view of NTFS organization:

```text
NTFS Volume
|
+-- Boot Sector
|
+-- Master File Table (MFT)
|   |
|   +-- File Records
|   +-- Directory Records
|   +-- Metadata Records
|
+-- File Data
|
+-- NTFS Metadata Files
|
+-- Backup Boot Sector
```

Important NTFS metadata files include:

| Metadata File | Purpose |
|---|---|
| `$MFT` | Stores file and directory records |
| `$MFTMirr` | Maintains a partial backup of critical MFT records |
| `$LogFile` | Stores filesystem transaction log information |
| `$Volume` | Stores volume information |
| `$Bitmap` | Tracks allocated and available clusters |
| `$Boot` | Contains volume boot information |
| `$BadClus` | Tracks clusters identified as unusable |
| `$Secure` | Stores security descriptors |
| `$UpCase` | Contains uppercase character mapping information |

These metadata files are managed internally by NTFS.

# 🗁 Master File Table (MFT)

The Master File Table is the central metadata structure of NTFS.

Every file and directory on an NTFS volume is represented by an MFT record. Small files may have their data stored directly inside their MFT records, while larger files use references to external data clusters.

An MFT record can contain attributes such as:

* File names.
* File timestamps.
* File permissions and security information.
* File size.
* Data location information.
* File attributes.
* Directory information.

NTFS stores file information using attributes. Common examples include:

| Attribute | Purpose |
|---|---|
| `$STANDARD_INFORMATION` | Basic timestamps, flags, and security-related metadata |
| `$FILE_NAME` | File or directory name and associated metadata |
| `$DATA` | File contents or references to file data |
| `$INDEX_ROOT` | Root information for directory indexes |
| `$INDEX_ALLOCATION` | Additional directory index storage |
| `$SECURITY_DESCRIPTOR` | Security descriptor information where stored |

The MFT makes it possible for NTFS to manage files and directories efficiently.

# 🗁 NTFS Journaling

NTFS uses journaling to improve filesystem consistency and recovery after unexpected shutdowns, power failures, or system crashes.

It maintains a transaction log in the `$LogFile` metadata file.

Before certain filesystem metadata changes are committed, NTFS records the necessary transaction information in its log.

After an unexpected interruption, NTFS can use the log to recover filesystem metadata to a consistent state.

Important characteristics:

* Records filesystem metadata operations.
* Supports recovery of interrupted metadata transactions.
* Helps maintain filesystem structural consistency.
* Reduces the likelihood of metadata corruption after unexpected shutdowns.

NTFS journaling is primarily metadata-focused. It does not automatically guarantee that every file's contents are protected against corruption or that every application write is recoverable.

# 🗁 NTFS Permissions and Access Control

NTFS supports Windows security permissions through Access Control Lists (ACLs).

Permissions determine which users and groups can access files and directories and what operations they can perform.

Common NTFS permissions include:

| Permission | Description |
|---|---|
| Full Control | Read, write, modify permissions, and take ownership |
| Modify | Read, write, delete, and execute files |
| Read & Execute | Read files and execute applications |
| List Folder Contents | View directory contents |
| Read | View file contents and metadata |
| Write | Create files and write data |

Windows uses two important ACL concepts:

* Discretionary Access Control List (DACL): Determines which users and groups are allowed or denied access.
* System Access Control List (SACL): Defines which access events should be audited.

Example: Inspect the permissions of a directory using PowerShell.

```powershell
Get-Acl "C:\Users\Public"
```

Display permissions in a more detailed format:

```powershell
(Get-Acl "C:\Users\Public").Access |
    Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

# 🗁 NTFS File Compression

NTFS supports transparent file and directory compression.

Compressed files consume less disk space while remaining accessible through normal applications.

Windows automatically decompresses data when it is read and compresses it when it is written.

Compression can be useful for:

* Text files.
* Log files.
* Source code.
* Documents.
* Other data that compresses efficiently.

It may be less useful for:

* Already-compressed archives.
* Video and audio files.
* Images using compressed formats.
* Files that require intensive random access.

Enable compression on a directory using `compact`:

```cmd
compact /c /s:"C:\Data"
```

Inspect compression status:

```cmd
compact /q /s:"C:\Data"
```

Disable compression recursively:

```cmd
compact /u /s:"C:\Data"
```

Compression can increase CPU usage because Windows must perform compression and decompression operations.

# 🗁 Encrypting File System (EFS)

Encrypting File System (EFS) is an NTFS feature that provides file-level encryption.

It allows supported Windows editions and configurations to encrypt individual files and directories.

EFS uses cryptographic keys to protect file contents. Encryption is associated with the user identity and certificates that are authorized to decrypt the data.

Important characteristics:

* Encrypts selected files and directories.
* Integrates with Windows user accounts and certificates.
* Supports transparent access for authorized users.
* Can support recovery through configured recovery agents.
* Is different from full-volume encryption.

Enable EFS encryption on a directory:

```cmd
cipher /e "C:\SensitiveData"
```

Display encryption status:

```cmd
cipher /s:"C:\SensitiveData"
```

Remove EFS encryption:

```cmd
cipher /d "C:\SensitiveData"
```

EFS and BitLocker serve different purposes:

| Feature | EFS | BitLocker |
|---|---|---|
| Encryption level | Individual files and directories | Entire supported volumes |
| Primary purpose | Protect selected user data | Protect data on a storage volume |
| Access control | User and certificate-based | Volume unlock and recovery mechanisms |
| Typical use | Protect sensitive files | Protect system and data drives |

# 🗁 NTFS Disk Quotas

NTFS supports disk quotas to control how much disk space users consume on a volume.

Administrators can configure storage limits and warning thresholds for individual users.

Quotas are useful in:

* Shared Windows computers.
* File servers.
* Multi-user environments.
* Departmental storage systems.
* User profile storage management.

Inspect quota information using:

```cmd
fsutil quota query C:
```

Quota configuration can also be managed through the volume's properties in File Explorer or through supported administrative tools.

# 🗁 NTFS Hard Links

A hard link is an additional directory entry that refers to the same underlying file record and file data.

Multiple hard links can point to the same file on an NTFS volume.

Important characteristics:

* Multiple names can refer to the same underlying file.
* Modifying the file through one hard link affects the same data.
* Deleting one hard link does not remove the file data while other hard links remain.
* Hard links cannot normally cross volume boundaries.
* They cannot be created for directories using the standard Windows hard-link command.

Create a hard link:

```cmd
mklink /H "C:\Data\report-copy.txt" "C:\Data\report.txt"
```

Both paths refer to the same underlying file.

# 🗁 NTFS Symbolic Links

A symbolic link is a filesystem object that points to another file or directory path.

Unlike hard links, symbolic links can reference directories and can point across volumes.

Create a symbolic link to a file:

```cmd
mklink "C:\Data\report-link.txt" "D:\Documents\report.txt"
```

Create a symbolic link to a directory:

```cmd
mklink /D "C:\Data\ProjectLink" "D:\Projects"
```

Common uses include:

* Redirecting application directories.
* Creating convenient directory paths.
* Sharing project locations.
* Organizing development environments.
* Managing compatibility with expected directory structures.

Symbolic links may require appropriate privileges or Windows Developer Mode, depending on the system configuration.

# 🗁 NTFS Alternate Data Streams

NTFS supports Alternate Data Streams (ADS), which allow additional named data streams to be associated with a file.

A normal file has an unnamed data stream containing its primary contents. Additional named streams can store separate data associated with that file.

Example:

```cmd
echo This is additional metadata. > report.txt:notes
```

Read the alternate stream:

```powershell
Get-Content "report.txt" -Stream notes
```

List named streams:

```powershell
Get-Item "report.txt" -Stream *
```

Alternate Data Streams have legitimate uses, including storing metadata.

However, they can also be abused to conceal data because many ordinary file-listing tools do not display named streams by default.

# 🗁 NTFS Reparse Points

Reparse points are filesystem objects that contain reparse data interpreted by the Windows filesystem infrastructure or a registered filesystem filter.

They support several features, including:

* Symbolic links.
* Junctions.
* Volume mount points.
* Cloud Files placeholders.
* Other filesystem redirection and filtering mechanisms.

A junction is a directory reparse point that redirects access to another directory.

Create a junction:

```cmd
mklink /J "C:\Data\Shared" "D:\Shared"
```

Inspect reparse-point information:

```cmd
fsutil reparsepoint query "C:\Data\Shared"
```

Reparse points are widely used by Windows and applications to support filesystem redirection and specialized storage behavior.

# 🗁 NTFS Sparse Files

Sparse files allow applications to create files whose logical size is larger than the amount of physical storage allocated to them.

Unallocated regions are treated as zero-filled data when read.

Sparse files are useful for:

* Virtual disk images.
* Databases.
* Large application data files.
* Development and testing environments.
* Applications that manage large logical address spaces.

Mark a file as sparse:

```cmd
fsutil sparse setflag "C:\Data\large-file.bin"
```

Set a sparse region:

```cmd
fsutil sparse setrange "C:\Data\large-file.bin" 0 1048576
```

Sparse-file behavior depends on application support and the way data is written.

# 🗁 NTFS Cluster and Allocation Unit Size

NTFS stores file data in allocation units called clusters.

A cluster consists of one or more disk sectors. The allocation unit size determines the minimum amount of filesystem space allocated to a file.

For example, if a volume uses 4 KiB clusters:

* A 1 KiB file generally consumes one 4 KiB cluster.
* A 4 KiB file generally consumes one cluster.
* A 5 KiB file generally consumes two clusters.

Smaller clusters can reduce wasted space when storing many small files.

Larger clusters can reduce allocation-management overhead for workloads involving large files, but may increase wasted space.

Inspect allocation unit size:

```cmd
fsutil fsinfo ntfsinfo C:
```

The output includes information about bytes per cluster.

# 🗁 NTFS File and Volume Limits

NTFS supports very large files and volumes compared with FAT32.

Its theoretical limits are much larger than those typically encountered in ordinary desktop environments.

Actual limits depend on factors such as:

* Windows version.
* NTFS implementation.
* Cluster size.
* Storage device capacity.
* Partitioning scheme.
* Operating-system and application constraints.

For ordinary Windows workstations, NTFS provides sufficient capacity for operating-system volumes, applications, development projects, and large data files.

# 🗁 Inspect NTFS Information with PowerShell

PowerShell provides several commands for inspecting NTFS volumes and their properties.

List NTFS volumes:

```powershell
Get-Volume |
    Where-Object FileSystem -eq "NTFS" |
    Format-Table DriveLetter, FileSystem, FileSystemLabel, Size, SizeRemaining
```

Inspect a particular volume:

```powershell
Get-Volume -DriveLetter C |
    Format-List *
```

Inspect filesystem permissions:

```powershell
Get-Acl "C:\Windows" |
    Format-List
```

Inspect directory permissions:

```powershell
(Get-Acl "C:\Program Files").Access |
    Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

Inspect NTFS-related volume information:

```cmd
fsutil fsinfo ntfsinfo C:
```

# 🗁 Check and Repair NTFS Volumes

Windows includes `chkdsk` for checking filesystem integrity and identifying storage-related problems.

Check a volume without performing repairs:

```cmd
chkdsk C:
```

Check and repair filesystem errors:

```cmd
chkdsk D: /f
```

Locate bad sectors and attempt recovery of readable information:

```cmd
chkdsk D: /r
```

The `/r` option includes the functionality of `/f` and performs additional checks for unreadable sectors.

Important options:

| Option | Purpose |
|---|---|
| `/f` | Fix filesystem errors |
| `/r` | Locate bad sectors and attempt to recover readable information |
| `/x` | Force the volume to dismount first when necessary |
| `/scan` | Run an online scan on an NTFS volume |
| `/spotfix` | Perform an offline spot repair of identified issues |

For the Windows system volume, repairs may require scheduling the operation for the next restart.

# 🗁 Practical Lab: Explore NTFS Features

Perform these exercises on a test directory or virtual disk.

**Exercise 1: Inspect NTFS metadata**

Run:

```cmd
fsutil fsinfo ntfsinfo C:
```

Identify the bytes per sector, bytes per cluster, and MFT-related information.

**Exercise 2: Inspect file permissions**

Run:

```powershell
Get-Acl "C:\Users\Public" |
    Format-List
```

Identify the owner and access rules.

**Exercise 3: Create a hard link**

Create a test file:

```powershell
Set-Content "C:\Temp\original.txt" "NTFS hard link test"
```

Create a hard link:

```cmd
mklink /H "C:\Temp\hardlink.txt" "C:\Temp\original.txt"
```

Modify the original file and inspect the linked file.

**Exercise 4: Create a symbolic link**

Create a test directory:

```powershell
New-Item -ItemType Directory -Path "C:\Temp\Target"
```

Create a symbolic link:

```cmd
mklink /D "C:\Temp\TargetLink" "C:\Temp\Target"
```

Inspect the directory structure.

**Exercise 5: Explore alternate data streams**

Create a file:

```powershell
Set-Content "C:\Temp\document.txt" "Primary file content"
```

Add an alternate stream:

```powershell
Set-Content "C:\Temp\document.txt" -Stream notes -Value "Additional stream content"
```

List streams:

```powershell
Get-Item "C:\Temp\document.txt" -Stream *
```

Read the named stream:

```powershell
Get-Content "C:\Temp\document.txt" -Stream notes
```

**Exercise 6: Inspect NTFS compression**

Create a test directory:

```powershell
New-Item -ItemType Directory -Path "C:\Temp\Compressed"
```

Enable compression:

```cmd
compact /c "C:\Temp\Compressed"
```

Inspect the compression status:

```cmd
compact /q "C:\Temp\Compressed"
```

# 🗁 Knowledge Check

1. What is NTFS, and why is it used by Windows?
2. What is the purpose of the Master File Table?
3. Which NTFS metadata file stores transaction log information?
4. What is the difference between a DACL and an SACL?
5. How does NTFS journaling help maintain filesystem consistency?
6. What is the difference between EFS and BitLocker?
7. What is the difference between a hard link and a symbolic link?
8. What are Alternate Data Streams?
9. What is the purpose of NTFS disk quotas?
10. What is a reparse point?
11. What is a sparse file?
12. Which command can inspect NTFS volume information?
13. What is the purpose of the `chkdsk` utility?
14. What is an allocation unit or cluster?

# 🗁 Key Takeaways

* NTFS is the primary general-purpose filesystem for modern Windows installations.
* The Master File Table stores metadata records for files and directories.
* NTFS journaling helps recover filesystem metadata after unexpected interruptions.
* ACLs provide granular access control for files and directories.
* NTFS supports compression, EFS encryption, disk quotas, and advanced linking mechanisms.
* Alternate Data Streams provide additional named streams associated with files.
* Reparse points support symbolic links, junctions, and other filesystem redirection features.
* Sparse files allow logical file sizes to exceed their physically allocated storage.
* PowerShell, `fsutil`, `compact`, `cipher`, and `chkdsk` provide useful NTFS management capabilities.

# 🗁 Further Reading

* [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)
* [File System Functionality in Windows](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems)
* [File Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights)
* [fsutil Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fsutil)
* [chkdsk Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk)
* [cipher Documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cipher)
