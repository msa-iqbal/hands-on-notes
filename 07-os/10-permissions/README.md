# Operating System Permissions

Operating system permissions define which users and processes can access system resources and what operations they are allowed to perform.

Permissions are fundamental to operating-system security. They protect files, directories, devices, processes, network resources, and administrative interfaces from unauthorized access or modification.

Understanding permissions is essential for system administration, application development, server security, and infrastructure management.

# 🗁 Permission Fundamentals

### 🖆 What Are Permissions?

Permissions are access-control rules that determine whether an identity can perform a particular operation on a resource.

Common operations include:

* Reading a file.
* Modifying file contents.
* Executing a program.
* Creating files in a directory.
* Deleting files.
* Accessing devices.
* Managing system services.
* Changing system configuration.

### 🖆 Why Permissions Matter

Permissions help operating systems enforce security boundaries.

Their primary purposes include:

* Preventing unauthorized access.
* Protecting confidential information.
* Preventing accidental modification.
* Restricting administrative operations.
* Isolating users and applications.
* Limiting the impact of compromised processes.
* Supporting accountability and auditing.

### 🖆 Permission Components

Access-control decisions commonly involve three components:

| Component | Description |
|---|---|
| Subject | User or process requesting access |
| Object | Resource being accessed |
| Operation | Action requested on the resource |

For example, when a process attempts to read a file:

* Subject: The process's effective user identity.
* Object: The requested file.
* Operation: Read.

The operating system evaluates the applicable access-control rules before allowing or denying the operation.

# 🗁 Access Control Models

### 🖆 Discretionary Access Control

Discretionary Access Control (DAC) allows resource owners or authorized administrators to determine who can access resources.

Traditional Linux file permissions are a common example.

Characteristics:

* Resource ownership influences access.
* Owners can grant or restrict permissions.
* Access can be delegated.
* Permissions are commonly managed per user or group.

### 🖆 Mandatory Access Control

Mandatory Access Control (MAC) enforces centrally defined security policies.

Users and resource owners cannot freely override these policies.

Examples include:

* SELinux.
* AppArmor.
* Security policies based on classification labels.

MAC is commonly used to enforce stronger security boundaries.

### 🖆 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions through roles.

Instead of granting every permission directly to each user, administrators assign users to roles.

Example:

| Role | Permissions |
|---|---|
| Administrator | Manage system configuration |
| Developer | Access development resources |
| Operator | Monitor and operate services |
| Viewer | Read permitted information |

RBAC simplifies permission management in systems with many users.

### 🖆 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates access using attributes associated with subjects, objects, actions, and environmental conditions.

Example policy:

```text
Allow access when:

User.department = "Engineering"
AND
Resource.classification = "Internal"
AND
Action = "Read"
```

ABAC supports flexible, context-aware access policies.

# 🗁 Identity and Permissions

### 🖆 User Identity

An operating system associates users with identities.

On Linux, each user has a numeric User ID (UID).

Inspect the current identity:

```bash
id
```

Display the current username:

```bash
whoami
```

Display user account information:

```bash
getent passwd
```

### 🖆 Group Identity

Groups allow administrators to manage permissions for multiple users collectively.

On Linux, each group has a numeric Group ID (GID).

Inspect the current user's groups:

```bash
groups
```

Display detailed identity information:

```bash
id
```

List system groups:

```bash
getent group
```

### 🖆 Ownership

Linux file-system objects commonly have:

* A user owner.
* A group owner.

Inspect ownership:

```bash
ls -l
```

Change file ownership:

```bash
sudo chown alice report.txt
```

Change both user and group ownership:

```bash
sudo chown alice:developers report.txt
```

Change group ownership:

```bash
sudo chgrp developers report.txt
```

# 🗁 Linux Permission Fundamentals

### 🖆 Basic Permission Types

Linux uses three primary permission types for traditional file-system access control.

| Permission | Symbol | Numeric Value | Description |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents or list directory entries |
| Write | `w` | 2 | Modify file contents or directory entries |
| Execute | `x` | 1 | Execute a file or traverse a directory |

The meaning of permissions differs slightly between regular files and directories.

### 🖆 Permission Categories

Traditional Linux permissions are divided into three categories:

* **User:** Permissions for the file owner.
* **Group:** Permissions for members of the file's group.
* **Others:** Permissions for all other users.

Example:

```text
-rwxr-xr--
```

This represents:

| Category | Permissions |
|---|---|
| User | Read, write, execute |
| Group | Read, execute |
| Others | Read |

### 🖆 Reading Permission Information

Use:

```bash
ls -l
```

Example output:

```text
-rwxr-xr-- 1 alice developers 4096 Nov 29 10:00 script.sh
```

Interpretation:

* `-`: Regular file.
* `rwx`: Owner permissions.
* `r-x`: Group permissions.
* `r--`: Other-user permissions.
* `alice`: File owner.
* `developers`: File group.
* `4096`: File size in bytes.
* `script.sh`: File name.

# 🗁 File and Directory Permissions

### 🖆 Regular File Permissions

For regular files:

* Read allows viewing file contents.
* Write allows modifying file contents.
* Execute allows running the file as a program, subject to other execution requirements.

Example:

```bash
chmod 644 document.txt
```

This gives the owner read/write permissions and gives the group and others read-only permissions.

### 🖆 Directory Permissions

Directory permissions have specific meanings:

| Permission | Meaning |
|---|---|
| Read | List directory entries |
| Write | Create, remove, or rename directory entries, subject to additional restrictions |
| Execute | Traverse the directory and access entries when other permissions allow |

A user generally needs execute permission on a directory to access objects inside it through that directory.

### 🖆 Directory Permission Example

```bash
chmod 755 project
```

This grants:

* Owner: Read, write, execute.
* Group: Read, execute.
* Others: Read, execute.

The owner can manage directory entries, while other users can list and traverse the directory but cannot normally create or remove entries.

# 🗁 Numeric and Symbolic Permissions

### 🖆 Numeric Permissions

Numeric permissions combine the values of read, write, and execute.

| Permission | Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |
| Read + Write | 6 |
| Read + Execute | 5 |
| Write + Execute | 3 |
| Read + Write + Execute | 7 |

A permission such as `754` represents:

* User: 7 = read, write, execute.
* Group: 5 = read, execute.
* Others: 4 = read.

### 🖆 Symbolic Permissions

Symbolic notation uses permission categories and operations.

Categories:

* `u`: User.
* `g`: Group.
* `o`: Others.
* `a`: All.

Operations:

* `+`: Add permissions.
* `-`: Remove permissions.
* `=`: Set exact permissions.

Examples:

```bash
chmod u+x script.sh
chmod g-w document.txt
chmod o=r public.txt
chmod a+r README.md
```

### 🖆 Changing Permissions

Set numeric permissions:

```bash
chmod 755 script.sh
```

Set symbolic permissions:

```bash
chmod u=rwx,g=rx,o=rx script.sh
```

Apply permissions recursively:

```bash
chmod -R 755 project/
```

Recursive permission changes should be applied carefully because files and directories often require different permissions.

# 🗁 Special Permissions

### 🖆 Setuid

Set User ID (SUID) allows an executable to run with the effective user identity of its owner.

For example, an executable owned by root with the SUID bit may perform specific privileged operations.

Set SUID:

```bash
sudo chmod u+s program
```

Numeric representation:

```bash
sudo chmod 4755 program
```

### 🖆 Setgid

Set Group ID (SGID) on an executable allows it to run with the effective group identity of the executable's group.

On directories, SGID commonly causes newly created entries to inherit the directory's group.

Set SGID:

```bash
chmod g+s shared-directory
```

Numeric representation:

```bash
chmod 2775 shared-directory
```

### 🖆 Sticky Bit

The sticky bit on a directory restricts deletion and renaming of entries.

In a sticky directory, users generally can remove or rename only entries they own, entries owned by the directory owner, or entries for which they have appropriate privileges.

The `/tmp` directory commonly uses this permission.

Set the sticky bit:

```bash
chmod +t shared-directory
```

Numeric representation:

```bash
chmod 1777 shared-directory
```

### 🖆 Special Permission Summary

| Permission | Numeric Prefix | Primary Purpose |
|---|---:|---|
| SUID | 4 | Use executable owner's effective user identity |
| SGID | 2 | Use executable's effective group identity or inherit directory group |
| Sticky bit | 1 | Restrict deletion and renaming in shared directories |

# 🗁 Access Control Lists

### 🖆 What Is an ACL?

An Access Control List (ACL) provides more granular permissions than traditional owner, group, and others permissions.

ACLs allow administrators to grant permissions to specific users and groups without changing the file's primary ownership.

### 🖆 Viewing ACLs

Use:

```bash
getfacl document.txt
```

Example output:

```text
# file: document.txt
# owner: alice
# group: developers
user::rw-
group::r--
other::---
```

### 🖆 Setting ACLs

Grant a specific user read access:

```bash
setfacl -m u:bob:r document.txt
```

Grant a group read and write access:

```bash
setfacl -m g:developers:rw document.txt
```

Remove a user's ACL entry:

```bash
setfacl -x u:bob document.txt
```

Remove all extended ACL entries:

```bash
setfacl -b document.txt
```

### 🖆 Default ACLs

Default ACLs define permissions inherited by newly created objects within a directory.

Example:

```bash
setfacl -m d:g:developers:rwx shared-directory
```

Default ACLs apply to new objects created within the directory, subject to normal permission creation rules and the process's creation mode.

# 🗁 Privilege Management

### 🖆 Root User

The root account is the superuser on traditional Unix-like systems.

It has extensive administrative privileges and can perform operations unavailable to ordinary users.

Examples include:

* Managing system accounts.
* Changing protected configuration.
* Installing system packages.
* Managing services.
* Changing file ownership.
* Configuring system networking.

### 🖆 sudo

`sudo` allows authorized users to execute commands with another user's privileges, commonly root.

Example:

```bash
sudo systemctl restart nginx
```

Inspect sudo permissions:

```bash
sudo -l
```

### 🖆 su

The `su` command switches to another user account.

Example:

```bash
su alice
```

Switch to a root login shell:

```bash
sudo -i
```

### 🖆 Least Privilege

The principle of least privilege means that users and processes should receive only the permissions required for their responsibilities.

Benefits include:

* Reduced attack surface.
* Lower risk of accidental changes.
* Better application isolation.
* Reduced impact of compromised accounts.
* Easier security auditing.

# 🗁 Windows Permissions

### 🖆 Windows Access Control

Windows uses security descriptors and Access Control Lists to manage resource access.

Important concepts include:

* Security Identifiers (SIDs).
* Discretionary Access Control Lists (DACLs).
* System Access Control Lists (SACLs).
* Access Control Entries (ACEs).
* User and group security tokens.

### 🖆 NTFS Permissions

NTFS permissions control access to files and directories on NTFS volumes.

Common permissions include:

| Permission | Description |
|---|---|
| Full Control | Complete access, including permission management |
| Modify | Read, write, execute, and delete |
| Read & Execute | Read contents and execute files |
| List Folder Contents | List directory entries |
| Read | View contents and attributes |
| Write | Create or modify permitted data |

### 🖆 Inspect Windows Permissions

PowerShell:

```powershell
Get-Acl C:\Projects
```

Inspect access rules:

```powershell
(Get-Acl C:\Projects).Access
```

### 🖆 Modify Windows Permissions

The `icacls` command manages Windows file-system ACLs.

Display permissions:

```powershell
icacls C:\Projects
```

Grant a user read access:

```powershell
icacls C:\Projects /grant Alice:(R)
```

Grant a user modify access:

```powershell
icacls C:\Projects /grant Alice:(M)
```

Remove an explicit permission entry:

```powershell
icacls C:\Projects /remove Alice
```

The exact result depends on existing inherited and explicit ACL entries.

# 🗁 macOS Permissions

### 🖆 POSIX Permissions

macOS supports traditional Unix-style ownership and permission bits.

Inspect permissions:

```bash
ls -l
```

Change permissions:

```bash
chmod 755 script.sh
```

Change ownership:

```bash
sudo chown alice:staff document.txt
```

### 🖆 Access Control Lists

macOS also supports ACLs for more granular file-system access control.

Inspect ACL entries:

```bash
ls -le document.txt
```

ACL management can be performed using the `chmod` command's extended ACL syntax.

### 🖆 Privacy Permissions

macOS includes privacy controls that regulate application access to sensitive resources.

Examples include access to:

* Camera.
* Microphone.
* Contacts.
* Calendar.
* Location information.
* Desktop and document folders.
* Full Disk Access.

These controls complement traditional file-system permissions.

# 🗁 Permission Troubleshooting

### 🖆 Permission Denied

A permission-denied error occurs when an operation is not allowed by the applicable access-control rules.

Common causes include:

* Incorrect file ownership.
* Missing read or write permissions.
* Missing directory traversal permission.
* ACL restrictions.
* Mandatory access-control policies.
* Filesystem mount restrictions.

Inspect permissions:

```bash
ls -l document.txt
```

Inspect parent directories:

```bash
namei -l /home/alice/project/document.txt
```

### 🖆 Incorrect Ownership

Inspect ownership:

```bash
stat document.txt
```

Change ownership when authorized:

```bash
sudo chown alice:developers document.txt
```

### 🖆 ACL Conflicts

Inspect ACL entries:

```bash
getfacl document.txt
```

Review specific user and group entries before modifying access rules.

### 🖆 Effective Permission Analysis

Permission evaluation can involve several layers:

1. File-system ownership and mode bits.
2. Extended ACL entries.
3. Parent-directory traversal permissions.
4. Mandatory access-control policies.
5. Mount options.
6. Application-specific authorization.

A successful access decision may require all relevant security layers to permit the requested operation.

# 🗁 Permission Security Best Practices

### 🖆 Apply Least Privilege

Avoid granting unnecessary administrative privileges.

Use dedicated user accounts for applications and services.

### 🖆 Avoid Unrestricted Permissions

Avoid using:

```bash
chmod 777 file
```

This grants read, write, and execute permissions to everyone.

Use narrower permissions appropriate to the resource's purpose.

### 🖆 Protect Sensitive Files

Configuration files containing credentials, private keys, or secrets should have restrictive permissions.

Example:

```bash
chmod 600 private-key
```

### 🖆 Review Service Permissions

Services should run with dedicated identities and restricted access to files, directories, and devices.

### 🖆 Audit Access Rules

Periodically inspect:

* Privileged users.
* Group memberships.
* Sudo permissions.
* Special permission bits.
* Extended ACLs.
* Sensitive file ownership.
* Service execution identities.

### 🖆 Avoid Unnecessary Privilege Escalation

Use administrative privileges only for operations that require them.

Do not run ordinary applications or development tools as root without a specific requirement.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect File Permissions

Create a test file:

```bash
touch permissions-test.txt
```

Inspect its permissions:

```bash
ls -l permissions-test.txt
```

Record its:

* Owner.
* Group.
* User permissions.
* Group permissions.
* Other permissions.

### 🖆 Exercise: Change Permissions

Apply permissions:

```bash
chmod 640 permissions-test.txt
```

Inspect the result:

```bash
stat permissions-test.txt
```

Explain what each permission digit represents.

### 🖆 Exercise: Test Directory Permissions

Create a directory:

```bash
mkdir permission-lab
```

Set permissions:

```bash
chmod 750 permission-lab
```

Create a file inside it:

```bash
touch permission-lab/test.txt
```

Observe how directory permissions affect access to its contents.

### 🖆 Exercise: Explore Special Permissions

Create a shared directory:

```bash
mkdir shared-lab
```

Set SGID:

```bash
chmod 2775 shared-lab
```

Inspect the result:

```bash
ls -ld shared-lab
```

Create a file inside the directory and inspect its group ownership.

### 🖆 Exercise: Configure an ACL

Create a test file:

```bash
touch acl-test.txt
```

Grant a specific user read access:

```bash
setfacl -m u:alice:r acl-test.txt
```

Inspect the ACL:

```bash
getfacl acl-test.txt
```

Remove the test ACL entry:

```bash
setfacl -x u:alice acl-test.txt
```

### 🖆 Exercise: Inspect Windows ACLs

In PowerShell:

```powershell
Get-Acl C:\Projects
```

Inspect individual access rules:

```powershell
(Get-Acl C:\Projects).Access
```

Document the users, groups, and permissions associated with the directory.

# 🗁 Key Takeaways

* Permissions control which users and processes can access system resources.
* Access-control models include DAC, MAC, RBAC, and ABAC.
* Linux associates users and groups with numeric identities.
* Traditional Linux permissions use read, write, and execute access.
* File and directory permissions have different operational meanings.
* Numeric and symbolic notation provide ways to manage permissions.
* SUID, SGID, and sticky bits provide special access-control behavior.
* ACLs allow more granular permissions for individual users and groups.
* Root and sudo provide administrative privilege mechanisms.
* Windows uses security descriptors and ACLs for access control.
* macOS combines Unix permissions, ACLs, and privacy controls.
* Least privilege, restrictive permissions, and regular audits improve system security.
