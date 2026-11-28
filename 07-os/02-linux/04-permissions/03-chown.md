# chown — Change Linux File Ownership

The `chown` command changes the owner and group ownership of files and directories in Linux.

The name `chown` stands for **change owner**.

Every Linux filesystem object has an associated user owner and group owner. These ownership attributes work together with file permissions to determine who can access and modify the object.

You can use `chown` to:

* Change the owner of a file or directory.
* Change the owning group.
* Change both owner and group simultaneously.
* Apply ownership changes recursively.
* Transfer ownership of application files and directories.
* Manage ownership during system administration and deployment.

# 🗁 Understand Linux File Ownership

Linux associates two primary ownership identities with each filesystem object:

| Ownership | Description |
|---|---|
| User owner | The user account that owns the object |
| Group owner | The group associated with the object |

Inspect ownership using:

```bash
ls -l
```

Example:

```text
-rw-r--r-- 1 developer developers 1024 Nov 27 10:30 notes.txt
```

In this output:

* `developer` is the user owner.
* `developers` is the group owner.
* `rw-r--r--` represents the file permissions.

Ownership and permissions are separate attributes. Changing ownership does not automatically change the permission mode.

# 🗁 Understand chown Syntax

The general syntax is:

```bash
chown [OPTIONS] OWNER[:GROUP] FILE
```

| Argument | Description |
|---|---|
| `chown` | Ownership-management command |
| `OPTIONS` | Optional command flags |
| `OWNER` | New user owner |
| `GROUP` | Optional new group owner |
| `FILE` | Target file or directory |

Examples:

```bash
chown alice notes.txt
chown alice:developers notes.txt
chown :developers notes.txt
```

The first changes the owner, the second changes both owner and group, and the third changes only the group.

# 🗁 Check Current Ownership

Display ownership information:

```bash
ls -l notes.txt
```

Display ownership for a directory itself:

```bash
ls -ld projects/
```

Use `stat` for detailed metadata:

```bash
stat notes.txt
```

Display only the owner and group:

```bash
stat -c '%U %G %n' notes.txt
```

Example output:

```text
developer developers notes.txt
```

Display numeric user and group IDs:

```bash
stat -c '%u %g %n' notes.txt
```

Linux internally identifies users and groups using numeric IDs called UIDs and GIDs.

# 🗁 Change the File Owner

Use `chown` followed by the new owner and filename.

```bash
sudo chown alice notes.txt
```

This changes the owner of `notes.txt` to `alice` while preserving its existing group ownership.

Verify the change:

```bash
ls -l notes.txt
```

You can change the owner of multiple files:

```bash
sudo chown alice notes.txt report.txt document.txt
```

You can also use wildcard patterns:

```bash
sudo chown alice *.txt
```

This changes the ownership of matching `.txt` files in the current directory.

# 🗁 Change the Group Owner

Use a colon followed by the group name.

```bash
sudo chown :developers notes.txt
```

This changes the group ownership to `developers` without changing the user owner.

Verify:

```bash
ls -l notes.txt
```

You can change the group ownership of multiple files:

```bash
sudo chown :developers notes.txt report.txt
```

The group must exist on the system.

# 🗁 Change Both Owner and Group

Specify the owner and group separated by a colon.

```bash
sudo chown alice:developers notes.txt
```

This sets:

* User owner: `alice`
* Group owner: `developers`

Verify:

```bash
ls -l notes.txt
```

Example:

```text
-rw-r--r-- 1 alice developers 1024 Nov 27 10:30 notes.txt
```

You can apply the same ownership to multiple files:

```bash
sudo chown alice:developers notes.txt report.txt
```

# 🗁 Change Ownership Using User and Group IDs

Linux users and groups have numeric identifiers.

Find a user's UID and primary GID:

```bash
id alice
```

Example output:

```text
uid=1001(alice) gid=1001(alice) groups=1001(alice),1002(developers)
```

Change ownership using numeric IDs:

```bash
sudo chown 1001:1002 notes.txt
```

Verify the numeric ownership:

```bash
stat -c '%u:%g %n' notes.txt
```

Numeric IDs are useful in scripts, containers, and environments where account names may differ but UID and GID values are known.

# 🗁 Change Ownership Recursively

Use the `-R` option to change ownership of a directory and its contents.

```bash
sudo chown -R alice:developers projects/
```

This changes the owner and group of:

* The `projects/` directory.
* Files inside `projects/`.
* Subdirectories inside `projects/`.
* All nested filesystem entries.

Verify recursively:

```bash
ls -lR projects/
```

For a more structured listing:

```bash
find projects/ -printf '%u:%g %p\n'
```

**Important:** Recursive ownership changes can affect a large number of files. Inspect the target path before running `chown -R`, particularly when using administrator privileges.

# 🗁 Change Only the Owner Recursively

To change only the user owner:

```bash
sudo chown -R alice projects/
```

The existing group ownership remains unchanged.

# 🗁 Change Only the Group Recursively

To change only the group:

```bash
sudo chown -R :developers projects/
```

The existing user ownership remains unchanged.

# 🗁 Understand the Reference Option

The `--reference` option copies ownership from an existing reference file instead of requiring an explicit owner and group.

Syntax:

```bash
chown --reference=REFERENCE_FILE TARGET_FILE
```

Example:

```bash
sudo chown --reference=template.conf application.conf
```

The ownership of `application.conf` becomes the same as the ownership of `template.conf`.

This is useful when multiple files should have consistent ownership.

# 🗁 Understand the Preserve-Root Option

When recursively changing ownership, symbolic links require special consideration.

The `--preserve-root` option prevents recursive ownership changes from operating on the root directory.

Example:

```bash
sudo chown -R --preserve-root alice:developers /some/directory
```

GNU `chown` normally protects `/` from recursive operations by default. The explicit option makes the intended protection clear in administrative scripts.

# 🗁 Understand Symbolic Link Ownership

A symbolic link points to another filesystem object.

By default, `chown` follows symbolic links and changes the ownership of their targets.

Example:

```bash
ln -s /home/developer/notes.txt notes-link
sudo chown alice notes-link
```

The ownership of `/home/developer/notes.txt` is changed.

To change the ownership of the symbolic link itself instead of its target, use `-h`:

```bash
sudo chown -h alice notes-link
```

Inspect the link and target:

```bash
ls -l notes-link
stat notes-link
stat -L notes-link
```

The `-L` option for `stat` follows the symbolic link and displays information about its target.

# 🗁 Understand chown and chmod Together

`chown` and `chmod` manage different aspects of filesystem access.

| Command | Responsibility |
|---|---|
| `chown` | Changes user and group ownership |
| `chmod` | Changes permission bits |

Example:

```bash
sudo chown alice:developers notes.txt
sudo chmod 640 notes.txt
```

The resulting configuration is:

```text
-rw-r----- 1 alice developers 1024 Nov 27 10:30 notes.txt
```

Interpretation:

* `alice` owns the file and can read and write it.
* Members of `developers` can read it.
* Other users have no permissions.

# 🗁 Understand chown with sudo

Ordinary users can generally change ownership only within restrictions imposed by the operating system. Changing a file's owner normally requires administrator privileges.

Example:

```bash
sudo chown alice:developers /var/www/html/index.html
```

Use `sudo` when the operation requires elevated privileges.

Changing group ownership without administrator privileges may be possible when the user owns the file and belongs to the requested group, subject to system restrictions.

# 🗁 Manage Web Application Ownership

Ownership management is common when deploying web applications.

For example, suppose an application is stored in:

```text
/var/www/myapp/
```

Inspect its current ownership:

```bash
ls -ld /var/www/myapp
ls -l /var/www/myapp
```

Change ownership to a deployment account:

```bash
sudo chown -R deploy:www-data /var/www/myapp
```

This assigns:

* User owner: `deploy`
* Group owner: `www-data`

Set appropriate directory and file permissions separately:

```bash
sudo find /var/www/myapp -type d -exec chmod 755 {} +
sudo find /var/www/myapp -type f -exec chmod 644 {} +
```

Application-specific writable directories may require different ownership or permissions. Configure those paths separately rather than making the entire application writable by the web server.

# 🗁 Understand Common chown Errors

**Operation not permitted**

Possible causes:

* You do not have sufficient privileges.
* The filesystem does not permit ownership changes.
* The target is on a restricted or special filesystem.
* A security mechanism prevents the operation.

Inspect the file:

```bash
ls -l filename
```

Check the filesystem:

```bash
findmnt -T filename
```

**Invalid user**

Example:

```text
chown: invalid user: 'unknownuser'
```

The specified user does not exist or cannot be resolved.

Check the account:

```bash
id unknownuser
```

List local account names:

```bash
cut -d: -f1 /etc/passwd
```

**Invalid group**

Example:

```text
chown: invalid group: 'unknowngroup'
```

Check whether the group exists:

```bash
getent group unknowngroup
```

List available groups:

```bash
getent group
```

**Ownership does not appear to change**

Inspect numeric ownership:

```bash
stat -c '%u:%g %n' filename
```

Inspect symbolic-link behavior:

```bash
ls -l filename
```

Remember that a symbolic link and its target are different filesystem objects.

# 🗁 Practical Exercises

Create a practice directory:

```bash
mkdir -p ~/chown-lab
cd ~/chown-lab
```

Create sample files:

```bash
touch notes.txt report.txt
mkdir documents
```

Inspect ownership:

```bash
ls -l
```

Check your current identity:

```bash
id
```

Change ownership to an existing account:

```bash
sudo chown username notes.txt
```

Replace `username` with an existing local account.

Change the group ownership:

```bash
sudo chown :groupname report.txt
```

Replace `groupname` with an existing group.

Change both owner and group:

```bash
sudo chown username:groupname documents/
```

Create nested content:

```bash
mkdir -p documents/projects
touch documents/projects/app.txt
```

Change ownership recursively:

```bash
sudo chown -R username:groupname documents/
```

Verify the result:

```bash
find documents/ -printf '%u:%g %p\n'
```

Inspect detailed metadata:

```bash
stat documents/projects/app.txt
```

# 🗁 Knowledge Check

1. What does `chown` stand for?
2. What is the difference between user ownership and group ownership?
3. Which command changes only the group ownership of a file?
4. How do you change both the owner and group simultaneously?
5. What does the `-R` option do?
6. What is the purpose of `--reference`?
7. What is the difference between `chown` and `chown -h` when operating on symbolic links?
8. Which command displays numeric user and group IDs?
9. Why is recursive ownership modification potentially dangerous?
10. Why are `chown` and `chmod` separate commands?

# 🗁 Key Takeaways

* `chown` changes the user owner and group owner of filesystem objects.
* Use `chown owner file` to change the user owner.
* Use `chown :group file` to change the group owner.
* Use `chown owner:group file` to change both.
* Use `chown -R` for recursive ownership changes.
* Use `chown -h` to operate on symbolic links themselves rather than following them.
* Use `--reference` to copy ownership from another file.
* Use `ls -l`, `stat`, and `id` to inspect ownership information.
* `chown` manages ownership, while `chmod` manages permission bits.
* Apply ownership changes carefully and follow the principle of least privilege.
