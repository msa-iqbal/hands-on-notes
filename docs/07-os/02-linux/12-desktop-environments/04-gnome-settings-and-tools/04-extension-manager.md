# Extension Manager

Extension Manager is a graphical application for discovering, installing, configuring, updating, and removing GNOME Shell extensions.

It provides an alternative to managing extensions through the GNOME Extensions website or command-line utilities.

Extension Manager is particularly useful for users who want to customize GNOME without manually downloading extension files or executing terminal commands.

Its main capabilities include:

* Browsing available GNOME Shell extensions.
* Searching for extensions by name.
* Installing extensions.
* Enabling and disabling extensions.
* Configuring extension preferences.
* Updating installed extensions.
* Removing extensions.
* Viewing extension information and compatibility details.

Extension Manager is a separate application from the GNOME Extensions application and GNOME Tweaks.

# 🗁 Learning Objectives

By the end of this document, you will understand:

* What Extension Manager is.
* How it differs from other GNOME extension tools.
* How to install and launch it.
* How to browse and search for extensions.
* How to install, configure, update, and remove extensions.
* How to manage installed extensions.
* How to troubleshoot common problems.

# 🗁 What Is Extension Manager?

Extension Manager is an open-source desktop application designed to simplify GNOME Shell extension management.

It provides a graphical interface for interacting with the GNOME extension ecosystem.

Unlike the traditional browser-based installation workflow, Extension Manager allows users to search for and install extensions directly from the application.

It can also manage extensions already installed in the current user environment.

Official source repository:

[Extension Manager on GitHub](https://github.com/mjakeman/extension-manager)

# 🗁 Extension Manager Architecture

Extension Manager acts as a graphical management layer between the user and the GNOME extension ecosystem.

It communicates with extension-related services and local GNOME Shell extension infrastructure.

```mermaid
flowchart TD
    A["User"] --> B["Extension Manager"]
    B --> C["Extension Discovery"]
    B --> D["Local Extension Management"]

    C --> E["GNOME Extensions Repository"]
    E --> F["Extension Information"]
    E --> G["Extension Downloads"]

    D --> H["Installed Extensions"]
    H --> I["GNOME Shell Extension System"]
    I --> J["GNOME Desktop"]
```

Extension Manager does not replace GNOME Shell. It manages extensions that GNOME Shell loads and executes.

# 🗁 Installing Extension Manager

Extension Manager can be installed through different distribution-specific package sources.

The available installation methods depend on the Linux distribution and release.

# 🗁 Installing Through Ubuntu Repositories

First, update the package index:

```bash
sudo apt update
```

Check whether the package is available:

```bash
apt search gnome-shell-extension-manager
```

If available, install it:

```bash
sudo apt install gnome-shell-extension-manager
```

The package name and availability depend on the Ubuntu release and enabled repositories.

# 🗁 Installing Through Flatpak

Extension Manager is also distributed through Flathub.

First, check whether Flatpak is installed:

```bash
flatpak --version
```

If it is unavailable, install Flatpak:

```bash
sudo apt install flatpak
```

Add the Flathub repository if it has not already been configured:

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Install Extension Manager:

```bash
flatpak install flathub com.mattjakeman.ExtensionManager
```

Launch it:

```bash
flatpak run com.mattjakeman.ExtensionManager
```

Flatpak applications run with their own packaging and permission model. Available integration depends on the application package and desktop environment.

# 🗁 Launching Extension Manager

After installation, Extension Manager can be opened through:

**Application Overview**

1. Open the Activities Overview.
2. Search for `Extension Manager`.
3. Select the application.

**Terminal**

For a native package installation:

```bash
gnome-shell-extension-manager
```

For a Flatpak installation:

```bash
flatpak run com.mattjakeman.ExtensionManager
```

The launch command depends on the installation method and package version.

# 🗁 Extension Manager Interface

Extension Manager typically organizes its functionality into sections for discovering and managing extensions.

Common areas include:

* Browse.
* Installed.
* Extension details.
* Extension preferences.

The exact interface may change between application versions.

```mermaid
flowchart TD
    A["Extension Manager"] --> B["Browse"]
    A --> C["Installed"]

    B --> D["Search Extensions"]
    B --> E["Explore Categories"]
    B --> F["View Extension Details"]

    C --> G["Enable Extensions"]
    C --> H["Disable Extensions"]
    C --> I["Open Preferences"]
    C --> J["Update or Remove Extensions"]
```

# 🗁 Browse Extensions

The Browse section allows users to discover extensions available through the GNOME Extensions ecosystem.

Users can explore extensions by:

* Searching for a specific name.
* Browsing available extensions.
* Reviewing descriptions.
* Inspecting ratings or popularity information when provided.
* Checking supported GNOME Shell versions.

For example, searching for `clipboard` can reveal extensions that provide clipboard history or clipboard management functionality.

# 🗁 Searching for Extensions

A typical search workflow is:

1. Open Extension Manager.
2. Navigate to Browse.
3. Enter an extension name or keyword.
4. Review the matching results.
5. Open an extension's details.
6. Check its description and compatibility.
7. Install it if appropriate.

Useful search terms include:

| Search term | Possible functionality |
|---|---|
| Clipboard | Clipboard history and management |
| Dock | Application dock customization |
| System Monitor | System resource information |
| Tiling | Automatic window arrangement |
| Workspace | Workspace management |
| Calendar | Calendar and clock enhancements |
| Screenshot | Screenshot-related desktop tools |

# 🗁 Viewing Extension Details

Before installing an extension, inspect its details.

Useful information includes:

* Extension name.
* Description.
* Author.
* Version.
* Compatibility.
* User feedback.
* Configuration options.
* Source repository, when available.

Compatibility is particularly important because GNOME Shell extensions depend on GNOME Shell APIs.

An extension that works with one GNOME release may not work correctly with another.

# 🗁 Installing an Extension

A typical installation workflow is:

1. Open Extension Manager.
2. Select Browse.
3. Search for the desired extension.
4. Open its details.
5. Review its compatibility.
6. Select Install.
7. Wait for installation to complete.
8. Verify that it appears in the Installed section.
9. Enable it if it is not enabled automatically.

After installation, the extension becomes available to the GNOME extension system.

# 🗁 Enabling and Disabling Extensions

The Installed section provides controls for managing extensions already present on the system.

**Enabling**

Enabling activates an extension and allows GNOME Shell to load its functionality.

**Disabling**

Disabling unloads the extension without necessarily removing its installed files.

For example, a system-monitor extension can be disabled temporarily when its top-bar indicator is not needed.

| Operation | Effect |
|---|---|
| Install | Adds extension files |
| Enable | Activates extension functionality |
| Disable | Deactivates extension functionality |
| Uninstall | Removes extension files |

# 🗁 Configuring Extension Preferences

Some extensions provide their own configuration interfaces.

For example, a dock extension might expose:

* Dock position.
* Icon size.
* Auto-hide behavior.
* Transparency.
* Animation behavior.
* Running application indicators.

A system-monitor extension might provide:

* CPU display.
* Memory display.
* Network monitoring.
* Temperature monitoring.
* Refresh intervals.

To configure an extension:

1. Open Extension Manager.
2. Navigate to Installed.
3. Locate the extension.
4. Open its preferences or settings.
5. Modify the available options.
6. Verify that the changes are applied.

Not every extension provides a preferences interface.

# 🗁 Updating Extensions

Extension updates may contain:

* Bug fixes.
* Security improvements.
* New features.
* GNOME Shell compatibility changes.
* Performance improvements.

Extension Manager can provide an interface for checking and applying available updates.

A typical update workflow is:

1. Open Extension Manager.
2. Navigate to the installed extension list.
3. Check whether updates are available.
4. Review the updated extension information.
5. Apply the update.
6. Verify that the extension works correctly.

Some updates may require disabling and re-enabling an extension or restarting the GNOME session.

# 🗁 Removing Extensions

Extensions that are no longer needed can be removed through Extension Manager.

A typical workflow is:

1. Open Extension Manager.
2. Navigate to Installed.
3. Locate the extension.
4. Disable it if necessary.
5. Select the uninstall or remove option.
6. Confirm the operation.
7. Verify that the extension is no longer listed.

Removing an extension is different from disabling it.

Disabling preserves the installed extension files, while uninstalling removes them.

# 🗁 Managing Extensions Installed Through Other Tools

Extension Manager can manage user-installed GNOME Shell extensions that are recognized by the GNOME extension system.

This means extensions installed through another compatible method may also appear in its Installed section.

For example, an extension installed through the GNOME Extensions website may be visible in Extension Manager.

The ability to manage an extension depends on its installation location, permissions, and compatibility.

System-wide extensions installed through distribution packages should generally be managed through the distribution's package manager.

# 🗁 Extension Manager vs GNOME Extensions App

Both applications manage GNOME Shell extensions, but their interfaces and capabilities differ.

| Feature | Extension Manager | GNOME Extensions App |
|---|---|---|
| Browse extensions | Yes | Primarily installed extensions |
| Search online extensions | Yes | Generally no |
| Install extensions | Yes | Limited to its available management workflow |
| Enable and disable | Yes | Yes |
| Configure preferences | Yes | Yes, when supported |
| Remove user extensions | Yes | Yes |
| Update management | Supported | Depends on version |
| Online discovery interface | Yes | No |

Extension Manager is especially useful for users who want extension discovery and local extension management in one application.

# 🗁 Extension Manager vs GNOME Tweaks

GNOME Tweaks and Extension Manager serve different purposes.

| Feature | GNOME Tweaks | Extension Manager |
|---|---|---|
| Change GTK themes | Yes, where supported | No |
| Change icon themes | Yes | No |
| Change cursor themes | Yes | No |
| Configure fonts | Yes | No |
| Manage GNOME Shell extensions | Limited or version-dependent | Yes |
| Browse online extensions | No | Yes |
| Install GNOME Shell extensions | No | Yes |
| Configure extension preferences | No general extension browser | Yes, when supported |

GNOME Tweaks focuses on desktop configuration, while Extension Manager focuses on GNOME Shell extension management.

# 🗁 Managing Extensions Through the Terminal

Extension Manager provides a graphical interface, but the underlying extension system can also be controlled through GNOME's command-line utility.

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Enable an extension:

```bash
gnome-extensions enable example-extension@example.com
```

Disable an extension:

```bash
gnome-extensions disable example-extension@example.com
```

Inspect extension information:

```bash
gnome-extensions info example-extension@example.com
```

Open extension preferences:

```bash
gnome-extensions prefs example-extension@example.com
```

These commands operate on the GNOME extension system rather than Extension Manager itself.

# 🗁 Extension Compatibility and Security

Extension Manager simplifies extension discovery and installation, but users should still evaluate extension quality.

Consider the following factors:

**GNOME Shell compatibility**

Check whether the extension supports the installed GNOME Shell version.

**Maintenance**

Prefer extensions that are actively maintained.

**Source code**

Review the source repository when available, especially for extensions that modify important desktop behavior.

**Permissions and behavior**

Understand what the extension does and which desktop components it modifies.

**User feedback**

Review recent reports about bugs, compatibility, and unexpected behavior.

Installing an extension from a well-known repository does not automatically guarantee that every release is reliable.

# 🗁 Troubleshooting Extension Manager

# 🗁 Extension Manager Does Not Open

First, verify that the application is installed.

For a native package:

```bash
dpkg -l gnome-shell-extension-manager
```

For a Flatpak package:

```bash
flatpak list | grep -i extension
```

Launch the application from the terminal to inspect errors.

Native package:

```bash
gnome-shell-extension-manager
```

Flatpak:

```bash
flatpak run com.mattjakeman.ExtensionManager
```

# 🗁 Extensions Are Not Appearing

If installed extensions are missing from the application:

1. Check the current user account.
2. Verify that the extensions are installed in a recognized directory.
3. Check whether the GNOME extension system recognizes them.
4. Refresh the application if necessary.
5. Inspect the extension metadata.

List installed extensions:

```bash
gnome-extensions list
```

Inspect the user extension directory:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

# 🗁 Extension Installation Fails

Possible causes include:

* Network connectivity problems.
* Repository availability problems.
* Invalid extension metadata.
* GNOME Shell version incompatibility.
* Installation permission problems.
* An extension that is no longer available.

Check the extension's details and try again after resolving the underlying issue.

# 🗁 Extension Does Not Work After Installation

An extension may install successfully but fail during activation.

Inspect its status:

```bash
gnome-extensions info example-extension@example.com
```

Check GNOME Shell messages:

```bash
journalctl -b | grep -i 'gnome-shell'
```

Disable the problematic extension:

```bash
gnome-extensions disable example-extension@example.com
```

Check whether a compatible extension release is available.

# 🗁 Extension Manager Cannot Connect to the Repository

If online extension discovery fails:

1. Verify internet connectivity.
2. Check whether the extension repository is accessible.
3. Restart Extension Manager.
4. Check whether a proxy or firewall is blocking the connection.
5. Try again later if the repository is temporarily unavailable.

Online browsing and local extension management are separate capabilities. Previously installed extensions may remain manageable even when online discovery is unavailable.

# 🗁 Practical Exercises

# 🗁 Exercise: Install Extension Manager

1. Check whether Extension Manager is available in your Ubuntu repositories.
2. Install it through APT or Flatpak.
3. Launch the application.
4. Explore its main interface.
5. Identify the Browse and Installed sections.

# 🗁 Exercise: Discover an Extension

1. Open Browse.
2. Search for a clipboard-management extension.
3. Review its description.
4. Check its compatibility.
5. Inspect available configuration options.
6. Identify its source repository if available.

# 🗁 Exercise: Install and Configure an Extension

1. Select a compatible extension.
2. Install it.
3. Enable it.
4. Open its preferences.
5. Change an available setting.
6. Verify the result on the desktop.
7. Disable the extension.
8. Enable it again.

# 🗁 Exercise: Manage Extension Updates

1. Open Extension Manager.
2. Inspect the installed extension list.
3. Check for available updates.
4. Review update information.
5. Apply an available update.
6. Verify that the extension still works.

# 🗁 Exercise: Compare Extension Management Tools

Compare these tools:

* GNOME Extensions website.
* GNOME Extensions application.
* Extension Manager.
* GNOME Tweaks.
* `gnome-extensions` command-line utility.

For each tool, identify its primary purpose and the operations it supports.

# 🗁 Knowledge Check

1. What is Extension Manager?
2. Which GNOME desktop component does it manage?
3. What is the purpose of the Browse section?
4. What is the purpose of the Installed section?
5. How does installing an extension differ from enabling it?
6. How can extension preferences be configured?
7. Why should extension compatibility be checked before installation?
8. How does Extension Manager differ from GNOME Tweaks?
9. Can Extension Manager manage extensions installed through other compatible tools?
10. Which command lists installed GNOME Shell extensions?
11. Why might an extension fail after a GNOME upgrade?
12. What should you investigate when online extension discovery fails?

# 🗁 Key Takeaways

* Extension Manager is a graphical application for discovering and managing GNOME Shell extensions.
* It provides online extension browsing and local extension management.
* It supports installing, enabling, disabling, configuring, updating, and removing extensions.
* It is separate from GNOME Settings, GNOME Tweaks, and the GNOME Extensions application.
* Extensions can be managed through graphical interfaces or the `gnome-extensions` command.
* GNOME Shell version compatibility is important when installing extensions.
* Extension Manager does not replace GNOME Shell or the extension framework.
* Installed extensions should be reviewed and maintained to keep the desktop stable.

# 🗁 Further Reading

* [Extension Manager Source Repository](https://github.com/mjakeman/extension-manager)
* [Official GNOME Extensions Website](https://extensions.gnome.org/)
* [GNOME Shell Extensions Guide](https://gjs.guide/extensions/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Flathub Extension Manager](https://flathub.org/apps/com.mattjakeman.ExtensionManager)
