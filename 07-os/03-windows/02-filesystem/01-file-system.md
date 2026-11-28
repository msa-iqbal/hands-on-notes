# Windows File Systems

A filesystem is a data structure and set of rules used by an operating system to organize, store, retrieve, and manage files on a storage device.

Windows supports several filesystem technologies, each designed for different storage requirements, compatibility needs, and workloads.

Understanding filesystem types is important when formatting drives, selecting storage devices, managing removable media, configuring servers, and troubleshooting storage problems.

# 🗁 What Is a Filesystem?

A filesystem defines how data is organized on a storage volume.

It manages information such as:

* File names and directory structures.
* File contents and storage allocation.
* File metadata, including timestamps and attributes.
* Free and occupied storage space.
* File access and permissions, where supported.
* Filesystem consistency and recovery mechanisms.

When an application saves a file, Windows communicates with the filesystem driver to translate the operation into storage requests.

A simplified process looks like this:

```text
Application
    |
    v
Windows File APIs
    |
    v
I/O Manager
    |
    v
Filesystem Driver
    |
    v
Storage Driver
    |
    v
Physical Storage Device
```

# 🗁 Common Windows Filesystem Types

Windows commonly works with the following filesystems:

| Filesystem | Full Name | Primary Use |
|---|---|---|
| NTFS | New Technology File System | Windows operating-system and general-purpose volumes |
| FAT32 | File Allocation Table 32 | Removable media and compatibility with older devices |
| exFAT | Extended File Allocation Table | Flash drives, memory cards, and external storage |
| ReFS | Resilient File System | Supported enterprise and specialized storage environments |

Each filesystem has different capabilities and limitations.

# 🗁 NTFS

<text weight="medium" color="default">New Technology File System</text>

NTFS is the primary filesystem used by modern Windows installations.

It was introduced with Windows NT and provides advanced storage management, security, reliability, and scalability features.

Important capabilities include:

* File and directory permissions.
* Access Control Lists (ACLs).
* File and directory compression.
* Encryption using Encrypting File System (EFS).
* Journaling metadata for filesystem recovery.
* Large file and volume support.
* Hard links and symbolic links.
* Disk quotas.
* Alternate Data Streams.
* Sparse files.
* Reparse points.

NTFS is suitable for:

* Windows system partitions.
* Application installations.
* Development environments.
* Internal SSDs and HDDs.
* General-purpose data storage.
* Windows file servers.

Example:

```powershell
Get-Volume |
    Where-Object FileSystem -eq "NTFS" |
    Format-Table DriveLetter, FileSystemLabel, Size, SizeRemaining
```

# 🗁 FAT32

FAT32 is an older filesystem based on the File Allocation Table design.

It is widely supported by operating systems, cameras, embedded devices, gaming consoles, and other consumer electronics.

Important characteristics include:

* Broad device compatibility.
* Simple filesystem structure.
* Low implementation complexity.
* No native NTFS-style access-control permissions.
* No built-in journaling.
* Maximum individual file size of approximately 4 GiB minus 1 byte.

FAT32 is useful when compatibility with older devices is more important than advanced filesystem features.

Common use cases include:

* USB flash drives.
* Memory cards.
* Firmware update media.
* Older embedded systems.
* Devices requiring FAT32 compatibility.

**Important limitation:** A single file larger than approximately 4 GiB cannot be stored on a FAT32 volume.

# 🗁 exFAT

exFAT is a filesystem designed primarily for flash storage and removable media.

It was developed to overcome important limitations of FAT32 while retaining broad compatibility with modern operating systems and devices.

Important characteristics include:

* Support for files larger than 4 GiB.
* Support for large storage volumes.
* Efficient handling of flash storage.
* Lower filesystem overhead than many advanced general-purpose filesystems.
* Broad support across modern operating systems and consumer devices.

Common use cases include:

* USB flash drives.
* External SSDs.
* SDXC memory cards.
* Cameras.
* Portable media storage.
* Cross-platform file exchange.

exFAT does not provide NTFS-style access-control lists, journaling, or built-in EFS encryption.

It is a practical choice when a storage device must be shared between Windows, macOS, and other compatible systems.

# 🗁 ReFS

<text weight="medium" color="default">Resilient File System</text>

ReFS is a Microsoft filesystem designed for data integrity, availability, and resilience in supported storage environments.

It is intended for specialized workloads rather than general-purpose removable media.

Important capabilities include:

* Metadata integrity checksums.
* Optional integrity streams for file data.
* Detection of certain forms of data corruption.
* Integration with Storage Spaces for supported repair scenarios.
* Large-volume support.
* Efficient handling of certain virtualization workloads through block cloning.

ReFS is useful in supported environments such as:

* Windows Server storage systems.
* Virtualization infrastructure.
* Large data repositories.
* Storage Spaces configurations.
* Specialized enterprise workloads.

ReFS is not a universal replacement for NTFS. Feature availability and support depend on the Windows edition, release, and storage configuration. It is also not generally suitable as the Windows boot filesystem.

# 🗁 Filesystem Feature Comparison

The following table compares important filesystem capabilities.

| Feature | NTFS | FAT32 | exFAT | ReFS |
|---|---|---|---|---|
| Windows system volume | Yes | No | No | No |
| Individual files larger than 4 GiB | Yes | No | Yes | Yes |
| NTFS-style ACL permissions | Yes | No | No | Supported Windows security model, with differences |
| Journaling | Metadata | No | No | Metadata integrity mechanisms |
| Compression | Yes | No | No | No general NTFS-style compression |
| EFS encryption | Yes | No | No | No |
| Integrity streams | No | No | No | Yes |
| Cross-platform compatibility | Good | Very broad | Broad | Limited |
| Typical use | Windows volumes | Legacy removable media | Portable storage | Specialized storage |

# 🗁 Maximum File Size Considerations

Filesystem limits are important when selecting a format for large files.

| Filesystem | Individual File Size |
|---|---|
| FAT32 | Approximately 4 GiB minus 1 byte |
| NTFS | Very large; implementation and Windows version limits apply |
| exFAT | Very large; implementation and volume limits apply |
| ReFS | Very large; implementation and volume limits apply |

The actual maximum supported file and volume sizes depend on filesystem specifications, implementation, Windows version, and storage configuration.

For practical purposes, NTFS, exFAT, and ReFS support files much larger than FAT32's 4 GiB limit.

# 🗁 Choosing the Right Filesystem

The appropriate filesystem depends on the intended storage environment.

| Scenario | Recommended Filesystem |
|---|---|
| Windows operating-system drive | NTFS |
| Windows application installation | NTFS |
| Windows development workstation | NTFS |
| USB drive shared with older devices | FAT32, if required |
| USB drive containing large files | exFAT |
| External drive shared between Windows and macOS | exFAT |
| Windows Server specialized storage | NTFS or ReFS, depending on workload |
| Storage Spaces with integrity requirements | ReFS, where supported |

Consider these factors before formatting a storage device:

* Compatibility with the devices that will use it.
* Maximum individual file size.
* Access-control requirements.
* Data integrity requirements.
* Operating-system support.
* Backup and recovery requirements.
* Expected workload and storage performance.

# 🗁 Inspect Filesystem Types in Windows

PowerShell provides several ways to inspect filesystem information.

List all mounted volumes:

```powershell
Get-Volume |
    Format-Table DriveLetter, FileSystemLabel, FileSystem, Size, SizeRemaining
```

Display filesystem information for a specific drive:

```powershell
Get-Volume -DriveLetter C
```

Inspect logical disks:

```powershell
Get-CimInstance Win32_LogicalDisk |
    Select-Object DeviceID, FileSystem, Size, FreeSpace
```

Inspect filesystem information using `fsutil`:

```cmd
fsutil fsinfo volumeinfo C:
```

These commands help identify the filesystem used by each mounted volume.

# 🗁 Format a USB Drive with a Specific Filesystem

Windows can format supported storage devices using File Explorer, Disk Management, PowerShell, or command-line utilities.

**Using File Explorer:**

1. Connect the USB drive.
2. Open File Explorer.
3. Navigate to This PC.
4. Right-click the USB drive.
5. Select Format.
6. Choose a filesystem.
7. Select the allocation unit size.
8. Select Quick Format if appropriate.
9. Start the formatting operation.

**Using PowerShell:**

First inspect available volumes:

```powershell
Get-Volume
```

After identifying the intended volume, formatting can be performed with:

```powershell
Format-Volume -DriveLetter E -FileSystem exFAT
```

Replace `E` with the correct drive letter.

Formatting destroys existing filesystem contents. Verify the target volume and back up important data before executing a format operation.

# 🗁 Check Filesystem Compatibility

A filesystem that works on one operating system or device may not be supported by another.

Examples:

* Windows supports NTFS, FAT32, and exFAT.
* macOS supports reading NTFS by default, but native write support is limited.
* Linux provides NTFS and exFAT support through available kernel and userspace components.
* Many cameras and embedded devices support FAT32 or exFAT but may not support NTFS.
* ReFS support is limited to compatible Microsoft Windows environments.

For cross-platform removable storage, exFAT is often a practical choice.

# 🗁 Practical Lab: Compare Windows Filesystems

Perform these exercises using a test USB drive or virtual disk.

**Exercise 1: Identify installed filesystems**

Run:

```powershell
Get-Volume |
    Format-Table DriveLetter, FileSystem, FileSystemLabel
```

Record the filesystem used by each volume.

**Exercise 2: Inspect the NTFS system volume**

Run:

```cmd
fsutil fsinfo volumeinfo C:
```

Identify the filesystem name and available filesystem information.

**Exercise 3: Compare file-size limitations**

Research the maximum individual file size supported by FAT32 and compare it with NTFS and exFAT.

Explain why FAT32 is unsuitable for storing large video files.

**Exercise 4: Select a filesystem**

Choose an appropriate filesystem for each scenario:

* A Windows system partition.
* A USB drive shared with modern Windows and macOS computers.
* A USB drive used by an older embedded device.
* A specialized Windows Server storage workload.

Explain your choices.

**Exercise 5: Inspect a test USB drive**

Connect a test USB drive and run:

```powershell
Get-Volume |
    Where-Object DriveType -eq "Removable" |
    Format-Table DriveLetter, FileSystem, Size, SizeRemaining
```

Identify its filesystem and available capacity.

# 🗁 Troubleshooting Considerations

| Problem | Possible Cause | Investigation |
|---|---|---|
| Cannot copy a file larger than 4 GiB | FAT32 file-size limitation | Inspect the volume filesystem |
| USB drive is not recognized by a device | Unsupported filesystem | Check device compatibility |
| Cannot modify files on NTFS | Permissions or read-only configuration | Inspect ACLs and volume attributes |
| Filesystem option is unavailable | Windows or device limitations | Check supported formatting options |
| Storage reports filesystem errors | Filesystem corruption | Use appropriate filesystem diagnostics |
| ReFS volume cannot be created | Edition, release, or configuration limitation | Verify ReFS support requirements |

# 🗁 Knowledge Check

1. What is the purpose of a filesystem?
2. Which filesystem is commonly used for Windows system volumes?
3. What is the maximum individual file size supported by FAT32?
4. Why is exFAT useful for removable storage?
5. What is the primary purpose of ReFS?
6. Which filesystem supports NTFS-style ACL permissions?
7. What is the difference between NTFS and FAT32?
8. Why is exFAT commonly used for external SSDs?
9. What should be considered before formatting a USB drive?
10. Which PowerShell command displays filesystem information for mounted volumes?

# 🗁 Key Takeaways

* A filesystem defines how data and metadata are organized on a storage volume.
* NTFS is the primary filesystem for modern Windows system and general-purpose volumes.
* FAT32 provides broad compatibility but has a significant 4 GiB individual file-size limitation.
* exFAT is suitable for portable storage and cross-platform file exchange.
* ReFS focuses on data integrity and resilience in supported environments.
* Filesystem selection should consider compatibility, permissions, file sizes, and workload requirements.
* PowerShell and Windows utilities make it straightforward to inspect filesystem types.
* Formatting changes filesystem structures and can destroy existing data.

# 🗁 Further Reading

* [Windows File Systems Documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems)
* [NTFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/ntfs-overview)
* [ReFS Overview](https://learn.microsoft.com/en-us/windows-server/storage/refs/refs-overview)
* [exFAT File System Specification](https://learn.microsoft.com/en-us/windows/win32/fileio/exfat-specification)
* [Format-Volume PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/storage/format-volume)
