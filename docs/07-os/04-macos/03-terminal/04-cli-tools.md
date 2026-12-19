# macOS Command-Line Tools

macOS provides a Unix-based command-line environment that allows users to manage files, inspect system information, control processes, configure networking, and automate administrative tasks.

The command-line environment is particularly useful for software developers, system administrators, and power users.

macOS command-line tools include:

* Built-in Unix utilities.
* macOS-specific administrative commands.
* Apple developer tools.
* Package-manager-installed utilities.
* Shell scripting and automation tools.

This document covers practical command-line utilities used in macOS administration and development.

# 🗁 Command-Line Tool Categories

| Category | Purpose | Examples |
|---|---|---|
| File management | Manage files and directories | `ls`, `cp`, `mv`, `rm` |
| Text processing | Search and transform text | `grep`, `sed`, `awk` |
| System information | Inspect operating system details | `sw_vers`, `uname`, `system_profiler` |
| Process management | Inspect and control processes | `ps`, `top`, `kill` |
| Disk management | Inspect disks and filesystems | `diskutil`, `df`, `du` |
| Networking | Diagnose network connections | `ifconfig`, `networksetup`, `scutil` |
| User administration | Manage users and permissions | `id`, `dscl`, `chmod` |
| Software management | Manage software packages | `softwareupdate`, `brew` |
| Development | Build and manage software | `xcodebuild`, `git`, `clang` |

# 🗁 Command-Line Tool Locations

macOS stores system executables in several directories.

Common locations include:

```text
/
|
+-- bin/
|   +-- Common Unix commands
|
+-- sbin/
|   +-- System administration commands
|
+-- usr/
|   |
|   +-- bin/
|   |   +-- Additional command-line utilities
|   |
|   +-- sbin/
|   |   +-- Administrative utilities
|   |
|   +-- lib/
|   +-- share/
|
+-- System/
|   +-- Library/
|
+-- Applications/
|
+-- opt/
|   +-- Third-party package installations
```

Apple protects important system locations through security mechanisms such as System Integrity Protection and the signed system volume.

Third-party tools installed through Homebrew are generally located under its installation prefix.

Find a command:

```zsh
command -v git
```

Find all matching command locations:

```zsh
type -a python3
```

Inspect an executable:

```zsh
file /usr/bin/sw_vers
```

# 🗁 Getting Help

Command-line tools commonly provide built-in documentation.

Display a command's manual:

```zsh
man ls
```

Search manual page descriptions:

```zsh
man -k network
```

Display command usage:

```zsh
ls --help
```

Not every macOS utility supports GNU-style `--help`. Use its manual page when available.

Display a command's manual page section:

```zsh
man 1 ls
```

Search within a manual page:

```text
/keyword
```

Navigate manual pages:

* `Space` — next page.
* `b` — previous page.
* `/` — search.
* `n` — next search match.
* `q` — quit.

# 🗁 File and Directory Management

macOS includes standard Unix commands for managing files and directories.

Display directory contents:

```zsh
ls
```

Display detailed information:

```zsh
ls -lah
```

Display hidden files:

```zsh
ls -la
```

Create a directory:

```zsh
mkdir projects
```

Create nested directories:

```zsh
mkdir -p projects/web/frontend
```

Create an empty file:

```zsh
touch notes.txt
```

Copy a file:

```zsh
cp source.txt destination.txt
```

Copy a directory recursively:

```zsh
cp -R source-directory destination-directory
```

Move or rename a file:

```zsh
mv old-name.txt new-name.txt
```

Remove a file:

```zsh
rm notes.txt
```

Remove a directory and its contents:

```zsh
rm -R old-directory
```

Display the current directory:

```zsh
pwd
```

Change directories:

```zsh
cd ~/Documents
```

# 🗁 Finding Files

The `find` command searches directory hierarchies.

Find files by name:

```zsh
find ~/Documents -name "*.pdf"
```

Find directories:

```zsh
find ~/Projects -type d
```

Find regular files:

```zsh
find ~/Projects -type f
```

Find files modified within the last seven days:

```zsh
find ~/Documents -type f -mtime -7
```

Find large files:

```zsh
find ~/Downloads -type f -size +100M
```

The `-size` expression supports size suffixes such as `k`, `M`, and `G`.

# 🗁 Spotlight Search with mdfind

macOS uses Spotlight indexing to locate files and metadata.

The `mdfind` command searches the Spotlight index.

Search for a filename:

```zsh
mdfind -name "report.pdf"
```

Search for files containing a particular name:

```zsh
mdfind "project"
```

Search inside a specific directory:

```zsh
mdfind -onlyin ~/Documents "invoice"
```

Display the metadata attributes of a file:

```zsh
mdls ~/Documents/report.pdf
```

Spotlight searches depend on indexing availability and privacy settings.

# 🗁 File Metadata and Attributes

macOS supports extended file attributes.

Display file metadata:

```zsh
stat file.txt
```

List extended attributes:

```zsh
xattr file.txt
```

Display extended attribute values:

```zsh
xattr -l file.txt
```

Read a specific attribute:

```zsh
xattr -p com.apple.quarantine application.app
```

Remove a specific extended attribute:

```zsh
xattr -d com.apple.quarantine file.txt
```

Remove all extended attributes:

```zsh
xattr -c file.txt
```

Extended attributes may contain important metadata. Inspect them before modifying or removing them.

# 🗁 Text Processing

Unix text-processing utilities are useful for inspecting logs, configuration files, and source code.

Display file contents:

```zsh
cat file.txt
```

Display the beginning of a file:

```zsh
head -n 20 file.txt
```

Display the end of a file:

```zsh
tail -n 20 file.txt
```

Follow a growing log file:

```zsh
tail -f application.log
```

Search for a string:

```zsh
grep "error" application.log
```

Search without case sensitivity:

```zsh
grep -i "error" application.log
```

Search recursively:

```zsh
grep -R "TODO" ~/Projects
```

Count matching lines:

```zsh
grep -c "error" application.log
```

Count lines, words, and characters:

```zsh
wc file.txt
```

Display line numbers:

```zsh
nl -ba file.txt
```

# 🗁 Text Transformation with sed

The `sed` utility performs stream editing.

Replace the first matching occurrence on each line:

```zsh
sed 's/old/new/' file.txt
```

Replace all matching occurrences on each line:

```zsh
sed 's/old/new/g' file.txt
```

Display selected lines:

```zsh
sed -n '10,20p' file.txt
```

Delete matching lines from the output:

```zsh
sed '/debug/d' application.log
```

The default behavior prints transformed output without modifying the original file.

For in-place editing on macOS, use an empty backup suffix when no backup is required:

```zsh
sed -i '' 's/old/new/g' file.txt
```

# 🗁 Text Processing with awk

`awk` processes structured text using fields and patterns.

Display the first field:

```zsh
awk '{print $1}' data.txt
```

Display the first and third fields:

```zsh
awk '{print $1, $3}' data.txt
```

Use a custom delimiter:

```zsh
awk -F: '{print $1}' /etc/passwd
```

Filter rows:

```zsh
awk '$3 > 100 {print $1, $3}' data.txt
```

Count lines:

```zsh
awk 'END {print NR}' data.txt
```

`awk` is particularly useful for processing logs, CSV-like data, and command output.

# 🗁 Pipelines and Redirection

Pipelines connect commands by passing standard output from one command to another.

Search running processes:

```zsh
ps aux | grep nginx
```

Count files in a directory:

```zsh
ls -1 | wc -l
```

Sort command output:

```zsh
ls -1 | sort
```

Redirect output to a file:

```zsh
ls -lah > files.txt
```

Append output:

```zsh
date >> log.txt
```

Redirect standard error:

```zsh
command 2> error.log
```

Redirect standard output and standard error together:

```zsh
command > output.log 2>&1
```

Discard output:

```zsh
command > /dev/null 2>&1
```

These techniques are fundamental to shell automation and system troubleshooting.

# 🗁 System Information

macOS provides several commands for identifying operating system and hardware information.

Display macOS version:

```zsh
sw_vers
```

Display kernel information:

```zsh
uname -a
```

Display kernel release:

```zsh
uname -r
```

Display processor architecture:

```zsh
uname -m
```

Display detailed hardware information:

```zsh
system_profiler SPHardwareDataType
```

Display macOS software information:

```zsh
system_profiler SPSoftwareDataType
```

Display available hardware data types:

```zsh
system_profiler -listDataTypes
```

# 🗁 Hardware Information

Use `system_profiler` to inspect hardware components.

Display memory information:

```zsh
system_profiler SPMemoryDataType
```

Display storage information:

```zsh
system_profiler SPStorageDataType
```

Display graphics information:

```zsh
system_profiler SPDisplaysDataType
```

Display USB devices:

```zsh
system_profiler SPUSBDataType
```

Display network hardware:

```zsh
system_profiler SPNetworkDataType
```

For a concise hardware overview:

```zsh
system_profiler SPHardwareDataType
```

The available information varies by Mac model and hardware configuration.

# 🗁 Process Management

The `ps` command displays process information.

Display processes associated with the current terminal:

```zsh
ps
```

Display all processes:

```zsh
ps aux
```

Display a process tree:

```zsh
ps -axo pid,ppid,stat,command
```

Find a process by name:

```zsh
pgrep -fl Safari
```

Display process details:

```zsh
ps -p 1234 -o pid,ppid,user,%cpu,%mem,command
```

Terminate a process:

```zsh
kill 1234
```

Force termination:

```zsh
kill -9 1234
```

Send a termination signal by process name:

```zsh
pkill process-name
```

Use normal termination signals before force termination whenever possible.

# 🗁 Real-Time Process Monitoring

The `top` command provides real-time process information.

Start monitoring:

```zsh
top
```

Display a selected number of processes:

```zsh
top -l 1 -n 10
```

Display process information for a specific process:

```zsh
top -pid 1234
```

Useful information includes:

* Process ID.
* CPU utilization.
* Memory usage.
* Process state.
* Number of threads.
* System load.
* Overall CPU activity.

Press `q` to exit the interactive display.

# 🗁 Memory Information

macOS provides commands for inspecting memory pressure and virtual memory.

Display virtual memory statistics:

```zsh
vm_stat
```

Display memory pressure:

```zsh
memory_pressure
```

Display swap usage:

```zsh
sysctl vm.swapusage
```

Display physical memory information:

```zsh
sysctl hw.memsize
```

The `hw.memsize` value is reported in bytes.

Memory statistics are useful for investigating performance problems and understanding memory utilization.

# 🗁 Disk and Storage Management

The `diskutil` utility manages disks, partitions, and volumes.

List disks and partitions:

```zsh
diskutil list
```

Display information about a disk:

```zsh
diskutil info disk0
```

Display mounted filesystems:

```zsh
mount
```

Display filesystem disk usage:

```zsh
df -h
```

Display directory sizes:

```zsh
du -sh ~/Documents
```

Display sizes of immediate subdirectories:

```zsh
du -sh ~/Documents/*
```

Display APFS container information:

```zsh
diskutil apfs list
```

The `diskutil` utility supports operations that can modify or erase storage devices. Verify the target disk and operation before performing changes.

# 🗁 Disk Activity

The `iostat` utility displays input/output statistics.

Display disk statistics:

```zsh
iostat
```

Display repeated statistics at five-second intervals:

```zsh
iostat 5
```

Display three reports with a five-second interval:

```zsh
iostat 5 3
```

Display disk statistics in a more detailed format:

```zsh
iostat -d
```

Disk activity information helps identify storage-related performance bottlenecks.

# 🗁 Network Interface Configuration

The `ifconfig` utility displays and configures network interfaces.

Display all interfaces:

```zsh
ifconfig
```

Display a specific interface:

```zsh
ifconfig en0
```

Display active interfaces:

```zsh
ifconfig -l
```

Display the loopback interface:

```zsh
ifconfig lo0
```

Common interface names include:

* `en0` — commonly a primary network interface.
* `en1` — another network interface on some systems.
* `lo0` — loopback interface.
* `awdl0` — Apple Wireless Direct Link interface.

Interface names vary depending on hardware and macOS configuration.

# 🗁 Network Configuration with networksetup

The `networksetup` command manages macOS network service configuration.

List network services:

```zsh
networksetup -listallnetworkservices
```

List hardware ports:

```zsh
networksetup -listallhardwareports
```

Display Wi-Fi configuration:

```zsh
networksetup -getinfo Wi-Fi
```

Display configured DNS servers:

```zsh
networksetup -getdnsservers Wi-Fi
```

Display the current network location:

```zsh
networksetup -getcurrentlocation
```

Network configuration commands can change system settings. Use administrative privileges when required.

# 🗁 Network Diagnostics

macOS includes several utilities for network troubleshooting.

Display IP configuration:

```zsh
ipconfig getifaddr en0
```

Display the router address:

```zsh
route -n get default
```

Test connectivity:

```zsh
ping -c 4 apple.com
```

Trace a network route:

```zsh
traceroute apple.com
```

Inspect DNS resolution:

```zsh
dig apple.com
```

Inspect DNS configuration:

```zsh
scutil --dns
```

Inspect listening TCP and UDP sockets:

```zsh
netstat -an
```

Inspect active network connections:

```zsh
lsof -i -n -P
```

These utilities help investigate DNS, routing, connectivity, and port-related problems.

# 🗁 Wi-Fi Management

macOS includes commands for inspecting wireless network information.

Display the Wi-Fi interface configuration:

```zsh
networksetup -getinfo Wi-Fi
```

Display available wireless network hardware ports:

```zsh
networksetup -listallhardwareports
```

Use the `airport` utility only when available on the installed macOS version. Its historical command-line interface has been deprecated and is not a reliable long-term administration interface.

For supported wireless diagnostics, use Apple's Wireless Diagnostics application:

```zsh
open -a "Wireless Diagnostics"
```

You can also inspect Wi-Fi information through System Settings.

# 🗁 User and Group Information

macOS provides directory-service commands for account information.

Display the current username:

```zsh
whoami
```

Display user identity and group memberships:

```zsh
id
```

Display the current user's groups:

```zsh
groups
```

Display logged-in users:

```zsh
who
```

Display login history:

```zsh
last
```

Inspect a local user record:

```zsh
dscl . -read /Users/username
```

List local user records:

```zsh
dscl . -list /Users
```

The Directory Service command-line utility is useful for inspecting macOS account records.

# 🗁 File Permissions

macOS uses standard Unix permission bits and ownership.

Display file permissions:

```zsh
ls -l file.txt
```

Change file permissions:

```zsh
chmod 644 file.txt
```

Make a script executable:

```zsh
chmod +x script.sh
```

Change file ownership:

```zsh
sudo chown username:staff file.txt
```

Display file ownership and metadata:

```zsh
stat file.txt
```

The `chmod`, `chown`, and related commands should be used with a clear understanding of their effects.

# 🗁 Software Updates

The `softwareupdate` utility manages macOS software updates.

List available updates:

```zsh
softwareupdate --list
```

Install all available updates:

```zsh
sudo softwareupdate --install --all
```

Install a specific update by its label:

```zsh
sudo softwareupdate --install "UPDATE-LABEL"
```

Restart automatically when required:

```zsh
sudo softwareupdate --install --all --restart
```

Inspect the utility's supported options:

```zsh
softwareupdate --help
```

Update availability and installation behavior depend on the macOS version and update policy.

# 🗁 Developer Command-Line Tools

Apple provides developer tools through Xcode and the Command Line Tools for Xcode package.

Check whether the developer tools are installed:

```zsh
xcode-select -p
```

Display the selected developer directory:

```zsh
xcode-select -print-path
```

Install Command Line Tools when needed:

```zsh
xcode-select --install
```

Display the Xcode version:

```zsh
xcodebuild -version
```

Display the active developer directory:

```zsh
xcode-select -p
```

The developer tools provide utilities such as:

* `clang` — C, C++, and Objective-C compiler.
* `git` — version control system.
* `make` — build automation utility.
* `xcodebuild` — Xcode project build tool.
* `codesign` — code-signing utility.
* `xcrun` — developer tool launcher.

Some tools require a full Xcode installation rather than only the standalone Command Line Tools package.

# 🗁 Compiler and Build Tools

Compile a C program with Clang:

```zsh
clang main.c -o application
```

Execute the compiled program:

```zsh
./application
```

Check the Clang version:

```zsh
clang --version
```

Build an Xcode project:

```zsh
xcodebuild -list
```

Build a project using a selected scheme:

```zsh
xcodebuild -scheme MyApp build
```

Run a Makefile-based build:

```zsh
make
```

These tools support native macOS development and cross-platform programming workflows.

# 🗁 macOS System Administration Commands

Several commands provide access to macOS-specific administrative functions.

Display system uptime:

```zsh
uptime
```

Display the current date and time:

```zsh
date
```

Display the hostname:

```zsh
hostname
```

Display power-management settings:

```zsh
pmset -g
```

Display power-management assertions:

```zsh
pmset -g assertions
```

Display system configuration:

```zsh
system_profiler SPSoftwareDataType
```

Display launch services information:

```zsh
launchctl list
```

These commands are useful for diagnosing startup, power, and background-service behavior.

# 🗁 Open Applications and Files

The `open` command interacts with macOS applications and file associations.

Open a file using its default application:

```zsh
open document.pdf
```

Open a directory in Finder:

```zsh
open ~/Documents
```

Open a specific application:

```zsh
open -a Safari
```

Open a URL:

```zsh
open https://developer.apple.com
```

Open a file with a specific application:

```zsh
open -a TextEdit notes.txt
```

This command provides a convenient bridge between the terminal and the graphical macOS environment.

# 🗁 Command-Line Automation

Shell scripts combine command-line utilities into repeatable tasks.

Create a script:

```zsh
#!/bin/zsh

echo "System Information"

echo "macOS Version:"
sw_vers -productVersion

echo "Architecture:"
uname -m

echo "Hostname:"
hostname

echo "Uptime:"
uptime
```

Save the file as:

```text
system-info.zsh
```

Make it executable:

```zsh
chmod +x system-info.zsh
```

Run the script:

```zsh
./system-info.zsh
```

Use a scheduled automation mechanism such as `launchd` when a script must run automatically at a defined time or system event.

# 🗁 Useful Command-Line Tool Combinations

Combine commands to perform practical administrative tasks.

Find large files:

```zsh
find ~/Downloads -type f -size +100M -print
```

Find recently modified files:

```zsh
find ~/Projects -type f -mtime -1 -print
```

Search application logs for errors:

```zsh
grep -i "error" application.log | tail -n 20
```

Display the ten largest files in a directory tree:

```zsh
du -ah ~/Documents | sort -hr | head -n 10
```

Find a process using a TCP port:

```zsh
lsof -nP -iTCP:3000 -sTCP:LISTEN
```

Display IP addresses:

```zsh
ifconfig | grep "inet "
```

Display installed Homebrew packages:

```zsh
brew list --formula
```

These combinations demonstrate how small Unix utilities can be connected to solve larger tasks.

# 🗁 Practical Exercises

1. Inspect the macOS version, kernel version, and processor architecture.
2. Explore the locations of common system executables.
3. Use `man` to read the documentation for `diskutil`.
4. Create a directory structure using `mkdir -p`.
5. Find PDF files inside the Documents directory.
6. Search application logs using `grep`.
7. Extract selected columns from a text file using `awk`.
8. Replace text using `sed`.
9. Inspect running processes using `ps` and `top`.
10. Display memory pressure using `memory_pressure`.
11. Inspect disks and APFS containers using `diskutil`.
12. Diagnose DNS and connectivity problems using `dig` and `ping`.
13. Inspect network services using `networksetup`.
14. Check available macOS software updates.
15. Install the Xcode Command Line Tools if they are not already installed.
16. Write a Zsh script that collects basic system information.

# 🗁 Summary

macOS command-line tools provide a comprehensive interface for operating system administration and software development.

Important tool categories include:

* File and directory management.
* File discovery and metadata inspection.
* Text processing.
* System and hardware information.
* Process and memory monitoring.
* Disk and storage management.
* Network configuration and diagnostics.
* User and permission administration.
* Software updates.
* Developer tools and compilation.
* Application launching and automation.

Understanding these utilities makes macOS administration more efficient and provides a strong foundation for troubleshooting and automation.
