# Linux Home Directory (`/home`)

The `/home` directory contains the personal home directories of ordinary users in a Linux system. It provides a dedicated location for user documents, downloads, projects, application settings, personal files, and other user-specific data.

Each ordinary user typically has an individual home directory, such as `/home/alice` or `/home/bob`.

Understanding `/home` is important for user management, permissions, application configuration, backups, storage administration, and multi-user system security.

# 🗁 Understanding the Home Directory

### 🖆 What Is `/home`?

`/home` is a standard directory in the Linux filesystem hierarchy that serves as the parent directory for ordinary users' home directories.

Example:

```text
/
└── home
    ├── alice
    ├── bob
    └── charlie
```

Each user has a separate directory:

```text
/home/alice
/home/bob
/home/charlie
```

Users normally have permission to manage files within their own home directories.

### 🖆 User Home Directory

A home directory is the default working location associated with a user account.

For example, when the user `alice` logs in, the home directory is typically:

```text
/home/alice
```

The shell usually starts in that directory.

Check the current user's home directory:

```bash
echo "$HOME"
```

Display the current user's home directory using `getent`:

```bash
getent passwd "$(whoami)"
```

Display the current working directory:

```bash
pwd
```

The home directory and current working directory are related but are not necessarily the same. A user can navigate anywhere they have permission to access.

### 🖆 Home Directory vs Home Environment Variable

The `HOME` environment variable stores the current user's home directory path.

Example:

```bash
echo "$HOME"
```

Possible output:

```text
/home/alice
```

The shell expands the tilde (`~`) into the current user's home directory.

Examples:

```bash
cd ~
cd ~/Documents
ls ~/Downloads
```

These are generally equivalent to:

```bash
cd /home/alice
cd /home/alice/Documents
ls /home/alice/Downloads
```

The actual path depends on the account configuration.

### 🖆 Root User's Home Directory

The root user has a separate home directory:

```text
/root
```

It is not normally located inside `/home`.

Compare:

| Path | Purpose |
|---|---|
| `/home/alice` | Home directory for user `alice` |
| `/home/bob` | Home directory for user `bob` |
| `/root` | Home directory for the root account |

Inspect root account configuration:

```bash
getent passwd root
```

# 🗁 Home Directory Structure

### 🖆 Typical Home Directory Layout

A typical Linux home directory may contain:

```text
/home/alice/
├── Desktop/
├── Documents/
├── Downloads/
├── Music/
├── Pictures/
├── Public/
├── Templates/
├── Videos/
├── Projects/
└── .config/
```

Not every distribution creates all these directories automatically.

Their presence often depends on the desktop environment, user configuration, and installed applications.

### 🖆 Documents

The `Documents` directory is commonly used for personal documents and text-based files.

Example:

```text
/home/alice/Documents/
├── reports/
├── notes/
├── invoices/
└── specifications/
```

Access it:

```bash
cd ~/Documents
```

### 🖆 Downloads

The `Downloads` directory commonly stores files downloaded from browsers, package websites, and other applications.

Example:

```text
/home/alice/Downloads/
├── archive.zip
├── installer.deb
└── documentation.pdf
```

Inspect downloaded files:

```bash
ls -lah ~/Downloads
```

### 🖆 Desktop

The `Desktop` directory is commonly used by graphical desktop environments to store desktop items.

Example:

```text
/home/alice/Desktop/
├── project-folder/
└── shortcut.desktop
```

Its actual behavior depends on the desktop environment and user configuration.

### 🖆 Pictures, Music, and Videos

These directories organize personal media:

```text
/home/alice/Pictures/
/home/alice/Music/
/home/alice/Videos/
```

Applications may use these locations as default media directories.

### 🖆 Projects

Developers commonly organize source code and development work inside a dedicated project directory.

Example:

```text
/home/alice/Projects/
├── website/
├── backend-api/
├── automation/
└── experiments/
```

Access it:

```bash
mkdir -p ~/Projects
cd ~/Projects
```

A project directory can contain source code, configuration, documentation, tests, and build artifacts.

### 🖆 Hidden Files and Directories

Linux uses a leading dot to indicate hidden files and directories in ordinary directory listings.

Examples:

```text
~/.bashrc
~/.profile
~/.gitconfig
~/.ssh/
~/.config/
~/.local/
~/.cache/
```

List hidden entries:

```bash
ls -la ~
```

The dot prefix is a naming convention. It does not provide security or access control.

# 🗁 Important Hidden Directories

### 🖆 `~/.config` — User Application Configuration

The `~/.config` directory commonly stores per-user application configuration.

It follows the XDG Base Directory Specification.

Examples:

```text
~/.config/
├── git/
├── gtk-3.0/
├── Code/
├── chromium/
└── application-name/
```

Applications may store settings, preferences, and other configuration data here.

Inspect:

```bash
ls -lah ~/.config
```

### 🖆 `~/.local` — User-Specific Data and Applications

The `~/.local` directory commonly contains user-specific application data.

Typical structure:

```text
~/.local/
├── bin/
├── share/
└── state/
```

Common purposes:

| Directory | Purpose |
|---|---|
| `~/.local/bin` | User-installed executable commands |
| `~/.local/share` | Persistent user-specific application data |
| `~/.local/state` | Application state data |

Inspect:

```bash
ls -lah ~/.local
```

### 🖆 `~/.cache` — User Application Cache

The `~/.cache` directory stores temporary or regenerable application cache data.

Examples include:

* Browser caches.
* Thumbnail caches.
* Build caches.
* Application-generated temporary data.

Inspect cache usage:

```bash
du -sh ~/.cache
```

List large cache directories:

```bash
du -h --max-depth=1 ~/.cache 2>/dev/null | sort -h
```

Cache data is generally designed to be regenerated, but deleting it may cause applications to rebuild data or lose cached state.

### 🖆 `~/.ssh` — SSH Configuration and Keys

The `~/.ssh` directory contains user-specific SSH configuration, known hosts, and key files.

Example:

```text
~/.ssh/
├── config
├── known_hosts
├── id_ed25519
└── id_ed25519.pub
```

Common files:

| File | Purpose |
|---|---|
| `config` | SSH client configuration |
| `known_hosts` | Previously trusted SSH server host keys |
| `id_ed25519` | Example private key |
| `id_ed25519.pub` | Corresponding public key |

Inspect directory permissions:

```bash
ls -ld ~/.ssh
```

Typical permissions:

```text
drwx------ 
```

Private keys should have restrictive permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Never expose private keys in source repositories, public documentation, or shared directories.

### 🖆 `~/.bashrc` — Bash Interactive Shell Configuration

The `.bashrc` file configures interactive Bash shells.

It may contain:

* Shell aliases.
* Environment variables.
* Command prompt configuration.
* Shell functions.
* Completion settings.

Inspect it:

```bash
cat ~/.bashrc
```

Edit it:

```bash
nano ~/.bashrc
```

Apply changes to the current shell:

```bash
source ~/.bashrc
```

The exact shell startup behavior depends on whether the shell is interactive, login, or non-login.

### 🖆 `~/.profile` — Login Environment Configuration

The `.profile` file is commonly used to configure environment variables and commands for login sessions.

Example:

```bash
export EDITOR=nano
export PATH="$HOME/.local/bin:$PATH"
```

Inspect it:

```bash
cat ~/.profile
```

Bash may also use files such as `.bash_profile` or `.bash_login` depending on which startup files exist.

### 🖆 `~/.gitconfig` — Git User Configuration

Git commonly stores user-specific configuration in:

```text
~/.gitconfig
```

Example:

```ini
[user]
    name = Alice Developer
    email = alice@example.com

[init]
    defaultBranch = main
```

Inspect configuration:

```bash
git config --global --list
```

Display the configuration file:

```bash
cat ~/.gitconfig
```

# 🗁 Home Directory Environment Variables

### 🖆 `$HOME`

`HOME` identifies the current user's home directory.

```bash
echo "$HOME"
```

Use it in scripts:

```bash
CONFIG_FILE="$HOME/.config/myapp/config.json"
```

### 🖆 `$USER`

`USER` commonly identifies the current username.

```bash
echo "$USER"
```

It is an environment variable, so its value can differ from the result of querying the operating system's user database.

For authoritative identity information, use:

```bash
id
whoami
getent passwd "$(whoami)"
```

### 🖆 `$PWD`

`PWD` identifies the current working directory in the shell environment.

```bash
echo "$PWD"
```

Compare it with:

```bash
pwd
```

### 🖆 `$XDG_CONFIG_HOME`

The XDG Base Directory Specification defines environment variables for organizing user-specific data.

`XDG_CONFIG_HOME` identifies the user's configuration directory.

Its default is:

```text
~/.config
```

Inspect:

```bash
echo "${XDG_CONFIG_HOME:-$HOME/.config}"
```

### 🖆 `$XDG_DATA_HOME`

`XDG_DATA_HOME` identifies the user's persistent application data directory.

Its default is:

```text
~/.local/share
```

Inspect:

```bash
echo "${XDG_DATA_HOME:-$HOME/.local/share}"
```

### 🖆 `$XDG_CACHE_HOME`

`XDG_CACHE_HOME` identifies the user's application cache directory.

Its default is:

```text
~/.cache
```

Inspect:

```bash
echo "${XDG_CACHE_HOME:-$HOME/.cache}"
```

### 🖆 `$XDG_STATE_HOME`

`XDG_STATE_HOME` identifies the user's application state directory.

Its default is:

```text
~/.local/state
```

Inspect:

```bash
echo "${XDG_STATE_HOME:-$HOME/.local/state}"
```

# 🗁 Home Directory Ownership and Permissions

### 🖆 Home Directory Ownership

A user's home directory is generally owned by that user.

Inspect ownership:

```bash
ls -ld ~
```

Inspect numeric ownership:

```bash
stat -c '%U:%G %u:%g %n' ~
```

Example:

```text
alice:alice 1000:1000 /home/alice
```

The UID and GID values depend on the system's account configuration.

### 🖆 Home Directory Permissions

A common home directory permission mode is `0755` or `0750`, depending on the distribution and security policy.

Inspect:

```bash
stat -c '%A %a %U:%G' ~
```

Example:

```text
drwxr-x--- 750 alice:alice
```

Permission interpretation:

| Permission | Meaning |
|---|---|
| Owner `rwx` | Owner can list, create, remove, and traverse |
| Group `r-x` | Group can list and traverse |
| Others `---` | Other users have no access |

A more restrictive home directory mode is:

```bash
chmod 700 ~
```

This restricts access to the directory owner.

### 🖆 File Ownership Inside Home

Files created by a user are normally owned by that user.

Create an example file:

```bash
touch ~/example.txt
```

Inspect ownership:

```bash
ls -l ~/example.txt
```

Inspect detailed metadata:

```bash
stat ~/example.txt
```

### 🖆 Change Home Directory Ownership

Administrators may need to correct ownership after account migration or file restoration.

Example:

```bash
sudo chown alice:alice /home/alice
```

Change ownership recursively:

```bash
sudo chown -R alice:alice /home/alice
```

Recursive ownership changes should be applied carefully because they can affect SSH keys, application data, mounted filesystems, and files intentionally owned by other accounts.

### 🖆 Set Default Permissions with Umask

The `umask` determines which permission bits are removed from the default permissions requested when new files and directories are created.

Display the current value:

```bash
umask
```

Example:

```text
0022
```

Inspect symbolically:

```bash
umask -S
```

A common result is:

```text
u=rwx,g=rx,o=rx
```

For typical file creation:

* Requested file permissions: `0666`
* Requested directory permissions: `0777`

With umask `0022`, the resulting permissions are commonly:

* Files: `0644`
* Directories: `0755`

The actual result also depends on application behavior and filesystem rules.

# 🗁 Home Directory and User Management

### 🖆 Identify User Home Directories

The system account database stores each user's home directory.

Query the account database:

```bash
getent passwd
```

Display usernames and home directories:

```bash
getent passwd | awk -F: '{print $1, $6}'
```

Query a specific user:

```bash
getent passwd alice
```

### 🖆 Create a User with a Home Directory

Create a new user:

```bash
sudo useradd -m alice
```

The `-m` option requests creation of the home directory.

Set the password:

```bash
sudo passwd alice
```

On Debian-based systems, an interactive alternative is:

```bash
sudo adduser alice
```

### 🖆 Delete a User and Their Home Directory

Delete a user account while retaining the home directory:

```bash
sudo userdel alice
```

Delete the account and its home directory:

```bash
sudo userdel -r alice
```

The recursive deletion option can permanently remove user data. Verify the target account and preserve required data before using it.

### 🖆 Change a User's Home Directory

A user's home directory can be changed using `usermod`.

Example:

```bash
sudo usermod -d /home/alice-new alice
```

Move existing home contents as well:

```bash
sudo usermod -d /home/alice-new -m alice
```

Verify the account configuration:

```bash
getent passwd alice
```

The new directory must have appropriate ownership and permissions.

# 🗁 Home Directory Storage Management

### 🖆 Measure Home Directory Usage

Measure the current user's home directory:

```bash
du -sh ~
```

Measure all users' home directories:

```bash
sudo du -sh /home/*
```

Display directory usage one level deep:

```bash
du -h --max-depth=1 ~ | sort -h
```

### 🖆 Identify Large Files

Find files larger than 100 MB:

```bash
find ~ -type f -size +100M -print
```

Find the largest files:

```bash
du -ah ~ 2>/dev/null | sort -h | tail -20
```

### 🖆 Check Home Filesystem Capacity

Check the filesystem containing the home directory:

```bash
df -h ~
```

Inspect its mount:

```bash
findmnt -T ~
```

The home directory may be part of the root filesystem or mounted from a separate disk, partition, network share, or logical volume.

### 🖆 Separate `/home` Filesystem

Administrators sometimes place `/home` on a separate filesystem.

Example layout:

```text
Disk
├── Root filesystem
│   ├── /
│   ├── /etc
│   ├── /usr
│   └── /var
│
└── Home filesystem
    └── /home
        ├── alice
        └── bob
```

Benefits include:

* Independent home-directory capacity management.
* Easier user-data backup.
* Better separation between system and personal data.
* More flexible operating system reinstallation.
* Potentially different mount options.

A separate `/home` filesystem still requires proper mounting and permissions.

### 🖆 Network Home Directories

In centralized environments, home directories may be hosted on network storage.

Common technologies include:

* NFS.
* SMB/CIFS.
* Network-attached storage.
* Distributed filesystems.

Example NFS mount:

```bash
sudo mount -t nfs server.example.com:/exports/home /home
```

Network home directories allow users to access centrally managed data from multiple systems, depending on authentication and network configuration.

# 🗁 Home Directory Backup and Recovery

### 🖆 Backup User Data

A simple backup using `tar`:

```bash
tar -czf alice-home-backup.tar.gz -C /home alice
```

This creates a compressed archive containing the `alice` directory.

List archive contents:

```bash
tar -tzf alice-home-backup.tar.gz
```

Extract the backup:

```bash
tar -xzf alice-home-backup.tar.gz -C /restore
```

### 🖆 Synchronize Home Directories

Use `rsync` to copy user data:

```bash
rsync -aHAX --info=progress2 /home/alice/ /backup/alice/
```

Important options:

| Option | Purpose |
|---|---|
| `-a` | Archive mode |
| `-H` | Preserve hard links |
| `-A` | Preserve ACLs |
| `-X` | Preserve extended attributes |
| `--info=progress2` | Display overall transfer progress |

Preservation options may depend on the source filesystem, destination filesystem, and available privileges.

### 🖆 Restore Home Directory Ownership

After restoring user data, inspect ownership:

```bash
sudo ls -lah /home/alice
```

Correct ownership if necessary:

```bash
sudo chown -R alice:alice /home/alice
```

Verify permissions on sensitive directories:

```bash
sudo chmod 700 /home/alice/.ssh
sudo chmod 600 /home/alice/.ssh/id_ed25519
```

Do not blindly apply recursive permission changes to every file because different files may require different access modes.

# 🗁 Home Directory and Software Development

### 🖆 Source Code Organization

Developers frequently maintain repositories under their home directory.

Example:

```text
/home/alice/Projects/
├── frontend/
│   ├── package.json
│   └── src/
├── backend/
│   ├── package.json
│   └── src/
└── infrastructure/
    ├── Dockerfile
    └── compose.yaml
```

Create a project directory:

```bash
mkdir -p ~/Projects
```

Clone a repository:

```bash
git clone https://example.com/team/application.git ~/Projects/application
```

### 🖆 User-Level Executables

Personal scripts and executable programs can be installed under:

```text
~/.local/bin
```

Create the directory:

```bash
mkdir -p ~/.local/bin
```

Add it to the current shell's path:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

To make the change persistent, configure the appropriate shell startup file.

### 🖆 Language and Package Manager Data

Development tools frequently store user-level data and caches under the home directory.

Examples include:

```text
~/.npm/
/~/.cache/pip/
/~/.cargo/
/~/.rustup/
/~/.gradle/
/~/.m2/
```

The exact locations depend on the tool and its configuration.

Inspect disk usage:

```bash
du -sh ~/.npm ~/.cache ~/.cargo ~/.gradle 2>/dev/null
```

Large development caches can consume significant disk space.

### 🖆 Containers and Virtualization Data

Some container and virtualization tools store user-specific configuration and data under the home directory.

Examples may include:

```text
~/.docker/
/~/.config/containers/
/~/.local/share/containers/
```

The actual location depends on the runtime and storage configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore Your Home Directory

Run:

```bash
echo "$HOME"
pwd
ls -lah ~
find ~ -maxdepth 1 -type d
```

Identify ordinary directories and hidden directories.

### 🖆 Exercise: Inspect XDG Directories

Run:

```bash
for name in CONFIG DATA CACHE STATE; do
    var="XDG_${name}_HOME"
    printf '%-20s %s\n' "$var" "${!var:-default}"
done
```

Compare the environment variables with their specification defaults:

```text
XDG_CONFIG_HOME  ~/.config
XDG_DATA_HOME    ~/.local/share
XDG_CACHE_HOME   ~/.cache
XDG_STATE_HOME   ~/.local/state
```

### 🖆 Exercise: Inspect Permissions

Run:

```bash
ls -ld ~
ls -ld ~/.ssh
stat -c '%A %U:%G %n' ~/.ssh 2>/dev/null
```

Explain why SSH directories and private keys require restrictive permissions.

### 🖆 Exercise: Measure Home Directory Usage

Run:

```bash
du -sh ~
du -h --max-depth=1 ~ 2>/dev/null | sort -h
df -h ~
```

Identify the largest directories and compare their size with available filesystem capacity.

### 🖆 Exercise: Create a Development Workspace

Create this structure:

```text
~/Projects/
├── frontend/
├── backend/
├── scripts/
└── documentation/
```

Use:

```bash
mkdir -p ~/Projects/{frontend,backend,scripts,documentation}
tree ~/Projects
```

If `tree` is unavailable:

```bash
find ~/Projects -print
```

### 🖆 Exercise: Create a Home Directory Backup

Create a backup of a test directory:

```bash
mkdir -p ~/backup-lab
echo "Linux home directory exercise" > ~/backup-lab/notes.txt

tar -czf ~/backup-lab.tar.gz -C "$HOME" backup-lab
```

Inspect the archive:

```bash
tar -tzf ~/backup-lab.tar.gz
```

Extract it into another directory:

```bash
mkdir -p ~/restore-lab
tar -xzf ~/backup-lab.tar.gz -C ~/restore-lab
```

Verify the restored file:

```bash
cat ~/restore-lab/backup-lab/notes.txt
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of `/home`?
2. What is the difference between `/home/alice` and `/root`?
3. What does the `$HOME` environment variable represent?
4. What does the tilde (`~`) represent?
5. Why are files beginning with a dot considered hidden?
6. What is the purpose of `~/.config`?
7. Where does the XDG specification place user cache data by default?
8. What information is commonly stored in `~/.ssh`?
9. Why should SSH private keys have restrictive permissions?
10. What is the purpose of `.bashrc`?
11. What is the difference between `~/.local/share` and `~/.cache`?
12. How can you identify a user's configured home directory?
13. What does `useradd -m` do?
14. How can you measure home directory disk usage?
15. What are the advantages of a separate `/home` filesystem?
16. Why might a developer maintain projects under `~/Projects`?
17. What is the purpose of `rsync` when backing up home directories?
18. What can happen if a restored home directory has incorrect ownership?

# 🗁 Key Takeaways

* `/home` is the parent directory for ordinary users' home directories.
* Each user typically has a separate home directory such as `/home/alice`.
* The root user's home directory is `/root`.
* `$HOME` identifies the current user's home directory.
* `~` is shell shorthand for the current user's home directory.
* Hidden user configuration files and directories begin with a dot.
* `~/.config` stores application configuration.
* `~/.local/share` stores persistent user application data.
* `~/.cache` stores regenerable application cache data.
* `~/.ssh` contains SSH client configuration, host records, and key files.
* Home directory ownership and permissions are essential to user isolation.
* Separate `/home` filesystems support independent storage management and backup.
* `tar` and `rsync` are useful tools for backing up user data.
