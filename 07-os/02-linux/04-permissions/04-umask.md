# umask — Default File and Directory Permissions

The `umask` command controls the default permission restrictions applied when new files and directories are created in Linux.

The term **umask** stands for *user file-creation mode mask*.

Linux uses default creation permissions for new filesystem objects. The umask removes selected permission bits from those defaults, preventing newly created files and directories from receiving permissions that should not be granted automatically.

Understanding `umask` is important for:

* Linux user and group security.
* Managing default file permissions.
* Configuring shared directories.
* Securing application files.
* Understanding permission behavior in shell scripts.
* Managing multi-user environments.

# 🗁 Understand Default Permissions

Linux uses different initial permission modes for regular files and directories.

| Object | Initial permissions | Numeric mode |
|---|---|---|
| Regular file | `rw-rw-rw-` | `666` |
| Directory | `rwxrwxrwx` | `777` |

These are maximum requested creation modes, not necessarily the final permissions.

The umask removes permission bits from these initial modes.

For example, with a umask of `022`:

**Regular file:**

```text
Initial mode: 666
Umask:        022
Final mode:   644
```

Result:

```text
-rw-r--r--
```

**Directory:**

```text
Initial mode: 777
Umask:        022
Final mode:   755
```

Result:

```text
drwxr-xr-x
```

# 🗁 Understand umask Syntax

The general syntax is:

```bash
umask [OPTIONS] [MASK]
```

Display the current umask:

```bash
umask
```

Display it in symbolic form:

```bash
umask -S
```

Set a new umask:

```bash
umask 022
```

The setting applies to subsequently created filesystem objects by the current shell and its child processes.

# 🗁 Display the Current umask

Run:

```bash
umask
```

Example output:

```text
0022
```

This means the current umask is `022`.

The leading zero represents the special permission-bit position in the traditional four-digit representation. It does not mean that the system is using a different three-digit mask.

Display the symbolic representation:

```bash
umask -S
```

Example:

```text
u=rwx,g=rx,o=rx
```

This represents the permissions that are not masked out.

# 🗁 Understand How umask Works

The umask removes permissions from the mode requested by an application.

For ordinary permission bits, the calculation can be expressed as:

```text
Final permissions = Requested permissions & ~umask
```

Here:

* `&` is bitwise AND.
* `~` is bitwise NOT.
* The umask identifies permission bits that must be removed.

Consider:

```text
Requested mode:  666
Umask:           022
Final mode:      644
```

The group-write and other-write bits are removed.

For directories:

```text
Requested mode:  777
Umask:           022
Final mode:      755
```

The same write restrictions are applied.

**Important:** This is a bitwise permission calculation, not ordinary decimal subtraction. Do not assume that subtracting the numeric umask from the requested mode always produces the correct result.

# 🗁 Understand Common umask Values

Several umask values are commonly used in Linux environments.

| Umask | Regular file | Directory | Typical use |
|---|---|---|---|
| `000` | `666` | `777` | No permission restrictions |
| `002` | `664` | `775` | Collaborative environments |
| `007` | `660` | `770` | Owner and group access |
| `022` | `644` | `755` | Common general-purpose default |
| `027` | `640` | `750` | Restrict access for others |
| `077` | `600` | `700` | Private user files |

These values assume the application requests the conventional maximum modes of `666` for files and `777` for directories.

# 🗁 Set umask Temporarily

You can change the umask for the current shell session.

Example:

```bash
umask 027
```

Verify:

```bash
umask
```

Create a file:

```bash
touch private.txt
```

Inspect its permissions:

```bash
ls -l private.txt
```

Expected permissions:

```text
-rw-r-----
```

Create a directory:

```bash
mkdir private-dir
```

Inspect:

```bash
ls -ld private-dir
```

Expected permissions:

```text
drwxr-x---
```

The setting affects future object creation. It does not modify permissions of existing files or directories.

# 🗁 Set umask Symbolically

You can also use symbolic notation:

```bash
umask u=rwx,g=rx,o=
```

This configures the mask so that the owner retains all permissions, the group retains read and execute permissions, and others receive no permissions.

Check the result:

```bash
umask
umask -S
```

Symbolic notation can make the intended permission policy easier to understand.

# 🗁 Understand File and Directory Differences

Regular files and directories have different default creation modes.

A regular file generally starts with a requested mode of `666`:

```text
rw-rw-rw-
```

A directory generally starts with a requested mode of `777`:

```text
rwxrwxrwx
```

This difference exists because directory execution permission is necessary for traversing and accessing entries inside the directory.

For example, with:

```bash
umask 022
```

A newly created regular file normally receives:

```text
644
```

A newly created directory normally receives:

```text
755
```

# 🗁 Understand umask and Existing Permissions

Changing the umask does not update existing filesystem objects.

Example:

```bash
touch existing.txt
chmod 600 existing.txt
umask 022
```

The file remains:

```text
-rw-------
```

Even after changing the umask, the existing file keeps its permission mode.

The umask only influences the permissions requested when new objects are created.

# 🗁 Configure umask for a Shell Session

To configure a temporary session:

```bash
umask 027
```

To apply it to commands executed in the same shell:

```bash
umask 027
mkdir secure-project
touch secure-project/config.txt
```

Child processes inherit the shell's umask when they are started.

A child process can also change its own umask without changing the parent shell's setting.

# 🗁 Configure umask Permanently for a User

To configure the default umask for future interactive Bash sessions, add the setting to an appropriate shell startup file.

For example, edit:

```bash
nano ~/.bashrc
```

Add:

```bash
umask 027
```

Reload the configuration:

```bash
source ~/.bashrc
```

Verify:

```bash
umask
```

For login shells, `~/.profile` or another appropriate login startup file may also be involved.

The exact startup file depends on the shell, distribution, and session type.

# 🗁 Configure a System-Wide umask

Linux distributions can define system-wide default umask policies.

On Ubuntu and other systemd-based distributions, relevant configuration locations may include:

```text
/etc/login.defs
/etc/profile
/etc/profile.d/
/etc/bash.bashrc
```

The applicable file depends on how the user session or service is started.

For example, a system-wide shell configuration may contain:

```bash
umask 027
```

Be aware that shell startup configuration does not automatically configure every process on the system. Services, scheduled tasks, desktop sessions, and applications may obtain their umask from different sources.

Inspect the actual umask of a running process when necessary.

# 🗁 Understand umask in systemd Services

Systemd services can define their own umask independently of an interactive shell.

A service unit can include:

```ini
[Service]
UMask=0027
```

Example:

```ini
[Unit]
Description=Example Application

[Service]
ExecStart=/usr/local/bin/example-app
User=appuser
Group=appgroup
UMask=0027

[Install]
WantedBy=multi-user.target
```

After changing the service configuration:

```bash
sudo systemctl daemon-reload
sudo systemctl restart example-app
```

This applies the configured umask to the service process and its subsequently created child processes, unless they change it themselves.

Inspect the service configuration:

```bash
systemctl cat example-app
```

# 🗁 Understand umask in Shared Directories

Shared directories often require group collaboration.

Suppose users belong to a group named `developers`.

Create a shared directory:

```bash
sudo mkdir /srv/projects
sudo chown root:developers /srv/projects
sudo chmod 2775 /srv/projects
```

The leading `2` enables the setgid bit on the directory.

This helps newly created entries inherit the directory's group ownership.

Set a collaborative umask:

```bash
umask 002
```

New regular files normally receive:

```text
664
```

New directories normally receive:

```text
775
```

This arrangement allows group members to collaborate more easily.

The actual ability to access an object still depends on its ownership, permissions, ACLs, and the application's requested creation mode.

# 🗁 Understand umask and setgid

The setgid bit on a directory influences group ownership inheritance.

Example:

```bash
sudo chmod 2775 /srv/projects
```

Inspect:

```bash
ls -ld /srv/projects
```

Example:

```text
drwxrwsr-x  root developers  /srv/projects
```

The `s` in the group execute position indicates the setgid bit.

When a user creates a file inside this directory, the new file normally inherits the directory's group.

This behavior is separate from the umask:

* setgid helps determine group ownership inheritance.
* umask restricts the permissions requested during creation.

Both mechanisms can be used together.

# 🗁 Understand umask and ACLs

Access Control Lists provide more granular permission management than traditional owner, group, and other permission bits.

A directory can have a default ACL that influences permissions inherited by newly created objects.

Inspect ACLs:

```bash
getfacl /srv/projects
```

A default ACL may look like:

```text
default:user::rwx
default:group::rwx
default:group:developers:rwx
default:mask::rwx
default:other::---
```

When an object is created, its requested permissions and the directory's default ACL are combined according to ACL creation rules.

The umask can affect the permissions requested by an application and therefore influence the resulting ACL permissions.

For environments using default ACLs, inspect the actual result with:

```bash
getfacl new-file.txt
```

Do not assume that the traditional three-digit umask calculation alone describes every permission outcome when ACLs are involved.

# 🗁 Understand umask and Security

The umask is an important part of Linux access control.

Consider a sensitive configuration file:

```bash
umask 077
touch database.conf
```

Expected permissions:

```text
-rw-------
```

Only the owning user receives read and write permissions.

For a private directory:

```bash
mkdir database-backups
```

Expected permissions:

```text
drwx------
```

This is useful for:

* Credentials.
* Private configuration files.
* Application secrets.
* User-specific backups.
* Temporary sensitive data.

However, umask is not a complete security boundary. Applications may request restrictive permissions themselves, change permissions afterward, or use ACLs.

Always verify the resulting permissions of sensitive files.

# 🗁 Troubleshoot umask

**Unexpected file permissions**

Check the current mask:

```bash
umask
```

Inspect the resulting file:

```bash
stat -c '%a %A %n' filename
```

Remember that the application may request permissions more restrictive than the conventional defaults.

**umask changes are not persistent**

A command such as:

```bash
umask 027
```

changes only the current shell's setting and inherited child-process behavior.

Add the configuration to an appropriate startup file if it must apply to future sessions.

**Files have different permissions from expected values**

Possible causes:

* The application requested a different creation mode.
* The process uses a different umask.
* A default ACL is configured.
* The application changed permissions after creation.
* A service uses its own systemd `UMask` setting.

Inspect the process environment and file metadata rather than assuming every process uses the interactive shell's mask.

**Check a running process's umask**

On Linux, the process status information exposes its umask:

```bash
grep '^Umask:' /proc/PID/status
```

Replace `PID` with the actual process ID.

For example:

```bash
pgrep -a nginx
```

Then inspect the appropriate process:

```bash
grep '^Umask:' /proc/1234/status
```

The displayed value is commonly represented in four-digit octal notation.

# 🗁 Practical Exercises

Create a practice directory:

```bash
mkdir -p ~/umask-lab
cd ~/umask-lab
```

Inspect the current mask:

```bash
umask
```

Set a restrictive mask:

```bash
umask 077
```

Create a file and directory:

```bash
touch private.txt
mkdir private-dir
```

Inspect their permissions:

```bash
ls -l
```

Use `stat` for numeric permissions:

```bash
stat -c '%a %n' private.txt private-dir
```

Expected output:

```text
600 private.txt
700 private-dir
```

Change the mask:

```bash
umask 022
```

Create additional objects:

```bash
touch public-readable.txt
mkdir public-readable-dir
```

Inspect:

```bash
stat -c '%a %n' public-readable.txt public-readable-dir
```

Expected output:

```text
644 public-readable.txt
755 public-readable-dir
```

Try a collaborative configuration:

```bash
umask 002
touch shared-file.txt
mkdir shared-directory
```

Inspect:

```bash
stat -c '%a %n' shared-file.txt shared-directory
```

Expected output:

```text
664 shared-file.txt
775 shared-directory
```

Finally, display symbolic permissions for your current mask:

```bash
umask -S
```

# 🗁 Knowledge Check

1. What does `umask` control?
2. What are the conventional initial permission modes for regular files and directories?
3. What permissions normally result from a umask of `022`?
4. What permissions normally result from a umask of `077`?
5. Why does a regular file usually not receive execute permission by default?
6. Does changing umask modify existing files?
7. What is the difference between a temporary shell umask and a systemd service umask?
8. How can you display umask in symbolic notation?
9. How does the setgid bit on a directory differ from umask?
10. How can default ACLs influence permissions of newly created files?

# 🗁 Key Takeaways

* `umask` controls which permission bits are removed from requested creation modes.
* Regular files conventionally request `666`, while directories conventionally request `777`.
* A umask of `022` normally produces file permissions of `644` and directory permissions of `755`.
* A umask of `077` normally produces file permissions of `600` and directory permissions of `700`.
* Use `umask` to inspect or change the current shell's mask.
* Use `umask -S` to display the symbolic representation.
* A shell's umask is inherited by child processes when they start.
* Changing umask does not modify existing filesystem objects.
* Systemd services can define their own umask with `UMask=`.
* Default ACLs and application-specific creation modes can affect the final permissions.
* A restrictive umask helps reduce unintended access to newly created files and directories.
