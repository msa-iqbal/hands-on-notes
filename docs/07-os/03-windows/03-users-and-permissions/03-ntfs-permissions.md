# NTFS Permissions

NTFS permissions control how users and groups access files and directories stored on NTFS-formatted volumes in Windows.

They provide a security mechanism for protecting data from unauthorized access, modification, execution, and deletion.

Understanding NTFS permissions is essential for Windows administration, access control, file sharing, and system security.

# 🗁 What Are NTFS Permissions?

NTFS permissions define the operations that a user or group can perform on a file or directory.

Windows uses Access Control Lists (ACLs) to manage these permissions.

An ACL contains Access Control Entries (ACEs), which specify:

* The user or group to which an entry applies.
* Whether access is allowed or denied.
* The permissions granted or denied.
* Whether the permissions apply to child files and directories.

For example, an administrator can configure a project directory so that:

* Developers can modify project files.
* Managers can read project files.
* Other users cannot access the directory.

# 🗁 Access Control List (ACL)

An Access Control List is a collection of access control entries associated with a securable object.

Windows uses two important ACL types:

| ACL Type | Description |
|---|---|
| Discretionary Access Control List (DACL) | Determines which users and groups are allowed or denied access. |
| System Access Control List (SACL) | Defines which access operations are audited by Windows. |

The DACL controls access permissions. The SACL supports auditing when the appropriate audit policies are configured.

# 🗁 Access Control Entries (ACEs)

An Access Control Entry defines an individual permission rule within an ACL.

An ACE can specify:

* A security principal, such as a user or group.
* An access mask describing permitted or denied operations.
* An allow or deny type.
* Inheritance flags controlling how the entry applies to child objects.

For example:

```text
Project Folder
|
+-- Alice: Allow Modify
|
+-- Developers: Allow Read & Execute
|
+-- Guests: Deny Write
```

This is a simplified representation of access entries. Actual effective access depends on all applicable entries and security rules.

# 🗁 Standard NTFS Permissions

Windows provides several standard permission levels through File Explorer.

| Permission | Description |
|---|---|
| Full Control | Allows reading, writing, modifying, deleting, changing permissions, and taking ownership. |
| Modify | Allows reading, writing, modifying, and deleting files and directories. |
| Read & Execute | Allows viewing and executing files and traversing directories. |
| List Folder Contents | Allows viewing directory contents and traversing directories. |
| Read | Allows viewing file contents and attributes. |
| Write | Allows creating files and directories and writing data or attributes. |

The available permission options depend on whether the selected object is a file or directory.

# 🗁 Special Permissions

Standard permission levels are combinations of more granular access rights.

Important NTFS access rights include:

| Special Permission | Description |
|---|---|
| Traverse Folder / Execute File | Allows traversing a directory or executing a file. |
| List Folder / Read Data | Allows listing directory contents or reading file data. |
| Read Attributes | Allows reading file or directory attributes. |
| Read Extended Attributes | Allows reading extended file system attributes. |
| Create Files / Write Data | Allows creating files or writing file data. |
| Create Folders / Append Data | Allows creating directories or appending data. |
| Write Attributes | Allows modifying file or directory attributes. |
| Write Extended Attributes | Allows modifying extended attributes. |
| Delete Subfolders and Files | Allows deleting child objects within a directory. |
| Delete | Allows deleting the selected object. |
| Read Permissions | Allows viewing the object's permissions. |
| Change Permissions | Allows modifying the object's DACL. |
| Take Ownership | Allows taking ownership of the object. |

These rights provide more precise access control than the standard permission levels.

# 🗁 Viewing NTFS Permissions

You can view NTFS permissions through File Explorer.

1. Open File Explorer.
2. Navigate to the target file or directory.
3. Right-click the object.
4. Select **Properties**.
5. Open the **Security** tab.
6. Select a user or group.
7. Review the permissions in the lower panel.

To inspect advanced settings:

1. Open the **Security** tab.
2. Select **Advanced**.
3. Review permission entries, inheritance, and ownership.

# 🗁 Understanding Permission Inheritance

NTFS supports permission inheritance, allowing child files and directories to receive permissions from their parent directory.

For example:

```text
D:\Projects
|
+-- Developers: Modify
|
+-- Project-A
|   |
|   +-- source.txt
|   +-- config.json
|
+-- Project-B
    |
    +-- index.js
    +-- README.md
```

If inheritance is enabled, the child directories and files can inherit the Developers group's Modify permission from `D:\Projects`.

Inheritance reduces the need to configure permissions individually.

Important inheritance concepts:

| Concept | Description |
|---|---|
| Inherited Permission | A permission received from a parent object. |
| Explicit Permission | A permission configured directly on an object. |
| Disable Inheritance | Stops an object from inheriting permissions from its parent. |
| Convert Inherited Permissions | Converts inherited entries into explicit entries when inheritance is disabled. |

# 🗁 Explicit and Inherited Permissions

Windows distinguishes between explicitly configured and inherited permission entries.

**Explicit Permissions**

These are assigned directly to a file or directory.

**Inherited Permissions**

These are received from parent directories.

For example:

```text
D:\Company
|
+-- Users: Read
|
+-- Finance
|   |
|   +-- Accountants: Modify
|   |
|   +-- Reports.xlsx
|
+-- Development
    |
    +-- Developers: Modify
```

The Finance directory can inherit permissions from `D:\Company` while also having an explicit permission for Accountants.

The Reports.xlsx file may inherit applicable permissions from Finance.

# 🗁 Allow and Deny Permissions

NTFS supports both Allow and Deny access entries.

* Allow grants specified access rights.
* Deny blocks specified access rights.

Deny entries generally take precedence over conflicting Allow entries during access evaluation.

For example:

```text
User: Alice

Group Membership:
- Users
- Developers

Permissions:
- Users: Allow Read
- Developers: Allow Modify
- Alice: Deny Write
```

Alice receives the applicable permissions from her groups and direct entries, but the explicit Deny entry can prevent the denied write operations.

Deny permissions should be used carefully because they can make permission troubleshooting more complicated.

# 🗁 NTFS Permission Inheritance Configuration

To change inheritance:

1. Right-click a file or directory.
2. Select **Properties**.
3. Open **Security**.
4. Select **Advanced**.
5. Choose **Disable inheritance**.
6. Select one of the available options:
   * Convert inherited permissions into explicit permissions.
   * Remove all inherited permissions.

Removing inherited permissions can significantly change access to files and directories. Review the resulting permission entries before applying changes.

# 🗁 Managing NTFS Permissions with ICACLS

`icacls` is a Windows command-line utility for displaying and modifying file and directory access control lists.

Display permissions:

```cmd
icacls "D:\Projects"
```

Display permissions recursively:

```cmd
icacls "D:\Projects" /T
```

Grant Modify permission:

```cmd
icacls "D:\Projects" /grant "DOMAIN\Developers:(M)"
```

Grant Read permission:

```cmd
icacls "D:\Projects" /grant "DOMAIN\Managers:(R)"
```

Remove a permission entry:

```cmd
icacls "D:\Projects" /remove "DOMAIN\Managers"
```

Replace existing permissions for a specified principal:

```cmd
icacls "D:\Projects" /grant:r "DOMAIN\Developers:(M)"
```

The `/grant:r` option replaces previously granted explicit permissions for the specified principal. It does not remove every inherited or other principal's permission entry.

# 🗁 Common ICACLS Permission Codes

| Code | Permission |
|---|---|
| F | Full Control |
| M | Modify |
| RX | Read and Execute |
| R | Read |
| W | Write |
| D | Delete |
| WDAC | Write DAC (change permissions) |
| WO | Write Owner (take ownership) |

Inheritance flags can also be specified:

| Flag | Meaning |
|---|---|
| `(OI)` | Object Inherit: applies to child files. |
| `(CI)` | Container Inherit: applies to child directories. |
| `(IO)` | Inherit Only: does not apply to the current directory itself. |
| `(NP)` | No Propagate: prevents further inheritance beyond immediate children. |

Example:

```cmd
icacls "D:\Projects" /grant "DOMAIN\Developers:(OI)(CI)M"
```

This grants Modify permission to the Developers group on the directory and configures the entry to inherit to child files and directories.

# 🗁 Managing Permissions with PowerShell

PowerShell provides the `Get-Acl` and `Set-Acl` cmdlets for working with Windows security descriptors.

Display an object's ACL:

```powershell
Get-Acl -Path "D:\Projects"
```

Display access rules:

```powershell
(Get-Acl -Path "D:\Projects").Access
```

Display the owner:

```powershell
(Get-Acl -Path "D:\Projects").Owner
```

Store an ACL in a variable:

```powershell
$acl = Get-Acl -Path "D:\Projects"

$acl.Access
```

Create a new access rule:

```powershell
$acl = Get-Acl -Path "D:\Projects"

$rule = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "DOMAIN\Developers",
    "Modify",
    "ContainerInherit,ObjectInherit",
    "None",
    "Allow"
)

$acl.AddAccessRule($rule)

Set-Acl -Path "D:\Projects" -AclObject $acl
```

PowerShell ACL operations require appropriate privileges and careful handling of existing access rules.

# 🗁 Effective Permissions

Effective permissions represent the access rights a user actually receives after Windows evaluates applicable permission entries.

They may be influenced by:

* Direct permissions assigned to the user.
* Permissions granted through group memberships.
* Explicit Deny entries.
* Inherited permissions.
* Other applicable security restrictions.

The Advanced Security Settings dialog includes an **Effective Access** tab on supported Windows versions.

To inspect effective access:

1. Open the object's **Properties**.
2. Select **Security**.
3. Open **Advanced**.
4. Select **Effective Access**.
5. Choose a user or group.
6. Select **View effective access**.

Effective Access helps investigate why a user can or cannot access a particular file or directory.

# 🗁 NTFS Permissions vs Share Permissions

Windows uses two different permission systems for shared folders.

| Feature | NTFS Permissions | Share Permissions |
|---|---|---|
| Applied to | Files and directories on NTFS volumes | Network shares |
| Access scope | Local and network access | Network access through the share |
| Configuration | Security tab | Sharing tab |
| Permission types | Full Control, Modify, Read & Execute, Read, Write, and special permissions | Full Control, Change, Read |
| Inheritance | Supported | Not applicable in the same way as NTFS inheritance |

When a user accesses a file through a network share, both share permissions and NTFS permissions apply.

The effective network access is constrained by the combination of the two permission systems.

For example:

* Share permission: Change.
* NTFS permission: Read.
* Effective network access: Read.

A user cannot gain more access than the most restrictive applicable permission allows.

# 🗁 Taking Ownership of Files and Directories

Every NTFS securable object has an owner.

The owner has the ability to manage the object's DACL, subject to Windows security rules and applicable privileges.

You can view ownership through:

1. Right-click a file or directory.
2. Select **Properties**.
3. Open **Security**.
4. Select **Advanced**.
5. Review the Owner field.

The Advanced Security Settings dialog provides an option to change ownership when permitted.

Ownership is different from Full Control. Being the owner does not automatically grant unrestricted access to the file's contents.

# 🗁 Backing Up and Restoring Permissions

`icacls` can save and restore security descriptors for files and directories.

Save permissions:

```cmd
icacls "D:\Projects" /save "D:\Backup\project-permissions.txt" /T
```

Restore permissions:

```cmd
icacls "D:\Projects" /restore "D:\Backup\project-permissions.txt"
```

The backup file contains security information for the saved objects. The restore operation expects the corresponding directory structure and paths to be compatible.

For reliable system recovery, maintain appropriate data backups alongside permission backups.

# 🗁 Troubleshooting NTFS Permission Problems

Common permission problems include:

| Problem | Possible Cause |
|---|---|
| Access Denied | Missing permissions or an applicable Deny entry |
| Cannot Modify Files | User has Read access instead of Modify |
| Cannot Delete Files | Missing Delete or applicable parent-directory deletion rights |
| Cannot Access Subfolders | Missing traversal or directory permissions |
| Unexpected Access | Inherited permissions or group membership |
| Permission Changes Fail | Insufficient administrative privileges or ownership restrictions |
| Network Access Denied | Share permissions or NTFS permissions restrict access |

Useful troubleshooting commands:

```cmd
whoami
```

```cmd
whoami /groups
```

```cmd
icacls "D:\Projects"
```

```powershell
Get-Acl -Path "D:\Projects" | Format-List
```

These commands help identify the current security identity, group memberships, and configured access rules.

# 🗁 Best Practices

* Apply the principle of least privilege.
* Assign permissions to security groups rather than individual users whenever practical.
* Avoid unnecessary Deny entries.
* Review inherited permissions before changing them.
* Avoid granting Full Control unless required.
* Separate administrative access from everyday user access.
* Audit access to sensitive directories.
* Back up ACL information before major permission changes.
* Test permission changes with an appropriate user account.
* Document custom access control configurations.

# 🗁 Practical Exercises

**Exercise 1: Inspect Folder Permissions**

Display the permissions of a directory:

```cmd
icacls "D:\Projects"
```

**Exercise 2: Inspect Group Membership**

Display the current user's security groups:

```cmd
whoami /groups
```

**Exercise 3: Grant Read Permission**

Grant Read permission to a local group:

```cmd
icacls "D:\Projects" /grant "Developers:(R)"
```

**Exercise 4: Grant Inheritable Modify Permission**

Configure Modify permission for child files and directories:

```cmd
icacls "D:\Projects" /grant "Developers:(OI)(CI)M"
```

**Exercise 5: Inspect Permissions with PowerShell**

```powershell
$acl = Get-Acl -Path "D:\Projects"

$acl.Access |
    Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

**Exercise 6: Save Permission Information**

```cmd
icacls "D:\Projects" /save "D:\Backup\permissions.txt" /T
```

# 🗁 Knowledge Check

1. What is an Access Control List?
2. What is the difference between a DACL and an SACL?
3. What is the difference between explicit and inherited permissions?
4. What happens when a conflicting Deny permission applies?
5. What does the `Modify` permission allow?
6. What is the purpose of the `icacls` utility?
7. What do the `(OI)` and `(CI)` inheritance flags mean?
8. How do NTFS permissions differ from share permissions?
9. What is the difference between an object's owner and a user with Full Control?
10. How can you inspect a user's effective access?

# 🗁 Summary

NTFS permissions provide granular access control for files and directories in Windows. They use ACLs and ACEs to define which users and groups can perform specific operations.

Understanding permission levels, inheritance, Allow and Deny entries, ownership, effective access, and `icacls` is essential for securing Windows file systems and managing access reliably.
