# Linux Permission Denied

Linux uses a permission and ownership model to control access to files, directories, devices, and system resources. A `Permission denied` error occurs when the current user or process does not have the required permissions to perform an operation.

This guide explains how to diagnose and resolve Linux permission problems involving file ownership, directory access, executable files, scripts, SSH keys, shared directories, and application processes.

# 🗁 Common Permission Errors

Typical messages include:

```text
Permission denied
-bash: ./script.sh: Permission denied
mkdir: cannot create directory: Permission denied
cp: cannot create regular file: Permission denied
rm: cannot remove 'file.txt': Permission denied
bash: /etc/example.conf: Permission denied
ssh: Permission denied (publickey)
```

These errors can originate from different permission layers. Identify the affected resource and operation before changing permissions.

# 🗁 Linux Permission Fundamentals

Linux permissions are assigned to three categories:

| Category | Description |
|---|---|
| User (u) | Owner of the file or directory |
| Group (g) | Group associated with the file or directory |
| Others (o) | All other users |

Each category can have three basic permissions:

| Permission | Symbol | Numeric value | Meaning |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents or list directory entries |
| Write | `w` | 2 | Modify a file or directory entries |
| Execute | `x` | 1 | Execute a file or traverse a directory |

For example:

```bash
-rwxr-xr--
```

This represents:

* Owner: read, write, execute (`rwx`)
* Group: read, execute (`r-x`)
* Others: read only (`r--`)

# 🗁 Understanding File and Directory Permissions

File and directory permissions behave differently.

| Permission | Regular file | Directory |
|---|---|---|
| Read (`r`) | Read file contents | List directory entries |
| Write (`w`) | Modify file contents | Create, delete, or rename entries, subject to other restrictions |
| Execute (`x`) | Execute the file if its format permits | Traverse or access entries by name |

A user generally needs execute permission on every parent directory in a path to access a file inside it.

For example:

```text
/home/alex/projects/app/config.json
```

The user needs directory traversal permission on:

```text
/home
/home/alex
/home/alex/projects
/home/alex/projects/app
```

The file itself must also grant the required access.

# 🗁 Inspecting Current Permissions

Use `ls -l` to inspect file permissions and ownership:

```bash
ls -l file.txt
```

Example:

```text
-rw-r----- 1 alice developers 2048 Dec 05 09:30 file.txt
```

Inspect directory permissions:

```bash
ls -ld /home/alex
```

Display numeric permission values:

```bash
stat -c '%A %a %U:%G %n' file.txt
```

Example:

```text
-rw-r----- 640 alice:developers file.txt
```

Inspect ownership and permission information for a complete path:

```bash
namei -l /home/alex/projects/app/config.json
```

This is especially useful when a parent directory prevents access.

# 🗁 Diagnosing Permission Denied Errors

Start with the exact command that failed and identify the user running it.

```bash
whoami
id
groups
pwd
```

Inspect the target:

```bash
ls -l /path/to/file
stat /path/to/file
namei -l /path/to/file
```

Check whether the filesystem is mounted read-only:

```bash
findmnt -T /path/to/file
```

Check access as the current user:

```bash
test -r /path/to/file && echo "Readable" || echo "Not readable"
test -w /path/to/file && echo "Writable" || echo "Not writable"
test -x /path/to/file && echo "Executable or traversable" || echo "Not executable or traversable"
```

These checks help isolate the problem before modifying permissions.

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Permission denied error"] --> B["Identify the user and failed operation"]
    B --> C["Inspect file and directory permissions"]
    C --> D["Check ownership and group membership"]
    D --> E["Check parent directory traversal"]
    E --> F["Check ACLs and filesystem mount options"]
    F --> G{"Root cause identified?"}
    G -->|No| H["Inspect security policy and application context"]
    H --> F
    G -->|Yes| I["Apply the smallest required correction"]
    I --> J["Retry the original operation"]
    J --> K{"Operation successful?"}
    K -->|No| C
    K -->|Yes| L["Verify permissions and document the fix"]
```

# 🗁 Fixing Incorrect File Permissions

Use `chmod` to change file permissions.

Grant the owner read and write access:

```bash
chmod u+rw file.txt
```

Grant the group read access:

```bash
chmod g+r file.txt
```

Remove write permission from others:

```bash
chmod o-w file.txt
```

Set an exact permission:

```bash
chmod 640 file.txt
```

The numeric permission `640` means:

* Owner: read and write (`6`)
* Group: read (`4`)
* Others: no permissions (`0`)

For a private configuration file:

```bash
chmod 600 config.conf
```

For an executable script:

```bash
chmod 750 deploy.sh
```

Use permissions appropriate to the intended operation rather than granting unrestricted access.

# 🗁 Fixing Directory Permissions

A directory needs execute permission for users to traverse it.

Grant the owner access to list and traverse a directory:

```bash
chmod u+rx /path/to/directory
```

Allow the owner to create and remove entries:

```bash
chmod u+rwx /path/to/directory
```

Grant group members read and traversal access:

```bash
chmod g+rx /path/to/directory
```

Inspect the complete path if access still fails:

```bash
namei -l /path/to/directory/file.txt
```

Do not recursively change permissions across system directories without understanding their existing permission requirements.

# 🗁 Fixing Incorrect File Ownership

A file may be inaccessible because it belongs to another user or group.

Inspect ownership:

```bash
ls -l file.txt
stat -c '%U:%G %n' file.txt
```

Change the file owner:

```bash
sudo chown alice file.txt
```

Change both owner and group:

```bash
sudo chown alice:developers file.txt
```

Change only the group:

```bash
sudo chgrp developers file.txt
```

Apply ownership changes to a specific directory tree when necessary:

```bash
sudo chown -R alice:developers /srv/application
```

Before using `-R`, verify the target path and understand which files should belong to the application user. Recursive ownership changes can break system services and package-managed files.

# 🗁 Using sudo Correctly

Some administrative operations require elevated privileges.

For example:

```bash
mkdir /opt/myapp
```

If the operation requires administrative access, use:

```bash
sudo mkdir /opt/myapp
```

Likewise:

```bash
sudoedit /etc/example.conf
```

Use `sudo` only when the operation genuinely requires administrative privileges.

Avoid running an entire application or development environment as root merely to bypass a permission error.

Check whether the current user has sudo access:

```bash
sudo -l
```

If the user is not authorized, an administrator must grant the appropriate access through the system's sudo policy.

# 🗁 Fixing Script Execution Permission

A script may exist but fail to execute:

```text
-bash: ./script.sh: Permission denied
```

Inspect its permissions:

```bash
ls -l script.sh
```

If the execute bit is missing, grant it to the owner:

```bash
chmod u+x script.sh
```

Run the script:

```bash
./script.sh
```

Alternatively, invoke the interpreter directly:

```bash
bash script.sh
```

This does not require the script's executable bit, but the user still needs permission to read the script and traverse its parent directories.

Check the script's interpreter declaration:

```bash
head -n 1 script.sh
```

Example:

```bash
#!/usr/bin/env bash
```

If the script still cannot execute, investigate:

* Incorrect interpreter path.
* Missing interpreter.
* Windows-style line endings.
* A filesystem mounted with `noexec`.
* Security restrictions imposed by the operating system.

Inspect mount options:

```bash
findmnt -T "$(realpath script.sh)"
```

If the mount includes `noexec`, executable files cannot be launched directly from that filesystem. Use an appropriate executable location or review the mount policy with the system administrator.

# 🗁 Fixing Permission Problems with SSH Keys

SSH may reject a private key if its permissions are too open.

Typical error:

```text
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions 0644 for 'id_ed25519' are too open.
```

Set restrictive permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/config
```

Check ownership:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/
```

If the files belong to the wrong user:

```bash
sudo chown -R "$USER":"$(id -gn)" ~/.ssh
```

Test the connection with verbose diagnostics:

```bash
ssh -v user@server
```

For additional troubleshooting, inspect the SSH server logs and verify that the corresponding public key is installed in the remote account's `authorized_keys` file.

# 🗁 Fixing Shared Directory Permissions

Shared directories often require multiple users to create and modify files.

A common approach is to use a dedicated group.

Create a group:

```bash
sudo groupadd developers
```

Add users to the group:

```bash
sudo usermod -aG developers alice
sudo usermod -aG developers bob
```

Assign the directory to the group:

```bash
sudo chown root:developers /srv/shared
```

Set group permissions and the setgid bit:

```bash
sudo chmod 2770 /srv/shared
```

The setgid bit causes new entries created inside the directory to inherit the directory's group in typical Linux filesystem configurations.

Users may need to log out and log back in before their new group membership is reflected in their sessions.

Verify membership:

```bash
id alice
id bob
```

# 🗁 Understanding Special Permission Bits

Linux supports three additional permission bits.

| Permission | Numeric value | Purpose |
|---|---:|---|
| setuid | 4 | Runs an executable with the file owner's effective user ID, subject to filesystem and security restrictions |
| setgid | 2 | Runs an executable with the file's group ID; on directories, supports group inheritance |
| sticky bit | 1 | Restricts deletion or renaming of directory entries to the file owner, directory owner, or a privileged process |

Examples:

Set the setgid bit on a shared directory:

```bash
chmod 2770 /srv/shared
```

Set the sticky bit on a shared temporary directory:

```bash
chmod 1777 /srv/shared-temp
```

Inspect special permission bits:

```bash
ls -ld /srv/shared
```

The sticky bit is commonly used on `/tmp`:

```text
drwxrwxrwt
```

Do not set setuid or setgid indiscriminately. Incorrect use can create security vulnerabilities.

# 🗁 Troubleshooting Access Control Lists (ACLs)

Traditional Unix permissions may not explain an access problem when Access Control Lists (ACLs) are configured.

Inspect ACLs:

```bash
getfacl file.txt
```

Example:

```text
# file: file.txt
# owner: alice
# group: developers
user::rw-
user:bob:r--
group::r--
mask::r--
other::---
```

Grant a user read access:

```bash
sudo setfacl -m u:bob:r file.txt
```

Grant a group read and write access:

```bash
sudo setfacl -m g:developers:rw file.txt
```

Grant directory access with default ACLs:

```bash
sudo setfacl -m g:developers:rwx /srv/shared
sudo setfacl -d -m g:developers:rwx /srv/shared
```

Default ACLs apply to newly created entries under the directory, subject to the creating process's requested permissions and ACL mask.

Remove a specific ACL entry:

```bash
sudo setfacl -x u:bob file.txt
```

Remove all extended ACL entries:

```bash
sudo setfacl -b file.txt
```

Use ACL removal carefully because it can eliminate intentional access rules.

# 🗁 Checking ACL Masks

The ACL mask limits the effective permissions of named users, named groups, and the owning group.

For example:

```text
user:bob:rwx
mask::r--
```

Although the ACL entry requests `rwx`, the effective permission is read-only.

Inspect the effective permissions:

```bash
getfacl file.txt
```

Look for comments such as:

```text
#effective:r--
```

Adjust the mask if the intended access requires it:

```bash
setfacl -m m:rwx file.txt
```

Changing the mask can affect several ACL entries. Review the complete ACL before modifying it.

# 🗁 Troubleshooting SELinux Permission Denied Errors

On SELinux-enabled distributions, traditional Unix permissions may appear correct while access is still blocked by SELinux policy.

Check SELinux status:

```bash
getenforce
sestatus
```

Inspect file security contexts:

```bash
ls -Z /var/www/html
```

Inspect recent access denials:

```bash
sudo ausearch -m AVC -ts recent
```

Review SELinux-related messages:

```bash
sudo journalctl -b | grep -i 'avc: denied'
```

A common problem occurs when files are placed in a directory with an incorrect SELinux context.

Restore the expected context:

```bash
sudo restorecon -Rv /var/www/html
```

For a custom persistent path, define the appropriate file context with `semanage` when necessary:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/myapp(/.*)?'
sudo restorecon -Rv /srv/myapp
```

The correct SELinux type depends on the service and the required access. Verify the intended policy before applying a context.

Do not disable SELinux or set it to permissive mode as a permanent workaround for an unexplained denial. Investigate the audit records and correct the policy or file context.

# 🗁 Troubleshooting AppArmor Denials

Ubuntu and other distributions may use AppArmor to restrict application access.

Check AppArmor status:

```bash
sudo aa-status
```

Inspect kernel messages:

```bash
sudo journalctl -k | grep -i apparmor
```

Look for denial messages similar to:

```text
apparmor="DENIED"
operation="open"
profile="/usr/sbin/example"
```

Identify the affected application profile and the denied operation.

Review the profile:

```bash
sudo less /etc/apparmor.d/usr.sbin.example
```

If the profile needs an approved access rule, update it according to the application's security requirements and reload it:

```bash
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.example
```

Use the actual profile path for the affected application. Do not disable AppArmor globally to resolve an isolated access problem.

# 🗁 Checking Filesystem Mount Options

A filesystem may impose restrictions independent of file permissions.

Inspect the mount containing the affected path:

```bash
findmnt -T /path/to/file
```

Check the mount options:

```bash
mount | grep '/path/to'
```

Common options include:

| Option | Effect |
|---|---|
| `ro` | Mounts the filesystem read-only |
| `rw` | Mounts the filesystem read-write |
| `noexec` | Prevents direct execution of binaries from the mount |
| `nosuid` | Ignores setuid and setgid bits |
| `nodev` | Prevents interpretation of device files on the mount |

A read-only mount can prevent modifications even when the file's permission bits allow writing.

Do not remount a filesystem read-write until the reason for the read-only state is understood. Filesystem errors may have caused the system to protect the data.

# 🗁 Troubleshooting Permission Problems in Services

An application may work when launched manually but fail when started by systemd.

This often happens because system services run under a dedicated account with different permissions and environment variables.

Inspect the service configuration:

```bash
systemctl cat example.service
```

Check the configured service user:

```bash
systemctl show example.service -p User -p Group
```

Inspect the service status:

```bash
sudo systemctl status example.service
```

Review service logs:

```bash
sudo journalctl -u example.service -b
```

Check the application directory:

```bash
namei -l /srv/application/config.json
```

If the service runs as `appuser`, verify that this account can access the required files:

```bash
sudo -u appuser test -r /srv/application/config.json
sudo -u appuser test -w /srv/application/logs
```

Correct ownership or group access only where required.

For example:

```bash
sudo chown -R appuser:appgroup /srv/application/data
```

Do not change the ownership of the entire application installation unless the deployment design requires it. Executables, configuration files, secrets, and writable data directories may need different ownership and permission policies.

# 🗁 Troubleshooting Permission Problems in Docker

Docker containers introduce additional permission boundaries between host users and container users.

Inspect the container's configured user:

```bash
docker inspect --format '{{.Config.User}}' container_name
```

Check the process identity inside the container:

```bash
docker exec container_name id
```

Inspect a bind-mounted directory on the host:

```bash
ls -ld /host/data
```

Inspect the same directory inside the container:

```bash
docker exec container_name ls -ld /container/data
```

Common causes include:

* Host directory ownership does not match the container process UID or GID.
* The container runs as a non-root user.
* A bind mount is read-only.
* SELinux labels prevent container access.
* User namespace remapping changes the effective host identity.

For a read-only bind mount, inspect the container configuration and volume options.

For SELinux-enabled hosts, a bind mount may require an appropriate label option, such as `:Z` for a private container label or `:z` for a shared label, depending on the intended sharing model.

Example:

```bash
docker run --rm \
  -v /host/data:/container/data:Z \
  example-image
```

Use SELinux relabeling only when appropriate for the host's security policy. Do not solve container access issues by making all host directories world-writable.

# 🗁 Understanding umask

The `umask` determines which permission bits are removed when new files and directories are created.

Inspect the current umask:

```bash
umask
```

Example:

```text
0022
```

Typical default creation modes are:

* Files: `666`
* Directories: `777`

The resulting permissions are calculated by removing the bits specified by the umask.

For example, a umask of `022` normally produces:

```text
Files:       644
Directories: 755
```

A more restrictive umask:

```bash
umask 027
```

Normally produces:

```text
Files:       640
Directories: 750
```

The application can request more restrictive permissions, so the umask does not guarantee an exact result for every file.

For a persistent user-level setting, configure the appropriate shell or session initialization file. For services, inspect the systemd `UMask=` setting when applicable.

# 🗁 Common Permission Troubleshooting Commands

| Command | Purpose |
|---|---|
| `whoami` | Display the current username |
| `id` | Display UID, GID, and group membership |
| `groups` | Display current group memberships |
| `ls -l` | Inspect file permissions and ownership |
| `ls -ld` | Inspect directory permissions |
| `stat` | Display detailed file metadata |
| `namei -l` | Inspect permissions along a complete path |
| `chmod` | Change permission bits |
| `chown` | Change file ownership |
| `chgrp` | Change group ownership |
| `getfacl` | Inspect ACL entries |
| `setfacl` | Modify ACL entries |
| `findmnt` | Inspect filesystem mount information |
| `getenforce` | Display SELinux enforcement mode |
| `ausearch` | Search audit records |
| `aa-status` | Inspect AppArmor status |
| `sudo -u` | Run a command as another user |
| `umask` | Inspect or change the permission mask |

# 🗁 Common Mistakes and Unsafe Fixes

Avoid these approaches:

**Using `chmod 777` everywhere**

```bash
chmod -R 777 /path/to/application
```

This grants every local user read, write, and execute access throughout the directory tree. It can expose secrets, permit unauthorized modifications, and create security vulnerabilities.

**Changing ownership of the entire system**

```bash
sudo chown -R "$USER":"$USER" /
```

Never run this command. It can destroy system ownership requirements and make the operating system unusable.

**Running every application with sudo**

Running development tools, web applications, or scripts as root can create root-owned files and expand the consequences of application vulnerabilities.

**Ignoring parent directory permissions**

Changing the target file's permissions will not solve a missing execute permission on a parent directory.

**Ignoring ACLs and security policies**

A correct-looking `ls -l` result does not prove that ACLs, SELinux, AppArmor, or mount options permit the operation.

**Using recursive changes without reviewing the target**

Before using `chmod -R` or `chown -R`, verify the exact path and understand the impact on its contents.

# 🗁 Safe Permission Repair Checklist

Use this checklist when resolving an access problem:

* [ ] Identify the command and exact resource that failed.
* [ ] Identify the user and process performing the operation.
* [ ] Inspect the file's owner, group, and permission bits.
* [ ] Inspect all parent directory permissions.
* [ ] Verify group membership.
* [ ] Check ACL entries and effective permissions.
* [ ] Check SELinux or AppArmor denials where applicable.
* [ ] Inspect filesystem mount options.
* [ ] Apply the smallest required permission or ownership change.
* [ ] Retry the original operation.
* [ ] Verify that unrelated users and processes have not gained unnecessary access.
* [ ] Record the root cause and corrective action.

# 🗁 Practical Example: Repairing a Web Application Directory

Assume an application is stored in:

```text
/var/www/myapp
```

The application service runs as:

```text
www-data
```

The application cannot write to its upload directory.

Inspect the directory:

```bash
ls -ld /var/www/myapp/uploads
```

Inspect its ownership:

```bash
stat -c '%U:%G %a %n' /var/www/myapp/uploads
```

Check parent directory permissions:

```bash
namei -l /var/www/myapp/uploads
```

Check the service account's access:

```bash
sudo -u www-data test -w /var/www/myapp/uploads
echo $?
```

An exit status of `0` means the directory is writable; a nonzero result means the test failed.

If the upload directory is intended to be managed by the web application, assign ownership to the service account:

```bash
sudo chown www-data:www-data /var/www/myapp/uploads
sudo chmod 750 /var/www/myapp/uploads
```

Test access again:

```bash
sudo -u www-data test -w /var/www/myapp/uploads && echo "Writable"
```

Verify the application behavior and review its logs:

```bash
sudo journalctl -u apache2 -b
```

For Nginx with PHP-FPM, inspect the relevant Nginx and PHP-FPM service logs instead.

This example assumes the application is designed to have exclusive write access to that directory. Other deployment models may use a dedicated application group or ACLs.

# 🗁 Final Verification

After correcting the permission issue, verify the final state:

```bash
ls -ld /path/to/directory
ls -l /path/to/file
stat /path/to/file
getfacl /path/to/file
```

Test access as the intended user:

```bash
sudo -u application-user test -r /path/to/file
sudo -u application-user test -w /path/to/directory
```

Retry the original command or restart the affected service if necessary:

```bash
sudo systemctl restart example.service
sudo systemctl status example.service
```

Confirm that:

* The intended user can perform the required operation.
* Other users have not received unnecessary access.
* Service functionality has been restored.
* Security policies remain enabled.
* Ownership and permissions are consistent with the application design.

# 🗁 Root Cause Documentation

Record the incident for future troubleshooting.

| Field | Example |
|---|---|
| Issue | Application cannot write uploaded files |
| Affected path | `/var/www/myapp/uploads` |
| Running user | `www-data` |
| Root cause | Upload directory owned by an incorrect user |
| Corrective action | Corrected directory ownership and permissions |
| Verification | Write test succeeded as `www-data` |
| Status | Resolved |

Accurate root cause documentation helps prevent repeated permission errors and makes future system maintenance more predictable.
