# Operating System File Permissions

File permissions define which users and groups can access files and directories and what operations they can perform.

Operating systems use permission mechanisms to protect data, control resource access, and prevent unauthorized modifications.

Understanding file permissions is essential for system administration, application deployment, security hardening, and troubleshooting access-related problems.

# 🗁 File Permission Fundamentals

### 🖆 What Are File Permissions?

File permissions are access-control rules associated with file-system objects.

They determine whether an identity can:

* Read file contents.
* Modify file contents.
* Execute a program.
* List directory contents.
* Create or remove directory entries.
* Traverse directory paths.
* Modify file metadata, subject to ownership and additional security controls.

### 🖆 Permission Categories

Traditional Unix-style permissions define three identity categories:

| Category | Symbol | Description |
|---|---|---|
| Owner | `u` | User who owns the file |
| Group | `g` | Users associated with the file's owning group |
| Others | `o` | All other users |

The `a` symbol represents all three categories.

### 🖆 Permission Types

Unix-style permissions define three basic permission bits:

| Permission | Symbol | Numeric value | File meaning | Directory meaning |
|---|---|---:|---|---|
| Read | `r` | 4 | Read contents | List directory entries |
| Write | `w` | 2 | Modify contents | Create, remove, or rename entries, subject to other restrictions |
| Execute | `x` | 1 | Execute file | Traverse or access entries by name |

Directory permissions have different operational meanings from file permissions.

For example, reading a directory does not automatically grant permission to read the files inside it.

# 🗁 Linux File Permission Representation

### 🖆 Permission Listing

Use `ls -l` to inspect permissions:

```bash
ls -l
```

Example:

```text
-rwxr-xr-- 1 alice developers 2048 Nov 29 10:00 script.sh
```

The permission string is:

```text
-rwxr-xr--
```

Its structure is:

| Position | Meaning |
|---|---|
| 1 | File type |
| 2–4 | Owner permissions |
| 5–7 | Group permissions |
| 8–10 | Others permissions |

For the example:

* Owner: read, write, execute.
* Group: read, execute.
* Others: read only.

### 🖆 File Type Indicator

The first character identifies the object type.

| Symbol | Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Unix domain socket |

### 🖆 Symbolic Permission Notation

Symbolic notation expresses permissions using letters.

Examples:

```text
rwxr-xr-x
rw-r--r--
rwx------
rw-------
```

Interpretation:

| Permission string | Meaning |
|---|---|
| `rwxr-xr-x` | Owner has full access; group and others can read and execute |
| `rw-r--r--` | Owner can read and write; group and others can read |
| `rwx------` | Only the owner has access |
| `rw-------` | Only the owner can read and write |

# 🗁 Linux Numeric Permissions

### 🖆 Octal Permission Values

Numeric permissions use three bits for each identity category.

| Permission | Binary | Octal |
|---|---|---:|
| Read | `100` | 4 |
| Write | `010` | 2 |
| Execute | `001` | 1 |
| Read + Write | `110` | 6 |
| Read + Execute | `101` | 5 |
| Write + Execute | `011` | 3 |
| Read + Write + Execute | `111` | 7 |
| No permissions | `000` | 0 |

### 🖆 Calculating Permission Values

Each permission value is calculated by adding the corresponding bits.

For example:

```text
rwx = 4 + 2 + 1 = 7
rw- = 4 + 2     = 6
r-x = 4 + 1     = 5
r-- = 4         = 4
```

### 🖆 Three-Digit Permission Format

A three-digit octal value represents owner, group, and others.

Example:

```bash
chmod 755 script.sh
```

Interpretation:

| Digit | Category | Permissions |
|---:|---|---|
| 7 | Owner | Read, write, execute |
| 5 | Group | Read, execute |
| 5 | Others | Read, execute |

Other common permission values:

| Mode | Symbolic representation | Typical use |
|---:|---|---|
| `644` | `rw-r--r--` | Regular readable files |
| `600` | `rw-------` | Private configuration files |
| `640` | `rw-r-----` | Group-readable files |
| `700` | `rwx------` | Private executable directories |
| `750` | `rwxr-x---` | Restricted application directories |
| `755` | `rwxr-xr-x` | Publicly traversable directories and executable files |
| `770` | `rwxrwx---` | Shared group directories |
| `775` | `rwxrwxr-x` | Group-writable shared directories |

# 🗁 Managing Linux File Permissions

### 🖆 chmod Command

The `chmod` command changes file and directory permissions.

Syntax:

```bash
chmod MODE FILE
```

Set numeric permissions:

```bash
chmod 644 document.txt
```

Set executable permissions:

```bash
chmod 755 script.sh
```

Remove all permissions from others:

```bash
chmod 770 project/
```

Apply permissions recursively:

```bash
chmod -R 750 project/
```

Recursive permission changes should be used carefully because they apply to every object beneath the specified directory.

### 🖆 Symbolic chmod Operations

Symbolic mode uses:

* `u`: Owner.
* `g`: Group.
* `o`: Others.
* `a`: All categories.
* `+`: Add permissions.
* `-`: Remove permissions.
* `=`: Set exact permissions.

Examples:

```bash
chmod u+x script.sh
chmod g+w shared.txt
chmod o-r private.txt
chmod a+r public.txt
chmod u=rw,g=r,o= file.txt
```

Multiple changes can be combined:

```bash
chmod u=rwx,g=rx,o= project/
```

### 🖆 Directory Permission Changes

Grant the owner full access and the group read and traversal access:

```bash
chmod 750 project/
```

Grant a group write access:

```bash
chmod g+w project/
```

Remove access for others:

```bash
chmod o-rwx project/
```

### 🖆 Inspecting Permissions

Display detailed file information:

```bash
stat file.txt
```

Display permissions in octal form:

```bash
stat -c '%a %n' file.txt
```

Display ownership and permissions recursively:

```bash
ls -lR project/
```

# 🗁 Directory Permission Behavior

### 🖆 Read Permission

Read permission on a directory allows users to list its entries.

Example:

```bash
chmod 400 project/
```

Without execute permission, users generally cannot access entries by their names through that directory.

### 🖆 Write Permission

Write permission allows directory entries to be created, removed, or renamed when the necessary traversal and other access conditions are satisfied.

Example:

```bash
chmod 700 project/
```

### 🖆 Execute Permission

Execute permission on a directory is commonly called search or traversal permission.

It allows users to access entries when they know their names and have the required permissions on the relevant path components.

Example:

```bash
chmod 711 project/
```

### 🖆 Combined Directory Permissions

A directory commonly requires read and execute permissions for users who need to list and access its contents.

Example:

```bash
chmod 755 public/
```

This allows:

* Owner: list, create, remove, rename, and traverse entries.
* Group: list and traverse entries.
* Others: list and traverse entries.

Group and others cannot create, remove, or rename entries through this directory without write permission.

# 🗁 Linux Ownership and Permissions

### 🖆 User Ownership

Each file-system object has an associated owner identity.

Inspect ownership:

```bash
ls -l file.txt
```

Change the owner:

```bash
sudo chown alice file.txt
```

### 🖆 Group Ownership

Each file-system object also has an associated group identity.

Change the group:

```bash
sudo chgrp developers file.txt
```

Change both owner and group:

```bash
sudo chown alice:developers file.txt
```

### 🖆 Recursive Ownership

Change ownership throughout a directory tree:

```bash
sudo chown -R alice:developers project/
```

Use recursive ownership changes only when the entire directory tree should have the same ownership.

### 🖆 Ownership and Permission Evaluation

Traditional Unix permission checks generally consider:

1. Whether the process owner matches the file owner.
2. Whether one of the process's groups matches the file group.
3. Whether the process falls into the others category.

The matching owner category is evaluated first. A process does not combine owner permissions with group or others permissions.

Additional access-control mechanisms, such as ACLs and Linux capabilities, can affect the final access decision.

# 🗁 Default File Permissions

### 🖆 umask

The `umask` controls which permission bits are removed from the default permissions requested when new files and directories are created.

Inspect the current mask:

```bash
umask
```

Display symbolic notation:

```bash
umask -S
```

Set a mask:

```bash
umask 022
```

### 🖆 Default Creation Modes

Common initial permission modes are:

| Object | Base mode |
|---|---:|
| Regular file | `666` |
| Directory | `777` |

The umask removes permission bits from these base modes.

For example, with `umask 022`:

```text
Regular file: 666 -> 644
Directory:    777 -> 755
```

Actual permissions may also depend on the application, creation flags, filesystem, and other security mechanisms.

### 🖆 Common umask Values

| umask | Typical file mode | Typical directory mode |
|---:|---:|---:|
| `000` | `666` | `777` |
| `002` | `664` | `775` |
| `022` | `644` | `755` |
| `027` | `640` | `750` |
| `077` | `600` | `700` |

### 🖆 umask Calculation

The umask operates as a bitmask that removes permissions.

For example:

```text
Base file mode:  666
umask:           027
Result:          640
```

This produces:

```text
rw-r-----
```

The umask is not simply an arithmetic subtraction in every possible case. Its behavior is based on permission bits.

# 🗁 Special Linux Permission Bits

### 🖆 Set User ID

Set User ID (SUID) is a special permission bit for executable files.

When an eligible executable runs, its process can use the effective user ID of the file owner.

Set SUID:

```bash
chmod u+s program
```

Numeric representation:

```bash
chmod 4755 program
```

Inspect permissions:

```bash
ls -l program
```

The owner execute position may display `s`:

```text
-rwsr-xr-x
```

SUID behavior depends on executable type, filesystem settings, and security restrictions. Linux does not honor SUID on ordinary scripts.

### 🖆 Set Group ID

Set Group ID (SGID) on an executable can cause the process to use the file's group identity as its effective group identity.

Set SGID:

```bash
chmod g+s program
```

Numeric representation:

```bash
chmod 2755 program
```

On directories, SGID causes new entries to inherit the directory's group on typical Linux filesystems.

### 🖆 Sticky Bit

The sticky bit on a directory restricts deletion and renaming of entries.

In a sticky directory, users generally can remove or rename an entry only if they own the entry, own the directory, or have the relevant administrative privilege.

Set the sticky bit:

```bash
chmod +t shared/
```

Numeric representation:

```bash
chmod 1777 shared/
```

The `/tmp` directory commonly uses sticky-bit permissions:

```text
drwxrwxrwt
```

### 🖆 Special Permission Summary

| Bit | Numeric value | File behavior | Directory behavior |
|---|---:|---|---|
| SUID | 4 | Effective user identity may become the file owner | No commonly used effect |
| SGID | 2 | Effective group identity may become the file group | New entries inherit the directory group |
| Sticky | 1 | No commonly used effect on ordinary files | Restricts deletion and renaming of entries |

Special bits occupy the leading position in a four-digit octal mode.

Examples:

```bash
chmod 4755 executable
chmod 2750 shared/
chmod 1777 temporary/
```

# 🗁 Windows File Permissions

### 🖆 NTFS Permissions

Windows uses Access Control Lists (ACLs) to control access to files and directories.

An NTFS security descriptor contains information such as:

* Owner SID.
* Discretionary Access Control List (DACL).
* System Access Control List (SACL).

The DACL contains access-control entries that grant or deny permissions to security principals.

### 🖆 Basic NTFS Permissions

Common permissions include:

| Permission | Description |
|---|---|
| Full Control | Read, write, modify, delete, and manage permissions |
| Modify | Read, write, modify, and delete |
| Read & Execute | Read contents and execute eligible files |
| List Folder Contents | List directory entries |
| Read | Read file or directory information |
| Write | Create or modify permitted data |

The effective access decision depends on the security descriptor, access token, inherited entries, and applicable access-control rules.

### 🖆 Inspecting Windows Permissions

Display permissions:

```powershell
icacls C:\Projects
```

Display a file's access-control entries:

```powershell
Get-Acl C:\Projects\report.txt
```

Inspect the security descriptor:

```powershell
(Get-Acl C:\Projects\report.txt).Access
```

### 🖆 Granting Permissions

Grant a user Modify permission:

```powershell
icacls C:\Projects /grant Alice:(M)
```

Grant Read and Execute:

```powershell
icacls C:\Projects /grant Alice:(RX)
```

Grant permissions recursively:

```powershell
icacls C:\Projects /grant Alice:(OI)(CI)M /T
```

Here:

* `(OI)` means object inheritance.
* `(CI)` means container inheritance.
* `(M)` means Modify.
* `/T` processes files and subdirectories recursively.

### 🖆 Removing Permissions

Remove explicit permissions for a user:

```powershell
icacls C:\Projects /remove Alice
```

Reset permissions to inherited defaults:

```powershell
icacls C:\Projects /reset /T
```

Resetting permissions can remove intentional custom access entries. Inspect the existing ACL before applying it.

### 🖆 Inherited Permissions

NTFS permissions can be inherited from parent directories.

Inheritance simplifies access management because child objects can receive access rules automatically.

Inspect inheritance through:

```powershell
icacls C:\Projects
```

The Windows security descriptor determines how inherited and explicit entries are combined.

# 🗁 macOS File Permissions

### 🖆 POSIX Permissions

macOS supports traditional Unix-style ownership and permission bits.

Inspect permissions:

```bash
ls -l
```

Change permissions:

```bash
chmod 644 document.txt
```

Change ownership:

```bash
sudo chown alice:staff document.txt
```

### 🖆 Access Control Lists

macOS also supports ACLs for more granular permissions.

Inspect ACL entries:

```bash
ls -le document.txt
```

Inspect ACLs recursively:

```bash
ls -leR project/
```

### 🖆 Granting ACL Permissions

Add an ACL entry:

```bash
chmod +a "alice allow read,write" document.txt
```

Remove a matching ACL entry:

```bash
chmod -a "alice allow read,write" document.txt
```

ACL syntax and supported permission names differ from traditional POSIX permission syntax.

### 🖆 macOS Privacy Controls

macOS includes additional privacy and security mechanisms beyond ordinary file permissions.

Examples include:

* Transparency, Consent, and Control (TCC).
* System Integrity Protection (SIP).
* Application sandboxing.
* Mandatory access-control policies.

A process may be denied access by these mechanisms even when traditional file permissions appear to allow it.

# 🗁 File Permission Troubleshooting

### 🖆 Permission Denied

A `Permission denied` error indicates that an operation was rejected by an access-control mechanism.

Inspect the target:

```bash
ls -l file.txt
```

Inspect the parent directory:

```bash
ls -ld /path/to/directory
```

Inspect ownership:

```bash
stat file.txt
```

Inspect the current user's identity:

```bash
id
```

### 🖆 Directory Traversal Problems

Check permissions on every parent directory in the requested path.

For example:

```bash
namei -l /var/www/project/index.html
```

A user needs suitable search permissions on each directory component to reach a file through that path.

### 🖆 Incorrect Ownership

If a file belongs to the wrong user or group, inspect its ownership before changing it.

```bash
ls -l file.txt
```

Correct ownership only when the intended owner and group are known:

```bash
sudo chown alice:developers file.txt
```

### 🖆 Executable Permission Problems

Inspect the executable bit:

```bash
ls -l script.sh
```

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Also verify the interpreter, executable format, filesystem mount options, and parent-directory traversal permissions.

### 🖆 ACL-Related Problems

Traditional permission output may not explain the complete access decision when ACLs are present.

Inspect ACL entries:

```bash
getfacl file.txt
```

On systems without `getfacl`, use the platform's native ACL inspection tools.

### 🖆 Read-Only Filesystems

A write failure may be caused by a read-only mount rather than insufficient file permissions.

Inspect mount information:

```bash
findmnt /path/to/file
```

Inspect filesystem status:

```bash
mount
```

# 🗁 File Permission Security Practices

### 🖆 Apply Least Privilege

Grant only the permissions necessary for each user and application.

Avoid unnecessary world-writable files and directories.

### 🖆 Protect Sensitive Files

Private credentials and configuration files should have restricted access.

Example:

```bash
chmod 600 ~/.ssh/id_ed25519
chmod 600 application.env
```

### 🖆 Secure Shared Directories

Use dedicated groups and appropriate directory permissions.

Example:

```bash
sudo chgrp developers /srv/project
sudo chmod 2770 /srv/project
```

### 🖆 Avoid Unnecessary Recursive Changes

Commands such as:

```bash
chmod -R 777 /
```

can destroy security boundaries and create serious system-integrity problems.

Choose a specific target and understand the effect of recursive operations before executing them.

### 🖆 Review Privileged Files

Pay particular attention to:

* SUID executables.
* SGID executables.
* World-writable directories.
* Sensitive configuration files.
* SSH private keys.
* Application secrets.
* Files with unexpected ownership.

### 🖆 Audit Permissions Regularly

Use appropriate tools to identify unusual permission configurations.

Examples:

```bash
find /path/to/project -type f -perm -0002
find /path/to/project -type d -perm -0002
find /path/to/project -type f -perm /6000
```

These commands identify world-writable files, world-writable directories, and files with SUID or SGID bits respectively.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect File Permissions

Create a test directory:

```bash
mkdir permission-lab
cd permission-lab
```

Create files:

```bash
touch private.txt public.txt script.sh
```

Inspect their permissions:

```bash
ls -l
```

### 🖆 Exercise: Change Numeric Permissions

Set different permission modes:

```bash
chmod 600 private.txt
chmod 644 public.txt
chmod 755 script.sh
```

Inspect the results:

```bash
ls -l
```

### 🖆 Exercise: Use Symbolic Permissions

Modify permissions:

```bash
chmod u+x script.sh
chmod g+r public.txt
chmod o-r public.txt
```

Verify:

```bash
stat -c '%A %a %n' *
```

### 🖆 Exercise: Configure Directory Permissions

Create a directory:

```bash
mkdir shared
```

Set permissions:

```bash
chmod 750 shared/
```

Inspect:

```bash
ls -ld shared/
```

### 🖆 Exercise: Configure umask

Display the current mask:

```bash
umask
```

Set a restrictive mask:

```bash
umask 077
```

Create a file and directory:

```bash
touch private-file
mkdir private-directory
```

Inspect their permissions:

```bash
ls -ld private-file private-directory
```

### 🖆 Exercise: Configure Special Permissions

Create a test directory:

```bash
mkdir sticky-lab
```

Set the sticky bit:

```bash
chmod 1777 sticky-lab/
```

Inspect:

```bash
ls -ld sticky-lab/
```

Create another directory:

```bash
mkdir group-lab
chmod 2770 group-lab/
```

Inspect its SGID permission.

### 🖆 Exercise: Inspect Windows ACLs

Open PowerShell:

```powershell
New-Item -ItemType Directory -Path C:\PermissionLab
New-Item -ItemType File -Path C:\PermissionLab\report.txt
```

Inspect permissions:

```powershell
icacls C:\PermissionLab
Get-Acl C:\PermissionLab\report.txt
```

Grant a test user access:

```powershell
icacls C:\PermissionLab /grant Alice:(M)
```

Verify the resulting ACL:

```powershell
icacls C:\PermissionLab
```

# 🗁 Key Takeaways

* File permissions control access to files and directories.
* Traditional Unix permissions use owner, group, and others categories.
* Read, write, and execute permissions have different meanings for files and directories.
* Numeric permissions use octal values from `0` to `7` for each category.
* `chmod` changes permissions, while `chown` and `chgrp` change ownership.
* The `umask` controls default permission restrictions for newly created objects.
* SUID, SGID, and sticky bits provide additional permission behavior.
* Windows uses NTFS security descriptors and ACLs.
* macOS combines POSIX permissions with ACLs and additional privacy controls.
* Effective access can depend on ownership, groups, ACLs, mount options, and operating-system security mechanisms.
* Least privilege and regular permission audits help protect system resources.
