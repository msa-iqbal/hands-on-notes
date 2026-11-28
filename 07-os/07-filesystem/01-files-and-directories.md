# Files and Directories

Files and directories are fundamental components of a filesystem.

A file stores information, while a directory organizes references to files and other directories.

Operating systems use these structures to organize persistent data, manage application resources, and provide controlled access to stored information.

Understanding files and directories is essential for working with operating systems, command-line interfaces, application development, and system administration.

# 🗁 What Is a File?

A file is a named filesystem object used to store or represent information.

Depending on the operating system and filesystem, a file may contain text, executable instructions, images, audio, video, structured data, or other binary content.

### 🖆 File Characteristics

A file commonly has the following characteristics:

| Characteristic | Description |
|---|---|
| Name | Identifies the file within its directory |
| Contents | Data associated with the file |
| Type | Indicates the kind of filesystem object |
| Size | Amount of logical data stored |
| Location | Directory path used to access it |
| Owner | User associated with the file |
| Permissions | Rules controlling access |
| Timestamps | Records of relevant file events |
| Identifier | Filesystem-specific object identity |

Not every filesystem stores or exposes all these properties in the same way.

### 🖆 File Contents

Files can store different kinds of information.

**Text file:**

```text
Hello, World!
This is a text file.
```

**JSON file:**

```json
{
  "name": "Example Application",
  "version": "1.0",
  "enabled": true
}
```

**Binary file:**

Binary files contain data represented in a format that is not necessarily intended to be read directly as ordinary text.

Examples include:

* Images.
* Audio recordings.
* Videos.
* Compiled programs.
* Database files.
* Compressed archives.

# 🗁 What Is a Directory?

A directory is a filesystem object used to organize and reference other filesystem objects.

Directories allow files to be grouped logically instead of storing everything in one location.

### 🖆 Directory Characteristics

A directory commonly provides:

* A name.
* References to directory entries.
* References to files and subdirectories.
* Filesystem metadata.
* Access-control information.
* A location within the directory hierarchy.

A directory does not necessarily contain the actual file contents. It maintains filesystem relationships that allow the operating system to locate objects.

### 🖆 Directory Structure

```mermaid
flowchart TD
    A["Project"]
    B["src"]
    C["docs"]
    D["tests"]
    E["README.md"]
    F["index.js"]
    G["architecture.md"]
    H["index.test.js"]

    A --> B
    A --> C
    A --> D
    A --> E
    B --> F
    C --> G
    D --> H
```

This structure represents a project directory containing source code, documentation, tests, and a root-level README file.

# 🗁 Filesystem Hierarchy

A filesystem organizes directories into a hierarchy.

In many operating systems, this hierarchy begins at a root directory.

### 🖆 Root Directory

The root directory is the top-level directory of a filesystem namespace.

In Unix-like systems, the root directory is represented by:

```text
/
```

Example:

```text
/
├── bin/
├── boot/
├── dev/
├── etc/
├── home/
├── lib/
├── tmp/
├── usr/
└── var/
```

The actual directories and their organization depend on the operating system and distribution.

### 🖆 Parent and Child Directories

A directory that contains another directory is called its parent directory.

The contained directory is its child directory.

Example:

```text
/home/developer/projects/
```

In this path:

* `/` is an ancestor directory.
* `/home` is a child of `/`.
* `/developer` is a child of `/home`.
* `/projects` is a child of `/developer`.

### 🖆 Directory Tree

A directory tree represents the hierarchical organization of filesystem objects.

```mermaid
flowchart TD
    A["/"]
    B["home"]
    C["etc"]
    D["var"]
    E["developer"]
    F["projects"]
    G["notes"]
    H["README.md"]
    I["application.conf"]

    A --> B
    A --> C
    A --> D
    B --> E
    E --> F
    F --> G
    G --> H
    C --> I
```

# 🗁 File Naming

File naming rules depend on the operating system and filesystem.

A filename generally identifies an entry within its parent directory.

### 🖆 Filename Components

Consider:

```text
application.config.json
```

Its components include:

| Component | Value |
|---|---|
| Base name | `application.config` |
| Final extension | `.json` |
| Complete filename | `application.config.json` |

The extension is commonly used to indicate a file format, but it does not guarantee the actual contents or format.

### 🖆 Filename Rules

Different filesystems impose different restrictions.

Common considerations include:

* Maximum filename length.
* Reserved characters.
* Case sensitivity.
* Unicode normalization.
* Reserved device names.
* Hidden-file conventions.

Examples:

| Filename | Common Meaning |
|---|---|
| `README.md` | Markdown documentation |
| `package.json` | Node.js package configuration |
| `main.py` | Python source file |
| `.gitignore` | Hidden configuration file on Unix-like systems |
| `config.yaml` | YAML configuration |
| `archive.tar.gz` | Compressed archive |

### 🖆 Case Sensitivity

Some filesystems distinguish filenames by letter case, while others do not.

For example:

```text
README.md
readme.md
Readme.md
```

On a case-sensitive filesystem, these can represent three different filenames.

On a case-insensitive filesystem, they may be treated as equivalent names.

This distinction matters when developing software across Linux, Windows, and macOS environments.

# 🗁 File and Directory Operations

Operating systems provide tools and APIs for managing files and directories.

### 🖆 Linux and macOS Commands

**List directory contents:**

```bash
ls
```

**Show detailed information:**

```bash
ls -la
```

**Create a file:**

```bash
touch notes.txt
```

**Create a directory:**

```bash
mkdir projects
```

**Create nested directories:**

```bash
mkdir -p projects/web/frontend
```

**Copy a file:**

```bash
cp notes.txt backup.txt
```

**Move or rename a file:**

```bash
mv notes.txt document.txt
```

**Remove a file:**

```bash
rm document.txt
```

**Remove an empty directory:**

```bash
rmdir projects
```

**Remove a directory and its contents:**

```bash
rm -r projects
```

### 🖆 Windows PowerShell Commands

**List directory contents:**

```powershell
Get-ChildItem
```

**Create a file:**

```powershell
New-Item -ItemType File -Name "notes.txt"
```

**Create a directory:**

```powershell
New-Item -ItemType Directory -Name "projects"
```

**Copy a file:**

```powershell
Copy-Item notes.txt backup.txt
```

**Move or rename a file:**

```powershell
Move-Item notes.txt document.txt
```

**Remove a file:**

```powershell
Remove-Item document.txt
```

**Remove a directory and its contents:**

```powershell
Remove-Item projects -Recurse
```

# 🗁 File Descriptors and Directory Entries

Operating systems use internal data structures to manage filesystem objects and open files.

### 🖆 File Descriptor

In Unix-like operating systems, a file descriptor is a process-level integer handle referring to an open file or another I/O resource.

Common standard file descriptors are:

| Descriptor | Name | Purpose |
|---|---|---|
| `0` | Standard Input | Receives input |
| `1` | Standard Output | Receives normal output |
| `2` | Standard Error | Receives error output |

Example:

```c
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("notes.txt", O_RDONLY);

    if (fd == -1) {
        return 1;
    }

    close(fd);
    return 0;
}
```

The `open()` system call returns a file descriptor when successful. The program must close it when it is no longer needed.

### 🖆 Directory Entry

A directory entry associates a name with a filesystem object.

A simplified conceptual structure:

```text
Directory
    |
    +-- notes.txt       -> Filesystem object
    |
    +-- projects/       -> Directory object
    |
    +-- image.png       -> Filesystem object
```

Actual implementations differ across filesystems. Some use inode-based structures, while others use different metadata and allocation mechanisms.

### 🖆 Inodes

In Unix-like filesystems such as ext4, an inode stores metadata about a filesystem object.

It commonly contains:

* Object type and permissions.
* Owner and group identifiers.
* File size.
* Timestamps.
* Data block or extent references.
* Link count.

The filename is generally stored in a directory entry rather than inside the inode itself.

# 🗁 File Lifecycle

Files pass through different states as applications and users interact with them.

### 🖆 Basic File Lifecycle

```mermaid
flowchart TD
    A["File Does Not Exist"]
    B["Create File"]
    C["File Exists"]
    D["Open File"]
    E["Read or Write"]
    F["Close File"]
    G["Rename or Modify"]
    H["Delete Directory Entry"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> D
    F --> H
```

Deleting a filename does not always mean that its underlying storage is immediately reclaimed. Open references, hard links, snapshots, and filesystem-specific behavior can affect when storage becomes reusable.

# 🗁 Directory Traversal

Directory traversal is the process of visiting directories and their contents.

It is commonly used by search tools, backup utilities, build systems, indexing services, and file managers.

### 🖆 Recursive Traversal

```mermaid
flowchart TD
    A["Start at Root Directory"]
    B["Read Directory Entries"]
    C{"Entry Is Directory?"}
    D["Process File"]
    E["Visit Child Directory"]
    F["Continue Traversal"]
    G["Traversal Complete"]

    A --> B
    B --> C
    C -->|No| D
    C -->|Yes| E
    D --> F
    E --> B
    F --> B
    B --> G
```

### 🖆 Linux Directory Search

The `find` command searches directory hierarchies.

**Find all files and directories:**

```bash
find .
```

**Find files with a specific extension:**

```bash
find . -type f -name "*.md"
```

**Find directories:**

```bash
find . -type d
```

**Find files modified within the last day:**

```bash
find . -type f -mtime -1
```

### 🖆 PowerShell Directory Search

**Find files recursively:**

```powershell
Get-ChildItem -Recurse -File
```

**Find Markdown files:**

```powershell
Get-ChildItem -Recurse -File -Filter "*.md"
```

**Find directories:**

```powershell
Get-ChildItem -Recurse -Directory
```

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Project Structure

Create the following directory hierarchy:

```text
my-project/
├── src/
│   ├── components/
│   └── services/
├── tests/
├── docs/
├── config/
└── README.md
```

Use command-line tools to create the directories and file.

### 🖆 Exercise: File Management

Perform these operations:

1. Create three text files.
2. Write content into each file.
3. Copy one file.
4. Rename another file.
5. Move a file into a subdirectory.
6. Delete an unnecessary file.
7. List the final directory structure.

### 🖆 Exercise: Directory Traversal

Use `find` on Linux or macOS and `Get-ChildItem -Recurse` on Windows.

Find all files with a `.txt` extension inside a selected project directory.

### 🖆 Exercise: Inspect Filesystem Metadata

Use the following commands:

```bash
stat notes.txt
```

```bash
file notes.txt
```

Compare the output and identify the information provided by each command.

# 🗁 Summary

Files and directories are the fundamental organizational structures of a filesystem.

Important concepts include:

* File contents and metadata.
* Directory organization.
* Root, parent, and child directories.
* Directory trees.
* Filename conventions.
* File descriptors.
* Directory entries.
* Inodes.
* File lifecycle.
* Directory traversal.
* Cross-platform file management.

Understanding these concepts provides the foundation for learning filesystem paths, file types, permissions, links, and storage management.
