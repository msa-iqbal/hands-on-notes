# Linux System Configuration Directory (`/etc`)

The `/etc` directory contains system-wide configuration files and directories used by Linux and its installed applications.

It is one of the most important directories in Linux administration because it controls many aspects of system behavior, including user accounts, networking, hostname resolution, storage mounting, authentication, services, scheduled tasks, and security.

Unlike `/var`, which stores changing operational data, `/etc` primarily stores configuration that defines how the system and its applications should operate.

# 🗁 Understanding `/etc`

### 🖆 What Is `/etc`?

`/etc` is the standard location for system-wide configuration files.

Typical structure:

```text
/etc/
├── hostname
├── hosts
├── fstab
├── passwd
├── group
├── shadow
├── sudoers
├── os-release
├── environment
├── profile
├── ssh/
├── systemd/
├── network/
├── cron.d/
├── security/
├── apt/
└── nginx/
```

The exact contents depend on the Linux distribution, installed software, and system configuration.

### 🖆 Why Is `/etc` Important?

The `/etc` directory controls or influences:

* User and group account configuration.
* System hostname and host resolution.
* Network interface configuration.
* Filesystem mounting.
* Authentication and authorization.
* SSH server and client configuration.
* Service configuration.
* Package manager behavior.
* Scheduled tasks.
* Logging configuration.
* Security policies.

Incorrect configuration can cause services to fail, prevent users from logging in, disrupt networking, or make the system unable to boot.

### 🖆 Configuration File Characteristics

Files under `/etc` are generally text-based configuration files.

Examples:

```bash
cat /etc/hostname
cat /etc/hosts
cat /etc/fstab
cat /etc/os-release
```

Some applications use structured formats such as:

* INI-style configuration.
* YAML.
* JSON.
* XML.
* Shell environment files.
* Application-specific configuration formats.

### 🖆 Configuration vs Application Data

Configuration and application data have different responsibilities.

| Location | Purpose | Example |
|---|---|---|
| `/etc` | System and application configuration | `/etc/ssh/sshd_config` |
| `/var/lib` | Persistent application state | `/var/lib/dpkg/` |
| `/var/log` | Logs and diagnostic records | `/var/log/auth.log` |
| `/usr/bin` | Executable programs | `/usr/bin/ssh` |
| `/home` | User-specific files and settings | `/home/alice/.config/` |

An application may use configuration from `/etc` while storing its operational data under `/var/lib`.

# 🗁 Important Configuration Files

### 🖆 `/etc/hostname` — System Hostname

The `/etc/hostname` file stores the system's configured hostname on many Linux distributions.

Inspect it:

```bash
cat /etc/hostname
```

Example:

```text
web-server-01
```

Display the currently active hostname:

```bash
hostname
```

Display detailed hostname information:

```bash
hostnamectl
```

Change the hostname using systemd:

```bash
sudo hostnamectl set-hostname web-server-01
```

Verify:

```bash
hostnamectl
cat /etc/hostname
```

The active hostname and its persistent configuration should remain consistent.

### 🖆 `/etc/hosts` — Local Hostname Resolution

The `/etc/hosts` file provides static mappings between IP addresses and hostnames.

Example:

```text
127.0.0.1       localhost
127.0.1.1       web-server-01
192.168.1.10    database.internal
192.168.1.20    api.internal
```

Each entry generally contains:

```text
IP_ADDRESS    HOSTNAME    ALIASES
```

Test hostname resolution:

```bash
getent hosts localhost
getent hosts database.internal
```

Inspect the file:

```bash
cat /etc/hosts
```

Applications commonly use the system name service configuration to determine how hostname resolution is performed.

### 🖆 `/etc/resolv.conf` — DNS Resolver Configuration

The `/etc/resolv.conf` file traditionally specifies DNS resolver settings.

Example:

```text
nameserver 192.168.1.1
nameserver 1.1.1.1
search internal.example.com
```

Important directives:

| Directive | Purpose |
|---|---|
| `nameserver` | DNS resolver address |
| `search` | Search domains |
| `domain` | Default domain |

Inspect it:

```bash
cat /etc/resolv.conf
```

Check DNS resolution:

```bash
getent hosts example.com
```

On modern systems, `/etc/resolv.conf` may be managed automatically by NetworkManager, `systemd-resolved`, DHCP clients, or another network management service.

Inspect its actual target:

```bash
ls -l /etc/resolv.conf
```

### 🖆 `/etc/fstab` — Filesystem Mount Configuration

The `/etc/fstab` file defines filesystems and mount behavior.

Example:

```text
UUID=1111-2222  /          ext4  defaults  0  1
UUID=3333-4444  /home      ext4  defaults  0  2
UUID=5555-6666  /data      xfs   defaults  0  2
```

The six fields are:

| Field | Meaning |
|---|---|
| 1 | Device, UUID, or filesystem identifier |
| 2 | Mount point |
| 3 | Filesystem type |
| 4 | Mount options |
| 5 | Dump utility setting |
| 6 | Filesystem check order |

Inspect configured filesystems:

```bash
cat /etc/fstab
```

Verify the configuration:

```bash
sudo findmnt --verify
```

Mount configured filesystems:

```bash
sudo mount -a
```

Changes should be validated before rebooting because invalid mount entries can cause boot or recovery problems.

### 🖆 `/etc/passwd` — User Account Information

The `/etc/passwd` file stores account information.

Example:

```text
root:x:0:0:root:/root:/bin/bash
alice:x:1000:1000:Alice Developer:/home/alice:/bin/bash
```

Each line contains seven colon-separated fields:

```text
username:password:UID:GID:GECOS:HOME:SHELL
```

| Field | Purpose |
|---|---|
| Username | Account name |
| Password | Usually `x`, indicating a shadow password entry |
| UID | User ID |
| GID | Primary group ID |
| GECOS | User description |
| HOME | Home directory |
| SHELL | Login shell |

Inspect account entries:

```bash
cat /etc/passwd
```

Query a user:

```bash
getent passwd alice
```

Do not directly modify account records when standard account-management utilities are available.

### 🖆 `/etc/shadow` — Password Authentication Data

The `/etc/shadow` file stores password-related account information, including password hashes and password-aging metadata.

Inspect its permissions:

```bash
sudo ls -l /etc/shadow
```

Display account information:

```bash
sudo getent shadow alice
```

Its fields include:

* Username.
* Password hash or account password status.
* Last password change.
* Minimum password age.
* Maximum password age.
* Warning period.
* Inactivity period.
* Account expiration date.

The password hash field may contain special values indicating locked or otherwise restricted password authentication.

The file must remain protected because it contains sensitive authentication data.

### 🖆 `/etc/group` — Group Information

The `/etc/group` file stores local group definitions.

Example:

```text
root:x:0:
developers:x:1001:alice,bob
admins:x:1002:alice
```

Its fields are:

```text
group_name:password:GID:members
```

Inspect groups:

```bash
cat /etc/group
```

Query a group:

```bash
getent group developers
```

### 🖆 `/etc/gshadow` — Group Security Information

The `/etc/gshadow` file stores protected group-related authentication and administration information.

Inspect permissions:

```bash
sudo ls -l /etc/gshadow
```

Query group security information:

```bash
sudo getent gshadow developers
```

Like `/etc/shadow`, this file should be protected from unauthorized access.

### 🖆 `/etc/sudoers` — Privilege Escalation Configuration

The `/etc/sudoers` file defines which users and groups can execute commands with elevated privileges through `sudo`.

Inspect it:

```bash
sudo visudo -c
```

Open the configuration safely:

```bash
sudo visudo
```

Example rule:

```text
alice ALL=(ALL:ALL) ALL
```

This allows `alice` to execute commands as any user and group on the applicable host.

Group-based configuration commonly includes:

```text
%sudo ALL=(ALL:ALL) ALL
```

The group name varies by distribution; some systems use `wheel`.

Additional rules are commonly stored in:

```text
/etc/sudoers.d/
```

Example:

```bash
sudo visudo -f /etc/sudoers.d/developers
```

Validate configuration after changes:

```bash
sudo visudo -c
```

### 🖆 `/etc/os-release` — Operating System Identification

The `/etc/os-release` file provides operating system identification information.

Example:

```text
NAME="Ubuntu"
VERSION="24.04 LTS"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 24.04 LTS"
VERSION_ID="24.04"
```

Inspect it:

```bash
cat /etc/os-release
```

Extract selected values:

```bash
grep -E '^(NAME|VERSION|ID|PRETTY_NAME)=' /etc/os-release
```

Applications and scripts use this information to identify the operating system and distribution family.

### 🖆 `/etc/environment` — System Environment Variables

The `/etc/environment` file is commonly used to define system-wide environment variables.

Example:

```text
LANG=en_US.UTF-8
EDITOR=nano
```

Inspect it:

```bash
cat /etc/environment
```

Its syntax is not a general shell script. Shell expansion and command substitution should not be assumed to work in this file.

### 🖆 `/etc/profile` — System Login Shell Configuration

The `/etc/profile` file contains system-wide shell initialization settings for login shells.

It may configure:

* Environment variables.
* System-wide command paths.
* Shell startup behavior.
* Login initialization.

Inspect it:

```bash
cat /etc/profile
```

Additional shell-specific configuration may be stored in:

```text
/etc/profile.d/
```

### 🖆 `/etc/shells` — Valid Login Shells

The `/etc/shells` file lists shells considered valid by various system utilities.

Example:

```text
/bin/sh
/bin/bash
/bin/dash
/usr/bin/zsh
```

Inspect it:

```bash
cat /etc/shells
```

Display the current user's configured shell:

```bash
getent passwd "$(whoami)" | cut -d: -f7
```

### 🖆 `/etc/issue` — Pre-Login Identification Message

The `/etc/issue` file contains text displayed by some login terminals before the login prompt.

Inspect it:

```bash
cat /etc/issue
```

Its content and usage depend on the login service and distribution configuration.

### 🖆 `/etc/issue.net` — Network Login Message

The `/etc/issue.net` file may contain a message displayed during network login sessions.

Some SSH server configurations reference this file through the `Banner` directive.

Inspect it:

```bash
cat /etc/issue.net
```

# 🗁 Important Configuration Directories

### 🖆 `/etc/ssh/` — SSH Configuration

This directory contains OpenSSH configuration files.

Typical structure:

```text
/etc/ssh/
├── ssh_config
├── sshd_config
├── ssh_host_ed25519_key
├── ssh_host_ed25519_key.pub
└── ssh_config.d/
```

Important files:

| File | Purpose |
|---|---|
| `ssh_config` | System-wide SSH client configuration |
| `sshd_config` | SSH server configuration |
| `ssh_host_*_key` | SSH server host private keys |
| `ssh_config.d/` | Additional client configuration snippets |

Inspect server configuration:

```bash
sudo cat /etc/ssh/sshd_config
```

Validate SSH server configuration:

```bash
sudo sshd -t
```

Reload the service after validated changes:

```bash
sudo systemctl reload ssh
```

The service name may be `sshd` on some distributions.

### 🖆 `/etc/systemd/` — systemd Configuration

The `/etc/systemd/` directory contains system-wide systemd configuration and administrator-managed overrides.

Examples:

```text
/etc/systemd/
├── system/
├── user/
└── journald.conf
```

System service overrides commonly reside under:

```text
/etc/systemd/system/
```

Inspect service units:

```bash
ls -lah /etc/systemd/system/
```

Reload systemd after changing unit files:

```bash
sudo systemctl daemon-reload
```

Administrator-created configuration under `/etc` commonly takes precedence over distribution-provided configuration under `/usr/lib/systemd/`.

### 🖆 `/etc/network/` — Network Configuration

Some distributions use `/etc/network/` for network interface configuration.

Example:

```text
/etc/network/
└── interfaces
```

A Debian-style configuration might contain:

```text
auto lo
iface lo inet loopback
```

Inspect the directory:

```bash
ls -lah /etc/network/
```

Modern systems may use NetworkManager, Netplan, systemd-networkd, or distribution-specific networking tools instead.

### 🖆 `/etc/netplan/` — Netplan Configuration

Ubuntu systems commonly use Netplan configuration files under:

```text
/etc/netplan/
```

Example YAML configuration:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: true
```

Inspect configuration:

```bash
ls -lah /etc/netplan/
```

Validate and generate configuration:

```bash
sudo netplan generate
```

Apply configuration:

```bash
sudo netplan apply
```

When modifying remote server networking, an incorrect configuration can interrupt connectivity.

### 🖆 `/etc/NetworkManager/` — NetworkManager Configuration

Systems using NetworkManager may store system-wide configuration under:

```text
/etc/NetworkManager/
```

Typical structure:

```text
/etc/NetworkManager/
├── NetworkManager.conf
└── system-connections/
```

Inspect it:

```bash
ls -lah /etc/NetworkManager/
```

NetworkManager connection profiles may contain sensitive authentication information and should have appropriate permissions.

### 🖆 `/etc/cron.d/` — System Scheduled Tasks

The `/etc/cron.d/` directory stores system-wide scheduled task definitions.

Example:

```text
/etc/cron.d/
├── cleanup
└── application-backup
```

A cron entry typically includes:

```text
minute hour day month weekday user command
```

Example:

```text
0 2 * * * root /usr/local/bin/backup.sh
```

Inspect scheduled tasks:

```bash
ls -lah /etc/cron.d/
```

### 🖆 `/etc/cron.daily/`, `/etc/cron.hourly/`, and Other Cron Directories

Cron-related directories can organize scripts by execution frequency.

Common locations:

```text
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

Inspect them:

```bash
ls -lah /etc/cron.daily/
```

Execution is normally managed by cron or a compatible scheduling service.

### 🖆 `/etc/security/` — Security Configuration

The `/etc/security/` directory contains security-related configuration.

Examples:

```text
/etc/security/limits.conf
/etc/security/access.conf
/etc/security/pwquality.conf
```

The exact files depend on installed security components.

For example, `limits.conf` can define resource limits for user sessions.

Inspect:

```bash
sudo cat /etc/security/limits.conf
```

### 🖆 `/etc/pam.d/` — Pluggable Authentication Modules

The `/etc/pam.d/` directory contains PAM configuration files.

PAM controls authentication and related account/session behavior for many Linux services.

Examples:

```text
/etc/pam.d/
├── common-auth
├── common-account
├── common-password
├── common-session
├── login
└── sudo
```

The actual file names vary by distribution.

Inspect a configuration file:

```bash
cat /etc/pam.d/sudo
```

Incorrect PAM configuration can prevent users from authenticating or accessing services.

### 🖆 `/etc/logrotate.d/` — Log Rotation Configuration

The `/etc/logrotate.d/` directory contains application-specific log rotation rules.

Example:

```text
/etc/logrotate.d/
├── nginx
├── rsyslog
└── application
```

A configuration may specify:

* Rotation frequency.
* Number of retained archives.
* Compression.
* File permissions.
* Post-rotation commands.

Inspect it:

```bash
ls -lah /etc/logrotate.d/
```

### 🖆 `/etc/default/` — Default Service Settings

The `/etc/default/` directory is commonly used by Debian-derived systems for default settings of certain services and scripts.

Examples:

```text
/etc/default/grub
/etc/default/cron
```

Inspect it:

```bash
ls -lah /etc/default/
```

Its use varies by distribution and package.

### 🖆 `/etc/apt/` — APT Package Manager Configuration

Debian and Ubuntu systems use `/etc/apt/` for APT configuration and repository definitions.

Typical structure:

```text
/etc/apt/
├── apt.conf.d/
├── sources.list
├── sources.list.d/
├── preferences.d/
└── trusted.gpg.d/
```

Inspect repository configuration:

```bash
cat /etc/apt/sources.list
```

Inspect additional source definitions:

```bash
ls -lah /etc/apt/sources.list.d/
```

Update package metadata:

```bash
sudo apt update
```

Modern installations may use Deb822-style `.sources` files instead of traditional `.list` files.

### 🖆 `/etc/nginx/` — Nginx Configuration

When Nginx is installed through distribution packages, its configuration commonly resides under:

```text
/etc/nginx/
```

Typical structure:

```text
/etc/nginx/
├── nginx.conf
├── conf.d/
├── sites-available/
└── sites-enabled/
```

Inspect the main configuration:

```bash
sudo cat /etc/nginx/nginx.conf
```

Test configuration:

```bash
sudo nginx -t
```

Reload Nginx after validated changes:

```bash
sudo systemctl reload nginx
```

The exact layout depends on the installation method and distribution.

# 🗁 Configuration Management

### 🖆 Configuration File Editing

Configuration files can be edited using terminal-based editors.

Examples:

```bash
sudo nano /etc/hostname
sudo vim /etc/hosts
sudoedit /etc/ssh/sshd_config
```

Use the editor appropriate for the file format and system policy.

### 🖆 Backup Configuration Before Editing

Create a backup:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

Include a timestamp:

```bash
sudo cp /etc/ssh/sshd_config \
    "/etc/ssh/sshd_config.$(date +%F-%H%M%S).bak"
```

Verify the backup:

```bash
ls -lah /etc/ssh/
```

### 🖆 Validate Configuration Before Applying

Different services provide different validation commands.

Examples:

```bash
sudo sshd -t
sudo nginx -t
sudo visudo -c
sudo findmnt --verify
```

Validation helps catch syntax and configuration errors before a service reload or system restart.

### 🖆 Reload vs Restart

A service reload asks the service to reread its configuration, usually without completely terminating the service.

A restart stops and starts the service.

Examples:

```bash
sudo systemctl reload nginx
sudo systemctl restart nginx
```

Not every service supports reload.

Inspect supported service operations:

```bash
systemctl show nginx -p CanReload
```

### 🖆 Configuration Precedence

Some applications load configuration from several locations.

For example:

```text
/usr/lib/application/default.conf
/etc/application/application.conf
/etc/application/conf.d/
~/.config/application/
```

A common convention is:

* Vendor defaults under `/usr/lib`.
* Administrator configuration under `/etc`.
* User configuration under the user's home directory.

The actual precedence rules are application-specific.

### 🖆 Configuration File Permissions

System configuration should have appropriate ownership and access permissions.

Inspect:

```bash
sudo stat /etc/ssh/sshd_config
sudo stat /etc/shadow
sudo stat /etc/sudoers
```

Avoid making sensitive configuration world-writable.

Inspect writable files:

```bash
find /etc -type f -perm -0002 -print
```

This command identifies files with the world-writable permission bit set. Each result should be reviewed in context rather than automatically modified.

# 🗁 Configuration Troubleshooting

### 🖆 Identify Which Configuration a Service Uses

Consult the application's documentation and command-line options.

Examples:

```bash
nginx -V
sshd -T
systemctl cat nginx
```

For SSH, `sshd -T` prints effective server configuration, subject to the relevant options and environment.

### 🖆 Check Configuration File Syntax

Use application-specific validation tools.

Examples:

```bash
sudo nginx -t
sudo sshd -t
sudo visudo -c
```

If no dedicated validation command exists, inspect service documentation and logs.

### 🖆 Inspect Service Logs

Check a systemd service:

```bash
sudo journalctl -u nginx
```

Display recent messages:

```bash
sudo journalctl -u nginx -n 50
```

Follow logs:

```bash
sudo journalctl -u nginx -f
```

Logs can reveal configuration errors, missing files, permission problems, and dependency failures.

### 🖆 Compare Configuration Changes

Use `diff` to compare a backup and current configuration:

```bash
sudo diff -u \
    /etc/ssh/sshd_config.bak \
    /etc/ssh/sshd_config
```

This helps identify unintended changes.

### 🖆 Locate Configuration Files

Search for configuration files under `/etc`:

```bash
find /etc -type f -name "*.conf"
```

Search for a specific setting:

```bash
grep -Rni "PermitRootLogin" /etc/ssh/
```

The recursive search may include files that are not active configuration, so verify which files the application actually loads.

# 🗁 `/etc` and Software Development

### 🖆 Application Configuration Separation

A Linux application commonly separates its executable, configuration, persistent data, and logs.

Example:

```text
/usr/bin/myapp
/etc/myapp/
/var/lib/myapp/
/var/log/myapp/
```

Responsibilities:

| Location | Responsibility |
|---|---|
| `/usr/bin/myapp` | Application executable |
| `/etc/myapp/` | Application configuration |
| `/var/lib/myapp/` | Persistent application state |
| `/var/log/myapp/` | Application logs |

This separation supports package management, upgrades, backups, and administration.

### 🖆 Environment-Specific Configuration

Server applications often require different configuration for development, testing, and production.

For example:

```text
/etc/myapp/
├── application.yaml
├── database.yaml
└── logging.yaml
```

Configuration should be managed so that:

* Secrets are not embedded in source code.
* File permissions restrict sensitive values.
* Production settings are separated from development settings.
* Configuration changes can be reviewed and audited.

### 🖆 Configuration Management Tools

Infrastructure automation tools commonly manage files under `/etc`.

Examples include:

* Ansible.
* Puppet.
* Chef.
* Salt.

A configuration management workflow may:

1. Define the desired configuration.
2. Deploy configuration files.
3. Validate syntax.
4. Restart or reload affected services.
5. Verify service health.

This makes system configuration repeatable across multiple servers.

### 🖆 Version Control for System Configuration

Configuration files can be tracked through version control.

Example:

```bash
git init /root/system-config
```

However, blindly committing the entire `/etc` directory is not advisable.

A safer approach is to track selected configuration files while excluding:

* Password hashes.
* Private keys.
* Credentials.
* Machine-specific secrets.
* Runtime-generated data.

Use access-controlled repositories and secret-management practices.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore `/etc`

Run:

```bash
ls -lah /etc
find /etc -maxdepth 1 -type f
find /etc -maxdepth 1 -type d
```

Identify at least ten important configuration files and directories.

### 🖆 Exercise: Inspect System Identity

Run:

```bash
cat /etc/hostname
cat /etc/os-release
hostnamectl
```

Record the hostname, distribution name, and version.

### 🖆 Exercise: Inspect User Configuration

Run:

```bash
getent passwd
getent group
sudo getent shadow root
```

Compare the purpose of `/etc/passwd`, `/etc/group`, and `/etc/shadow`.

### 🖆 Exercise: Inspect Filesystem Configuration

Run:

```bash
cat /etc/fstab
findmnt --verify
findmnt /
```

Identify the root filesystem entry and any separate mount points.

### 🖆 Exercise: Inspect Network Configuration

Run:

```bash
cat /etc/hosts
cat /etc/resolv.conf
getent hosts localhost
```

Identify the difference between local hostname mappings and DNS resolver configuration.

### 🖆 Exercise: Inspect SSH Configuration

Run:

```bash
ls -lah /etc/ssh/
sudo sshd -t
```

If the OpenSSH server is installed, inspect its effective configuration:

```bash
sudo sshd -T | head -30
```

Identify the difference between client configuration and server configuration.

### 🖆 Exercise: Inspect Sudo Configuration

Run:

```bash
sudo visudo -c
sudo ls -lah /etc/sudoers.d/
```

Explain how the main sudoers file and additional configuration files work together.

### 🖆 Exercise: Create a Configuration Inventory Script

Create `etc-inventory.sh`:

```bash
#!/usr/bin/env bash

CONFIG_FILES=(
    /etc/hostname
    /etc/hosts
    /etc/resolv.conf
    /etc/fstab
    /etc/passwd
    /etc/group
    /etc/os-release
    /etc/environment
    /etc/shells
)

echo "Linux Configuration Inventory"
echo "=============================="

for file in "${CONFIG_FILES[@]}"; do
    if [[ -e "$file" ]]; then
        stat -c '%A %U:%G %n' "$file"
    else
        printf 'Missing: %s\n' "$file"
    fi
done
```

Make it executable:

```bash
chmod +x etc-inventory.sh
```

Run it:

```bash
./etc-inventory.sh
```

### 🖆 Exercise: Back Up a Configuration File

Choose a non-critical configuration file, such as `/etc/hosts`.

Create a backup:

```bash
sudo cp /etc/hosts /etc/hosts.backup
```

Inspect the backup:

```bash
sudo diff -u /etc/hosts /etc/hosts.backup
```

Remove the test backup after completing the exercise:

```bash
sudo rm /etc/hosts.backup
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of `/etc`?
2. What is the difference between `/etc` and `/var`?
3. Which file stores the system hostname?
4. What is the purpose of `/etc/hosts`?
5. What information is stored in `/etc/passwd`?
6. Why is `/etc/shadow` protected?
7. What does `/etc/group` contain?
8. What is the purpose of `/etc/fstab`?
9. What does `/etc/resolv.conf` configure?
10. What is the difference between `ssh_config` and `sshd_config`?
11. What is the purpose of `/etc/sudoers`?
12. Why should `visudo` be used to edit sudoers configuration?
13. What does `/etc/os-release` identify?
14. What is the purpose of `/etc/pam.d/`?
15. What is stored under `/etc/systemd/system/`?
16. What does `/etc/cron.d/` contain?
17. Why should configuration files be backed up before editing?
18. What is the difference between reloading and restarting a service?
19. How can you validate Nginx configuration?
20. Why should sensitive credentials not be committed to configuration repositories?

# 🗁 Key Takeaways

* `/etc` stores system-wide configuration files and directories.
* `/etc/hostname` stores the configured system hostname.
* `/etc/hosts` provides static hostname-to-address mappings.
* `/etc/resolv.conf` contains DNS resolver configuration.
* `/etc/fstab` defines filesystem mounting configuration.
* `/etc/passwd`, `/etc/shadow`, and `/etc/group` contain account-related information.
* `/etc/sudoers` controls sudo authorization.
* `/etc/ssh/` contains SSH client and server configuration.
* `/etc/systemd/` contains systemd configuration and administrator-managed overrides.
* `/etc/pam.d/` contains PAM authentication and session configuration.
* `/etc/apt/` stores APT configuration on Debian-based systems.
* Configuration should be backed up, validated, and tested before being applied.
* Correct permissions and ownership protect critical system configuration.
* Separating configuration from executables, persistent data, and logs improves system administration.
