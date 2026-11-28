# 🗁 macOS

macOS is Apple's Unix-based desktop operating system designed for Mac computers. It provides a graphical desktop environment, command-line tools, system services, security features, and development frameworks.

macOS is built on Darwin, which combines the XNU kernel, BSD components, and other technologies.

# 🗁 What Is macOS?

macOS is the operating system that manages Mac hardware and provides an environment for applications and users.

Its major responsibilities include:

* Hardware and device management.
* Process and memory management.
* Filesystem and storage management.
* User accounts and permissions.
* Networking and internet connectivity.
* Application execution.
* System security and privacy.
* Software installation and updates.

# 🗁 macOS Architecture

macOS uses a layered architecture consisting of hardware, kernel-level components, system frameworks, and user applications.

```text
+--------------------------------------+
|             Applications             |
|     Safari, Xcode, Finder, Terminal   |
+--------------------------------------+
|          Application Frameworks      |
|       Cocoa, SwiftUI, Core Services   |
+--------------------------------------+
|             System Services          |
|     launchd, WindowServer, Security   |
+--------------------------------------+
|             Darwin                    |
|       BSD, I/O Kit, XNU Kernel         |
+--------------------------------------+
|              Hardware                 |
|       Apple Silicon / Mac Hardware    |
+--------------------------------------+
```

### 🖆 Darwin

Darwin is the open-source core operating system underlying macOS.

It includes:

* XNU kernel.
* BSD userland components.
* Networking infrastructure.
* Process management.
* Memory management.
* Filesystem interfaces.
* Device and hardware support.

### 🖆 XNU Kernel

XNU is the hybrid kernel used by Darwin.

It combines technologies from:

* Mach microkernel.
* BSD kernel components.
* I/O Kit device-driver framework.

### 🖆 System Frameworks

System frameworks provide APIs that applications use to access operating-system functionality.

Examples include:

| Framework | Purpose |
|---|---|
| Foundation | Core application data types and services |
| AppKit | macOS graphical user interfaces |
| SwiftUI | Declarative user-interface development |
| Core Foundation | Low-level application services |
| Core Graphics | 2D graphics rendering |
| Core Data | Data persistence and object management |
| Security | Cryptographic and security services |

# 🗁 macOS Editions and Releases

Apple develops macOS for Mac computers and periodically releases major versions and security updates.

Major macOS release names include:

| Release | Version |
|---|---|
| Mac OS X Cheetah | 10.0 |
| Mac OS X Tiger | 10.4 |
| Mac OS X Leopard | 10.5 |
| Mac OS X Snow Leopard | 10.6 |
| OS X Mavericks | 10.9 |
| OS X Yosemite | 10.10 |
| macOS Sierra | 10.12 |
| macOS High Sierra | 10.13 |
| macOS Mojave | 10.14 |
| macOS Catalina | 10.15 |
| macOS Big Sur | 11 |
| macOS Monterey | 12 |
| macOS Ventura | 13 |
| macOS Sonoma | 14 |
| macOS Sequoia | 15 |
| macOS Tahoe | 26 |

# 🗁 macOS User Interface

macOS provides a graphical desktop environment designed around windows, menus, applications, and system controls.

### 🖆 Desktop

The desktop is the primary workspace where users interact with files, folders, windows, and applications.

### 🖆 Finder

Finder is the default file manager.

It provides:

* File and folder navigation.
* File copying and moving.
* Search functionality.
* External drive access.
* Network share access.
* File preview.
* Trash management.

### 🖆 Dock

The Dock provides quick access to applications, folders, and minimized windows.

### 🖆 Menu Bar

The menu bar provides application menus and system controls.

### 🖆 System Settings

System Settings is the central interface for configuring macOS.

It includes:

* Network settings.
* Display configuration.
* Privacy and security.
* Users and groups.
* Keyboard and mouse settings.
* Software updates.
* Storage management.

# 🗁 macOS Command-Line Environment

macOS includes a Unix-style command-line environment.

The default interactive shell on modern macOS installations is Zsh.

Common command-line tools include:

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls` | List directory contents |
| `cd` | Change directory |
| `mkdir` | Create directories |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `cat` | Display file contents |
| `grep` | Search text |
| `find` | Locate files |
| `ps` | Display processes |
| `top` | Monitor processes |
| `networksetup` | Manage network configuration |
| `diskutil` | Manage disks and volumes |
| `launchctl` | Manage launch services |

Open Terminal:

```bash
open -a Terminal
```

Check the default shell:

```bash
echo "$SHELL"
```

Check the shell version:

```bash
zsh --version
```

# 🗁 macOS Filesystem Overview

macOS uses APFS (Apple File System) as its modern default filesystem.

Important filesystem concepts include:

* Volumes and containers.
* Files and directories.
* Filesystem permissions.
* Symbolic links.
* File metadata.
* Snapshots.
* Encryption.

Common filesystem locations:

| Path | Purpose |
|---|---|
| `/` | Filesystem root |
| `/Applications` | System-wide applications |
| `/System` | Protected operating-system components |
| `/Library` | System-wide support files and configuration |
| `/Users` | User home directories |
| `/Volumes` | Mounted volumes |
| `/private` | Private system data |
| `/usr` | Unix tools and resources |
| `/bin` | Essential command-line utilities |

# 🗁 macOS Security

macOS includes multiple security technologies designed to protect the operating system, applications, and user data.

Important security features include:

| Feature | Purpose |
|---|---|
| Gatekeeper | Controls the execution of downloaded applications |
| System Integrity Protection | Protects critical system components |
| FileVault | Provides full-volume encryption |
| XProtect | Provides built-in malware protection |
| Application Sandbox | Restricts application access to resources |
| TCC | Controls access to sensitive user data and resources |
| Secure Boot | Helps verify the integrity of the startup process |

# 🗁 macOS Software Management

macOS supports several methods of installing and managing software.

Common installation methods include:

* Mac App Store.
* Downloaded application packages.
* DMG disk images.
* PKG installers.
* Homebrew package manager.
* Xcode command-line tools.

Homebrew is a popular third-party package manager for macOS.

Example:

```bash
brew install git
brew install node
brew install wget
```

# 🗁 macOS Development Environment

macOS is widely used for software development.

Important development tools include:

| Tool | Purpose |
|---|---|
| Xcode | Apple's integrated development environment |
| Swift | Apple's programming language |
| Xcode Command Line Tools | Compilers and development utilities |
| Homebrew | Package management |
| Git | Version control |
| Terminal | Command-line interface |
| Visual Studio Code | Source-code editor |
| Docker Desktop | Container development environment |

# 🗁 macOS Administration

System administrators can manage macOS through graphical utilities, command-line tools, configuration profiles, and management frameworks.

Common administrative tasks include:

* Creating and managing user accounts.
* Configuring network interfaces.
* Managing storage volumes.
* Installing software.
* Managing background services.
* Monitoring processes.
* Reviewing system logs.
* Configuring security settings.
* Managing software updates.

Useful commands:

```bash
sw_vers
```

```bash
system_profiler SPHardwareDataType
```

```bash
diskutil list
```

```bash
launchctl list
```

# 🗁 Learning Objectives

After completing this macOS curriculum, you should be able to:

* Explain macOS architecture and the Darwin operating-system foundation.
* Understand the XNU kernel and its major components.
* Navigate the macOS graphical environment.
* Use Terminal and the Zsh shell.
* Understand APFS, volumes, and filesystem structure.
* Manage users, permissions, and processes.
* Understand launchd and macOS background services.
* Configure network settings and troubleshoot connectivity.
* Set up a macOS development environment.
* Perform basic macOS administration and maintenance.
