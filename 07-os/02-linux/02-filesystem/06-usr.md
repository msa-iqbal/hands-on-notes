# Linux User Programs and Resources Directory (`/usr`)

The `/usr` directory contains most user-space programs, executable commands, libraries, documentation, and shared resources installed on a Linux system.

It is one of the largest and most important directories in the Linux filesystem hierarchy.

Despite its name, `/usr` does not primarily represent individual users' home directories. User-specific files and personal data generally belong under `/home`.

The `/usr` directory primarily provides software and resources used by users, applications, and system services.

# 🗁 Understanding `/usr`

### 🖆 What Is `/usr`?

`/usr` is a standard Linux directory containing installed software and shared resources.

Typical structure:

```text
/usr/
├── bin/
├── sbin/
├── lib/
├── lib64/
├── local/
├── share/
├── include/
├── src/
└── games/
```

The exact structure depends on the distribution, architecture, and installed packages.

### 🖆 Why Is `/usr` Important?

Most Linux commands and applications are installed under `/usr`.

Examples:

| Directory | Purpose |
|---|---|
| `/usr/bin/` | General user commands and applications |
| `/usr/sbin/` | System administration commands |
| `/usr/lib/` | Libraries and internal application files |
| `/usr/lib64/` | Architecture-specific libraries on applicable systems |
| `/usr/share/` | Architecture-independent shared resources |
| `/usr/include/` | Development header files |
| `/usr/src/` | Source code and kernel-related source files |
| `/usr/local/` | Locally installed software |

### 🖆 `/usr` vs `/home`

These directories have different responsibilities.

| Directory | Purpose | Example |
|---|---|---|
| `/usr` | Installed programs and shared resources | `/usr/bin/python3` |
| `/home` | User-specific files and settings | `/home/alice/Documents/` |

Multiple users can execute the same programs installed under `/usr` while maintaining separate personal files under `/home`.

### 🖆 `/usr` vs `/opt`

Both locations can contain installed software, but they follow different conventions.

| Directory | Typical use |
|---|---|
| `/usr` | Distribution-managed programs and shared resources |
| `/opt` | Add-on software packages, often self-contained |
| `/usr/local` | Software installed locally by the administrator |

For example:

```text
/usr/bin/git
/usr/bin/python3
/opt/vendor/application/
/usr/local/bin/custom-tool
```

# 🗁 Important Directories Under `/usr`

### 🖆 `/usr/bin/` — User Commands and Applications

The `/usr/bin/` directory contains executable programs available to users.

Examples:

```text
/usr/bin/
├── bash
├── cat
├── curl
├── find
├── git
├── grep
├── ls
├── python3
├── ssh
├── tar
└── vim
```

Inspect its contents:

```bash
ls -lah /usr/bin/
```

Find a command:

```bash
which git
```

A more comprehensive command lookup:

```bash
command -v git
```

Inspect the executable:

```bash
file /usr/bin/git
```

Display its package ownership on Debian-based systems:

```bash
dpkg -S /usr/bin/git
```

On RPM-based systems:

```bash
rpm -qf /usr/bin/git
```

Not every executable is necessarily a standalone binary. Some are scripts or symbolic links.

### 🖆 `/usr/sbin/` — System Administration Commands

The `/usr/sbin/` directory commonly contains system administration utilities.

Examples may include:

```text
/usr/sbin/
├── adduser
├── apache2
├── fsck
├── nginx
├── useradd
└── usermod
```

Inspect it:

```bash
ls -lah /usr/sbin/
```

Check a command's location:

```bash
command -v useradd
```

Historically, `/sbin/` was used for essential system administration commands. Modern distributions frequently merge `/sbin` into `/usr/sbin`.

The distinction between `bin` and `sbin` is less strict on modern systems.

### 🖆 `/usr/lib/` — Shared Libraries and Program Files

The `/usr/lib/` directory contains libraries and supporting files used by programs.

Examples:

```text
/usr/lib/
├── systemd/
├── python3/
├── openssh/
├── modules/
└── application/
```

Inspect it:

```bash
ls -lah /usr/lib/
```

Find shared libraries used by an executable:

```bash
ldd /usr/bin/ls
```

`ldd` displays the shared library dependencies of a dynamically linked executable.

Inspect a specific library:

```bash
file /usr/lib/x86_64-linux-gnu/libc.so.6
```

The exact library paths vary by distribution and architecture.

**Important:** Never remove libraries from `/usr/lib` manually to free storage. Other programs may depend on them.

### 🖆 `/usr/lib64/` — Architecture-Specific Libraries

Some Linux distributions use `/usr/lib64/` for 64-bit architecture-specific libraries.

Inspect it:

```bash
ls -lah /usr/lib64/
```

This directory may be absent or implemented differently on Debian-derived systems.

### 🖆 `/usr/share/` — Architecture-Independent Resources

The `/usr/share/` directory contains resources that are generally independent of the processor architecture.

Examples:

```text
/usr/share/
├── applications/
├── doc/
├── fonts/
├── icons/
├── locale/
├── man/
└── zoneinfo/
```

Inspect it:

```bash
ls -lah /usr/share/
```

Typical contents include:

* Application icons.
* Desktop application entries.
* Documentation.
* Manual pages.
* Fonts.
* Localization files.
* Time zone information.
* Shared templates and data files.

### 🖆 `/usr/share/doc/` — Installed Software Documentation

The `/usr/share/doc/` directory contains documentation provided by installed packages.

Inspect it:

```bash
ls -lah /usr/share/doc/
```

Find documentation for a package:

```bash
ls -lah /usr/share/doc/nginx/
```

Documentation may include:

* README files.
* Changelogs.
* Copyright information.
* Configuration examples.
* Package-specific notes.

### 🖆 `/usr/share/man/` — Manual Pages

The `/usr/share/man/` directory stores manual page files.

Typical structure:

```text
/usr/share/man/
├── man1/
├── man2/
├── man3/
├── man4/
├── man5/
├── man6/
├── man7/
└── man8/
```

The manual sections describe different types of documentation.

| Section | Content |
|---|---|
| 1 | User commands |
| 2 | System calls |
| 3 | Library functions |
| 4 | Device files and special files |
| 5 | File formats and configuration files |
| 6 | Games |
| 7 | Miscellaneous conventions and overviews |
| 8 | System administration commands |

Open a manual page:

```bash
man ls
man 2 open
man 5 passwd
man 8 useradd
```

Find related manual pages:

```bash
man -k filesystem
```

### 🖆 `/usr/include/` — Development Header Files

The `/usr/include/` directory contains header files used by C and C++ programs.

Examples:

```text
/usr/include/
├── stdio.h
├── stdlib.h
├── string.h
├── sys/
└── linux/
```

Inspect it:

```bash
ls -lah /usr/include/
```

Example C program:

```c
#include <stdio.h>

int main(void) {
    printf("Hello from Linux!\n");
    return 0;
}
```

Compile:

```bash
gcc main.c -o main
```

Development packages provide the headers and related files required for compilation.

### 🖆 `/usr/src/` — Source Code

The `/usr/src/` directory can contain source code and source-related files.

Examples:

```text
/usr/src/
├── linux-headers-*/
├── linux-source-*/
└── application/
```

Inspect it:

```bash
ls -lah /usr/src/
```

Kernel headers are commonly installed here or under distribution-specific paths within this directory.

They are useful when compiling kernel modules and software that interfaces with kernel facilities.

### 🖆 `/usr/local/` — Locally Installed Software

The `/usr/local/` directory is intended for software installed locally by the system administrator.

Typical structure:

```text
/usr/local/
├── bin/
├── etc/
├── games/
├── include/
├── lib/
├── sbin/
├── share/
└── src/
```

Inspect it:

```bash
ls -lah /usr/local/
```

Install a custom executable:

```bash
sudo install -m 755 my-tool /usr/local/bin/my-tool
```

Execute it:

```bash
my-tool
```

This directory helps separate locally managed software from distribution-managed packages.

### 🖆 `/usr/games/` — Game Executables

The `/usr/games/` directory is a conventional location for some game executables.

Inspect it:

```bash
ls -lah /usr/games/
```

It may not exist on systems without installed games.

# 🗁 Essential Linux Concepts Related to `/usr`

### 🖆 The Unified `/usr` Layout

Modern Linux distributions commonly use a unified `/usr` layout.

Historically, important directories existed separately:

```text
/bin/
/sbin/
/lib/
/usr/bin/
/usr/sbin/
/usr/lib/
```

Modern systems often make the traditional directories symbolic links into `/usr`.

For example:

```text
/bin  -> /usr/bin
/sbin -> /usr/sbin
/lib  -> /usr/lib
```

Inspect these paths:

```bash
ls -ld /bin /sbin /lib /usr/bin /usr/sbin /usr/lib
```

The exact links depend on the distribution and architecture.

### 🖆 Why Unified `/usr` Exists

The unified layout simplifies software management and system organization.

Benefits include:

* A centralized hierarchy for installed software.
* Simpler package management.
* Consistent filesystem structure.
* Easier sharing of installed software.
* Reduced duplication between traditional system directories.

It also influences how Linux systems are booted and how early userspace tools access system binaries.

### 🖆 Executable Search Path

Linux shells use the `PATH` environment variable to locate executable commands.

Inspect it:

```bash
echo "$PATH"
```

Example:

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

When a user enters:

```bash
git
```

The shell searches the directories listed in `PATH` in order until it finds an executable named `git`.

Check the resolved command:

```bash
command -v git
```

List each search directory:

```bash
echo "$PATH" | tr ':' '\n'
```

### 🖆 Add a Local Executable Directory to PATH

For a temporary change:

```bash
export PATH="/usr/local/bin:$PATH"
```

To make it persistent for a user, add the setting to an appropriate shell startup file, such as `~/.profile` or `~/.bashrc`, depending on the shell and session type.

Example:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Verify:

```bash
echo "$PATH"
```

### 🖆 Symbolic Links and Executables

Some executable paths are symbolic links.

Inspect one:

```bash
ls -l /usr/bin/python3
```

Resolve its final target:

```bash
readlink -f /usr/bin/python3
```

Inspect the resolved file:

```bash
file "$(readlink -f /usr/bin/python3)"
```

Symbolic links allow distributions to manage versioned executables and compatibility paths.

### 🖆 Package Management and `/usr`

Package managers commonly install and maintain files under `/usr`.

Examples:

```text
/usr/bin/
/usr/sbin/
/usr/lib/
/usr/share/
/usr/include/
```

On Debian-based systems:

```bash
dpkg -L git
```

On RPM-based systems:

```bash
rpm -ql git
```

These commands list files installed by a package.

Avoid manually replacing or deleting package-managed files because doing so can cause inconsistencies during updates and package operations.

# 🗁 Managing Software Under `/usr`

### 🖆 Find an Executable

Use:

```bash
command -v python3
```

Or:

```bash
whereis python3
```

`whereis` can locate binary, source, and manual-page files associated with a command.

### 🖆 Identify a File's Package

Debian-based systems:

```bash
dpkg -S /usr/bin/python3
```

RPM-based systems:

```bash
rpm -qf /usr/bin/python3
```

This helps identify which package manages a file.

### 🖆 Inspect Executable Dependencies

Use:

```bash
ldd /usr/bin/python3
```

This displays shared library dependencies for dynamically linked executables.

For a more detailed ELF inspection:

```bash
readelf -d /usr/bin/python3
```

Not every executable is dynamically linked, and `ldd` should not be used indiscriminately on untrusted executables.

### 🖆 Find Large Directories

Check the size of major `/usr` directories:

```bash
sudo du -h --max-depth=1 /usr | sort -hr
```

Check available filesystem space:

```bash
df -h /usr
```

If `/usr` shares a filesystem with `/`, inspect the root filesystem instead.

### 🖆 Find Large Files

Find files larger than 100 MB:

```bash
sudo find /usr -type f -size +100M -print
```

Display their sizes:

```bash
sudo find /usr -type f -size +100M -exec du -h {} \;
```

Review package ownership before attempting any cleanup.

# 🗁 `/usr` in Software Development

### 🖆 Compilers and Development Tools

Development tools are commonly installed under `/usr/bin/`.

Examples:

```bash
command -v gcc
command -v g++
command -v make
command -v python3
command -v node
command -v git
```

Inspect their locations:

```bash
ls -l /usr/bin/gcc
ls -l /usr/bin/python3
```

### 🖆 C and C++ Development

C and C++ development commonly uses:

* `/usr/bin/` for compilers and build tools.
* `/usr/include/` for headers.
* `/usr/lib/` for libraries.
* `/usr/share/` for supporting resources.

Compile a program:

```bash
gcc main.c -o main
```

Inspect compiler version:

```bash
gcc --version
```

Inspect available compiler include paths:

```bash
gcc -E -x c - -v < /dev/null
```

### 🖆 Python Development

Python interpreters and distribution-managed packages may use several locations under `/usr`.

Examples:

```text
/usr/bin/python3
/usr/lib/python3/
/usr/lib/python3/dist-packages/
```

Inspect Python:

```bash
python3 --version
command -v python3
```

Inspect module search paths:

```bash
python3 -c "import sys; print('\n'.join(sys.path))"
```

Avoid manually modifying distribution-managed Python files. Use virtual environments for project-specific dependencies.

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

### 🖆 Node.js Development

Node.js installations may place executables and libraries under `/usr`.

Inspect Node.js:

```bash
command -v node
node --version
```

Inspect npm:

```bash
command -v npm
npm --version
```

The exact installation layout depends on the package manager and installation method.

Project-specific dependencies normally belong in the project directory rather than directly inside `/usr`.

### 🖆 Custom Software Installation

Locally managed programs are commonly installed under `/usr/local/`.

Example:

```text
/usr/local/
├── bin/
│   └── custom-tool
├── lib/
│   └── custom-library/
└── share/
    └── custom-tool/
```

A custom executable can be installed with:

```bash
sudo install -m 755 custom-tool /usr/local/bin/custom-tool
```

Verify:

```bash
command -v custom-tool
```

### 🖆 Application Deployment Considerations

A production Linux application may use several filesystem locations:

```text
/usr/bin/                  Distribution-managed executables
/usr/local/bin/            Locally installed executables
/opt/application/          Optional third-party software
/etc/application/          Configuration
/var/lib/application/      Persistent application data
/var/log/application/      Application logs
/run/application/          Runtime files
```

This separation improves maintainability, security, and operational management.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore `/usr`

Run:

```bash
ls -lah /usr
find /usr -maxdepth 1 -type d
```

Identify the purpose of at least eight directories.

### 🖆 Exercise: Explore Executables

Run:

```bash
command -v bash
command -v git
command -v python3
command -v ssh
```

Inspect the files:

```bash
file /usr/bin/bash
file /usr/bin/git
```

### 🖆 Exercise: Explore Shared Libraries

Run:

```bash
ls -lah /usr/lib/
ldd /usr/bin/ls
```

Identify at least three shared library dependencies.

### 🖆 Exercise: Explore Documentation

Run:

```bash
ls -lah /usr/share/doc/
ls -lah /usr/share/man/
man 1 ls
```

Find documentation for an installed application.

### 🖆 Exercise: Explore Development Headers

Run:

```bash
ls -lah /usr/include/
find /usr/include -maxdepth 1 -type f
```

Identify common C standard library header files.

### 🖆 Exercise: Explore `/usr/local`

Run:

```bash
ls -lah /usr/local/
find /usr/local -maxdepth 2 -type d
```

Determine whether the system contains locally installed software.

### 🖆 Exercise: Understand PATH

Run:

```bash
echo "$PATH"
echo "$PATH" | tr ':' '\n'
command -v git
```

Explain how the shell finds executable commands.

### 🖆 Exercise: Inspect Package Ownership

On Debian-based systems:

```bash
dpkg -S /usr/bin/bash
dpkg -L bash
```

On RPM-based systems:

```bash
rpm -qf /usr/bin/bash
rpm -ql bash
```

Identify the package that owns the executable and list some of its installed files.

### 🖆 Exercise: Create a Local Command

Create a script:

```bash
nano hello-linux
```

Add:

```bash
#!/usr/bin/env bash

echo "Hello from /usr/local/bin!"
echo "Current user: $(whoami)"
echo "Current directory: $(pwd)"
```

Install it:

```bash
sudo install -m 755 hello-linux /usr/local/bin/hello-linux
```

Execute it:

```bash
hello-linux
```

Inspect its installation:

```bash
command -v hello-linux
ls -l /usr/local/bin/hello-linux
```

Remove the test executable when finished:

```bash
sudo rm /usr/local/bin/hello-linux
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the primary purpose of `/usr`?
2. Why does `/usr` not represent users' home directories?
3. What is stored under `/usr/bin/`?
4. What is the traditional purpose of `/usr/sbin/`?
5. What are shared libraries?
6. What is the purpose of `/usr/share/`?
7. Where are manual pages commonly stored?
8. What information is available in manual section 5?
9. What is the purpose of `/usr/include/`?
10. Why is `/usr/local/` useful?
11. What is the unified `/usr` layout?
12. Why are `/bin` and `/usr/bin` sometimes symbolic-link equivalents?
13. How does the `PATH` environment variable work?
14. What is the difference between `/usr` and `/opt`?
15. How can you identify which package owns an executable?
16. What does `ldd` display?
17. Why should package-managed files not be manually deleted?
18. Where should project-specific Python dependencies normally be installed?
19. What is the difference between `/usr/bin/` and `/usr/local/bin/`?
20. How does `/usr` contribute to Linux software deployment?

# 🗁 Key Takeaways

* `/usr` contains most installed user-space programs and shared resources.
* `/usr/bin/` contains general user commands and applications.
* `/usr/sbin/` commonly contains system administration commands.
* `/usr/lib/` contains libraries and supporting program files.
* `/usr/share/` stores architecture-independent resources.
* `/usr/include/` contains development header files.
* `/usr/share/man/` contains manual pages.
* `/usr/local/` is intended for locally installed software.
* Modern Linux distributions commonly use a unified `/usr` layout.
* The `PATH` variable determines where the shell searches for executable commands.
* Package managers maintain many files under `/usr`.
* `command -v`, `file`, `ldd`, `dpkg`, and `rpm` help inspect installed software.
* Project dependencies should generally remain isolated from distribution-managed software.
* Separating executable files, configuration, persistent data, and logs improves application management.
