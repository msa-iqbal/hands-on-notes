# Linux Commands Reference

Linux commands provide a powerful interface for interacting with the operating system, managing files, controlling processes, configuring networks, administering services, and automating system tasks.

This reference covers commonly used Linux commands with practical syntax, options, examples, and administrative workflows. It is intended for developers, system administrators, DevOps engineers, and Linux users who work with servers, desktops, containers, and cloud environments.

# 🗁 Command-Line Basics

Linux commands are generally executed through a shell such as Bash or Zsh.

The basic command structure is:

```bash
command [options] [arguments]
```

| Component | Description |
|---|---|
| `command` | Executable or shell built-in to run |
| `options` | Flags that modify command behavior |
| `arguments` | Files, directories, values, or other input |

Example:

```bash
ls -lah /var/log
```

* `ls` is the command.
* `-l` displays detailed information.
* `-a` includes hidden entries.
* `-h` displays human-readable file sizes.
* `/var/log` is the target directory.

# 🗁 Getting Help

Linux provides several ways to inspect command documentation and usage.

| Command | Purpose | Example |
|---|---|---|
| `man` | Opens the manual page | `man ls` |
| `info` | Opens GNU documentation | `info coreutils` |
| `--help` | Displays command help | `cp --help` |
| `help` | Displays shell built-in help | `help cd` |
| `type` | Identifies a command type | `type ls` |
| `which` | Locates an executable through `PATH` | `which python3` |
| `command -v` | Resolves a command name | `command -v git` |
| `whereis` | Locates binary, source, and manual files | `whereis bash` |
| `apropos` | Searches manual descriptions | `apropos network` |

Examples:

```bash
man 5 passwd
man 8 systemctl
ls --help
type cd
command -v python3
```

Manual pages are divided into sections:

| Section | Content |
|---|---|
| 1 | User commands |
| 2 | System calls |
| 3 | Library functions |
| 4 | Device files |
| 5 | File formats and configuration |
| 6 | Games |
| 7 | Miscellaneous conventions |
| 8 | System administration commands |

# 🗁 Navigation Commands

Navigation commands help you inspect and move through the filesystem.

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Displays the current directory | `pwd` |
| `cd` | Changes the current directory | `cd /var/log` |
| `ls` | Lists directory contents | `ls` |
| `tree` | Displays a directory tree | `tree -L 2` |
| `basename` | Extracts the final component of a path | `basename /var/log/syslog` |
| `dirname` | Extracts the directory component | `dirname /var/log/syslog` |
| `realpath` | Resolves an absolute path | `realpath ./config` |

Common `cd` operations:

```bash
cd /etc             # Absolute path
cd Documents        # Relative path
cd ..               # Parent directory
cd ../..            # Two levels up
cd ~                # Home directory
cd -                # Previous working directory
cd /                # Filesystem root
```

List directory contents:

```bash
ls
ls -l
ls -a
ls -lh
ls -lah
ls -lt
ls -ltr
ls -R
ls -d */
```

Useful options:

| Option | Description |
|---|---|
| `-l` | Long listing format |
| `-a` | Include hidden entries |
| `-h` | Human-readable sizes |
| `-t` | Sort by modification time |
| `-r` | Reverse sorting order |
| `-R` | Recursively list directories |
| `-S` | Sort by file size |
| `-d` | List directories themselves rather than their contents |

# 🗁 File and Directory Management

These commands create, copy, move, rename, and remove filesystem objects.

| Command | Purpose | Example |
|---|---|---|
| `touch` | Creates an empty file or updates timestamps | `touch app.log` |
| `mkdir` | Creates a directory | `mkdir project` |
| `rmdir` | Removes an empty directory | `rmdir old-folder` |
| `cp` | Copies files and directories | `cp source.txt backup.txt` |
| `mv` | Moves or renames files | `mv old.txt new.txt` |
| `rm` | Removes files and directories | `rm old.txt` |
| `install` | Copies files and sets attributes | `install -m 644 app.conf /tmp/` |
| `ln` | Creates links | `ln source.txt link.txt` |
| `readlink` | Reads a symbolic link target | `readlink shortcut` |
| `stat` | Displays file metadata | `stat app.log` |
| `file` | Identifies file content type | `file archive.tar` |

### 🖆 Creating Directories

```bash
mkdir project
mkdir project/src
mkdir -p project/src/components
mkdir -p project/{src,tests,docs,config}
```

The `-p` option creates missing parent directories and does not report an error when the target directory already exists.

### 🖆 Copying Files

```bash
cp source.txt destination.txt
cp source.txt /tmp/
cp -v source.txt destination.txt
cp -i source.txt destination.txt
cp -r source-directory/ backup-directory/
cp -a source-directory/ backup-directory/
cp -u source.txt destination.txt
```

| Option | Description |
|---|---|
| `-r` | Copies directories recursively |
| `-a` | Archive mode; preserves important attributes |
| `-v` | Displays copied files |
| `-i` | Prompts before overwriting |
| `-u` | Copies when the source is newer or the destination is missing |
| `-p` | Preserves mode, ownership, and timestamps where permitted |

### 🖆 Moving and Renaming

```bash
mv old-name.txt new-name.txt
mv report.txt /tmp/
mv -i report.txt /backup/
mv -v old-directory/ new-directory/
```

### 🖆 Removing Files and Directories

```bash
rm temporary.txt
rm -i temporary.txt
rm -f temporary.txt
rm -r old-directory/
rmdir empty-directory/
```

Important distinctions:

* `rm` removes files.
* `rm -r` recursively removes directories and their contents.
* `rm -f` suppresses prompts and ignores nonexistent files.
* `rmdir` removes only empty directories.

# 🗁 Viewing File Contents

Use these commands to inspect text files and application logs.

| Command | Purpose | Example |
|---|---|---|
| `cat` | Prints file contents | `cat config.txt` |
| `tac` | Prints lines in reverse order | `tac app.log` |
| `less` | Interactive file viewer | `less app.log` |
| `more` | Page-by-page viewer | `more app.log` |
| `head` | Displays the beginning of a file | `head -n 20 app.log` |
| `tail` | Displays the end of a file | `tail -n 20 app.log` |
| `nl` | Displays numbered lines | `nl -ba config.txt` |
| `wc` | Counts lines, words, and bytes | `wc -l app.log` |
| `od` | Displays file data in octal or other formats | `od -c file.bin` |
| `xxd` | Displays hexadecimal representation | `xxd file.bin` |

Examples:

```bash
cat /etc/os-release
cat file1.txt file2.txt
less /var/log/syslog
head -n 10 access.log
tail -n 50 error.log
tail -f application.log
tail -F application.log
wc -l application.log
wc -w README.md
wc -c data.json
```

Useful `tail` options:

| Option | Description |
|---|---|
| `-n 20` | Displays the last 20 lines |
| `-f` | Follows file growth |
| `-F` | Follows by filename and retries after rotation or recreation |

Use `less` for large files instead of printing the entire file to the terminal.

# 🗁 Searching Files and Directories

Linux provides several utilities for locating files and searching their contents.

| Command | Purpose | Example |
|---|---|---|
| `find` | Searches filesystem entries | `find /var/log -name "*.log"` |
| `locate` | Searches a filename database | `locate nginx.conf` |
| `grep` | Searches text patterns | `grep "ERROR" app.log` |
| `grep -r` | Searches recursively | `grep -r "TODO" src/` |
| `whereis` | Locates command-related files | `whereis nginx` |

### 🖆 Find Files by Name

```bash
find . -name "config.json"
find . -iname "*.md"
find /var/log -type f -name "*.log"
find /home -type d -name "Downloads"
```

### 🖆 Find Files by Size

```bash
find . -type f -size +100M
find /var/log -type f -size +10M
find . -type f -size -1M
```

### 🖆 Find Files by Modification Time

```bash
find . -type f -mtime -1
find . -type f -mtime +7
find . -type f -mmin -30
```

### 🖆 Find and Execute Actions

```bash
find . -type f -name "*.tmp" -print
find . -type f -name "*.log" -exec ls -lh {} \;
find . -type f -name "*.tmp" -delete
```

The `-delete` action permanently removes matching entries. Inspect the search results before using it.

# 🗁 Text Processing Commands

Text processing utilities are essential for log analysis, configuration management, scripting, and data extraction.

| Command | Purpose | Example |
|---|---|---|
| `grep` | Searches text patterns | `grep "error" app.log` |
| `sed` | Performs stream editing | `sed 's/old/new/g' file.txt` |
| `awk` | Processes structured text | `awk '{print $1}' access.log` |
| `cut` | Extracts fields or character ranges | `cut -d: -f1 /etc/passwd` |
| `sort` | Sorts lines | `sort names.txt` |
| `uniq` | Filters adjacent duplicate lines | `sort names.txt \| uniq` |
| `tr` | Translates or deletes characters | `tr 'a-z' 'A-Z'` |
| `paste` | Merges corresponding lines | `paste first.txt second.txt` |
| `join` | Joins sorted files by a common field | `join users.txt groups.txt` |
| `comm` | Compares sorted files | `comm first.txt second.txt` |
| `split` | Divides files into smaller parts | `split -l 1000 large.txt` |
| `fmt` | Formats paragraph text | `fmt -w 80 notes.txt` |
| `fold` | Wraps long lines | `fold -w 80 file.txt` |

Examples:

```bash
grep -in "failed" application.log
cut -d: -f1 /etc/passwd
sort names.txt
sort names.txt | uniq
sort access.log | uniq -c | sort -nr
tr '[:lower:]' '[:upper:]' < input.txt
```

For detailed pattern matching and transformations, refer to the dedicated grep, sed, and awk command references.

# 🗁 File Permissions and Ownership

Linux uses permission bits and ownership to control access to files and directories.

| Command | Purpose | Example |
|---|---|---|
| `chmod` | Changes permissions | `chmod 644 file.txt` |
| `chown` | Changes ownership | `chown user file.txt` |
| `chgrp` | Changes group ownership | `chgrp developers file.txt` |
| `umask` | Sets default permission mask | `umask 022` |
| `getfacl` | Displays access control lists | `getfacl file.txt` |
| `setfacl` | Modifies access control lists | `setfacl -m u:alice:r file.txt` |
| `namei` | Displays path component permissions | `namei -l /var/www/html` |

### 🖆 Permission Representation

| Permission | Symbol | Numeric Value |
|---|---|---:|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |
| No permission | `-` | 0 |

Example:

```bash
chmod 755 script.sh
chmod 644 config.txt
chmod 700 private-directory
chmod u+x script.sh
chmod g-w shared.txt
chmod -R 755 public-directory
```

Numeric permission breakdown:

```text
755 = rwxr-xr-x
644 = rw-r--r--
700 = rwx------
600 = rw-------
```

### 🖆 Ownership Management

```bash
sudo chown alice file.txt
sudo chown alice:developers file.txt
sudo chgrp developers project/
sudo chown -R www-data:www-data /var/www/html
```

### 🖆 Default Permissions

```bash
umask
umask 022
umask 027
```

The `umask` value removes permission bits from the default permissions requested by applications when creating files and directories. Actual results also depend on the application and filesystem behavior.

# 🗁 User and Group Management

These commands manage local user accounts and groups. Some distributions provide additional account-management tools.

| Command | Purpose | Example |
|---|---|---|
| `whoami` | Displays the current username | `whoami` |
| `id` | Displays user and group IDs | `id alice` |
| `who` | Displays logged-in users | `who` |
| `w` | Shows users and their activity | `w` |
| `users` | Lists logged-in usernames | `users` |
| `useradd` | Creates a user account | `sudo useradd alice` |
| `adduser` | Interactive account creation on supported systems | `sudo adduser alice` |
| `usermod` | Modifies a user account | `sudo usermod -aG developers alice` |
| `userdel` | Deletes a user account | `sudo userdel alice` |
| `passwd` | Changes account passwords | `sudo passwd alice` |
| `groupadd` | Creates a group | `sudo groupadd developers` |
| `groupmod` | Modifies a group | `sudo groupmod -n engineers developers` |
| `groupdel` | Deletes a group | `sudo groupdel developers` |
| `groups` | Displays group memberships | `groups alice` |
| `gpasswd` | Administers group membership | `sudo gpasswd -a alice developers` |
| `chage` | Manages password aging | `sudo chage -l alice` |
| `su` | Switches user identity | `su - alice` |
| `sudo` | Executes commands with elevated privileges | `sudo systemctl status nginx` |

### 🖆 Common User Management Tasks

Create a user:

```bash
sudo adduser alice
```

Create a group:

```bash
sudo groupadd developers
```

Add an existing user to a supplementary group:

```bash
sudo usermod -aG developers alice
```

Check group membership:

```bash
id alice
groups alice
```

Change a user's password:

```bash
sudo passwd alice
```

Inspect password aging information:

```bash
sudo chage -l alice
```

The `-aG` combination is important when adding supplementary groups with `usermod`: `-a` appends the group instead of replacing the existing supplementary group list.

# 🗁 Process Management

Process-management commands help inspect, monitor, signal, and control running applications.

| Command | Purpose | Example |
|---|---|---|
| `ps` | Displays process information | `ps aux` |
| `top` | Interactive process monitor | `top` |
| `htop` | Enhanced interactive process monitor | `htop` |
| `pgrep` | Searches processes by name or attributes | `pgrep nginx` |
| `pkill` | Sends signals to matching processes | `pkill nginx` |
| `kill` | Sends a signal to a process ID | `kill 1234` |
| `killall` | Sends signals to processes by name | `killall firefox` |
| `nice` | Starts a process with a scheduling priority | `nice -n 10 command` |
| `renice` | Changes the priority of a running process | `renice 5 -p 1234` |
| `nohup` | Runs a command immune to terminal hangups | `nohup ./app.sh &` |
| `jobs` | Lists shell background jobs | `jobs -l` |
| `bg` | Resumes a job in the background | `bg %1` |
| `fg` | Brings a job to the foreground | `fg %1` |
| `free` | Displays memory usage | `free -h` |
| `uptime` | Displays system uptime and load averages | `uptime` |

### 🖆 Inspect Processes

```bash
ps
ps aux
ps -ef
ps -u alice
pgrep -a nginx
top
htop
```

### 🖆 Stop Processes

```bash
kill 1234
kill -TERM 1234
kill -KILL 1234
pkill nginx
```

Common signals:

| Signal | Number | Purpose |
|---|---:|---|
| `SIGHUP` | 1 | Hangup |
| `SIGINT` | 2 | Interrupt |
| `SIGQUIT` | 3 | Quit and optionally produce a core dump |
| `SIGKILL` | 9 | Forcefully terminates a process |
| `SIGTERM` | 15 | Requests process termination |
| `SIGSTOP` | 19 on common Linux architectures | Stops a process |

`SIGTERM` is generally preferable for normal termination because the application can handle cleanup. `SIGKILL` cannot be caught or ignored and should be reserved for processes that cannot be stopped otherwise.

### 🖆 Background Execution

```bash
command &
nohup command > output.log 2>&1 &
jobs
fg %1
```

For persistent production workloads, prefer a service manager such as systemd rather than relying on a terminal session.

# 🗁 System Information and Monitoring

These commands provide information about hardware, operating system versions, resource usage, and system activity.

| Command | Purpose | Example |
|---|---|---|
| `uname` | Displays kernel information | `uname -a` |
| `hostname` | Displays or sets the hostname | `hostname` |
| `hostnamectl` | Manages hostname configuration on systemd systems | `hostnamectl` |
| `uptime` | Displays uptime and load averages | `uptime` |
| `date` | Displays or sets system date and time | `date` |
| `timedatectl` | Displays and manages time configuration | `timedatectl` |
| `cal` | Displays a calendar | `cal` |
| `lscpu` | Displays CPU information | `lscpu` |
| `lspci` | Lists PCI devices | `lspci` |
| `lsusb` | Lists USB devices | `lsusb` |
| `lsblk` | Lists block devices | `lsblk` |
| `lshw` | Displays hardware information | `sudo lshw` |
| `free` | Displays memory usage | `free -h` |
| `vmstat` | Reports virtual memory statistics | `vmstat 1` |
| `dmesg` | Displays kernel ring buffer messages | `dmesg -T` |
| `journalctl` | Queries systemd journal logs | `journalctl -b` |
| `sensors` | Displays hardware sensor readings | `sensors` |
| `inxi` | Displays summarized system information | `inxi -F` |

Examples:

```bash
uname -r
cat /etc/os-release
hostnamectl
uptime
date
timedatectl
lscpu
free -h
lsblk
sudo dmesg -T | tail -n 30
```

# 🗁 Disk and Storage Management

Storage commands help inspect disks, partitions, filesystems, mounts, and available capacity.

| Command | Purpose | Example |
|---|---|---|
| `df` | Displays filesystem space usage | `df -h` |
| `du` | Measures directory and file usage | `du -sh /var/log` |
| `lsblk` | Lists block devices | `lsblk -f` |
| `blkid` | Displays block device identifiers | `sudo blkid` |
| `fdisk` | Manages disk partition tables | `sudo fdisk -l` |
| `parted` | Manages partitions | `sudo parted -l` |
| `mkfs` | Creates a filesystem | `sudo mkfs.ext4 /dev/sdb1` |
| `mount` | Mounts a filesystem | `sudo mount /dev/sdb1 /mnt/data` |
| `umount` | Unmounts a filesystem | `sudo umount /mnt/data` |
| `findmnt` | Displays mounted filesystems | `findmnt` |
| `fsck` | Checks and repairs filesystems | `sudo fsck /dev/sdb1` |
| `sync` | Flushes filesystem buffers | `sync` |
| `dd` | Copies and converts raw data | `sudo dd if=input.img of=/dev/sdb` |
| `fstrim` | Discards unused blocks on supported storage | `sudo fstrim -av` |
| `lsof` | Lists open files | `sudo lsof /var/log/syslog` |
| `fuser` | Identifies processes using files or filesystems | `sudo fuser -v /mnt/data` |

### 🖆 Check Disk Usage

```bash
df -h
df -Th
du -sh /var/log
du -h --max-depth=1 /home
lsblk -f
```

### 🖆 Mount a Filesystem

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
sudo umount /mnt/data
```

### 🖆 Inspect Disk Identifiers

```bash
sudo blkid
lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS
```

### 🖆 Inspect Open Files

```bash
sudo lsof
sudo lsof -i
sudo lsof -i :8080
sudo fuser -v /mnt/data
```

Raw disk operations and filesystem repair can cause data loss when applied to the wrong device or while a filesystem is mounted. Verify device names, mount state, and backups before performing these operations.

# 🗁 Archive and Compression Commands

These utilities create, inspect, and extract archives and compressed files.

| Command | Purpose | Example |
|---|---|---|
| `tar` | Creates and extracts archives | `tar -czf backup.tar.gz project/` |
| `gzip` | Compresses files using gzip | `gzip access.log` |
| `gunzip` | Decompresses gzip files | `gunzip access.log.gz` |
| `bzip2` | Compresses files using bzip2 | `bzip2 data.txt` |
| `bunzip2` | Decompresses bzip2 files | `bunzip2 data.txt.bz2` |
| `xz` | Compresses files using xz | `xz archive.tar` |
| `unxz` | Decompresses xz files | `unxz archive.tar.xz` |
| `zip` | Creates ZIP archives | `zip -r project.zip project/` |
| `unzip` | Extracts ZIP archives | `unzip project.zip` |
| `zstd` | Compresses files using Zstandard | `zstd data.txt` |
| `7z` | Manages 7-Zip archives | `7z x archive.7z` |

### 🖆 TAR Operations

```bash
tar -cf archive.tar project/
tar -czf archive.tar.gz project/
tar -cJf archive.tar.xz project/
tar -tf archive.tar
tar -tzf archive.tar.gz
tar -xf archive.tar
tar -xzf archive.tar.gz
tar -xJf archive.tar.xz
```

### 🖆 ZIP Operations

```bash
zip -r project.zip project/
unzip project.zip
unzip -l project.zip
unzip project.zip -d /tmp/extracted/
```

### 🖆 Compression Operations

```bash
gzip access.log
gzip -k access.log
gunzip access.log.gz

xz archive.tar
unxz archive.tar.xz

zstd data.txt
zstd -d data.txt.zst
```

Common TAR options:

| Option | Description |
|---|---|
| `-c` | Create archive |
| `-x` | Extract archive |
| `-t` | List archive contents |
| `-f` | Specify archive filename |
| `-v` | Verbose output |
| `-z` | Use gzip compression |
| `-j` | Use bzip2 compression |
| `-J` | Use xz compression |

# 🗁 Networking Commands

Networking utilities help inspect interfaces, test connectivity, troubleshoot routes, and diagnose DNS problems.

| Command | Purpose | Example |
|---|---|---|
| `ip` | Manages network interfaces, addresses, and routes | `ip addr` |
| `ifconfig` | Legacy interface configuration utility | `ifconfig` |
| `ping` | Tests network reachability | `ping -c 4 8.8.8.8` |
| `ss` | Displays socket information | `ss -tuln` |
| `netstat` | Legacy network statistics utility | `netstat -tuln` |
| `ip route` | Displays routing information | `ip route` |
| `traceroute` | Traces network paths | `traceroute example.com` |
| `tracepath` | Traces network paths without requiring elevated privileges in common configurations | `tracepath example.com` |
| `dig` | Queries DNS records | `dig example.com` |
| `nslookup` | Queries DNS servers | `nslookup example.com` |
| `host` | Performs DNS lookups | `host example.com` |
| `resolvectl` | Inspects and controls systemd-resolved | `resolvectl status` |
| `curl` | Transfers data using URLs | `curl -I https://example.com` |
| `wget` | Downloads files from network resources | `wget https://example.com/file.zip` |
| `nc` | Reads and writes network connections | `nc -vz example.com 443` |
| `nmap` | Scans networks and services | `nmap -sV 192.168.1.1` |
| `tcpdump` | Captures network packets | `sudo tcpdump -i any` |
| `ethtool` | Displays and configures Ethernet device settings | `sudo ethtool eth0` |
| `nmcli` | Controls NetworkManager | `nmcli device status` |

### 🖆 Inspect Network Interfaces

```bash
ip addr
ip link
ip -br addr
ip route
```

### 🖆 Test Connectivity

```bash
ping -c 4 8.8.8.8
ping -c 4 example.com
```

### 🖆 Inspect Listening Ports

```bash
ss -tuln
ss -tulpn
ss -ltn
ss -lun
```

Common options:

| Option | Description |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Process information where permitted |
| `-a` | All sockets |

### 🖆 DNS Troubleshooting

```bash
dig example.com
dig A example.com
dig AAAA example.com
dig MX example.com
dig NS example.com
resolvectl status
```

### 🖆 Test a Port

```bash
nc -vz example.com 443
nc -vz 192.168.1.10 22
```

### 🖆 Inspect NetworkManager

```bash
nmcli general status
nmcli device status
nmcli connection show
nmcli device wifi list
```

For detailed HTTP requests, refer to the dedicated cURL command reference.

# 🗁 Package Management Commands

Package managers install, update, remove, and manage software packages. The correct commands depend on the Linux distribution.

### 🖆 Debian and Ubuntu

APT is commonly used on Debian-based distributions.

| Command | Purpose |
|---|---|
| `apt update` | Refreshes package metadata |
| `apt upgrade` | Upgrades installed packages |
| `apt full-upgrade` | Performs upgrades that may add or remove packages |
| `apt install` | Installs packages |
| `apt remove` | Removes packages but generally retains configuration files |
| `apt purge` | Removes packages and their package-managed configuration |
| `apt autoremove` | Removes automatically installed packages no longer required |
| `apt search` | Searches package metadata |
| `apt show` | Displays package information |
| `apt list --installed` | Lists installed packages |
| `dpkg -i` | Installs a local Debian package |
| `dpkg -l` | Lists package information |

Examples:

```bash
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove
apt search python3
apt show nginx
dpkg -l
```

### 🖆 Fedora and RHEL-Based Systems

DNF is used by modern Fedora and many RHEL-based distributions.

| Command | Purpose |
|---|---|
| `dnf check-update` | Checks for available updates |
| `dnf upgrade` | Upgrades installed packages |
| `dnf install` | Installs packages |
| `dnf remove` | Removes packages |
| `dnf search` | Searches packages |
| `dnf info` | Displays package information |
| `dnf list installed` | Lists installed packages |
| `rpm -qa` | Lists installed RPM packages |
| `rpm -ivh` | Installs an RPM package |
| `rpm -e` | Removes an RPM package |

Examples:

```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf install nginx
sudo dnf remove nginx
dnf search nginx
rpm -qa
```

### 🖆 Arch Linux

Pacman is the package manager used by Arch Linux and related distributions.

| Command | Purpose |
|---|---|
| `pacman -Syu` | Synchronizes repositories and upgrades packages |
| `pacman -S` | Installs packages |
| `pacman -R` | Removes packages |
| `pacman -Rs` | Removes packages and unused dependencies |
| `pacman -Ss` | Searches repositories |
| `pacman -Qi` | Displays installed package information |
| `pacman -Q` | Lists installed packages |
| `pacman -Sc` | Cleans the package cache |

Examples:

```bash
sudo pacman -Syu
sudo pacman -S nginx
sudo pacman -R nginx
pacman -Ss nginx
pacman -Qi nginx
```

# 🗁 Service Management with systemd

Most modern Linux distributions use systemd to manage services and system initialization.

`systemctl` is the primary command-line utility for interacting with systemd units.

| Command | Purpose | Example |
|---|---|---|
| `systemctl status` | Displays unit status | `systemctl status nginx` |
| `systemctl start` | Starts a service | `sudo systemctl start nginx` |
| `systemctl stop` | Stops a service | `sudo systemctl stop nginx` |
| `systemctl restart` | Restarts a service | `sudo systemctl restart nginx` |
| `systemctl reload` | Reloads service configuration when supported | `sudo systemctl reload nginx` |
| `systemctl enable` | Enables a service at boot | `sudo systemctl enable nginx` |
| `systemctl disable` | Disables automatic startup | `sudo systemctl disable nginx` |
| `systemctl enable --now` | Enables and starts a service | `sudo systemctl enable --now nginx` |
| `systemctl is-active` | Checks whether a unit is active | `systemctl is-active nginx` |
| `systemctl is-enabled` | Checks whether a unit is enabled | `systemctl is-enabled nginx` |
| `systemctl list-units` | Lists loaded units | `systemctl list-units` |
| `systemctl list-unit-files` | Lists installed unit files | `systemctl list-unit-files` |
| `systemctl daemon-reload` | Reloads systemd unit definitions | `sudo systemctl daemon-reload` |

Examples:

```bash
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl enable --now nginx
```

A service being `enabled` means it is configured to start automatically according to its unit configuration. It does not necessarily mean that it is currently running.

# 🗁 Log Management with journalctl

`journalctl` queries logs collected by the systemd journal.

| Command | Purpose |
|---|---|
| `journalctl` | Displays journal entries |
| `journalctl -b` | Shows logs from the current boot |
| `journalctl -b -1` | Shows logs from the previous boot |
| `journalctl -f` | Follows new log entries |
| `journalctl -u nginx` | Shows logs for a service |
| `journalctl -p err` | Shows error-priority messages |
| `journalctl --since today` | Shows entries since today |
| `journalctl --since "1 hour ago"` | Shows recent entries |
| `journalctl -k` | Shows kernel messages |
| `journalctl --disk-usage` | Displays journal storage usage |

Examples:

```bash
journalctl -b
journalctl -u nginx
journalctl -u ssh --since today
journalctl -p warning
journalctl -f
journalctl -k
journalctl --disk-usage
```

Filter by time:

```bash
journalctl --since "2026-12-06 09:00:00"
journalctl --since "1 hour ago" --until now
```

# 🗁 Scheduling Tasks

Linux provides tools for running commands at scheduled times.

| Command | Purpose | Example |
|---|---|---|
| `crontab -e` | Edits the current user's cron jobs | `crontab -e` |
| `crontab -l` | Lists current user's cron jobs | `crontab -l` |
| `crontab -r` | Removes current user's cron table | `crontab -r` |
| `at` | Schedules a one-time job | `at 14:00` |
| `atq` | Lists pending `at` jobs | `atq` |
| `atrm` | Removes a scheduled `at` job | `atrm 2` |
| `sleep` | Delays execution | `sleep 10` |
| `watch` | Repeatedly executes a command | `watch -n 2 date` |
| `systemctl list-timers` | Lists systemd timers | `systemctl list-timers` |

### 🖆 Cron Syntax

A standard cron expression contains five time fields:

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of week (0-7)
│ │ │ └──── Month (1-12)
│ │ └────── Day of month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

Examples:

```cron
# Every minute
* * * * * /usr/local/bin/task.sh

# Every day at 2:30 AM
30 2 * * * /usr/local/bin/backup.sh

# Every Monday at 9:00 AM
0 9 * * 1 /usr/local/bin/report.sh

# Every 15 minutes
*/15 * * * * /usr/local/bin/health-check.sh

# First day of every month at midnight
0 0 1 * * /usr/local/bin/monthly-task.sh
```

Cron jobs should use appropriate absolute paths, controlled environments, and logging. Cron does not automatically inherit every interactive shell setting.

# 🗁 Shell and Environment Commands

These commands inspect shell behavior, environment variables, and command execution.

| Command | Purpose | Example |
|---|---|---|
| `echo` | Prints text or variable values | `echo "$HOME"` |
| `printf` | Prints formatted output | `printf "User: %s\n" "$USER"` |
| `env` | Displays or runs commands with environment variables | `env` |
| `printenv` | Displays environment variables | `printenv PATH` |
| `export` | Exports shell variables | `export NODE_ENV=production` |
| `unset` | Removes shell variables or functions | `unset TEMP_VAR` |
| `source` | Executes a file in the current shell | `source ~/.bashrc` |
| `alias` | Defines command aliases | `alias ll='ls -lah'` |
| `unalias` | Removes aliases | `unalias ll` |
| `history` | Displays command history | `history` |
| `set` | Displays or changes shell options and variables | `set -o` |
| `shopt` | Configures Bash shell options | `shopt -s histappend` |
| `exec` | Replaces the current shell process with another command | `exec bash` |
| `exit` | Exits the current shell | `exit` |

Examples:

```bash
echo "$HOME"
printenv PATH
export APP_ENV=development
unset APP_ENV
source ~/.bashrc
alias ll='ls -lah'
history
```

### 🖆 PATH Management

Display the current executable search path:

```bash
echo "$PATH"
```

Add a directory for the current shell session:

```bash
export PATH="$HOME/bin:$PATH"
```

Add a persistent setting to a Bash configuration file:

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

The `PATH` variable contains directories searched by the shell when resolving executable command names.

# 🗁 Input, Output, and Redirection

Linux shells provide operators for controlling standard input, standard output, and standard error.

| File Descriptor | Name | Default |
|---|---|---|
| `0` | Standard input (`stdin`) | Keyboard |
| `1` | Standard output (`stdout`) | Terminal |
| `2` | Standard error (`stderr`) | Terminal |

### 🖆 Output Redirection

```bash
command > output.txt
command >> output.txt
command 2> errors.txt
command 2>> errors.txt
command > output.txt 2>&1
command &> output.txt
```

### 🖆 Input Redirection

```bash
sort < names.txt
wc -l < access.log
```

### 🖆 Pipes

A pipe sends the standard output of one command to the standard input of another.

```bash
ps aux | grep nginx
cat access.log | grep "404"
ls -lah | less
```

For simple cases, passing a filename directly is often preferable to using `cat` unnecessarily:

```bash
grep "404" access.log
```

### 🖆 Here Documents

Here documents provide multiline input to commands.

```bash
cat <<EOF
Application: API
Environment: production
Status: active
EOF
```

A quoted delimiter prevents variable expansion and command substitution:

```bash
cat <<'EOF'
Literal value: $HOME
EOF
```

# 🗁 Networking and Remote Access

SSH and related tools provide secure remote administration and file transfer.

| Command | Purpose | Example |
|---|---|---|
| `ssh` | Connects to a remote system | `ssh user@server` |
| `scp` | Copies files over SSH | `scp file.txt user@server:/tmp/` |
| `sftp` | Transfers files interactively over SSH | `sftp user@server` |
| `ssh-keygen` | Generates SSH keys | `ssh-keygen -t ed25519` |
| `ssh-add` | Adds private keys to an authentication agent | `ssh-add ~/.ssh/id_ed25519` |
| `ssh-keyscan` | Retrieves SSH host public keys | `ssh-keyscan example.com` |
| `rsync` | Synchronizes files and directories | `rsync -av source/ destination/` |

### 🖆 Connect to a Remote Server

```bash
ssh username@192.168.1.100
ssh -p 2222 username@example.com
ssh -i ~/.ssh/id_ed25519 username@example.com
```

### 🖆 Generate an SSH Key

```bash
ssh-keygen -t ed25519 -C "developer@example.com"
```

### 🖆 Copy Files

```bash
scp report.txt user@server:/home/user/
scp user@server:/var/log/app.log ./
scp -r project/ user@server:/home/user/
```

### 🖆 Synchronize Directories

```bash
rsync -av project/ backup/
rsync -avz project/ user@server:/var/backups/project/
```

A trailing slash on the source directory affects whether `rsync` copies the directory itself or its contents.

# 🗁 User Session and Terminal Commands

| Command | Purpose | Example |
|---|---|---|
| `clear` | Clears the terminal display | `clear` |
| `reset` | Resets terminal state | `reset` |
| `tty` | Displays the terminal device | `tty` |
| `stty` | Displays or changes terminal settings | `stty -a` |
| `who` | Lists logged-in users | `who` |
| `w` | Displays logged-in users and activity | `w` |
| `last` | Displays login history | `last` |
| `lastlog` | Displays latest login information | `lastlog` |
| `loginctl` | Controls and inspects systemd login sessions | `loginctl list-sessions` |
| `logout` | Exits a login shell | `logout` |
| `shutdown` | Shuts down or reboots the system | `sudo shutdown -h now` |
| `reboot` | Reboots the system | `sudo reboot` |
| `poweroff` | Powers off the system | `sudo poweroff` |

Examples:

```bash
who
w
last
loginctl list-sessions
clear
```

# 🗁 Useful Administrative Commands

| Command | Purpose | Example |
|---|---|---|
| `sudo` | Runs commands with elevated privileges | `sudo apt update` |
| `su` | Switches user identity | `su - root` |
| `visudo` | Safely edits sudoers configuration | `sudo visudo` |
| `sysctl` | Reads or modifies kernel parameters | `sysctl net.ipv4.ip_forward` |
| `modprobe` | Loads or removes kernel modules | `sudo modprobe module_name` |
| `lsmod` | Lists loaded kernel modules | `lsmod` |
| `modinfo` | Displays kernel module information | `modinfo module_name` |
| `update-alternatives` | Manages alternative command implementations on supported distributions | `sudo update-alternatives --config editor` |
| `hostnamectl` | Manages system hostname configuration | `hostnamectl status` |
| `systemd-analyze` | Inspects systemd startup performance | `systemd-analyze blame` |

# 🗁 Command Chaining and Operators

Shell operators allow commands to be combined into larger workflows.

| Operator | Meaning | Example |
|---|---|---|
| `;` | Executes commands sequentially regardless of previous status | `date; pwd` |
| `&&` | Executes the next command if the previous succeeds | `mkdir app && cd app` |
| `||` | Executes the next command if the previous fails | `test -f file || echo "Missing"` |
| `\|` | Pipes standard output into another command | `ps aux \| grep nginx` |
| `&` | Runs a command in the background | `sleep 60 &` |
| `>` | Redirects and overwrites output | `echo hello > file.txt` |
| `>>` | Appends output | `echo world >> file.txt` |
| `2>` | Redirects standard error | `command 2> error.log` |
| `$(...)` | Performs command substitution | `echo "$(date)"` |
| `\` | Escapes the next character | `echo "A \$5 value"` |

Examples:

```bash
mkdir project && cd project
git status || echo "Not a Git repository"
date; uptime; whoami
find . -name "*.log" | sort
```

# 🗁 Exit Status

Every command returns an exit status to indicate its result.

* `0` generally indicates success.
* A nonzero value indicates failure or another condition defined by the command.

Inspect the exit status:

```bash
ls /etc
echo $?
```

Use it in conditional execution:

```bash
if grep -q "ERROR" application.log; then
    echo "Errors found"
else
    echo "No errors found"
fi
```

A command can return nonzero for expected conditions, such as a search with no matching results. Interpret exit codes according to the command's documentation.

# 🗁 Practical Linux Administration Workflows

### 🖆 Check System Health

```bash
hostnamectl
uptime
free -h
df -h
lsblk
top
```

### 🖆 Investigate a Service

```bash
systemctl status nginx
journalctl -u nginx --since "30 minutes ago"
ss -tulpn
sudo nginx -t
```

### 🖆 Find Large Log Files

```bash
sudo find /var/log -type f -size +100M -exec ls -lh {} \;
sudo du -h --max-depth=1 /var/log | sort -hr
```

### 🖆 Inspect a Listening Port

```bash
sudo ss -tulpn
sudo ss -ltnp | grep ':8080'
```

### 🖆 Monitor Application Logs

```bash
sudo journalctl -u application.service -f
tail -F /var/log/application.log
```

### 🖆 Create a Compressed Backup

```bash
tar -czf project-backup.tar.gz project/
tar -tzf project-backup.tar.gz
```

### 🖆 Find and Inspect a Configuration File

```bash
sudo find /etc -type f -name "nginx.conf"
sudo less /etc/nginx/nginx.conf
sudo nginx -t
```

# 🗁 Bash Productivity Shortcuts

These keyboard shortcuts are commonly available in Bash when using Readline with its default Emacs-style editing mode.

| Shortcut | Action |
|---|---|
| `Ctrl + A` | Move to the beginning of the line |
| `Ctrl + E` | Move to the end of the line |
| `Ctrl + U` | Delete from cursor to beginning |
| `Ctrl + K` | Delete from cursor to end |
| `Ctrl + W` | Delete the previous word |
| `Ctrl + L` | Clear the terminal display |
| `Ctrl + C` | Interrupt the foreground process |
| `Ctrl + Z` | Suspend the foreground process |
| `Ctrl + D` | Send EOF or exit an empty shell prompt |
| `Ctrl + R` | Search command history |
| `Alt + B` | Move backward one word |
| `Alt + F` | Move forward one word |
| `!!` | Repeat the previous command |
| `!$` | Expand the last argument of the previous command |
| `history` | Display command history |

# 🗁 Common Command-Line Mistakes

| Mistake | Explanation | Better Approach |
|---|---|---|
| Using `rm -rf` without checking the target | May delete important files recursively | Inspect the path and use explicit targets |
| Running `chmod -R 777` | Grants broad permissions unnecessarily | Apply the minimum required permissions |
| Editing system files without backups | Can break system configuration | Create a backup before modifying |
| Using `kill -9` immediately | Prevents normal process cleanup | Try `SIGTERM` first |
| Forgetting `sudo` | Administrative operations may fail | Use elevated privileges only when needed |
| Confusing `>` with `>>` | `>` overwrites existing output | Use `>>` when appending |
| Using relative paths in automation | Behavior depends on working directory | Prefer explicit paths |
| Ignoring exit codes | Failed operations may go unnoticed | Check `$?` or use conditional execution |
| Running disk commands against the wrong device | Can cause data loss | Verify device identity with `lsblk` and `blkid` |
| Assuming every distribution uses APT | Package managers differ | Identify the distribution first |

# 🗁 Command Discovery and Verification

Before using an unfamiliar command, verify its availability and behavior.

```bash
command -v nginx
type -a python3
nginx -v
nginx -V
man nginx
nginx -h
```

Useful checks:

```bash
cat /etc/os-release
uname -r
echo "$SHELL"
echo "$PATH"
```

For distribution-specific commands, check the installed package manager and its documentation.

# 🗁 Best Practices

* Prefer standard utilities that are available across common Linux distributions.
* Use `man` pages and official documentation to understand unfamiliar options.
* Verify command targets before deleting, overwriting, or modifying data.
* Use `sudo` only for operations that require elevated privileges.
* Prefer `SIGTERM` over `SIGKILL` for normal process termination.
* Use absolute paths in scripts, scheduled jobs, and automation.
* Quote variables and paths in shell scripts to handle spaces and special characters.
* Check command exit statuses in automation workflows.
* Use `systemctl` and `journalctl` for systemd service management and diagnostics.
* Use `ss` instead of legacy `netstat` where available.
* Use `ip` instead of legacy `ifconfig` for modern network administration.
* Keep backups before changing system configuration or storage layouts.
* Avoid exposing credentials in command arguments, terminal output, or shell history.
* Test scripts in a non-production environment before deployment.
* Document distribution-specific and version-specific differences.

# 🗁 Official Documentation

| Resource | Documentation |
|---|---|
| GNU Coreutils | [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/) |
| Bash | [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/) |
| Linux man-pages | [Linux man-pages Project](https://www.kernel.org/doc/man-pages/) |
| systemd | [systemd Documentation](https://systemd.io/) |
| APT | [APT Documentation](https://manpages.debian.org/apt) |
| DNF | [DNF Documentation](https://dnf.readthedocs.io/) |
| Arch Linux | [Arch Linux Manual Pages](https://man.archlinux.org/) |
| OpenSSH | [OpenSSH Manual Pages](https://www.openssh.com/manual.html) |
| iproute2 | [iproute2 Documentation](https://www.kernel.org/pub/linux/utils/net/iproute2/) |

# 🗁 Conclusion

Linux command-line tools provide the foundation for effective system administration, software development, server management, and infrastructure automation.

Understanding these commands makes it easier to inspect systems, troubleshoot failures, automate repetitive work, and manage production environments confidently.

Use this reference as a practical starting point, and consult the relevant manual pages for advanced options and distribution-specific behavior.
