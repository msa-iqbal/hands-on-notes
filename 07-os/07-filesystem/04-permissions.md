# Filesystem Permissions

Filesystem permissions define which users and processes can access files and directories and what operations they are allowed to perform.

Operating systems use permission mechanisms to protect data, prevent unauthorized modifications, isolate users, and control access to system resources.

Understanding filesystem permissions is essential for system administration, application deployment, security engineering, and troubleshooting.

# 🗁 Permission Fundamentals

### 🖆 What Are Filesystem Permissions?

Filesystem permissions are access-control rules associated with filesystem objects.

They determine whether an operation such as reading, writing, executing, or traversing an object is permitted.

For example:

* A user may read a configuration file but cannot modify it.
* An administrator may modify system configuration.
* A process may execute a program but cannot change its contents.
* A directory may allow users to list its entries but prevent them from creating new files.

### 🖆 Why Permissions Matter

Permissions help provide:

* Data confidentiality.
* Data integrity.
* Controlled execution.
* User isolation.
* Application security.
* Protection against accidental modification.
* Restricted access to sensitive system resources.

### 🖆 Permission Models

Operating systems implement different access-control models.

| Model | Description |
|---|---|
| Traditional Unix permissions | Owner, group, and other permission classes |
| Access Control Lists (ACLs) | More granular access rules for individual users and groups |
| Windows security descriptors | Security information associated with objects |
| Discretionary Access Control (DAC) | Access decisions based on object ownership and configured permissions |
| Mandatory Access Control (MAC) | System-enforced policies that restrict access independently of ordinary ownership permissions |

# 🗁 Linux Permission Model

### 🖆 Owner, Group, and Others

Traditional Unix permissions organize access into three classes.

| Class | Meaning |
|---|---|
| Owner (user) | The user who owns the filesystem object |
| Group | Users belonging to the object's associated group |
| Others | All remaining users |

Example:

```text
-rwxr-xr--
```

The permissions are divided into:

```text
Owner:  rwx
Group:  r--
Others: r--
```

### 🖆 Reading Permission Output

Run:

```bash
ls -l script.sh
```

Example output:

```text
-rwxr-xr-- 1 alice developers 2048 Nov 29 10:30 script.sh
```

Interpretation:

| Field | Meaning |
|---|---|
| `-` | Regular file |
| `rwx` | Owner permissions |
| `r-x` or `r--` | Group permissions, depending on the displayed mode |
| `r--` | Others permissions |
| `1` | Hard-link count |
| `alice` | Owner |
| `developers` | Group |
| `2048` | File size |
| `Nov 29 10:30` | Modification timestamp |
| `script.sh` | File name |

The exact permission characters determine which operations are permitted.

# 🗁 Linux Permission Types

### 🖆 Read Permission

Read permission is represented by:

```text
r
```

For regular files, read permission allows a process to read file contents.

Example:

```bash
chmod u+r report.txt
```

For directories, read permission allows listing directory entries, subject to other access requirements.

### 🖆 Write Permission

Write permission is represented by:

```text
w
```

For regular files, write permission allows modification of file contents.

Example:

```bash
chmod u+w report.txt
```

For directories, write permission allows creating, removing, and renaming directory entries, subject to directory traversal permission and other restrictions.

### 🖆 Execute Permission

Execute permission is represented by:

```text
x
```

For regular files, execute permission allows execution when the file contains a valid executable format or an appropriate executable script.

Example:

```bash
chmod u+x script.sh
./script.sh
```

For directories, execute permission means search or traversal permission. It allows accessing entries when their names are known and other access requirements are satisfied.

### 🖆 Permission Summary

| Permission | Regular file | Directory |
|---|---|---|
| Read (`r`) | Read contents | List entries |
| Write (`w`) | Modify contents | Create, remove, or rename entries |
| Execute (`x`) | Execute file | Traverse or search directory |

# 🗁 Symbolic Permission Notation

### 🖆 Permission Characters

Linux permission notation uses:

| Character | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `-` | Permission absent |
| `s` | Set-user-ID or set-group-ID bit |
| `t` | Sticky bit |

### 🖆 User Class Symbols

The `chmod` command supports symbolic permission classes.

| Symbol | Meaning |
|---|---|
| `u` | Owner |
| `g` | Group |
| `o` | Others |
| `a` | All classes |

### 🖆 Adding Permissions

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Add read permission for the group:

```bash
chmod g+r report.txt
```

Add write permission for others:

```bash
chmod o+w shared.txt
```

### 🖆 Removing Permissions

Remove write permission from others:

```bash
chmod o-w report.txt
```

Remove execute permission from the group:

```bash
chmod g-x script.sh
```

Remove all permissions from others:

```bash
chmod o-rwx private.txt
```

### 🖆 Setting Permissions

Set owner read and write, group read, and no permissions for others:

```bash
chmod u=rw,g=r,o= report.txt
```

Set read and execute permissions for all classes:

```bash
chmod a=rx application
```

# 🗁 Numeric Permission Notation

### 🖆 Permission Values

Linux also represents permissions using numeric values.

| Permission | Numeric value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |
| No permission | 0 |

The values are added to calculate each permission class.

### 🖆 Calculating Permission Values

Examples:

| Permissions | Calculation | Value |
|---|---:|---:|
| `rwx` | 4 + 2 + 1 | 7 |
| `rw-` | 4 + 2 | 6 |
| `r-x` | 4 + 1 | 5 |
| `r--` | 4 | 4 |
| `-wx` | 2 + 1 | 3 |
| `-w-` | 2 | 2 |
| `--x` | 1 | 1 |
| `---` | 0 | 0 |

### 🖆 Three-Digit Permission Values

A standard three-digit mode represents owner, group, and others.

Example:

```text
754
```

Breakdown:

```text
Owner:  7 = rwx
Group:  5 = r-x
Others: 4 = r--
```

Another example:

```text
644
```

Breakdown:

```text
Owner:  6 = rw-
Group:  4 = r--
Others: 4 = r--
```

### 🖆 Applying Numeric Permissions

Set a script to `755`:

```bash
chmod 755 script.sh
```

Set a private file to `600`:

```bash
chmod 600 private.txt
```

Set a regular shared document to `644`:

```bash
chmod 644 report.txt
```

### 🖆 Common Permission Modes

| Mode | Typical meaning |
|---|---|
| `600` | Owner can read and write |
| `640` | Owner can read and write; group can read |
| `644` | Owner can read and write; others can read |
| `700` | Owner has full access |
| `750` | Owner has full access; group can read and execute |
| `755` | Owner has full access; others can read and execute |
| `770` | Owner and group have full access |
| `775` | Owner and group have full access; others can read and execute |
| `777` | All classes have full permissions |

These modes are examples, not universal security recommendations. The appropriate permissions depend on the application's requirements.

# 🗁 Special Permission Bits

### 🖆 Set-User-ID (SUID)

Set-user-ID is a special permission bit for executable files.

When applicable, a process executing the file runs with the effective user ID of the file's owner rather than simply inheriting the caller's effective user ID.

Example:

```bash
ls -l /usr/bin/passwd
```

A typical listing may show:

```text
-rwsr-xr-x
```

The `s` in the owner's execute position indicates the SUID bit together with execute permission.

Set SUID:

```bash
chmod u+s program
```

Remove SUID:

```bash
chmod u-s program
```

SUID behavior is subject to operating-system security rules and execution context.

### 🖆 Set-Group-ID (SGID)

Set-group-ID can have different behavior depending on the object type.

For executable files, it can cause the process to use the file's group as its effective group.

For directories, newly created entries commonly inherit the directory's group ownership on Linux.

Example:

```bash
chmod g+s shared-directory
```

Inspect:

```bash
ls -ld shared-directory
```

A directory may display:

```text
drwxrwsr-x
```

### 🖆 Sticky Bit

The sticky bit on a directory restricts deletion and renaming of entries.

On Linux, when the sticky bit is set, users generally can remove or rename entries only when they own the entry, own the directory, or have appropriate privileges.

A common example is:

```text
/tmp
```

Inspect:

```bash
ls -ld /tmp
```

A typical listing:

```text
drwxrwxrwt
```

Set sticky bit:

```bash
chmod +t shared-directory
```

Remove sticky bit:

```bash
chmod -t shared-directory
```

### 🖆 Special Permission Numeric Values

| Special bit | Value |
|---|---:|
| SUID | 4 |
| SGID | 2 |
| Sticky bit | 1 |

The special-bit value is placed before the owner, group, and others digits.

Examples:

| Mode | Meaning |
|---|---|
| `4755` | SUID plus `755` |
| `2755` | SGID plus `755` |
| `1777` | Sticky bit plus `777` |
| `6755` | SUID and SGID plus `755` |

# 🗁 Changing Ownership

### 🖆 File Ownership

Linux filesystem objects commonly have:

* A user owner.
* An associated group owner.

Ownership affects how owner and group permission classes are evaluated.

Inspect ownership:

```bash
ls -l report.txt
stat report.txt
```

### 🖆 Changing User Ownership

The `chown` command changes ownership.

Example:

```bash
sudo chown alice report.txt
```

Change owner and group:

```bash
sudo chown alice:developers report.txt
```

### 🖆 Changing Group Ownership

Use `chgrp`:

```bash
sudo chgrp developers report.txt
```

### 🖆 Recursive Ownership Changes

Change ownership of a directory and its contents:

```bash
sudo chown -R alice:developers /srv/application
```

Recursive ownership changes should be applied carefully because they affect every object within the selected directory tree.

# 🗁 Default Permissions and umask

### 🖆 What Is umask?

`umask` defines which permission bits are removed from the permissions requested when new files and directories are created.

It does not directly assign the final permissions.

### 🖆 Default Creation Modes

Common requested creation modes are:

| Object | Requested mode |
|---|---|
| Regular file | `666` |
| Directory | `777` |

Executable permission is not normally included in the default requested mode for regular files.

### 🖆 How umask Works

The process applies the umask to the requested creation mode.

Conceptually:

```text
Final mode = Requested mode with umask bits removed
```

For example, with umask `022`:

```text
Regular file: 666 -> 644
Directory:    777 -> 755
```

### 🖆 Viewing umask

```bash
umask
```

Display symbolic permissions where supported:

```bash
umask -S
```

### 🖆 Setting umask

Set umask to `022`:

```bash
umask 022
```

Set a more restrictive umask:

```bash
umask 077
```

With `077`, newly created files commonly receive `600`, while directories commonly receive `700`.

### 🖆 umask and Application Behavior

The final permissions can also depend on:

* The creation mode requested by the application.
* Filesystem behavior.
* Default ACLs.
* Application-specific permission handling.
* Operating-system security policies.

# 🗁 Access Control Lists

### 🖆 What Is an ACL?

An Access Control List provides more granular access rules than traditional owner, group, and others permissions.

ACLs can grant or restrict access for specific users and groups.

For example, a file can grant:

* Owner: read and write.
* Group: read.
* User `alice`: read and write.
* User `bob`: read only.

### 🖆 ACL Components

Common POSIX ACL entries include:

| ACL entry | Purpose |
|---|---|
| `user::` | Object owner permissions |
| `user:name:` | Permissions for a named user |
| `group::` | Owning group permissions |
| `group:name:` | Permissions for a named group |
| `mask::` | Maximum effective permissions for relevant named-user and group entries |
| `other::` | Permissions for all remaining users |

### 🖆 Viewing ACLs

On Linux systems with ACL support:

```bash
getfacl report.txt
```

Example output:

```text
# file: report.txt
# owner: alice
# group: developers
user::rw-
group::r--
other::---
```

### 🖆 Adding ACL Permissions

Grant a user read and write access:

```bash
setfacl -m u:bob:rw report.txt
```

Grant a group read access:

```bash
setfacl -m g:auditors:r report.txt
```

### 🖆 Removing ACL Entries

Remove a named user entry:

```bash
setfacl -x u:bob report.txt
```

Remove all extended ACL entries:

```bash
setfacl -b report.txt
```

### 🖆 Default ACLs

A directory can have default ACL entries that are inherited by newly created objects.

Example:

```bash
setfacl -m d:g:developers:rwx shared-directory
```

Default ACLs help establish consistent access rules for shared directories.

# 🗁 Linux Permission Commands

### 🖆 chmod

Changes file and directory permissions.

```bash
chmod 644 report.txt
chmod u+x script.sh
chmod -R 755 public-directory
```

### 🖆 chown

Changes user and group ownership.

```bash
sudo chown alice report.txt
sudo chown alice:developers report.txt
```

### 🖆 chgrp

Changes group ownership.

```bash
sudo chgrp developers report.txt
```

### 🖆 umask

Displays or changes the permission mask.

```bash
umask
umask 027
```

### 🖆 getfacl

Displays ACL entries.

```bash
getfacl report.txt
```

### 🖆 setfacl

Modifies ACL entries.

```bash
setfacl -m u:alice:rw report.txt
```

### 🖆 Access Testing

The `test` command can check permissions and file properties.

```bash
test -r report.txt && echo "Readable"
test -w report.txt && echo "Writable"
test -x script.sh && echo "Executable"
```

# 🗁 Windows Filesystem Permissions

### 🖆 Windows Access Control Model

Windows uses Access Control Lists associated with security descriptors to control access to filesystem objects.

A security descriptor can contain:

* Owner information.
* Primary group information.
* Discretionary Access Control List (DACL).
* System Access Control List (SACL).

### 🖆 Discretionary Access Control List

A DACL contains Access Control Entries (ACEs) that specify which users or groups are allowed or denied access.

An ACE commonly includes:

* Security identifier (SID).
* Access-control type.
* Permission mask.
* Optional inheritance information.

### 🖆 Common Windows Permissions

Common NTFS permissions include:

| Permission | Description |
|---|---|
| Full Control | Broad control over the object, including permissions and ownership operations where permitted |
| Modify | Read, write, execute, and delete access |
| Read & Execute | Read content and execute applicable files |
| List Folder Contents | List directory entries |
| Read | Read file contents and relevant metadata |
| Write | Create or modify content and relevant metadata |
| Special Permissions | Customized access rights |

The exact rights available depend on the object type and security configuration.

### 🖆 Viewing Permissions in PowerShell

Use `Get-Acl`:

```powershell
Get-Acl C:\Data\report.txt
```

Display access rules:

```powershell
(Get-Acl C:\Data\report.txt).Access
```

Inspect ownership:

```powershell
(Get-Acl C:\Data\report.txt).Owner
```

### 🖆 Changing Permissions with icacls

Display permissions:

```cmd
icacls C:\Data\report.txt
```

Grant read permission to a user:

```cmd
icacls C:\Data\report.txt /grant Alice:R
```

Grant modify permission:

```cmd
icacls C:\Data\report.txt /grant Alice:M
```

Remove a user entry:

```cmd
icacls C:\Data\report.txt /remove Alice
```

### 🖆 Inheritance in Windows

NTFS permissions can be inherited from parent directories.

Inheritance helps administrators apply consistent access rules across directory trees.

Inspect inherited entries:

```cmd
icacls C:\Data
```

Inheritance can be disabled or modified through Windows security interfaces or `icacls` options.

# 🗁 Linux and Windows Permission Comparison

### 🖆 Permission Model Differences

| Feature | Linux | Windows |
|---|---|---|
| Traditional access model | Owner, group, others | ACL-based |
| User identity | User and group IDs | Security identifiers |
| Permission modification | `chmod` | `icacls`, security interfaces |
| Ownership modification | `chown`, `chgrp` | Ownership and security-descriptor operations |
| Advanced access control | POSIX ACLs and security modules | DACL and SACL |
| Default inheritance | Directory default ACLs and permission behavior | NTFS ACL inheritance |
| Special permission bits | SUID, SGID, sticky bit | Different security and filesystem mechanisms |

### 🖆 Important Differences

Linux permission bits and Windows ACL entries do not map directly to each other.

Windows supports more granular allow and deny entries, while traditional Unix permissions provide a simpler owner/group/others model.

Both systems can implement additional security mechanisms beyond their basic permission models.

# 🗁 Permission Troubleshooting

### 🖆 Permission Denied

Example:

```bash
cat /root/private.txt
```

Possible causes:

* Missing read permission.
* Missing execute permission on a parent directory.
* Incorrect ownership.
* ACL restrictions.
* Mandatory access-control policy.
* Filesystem mounted with restrictive options.

Inspect:

```bash
namei -l /root/private.txt
getfacl /root/private.txt
```

### 🖆 Cannot Execute a Script

Example:

```bash
./script.sh
```

Possible causes:

* Missing execute permission.
* Invalid or missing interpreter declaration.
* Filesystem mounted with `noexec`.
* Incorrect line endings.
* Security policy restrictions.

Inspect:

```bash
ls -l script.sh
file script.sh
head -n 1 script.sh
findmnt -T script.sh
```

### 🖆 Cannot Create a File in a Directory

Possible causes:

* Missing directory write permission.
* Missing directory traversal permission.
* Read-only filesystem.
* ACL restrictions.
* Filesystem quota or storage limitations.

Inspect:

```bash
ls -ld /path/to/directory
getfacl /path/to/directory
findmnt -T /path/to/directory
```

### 🖆 Cannot Delete a File

On Unix-like systems, deleting a directory entry primarily depends on permissions on the containing directory, not simply the file's write permission.

Additional restrictions may apply through:

* Sticky-bit rules.
* ACLs.
* Immutable attributes.
* Read-only mounts.
* Security policies.

Inspect:

```bash
ls -ld /path/to/directory
lsattr /path/to/file
```

### 🖆 Unexpected Permission Changes

Investigate:

* Recursive `chmod` or `chown` commands.
* Deployment scripts.
* Application-created files.
* umask configuration.
* Default ACL inheritance.
* Backup and restore behavior.

# 🗁 Filesystem Permission Security

### 🖆 Principle of Least Privilege

Grant users and processes only the permissions required to perform their tasks.

Examples:

* Web application processes should not automatically run as root.
* Configuration files should not be writable by every user.
* Shared directories should use carefully defined group permissions.
* Service accounts should have restricted filesystem access.

### 🖆 Avoid Excessive Permissions

Avoid using:

```bash
chmod -R 777 /var/www/application
```

This grants broad access and can expose application files to unauthorized modification.

Choose permissions based on ownership, application requirements, and deployment architecture.

### 🖆 Protect Sensitive Files

Sensitive files commonly include:

```text
/etc/shadow
/etc/ssh/sshd_config
/home/user/.ssh/id_ed25519
application.env
database-credentials.conf
```

Their permissions should prevent unauthorized reading or modification.

Example:

```bash
chmod 600 application.env
chmod 600 ~/.ssh/id_ed25519
chmod 700 ~/.ssh
```

The appropriate owner and group must also be configured.

### 🖆 Privilege Escalation Risks

Incorrect permission configuration can create privilege-escalation opportunities.

Examples include:

* World-writable executable files.
* Unnecessary SUID programs.
* Writable service configuration.
* Unsafe executable search paths.
* Weak permissions on scheduled-task scripts.
* Insecure temporary directories.

### 🖆 Immutable Attributes

Linux filesystems may support additional attributes beyond ordinary permissions.

For example, the immutable attribute can prevent modification or deletion through normal filesystem operations.

Inspect attributes:

```bash
lsattr important.conf
```

Set the immutable attribute:

```bash
sudo chattr +i important.conf
```

Remove it:

```bash
sudo chattr -i important.conf
```

Changing immutable attributes requires appropriate privileges and filesystem support.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Linux Permissions

Run:

```bash
ls -l /etc/passwd
ls -l /etc/shadow
ls -ld /tmp
```

Identify:

* File ownership.
* Group ownership.
* Owner permissions.
* Group permissions.
* Others permissions.
* Special permission indicators.

### 🖆 Exercise: Change File Permissions

Create a test file:

```bash
touch permissions-lab.txt
```

Apply different modes:

```bash
chmod 644 permissions-lab.txt
chmod 600 permissions-lab.txt
chmod 640 permissions-lab.txt
```

Inspect each result:

```bash
ls -l permissions-lab.txt
```

Explain the difference between the modes.

### 🖆 Exercise: Practice Symbolic Permissions

Run:

```bash
chmod u+x permissions-lab.txt
chmod g+r permissions-lab.txt
chmod o-rwx permissions-lab.txt
```

Inspect the final permissions.

### 🖆 Exercise: Practice Ownership

Create a test user and group in a controlled Linux environment.

Then run:

```bash
sudo chown testuser permissions-lab.txt
sudo chgrp testgroup permissions-lab.txt
```

Inspect the ownership:

```bash
ls -l permissions-lab.txt
```

### 🖆 Exercise: Configure a Shared Directory

Create a shared directory:

```bash
sudo mkdir /srv/shared-lab
sudo chown root:developers /srv/shared-lab
sudo chmod 2770 /srv/shared-lab
```

Inspect:

```bash
ls -ld /srv/shared-lab
```

Explain how SGID affects group inheritance for newly created entries.

### 🖆 Exercise: Configure ACLs

Grant a named user read access:

```bash
setfacl -m u:testuser:r permissions-lab.txt
```

Inspect:

```bash
getfacl permissions-lab.txt
```

Remove the ACL entry:

```bash
setfacl -x u:testuser permissions-lab.txt
```

### 🖆 Exercise: Inspect Windows ACLs

Use PowerShell:

```powershell
Get-Acl C:\Windows\System32 | Format-List
```

Inspect access rules:

```powershell
(Get-Acl C:\Windows\System32).Access
```

Explain the difference between an allow entry and a deny entry.

# 🗁 Key Takeaways

* Filesystem permissions control access to files and directories.
* Traditional Linux permissions use owner, group, and others.
* Read, write, and execute permissions have different meanings for files and directories.
* `chmod` modifies permissions.
* `chown` changes ownership.
* `chgrp` changes group ownership.
* Numeric permission values use `4`, `2`, and `1` for read, write, and execute.
* SUID, SGID, and sticky bits provide additional permission behavior.
* umask influences permissions assigned to newly created objects.
* ACLs provide more granular access control.
* Windows uses security descriptors and ACLs.
* Least privilege is a fundamental filesystem security principle.
