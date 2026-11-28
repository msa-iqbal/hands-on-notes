# Operating System Filesystem

A filesystem is the method an operating system uses to organize, store, retrieve, manage, and protect data on storage devices.

It provides a structured way to represent files and directories while managing storage allocation, metadata, permissions, and access operations.

Understanding filesystems is essential for system administration, software development, operating-system internals, and storage management.

# 🗁 Filesystem Learning Roadmap

This section covers the fundamental concepts and practical mechanisms involved in filesystem management.

### 🖆 Topics Covered

| File | Topic | Description |
|---|---|---|
| `01-files-and-directories.md` | Files and Directories | File concepts, directory structures, and filesystem organization |
| `02-paths.md` | Paths | Absolute paths, relative paths, and path resolution |
| `03-file-types.md` | File Types | Regular files, directories, devices, links, and special files |
| `04-permissions.md` | Permissions | Access permissions, ownership, and protection |
| `05-links.md` | Links | Hard links, symbolic links, and inode relationships |
| `06-mounting.md` | Mounting | Mount points, filesystem attachment, and unmounting |
| `07-filesystem-types.md` | Filesystem Types | Common filesystem formats and their characteristics |
| `08-storage.md` | Storage | Partitions, storage devices, allocation, and capacity |
| `09-file-system-performance.md` | Filesystem Performance | Caching, I/O performance, monitoring, and optimization |

# 🗁 Filesystem Fundamentals

### 🖆 What Is a Filesystem?

A filesystem is a data-management structure that defines how information is stored and retrieved from a storage device.

It provides mechanisms for:

* Creating and deleting files.
* Organizing directories.
* Managing file metadata.
* Tracking storage allocation.
* Controlling access permissions.
* Resolving file paths.
* Maintaining filesystem consistency.
* Supporting storage operations.

### 🖆 Filesystem Architecture

A simplified filesystem architecture:

```mermaid
flowchart TD
    A["User Applications"]
    B["System Calls"]
    C["Virtual Filesystem Layer"]
    D["Filesystem Implementation"]
    E["Block I/O Layer"]
    F["Storage Device Driver"]
    G["Physical or Virtual Storage"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The exact architecture varies between operating systems, but applications generally interact with filesystem functionality through operating-system APIs rather than directly manipulating physical storage.

### 🖆 File and Directory Relationship

A directory organizes references to files and other directories.

```mermaid
flowchart TD
    A["Root Directory"]
    B["home"]
    C["etc"]
    D["var"]
    E["user"]
    F["Documents"]
    G["Projects"]
    H["report.txt"]
    I["application.conf"]

    A --> B
    A --> C
    A --> D
    B --> E
    E --> F
    E --> G
    F --> H
    C --> I
```

This is a conceptual directory hierarchy. Actual directory layouts differ between operating systems.

# 🗁 Filesystem Responsibilities

### 🖆 File Management

The filesystem provides operations for managing files and their contents.

Common operations include:

* Create.
* Open.
* Read.
* Write.
* Append.
* Rename.
* Copy.
* Move.
* Delete.
* Close.

### 🖆 Directory Management

Directories provide a logical structure for organizing files.

Common operations include:

* Create directories.
* Remove directories.
* List directory contents.
* Search directory entries.
* Rename directories.
* Traverse directory hierarchies.

### 🖆 Metadata Management

Filesystem metadata describes properties associated with files and directories.

Common metadata includes:

| Metadata | Description |
|---|---|
| Name | File or directory name |
| Type | Object classification |
| Size | Logical file size |
| Owner | Associated user |
| Group | Associated group |
| Permissions | Access-control information |
| Timestamps | Creation, modification, and access-related times |
| Identifier | Filesystem-specific object identifier |

Not every filesystem stores or exposes the same metadata fields.

### 🖆 Storage Allocation

The filesystem manages how file data occupies available storage.

It tracks allocated storage units and associates them with files.

Depending on the filesystem, allocation may involve blocks, extents, allocation tables, or other data structures.

### 🖆 Access Control

Filesystems provide mechanisms to control which users or processes can access stored data.

Common access-control mechanisms include:

* Ownership.
* User and group permissions.
* Access control lists.
* File attributes.
* Security policies.

# 🗁 Filesystem and Operating System Interaction

Applications usually access files through operating-system interfaces.

### 🖆 Basic File Access Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant OS as Operating System
    participant FS as Filesystem
    participant Storage as Storage Device

    App->>OS: Request file access
    OS->>FS: Resolve path and check access
    FS->>Storage: Read required data
    Storage-->>FS: Return data
    FS-->>OS: Return file contents
    OS-->>App: Provide requested data
```

The operating system may satisfy a read from memory caches without accessing the physical storage device.

### 🖆 System Calls

Applications use operating-system interfaces to request filesystem operations.

Examples of common POSIX-style operations include:

| Operation | Purpose |
|---|---|
| `open()` | Open a file |
| `read()` | Read file data |
| `write()` | Write file data |
| `close()` | Close a file descriptor |
| `stat()` | Retrieve file metadata |
| `mkdir()` | Create a directory |
| `unlink()` | Remove a directory entry |
| `rename()` | Rename or move a filesystem entry |

These interfaces are common in Unix-like systems. Windows provides its own filesystem APIs and system interfaces.

# 🗁 Filesystem Types and Platforms

Different operating systems support different filesystem formats.

### 🖆 Common Filesystem Examples

| Filesystem | Common Platform or Usage |
|---|---|
| ext4 | Linux |
| XFS | Linux |
| Btrfs | Linux |
| NTFS | Windows |
| FAT32 | Removable and cross-platform storage |
| exFAT | Removable and cross-platform storage |
| APFS | Apple operating systems |
| HFS+ | Older Apple storage systems |

Filesystem selection depends on operating-system compatibility, storage requirements, reliability, performance, and supported features.

# 🗁 Practical Learning Environment

### 🖆 Linux

Explore filesystem structure:

```bash
ls /
```

Inspect the current directory:

```bash
pwd
```

Display directory contents:

```bash
ls -la
```

Inspect filesystem capacity:

```bash
df -h
```

Inspect mounted filesystems:

```bash
findmnt
```

### 🖆 Windows

Display the current directory:

```powershell
Get-Location
```

List files and directories:

```powershell
Get-ChildItem
```

Inspect available drives:

```powershell
Get-PSDrive -PSProvider FileSystem
```

Inspect volume information:

```powershell
Get-Volume
```

### 🖆 macOS

Display the root directory:

```bash
ls /
```

Inspect the current directory:

```bash
pwd
```

List mounted filesystems:

```bash
df -h
```

Inspect mounted volumes:

```bash
diskutil list
```

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain filesystem concepts and architecture.
* Understand files and directory hierarchies.
* Distinguish absolute and relative paths.
* Identify common filesystem object types.
* Understand ownership and access permissions.
* Explain hard links and symbolic links.
* Understand mounting and mount points.
* Compare common filesystem formats.
* Inspect storage devices and capacity.
* Analyze basic filesystem performance characteristics.

# 🗁 Summary

Filesystems are a fundamental part of operating-system architecture.

They provide the structures and mechanisms required to organize data, manage storage, control access, and perform file operations.

This section progresses from basic file and directory concepts to filesystem types, storage management, and performance optimization.

Completing these topics provides a foundation for understanding how operating systems manage persistent data.
