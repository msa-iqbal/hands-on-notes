# Installing GNOME Tweaks and Extension Manager

GNOME provides a standard Settings application for managing common desktop preferences. However, many advanced appearance and customization options are not available through the default interface.

Two useful tools for extending GNOME desktop management are:

* **GNOME Tweaks:** Provides additional controls for themes, fonts, window behavior, keyboard, mouse, and startup applications.
* **Extension Manager:** Provides a graphical interface for browsing, installing, updating, configuring, and removing GNOME Shell extensions.

These tools are particularly useful on Ubuntu, where GNOME is the foundation of the desktop environment and Ubuntu adds its own desktop integrations.

This lab covers installation, verification, basic usage, and troubleshooting for both applications.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand the purpose of GNOME Tweaks and Extension Manager.
* Install both applications using APT.
* Verify their installation.
* Launch them from the terminal and application grid.
* Use GNOME Tweaks to customize desktop preferences.
* Use Extension Manager to manage GNOME Shell extensions.
* Understand the difference between system-wide and user-installed extensions.
* Troubleshoot common installation and compatibility problems.

# 🗁 Understanding GNOME Tweaks

### 🖆 What Is GNOME Tweaks?

GNOME Tweaks is an advanced configuration utility for the GNOME desktop environment.

The default GNOME Settings application focuses on common desktop preferences. GNOME Tweaks exposes additional controls that are useful for desktop customization.

Its features can include:

| Section | Purpose |
|---|---|
| Appearance | Manage GTK themes, icons, cursors, and Shell themes |
| Fonts | Configure interface, document, monospace, and legacy window-title fonts |
| Keyboard and Mouse | Configure selected input and interaction preferences |
| Windows | Customize titlebar actions and window behavior |
| Top Bar | Configure available top-bar preferences |
| Workspaces | Manage workspace behavior |
| Startup Applications | Manage applications launched during login |
| Extensions | Inspect and configure supported GNOME Shell extensions |

The available sections depend on the GNOME Tweaks version and the installed desktop environment.

### 🖆 GNOME Tweaks vs GNOME Settings

These applications serve different purposes.

| Feature | GNOME Settings | GNOME Tweaks |
|---|---|---|
| Display resolution | Yes | No |
| Wi-Fi and network | Yes | No |
| Bluetooth | Yes | No |
| Sound | Yes | No |
| GTK theme selection | Limited | Yes |
| Icon theme selection | Limited | Yes |
| Cursor theme selection | Limited | Yes |
| Advanced font configuration | Limited | Yes |
| Window titlebar behavior | Limited | Yes |
| Startup application management | Limited | Yes |
| Advanced desktop customization | Limited | Yes |

GNOME Settings remains the primary application for standard system and desktop preferences. GNOME Tweaks complements it with additional controls.

# 🗁 Installing GNOME Tweaks

### 🖆 Update the APT Package Index

Before installing software, update the package index:

```bash
sudo apt update
```

This refreshes package information from the configured repositories.

### 🖆 Install GNOME Tweaks

Run:

```bash
sudo apt install gnome-tweaks
```

APT resolves and installs the required dependencies.

Confirm the installation when prompted.

### 🖆 Verify the Installed Package

Run:

```bash
apt policy gnome-tweaks
```

The output includes the installed version when the package is installed.

You can also inspect the package status:

```bash
dpkg -l gnome-tweaks
```

A package status beginning with `ii` indicates that the package is installed.

### 🖆 Verify the Executable

Run:

```bash
command -v gnome-tweaks
```

The command should return the executable's path.

For example:

```text
/usr/bin/gnome-tweaks
```

### 🖆 Launch GNOME Tweaks

Start the application from the terminal:

```bash
gnome-tweaks
```

You can also:

1. Open the Activities Overview.
2. Open the application grid.
3. Search for `Tweaks`.
4. Select the GNOME Tweaks application.

<text> </text>

# 🗁 Exploring GNOME Tweaks

### 🖆 Appearance

Open the Appearance section.

Depending on the installed version, you may find options for:

* Applications theme.
* Cursor theme.
* Icon theme.
* Shell theme.

The selected themes must be installed before they can be applied.

For example, Ubuntu commonly includes the Yaru theme family.

Inspect installed theme directories:

```bash
ls /usr/share/themes/
```

Inspect installed icon themes:

```bash
ls /usr/share/icons/
```

User-installed themes may also be located in:

```text
~/.themes/
~/.local/share/themes/
```

User-installed icon themes may be located in:

```text
~/.icons/
~/.local/share/icons/
```

### 🖆 Fonts

Open the Fonts section.

You may find controls for:

* Interface Text.
* Document Text.
* Monospace Text.
* Legacy Window Titles.
* Text scaling.

Inspect the current interface font:

```bash
gsettings get org.gnome.desktop.interface font-name
```

Inspect the current monospace font:

```bash
gsettings get org.gnome.desktop.interface monospace-font-name
```

Inspect the document font:

```bash
gsettings get org.gnome.desktop.interface document-font-name
```

GNOME Tweaks provides a graphical way to change these preferences.

### 🖆 Keyboard and Mouse

The Keyboard and Mouse section provides selected advanced input preferences.

Depending on the GNOME version, options may include:

* Keyboard behavior.
* Mouse acceleration.
* Pointer-related settings.
* Touchpad behavior.
* Additional input preferences.

For hardware-level configuration and standard input settings, also use GNOME Settings.

### 🖆 Windows

The Windows section provides additional window-management preferences.

Depending on the version, available options may include:

* Titlebar button placement.
* Double-click actions.
* Middle-click actions.
* Focus behavior.
* Window titlebar behavior.

These preferences are useful when adapting GNOME to a preferred window-management workflow.

### 🖆 Top Bar

The Top Bar section provides selected controls for the GNOME Shell top bar.

Depending on the GNOME version, it may expose options such as:

* Clock visibility.
* Date visibility.
* Weekday visibility.
* Calendar week numbers.
* Battery percentage.

Some controls may be unavailable because of GNOME version differences or changes to Shell functionality.

### 🖆 Workspaces

The Workspaces section controls available workspace-related preferences.

Depending on the version, it may include:

* Dynamic or fixed workspaces.
* Number of workspaces.
* Workspace behavior across monitors.

For more detailed workspace behavior, inspect GNOME Settings and the relevant GNOME Shell configuration.

### 🖆 Startup Applications

The Startup Applications section allows selected applications to start automatically when the user logs in.

Examples include:

* Clipboard managers.
* Synchronization utilities.
* Productivity applications.
* Background tools.
* User-installed desktop utilities.

Inspect user autostart entries:

```bash
ls -la ~/.config/autostart/
```

System-wide autostart entries are commonly stored in:

```bash
ls -la /etc/xdg/autostart/
```

GNOME Tweaks provides a graphical interface for managing supported startup applications.

# 🗁 Understanding GNOME Shell Extensions

### 🖆 What Are GNOME Shell Extensions?

GNOME Shell extensions modify or extend the behavior of the GNOME desktop.

They can add features or customize existing components.

Examples include:

* Dock customization.
* Top-bar indicators.
* Application menus.
* Window tiling.
* Clipboard history.
* Workspace enhancements.
* System monitoring indicators.
* Appearance customization.

Extensions are implemented using technologies supported by GNOME Shell and interact with its desktop interface.

### 🖆 System Extensions and User Extensions

GNOME Shell extensions can be installed at different levels.

| Type | Common location | Management |
|---|---|---|
| System-wide extensions | `/usr/share/gnome-shell/extensions/` | Usually installed through system packages |
| User-installed extensions | `~/.local/share/gnome-shell/extensions/` | Usually installed for the current user |

System extensions may be provided by Ubuntu packages.

User extensions are generally installed independently for a specific user.

Inspect system-wide extensions:

```bash
ls -la /usr/share/gnome-shell/extensions/
```

Inspect user-installed extensions:

```bash
ls -la ~/.local/share/gnome-shell/extensions/
```

### 🖆 GNOME Shell Extension Compatibility

Extensions depend on GNOME Shell APIs.

An extension developed for one GNOME release may not work correctly on another.

Before installing an extension, check:

* Supported GNOME Shell versions.
* Extension maintenance status.
* Recent updates.
* Known compatibility problems.
* Required permissions or dependencies.

A compatible extension is generally more reliable than one that has not been maintained for several GNOME releases.

# 🗁 Understanding Extension Manager

### 🖆 What Is Extension Manager?

Extension Manager is a graphical application for managing GNOME Shell extensions.

It provides a convenient alternative to managing every extension through the browser.

Its features commonly include:

* Browsing available extensions.
* Searching for extensions.
* Installing extensions.
* Enabling and disabling extensions.
* Updating extensions.
* Removing user-installed extensions.
* Accessing extension preferences.
* Viewing extension information.

The exact features depend on the installed Extension Manager version.

### 🖆 Extension Manager vs GNOME Extensions Website

Both provide ways to discover and manage GNOME Shell extensions.

| Feature | Extension Manager | GNOME Extensions Website |
|---|---|---|
| Browse extensions | Yes | Yes |
| Search extensions | Yes | Yes |
| Install extensions | Yes | Yes |
| Enable and disable extensions | Yes | Yes |
| Update extensions | Supported | Supported through compatible integration |
| Manage preferences | Supported | Depends on browser integration |
| Browser integration | Not required for its core workflow | Commonly required |

Extension Manager provides a dedicated desktop interface, while the website provides a browser-based extension directory.

# 🗁 Installing Extension Manager

### 🖆 Check Package Availability

On Ubuntu, search the configured repositories:

```bash
apt search gnome-shell-extension-manager
```

The package is commonly named:

```text
gnome-shell-extension-manager
```

Package availability can depend on the Ubuntu release and enabled repositories.

### 🖆 Install Extension Manager Using APT

Run:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

APT installs the application and its dependencies.

### 🖆 Verify the Installation

Inspect the package:

```bash
apt policy gnome-shell-extension-manager
```

Check its package status:

```bash
dpkg -l gnome-shell-extension-manager
```

Find the executable:

```bash
command -v gnome-extension-manager
```

If the executable is not found, inspect the package's installed files:

```bash
dpkg -L gnome-shell-extension-manager | grep '/bin/'
```

### 🖆 Launch Extension Manager

Run:

```bash
gnome-extension-manager
```

You can also launch it through the Activities Overview:

1. Open the application grid.
2. Search for `Extension Manager`.
3. Select the application.

# 🗁 Exploring Extension Manager

### 🖆 Browse Extensions

Open Extension Manager.

Select the Browse section or equivalent browsing interface.

You can search for extensions by name or functionality.

Examples of extension categories include:

* Dock and panel customization.
* Productivity.
* Appearance.
* System monitoring.
* Window management.
* Application launchers.

### 🖆 Inspect Extension Information

Before installing an extension, inspect its available information.

Look for:

* Extension name.
* Description.
* Author.
* Supported GNOME versions.
* Update information.
* User feedback.
* Known issues.

Do not install extensions solely because their names sound useful. Compatibility and maintenance are important factors.

### 🖆 Install an Extension

The general workflow is:

1. Open Extension Manager.
2. Navigate to Browse.
3. Search for an extension.
4. Open its details.
5. Review its compatibility information.
6. Select Install.
7. Wait for installation to complete.
8. Verify that it appears in the Installed section.

The extension may be enabled automatically or may require a separate enable action.

### 🖆 Enable an Extension

Open the Installed section.

Find the extension and enable its switch.

The extension should become active if it is compatible with the running GNOME Shell version.

### 🖆 Disable an Extension

Open the Installed section.

Find the extension and disable its switch.

Disabling an extension stops its functionality without necessarily removing its files or preferences.

### 🖆 Open Extension Preferences

Some extensions provide configurable preferences.

Examples include:

* Dock position.
* Panel behavior.
* Indicator visibility.
* Icon size.
* Keyboard shortcuts.
* Workspace behavior.

Select the extension's preferences or settings control when available.

Not every extension provides a configuration interface.

### 🖆 Update Extensions

Open the Installed section and inspect available updates.

If an update is available, use the application's update controls.

Keeping extensions updated can resolve compatibility problems and improve reliability.

### 🖆 Remove a User-Installed Extension

Select the extension and use its removal option.

Removing an extension is different from disabling it.

Before removal, consider whether you need to preserve its configuration or custom settings.

System-wide extensions installed through Ubuntu packages should normally be managed through APT rather than removed manually from system directories.

# 🗁 Managing Extensions from the Terminal

### 🖆 List Installed Extensions

Run:

```bash
gnome-extensions list
```

This lists extensions known to GNOME Shell.

### 🖆 List Enabled Extensions

Run:

```bash
gnome-extensions list --enabled
```

### 🖆 List Disabled Extensions

Run:

```bash
gnome-extensions list --disabled
```

### 🖆 Inspect Extension Information

Use:

```bash
gnome-extensions info EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

### 🖆 Enable an Extension

Run:

```bash
gnome-extensions enable EXTENSION_UUID
```

### 🖆 Disable an Extension

Run:

```bash
gnome-extensions disable EXTENSION_UUID
```

### 🖆 Inspect the GNOME Extensions Command

Run:

```bash
gnome-extensions --help
```

This displays available subcommands and options supported by the installed GNOME version.

# 🗁 Understanding the GNOME Extensions Website

### 🖆 Open the Official Extension Directory

The official GNOME Shell Extensions website is:

[https://extensions.gnome.org/](https://extensions.gnome.org/)

It provides a searchable directory of GNOME Shell extensions.

### 🖆 Inspect Extension Compatibility

Before installing an extension through the website:

1. Search for the extension.
2. Open its details.
3. Inspect supported GNOME Shell versions.
4. Review its description and maintenance information.
5. Check whether it is suitable for your current desktop.

### 🖆 Understand Browser Integration

The browser-based installation workflow may require additional integration components.

On Ubuntu, the `chrome-gnome-shell` package has historically provided browser integration for the GNOME Extensions website.

However, the recommended installation workflow can vary by Ubuntu and GNOME version.

Extension Manager avoids relying on this browser integration for its core extension-management workflow.

# 🗁 Troubleshooting Installation Problems

### 🖆 Package Cannot Be Located

If APT reports that a package cannot be found, refresh the package index:

```bash
sudo apt update
```

Check package availability:

```bash
apt search gnome-tweaks
apt search gnome-shell-extension-manager
```

Inspect enabled repositories:

```bash
apt policy gnome-tweaks
apt policy gnome-shell-extension-manager
```

If the package is unavailable, verify the Ubuntu release and its configured software sources.

Do not add an unrelated third-party repository simply to install a desktop utility.

### 🖆 Application Does Not Launch

Try launching the application from the terminal:

```bash
gnome-tweaks
```

Or:

```bash
gnome-extension-manager
```

Check whether the executable exists:

```bash
command -v gnome-tweaks
command -v gnome-extension-manager
```

Inspect application-related errors in the terminal.

You can also inspect recent user-session logs:

```bash
journalctl --user -b -n 100
```

### 🖆 Extension Manager Does Not Show Extensions

Inspect GNOME Shell's extension list:

```bash
gnome-extensions list
```

Check whether the expected extension directories exist:

```bash
ls -la ~/.local/share/gnome-shell/extensions/
```

Also inspect system extensions:

```bash
ls -la /usr/share/gnome-shell/extensions/
```

An extension may not appear as expected if it is incompatible, incorrectly installed, or unavailable to the current GNOME Shell session.

### 🖆 Extension Cannot Be Enabled

Inspect the extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Check:

* GNOME Shell compatibility.
* Extension installation location.
* Extension metadata.
* Extension errors in the journal.

Search the current boot logs:

```bash
journalctl -b | grep -iE 'gnome-shell|extension'
```

A compatibility problem may require a newer extension version or a different extension.

### 🖆 GNOME Tweaks Does Not Show Shell Theme Controls

The GNOME Shell theme feature may require the User Themes extension.

Check installed extensions:

```bash
gnome-extensions list
```

If the User Themes extension is available, enable it using its actual UUID.

The extension is commonly identified by:

```text
user-theme@gnome-shell-extensions.gcampax.github.com
```

Its availability depends on the installed GNOME Shell extensions package and GNOME version.

After enabling it, reopen GNOME Tweaks and inspect the Appearance section.

### 🖆 Theme Changes Do Not Apply

Possible causes include:

* The theme is not installed in a recognized directory.
* The selected theme is incompatible with the GTK version.
* The GNOME Shell theme feature is not enabled.
* The application uses GTK 4 or Libadwaita styling that does not follow traditional GTK theme settings.
* The desktop session needs to be restarted.

Inspect installed themes:

```bash
ls /usr/share/themes/
ls ~/.themes/ 2>/dev/null
ls ~/.local/share/themes/ 2>/dev/null
```

Inspect the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 Extension Manager Is Outdated

Inspect its installed version:

```bash
apt policy gnome-shell-extension-manager
```

Refresh package information:

```bash
sudo apt update
```

Upgrade the package when an appropriate repository update is available:

```bash
sudo apt install --only-upgrade gnome-shell-extension-manager
```

The version available through APT depends on the Ubuntu release and enabled repositories.

# 🗁 Practical Exercises

### 🖆 Exercise: Install GNOME Tweaks

Update package information:

```bash
sudo apt update
```

Install GNOME Tweaks:

```bash
sudo apt install gnome-tweaks
```

Verify the package:

```bash
apt policy gnome-tweaks
```

Launch the application:

```bash
gnome-tweaks
```

Explore its available sections and record which customization options are available on your system.

### 🖆 Exercise: Inspect Appearance Settings

Run:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
```

Open GNOME Tweaks and compare the displayed appearance preferences with the command output.

### 🖆 Exercise: Install Extension Manager

Install the application:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Verify the package:

```bash
apt policy gnome-shell-extension-manager
```

Launch it:

```bash
gnome-extension-manager
```

Explore its browsing and installed-extension sections.

### 🖆 Exercise: Inspect Installed Extensions

Run:

```bash
gnome-extensions list
```

Then inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Record the extension UUIDs.

### 🖆 Exercise: Disable and Re-enable an Extension

Choose a nonessential extension that you can safely test.

Inspect it:

```bash
gnome-extensions info EXTENSION_UUID
```

Disable it:

```bash
gnome-extensions disable EXTENSION_UUID
```

Verify the disabled state:

```bash
gnome-extensions list --disabled
```

Re-enable it:

```bash
gnome-extensions enable EXTENSION_UUID
```

Verify that it is enabled:

```bash
gnome-extensions list --enabled
```

Replace `EXTENSION_UUID` with the identifier of the extension you selected.

### 🖆 Exercise: Create a Desktop Customization Report

Collect application versions:

```bash
gnome-shell --version
apt policy gnome-tweaks
apt policy gnome-shell-extension-manager
```

Collect desktop information:

```bash
echo "Desktop: $XDG_CURRENT_DESKTOP"
echo "Session: $DESKTOP_SESSION"
echo "Session type: $XDG_SESSION_TYPE"
```

List installed extensions:

```bash
gnome-extensions list
```

Save your findings in a text file.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is GNOME Tweaks?
2. How does GNOME Tweaks differ from GNOME Settings?
3. Which command installs GNOME Tweaks on Ubuntu?
4. How can you verify that GNOME Tweaks is installed?
5. Which GNOME Tweaks section manages GTK themes and icon themes?
6. Which section manages font preferences?
7. What is the purpose of Extension Manager?
8. Which command installs Extension Manager through APT?
9. How can you launch Extension Manager from a terminal?
10. What is a GNOME Shell extension?
11. What is the difference between a system-wide extension and a user-installed extension?
12. Where are user-installed GNOME Shell extensions commonly stored?
13. How can you list installed extensions?
14. How can you list enabled extensions?
15. How can you disable an extension?
16. What is the difference between disabling and removing an extension?
17. Why is GNOME Shell version compatibility important?
18. What is the purpose of the User Themes extension?
19. Why might a theme not affect every GTK application?
20. Why is Extension Manager useful even when the GNOME Extensions website is available?

### 🖆 Answers

1. It is an advanced configuration utility for additional GNOME desktop preferences.
2. GNOME Settings manages standard desktop and system preferences, while Tweaks provides additional customization controls.
3. `sudo apt install gnome-tweaks`.
4. Use `apt policy gnome-tweaks`, `dpkg -l gnome-tweaks`, or `command -v gnome-tweaks`.
5. Appearance.
6. Fonts.
7. It provides a graphical interface for browsing and managing GNOME Shell extensions.
8. `sudo apt install gnome-shell-extension-manager`.
9. Run `gnome-extension-manager`.
10. It is software that adds or changes GNOME Shell desktop functionality.
11. System-wide extensions are generally available to multiple users; user extensions are installed for an individual account.
12. `~/.local/share/gnome-shell/extensions/`.
13. Run `gnome-extensions list`.
14. Run `gnome-extensions list --enabled`.
15. Run `gnome-extensions disable EXTENSION_UUID`.
16. Disabling stops an extension from running; removing deletes its installed files.
17. GNOME Shell APIs change between releases, potentially making older extensions incompatible.
18. It enables supported GNOME Shell theme customization.
19. GTK versions, Libadwaita, and application-specific styling can affect theme compatibility.
20. It provides a dedicated desktop interface that does not require browser integration for its core management workflow.

# 🗁 Key Takeaways

* GNOME Tweaks provides additional GNOME customization options beyond the default Settings application.
* Extension Manager provides a graphical way to discover, install, update, configure, and remove GNOME Shell extensions.
* Both applications can be installed through Ubuntu's APT package manager when available in the configured repositories.
* GNOME Tweaks is useful for managing appearance, fonts, window behavior, and startup applications.
* GNOME Shell extensions add functionality and customization to the desktop.
* System-wide extensions and user-installed extensions have different installation locations and management methods.
* The `gnome-extensions` command provides terminal-based extension management.
* Extension compatibility depends on the GNOME Shell version.
* Theme customization can require additional components, such as the User Themes extension.
* Application styling may differ between GTK versions and Libadwaita-based applications.

# 🗁 Further Reading

* [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GNOME Shell Extensions Documentation](https://gjs.guide/extensions/)
* [Extension Manager](https://github.com/mjakeman/extension-manager)
* [GNOME Documentation](https://help.gnome.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
