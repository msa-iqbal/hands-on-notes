# Access Control Lists (ACL)

Access Control Lists (ACLs) provide a more flexible permission-management mechanism than traditional owner, group, and others permissions.

Traditional Unix permissions allow access rights to be assigned to three identity categories. ACLs extend this model by allowing permissions to be assigned to multiple individual users and groups.

ACLs are useful when several users or teams need different levels of access to the same file or directory.

# 🗁 ACL Fundamentals

### 🖆 What Is an ACL?

An Access Control List is a collection of access-control entries associated with a file-system object.

Each entry defines permissions for a particular user, group, or other identity.

For example, a project directory might require:

* Owner: full access.
* Developers group: read, write, and execute.
* Tester user: read and execute.
* Auditor user: read only.
* Others: no access.

Traditional Unix permissions cannot directly express all these individual assignments. ACLs provide the additional entries.

### 🖆 ACL Components

An ACL entry commonly contains:

| Component | Description |
|---|---|
| Entry type | Identifies the user, group, or other category |
| Qualifier | Identifies a specific user or group when applicable |
| Permissions | Defines allowed operations |
| ACL mask | Limits effective permissions for certain named entries and the owning group class |
| Default ACL | Defines inherited access entries for newly created objects in a directory |

### 🖆 Access Control Entries

Common POSIX ACL entry types include:

| Entry | Description |
|---|---|
| `user::` | Permissions for the owning user |
| `user:name:` | Permissions for a named user |
| `group::` | Permissions for the owning group |
| `group:name:` | Permissions for a named group |
| `mask::` | Maximum effective permissions for the group class |
| `other::` | Permissions for users outside the other matching entries |

### 🖆 ACL Permission Notation

POSIX ACLs use the same basic permission symbols as traditional Unix permissions:

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute or directory traversal |
| `-` | Permission not granted |

Examples:

```text
user::rwx
user:alice:r-x
group::r-x
group:developers:rwx
mask::rwx
other::---
```

# 🗁 POSIX ACL Architecture

### 🖆 Traditional Permissions and ACLs

Traditional Unix permissions represent three permission classes:

```text
Owner | Group | Others
```

An extended POSIX ACL can contain additional named user and group entries:

```text
Owning User
Named Users
Owning Group
Named Groups
ACL Mask
Others
```

The ACL mask limits the effective permissions of the owning group, named users, and named groups when a mask is present.

### 🖆 ACL Mask

The ACL mask defines the maximum effective permissions available to:

* The owning group entry.
* Named user entries.
* Named group entries.

It does not limit the owning user or the other entry.

Consider this ACL:

```text
user::rwx
user:alice:rwx
group::r-x
group:developers:rwx
mask::r-x
other::---
```

Although Alice's entry contains `rwx`, the mask limits her effective permissions to `r-x`.

The same limitation applies to the owning group and named group entries.

### 🖆 Effective Permissions

Effective permissions are calculated by applying the ACL mask to the relevant group-class entry.

Example:

```text
Named user entry: rwx
ACL mask:         r-x
Effective access: r-x
```

The `getfacl` command can display effective permissions using the `#effective:` annotation.

### 🖆 ACL and Traditional Permission Bits

When an extended POSIX ACL exists, the traditional permission bits correspond to the following ACL entries:

| Traditional permission class | Corresponding ACL entry |
|---|---|
| Owner bits | `user::` |
| Group bits | `mask::`, if present; otherwise `group::` |
| Others bits | `other::` |

This is important when interpreting the output of `ls -l` on ACL-enabled filesystems.

# 🗁 Linux ACL Support

### 🖆 ACL Implementation

Linux commonly supports POSIX ACLs through filesystem ACL support and kernel permission checks.

ACL support depends on the filesystem and its configuration.

Common ACL-capable filesystems include:

* ext4.
* XFS.
* Btrfs.

The available features and management tools depend on the Linux distribution and installed packages.

### 🖆 ACL Utilities

Common Linux ACL commands include:

| Command | Purpose |
|---|---|
| `getfacl` | Display ACL entries |
| `setfacl` | Modify ACL entries |
| `ls -l` | Display basic permissions and indicate an ACL may exist |
| `stat` | Display file metadata and permission information |

On Debian and Ubuntu, install the ACL utilities with:

```bash
sudo apt update
sudo apt install acl
```

On Fedora:

```bash
sudo dnf install acl
```

### 🖆 Checking ACL Support

Inspect filesystem mount information:

```bash
findmnt -T /path/to/file
```

Check whether the relevant filesystem supports ACLs and whether they are enabled according to its configuration.

# 🗁 Inspecting ACLs

### 🖆 Display File ACL

Use `getfacl` to inspect a file:

```bash
getfacl report.txt
```

Example output:

```text
# file: report.txt
# owner: alice
# group: developers
user::rw-
user:bob:r--
group::r--
mask::r--
other::---
```

This ACL means:

* Alice has read and write access as the owner.
* Bob has read access.
* Members of the owning group have read access.
* Other users have no access.

### 🖆 Display Directory ACL

Inspect a directory:

```bash
getfacl project/
```

Display ACLs recursively:

```bash
getfacl -R project/
```

### 🖆 Display ACLs Without Comments

Use:

```bash
getfacl -c report.txt
```

This suppresses file metadata comments and displays ACL entries only.

### 🖆 Display Numeric ACL Entries

Use:

```bash
getfacl -n report.txt
```

This displays numeric user and group identifiers rather than resolving names.

### 🖆 Inspect Effective Permissions

Run:

```bash
getfacl report.txt
```

If an ACL mask restricts an entry, the output may include an annotation such as:

```text
user:bob:rwx                 #effective:r-x
```

The effective permission is `r-x`, not `rwx`.

# 🗁 Managing ACL Entries

### 🖆 Granting User Permissions

Grant Alice read and write permissions:

```bash
setfacl -m u:alice:rw- report.txt
```

Grant Bob read-only access:

```bash
setfacl -m u:bob:r-- report.txt
```

Grant execute permission to a named user:

```bash
setfacl -m u:charlie:r-x application.sh
```

The `-m` option modifies an ACL by adding or updating entries.

### 🖆 Granting Group Permissions

Grant a group read and write access:

```bash
setfacl -m g:developers:rw- report.txt
```

Grant a group directory traversal and read access:

```bash
setfacl -m g:auditors:r-x project/
```

### 🖆 Modifying Existing Entries

Update Alice's permissions:

```bash
setfacl -m u:alice:r-x report.txt
```

Update the developers group:

```bash
setfacl -m g:developers:rwx project/
```

If an entry already exists, `setfacl -m` updates it rather than creating a duplicate entry for the same qualifier.

### 🖆 Removing User Entries

Remove Alice's named user entry:

```bash
setfacl -x u:alice report.txt
```

Remove Bob's entry:

```bash
setfacl -x u:bob report.txt
```

### 🖆 Removing Group Entries

Remove a named group entry:

```bash
setfacl -x g:developers report.txt
```

### 🖆 Removing All Extended ACL Entries

Remove extended access ACL entries and return the object to the basic owner, group, and others permission model:

```bash
setfacl -b report.txt
```

This operation removes named user and group entries and the ACL mask.

Inspect the result:

```bash
getfacl report.txt
```

### 🖆 Removing ACLs Recursively

Remove extended ACL entries from a directory tree:

```bash
setfacl -Rb project/
```

This operation can remove intentionally configured access rules throughout the tree. Inspect the target before applying it.

# 🗁 ACL Mask Management

### 🖆 Setting an ACL Mask

Set the ACL mask explicitly:

```bash
setfacl -m m::r-x report.txt
```

This limits the effective permissions of the group class.

### 🖆 Recalculating the ACL Mask

Use:

```bash
setfacl -m m::rw- report.txt
```

This changes the mask to read and write.

The `setfacl` command can also calculate a mask automatically when modifying ACL entries, depending on the operation and options used.

### 🖆 Preventing Automatic Mask Recalculation

The `-n` option prevents automatic mask recalculation:

```bash
setfacl -n -m u:alice:rwx report.txt
```

This is useful when the existing mask must remain unchanged.

Always inspect the resulting ACL because a restrictive mask may reduce the effective permissions of the modified entry.

# 🗁 Default ACLs

### 🖆 What Is a Default ACL?

A default ACL is an ACL attached to a directory that provides inheritance rules for newly created filesystem objects inside it.

Unlike an access ACL, which controls access to the object itself, a default ACL defines the starting access-control entries for newly created children.

Default ACLs are useful for shared directories where multiple users need consistent access to newly created files and subdirectories.

### 🖆 Setting a Default ACL

Grant the developers group read, write, and execute permissions for newly created children:

```bash
setfacl -m d:g:developers:rwx /srv/project
```

Grant Alice read and write permissions for newly created children:

```bash
setfacl -m d:u:alice:rw- /srv/project
```

### 🖆 Displaying Default ACLs

Inspect the directory:

```bash
getfacl /srv/project
```

Example:

```text
# file: srv/project
# owner: root
# group: developers
user::rwx
group::rwx
other::---
default:user::rwx
default:group::rwx
default:group:developers:rwx
default:mask::rwx
default:other::---
```

Entries beginning with `default:` describe the directory's default ACL.

### 🖆 Inheritance Behavior

When a new file or directory is created inside a directory with a default ACL, the new object receives an access ACL derived from that default ACL.

The requested creation mode limits the permissions inherited by the new object.

For example:

* A regular file commonly requests a base mode of `0666`.
* A directory commonly requests a base mode of `0777`.

Therefore, an inherited ACL does not necessarily give a regular file execute permission simply because the parent directory's default ACL contains `x`.

### 🖆 Creating a Shared Workspace

Create a directory:

```bash
sudo mkdir -p /srv/development
```

Set its group ownership:

```bash
sudo chgrp developers /srv/development
```

Set directory permissions:

```bash
sudo chmod 2770 /srv/development
```

Configure a default ACL:

```bash
sudo setfacl -m d:u::rwx,d:g::rwx,d:g:developers:rwx,d:m::rwx,d:o::--- /srv/development
```

Inspect the configuration:

```bash
getfacl /srv/development
```

New objects created inside the directory inherit the default ACL, subject to their creation modes.

The SGID bit and default ACL serve complementary purposes:

* SGID supports group ownership inheritance.
* Default ACLs provide inherited access-control entries.

# 🗁 ACLs and Directory Permissions

### 🖆 File Access

To read a file, a process generally needs:

* Read permission on the file.
* Search permission on every directory in the path.
* Any additional access required by the filesystem or security policy.

### 🖆 Directory Access

To list a directory, a process needs read permission on that directory.

To traverse it or access entries by name, it needs execute permission.

To create, remove, or rename entries, it generally needs write and execute permissions on the directory, subject to sticky-bit rules and other access controls.

### 🖆 ACLs Do Not Replace Ownership

ACLs extend permission management but do not eliminate file ownership.

Files still have owning users and groups, and the owner and group ACL entries remain part of the access-control model.

### 🖆 ACLs and Special Permission Bits

ACLs can coexist with special permission bits such as:

* SUID.
* SGID.
* Sticky bit.

These mechanisms address different aspects of access control and should be configured deliberately.

# 🗁 Windows Access Control Lists

### 🖆 Windows ACL Architecture

Windows uses security descriptors and ACLs to control access to securable objects.

The two major ACL types are:

| ACL type | Purpose |
|---|---|
| DACL | Defines which principals are allowed or denied access |
| SACL | Defines which access events can be audited |

A DACL contains Access Control Entries (ACEs).

An ACE identifies a security principal and specifies the access rights and conditions associated with that entry.

### 🖆 Allow and Deny Entries

Windows DACL entries can grant or deny permissions.

Common ACE types include:

* Access Allowed.
* Access Denied.
* Object-specific access entries.

Windows evaluates the applicable access-control entries against the security token of the requesting process.

The ordering of ACEs can affect the result, particularly when explicit and inherited entries are present.

### 🖆 Inspecting Windows ACLs

Display ACL information:

```powershell
icacls C:\Projects
```

Retrieve a security descriptor:

```powershell
Get-Acl C:\Projects\report.txt
```

Display its access entries:

```powershell
(Get-Acl C:\Projects\report.txt).Access
```

### 🖆 Adding Windows Permissions

Grant Alice Modify permission:

```powershell
icacls C:\Projects /grant Alice:(M)
```

Grant Read and Execute:

```powershell
icacls C:\Projects /grant Alice:(RX)
```

Grant inherited permissions to child files and directories:

```powershell
icacls C:\Projects /grant Alice:(OI)(CI)M
```

### 🖆 Removing Windows Permissions

Remove explicit entries for Alice:

```powershell
icacls C:\Projects /remove Alice
```

Disable inheritance while copying inherited entries into explicit entries:

```powershell
icacls C:\Projects /inheritancelevel:d
```

Disable inheritance and remove inherited entries:

```powershell
icacls C:\Projects /inheritancelevel:r
```

These inheritance changes can significantly alter access. Inspect the resulting ACL after making changes.

# 🗁 macOS Access Control Lists

### 🖆 macOS ACL Model

macOS supports ACL entries in addition to traditional POSIX permissions.

Its ACL implementation includes access-control entries for users and groups, with permission sets beyond the basic POSIX `rwx` model.

### 🖆 Inspecting ACLs

Display file permissions and ACL entries:

```bash
ls -le report.txt
```

Inspect a directory tree:

```bash
ls -leR project/
```

### 🖆 Adding an ACL Entry

Grant Alice read and write access:

```bash
chmod +a "alice allow read,write" report.txt
```

### 🖆 Removing an ACL Entry

Remove a matching entry:

```bash
chmod -a "alice allow read,write" report.txt
```

### 🖆 ACL Inheritance

macOS supports inherited ACL entries on directories.

Inheritance allows access-control rules to propagate to newly created objects according to the configured inheritance flags and object types.

# 🗁 ACL Troubleshooting

### 🖆 Unexpected Permission Denied

Inspect the ACL:

```bash
getfacl report.txt
```

Check:

* The owning user entry.
* Named user entries.
* Owning group entry.
* Named group entries.
* ACL mask.
* Other entry.
* Parent directory traversal permissions.

### 🖆 ACL Mask Restriction

A named user's entry may appear to grant full access while the mask reduces the effective permissions.

Inspect:

```bash
getfacl report.txt
```

Update the mask if the intended access policy requires it:

```bash
setfacl -m m::rwx report.txt
```

Only expand the mask when the affected group-class entries should receive the additional effective permissions.

### 🖆 Default ACL Not Applied

Check the default ACL on the parent directory:

```bash
getfacl /srv/project
```

Create a test file:

```bash
touch /srv/project/test.txt
```

Inspect the new file:

```bash
getfacl /srv/project/test.txt
```

Remember that inherited permissions are constrained by the permissions requested when the object is created.

### 🖆 Filesystem ACL Support

Inspect the filesystem:

```bash
findmnt -T /srv/project
```

Verify that the filesystem and mount configuration support ACLs.

### 🖆 Incorrect ACL Entries

Remove an unwanted named entry:

```bash
setfacl -x u:alice report.txt
```

Remove all extended ACL entries when a complete reset is intended:

```bash
setfacl -b report.txt
```

Always inspect the final ACL after modifying it.

# 🗁 ACL Security Best Practices

### 🖆 Apply Least Privilege

Grant only the permissions required for each user or group.

Avoid granting broad write or execute permissions unnecessarily.

### 🖆 Use Groups for Shared Access

When several users need the same access, prefer a dedicated group rather than maintaining many individual ACL entries.

Use named user ACLs when individual exceptions are necessary.

### 🖆 Use Default ACLs Carefully

Default ACLs are useful for shared directories, but their inherited entries should be reviewed to prevent unintended access.

### 🖆 Audit Extended Permissions

Inspect ACLs periodically:

```bash
getfacl -R /srv/project
```

Look for:

* Unnecessary named users.
* Unexpected group entries.
* Excessive write permissions.
* Overly permissive masks.
* Incorrect default ACLs.
* Permissions assigned to obsolete accounts.

### 🖆 Back Up ACL Information

Save ACLs before making large permission changes:

```bash
getfacl -R /srv/project > project-acl-backup.txt
```

Restore ACL information:

```bash
setfacl --restore=project-acl-backup.txt
```

The backup should be protected because it contains security configuration information.

### 🖆 Avoid Mixing Permission Changes Blindly

Commands such as `chmod` can modify the ACL mask on an extended POSIX ACL.

A permission change that appears to affect only traditional group permissions can therefore change the effective permissions of named users and groups.

Inspect the ACL after changing permissions:

```bash
chmod 640 report.txt
getfacl report.txt
```

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect an ACL

Create a test file:

```bash
touch acl-lab.txt
```

Display its ACL:

```bash
getfacl acl-lab.txt
```

Identify the owner, group, and other entries.

### 🖆 Exercise: Grant Named User Access

Grant Alice read and write permissions:

```bash
setfacl -m u:alice:rw- acl-lab.txt
```

Inspect the result:

```bash
getfacl acl-lab.txt
```

### 🖆 Exercise: Grant Group Access

Grant developers read access:

```bash
setfacl -m g:developers:r-- acl-lab.txt
```

Inspect the ACL:

```bash
getfacl acl-lab.txt
```

### 🖆 Exercise: Test ACL Mask Behavior

Set Alice's permissions:

```bash
setfacl -m u:alice:rwx acl-lab.txt
```

Restrict the ACL mask:

```bash
setfacl -m m::r-- acl-lab.txt
```

Inspect effective permissions:

```bash
getfacl acl-lab.txt
```

Observe how the mask limits Alice's effective access.

### 🖆 Exercise: Configure Default ACLs

Create a shared directory:

```bash
mkdir acl-shared
```

Set a default ACL for developers:

```bash
setfacl -m d:g:developers:rwx acl-shared/
```

Inspect the directory:

```bash
getfacl acl-shared/
```

Create a file:

```bash
touch acl-shared/report.txt
```

Inspect the inherited ACL:

```bash
getfacl acl-shared/report.txt
```

### 🖆 Exercise: Remove ACL Entries

Remove Alice's named entry:

```bash
setfacl -x u:alice acl-lab.txt
```

Inspect the result:

```bash
getfacl acl-lab.txt
```

Remove all extended ACL entries:

```bash
setfacl -b acl-lab.txt
```

### 🖆 Exercise: Back Up and Restore ACLs

Save ACL information:

```bash
getfacl -R acl-shared/ > acl-backup.txt
```

Modify an ACL:

```bash
setfacl -m u:alice:rwx acl-shared/report.txt
```

Restore the saved ACL configuration:

```bash
setfacl --restore=acl-backup.txt
```

Verify the result:

```bash
getfacl acl-shared/report.txt
```

# 🗁 Key Takeaways

* ACLs extend traditional owner, group, and others permissions.
* POSIX ACLs support named users and named groups.
* `getfacl` displays ACL entries.
* `setfacl` adds, modifies, removes, and restores ACL entries.
* The ACL mask limits effective permissions for the group class.
* Default ACLs provide inheritance rules for newly created objects inside directories.
* SGID and default ACLs provide complementary group-sharing behavior.
* Windows uses DACLs, SACLs, and ACEs to manage access and auditing.
* macOS supports ACLs alongside POSIX permissions.
* ACLs must be audited to prevent excessive or unintended access.
* Backing up ACL configurations makes large permission changes easier to recover from.
