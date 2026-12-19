# Filesystem Links

Filesystem links provide alternative ways to reference files and directories without requiring users or applications to access an object through only its original name or location.

Links are important for filesystem organization, software deployment, shared resources, compatibility, storage management, and system administration.

Unix-like operating systems primarily provide two traditional link types:

* Hard links.
* Symbolic links.

Windows also supports symbolic links, junctions, and other filesystem reparse-point mechanisms.

# 🗁 Link Fundamentals

### 🖆 What Is a Filesystem Link?

A filesystem link is an additional reference to a filesystem object or another filesystem path.

For example, a file can be accessible through multiple names:

```text
documents/
├── report.txt
└── latest-report
```

The relationship between these names depends on the type of link.

A hard link references the same underlying filesystem object, while a symbolic link references a target path.

### 🖆 Why Filesystem Links Are Used

Common use cases include:

* Providing multiple names for the same file.
* Creating convenient directory references.
* Sharing files between applications.
* Maintaining compatibility with older directory structures.
* Managing software versions.
* Organizing deployment directories.
* Avoiding unnecessary duplication of file contents.
* Redirecting applications to updated resources.

### 🖆 Types of Filesystem Links

| Link type | Description |
|---|---|
| Hard link | Another directory entry referencing the same underlying filesystem object |
| Symbolic link | A filesystem object containing a reference to another path |
| Windows junction | A directory redirection mechanism implemented using a reparse point |
| Windows hard link | Another name referencing the same file data on a supported volume |

# 🗁 Hard Links

### 🖆 What Is a Hard Link?

A hard link is another directory entry referencing the same underlying filesystem object.

On traditional Unix-like filesystems, multiple directory entries can reference the same inode.

Example:

```text
documents/
├── report.txt
└── report-copy.txt
```

Both names reference the same underlying file object.

Neither name is inherently the original. They are directory entries pointing to the same inode.

### 🖆 How Hard Links Work

A simplified filesystem relationship:

```mermaid
flowchart TD
    A["Directory Entry: report.txt"] --> C["Inode"]
    B["Directory Entry: report-copy.txt"] --> C
    C --> D["File Data Blocks"]
```

Both directory entries resolve to the same inode, which identifies the file's metadata and data-block references.

### 🖆 Inode and Link Count

An inode is a filesystem data structure containing metadata about a filesystem object.

On traditional Unix filesystems, inode information includes:

* File type.
* Permissions.
* Owner and group IDs.
* File size.
* Timestamps.
* Link count.
* References to file data blocks.

The link count tracks the number of hard links referencing the inode.

Inspect inode information:

```bash
ls -li report.txt report-copy.txt
```

Inspect link count:

```bash
stat report.txt
```

### 🖆 Creating a Hard Link

Use the `ln` command without the symbolic-link option.

```bash
ln report.txt report-copy.txt
```

The command creates another directory entry for the same file object.

Inspect both names:

```bash
ls -li report.txt report-copy.txt
```

On a filesystem supporting traditional hard links, both names should display the same inode number.

### 🖆 Modifying a Hard-Linked File

Suppose both names reference the same inode:

```text
report.txt       ─┐
                 ├── Same inode
report-copy.txt  ─┘
```

Modify the file through one name:

```bash
echo "Updated content" >> report.txt
```

Read it through the other name:

```bash
cat report-copy.txt
```

The updated content is visible because both names reference the same underlying file.

### 🖆 Removing a Hard Link

Remove one directory entry:

```bash
rm report.txt
```

The other name remains:

```bash
cat report-copy.txt
```

The file's data remains accessible because another hard link still references the inode.

The filesystem can reclaim the underlying data when the link count reaches zero and no process still holds an open reference to the file.

### 🖆 Hard Link Limitations

Traditional hard links have several restrictions:

* They generally cannot cross filesystem boundaries.
* Creating hard links to directories is normally prohibited for ordinary users.
* They reference the same underlying object rather than another path.
* They do not provide a separate target path that can become dangling.
* Their behavior depends on filesystem and operating-system support.

# 🗁 Symbolic Links

### 🖆 What Is a Symbolic Link?

A symbolic link, also called a symlink, is a filesystem object containing a reference to another path.

When an application accesses the symbolic link, the filesystem path-resolution mechanism normally follows its target.

Example:

```text
documents/
├── report.txt
└── latest-report -> report.txt
```

The `latest-report` entry points to `report.txt`.

### 🖆 How Symbolic Links Work

A simplified symbolic-link relationship:

```mermaid
flowchart TD
    A["Directory Entry: latest-report"] --> B["Symbolic Link Object"]
    B --> C["Stored Target Path: report.txt"]
    C --> D["Target File"]
    D --> E["File Data"]
```

Unlike a traditional hard link, the symbolic link has its own filesystem object and stores a target path.

### 🖆 Creating a Symbolic Link

Use the `ln -s` command.

```bash
ln -s report.txt latest-report
```

Create a link to a directory:

```bash
ln -s /var/log application-logs
```

### 🖆 Inspecting Symbolic Links

Display directory entries:

```bash
ls -l
```

Example:

```text
lrwxrwxrwx 1 user user 10 Nov 29 10:30 latest-report -> report.txt
```

The first character `l` identifies a symbolic link.

Display the stored target:

```bash
readlink latest-report
```

Display the resolved target:

```bash
readlink -f latest-report
```

The `-f` option resolves the path to an absolute representation when possible.

### 🖆 Accessing a Symbolic Link

Read the target through the link:

```bash
cat latest-report
```

Modify the target through the link:

```bash
echo "New content" >> latest-report
```

For a normal symbolic link to a regular file, these operations access the target file.

### 🖆 Relative Symbolic Links

A symbolic link can store a relative target path.

Example:

```bash
ln -s ../shared/config.json application-config
```

The relative target is interpreted from the directory containing the symbolic link.

Directory structure:

```text
project/
├── shared/
│   └── config.json
└── application/
    └── application-config -> ../shared/config.json
```

Relative symbolic links are useful when an entire directory structure may be moved while preserving its internal relationships.

### 🖆 Absolute Symbolic Links

A symbolic link can also store an absolute target path.

```bash
ln -s /etc/hostname system-hostname
```

Absolute symbolic links point to a specific path in the filesystem namespace.

They may stop working if the target is moved or if the expected filesystem structure changes.

### 🖆 Dangling Symbolic Links

A dangling symbolic link references a target that does not exist or cannot currently be resolved.

Example:

```bash
ln -s missing.txt broken-link
```

Inspect:

```bash
ls -l broken-link
```

Attempting to read it:

```bash
cat broken-link
```

Normally produces a missing-target error.

The symbolic-link object itself still exists.

### 🖆 Removing a Symbolic Link

Remove the link:

```bash
rm latest-report
```

This removes the symbolic-link object, not its target.

For a symbolic link to a directory, use the same approach:

```bash
rm application-logs
```

Do not use recursive deletion options unless the intention is to remove the actual directory contents.

# 🗁 Hard Links vs Symbolic Links

### 🖆 Technical Comparison

| Feature | Hard link | Symbolic link |
|---|---|---|
| References | Same underlying filesystem object | Another path |
| Own inode | No separate inode for the link name | Has its own filesystem object |
| Stores target path | No | Yes |
| Cross-filesystem support | Generally no | Yes |
| Can reference directories | Normally restricted on Unix-like systems | Yes |
| Can become dangling | No, while a valid hard link remains | Yes |
| Target removal | Other hard links remain accessible | Link may become dangling |
| Link permissions | Same underlying object permissions | Link permissions usually do not control target access |
| Storage overhead | Additional directory entry | Link object and stored target path |

### 🖆 Choosing the Correct Link

Use a hard link when:

* Multiple names should refer to the same file object.
* The names must remain valid independently of the removal of another name.
* The target and new link are on a compatible filesystem.

Use a symbolic link when:

* A file or directory needs an alternate path.
* The target may be on another filesystem.
* A reference to a directory is needed.
* A deployment or compatibility path must redirect to another location.
* The target may change independently of the link.

# 🗁 Symbolic Link Resolution

### 🖆 Path Resolution Through Links

When a process accesses a symbolic link, the operating system resolves the stored target path.

For example:

```text
/home/user/current -> /home/user/releases/v2
```

Accessing:

```text
/home/user/current/config.json
```

Normally resolves to:

```text
/home/user/releases/v2/config.json
```

### 🖆 Multiple Symbolic Links

Symbolic links can point to other symbolic links.

Example:

```text
current -> stable
stable -> releases/v2
releases/v2 -> application
```

The path-resolution process follows the chain until it reaches the final target or encounters an error.

### 🖆 Symbolic Link Loops

A symbolic-link loop occurs when links eventually refer back to one another.

Example:

```text
link-a -> link-b
link-b -> link-a
```

Attempting to resolve the chain can produce a too-many-levels-of-symbolic-links error.

Inspect the links:

```bash
ls -l link-a link-b
readlink link-a
readlink link-b
```

### 🖆 Link Resolution Limits

Operating systems impose limits on symbolic-link resolution to prevent infinite loops.

On Linux, the kernel limits the number of symbolic links followed during a single path resolution.

Applications should handle link-resolution errors rather than assuming every link points to a valid target.

# 🗁 Symbolic Links on Windows

### 🖆 Windows Symbolic Links

Windows supports symbolic links for files and directories.

They are implemented through filesystem reparse-point mechanisms.

Create a file symbolic link using Command Prompt:

```cmd
mklink latest-report.txt report.txt
```

Create a directory symbolic link:

```cmd
mklink /D application-logs C:\Logs
```

### 🖆 Creating Symbolic Links with PowerShell

Create a file symbolic link:

```powershell
New-Item -ItemType SymbolicLink `
  -Path latest-report.txt `
  -Target report.txt
```

Create a directory symbolic link:

```powershell
New-Item -ItemType SymbolicLink `
  -Path application-logs `
  -Target C:\Logs
```

### 🖆 Windows Symbolic Link Privileges

Creating symbolic links may require elevated privileges or an appropriate system configuration.

Windows Developer Mode can enable symbolic-link creation for supported applications without the traditional administrator requirement.

### 🖆 Inspecting Windows Symbolic Links

PowerShell:

```powershell
Get-Item latest-report.txt |
    Format-List Name, LinkType, Target, Attributes
```

Command Prompt:

```cmd
dir
```

### 🖆 Removing Windows Symbolic Links

Remove a file symbolic link:

```cmd
del latest-report.txt
```

Remove a directory symbolic link:

```cmd
rmdir application-logs
```

These commands remove the link itself. They should not be confused with recursively deleting the target directory.

# 🗁 Windows Junctions

### 🖆 What Is a Junction?

A junction is a Windows directory redirection mechanism implemented using a mount-point reparse point.

It allows one directory path to refer to another directory location.

Example:

```text
C:\Applications\Current -> D:\ApplicationData
```

Junctions are commonly used for directory redirection and compatibility.

### 🖆 Creating a Junction

Use Command Prompt:

```cmd
mklink /J C:\Applications\Current D:\ApplicationData
```

### 🖆 Inspecting a Junction

```cmd
dir C:\Applications
```

PowerShell:

```powershell
Get-Item C:\Applications\Current |
    Format-List FullName, LinkType, Target
```

### 🖆 Removing a Junction

```cmd
rmdir C:\Applications\Current
```

This removes the junction entry rather than recursively deleting the target directory.

### 🖆 Junction vs Symbolic Link

| Feature | Junction | Symbolic link |
|---|---|---|
| Primary purpose | Directory redirection | File or directory path reference |
| Target | Directory | File or directory |
| Cross-volume reference | Supported for appropriate local volume targets | Supports broader target paths |
| Network target | Not generally used for network redirection | Can reference network paths |
| Creation | `mklink /J` | `mklink` or `mklink /D` |
| Implementation | Mount-point reparse point | Symbolic-link reparse point |

# 🗁 Filesystem Links in Software Development

### 🖆 Versioned Application Directories

Symbolic links can simplify application deployments.

Example:

```text
/opt/application/
├── releases/
│   ├── v1/
│   ├── v2/
│   └── v3/
└── current -> releases/v3
```

Applications can use a stable path:

```text
/opt/application/current
```

The deployment process can update the `current` link to point to a new release.

### 🖆 Deployment Switching

A simplified deployment process:

```bash
ln -sfn /opt/application/releases/v4 /opt/application/current
```

This replaces the symbolic link with a new target in common GNU/Linux environments.

Deployment implementations should account for concurrent access, directory replacement behavior, and rollback requirements.

### 🖆 Shared Configuration

Multiple applications can reference shared configuration files.

Example:

```text
/etc/application-a/config.json -> /etc/shared/application.json
/etc/application-b/config.json -> /etc/shared/application.json
```

This can reduce duplicated configuration, but it also creates a shared dependency that must be managed carefully.

### 🖆 Package Management

Package managers and software installation systems may use links to:

* Expose executable commands in common directories.
* Maintain compatibility paths.
* Select active software versions.
* Share libraries or resources.
* Organize application files.

### 🖆 Development Workspaces

Symbolic links can connect source directories and shared development resources.

Example:

```bash
ln -s ~/shared-libraries/common ./common
```

This allows a project to reference a shared directory without duplicating its contents.

Build tools and development environments must support symbolic links correctly.

# 🗁 Link Security Considerations

### 🖆 Symbolic Link Attacks

A symbolic-link attack occurs when an attacker manipulates a link to redirect a filesystem operation to an unintended target.

For example, an application may expect to write:

```text
/tmp/application-output.txt
```

An attacker could replace the expected file with a symbolic link pointing to a sensitive location.

If the application follows the link, it may modify an unintended file.

### 🖆 Time-of-Check to Time-of-Use

A time-of-check to time-of-use (TOCTOU) race condition occurs when a program checks a filesystem path and later uses it after the underlying filesystem state has changed.

A vulnerable sequence:

```mermaid
flowchart TD
    A["Application Checks Path"] --> B["Path Appears Safe"]
    B --> C["Attacker Changes Link"]
    C --> D["Application Opens Path"]
    D --> E["Unexpected Target Access"]
```

The path checked by the application may not be the same object accessed later.

### 🖆 Preventing Link-Based Attacks

* Avoid trusting paths in writable directories.
* Use secure temporary-file creation APIs.
* Avoid unsafe check-then-open sequences.
* Use directory-relative file operations where supported.
* Apply restrictive permissions to sensitive directories.
* Validate the resolved target where appropriate.
* Consider symbolic links and mount boundaries.
* Use operating-system-specific protections for security-sensitive operations.

### 🖆 Linux Link-Safe APIs

Linux provides system-call mechanisms that can help applications constrain path resolution.

Examples include:

* `openat()`
* `openat2()`
* `O_NOFOLLOW`
* `RESOLVE_BENEATH`
* `RESOLVE_NO_SYMLINKS`

The appropriate mechanism depends on the threat model and whether links are allowed.

# 🗁 Practical Exercises

### 🖆 Exercise: Create Hard Links

Create a test file:

```bash
mkdir link-lab
cd link-lab

echo "Filesystem link testing" > original.txt
```

Create a hard link:

```bash
ln original.txt hard-link.txt
```

Inspect inode numbers:

```bash
ls -li
```

Modify one name:

```bash
echo "Additional content" >> hard-link.txt
```

Read the other name:

```bash
cat original.txt
```

### 🖆 Exercise: Remove a Hard Link

Remove one name:

```bash
rm original.txt
```

Read the remaining link:

```bash
cat hard-link.txt
```

Inspect its link count:

```bash
stat hard-link.txt
```

Explain why the data remains accessible.

### 🖆 Exercise: Create Symbolic Links

Create a symbolic link:

```bash
ln -s hard-link.txt symbolic-link.txt
```

Inspect:

```bash
ls -l
readlink symbolic-link.txt
```

Read through the link:

```bash
cat symbolic-link.txt
```

### 🖆 Exercise: Create a Dangling Link

Create a link to a nonexistent target:

```bash
ln -s missing-file.txt broken-link
```

Inspect:

```bash
ls -l broken-link
```

Try accessing it:

```bash
cat broken-link
```

Explain the difference between the existence of the symbolic-link object and the existence of its target.

### 🖆 Exercise: Create a Relative Directory Link

Create this structure:

```text
link-lab/
├── shared/
│   └── config.json
└── application/
```

Create the directories and file:

```bash
mkdir -p shared application
echo '{"environment":"development"}' > shared/config.json
```

Create a relative symbolic link:

```bash
ln -s ../shared/config.json application/config.json
```

Read the file through the link:

```bash
cat application/config.json
```

### 🖆 Exercise: Inspect Windows Links

Using an elevated or appropriately configured Command Prompt:

```cmd
mkdir C:\LinkLab
mkdir C:\LinkLab\Target
echo Link testing > C:\LinkLab\Target\report.txt
```

Create a directory symbolic link:

```cmd
mklink /D C:\LinkLab\Current C:\LinkLab\Target
```

Create a junction:

```cmd
mklink /J C:\LinkLab\CurrentJunction C:\LinkLab\Target
```

Inspect both links and compare their behavior.

# 🗁 Key Takeaways

* Filesystem links provide alternative references to files and directories.
* Hard links reference the same underlying filesystem object.
* Traditional Unix hard links share an inode.
* Symbolic links store target paths and have their own filesystem objects.
* Hard links generally cannot cross filesystem boundaries.
* Symbolic links can reference files and directories across filesystem boundaries.
* Removing one hard link does not necessarily remove the underlying file.
* Removing a symbolic link removes the link, not its target.
* Dangling links reference targets that cannot be resolved.
* Windows supports symbolic links and directory junctions.
* Links are useful in software deployment, shared resources, and filesystem organization.
* Unsafe link handling can introduce filesystem security vulnerabilities.
