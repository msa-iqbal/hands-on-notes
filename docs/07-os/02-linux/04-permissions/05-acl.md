# Access Control Lists (ACL) in Linux

Access Control Lists (ACLs) provide a more flexible permission system than traditional Linux file permissions.

Traditional Linux permissions divide access into three categories:

* Owner
* Group
* Others

This model works well for basic access control, but it becomes restrictive when multiple users or groups need different permissions on the same file or directory.

ACLs allow administrators to assign permissions to specific users and groups without changing the file's primary owner or group.

For example, suppose a project directory belongs to `developer1`, but you also want to grant access to `developer2` and the `testers` group.

Traditional permissions cannot independently assign permissions to multiple additional users and groups. ACLs solve this problem.

# 🗁 Understand Traditional Permissions vs ACL

Traditional permissions:

```text
-rw-r-----
```

This means:

* Owner: read and write.
* Group: read.
* Others: no permissions.

With ACLs, additional entries can be assigned:

```text
user::rw-
user:developer2:rwx
group::r--
group:testers:r-x
mask::rwx
other::---
```

This provides more granular access control.

| Feature | Traditional permissions | ACL |
|---|---|---|
| Owner permissions | Yes | Yes |
| Owning group permissions | Yes | Yes |
| Others permissions | Yes | Yes |
| Additional named users | No | Yes |
| Additional named groups | No | Yes |
| Default permissions for new entries | No | Yes, through default ACLs |
| Permission granularity | Basic | Advanced |

# 🗁 Understand ACL Types

Linux ACLs have two main types.

**Access ACL**

An access ACL defines permissions for an existing file or directory.

Example:

```bash
setfacl -m u:developer2:rw project.txt
```

This grants `developer2` read and write permissions on `project.txt`.

**Default ACL**

A default ACL can be assigned to a directory. It provides inherited ACL entries for newly created files and subdirectories inside that directory.

Example:

```bash
setfacl -d -m u:developer2:rwx project/
```

New objects created inside `project/` inherit the applicable default ACL entries, subject to their requested creation permissions.

Default ACLs are supported on directories, not regular files.

# 🗁 Check ACL Support and Tools

Most modern Linux filesystems support POSIX ACLs, including commonly used configurations of:

* ext4
* XFS
* Btrfs

The filesystem and mount configuration must support ACLs.

The main commands are:

```bash
getfacl
setfacl
```

On Ubuntu, install the ACL utilities if they are missing:

```bash
sudo apt update
sudo apt install acl
```

Verify:

```bash
getfacl --version
setfacl --version
```

# 🗁 Inspect File ACLs with getfacl

The `getfacl` command displays ACL entries for files and directories.

Syntax:

```bash
getfacl [OPTIONS] FILE
```

Create a practice file:

```bash
touch project.txt
```

Inspect its ACL:

```bash
getfacl project.txt
```

Example output:

```text
# file: project.txt
# owner: user1
# group: user1
user::rw-
group::r--
other::r--
```

Explanation:

| Entry | Meaning |
|---|---|
| `user::` | File owner's permissions |
| `group::` | Owning group's permissions |
| `other::` | Permissions for everyone else |

A file with only these entries has the basic ACL entries corresponding to traditional Unix permissions.

# 🗁 Inspect ACLs Recursively

To inspect a directory and its contents:

```bash
getfacl -R project/
```

This displays ACL information for the directory tree.

To include numeric user and group IDs:

```bash
getfacl -n project.txt
```

To inspect multiple paths:

```bash
getfacl file1.txt file2.txt project/
```

For a concise permission inspection, use:

```bash
getfacl -c project.txt
```

The `-c` option omits the file header and owner/group comments.

# 🗁 Modify ACLs with setfacl

The `setfacl` command creates, modifies, and removes ACL entries.

Syntax:

```bash
setfacl [OPTIONS] ACL_SPEC FILE
```

The `-m` option modifies or adds ACL entries.

Example:

```bash
setfacl -m u:developer2:rw project.txt
```

This grants `developer2` read and write access.

Inspect the result:

```bash
getfacl project.txt
```

Example:

```text
user::rw-
user:developer2:rw-
group::r--
mask::rw-
other::r--
```

The named user receives the requested permissions, subject to the ACL mask.

# 🗁 Grant Permissions to a Specific User

Use the following syntax:

```bash
setfacl -m u:USERNAME:PERMISSIONS FILE
```

Grant read permission:

```bash
setfacl -m u:developer2:r project.txt
```

Grant read and write permissions:

```bash
setfacl -m u:developer2:rw project.txt
```

Grant all three permissions:

```bash
setfacl -m u:developer2:rwx project-directory
```

Inspect:

```bash
getfacl project.txt
```

A named user entry does not change the file's owner.

# 🗁 Grant Permissions to a Specific Group

Use:

```bash
setfacl -m g:GROUPNAME:PERMISSIONS FILE
```

Example:

```bash
setfacl -m g:developers:rw project.txt
```

Grant read and execute permissions on a directory:

```bash
setfacl -m g:testers:rx project-directory
```

Inspect:

```bash
getfacl project-directory
```

Named group entries allow additional groups to access a resource without changing its owning group.

# 🗁 Configure Multiple ACL Entries

You can configure multiple users and groups in one command.

Example:

```bash
setfacl -m u:developer2:rw,g:testers:rx project.txt
```

This creates or updates:

* `developer2` with read and write permissions.
* `testers` with read and execute permissions.

Inspect:

```bash
getfacl project.txt
```

You can also specify multiple ACL entries separated by commas:

```bash
setfacl -m u:developer2:rw,g:developers:rw,g:testers:r project.txt
```

# 🗁 Understand the ACL Mask

The ACL mask is one of the most important ACL concepts.

The mask defines the maximum effective permissions for:

* The owning group entry.
* Named users.
* Named groups.

It does not restrict the file owner's `user::` entry or the `other::` entry.

Consider:

```text
user::rw-
user:developer2:rwx
group::r--
mask::rw-
other::---
```

Although `developer2` has an ACL entry of `rwx`, the mask allows only `rw-`.

The effective permissions are therefore:

```text
user:developer2:rwx        #effective:rw-
```

The user cannot execute the file through this ACL entry because the mask removes execute permission.

Inspect the mask:

```bash
getfacl project.txt
```

Set the mask explicitly:

```bash
setfacl -m m:rwx project.txt
```

Restrict the mask:

```bash
setfacl -m m:rw- project.txt
```

The `mask::` entry is especially important when diagnosing why an ACL entry appears to grant a permission that is not actually effective.

# 🗁 Calculate Effective ACL Permissions

Suppose a file has:

```text
user::rw-
user:developer2:rwx
group::r--
mask::r--
other::---
```

The effective permissions are:

| ACL entry | Assigned permissions | Mask | Effective permissions |
|---|---|---|---|
| Owner | `rw-` | Not applicable | `rw-` |
| developer2 | `rwx` | `r--` | `r--` |
| Owning group | `r--` | `r--` | `r--` |
| Others | `---` | Not applicable | `---` |

The effective permission calculation for mask-controlled entries is:

```text
Effective permissions = ACL entry permissions & ACL mask
```

This explains why the ACL mask must be inspected when access does not behave as expected.

# 🗁 Configure Default ACLs

Default ACLs are useful for shared project directories.

Create a directory:

```bash
mkdir shared-project
```

Assign a default ACL for a user:

```bash
setfacl -d -m u:developer2:rwx shared-project
```

Assign a default ACL for a group:

```bash
setfacl -d -m g:developers:rwx shared-project
```

Inspect:

```bash
getfacl shared-project
```

Example:

```text
# file: shared-project
user::rwx
group::r-x
other::r-x
default:user::rwx
default:user:developer2:rwx
default:group::r-x
default:group:developers:rwx
default:mask::rwx
default:other::r-x
```

Create a file:

```bash
touch shared-project/app.log
```

Create a subdirectory:

```bash
mkdir shared-project/backend
```

Inspect their ACLs:

```bash
getfacl shared-project/app.log
getfacl shared-project/backend
```

The new objects inherit applicable entries from the directory's default ACL.

However, inherited permissions are limited by the mode requested by the application. For example, a normal regular-file creation request does not include execute permission, so a default ACL does not automatically make that file executable.

# 🗁 Configure a Shared Project Directory

Consider a development team with:

* `developer1` as the directory owner.
* `developers` as the main project group.
* `tester1` as an additional user.
* `testers` as an additional group.

Create the directory:

```bash
sudo mkdir -p /srv/projects
```

Set ownership:

```bash
sudo chown developer1:developers /srv/projects
```

Set basic permissions:

```bash
sudo chmod 2770 /srv/projects
```

The leading `2` enables the setgid bit so new entries normally inherit the directory's group ownership.

Grant access to the additional user:

```bash
sudo setfacl -m u:tester1:r-x /srv/projects
```

Grant access to the additional group:

```bash
sudo setfacl -m g:testers:r-x /srv/projects
```

Configure default ACL entries:

```bash
sudo setfacl -d -m u::rwx,g::rwx,u:tester1:r-x,g:testers:r-x,o::--- /srv/projects
```

Inspect:

```bash
getfacl /srv/projects
```

This arrangement provides:

* Full access for the owner.
* Group collaboration for `developers`.
* Read and traversal access for `tester1`.
* Read and traversal access for `testers`.
* No access for others.
* Inherited ACL entries for new files and directories.

The exact effective permissions of new objects still depend on their requested creation modes and the inherited ACL mask.

# 🗁 Remove a Specific ACL Entry

Use `-x` to remove a named ACL entry.

Remove a user's ACL:

```bash
setfacl -x u:developer2 project.txt
```

Remove a group's ACL:

```bash
setfacl -x g:testers project.txt
```

Remove a default ACL entry:

```bash
setfacl -x d:u:developer2 shared-project
```

Inspect the result:

```bash
getfacl project.txt
getfacl shared-project
```

Removing an ACL entry does not remove the user or group from the Linux system.

# 🗁 Remove All Extended ACL Entries

Use `-b` to remove extended access ACL entries:

```bash
setfacl -b project.txt
```

This removes extended access ACL entries and restores the basic owner, group, and other permission structure.

To remove default ACLs from a directory:

```bash
setfacl -k shared-project
```

To remove extended access ACLs and default ACLs recursively:

```bash
setfacl -R -b -k shared-project
```

Use recursive removal carefully because it affects every matching object under the specified directory.

# 🗁 Apply ACLs Recursively

The `-R` option applies ACL changes recursively.

Example:

```bash
setfacl -R -m u:developer2:rwX project/
```

The uppercase `X` has special behavior:

* Adds execute permission to directories.
* Adds execute permission to files that already have at least one execute bit.
* Does not automatically make every regular file executable.

This is useful when granting directory traversal and preserving the existing executable-file behavior.

For a directory tree:

```bash
setfacl -R -m g:developers:rwX /srv/projects
```

Inspect recursively:

```bash
getfacl -R /srv/projects
```

# 🗁 Understand ACL and chmod Interaction

The `chmod` command and ACLs interact with one another.

When an extended ACL exists, the traditional group permission bits displayed by `ls -l` correspond to the ACL mask rather than necessarily representing the owning group's actual ACL entry.

For example:

```bash
setfacl -m u:developer2:rwx project.txt
```

Then:

```bash
chmod g-w project.txt
```

Changing the group-class permission bits can update the ACL mask and reduce the effective permissions of named users and groups.

Inspect the result:

```bash
getfacl project.txt
```

Therefore:

* `chmod` can change ACL-related effective permissions.
* `setfacl` can update the ACL mask when entries are modified.
* `getfacl` reveals the actual ACL entries and effective permissions.

Do not rely only on `ls -l` when troubleshooting files with extended ACLs.

# 🗁 Understand ACL Indicators in ls

The `ls -l` command may display a `+` after the permission string when an extended ACL is present.

Example:

```text
-rw-rw----+ 1 developer1 developers 1024 Nov 27 10:30 project.txt
```

The `+` indicates that additional access-control information exists.

Inspect it with:

```bash
getfacl project.txt
```

A trailing `.` may indicate other security attributes on systems using additional security mechanisms, such as SELinux.

# 🗁 Save ACLs for Backup

ACL information should be preserved when backing up filesystems that depend on extended permissions.

Save ACLs:

```bash
getfacl -R /srv/projects > project-acl.backup
```

Restore ACLs:

```bash
setfacl --restore=project-acl.backup
```

The restore operation uses the saved ACL information and associated path metadata.

Ensure the paths referenced by the backup are appropriate for the restore location.

For archive-based backups, use tools and options that preserve ACL metadata. For example, GNU tar supports ACL preservation with:

```bash
tar --acls -cpf projects.tar /srv/projects
```

Extract while preserving ACLs:

```bash
tar --acls -xpf projects.tar
```

Backup compatibility depends on the archive tool, filesystem, and extraction environment.

# 🗁 Troubleshoot ACL Permissions

**A user cannot access a file despite having an ACL entry**

Inspect:

```bash
getfacl filename
```

Check:

* The named user's ACL entry.
* The ACL mask.
* Permissions on parent directories.
* Whether the user is accessing the intended path.
* Filesystem mount and access restrictions.

A user needs execute permission on directories along the path to traverse them.

**The ACL entry shows rwx but access is denied**

Inspect the effective permission comment:

```bash
getfacl filename
```

Example:

```text
user:developer2:rwx        #effective:r--
```

The ACL mask is restricting the entry.

Correct it if appropriate:

```bash
setfacl -m m:rwx filename
```

**New files do not inherit expected permissions**

Inspect the parent directory:

```bash
getfacl parent-directory
```

Check for default ACL entries.

Remember that the application creation mode can restrict inherited permissions.

**The ACL command reports an unsupported operation**

Check the filesystem type:

```bash
df -T /path/to/directory
```

Check mount information:

```bash
findmnt /path/to/directory
```

Verify that the filesystem and mount configuration support ACLs.

**A file displays a plus sign but access is unexpected**

Inspect its complete ACL:

```bash
getfacl filename
```

Do not assume that the plus sign itself indicates a problem. It only signals additional ACL information.

# 🗁 Practical Exercises

Create a practice environment:

```bash
mkdir -p ~/acl-lab
cd ~/acl-lab
touch project.txt
mkdir shared
```

Inspect the initial ACLs:

```bash
getfacl project.txt
getfacl shared
```

Grant a named user access:

```bash
setfacl -m u:developer2:rw project.txt
```

Inspect:

```bash
getfacl project.txt
```

Grant a named group access:

```bash
setfacl -m g:developers:r shared
```

Add a default ACL:

```bash
setfacl -d -m u:developer2:rwx shared
```

Create new objects:

```bash
touch shared/new-file.txt
mkdir shared/new-directory
```

Inspect inherited permissions:

```bash
getfacl shared/new-file.txt
getfacl shared/new-directory
```

Inspect the ACL mask:

```bash
getfacl project.txt
```

Modify the mask:

```bash
setfacl -m m:r-- project.txt
```

Inspect the effective permissions again:

```bash
getfacl project.txt
```

Remove the named user entry:

```bash
setfacl -x u:developer2 project.txt
```

Remove default ACLs:

```bash
setfacl -k shared
```

Remove extended ACLs:

```bash
setfacl -b project.txt
```

Finally, verify:

```bash
getfacl project.txt
getfacl shared
```

# 🗁 Knowledge Check

1. What problem do ACLs solve that traditional Linux permissions cannot handle conveniently?
2. What is the difference between an access ACL and a default ACL?
3. Which command displays ACL entries?
4. Which command modifies ACL entries?
5. How do you grant read and write access to a specific user?
6. How do you grant permissions to a specific group?
7. What does the ACL mask control?
8. Why can an ACL entry show `rwx` while its effective permissions are only `r--`?
9. How does a default ACL affect newly created files and directories?
10. What does the `+` indicator in `ls -l` usually mean?
11. How does `chmod` interact with an extended ACL?
12. How do you save and restore ACL information?
13. What is the difference between `setfacl -b` and `setfacl -k`?
14. Why does a user need execute permission on parent directories?
15. How can you recursively assign ACL permissions without making every regular file executable?

# 🗁 Key Takeaways

* ACLs extend traditional Linux permissions with named user and group entries.
* Access ACLs control permissions on existing files and directories.
* Default ACLs define inherited access-control entries for new objects inside a directory.
* Use `getfacl` to inspect ACLs.
* Use `setfacl -m` to add or modify ACL entries.
* Use `setfacl -x` to remove individual entries.
* Use `setfacl -b` to remove extended access ACL entries.
* Use `setfacl -k` to remove default ACLs.
* The ACL mask limits effective permissions for named users, named groups, and the owning group.
* `chmod` can affect the ACL mask.
* The `+` indicator in `ls -l` commonly identifies extended ACL information.
* Default ACLs, creation modes, ownership, and directory traversal permissions all contribute to access behavior.
* Preserve ACL metadata when backing up and restoring systems that rely on it.
