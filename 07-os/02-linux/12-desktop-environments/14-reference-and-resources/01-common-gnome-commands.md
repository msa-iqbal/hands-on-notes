# Common GNOME Commands

GNOME provides several command-line utilities for inspecting, configuring, and managing the desktop environment.

These tools are useful for:

* Identifying the installed GNOME version.
* Inspecting desktop session information.
* Managing GNOME Shell extensions.
* Reading and changing desktop settings.
* Exporting and restoring configuration.
* Managing application preferences.
* Troubleshooting desktop problems.
* Automating repetitive customization tasks.

This reference collects commonly used GNOME commands and organizes them by purpose.

# 🗁 Identifying GNOME and Desktop Information

### 🖆 Check the GNOME Shell Version

```bash
gnome-shell --version
```

Displays the installed GNOME Shell version.

Example:

```text
GNOME Shell 46.0
```

The actual version depends on the installed distribution and release.

### 🖆 Check the Current Desktop Environment

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Displays the desktop environment identifier.

Example:

```text
ubuntu:GNOME
```

### 🖆 Check the Current Session Type

```bash
echo "$XDG_SESSION_TYPE"
```

Possible values include:

```text
wayland
```

or:

```text
x11
```

This helps identify whether the current graphical session uses Wayland or Xorg.

### 🖆 Check the Session Desktop

```bash
echo "$DESKTOP_SESSION"
```

Displays the desktop session identifier when provided by the login environment.

### 🖆 Check the Current Session ID

```bash
echo "$XDG_SESSION_ID"
```

Displays the current login session identifier when available.

### 🖆 Inspect Login Sessions

```bash
loginctl list-sessions
```

Displays active login sessions.

Inspect a particular session:

```bash
loginctl show-session SESSION_ID
```

Replace `SESSION_ID` with an actual session identifier.

### 🖆 Inspect Session Details

```bash
loginctl show-session "$XDG_SESSION_ID"
```

This can display information such as:

* Session type.
* User identifier.
* Desktop session.
* Display server.
* Session state.
* Remote or local session information.

### 🖆 Check Ubuntu Version

```bash
lsb_release -a
```

Displays Ubuntu distribution information.

Alternative:

```bash
cat /etc/os-release
```

### 🖆 Inspect GNOME Shell Process

```bash
pgrep -a gnome-shell
```

Displays the GNOME Shell process and its command-line arguments.

### 🖆 Check GNOME-Related Processes

```bash
ps aux | grep -i gnome
```

Displays processes whose command lines contain `gnome`.

For a cleaner process listing:

```bash
ps -eo pid,comm,args | grep -i gnome
```

# 🗁 Managing GNOME Settings with GSettings

### 🖆 List Available GSettings Schemas

```bash
gsettings list-schemas
```

Displays all schemas available to the current environment.

Filter GNOME schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

### 🖆 List Keys in a Schema

```bash
gsettings list-keys org.gnome.desktop.interface
```

Displays the available keys in the selected schema.

### 🖆 Read a Setting

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Returns the current GTK theme preference.

General syntax:

```bash
gsettings get SCHEMA_ID KEY
```

### 🖆 Change a Setting

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

General syntax:

```bash
gsettings set SCHEMA_ID KEY VALUE
```

The value must match the key's expected data type.

### 🖆 Reset a Setting

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

Removes the user's override and returns the key to its schema default.

### 🖆 Reset All Keys in a Schema

```bash
gsettings reset-recursively org.gnome.desktop.interface
```

Resets user overrides for keys in the selected schema and its descendants.

This can change multiple preferences.

### 🖆 Check Whether a Schema Exists

```bash
gsettings list-schemas | grep -x 'org.gnome.desktop.interface'
```

A matching result indicates that the schema is available.

### 🖆 Inspect a Key's Data Type

```bash
gsettings range org.gnome.desktop.interface gtk-theme
```

Displays the allowed value range or type information for the key.

### 🖆 Check Whether a Key Is Writable

```bash
gsettings writable org.gnome.desktop.interface gtk-theme
```

Returns whether the key can be changed by the current user.

### 🖆 List Relocatable Schemas

```bash
gsettings list-relocatable-schemas
```

Displays schemas that require a path when accessed through GSettings.

### 🖆 Monitor Setting Changes

```bash
gsettings monitor org.gnome.desktop.interface
```

Displays changes to keys in the selected schema.

Press `Ctrl + C` to stop monitoring.

### 🖆 Monitor a Specific Key

```bash
gsettings monitor org.gnome.desktop.interface gtk-theme
```

Displays changes to the selected key.

# 🗁 Managing Dconf Configuration

### 🖆 Display Dconf Version

```bash
dconf --version
```

Displays the installed Dconf version.

### 🖆 Read a Dconf Value

```bash
dconf read /org/gnome/desktop/interface/gtk-theme
```

Reads a value directly from the Dconf database.

### 🖆 Write a Dconf Value

```bash
dconf write /org/gnome/desktop/interface/gtk-theme "'Adwaita'"
```

Dconf values use GVariant syntax.

For this reason, string values require quoting inside the command.

### 🖆 List Child Entries

```bash
dconf list /org/gnome/
```

Displays entries beneath the selected path.

### 🖆 Dump a Configuration Path

```bash
dconf dump /org/gnome/desktop/interface/
```

Exports the configuration values stored beneath the selected path.

Save the output:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > interface-backup.ini
```

### 🖆 Load a Configuration Backup

```bash
dconf load /org/gnome/desktop/interface/ \
    < interface-backup.ini
```

Imports configuration values from the backup file.

### 🖆 Reset a Dconf Path

```bash
dconf reset -f /org/gnome/desktop/interface/
```

Removes stored user values beneath the selected path.

This can reset multiple desktop preferences.

### 🖆 Monitor Dconf Changes

```bash
dconf watch /org/gnome/
```

Displays changes beneath the selected configuration path.

Press `Ctrl + C` to stop monitoring.

### 🖆 Compare Dconf Configuration

Export the current configuration:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > current-interface.ini
```

Compare it with a previous backup:

```bash
diff -u previous-interface.ini current-interface.ini
```

This helps identify changed preferences.

# 🗁 Managing GNOME Shell Extensions

### 🖆 List Installed Extensions

```bash
gnome-extensions list
```

Displays installed GNOME Shell extension identifiers.

### 🖆 List Enabled Extensions

```bash
gnome-extensions list --enabled
```

Displays currently enabled extensions.

### 🖆 List Disabled Extensions

```bash
gnome-extensions list --disabled
```

Displays installed extensions that are currently disabled.

### 🖆 Inspect Extension Information

```bash
gnome-extensions info EXTENSION_UUID
```

Displays information about the selected extension.

Replace `EXTENSION_UUID` with the extension's actual identifier.

### 🖆 Enable an Extension

```bash
gnome-extensions enable EXTENSION_UUID
```

Enables an installed extension.

### 🖆 Disable an Extension

```bash
gnome-extensions disable EXTENSION_UUID
```

Disables an installed extension.

### 🖆 Uninstall an Extension

```bash
gnome-extensions uninstall EXTENSION_UUID
```

Uninstalls the selected extension when supported by the installed GNOME Extensions utility.

For extensions installed through system packages, use the package manager instead.

### 🖆 Open GNOME Extensions Application

```bash
gnome-extensions-app
```

Opens the GNOME Extensions graphical application when installed.

Some distributions use a different application name or provide a separate Extension Manager application.

### 🖆 Open Extension Manager

```bash
extension-manager
```

Opens Extension Manager when installed and available through the system's application command.

### 🖆 Inspect Extension Directory

User-installed extensions are commonly stored in:

```bash
ls -lah ~/.local/share/gnome-shell/extensions/
```

System-wide extensions are commonly stored in:

```bash
ls -lah /usr/share/gnome-shell/extensions/
```

### 🖆 Check Extension Compatibility

Inspect extension information:

```bash
gnome-extensions info EXTENSION_UUID
```

Check the extension's metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Look for the `shell-version` field.

An extension may be installed but incompatible with the currently running GNOME Shell version.

# 🗁 Managing GNOME Appearance

### 🖆 Check Current GTK Theme

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 Change GTK Theme

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

Replace `Adwaita` with an installed theme name.

### 🖆 Check Current Icon Theme

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

### 🖆 Change Icon Theme

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwaita'
```

Replace the example with an installed icon theme.

### 🖆 Check Current Cursor Theme

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

### 🖆 Change Cursor Theme

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

### 🖆 Check Color Scheme

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

### 🖆 Set Dark Appearance

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

### 🖆 Set Light Appearance

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

### 🖆 Use the System Default Color Scheme

```bash
gsettings set org.gnome.desktop.interface color-scheme 'default'
```

### 🖆 Check Interface Font

```bash
gsettings get org.gnome.desktop.interface font-name
```

### 🖆 Change Interface Font

```bash
gsettings set org.gnome.desktop.interface font-name 'Ubuntu 11'
```

The selected font must be installed and available to the application.

### 🖆 Check Text Scaling Factor

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

### 🖆 Change Text Scaling Factor

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

A value of `1.0` represents the default scale factor.

# 🗁 Managing GNOME Desktop Background

### 🖆 Check Current Wallpaper

```bash
gsettings get org.gnome.desktop.background picture-uri
```

### 🖆 Change Wallpaper

```bash
gsettings set org.gnome.desktop.background picture-uri \
    'file:///home/USER/Pictures/wallpaper.jpg'
```

Replace `USER` and the image path with the correct values.

### 🖆 Check Dark Mode Wallpaper

```bash
gsettings get org.gnome.desktop.background picture-uri-dark
```

This key is available in GNOME versions that provide the corresponding setting.

### 🖆 Check Wallpaper Display Style

```bash
gsettings get org.gnome.desktop.background picture-options
```

### 🖆 Change Wallpaper Display Style

```bash
gsettings set org.gnome.desktop.background picture-options 'zoom'
```

Possible values depend on the schema version.

Common values include:

* `none`
* `wallpaper`
* `centered`
* `scaled`
* `stretched`
* `zoom`
* `spanned`

Check the allowed values before applying a setting.

# 🗁 Managing Ubuntu Dock

### 🖆 Check Dock Position

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

### 🖆 Change Dock Position

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Other commonly supported positions include:

```text
LEFT
RIGHT
TOP
BOTTOM
```

Availability depends on the installed Dock extension.

### 🖆 Check Dock Icon Size

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

### 🖆 Change Dock Icon Size

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

### 🖆 Enable Dock Auto-Hide

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
```

### 🖆 Disable Dock Auto-Hide

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
```

### 🖆 Enable Intelligent Autohide

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

### 🖆 Disable Intelligent Autohide

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

### 🖆 Inspect All Dock Settings

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

This command requires the Dock extension's schema to be available.

# 🗁 Managing Windows and Workspaces

### 🖆 Check Window Button Layout

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Move Window Buttons to the Left

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout \
    'close,minimize,maximize:'
```

### 🖆 Move Window Buttons to the Right

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout \
    ':minimize,maximize,close'
```

### 🖆 Check Number of Workspaces

```bash
gsettings get org.gnome.desktop.wm.preferences num-workspaces
```

This setting is relevant when the desktop uses a fixed workspace configuration.

### 🖆 Set Number of Workspaces

```bash
gsettings set org.gnome.desktop.wm.preferences num-workspaces 4
```

The effect depends on the workspace management mode.

### 🖆 Check Dynamic Workspaces

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

### 🖆 Enable Dynamic Workspaces

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

### 🖆 Disable Dynamic Workspaces

```bash
gsettings set org.gnome.mutter dynamic-workspaces false
```

### 🖆 Inspect Workspace Settings

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences
```

# 🗁 Managing Keyboard Shortcuts

### 🖆 Inspect Media Key Settings

```bash
gsettings list-recursively org.gnome.settings-daemon.plugins.media-keys
```

Displays available settings and shortcut values in the selected schema.

### 🖆 Inspect Window Manager Shortcuts

```bash
gsettings list-recursively org.gnome.desktop.wm.keybindings
```

### 🖆 Inspect Custom Keybindings

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings
```

### 🖆 Inspect Custom Keybinding Details

Custom keybindings commonly use relocatable schemas.

List the configured paths:

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings
```

Inspect a specific custom binding using its path:

```bash
gsettings get SCHEMA_ID KEY --help
```

For relocatable schemas, use the appropriate path-aware GSettings or Dconf interface rather than assuming that a normal schema command is sufficient.

### 🖆 Inspect Available Keyboard Shortcut Schemas

```bash
gsettings list-schemas | grep -E 'keybindings|media-keys'
```

# 🗁 Managing GNOME Applications

### 🖆 Open GNOME Settings

```bash
gnome-control-center
```

Opens the GNOME Settings application.

### 🖆 Open a Specific Settings Panel

```bash
gnome-control-center display
```

Other panel names depend on the installed GNOME version and distribution.

Common examples include:

```bash
gnome-control-center network
```

```bash
gnome-control-center sound
```

```bash
gnome-control-center keyboard
```

```bash
gnome-control-center mouse
```

### 🖆 Open GNOME Files

```bash
nautilus
```

Opens the GNOME Files application.

### 🖆 Open GNOME Files in a Directory

```bash
nautilus ~/Downloads
```

### 🖆 Open GNOME Terminal

```bash
gnome-terminal
```

This command is available when GNOME Terminal is installed.

Other distributions may use a different default terminal emulator.

### 🖆 Open GNOME Tweaks

```bash
gnome-tweaks
```

Opens GNOME Tweaks when installed.

### 🖆 Open the GNOME Calendar Application

```bash
gnome-calendar
```

Available when GNOME Calendar is installed.

### 🖆 Open GNOME System Monitor

```bash
gnome-system-monitor
```

Opens GNOME System Monitor when installed.

### 🖆 Open the GNOME Screenshot Interface

```bash
gnome-screenshot --interactive
```

This command applies to installations that provide the legacy GNOME Screenshot utility.

Newer GNOME versions may provide screenshot functionality through GNOME Shell instead.

# 🗁 Managing GNOME Processes and Services

### 🖆 Inspect GNOME Shell Process

```bash
pgrep -a gnome-shell
```

### 🖆 Inspect GNOME Shell Memory Usage

```bash
ps -C gnome-shell -o pid,%mem,%cpu,cmd
```

### 🖆 Inspect GNOME-Related Processes

```bash
ps aux | grep -i gnome
```

### 🖆 Inspect User Services

```bash
systemctl --user list-units --type=service
```

Displays active user-level services.

### 🖆 Inspect Failed User Services

```bash
systemctl --user --failed
```

Displays failed user-level units.

### 🖆 Inspect a User Service

```bash
systemctl --user status SERVICE_NAME
```

Replace `SERVICE_NAME` with the actual service unit.

### 🖆 View GNOME Shell Logs

```bash
journalctl -b /usr/bin/gnome-shell
```

Displays current-boot journal entries associated with the GNOME Shell executable.

### 🖆 Follow GNOME Shell Logs

```bash
journalctl -f /usr/bin/gnome-shell
```

Follows matching log entries in real time.

Press `Ctrl + C` to stop.

### 🖆 View Current Boot Errors

```bash
journalctl -b -p err
```

Displays error-level messages from the current boot.

### 🖆 View GNOME-Related Journal Entries

```bash
journalctl -b | grep -i gnome
```

Filters current-boot journal output for GNOME-related text.

# 🗁 Managing Display and Session Information

### 🖆 List Displays with Xrandr

```bash
xrandr
```

Displays connected displays and supported modes when running an X11 session or an environment where Xrandr provides the relevant information.

Under Wayland, Xrandr may show only a compatibility view and may not expose the actual display configuration.

### 🖆 Inspect Monitor Configuration Files

GNOME commonly stores monitor configuration in:

```bash
cat ~/.config/monitors.xml
```

The file may not exist until monitor configuration has been saved.

### 🖆 Inspect Current Session Type

```bash
loginctl show-session "$XDG_SESSION_ID" -p Type
```

Displays the session type when available.

### 🖆 Check Available Input Devices

```bash
libinput list-devices
```

Displays input devices recognized by libinput when the utility is installed.

### 🖆 Inspect Audio Devices

```bash
pactl list short sinks
```

Lists audio output sinks when PulseAudio-compatible interfaces are available.

List audio sources:

```bash
pactl list short sources
```

Ubuntu systems using PipeWire commonly provide PulseAudio-compatible commands through `pipewire-pulse`.

# 🗁 Managing GNOME Configuration Files

### 🖆 Open the User Configuration Directory

```bash
xdg-open ~/.config
```

Opens the configuration directory in the default file manager.

### 🖆 Open the Local Share Directory

```bash
xdg-open ~/.local/share
```

Opens the user application data directory.

### 🖆 Open the GNOME Extensions Directory

```bash
xdg-open ~/.local/share/gnome-shell/extensions
```

### 🖆 Open the User Themes Directory

```bash
xdg-open ~/.themes
```

### 🖆 Open the User Icons Directory

```bash
xdg-open ~/.icons
```

### 🖆 Open the User Fonts Directory

```bash
xdg-open ~/.local/share/fonts
```

### 🖆 Inspect Configuration Directory Size

```bash
du -sh ~/.config
```

### 🖆 Inspect GNOME Configuration Size

```bash
du -sh ~/.config/gnome* 2>/dev/null
```

### 🖆 Find GNOME-Related Configuration Files

```bash
find ~/.config -iname '*gnome*'
```

This searches the user configuration directory for filenames containing `gnome`.

# 🗁 Backing Up and Restoring GNOME Settings

### 🖆 Export GNOME Configuration

```bash
mkdir -p ~/gnome-backup
```

```bash
dconf dump /org/gnome/ \
    > ~/gnome-backup/gnome-settings.ini
```

### 🖆 Restore GNOME Configuration

```bash
dconf load /org/gnome/ \
    < ~/gnome-backup/gnome-settings.ini
```

### 🖆 Export a Specific Configuration Path

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/interface.ini
```

### 🖆 Restore a Specific Configuration Path

```bash
dconf load /org/gnome/desktop/interface/ \
    < ~/interface.ini
```

### 🖆 Reset a Configuration Path

```bash
dconf reset -f /org/gnome/desktop/interface/
```

### 🖆 Create a Compressed Backup

```bash
tar -czf ~/gnome-backup.tar.gz \
    -C "$HOME" gnome-backup
```

### 🖆 Inspect a Backup Archive

```bash
tar -tzf ~/gnome-backup.tar.gz
```

# 🗁 Useful GNOME Command Combinations

### 🖆 Display a Quick GNOME System Summary

```bash
echo "Ubuntu:"
lsb_release -ds

echo
echo "GNOME:"
gnome-shell --version

echo
echo "Desktop:"
echo "$XDG_CURRENT_DESKTOP"

echo
echo "Session:"
echo "$XDG_SESSION_TYPE"
```

### 🖆 Display Installed and Enabled Extensions

```bash
echo "Installed Extensions:"
gnome-extensions list

echo
echo "Enabled Extensions:"
gnome-extensions list --enabled
```

### 🖆 Display Current Appearance Settings

```bash
echo "GTK Theme:"
gsettings get org.gnome.desktop.interface gtk-theme

echo
echo "Icon Theme:"
gsettings get org.gnome.desktop.interface icon-theme

echo
echo "Cursor Theme:"
gsettings get org.gnome.desktop.interface cursor-theme

echo
echo "Color Scheme:"
gsettings get org.gnome.desktop.interface color-scheme

echo
echo "Font:"
gsettings get org.gnome.desktop.interface font-name
```

### 🖆 Display Important Desktop Preferences

```bash
gsettings list-recursively org.gnome.desktop.interface
```

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences
```

```bash
gsettings list-recursively org.gnome.desktop.background
```

### 🖆 Inspect GNOME Shell Configuration

```bash
dconf dump /org/gnome/shell/
```

### 🖆 Monitor GNOME Configuration Changes

Open one terminal:

```bash
dconf watch /org/gnome/
```

Open another terminal and change a setting:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

Observe the configuration change in the first terminal.

# 🗁 Command Reference Table

### 🖆 GNOME Information Commands

| Command | Purpose |
|---|---|
| `gnome-shell --version` | Display GNOME Shell version |
| `echo "$XDG_CURRENT_DESKTOP"` | Display desktop environment |
| `echo "$XDG_SESSION_TYPE"` | Display session type |
| `echo "$DESKTOP_SESSION"` | Display session identifier |
| `lsb_release -a` | Display distribution information |
| `loginctl list-sessions` | List login sessions |
| `pgrep -a gnome-shell` | Find GNOME Shell process |

### 🖆 GSettings Commands

| Command | Purpose |
|---|---|
| `gsettings list-schemas` | List schemas |
| `gsettings list-keys SCHEMA` | List schema keys |
| `gsettings get SCHEMA KEY` | Read a setting |
| `gsettings set SCHEMA KEY VALUE` | Change a setting |
| `gsettings reset SCHEMA KEY` | Reset a setting |
| `gsettings reset-recursively SCHEMA` | Reset a schema recursively |
| `gsettings range SCHEMA KEY` | Inspect allowed values |
| `gsettings writable SCHEMA KEY` | Check whether a key is writable |
| `gsettings monitor SCHEMA` | Monitor schema changes |

### 🖆 Dconf Commands

| Command | Purpose |
|---|---|
| `dconf read PATH` | Read a configuration value |
| `dconf write PATH VALUE` | Write a configuration value |
| `dconf list PATH` | List child entries |
| `dconf dump PATH` | Export configuration |
| `dconf load PATH` | Import configuration |
| `dconf reset PATH` | Reset one path |
| `dconf reset -f PATH` | Reset a path recursively |
| `dconf watch PATH` | Monitor configuration changes |

### 🖆 Extension Commands

| Command | Purpose |
|---|---|
| `gnome-extensions list` | List installed extensions |
| `gnome-extensions list --enabled` | List enabled extensions |
| `gnome-extensions list --disabled` | List disabled extensions |
| `gnome-extensions info UUID` | Inspect an extension |
| `gnome-extensions enable UUID` | Enable an extension |
| `gnome-extensions disable UUID` | Disable an extension |
| `gnome-extensions uninstall UUID` | Uninstall an extension |

### 🖆 Application Commands

| Command | Purpose |
|---|---|
| `gnome-control-center` | Open GNOME Settings |
| `nautilus` | Open GNOME Files |
| `gnome-tweaks` | Open GNOME Tweaks |
| `gnome-terminal` | Open GNOME Terminal, if installed |
| `gnome-system-monitor` | Open System Monitor, if installed |
| `gnome-extensions-app` | Open Extensions application, if installed |

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Your GNOME Environment

Run:

```bash
gnome-shell --version
```

```bash
echo "$XDG_CURRENT_DESKTOP"
```

```bash
echo "$XDG_SESSION_TYPE"
```

Record the output and identify your GNOME version and session type.

### 🖆 Exercise: Inspect Available Settings

Run:

```bash
gsettings list-schemas | grep '^org.gnome'
```

Select a schema and inspect its keys:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read three settings and record their values.

### 🖆 Exercise: Change Desktop Appearance

Inspect the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Set the theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

Inspect the result:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 Exercise: Manage Extensions

Run:

```bash
gnome-extensions list
```

Identify one installed extension.

Inspect it:

```bash
gnome-extensions info EXTENSION_UUID
```

Disable and re-enable it:

```bash
gnome-extensions disable EXTENSION_UUID
```

```bash
gnome-extensions enable EXTENSION_UUID
```

### 🖆 Exercise: Back Up Configuration

Create a backup:

```bash
mkdir -p ~/gnome-command-lab
```

```bash
dconf dump /org/gnome/ \
    > ~/gnome-command-lab/gnome.ini
```

Inspect the backup:

```bash
less ~/gnome-command-lab/gnome.ini
```

### 🖆 Exercise: Monitor Configuration Changes

Run:

```bash
dconf watch /org/gnome/desktop/interface/
```

Change an interface preference from GNOME Settings or with GSettings.

Observe the reported configuration changes.

### 🖆 Exercise: Inspect GNOME Logs

Run:

```bash
journalctl -b /usr/bin/gnome-shell
```

Identify any relevant errors or warnings.

# 🗁 Key Takeaways

* `gnome-shell` provides information about the running GNOME Shell version.
* Environment variables identify the current desktop and session type.
* `gsettings` provides a convenient interface for reading and changing GNOME preferences.
* `dconf` supports lower-level configuration inspection, export, import, and monitoring.
* `gnome-extensions` manages installed GNOME Shell extensions.
* `gnome-control-center` opens GNOME Settings.
* `journalctl` helps investigate GNOME-related logs.
* GNOME configuration is distributed across multiple directories and storage systems.
* Commands and setting availability can differ between GNOME versions and Linux distributions.
* Checking a schema or command's availability before using it makes desktop administration more reliable.

# 🗁 Further Reading

* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [GNOME Shell Extensions Guide](https://gjs.guide/extensions/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [Freedesktop.org Specifications](https://www.freedesktop.org/wiki/Specifications/)
