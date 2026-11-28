# macOS Filesystem

The macOS filesystem organizes data into files, directories, volumes, and storage devices. It provides the structure through which the operating system, applications, and users store and access information.

macOS uses a Unix-style filesystem hierarchy and supports multiple filesystem formats. Modern macOS installations primarily use Apple File System (APFS).

Understanding the filesystem is important for:

* Managing files and directories.
* Understanding system storage.
* Configuring file permissions.
* Troubleshooting disk-related problems.
* Managing external storage devices.
* Developing and deploying applications.
* Understanding macOS system architecture.

# 🗁 Filesystem Architecture

macOS uses a hierarchical filesystem structure that begins at the root directory `/`.

Every file and directory exists within this hierarchy, although additional volumes can be mounted at different locations.

```text
/
├── Applications/
├── System/
├── Library/
├── Users/
│   ├── username/
│   │   ├── Desktop/
│   │   ├── Documents/
│   │   ├── Downloads/
│   │   ├── Movies/
│   │   ├── Music/
│   │   ├── Pictures/
│   │   └── Public/
├── Volumes/
├── private/
│   ├── etc/
│   ├── tmp/
│   └── var/
├── usr/
├── bin/
├── sbin/
└── dev/
```

This is a simplified representation. Some directories are symbolic links, firmlinks, or otherwise implemented through macOS-specific filesystem mechanisms.

# 🗁 Root Directory

The root directory `/` is the starting point of the macOS filesystem hierarchy.

All mounted filesystems and directories are accessible through the filesystem namespace.

Inspect the root directory:

```bash
ls -lah /
```

Display the current filesystem path:

```bash
pwd
```

Display filesystem mount information:

```bash
mount
```

# 🗁 Important Filesystem Directories

| Directory | Purpose |
|---|---|
| `/Applications` | Installed graphical applications |
| `/System` | macOS system components |
| `/Library` | System-wide resources and application support |
| `/Users` | User home directories |
| `/Volumes` | Mounted volumes |
| `/private` | Private system data and configuration |
| `/usr` | Unix utilities, libraries, and resources |
| `/bin` | Essential command-line utilities |
| `/sbin` | System administration utilities |
| `/dev` | Device interfaces |
| `/tmp` | Temporary-file location, commonly linked to private temporary storage |
| `/var` | Variable system data, commonly linked to private data |

The exact contents and implementation of these directories depend on the macOS version.

# 🗁 User Home Directory

Each local user generally has a home directory under `/Users`.

Example:

```text
/Users/username/
├── Desktop/
├── Documents/
├── Downloads/
├── Movies/
├── Music/
├── Pictures/
├── Public/
└── Library/
```

The home directory stores personal files, application data, user preferences, and other user-specific resources.

Display the current user's home directory:

```bash
echo "$HOME"
```

Navigate to the home directory:

```bash
cd ~
```

List its contents:

```bash
ls -lah ~
```

# 🗁 System and User Library Directories

macOS has multiple Library directories with different responsibilities.

| Directory | Scope |
|---|---|
| `/System/Library` | Apple-provided operating-system resources |
| `/Library` | System-wide application support and resources |
| `~/Library` | Current user's application support and preferences |

Examples of user-specific data include:

```text
~/Library/
├── Application Support/
├── Caches/
├── Preferences/
├── Containers/
├── Logs/
└── LaunchAgents/
```

Applications commonly store configuration, cached data, databases, and support files in these locations.

# 🗁 Files and Directories

A file stores information such as documents, source code, images, and application data.

A directory organizes files and other directories.

Create a directory:

```bash
mkdir projects
```

Create nested directories:

```bash
mkdir -p projects/web/frontend
```

Create a file:

```bash
touch projects/notes.txt
```

List directory contents:

```bash
ls -lah projects
```

Display file information:

```bash
file projects/notes.txt
```

# 🗁 Absolute and Relative Paths

macOS supports absolute and relative filesystem paths.

**Absolute Path**

An absolute path begins at the filesystem root.

Example:

```text
/Users/username/Documents/project
```

**Relative Path**

A relative path is interpreted from the current working directory.

Example:

```text
Documents/project
```

Common path symbols:

| Symbol | Meaning |
|---|---|
| `/` | Filesystem root or path separator |
| `~` | Current user's home directory |
| `.` | Current directory |
| `..` | Parent directory |

Examples:

```bash
cd /
cd ~
cd ..
cd ./Documents
```

# 🗁 Hidden Files and Directories

On macOS, filenames beginning with a period are hidden by convention.

Examples:

```text
.zshrc
.zprofile
.gitconfig
.ssh/
```

List hidden files:

```bash
ls -la
```

Find hidden entries in the home directory:

```bash
find ~ -maxdepth 1 -name ".*" -print
```

In Finder, hidden files can be toggled using:

```text
Command + Shift + .
```

This shortcut toggles the visibility of hidden files in Finder.

# 🗁 Filesystem Case Sensitivity

APFS supports both case-sensitive and case-insensitive volume formats.

On a case-insensitive filesystem, filenames that differ only by letter case are generally treated as equivalent.

For example:

```text
Document.txt
document.txt
```

On a case-sensitive filesystem, these can be distinct filenames.

Case sensitivity is important when developing software that must behave consistently across macOS, Linux, and other environments.

Inspect filesystem information:

```bash
diskutil info /
```

Look for the filesystem personality and related volume details.

# 🗁 Filesystem Permissions and Ownership

macOS uses Unix-style ownership and permission models.

Each filesystem object has:

* An owner.
* A group.
* Permission bits for the owner, group, and others.

Display permissions:

```bash
ls -l
```

Example:

```text
-rw-r--r--  1 user  staff  1024 Nov 28 10:00 notes.txt
```

The permission string describes the object's type and access permissions.

Change permissions:

```bash
chmod 644 notes.txt
```

Change ownership:

```bash
sudo chown user:staff notes.txt
```

macOS also supports additional access-control mechanisms, including ACLs and privacy-based access restrictions.

# 🗁 Filesystem Metadata

Filesystem metadata describes properties of files and directories.

Common metadata includes:

* Filename.
* File type.
* File size.
* Owner.
* Group.
* Permissions.
* Creation time, where supported.
* Modification time.
* Access time, where available.
* File identifiers.

Inspect file metadata:

```bash
stat notes.txt
```

Display file type:

```bash
file notes.txt
```

Display detailed directory information:

```bash
ls -leO@ notes.txt
```

The `-e`, `-O`, and `-@` options display additional ACL, file-flag, and extended-attribute information.

# 🗁 Symbolic Links

A symbolic link is a filesystem object that points to another path.

Create a symbolic link:

```bash
ln -s /Users/username/Documents ~/DocumentsLink
```

Inspect the link:

```bash
ls -l ~/DocumentsLink
```

Display the link target:

```bash
readlink ~/DocumentsLink
```

Symbolic links are commonly used for:

* Directory shortcuts.
* Application configuration.
* Development environments.
* Shared resources.
* Compatibility paths.

# 🗁 Hard Links

A hard link is another directory entry referencing the same underlying filesystem object.

Create a hard link:

```bash
ln original.txt hardlink.txt
```

Inspect inode information:

```bash
ls -li original.txt hardlink.txt
```

Both directory entries refer to the same underlying file object.

Hard links have restrictions. They generally cannot cross filesystem boundaries, and creating hard links to directories is restricted for ordinary users.

# 🗁 Extended Attributes

Extended attributes store additional metadata associated with filesystem objects.

macOS uses extended attributes for information such as quarantine metadata and other application or system data.

Display extended attributes:

```bash
xattr notes.txt
```

Display an attribute's value:

```bash
xattr -p com.apple.quarantine downloaded-app
```

Remove a specific attribute:

```bash
xattr -d com.apple.quarantine downloaded-app
```

Extended attributes should be modified only when their purpose and consequences are understood.

# 🗁 File Flags

macOS supports filesystem flags that control certain file operations.

Display file flags:

```bash
ls -lO notes.txt
```

Some commonly encountered flags include:

| Flag | Meaning |
|---|---|
| `uchg` | User immutable |
| `schg` | System immutable |
| `uappnd` | User append-only |
| `sappnd` | System append-only |

Inspect supported flag operations:

```bash
chflags
```

Changing certain flags requires elevated privileges or special system configurations.

# 🗁 Mounted Filesystems

A mounted filesystem is made accessible through a directory called a mount point.

macOS mounts internal and external storage volumes into its filesystem namespace.

Common mount locations include:

```text
/
├── System/
├── Users/
└── Volumes/
    ├── ExternalDrive/
    └── BackupDrive/
```

Display mounted filesystems:

```bash
mount
```

Display disk usage:

```bash
df -h
```

List storage devices:

```bash
diskutil list
```

# 🗁 Filesystem and Storage Utilities

macOS provides several command-line utilities for filesystem administration.

| Command | Purpose |
|---|---|
| `diskutil` | Manage disks, partitions, and volumes |
| `mount` | Display or manage mounted filesystems |
| `umount` | Unmount a filesystem |
| `df` | Display filesystem space usage |
| `du` | Display directory and file space usage |
| `stat` | Display file metadata |
| `ls` | List directory contents |
| `find` | Search for filesystem objects |
| `fsck` | Check and repair supported filesystems |
| `diskutil verifyVolume` | Verify a volume |
| `diskutil repairVolume` | Repair a volume when supported |

# 🗁 Inspecting Filesystem Usage

Display available storage:

```bash
df -h
```

Display the size of a directory:

```bash
du -sh ~/Documents
```

Display sizes of immediate subdirectories:

```bash
du -sh ~/Documents/*
```

Find large files:

```bash
find ~/Downloads -type f -size +100M -print
```

These commands are useful for identifying storage usage and locating large files.

# 🗁 macOS Filesystem Protection

Modern macOS includes several mechanisms that protect system files and user data.

**System Integrity Protection**

System Integrity Protection restricts modification of protected system locations and critical operating-system resources.

**Signed System Volume**

Supported macOS installations use a cryptographically sealed system volume to help ensure the integrity of operating-system content.

**Read-Only System Volume**

The system volume is mounted read-only during normal operation on supported modern installations.

**Data Volume**

Writable system and user data is stored on the Data volume.

**Privacy Controls**

Transparency, Consent, and Control (TCC) manages application access to protected user information and resources.

These mechanisms work together with filesystem permissions and other security controls.

# 🗁 APFS Overview

Apple File System (APFS) is Apple's modern filesystem.

It was introduced with macOS High Sierra and became the default filesystem for modern macOS installations.

APFS is designed for modern storage technologies, including solid-state drives.

Its major features include:

* Copy-on-write metadata.
* Snapshots.
* Cloning.
* Space sharing.
* Encryption.
* Crash protection.
* Efficient metadata operations.

Detailed APFS concepts and administration are covered in the next document.

# 🗁 Practical Exercises

**Exercise: Explore the Root Filesystem**

Run:

```bash
ls -lah /
```

Identify important system directories and describe their purposes.

**Exercise: Explore the Home Directory**

Run:

```bash
echo "$HOME"
ls -lah ~
```

Identify common user directories and hidden configuration files.

**Exercise: Inspect File Metadata**

Create a test file:

```bash
touch filesystem-lab.txt
```

Inspect its metadata:

```bash
stat filesystem-lab.txt
```

Inspect its file type:

```bash
file filesystem-lab.txt
```

**Exercise: Practice Symbolic Links**

Create a directory and a symbolic link:

```bash
mkdir filesystem-lab
ln -s filesystem-lab filesystem-link
```

Inspect the link:

```bash
ls -l filesystem-link
readlink filesystem-link
```

**Exercise: Inspect Mounted Volumes**

Run:

```bash
diskutil list
mount
df -h
```

Identify internal storage, mounted volumes, filesystem types, and available space.

**Exercise: Inspect Extended Attributes**

Create a test file:

```bash
touch attributes-lab.txt
```

Inspect its extended attributes:

```bash
xattr attributes-lab.txt
```

**Exercise: Explore File Permissions**

Run:

```bash
touch permissions-lab.txt
chmod 640 permissions-lab.txt
ls -l permissions-lab.txt
```

Explain which users can read and modify the file.

# 🗁 Key Takeaways

* macOS uses a Unix-style hierarchical filesystem.
* The root directory `/` is the starting point of the filesystem hierarchy.
* User home directories are generally stored under `/Users`.
* System-wide and user-specific application resources are stored in different Library directories.
* Modern macOS primarily uses APFS.
* APFS supports snapshots, cloning, encryption, and space sharing.
* Filesystem objects contain metadata, ownership, and permissions.
* macOS supports symbolic links, hard links, extended attributes, and file flags.
* Mounted volumes are accessible through mount points.
* Modern macOS protects operating-system files through mechanisms such as System Integrity Protection and Signed System Volume.

# 🗁 Further Reading

* [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
* [Apple File System Reference](https://developer.apple.com/support/downloads/Apple-File-System-Reference.pdf)
* [Apple Disk Utility User Guide](https://support.apple.com/guide/disk-utility/welcome/mac)
* [macOS Manual Pages](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/)
* [Apple Open Source](https://opensource.apple.com/)
