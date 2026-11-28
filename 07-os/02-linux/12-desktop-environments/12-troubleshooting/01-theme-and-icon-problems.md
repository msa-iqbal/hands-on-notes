# Theme and Icon Problems in GNOME

GNOME allows users to customize the desktop appearance through GTK themes, icon themes, cursor themes, GNOME Shell themes, fonts, and other visual settings.

Theme-related problems can occur when:

* A theme is incompatible with the installed GNOME version.
* A theme does not support GTK 4 or Libadwaita applications.
* Theme files are installed in the wrong directory.
* Required theme dependencies are missing.
* GNOME Shell extensions interfere with appearance settings.
* Icon themes contain incomplete or invalid assets.
* User configuration overrides system defaults.
* An application uses a different toolkit or rendering framework.

This guide explains how to identify, diagnose, and fix common GNOME theme and icon problems on Ubuntu.

# 🗁 Understanding GNOME Appearance Components

### 🖆 GTK Themes

GTK themes control the appearance of GTK application interface elements, including:

* Buttons.
* Text fields.
* Menus.
* Scrollbars.
* Windows.
* Dialogs.
* Application controls.

GTK 3 and GTK 4 use different theme implementations. A theme designed for one version may not work correctly with the other.

### 🖆 GNOME Shell Themes

GNOME Shell themes control desktop-shell elements such as:

* Top bar.
* Activities Overview.
* Application grid.
* System menus.
* Notifications.
* Overview panels.

GNOME Shell themes are separate from GTK application themes.

The User Themes GNOME extension is commonly used to apply custom Shell themes.

### 🖆 Icon Themes

Icon themes provide graphical icons for:

* Applications.
* Folders.
* Files.
* System actions.
* Devices.
* Desktop menus.

Examples include Papirus, Adwaita, and Yaru.

### 🖆 Cursor Themes

Cursor themes control the appearance of the mouse pointer.

They provide different cursor shapes for:

* Normal selection.
* Text selection.
* Resizing.
* Dragging.
* Waiting.
* Linking.

### 🖆 Theme Configuration Architecture

```mermaid
flowchart TD
    A[GNOME Appearance Configuration] --> B[GTK Theme]
    A --> C[GNOME Shell Theme]
    A --> D[Icon Theme]
    A --> E[Cursor Theme]
    B --> F[GTK Applications]
    C --> G[GNOME Desktop Shell]
    D --> H[Application and File Icons]
    E --> I[Mouse Pointer]
```

Each appearance component can be configured independently.

Changing the GTK theme does not necessarily change the GNOME Shell theme or icon theme.

# 🗁 Identifying the Active Themes

### 🖆 Inspecting the GTK Theme

Run:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Example output:

```text
'Yaru'
```

This indicates that GNOME is configured to use the Yaru GTK theme.

### 🖆 Inspecting the Icon Theme

Run:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Example output:

```text
'Yaru'
```

### 🖆 Inspecting the Cursor Theme

Run:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

### 🖆 Inspecting Cursor Size

Run:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

### 🖆 Inspecting the GNOME Shell Theme

The GNOME Shell theme is managed separately from the GTK theme.

If the User Themes extension is installed and enabled, inspect its configuration:

```bash
gsettings get org.gnome.shell.extensions.user-theme name
```

The schema may not be available when the extension is not installed.

### 🖆 Inspecting Appearance Settings Together

Run:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Filter common appearance properties:

```bash
gsettings list-recursively org.gnome.desktop.interface | grep -E 'gtk-theme|icon-theme|cursor-theme|cursor-size|color-scheme'
```

This helps identify the current desktop appearance configuration.

# 🗁 Understanding Theme Installation Locations

### 🖆 User Theme Directory

Themes installed for the current user are commonly stored in:

```text
~/.themes/
```

Modern GNOME installations may also use:

```text
~/.local/share/themes/
```

### 🖆 System Theme Directory

Themes installed system-wide are commonly stored in:

```text
/usr/share/themes/
```

System-wide installation makes themes available to multiple users.

### 🖆 User Icon Theme Directory

User-installed icon themes are commonly stored in:

```text
~/.icons/
```

Modern installations may also use:

```text
~/.local/share/icons/
```

### 🖆 System Icon Theme Directory

System-wide icon themes are commonly stored in:

```text
/usr/share/icons/
```

### 🖆 Checking Installed Themes

List user themes:

```bash
ls -la ~/.themes/
```

List modern user theme directories:

```bash
ls -la ~/.local/share/themes/
```

List system themes:

```bash
ls -la /usr/share/themes/
```

List user icon themes:

```bash
ls -la ~/.icons/
```

List system icon themes:

```bash
ls -la /usr/share/icons/
```

Some directories may not exist if no themes have been installed there.

# 🗁 Problem: GTK Theme Is Not Applied

### 🖆 Symptoms

Common symptoms include:

* Applications continue using the default theme.
* Buttons and menus do not change.
* Some applications use the selected theme while others do not.
* GTK applications display inconsistent interface elements.
* Theme selection resets after logging out.

### 🖆 Verify the Installed Theme

Check whether the selected theme exists:

```bash
ls /usr/share/themes/
```

Check the user theme directory:

```bash
ls ~/.themes/
```

Check the modern user theme directory:

```bash
ls ~/.local/share/themes/
```

Make sure the theme directory contains the appropriate GTK configuration.

For example:

```text
MyTheme/
├── gtk-3.0/
├── gtk-4.0/
└── index.theme
```

The actual structure varies by theme.

### 🖆 Apply the GTK Theme Manually

Set a theme named `MyTheme`:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'MyTheme'
```

Verify the selected theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Replace `MyTheme` with the exact installed theme name.

### 🖆 Check Theme Permissions

Inspect directory permissions:

```bash
ls -ld ~/.themes/MyTheme
```

Inspect its contents:

```bash
find ~/.themes/MyTheme -maxdepth 2 -type d
```

User-installed themes should be readable by the current user.

Correct ownership if the directory was accidentally installed as root:

```bash
sudo chown -R "$USER":"$(id -gn)" ~/.themes/MyTheme
```

Use the actual theme directory if it is stored elsewhere.

### 🖆 Restart the Affected Application

GTK applications may load their appearance configuration when they start.

Close and reopen the affected application after changing the theme.

Some applications may require a complete session restart before all appearance changes become visible.

# 🗁 Problem: GTK 4 or Libadwaita Applications Ignore the Theme

### 🖆 Understanding GTK 3 and GTK 4

GTK 3 and GTK 4 have different rendering and styling implementations.

A theme that supports GTK 3 does not automatically support GTK 4.

Modern GNOME applications may use GTK 4 and Libadwaita.

### 🖆 Understanding Libadwaita

Libadwaita is a GNOME library that provides application interface components and visual conventions.

Applications using Libadwaita generally follow GNOME's supported appearance preferences.

They do not necessarily honor arbitrary third-party GTK theme overrides.

This is why a custom GTK theme may affect older applications but leave newer GNOME applications unchanged.

### 🖆 Identify the Application Toolkit

Inspect the application's installed package and documentation.

For packaged applications, package metadata may help identify dependencies:

```bash
apt-cache depends APPLICATION_NAME
```

Replace `APPLICATION_NAME` with the actual package name.

For running processes, inspect loaded libraries where appropriate:

```bash
grep -E 'libgtk-3|libgtk-4|libadwaita' /proc/PROCESS_ID/maps
```

Replace `PROCESS_ID` with the application's process ID.

This inspection requires permission to read the process information.

### 🖆 Check GTK 4 Theme Support

Inspect the theme directory:

```bash
find ~/.themes/MyTheme -maxdepth 2 -type d
```

Look for GTK 4 assets:

```text
MyTheme/gtk-4.0/
```

The existence of a GTK 4 directory does not guarantee complete compatibility with every GTK 4 or Libadwaita application.

### 🖆 Use Supported Appearance Preferences

Modern GNOME applications generally support the system light and dark appearance preference.

Inspect the preference:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Set dark appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Set light appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Restore the default preference:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

### 🖆 Avoid Blindly Forcing Theme Overrides

Environment variables and unsupported GTK configuration overrides can produce inconsistent application interfaces.

Before applying a workaround, verify:

* The GTK version.
* Whether the application uses Libadwaita.
* Whether the theme supports the relevant toolkit.
* Whether the workaround is supported by the application's version.

Prefer supported appearance preferences when available.

# 🗁 Problem: GNOME Shell Theme Does Not Change

### 🖆 Symptoms

Possible symptoms include:

* The top bar retains its default appearance.
* The Activities Overview does not change.
* Shell menus use the default styling.
* The selected Shell theme is ignored.
* GNOME Shell theme settings are unavailable.

### 🖆 Verify User Themes Extension

List installed GNOME extensions:

```bash
gnome-extensions list
```

Search for the User Themes extension:

```bash
gnome-extensions list | grep user-theme
```

A common extension identifier is:

```text
user-theme@gnome-shell-extensions.gcampax.github.com
```

The identifier may vary with the extension package or distribution.

### 🖆 Check Extension Status

Inspect the extension:

```bash
gnome-extensions info user-theme@gnome-shell-extensions.gcampax.github.com
```

Enable it:

```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

If it is already enabled, inspect its status and GNOME compatibility.

### 🖆 Install User Themes Extension

On Ubuntu, the extension may be available through the distribution package:

```bash
sudo apt update
sudo apt install gnome-shell-extensions
```

The package provides a collection of GNOME Shell extensions, which may include User Themes depending on the Ubuntu release and package version.

### 🖆 Apply a Shell Theme

After enabling User Themes, configure the Shell theme name:

```bash
gsettings set org.gnome.shell.extensions.user-theme name 'MyShellTheme'
```

Verify:

```bash
gsettings get org.gnome.shell.extensions.user-theme name
```

The theme must be installed in a location recognized by GNOME Shell.

### 🖆 Restart the GNOME Session

Theme changes may require a session restart or logout and login.

On X11, the GNOME Shell can sometimes be restarted with:

```text
Alt + F2
r
Enter
```

This restart method is not available on Wayland.

For Wayland sessions, log out and log in again.

# 🗁 Problem: Icon Theme Is Not Applied

### 🖆 Symptoms

Common symptoms include:

* Application icons remain unchanged.
* Folder icons use the default appearance.
* Some icons appear while others are missing.
* File manager icons look inconsistent.
* The desktop shows generic icons.

### 🖆 Verify the Icon Theme

Run:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Check whether the theme exists:

```bash
ls /usr/share/icons/
```

Check user-installed icon themes:

```bash
ls ~/.local/share/icons/
```

### 🖆 Apply an Icon Theme

Set the icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Papirus'
```

Verify:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

The icon theme name must match the installed theme's internal name.

### 🖆 Check the Icon Theme Structure

A typical icon theme may contain:

```text
Papirus/
├── index.theme
├── 16x16/
├── 22x22/
├── 24x24/
├── 32x32/
├── 48x48/
├── scalable/
└── symbolic/
```

The exact directory structure depends on the icon theme.

The `index.theme` file describes the theme and its icon directories.

Inspect it:

```bash
cat ~/.local/share/icons/Papirus/index.theme
```

Use the correct path if the theme is installed elsewhere.

### 🖆 Verify Icon Theme Inheritance

Icon themes can inherit from other icon themes.

Inspect the `Inherits` property:

```bash
grep -E '^Inherits=' /usr/share/icons/Papirus/index.theme
```

If required inherited themes are missing, some icons may fall back to generic representations.

### 🖆 Reinstall the Icon Theme

If the icon theme is incomplete or corrupted, reinstall it from its trusted source.

For a theme installed through APT, identify the package:

```bash
apt-cache search papirus
```

Then reinstall the appropriate package:

```bash
sudo apt install --reinstall papirus-icon-theme
```

Package availability depends on the configured Ubuntu repositories.

# 🗁 Problem: Missing Application Icons

### 🖆 Understanding Missing Icons

Missing application icons can result from:

* Incorrect icon names in desktop entries.
* Incomplete icon themes.
* Missing inherited icon themes.
* Incorrect icon-theme directory structure.
* Broken symbolic links.
* Application-specific icon resources.
* Desktop-entry configuration problems.

### 🖆 Inspect Application Desktop Entries

Application launchers are commonly stored in:

```text
/usr/share/applications/
```

User-specific launchers are commonly stored in:

```text
~/.local/share/applications/
```

Find an application entry:

```bash
find /usr/share/applications ~/.local/share/applications -name '*.desktop' 2>/dev/null
```

Inspect an entry:

```bash
grep -E '^(Name|Icon|Exec)=' /usr/share/applications/firefox.desktop
```

The filename may differ depending on the installed application.

### 🖆 Inspect the Icon Name

A desktop entry may contain:

```ini
[Desktop Entry]
Name=Example Application
Icon=example-application
```

The `Icon` field normally references an icon name rather than an absolute file path.

The active icon theme should provide a matching icon or inherit it from another theme.

### 🖆 Search for an Icon

Search installed icon directories:

```bash
find /usr/share/icons ~/.local/share/icons -iname '*example-application*' 2>/dev/null
```

Replace `example-application` with the icon name.

### 🖆 Validate Desktop Entries

If available, use the desktop-file validation utility:

```bash
desktop-file-validate /usr/share/applications/example.desktop
```

Install the utility if needed:

```bash
sudo apt install desktop-file-utils
```

Validation can help identify malformed desktop-entry files.

# 🗁 Problem: Theme Changes Are Not Reflected Immediately

### 🖆 Understanding Theme Caching

Applications may retain loaded theme resources until they are restarted.

Other desktop components may cache icons or visual resources.

Therefore, changing a theme does not always update every open application immediately.

### 🖆 Restart the Application

Close and reopen the affected application.

For file-manager appearance problems, restart GNOME Files:

```bash
nautilus -q
```

Open it again:

```bash
nautilus
```

### 🖆 Restart the GNOME Session

If the desktop shell itself does not reflect the change:

* Log out and log in again.
* Use the X11 Shell restart method when appropriate.
* Avoid relying on the X11 restart shortcut in Wayland sessions.

### 🖆 Check the Selected Theme Again

Run:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Confirm that the selected values match the installed theme names.

# 🗁 Problem: Theme Looks Broken or Inconsistent

### 🖆 Common Causes

An inconsistent appearance may result from:

* Unsupported GTK versions.
* Incomplete theme files.
* Missing icon assets.
* Incorrect theme inheritance.
* Mixed GTK 3 and GTK 4 styles.
* Unsupported Libadwaita overrides.
* Application-specific styling.
* GNOME Shell extension conflicts.

### 🖆 Test with the Default Ubuntu Theme

Temporarily switch to the default Ubuntu theme.

For a typical Ubuntu installation:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
```

Restore the default icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

The exact default theme name depends on the installed Ubuntu release and theme package.

If the default theme works correctly, the custom theme is a likely source of the problem.

### 🖆 Inspect GNOME Shell Extensions

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect a particular extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Disable a suspected extension temporarily:

```bash
gnome-extensions disable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

Re-enable it after testing:

```bash
gnome-extensions enable EXTENSION_UUID
```

### 🖆 Inspect GNOME Logs

View recent GNOME Shell messages:

```bash
journalctl -b | grep -i 'gnome-shell'
```

Follow GNOME Shell logs:

```bash
journalctl -f /usr/bin/gnome-shell
```

The exact executable identifier in the journal may vary.

Search for theme-related messages:

```bash
journalctl -b | grep -iE 'theme|stylesheet|css|icon|extension'
```

# 🗁 Problem: Theme Does Not Appear in GNOME Tweaks

### 🖆 Verify Installation Location

GNOME Tweaks may not display a theme when it is installed in an unexpected location or has an invalid directory structure.

Check:

```bash
ls ~/.themes/
```

```bash
ls ~/.local/share/themes/
```

```bash
ls /usr/share/themes/
```

### 🖆 Verify Theme Directory Structure

A theme should contain the appropriate assets and metadata.

For example:

```text
ExampleTheme/
├── index.theme
├── gtk-3.0/
└── gtk-4.0/
```

Not every theme provides all these directories.

### 🖆 Verify Theme Permissions

Run:

```bash
find ~/.local/share/themes -maxdepth 2 -type d -ls
```

Correct ownership when necessary:

```bash
sudo chown -R "$USER":"$(id -gn)" ~/.local/share/themes/ExampleTheme
```

### 🖆 Restart GNOME Tweaks

Close and reopen GNOME Tweaks after installing a theme.

If the theme still does not appear, inspect its directory structure and compatibility.

# 🗁 Resetting Theme and Icon Settings

### 🖆 Reset the GTK Theme

Reset the GTK theme preference:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

### 🖆 Reset the Icon Theme

Reset the icon theme preference:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

### 🖆 Reset the Cursor Theme

Reset the cursor theme:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

Reset cursor size:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

### 🖆 Reset the Color Scheme

Reset the light/dark appearance preference:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

### 🖆 Verify Reset Settings

Inspect the appearance configuration:

```bash
gsettings list-recursively org.gnome.desktop.interface | grep -E 'gtk-theme|icon-theme|cursor-theme|cursor-size|color-scheme'
```

Resetting these settings restores their schema defaults, which may differ between Ubuntu releases and desktop configurations.

# 🗁 Safely Removing Broken Themes

### 🖆 Identify the Theme Directory

Before deleting a theme, determine whether it is installed for the current user or system-wide.

User theme directories:

```text
~/.themes/
~/.local/share/themes/
```

System theme directory:

```text
/usr/share/themes/
```

User icon directories:

```text
~/.icons/
~/.local/share/icons/
```

System icon directory:

```text
/usr/share/icons/
```

### 🖆 Remove a User GTK Theme

For a theme installed under `~/.local/share/themes/`:

```bash
rm -rf ~/.local/share/themes/ExampleTheme
```

Only remove the directory after confirming its exact name and location.

### 🖆 Remove a User Icon Theme

```bash
rm -rf ~/.local/share/icons/ExampleIcons
```

### 🖆 Remove a System Theme

If a theme was installed manually under `/usr/share/themes/`, remove it with administrator privileges:

```bash
sudo rm -rf /usr/share/themes/ExampleTheme
```

Do not manually remove directories managed by APT. Use the package manager to uninstall package-owned themes.

### 🖆 Identify Package Ownership

Check which package owns a theme file:

```bash
dpkg -S /usr/share/themes/Yaru/index.theme
```

Replace the path with an existing theme file.

If the file belongs to an installed package, manage it through APT rather than deleting individual files.

# 🗁 Practical Troubleshooting Workflow

### 🖆 Step 1: Identify the Problem

Determine which appearance component is affected:

* GTK theme.
* GNOME Shell theme.
* Icon theme.
* Cursor theme.
* GTK 4 or Libadwaita application.
* Individual application icons.

### 🖆 Step 2: Inspect Current Settings

Run:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
gsettings get org.gnome.desktop.interface cursor-size
gsettings get org.gnome.desktop.interface color-scheme
```

### 🖆 Step 3: Verify Theme Installation

Inspect the relevant directories:

```bash
ls ~/.local/share/themes/
ls ~/.local/share/icons/
ls /usr/share/themes/
ls /usr/share/icons/
```

### 🖆 Step 4: Check Compatibility

Identify:

* GNOME Shell version.
* GTK version.
* Whether the application uses Libadwaita.
* Theme compatibility requirements.
* Extension compatibility.

Check GNOME version:

```bash
gnome-shell --version
```

### 🖆 Step 5: Test the Default Theme

Temporarily apply a known working theme.

If the problem disappears, investigate the custom theme.

### 🖆 Step 6: Inspect Logs

Search for relevant messages:

```bash
journalctl -b | grep -iE 'theme|icon|stylesheet|gnome-shell'
```

### 🖆 Step 7: Restore or Reinstall

If the theme is broken:

* Restore the default appearance.
* Reinstall the theme from a trusted source.
* Verify ownership and directory structure.
* Restart affected applications.
* Log out and log in if necessary.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Installed Themes

Run:

```bash
ls /usr/share/themes/
```

```bash
ls /usr/share/icons/
```

Identify:

* Installed GTK themes.
* Installed icon themes.
* Default Ubuntu themes.
* Third-party themes.

### 🖆 Exercise: Inspect Active Appearance Settings

Run:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
```

Record the active values.

### 🖆 Exercise: Change the Icon Theme

If Papirus is installed, apply it:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Papirus'
```

Verify:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Restore the default preference:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

### 🖆 Exercise: Inspect a GTK Theme

Choose an installed theme and inspect its directory:

```bash
find /usr/share/themes/Yaru -maxdepth 2 -type d
```

Identify its GTK 3 and GTK 4 resources, if present.

### 🖆 Exercise: Inspect a Desktop Icon Reference

Choose an installed desktop entry:

```bash
grep -E '^(Name|Icon|Exec)=' /usr/share/applications/firefox.desktop
```

Identify the icon name and search for matching assets:

```bash
find /usr/share/icons -iname '*firefox*'
```

The actual desktop-entry filename may differ.

### 🖆 Exercise: Restore Default Appearance

Reset the GTK theme:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

Reset the icon theme:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Reset the cursor theme:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

Verify the settings and confirm that the desktop appearance is restored.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between a GTK theme and a GNOME Shell theme?
2. Where are user-installed GTK themes commonly stored?
3. Where are system-wide icon themes commonly stored?
4. How can you inspect the active GTK theme?
5. Why might a GTK 3 theme fail to affect a GTK 4 application?
6. What is Libadwaita?
7. What is the purpose of the User Themes extension?
8. How can you inspect the active icon theme?
9. What is the purpose of an icon theme's `index.theme` file?
10. Why might some application icons be missing?
11. How can you identify the icon referenced by a desktop entry?
12. Why should package-managed themes be removed through APT?
13. How can you reset the GTK theme setting?
14. Why might theme changes require restarting an application?
15. How can GNOME Shell logs help diagnose theme problems?

### 🖆 Answers

1. GTK themes control GTK application styling, while GNOME Shell themes control desktop-shell components.
2. `~/.themes/` or `~/.local/share/themes/`.
3. `/usr/share/icons/`.
4. `gsettings get org.gnome.desktop.interface gtk-theme`.
5. GTK 3 and GTK 4 use different theme implementations, and the theme may not support GTK 4.
6. Libadwaita is a GNOME library providing application interface components and visual conventions.
7. It allows users to select custom GNOME Shell themes.
8. `gsettings get org.gnome.desktop.interface icon-theme`.
9. It describes the icon theme's metadata, directories, and inheritance.
10. Missing assets, incorrect icon names, broken inheritance, or incomplete themes can cause missing icons.
11. Inspect the desktop entry's `Icon` field.
12. APT must maintain package ownership and dependencies consistently.
13. `gsettings reset org.gnome.desktop.interface gtk-theme`.
14. Applications may load theme resources when they start and retain them until restarted.
15. Logs can reveal missing stylesheets, invalid theme resources, and extension errors.

# 🗁 Key Takeaways

* GNOME appearance consists of separate GTK, Shell, icon, and cursor themes.
* User-installed themes commonly reside in `~/.local/share/themes/` and `~/.local/share/icons/`.
* System-wide themes commonly reside in `/usr/share/themes/` and `/usr/share/icons/`.
* GTK 3 and GTK 4 themes are not automatically interchangeable.
* Libadwaita applications generally follow supported GNOME appearance preferences rather than arbitrary GTK theme overrides.
* The User Themes extension enables custom GNOME Shell themes.
* Icon-theme inheritance helps applications find icons that are not provided directly by the active theme.
* Desktop entries contain icon references that can help diagnose missing application icons.
* GNOME settings can be inspected and reset with `gsettings`.
* Application restarts or session restarts may be necessary after appearance changes.
* Package-managed themes should be installed and removed through the package manager.

# 🗁 Further Reading

* [GNOME Help](https://help.gnome.org/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GTK Documentation](https://docs.gtk.org/)
* [Libadwaita Documentation](https://gnome.pages.gitlab.gnome.org/libadwaita/)
* [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [Freedesktop Icon Theme Specification](https://specifications.freedesktop.org/icon-theme/latest/)
