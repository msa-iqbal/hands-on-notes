# Android Filesystem

The Android filesystem is the storage organization used by the Android operating system to manage system files, application data, configuration files, temporary files, and user content.

Android is built on the Linux kernel and uses Linux filesystem concepts, including directories, files, permissions, ownership, mount points, and storage devices.

However, Android introduces additional storage and security mechanisms to support application isolation, user privacy, and mobile device management.

Understanding the Android filesystem is essential for application development, system administration, debugging, security analysis, and device troubleshooting.

# 🗁 Android Filesystem Architecture

Android uses a layered storage architecture.

The Linux kernel provides filesystem and block-device support, while Android system components manage storage access, permissions, application isolation, and user-facing storage APIs.

### 🖆 Filesystem architecture

```mermaid
flowchart TD
    A[Android Applications] --> B[Android Storage APIs]
    B --> C[Android Framework]
    C --> D[Linux Kernel]
    D --> E[VFS]
    E --> F[Filesystem Drivers]
    F --> G[Physical or Virtual Storage]
```

### 🖆 Main filesystem responsibilities

* Organizing files and directories.
* Managing file ownership and permissions.
* Supporting application-private storage.
* Providing shared storage access.
* Managing system partitions.
* Supporting removable storage.
* Protecting application data.
* Mounting and managing storage volumes.

# 🗁 Linux Filesystem Foundation

Android inherits many filesystem concepts from Linux.

Important concepts include:

* Root directory.
* Directory hierarchy.
* File descriptors.
* File ownership.
* Unix permissions.
* Mount points.
* Filesystem drivers.
* Symbolic links.
* Device files.

### 🖆 Root directory

The root directory is represented by `/`.

All directories and files belong to the filesystem hierarchy.

A simplified Android directory structure looks like this:

```text
/
├── acct/
├── apex/
├── bin/
├── bugreports/
├── cache/
├── config/
├── d/
├── data/
├── debug_ramdisk/
├── dev/
├── etc/
├── metadata/
├── mnt/
├── odm/
├── oem/
├── proc/
├── product/
├── sdcard/
├── storage/
├── sys/
├── system/
├── system_ext/
└── vendor/
```

The exact directories and mount layout vary by Android version, device manufacturer, partition configuration, and runtime environment.

### 🖆 Filesystem hierarchy

```mermaid
flowchart TD
    A["/"] --> B["/system"]
    A --> C["/data"]
    A --> D["/vendor"]
    A --> E["/dev"]
    A --> F["/proc"]
    A --> G["/sys"]
    A --> H["/storage"]
    A --> I["/apex"]
    C --> J["/data/user"]
    C --> K["/data/app"]
    C --> L["/data/system"]
    H --> M["/storage/emulated"]
    H --> N["Removable Volumes"]
```

# 🗁 Important Android Directories

Android uses several important directories for system operation and application storage.

### 🖆 `/system`

Contains core Android operating system components.

Common contents include:

* Framework files.
* System libraries.
* System applications.
* Runtime components.
* System configuration files.

The system partition is generally protected from ordinary application modification.

### 🖆 `/data`

Contains writable data used by Android and installed applications.

Common contents include:

* Application-private data.
* Installed application packages.
* Application databases.
* Application preferences.
* System-managed data.
* User-specific application information.

Important subdirectories include:

| Directory | Purpose |
|---|---|
| `/data/app` | Installed application packages |
| `/data/user` | User-specific application data |
| `/data/user_de` | Device-encrypted application data |
| `/data/system` | System-managed configuration and state |
| `/data/local/tmp` | Temporary files commonly used during development and debugging |

Actual contents and accessibility depend on Android version, device configuration, and permissions.

### 🖆 `/vendor`

Contains hardware-specific components supplied by the device manufacturer or hardware vendors.

Examples include:

* Hardware abstraction implementations.
* Vendor libraries.
* Hardware-specific configuration.
* Vendor services.

### 🖆 `/product`

Contains product-specific Android components and configuration.

### 🖆 `/system_ext`

Contains system extensions and components associated with the system image.

### 🖆 `/dev`

Contains device nodes representing hardware devices and kernel interfaces.

Examples include:

* Block devices.
* Character devices.
* Input devices.
* Other kernel-exposed device interfaces.

### 🖆 `/proc`

Provides a virtual filesystem exposing process and kernel information.

Examples include:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/uptime
```

### 🖆 `/sys`

Provides a virtual filesystem exposing kernel and device information through sysfs.

It is commonly used to inspect device and kernel attributes.

### 🖆 `/storage`

Contains storage-related mount points and user-accessible storage locations.

### 🖆 `/apex`

Contains mounted Android Runtime and system component packages managed through the Android Pony EXpress (APEX) mechanism.

# 🗁 Android System Partitions

Modern Android devices commonly use multiple partitions to separate operating system components and writable data.

The exact partition layout varies by device and Android release.

### 🖆 Common partitions

| Partition | Responsibility |
|---|---|
| `boot` | Kernel and boot-related image components |
| `init_boot` | Generic ramdisk components on supported devices |
| `vendor_boot` | Vendor-specific boot components |
| `system` | Core Android system components |
| `vendor` | Hardware-specific vendor components |
| `product` | Product-specific components |
| `system_ext` | System extensions |
| `odm` | Original device manufacturer components |
| `userdata` | User and application data |
| `metadata` | Storage and encryption-related metadata |
| `vbmeta` | Verified Boot metadata |

Not every device uses every partition.

### 🖆 Partition architecture

```mermaid
flowchart TD
    A[Android Device Storage] --> B[Boot Partitions]
    A --> C[System Partitions]
    A --> D[User Data Partitions]

    B --> E[boot]
    B --> F[vendor_boot]
    B --> G[init_boot]

    C --> H[system]
    C --> I[vendor]
    C --> J[product]
    C --> K[system_ext]
    C --> L[odm]

    D --> M[userdata]
    D --> N[metadata]
```

### 🖆 Dynamic partitions

Modern Android devices may use dynamic partitions.

Dynamic partitions allow logical partitions to be managed within a shared physical partition group.

This provides flexibility when allocating storage space among system-related partitions.

### 🖆 Logical partition concept

```mermaid
flowchart TD
    A[Physical Super Partition] --> B[Logical Partitions]
    B --> C[system]
    B --> D[vendor]
    B --> E[product]
    B --> F[system_ext]
```

Dynamic partition support depends on device configuration and Android release.

# 🗁 Filesystem Types Used by Android

Android supports multiple filesystem types depending on the storage device and purpose.

### 🖆 ext4

ext4 is a widely used Linux filesystem.

Characteristics include:

* Journaling.
* File and directory permissions.
* Extent-based allocation.
* Large filesystem support.
* Mature Linux kernel integration.

It has historically been used for Android system and userdata partitions.

### 🖆 F2FS

F2FS stands for Flash-Friendly File System.

It was designed for NAND flash-based storage.

Characteristics include:

* Log-structured design.
* Flash-storage-oriented allocation.
* Support for modern storage devices.
* Filesystem optimizations for flash media.

Some Android devices use F2FS for userdata.

### 🖆 EROFS

EROFS stands for Enhanced Read-Only File System.

It is designed for read-only filesystem workloads.

Android uses EROFS on supported devices for system-related images and partitions.

Characteristics include:

* Read-only operation.
* Compression support.
* Storage efficiency.
* Performance-oriented design.

### 🖆 Filesystem comparison

| Filesystem | Main characteristics | Typical Android use |
|---|---|---|
| ext4 | Journaling and general-purpose storage | System and userdata on supported devices |
| F2FS | Flash-storage-oriented design | Userdata on supported devices |
| EROFS | Read-only and compression-oriented | System images on supported devices |

# 🗁 Mount Points

A mount point is a directory where a filesystem or storage volume becomes accessible within the directory hierarchy.

Android mounts its system and data filesystems during the boot process.

### 🖆 Mounting concept

```mermaid
flowchart TD
    A[Storage Device or Image] --> B[Filesystem]
    B --> C[Mount Operation]
    C --> D[Mount Point]
    D --> E[Accessible Directory Tree]
```

### 🖆 Inspect mounted filesystems

Using ADB:

```bash
adb shell mount
```

A more structured view is available through:

```bash
adb shell cat /proc/mounts
```

On supported Android versions:

```bash
adb shell df -h
```

These commands help inspect mounted filesystems, mount options, and available storage capacity.

# 🗁 Android Application Filesystem Isolation

Android uses application sandboxing to isolate application data.

Each application normally runs under a unique Linux UID.

This helps prevent applications from directly accessing each other's private files.

### 🖆 Application isolation

```mermaid
flowchart TD
    A[Android Linux Kernel] --> B[Application UID 10101]
    A --> C[Application UID 10102]
    A --> D[Application UID 10103]

    B --> E[Private Application A Data]
    C --> F[Private Application B Data]
    D --> G[Private Application C Data]

    E -.->|Blocked by access controls| F
    F -.->|Blocked by access controls| G
```

### 🖆 Private application directories

An application commonly receives a private data directory such as:

```text
/data/user/0/com.example.app/
```

The directory may contain:

```text
/data/user/0/com.example.app/
├── cache/
├── code_cache/
├── databases/
├── files/
├── no_backup/
└── shared_prefs/
```

These directories are managed by Android.

Ordinary applications cannot directly browse another application's private data directory.

### 🖆 Application data directory responsibilities

| Directory | Purpose |
|---|---|
| `cache/` | Temporary application files |
| `code_cache/` | Application-generated code cache |
| `databases/` | SQLite databases |
| `files/` | Persistent application files |
| `no_backup/` | Files excluded from standard application backup |
| `shared_prefs/` | SharedPreferences storage |

# 🗁 Internal and External Storage

Android provides different storage locations for application data and user-accessible content.

### 🖆 Internal storage

Internal application storage is private to the application by default.

It is appropriate for:

* Application configuration.
* Private databases.
* Authentication-related application state.
* Private documents.
* Internal caches.

Applications can use APIs such as:

```kotlin
val file = File(filesDir, "example.txt")

file.writeText("Android internal storage")
```

The `filesDir` property points to the application's internal files directory.

### 🖆 App-specific external storage

Android also provides app-specific directories on external storage volumes.

Example:

```kotlin
val file = File(
    getExternalFilesDir(null),
    "example.txt"
)
```

This storage is intended for files associated with the application.

Its availability depends on the external storage volume.

### 🖆 Shared storage

Shared storage is intended for user-accessible content such as:

* Images.
* Videos.
* Audio.
* Documents.
* Downloads.

Modern Android applications generally use MediaStore and the Storage Access Framework to access shared content.

# 🗁 Storage Access and Scoped Storage

Android introduced scoped storage to provide more controlled access to shared storage.

Scoped storage limits unrestricted access to shared storage and encourages applications to use system-managed storage APIs.

### 🖆 Storage access model

```mermaid
flowchart TD
    A[Android Application] --> B{Storage Requirement}
    B -->|Private Data| C[Internal Storage]
    B -->|App-Specific Files| D[App-Specific External Storage]
    B -->|Media Content| E[MediaStore]
    B -->|User-Selected Documents| F[Storage Access Framework]
    C --> G[Application Storage]
    D --> G
    E --> H[Shared Media]
    F --> I[Selected Documents]
```

### 🖆 MediaStore

MediaStore provides structured access to shared media content.

It supports media categories such as:

* Images.
* Video.
* Audio.

### 🖆 Storage Access Framework

The Storage Access Framework allows users to select files and directories through system-provided interfaces.

Applications receive access to the selected content through content URIs and URI permissions.

# 🗁 Android Filesystem Security

Android protects filesystem resources through multiple security mechanisms.

Important mechanisms include:

* Linux UID and GID isolation.
* Unix filesystem permissions.
* SELinux mandatory access control.
* Application sandboxing.
* File-based encryption.
* Scoped storage.
* Storage access permissions.
* Verified Boot.

### 🖆 Security architecture

```mermaid
flowchart TD
    A[Application File Access] --> B[Linux UID and GID]
    B --> C[Unix Permissions]
    C --> D[SELinux Policy]
    D --> E[Android Storage Rules]
    E --> F{Access Allowed?}
    F -->|Yes| G[Filesystem Operation]
    F -->|No| H[Access Denied]
```

Access decisions may involve multiple security layers. Passing one permission check does not necessarily guarantee access.

# 🗁 Inspecting the Android Filesystem with ADB

ADB provides shell access to Android devices for development and debugging.

The available filesystem access depends on device configuration, application permissions, and shell privileges.

### 🖆 Open an Android shell

```bash
adb shell
```

### 🖆 Display the current directory

```bash
pwd
```

### 🖆 List root directories

```bash
ls -la /
```

### 🖆 Inspect system directories

```bash
ls -la /system
```

### 🖆 Inspect application storage

```bash
ls -la /storage
```

### 🖆 Inspect mounted filesystems

```bash
mount
```

### 🖆 Check storage usage

```bash
df -h
```

### 🖆 Inspect filesystem permissions

```bash
ls -l /data
```

Access to protected directories such as `/data/user/0` is normally restricted for the shell user on production devices.

# 🗁 Android Filesystem and Root Access

Root access provides elevated privileges within the Android operating environment.

A rooted device may allow an administrator to inspect or modify protected filesystem locations that are normally inaccessible.

However, root access does not automatically bypass every security mechanism.

SELinux policies, verified boot state, filesystem encryption, and other protections can continue to restrict operations.

### 🖆 Root and non-root access

| Operation | Ordinary application or shell | Root-capable environment |
|---|---|---|
| Inspect public storage | Usually allowed within applicable rules | Allowed |
| Access own private data | Allowed | Allowed |
| Access another application's private data | Restricted | May be possible |
| Modify protected system files | Restricted | Depends on device and verified boot configuration |
| Inspect kernel interfaces | Limited | Broader access |
| Modify system configuration | Restricted | Depends on device configuration |

# 🗁 Practical Exercises

### 🖆 Exercise: Explore Android root directories

1. Connect an Android device or emulator.
2. Enable USB debugging.
3. Open an ADB shell.
4. List the root directory.
5. Inspect `/system`, `/data`, `/storage`, and `/vendor`.
6. Compare directory permissions.

```bash
adb shell
pwd
ls -la /
ls -la /system
ls -la /storage
ls -la /vendor
```

### 🖆 Exercise: Inspect mounted filesystems

1. Connect to the Android device.
2. Display mounted filesystems.
3. Identify the userdata mount.
4. Inspect filesystem types and mount options.
5. Check available storage capacity.

```bash
adb shell cat /proc/mounts
adb shell df -h
```

### 🖆 Exercise: Inspect application storage

1. Create a simple Android application.
2. Write a file into `filesDir`.
3. Read the file from the application.
4. Inspect the application storage path.
5. Observe how application data is isolated.

```kotlin
val file = File(filesDir, "filesystem-test.txt")

file.writeText("Testing Android application storage")

val content = file.readText()
```

### 🖆 Exercise: Inspect filesystem permissions

1. Open an ADB shell.
2. Inspect accessible directories.
3. Examine ownership and permission information.
4. Compare application-owned and system-owned directories.
5. Observe access-denied behavior for protected locations.

```bash
adb shell ls -ld /system
adb shell ls -ld /data
adb shell ls -ld /storage
```

# 🗁 Key Takeaways

* Android filesystem architecture is built on Linux filesystem concepts.
* The root directory `/` contains the Android directory hierarchy.
* `/system` contains core operating system components.
* `/data` contains writable application and system data.
* `/vendor` contains hardware-specific components.
* Android uses partitions to separate system and user data.
* ext4, F2FS, and EROFS are important Android filesystem technologies.
* Mount points connect storage filesystems to the directory hierarchy.
* Application sandboxing isolates private application data.
* Internal storage, app-specific external storage, and shared storage serve different purposes.
* Scoped storage controls access to shared user content.
* ADB provides useful tools for filesystem inspection and troubleshooting.

# 🗁 Knowledge Check

1. What is the root directory of the Android filesystem?
2. What is the purpose of `/system`?
3. What kind of data is stored under `/data`?
4. What is the responsibility of the `/vendor` partition?
5. What is the difference between ext4 and F2FS?
6. What is EROFS designed for?
7. What is a mount point?
8. How does Android isolate application-private data?
9. What is the difference between internal storage and shared storage?
10. What is scoped storage?
11. What is the purpose of MediaStore?
12. Which ADB commands can inspect mounted filesystems and storage capacity?

**You are ready to move on when:** you can navigate the Android filesystem, explain the responsibilities of its major directories and partitions, distinguish application-private storage from shared storage, and inspect filesystem information using ADB.
