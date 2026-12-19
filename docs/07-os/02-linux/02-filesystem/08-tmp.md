# Linux Temporary Files Directory (`/tmp`)

The `/tmp` directory is a standard Linux filesystem location used to store temporary files created by applications, users, scripts, and system processes.

Temporary files are generally used for short-lived operations such as file processing, application execution, data conversion, downloads, inter-process communication, and installation tasks.

Unlike persistent storage directories, `/tmp` is not intended for long-term data storage. Its contents may be removed automatically during system startup or through periodic cleanup policies.

Understanding `/tmp` is important for Linux administration, application development, security, and troubleshooting.

# 🗁 Understanding `/tmp`

### 🖆 What Is `/tmp`?

`/tmp` is a shared directory for temporary files.

Typical contents might include:

```text
/tmp/
├── application-temp/
├── download.tmp
├── session-data/
├── processing-12345.tmp
├── installer-cache/
└── application.lock
```

The actual files depend on currently running applications and system cleanup policies.

### 🖆 Why Is `/tmp` Used?

Applications frequently need temporary storage while performing operations.

Common examples include:

* Temporary file creation.
* Document conversion.
* Archive extraction.
* File uploads and downloads.
* Application installation.
* Intermediate processing results.
* Temporary sockets and communication files.
* Script execution.
* Testing and development.

For example, an application might:

1. Read an input file.
2. Create a temporary working file.
3. Process the data.
4. Save the final output elsewhere.
5. Remove the temporary file.

### 🖆 Characteristics of `/tmp`

| Characteristic | Description |
|---|---|
| Purpose | Temporary storage |
| Scope | Shared system directory |
| Access | Depends on directory and file permissions |
| Lifetime | Not guaranteed across reboots |
| Cleanup | Distribution and administrator dependent |
| Typical use | Intermediate application data |

Applications should not assume that files under `/tmp` will remain available indefinitely.

### 🖆 `/tmp` vs `/var/tmp`

Both directories store temporary files, but their intended lifetimes differ.

| Characteristic | `/tmp` | `/var/tmp` |
|---|---|---|
| Purpose | Short-lived temporary data | Longer-lived temporary data |
| Reboot persistence | May be cleaned during boot | Generally expected to survive reboot |
| Cleanup | Often more aggressive | Usually less aggressive |
| Typical use | Intermediate processing files | Temporary work requiring longer retention |

Actual cleanup policies vary by Linux distribution and system configuration.

### 🖆 `/tmp` vs `/var`

| Directory | Purpose |
|---|---|
| `/tmp` | Temporary files |
| `/var` | Variable operational data |
| `/var/tmp` | Longer-lived temporary files |
| `/var/lib` | Persistent application state |
| `/var/log` | System and application logs |

Do not use `/tmp` as a replacement for persistent application storage.

# 🗁 Permissions and Security

### 🖆 Default `/tmp` Permissions

The `/tmp` directory commonly has permissions:

```text
drwxrwxrwt
```

Inspect them:

```bash
ls -ld /tmp
```

A typical result:

```text
drwxrwxrwt  20 root root 4096 Nov 27 10:00 /tmp
```

The permission bits have important meanings:

| Permission | Meaning |
|---|---|
| `d` | Directory |
| First `rwx` | Owner permissions |
| Second `rwx` | Group permissions |
| Third `rwt` | Other users' permissions plus sticky bit |

### 🖆 Sticky Bit

The sticky bit is a special directory permission.

In a shared writable directory such as `/tmp`, it prevents ordinary users from deleting or renaming files belonging to other users, even though everyone can create files there.

For example:

* Alice creates `/tmp/alice.tmp`.
* Bob creates `/tmp/bob.tmp`.
* Both users can create files in `/tmp`.
* Bob cannot normally delete Alice's file.
* Alice can delete her own file.

The directory owner and privileged users retain their administrative capabilities.

### 🖆 Understanding the `t` Permission

The final `t` in:

```text
drwxrwxrwt
```

indicates the sticky bit is enabled.

Without the sticky bit, a shared writable directory could allow users to remove or rename one another's directory entries, subject to directory permissions.

### 🖆 Set Sticky Bit

Set the sticky bit:

```bash
sudo chmod +t /tmp
```

Inspect:

```bash
ls -ld /tmp
```

The symbolic permission should include `t`.

### 🖆 Numeric Permission Representation

The common `/tmp` permission is:

```text
1777
```

Breakdown:

| Value | Meaning |
|---|---|
| `1` | Sticky bit |
| `7` | Owner: read, write, execute |
| `7` | Group: read, write, execute |
| `7` | Others: read, write, execute |

Set it explicitly:

```bash
sudo chmod 1777 /tmp
```

The sticky bit is important for safely sharing a writable temporary directory.

### 🖆 Temporary File Security

Temporary files can contain sensitive information.

Examples:

* Extracted credentials.
* Session data.
* Uploaded documents.
* Database exports.
* Intermediate application results.
* Authentication tokens.

Applications should:

* Use restrictive file permissions.
* Avoid predictable temporary filenames.
* Create files securely.
* Remove temporary files when they are no longer needed.
* Avoid storing secrets unnecessarily.
* Validate files before processing them.

### 🖆 Avoid Predictable Temporary Filenames

A program that always creates:

```text
/tmp/application.tmp
```

may encounter filename collisions or security problems.

Another process might create that filename first.

Applications should use secure temporary-file creation mechanisms that provide unique names and appropriate permissions.

For shell scripts, `mktemp` is useful.

Example:

```bash
TEMP_FILE=$(mktemp)
```

Use the generated file:

```bash
echo "Temporary data" > "$TEMP_FILE"
cat "$TEMP_FILE"
```

Remove it:

```bash
rm -f "$TEMP_FILE"
```

### 🖆 Temporary Directory Creation

Create a temporary directory securely:

```bash
TEMP_DIR=$(mktemp -d)
```

Inspect it:

```bash
echo "$TEMP_DIR"
ls -ld "$TEMP_DIR"
```

Use it:

```bash
mkdir -p "$TEMP_DIR/output"
```

Remove it when finished:

```bash
rm -rf -- "$TEMP_DIR"
```

A script should ensure that its cleanup logic targets only the directory it created.

# 🗁 Managing Temporary Files

### 🖆 Inspect `/tmp`

List files:

```bash
ls -lah /tmp
```

Show directory sizes:

```bash
du -sh /tmp
```

Display file types:

```bash
find /tmp -maxdepth 1 -type f -exec file {} \;
```

Inspect directory permissions:

```bash
stat /tmp
```

### 🖆 Create a Temporary File

Create a file:

```bash
touch /tmp/example.tmp
```

Write data:

```bash
echo "Temporary Linux data" > /tmp/example.tmp
```

Read it:

```bash
cat /tmp/example.tmp
```

Remove it:

```bash
rm /tmp/example.tmp
```

### 🖆 Create a Temporary Directory

Create a directory:

```bash
mkdir /tmp/application-test
```

Create a file inside it:

```bash
touch /tmp/application-test/data.txt
```

Inspect:

```bash
find /tmp/application-test -print
```

Remove the test directory:

```bash
rm -r /tmp/application-test
```

### 🖆 Find Old Temporary Files

Find regular files that have not been modified for one day:

```bash
find /tmp -type f -mtime +1 -print
```

Find files older than seven days:

```bash
find /tmp -type f -mtime +7 -print
```

These commands only identify files. They do not automatically establish whether an application still needs them.

### 🖆 Find Large Temporary Files

Find files larger than 100 MB:

```bash
sudo find /tmp -type f -size +100M -print
```

Display their sizes:

```bash
sudo find /tmp -type f -size +100M -exec du -h {} \;
```

Large temporary files can indicate application processing, incomplete downloads, or cleanup problems.

### 🖆 Remove Selected Temporary Files

Inspect the target files first:

```bash
find /tmp -type f -name "*.tmp" -print
```

Remove matching files only after confirming they are no longer needed:

```bash
find /tmp -type f -name "*.tmp" -delete
```

Avoid indiscriminately deleting all files in `/tmp` while applications are running.

# 🗁 Automatic Temporary File Cleanup

### 🖆 Why Automatic Cleanup Is Necessary

Temporary files can accumulate over time.

Without cleanup, they may consume disk space and inodes.

Automatic cleanup helps:

* Prevent storage exhaustion.
* Remove stale temporary files.
* Control filesystem usage.
* Reduce unnecessary data retention.

Cleanup behavior depends on the Linux distribution and administrator configuration.

### 🖆 systemd-tmpfiles

Modern systemd-based systems commonly use `systemd-tmpfiles` to manage temporary directories and files.

Inspect configuration:

```bash
ls -lah /etc/tmpfiles.d/
ls -lah /usr/lib/tmpfiles.d/
```

Distribution-specific files may also exist under:

```text
/run/tmpfiles.d/
```

Inspect the systemd tmpfiles command:

```bash
systemd-tmpfiles --help
```

### 🖆 Temporary File Cleanup Configuration

Systemd tmpfiles configuration can define:

* Directories to create.
* Ownership and permissions.
* Files to remove.
* Age-based cleanup policies.
* Runtime directory management.

A rule may look like:

```text
# Type Path Mode User Group Age Argument
d /tmp/example-app 1777 root root 7d -
```

This example defines a directory managed by tmpfiles with an age-related cleanup policy.

The exact behavior depends on the rule type and systemd version.

### 🖆 Inspect Cleanup Configuration

Search for temporary-directory rules:

```bash
grep -RniE '^[dDeEqQ]' \
    /etc/tmpfiles.d/ \
    /usr/lib/tmpfiles.d/ 2>/dev/null
```

List relevant configuration files:

```bash
systemd-tmpfiles --cat-config
```

### 🖆 Run Cleanup

Run the age-based cleanup operation:

```bash
sudo systemd-tmpfiles --clean
```

Create or adjust configured directories:

```bash
sudo systemd-tmpfiles --create
```

Before changing cleanup policies, inspect the existing configuration and understand which applications depend on the affected paths.

### 🖆 Reboot Cleanup

Some Linux systems clean `/tmp` during startup.

Other systems may preserve its contents and rely on age-based cleanup.

Inspect the active policy rather than assuming that all distributions behave identically.

# 🗁 `/tmp` and Memory-Backed Filesystems

### 🖆 Understanding `tmpfs`

`tmpfs` is a temporary filesystem that stores data in virtual memory, using RAM and potentially swap.

Some Linux systems mount `/tmp` as `tmpfs`.

This means temporary files may consume memory-backed storage instead of ordinary disk storage.

### 🖆 Check How `/tmp` Is Mounted

Run:

```bash
findmnt /tmp
```

Inspect filesystem type:

```bash
df -hT /tmp
```

If the filesystem type is `tmpfs`, `/tmp` is memory-backed.

If it is an ordinary disk filesystem, temporary files consume that filesystem's storage.

### 🖆 Benefits of `tmpfs`

* Fast temporary storage.
* Automatic loss of contents after reboot.
* Reduced writes to persistent storage.
* Useful for temporary processing data.

### 🖆 Limitations of `tmpfs`

* Uses memory resources.
* Can consume swap when configured and available.
* Has a configured size limit.
* Large temporary files can create memory pressure.
* Contents are not intended to persist across reboot.

### 🖆 Configure a `tmpfs` Mount

A temporary `tmpfs` mount can be created for testing:

```bash
sudo mkdir -p /mnt/tmpfs-test
sudo mount -t tmpfs -o size=256M tmpfs /mnt/tmpfs-test
```

Inspect it:

```bash
df -hT /mnt/tmpfs-test
```

Create a test file:

```bash
echo "Memory-backed temporary data" \
    | sudo tee /mnt/tmpfs-test/example.txt
```

Unmount it:

```bash
sudo umount /mnt/tmpfs-test
```

Verify:

```bash
findmnt /mnt/tmpfs-test
```

This exercise creates a separate test mount. It does not modify the system's existing `/tmp`.

# 🗁 Environment Variables and Temporary Directories

### 🖆 `$TMPDIR`

Many applications use the `TMPDIR` environment variable to determine where temporary files should be created.

Inspect it:

```bash
echo "$TMPDIR"
```

If it is unset, applications commonly fall back to `/tmp` or use another application-specific default.

### 🖆 Configure a Temporary Directory for a Session

Create a directory:

```bash
mkdir -p "$HOME/tmp"
```

Set the variable:

```bash
export TMPDIR="$HOME/tmp"
```

Verify:

```bash
echo "$TMPDIR"
```

Applications that honor `TMPDIR` may use this directory for temporary file creation.

### 🖆 Temporary Directories in Shell Scripts

A shell script can use `mktemp` and a cleanup trap.

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

TEMP_DIR=$(mktemp -d)

cleanup() {
    rm -rf -- "$TEMP_DIR"
}

trap cleanup EXIT

echo "Working directory: $TEMP_DIR"

mkdir -p "$TEMP_DIR/output"

echo "Processing temporary data" \
    > "$TEMP_DIR/output/result.txt"

cat "$TEMP_DIR/output/result.txt"
```

The `EXIT` trap runs the cleanup function when the script exits.

This pattern helps ensure temporary files are removed after normal script completion.

# 🗁 `/tmp` in Software Development

### 🖆 File Upload Processing

A web application may temporarily store uploaded files before validating or moving them to permanent storage.

Example workflow:

```text
Client Upload
     |
     v
Temporary File
     |
     v
Validation
     |
     v
Processing
     |
     v
Persistent Storage
```

Temporary uploads should have:

* Unique filenames.
* Appropriate permissions.
* File size limits.
* Content validation.
* Controlled retention.
* Cleanup after processing.

### 🖆 Archive Extraction

An application may extract an archive into a temporary directory before installing or processing its contents.

Example:

```bash
TEMP_DIR=$(mktemp -d)

tar -xzf application.tar.gz -C "$TEMP_DIR"

find "$TEMP_DIR" -maxdepth 2 -type f
```

The extracted data can then be validated before being moved to its final destination.

### 🖆 Build and Compilation Workflows

Build tools frequently create temporary files during compilation.

Examples include:

* Intermediate object files.
* Temporary compiler outputs.
* Generated source files.
* Build caches.
* Temporary archives.

Some tools use `/tmp`, while others use project-specific build directories or configurable temporary locations.

### 🖆 Database Temporary Operations

Database engines may use temporary storage for:

* Sorting.
* Hash joins.
* Intermediate query results.
* Temporary tables.
* Query processing.

Their temporary storage locations are database-specific and may not necessarily be `/tmp`.

Inspect database configuration before changing temporary storage paths.

### 🖆 Temporary Data in Containerized Applications

Containers can have their own temporary directories.

For example:

```bash
docker run --rm ubuntu:latest \
    sh -c 'echo "Temporary container data" > /tmp/test.txt && cat /tmp/test.txt'
```

Container temporary files may exist within the container's writable layer or a mounted temporary filesystem.

Their persistence depends on the container lifecycle and storage configuration.

# 🗁 Troubleshooting `/tmp`

### 🖆 No Space Left on Device

An application may fail with:

```text
No space left on device
```

Check available space:

```bash
df -h /tmp
```

Check inode availability:

```bash
df -i /tmp
```

Find large files:

```bash
sudo find /tmp -type f -size +100M -print
```

Investigate whether the issue is caused by filesystem capacity or inode exhaustion.

### 🖆 Permission Denied

Inspect directory permissions:

```bash
ls -ld /tmp
```

The standard permission is commonly:

```text
drwxrwxrwt
```

If the permissions are incorrect, an administrator can restore the conventional mode:

```bash
sudo chmod 1777 /tmp
```

### 🖆 Application Cannot Create Temporary Files

Check:

```bash
df -h /tmp
df -i /tmp
ls -ld /tmp
```

Inspect environment variables:

```bash
env | grep -E '^(TMPDIR|TMP|TEMP)='
```

Verify that the application has access to its configured temporary directory.

### 🖆 Temporary Files Disappear

Possible causes include:

* Automatic cleanup.
* System reboot.
* Application cleanup.
* Container termination.
* Temporary filesystem remounting.
* Administrative deletion.

Inspect system cleanup configuration:

```bash
systemd-tmpfiles --cat-config
```

Check whether `/tmp` uses `tmpfs`:

```bash
findmnt /tmp
```

### 🖆 Too Many Temporary Files

Count regular files:

```bash
find /tmp -type f | wc -l
```

Count directories:

```bash
find /tmp -type d | wc -l
```

Identify directories with many files:

```bash
find /tmp -type f -printf '%h\n' |
    sort |
    uniq -c |
    sort -nr |
    head -20
```

Investigate which applications are generating the files.

### 🖆 Identify Processes Using Temporary Files

Use `lsof`:

```bash
sudo lsof +D /tmp
```

This can identify processes accessing files under `/tmp`, although recursive inspection can be expensive on directories containing many files.

Inspect a specific file:

```bash
sudo lsof /tmp/example.tmp
```

Do not remove files that are actively required by running processes.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore `/tmp`

Run:

```bash
ls -lah /tmp
ls -ld /tmp
du -sh /tmp
```

Identify its permissions and current storage usage.

### 🖆 Exercise: Inspect the Sticky Bit

Run:

```bash
stat /tmp
```

Identify the sticky bit in the directory's permission information.

Set the conventional permission:

```bash
sudo chmod 1777 /tmp
```

Verify:

```bash
ls -ld /tmp
```

### 🖆 Exercise: Create a Temporary File

Run:

```bash
TEMP_FILE=$(mktemp)

echo "Linux temporary file exercise" > "$TEMP_FILE"

cat "$TEMP_FILE"

rm -f "$TEMP_FILE"
```

Explain why `mktemp` is preferable to using a predictable filename.

### 🖆 Exercise: Create a Temporary Directory

Run:

```bash
TEMP_DIR=$(mktemp -d)

echo "Temporary directory: $TEMP_DIR"

mkdir -p "$TEMP_DIR/data"
touch "$TEMP_DIR/data/example.txt"

find "$TEMP_DIR" -print

rm -rf -- "$TEMP_DIR"
```

### 🖆 Exercise: Compare `/tmp` and `/var/tmp`

Run:

```bash
ls -ld /tmp /var/tmp
df -hT /tmp /var/tmp
```

Compare their permissions, filesystem types, and cleanup expectations.

### 🖆 Exercise: Inspect Temporary File Cleanup

Run:

```bash
systemd-tmpfiles --cat-config
```

Search for relevant rules:

```bash
grep -Rni '/tmp' \
    /etc/tmpfiles.d/ \
    /usr/lib/tmpfiles.d/ 2>/dev/null
```

Explain how automatic cleanup policies are configured.

### 🖆 Exercise: Inspect Memory-Backed Temporary Storage

Run:

```bash
findmnt /tmp
df -hT /tmp
free -h
```

Determine whether `/tmp` uses `tmpfs` and examine available memory.

### 🖆 Exercise: Build a Temporary Processing Script

Create `temporary-processing.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

TEMP_DIR=$(mktemp -d)

cleanup() {
    echo "Cleaning temporary directory..."
    rm -rf -- "$TEMP_DIR"
}

trap cleanup EXIT

INPUT_FILE="$TEMP_DIR/input.txt"
OUTPUT_FILE="$TEMP_DIR/output.txt"

cat > "$INPUT_FILE" <<'EOF'
Linux
Filesystem
Temporary
Storage
EOF

echo "Processing input..."

sort "$INPUT_FILE" > "$OUTPUT_FILE"

echo "Processed output:"
cat "$OUTPUT_FILE"
```

Make it executable:

```bash
chmod +x temporary-processing.sh
```

Run it:

```bash
./temporary-processing.sh
```

Explain how the script creates, uses, and removes temporary data.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of `/tmp`?
2. Why should applications avoid using `/tmp` for permanent data?
3. What is the difference between `/tmp` and `/var/tmp`?
4. What are the common permissions of `/tmp`?
5. What does the sticky bit accomplish?
6. What does the numeric permission `1777` represent?
7. Why should temporary files use unique filenames?
8. What does `mktemp` do?
9. How can you create a temporary directory securely?
10. What is the purpose of the `TMPDIR` environment variable?
11. What is `tmpfs`?
12. How can you determine whether `/tmp` uses `tmpfs`?
13. What is the difference between filesystem capacity and inode availability?
14. How can automatic temporary file cleanup be configured?
15. What does `systemd-tmpfiles --clean` do?
16. Why should applications remove temporary files after processing?
17. Why can deleting files under `/tmp` affect running applications?
18. How can you identify processes using temporary files?
19. Why should sensitive information be protected when stored temporarily?
20. How can a shell script guarantee cleanup when it exits?

# 🗁 Key Takeaways

* `/tmp` is a shared location for temporary files.
* Temporary files are not guaranteed to survive system reboots.
* `/var/tmp` is generally intended for temporary files with a longer expected lifetime.
* `/tmp` commonly uses permissions `1777`.
* The sticky bit helps prevent users from deleting or renaming other users' files in shared writable directories.
* `mktemp` provides secure temporary-file and temporary-directory creation.
* `$TMPDIR` can influence where applications create temporary files.
* `tmpfs` provides memory-backed temporary storage.
* `systemd-tmpfiles` can manage temporary directory creation and cleanup.
* Disk capacity and inode usage should both be monitored.
* Temporary files can contain sensitive information and require appropriate permissions.
* Applications should clean up temporary data when it is no longer needed.
* Shell scripts can use `trap` to perform reliable cleanup.
* Temporary storage should remain separate from persistent application data.
