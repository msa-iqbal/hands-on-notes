# Operating System Users

Users are identities maintained by an operating system to represent people, applications, services, and automated processes.

The operating system uses user identities to control access to resources, assign ownership, isolate processes, and enforce security policies.

User management is a fundamental system-administration responsibility across Linux, Windows, and macOS.

# 🗁 User Account Fundamentals

### 🖆 What Is a User Account?

A user account represents an identity that can interact with an operating system or access its resources.

A user account may belong to:

* A human user.
* A system administrator.
* An application.
* A background service.
* An automated process.

Each account has an identity and associated security properties.

### 🖆 User Account Components

A user account commonly contains:

| Component | Description |
|---|---|
| Username | Human-readable account name |
| User ID | Numeric or unique security identifier |
| Password or credential | Authentication information |
| Home directory | Personal working directory |
| Login shell | Command interpreter or login environment |
| Primary group | Default group association |
| Account status | Whether the account is enabled or restricted |

The exact account structure depends on the operating system.

### 🖆 User Account Categories

Operating systems commonly distinguish between several account categories.

**Standard users**

* Perform ordinary system activities.
* Have limited administrative authority.
* Access resources according to assigned permissions.

**Administrative users**

* Manage system configuration.
* Install and remove software.
* Manage accounts and permissions.
* Perform privileged operations.

**System users**

* Represent system components and services.
* Usually do not support interactive login.
* Own application-specific files and processes.

**Service accounts**

* Run background applications and services.
* Have permissions limited to their operational requirements.
* Should not be used for ordinary interactive work.

# 🗁 User Identification

### 🖆 Usernames

A username is a human-readable identifier associated with an account.

Examples:

```text
alice
bob
developer
www-data
postgres
```

Usernames are convenient for administration, but operating systems frequently use underlying numeric or security identifiers for authorization.

### 🖆 User ID

On Unix-like operating systems, each user is associated with a User ID (UID).

The UID is the numeric identity used by the kernel for many ownership and permission checks.

Inspect the current user:

```bash
id -u
```

Display the current username:

```bash
whoami
```

Display complete identity information:

```bash
id
```

### 🖆 Windows Security Identifier

Windows identifies security principals using Security Identifiers (SIDs).

A SID uniquely identifies a user or group within its security authority.

Example SID structure:

```text
S-1-5-21-111111111-222222222-333333333-1001
```

A username is a readable account name, while the SID is the underlying security identifier used in Windows authorization.

### 🖆 macOS User Identity

macOS uses Unix-style user identities with numeric UIDs.

Inspect the current identity:

```bash
id
```

Look up a user account:

```bash
dscl . -read /Users/alice
```

Display the current username:

```bash
whoami
```

# 🗁 Linux User Management

### 🖆 User Account Database

Linux commonly stores local account information in `/etc/passwd`.

Inspect the file:

```bash
cat /etc/passwd
```

Example entry:

```text
alice:x:1001:1001:Alice:/home/alice:/bin/bash
```

The fields are:

| Field | Meaning |
|---|---|
| `alice` | Username |
| `x` | Password information is stored separately |
| `1001` | UID |
| `1001` | Primary GID |
| `Alice` | GECOS information |
| `/home/alice` | Home directory |
| `/bin/bash` | Login shell |

Password hashes are normally stored in `/etc/shadow`, which has restricted access.

### 🖆 Viewing User Accounts

Display the current username:

```bash
whoami
```

Display the current user's identity:

```bash
id
```

List local account entries:

```bash
getent passwd
```

Look up a specific user:

```bash
getent passwd alice
```

Display currently logged-in users:

```bash
who
```

Display user activity:

```bash
w
```

### 🖆 Creating Users

The `useradd` command creates a user account.

Create an account:

```bash
sudo useradd alice
```

Create a user with a home directory:

```bash
sudo useradd -m alice
```

Specify a login shell:

```bash
sudo useradd -m -s /bin/bash alice
```

Set the account password:

```bash
sudo passwd alice
```

The `adduser` command is an interactive account-management utility available on several Linux distributions.

Example:

```bash
sudo adduser alice
```

### 🖆 Modifying Users

The `usermod` command modifies an existing account.

Change the login shell:

```bash
sudo usermod -s /bin/zsh alice
```

Change the home directory:

```bash
sudo usermod -d /home/alice-new -m alice
```

Lock an account:

```bash
sudo usermod -L alice
```

Unlock an account:

```bash
sudo usermod -U alice
```

Add a user to an additional group:

```bash
sudo usermod -aG developers alice
```

The `-aG` combination appends supplementary group membership without replacing existing supplementary groups.

### 🖆 Deleting Users

Delete an account:

```bash
sudo userdel alice
```

Delete an account and its home directory:

```bash
sudo userdel -r alice
```

Before deleting an account, administrators should check for running processes, scheduled tasks, owned files, and application dependencies.

### 🖆 Password Management

Set or change a user's password:

```bash
sudo passwd alice
```

Change the current user's password:

```bash
passwd
```

Lock password authentication:

```bash
sudo passwd -l alice
```

Unlock password authentication:

```bash
sudo passwd -u alice
```

Display password-aging information:

```bash
sudo chage -l alice
```

Configure password expiration:

```bash
sudo chage -M 90 alice
```

Password aging settings are separate from account expiration and other authentication controls.

# 🗁 Linux Account Configuration

### 🖆 /etc/passwd

The `/etc/passwd` file contains account metadata.

It is generally readable by ordinary users because applications need to resolve account names and identities.

Example:

```text
alice:x:1001:1001:Alice:/home/alice:/bin/bash
```

### 🖆 /etc/shadow

The `/etc/shadow` file stores password-related authentication information and password-aging metadata.

Inspect it with administrative privileges:

```bash
sudo cat /etc/shadow
```

Its fields include:

* Username.
* Password hash or password-status marker.
* Last password-change date.
* Minimum password age.
* Maximum password age.
* Warning period.
* Inactivity period.
* Account expiration date.

### 🖆 /etc/login.defs

The `/etc/login.defs` file contains default configuration for account-management utilities.

Inspect it:

```bash
cat /etc/login.defs
```

Depending on the distribution, settings may include:

* UID allocation ranges.
* GID allocation ranges.
* Password-aging defaults.
* Password hashing configuration.
* Login-related defaults.

### 🖆 /etc/skel

The `/etc/skel` directory contains template files copied into new user home directories by account-management tools.

Inspect it:

```bash
ls -la /etc/skel
```

Example:

```bash
sudo useradd -m alice
```

Files configured in `/etc/skel` may be copied into `/home/alice`.

# 🗁 Windows User Management

### 🖆 Local User Accounts

Windows supports local user accounts that are managed by the local operating system.

They can be managed through:

* Settings.
* Computer Management.
* Local Users and Groups.
* PowerShell.
* Command-line administration tools.

### 🖆 Viewing Users

List local user accounts with PowerShell:

```powershell
Get-LocalUser
```

Inspect a specific account:

```powershell
Get-LocalUser -Name "Alice"
```

Display the current username:

```powershell
whoami
```

Display the current user's security identity:

```powershell
whoami /user
```

### 🖆 Creating Users

Create a local user:

```powershell
$password = Read-Host "Enter password" -AsSecureString

New-LocalUser -Name "Alice" -Password $password -FullName "Alice Developer"
```

### 🖆 Modifying Users

Enable an account:

```powershell
Enable-LocalUser -Name "Alice"
```

Disable an account:

```powershell
Disable-LocalUser -Name "Alice"
```

Rename an account:

```powershell
Rename-LocalUser -Name "Alice" -NewName "AliceDev"
```

Change a password:

```powershell
Set-LocalUser -Name "Alice" -Password (Read-Host -AsSecureString)
```

### 🖆 Deleting Users

Remove a local user:

```powershell
Remove-LocalUser -Name "Alice"
```

Before removing an account, verify its profile data, file ownership, scheduled tasks, and application dependencies.

# 🗁 macOS User Management

### 🖆 User Accounts

macOS supports standard users, administrator users, and system-managed accounts.

Local account information can be inspected using Directory Services utilities.

List local user records:

```bash
dscl . -list /Users
```

Inspect a user:

```bash
dscl . -read /Users/alice
```

Display the current identity:

```bash
id
```

### 🖆 Creating Users

User accounts can be created through:

* System Settings.
* Directory Services administration.
* Managed device-management workflows.

For most desktop administration tasks, System Settings provides the standard account-management interface.

### 🖆 Modifying Users

Administrators can manage:

* Account names.
* Passwords.
* Administrator membership.
* Home directories.
* Login permissions.

Use System Settings or approved directory-management tools to change account properties.

### 🖆 Deleting Users

User accounts can be removed through System Settings.

Before deletion, determine whether the account's home directory and personal data should be retained or removed.

# 🗁 User Sessions and Login Management

### 🖆 Login Sessions

A login session represents an authenticated user's active interaction with the operating system.

A session may be associated with:

* A graphical desktop.
* A terminal.
* An SSH connection.
* A remote desktop connection.
* A background login environment.

### 🖆 Viewing Logged-In Users

Linux and macOS:

```bash
who
```

Display more detailed session information:

```bash
w
```

Inspect the current terminal:

```bash
tty
```

Display the current login name:

```bash
logname
```

### 🖆 Session Termination

Linux provides the `loginctl` utility on systems using systemd-logind.

List sessions:

```bash
loginctl list-sessions
```

Inspect a session:

```bash
loginctl session-status SESSION_ID
```

Terminate a session:

```bash
sudo loginctl terminate-session SESSION_ID
```

Session termination should be performed only after verifying the target session and its active work.

# 🗁 Service and System Accounts

### 🖆 What Are System Accounts?

System accounts represent operating-system components and background services.

Examples include:

```text
root
daemon
www-data
postgres
redis
nobody
```

The actual accounts available depend on the distribution and installed software.

### 🖆 Why Services Use Dedicated Accounts

Running services under dedicated accounts provides process isolation and limits resource access.

For example, a database service should generally not run with unrestricted root privileges.

Benefits include:

* Reduced privilege exposure.
* Separate file ownership.
* Better application isolation.
* Easier auditing.
* Reduced impact of application compromise.

### 🖆 Creating a Service Account

Create a system account on Linux:

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appservice
```

This creates an account intended for service use without a normal home directory or interactive login shell.

### 🖆 Inspecting Service Processes

Display processes with user information:

```bash
ps aux
```

Display process owners:

```bash
ps -eo user,pid,ppid,comm
```

Inspect a service:

```bash
systemctl status nginx
```

The service's configured execution identity can be inspected through its systemd unit configuration.

# 🗁 User Account Security

### 🖆 Strong Authentication

Use strong, unique passwords where password authentication is enabled.

Additional authentication mechanisms may include:

* Multi-factor authentication.
* Hardware security keys.
* Public-key authentication.
* Biometric authentication.
* Centralized identity providers.

### 🖆 Account Locking

Lock accounts when they are no longer required or when security policy requires temporary restriction.

Linux:

```bash
sudo usermod -L alice
```

Windows:

```powershell
Disable-LocalUser -Name "Alice"
```

Account locking behavior depends on the authentication mechanism. For example, locking a Linux password does not necessarily disable every possible authentication method.

### 🖆 Remove Unused Accounts

Unused accounts increase the number of identities that administrators must manage.

Review accounts regularly and remove or disable those that are no longer required.

### 🖆 Restrict Administrative Accounts

Administrative access should be limited to authorized personnel.

Avoid using privileged accounts for routine activities.

### 🖆 Monitor Account Activity

Monitor:

* Successful logins.
* Failed authentication attempts.
* New account creation.
* Password changes.
* Account locking and unlocking.
* Administrative privilege changes.
* Unexpected login sessions.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Your Linux Account

Run:

```bash
whoami
id
getent passwd "$(whoami)"
```

Document:

* Username.
* UID.
* Primary GID.
* Supplementary groups.
* Home directory.
* Login shell.

### 🖆 Exercise: Create a Linux User

Create a test account:

```bash
sudo useradd -m -s /bin/bash labuser
sudo passwd labuser
```

Inspect the account:

```bash
id labuser
getent passwd labuser
```

### 🖆 Exercise: Modify a User Account

Change the account's login shell:

```bash
sudo usermod -s /bin/sh labuser
```

Inspect the updated account:

```bash
getent passwd labuser
```

### 🖆 Exercise: Lock and Unlock an Account

Lock the test account:

```bash
sudo usermod -L labuser
```

Inspect its password status:

```bash
sudo passwd -S labuser
```

Unlock it:

```bash
sudo usermod -U labuser
```

### 🖆 Exercise: Inspect Windows Accounts

Open PowerShell:

```powershell
Get-LocalUser
```

Inspect a selected account:

```powershell
Get-LocalUser -Name "Administrator"
```

Display its SID:

```powershell
Get-LocalUser -Name "Administrator" | Select-Object Name, SID, Enabled
```

### 🖆 Exercise: Inspect User Sessions

On Linux:

```bash
who
w
loginctl list-sessions
```

Identify active sessions and their associated users.

# 🗁 Key Takeaways

* User accounts represent people, applications, services, and automated processes.
* Linux uses numeric UIDs to identify users.
* Windows uses Security Identifiers to identify security principals.
* User accounts contain identity, authentication, and configuration information.
* Linux account information is commonly maintained through `/etc/passwd`, `/etc/shadow`, and related configuration files.
* `useradd`, `usermod`, `userdel`, and `passwd` manage Linux accounts.
* PowerShell provides commands for managing Windows local accounts.
* macOS uses Unix-style user identities and Directory Services.
* Dedicated service accounts improve process isolation.
* Account security requires strong authentication, restricted privileges, and regular auditing.
