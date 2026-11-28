# Snap Package Management

Snap is a universal package management and application distribution system developed by Canonical. It allows developers to package applications with their dependencies and distribute them across supported Linux distributions.

Snap packages are called **snaps**. They are self-contained application packages that include the application and many of the libraries or runtime components it needs.

Snap is commonly used in Ubuntu and is also supported by several other Linux distributions.

Unlike traditional APT packages, Snap applications are generally isolated from the host system using security confinement.

# 🗁 What Is Snap?

Snap consists of several components:

| Component | Description |
|---|---|
| `snapd` | Background service that manages snaps |
| `snap` | Command-line interface for managing packages |
| Snap Store | Online application distribution platform |
| Snap package | Application package with its dependencies |
| Snap confinement | Security mechanism that restricts application access |

The `snapd` service manages package installation, updates, removal, and security policies.

Check whether Snap is installed:

```bash
snap version
```

Check the Snap service:

```bash
systemctl status snapd
```

Display the installed Snap packages:

```bash
snap list
```

# 🗁 Snap Architecture

Snap applications use a different packaging model from traditional Debian packages.

A typical Snap installation involves:

1. The user requests an application installation.
2. `snapd` retrieves the package from the Snap Store or another configured source.
3. The package is mounted as a read-only SquashFS filesystem.
4. Snap creates the required application integration.
5. The application runs under its configured confinement policy.
6. `snapd` manages updates and revisions.

Snap packages are normally mounted under:

```text
/snap/
```

Snap application data is stored in locations such as:

```text
/var/snap/
~/snap/
```

The Snap daemon maintains system-level package data under:

```text
/var/lib/snapd/
```

# 🗁 Install Snap on Ubuntu

Snap is normally preinstalled on many Ubuntu desktop installations.

Check whether the Snap command is available:

```bash
snap version
```

If Snap is not installed, update the package index:

```bash
sudo apt update
```

Install Snap daemon:

```bash
sudo apt install snapd
```

Enable and start its service:

```bash
sudo systemctl enable --now snapd
```

Check the service status:

```bash
systemctl status snapd
```

Verify the installation:

```bash
snap version
```

Some distributions use different Snap installation procedures. Follow the distribution's official instructions when installing Snap outside Ubuntu.

# 🗁 Search for Snap Packages

Search the Snap Store for an application:

```bash
snap find firefox
```

Search for a general keyword:

```bash
snap find editor
```

The search results may include:

* Package name
* Version
* Publisher
* Summary
* Other package information

You can also browse applications through the official Snap Store:

[Snap Store](https://snapcraft.io/store)

# 🗁 Install a Snap Package

Install an application:

```bash
sudo snap install package-name
```

Example:

```bash
sudo snap install firefox
```

Install an application from a specific channel:

```bash
sudo snap install package-name --channel=stable
```

Install an application from the candidate channel:

```bash
sudo snap install package-name --channel=candidate
```

Install an application from the beta channel:

```bash
sudo snap install package-name --channel=beta
```

Install an application from the edge channel:

```bash
sudo snap install package-name --channel=edge
```

Channels control which release stream is installed.

# 🗁 Understand Snap Channels

Snap channels allow users to choose the application release stream.

| Channel | Purpose |
|---|---|
| Stable | Recommended production release |
| Candidate | Release candidate for testing |
| Beta | Early testing release |
| Edge | Latest development builds |

A channel can also include a track and branch.

For example:

```text
2.0/stable
```

Here, `2.0` is the track and `stable` is the risk level.

List available channels for a package:

```bash
snap info package-name
```

The output includes the package's available release channels and versions.

For normal desktop use, the stable channel is generally the preferred choice.

# 🗁 List Installed Snap Packages

Display all installed Snap applications:

```bash
snap list
```

Display detailed information about an installed package:

```bash
snap list package-name
```

Example:

```bash
snap list firefox
```

Display package details:

```bash
snap info firefox
```

The information can include:

* Installed version
* Available version
* Publisher
* License
* Description
* Available channels
* Confinement type

# 🗁 Launch a Snap Application

Most Snap applications can be launched using their command name:

```bash
firefox
```

You can also use:

```bash
snap run firefox
```

Display the application command:

```bash
snap info firefox
```

Some applications expose commands under a different name or provide multiple commands.

Use the package information to identify the correct command.

# 🗁 Update Snap Packages

Snap packages are normally updated automatically by `snapd`.

Check the installed and available versions:

```bash
snap list
```

Check for available updates:

```bash
snap refresh --list
```

Update all installed Snap packages:

```bash
sudo snap refresh
```

Update a specific package:

```bash
sudo snap refresh firefox
```

Update a package to a specific channel:

```bash
sudo snap refresh firefox --channel=stable
```

Snap refresh operations are generally performed automatically according to the configured refresh schedule.

# 🗁 Manage Automatic Updates

Snap automatically checks for and installs application updates.

Display the current refresh schedule:

```bash
snap refresh --time
```

Change the refresh schedule:

```bash
sudo snap set system refresh.timer=mon-fri,02:00-04:00
```

The example schedules refreshes during the specified weekday time window.

Check the configured schedule again:

```bash
snap refresh --time
```

Temporarily postpone refreshes:

```bash
sudo snap refresh --hold=24h
```

The hold duration can be adjusted as needed.

Remove the temporary hold:

```bash
sudo snap refresh --unhold
```

Automatic refresh behavior can also be influenced by system-wide Snap configuration and package-specific constraints.

# 🗁 Remove a Snap Package

Remove an installed Snap package:

```bash
sudo snap remove package-name
```

Example:

```bash
sudo snap remove firefox
```

The default removal behavior may preserve a snapshot of user data temporarily.

To remove the package and its associated saved data:

```bash
sudo snap remove firefox --purge
```

Use `--purge` when you do not want Snap to create the normal removal snapshot.

Check whether the package was removed:

```bash
snap list
```

# 🗁 Disable and Enable a Snap Package

Disable an installed Snap application:

```bash
sudo snap disable package-name
```

Example:

```bash
sudo snap disable firefox
```

Enable it again:

```bash
sudo snap enable firefox
```

Disabling a Snap prevents its applications from being launched normally until it is enabled again.

# 🗁 Revert to a Previous Snap Version

Snap retains previous package revisions to support rollback.

Display installed revisions:

```bash
snap list --all firefox
```

Revert to the previous revision:

```bash
sudo snap revert firefox
```

Revert to a specific revision:

```bash
sudo snap revert firefox --revision=123
```

Replace `123` with an available revision number.

Check the current version:

```bash
snap list firefox
```

Reverting can help recover from an application update that introduces a problem.

# 🗁 Understand Snap Revisions

Snap uses revisions to identify individual published package builds.

Display all revisions of an application:

```bash
snap list --all firefox
```

The output may show multiple revisions:

| Name | Version | Rev | Tracking |
|---|---|---|---|
| firefox | Installed version | Current revision | stable |
| firefox | Previous version | Previous revision | stable |

The current revision is the version being used.

Older revisions may remain available for rollback until they are removed by Snap's retention and cleanup mechanisms.

# 🗁 Clean Up Old Snap Revisions

Snap retains a limited number of previous revisions.

Display all revisions:

```bash
snap list --all
```

Find disabled revisions:

```bash
snap list --all | awk '/disabled/{print $1, $3}'
```

Remove a specific old revision:

```bash
sudo snap remove package-name --revision=123
```

Replace the package name and revision number with the actual values.

You can configure how many revisions Snap retains:

```bash
sudo snap set system refresh.retain=2
```

The retention setting controls how many revisions are retained, including the current revision.

Be careful when removing revisions manually. Keep the current revision and any revision you may need for rollback.

# 🗁 Understand Snap Confinement

Snap uses confinement to restrict what an application can access.

The three main confinement modes are:

| Mode | Description |
|---|---|
| Strict | Restricted access controlled by security policies |
| Classic | Broad system access similar to traditionally installed applications |
| Devmode | Runs with relaxed restrictions for development and debugging |

Strict confinement is the preferred model for applications that can operate within its restrictions.

Classic confinement is used by applications that require broader system access.

Devmode is intended for testing and development.

Display an application's confinement:

```bash
snap info firefox
```

Look for the `confinement` field.

Install a package in development mode when its publisher supports it:

```bash
sudo snap install package-name --devmode
```

Classic packages require explicit permission during installation:

```bash
sudo snap install package-name --classic
```

Classic confinement should be used only when required and when the publisher is trusted.

# 🗁 Manage Snap Interfaces and Permissions

Snap interfaces control how applications communicate with system resources.

Examples include:

* Camera
* Microphone
* Network
* Removable storage
* Audio playback
* Desktop integration

Display all available interfaces:

```bash
snap interface
```

Display connections for an application:

```bash
snap connections firefox
```

Connect an interface:

```bash
sudo snap connect package-name:interface-name
```

Disconnect an interface:

```bash
sudo snap disconnect package-name:interface-name
```

For example, an application may require access to removable media:

```bash
sudo snap connect package-name:removable-media
```

The interface must be declared by the Snap package and available on the system.

Inspect application connections before changing permissions.

# 🗁 Inspect Snap Services

Some Snap packages provide background services.

Display services provided by installed snaps:

```bash
snap services
```

Display services for a specific package:

```bash
snap services package-name
```

Start a Snap service:

```bash
sudo snap start package-name.service-name
```

Stop a Snap service:

```bash
sudo snap stop package-name.service-name
```

Restart a Snap service:

```bash
sudo snap restart package-name.service-name
```

Display service logs:

```bash
snap logs package-name
```

Follow service logs:

```bash
snap logs -f package-name
```

The actual service name depends on the package.

# 🗁 Configure Snap Packages

Snap supports application-specific configuration.

Display configuration:

```bash
snap get package-name
```

Display a specific configuration key:

```bash
snap get package-name configuration-key
```

Set a configuration value:

```bash
sudo snap set package-name configuration-key=value
```

Reset a configuration key:

```bash
sudo snap unset package-name configuration-key
```

Not all Snap applications expose configurable settings. Refer to the publisher's documentation for supported keys.

# 🗁 Snap Data and Configuration Locations

Snap uses separate directories for application data and configuration.

| Path | Purpose |
|---|---|
| `/snap/` | Mounted Snap package files |
| `/var/snap/` | System-wide Snap application data |
| `~/snap/` | User-specific Snap application data |
| `/var/lib/snapd/` | Snap daemon state and metadata |
| `/var/cache/snapd/` | Snap download cache |

Inspect mounted Snap filesystems:

```bash
findmnt | grep snap
```

Inspect Snap mount points:

```bash
mount | grep snap
```

Inspect user Snap data:

```bash
ls -lah ~/snap/
```

Inspect system Snap data:

```bash
sudo ls -lah /var/snap/
```

Avoid manually deleting files from Snap-managed directories while applications are installed.

# 🗁 Snap Logs and Troubleshooting

Snap operations can be investigated using the Snap command-line interface and system logs.

Display recent Snap changes:

```bash
snap changes
```

Display details about a specific change:

```bash
snap change 123
```

Replace `123` with the actual change ID.

Display Snap daemon logs:

```bash
sudo journalctl -u snapd
```

Display recent daemon logs:

```bash
sudo journalctl -u snapd -n 100
```

Follow daemon logs:

```bash
sudo journalctl -u snapd -f
```

These commands help identify installation, refresh, and service failures.

# 🗁 Common Snap Troubleshooting

### 🖆 Snap Command Not Found

**Problem:** The terminal reports that `snap` is not installed.

Install the Snap daemon:

```bash
sudo apt update
sudo apt install snapd
```

Start the service:

```bash
sudo systemctl enable --now snapd
```

Verify:

```bash
snap version
```

### 🖆 Snap Store Connection Problems

**Problem:** Snap cannot connect to the Snap Store.

Check network connectivity:

```bash
ping -c 4 snapcraft.io
```

Check the Snap daemon:

```bash
systemctl status snapd
```

Inspect daemon logs:

```bash
sudo journalctl -u snapd -n 100
```

Check system DNS and proxy configuration if the connection continues to fail.

### 🖆 Application Does Not Launch

**Problem:** A Snap application is installed but does not start.

Check its installation:

```bash
snap list package-name
```

Try launching it directly:

```bash
snap run package-name
```

Inspect its confinement and interfaces:

```bash
snap info package-name
snap connections package-name
```

Review application logs if it provides a background service:

```bash
snap logs package-name
```

### 🖆 Permission or Interface Problems

**Problem:** A Snap application cannot access a camera, microphone, removable drive, or another resource.

Inspect its connections:

```bash
snap connections package-name
```

Connect the required interface if the application declares it:

```bash
sudo snap connect package-name:interface-name
```

Restart the application and test again.

### 🖆 Snap Refresh Is Stuck

**Problem:** A Snap update appears to be running for a long time.

Display current and previous changes:

```bash
snap changes
```

Inspect the relevant change:

```bash
snap change change-id
```

Check daemon logs:

```bash
sudo journalctl -u snapd -n 100
```

Do not delete Snap lock files or manually terminate package operations without identifying the cause.

### 🖆 Snap Application Uses Too Much Disk Space

**Problem:** Snap packages and old revisions consume significant disk space.

List installed revisions:

```bash
snap list --all
```

Inspect mounted Snap filesystems:

```bash
df -h
```

Review the Snap data directories:

```bash
sudo du -sh /var/snap /var/lib/snapd
```

Remove unnecessary applications and review retained revisions.

# 🗁 Compare APT, DPKG, Snap, and Flatpak

Linux provides several package management systems.

| Feature | APT | DPKG | Snap | Flatpak |
|---|---|---|---|---|
| Main purpose | Repository package management | Low-level DEB management | Universal application packaging | Desktop application distribution |
| Package format | `.deb` | `.deb` | `.snap` | `.flatpak` repository objects |
| Dependency handling | Yes | No automatic resolution | Bundled dependencies and runtime model | Shared or bundled runtimes |
| Application isolation | Traditional system permissions | Traditional system permissions | Confinement | Sandbox |
| Automatic updates | Configurable | No | Yes | Yes, through Flatpak tooling |
| Common ecosystem | Debian and Ubuntu | Debian and Ubuntu | Snap Store | Flathub and other remotes |

Each system has different strengths.

* APT is well suited to managing operating system packages.
* DPKG is useful for low-level package operations and troubleshooting.
* Snap provides application distribution with managed updates and confinement.
* Flatpak is widely used for sandboxed desktop applications.

# 🗁 Useful Snap Command Reference

| Command | Description |
|---|---|
| `snap version` | Display Snap version |
| `snap find keyword` | Search applications |
| `snap install package` | Install a Snap |
| `snap install package --channel=stable` | Install from stable channel |
| `snap list` | List installed snaps |
| `snap info package` | Display package information |
| `snap refresh` | Update installed snaps |
| `snap refresh --list` | List available updates |
| `snap remove package` | Remove a Snap |
| `snap remove package --purge` | Remove without normal removal snapshot |
| `snap disable package` | Disable a Snap |
| `snap enable package` | Enable a Snap |
| `snap revert package` | Revert to a previous revision |
| `snap list --all` | List all revisions |
| `snap connections package` | Display interface connections |
| `snap services` | List Snap services |
| `snap changes` | Display recent Snap operations |
| `snap logs package` | Display application service logs |
| `snap refresh --time` | Display refresh schedule |

# 🗁 Practical Exercises

**Exercise 1: Install and Inspect a Snap**

1. Check whether Snap is installed.
2. Search for an application using `snap find`.
3. Install a trusted application from the stable channel.
4. Display its package information.
5. Check its installed version and revision.
6. Launch the application.

**Exercise 2: Manage Application Updates**

1. List installed Snap packages.
2. Check available updates.
3. Update one application.
4. Verify its new version.
5. Inspect the available package revisions.

**Exercise 3: Investigate Confinement**

1. Select an installed Snap application.
2. Inspect its confinement type.
3. Display its interface connections.
4. Identify which system resources it can access.
5. Explain how confinement improves application isolation.

**Exercise 4: Manage Snap Revisions**

1. Display all revisions of an installed package.
2. Identify the active revision.
3. Identify any disabled revisions.
4. Learn how `snap revert` works.
5. Explain why keeping previous revisions is useful.

**Exercise 5: Remove a Snap Application**

1. Select a test application.
2. Remove it using `snap remove`.
3. Check whether it still appears in `snap list`.
4. Inspect the behavior of Snap removal snapshots.
5. Compare normal removal with `--purge`.

# 🗁 Knowledge Check

1. What is Snap?
2. What is the purpose of the `snapd` service?
3. What is the difference between APT and Snap?
4. Which command searches for Snap applications?
5. What are Snap channels?
6. What is the difference between strict and classic confinement?
7. Which command lists installed Snap packages?
8. How can you revert to a previous application revision?
9. What is the purpose of Snap interfaces?
10. Where are user-specific Snap application data files stored?
11. Which command displays recent Snap operations?
12. How can you inspect Snap daemon logs?

# 🗁 Key Takeaways

* Snap is a universal Linux application packaging and distribution system.
* `snapd` manages installation, updates, removal, and package operations.
* Snap packages are distributed through the Snap Store and other supported sources.
* Snap applications use confinement to restrict system access.
* Channels provide stable, candidate, beta, and edge release streams.
* Snap automatically manages application updates.
* Previous revisions can be used to roll back problematic updates.
* Interfaces control access to system resources.
* Snap services and logs can be inspected through dedicated commands.
* Snap and APT serve different purposes and can coexist on the same system.

# 🗁 Further Reading

* [Official Snap Documentation](https://snapcraft.io/docs)
* [Snap Store](https://snapcraft.io/store)
* [Snapcraft Documentation](https://snapcraft.io/docs/get-started)
* [Snap Command Reference](https://snapcraft.io/docs/reference/snap-command)
* [Snap Security and Confinement](https://snapcraft.io/docs/security)
