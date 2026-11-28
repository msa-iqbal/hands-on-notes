# Paths

A path is a string that identifies the location of a file or directory within a filesystem hierarchy. Operating systems use paths to locate resources, resolve filesystem operations, and provide applications with a consistent way to reference files.

Understanding paths is essential for navigating directories, writing scripts, configuring applications, managing storage, and developing software that interacts with the filesystem.

# 🗁 Path Fundamentals

### 🖆 What Is a Path?

A path describes how to locate a filesystem object.

For example:

```text
/home/user/documents/report.txt
```

This path identifies the `report.txt` file inside the `documents` directory, which is inside the `user` directory under `/home`.

A path can identify:

* A regular file
* A directory
* A symbolic link
* A device or special filesystem object

### 🖆 Path Components

A path consists of individual components separated by a path separator.

Example:

```text
/home/user/projects/application/src/main.py
```

Components:

| Component | Description |
|---|---|
| `/` | Root directory |
| `home` | First directory under root |
| `user` | User directory |
| `projects` | Projects directory |
| `application` | Application directory |
| `src` | Source directory |
| `main.py` | File name |

### 🖆 Path Separators

Different operating systems use different path separators.

| Operating system | Separator | Example |
|---|---|---|
| Linux | `/` | `/home/user/file.txt` |
| macOS | `/` | `/Users/user/file.txt` |
| Windows | `\` | `C:\Users\User\file.txt` |

Windows also supports forward slashes in many command-line and application contexts, but backslashes are the conventional Windows path separator.

### 🖆 Path Syntax

A path can contain:

* Directory names
* File names
* Root indicators
* Drive identifiers
* Network locations
* Special directory references

Example:

```text
/home/user/../admin/config/settings.conf
```

The `..` component refers to the parent directory. The operating system or path-resolution library can normalize this path to:

```text
/home/admin/config/settings.conf
```

# 🗁 Absolute Paths

### 🖆 What Is an Absolute Path?

An absolute path identifies a filesystem location starting from a filesystem root or another operating-system-defined root namespace.

It does not depend on the current working directory.

Linux example:

```text
/home/user/documents/report.txt
```

macOS example:

```text
/Users/user/Documents/report.txt
```

Windows example:

```text
C:\Users\User\Documents\report.txt
```

### 🖆 Absolute Path Characteristics

* Starts from a defined root.
* Identifies a location independently of the current working directory.
* Is generally more explicit than a relative path.
* Is useful in system configuration and automation.
* May differ between operating systems and machines.

### 🖆 Working with Absolute Paths on Linux

Display the current directory:

```bash
pwd
```

Navigate using an absolute path:

```bash
cd /var/log
```

List a directory using its absolute path:

```bash
ls -lah /etc
```

Read a file using an absolute path:

```bash
cat /etc/hostname
```

### 🖆 Working with Absolute Paths on Windows

Display the current directory in Command Prompt:

```cmd
cd
```

Navigate to an absolute path:

```cmd
cd /d C:\Windows\System32
```

List a directory:

```cmd
dir C:\Users
```

Display a file:

```cmd
type C:\Windows\win.ini
```

In PowerShell:

```powershell
Get-Location
Set-Location C:\Windows\System32
Get-ChildItem C:\Users
```

# 🗁 Relative Paths

### 🖆 What Is a Relative Path?

A relative path identifies a filesystem location in relation to a starting directory, usually the current working directory.

For example, if the current directory is:

```text
/home/user/projects
```

The relative path:

```text
application/src/main.py
```

Resolves to:

```text
/home/user/projects/application/src/main.py
```

### 🖆 Relative Path Characteristics

* Does not necessarily begin at the filesystem root.
* Depends on a reference directory.
* Is useful for project structures and portable configurations.
* Can be shorter than an absolute path.
* May resolve differently when the working directory changes.

### 🖆 Current Directory Reference

The single dot (`.`) represents the current directory.

Example:

```bash
cd .
ls ./documents
```

The following paths refer to the same directory when interpreted from the same starting location:

```text
documents
./documents
```

### 🖆 Parent Directory Reference

Two dots (`..`) represent the parent directory.

Example:

```bash
cd ..
```

Given this directory:

```text
/home/user/projects/application
```

The relative path:

```text
../shared
```

Resolves to:

```text
/home/user/projects/shared
```

### 🖆 Relative Path Examples

Assume the current working directory is:

```text
/home/user/projects/application
```

| Relative path | Resolved path |
|---|---|
| `src/main.py` | `/home/user/projects/application/src/main.py` |
| `./config.json` | `/home/user/projects/application/config.json` |
| `../shared` | `/home/user/projects/shared` |
| `../../documents` | `/home/user/documents` |
| `.` | `/home/user/projects/application` |
| `..` | `/home/user/projects` |

### 🖆 Working with Relative Paths

Linux:

```bash
cd projects/application
ls ./src
cat ../shared/config.json
```

Windows PowerShell:

```powershell
Set-Location .\projects\application
Get-ChildItem .\src
Get-Content ..\shared\config.json
```

# 🗁 Root Directory and Root Path

### 🖆 Root Directory

The root directory is the top-level directory of a filesystem hierarchy.

On Linux and macOS, the root directory is represented by:

```text
/
```

Examples:

```text
/
/home
/etc
/var
/usr
```

Every absolute Unix-style path begins at the root directory.

### 🖆 Windows Drive Roots

Windows commonly uses drive letters to identify filesystem volumes.

Examples:

```text
C:\
D:\
E:\
```

Each drive can have its own directory hierarchy.

A path such as:

```text
C:\Users\User\Documents
```

Starts from the root of the `C:` drive.

### 🖆 Filesystem Root vs System Root

The filesystem root is the top-level directory of a mounted filesystem.

The system root is the root directory used by the running operating system.

These concepts are not always identical. Linux can mount multiple filesystems at different locations within a single directory hierarchy.

For example:

```text
/
├── home
├── var
└── data
```

The `/data` directory may be a mount point backed by a separate storage device or filesystem.

# 🗁 Special Path Components

### 🖆 Current Directory (`.`)

The dot represents the current directory.

Example:

```bash
./script.sh
```

This runs `script.sh` from the current directory, subject to its permissions and execution environment.

### 🖆 Parent Directory (`..`)

Two dots represent the parent directory.

Example:

```bash
cd ..
```

This moves the current working directory one level upward.

### 🖆 Home Directory (`~`)

On many Unix-like shells, the tilde represents the current user's home directory.

Example:

```bash
cd ~
```

A path can also refer to another user's home directory in shells that support tilde expansion:

```bash
cd ~alice
```

The shell expands the tilde before executing the command. It is not a universal filesystem component interpreted identically by every application.

### 🖆 Root Reference (`/`)

On Linux and macOS, `/` identifies the filesystem root.

Example:

```bash
cd /
```

### 🖆 Environment Variable References

Environment variables can store commonly used directory locations.

Linux:

```bash
echo "$HOME"
cd "$HOME/Documents"
```

Windows PowerShell:

```powershell
$HOME
Set-Location "$HOME\Documents"
```

Windows Command Prompt:

```cmd
echo %USERPROFILE%
cd %USERPROFILE%\Documents
```

# 🗁 Path Resolution

### 🖆 What Is Path Resolution?

Path resolution is the process of interpreting a path and identifying the filesystem object it references.

The operating system or filesystem library processes path components, directory entries, mount points, and symbolic links to locate the target.

For example:

```text
/home/user/projects/../documents/report.txt
```

The path can be normalized to:

```text
/home/user/documents/report.txt
```

### 🖆 Path Resolution Process

A simplified Unix-style path-resolution process:

```mermaid
flowchart TD
    A["Application Requests a Path"] --> B["Parse Path Components"]
    B --> C{"Absolute or Relative?"}
    C -->|Absolute| D["Start at Filesystem Root"]
    C -->|Relative| E["Start at Current Directory"]
    D --> F["Process Path Components"]
    E --> F
    F --> G["Resolve Directory Entries"]
    G --> H{"Symbolic Link?"}
    H -->|Yes| I["Resolve Link Target"]
    I --> G
    H -->|No| J{"More Components?"}
    J -->|Yes| F
    J -->|No| K["Identify Target Object"]
```

This is a conceptual model. Actual resolution behavior depends on the operating system, filesystem, process context, and system-call flags.

### 🖆 Path Normalization

Path normalization converts a path into a standardized representation.

Common normalization operations include:

* Removing redundant separators.
* Resolving `.` components.
* Simplifying resolvable `..` components.
* Standardizing separator conventions where appropriate.

Example:

```text
/home/user/projects/./application/../documents
```

Normalized representation:

```text
/home/user/projects/documents
```

Normalization does not necessarily prove that the target exists.

### 🖆 Canonical Paths

A canonical path is a normalized path representation that identifies an existing filesystem object according to the relevant operating-system or library rules.

Depending on the platform and API, canonicalization may:

* Resolve symbolic links.
* Eliminate redundant path components.
* Return an absolute path.
* Verify that the target exists.

Canonicalization behavior is platform-dependent.

### 🖆 Path Resolution and Symbolic Links

A symbolic link stores a reference to another path.

Example:

```text
/home/user/current -> /home/user/projects/application
```

Accessing:

```text
/home/user/current/src/main.py
```

Can resolve to:

```text
/home/user/projects/application/src/main.py
```

The target may itself contain additional symbolic links, so resolution can involve multiple steps.

# 🗁 Current Working Directory

### 🖆 What Is the Current Working Directory?

The current working directory (CWD) is the directory used as the starting point for resolving relative paths in a process.

For example, if a process has this working directory:

```text
/home/user/projects
```

Then the relative path:

```text
application/config.json
```

Refers to:

```text
/home/user/projects/application/config.json
```

### 🖆 Viewing the Current Working Directory

Linux and macOS:

```bash
pwd
```

Windows Command Prompt:

```cmd
cd
```

Windows PowerShell:

```powershell
Get-Location
```

### 🖆 Changing the Current Working Directory

Linux and macOS:

```bash
cd /var/log
```

Windows Command Prompt:

```cmd
cd /d C:\Windows\System32
```

Windows PowerShell:

```powershell
Set-Location C:\Windows\System32
```

### 🖆 Process Working Directory

The current working directory belongs to a process context.

On Unix-like systems, a process inherits its initial working directory from its parent process unless it changes it.

Changing the shell's working directory changes where commands launched from that shell normally begin. It does not automatically change the working directory of unrelated processes.

### 🖆 Why the Working Directory Matters

The working directory affects:

* Relative file access.
* Script execution.
* Application configuration loading.
* Build and deployment commands.
* Log and output file locations.
* File creation and deletion operations.

Applications should avoid assuming that the working directory is always the application's installation directory or source-code directory.

# 🗁 Paths in Programming

### 🖆 Path Handling in Applications

Applications frequently construct and manipulate paths.

Common operations include:

* Joining path components.
* Extracting directory names.
* Extracting file names.
* Getting file extensions.
* Resolving absolute paths.
* Normalizing paths.
* Checking whether paths exist.

Using platform-aware path libraries is preferable to manually concatenating path strings.

### 🖆 Python Path Handling

Use `pathlib` for object-oriented path manipulation.

```python
from pathlib import Path

current_dir = Path.cwd()

file_path = current_dir / "documents" / "report.txt"

print("Current directory:", current_dir)
print("Target path:", file_path)
print("Absolute path:", file_path.resolve())
print("Exists:", file_path.exists())
```

Extract path components:

```python
from pathlib import Path

path = Path("/home/user/documents/report.txt")

print(path.name)
print(path.stem)
print(path.suffix)
print(path.parent)
```

Output:

```text
report.txt
report
.txt
/home/user/documents
```

### 🖆 JavaScript Path Handling

Node.js provides the built-in `path` module.

```javascript
const path = require("node:path");

const filePath = path.join(
  "documents",
  "reports",
  "report.txt"
);

console.log(filePath);
console.log(path.basename(filePath));
console.log(path.dirname(filePath));
console.log(path.extname(filePath));
```

Resolve an absolute path:

```javascript
const path = require("node:path");

const absolutePath = path.resolve(
  "documents",
  "report.txt"
);

console.log(absolutePath);
```

For URL-based resources, use URL APIs rather than treating URLs as filesystem paths.

### 🖆 PHP Path Handling

PHP provides filesystem and path-related functions.

```php
<?php

$path = "/var/www/application/config.php";

echo basename($path);
echo dirname($path);
echo pathinfo($path, PATHINFO_EXTENSION);
echo realpath($path);
```

`realpath()` resolves an existing path into its canonical absolute representation when resolution succeeds.

### 🖆 C Path Handling

C programs commonly use path strings with filesystem functions.

```c
#include <stdio.h>
#include <unistd.h>

int main(void) {
    char buffer[4096];

    if (getcwd(buffer, sizeof(buffer)) != NULL) {
        printf("Current directory: %s\n", buffer);
    } else {
        perror("getcwd");
        return 1;
    }

    return 0;
}
```

The `getcwd()` function retrieves the current working directory on supported POSIX systems.

### 🖆 Path Handling Best Practices

* Use platform-aware path libraries.
* Avoid hardcoding user-specific directories.
* Prefer absolute paths for stable system configuration where appropriate.
* Use relative paths carefully in scripts and applications.
* Validate paths before performing sensitive filesystem operations.
* Handle missing files and permission errors.
* Avoid assuming that a path exists because it is syntactically valid.
* Keep filesystem paths separate from URLs.
* Account for symbolic links and filesystem boundaries.

# 🗁 Windows Path Types

### 🖆 Drive-Qualified Absolute Paths

A drive-qualified absolute path identifies a location from the root of a specific drive.

Example:

```text
C:\Users\User\Documents\report.txt
```

### 🖆 Drive-Relative Paths

A drive-relative path specifies a location relative to the current directory associated with a drive.

Example:

```text
C:Documents\report.txt
```

This is not equivalent to:

```text
C:\Documents\report.txt
```

The first path depends on the current directory associated with drive `C:`. The second starts at the root of that drive.

### 🖆 Rooted Paths

A rooted path begins with a directory separator but does not necessarily specify a drive.

Example:

```text
\Windows\System32
```

Its interpretation can depend on the current drive or the API being used.

### 🖆 UNC Paths

A Universal Naming Convention (UNC) path identifies a network resource.

Example:

```text
\\server\share\documents\report.txt
```

Components:

| Component | Description |
|---|---|
| `\\server` | Network server |
| `share` | Shared resource |
| `documents` | Directory |
| `report.txt` | File |

UNC paths are commonly used to access shared folders over a Windows network.

### 🖆 Extended-Length Paths

Windows supports extended-length path syntax for certain APIs and configurations.

Example:

```text
\\?\C:\very\long\directory\structure\file.txt
```

This syntax changes how Windows processes the path and can bypass some traditional path normalization behavior. Application compatibility and system configuration still matter.

# 🗁 Linux Path Considerations

### 🖆 Case Sensitivity

Linux filesystems commonly treat file names as case-sensitive.

For example:

```text
report.txt
Report.txt
REPORT.txt
```

These may represent three distinct files.

Case sensitivity is determined by filesystem behavior rather than the Linux kernel alone.

### 🖆 Spaces in Paths

Paths can contain spaces.

Example:

```text
/home/user/My Documents/report.txt
```

Quote paths when using shell commands:

```bash
cat "/home/user/My Documents/report.txt"
```

Alternatively, escape spaces:

```bash
cat /home/user/My\ Documents/report.txt
```

### 🖆 Special Characters

Shells interpret some characters as syntax.

Examples include:

```text
*
?
$
;
&
|
(
)
```

Use quoting or escaping to prevent unintended shell interpretation.

Example:

```bash
touch "file with spaces.txt"
```

Quoting protects shell argument parsing; it does not change the underlying filesystem's path semantics.

### 🖆 Hidden Files and Directories

On common Unix-like systems, names beginning with a dot are treated as hidden by many directory-listing tools and desktop environments.

Examples:

```text
.bashrc
.config
.git
```

List hidden entries:

```bash
ls -la
```

A leading dot is a naming convention, not a special filesystem permission.

# 🗁 Path Errors and Troubleshooting

### 🖆 No Such File or Directory

Example:

```bash
cat /home/user/missing.txt
```

Possible causes:

* The file does not exist.
* A directory component is incorrect.
* The path was resolved from an unexpected working directory.
* A symbolic link points to a missing target.
* The filesystem containing the target is not mounted.

Troubleshooting:

```bash
pwd
ls -la /home/user
```

### 🖆 Permission Denied

Example:

```bash
cat /root/secret.txt
```

Possible causes:

* Missing read permission.
* Missing directory traversal permission.
* Access-control restrictions.
* Security policy restrictions.

Inspect permissions:

```bash
ls -ld /root
ls -l /root/secret.txt
```

### 🖆 Not a Directory

Example:

```bash
cd /etc/hostname
```

This error occurs when a path component that must be a directory is actually a file or another incompatible filesystem object.

### 🖆 Too Many Levels of Symbolic Links

This error can occur when symbolic links form a loop.

Example:

```text
link-a -> link-b
link-b -> link-a
```

Inspect links:

```bash
ls -l link-a link-b
readlink link-a
```

### 🖆 Unexpected Relative Path

A program may work from one directory but fail when launched from another.

Inspect the current working directory:

```bash
pwd
```

Use an explicit application directory or construct paths from a known application location when appropriate.

# 🗁 Security Considerations

### 🖆 Path Traversal

Path traversal is a vulnerability in which untrusted input allows access to files outside an intended directory.

Example input:

```text
../../../../etc/passwd
```

An application that directly concatenates user input with a sensitive directory may unintentionally expose files.

### 🖆 Path Traversal Example

Unsafe conceptual implementation:

```javascript
const filePath = "/var/www/uploads/" + userInput;
```

If `userInput` contains traversal components, the resulting path may escape the intended directory.

### 🖆 Path Traversal Prevention

* Do not trust user-supplied paths.
* Resolve paths against a trusted base directory.
* Verify that the resolved target remains inside the permitted directory.
* Use allowlists for permitted file names where practical.
* Avoid relying only on string-prefix checks.
* Consider symbolic-link behavior.
* Use restrictive filesystem permissions.

Example using Node.js:

```javascript
const path = require("node:path");

const baseDirectory = path.resolve("/var/www/uploads");
const requestedPath = path.resolve(baseDirectory, userInput);

const relativePath = path.relative(baseDirectory, requestedPath);

const escapesBase =
  relativePath === ".." ||
  relativePath.startsWith(`..${path.sep}`) ||
  path.isAbsolute(relativePath);

if (escapesBase) {
  throw new Error("Invalid file path");
}
```

This lexical containment check is useful, but it does not eliminate symbolic-link or time-of-check/time-of-use race conditions. Security-sensitive file access may require descriptor-relative operations and operating-system-specific protections.

### 🖆 Symbolic Link Attacks

A symbolic link can redirect filesystem access to another location.

Applications that validate a path and later open it may be exposed to a race condition if an attacker can change the path or its symbolic links between validation and access.

Use secure file-opening APIs and directory-relative operations when working with untrusted filesystem locations.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Path Components

Given:

```text
/home/developer/projects/web-app/src/index.js
```

Identify:

* The root directory.
* The home directory.
* The project directory.
* The source directory.
* The file name.

### 🖆 Exercise: Convert Relative Paths

Assume the current directory is:

```text
/home/developer/projects/web-app
```

Determine the absolute path for:

```text
src/index.js
../shared
../../documents
./package.json
```

### 🖆 Exercise: Navigate Using Paths

Perform these operations on Linux:

```bash
pwd
cd /var
cd log
pwd
cd ..
pwd
```

Explain how the working directory changes after each command.

### 🖆 Exercise: Inspect Windows Paths

Use PowerShell:

```powershell
Get-Location
Resolve-Path .
Join-Path $HOME "Documents"
Split-Path "C:\Users\User\Documents\report.txt"
```

Explain the purpose of each command.

### 🖆 Exercise: Write a Path Utility

Create a Python program that:

* Accepts a path from the user.
* Displays its absolute path.
* Displays its parent directory.
* Displays its file name.
* Displays its extension.
* Checks whether the path exists.

Example:

```python
from pathlib import Path

user_input = input("Enter a path: ")
path = Path(user_input)

print("Absolute:", path.resolve())
print("Parent:", path.parent)
print("Name:", path.name)
print("Extension:", path.suffix)
print("Exists:", path.exists())
```

### 🖆 Exercise: Investigate Path Traversal

Create a controlled test directory containing a few sample files.

Experiment with:

```text
documents/report.txt
documents/../secrets.txt
documents/../../outside.txt
```

Observe how relative path components change the resolved location. Do not use sensitive system files for this exercise.

# 🗁 Key Takeaways

* A path identifies a file or directory in a filesystem.
* Absolute paths start from a defined root.
* Relative paths depend on a reference directory.
* `.` represents the current directory.
* `..` represents the parent directory.
* `~` commonly represents a user's home directory in Unix-like shells.
* Path separators and path syntax vary across operating systems.
* Path resolution interprets components and may follow symbolic links.
* The current working directory affects relative path interpretation.
* Programming languages provide path libraries for portable path manipulation.
* Path traversal is a significant filesystem security concern.
