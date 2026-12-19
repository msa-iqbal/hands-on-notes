# chmod — Change Linux File Permissions

The `chmod` command changes the permissions of files and directories in Linux.

The name `chmod` stands for **change mode**. It allows users to control which operations the file owner, owning group, and other users can perform.

You can use `chmod` to:

* Grant or remove read, write, and execute permissions.
* Set permissions using numeric (octal) notation.
* Modify permissions using symbolic notation.
* Apply permission changes recursively.
* Configure special permission bits such as SUID, SGID, and the sticky bit.

# 🗁 Understand chmod Syntax

The general syntax is:

```bash
chmod [OPTIONS] MODE FILE
```

| Argument | Description |
|---|---|
| `chmod` | Permission-management command |
| `OPTIONS` | Optional command flags |
| `MODE` | Permissions to apply |
| `FILE` | Target file or directory |

Example:

```bash
chmod 755 script.sh
```

This sets the permissions to:

```text
rwxr-xr-x
```

The owner receives read, write, and execute permissions. Group members and other users receive read and execute permissions.

# 🗁 Check Current Permissions

Before changing permissions, inspect the existing mode:

```bash
ls -l script.sh
```

Example:

```text
-rw-r--r-- 1 developer developers 1200 Nov 27 10:30 script.sh
```

The current permissions are `644`.

You can also inspect a directory itself:

```bash
ls -ld projects/
```

To inspect permissions along a complete path:

```bash
namei -l /home/developer/projects/script.sh
```

This helps identify missing directory traversal permissions.

# 🗁 Understand Numeric Permission Mode

Numeric mode uses three digits representing the owner, group, and others.

Each digit is calculated by adding the permission values:

| Permission | Value |
|---|---:|
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |

Examples:

| Numeric value | Symbolic permissions |
|---:|---|
| `0` | `---` |
| `1` | `--x` |
| `2` | `-w-` |
| `3` | `-wx` |
| `4` | `r--` |
| `5` | `r-x` |
| `6` | `rw-` |
| `7` | `rwx` |

A three-digit mode represents the three standard permission classes.

```text
755
│││
││└── Others
│└─── Group
└──── Owner
```

# 🗁 Set Permissions with Numeric Mode

Use numeric notation to replace the existing standard permissions.

Give the owner full permissions and allow everyone else to read and execute:

```bash
chmod 755 script.sh
```

Give the owner read and write permissions while allowing others to read:

```bash
chmod 644 notes.txt
```

Allow only the owner to access a private file:

```bash
chmod 600 secrets.txt
```

Give only the owner full permissions on a directory:

```bash
chmod 700 private/
```

Set read-only permissions for everyone:

```bash
chmod 444 document.txt
```

Verify the result:

```bash
ls -l
```

**Important:** Numeric mode replaces the specified permission bits. It does not merely add permissions to the existing mode.

# 🗁 Understand Symbolic Permission Mode

Symbolic mode lets you modify selected permissions without replacing the entire permission configuration.

It uses three elements:

```text
WHO OPERATOR PERMISSIONS
```

**Who:**

| Symbol | Meaning |
|---|---|
| `u` | Owner |
| `g` | Group |
| `o` | Others |
| `a` | All classes |

**Operator:**

| Operator | Meaning |
|---|---|
| `+` | Add permissions |
| `-` | Remove permissions |
| `=` | Set permissions exactly for the selected class |

**Permissions:**

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `X` | Execute only for directories or files that already have an execute bit set |

# 🗁 Add Permissions with Symbolic Mode

Add execute permission for the owner:

```bash
chmod u+x script.sh
```

Add write permission for the group:

```bash
chmod g+w notes.txt
```

Add read permission for others:

```bash
chmod o+r document.txt
```

Add read, write, and execute permissions for everyone:

```bash
chmod a+rwx shared-file
```

You can also omit the `a` when applying a permission to all classes:

```bash
chmod +x script.sh
```

This adds execute permission to the owner, group, and others.

# 🗁 Remove Permissions with Symbolic Mode

Remove write permission from others:

```bash
chmod o-w notes.txt
```

Remove execute permission from the group:

```bash
chmod g-x script.sh
```

Remove read permission from everyone:

```bash
chmod a-r document.txt
```

Remove write and execute permissions from group and others:

```bash
chmod go-wx script.sh
```

# 🗁 Set Exact Permissions with Symbolic Mode

The `=` operator replaces the selected permission class's permissions.

Give the owner read and write permissions only:

```bash
chmod u=rw notes.txt
```

Give the group read permission only:

```bash
chmod g=r notes.txt
```

Remove all permissions from others:

```bash
chmod o= notes.txt
```

Set owner permissions to read, write, and execute while removing permissions from group and others:

```bash
chmod u=rwx,go= script.sh
```

# 🗁 Apply Multiple Permission Changes

Separate multiple symbolic changes with commas.

Example:

```bash
chmod u=rwx,g=rx,o=r script.sh
```

This produces:

```text
rwxr-xr--
```

Another example:

```bash
chmod u+x,g-w,o-r notes.txt
```

This:

* Adds execute permission for the owner.
* Removes write permission from the group.
* Removes read permission from others.

# 🗁 Understand the Difference Between Numeric and Symbolic Modes

| Feature | Numeric mode | Symbolic mode |
|---|---|---|
| Example | `chmod 755 file` | `chmod u+x file` |
| Representation | Octal digits | Permission symbols |
| Operation | Sets the specified mode | Adds, removes, or assigns selected permissions |
| Best use | Applying a known complete permission mode | Making targeted permission changes |
| Readability | Compact | Explicit about the affected class |

Use numeric mode when you know the complete desired permission configuration. Use symbolic mode when you want to change only specific permissions.

# 🗁 Make a Script Executable

A newly created shell script may not have execute permission.

Create a script:

```bash
cat > hello.sh <<'EOF'
#!/usr/bin/env bash
echo "Hello from Linux"
EOF
```

Inspect its permissions:

```bash
ls -l hello.sh
```

Add execute permission for the owner:

```bash
chmod u+x hello.sh
```

Run it:

```bash
./hello.sh
```

Expected output:

```text
Hello from Linux
```

You can also grant execution to everyone:

```bash
chmod a+x hello.sh
```

Execution still depends on other requirements, such as the filesystem mount options and the interpreter specified by the script.

# 🗁 Change Directory Permissions

Directory permissions control listing, traversal, and modification of directory entries.

Create a directory:

```bash
mkdir projects
```

Give the owner full permissions and the group read and execute permissions:

```bash
chmod 750 projects/
```

Result:

```text
drwxr-x---
```

The owner can access and modify the directory. Group members can list and traverse it but cannot create or remove entries. Others have no access.

Make a directory private:

```bash
chmod 700 private/
```

Allow everyone to list and traverse a directory but only the owner to modify its entries:

```bash
chmod 755 public/
```

Remember that directory execute permission is required to traverse the directory and access entries by name.

# 🗁 Apply Permissions Recursively

The `-R` option applies permission changes recursively to a directory and its contents.

Example:

```bash
chmod -R 755 projects/
```

This applies mode `755` to every file and directory beneath `projects/`.

However, applying `755` recursively is often inappropriate because ordinary files usually should not be executable.

A better approach is to use `find` to distinguish files from directories.

Set directory permissions to `755`:

```bash
find projects/ -type d -exec chmod 755 {} +
```

Set regular file permissions to `644`:

```bash
find projects/ -type f -exec chmod 644 {} +
```

Make shell scripts executable:

```bash
find projects/ -type f -name "*.sh" -exec chmod 755 {} +
```

Inspect the results:

```bash
find projects/ -printf '%M %p\n'
```

**Important:** Recursive permission changes can affect many files. Inspect the target directory before running them, especially when using `sudo`.

# 🗁 Understand the X Symbol in Symbolic Mode

The uppercase `X` has a special meaning.

```bash
chmod -R a+X projects/
```

It adds execute permission only when:

* The target is a directory, or
* The target already has at least one execute permission bit set.

This is useful when adding directory traversal permissions recursively without making every regular file executable.

For example:

```bash
chmod -R u+rwX,go+rX projects/
```

This grants the owner read/write permissions and conditionally adds execute permission to directories and already-executable files. Group and others receive read permission and conditional execute permission.

# 🗁 Change Special Permission Bits

Linux supports special permission bits in addition to ordinary read, write, and execute permissions.

| Special bit | Octal value | Purpose |
|---|---:|---|
| SUID | `4000` | Sets the effective user ID to the file owner when an applicable executable is run |
| SGID | `2000` | Sets the effective group ID for an applicable executable; on directories, influences group ownership inheritance |
| Sticky bit | `1000` | Restricts removal or renaming of directory entries |

Set SUID:

```bash
chmod 4755 program
```

Set SGID:

```bash
chmod 2755 shared-directory
```

Set the sticky bit:

```bash
chmod 1777 shared-directory
```

You can also use symbolic notation:

```bash
chmod u+s program
chmod g+s shared-directory
chmod +t shared-directory
```

Remove special bits:

```bash
chmod u-s program
chmod g-s shared-directory
chmod -t shared-directory
```

Special permission bits should be applied only when their behavior is understood.

# 🗁 Understand Special Permission Display

Special bits appear in the execute positions of the permission string.

| Permission display | Meaning |
|---|---|
| `rws` | SUID set and owner execute permission enabled |
| `rwS` | SUID set but owner execute permission disabled |
| `rwxr-sr-x` | SGID set and group execute permission enabled |
| `rwxr-Sr-x` | SGID set but group execute permission disabled |
| `rwxrwxrwt` | Sticky bit set and others execute permission enabled |
| `rwxrwxrwT` | Sticky bit set but others execute permission disabled |

For example, a shared temporary directory commonly has:

```text
drwxrwxrwt
```

The sticky bit prevents ordinary users from deleting or renaming entries owned by other users, subject to the directory owner's and privileged users' permissions.

# 🗁 Use chmod with sudo

Changing a file's permissions normally requires ownership of the file or sufficient privileges.

If a file belongs to another user, an administrator can use `sudo`:

```bash
sudo chmod 644 /etc/example.conf
```

Another example:

```bash
sudo chmod 755 /usr/local/bin/example
```

Use elevated privileges only when necessary. Avoid changing permissions on system directories without understanding the consequences.

# 🗁 Understand chmod and Symbolic Links

Symbolic links point to other filesystem objects.

On Linux, `chmod` generally follows a symbolic link and changes the permissions of its target rather than changing permissions on the link itself.

Example:

```bash
ln -s /home/developer/notes.txt notes-link
chmod 600 notes-link
```

The permissions of `/home/developer/notes.txt` are changed.

Inspect the link and target:

```bash
ls -l notes-link
stat notes-link
stat -L notes-link
```

The `-L` option for `stat` follows the symbolic link and displays information about its target.

# 🗁 Verify Permission Changes

After using `chmod`, inspect the result:

```bash
ls -l filename
```

For a directory:

```bash
ls -ld directory/
```

Display detailed metadata:

```bash
stat filename
```

Display only the numeric permission mode:

```bash
stat -c '%a %n' filename
```

Example output:

```text
755 script.sh
644 notes.txt
700 private
```

Inspect permission information for multiple objects:

```bash
find . -maxdepth 2 -printf '%M %m %p\n'
```

Here:

* `%M` displays symbolic permissions.
* `%m` displays numeric permissions.
* `%p` displays the path.

# 🗁 Troubleshoot chmod Errors

**Operation not permitted**

Possible causes:

* You do not own the file.
* You lack the required privileges.
* The filesystem does not support the requested permission operation.
* The file has restrictions imposed by filesystem attributes or other mechanisms.

Inspect ownership:

```bash
ls -l filename
```

Inspect attributes where supported:

```bash
lsattr filename
```

**Permission denied**

Possible causes:

* You lack permission to access the file or one of its parent directories.
* You lack permission to modify the target.
* The filesystem is mounted read-only.

Inspect the path:

```bash
namei -l /path/to/filename
```

Check mount information:

```bash
findmnt /path/to/filename
```

**Changes do not appear to work**

Check the actual mode:

```bash
stat -c '%A %a %n' filename
```

Check ACLs:

```bash
getfacl filename
```

Remember that traditional permission bits are only one part of Linux access control. ACLs, filesystem mount options, capabilities, and security modules can also influence access.

# 🗁 Practical Exercises

Create a practice directory:

```bash
mkdir -p ~/chmod-lab
cd ~/chmod-lab
```

Create sample files:

```bash
touch notes.txt private.txt public.txt
```

Set different numeric permissions:

```bash
chmod 644 notes.txt
chmod 600 private.txt
chmod 444 public.txt
```

Verify:

```bash
ls -l
```

Create an executable script:

```bash
cat > hello.sh <<'EOF'
#!/usr/bin/env bash
echo "chmod practice"
EOF
```

Add execute permission:

```bash
chmod u+x hello.sh
```

Run it:

```bash
./hello.sh
```

Practice symbolic changes:

```bash
chmod g+r notes.txt
chmod o-r notes.txt
chmod u-w notes.txt
```

Create a directory:

```bash
mkdir shared
chmod 750 shared/
```

Create nested files and directories:

```bash
mkdir -p shared/documents
touch shared/notes.txt
```

Set directory and file permissions separately:

```bash
find shared/ -type d -exec chmod 750 {} +
find shared/ -type f -exec chmod 640 {} +
```

Inspect the results:

```bash
find shared/ -printf '%M %m %p\n'
```

# 🗁 Knowledge Check

1. What does `chmod` stand for?
2. What is the difference between `chmod 755 file` and `chmod u+x file`?
3. What does the `+` operator do in symbolic mode?
4. What does `chmod o-r file` accomplish?
5. What is the purpose of the `=` operator?
6. What does the `-R` option do?
7. Why should `chmod -R 755` not be applied blindly to application directories?
8. What is the purpose of uppercase `X`?
9. How do you set the sticky bit using symbolic notation?
10. Which command displays numeric permissions for a file?
11. Does `chmod` normally change the permissions of a symbolic link itself or its target?
12. Why should special permission bits be used carefully?

# 🗁 Key Takeaways

* `chmod` changes Linux file and directory permissions.
* Numeric notation uses values 4, 2, and 1 for read, write, and execute.
* Symbolic notation uses `u`, `g`, `o`, and `a` with `+`, `-`, and `=`.
* The `-R` option applies changes recursively.
* Use `find` to apply different permissions to regular files and directories.
* Uppercase `X` adds execute permission conditionally.
* SUID, SGID, and sticky bits provide additional permission behavior.
* Use `stat`, `ls -l`, and `getfacl` to inspect permission changes.
* Apply the principle of least privilege when changing permissions.
