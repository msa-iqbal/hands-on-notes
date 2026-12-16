# Flatpak Package Management

Flatpak is a universal application packaging and distribution technology for Linux. It allows developers to distribute desktop applications across different Linux distributions using a consistent packaging system.

Flatpak applications run in isolated environments called **sandboxes**. This helps restrict application access to the host system, files, devices, and other resources.

Flatpak is widely used for desktop applications and is supported by many Linux distributions.

Its most popular application repository is **Flathub**, which provides applications from developers and maintainers.

# 🗁 What Is Flatpak?

Flatpak provides a framework for building, distributing, installing, and running Linux applications.

Its main components include:

| Component | Description |
|---|---|
| `flatpak` | Command-line package management utility |
| Flatpak runtime | Shared libraries and dependencies required by applications |
| Flatpak application | The packaged desktop application |
| Remote repository | Source from which applications and runtimes are downloaded |
| Flathub | Popular community application repository |
| Bubblewrap | Technology used to create application sandboxes |
| Portals | Controlled interfaces between sandboxed applications and the desktop environment |

Unlike traditional system packages, Flatpak applications can bundle their dependencies or use shared runtimes.

This makes application distribution more consistent across supported Linux distributions.

# 🗁 Install Flatpak on Ubuntu

Update the package index:

```bash
sudo apt update
```

Install Flatpak:

```bash
sudo apt install flatpak
```

Verify the installation:

```bash
flatpak --version
```

Display command help:

```bash
flatpak --help
```

Display detailed documentation:

```bash
man flatpak
```

# 🗁 Install Flatpak Desktop Integration

Desktop integration allows Flatpak applications to appear in application menus and integrate with the desktop environment.

For GNOME Software integration on Ubuntu:

```bash
sudo apt install gnome-software-plugin-flatpak
```

For KDE Plasma environments, the corresponding integration package is commonly:

```bash
sudo apt install plasma-discover-backend-flatpak
```

The exact package availability depends on the Linux distribution and desktop environment.

# 🗁 Add the Flathub Repository

Flathub is a widely used repository for distributing Flatpak applications.

Add Flathub for the current user:

```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Alternatively, add Flathub system-wide:

```bash
sudo flatpak remote-add --system --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

The difference:

| Installation scope | Description |
|---|---|
| User | Applications are installed for the current user |
| System | Applications are installed for all users |

Display configured repositories:

```bash
flatpak remotes
```

Display detailed repository information:

```bash
flatpak remotes --show-details
```

# 🗁 Search for Flatpak Applications

Search configured repositories:

```bash
flatpak search firefox
```

Search for a general keyword:

```bash
flatpak search editor
```

Search results can include:

* Application name
* Application ID
* Version
* Branch
* Remote repository
* Description

You can also browse applications through the official Flathub website:

[Flathub](https://flathub.org/)

# 🗁 Understand Flatpak Application IDs

Flatpak applications use unique identifiers called **application IDs**.

An application ID commonly follows a reverse-domain naming convention.

Examples:

| Application | Application ID |
|---|---|
| Firefox | `org.mozilla.firefox` |
| VLC | `org.videolan.VLC` |
| GIMP | `org.gimp.GIMP` |
| Telegram Desktop | `org.telegram.desktop` |
| Visual Studio Code | `com.visualstudio.code` |

Application IDs are case-sensitive.

Use the exact application ID displayed by the repository or search results.

# 🗁 Install a Flatpak Application

Install an application from Flathub:

```bash
flatpak install flathub application-id
```

Example:

```bash
flatpak install flathub org.mozilla.firefox
```

Install VLC:

```bash
flatpak install flathub org.videolan.VLC
```

Install GIMP:

```bash
flatpak install flathub org.gimp.GIMP
```

During installation, Flatpak may ask you to confirm:

* The application installation
* Required runtimes
* Additional dependencies
* Repository information

Review the requested components before confirming.

# 🗁 Install Applications for a Specific User or System

Install an application for the current user:

```bash
flatpak install --user flathub org.mozilla.firefox
```

Install an application system-wide:

```bash
sudo flatpak install --system flathub org.mozilla.firefox
```

The installation scope determines where the application and its data are managed.

# 🗁 List Installed Flatpak Applications

Display installed applications and runtimes:

```bash
flatpak list
```

Display only applications:

```bash
flatpak list --app
```

Display only runtimes:

```bash
flatpak list --runtime
```

Display detailed information:

```bash
flatpak list --columns=application,name,version,branch,origin
```

List applications installed for the current user:

```bash
flatpak list --user --app
```

List system-wide applications:

```bash
flatpak list --system --app
```

# 🗁 Inspect Flatpak Application Information

Display information about an installed application:

```bash
flatpak info org.mozilla.firefox
```

Display its application ID:

```bash
flatpak info --show-application org.mozilla.firefox
```

Display its installed version:

```bash
flatpak info --show-version org.mozilla.firefox
```

Display its installation location:

```bash
flatpak info --show-location org.mozilla.firefox
```

Display its runtime:

```bash
flatpak info --show-runtime org.mozilla.firefox
```

Display its installation size:

```bash
flatpak info --show-size org.mozilla.firefox
```

These commands help identify the application version, runtime requirements, installation location, and disk usage.

# 🗁 Run a Flatpak Application

Launch an installed application:

```bash
flatpak run org.mozilla.firefox
```

Launch VLC:

```bash
flatpak run org.videolan.VLC
```

Launch GIMP:

```bash
flatpak run org.gimp.GIMP
```

If multiple branches or installations exist, specify the installation or branch when necessary.

Display application information before launching:

```bash
flatpak info org.mozilla.firefox
```

# 🗁 Update Flatpak Applications

Update all installed applications and runtimes:

```bash
flatpak update
```

Update a specific application:

```bash
flatpak update org.mozilla.firefox
```

Update applications for the current user:

```bash
flatpak update --user
```

Update system-wide installations:

```bash
sudo flatpak update --system
```

Check available updates without installing them:

```bash
flatpak remote-ls --updates
```

Flatpak updates can include application updates and runtime updates.

# 🗁 Remove a Flatpak Application

Uninstall an application:

```bash
flatpak uninstall org.mozilla.firefox
```

Uninstall VLC:

```bash
flatpak uninstall org.videolan.VLC
```

Remove an application installed for the current user:

```bash
flatpak uninstall --user org.mozilla.firefox
```

Remove a system-wide application:

```bash
sudo flatpak uninstall --system org.mozilla.firefox
```

# 🗁 Remove Application Data

By default, uninstalling an application can leave its user data and configuration behind.

Remove an application together with its associated application data:

```bash
flatpak uninstall --delete-data org.mozilla.firefox
```

This removes the application's data from the Flatpak-managed user data directory.

Application data can include:

* User preferences
* Application configuration
* Cached application information
* Application-specific files

Back up important application data before deleting it.

# 🗁 Remove Unused Runtimes

Flatpak applications often depend on shared runtimes.

When an application is removed, a runtime may remain installed because another application uses it.

Remove unused runtimes and other unused Flatpak components:

```bash
flatpak uninstall --unused
```

Review installed runtimes:

```bash
flatpak list --runtime
```

Review installed applications:

```bash
flatpak list --app
```

Unused runtime cleanup helps reduce unnecessary disk usage.

# 🗁 Manage Flatpak Repositories

Display configured repositories:

```bash
flatpak remotes
```

Display repository details:

```bash
flatpak remotes --show-details
```

Add a repository:

```bash
flatpak remote-add --if-not-exists repository-name repository-url
```

Example:

```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Remove a repository:

```bash
flatpak remote-delete repository-name
```

Example:

```bash
flatpak remote-delete flathub
```

Removing a repository does not automatically uninstall every application previously installed from it.

Inspect applications before removing a repository:

```bash
flatpak list
```

# 🗁 Inspect Remote Repository Applications

List applications available from a repository:

```bash
flatpak remote-ls flathub
```

List only applications:

```bash
flatpak remote-ls --app flathub
```

List available runtimes:

```bash
flatpak remote-ls --runtime flathub
```

Search a repository for a specific application:

```bash
flatpak remote-ls flathub | grep -i firefox
```

Display detailed information about a remote application:

```bash
flatpak remote-info flathub org.mozilla.firefox
```

Display remote runtime information:

```bash
flatpak remote-info flathub org.gnome.Platform
```

These commands allow you to inspect packages before installing them.

# 🗁 Understand Flatpak Runtimes

A runtime provides shared libraries, frameworks, and system components required by applications.

Instead of bundling every dependency separately, applications can use a compatible runtime.

Common runtime families include:

| Runtime | Description |
|---|---|
| Freedesktop Platform | General-purpose Linux desktop runtime |
| GNOME Platform | Runtime for GNOME-related applications |
| KDE Platform | Runtime for KDE and Qt applications |
| NVIDIA-related extensions | Additional graphics support for compatible runtimes |

Display installed runtimes:

```bash
flatpak list --runtime
```

Inspect an application's runtime:

```bash
flatpak info --show-runtime org.mozilla.firefox
```

Display details about a runtime:

```bash
flatpak info org.gnome.Platform
```

Update installed runtimes:

```bash
flatpak update
```

Runtimes are shared components, so several applications may depend on the same runtime.

# 🗁 Understand Flatpak Branches

Flatpak applications and runtimes can have different branches.

A branch identifies a particular release line.

Examples include:

* `stable`
* `beta`
* Version-specific branches

Display application details:

```bash
flatpak info org.mozilla.firefox
```

Display remote application branches:

```bash
flatpak remote-ls --app --columns=application,branch flathub
```

Install a specific branch:

```bash
flatpak install flathub application-id//branch-name
```

For example, the following syntax specifies the stable branch:

```bash
flatpak install flathub org.mozilla.firefox//stable
```

The selected branch must exist in the configured repository.

# 🗁 Understand Flatpak Sandboxing

Flatpak uses sandboxing to isolate applications from the host operating system.

An application may have restricted access to:

* Home directory files
* System directories
* Camera and microphone
* Network resources
* Audio devices
* Removable storage
* Desktop services

The sandbox reduces the impact of an application accessing resources it does not need.

However, the actual security boundary depends on the application's permissions, granted interfaces, and the host system's security configuration.

# 🗁 Understand Flatpak Portals

Portals provide controlled access to desktop features from sandboxed applications.

For example, an application may request permission to open a file through the desktop file chooser instead of receiving unrestricted access to the entire home directory.

Common portal interfaces include:

| Portal | Purpose |
|---|---|
| FileChooser | Open or save files |
| OpenURI | Open links and external resources |
| Screenshot | Request desktop screenshots |
| ScreenCast | Request screen-sharing access |
| Camera | Access supported camera devices |
| Notification | Display desktop notifications |

Portal support depends on the desktop environment and installed portal backend.

On GNOME, the portal backend commonly used is:

```bash
sudo apt install xdg-desktop-portal-gnome
```

On KDE Plasma, the corresponding backend is commonly:

```bash
sudo apt install xdg-desktop-portal-kde
```

The generic portal service is provided by:

```bash
sudo apt install xdg-desktop-portal
```

These packages may already be installed by the desktop environment.

# 🗁 Inspect Flatpak Permissions

Display application permissions:

```bash
flatpak info --show-permissions org.mozilla.firefox
```

Display application metadata:

```bash
flatpak info --show-metadata org.mozilla.firefox
```

Display the sandbox context:

```bash
flatpak ps
```

The `flatpak ps` command displays currently running Flatpak applications and their related processes.

For permission inspection and modification, Flatpak also provides the `override` command.

# 🗁 Manage Application Permissions with Flatpak Override

Flatpak overrides allow administrators or users to customize application permissions.

Display existing overrides:

```bash
flatpak override --show org.mozilla.firefox
```

Display system-wide overrides:

```bash
sudo flatpak override --show --system
```

Allow an application to access the host network:

```bash
flatpak override --user --share=network org.mozilla.firefox
```

Allow access to a specific filesystem location:

```bash
flatpak override --user --filesystem=/path/to/directory org.mozilla.firefox
```

Allow access to the user's home directory:

```bash
flatpak override --user --filesystem=home org.mozilla.firefox
```

Remove a specific filesystem permission:

```bash
flatpak override --user --nofilesystem=/path/to/directory org.mozilla.firefox
```

Reset application overrides:

```bash
flatpak override --user --reset org.mozilla.firefox
```

Use overrides carefully. Granting broad filesystem or device access reduces the isolation provided by the sandbox.

# 🗁 Manage Flatpak Applications with Flatseal

Flatseal is a graphical application for inspecting and managing Flatpak permissions.

```mermaid
flowchart TD
    A["Flatpak Application"] --> B["Flatpak Sandbox"]
    B --> C["Permission Restrictions"]

    C --> D["Filesystem Access"]
    C --> E["Device Access"]
    C --> F["Network Access"]
    C --> G["Session Bus Access"]
    C --> H["System Bus Access"]

    I["Flatseal"] --> J["View Application Permissions"]
    J --> K["Modify Permissions"]
    K --> L["Flatpak Permission Configuration"]

    L --> B
    B --> M["Application Runs with Updated Permissions"]
```

It provides a graphical interface for managing permissions such as:

* Filesystem access
* Network access
* Device access
* Environment variables
* Session bus access
* System bus access

Install Flatseal from Flathub:

```bash
flatpak install flathub com.github.tchx84.Flatseal
```

Launch it:

```bash
flatpak run com.github.tchx84.Flatseal
```

Select an application to inspect and adjust its permissions.

Flatseal is a graphical interface for Flatpak permission overrides. It does not replace the underlying Flatpak security mechanisms.

# 🗁 Inspect Flatpak Processes

Display currently running Flatpak applications:

```bash
flatpak ps
```

Display process information:

```bash
ps aux | grep flatpak
```

Display the running application environment and process information using:

```bash
flatpak ps --help
```

Stop a running Flatpak application by closing it normally or terminating its application process when necessary.

# 🗁 Flatpak Installation Locations

Flatpak stores applications, runtimes, and related data in different locations depending on the installation scope.

| Path | Purpose |
|---|---|
| `/var/lib/flatpak/` | System-wide Flatpak installations |
| `~/.local/share/flatpak/` | User-specific Flatpak installations |
| `~/.var/app/` | User-specific application data and configuration |
| `/var/tmp/` | Temporary files that may be used during operations |

Inspect system-wide Flatpak files:

```bash
sudo ls -lah /var/lib/flatpak/
```

Inspect user-specific installations:

```bash
ls -lah ~/.local/share/flatpak/
```

Inspect application data:

```bash
ls -lah ~/.var/app/
```

Application data is separate from the application installation itself.

# 🗁 Back Up Flatpak Application Data

Before removing an application or changing its configuration, you may want to back up its data.

Create a backup directory:

```bash
mkdir -p ~/flatpak-backups
```

Back up a specific application's data:

```bash
cp -a ~/.var/app/org.mozilla.firefox ~/flatpak-backups/
```

Restore the backup:

```bash
cp -a ~/flatpak-backups/org.mozilla.firefox ~/.var/app/
```

Close the application before backing up or restoring its data to avoid inconsistent files.

This example backs up the Flatpak-managed user data directory. It does not automatically back up every external file or directory the application may access.

# 🗁 Repair Flatpak Installations

Flatpak provides commands for repairing installations and cleaning up unused objects.

Repair the system-wide installation:

```bash
sudo flatpak repair
```

Repair the current user's installation:

```bash
flatpak repair --user
```

Remove unused components:

```bash
flatpak uninstall --unused
```

Update installed applications and runtimes:

```bash
flatpak update
```

These operations can help resolve inconsistent installation data and remove unused runtimes.

# 🗁 Flatpak Troubleshooting

### 🖆 Flatpak Command Not Found

**Problem:** The terminal reports that the `flatpak` command is not installed.

Install Flatpak:

```bash
sudo apt update
sudo apt install flatpak
```

Verify:

```bash
flatpak --version
```

### 🖆 Flathub Repository Not Found

**Problem:** Flatpak cannot find the Flathub repository.

Display configured remotes:

```bash
flatpak remotes
```

Add Flathub:

```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

Verify:

```bash
flatpak remotes
```

If you need a system-wide repository, configure it using `--system` instead.

### 🖆 Application Cannot Be Found

**Problem:** Flatpak reports that an application ID does not exist.

Search for the application:

```bash
flatpak search application-name
```

Check available applications in Flathub:

```bash
flatpak remote-ls --app flathub
```

Inspect the exact application ID:

```bash
flatpak remote-info flathub application-id
```

Application IDs must match the repository's published identifiers.

### 🖆 Application Does Not Launch

**Problem:** An installed application does not start.

Verify installation:

```bash
flatpak list --app
```

Inspect the application:

```bash
flatpak info application-id
```

Try launching it from the terminal:

```bash
flatpak run application-id
```

Check running Flatpak applications:

```bash
flatpak ps
```

Inspect permissions:

```bash
flatpak info --show-permissions application-id
```

Terminal output may reveal missing libraries, permission problems, or runtime errors.

### 🖆 Missing Runtime

**Problem:** Flatpak reports that an application requires a runtime that is not installed.

Inspect the application:

```bash
flatpak info application-id
```

Update installed runtimes:

```bash
flatpak update
```

Install the required runtime from its configured remote if necessary.

### 🖆 File Access Problems

**Problem:** A Flatpak application cannot open or save files in a particular directory.

Inspect its permissions:

```bash
flatpak info --show-permissions application-id
```

Inspect existing overrides:

```bash
flatpak override --show application-id
```

Grant access to a specific directory:

```bash
flatpak override --user --filesystem=/path/to/directory application-id
```

Restart the application and test the file operation.

### 🖆 Repository Download Problems

**Problem:** Flatpak cannot download an application or runtime.

Check network connectivity:

```bash
ping -c 4 flathub.org
```

Display configured remotes:

```bash
flatpak remotes --show-details
```

Update repository metadata:

```bash
flatpak update --appstream
```

Try the installation again:

```bash
flatpak install flathub application-id
```

If the problem continues, inspect the repository URL, DNS configuration, proxy settings, and network connectivity.

### 🖆 Disk Space Problems

**Problem:** Flatpak applications and runtimes consume significant disk space.

Inspect installed applications and runtimes:

```bash
flatpak list
```

Inspect installation directories:

```bash
du -sh ~/.local/share/flatpak
sudo du -sh /var/lib/flatpak
```

Remove unused runtimes:

```bash
flatpak uninstall --unused
```

Review application data separately:

```bash
du -sh ~/.var/app
```

Application data may remain even after an application is uninstalled.

# 🗁 Compare APT, DPKG, Snap, and Flatpak

| Feature | APT | DPKG | Snap | Flatpak |
|---|---|---|---|---|
| Main purpose | System package management | Low-level DEB management | Application distribution | Desktop application distribution |
| Package format | `.deb` | `.deb` | `.snap` | Flatpak repository objects |
| Dependency model | Repository dependencies | No automatic resolution | Bundled dependencies and base snaps | Shared or bundled runtimes |
| Application isolation | Traditional permissions | Traditional permissions | Confinement | Sandbox |
| Repository support | Yes | No | Yes | Yes |
| Desktop application support | Yes | Yes | Yes | Yes |
| Common repository | Ubuntu and Debian repositories | Local package database | Snap Store | Flathub |

Each system has its own purpose:

* APT manages operating system packages and dependencies.
* DPKG performs low-level Debian package operations.
* Snap provides application distribution with managed updates and confinement.
* Flatpak provides desktop application distribution with sandboxing and shared runtimes.

# 🗁 Useful Flatpak Command Reference

| Command | Description |
|---|---|
| `flatpak --version` | Display Flatpak version |
| `flatpak search keyword` | Search applications |
| `flatpak install remote app-id` | Install an application |
| `flatpak list` | List installed applications and runtimes |
| `flatpak list --app` | List installed applications |
| `flatpak list --runtime` | List installed runtimes |
| `flatpak info app-id` | Display application information |
| `flatpak run app-id` | Launch an application |
| `flatpak update` | Update applications and runtimes |
| `flatpak uninstall app-id` | Remove an application |
| `flatpak uninstall --delete-data app-id` | Remove application and its managed data |
| `flatpak uninstall --unused` | Remove unused runtimes and components |
| `flatpak remotes` | List configured repositories |
| `flatpak remote-ls remote` | List repository contents |
| `flatpak remote-info remote app-id` | Inspect a remote application |
| `flatpak repair` | Repair an installation |
| `flatpak ps` | List running Flatpak applications |
| `flatpak override --show app-id` | Display application overrides |
| `flatpak history` | Display Flatpak operation history |

# 🗁 Practical Exercises

**Exercise 1: Install and Inspect Flatpak**

1. Install Flatpak using APT.
2. Verify its version.
3. Add Flathub as a repository.
4. List configured repositories.
5. Search for Firefox.
6. Identify its application ID.

**Exercise 2: Install and Manage Applications**

1. Install Firefox from Flathub.
2. Launch it using `flatpak run`.
3. Inspect its installed version.
4. Display its runtime.
5. Check its installation location.
6. Update the application.
7. Remove it after completing the exercise.

**Exercise 3: Understand Runtimes**

1. List installed Flatpak runtimes.
2. Inspect an application's runtime requirement.
3. Identify the runtime publisher or platform.
4. Update the runtimes.
5. Remove unused runtimes.
6. Explain why runtimes can be shared by multiple applications.

**Exercise 4: Investigate Sandboxing**

1. Install Flatseal.
2. Open Flatseal.
3. Select an installed application.
4. Inspect its filesystem permissions.
5. Inspect its network and device permissions.
6. Modify a permission for a test application.
7. Restore the original permission settings.

**Exercise 5: Manage Application Data**

1. Install a Flatpak application.
2. Locate its data under `~/.var/app/`.
3. Create a backup of its application data.
4. Uninstall the application.
5. Compare normal removal with `--delete-data`.
6. Restore the backup if needed.

# 🗁 Knowledge Check

1. What is Flatpak?
2. What is the purpose of Flathub?
3. What is a Flatpak runtime?
4. What is the difference between a Flatpak application and a runtime?
5. Which command installs an application from Flathub?
6. Where are user-specific Flatpak application data files stored?
7. What is the purpose of application sandboxing?
8. What are Flatpak portals?
9. How can you inspect application permissions?
10. What is the purpose of Flatseal?
11. How can you remove unused runtimes?
12. What is the difference between normal application removal and removal with `--delete-data`?

# 🗁 Key Takeaways

* Flatpak is a universal Linux application packaging and distribution system.
* Flathub is a popular repository for Flatpak applications.
* Applications are identified by unique application IDs.
* Flatpak supports both user-specific and system-wide installations.
* Runtimes provide shared libraries and dependencies.
* Sandboxing restricts application access to host resources.
* Portals provide controlled integration with desktop features.
* `flatpak override` manages additional application permissions.
* Flatseal provides a graphical interface for permission management.
* `flatpak update` updates applications and runtimes.
* `flatpak uninstall --unused` removes unused components.
* Application data is stored separately from the installed application.

# 🗁 Further Reading

* [Official Flatpak Documentation](https://docs.flatpak.org/)
* [Flathub Application Repository](https://flathub.org/)
* [Flatpak Command Reference](https://docs.flatpak.org/en/latest/flatpak-command-reference.html)
* [Flatpak Sandboxing](https://docs.flatpak.org/en/latest/sandbox-permissions.html)
* [Flatpak Portals](https://docs.flatpak.org/en/latest/portal-api-reference.html)
* [Flatseal — Flatpak Permission Manager](https://github.com/tchx84/Flatseal)
