# Linux User Accounts

Linux is a multi-user operating system. It allows multiple users to access the same system while maintaining separate identities, permissions, processes, and resources.

A user account represents an identity recognized by the operating system. Every process runs under a user identity, and the kernel uses that identity to enforce access control.

Understanding Linux user accounts is essential for system administration, application deployment, server security, and permission management.

# 🗁 Understanding Linux Users

### 🖆 What Is a Linux User?

A Linux user is an operating-system identity associated with a unique numeric User ID (UID).

A user account provides:

* A unique identity.
* Authentication information.
* A primary group.
* Optional supplementary groups.
* A home directory.
* A login shell.
* Access permissions.
* Process ownership.

For example, a user named `alice` might have:

```text
Username: alice
UID: 1000
Primary Group: alice
Home Directory: /home/alice
Shell: /bin/bash
```

The actual values depend on the system configuration.

### 🖆 Username and UID

Linux uses both usernames and numeric UIDs to identify users.

| Attribute | Example | Purpose |
|---|---|---|
| Username | `alice` | Human-readable identity |
| UID | `1000` | Numeric user identifier |
| Primary GID | `1000` | Primary group identifier |
| Home directory | `/home/alice` | User's personal directory |
| Shell | `/bin/bash` | Default command interpreter |

The kernel primarily uses numeric IDs when enforcing ownership and permissions.

Usernames are resolved to numeric IDs through the system's account-management mechanisms.

### 🖆 Why Numeric UIDs Matter

Two usernames can have different names but the same UID if an administrator incorrectly configures accounts.

Because file ownership is associated with numeric IDs, such accounts may effectively share ownership privileges over files.

Inspect a user's UID:

```bash
id alice
```

Display only the UID:

```bash
id -u alice
```

Display the username associated with the current UID:

```bash
id -un
```

### 🖆 Multi-User Architecture

Linux supports multiple users operating simultaneously.

For example:

```text
Linux System
│
├── root
│   ├── System Administration
│   └── System Services
│
├── alice
│   ├── Personal Files
│   └── Development Applications
│
├── bob
│   ├── Personal Files
│   └── Development Applications
│
└── database
    └── Database Service
```

Each account has an identity and permissions that determine which resources it can access.

# 🗁 Types of Linux Users

### 🖆 Root User

The root user is the superuser account in Linux.

Its standard UID is:

```text
0
```

The root account has extensive administrative privileges and can perform operations that ordinary users cannot.

Examples include:

* Installing system packages.
* Managing system services.
* Creating and deleting accounts.
* Changing system configuration.
* Managing filesystem permissions.
* Mounting filesystems.
* Configuring networking.

Check the root account:

```bash
id root
```

Typical output:

```text
uid=0(root) gid=0(root) groups=0(root)
```

### 🖆 Regular Users

Regular users are intended for interactive work and application usage.

They typically have:

* A non-zero UID.
* A personal home directory.
* A login shell.
* Limited administrative privileges.

Example:

```text
Username: developer
UID: 1000
Home: /home/developer
Shell: /bin/bash
```

Regular users should perform routine work without unnecessary administrative privileges.

### 🖆 System Users

System users are generally created to run system services and applications.

Examples include:

* `www-data`
* `postgres`
* `mysql`
* `redis`
* `systemd-network`

Their accounts help isolate services from one another.

For example, a web server can run under `www-data` rather than root.

This reduces the potential impact of a compromised service.

System accounts commonly have:

* Lower or distribution-specific UID ranges.
* No ordinary interactive login.
* Restricted shells.
* Application-specific home directories.
* Limited filesystem permissions.

### 🖆 Service Accounts

A service account is an identity used by an application or service.

For example:

```text
nginx
postgres
redis
mysql
```

A service running under a dedicated account can be restricted to its required files and resources.

A dedicated account provides a security boundary between services.

### 🖆 Nobody User

The `nobody` account is a commonly available unprivileged system account.

It may be used by applications that need a minimally privileged identity.

Inspect it:

```bash
getent passwd nobody
```

Its UID and configuration vary across distributions.

It should not be treated as a universal account for running every service.

# 🗁 Linux User Identification

### 🖆 UID Ranges

Linux distributions commonly distinguish system accounts from regular accounts through UID ranges.

A typical arrangement is:

| UID Range | Common Purpose |
|---|---|
| `0` | Root |
| `1–999` | System accounts |
| `1000+` | Regular users |

These ranges are configurable and distribution-dependent.

Some systems use different boundaries or allocate UIDs through centralized identity services.

Inspect UID configuration:

```bash
grep -E '^(UID_MIN|UID_MAX|SYS_UID_MIN|SYS_UID_MAX)' \
    /etc/login.defs
```

### 🖆 Process User Identity

Every process has user identity information.

Inspect the current shell process:

```bash
ps -o pid,ppid,uid,euid,gid,egid,comm -p $$
```

Important identity fields:

| Field | Meaning |
|---|---|
| PID | Process ID |
| UID | Real user ID |
| EUID | Effective user ID |
| GID | Real group ID |
| EGID | Effective group ID |

The effective identity is particularly important when the kernel checks access permissions.

### 🖆 Real UID

The Real User ID identifies the user who started a process.

It is commonly used to identify the originating user.

### 🖆 Effective UID

The Effective User ID is commonly used by the kernel when checking access permissions.

A process may have a different effective UID from its real UID.

This can happen when executing a setuid program or when privileges are changed through process credential operations.

### 🖆 Saved Set-User-ID

The Saved Set-User-ID allows a process to retain a privileged identity that it may temporarily relinquish and later regain, subject to the relevant credential rules.

This is useful in carefully designed privileged programs.

### 🖆 Supplementary Groups

A user can belong to multiple groups.

Supplementary groups provide additional access to resources without changing the user's primary group.

Inspect group membership:

```bash
id alice
```

Example:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),1001(developers)
```

# 🗁 User Account Database

### 🖆 `/etc/passwd`

The `/etc/passwd` file contains account information.

Inspect it:

```bash
cat /etc/passwd
```

A typical entry:

```text
alice:x:1000:1000:Alice:/home/alice:/bin/bash
```

Each line contains seven colon-separated fields.

| Position | Field | Example |
|---|---|---|
| 1 | Username | `alice` |
| 2 | Password placeholder | `x` |
| 3 | UID | `1000` |
| 4 | Primary GID | `1000` |
| 5 | GECOS information | `Alice` |
| 6 | Home directory | `/home/alice` |
| 7 | Login shell | `/bin/bash` |

The password field commonly contains `x`, indicating that password information is stored in `/etc/shadow`.

The GECOS field may contain a full name, contact information, or other account metadata.

### 🖆 `/etc/shadow`

The `/etc/shadow` file stores password hashes and password-aging information.

Inspect its permissions:

```bash
ls -l /etc/shadow
```

Typical permissions restrict access to privileged users and designated system groups.

Read it with administrative privileges:

```bash
sudo cat /etc/shadow
```

A simplified entry:

```text
alice:$y$example-hash:20500:0:99999:7:::
```

Important fields include:

| Field | Meaning |
|---|---|
| Username | Account name |
| Password | Password hash or account-state marker |
| Last change | Days since the Unix epoch |
| Minimum | Minimum password age |
| Maximum | Maximum password age |
| Warning | Warning period before expiration |
| Inactive | Days after expiration before disabling |
| Expire | Account expiration date |
| Reserved | Reserved field |

Password hashes should never be exposed unnecessarily.

### 🖆 `/etc/group`

The `/etc/group` file contains group definitions.

Example:

```text
developers:x:1001:alice,bob
```

Fields:

1. Group name.
2. Password placeholder.
3. Group ID (GID).
4. Supplementary group members.

The primary group of a user is stored in the user's `/etc/passwd` entry or provided through the configured identity service.

### 🖆 `/etc/gshadow`

The `/etc/gshadow` file stores secure group administration information.

It can contain:

* Group password information.
* Group administrators.
* Group membership information.

Inspect permissions:

```bash
ls -l /etc/gshadow
```

Administrative access is restricted.

### 🖆 NSS and User Lookup

Linux can obtain account information from more than local files.

The Name Service Switch (NSS) controls how account and group information is resolved.

Configuration:

```bash
cat /etc/nsswitch.conf
```

Example:

```text
passwd: files systemd
group:  files systemd
shadow: files
```

Depending on system configuration, user information may come from:

* Local files.
* LDAP.
* Network identity services.
* SSSD.
* Other configured NSS providers.

Use `getent` to query the configured account database:

```bash
getent passwd alice
```

Query a group:

```bash
getent group developers
```

# 🗁 Inspecting User Accounts

### 🖆 `whoami`

Displays the effective username of the current process context.

```bash
whoami
```

Example:

```text
alice
```

### 🖆 `id`

Displays user and group identity information.

```bash
id
```

Inspect another user:

```bash
id alice
```

Display the UID:

```bash
id -u alice
```

Display the primary GID:

```bash
id -g alice
```

Display group membership:

```bash
id -G alice
```

Display group names:

```bash
id -Gn alice
```

### 🖆 `who`

Displays users currently logged in.

```bash
who
```

### 🖆 `w`

Displays logged-in users and their current activity.

```bash
w
```

### 🖆 `users`

Displays usernames associated with current login sessions.

```bash
users
```

### 🖆 `last`

Displays historical login information using system login records.

```bash
last
```

Show a limited number of entries:

```bash
last -n 10
```

### 🖆 `getent`

Queries configured system databases.

Display an account:

```bash
getent passwd alice
```

Display all configured passwd entries:

```bash
getent passwd
```

Display group information:

```bash
getent group developers
```

### 🖆 `finger`

On systems where it is installed, `finger` can display information about users.

It is not installed by default on many modern Linux distributions.

# 🗁 User Authentication and Login

### 🖆 Username and Password Authentication

A typical interactive login process involves:

1. A user provides a username.
2. The authentication system identifies the account.
3. The password or another authentication factor is verified.
4. Account restrictions are checked.
5. A login session is established.
6. The user's environment is initialized.

The exact authentication workflow depends on the login service and PAM configuration.

### 🖆 PAM

Pluggable Authentication Modules (PAM) provide a flexible authentication framework.

PAM can support:

* Password authentication.
* Account restrictions.
* Password expiration.
* Session initialization.
* Authentication policies.
* Multi-factor authentication integrations.

Configuration is commonly found under:

```text
/etc/pam.d/
```

Inspect the directory:

```bash
ls -lah /etc/pam.d/
```

### 🖆 Login Shell

A login shell is the command interpreter started for a user session.

Common shells include:

```text
/bin/bash
/bin/sh
/bin/zsh
/bin/fish
```

Inspect the current shell:

```bash
echo "$SHELL"
```

Inspect a user's configured shell:

```bash
getent passwd alice
```

### 🖆 Non-Interactive Accounts

Some service accounts use shells such as:

```text
/usr/sbin/nologin
/bin/false
```

These prevent ordinary interactive login through the configured shell.

Example account entry:

```text
redis:x:110:115::/var/lib/redis:/usr/sbin/nologin
```

The actual shell path varies by distribution.

### 🖆 Home Directory

A user's home directory stores personal files and user-specific configuration.

Example:

```text
/home/alice/
├── Documents/
├── Downloads/
├── Projects/
├── .bashrc
├── .profile
└── .ssh/
```

The root user's home directory is commonly:

```text
/root
```

Inspect the home directory:

```bash
echo "$HOME"
```

Inspect another user's home:

```bash
getent passwd alice | cut -d: -f6
```

# 🗁 Managing User Identity

### 🖆 Switch User with `su`

The `su` command starts a shell under another user identity.

Switch to root:

```bash
su -
```

Switch to another account:

```bash
su - alice
```

The hyphen requests a login-style environment.

Return to the previous account:

```bash
exit
```

### 🖆 Use `sudo`

`sudo` allows authorized users to execute commands with elevated privileges.

Example:

```bash
sudo apt update
```

Run a command as another user:

```bash
sudo -u alice whoami
```

Start a root shell:

```bash
sudo -i
```

Authorization is controlled through sudoers configuration and related policy mechanisms.

### 🖆 Difference Between `su` and `sudo`

| Feature | `su` | `sudo` |
|---|---|---|
| Main purpose | Switch user identity | Execute authorized commands |
| Authentication | Usually target user's password | Usually invoking user's password |
| Command scope | Often starts a shell | Can run individual commands |
| Policy | PAM and account configuration | Sudoers policy and authentication |
| Auditing | Depends on configuration | Commonly provides command auditing |

The exact authentication behavior depends on system configuration.

# 🗁 User Account Security

### 🖆 Principle of Least Privilege

Each account should have only the permissions necessary for its responsibilities.

For example:

* A web server should not normally run as root.
* A database service should use a dedicated account.
* Developers should use regular accounts for everyday work.
* Administrative operations should use controlled privilege elevation.

### 🖆 Password Hashing

Linux does not normally store plaintext passwords in `/etc/shadow`.

Instead, authentication systems store password hashes using configured password-hashing mechanisms.

A password hash is not the original password.

Modern password storage should use suitable password-hashing algorithms with salts and appropriate computational cost.

### 🖆 Password Aging

Password-aging settings can define:

* Minimum password age.
* Maximum password age.
* Warning period.
* Account inactivity period.
* Account expiration.

Inspect account password-aging information:

```bash
sudo chage -l alice
```

### 🖆 Account Locking

An account can be restricted from password-based authentication.

For example:

```bash
sudo passwd -l alice
```

Unlock:

```bash
sudo passwd -u alice
```

Account locking behavior depends on the authentication mechanism. Locking a password does not necessarily disable every authentication method, such as SSH key authentication.

### 🖆 Account Expiration

An account can be configured to expire on a specified date.

Example:

```bash
sudo chage -E 2027-01-31 alice
```

Inspect:

```bash
sudo chage -l alice
```

Remove the expiration date:

```bash
sudo chage -E -1 alice
```

### 🖆 Audit User Activity

Inspect active sessions:

```bash
who
w
```

Inspect recent login records:

```bash
last
```

Inspect authentication logs where available:

```bash
sudo journalctl -u ssh
```

On some distributions, authentication events are recorded in files such as:

```text
/var/log/auth.log
/var/log/secure
```

The actual logging location depends on the distribution and logging configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Your Current User

Run:

```bash
whoami
id
id -u
id -g
groups
```

Record your username, UID, primary GID, and supplementary groups.

### 🖆 Exercise: Inspect Account Configuration

Run:

```bash
getent passwd "$USER"
```

Identify:

* Username.
* UID.
* Primary GID.
* GECOS field.
* Home directory.
* Login shell.

### 🖆 Exercise: Inspect User Database Files

Run:

```bash
ls -l /etc/passwd /etc/shadow
```

Inspect the passwd structure:

```bash
grep "^$USER:" /etc/passwd
```

Inspect the group database:

```bash
getent group
```

Do not expose password hashes when sharing command output.

### 🖆 Exercise: Compare Regular and System Accounts

Inspect common accounts:

```bash
getent passwd root
getent passwd nobody
getent passwd www-data
```

Some accounts may not exist on your distribution.

Compare their UIDs, home directories, and login shells.

### 🖆 Exercise: Inspect Active Login Sessions

Run:

```bash
who
w
users
```

Compare the information returned by each command.

### 🖆 Exercise: Inspect Account Expiration

Run:

```bash
sudo chage -l "$USER"
```

Identify the password-aging information displayed for your account.

### 🖆 Exercise: Create a Test Account

On a test system, create an account:

```bash
sudo useradd -m -s /bin/bash testuser
```

Set its password:

```bash
sudo passwd testuser
```

Inspect it:

```bash
id testuser
getent passwd testuser
```

Remove the test account after completing the exercise:

```bash
sudo userdel -r testuser
```

### 🖆 Exercise: Inspect Process Identity

Run:

```bash
ps -eo pid,ppid,user,uid,euser,euid,group,egroup,comm
```

Identify which users own the running processes.

### 🖆 Exercise: Use a Different Identity

Run:

```bash
sudo -u nobody id
```

Compare the resulting UID and group information with your own account.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a Linux user account?
2. What is the difference between a username and a UID?
3. Why does the kernel use numeric user IDs?
4. What is the root account?
5. What is the standard UID of root?
6. What is the difference between regular users and system users?
7. Why should applications use dedicated service accounts?
8. What is the purpose of the `nobody` account?
9. What are typical UID ranges on Linux distributions?
10. What information is stored in `/etc/passwd`?
11. What information is stored in `/etc/shadow`?
12. What is the purpose of `/etc/group`?
13. What is the purpose of `/etc/gshadow`?
14. What does NSS do?
15. What is the difference between a real UID and an effective UID?
16. What are supplementary groups?
17. What is PAM?
18. What is the difference between `su` and `sudo`?
19. What does `nologin` do?
20. Why should routine work be performed without root privileges?
21. What does `getent passwd` display?
22. What is password aging?
23. What is the difference between locking a password and disabling all account authentication?
24. Why should service accounts have restricted permissions?
25. How can you inspect the identity of a running process?

# 🗁 Key Takeaways

* Linux is a multi-user operating system.
* Every user account has a numeric UID.
* Root is the superuser account with UID `0`.
* Regular users perform normal interactive work.
* System and service accounts run system components and applications.
* The kernel uses numeric UIDs and GIDs for access control.
* `/etc/passwd` stores account information.
* `/etc/shadow` stores password hashes and password-aging information.
* `/etc/group` stores group definitions.
* `/etc/gshadow` stores protected group administration information.
* NSS controls how user and group information is resolved.
* PAM provides configurable authentication and account-management mechanisms.
* Real and effective user IDs serve different process-identity purposes.
* `id`, `whoami`, `getent`, `who`, `w`, and `last` are useful account-inspection commands.
* `su` switches identities, while `sudo` provides controlled privilege elevation.
* Dedicated service accounts improve security through process isolation.
* Least privilege is a fundamental Linux security principle.
