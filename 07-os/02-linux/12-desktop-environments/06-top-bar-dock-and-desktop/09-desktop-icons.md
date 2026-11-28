# Desktop Icons

Desktop icons provide quick access to files, folders, mounted drives, and application shortcuts directly from the desktop environment.

In Ubuntu GNOME, desktop icon functionality is not handled entirely by GNOME Shell. It is commonly provided by a separate desktop-icons extension or application.

Understanding desktop icon management helps you customize the desktop, organize files, create shortcuts, and troubleshoot missing desktop icons.

# 🗁 Understanding Desktop Icons

A desktop icon is a graphical representation of an item available on your system.

Common desktop icons include:

| Icon | Purpose |
|---|---|
| Home | Opens the user's home directory |
| Trash | Provides access to deleted files |
| Mounted drive | Opens an attached storage device |
| File shortcut | Opens a specific file |
| Folder shortcut | Opens a specific directory |
| Application shortcut | Launches an installed application |

Desktop icons provide convenient access without requiring users to open the file manager first.

# 🗁 How Desktop Icons Work in GNOME

GNOME Shell does not provide traditional desktop icon management as part of its core desktop interface.

Ubuntu traditionally provides desktop icon functionality through an extension called Desktop Icons NG (DING).

DING is responsible for features such as:

* Displaying files and folders on the desktop.
* Creating desktop shortcuts.
* Showing mounted storage devices.
* Displaying the Trash icon.
* Arranging desktop icons.
* Managing desktop icon interactions.

The implementation may differ across Ubuntu releases.

# 🗁 Identify the Desktop Icon Extension

List installed GNOME Shell extensions:

```bash
gnome-extensions list
```

Search for desktop icon extensions:

```bash
gnome-extensions list | grep -i desktop
```

A commonly used extension UUID is:

```bash
ding@rastersoft.com
```

Inspect the extension:

```bash
gnome-extensions info ding@rastersoft.com
```

The output provides information about the extension's installation and enabled status.

If the extension is not installed, the command will report that it cannot be found.

# 🗁 Enable or Disable Desktop Icons

If Desktop Icons NG is installed, you can enable or disable it from the terminal.

Enable desktop icons:

```bash
gnome-extensions enable ding@rastersoft.com
```

Disable desktop icons:

```bash
gnome-extensions disable ding@rastersoft.com
```

Check enabled extensions:

```bash
gnome-extensions list --enabled
```

Disabling the extension removes its desktop icon functionality but does not delete the files or folders represented by those icons.

# 🗁 Install Desktop Icons NG

Desktop Icons NG may be available through GNOME Extensions or Ubuntu's package repositories, depending on the Ubuntu release.

First, search the package repositories:

```bash
apt search gnome-shell-extension-desktop-icons
```

You can also inspect available packages:

```bash
apt search ding
```

If your Ubuntu release provides a suitable package, install it using its actual package name:

```bash
sudo apt install PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the package identified by your package search.

Alternatively, visit the GNOME Extensions website:

[Desktop Icons NG (DING)](https://extensions.gnome.org/extension/2087/desktop-icons-ng-ding/)

Check compatibility with your GNOME Shell version before installing.

# 🗁 Open Desktop Icons Preferences

Desktop Icons NG provides configuration options for desktop icon behavior.

If the extension is installed, open its preferences:

```bash
gnome-extensions prefs ding@rastersoft.com
```

Depending on the version, available preferences may include:

* Icon size.
* Icon arrangement.
* Grid spacing.
* Displaying mounted drives.
* Displaying the Trash icon.
* Displaying the Home icon.
* Showing or hiding desktop files.
* Single-click or double-click activation.

Not every option is available in every release.

# 🗁 Change Desktop Icon Size

Desktop Icons NG versions commonly provide several icon-size options.

These may include:

| Size | Description |
|---|---|
| Small | Displays compact desktop icons |
| Medium | Provides a balanced icon size |
| Large | Displays larger desktop icons |
| Standard | Uses the extension's default size |

To change the icon size:

1. Open the Extensions application.
2. Locate Desktop Icons NG.
3. Open its preferences.
4. Find the icon-size setting.
5. Select the desired size.

The exact interface depends on the installed extension version.

# 🗁 Show or Hide the Home Icon

The Home icon provides direct access to the user's home directory.

Its location is generally:

```bash
/home/USERNAME
```

The shortcut can be useful when accessing personal files, downloads, documents, and development projects.

To manage the Home icon:

1. Open Desktop Icons NG preferences.
2. Locate the option for displaying the Home icon.
3. Enable or disable the option.

The setting changes desktop visibility, not the actual home directory.

# 🗁 Show or Hide the Trash Icon

The Trash icon provides access to deleted files that have not yet been permanently removed.

On Ubuntu, the user's Trash directory is generally located at:

```bash
~/.local/share/Trash/
```

You can inspect its contents:

```bash
ls -la ~/.local/share/Trash/
```

The directory commonly contains:

* `files/` — Deleted files.
* `info/` — Metadata describing deleted files.

To display or hide the Trash icon:

1. Open Desktop Icons NG preferences.
2. Find the Trash icon option.
3. Enable or disable it.

Hiding the icon does not remove the Trash directory or its contents.

# 🗁 Display Mounted Drives on the Desktop

Desktop Icons NG can display mounted storage devices as desktop icons.

Examples include:

* USB flash drives.
* External hard drives.
* Mounted partitions.
* Other removable storage devices.

To inspect mounted filesystems:

```bash
lsblk
```

Display filesystem mount points:

```bash
findmnt
```

Display available disk space:

```bash
df -h
```

When a supported storage device is mounted, the extension may display an icon that provides direct access to it.

The visibility of mounted drives can be controlled through the extension's preferences.

# 🗁 Create Desktop Application Shortcuts

You can create desktop shortcuts for applications using `.desktop` launcher files.

Application launchers are commonly stored in:

```bash
/usr/share/applications/
```

User-specific application launchers are commonly stored in:

```bash
~/.local/share/applications/
```

Desktop shortcuts can be created by copying an existing application launcher.

For example, create a desktop directory if it does not exist:

```bash
mkdir -p ~/Desktop
```

Copy the Firefox launcher:

```bash
cp /usr/share/applications/firefox.desktop ~/Desktop/
```

The actual launcher filename may differ depending on how Firefox was installed.

Inspect available launchers:

```bash
ls /usr/share/applications/
```

Some Ubuntu configurations require you to explicitly allow launching a copied desktop file.

For example:

```bash
chmod +x ~/Desktop/firefox.desktop
```

Depending on the desktop icon implementation, you may also need to right-click the launcher and select **Allow Launching**.

# 🗁 Create a Custom Desktop Launcher

You can create your own application shortcut using a `.desktop` file.

Create a launcher:

```bash
nano ~/Desktop/my-application.desktop
```

Add the following content:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=My Application
Comment=Launch my application
Exec=firefox
Icon=firefox
Terminal=false
Categories=Network;WebBrowser;
```

Save the file.

Make it executable:

```bash
chmod +x ~/Desktop/my-application.desktop
```

Depending on your desktop icon implementation, right-click the launcher and select **Allow Launching**.

The `Exec` entry specifies the command to execute, while `Icon` specifies the application icon.

# 🗁 Understand Desktop Launcher Fields

A `.desktop` file uses the Desktop Entry specification.

| Field | Purpose |
|---|---|
| `Type` | Defines the entry type |
| `Name` | Application or launcher name |
| `Comment` | Description of the launcher |
| `Exec` | Command executed when launched |
| `Icon` | Icon name or icon path |
| `Terminal` | Determines whether to launch inside a terminal |
| `Categories` | Application categories |
| `Path` | Optional working directory |

A common launcher uses:

```ini
Type=Application
```

Other entry types include `Link` and `Directory`.

For additional information, see the [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/).

# 🗁 Arrange Desktop Icons

Desktop Icons NG provides icon arrangement and placement features.

Depending on the installed version, you may be able to:

* Arrange icons in a grid.
* Move icons manually.
* Sort icons by name.
* Change icon alignment.
* Adjust grid spacing.
* Select multiple icons.

The extension may also maintain desktop icon positions between sessions.

If icon positions are not preserved, check the extension's settings and whether the desktop directory is accessible.

# 🗁 Change the Desktop Directory

By default, Ubuntu commonly uses:

```bash
~/Desktop
```

The actual desktop directory can be configured through the XDG user directories system.

Inspect the current desktop directory:

```bash
xdg-user-dir DESKTOP
```

Inspect all configured user directories:

```bash
xdg-user-dirs-update --force
cat ~/.config/user-dirs.dirs
```

The configuration file may contain an entry such as:

```bash
XDG_DESKTOP_DIR="$HOME/Desktop"
```

To change the desktop directory, edit the configuration file:

```bash
nano ~/.config/user-dirs.dirs
```

For example:

```bash
XDG_DESKTOP_DIR="$HOME/Workspace"
```

Create the new directory:

```bash
mkdir -p ~/Workspace
```

Update the user directory configuration:

```bash
xdg-user-dirs-update
```

Check the result:

```bash
xdg-user-dir DESKTOP
```

Some desktop environments and extensions may require a new session before reflecting the change.

# 🗁 Hide Desktop Icons Without Uninstalling the Extension

If Desktop Icons NG provides a visibility option, use its preferences to hide desktop icons.

Alternatively, disable the extension:

```bash
gnome-extensions disable ding@rastersoft.com
```

To restore desktop icons:

```bash
gnome-extensions enable ding@rastersoft.com
```

This is preferable to uninstalling the extension when you only want to temporarily hide desktop icons.

# 🗁 Troubleshooting Desktop Icons

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Desktop icons are missing | Desktop icon extension is disabled | Enable the installed extension |
| Extension cannot be found | Extension is not installed | Check available packages or GNOME Extensions |
| Desktop icons do not appear after installation | Extension is incompatible | Check GNOME Shell compatibility |
| Application shortcut does not launch | Launcher is not trusted or has an invalid command | Check `Exec` and allow launching |
| Trash icon is missing | Trash display option is disabled | Enable it in extension preferences |
| Mounted drives do not appear | Drive display option is disabled or device is not mounted | Inspect extension preferences and `findmnt` |
| Icon positions are not preserved | Extension configuration or desktop directory issue | Check extension settings and permissions |
| Desktop directory is incorrect | XDG directory configuration is incorrect | Inspect `user-dirs.dirs` |

Inspect the extension:

```bash
gnome-extensions info ding@rastersoft.com
```

Inspect recent GNOME Shell messages:

```bash
journalctl --user -b | grep -iE 'gnome-shell|desktop-icons|ding'
```

Check desktop directory permissions:

```bash
ls -ld ~/Desktop
```

Check the configured desktop directory:

```bash
xdg-user-dir DESKTOP
```

# 🗁 Practical Lab

**Objective:** Configure desktop icons and create an application shortcut in Ubuntu.

**STEP 1: IDENTIFY THE DESKTOP ICON EXTENSION**

Run:

```bash
gnome-extensions list | grep -i desktop
```

Identify whether Desktop Icons NG is installed.

**STEP 2: CHECK EXTENSION STATUS**

Run:

```bash
gnome-extensions info ding@rastersoft.com
```

**STEP 3: ENABLE DESKTOP ICONS**

If installed, run:

```bash
gnome-extensions enable ding@rastersoft.com
```

**STEP 4: OPEN DESKTOP ICON PREFERENCES**

Run:

```bash
gnome-extensions prefs ding@rastersoft.com
```

Explore the available icon settings.

**STEP 5: CREATE A DESKTOP DIRECTORY**

Run:

```bash
mkdir -p ~/Desktop
```

**STEP 6: CREATE A CUSTOM LAUNCHER**

Run:

```bash
nano ~/Desktop/terminal.desktop
```

Add:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Terminal
Comment=Open the terminal
Exec=gnome-terminal
Icon=utilities-terminal
Terminal=false
Categories=System;TerminalEmulator;
```

Save the file.

Make it executable:

```bash
chmod +x ~/Desktop/terminal.desktop
```

If required, right-click the launcher and select **Allow Launching**.

If `gnome-terminal` is not installed, replace the `Exec` command with the terminal emulator available on your system.

**STEP 7: INSPECT THE DESKTOP DIRECTORY**

Run:

```bash
ls -la ~/Desktop
```

Verify that the launcher exists.

**STEP 8: RESTORE THE ORIGINAL STATE**

If you disabled the extension during testing, re-enable it:

```bash
gnome-extensions enable ding@rastersoft.com
```

# 🗁 Knowledge Check

1. What are desktop icons used for?
2. Why does GNOME use an extension for traditional desktop icon functionality?
3. What is Desktop Icons NG?
4. How can you identify installed desktop icon extensions?
5. How can you enable or disable Desktop Icons NG?
6. Where are application `.desktop` files commonly stored?
7. What is the purpose of the `Exec` field?
8. What is the purpose of the `Icon` field?
9. Where is the user's Trash directory stored?
10. How can you identify the configured desktop directory?

# 🗁 Key Takeaways

* Desktop icons provide quick access to files, folders, drives, and application launchers.
* GNOME traditionally relies on extensions for desktop icon management.
* Desktop Icons NG is a commonly used implementation in Ubuntu.
* GNOME extension preferences provide graphical desktop icon customization.
* `.desktop` files define application launchers.
* The XDG user directories system determines the configured desktop directory.
* Hiding desktop icons does not delete the underlying files or folders.
* Extension compatibility depends on the installed GNOME Shell version.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [Desktop Icons NG (DING)](https://extensions.gnome.org/extension/2087/desktop-icons-ng-ding/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/)
* [XDG User Directories](https://www.freedesktop.org/wiki/Software/xdg-user-dirs/)
