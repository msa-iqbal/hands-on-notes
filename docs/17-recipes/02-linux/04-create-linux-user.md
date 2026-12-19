# Create and Manage Linux User Accounts

Linux is a multi-user operating system. It allows multiple users and services to access the same system while maintaining separate identities, permissions, and resource access.

Each Linux user has a unique user ID (UID), a primary group, and a set of permissions that determine which files, directories, and system resources they can access.

User and group management is an essential system administration task. It helps administrators control access, separate responsibilities, manage service accounts, and improve system security.

This recipe explains how to create, configure, inspect, modify, disable, and remove Linux user accounts and groups.

# 🗁 Objectives

After completing this recipe, you should be able to:

* Understand Linux users, groups, UIDs, and GIDs.
* Understand important account-management files.
* Create normal and system users.
* Create and manage Linux groups.
* Configure passwords and account expiration.
* Add users to supplementary groups.
* Modify user account properties.
* Configure file ownership and permissions.
* Lock, unlock, and remove user accounts.
* Apply user-management security best practices.

# 🗁 Prerequisites

* A Linux distribution such as Ubuntu, Debian, Fedora, or another systemd-based distribution.
* An account with `sudo` privileges.
* Basic knowledge of Linux commands and file permissions.

Check the current user:

```bash
whoami
```

Check the current user's identity and group memberships:

```bash
id
```

Check the operating system:

```bash
cat /etc/os-release
```

# 🗁 Understand Linux Users and Groups

Linux uses user and group identities to control access to system resources.

Every process runs with a user identity and one or more group identities. The kernel uses these identities when enforcing traditional filesystem permissions and other access controls.

There are several common account categories.

| Account type | Purpose |
|---|---|
| Root account | Superuser account with UID 0 |
| Regular user | Human account used for interactive login |
| System user | Account used by services and system processes |
| Service account | Dedicated identity for an application or background service |

# 🗁 User ID (UID)

A UID is a numeric identifier assigned to a Linux user.

Display the current user's UID:

```bash
id -u
```

Display a specific user's UID:

```bash
id -u username
```

Display detailed user and group identity information:

```bash
id username
```

Example:

```text
uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo)
```

This output indicates:

* Username: `alice`
* UID: `1001`
* Primary GID: `1001`
* Supplementary group: `sudo`

The root account always has UID `0`.

Regular and system UID allocation ranges vary by distribution and configuration. Do not assume that every distribution uses the same numeric ranges.

# 🗁 Group ID (GID)

A GID is a numeric identifier assigned to a Linux group.

Display the current user's primary GID:

```bash
id -g
```

Display a specific group's GID:

```bash
getent group groupname
```

Display all groups associated with the current user:

```bash
groups
```

Display groups associated with another user:

```bash
groups username
```

# 🗁 Primary and Supplementary Groups

Linux users can belong to multiple groups.

**Primary group**

Every user has one primary group. Files created by the user normally inherit this group as their group ownership, subject to directory settings and filesystem behavior.

**Supplementary groups**

A user can belong to additional groups that grant access to shared resources or administrative capabilities.

Example:

```bash
id alice
```

Possible output:

```text
uid=1001(alice) gid=1001(alice) groups=1001(alice),27(sudo),1002(developers)
```

Here:

* `alice` is the primary group.
* `sudo` and `developers` are supplementary groups.

# 🗁 Linux Account Management Files

Linux stores local account and group information in several important files.

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores user account information |
| `/etc/shadow` | Stores password hashes and password-aging information |
| `/etc/group` | Stores group information and supplementary memberships |
| `/etc/gshadow` | Stores secure group administration information |
| `/etc/login.defs` | Defines default login and account-management settings |
| `/etc/skel/` | Contains default files copied into new home directories |
| `/etc/shells` | Lists valid login shells |

# 🗁 Understand /etc/passwd

The `/etc/passwd` file contains account records.

Inspect it:

```bash
cat /etc/passwd
```

Example record:

```text
alice:x:1001:1001:Alice:/home/alice:/bin/bash
```

The fields are separated by colons.

| Field | Example | Description |
|---|---|---|
| Username | `alice` | Login name |
| Password placeholder | `x` | Password information is stored separately |
| UID | `1001` | User identifier |
| GID | `1001` | Primary group identifier |
| GECOS | `Alice` | User description or full name |
| Home directory | `/home/alice` | User's home directory |
| Login shell | `/bin/bash` | Default login shell |

The `x` field indicates that the password hash is stored in `/etc/shadow`, not directly in `/etc/passwd`.

# 🗁 Understand /etc/shadow

The `/etc/shadow` file stores password hashes and password-aging information.

Inspect it with administrative privileges:

```bash
sudo cat /etc/shadow
```

Example structure:

```text
alice:$y$j9T$example-hash:20000:0:99999:7:::
```

The fields include:

* Username.
* Password hash or account password status.
* Last password change date.
* Minimum password age.
* Maximum password age.
* Password warning period.
* Password inactivity period.
* Account expiration date.
* Reserved field.

Password hashes should never be copied into public documentation, logs, or shared messages.

# 🗁 Understand /etc/group

The `/etc/group` file stores group information.

Inspect it:

```bash
cat /etc/group
```

Example:

```text
developers:x:1002:alice,bob
```

The fields are:

| Field | Example | Description |
|---|---|---|
| Group name | `developers` | Group name |
| Password placeholder | `x` | Group password information is stored separately |
| GID | `1002` | Group identifier |
| Members | `alice,bob` | Supplementary members listed in the group record |

A user's primary group is identified by the GID in `/etc/passwd`; it does not have to appear in the member list in `/etc/group`.

# 🗁 Understand /etc/skel

The `/etc/skel/` directory contains default files and directories copied into a newly created home directory when the user-management command is configured to create one.

Inspect its contents:

```bash
ls -la /etc/skel/
```

Typical files may include:

```text
.bashrc
.profile
.bash_logout
```

Administrators can customize these files to provide consistent default shell environments.

# 🗁 Step 1: Create a Linux User

Use `useradd` to create a new account.

Create a user:

```bash
sudo useradd alice
```

The exact defaults depend on the distribution and local configuration.

For an interactive user account, explicitly create a home directory and select a login shell:

```bash
sudo useradd \
  --create-home \
  --shell /bin/bash \
  alice
```

This creates:

* A user named `alice`.
* A home directory at `/home/alice`.
* A Bash login shell.
* A user and primary group according to the system's account-creation defaults.

Verify the account:

```bash
id alice
```

Inspect its account record:

```bash
getent passwd alice
```

Verify the home directory:

```bash
ls -ld /home/alice
```

# 🗁 Step 2: Create a User with a Description

The `--comment` option sets the account's descriptive information.

Example:

```bash
sudo useradd \
  --create-home \
  --shell /bin/bash \
  --comment "Alice Developer" \
  alice
```

Inspect the account:

```bash
getent passwd alice
```

The descriptive field appears in the GECOS position of the account record.

You can also modify this information later using `usermod`.

# 🗁 Step 3: Set a User Password

Create a password for the account:

```bash
sudo passwd alice
```

Enter the password when prompted and confirm it.

The password is stored as a hash in `/etc/shadow`.

Check password status:

```bash
sudo passwd -S alice
```

The output includes information about whether the account has a usable password and its password status.

An account created with `useradd` may not have an initial password suitable for interactive password authentication. Set a password explicitly when that authentication method is required.

# 🗁 Step 4: Create a User with a Specific UID

Use `--uid` to assign a specific UID.

Example:

```bash
sudo useradd \
  --create-home \
  --uid 1500 \
  --shell /bin/bash \
  alice
```

Verify:

```bash
id alice
```

Expected UID:

```text
uid=1500(alice)
```

The selected UID must not conflict with an existing account.

Check whether a UID is already assigned:

```bash
getent passwd 1500
```

For normal account creation, allowing the operating system to allocate an available UID is usually preferable.

# 🗁 Step 5: Create a System User

System users are commonly used by services and background applications.

Create a system account:

```bash
sudo useradd \
  --system \
  --no-create-home \
  --shell /usr/sbin/nologin \
  myapp
```

This creates an account intended for running a service rather than interactive login.

Verify the account:

```bash
id myapp
```

Inspect its account record:

```bash
getent passwd myapp
```

The `nologin` shell prevents normal interactive shell access.

System account UID allocation and default group behavior depend on distribution configuration.

# 🗁 Step 6: Create a Linux Group

Use `groupadd` to create a group.

Create a group named `developers`:

```bash
sudo groupadd developers
```

Verify the group:

```bash
getent group developers
```

Display its GID:

```bash
getent group developers | cut -d: -f3
```

You can also use:

```bash
id -g developers
```

The latter command expects a user name, not a group name, so use `getent group` when inspecting a group's GID.

# 🗁 Step 7: Create a User with a Specific Primary Group

Create the group first:

```bash
sudo groupadd developers
```

Create a user whose primary group is `developers`:

```bash
sudo useradd \
  --create-home \
  --gid developers \
  --shell /bin/bash \
  alice
```

Verify:

```bash
id alice
```

The primary group should be:

```text
gid=... (developers)
```

The `--gid` option expects an existing group name or GID.

# 🗁 Step 8: Add a User to Supplementary Groups

Use `usermod -aG` to add a user to supplementary groups.

Add Alice to the `developers` group:

```bash
sudo usermod -aG developers alice
```

Add Alice to multiple groups:

```bash
sudo usermod -aG developers,developers-admin alice
```

Verify group membership:

```bash
id alice
```

Or:

```bash
groups alice
```

The `-a` option is important.

Without `-a`, the `-G` option replaces the existing supplementary group list instead of appending to it.

For example, this command can remove existing supplementary memberships:

```bash
sudo usermod -G developers alice
```

Use `-aG` when the intention is to add groups without replacing existing memberships.

A user may need to log out and log back in for a new group membership to apply to an existing login session.

# 🗁 Step 9: Change a User's Primary Group

Change Alice's primary group:

```bash
sudo usermod -g developers alice
```

Verify:

```bash
id alice
```

Changing the primary group does not automatically change the group ownership of existing files.

Inspect files owned by Alice:

```bash
find /home/alice -group oldgroup -ls
```

If necessary, update ownership carefully after reviewing the affected files.

# 🗁 Step 10: Modify User Account Information

The `usermod` command modifies existing user accounts.

Change the user's login name:

```bash
sudo usermod --login alice-new alice
```

Change the home directory:

```bash
sudo usermod --home /home/alice-new alice-new
```

Move existing home directory contents:

```bash
sudo usermod \
  --home /home/alice-new \
  --move-home \
  alice-new
```

Change the login shell:

```bash
sudo usermod --shell /bin/zsh alice-new
```

Change the account description:

```bash
sudo usermod --comment "Alice Senior Developer" alice-new
```

Verify the changes:

```bash
getent passwd alice-new
```

Before renaming a user or moving a home directory, ensure the account is not running important processes and review references to the old username and path.

# 🗁 Step 11: Change a User's Password

Change a user's password:

```bash
sudo passwd alice
```

Force the user to change the password at the next login:

```bash
sudo passwd --expire alice
```

Check password status:

```bash
sudo passwd -S alice
```

For an administrator changing another user's password, use the `sudo` command.

A user can change their own password with:

```bash
passwd
```

# 🗁 Step 12: Configure Password Aging

The `chage` command manages password-aging settings.

Display password-aging information:

```bash
sudo chage -l alice
```

Set a maximum password age of 90 days:

```bash
sudo chage -M 90 alice
```

Set a minimum password age of 1 day:

```bash
sudo chage -m 1 alice
```

Set a warning period of 7 days:

```bash
sudo chage -W 7 alice
```

Set an account expiration date:

```bash
sudo chage -E 2027-12-31 alice
```

Force a password change at the next login:

```bash
sudo chage -d 0 alice
```

Configure multiple settings:

```bash
sudo chage \
  -m 1 \
  -M 90 \
  -W 7 \
  alice
```

Verify the configuration:

```bash
sudo chage -l alice
```

Password-aging policies should follow organizational security requirements. Expiration policies are not a substitute for strong authentication, secure password storage, and multi-factor authentication where available.

# 🗁 Step 13: Lock and Unlock a User Account

Lock an account password:

```bash
sudo passwd -l alice
```

Unlock the account password:

```bash
sudo passwd -u alice
```

Alternatively, use `usermod`:

```bash
sudo usermod --lock alice
```

Unlock:

```bash
sudo usermod --unlock alice
```

Check password status:

```bash
sudo passwd -S alice
```

Locking a password prevents authentication using that password, but it does not necessarily disable every possible authentication method or terminate existing sessions.

For stronger account restrictions, review SSH keys, external authentication, active sessions, and running processes as appropriate.

# 🗁 Step 14: Set an Account Expiration Date

Set an account expiration date:

```bash
sudo usermod --expiredate 2027-12-31 alice
```

Remove the expiration date:

```bash
sudo usermod --expiredate "" alice
```

Inspect account aging information:

```bash
sudo chage -l alice
```

An expired account can no longer authenticate normally after its expiration date, subject to the authentication services and policies in use.

# 🗁 Step 15: Remove a User from a Supplementary Group

Use `gpasswd -d` to remove a user from a group:

```bash
sudo gpasswd -d alice developers
```

Verify:

```bash
groups alice
```

You can also manage supplementary groups using `usermod -G`, but remember that this replaces the complete supplementary group list unless you explicitly include all required groups.

# 🗁 Step 16: Delete a Linux User

Delete a user account:

```bash
sudo userdel alice
```

This removes the account but normally leaves the user's home directory and other files behind.

Delete the account and its home directory:

```bash
sudo userdel --remove alice
```

The `--remove` option removes the user's home directory and mail spool when applicable.

Before deleting an account:

* Check whether the user is logged in.
* Check for running processes.
* Identify files owned by the user.
* Review scheduled jobs and service dependencies.
* Back up important data.
* Check whether the account owns application resources.

Inspect running processes:

```bash
pgrep -a -u alice
```

Inspect files owned by a user:

```bash
sudo find / -xdev -user alice -ls 2>/dev/null
```

Deleting an account does not automatically remove every file owned by its UID across all mounted filesystems.

# 🗁 Step 17: Delete a Linux Group

Delete a group:

```bash
sudo groupdel developers
```

A group cannot normally be deleted while it is the primary group of an existing user.

Check group membership and primary group assignments before deleting it:

```bash
getent group developers
```

Inspect users with that primary group:

```bash
gid=$(getent group developers | cut -d: -f3)

awk -F: -v gid="$gid" '$4 == gid { print $1 }' /etc/passwd
```

Move affected users to another primary group before deleting the group.

# 🗁 Step 18: Configure File Ownership

Linux file ownership consists of a user owner and a group owner.

Display file ownership:

```bash
ls -l /var/www
```

Change the owner:

```bash
sudo chown alice file.txt
```

Change the group:

```bash
sudo chgrp developers file.txt
```

Change both owner and group:

```bash
sudo chown alice:developers file.txt
```

Change ownership recursively:

```bash
sudo chown -R alice:developers /var/www/project
```

Use recursive ownership changes carefully. Verify the target directory before applying them.

Inspect ownership numerically:

```bash
ls -ln file.txt
```

# 🗁 Step 19: Configure Linux File Permissions

Linux permissions define access for:

* Owner.
* Group.
* Others.

The basic permission types are:

| Permission | Symbol | Numeric value | Meaning |
|---|---|---:|---|
| Read | `r` | 4 | Read file contents or list directory entries |
| Write | `w` | 2 | Modify a file or directory entries |
| Execute | `x` | 1 | Execute a file or traverse a directory |

Display permissions:

```bash
ls -l file.txt
```

Example:

```text
-rwxr-x--- 1 alice developers 1200 Dec 1 10:00 file.txt
```

This represents:

* Owner: read, write, execute.
* Group: read, execute.
* Others: no permissions.

Set permissions using symbolic notation:

```bash
chmod u=rwx,g=rx,o= file.txt
```

Set permissions using numeric notation:

```bash
chmod 750 file.txt
```

Set directory permissions recursively:

```bash
chmod -R 750 /var/www/project
```

Recursive permission changes should be applied carefully because files and directories often require different permission sets.

# 🗁 Step 20: Configure Shared Directory Access

A shared directory can allow members of a group to collaborate on files.

Create a shared directory:

```bash
sudo mkdir -p /srv/developers
```

Set group ownership:

```bash
sudo chown root:developers /srv/developers
```

Set permissions:

```bash
sudo chmod 2770 /srv/developers
```

The leading `2` sets the setgid bit on the directory.

New files and subdirectories created inside the directory normally inherit the directory's group ownership.

Inspect the permissions:

```bash
ls -ld /srv/developers
```

Expected permission pattern:

```text
drwxrws---
```

For collaborative directories, default ACLs can provide more explicit inheritance behavior when needed.

# 🗁 Step 21: Configure Access Control Lists

Access Control Lists (ACLs) allow more granular permissions for users and groups beyond the traditional owner-group-other model.

Check ACL support:

```bash
getfacl /srv/developers
```

Grant Alice read, write, and execute permissions:

```bash
sudo setfacl -m u:alice:rwx /srv/developers
```

Grant a group read and execute permissions:

```bash
sudo setfacl -m g:developers:rx /srv/developers
```

Set default permissions for newly created entries:

```bash
sudo setfacl -d -m g:developers:rwx /srv/developers
```

Inspect ACL entries:

```bash
getfacl /srv/developers
```

Remove a specific user ACL:

```bash
sudo setfacl -x u:alice /srv/developers
```

Remove all extended ACL entries:

```bash
sudo setfacl -b /srv/developers
```

Default ACLs apply to newly created entries within a directory, subject to the creating process's permissions and filesystem behavior.

# 🗁 Step 22: Inspect User Accounts

Display all local account records:

```bash
cat /etc/passwd
```

List usernames:

```bash
cut -d: -f1 /etc/passwd
```

Look up an account:

```bash
getent passwd alice
```

Display account identity:

```bash
id alice
```

Display account groups:

```bash
groups alice
```

Display password status:

```bash
sudo passwd -S alice
```

Display password-aging information:

```bash
sudo chage -l alice
```

Use `getent` when you want to query the system's configured account database sources, which may include directory services in addition to local files.

# 🗁 Step 23: Inspect User Sessions and Processes

List currently logged-in users:

```bash
who
```

Display detailed login information:

```bash
w
```

Display login history:

```bash
last
```

Display processes owned by a user:

```bash
ps -u alice -f
```

Display processes by UID:

```bash
pgrep -a -u alice
```

Terminate a specific process:

```bash
sudo kill PID
```

Terminate all processes owned by a user when necessary:

```bash
sudo pkill -u alice
```

Use process termination carefully. Confirm that the processes are safe to stop before taking action.

# 🗁 Step 24: Configure Default User Creation Settings

The `/etc/login.defs` file controls several default settings used by account-management utilities.

Inspect relevant settings:

```bash
grep -E '^(UID_MIN|UID_MAX|GID_MIN|GID_MAX|PASS_MAX_DAYS|PASS_MIN_DAYS|PASS_WARN_AGE|CREATE_HOME)' /etc/login.defs
```

Typical settings may include:

```text
UID_MIN
UID_MAX
GID_MIN
GID_MAX
PASS_MAX_DAYS
PASS_MIN_DAYS
PASS_WARN_AGE
```

Actual values depend on the distribution.

Inspect default files:

```bash
ls -la /etc/skel
```

Changes to account defaults should be made deliberately because they can affect future account creation.

# 🗁 Common User Management Commands

| Command | Purpose |
|---|---|
| `useradd` | Create a user account |
| `usermod` | Modify a user account |
| `userdel` | Delete a user account |
| `passwd` | Set or manage passwords |
| `chage` | Manage password aging |
| `groupadd` | Create a group |
| `groupmod` | Modify a group |
| `groupdel` | Delete a group |
| `gpasswd` | Manage group membership and administration |
| `id` | Display user and group identity |
| `groups` | Display group memberships |
| `getent` | Query configured account databases |
| `chown` | Change file ownership |
| `chgrp` | Change file group ownership |
| `chmod` | Change file permissions |
| `getfacl` | Display ACL entries |
| `setfacl` | Modify ACL entries |
| `who` | Display logged-in users |
| `w` | Display active user sessions |
| `last` | Display login history |

# 🗁 Troubleshooting Common Problems

# 🗁 Username Already Exists

**Symptom:**

```text
useradd: user 'alice' already exists
```

Check the account:

```bash
getent passwd alice
```

Choose another username or inspect whether the existing account should be reused.

Do not delete an existing account simply to resolve a naming conflict without checking its ownership and dependencies.

# 🗁 Group Already Exists

**Symptom:**

```text
groupadd: group 'developers' already exists
```

Check the group:

```bash
getent group developers
```

Reuse the existing group if appropriate.

# 🗁 Cannot Create a User

**Symptom:**

```text
Permission denied
```

Use administrative privileges:

```bash
sudo useradd --create-home alice
```

Check whether the account-management utilities are available:

```bash
command -v useradd
command -v usermod
```

# 🗁 User Cannot Access a Directory

Inspect ownership:

```bash
ls -ld /srv/developers
```

Inspect the user's groups:

```bash
id alice
```

Inspect ACL entries:

```bash
getfacl /srv/developers
```

Check each parent directory in the path. A user needs execute permission on directories to traverse them.

Add the user to the required group if appropriate:

```bash
sudo usermod -aG developers alice
```

The user may need to start a new login session before the new supplementary group membership is reflected.

# 🗁 User Cannot Log In

Inspect the account record:

```bash
getent passwd alice
```

Check the login shell:

```bash
grep -Fx /bin/bash /etc/shells
```

Inspect password status:

```bash
sudo passwd -S alice
```

Inspect account expiration:

```bash
sudo chage -l alice
```

Check whether the account is locked or expired and verify the authentication configuration.

# 🗁 User Is Missing from a Group

Inspect current membership:

```bash
id alice
```

Add the user without replacing existing supplementary memberships:

```bash
sudo usermod -aG developers alice
```

Start a new login session and verify again:

```bash
id alice
```

# 🗁 Files Remain After User Deletion

Deleting a user does not guarantee that all files owned by that UID are removed.

Search the local filesystem:

```bash
sudo find / -xdev -uid 1001 -ls 2>/dev/null
```

Replace `1001` with the deleted user's former UID.

Review the results before changing ownership or deleting files. The UID may have been reused by another account.

# 🗁 Security Best Practices

* Use individual accounts instead of sharing login credentials.
* Use strong authentication and multi-factor authentication where supported.
* Avoid using the root account for routine administrative work.
* Grant administrative privileges only to trusted users.
* Use dedicated service accounts for applications.
* Assign only the supplementary groups required by each user.
* Avoid unnecessary membership in privileged groups such as `sudo`, `adm`, and `docker`.
* Lock or expire accounts when access is no longer required.
* Remove accounts only after reviewing their files and dependencies.
* Review account and login activity regularly.
* Protect `/etc/shadow` and other sensitive account files.
* Keep account-management tools and authentication services updated.
* Use ACLs when traditional permissions cannot express the required access model.
* Review shared-directory permissions and ownership.
* Maintain an account inventory and an access-review process.

# 🗁 Practical Example: Create a Developer Account

The following sequence creates a developer account, assigns it to a group, and prepares a shared project directory.

Create the group:

```bash
sudo groupadd developers
```

Create the user:

```bash
sudo useradd \
  --create-home \
  --shell /bin/bash \
  --comment "Developer Account" \
  alice
```

Set a password:

```bash
sudo passwd alice
```

Add the user to the developers group:

```bash
sudo usermod -aG developers alice
```

Create a shared project directory:

```bash
sudo mkdir -p /srv/developers/project
```

Set ownership:

```bash
sudo chown root:developers /srv/developers/project
```

Set shared directory permissions:

```bash
sudo chmod 2770 /srv/developers/project
```

Verify the account:

```bash
id alice
```

Verify the directory:

```bash
ls -ld /srv/developers/project
```

The developer account can now access the shared directory after starting a session that includes the updated group membership.

# 🗁 Completion Checklist

* [ ] Understand UIDs and GIDs.
* [ ] Understand primary and supplementary groups.
* [ ] Identify the purpose of `/etc/passwd`, `/etc/shadow`, and `/etc/group`.
* [ ] Create a regular user account.
* [ ] Create a system user account.
* [ ] Create a Linux group.
* [ ] Assign a primary group.
* [ ] Add a user to supplementary groups.
* [ ] Configure a password and password-aging policy.
* [ ] Modify user account properties.
* [ ] Lock and unlock an account.
* [ ] Configure account expiration.
* [ ] Delete users and groups safely.
* [ ] Configure file ownership and permissions.
* [ ] Create a shared directory.
* [ ] Configure ACL permissions.
* [ ] Inspect sessions and running processes.
* [ ] Review account security best practices.

# 🗁 Summary

Linux user and group management provides the foundation for controlling access to files, directories, applications, and system resources.

The essential account-management workflow is:

```bash
# Create a group
sudo groupadd developers

# Create a user with a home directory
sudo useradd --create-home --shell /bin/bash alice

# Set the user's password
sudo passwd alice

# Add the user to a supplementary group
sudo usermod -aG developers alice

# Verify identity and group memberships
id alice

# Inspect account information
getent passwd alice

# Inspect password-aging information
sudo chage -l alice

# Lock an account
sudo passwd -l alice

# Unlock an account
sudo passwd -u alice
```

Proper user and group management improves system security, simplifies administration, and provides controlled access to shared resources.

The next recipe explains how to install, configure, secure, and manage an OpenSSH server on Linux.
