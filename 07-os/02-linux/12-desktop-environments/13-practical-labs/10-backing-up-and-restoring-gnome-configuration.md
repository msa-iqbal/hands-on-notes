# Backing Up and Restoring GNOME Configuration

GNOME stores desktop preferences, application settings, extension configurations, and other customization data across several configuration locations.

When customizing GNOME, you may change:

* Desktop appearance.
* GTK themes and icon themes.
* Window button layout.
* Keyboard shortcuts.
* Dock configuration.
* GNOME Shell extensions.
* Workspace behavior.
* Display preferences.
* Application settings.
* Background and lock-screen appearance.

If you reinstall Ubuntu, migrate to another computer, create a new user account, or accidentally change important settings, restoring your previous configuration can save considerable time.

GNOME provides tools such as `dconf`, `gsettings`, and standard Linux file utilities to back up and restore configuration.

This lab explains how to create reliable backups, understand GNOME configuration locations, restore settings selectively, and troubleshoot configuration restoration problems.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand how GNOME stores configuration.
* Identify important GNOME configuration directories.
* Export settings using Dconf.
* Back up individual GSettings schemas.
* Back up GNOME Shell extensions.
* Preserve themes, icons, fonts, and wallpapers.
* Create a complete user-level GNOME customization backup.
* Restore configuration selectively.
* Migrate GNOME settings to another Linux installation.
* Recover from incorrect configuration changes.

# 🗁 Understanding GNOME Configuration Storage

### 🖆 Understand GSettings

GSettings is a high-level configuration API used by GNOME applications and components.

It provides a structured interface for reading and modifying preferences.

Examples include:

* Desktop appearance.
* Interface fonts.
* Window behavior.
* Keyboard shortcuts.
* Background settings.
* Application preferences.

Common GSettings operations include:

```bash
gsettings list-schemas
gsettings list-keys SCHEMA_ID
gsettings get SCHEMA_ID KEY
gsettings set SCHEMA_ID KEY VALUE
gsettings reset SCHEMA_ID KEY
```

GSettings schemas define the available settings, their data types, and their default values.

### 🖆 Understand Dconf

Dconf is a configuration storage system commonly used by GNOME through the GSettings API.

It stores user preferences in a hierarchical database.

Examples of configuration paths include:

```text
/org/gnome/desktop/interface/
/org/gnome/desktop/wm/
/org/gnome/desktop/background/
/org/gnome/shell/
```

Dconf provides commands for exporting and importing configuration.

```bash
dconf dump /org/gnome/desktop/ > desktop.ini
```

```bash
dconf load /org/gnome/desktop/ < desktop.ini
```

### 🖆 Understand the Relationship Between GSettings and Dconf

GSettings provides the application-facing configuration API.

Dconf is one possible backend used to store GSettings values.

The relationship can be represented as:

```mermaid
flowchart TD
    A[GNOME Applications] --> B[GSettings API]
    B --> C[Configuration Backend]
    C --> D[Dconf Database]
    D --> E[User Configuration]
```

Not every application uses Dconf.

Some applications store preferences in configuration files, databases, or other application-specific locations.

### 🖆 Understand Important Configuration Locations

| Location | Purpose |
|---|---|
| `~/.config/` | User application configuration |
| `~/.local/share/` | User application data |
| `~/.local/state/` | User application state |
| `~/.cache/` | Temporary application cache |
| `~/.themes/` | Traditional user-installed themes |
| `~/.icons/` | Traditional user-installed icon and cursor themes |
| `~/.local/share/themes/` | User-installed themes |
| `~/.local/share/icons/` | User-installed icons and cursors |
| `~/.local/share/gnome-shell/extensions/` | User-installed GNOME Shell extensions |
| `~/.config/dconf/` | Dconf-related user configuration storage |

The exact contents depend on the installed applications and desktop environment.

### 🖆 Understand the Difference Between Configuration and Application Data

Configuration and application data are not the same.

For example:

* A browser preference is configuration.
* Browser bookmarks are application data.
* A GNOME extension setting is configuration.
* The extension's JavaScript files are application files.
* A wallpaper preference is configuration.
* The wallpaper image itself is a separate file.

A complete backup should preserve both configuration and the external resources referenced by those settings.

# 🗁 Preparing the Backup Environment

### 🖆 Create a Backup Directory

Create a dedicated directory:

```bash
mkdir -p ~/gnome-backup
```

Create subdirectories:

```bash
mkdir -p ~/gnome-backup/configuration
mkdir -p ~/gnome-backup/extensions
mkdir -p ~/gnome-backup/themes
mkdir -p ~/gnome-backup/icons
mkdir -p ~/gnome-backup/fonts
mkdir -p ~/gnome-backup/wallpapers
mkdir -p ~/gnome-backup/scripts
```

The directory structure separates different categories of desktop customization.

### 🖆 Record System Information

Record the installed Ubuntu version:

```bash
lsb_release -a
```

Check the GNOME Shell version:

```bash
gnome-shell --version
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Record the desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Save the information:

```bash
{
    lsb_release -a
    echo
    gnome-shell --version
    echo "Desktop: $XDG_CURRENT_DESKTOP"
    echo "Session: $XDG_SESSION_TYPE"
} > ~/gnome-backup/system-information.txt
```

System information helps identify compatibility differences when restoring configuration on another installation.

### 🖆 Check Available Disk Space

Run:

```bash
df -h "$HOME"
```

Check the backup directory size:

```bash
du -sh ~/gnome-backup
```

Make sure sufficient storage is available before creating large archives.

### 🖆 Understand What Should Be Excluded

Temporary caches and runtime files usually do not need to be included in a GNOME configuration backup.

Common examples include:

```text
~/.cache/
~/.local/share/Trash/
```

Avoid blindly backing up the entire home directory when your goal is only to preserve GNOME customization.

# 🗁 Backing Up GNOME Settings with Dconf

### 🖆 Understand Dconf Export

The `dconf dump` command exports configuration from a selected path.

General syntax:

```bash
dconf dump /CONFIGURATION/PATH/ > backup.ini
```

The output is a text-based representation of configuration values.

It can be inspected, version-controlled, and restored later.

### 🖆 Back Up Desktop Interface Settings

Export interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/gnome-backup/configuration/interface.ini
```

This may include preferences such as:

* Interface font.
* Icon theme.
* Cursor theme.
* Color scheme.
* Clock appearance.
* Accessibility-related interface preferences.

The actual settings depend on the installed GNOME version.

### 🖆 Back Up Window Manager Settings

Export window manager configuration:

```bash
dconf dump /org/gnome/desktop/wm/ \
    > ~/gnome-backup/configuration/window-manager.ini
```

This may include:

* Window button layout.
* Window focus behavior.
* Workspace-related window behavior.
* Other window manager preferences.

### 🖆 Back Up Desktop Background Settings

Export background configuration:

```bash
dconf dump /org/gnome/desktop/background/ \
    > ~/gnome-backup/configuration/background.ini
```

This preserves preferences such as:

* Background image URI.
* Dark background image URI, where supported.
* Background display style.
* Color preferences.

The actual image files must also be backed up.

### 🖆 Back Up GNOME Shell Settings

Export GNOME Shell configuration:

```bash
dconf dump /org/gnome/shell/ \
    > ~/gnome-backup/configuration/gnome-shell.ini
```

This can include:

* Favorite applications.
* Enabled extension identifiers.
* Extension preferences stored under GNOME Shell.
* Overview-related settings.
* Other Shell preferences.

Some settings depend on installed extensions and the GNOME Shell version.

### 🖆 Back Up Ubuntu Dock Settings

If Ubuntu Dock uses the expected Dconf configuration path, export it:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ \
    > ~/gnome-backup/configuration/dash-to-dock.ini
```

This may preserve:

* Dock position.
* Icon size.
* Auto-hide preferences.
* Transparency settings.
* Running application indicators.
* Other Dock preferences.

If the path does not exist or contains no settings, inspect the installed extension and its configuration schema.

### 🖆 Back Up Keyboard Shortcuts

GNOME stores keyboard shortcuts in several configuration paths.

For example, export custom keybindings:

```bash
dconf dump /org/gnome/settings-daemon/plugins/media-keys/ \
    > ~/gnome-backup/configuration/media-keys.ini
```

Also export window manager keybindings:

```bash
dconf dump /org/gnome/desktop/wm/keybindings/ \
    > ~/gnome-backup/configuration/keybindings.ini
```

Other applications and extensions may store their shortcuts elsewhere.

### 🖆 Back Up the Complete GNOME Desktop Configuration

For a broader backup, export the entire desktop configuration tree:

```bash
dconf dump /org/gnome/ \
    > ~/gnome-backup/configuration/gnome-desktop.ini
```

This includes settings under the selected GNOME path.

It is generally preferable to choose either this broad export or a set of carefully selected exports.

Avoid restoring both indiscriminately because overlapping configuration paths may be imported more than once.

### 🖆 Verify Exported Configuration Files

List the backup files:

```bash
find ~/gnome-backup/configuration -maxdepth 1 -type f -print
```

Inspect the interface backup:

```bash
less ~/gnome-backup/configuration/interface.ini
```

Check file sizes:

```bash
du -h ~/gnome-backup/configuration/*
```

An empty file may indicate that the selected path has no stored user values.

It does not necessarily mean the associated GNOME settings are unavailable.

# 🗁 Backing Up GSettings Schemas

### 🖆 Understand Schema-Based Backups

GSettings schemas define available settings, but they are not normally the primary user configuration data you need to export.

The values stored for schema-backed preferences can be backed up through Dconf when Dconf is the active backend.

For example:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

The corresponding stored value can be included in:

```bash
dconf dump /org/gnome/desktop/interface/
```

### 🖆 Identify Available Schemas

List GNOME schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

List extension-related schemas:

```bash
gsettings list-schemas | grep '^org.gnome.shell.extensions'
```

### 🖆 Export a Specific Schema Path

If the schema is backed by Dconf, export its corresponding path.

For example:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/gnome-backup/configuration/interface.ini
```

The schema ID and Dconf path are related but are not always interchangeable.

Inspect the schema and its path before assuming a mapping.

### 🖆 Record Important GSettings Values

You can record individual values in a text file.

For example:

```bash
{
    echo "GTK Theme:"
    gsettings get org.gnome.desktop.interface gtk-theme

    echo "Icon Theme:"
    gsettings get org.gnome.desktop.interface icon-theme

    echo "Cursor Theme:"
    gsettings get org.gnome.desktop.interface cursor-theme

    echo "Color Scheme:"
    gsettings get org.gnome.desktop.interface color-scheme

    echo "Window Button Layout:"
    gsettings get org.gnome.desktop.wm.preferences button-layout
} > ~/gnome-backup/configuration/important-settings.txt
```

This provides a human-readable reference for troubleshooting or manual restoration.

# 🗁 Backing Up GNOME Extensions

### 🖆 Understand Extension Backup Requirements

GNOME Extensions consist of two separate categories of data:

* Extension source files.
* Extension configuration and preferences.

A Dconf backup may preserve extension preferences, but it does not preserve the extension's JavaScript source files.

Back up both when necessary.

### 🖆 List Installed Extensions

Run:

```bash
gnome-extensions list
```

Save the list:

```bash
gnome-extensions list \
    > ~/gnome-backup/extensions/installed-extensions.txt
```

### 🖆 List Enabled Extensions

Run:

```bash
gnome-extensions list --enabled
```

Save the enabled list:

```bash
gnome-extensions list --enabled \
    > ~/gnome-backup/extensions/enabled-extensions.txt
```

This makes it easier to identify which extensions should be enabled after restoration.

### 🖆 Back Up User-Installed Extensions

Check whether the user extension directory exists:

```bash
test -d ~/.local/share/gnome-shell/extensions \
    && echo "User extension directory exists"
```

Create an archive:

```bash
tar -czf ~/gnome-backup/extensions/user-extensions.tar.gz \
    -C ~/.local/share/gnome-shell extensions
```

If the directory does not exist, there may be no user-installed extensions to archive.

### 🖆 Record Extension Information

Create an extension inventory:

```bash
while IFS= read -r uuid; do
    echo "================================"
    echo "UUID: $uuid"
    gnome-extensions info "$uuid"
done < ~/gnome-backup/extensions/installed-extensions.txt \
    > ~/gnome-backup/extensions/extension-information.txt
```

This records information about installed extensions, including their installation locations and states when reported by the command.

### 🖆 Understand System-Wide Extensions

System extensions are commonly installed under:

```text
/usr/share/gnome-shell/extensions/
```

Many are installed through Ubuntu packages.

Do not assume that user extension archives contain these files.

Record package information if system extensions need to be reproduced:

```bash
dpkg -l | grep gnome-shell-extension
```

Reinstall system extensions through their original package manager whenever possible.

# 🗁 Backing Up Themes, Icons, and Fonts

### 🖆 Back Up GTK Themes

User-installed GTK themes may be stored in:

```text
~/.themes/
~/.local/share/themes/
```

Archive the existing directories:

```bash
mkdir -p ~/gnome-backup/themes
```

```bash
if [ -d ~/.themes ]; then
    tar -czf ~/gnome-backup/themes/user-themes.tar.gz \
        -C "$HOME" .themes
fi
```

```bash
if [ -d ~/.local/share/themes ]; then
    tar -czf ~/gnome-backup/themes/local-share-themes.tar.gz \
        -C ~/.local/share themes
fi
```

### 🖆 Back Up Icon and Cursor Themes

Icon and cursor themes may be stored in:

```text
~/.icons/
~/.local/share/icons/
```

Archive the traditional icon directory:

```bash
if [ -d ~/.icons ]; then
    tar -czf ~/gnome-backup/icons/user-icons.tar.gz \
        -C "$HOME" .icons
fi
```

Archive the local share icon directory:

```bash
if [ -d ~/.local/share/icons ]; then
    tar -czf ~/gnome-backup/icons/local-share-icons.tar.gz \
        -C ~/.local/share icons
fi
```

### 🖆 Back Up User Fonts

User-installed fonts are commonly stored in:

```text
~/.local/share/fonts/
```

Archive them:

```bash
if [ -d ~/.local/share/fonts ]; then
    tar -czf ~/gnome-backup/fonts/user-fonts.tar.gz \
        -C ~/.local/share fonts
fi
```

### 🖆 Record Installed Fonts

List available fonts:

```bash
fc-list
```

Save the inventory:

```bash
fc-list > ~/gnome-backup/fonts/font-inventory.txt
```

This is useful when reproducing the same desktop appearance on another system.

### 🖆 Back Up Wallpapers

Create the wallpaper backup directory:

```bash
mkdir -p ~/gnome-backup/wallpapers
```

If your wallpapers are stored in `~/Pictures/Wallpapers`, copy them:

```bash
if [ -d ~/Pictures/Wallpapers ]; then
    cp -a ~/Pictures/Wallpapers \
        ~/gnome-backup/wallpapers/
fi
```

Also check for wallpapers stored in other locations.

A configuration backup containing a wallpaper URI is not sufficient if the referenced image is missing.

# 🗁 Backing Up Application Configuration

### 🖆 Understand Application Configuration

GNOME applications may store configuration in:

```text
~/.config/
```

Application data may be stored in:

```text
~/.local/share/
```

Application state may be stored in:

```text
~/.local/state/
```

Not every application follows the same storage convention.

### 🖆 Identify Important Application Directories

List user configuration directories:

```bash
find ~/.config -maxdepth 1 -mindepth 1 -type d
```

List user data directories:

```bash
find ~/.local/share -maxdepth 1 -mindepth 1 -type d
```

Identify the applications whose settings you want to preserve.

### 🖆 Back Up Selected Application Configuration

For example, create an archive of selected configuration directories:

```bash
tar -czf ~/gnome-backup/configuration/application-config.tar.gz \
    -C "$HOME" \
    .config/gtk-3.0 \
    .config/gtk-4.0
```

Only include paths that exist on your system.

For a larger backup, use a carefully prepared file list rather than blindly copying all application configuration.

### 🖆 Understand Browser and Development Tool Data

Some applications contain important personal data in their configuration directories.

Examples include:

* Browser profiles.
* Editor settings.
* Terminal profiles.
* Application plugins.
* Developer tool preferences.

Use each application's supported backup or synchronization mechanism when it has one.

Do not assume that copying a running application's profile produces a consistent backup.

Close the application before archiving files that may be actively modified.

# 🗁 Creating a Complete GNOME Customization Backup

### 🖆 Create a Backup Script

Create a script:

```bash
nano ~/gnome-backup/scripts/backup-gnome.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

BACKUP_DIR="$HOME/gnome-backup"

mkdir -p "$BACKUP_DIR/configuration"
mkdir -p "$BACKUP_DIR/extensions"
mkdir -p "$BACKUP_DIR/themes"
mkdir -p "$BACKUP_DIR/icons"
mkdir -p "$BACKUP_DIR/fonts"
mkdir -p "$BACKUP_DIR/wallpapers"

echo "Recording system information..."

{
    lsb_release -a
    echo
    gnome-shell --version
    echo "Desktop: ${XDG_CURRENT_DESKTOP:-unknown}"
    echo "Session: ${XDG_SESSION_TYPE:-unknown}"
} > "$BACKUP_DIR/system-information.txt" 2>&1

echo "Backing up GNOME configuration..."

dconf dump /org/gnome/ \
    > "$BACKUP_DIR/configuration/gnome-desktop.ini"

echo "Recording installed extensions..."

gnome-extensions list \
    > "$BACKUP_DIR/extensions/installed-extensions.txt"

gnome-extensions list --enabled \
    > "$BACKUP_DIR/extensions/enabled-extensions.txt"

echo "Backing up user extensions..."

if [ -d "$HOME/.local/share/gnome-shell/extensions" ]; then
    tar -czf "$BACKUP_DIR/extensions/user-extensions.tar.gz" \
        -C "$HOME/.local/share/gnome-shell" extensions
fi

echo "Backing up themes..."

if [ -d "$HOME/.themes" ]; then
    tar -czf "$BACKUP_DIR/themes/user-themes.tar.gz" \
        -C "$HOME" .themes
fi

if [ -d "$HOME/.local/share/themes" ]; then
    tar -czf "$BACKUP_DIR/themes/local-share-themes.tar.gz" \
        -C "$HOME/.local/share" themes
fi

echo "Backing up icons..."

if [ -d "$HOME/.icons" ]; then
    tar -czf "$BACKUP_DIR/icons/user-icons.tar.gz" \
        -C "$HOME" .icons
fi

if [ -d "$HOME/.local/share/icons" ]; then
    tar -czf "$BACKUP_DIR/icons/local-share-icons.tar.gz" \
        -C "$HOME/.local/share" icons
fi

echo "Backing up fonts..."

if [ -d "$HOME/.local/share/fonts" ]; then
    tar -czf "$BACKUP_DIR/fonts/user-fonts.tar.gz" \
        -C "$HOME/.local/share" fonts
fi

echo "Backing up wallpapers..."

if [ -d "$HOME/Pictures/Wallpapers" ]; then
    cp -a "$HOME/Pictures/Wallpapers" \
        "$BACKUP_DIR/wallpapers/"
fi

echo "Creating backup archive..."

ARCHIVE="$HOME/gnome-backup-$(date +%Y%m%d-%H%M%S).tar.gz"

tar -czf "$ARCHIVE" -C "$HOME" gnome-backup

echo "Backup completed:"
echo "$ARCHIVE"
```

### 🖆 Make the Script Executable

Run:

```bash
chmod +x ~/gnome-backup/scripts/backup-gnome.sh
```

### 🖆 Execute the Backup Script

Run:

```bash
~/gnome-backup/scripts/backup-gnome.sh
```

The script creates a backup directory and a timestamped archive in your home directory.

### 🖆 Verify the Backup Archive

List the archive contents:

```bash
tar -tzf ~/gnome-backup-*.tar.gz
```

For a specific archive:

```bash
tar -tzf ~/gnome-backup-20261128-120000.tar.gz
```

Replace the example filename with the actual generated archive.

### 🖆 Calculate the Backup Checksum

Generate a SHA-256 checksum:

```bash
sha256sum ~/gnome-backup-*.tar.gz
```

Save the checksum:

```bash
sha256sum ~/gnome-backup-*.tar.gz \
    > ~/gnome-backup-checksum.txt
```

The checksum helps verify that the archive has not changed unexpectedly.

# 🗁 Restoring GNOME Configuration

### 🖆 Understand Restoration Requirements

Before restoring GNOME configuration:

* Confirm that the target system uses GNOME.
* Check the GNOME Shell version.
* Install required extensions.
* Install required themes and icons.
* Restore wallpaper files.
* Verify that configuration paths and schemas exist.
* Keep a backup of the target system's current configuration.

Configuration from a different GNOME release may contain unsupported or obsolete settings.

### 🖆 Extract the Backup Archive

Suppose the archive is named:

```text
gnome-backup-20261128-120000.tar.gz
```

Extract it:

```bash
tar -xzf gnome-backup-20261128-120000.tar.gz \
    -C "$HOME"
```

Inspect the restored directory:

```bash
ls -lah ~/gnome-backup
```

### 🖆 Restore GNOME Desktop Settings

For a complete GNOME desktop configuration backup:

```bash
dconf load /org/gnome/ \
    < ~/gnome-backup/configuration/gnome-desktop.ini
```

This imports settings beneath the selected path.

It may overwrite existing user preferences under that path.

For a more controlled restoration, import individual files instead.

### 🖆 Restore Interface Settings

Run:

```bash
dconf load /org/gnome/desktop/interface/ \
    < ~/gnome-backup/configuration/interface.ini
```

Verify the current theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Verify the icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

### 🖆 Restore Window Manager Settings

Run:

```bash
dconf load /org/gnome/desktop/wm/ \
    < ~/gnome-backup/configuration/window-manager.ini
```

Verify window button placement:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Restore Background Settings

Run:

```bash
dconf load /org/gnome/desktop/background/ \
    < ~/gnome-backup/configuration/background.ini
```

Make sure the referenced wallpaper files exist at the expected paths.

### 🖆 Restore GNOME Shell Settings

Run:

```bash
dconf load /org/gnome/shell/ \
    < ~/gnome-backup/configuration/gnome-shell.ini
```

Install the corresponding extensions before relying on their settings.

An enabled extension identifier does not install the extension itself.

### 🖆 Restore Ubuntu Dock Settings

If Ubuntu Dock is installed and provides the expected configuration path:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ \
    < ~/gnome-backup/configuration/dash-to-dock.ini
```

Verify the Dock position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

### 🖆 Restore User Extensions

Extract the extension archive:

```bash
mkdir -p ~/.local/share/gnome-shell
```

```bash
tar -xzf ~/gnome-backup/extensions/user-extensions.tar.gz \
    -C ~/.local/share/gnome-shell
```

Inspect the restored extensions:

```bash
gnome-extensions list
```

Check compatibility before enabling extensions.

### 🖆 Restore Themes

Restore user themes:

```bash
if [ -f ~/gnome-backup/themes/user-themes.tar.gz ]; then
    tar -xzf ~/gnome-backup/themes/user-themes.tar.gz \
        -C "$HOME"
fi
```

Restore local share themes:

```bash
if [ -f ~/gnome-backup/themes/local-share-themes.tar.gz ]; then
    tar -xzf ~/gnome-backup/themes/local-share-themes.tar.gz \
        -C ~/.local/share
fi
```

Verify that the theme directories exist.

### 🖆 Restore Icons

Restore the traditional user icon directory:

```bash
if [ -f ~/gnome-backup/icons/user-icons.tar.gz ]; then
    tar -xzf ~/gnome-backup/icons/user-icons.tar.gz \
        -C "$HOME"
fi
```

Restore local share icons:

```bash
if [ -f ~/gnome-backup/icons/local-share-icons.tar.gz ]; then
    tar -xzf ~/gnome-backup/icons/local-share-icons.tar.gz \
        -C ~/.local/share
fi
```

### 🖆 Restore Fonts

Restore user fonts:

```bash
if [ -f ~/gnome-backup/fonts/user-fonts.tar.gz ]; then
    tar -xzf ~/gnome-backup/fonts/user-fonts.tar.gz \
        -C ~/.local/share
fi
```

Refresh the font cache:

```bash
fc-cache -f
```

### 🖆 Restore Wallpapers

If the wallpaper backup directory exists:

```bash
if [ -d ~/gnome-backup/wallpapers/Wallpapers ]; then
    mkdir -p ~/Pictures
    cp -a ~/gnome-backup/wallpapers/Wallpapers \
        ~/Pictures/
fi
```

Verify the image files:

```bash
find ~/Pictures/Wallpapers -maxdepth 1 -type f
```

# 🗁 Restoring Configuration Selectively

### 🖆 Understand Selective Restoration

You do not always need to restore the entire GNOME configuration.

For example, if only the dock position was changed incorrectly, restore only the relevant setting.

Selective restoration reduces the risk of overwriting unrelated preferences.

### 🖆 Restore a Single GSettings Key

General syntax:

```bash
gsettings set SCHEMA_ID KEY VALUE
```

For example, restore the window button layout:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout \
    'close,minimize,maximize:'
```

Use the correct value from your backup.

### 🖆 Reset a Single Setting

If you want to return a setting to its schema default:

```bash
gsettings reset SCHEMA_ID KEY
```

For example:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Restore a Specific Dconf Path

Use:

```bash
dconf load /org/gnome/desktop/interface/ \
    < ~/gnome-backup/configuration/interface.ini
```

This imports the values stored in the backup file under the specified path.

### 🖆 Understand the Difference Between Import and Reset

`dconf load` imports values from the supplied file.

It does not necessarily remove every existing key that is absent from that file.

`gsettings reset` removes a user override for a particular key.

`gsettings reset-recursively` resets user overrides for an entire schema.

Choose the operation based on the restoration goal.

# 🗁 Migrating GNOME Configuration to Another Computer

### 🖆 Prepare the Target Computer

On the new system:

1. Install a compatible Ubuntu release or another GNOME-based distribution.
2. Install GNOME Tweaks.
3. Install required extensions.
4. Install the necessary GTK and icon themes.
5. Install required fonts.
6. Create the same wallpaper directory structure.
7. Verify the GNOME Shell version.

### 🖆 Transfer the Backup Archive

Use a USB drive, secure file transfer, or another trusted backup location.

For example, with `scp`:

```bash
scp gnome-backup-20261128-120000.tar.gz \
    USER@HOST:~
```

Replace the example username and hostname with the actual target system details.

### 🖆 Restore User Resources

Extract the archive:

```bash
tar -xzf gnome-backup-20261128-120000.tar.gz \
    -C "$HOME"
```

Restore extensions, themes, icons, fonts, and wallpapers as required.

### 🖆 Restore GNOME Preferences

After the target system has the necessary components, import the relevant Dconf files.

For example:

```bash
dconf load /org/gnome/desktop/interface/ \
    < ~/gnome-backup/configuration/interface.ini
```

Restore other configuration paths selectively.

### 🖆 Verify the Migration

Check:

```bash
gnome-extensions list
```

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Open the desktop applications and verify the appearance and behavior.

### 🖆 Understand Cross-Version Compatibility

A backup created on one GNOME version may contain settings that are:

* Removed in newer versions.
* Renamed.
* Replaced by another configuration mechanism.
* Dependent on an unavailable extension.
* Incompatible with the target distribution.

Do not blindly restore an entire configuration tree across substantially different GNOME releases.

Use selective imports and verify each component.

# 🗁 Automating GNOME Backups

### 🖆 Understand Scheduled Backups

A backup script can be executed periodically to preserve recent configuration changes.

For desktop customization, a weekly backup may be sufficient.

For important application data, use a separate backup schedule appropriate to how frequently the data changes.

### 🖆 Create a Timestamped Backup

A timestamped archive can be created with:

```bash
tar -czf "$HOME/gnome-backup-$(date +%Y%m%d-%H%M%S).tar.gz" \
    -C "$HOME" gnome-backup
```

This makes it possible to retain multiple backup versions.

### 🖆 Automate with Cron

Open the user's crontab:

```bash
crontab -e
```

A weekly schedule can run a backup script every Sunday at 02:00:

```cron
0 2 * * 0 /home/USER/gnome-backup/scripts/backup-gnome.sh
```

Replace `USER` with the actual username.

A cron job may not have the same graphical session environment as an interactive terminal.

Dconf operations generally require access to the correct user's configuration database and session environment. Test the script under the same account and execution context before relying on scheduled backups.

### 🖆 Retain a Limited Number of Backups

Old archives can consume disk space.

For example, remove timestamped archives older than 30 days:

```bash
find "$HOME" -maxdepth 1 \
    -type f \
    -name 'gnome-backup-*.tar.gz' \
    -mtime +30 \
    -delete
```

Use a precise filename pattern and verify the matching files before enabling automatic deletion.

# 🗁 Troubleshooting Backup and Restoration Problems

### 🖆 Dconf Command Is Unavailable

Check:

```bash
command -v dconf
```

If it is not installed, install the Dconf utilities package where available:

```bash
sudo apt update
sudo apt install dconf-cli
```

Verify:

```bash
dconf --version
```

### 🖆 Dconf Export Produces an Empty File

An empty export may mean:

* The selected path has no stored user values.
* The settings are stored under another path.
* The application uses another configuration backend.
* The relevant settings have never been changed from their defaults.

Inspect the available Dconf paths:

```bash
dconf list /org/gnome/
```

Inspect GSettings schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

### 🖆 Dconf Import Does Not Apply Settings

Check the imported path and file contents.

For example:

```bash
head -n 30 ~/gnome-backup/configuration/interface.ini
```

Verify that the corresponding schema and application are available.

Check the current value:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 Theme Is Missing After Restoration

Check whether the theme archive was extracted correctly:

```bash
find ~/.themes ~/.local/share/themes \
    -maxdepth 1 -type d 2>/dev/null
```

If the theme is missing, restore the archive again.

### 🖆 Extensions Are Missing After Restoration

Check the extension directory:

```bash
ls -lah ~/.local/share/gnome-shell/extensions/
```

List installed extensions:

```bash
gnome-extensions list
```

Verify that the archive contains the expected extension directories.

### 🖆 Extensions Are Installed but Disabled

Inspect their status:

```bash
gnome-extensions list --disabled
```

Enable an individual compatible extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

Do not enable every backed-up extension automatically when moving between different GNOME versions.

### 🖆 Wallpaper Is Missing

Inspect the configured wallpaper URI:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

Check whether the referenced file exists.

If it does not, restore the image or select another wallpaper.

### 🖆 Restored Settings Cause Desktop Problems

Use a terminal to reset the affected setting:

```bash
gsettings reset SCHEMA_ID KEY
```

For a problematic extension, disable it:

```bash
gnome-extensions disable EXTENSION_UUID
```

If necessary, restore the previous configuration backup selectively.

### 🖆 Configuration Differs Between Computers

Compare:

* GNOME Shell versions.
* Installed extensions.
* Extension versions.
* GSettings schemas.
* Theme versions.
* Application versions.
* Session types.

A configuration backup does not guarantee identical behavior across different software environments.

# 🗁 Practical Exercises

### 🖆 Exercise: Export GNOME Settings

Create a backup directory:

```bash
mkdir -p ~/gnome-backup/configuration
```

Export interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/gnome-backup/configuration/interface.ini
```

Export Shell settings:

```bash
dconf dump /org/gnome/shell/ \
    > ~/gnome-backup/configuration/gnome-shell.ini
```

Inspect both files.

### 🖆 Exercise: Back Up Extensions

List installed extensions:

```bash
gnome-extensions list \
    > ~/gnome-backup/installed-extensions.txt
```

Archive user extensions:

```bash
tar -czf ~/gnome-backup/user-extensions.tar.gz \
    -C ~/.local/share/gnome-shell extensions
```

Verify the archive:

```bash
tar -tzf ~/gnome-backup/user-extensions.tar.gz
```

### 🖆 Exercise: Back Up Themes and Icons

Archive themes:

```bash
tar -czf ~/gnome-backup/themes.tar.gz \
    -C "$HOME" .themes
```

Archive icons:

```bash
tar -czf ~/gnome-backup/icons.tar.gz \
    -C "$HOME" .icons
```

If either directory does not exist, create a backup only for the directories that are present.

### 🖆 Exercise: Restore a Single Preference

Inspect the current window button layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Change it:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout \
    'close,minimize,maximize:'
```

Reset it:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

Verify the result.

### 🖆 Exercise: Restore Dconf Settings

Export a configuration path:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/interface-backup.ini
```

Change an interface preference.

Restore the exported settings:

```bash
dconf load /org/gnome/desktop/interface/ \
    < ~/interface-backup.ini
```

Verify the restored values.

### 🖆 Exercise: Create a Complete Backup Archive

Prepare a backup directory containing:

* GNOME configuration.
* Installed extension inventory.
* User extension files.
* Themes.
* Icons.
* Fonts.
* Wallpapers.
* System information.

Create an archive:

```bash
tar -czf ~/gnome-complete-backup.tar.gz \
    -C "$HOME" gnome-backup
```

Verify the archive contents and calculate its checksum.

### 🖆 Exercise: Simulate a Migration

Use a separate GNOME user account or virtual machine.

Perform the following steps:

1. Transfer the backup archive.
2. Extract the archive.
3. Install compatible themes and extensions.
4. Restore user-level resources.
5. Import selected Dconf settings.
6. Verify the desktop appearance.
7. Inspect extension compatibility.
8. Record any differences.

This exercise demonstrates why a backup should preserve both configuration and the resources referenced by that configuration.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is GSettings?
2. What is Dconf?
3. What is the relationship between GSettings and Dconf?
4. Which command exports Dconf settings?
5. Which command imports Dconf settings?
6. Where are user application configuration files commonly stored?
7. Where are user-installed GNOME Extensions commonly stored?
8. Why should extension source files be backed up separately from their settings?
9. Which command lists installed GNOME Extensions?
10. How can you back up GTK themes?
11. Where are user-installed fonts commonly stored?
12. Why must wallpaper files be backed up separately from wallpaper settings?
13. What does `gsettings reset` do?
14. What is the difference between selective and complete restoration?
15. Why should configuration be restored carefully across different GNOME versions?
16. What information should be recorded before migration?
17. Why should an archive checksum be generated?
18. Why should running applications be closed before backing up their actively modified profiles?
19. What can cause an empty Dconf export?
20. Why should restoration be tested on a separate user account or virtual machine?

### 🖆 Answers

1. A high-level configuration API used by GNOME applications and components.
2. A configuration storage system commonly used by GNOME through GSettings.
3. GSettings provides the API, while Dconf is one possible storage backend.
4. `dconf dump`.
5. `dconf load`.
6. `~/.config/`.
7. `~/.local/share/gnome-shell/extensions/`.
8. Extension settings do not contain the extension's JavaScript source files.
9. `gnome-extensions list`.
10. Archive the relevant user theme directories.
11. `~/.local/share/fonts/`.
12. Wallpaper settings usually store a file URI, not the image contents.
13. It removes a user override and returns the key to its schema default.
14. Selective restoration imports specific settings, while complete restoration imports a broader configuration tree.
15. Settings, schemas, and extension APIs may change between releases.
16. Ubuntu version, GNOME Shell version, session type, installed extensions, and relevant application versions.
17. It helps verify the integrity of the backup archive.
18. Active applications may modify their files during the backup, resulting in inconsistent data.
19. The selected path may have no stored user values, or the settings may use another backend or path.
20. It helps detect compatibility issues and unintended configuration changes before modifying the primary environment.

# 🗁 Key Takeaways

* GNOME configuration is distributed across Dconf, GSettings, application directories, and user data locations.
* Dconf supports hierarchical configuration export and import.
* GSettings provides a structured interface for managing preferences.
* GNOME Extension files and their settings require separate backups.
* Themes, icons, fonts, and wallpapers must be preserved as external resources.
* Selective restoration is often safer than restoring an entire configuration tree.
* Cross-version migration requires compatibility checks.
* Backup archives should be verified and stored outside the primary computer.
* Automated backups should be tested under the correct user session.
* A reliable GNOME backup preserves both configuration and the resources referenced by it.

# 🗁 Further Reading

* [Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [GNOME Desktop Documentation](https://help.gnome.org/)
* [GNOME Shell Extensions Guide](https://gjs.guide/extensions/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [GNU Tar Manual](https://www.gnu.org/software/tar/manual/)
