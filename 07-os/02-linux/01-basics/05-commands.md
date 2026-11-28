# Linux Commands

Linux commands are instructions entered into a shell to perform operations on the operating system. They allow users to navigate the filesystem, manage files, inspect system information, control processes, configure networking, administer services, and automate repetitive tasks.

Linux provides hundreds of command-line utilities. Understanding the most commonly used commands is essential for software development, system administration, DevOps, and troubleshooting.

# 🗁 Command Categories

### 🖆 Common Linux Command Categories

Linux commands can be grouped according to their primary purpose.

| Category | Purpose | Examples |
|---|---|---|
| Navigation | Move through directories | `pwd`, `cd`, `ls` |
| File management | Create, copy, move, and delete files | `touch`, `cp`, `mv`, `rm` |
| File inspection | Read and inspect file contents | `cat`, `less`, `head`, `tail` |
| Text processing | Search and transform text | `grep`, `sed`, `awk`, `cut` |
| System information | Inspect system details | `uname`, `hostname`, `uptime` |
| Process management | Inspect and control processes | `ps`, `top`, `kill` |
| Storage management | Inspect disk usage | `df`, `du`, `lsblk` |
| Networking | Inspect network connectivity | `ip`, `ping`, `ss` |
| Permissions | Manage access permissions | `chmod`, `chown`, `umask` |
| Archiving | Compress and extract files | `tar`, `gzip`, `zip` |
| Package management | Install and update software | `apt`, `dnf`, `pacman` |

# 🗁 Navigation Commands

### 🖆 `pwd` — Print Working Directory

Displays the absolute path of the current working directory.

```bash
pwd
```

Example output:

```text
/home/user/projects
```

Useful option:

```bash
pwd -P
```

Displays the physical path without resolving symbolic links in the path.

### 🖆 `ls` — List Directory Contents

Lists files and directories.

```bash
ls
```

Common options:

| Option | Description |
|---|---|
| `-l` | Long listing format |
| `-a` | Include hidden entries |
| `-h` | Human-readable file sizes |
| `-R` | Recursively list directories |
| `-t` | Sort by modification time |
| `-S` | Sort by file size |
| `-r` | Reverse sorting order |
| `-d` | Display directory entries themselves |

Examples:

```bash
ls -l
ls -la
ls -lh
ls -lah /var/log
ls -lt
ls -R /etc
```

Hidden files usually begin with a dot.

For example:

```text
.bashrc
.profile
.gitignore
```

### 🖆 `cd` — Change Directory

Changes the current working directory.

```bash
cd /var/log
```

Common navigation shortcuts:

```bash
cd ~       # Home directory
cd /       # Filesystem root
cd ..      # Parent directory
cd ../..   # Two levels upward
cd -       # Previous working directory
cd         # Home directory
```

### 🖆 `tree` — Display Directory Structure

Displays directories and files in a tree-like format.

```bash
tree
```

Useful options:

```bash
tree -L 2
tree -a
tree -d
tree -h
```

* `-L` limits directory depth.
* `-a` includes hidden entries.
* `-d` displays directories only.
* `-h` displays human-readable sizes where supported.

Install it if unavailable:

```bash
sudo apt install tree
```

# 🗁 File and Directory Management

### 🖆 `mkdir` — Create Directories

Creates one or more directories.

```bash
mkdir projects
```

Create multiple directories:

```bash
mkdir frontend backend database
```

Create nested directories:

```bash
mkdir -p projects/web/frontend
```

The `-p` option creates missing parent directories and avoids errors when the target directory already exists.

### 🖆 `touch` — Create Files

Creates an empty file if it does not exist.

```bash
touch notes.txt
```

Create multiple files:

```bash
touch index.html style.css app.js
```

If the file already exists, `touch` updates its access and modification timestamps by default.

### 🖆 `cp` — Copy Files and Directories

Copies files or directories.

Copy a file:

```bash
cp source.txt destination.txt
```

Copy a file into a directory:

```bash
cp report.txt documents/
```

Copy directories recursively:

```bash
cp -r project backup/
```

Common options:

| Option | Description |
|---|---|
| `-r` | Copy directories recursively |
| `-i` | Ask before overwriting |
| `-v` | Show copied files |
| `-p` | Preserve selected file attributes |
| `-a` | Archive mode, preserving attributes and symbolic links |

Example:

```bash
cp -av project/ backup/
```

### 🖆 `mv` — Move or Rename Files

Moves files and directories or renames them.

Rename a file:

```bash
mv old-name.txt new-name.txt
```

Move a file:

```bash
mv report.txt documents/
```

Move a directory:

```bash
mv frontend/ projects/
```

Use interactive mode to confirm overwrites:

```bash
mv -i source.txt destination.txt
```

### 🖆 `rm` — Remove Files and Directories

Removes filesystem entries.

Remove a file:

```bash
rm notes.txt
```

Remove multiple files:

```bash
rm file1.txt file2.txt
```

Remove a directory and its contents recursively:

```bash
rm -r old-project/
```

Interactive removal:

```bash
rm -i notes.txt
```

Force removal:

```bash
rm -f temporary.txt
```

Recursive and force removal together:

```bash
rm -rf temporary-directory/
```

The `rm` command normally removes directory entries directly rather than moving files to a desktop trash folder. Check paths carefully before using recursive or force options.

### 🖆 `rmdir` — Remove Empty Directories

Removes an empty directory.

```bash
rmdir empty-folder
```

Remove empty nested directories:

```bash
rmdir -p parent/child/grandchild
```

Unlike `rm -r`, `rmdir` does not remove directories containing files.

# 🗁 File Inspection Commands

### 🖆 `cat` — Display File Contents

Displays file contents in the terminal.

```bash
cat notes.txt
```

Display multiple files:

```bash
cat first.txt second.txt
```

Combine files into another file:

```bash
cat first.txt second.txt > combined.txt
```

Display line numbers:

```bash
cat -n notes.txt
```

`cat` is useful for small files. For large files, use `less` to avoid printing the entire content at once.

### 🖆 `less` — View Files Page by Page

Opens a file in an interactive pager.

```bash
less /var/log/syslog
```

Useful keyboard controls:

| Key | Action |
|---|---|
| Space | Next page |
| `b` | Previous page |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n` | Next search result |
| `N` | Previous search result |
| `g` | Beginning of file |
| `G` | End of file |
| `q` | Quit |

### 🖆 `more` — Basic File Pager

Displays file contents one screen at a time.

```bash
more notes.txt
```

`less` generally provides more navigation and search capabilities.

### 🖆 `head` — Display Beginning of a File

Displays the first lines of a file.

```bash
head notes.txt
```

Display the first five lines:

```bash
head -n 5 notes.txt
```

Display the first 100 bytes:

```bash
head -c 100 notes.txt
```

### 🖆 `tail` — Display End of a File

Displays the last lines of a file.

```bash
tail notes.txt
```

Display the last 20 lines:

```bash
tail -n 20 notes.txt
```

Follow a growing log file:

```bash
tail -f /var/log/syslog
```

Follow a file while reopening it when its name is replaced:

```bash
tail -F /var/log/application.log
```

This is particularly useful for monitoring application logs.

### 🖆 `file` — Identify File Types

Determines the type of a file by examining its contents and metadata.

```bash
file report.pdf
file image.png
file application
```

A filename extension does not necessarily indicate the actual file format.

### 🖆 `stat` — Display File Metadata

Displays detailed metadata about a file or directory.

```bash
stat notes.txt
```

Information commonly includes:

* File size
* File type
* Permissions
* Inode number
* Access time
* Modification time
* Change time

### 🖆 `wc` — Count Lines, Words, and Bytes

Counts lines, words, bytes, or characters.

```bash
wc notes.txt
```

Common options:

```bash
wc -l notes.txt
wc -w notes.txt
wc -c notes.txt
wc -m notes.txt
```

| Option | Description |
|---|---|
| `-l` | Count lines |
| `-w` | Count words |
| `-c` | Count bytes |
| `-m` | Count characters |

Example with a pipe:

```bash
ls -1 | wc -l
```

Counts the number of entries printed by `ls -1`.

# 🗁 Searching Commands

### 🖆 `find` — Search Files and Directories

Searches for filesystem entries based on specified conditions.

Find files by name:

```bash
find . -name "report.txt"
```

Find directories:

```bash
find . -type d
```

Find regular files:

```bash
find . -type f
```

Find files modified within the last day:

```bash
find . -mtime -1
```

Find files larger than 100 MB:

```bash
find . -type f -size +100M
```

Find files with a specific extension:

```bash
find . -type f -name "*.js"
```

Find files and execute another command:

```bash
find . -type f -name "*.log" -exec ls -lh {} \;
```

The `{}` represents the matched path, and `\;` terminates the `-exec` command.

### 🖆 `locate` — Search Files Using an Index

Searches a prebuilt database of filesystem paths.

```bash
locate nginx.conf
```

Depending on the distribution, the database may need to be updated:

```bash
sudo updatedb
```

Unlike `find`, `locate` searches an index rather than traversing the filesystem at query time. Newly created files may not appear until the database is updated.

### 🖆 `which` — Locate an Executable

Displays the path of an executable found through the `PATH` environment variable.

```bash
which python3
which git
```

For shell-level command identification, prefer:

```bash
command -v python3
```

### 🖆 `whereis` — Locate Binary and Documentation Files

Searches for binary files, source files, and manual pages associated with a command.

```bash
whereis ls
```

### 🖆 `grep` — Search Text Patterns

Searches input for lines matching a pattern.

Search for a word:

```bash
grep "error" application.log
```

Case-insensitive search:

```bash
grep -i "error" application.log
```

Search recursively:

```bash
grep -r "database" ./config
```

Display matching line numbers:

```bash
grep -n "TODO" app.js
```

Invert the match:

```bash
grep -v "debug" application.log
```

Use extended regular expressions:

```bash
grep -E "error|warning|critical" application.log
```

Common options:

| Option | Description |
|---|---|
| `-i` | Ignore case |
| `-n` | Show line numbers |
| `-r` | Search recursively |
| `-v` | Invert matching |
| `-l` | Display matching filenames |
| `-c` | Count matching lines |
| `-E` | Use extended regular expressions |

# 🗁 Text Processing Commands

### 🖆 `sort` — Sort Text Lines

Sorts lines alphabetically or numerically.

```bash
sort names.txt
```

Numeric sorting:

```bash
sort -n numbers.txt
```

Reverse sorting:

```bash
sort -r names.txt
```

Remove duplicate adjacent lines:

```bash
sort -u names.txt
```

### 🖆 `uniq` — Detect or Remove Adjacent Duplicates

Displays or removes repeated adjacent lines.

```bash
uniq names.txt
```

Count adjacent repetitions:

```bash
uniq -c names.txt
```

Find duplicate lines reliably across an unsorted file:

```bash
sort names.txt | uniq -d
```

`uniq` only compares adjacent lines, which is why sorting is commonly used before it.

### 🖆 `cut` — Extract Text Fields

Extracts selected columns or character ranges.

Extract the first field using a colon delimiter:

```bash
cut -d ':' -f 1 /etc/passwd
```

Extract the first three characters:

```bash
cut -c 1-3 notes.txt
```

### 🖆 `tr` — Translate or Delete Characters

Transforms characters from standard input.

Convert lowercase to uppercase:

```bash
echo "linux terminal" | tr 'a-z' 'A-Z'
```

Replace spaces with underscores:

```bash
echo "hello linux world" | tr ' ' '_'
```

Delete numeric characters:

```bash
echo "user123" | tr -d '0-9'
```

### 🖆 `sed` — Stream Editor

Processes and transforms text streams.

Replace the first occurrence on each line:

```bash
sed 's/linux/Linux/' notes.txt
```

Replace all occurrences on each line:

```bash
sed 's/linux/Linux/g' notes.txt
```

Display a specific line range:

```bash
sed -n '5,10p' notes.txt
```

Modify a file in place:

```bash
sed -i 's/old/new/g' notes.txt
```

The exact behavior of in-place editing can differ between GNU and BSD implementations. Keep a backup when modifying important files.

### 🖆 `awk` — Process Structured Text

Processes text using patterns and actions.

Print the first field:

```bash
awk '{print $1}' names.txt
```

Print the first and third fields:

```bash
awk '{print $1, $3}' data.txt
```

Use a colon as the field separator:

```bash
awk -F ':' '{print $1}' /etc/passwd
```

Calculate the sum of values in the first column:

```bash
awk '{sum += $1} END {print sum}' numbers.txt
```

`awk` is particularly useful for processing structured text, reports, and command output.

# 🗁 System Information Commands

### 🖆 `uname` — Display Kernel Information

Displays information about the operating system kernel.

```bash
uname
```

Common options:

```bash
uname -a
uname -r
uname -m
uname -s
```

| Option | Description |
|---|---|
| `-a` | Display available system information |
| `-r` | Kernel release |
| `-m` | Machine hardware architecture |
| `-s` | Kernel name |

### 🖆 `hostname` — Display System Hostname

Displays the system hostname.

```bash
hostname
```

Change the hostname temporarily:

```bash
sudo hostname new-server
```

For persistent hostname management on systems using systemd:

```bash
sudo hostnamectl set-hostname new-server
```

### 🖆 `hostnamectl` — Manage Hostname and System Identity

Displays system identity information:

```bash
hostnamectl
```

Set a static hostname:

```bash
sudo hostnamectl set-hostname web-server
```

### 🖆 `uptime` — Display System Running Time

Displays how long the system has been running.

```bash
uptime
```

The output generally includes:

* Current time
* System uptime
* Logged-in users
* Load averages

### 🖆 `date` — Display Date and Time

Displays the current system date and time.

```bash
date
```

Custom formatting:

```bash
date +"%Y-%m-%d %H:%M:%S"
```

### 🖆 `timedatectl` — Manage Time Settings

Displays system time and synchronization information:

```bash
timedatectl
```

List available time zones:

```bash
timedatectl list-timezones
```

Set a time zone:

```bash
sudo timedatectl set-timezone Asia/Dhaka
```

### 🖆 `free` — Display Memory Usage

Displays physical memory and swap usage.

```bash
free
```

Human-readable output:

```bash
free -h
```

Refresh the output periodically:

```bash
free -h -s 2
```

### 🖆 `lscpu` — Display CPU Information

Displays CPU architecture and processor information.

```bash
lscpu
```

### 🖆 `lsmem` — Display Memory Layout

Displays information about the system memory layout.

```bash
lsmem
```

Availability depends on the installed system utilities.

# 🗁 Process Management Commands

### 🖆 `ps` — Display Processes

Displays information about active processes.

```bash
ps
```

Show processes associated with all users:

```bash
ps aux
```

Display processes in a full-format listing:

```bash
ps -ef
```

Find a process:

```bash
ps aux | grep nginx
```

### 🖆 `top` — Monitor Processes

Displays a continuously updated view of processes and system resource usage.

```bash
top
```

Common interactive controls:

| Key | Action |
|---|---|
| `q` | Quit |
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `k` | Send a signal to a process |
| `1` | Toggle individual CPU information |

### 🖆 `pgrep` — Search for Processes by Name

Finds process IDs matching a name or pattern.

```bash
pgrep nginx
```

Display process names alongside their IDs:

```bash
pgrep -a nginx
```

### 🖆 `pkill` — Send Signals by Process Name

Sends a signal to processes matching a name or pattern.

```bash
pkill nginx
```

Send a specific signal:

```bash
pkill -TERM nginx
```

### 🖆 `kill` — Send a Signal to a Process

Sends a signal to a process identified by its process ID.

```bash
kill 1234
```

Specify a signal:

```bash
kill -TERM 1234
```

Forceful termination:

```bash
kill -KILL 1234
```

`SIGTERM` requests graceful termination. `SIGKILL` terminates a process immediately and does not allow it to perform normal cleanup.

### 🖆 `nice` — Set Process Scheduling Priority

Starts a command with a specified nice value.

```bash
nice -n 10 command
```

Nice values commonly range from `-20` to `19`. Lower values represent higher scheduling priority.

### 🖆 `renice` — Change Process Nice Value

Changes the scheduling nice value of an existing process.

```bash
renice 10 -p 1234
```

Changing priority to a higher priority may require administrative privileges.

# 🗁 Storage and Disk Commands

### 🖆 `df` — Display Filesystem Disk Usage

Displays available and used space on mounted filesystems.

```bash
df
```

Human-readable output:

```bash
df -h
```

Display filesystem types:

```bash
df -hT
```

### 🖆 `du` — Display Directory Usage

Displays disk space used by files and directories.

```bash
du -h
```

Summarize a directory:

```bash
du -sh /var/log
```

Display usage of immediate subdirectories:

```bash
du -h --max-depth=1 /home
```

### 🖆 `lsblk` — List Block Devices

Displays block devices such as disks and partitions.

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

### 🖆 `blkid` — Display Block Device Attributes

Displays information such as filesystem types and UUIDs.

```bash
sudo blkid
```

### 🖆 `mount` — Mount Filesystems

Displays currently mounted filesystems:

```bash
mount
```

Mount a filesystem:

```bash
sudo mount /dev/sdb1 /mnt
```

Unmount it:

```bash
sudo umount /mnt
```

Mounting and unmounting operations should be performed with knowledge of the target device and its current usage.

# 🗁 Networking Commands

### 🖆 `ip` — Manage Network Interfaces and Routes

Displays and manages network configuration.

List network interfaces:

```bash
ip addr
```

Show link status:

```bash
ip link
```

Display routing information:

```bash
ip route
```

Display neighbor information:

```bash
ip neigh
```

### 🖆 `ping` — Test Network Reachability

Sends ICMP echo requests to a destination.

```bash
ping example.com
```

Send a limited number of requests:

```bash
ping -c 4 example.com
```

The results can help identify connectivity and latency problems, although some systems block ICMP requests.

### 🖆 `ss` — Display Socket Information

Displays socket statistics and network connections.

Show listening TCP and UDP sockets:

```bash
ss -tuln
```

Show established connections:

```bash
ss -tn
```

Display processes associated with sockets:

```bash
sudo ss -tulpn
```

### 🖆 `curl` — Transfer Data Using URLs

Transfers data to or from a URL.

Fetch a webpage:

```bash
curl https://example.com
```

Display only response headers:

```bash
curl -I https://example.com
```

Download a file using its remote filename:

```bash
curl -O https://example.com/file.zip
```

Send a JSON request:

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Muhammad"}'
```

### 🖆 `wget` — Download Files

Downloads files from remote servers.

```bash
wget https://example.com/file.zip
```

Continue an interrupted download:

```bash
wget -c https://example.com/file.zip
```

# 🗁 Permissions and Ownership Commands

### 🖆 `chmod` — Change File Permissions

Changes permission bits for files and directories.

Grant executable permission:

```bash
chmod +x script.sh
```

Set permissions numerically:

```bash
chmod 755 script.sh
```

Remove write permission for others:

```bash
chmod o-w report.txt
```

Common permission values:

| Value | Permissions |
|---|---|
| `7` | Read, write, execute |
| `6` | Read, write |
| `5` | Read, execute |
| `4` | Read only |
| `0` | No permissions |

### 🖆 `chown` — Change Ownership

Changes file or directory ownership.

Change the owner:

```bash
sudo chown user report.txt
```

Change owner and group:

```bash
sudo chown user:developers report.txt
```

Change ownership recursively:

```bash
sudo chown -R user:developers project/
```

### 🖆 `chgrp` — Change Group Ownership

Changes the group associated with a file or directory.

```bash
sudo chgrp developers project/
```

### 🖆 `umask` — Set Default Permission Mask

Displays or modifies the default permission mask for newly created files and directories.

```bash
umask
```

Set a mask:

```bash
umask 022
```

The mask removes permission bits from the default creation permissions. Actual permissions are also affected by the application creating the file.

# 🗁 Archiving and Compression Commands

### 🖆 `tar` — Archive Files

Creates and extracts archive files.

Create an archive:

```bash
tar -cvf backup.tar project/
```

Extract an archive:

```bash
tar -xvf backup.tar
```

Create a gzip-compressed archive:

```bash
tar -czvf backup.tar.gz project/
```

Extract a gzip-compressed archive:

```bash
tar -xzvf backup.tar.gz
```

List archive contents:

```bash
tar -tvf backup.tar
```

Common options:

| Option | Description |
|---|---|
| `-c` | Create archive |
| `-x` | Extract archive |
| `-v` | Verbose output |
| `-f` | Specify archive file |
| `-z` | Use gzip compression |
| `-j` | Use bzip2 compression |
| `-J` | Use xz compression |
| `-t` | List archive contents |

### 🖆 `gzip` — Compress Files

Compresses files using gzip.

```bash
gzip report.txt
```

The original file is normally replaced by `report.txt.gz`.

Decompress:

```bash
gzip -d report.txt.gz
```

### 🖆 `gunzip` — Decompress Gzip Files

Decompresses gzip-compressed files.

```bash
gunzip report.txt.gz
```

### 🖆 `zip` — Create ZIP Archives

Creates ZIP archives.

```bash
zip backup.zip file1.txt file2.txt
```

Compress a directory recursively:

```bash
zip -r project.zip project/
```

### 🖆 `unzip` — Extract ZIP Archives

Extracts ZIP archives.

```bash
unzip backup.zip
```

Extract into a specific directory:

```bash
unzip backup.zip -d extracted/
```

# 🗁 Environment and Shell Commands

### 🖆 `echo` — Display Text

Prints text or variable values.

```bash
echo "Hello Linux"
```

Display an environment variable:

```bash
echo "$HOME"
```

### 🖆 `printf` — Formatted Output

Produces formatted output.

```bash
printf "Name: %s\nAge: %d\n" "Muhammad" 25
```

Unlike `echo`, `printf` provides more predictable formatting behavior across shells.

### 🖆 `env` — Display Environment Variables

Displays the environment passed to a command.

```bash
env
```

Run a command with an additional environment variable:

```bash
env APP_ENV=development ./application
```

### 🖆 `printenv` — Display Environment Variables

Displays environment variable values.

```bash
printenv HOME
printenv PATH
```

### 🖆 `export` — Export Shell Variables

Makes a shell variable available to child processes.

```bash
export APP_ENV=development
```

Verify:

```bash
echo "$APP_ENV"
```

### 🖆 `alias` — Create Command Shortcuts

Creates a shortcut for a command.

```bash
alias ll='ls -lah'
```

Display aliases:

```bash
alias
```

Remove an alias:

```bash
unalias ll
```

Aliases created interactively are generally temporary unless defined in a shell configuration file.

### 🖆 `history` — Display Command History

Displays previously executed commands.

```bash
history
```

Search history:

```bash
history | grep docker
```

Execute a previous command by its history number:

```bash
!125
```

Use history expansion carefully because it executes the referenced command.

### 🖆 `clear` — Clear the Terminal Display

Clears the visible terminal screen.

```bash
clear
```

Keyboard shortcut:

```text
Ctrl + L
```

# 🗁 Package Management Commands

Package management commands depend on the Linux distribution.

### 🖆 APT — Debian and Ubuntu

Update package indexes:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

Install a package:

```bash
sudo apt install nginx
```

Remove a package:

```bash
sudo apt remove nginx
```

Remove package configuration files as well:

```bash
sudo apt purge nginx
```

Search for packages:

```bash
apt search nginx
```

Display package information:

```bash
apt show nginx
```

### 🖆 DNF — Fedora and Related Distributions

Install a package:

```bash
sudo dnf install nginx
```

Update packages:

```bash
sudo dnf upgrade
```

Remove a package:

```bash
sudo dnf remove nginx
```

Search for packages:

```bash
dnf search nginx
```

### 🖆 Pacman — Arch Linux

Synchronize package databases:

```bash
sudo pacman -Sy
```

Perform a full system upgrade:

```bash
sudo pacman -Syu
```

Install a package:

```bash
sudo pacman -S nginx
```

Remove a package:

```bash
sudo pacman -R nginx
```

Search for packages:

```bash
pacman -Ss nginx
```

For Arch Linux, use a full upgrade rather than performing partial upgrades.

# 🗁 Useful Command Combinations

### 🖆 Search Application Logs

Find error messages in a log:

```bash
grep -i "error" /var/log/application.log
```

Count matching lines:

```bash
grep -ic "error" /var/log/application.log
```

Display the latest matching entries:

```bash
grep -i "error" /var/log/application.log | tail -n 20
```

### 🖆 Find Large Files

Find files larger than 100 MB:

```bash
find /home -type f -size +100M
```

Sort files by size:

```bash
du -ah /home | sort -h
```

### 🖆 Inspect Listening Ports

Display listening TCP and UDP sockets:

```bash
sudo ss -tuln
```

Identify the process using a particular port:

```bash
sudo ss -tulpn | grep ':3000'
```

### 🖆 Monitor a Log File

Follow a log file:

```bash
tail -f /var/log/application.log
```

Filter its output:

```bash
tail -f /var/log/application.log | grep -i "error"
```

### 🖆 Count Files by Extension

Count JavaScript files:

```bash
find . -type f -name "*.js" | wc -l
```

Count Markdown files:

```bash
find . -type f -name "*.md" | wc -l
```

### 🖆 Inspect Running Services

On systemd-based distributions:

```bash
systemctl list-units --type=service --state=running
```

Check a specific service:

```bash
systemctl status nginx
```

# 🗁 Command Discovery and Documentation

### 🖆 `man` — Manual Pages

Displays detailed documentation for a command.

```bash
man ls
man grep
man find
```

### 🖆 `help` — Shell Built-in Documentation

Displays help for shell built-in commands.

```bash
help cd
help export
help alias
```

### 🖆 `type` — Identify Command Types

Identifies whether a command is an alias, function, shell built-in, or executable.

```bash
type cd
type ls
type grep
```

### 🖆 `command -v` — Resolve Commands

Displays how the shell resolves a command.

```bash
command -v python3
command -v git
```

### 🖆 `apropos` — Search Manual Descriptions

Searches manual page descriptions using keywords.

```bash
apropos network
```

This is useful when you know what you want to accomplish but do not know which command to use.

# 🗁 Practical Exercises

### 🖆 Exercise: Filesystem Management

Create the following directory structure:

```text
linux-lab/
├── documents/
├── scripts/
└── logs/
```

Tasks:

1. Create the directory structure using `mkdir`.
2. Create three text files inside `documents`.
3. Create a shell script inside `scripts`.
4. Copy one document into another directory.
5. Rename a document.
6. Display the directory structure using `tree`.
7. Remove one empty directory using `rmdir`.

### 🖆 Exercise: File Inspection and Searching

Create a text file containing at least 20 lines.

Practice:

```bash
cat data.txt
head -n 5 data.txt
tail -n 5 data.txt
wc -l data.txt
grep -n "Linux" data.txt
sort data.txt
```

Then extract selected fields using `cut` and transform text using `tr`.

### 🖆 Exercise: System Inspection

Execute the following commands and record their output:

```bash
uname -a
hostnamectl
uptime
lscpu
free -h
df -h
lsblk
```

Identify:

* Kernel release.
* Hostname.
* CPU architecture.
* Available memory.
* Filesystem usage.
* Installed block devices.

### 🖆 Exercise: Process Inspection

Start a long-running process:

```bash
sleep 300 &
```

Find its process ID:

```bash
pgrep -a sleep
```

Inspect it:

```bash
ps aux | grep sleep
```

Terminate it gracefully:

```bash
pkill -TERM sleep
```

### 🖆 Exercise: Networking

Execute:

```bash
ip addr
ip route
ping -c 4 example.com
ss -tuln
curl -I https://example.com
```

Identify:

* Available network interfaces.
* Configured IP addresses.
* Default route.
* Network reachability.
* Listening ports.
* HTTP response headers.

# 🗁 Knowledge Check

### 🖆 Questions

1. Which command displays the current working directory?
2. What is the difference between `cp` and `mv`?
3. Which command creates nested directories?
4. How can you display the last 20 lines of a file?
5. What is the difference between `find` and `locate`?
6. Which command searches for text patterns?
7. What does `df -h` display?
8. Which command displays running processes?
9. How can you identify listening network ports?
10. What is the difference between `chmod` and `chown`?
11. Which command creates a compressed tar archive?
12. How do you install a package on Ubuntu?
13. What is the purpose of `awk`?
14. Why is `sort` often used before `uniq`?
15. How can you inspect a command's manual page?

# 🗁 Key Takeaways

* Linux commands provide direct control over the operating system.
* Navigation commands help locate and explore filesystem paths.
* File management commands create, copy, move, rename, and remove files.
* Inspection commands display file contents and metadata.
* Search and text-processing utilities help analyze large amounts of data.
* System commands reveal hardware, kernel, memory, and uptime information.
* Process commands help monitor and control running applications.
* Networking commands assist with connectivity and socket troubleshooting.
* Permission commands manage access to files and directories.
* Package managers install, update, and remove software.
* Combining commands through pipes and redirection creates powerful workflows.
