# macOS Directories

macOS uses a hierarchical directory structure inherited from Unix. Directories organize system files, applications, user data, configuration files, temporary data, and mounted storage.

The filesystem starts at the root directory `/`. All files and directories are accessible through paths that begin at this root or are relative to the current working directory.

Understanding macOS directories is essential for:

* System administration.
* Software installation and configuration.
* Command-line operations.
* Application development.
* Troubleshooting.
* Managing user and system files.

# 🗁 macOS Directory Hierarchy

A simplified macOS directory structure looks like this:

```text
/
├── Applications/
├── System/
│   └── Library/
├── Library/
├── Users/
│   ├── Shared/
│   └── username/
│       ├── Desktop/
│       ├── Documents/
│       ├── Downloads/
│       ├── Movies/
│       ├── Music/
│       ├── Pictures/
│       └── Library/
├── Volumes/
├── private/
│   ├── etc/
│   ├── tmp/
│   └── var/
├── usr/
├── bin/
├── sbin/
├── dev/
└── opt/
```

This is a conceptual overview. Some directories are symbolic links, firmlink-backed locations, or protected system paths. Their physical storage may differ from the unified filesystem view.

# 🗁 Root Directory

The root directory `/` is the top-level directory of the macOS filesystem.

Every other directory and file belongs somewhere beneath it.

Inspect the root directory:

```bash
ls /
```

Display detailed information:

```bash
ls -la /
```

Change to the root directory:

```bash
cd /
```

Display the current directory:

```bash
pwd
```

The root directory is different from the root user's home directory.

* `/` is the filesystem root.
* `/var/root` is commonly the root user's home directory.

# 🗁 Applications Directory

The `/Applications` directory contains applications installed for general use.

Examples include:

```text
/Applications/
├── Safari.app
├── Mail.app
├── Calendar.app
├── Utilities/
└── Xcode.app
```

Applications on macOS commonly use the `.app` bundle format.

An application bundle is a directory containing executable files, resources, metadata, frameworks, and other application components.

Inspect installed applications:

```bash
ls /Applications
```

Inspect an application bundle:

```bash
ls "/Applications/Safari.app"
```

The internal structure of an application bundle may include:

```text
Safari.app/
└── Contents/
    ├── Info.plist
    ├── MacOS/
    ├── Resources/
    └── Frameworks/
```

Applications can also be installed inside a user's `~/Applications` directory.

# 🗁 System Directory

The `/System` directory contains important macOS operating-system components.

A simplified structure:

```text
/System/
├── Applications/
├── Library/
│   ├── CoreServices/
│   ├── Frameworks/
│   ├── Extensions/
│   └── LaunchDaemons/
└── Volumes/
```

The `/System/Library` directory contains system frameworks, services, resources, and other operating-system components.

Modern macOS protects system content using the Sealed System Volume and related security mechanisms.

The system volume is normally mounted read-only during regular operation.

Avoid modifying system files manually.

# 🗁 Library Directories

macOS has several Library directories. Their locations determine which applications and users can access their contents.

The major locations are:

| Directory | Purpose |
|---|---|
| `/System/Library` | Operating-system resources and components |
| `/Library` | System-wide application resources and configuration |
| `~/Library` | User-specific application data and preferences |

The system-wide `/Library` directory may contain:

```text
/Library/
├── Application Support/
├── Caches/
├── Extensions/
├── LaunchAgents/
├── LaunchDaemons/
├── Logs/
├── Preferences/
└── Frameworks/
```

The user-specific Library directory commonly contains:

```text
~/Library/
├── Application Support/
├── Caches/
├── Containers/
├── Group Containers/
├── LaunchAgents/
├── Logs/
├── Preferences/
└── Saved Application State/
```

Applications use these directories to store configuration, support files, caches, logs, and other data.

# 🗁 User Home Directory

Each macOS user normally has a home directory under `/Users`.

Example:

```text
/Users/
├── alice/
├── bob/
└── Shared/
```

A user's home directory is commonly represented by the tilde character `~`.

For example:

```bash
cd ~
```

Display the home directory path:

```bash
echo "$HOME"
```

Display the current user's account name:

```bash
whoami
```

A typical home directory contains:

| Directory | Purpose |
|---|---|
| `Desktop` | Desktop files |
| `Documents` | Personal documents |
| `Downloads` | Downloaded files |
| `Movies` | Video files |
| `Music` | Music files |
| `Pictures` | Images and photo libraries |
| `Public` | Files intended for sharing |
| `Library` | User-specific application data |

The exact directories available depend on the user account and macOS configuration.

# 🗁 Shared Directory

The `/Users/Shared` directory provides a location where different local user accounts can exchange files.

Example:

```text
/Users/Shared/
├── project-notes.txt
├── reports/
└── temporary-files/
```

Inspect its contents:

```bash
ls -la /Users/Shared
```

Access depends on file and directory permissions.

Do not assume that every file in this directory is readable or writable by every account.

# 🗁 Volumes Directory

The `/Volumes` directory is commonly used as a mount-point location for mounted filesystems.

External disks, disk images, network volumes, and other mounted filesystems may appear here.

Example:

```text
/Volumes/
├── Macintosh HD/
├── ExternalDrive/
└── BackupDisk/
```

List mounted volumes:

```bash
ls -la /Volumes
```

Inspect mounted filesystems:

```bash
mount
```

Display filesystem usage:

```bash
df -h
```

A mounted volume is accessible through its mount point. Its actual storage device or filesystem may be different from the startup disk.

# 🗁 Private Directory

The `/private` directory contains important system directories, including configuration, temporary, and variable data.

A simplified structure:

```text
/private/
├── etc/
├── tmp/
└── var/
```

These directories serve different purposes.

| Directory | Purpose |
|---|---|
| `/private/etc` | System configuration files |
| `/private/tmp` | Temporary files |
| `/private/var` | Variable data, logs, caches, and runtime information |

macOS commonly exposes paths such as `/etc`, `/tmp`, and `/var` through symbolic links to locations under `/private`.

Inspect these paths:

```bash
ls -ld /etc /tmp /var
```

Resolve a path:

```bash
readlink /etc
```

# 🗁 etc Directory

The `/etc` directory is the conventional Unix location for system configuration files.

On macOS, `/etc` commonly resolves to `/private/etc`.

Examples of configuration files include:

```text
/etc/
├── hosts
├── hostname
├── paths
├── protocols
├── services
└── shells
```

Inspect the hosts file:

```bash
cat /etc/hosts
```

Inspect configured executable search paths:

```bash
cat /etc/paths
```

Some configuration files are managed by macOS or system services. Changes should be made only when the relevant configuration mechanism supports them.

# 🗁 tmp Directory

The `/tmp` directory is used for temporary files.

On macOS, it commonly resolves to `/private/tmp`.

Applications and system processes may create temporary files while performing operations.

Inspect temporary files:

```bash
ls -la /tmp
```

Create a temporary file:

```bash
mktemp
```

Create a temporary directory:

```bash
mktemp -d
```

Temporary files should not be treated as permanent storage.

Their lifetime and cleanup behavior depend on the operating system and application.

# 🗁 var Directory

The `/var` directory stores variable data that changes during system operation.

On macOS, it commonly resolves to `/private/var`.

A simplified structure:

```text
/var/
├── db/
├── folders/
├── log/
├── run/
├── spool/
└── tmp/
```

Common uses include:

* System logs.
* Application state.
* Runtime information.
* Temporary data.
* Database files.
* Service-related files.

Inspect the directory:

```bash
ls -la /var
```

Inspect system logs:

```bash
ls -la /var/log
```

Many runtime and log locations are managed by macOS services. Avoid manually deleting files without understanding their purpose.

# 🗁 usr Directory

The `/usr` directory contains many Unix utilities, libraries, development resources, and system-managed files.

A simplified structure:

```text
/usr/
├── bin/
├── lib/
├── libexec/
├── local/
├── sbin/
└── share/
```

Important subdirectories:

| Directory | Purpose |
|---|---|
| `/usr/bin` | General command-line utilities |
| `/usr/sbin` | System administration utilities |
| `/usr/lib` | Libraries and supporting components |
| `/usr/libexec` | Internal helper programs |
| `/usr/local` | Locally installed software |
| `/usr/share` | Architecture-independent shared data |

Inspect the directory:

```bash
ls /usr
```

Inspect common command locations:

```bash
ls /usr/bin
```

Modern macOS protects important system locations. Software installation tools should use supported locations rather than modifying protected operating-system directories.

# 🗁 bin and sbin Directories

Unix systems traditionally use `bin` and `sbin` directories to organize executable programs.

Common paths include:

```text
/bin
/sbin
/usr/bin
/usr/sbin
```

General-purpose utilities traditionally reside in `bin`.

System administration utilities traditionally reside in `sbin`.

Modern macOS may use a combination of system-managed paths and compatibility links. Do not assume that these paths represent separate physical storage areas.

Find a command's location:

```bash
which ls
```

A more comprehensive command lookup:

```bash
command -v python3
```

Display the configured executable search path:

```bash
echo "$PATH"
```

# 🗁 dev Directory

The `/dev` directory contains device nodes representing devices and kernel interfaces.

Examples may include:

```text
/dev/
├── null
├── zero
├── random
├── urandom
└── disk*
```

These entries allow programs to interact with device interfaces using filesystem operations.

Common examples:

**`/dev/null`**

Discards data written to it.

```bash
echo "discard this" > /dev/null
```

**`/dev/zero`**

Provides a stream of zero bytes.

```bash
head -c 16 /dev/zero
```

**`/dev/random` and `/dev/urandom`**

Provide random data through system interfaces.

The exact device entries depend on the system configuration.

# 🗁 opt Directory

The `/opt` directory is traditionally used for optional or third-party software packages in Unix-like systems.

It may be used by software installers or development environments.

Inspect it:

```bash
ls -la /opt
```

Not every macOS installation contains software under `/opt`.

Some third-party package managers use other locations. For example, Homebrew commonly uses:

* `/opt/homebrew` on Apple silicon.
* `/usr/local` on Intel-based Macs.

# 🗁 Application Support Directories

Applications often store their supporting files separately from their application bundles.

Common locations include:

```text
/Library/Application Support
~/Library/Application Support
```

These directories may contain:

* Application databases.
* Plugins.
* Templates.
* Runtime resources.
* User-generated application data.
* Supporting configuration files.

Inspect system-wide application support:

```bash
ls -la "/Library/Application Support"
```

Inspect user-specific application support:

```bash
ls -la "$HOME/Library/Application Support"
```

An application may depend on these files even when its main `.app` bundle is installed elsewhere.

# 🗁 Caches Directories

macOS and applications use cache directories to store temporary or reusable data.

Common locations:

```text
/Library/Caches
~/Library/Caches
```

Caches can improve performance by avoiding repeated downloads, calculations, or resource generation.

Inspect user caches:

```bash
ls -la "$HOME/Library/Caches"
```

Cache contents can often be regenerated, but deleting them indiscriminately may cause applications to lose temporary state or perform additional work.

# 🗁 Preferences Directories

Application preferences store user and system configuration.

Common locations include:

```text
/Library/Preferences
~/Library/Preferences
```

Many macOS applications use property list files with the `.plist` extension.

Inspect user preferences:

```bash
ls "$HOME/Library/Preferences"
```

Read a property list:

```bash
plutil -p "$HOME/Library/Preferences/com.apple.finder.plist"
```

Not every application stores all its settings in a standalone preference file. Some settings are managed through other services or storage mechanisms.

# 🗁 LaunchAgents and LaunchDaemons

macOS uses LaunchAgents and LaunchDaemons to manage background processes and services through `launchd`.

Common locations include:

```text
/System/Library/LaunchAgents
/System/Library/LaunchDaemons
/Library/LaunchAgents
/Library/LaunchDaemons
~/Library/LaunchAgents
```

Their general roles are:

| Location | Typical Scope |
|---|---|
| `/System/Library/LaunchAgents` | Apple-provided user-session agents |
| `/System/Library/LaunchDaemons` | Apple-provided system daemons |
| `/Library/LaunchAgents` | Third-party agents available to users |
| `/Library/LaunchDaemons` | Third-party system daemons |
| `~/Library/LaunchAgents` | Agents for an individual user |

Inspect a LaunchAgent directory:

```bash
ls -la "$HOME/Library/LaunchAgents"
```

Inspect system LaunchDaemons:

```bash
ls -la /Library/LaunchDaemons
```

These directories contain configuration files, commonly using the `.plist` extension.

Do not remove launch configuration files without identifying the software and understanding the impact.

# 🗁 Hidden Directories and Files

Unix-like systems commonly use a leading dot to identify hidden files and directories.

Examples:

```text
~/.ssh/
~/.config/
~/.zshrc
~/.gitconfig
```

List visible and hidden entries:

```bash
ls -la ~
```

Find hidden entries in the current directory:

```bash
find . -name ".*"
```

Hidden does not mean protected or encrypted. It is primarily a naming convention that affects normal directory listings.

# 🗁 Directory Permissions

macOS uses Unix-style permissions and ownership to control access to directories.

Display directory permissions:

```bash
ls -ld ~/Documents
```

Example output:

```text
drwx------  username  staff  224 Nov 28 10:00 Documents
```

The permission characters represent:

* `d`: directory.
* `r`: read permission.
* `w`: write permission.
* `x`: execute or directory traversal permission.

For directories:

| Permission | Meaning |
|---|---|
| Read | List directory entries |
| Write | Create, remove, or rename entries, subject to other controls |
| Execute | Traverse or access entries by name |

macOS also supports Access Control Lists (ACLs) and additional security mechanisms.

# 🗁 Directory Navigation Commands

The following commands are useful for navigating macOS directories.

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls` | List directory contents |
| `ls -la` | List all entries with details |
| `cd /path` | Change directory |
| `cd ..` | Move to parent directory |
| `cd ~` | Move to home directory |
| `mkdir name` | Create a directory |
| `rmdir name` | Remove an empty directory |
| `find path -name pattern` | Search for matching entries |
| `du -sh path` | Display directory disk usage |
| `stat path` | Display filesystem metadata |

Examples:

Create a directory:

```bash
mkdir ~/Documents/Projects
```

Create nested directories:

```bash
mkdir -p ~/Documents/Projects/macOS/labs
```

List directory contents:

```bash
ls -lah ~/Documents/Projects
```

Display directory size:

```bash
du -sh ~/Documents/Projects
```

Find a directory:

```bash
find ~/Documents -type d -name "Projects"
```

# 🗁 Absolute and Relative Directory Paths

An absolute path starts from the filesystem root.

Example:

```text
/Users/alice/Documents/Projects
```

A relative path starts from the current working directory.

Example:

```text
Documents/Projects
```

Special path components:

| Symbol | Meaning |
|---|---|
| `/` | Filesystem root |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `-` | Previous working directory in supported shell usage |

Examples:

```bash
cd /Applications
cd ..
cd ~/Documents
cd -
```

Understanding paths is important when writing shell scripts and configuring applications.

# 🗁 Directory Inspection with Finder

Finder provides a graphical interface for navigating files and directories.

Useful Finder operations include:

* Open folders.
* Browse mounted volumes.
* View file properties.
* Search for files.
* Show hidden files.
* Access network locations.
* Manage external storage.

Useful keyboard shortcuts:

| Shortcut | Action |
|---|---|
| `Command + N` | Open a new Finder window |
| `Command + Shift + G` | Go to Folder |
| `Command + Shift + .` | Show or hide hidden files |
| `Command + I` | Get Info |
| `Command + Up Arrow` | Open the parent folder |

The Go to Folder feature is especially useful for navigating directly to system and Library directories.

# 🗁 Practical Exercises

**Exercise 1: Explore the Root Directory**

Run:

```bash
ls -la /
```

Identify the major directories and explain their purposes.

**Exercise 2: Inspect the Home Directory**

Run:

```bash
echo "$HOME"
ls -la "$HOME"
```

Identify the standard user directories and hidden configuration files.

**Exercise 3: Inspect Library Locations**

Compare:

```bash
ls /System/Library
ls /Library
ls "$HOME/Library"
```

Explain the differences between operating-system resources, system-wide resources, and user-specific resources.

**Exercise 4: Explore Mounted Volumes**

Run:

```bash
ls -la /Volumes
df -h
mount
```

Identify the mounted filesystems and their mount points.

**Exercise 5: Investigate Symbolic Paths**

Run:

```bash
ls -ld /etc /tmp /var
readlink /etc
readlink /tmp
readlink /var
```

Explain how these paths relate to `/private`.

**Exercise 6: Create a Directory Structure**

Create a practice directory:

```bash
mkdir -p ~/Documents/macOS-labs/{filesystem,permissions,commands}
```

Inspect the result:

```bash
find ~/Documents/macOS-labs -type d
```

**Exercise 7: Inspect Directory Permissions**

Run:

```bash
ls -ld ~/Documents
ls -ld ~/Library
```

Compare ownership and permissions.

Explain why directory execute permission is necessary for traversal.

**Exercise 8: Inspect Application Bundles**

Run:

```bash
ls "/Applications/Safari.app/Contents"
```

Identify the main components of the application bundle.

# 🗁 Key Takeaways

* macOS uses a Unix-style hierarchical filesystem.
* The root directory `/` is the starting point of the filesystem hierarchy.
* `/Applications` contains installed applications.
* `/System` contains protected operating-system components.
* `/Library` and `~/Library` store system-wide and user-specific resources.
* `/Users` contains local user home directories.
* `/Volumes` provides mount points for mounted filesystems.
* `/private/etc`, `/private/tmp`, and `/private/var` contain important system configuration and runtime data.
* `/usr` contains Unix utilities, libraries, and supporting resources.
* LaunchAgents and LaunchDaemons provide configuration for background services.
* Directory permissions control listing, modification, and traversal.
* Finder and Terminal provide graphical and command-line directory management.

# 🗁 Further Reading

* [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
* [macOS User Guide](https://support.apple.com/guide/mac-help/welcome/mac)
* [Apple Developer Documentation](https://developer.apple.com/documentation/)
* [macOS `hier` Manual](https://ss64.com/mac/hier.html)
* [macOS `launchd` Manual](https://ss64.com/mac/launchd.html)
