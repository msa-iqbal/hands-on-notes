# Linux Optional Application Software Directory (`/opt`)

The `/opt` directory is a standard Linux filesystem location intended for optional application software and add-on packages.

It is commonly used to install third-party applications, vendor-provided software, self-contained application bundles, and software that is maintained separately from the Linux distribution's standard package directories.

Unlike `/usr/bin`, which commonly contains distribution-managed executables, `/opt` often contains applications organized into their own directories.

Understanding `/opt` helps Linux administrators organize third-party software, manage application versions, and separate vendor applications from operating system components.

# 🗁 Understanding `/opt`

### 🖆 What Is `/opt`?

`/opt` stands for optional software.

It provides a standard location for installing add-on application packages.

Typical structure:

```text
/opt/
├── google/
│   └── chrome/
├── microsoft/
│   └── vscode/
├── vendor/
│   └── application/
├── application-a/
└── application-b/
```

The actual contents depend on the software installed and the installation method.

### 🖆 Why Is `/opt` Used?

Applications installed under `/opt` are often maintained independently of the operating system's core software.

Common use cases include:

* Third-party enterprise applications.
* Vendor-distributed software.
* Self-contained application installations.
* Commercial software packages.
* Software requiring a dedicated directory structure.
* Applications installed outside the distribution package manager.

For example:

```text
/opt/myapp/
├── bin/
├── lib/
├── config/
├── plugins/
└── README.md
```

An application can keep its executable files, libraries, plugins, and supporting resources together.

### 🖆 `/opt` vs `/usr`

| Characteristic | `/opt` | `/usr` |
|---|---|---|
| Primary purpose | Optional add-on software | Installed system software and shared resources |
| Typical organization | Application-specific directories | Shared standard hierarchy |
| Software source | Often third-party vendors | Commonly distribution packages |
| Example | `/opt/vendor/app/` | `/usr/bin/git` |
| Management | Vendor installer or administrator | Usually package manager |

### 🖆 `/opt` vs `/usr/local`

Both locations can contain locally managed software, but they serve different organizational conventions.

| Directory | Typical purpose |
|---|---|
| `/opt` | Add-on software packages, often organized per application |
| `/usr/local` | Software installed locally by the system administrator |
| `/usr` | Distribution-managed software and shared resources |

Examples:

```text
/opt/vendor/application/
/usr/local/bin/custom-tool
/usr/local/lib/custom-library/
```

### 🖆 `/opt` vs `/home`

`/opt` stores application software, while `/home` stores user-specific files.

```text
/opt/application/       Shared application installation
/home/alice/            Alice's personal files
/home/bob/              Bob's personal files
```

Applications under `/opt` may be accessible to multiple users, depending on permissions and application configuration.

# 🗁 Typical `/opt` Directory Structure

### 🖆 Vendor-Based Organization

Some vendors use their company or product name as the first directory.

Example:

```text
/opt/
└── vendor/
    └── application/
        ├── bin/
        ├── lib/
        ├── config/
        ├── plugins/
        └── share/
```

This structure separates software from different vendors.

### 🖆 Application-Based Organization

An application can also have its own top-level directory.

Example:

```text
/opt/
├── application-a/
│   ├── bin/
│   ├── lib/
│   └── share/
└── application-b/
    ├── bin/
    ├── lib/
    └── config/
```

This is useful when an application is distributed as a self-contained package.

### 🖆 Version-Based Organization

Some administrators maintain multiple application versions.

Example:

```text
/opt/
└── myapp/
    ├── 1.0.0/
    ├── 1.1.0/
    └── 2.0.0/
```

An administrator can use a symbolic link to select the active version:

```text
/opt/myapp/current -> /opt/myapp/2.0.0
```

Inspect the link:

```bash
ls -l /opt/myapp/current
```

Resolve its target:

```bash
readlink -f /opt/myapp/current
```

This approach can simplify application upgrades and rollbacks.

### 🖆 Application-Specific Subdirectories

A typical application may organize its installation like this:

| Directory | Responsibility |
|---|---|
| `bin/` | Executable programs |
| `lib/` | Application libraries |
| `config/` | Application configuration, if packaged there |
| `plugins/` | Optional plugins |
| `share/` | Shared application resources |
| `docs/` | Documentation |
| `logs/` | Application logs, if intentionally stored there |

The exact layout is application-specific.

For system-wide configuration and operational data, Linux applications commonly use `/etc` and `/var` rather than keeping all writable data inside `/opt`.

# 🗁 Installing Software Under `/opt`

### 🖆 Create an Application Directory

Create a directory for an application:

```bash
sudo mkdir -p /opt/myapp
```

Inspect it:

```bash
ls -ld /opt/myapp
```

### 🖆 Extract a Software Archive

Suppose a vendor provides a compressed archive:

```text
myapp-1.0.0-linux-x64.tar.gz
```

Create an installation directory:

```bash
sudo mkdir -p /opt/myapp/1.0.0
```

Extract the archive:

```bash
sudo tar -xzf myapp-1.0.0-linux-x64.tar.gz \
    -C /opt/myapp/1.0.0
```

Inspect the extracted files:

```bash
sudo ls -lah /opt/myapp/1.0.0/
```

The archive's internal structure determines whether an additional directory level is created.

### 🖆 Set Application Ownership

If an application is intended to be shared by users and managed by administrators, root ownership is common:

```bash
sudo chown -R root:root /opt/myapp
```

Set appropriate directory and file permissions:

```bash
sudo find /opt/myapp -type d -exec chmod 755 {} \;
sudo find /opt/myapp -type f -exec chmod 644 {} \;
```

Executable files need executable permissions. For example:

```bash
sudo chmod 755 /opt/myapp/1.0.0/bin/myapp
```

Do not apply blanket permissions without considering the application's requirements.

### 🖆 Create a Version Selection Symlink

Create a symbolic link to the active version:

```bash
sudo ln -sfn /opt/myapp/1.0.0 /opt/myapp/current
```

Inspect it:

```bash
ls -l /opt/myapp/
```

Run the application:

```bash
/opt/myapp/current/bin/myapp
```

### 🖆 Add the Application to PATH

For system-wide command access, create a small launcher or symbolic link under `/usr/local/bin`.

Example:

```bash
sudo ln -sfn /opt/myapp/current/bin/myapp \
    /usr/local/bin/myapp
```

Verify:

```bash
command -v myapp
```

Execute:

```bash
myapp
```

This keeps the application installation under `/opt` while exposing its command through a standard executable search path.

### 🖆 Remove an Application

If the application was installed manually, removal may involve deleting its installation directory and launcher.

First inspect the paths:

```bash
readlink -f /usr/local/bin/myapp
ls -lah /opt/myapp/
```

Remove the launcher:

```bash
sudo rm /usr/local/bin/myapp
```

Remove the installation only after verifying that the directory contains no required data:

```bash
sudo rm -r /opt/myapp
```

If the software was installed by a package manager, use that package manager for removal instead.

# 🗁 Software Commonly Found Under `/opt`

### 🖆 Third-Party Enterprise Applications

Enterprise software may use `/opt` to maintain a dedicated installation directory.

Examples include:

* Monitoring platforms.
* Backup applications.
* Database management tools.
* Enterprise agents.
* Vendor-specific management software.

Example:

```text
/opt/monitoring-agent/
/opt/backup-client/
/opt/vendor-platform/
```

### 🖆 Development Tools

Some development tools are distributed as standalone archives rather than through the operating system package manager.

Example:

```text
/opt/development-tool/
├── bin/
├── lib/
└── plugins/
```

An administrator can install the software under `/opt` and expose its executable through `/usr/local/bin`.

### 🖆 IDE and Developer Applications

Some vendor installers place application files under `/opt`.

For example, certain Linux installations of Visual Studio Code use:

```text
/opt/
└── visual-studio-code/
```

The exact installation location depends on the distribution package and installation method.

### 🖆 Database and Server Tools

Some database-related tools and vendor applications can be installed under `/opt`.

However, the database's actual persistent data should be stored in an appropriate data directory, commonly under `/var/lib` or a separately configured storage location.

Keep these responsibilities separate:

```text
/opt/database-tool/       Application installation
/etc/database-tool/      Configuration
/var/lib/database/       Persistent database state
/var/log/database/       Logs
```

# 🗁 Application Configuration and Data Separation

### 🖆 Configuration Under `/etc`

System-wide configuration commonly belongs under `/etc`.

Example:

```text
/etc/myapp/
├── application.yaml
└── database.yaml
```

This allows administrators to manage configuration independently of application binaries.

### 🖆 Persistent Data Under `/var/lib`

Persistent application state commonly belongs under `/var/lib`.

Example:

```text
/var/lib/myapp/
├── database/
├── uploads/
└── state/
```

This separation is important for backups, upgrades, and data migration.

### 🖆 Logs Under `/var/log`

Application logs commonly belong under `/var/log`.

Example:

```text
/var/log/myapp/
├── application.log
├── error.log
└── access.log
```

Log rotation and retention should be configured appropriately.

### 🖆 Runtime Files Under `/run`

Temporary runtime information commonly belongs under `/run`.

Example:

```text
/run/myapp/
├── myapp.pid
└── myapp.sock
```

Runtime files are generally recreated when the application or system starts.

### 🖆 Complete Application Layout

A well-organized application deployment may look like this:

```text
/opt/myapp/                  Application binaries and resources
/etc/myapp/                  System-wide configuration
/var/lib/myapp/              Persistent application data
/var/log/myapp/              Application logs
/run/myapp/                  Runtime state
/usr/local/bin/myapp         Command launcher
```

This layout separates software installation from mutable operational data.

# 🗁 Security and Administration

### 🖆 Directory Ownership

Inspect ownership:

```bash
ls -ld /opt
sudo ls -lah /opt/
```

A typical system-wide application installation is owned by root.

Users should generally have read and execute access where required, but should not have permission to replace application binaries.

### 🖆 Avoid World-Writable Application Directories

Inspect world-writable files and directories:

```bash
sudo find /opt -perm -0002 -print
```

Review each result.

World-writable application directories can allow unauthorized users to modify executable files or supporting resources.

### 🖆 Separate Executable and Writable Data

Do not make the entire application installation writable by the service account simply because the application needs to store data.

Prefer:

```text
/opt/myapp/             Root-managed application files
/var/lib/myapp/         Service-managed persistent data
/var/log/myapp/         Service-managed logs
/run/myapp/             Runtime files
```

Grant write access only to directories that actually require it.

### 🖆 Application Updates

When an application uses versioned directories, an upgrade can be performed by installing a new version alongside the existing one.

Example:

```text
/opt/myapp/
├── 1.0.0/
├── 1.1.0/
└── current -> 1.0.0/
```

After testing version `1.1.0`, update the link:

```bash
sudo ln -sfn /opt/myapp/1.1.0 /opt/myapp/current
```

This can provide a simple rollback path by pointing `current` back to the previous version.

Application compatibility, data migrations, and service restart requirements must still be considered.

### 🖆 Back Up `/opt`

Whether `/opt` needs backup depends on how software is installed.

Consider:

* Whether the software can be downloaded again.
* Whether installation files contain local modifications.
* Whether licenses or activation files are stored there.
* Whether application-specific data is incorrectly stored alongside binaries.
* Whether deployment automation can reproduce the installation.

Persistent application data should have its own backup policy.

# 🗁 Troubleshooting `/opt`

### 🖆 Application Command Not Found

Check whether the executable exists:

```bash
ls -lah /opt/myapp/current/bin/
```

Check whether the executable directory is in `PATH`:

```bash
echo "$PATH"
```

Check the launcher:

```bash
ls -l /usr/local/bin/myapp
```

Check executable permissions:

```bash
test -x /opt/myapp/current/bin/myapp \
    && echo "Executable" \
    || echo "Not executable"
```

### 🖆 Permission Denied

Inspect ownership and permissions:

```bash
namei -l /opt/myapp/current/bin/myapp
```

Check the application file:

```bash
ls -l /opt/myapp/current/bin/myapp
```

Verify that the user has execute permission on the executable and search permission on its parent directories.

### 🖆 Missing Shared Libraries

Inspect dependencies:

```bash
ldd /opt/myapp/current/bin/myapp
```

Look for missing dependencies reported as `not found`.

Check the application's documentation and install the appropriate compatible libraries through the distribution package manager.

### 🖆 Broken Symbolic Link

Inspect the link:

```bash
ls -l /opt/myapp/current
```

Resolve its target:

```bash
readlink -f /opt/myapp/current
```

If the target does not exist, the link is broken.

Recreate it only after verifying the correct application version:

```bash
sudo ln -sfn /opt/myapp/1.1.0 /opt/myapp/current
```

### 🖆 Application Fails After an Upgrade

Check:

```bash
/opt/myapp/current/bin/myapp --version
```

Inspect application logs:

```bash
sudo journalctl -u myapp.service -n 100
```

Compare configuration and application compatibility.

If the previous version remains installed, restoring the previous version link may help, provided any data migrations are compatible with rollback.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore `/opt`

Run:

```bash
ls -lah /opt
find /opt -maxdepth 2 -type d
```

Identify which applications, if any, are installed under `/opt`.

### 🖆 Exercise: Create an Application Directory

Create a test installation:

```bash
sudo mkdir -p /opt/training-app/1.0.0/bin
sudo mkdir -p /opt/training-app/1.0.0/share
```

Inspect the structure:

```bash
tree /opt/training-app/
```

If `tree` is unavailable, use:

```bash
find /opt/training-app/ -print
```

### 🖆 Exercise: Install a Test Executable

Create a script:

```bash
sudo nano /opt/training-app/1.0.0/bin/training-app
```

Add:

```bash
#!/usr/bin/env bash

echo "Training Application"
echo "Version: 1.0.0"
echo "Installation: /opt/training-app"
```

Set permissions:

```bash
sudo chmod 755 /opt/training-app/1.0.0/bin/training-app
```

Run it:

```bash
/opt/training-app/1.0.0/bin/training-app
```

### 🖆 Exercise: Configure Version Selection

Create the active version link:

```bash
sudo ln -sfn /opt/training-app/1.0.0 \
    /opt/training-app/current
```

Run:

```bash
/opt/training-app/current/bin/training-app
```

Inspect:

```bash
ls -l /opt/training-app/
readlink -f /opt/training-app/current
```

### 🖆 Exercise: Create a System-Wide Launcher

Create a symbolic link:

```bash
sudo ln -sfn \
    /opt/training-app/current/bin/training-app \
    /usr/local/bin/training-app
```

Run:

```bash
command -v training-app
training-app
```

Explain why the executable remains under `/opt` even though the command is accessible through `/usr/local/bin`.

### 🖆 Exercise: Inspect Application Permissions

Run:

```bash
namei -l /opt/training-app/current/bin/training-app
```

Identify:

* Owner of each directory.
* Group ownership.
* Directory permissions.
* Executable permissions.

Explain why parent directory permissions matter.

### 🖆 Exercise: Simulate an Application Upgrade

Create another version:

```bash
sudo mkdir -p /opt/training-app/1.1.0/bin
```

Create a new executable:

```bash
sudo nano /opt/training-app/1.1.0/bin/training-app
```

Add:

```bash
#!/usr/bin/env bash

echo "Training Application"
echo "Version: 1.1.0"
```

Set permissions:

```bash
sudo chmod 755 /opt/training-app/1.1.0/bin/training-app
```

Switch the active version:

```bash
sudo ln -sfn /opt/training-app/1.1.0 \
    /opt/training-app/current
```

Verify:

```bash
training-app
```

Explain how this arrangement can support application upgrades and rollbacks.

### 🖆 Exercise: Clean Up the Test Application

Remove the test launcher:

```bash
sudo rm /usr/local/bin/training-app
```

Remove the test installation:

```bash
sudo rm -r /opt/training-app
```

Verify:

```bash
ls -lah /opt/
command -v training-app
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of `/opt`?
2. Why is `/opt` commonly used for third-party software?
3. What is the difference between `/opt` and `/usr`?
4. What is the difference between `/opt` and `/usr/local`?
5. How can applications organize their files under `/opt`?
6. Why might an application maintain multiple version directories?
7. What is the purpose of a `current` symbolic link?
8. How can an executable installed under `/opt` be made available through `PATH`?
9. Why should application configuration generally be separated into `/etc`?
10. Where should persistent application data normally be stored?
11. Where should application logs normally be stored?
12. Why should application directories not be world-writable?
13. What does `namei -l` help inspect?
14. How can you identify missing shared library dependencies?
15. What causes a symbolic link to become broken?
16. Why should application upgrades be tested before switching the active version?
17. What is the difference between application binaries and application state?
18. Why should database files not automatically be stored inside `/opt`?
19. How can an administrator roll back a version-based installation?
20. Which parts of an `/opt` application installation should be included in a backup strategy?

# 🗁 Key Takeaways

* `/opt` is intended for optional application software and add-on packages.
* Third-party applications commonly use dedicated directories under `/opt`.
* `/opt` keeps application installations separate from distribution-managed software.
* `/usr/local` is commonly used for locally installed commands and libraries.
* Version-based directories and symbolic links can simplify application upgrades.
* `/usr/local/bin` can expose executables installed under `/opt`.
* System-wide configuration commonly belongs under `/etc`.
* Persistent application data commonly belongs under `/var/lib`.
* Application logs commonly belong under `/var/log`.
* Runtime files commonly belong under `/run`.
* Application binaries should not be writable by untrusted users.
* `ls`, `readlink`, `namei`, `file`, and `ldd` help troubleshoot installations.
* Separating binaries, configuration, data, and logs improves deployment and maintenance.
