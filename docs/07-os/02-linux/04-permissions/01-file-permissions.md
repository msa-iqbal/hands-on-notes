# Linux File Permissions

Linux is a multi-user operating system. Multiple users and processes can access the same filesystem, so Linux needs a mechanism to control who can read, modify, and execute files.

Linux file permissions define which operations are allowed for the file owner, the file's group, and other users.

Understanding file permissions is essential for system administration, application deployment, security, and troubleshooting.

# 🗁 What Are File Permissions?

File permissions are access-control rules associated with filesystem objects.

For ordinary files, permissions determine whether a user can:

* **Read (`r`)** — View file contents.
* **Write (`w`)** — Modify or truncate file contents.
* **Execute (`x`)** — Execute the file as a program or script, subject to other execution requirements.

For directories, these permissions have different meanings:

* **Read (`r`)** — List directory entries, subject to search permission.
* **Write (`w`)** — Create, remove, or rename directory entries, generally requiring execute permission too.
* **Execute (`x`)** — Search or traverse the directory and access entries when their names are known.

# 🗁 Understand the Three Permission Classes

Linux divides standard file permissions into three classes.

| Permission class | Symbol | Description |
|---|---|---|
| User / Owner | `u` | The user who owns the file |
| Group | `g` | Users who belong to the file's group |
| Others | `o` | All users who are neither the owner nor members of the owning group |

A fourth concept, **All (`a`)**, represents all three classes: user, group, and others.

# 🗁 View File Permissions with ls

Use `ls -l` to display detailed information about files and directories.

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 developer developers 1024 Nov 27 10:30 notes.txt
drwxr-xr-x 2 developer developers 4096 Nov 27 10:35 projects
-rwxr-xr-x 1 developer developers 2048 Nov 27 10:40 script.sh
```

The first column contains the file type and permission information.

For example:

```text
-rwxr-xr--
```

Breakdown:

```text
- | rwx | r-x | r--
    user  group others
```

| Section | Value | Meaning |
|---|---|---|
| File type | `-` | Regular file |
| User | `rwx` | Owner can read, write, and execute |
| Group | `r-x` | Group can read and execute |
| Others | `r--` | Other users can only read |

# 🗁 Understand File-Type Indicators

The first character in the permission string identifies the filesystem object type.

| Symbol | File type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe (FIFO) |
| `s` | Unix domain socket |

Examples:

```text
-rw-r--r--  Regular file
drwxr-xr-x  Directory
lrwxrwxrwx  Symbolic link
crw-rw----  Character device
brw-rw----  Block device
prw-r--r--  Named pipe
srwxr-xr-x  Unix socket
```

The displayed permissions of a symbolic link are generally not used to control access through it. Access is governed by the target and the directories in its path.

# 🗁 Understand Read, Write, and Execute Permissions

Each permission class can have three basic permissions.

| Permission | Symbol | Numeric value | Meaning for files |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents |
| Write | `w` | 2 | Modify file contents |
| Execute | `x` | 1 | Execute the file |

The same permissions behave differently for directories.

| Permission | Meaning for directories |
|---|---|
| Read (`r`) | List directory entries |
| Write (`w`) | Create, remove, and rename entries |
| Execute (`x`) | Search and traverse the directory |

For example, a directory with read permission but without execute permission may allow directory listing in some circumstances, but users cannot normally access entries within it by name.

# 🗁 Understand Permission Combinations

The three basic permissions can be combined in different ways.

| Symbol | Numeric value | Meaning |
|---|---:|---|
| `---` | 0 | No permissions |
| `--x` | 1 | Execute only |
| `-w-` | 2 | Write only |
| `-wx` | 3 | Write and execute |
| `r--` | 4 | Read only |
| `r-x` | 5 | Read and execute |
| `rw-` | 6 | Read and write |
| `rwx` | 7 | Read, write, and execute |

These numeric values are used by the `chmod` command.

# 🗁 Understand Numeric Permission Notation

Linux supports numeric (octal) permission notation.

Each permission class has a value calculated by adding its permissions:

* Read = 4
* Write = 2
* Execute = 1

For example:

```text
rwx = 4 + 2 + 1 = 7
rw- = 4 + 2     = 6
r-x = 4     + 1 = 5
r-- = 4         = 4
```

A complete permission value contains three digits:

```text
755
```

Breakdown:

```text
7 | 5 | 5
  user group others
```

Therefore:

```text
755 = rwxr-xr-x
644 = rw-r--r--
700 = rwx------
600 = rw-------
```

Examples:

| Numeric mode | Symbolic mode | Description |
|---|---|---|
| `777` | `rwxrwxrwx` | Everyone has full permissions |
| `755` | `rwxr-xr-x` | Owner has full permissions; others can read and execute |
| `750` | `rwxr-x---` | Owner has full permissions; group can read and execute |
| `700` | `rwx------` | Only the owner has permissions |
| `644` | `rw-r--r--` | Owner can read and write; others can read |
| `640` | `rw-r-----` | Owner can read and write; group can read |
| `600` | `rw-------` | Only the owner can read and write |
| `444` | `r--r--r--` | Everyone can read |

# 🗁 Check Permissions of a Specific File

Use `ls -l` with a filename:

```bash
ls -l notes.txt
```

For a directory:

```bash
ls -ld projects/
```

The `-d` option displays information about the directory itself instead of listing its contents.

To inspect permissions along a path:

```bash
namei -l /home/developer/projects/app
```

This is useful when a user can access a file directly but cannot traverse one of its parent directories.

# 🗁 Understand File Ownership and Permissions Together

Every filesystem object has an owner and an owning group.

Inspect ownership and permissions:

```bash
ls -l notes.txt
```

Example:

```text
-rw-r----- 1 developer developers 1024 Nov 27 10:30 notes.txt
```

Interpretation:

* `developer` is the owner.
* `developers` is the owning group.
* The owner can read and write.
* Group members can read.
* Others have no permissions.

File ownership and permissions work together to determine access.

# 🗁 Understand Directory Permissions in Practice

Consider this directory:

```text
drwxr-x--- 2 developer developers 4096 Nov 27 10:30 projects
```

The permission value is `750`.

* Owner can list, create, remove, and access entries.
* Group members can list and access entries but cannot create or remove them.
* Other users cannot access the directory.

Directory write permission is particularly important because it controls changes to directory entries.

For example, deleting a file generally depends on permissions on its parent directory, not simply the file's own write permission.

# 🗁 Understand Permission Inheritance

Linux does not generally inherit ordinary permission bits from a parent directory in the same way that some other operating systems do.

New files and directories receive permissions based on:

1. The mode requested by the creating application.
2. The process's `umask`.
3. Filesystem and application-specific behavior.
4. Default ACLs, if configured.

For example, an application commonly requests:

```text
File:      666
Directory: 777
```

A `umask` of `022` produces:

```text
File:      644
Directory: 755
```

Default ACLs can provide additional inherited access rules.

# 🗁 Understand Special Permission Bits

Linux also supports special permission bits:

| Special permission | Numeric value | Purpose |
|---|---:|---|
| Set User ID (SUID) | 4000 | Executes an applicable program with the file owner's effective user ID |
| Set Group ID (SGID) | 2000 | Executes an applicable program with the file's group ID; on directories, influences group ownership of newly created entries |
| Sticky bit | 1000 | Restricts removal or renaming of directory entries to the entry owner, directory owner, or a privileged process |

These bits are represented in the leading position of a four-digit octal mode.

For example:

```bash
chmod 4755 program
chmod 2755 shared-directory
chmod 1777 shared-temporary-directory
```

A common example is `/tmp`, which usually has permissions:

```text
drwxrwxrwt
```

The final `t` represents the sticky bit.

Special permissions are covered in more detail in the Linux permission-management topics.

# 🗁 Understand Access Control Lists

Traditional Linux permissions provide owner, group, and others access classes.

Access Control Lists (ACLs) provide more granular access rules for individual users and groups.

For example, an ACL can allow a particular user to read a file without changing its owning group.

Inspect ACLs with:

```bash
getfacl notes.txt
```

Set an ACL with:

```bash
setfacl -m u:alice:r notes.txt
```

ACLs extend the traditional permission model and are covered in the dedicated ACL topic.

# 🗁 Understand How Linux Determines Access

For a process accessing a file, Linux evaluates the credentials of that process against the file's ownership and access-control rules.

A simplified decision process is:

1. If the process has the applicable owner identity, evaluate the owner permission bits.
2. Otherwise, evaluate matching group permissions.
3. Otherwise, evaluate the others permissions.
4. Consider additional access-control mechanisms, including ACLs and security modules.

The process's effective user ID and group memberships are important. A process may have different credentials from the person who started it, depending on how it was launched.

Traditional permission bits are not the only access-control mechanism. ACLs, capabilities, SELinux, AppArmor, mount options, and other security controls can also affect access.

# 🗁 Troubleshoot Permission Denied Errors

A common Linux error is:

```text
Permission denied
```

Inspect the target:

```bash
ls -l filename
```

Inspect its parent directories:

```bash
namei -l /path/to/filename
```

Inspect ACLs:

```bash
getfacl /path/to/filename
```

Check your current identity:

```bash
id
```

Check the current user's groups:

```bash
groups
```

Common causes include:

* Missing read permission on a file.
* Missing write permission on a file.
* Missing execute permission on a directory in the path.
* Incorrect ownership or group membership.
* ACL restrictions.
* Filesystem mounted with restrictive options.
* Additional security policies such as AppArmor or SELinux.

Do not automatically solve every permission error by applying `chmod 777`. Identify the missing permission and grant only what is required.

# 🗁 Practical Exercises

Create a working directory:

```bash
mkdir -p ~/permission-lab
cd ~/permission-lab
```

Create a test file:

```bash
touch notes.txt
```

Display its permissions:

```bash
ls -l notes.txt
```

Set owner read/write and group read permissions:

```bash
chmod 640 notes.txt
```

Verify:

```bash
ls -l notes.txt
```

Create a script:

```bash
cat > script.sh <<'EOF'
#!/usr/bin/env bash
echo "Linux permission lab"
EOF
```

Give the owner execution permission:

```bash
chmod 740 script.sh
```

Run the script:

```bash
./script.sh
```

Create a private directory:

```bash
mkdir private
chmod 700 private
```

Verify its permissions:

```bash
ls -ld private
```

Inspect your identity and group memberships:

```bash
id
groups
```

Inspect the complete path permissions:

```bash
namei -l ~/permission-lab/notes.txt
```

# 🗁 Knowledge Check

1. What are the three standard Linux permission classes?
2. What does the `r` permission mean for a regular file?
3. What does the `x` permission mean for a directory?
4. What is the numeric value of `rwx`?
5. What is the symbolic representation of `644`?
6. What is the difference between file write permission and directory write permission?
7. Which command displays detailed file permissions?
8. What does the first character in `ls -l` output represent?
9. How do ACLs extend the traditional permission model?
10. Why should `chmod 777` not be used as a routine solution to permission errors?

# 🗁 Key Takeaways

* Linux permissions control access to files and directories.
* The standard permission classes are owner, group, and others.
* The basic permissions are read (`r`), write (`w`), and execute (`x`).
* Numeric permissions use the values 4, 2, and 1.
* `ls -l` displays file type, permissions, ownership, and other metadata.
* Directory permissions control listing, traversal, and modification of directory entries.
* Ownership, permissions, ACLs, and additional security mechanisms work together to control access.
* Apply the principle of least privilege instead of granting unnecessary permissions.
