# Bash Files and Directories

Bash provides commands, operators, and built-in features for creating, inspecting, modifying, copying, moving, searching, and deleting files and directories.

File and directory operations are essential for shell scripting, system administration, application deployment, backups, log management, and automation.

This document covers common filesystem operations using Bash scripts and standard Linux command-line utilities.

# 🗁 Understanding Filesystem Paths

A filesystem path identifies the location of a file or directory.

There are two main types of paths:

* **Absolute path:** Starts from the filesystem root (`/`) and identifies a location independently of the current working directory.
* **Relative path:** Identifies a location relative to the current working directory.

Examples:

```bash
# Absolute paths
/home/iqbal/documents/report.txt
/etc/hosts
/var/log/syslog

# Relative paths
documents/report.txt
../backup
./script.sh
```

Common path symbols:

| Symbol | Meaning |
|---|---|
| `/` | Filesystem root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `-` | Previous working directory in commands such as `cd -` |

Display the current working directory:

```bash
pwd
```

Change directories:

```bash
cd /var/log
cd ..
cd ~
cd -
```

# 🗁 Creating Files

Use `touch` to create an empty file.

```bash
touch notes.txt
```

Create multiple files:

```bash
touch file1.txt file2.txt file3.txt
```

Create files inside a specific directory:

```bash
touch /tmp/application.log
```

If the file already exists, `touch` updates its access and modification timestamps by default without changing its contents.

You can also create files using output redirection.

```bash
> output.txt
```

This creates an empty file or truncates an existing file.

Use `printf` to create a file with content:

```bash
printf '%s\n' "Hello, Bash!" > greeting.txt
```

Use `>>` to append content without replacing existing data:

```bash
printf '%s\n' "Another line" >> greeting.txt
```

# 🗁 Creating Directories

Use `mkdir` to create a directory.

```bash
mkdir documents
```

Create multiple directories:

```bash
mkdir images videos backups
```

Create nested directories using `-p`.

```bash
mkdir -p projects/bash/scripts
```

The `-p` option creates missing parent directories and does not report an error if the target directory already exists.

Create directories with spaces in their names:

```bash
mkdir "Project Files"
```

# 🗁 Listing Files and Directories

Use `ls` to list directory contents.

```bash
ls
```

Common options:

| Command | Description |
|---|---|
| `ls -l` | Display detailed file information |
| `ls -a` | Include hidden files |
| `ls -h` | Display human-readable file sizes |
| `ls -lh` | Detailed listing with human-readable sizes |
| `ls -R` | Recursively list subdirectories |
| `ls -t` | Sort by modification time |
| `ls -S` | Sort by file size |
| `ls -d */` | List directories only |

Examples:

```bash
ls -lah
ls -lt
ls -lh /var/log
ls -R projects/
```

Hidden files in Linux usually begin with a dot.

```bash
ls -a
```

Examples include:

```text
.bashrc
.profile
.gitignore
```

# 🗁 Inspecting Files and Directories

Use `file` to identify the type of a file.

```bash
file report.txt
file image.png
file application
```

Use `stat` to display detailed metadata.

```bash
stat report.txt
```

Typical metadata includes:

* File type
* File size
* Permissions
* Owner and group
* Access time
* Modification time
* Change time
* Inode number

Check whether a path exists:

```bash
if [[ -e "report.txt" ]]; then
    echo "Path exists"
else
    echo "Path does not exist"
fi
```

Check whether a path is a regular file:

```bash
if [[ -f "report.txt" ]]; then
    echo "Regular file exists"
fi
```

Check whether a path is a directory:

```bash
if [[ -d "documents" ]]; then
    echo "Directory exists"
fi
```

# 🗁 Bash File Test Operators

Bash provides conditional operators for checking filesystem properties.

| Operator | Meaning |
|---|---|
| `-e` | Path exists |
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-L` | Symbolic link exists |
| `-r` | Path is readable |
| `-w` | Path is writable |
| `-x` | Path is executable |
| `-s` | File exists and has a size greater than zero |
| `-b` | Block device exists |
| `-c` | Character device exists |
| `-p` | Named pipe exists |
| `-S` | Unix domain socket exists |
| `-O` | Current user owns the file |
| `-G` | File belongs to the current user's effective group |
| `-nt` | First file is newer than the second |
| `-ot` | First file is older than the second |
| `-ef` | Both paths refer to the same filesystem object |

Examples:

```bash
file="report.txt"

if [[ -e "$file" ]]; then
    echo "Path exists"
fi

if [[ -f "$file" && -r "$file" ]]; then
    echo "Regular file is readable"
fi

if [[ -s "$file" ]]; then
    echo "File is not empty"
fi
```

Check whether a file is newer than another file:

```bash
if [[ "new.txt" -nt "old.txt" ]]; then
    echo "new.txt is newer"
fi
```

# 🗁 Reading File Contents

Use `cat` to display the complete contents of a file.

```bash
cat notes.txt
```

Display multiple files:

```bash
cat file1.txt file2.txt
```

Use `less` to inspect large files interactively.

```bash
less /var/log/syslog
```

Use `head` to display the first lines.

```bash
head notes.txt
head -n 5 notes.txt
```

Use `tail` to display the last lines.

```bash
tail notes.txt
tail -n 20 application.log
```

Follow a log file as new content is written:

```bash
tail -f application.log
```

For logs that may be rotated or replaced, use:

```bash
tail -F application.log
```

Use `nl` to display line numbers.

```bash
nl -ba notes.txt
```

# 🗁 Writing and Appending File Contents

Use output redirection to write data into files.

The `>` operator replaces the existing file contents.

```bash
echo "Application started" > application.log
```

The `>>` operator appends data.

```bash
echo "Application stopped" >> application.log
```

Use `printf` when precise formatting is required.

```bash
printf 'Name: %s\nRole: %s\n' "Iqbal" "Developer" > user.txt
```

Use a here-document to write multiple lines.

```bash
cat > configuration.txt <<'EOF'
APP_NAME=Hands-on-Notes
APP_ENV=production
APP_PORT=8080
EOF
```

Quoting the here-document delimiter prevents shell variable and command expansion inside the document.

To append a here-document:

```bash
cat >> configuration.txt <<'EOF'
APP_DEBUG=false
APP_LOG_LEVEL=info
EOF
```

# 🗁 Copying Files

Use `cp` to copy files.

```bash
cp source.txt destination.txt
```

Copy a file into a directory:

```bash
cp report.txt backups/
```

Copy multiple files:

```bash
cp file1.txt file2.txt backups/
```

Copy a directory recursively:

```bash
cp -r projects/ projects-backup/
```

Common options:

| Option | Description |
|---|---|
| `-r` | Copy directories recursively |
| `-i` | Prompt before overwriting |
| `-n` | Do not overwrite existing files |
| `-v` | Display copied files |
| `-p` | Preserve mode, ownership where permitted, and timestamps |
| `-a` | Archive mode; preserve attributes and copy recursively |

Examples:

```bash
cp -iv report.txt backups/
cp -av projects/ projects-backup/
```

For more advanced directory synchronization, `rsync` is often preferable.

```bash
rsync -av source/ destination/
```

The trailing slash on `source/` means its contents are copied into the destination.

# 🗁 Moving and Renaming Files

Use `mv` to move or rename files and directories.

Rename a file:

```bash
mv old-name.txt new-name.txt
```

Move a file into a directory:

```bash
mv report.txt documents/
```

Move multiple files:

```bash
mv file1.txt file2.txt backups/
```

Rename a directory:

```bash
mv old-project new-project
```

Common options:

| Option | Description |
|---|---|
| `-i` | Prompt before overwriting |
| `-n` | Do not overwrite existing files |
| `-v` | Display moved files |
| `-f` | Do not prompt before overwriting |

Example:

```bash
mv -iv report.txt backups/
```

# 🗁 Removing Files

Use `rm` to delete files.

```bash
rm unwanted.txt
```

Remove multiple files:

```bash
rm file1.txt file2.txt
```

Prompt before deleting:

```bash
rm -i report.txt
```

Force removal without prompting:

```bash
rm -f unwanted.txt
```

Remove files matching a pattern:

```bash
rm *.tmp
```

Be careful with wildcard patterns because they can match more files than intended.

# 🗁 Removing Directories

Use `rmdir` to remove an empty directory.

```bash
rmdir empty-directory
```

Remove nested empty directories:

```bash
rmdir -p parent/child/grandchild
```

Use `rm -r` to remove a directory and its contents recursively.

```bash
rm -r old-project/
```

Use interactive recursive removal:

```bash
rm -ri old-project/
```

Force recursive removal:

```bash
rm -rf old-project/
```

Recursive deletion is permanent in ordinary command-line workflows. Always verify the target path before executing destructive commands.

Avoid constructing deletion commands from unvalidated variables or allowing an empty variable to become part of a destructive path.

# 🗁 Finding Files and Directories

Use `find` to search for files and directories.

Search for a file by name:

```bash
find . -name "report.txt"
```

Search for directories:

```bash
find . -type d -name "backup"
```

Search for regular files:

```bash
find . -type f -name "*.log"
```

Search without case sensitivity:

```bash
find . -iname "*.jpg"
```

Search in a specific directory:

```bash
find /var/log -type f -name "*.log"
```

Search for files modified within the last seven days:

```bash
find . -type f -mtime -7
```

Search for files larger than 100 MB:

```bash
find . -type f -size +100M
```

Common `find` options:

| Expression | Description |
|---|---|
| `-name` | Match filename using a pattern |
| `-iname` | Match filename without case sensitivity |
| `-type f` | Match regular files |
| `-type d` | Match directories |
| `-type l` | Match symbolic links |
| `-mtime` | Filter by modification time in days |
| `-mmin` | Filter by modification time in minutes |
| `-size` | Filter by file size |
| `-empty` | Match empty files or directories |
| `-maxdepth` | Limit search depth |
| `-mindepth` | Set minimum search depth |

# 🗁 Searching File Contents

Use `grep` to search for text inside files.

Search for a word:

```bash
grep "ERROR" application.log
```

Search without case sensitivity:

```bash
grep -i "error" application.log
```

Display matching line numbers:

```bash
grep -n "ERROR" application.log
```

Search recursively in directories:

```bash
grep -r "database" ./config/
```

Search recursively while ignoring case:

```bash
grep -ri "password" ./config/
```

Search only filenames containing matches:

```bash
grep -rl "TODO" ./src/
```

Display lines that do not match:

```bash
grep -v "DEBUG" application.log
```

Use extended regular expressions:

```bash
grep -E "ERROR|WARNING" application.log
```

# 🗁 Processing Files with xargs

`xargs` builds command arguments from standard input.

For example, find log files and display their sizes:

```bash
find . -type f -name "*.log" -print0 |
    xargs -0 du -h
```

The `-print0` and `-0` options use null delimiters, making the command safe for filenames containing spaces, quotes, and newlines.

Delete matching temporary files:

```bash
find . -type f -name "*.tmp" -print0 |
    xargs -0 -r rm --
```

The `-r` option prevents `xargs` from running the command when there is no input on GNU systems. The `--` marks the end of command options.

# 🗁 Working with Symbolic Links

A symbolic link is a filesystem object that points to another path.

Create a symbolic link:

```bash
ln -s /var/www/html /home/iqbal/website
```

Create a symbolic link with a relative target:

```bash
ln -s ../shared/config.json config.json
```

Display symbolic links:

```bash
ls -l
```

Read the link target:

```bash
readlink config.json
```

Resolve a symbolic link to its canonical path:

```bash
readlink -f config.json
```

Remove a symbolic link:

```bash
rm config.json
```

Removing a symbolic link does not remove the target it points to.

Create a hard link:

```bash
ln original.txt hardlink.txt
```

A hard link refers to the same underlying filesystem object as the original file. Hard links generally cannot cross filesystem boundaries and normally cannot be created for directories by ordinary users.

# 🗁 Comparing Files

Use `diff` to compare two text files.

```bash
diff file1.txt file2.txt
```

Display a unified comparison:

```bash
diff -u file1.txt file2.txt
```

Ignore whitespace differences:

```bash
diff -w file1.txt file2.txt
```

Use `cmp` to compare files byte by byte.

```bash
cmp file1.bin file2.bin
```

Use `comm` to compare two sorted files line by line.

```bash
comm file1.txt file2.txt
```

`comm` expects both input files to be sorted.

# 🗁 File Permissions

Linux permissions determine who can read, write, and execute a file or directory.

Three permission categories:

* **User:** File owner.
* **Group:** Users belonging to the file's group.
* **Others:** Everyone else.

Permission types:

| Permission | Symbol | Numeric value |
|---|---|---|
| Read | `r` | `4` |
| Write | `w` | `2` |
| Execute | `x` | `1` |

Display permissions:

```bash
ls -l script.sh
```

Example:

```text
-rwxr-xr--
```

Change permissions using `chmod`.

```bash
chmod 755 script.sh
chmod 644 configuration.txt
```

Use symbolic permissions:

```bash
chmod u+x script.sh
chmod g-w configuration.txt
chmod o+r report.txt
```

Common permission values:

| Permission | Meaning |
|---|---|
| `777` | Everyone can read, write, and execute |
| `755` | Owner has full permissions; others can read and execute |
| `700` | Only owner has full permissions |
| `644` | Owner can read and write; others can read |
| `600` | Only owner can read and write |

For directories, execute permission allows users to traverse the directory and access entries when other required permissions are available.

# 🗁 Changing File Ownership

Use `chown` to change file ownership.

```bash
sudo chown iqbal report.txt
```

Change both owner and group:

```bash
sudo chown iqbal:developers project/
```

Change ownership recursively:

```bash
sudo chown -R iqbal:developers project/
```

Use `chgrp` to change only the group:

```bash
sudo chgrp developers report.txt
```

Changing ownership generally requires elevated privileges.

# 🗁 Getting File Information with du and df

Use `du` to inspect disk usage by files and directories.

```bash
du -sh documents/
```

Display sizes of immediate subdirectories:

```bash
du -h --max-depth=1 .
```

Use `df` to inspect filesystem capacity.

```bash
df -h
```

Check the filesystem containing a specific path:

```bash
df -h /var/log
```

Difference:

| Command | Purpose |
|---|---|
| `du` | Reports space used by files and directories |
| `df` | Reports filesystem-level capacity and available space |

# 🗁 Creating Archives and Extracting Files

Use `tar` to archive files and directories.

Create a compressed `.tar.gz` archive:

```bash
tar -czf backup.tar.gz documents/
```

Extract a `.tar.gz` archive:

```bash
tar -xzf backup.tar.gz
```

List archive contents:

```bash
tar -tzf backup.tar.gz
```

Extract into a specific directory:

```bash
mkdir -p restore/

tar -xzf backup.tar.gz -C restore/
```

Common `tar` options:

| Option | Description |
|---|---|
| `-c` | Create archive |
| `-x` | Extract archive |
| `-t` | List archive contents |
| `-z` | Use gzip compression |
| `-j` | Use bzip2 compression |
| `-J` | Use xz compression |
| `-f` | Specify archive filename |
| `-v` | Display processed files |
| `-C` | Change directory before processing |

Create an archive using bzip2:

```bash
tar -cjf backup.tar.bz2 documents/
```

Extract it:

```bash
tar -xjf backup.tar.bz2
```

Create an archive using xz:

```bash
tar -cJf backup.tar.xz documents/
```

Extract it:

```bash
tar -xJf backup.tar.xz
```

# 🗁 Working with File Extensions

File extensions are part of filenames and do not necessarily determine the actual file format.

Rename a file extension:

```bash
mv document.txt document.md
```

Extract the filename without its extension:

```bash
filename="report.txt"

echo "${filename%.*}"
```

Output:

```text
report
```

Extract the extension:

```bash
filename="report.txt"

echo "${filename##*.}"
```

Output:

```text
txt
```

Extract the basename from a path:

```bash
path="/home/iqbal/documents/report.txt"

basename "$path"
```

Output:

```text
report.txt
```

Extract the directory name:

```bash
dirname "$path"
```

Output:

```text
/home/iqbal/documents
```

For filenames containing multiple dots, parameter expansion removes the shortest or longest matching suffix depending on the operator.

```bash
filename="backup.tar.gz"

echo "${filename%.*}"    # backup.tar
echo "${filename%%.*}"   # backup
```

# 🗁 Handling Filenames with Spaces

Always quote variables that contain file paths.

Incorrect:

```bash
file=My Report.txt

cat $file
```

Correct:

```bash
file="My Report.txt"

cat "$file"
```

Use arrays to safely process multiple filenames:

```bash
files=("My Report.txt" "Project Notes.md" "Application Log.txt")

for file in "${files[@]}"; do
    printf 'Processing: %s\n' "$file"
done
```

For filenames that may contain newlines, use null-delimited processing rather than relying on line-based parsing.

```bash
while IFS= read -r -d '' file; do
    printf 'File: %s\n' "$file"
done < <(find . -type f -print0)
```

# 🗁 Handling Temporary Files

Use `mktemp` to create temporary files safely.

```bash
temp_file=$(mktemp)

printf '%s\n' "Temporary data" > "$temp_file"

cat "$temp_file"

rm -f -- "$temp_file"
```

Create a temporary directory:

```bash
temp_dir=$(mktemp -d)

mkdir -p "$temp_dir/logs"

printf '%s\n' "Application started" > "$temp_dir/logs/app.log"
```

Use a cleanup trap to remove temporary resources when a script exits.

```bash
#!/usr/bin/env bash

set -euo pipefail

temp_dir=$(mktemp -d)

cleanup() {
    rm -rf -- "$temp_dir"
}

trap cleanup EXIT

printf '%s\n' "Temporary workspace" > "$temp_dir/data.txt"

cat "$temp_dir/data.txt"
```

The `EXIT` trap runs when the shell exits, including normal completion and many error exits.

# 🗁 Working with Filenames Using find and while

A reliable way to process files recursively is to combine `find -print0` with a null-delimited `while` loop.

```bash
#!/usr/bin/env bash

while IFS= read -r -d '' file; do
    printf 'File: %s\n' "$file"
done < <(find . -type f -name "*.log" -print0)
```

This approach safely handles spaces, tabs, quotes, and newline characters in filenames.

Avoid parsing `ls` output for file processing because filenames can contain characters that make its output ambiguous.

# 🗁 Practical Example: Directory Backup Script

The following script creates a timestamped compressed backup of a source directory.

```bash
#!/usr/bin/env bash

set -euo pipefail

source_dir="${1:-}"
backup_dir="${2:-./backups}"

if [[ -z "$source_dir" ]]; then
    echo "Usage: $0 <source-directory> [backup-directory]" >&2
    exit 1
fi

if [[ ! -d "$source_dir" ]]; then
    echo "Error: Source directory does not exist: $source_dir" >&2
    exit 1
fi

mkdir -p -- "$backup_dir"

timestamp=$(date +%Y%m%d_%H%M%S)
source_name=$(basename -- "$source_dir")
archive="$backup_dir/${source_name}_${timestamp}.tar.gz"

tar -czf "$archive" -C "$(dirname -- "$source_dir")" "$source_name"

echo "Backup created: $archive"
```

Usage:

```bash
./backup.sh /home/iqbal/projects /home/iqbal/backups
```

The script:

* Validates the source directory.
* Creates the backup destination when necessary.
* Generates a timestamp.
* Creates a compressed archive.
* Reports the resulting archive path.

# 🗁 Practical Example: Find and Remove Old Log Files

This script identifies log files older than a specified number of days.

```bash
#!/usr/bin/env bash

set -euo pipefail

log_dir="${1:-/var/log/myapp}"
days="${2:-30}"

if [[ ! -d "$log_dir" ]]; then
    echo "Error: Log directory does not exist: $log_dir" >&2
    exit 1
fi

if [[ ! "$days" =~ ^[0-9]+$ ]]; then
    echo "Error: Days must be a non-negative integer" >&2
    exit 1
fi

echo "Log files older than $days days:"

find "$log_dir" -type f -name "*.log" -mtime "+$days" -print
```

To delete the identified files after reviewing the results, use:

```bash
find "$log_dir" -type f -name "*.log" -mtime "+$days" -delete
```

The deletion command should only be used after confirming the directory, filename pattern, and age criteria.

# 🗁 Practical Example: Create a Project Structure

Use Bash to create a reusable project directory structure.

```bash
#!/usr/bin/env bash

set -euo pipefail

project="${1:-my-project}"

if [[ -e "$project" ]]; then
    echo "Error: Target already exists: $project" >&2
    exit 1
fi

mkdir -p "$project"/{src,tests,docs,config,logs,backups}

touch "$project/README.md"
touch "$project/.gitignore"
touch "$project/config/app.conf"
touch "$project/logs/application.log"

echo "Project structure created:"
find "$project" -print
```

Example output:

```text
my-project
my-project/src
my-project/tests
my-project/docs
my-project/config
my-project/config/app.conf
my-project/logs
my-project/logs/application.log
my-project/backups
my-project/README.md
my-project/.gitignore
```

# 🗁 Common Filesystem Mistakes

**Forgetting to quote file paths**

Incorrect:

```bash
cp My Report.txt backups/
```

Correct:

```bash
cp "My Report.txt" backups/
```

**Using `>` when intending to append**

Incorrect:

```bash
echo "New entry" > application.log
```

Correct:

```bash
echo "New entry" >> application.log
```

**Using `rm` without validating paths**

Before deleting files, verify the target:

```bash
target="./old-backups"

if [[ -d "$target" && "$target" != "/" ]]; then
    rm -r -- "$target"
fi
```

This is a basic validation example, not a replacement for carefully validating dynamically generated paths.

**Using `ls` output in loops**

Avoid:

```bash
for file in $(ls); do
    echo "$file"
done
```

Use:

```bash
for file in *; do
    [[ -e "$file" ]] || continue
    printf '%s\n' "$file"
done
```

For recursive processing or filenames containing newlines, prefer null-delimited `find` processing.

**Confusing symbolic links with their targets**

Removing a symbolic link removes the link, not the referenced file or directory.

**Assuming file extensions identify file types**

Use `file` when you need to inspect the actual file format.

**Ignoring permission errors**

Filesystem operations may fail because the current user lacks the required permissions. Check ownership and permissions before using elevated privileges.

# 🗁 Best Practices

* Use absolute paths when scripts must operate independently of the caller's working directory.
* Quote all variables containing filenames or paths.
* Use `mkdir -p` for reliable directory creation.
* Use `cp -a` when preserving directory attributes matters.
* Use `rsync` for advanced file synchronization and incremental backups.
* Prefer `find` for recursive filesystem searches.
* Use null-delimited processing for filenames that may contain unusual characters.
* Never parse `ls` output to build filenames.
* Verify targets before performing destructive operations.
* Use `mktemp` for temporary files and directories.
* Use traps to clean up temporary resources.
* Apply the principle of least privilege when setting permissions.
* Avoid unnecessary recursive permission and ownership changes.
* Test backup archives and restoration procedures instead of assuming that archive creation guarantees recoverability.

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Current directory | `pwd` |
| Change directory | `cd /path` |
| Create file | `touch file.txt` |
| Create directory | `mkdir directory` |
| Create nested directories | `mkdir -p parent/child` |
| List files | `ls -lah` |
| Inspect file type | `file filename` |
| File metadata | `stat filename` |
| Read file | `cat filename` |
| Read first lines | `head -n 10 filename` |
| Read last lines | `tail -n 10 filename` |
| Follow log | `tail -f application.log` |
| Copy file | `cp source destination` |
| Copy directory | `cp -r source destination` |
| Move file | `mv source destination` |
| Delete file | `rm filename` |
| Delete directory | `rm -r directory` |
| Remove empty directory | `rmdir directory` |
| Find files | `find . -type f` |
| Find directories | `find . -type d` |
| Search file contents | `grep "text" file.txt` |
| Create symbolic link | `ln -s target link` |
| Read symbolic link | `readlink link` |
| Change permissions | `chmod 755 file` |
| Change ownership | `chown user:group file` |
| Disk usage | `du -sh directory` |
| Filesystem capacity | `df -h` |
| Compare files | `diff file1 file2` |
| Create archive | `tar -czf backup.tar.gz directory/` |
| Extract archive | `tar -xzf backup.tar.gz` |
| Create temporary file | `mktemp` |
| Create temporary directory | `mktemp -d` |

# 🗁 Related Topics

* [Bash Variables](./01-variables.md)
* [Bash Conditions](./02-conditions.md)
* [Bash Loops](./03-loops.md)
* [Bash Functions](./04-functions.md)
* [Bash Arrays](./05-arrays.md)
* [Bash Text Processing](./07-text-processing.md)
