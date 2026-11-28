# Important GNOME Configuration Paths

GNOME stores desktop preferences, application configuration, extension files, themes, icons, fonts, and session information across several directories.

Understanding these locations is essential for:

* Customizing the GNOME desktop.
* Troubleshooting configuration problems.
* Backing up and restoring preferences.
* Managing GNOME Shell extensions.
* Installing themes and icon packs.
* Migrating desktop settings between computers.
* Identifying application configuration files.
* Understanding how Linux user-level configuration works.

This reference documents the most important GNOME-related paths, explains their purposes, and provides practical commands for inspecting and managing them.

# 🗁 Linux User Configuration Directory Structure

### 🖆 Understand the XDG Base Directory Specification

Linux desktop applications commonly follow the XDG Base Directory Specification.

It defines standard locations for user configuration, application data, and cache files.

The primary environment variables are:

| Variable | Purpose | Default Location |
|---|---|---|
| `XDG_CONFIG_HOME` | User configuration | `~/.config` |
| `XDG_DATA_HOME` | User application data | `~/.local/share` |
| `XDG_CACHE_HOME` | User cache data | `~/.cache` |
| `XDG_STATE_HOME` | User application state | `~/.local/state` |
| `XDG_CONFIG_DIRS` | System configuration directories | `/etc/xdg` |
| `XDG_DATA_DIRS` | System application data directories | `/usr/local/share:/usr/share` |

Applications may use different paths if these variables are customized.

### 🖆 Inspect XDG Environment Variables

Display the configuration directory:

```bash
echo "$XDG_CONFIG_HOME"
```

Display the data directory:

```bash
echo "$XDG_DATA_HOME"
```

Display the cache directory:

```bash
echo "$XDG_CACHE_HOME"
```

Display the state directory:

```bash
echo "$XDG_STATE_HOME"
```

Display system configuration directories:

```bash
echo "$XDG_CONFIG_DIRS"
```

Display system data directories:

```bash
echo "$XDG_DATA_DIRS"
```

### 🖆 Inspect Default User Directories

```bash
printf '%s\n' \
    "${XDG_CONFIG_HOME:-$HOME/.config}" \
    "${XDG_DATA_HOME:-$HOME/.local/share}" \
    "${XDG_CACHE_HOME:-$HOME/.cache}" \
    "${XDG_STATE_HOME:-$HOME/.local/state}"
```

### 🖆 Understand the Difference Between Configuration, Data, Cache, and State

| Directory | Stores | Examples |
|---|---|---|
| `~/.config/` | Application preferences | GNOME and application settings |
| `~/.local/share/` | Application data | Extensions, icons, themes |
| `~/.cache/` | Re-creatable temporary data | Thumbnails and caches |
| `~/.local/state/` | Persistent application state | History and runtime-related state |

These directories serve different purposes and should not be treated as interchangeable.

# 🗁 Important GNOME User Configuration Paths

### 🖆 GNOME Configuration Directory

<text>**Path:** `~/.config/gnome/`</text>

GNOME-related applications may create configuration directories beneath `~/.config/`.

However, GNOME does not store all desktop preferences in a single `~/.config/gnome/` directory.

Many core desktop settings are stored through Dconf.

Inspect possible GNOME-related directories:

```bash
find ~/.config -maxdepth 2 -iname '*gnome*'
```

### 🖆 Dconf Configuration Directory

**Path:** `~/.config/dconf/`

This location contains Dconf-related user configuration storage.

The primary user database is commonly:

```text
~/.config/dconf/user
```

Inspect the directory:

```bash
ls -lah ~/.config/dconf/
```

Check the database file:

```bash
file ~/.config/dconf/user
```

The database is binary. Use `dconf` commands rather than editing it directly.

Export readable configuration:

```bash
dconf dump /org/gnome/ > ~/gnome-settings.ini
```

### 🖆 GNOME Shell Configuration

**Dconf path:** `/org/gnome/shell/`

GNOME Shell settings are commonly stored under this Dconf path.

Examples include:

* Favorite applications.
* Enabled extension identifiers.
* Overview behavior.
* Extension-related preferences.
* Shell interface settings.

Inspect the configuration:

```bash
dconf dump /org/gnome/shell/
```

List child entries:

```bash
dconf list /org/gnome/shell/
```

### 🖆 GNOME Desktop Configuration

**Dconf path:** `/org/gnome/desktop/`

This path contains many desktop-level preferences.

Common categories include:

```text
/org/gnome/desktop/background/
/org/gnome/desktop/interface/
/org/gnome/desktop/input-sources/
/org/gnome/desktop/peripherals/
/org/gnome/desktop/screensaver/
/org/gnome/desktop/session/
/org/gnome/desktop/wm/
```

Inspect the available entries:

```bash
dconf list /org/gnome/desktop/
```

### 🖆 GNOME Window Manager Configuration

**Dconf path:** `/org/gnome/desktop/wm/`

This path contains window manager preferences.

It may include:

* Window button layout.
* Window focus behavior.
* Keyboard shortcuts.
* Workspace-related preferences.

Inspect the configuration:

```bash
dconf dump /org/gnome/desktop/wm/
```

### 🖆 GNOME Interface Configuration

**Dconf path:** `/org/gnome/desktop/interface/`

This path contains interface-related settings.

Common examples include:

* GTK theme.
* Icon theme.
* Cursor theme.
* Interface font.
* Color scheme.
* Clock format.
* Text scaling.

Inspect the values:

```bash
dconf dump /org/gnome/desktop/interface/
```

Read a specific preference:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 GNOME Background Configuration

**Dconf path:** `/org/gnome/desktop/background/`

This path contains desktop background preferences.

Examples include:

* Wallpaper image URI.
* Dark-mode wallpaper URI.
* Wallpaper display style.
* Background colors.

Inspect:

```bash
dconf dump /org/gnome/desktop/background/
```

Read the wallpaper URI:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

### 🖆 GNOME Screensaver Configuration

**Dconf path:** `/org/gnome/desktop/screensaver/`

This path contains screen-lock and screensaver-related preferences.

Inspect:

```bash
dconf dump /org/gnome/desktop/screensaver/
```

Some lock-screen and power-management settings are managed through other schemas.

### 🖆 GNOME Input Sources Configuration

**Dconf path:** `/org/gnome/desktop/input-sources/`

This path stores keyboard input source preferences.

It may contain:

* Keyboard layouts.
* Input source identifiers.
* Current input source selection.
* Input source switching preferences.

Inspect:

```bash
dconf dump /org/gnome/desktop/input-sources/
```

### 🖆 GNOME Peripheral Configuration

**Dconf path:** `/org/gnome/desktop/peripherals/`

This path contains preferences for supported input peripherals.

Examples include:

* Mouse behavior.
* Touchpad settings.
* Keyboard-related peripheral preferences.

Inspect:

```bash
dconf list /org/gnome/desktop/peripherals/
```

### 🖆 GNOME Session Configuration

**Dconf path:** `/org/gnome/desktop/session/`

This path contains session-related preferences.

Inspect:

```bash
dconf dump /org/gnome/desktop/session/
```

The available keys depend on the GNOME version.

# 🗁 GNOME Shell Extension Paths

### 🖆 User-Installed Extensions

**Path:** `~/.local/share/gnome-shell/extensions/`

This is the common location for extensions installed for an individual user.

Example directory structure:

```text
~/.local/share/gnome-shell/extensions/
├── extension-one@example.com/
│   ├── extension.js
│   ├── metadata.json
│   ├── prefs.js
│   └── stylesheet.css
├── extension-two@example.com/
│   ├── extension.js
│   └── metadata.json
└── extension-three@example.com/
    ├── extension.js
    └── metadata.json
```

Inspect installed extension directories:

```bash
ls -lah ~/.local/share/gnome-shell/extensions/
```

### 🖆 System-Wide Extensions

**Path:** `/usr/share/gnome-shell/extensions/`

Extensions installed system-wide are commonly stored here.

They may be provided by distribution packages.

Inspect:

```bash
ls -lah /usr/share/gnome-shell/extensions/
```

Do not modify packaged extension files manually unless you understand the package-management implications.

### 🖆 Extension Metadata

**Filename:** `metadata.json`

Each extension normally contains a metadata file.

It provides information such as:

* Extension UUID.
* Extension name.
* Description.
* Version.
* Supported GNOME Shell versions.

Inspect an extension's metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Replace `EXTENSION_UUID` with the actual directory name.

### 🖆 Extension Preferences

Extension preferences may be stored in different locations depending on the extension.

Common locations include:

```text
~/.config/
~/.local/share/
```

Extensions using GSettings may define schemas within their extension directories.

Their preferences are often stored in Dconf.

Inspect extension-related schemas:

```bash
gsettings list-schemas | grep 'org.gnome.shell.extensions'
```

Inspect extension configuration:

```bash
dconf list /org/gnome/shell/extensions/
```

### 🖆 Extension Schema Directories

A user-installed extension may contain a directory named:

```text
schemas/
```

Example:

```text
~/.local/share/gnome-shell/extensions/EXTENSION_UUID/
├── extension.js
├── metadata.json
├── prefs.js
└── schemas/
    └── org.example.extension.gschema.xml
```

Schema availability depends on whether the extension's schemas have been compiled and registered appropriately.

Inspect installed extension schemas:

```bash
find ~/.local/share/gnome-shell/extensions/ \
    -path '*/schemas/*' -type f
```

# 🗁 Theme and Icon Configuration Paths

### 🖆 Traditional User GTK Themes

**Path:** `~/.themes/`

Some manually installed GTK themes use this traditional user-level directory.

Example:

```text
~/.themes/
├── Theme-One/
├── Theme-Two/
└── Theme-Three/
```

Inspect:

```bash
ls -lah ~/.themes/
```

### 🖆 XDG User Theme Directory

**Path:** `~/.local/share/themes/`

This is the XDG-style location for user-installed themes.

Example:

```text
~/.local/share/themes/
├── Theme-One/
├── Theme-Two/
└── Theme-Three/
```

Inspect:

```bash
ls -lah ~/.local/share/themes/
```

### 🖆 Traditional User Icon Directory

**Path:** `~/.icons/`

This directory is commonly used for user-installed icon and cursor themes.

Inspect:

```bash
ls -lah ~/.icons/
```

### 🖆 XDG User Icon Directory

**Path:** `~/.local/share/icons/`

This is the standard XDG-style location for user-installed icon themes and cursor themes.

Inspect:

```bash
ls -lah ~/.local/share/icons/
```

### 🖆 System-Wide GTK Themes

**Path:** `/usr/share/themes/`

Themes installed for all users are commonly stored here.

Inspect:

```bash
ls -lah /usr/share/themes/
```

### 🖆 System-Wide Icon Themes

**Path:** `/usr/share/icons/`

System-wide icon and cursor themes are commonly stored here.

Inspect:

```bash
ls -lah /usr/share/icons/
```

### 🖆 GTK 3 Configuration

**Path:** `~/.config/gtk-3.0/`

This directory may contain GTK 3 configuration files.

An important example is:

```text
~/.config/gtk-3.0/settings.ini
```

It can contain GTK 3 appearance preferences.

Inspect:

```bash
cat ~/.config/gtk-3.0/settings.ini
```

The file may not exist if the user or an application has not created it.

### 🖆 GTK 4 Configuration

**Path:** `~/.config/gtk-4.0/`

This directory may contain GTK 4 configuration files.

Example:

```text
~/.config/gtk-4.0/
├── settings.ini
└── gtk.css
```

Inspect:

```bash
ls -lah ~/.config/gtk-4.0/
```

GTK 4 and Libadwaita applications may not honor traditional GTK theme overrides in the same way as GTK 3 applications.

# 🗁 Font Configuration Paths

### 🖆 User-Installed Fonts

**Path:** `~/.local/share/fonts/`

This is the standard user-level location for installed fonts.

Example:

```text
~/.local/share/fonts/
├── Ubuntu/
│   ├── Ubuntu-Regular.ttf
│   └── Ubuntu-Bold.ttf
├── Noto/
│   └── NotoSans-Regular.ttf
└── Custom/
    └── CustomFont.ttf
```

Inspect:

```bash
ls -lah ~/.local/share/fonts/
```

### 🖆 Traditional User Font Directory

**Path:** `~/.fonts/`

Older Linux installations and applications may use this directory.

It is a legacy location; `~/.local/share/fonts/` is generally preferred.

Inspect:

```bash
ls -lah ~/.fonts/
```

### 🖆 System-Wide Fonts

**Path:** `/usr/share/fonts/`

Fonts installed system-wide are commonly stored here.

Inspect:

```bash
ls -lah /usr/share/fonts/
```

### 🖆 Font Configuration Directory

**Path:** `~/.config/fontconfig/`

This directory may contain user-specific font configuration.

Example:

```text
~/.config/fontconfig/
└── fonts.conf
```

Inspect:

```bash
ls -lah ~/.config/fontconfig/
```

### 🖆 Font Cache

Fontconfig maintains font caches to improve font discovery.

Inspect cache locations:

```bash
fc-cache -v
```

Refresh the font cache:

```bash
fc-cache -f
```

### 🖆 Inspect Font Availability

List available fonts:

```bash
fc-list
```

Search for a particular family:

```bash
fc-match "Noto Sans Bengali"
```

This helps diagnose missing or incorrectly selected fonts.

# 🗁 Wallpaper and Background Resource Paths

### 🖆 User Pictures Directory

**Path:** `~/Pictures/`

Users commonly store wallpapers and personal images here.

Inspect:

```bash
ls -lah ~/Pictures/
```

### 🖆 Common Wallpaper Subdirectory

**Path:** `~/Pictures/Wallpapers/`

A dedicated wallpaper directory can help keep desktop background images organized.

Inspect:

```bash
find ~/Pictures/Wallpapers -maxdepth 1 -type f
```

### 🖆 System-Wide Wallpaper Directory

**Path:** `/usr/share/backgrounds/`

Distribution-provided desktop backgrounds are commonly stored here.

Inspect:

```bash
ls -lah /usr/share/backgrounds/
```

### 🖆 GNOME Default Background Resources

**Path:** `/usr/share/gnome-background-properties/`

Some distributions use this directory for background metadata and desktop wallpaper collection definitions.

Inspect:

```bash
ls -lah /usr/share/gnome-background-properties/
```

The actual wallpaper image files may be stored elsewhere.

### 🖆 Inspect the Current Wallpaper URI

```bash
gsettings get org.gnome.desktop.background picture-uri
```

Inspect the dark-mode wallpaper URI where supported:

```bash
gsettings get org.gnome.desktop.background picture-uri-dark
```

A wallpaper URI identifies the image resource; it does not contain the image itself.

# 🗁 GNOME Application Configuration Paths

### 🖆 GNOME Files Configuration

GNOME Files is commonly known as Nautilus.

Its preferences are primarily managed through GSettings.

Relevant schema:

```text
org.gnome.nautilus.preferences
```

Inspect its keys:

```bash
gsettings list-keys org.gnome.nautilus.preferences
```

User application data may also be stored beneath:

```text
~/.local/share/nautilus/
```

Inspect:

```bash
ls -lah ~/.local/share/nautilus/
```

The directory may not exist on every installation.

### 🖆 GNOME Terminal Configuration

GNOME Terminal preferences are commonly stored through GSettings.

Relevant schema:

```text
org.gnome.Terminal.Legacy
```

Inspect available schemas:

```bash
gsettings list-schemas | grep -i terminal
```

List terminal configuration:

```bash
dconf list /org/gnome/terminal/
```

### 🖆 GNOME Tweaks Configuration

GNOME Tweaks preferences are commonly stored through GSettings and Dconf.

Search for related schemas:

```bash
gsettings list-schemas | grep -i tweak
```

Inspect related Dconf paths:

```bash
dconf list /org/gnome/
```

The exact storage location depends on the Tweaks version and the settings being managed.

### 🖆 GNOME Control Center Configuration

GNOME Control Center manages desktop preferences through system configuration interfaces such as GSettings.

It does not have one universal directory containing every setting.

Inspect relevant schemas:

```bash
gsettings list-schemas | grep '^org.gnome.desktop'
```

### 🖆 GNOME Calendar Configuration

GNOME Calendar may store user data and configuration in application-specific locations.

Inspect:

```bash
find ~/.local/share ~/.config \
    -maxdepth 2 -iname '*calendar*'
```

The exact paths depend on the application version and connected data providers.

### 🖆 GNOME System Monitor Configuration

GNOME System Monitor preferences may be stored through GSettings.

Search for its schema:

```bash
gsettings list-schemas | grep -i system-monitor
```

The application may also maintain application-specific data.

# 🗁 System-Wide GNOME Configuration Paths

### 🖆 System Configuration Directory

**Path:** `/etc/`

This directory contains system-wide configuration files.

GNOME-related applications and services may use files beneath it.

Examples include:

```text
/etc/xdg/
/etc/dconf/
/etc/fonts/
/etc/environment
```

Inspect GNOME-related configuration files:

```bash
find /etc -maxdepth 3 -iname '*gnome*' 2>/dev/null
```

### 🖆 System XDG Configuration

**Path:** `/etc/xdg/`

This directory provides system-wide default configuration for applications following XDG conventions.

Inspect:

```bash
ls -lah /etc/xdg/
```

### 🖆 Dconf System Database Configuration

**Path:** `/etc/dconf/`

This directory is used for system-wide Dconf configuration.

It may contain:

* System database configuration.
* Profile definitions.
* System database content.
* Locks for administrator-enforced settings.

Inspect:

```bash
find /etc/dconf -maxdepth 3 -type f
```

### 🖆 Dconf Profile Configuration

A common system profile is:

```text
/etc/dconf/profile/user
```

Inspect:

```bash
cat /etc/dconf/profile/user
```

A profile defines which Dconf databases are used and their order.

A simple profile may contain:

```text
user-db:user
system-db:local
```

This example means the user's database is used alongside a system database named `local`.

Actual profiles can differ between distributions.

### 🖆 Dconf System Database Directory

**Path:** `/etc/dconf/db/`

This directory contains system Dconf databases and related configuration.

Inspect:

```bash
find /etc/dconf/db -maxdepth 2 -type f 2>/dev/null
```

### 🖆 Dconf Lock Files

System administrators can enforce settings using Dconf locks.

A lock directory is commonly located at:

```text
/etc/dconf/db/
```

Inspect lock-related files:

```bash
find /etc/dconf/db -type f -name '*.locks'
```

Locks prevent users from changing selected settings through normal user-level configuration interfaces.

### 🖆 Rebuild System Dconf Databases

After changing system Dconf configuration, rebuild the databases:

```bash
sudo dconf update
```

This updates system Dconf databases based on the configured profiles and source files.

### 🖆 System GNOME Shell Extension Directory

**Path:** `/usr/share/gnome-shell/extensions/`

Contains extensions installed system-wide.

Inspect:

```bash
find /usr/share/gnome-shell/extensions/ \
    -maxdepth 2 -type f
```

### 🖆 System GNOME Shell Resource Directory

**Path:** `/usr/share/gnome-shell/`

Contains GNOME Shell application resources.

Inspect:

```bash
ls -lah /usr/share/gnome-shell/
```

Avoid manually changing packaged resources because package updates may overwrite them.

# 🗁 GNOME Logs and Runtime Paths

### 🖆 User Journal

User-level logs are managed through the system journal.

Inspect current user logs:

```bash
journalctl --user
```

Show recent user logs:

```bash
journalctl --user -n 100
```

### 🖆 System Journal

System logs are managed by journald.

Inspect the current boot:

```bash
journalctl -b
```

Display error-level messages:

```bash
journalctl -b -p err
```

### 🖆 GNOME Shell Logs

Inspect GNOME Shell-related messages:

```bash
journalctl -b | grep -i gnome-shell
```

Follow matching messages:

```bash
journalctl -f | grep -i gnome-shell
```

### 🖆 User Runtime Directory

**Path:** `/run/user/USER_ID/`

Linux creates a runtime directory for each logged-in user.

Inspect:

```bash
echo "$XDG_RUNTIME_DIR"
```

Example:

```text
/run/user/1000
```

This directory may contain:

* Session sockets.
* Runtime communication endpoints.
* Temporary session-related files.
* D-Bus sockets.
* Wayland sockets.

Do not treat this directory as persistent configuration storage.

### 🖆 D-Bus Session Information

D-Bus is used for communication between desktop applications and services.

Inspect the session bus address:

```bash
echo "$DBUS_SESSION_BUS_ADDRESS"
```

Inspect user D-Bus services:

```bash
systemctl --user list-units --type=service
```

### 🖆 Wayland Runtime Socket

Under a Wayland session, the compositor socket is commonly located beneath:

```text
$XDG_RUNTIME_DIR/
```

Inspect:

```bash
find "$XDG_RUNTIME_DIR" -maxdepth 1 -type s
```

A common socket name is:

```text
wayland-0
```

The actual name can differ.

# 🗁 Application and Package Installation Paths

### 🖆 APT-Installed Application Files

**Common system paths:**

```text
/usr/bin/
/usr/lib/
/usr/share/
/etc/
```

APT-managed GNOME applications install files across these locations.

Identify a package's installed files:

```bash
dpkg -L PACKAGE_NAME
```

Example:

```bash
dpkg -L gnome-tweaks
```

### 🖆 Application Desktop Entry Files

System-wide desktop entries are commonly stored in:

```text
/usr/share/applications/
```

User-specific desktop entries are commonly stored in:

```text
~/.local/share/applications/
```

Inspect system desktop entries:

```bash
ls /usr/share/applications/
```

Inspect user desktop entries:

```bash
ls ~/.local/share/applications/
```

### 🖆 Application Icons

System-wide application icons are commonly stored beneath:

```text
/usr/share/icons/
```

Inspect:

```bash
find /usr/share/icons -maxdepth 2 -type d
```

### 🖆 Application Metadata

Application metadata and resources may be installed beneath:

```text
/usr/share/
```

Inspect package files:

```bash
dpkg -L PACKAGE_NAME
```

### 🖆 Flatpak Application Data

Flatpak applications commonly use:

```text
~/.var/app/
```

This directory contains application-specific user data and configuration.

Inspect:

```bash
ls -lah ~/.var/app/
```

Example:

```text
~/.var/app/
└── org.gnome.Calculator/
    ├── cache/
    ├── config/
    └── data/
```

System-wide Flatpak application data and installations may use different locations.

### 🖆 Snap Application Data

Snap applications commonly use user-specific data paths such as:

```text
~/snap/
```

Inspect:

```bash
ls -lah ~/snap/
```

System-level Snap files are managed separately by the Snap system.

# 🗁 GNOME Configuration Path Reference Table

### 🖆 User Configuration Paths

| Path | Purpose |
|---|---|
| `~/.config/` | User application configuration |
| `~/.config/dconf/user` | Dconf user database |
| `~/.config/gtk-3.0/` | GTK 3 configuration |
| `~/.config/gtk-4.0/` | GTK 4 configuration |
| `~/.config/fontconfig/` | User font configuration |
| `~/.local/share/` | User application data |
| `~/.local/share/gnome-shell/extensions/` | User GNOME Shell extensions |
| `~/.local/share/themes/` | User GTK themes |
| `~/.local/share/icons/` | User icons and cursors |
| `~/.local/share/fonts/` | User-installed fonts |
| `~/.local/share/applications/` | User desktop entries |
| `~/.local/state/` | User application state |
| `~/.cache/` | User cache data |
| `~/.themes/` | Traditional user theme directory |
| `~/.icons/` | Traditional user icon directory |
| `~/.fonts/` | Legacy user font directory |
| `~/.var/app/` | Flatpak user application data |
| `~/snap/` | Snap user application data |

### 🖆 System Configuration Paths

| Path | Purpose |
|---|---|
| `/etc/xdg/` | System XDG configuration |
| `/etc/dconf/` | System Dconf configuration |
| `/etc/dconf/profile/` | Dconf profile definitions |
| `/etc/dconf/db/` | System Dconf databases |
| `/etc/fonts/` | System font configuration |
| `/usr/share/gnome-shell/` | GNOME Shell resources |
| `/usr/share/gnome-shell/extensions/` | System GNOME Shell extensions |
| `/usr/share/themes/` | System GTK themes |
| `/usr/share/icons/` | System icon and cursor themes |
| `/usr/share/fonts/` | System-installed fonts |
| `/usr/share/backgrounds/` | Distribution wallpapers |
| `/usr/share/gnome-background-properties/` | Wallpaper collection metadata |
| `/usr/share/applications/` | System application desktop entries |
| `/usr/bin/` | Executable commands |
| `/usr/lib/` | Shared libraries and application files |

### 🖆 Important Dconf Paths

| Dconf Path | Purpose |
|---|---|
| `/org/gnome/` | General GNOME configuration |
| `/org/gnome/shell/` | GNOME Shell settings |
| `/org/gnome/desktop/` | Desktop preferences |
| `/org/gnome/desktop/interface/` | Interface preferences |
| `/org/gnome/desktop/background/` | Background preferences |
| `/org/gnome/desktop/screensaver/` | Screensaver and lock preferences |
| `/org/gnome/desktop/input-sources/` | Keyboard input sources |
| `/org/gnome/desktop/peripherals/` | Peripheral preferences |
| `/org/gnome/desktop/session/` | Session preferences |
| `/org/gnome/desktop/wm/` | Window manager preferences |
| `/org/gnome/shell/extensions/` | Extension-related settings |

The actual schemas and keys available under these paths depend on the installed GNOME version and extensions.

# 🗁 Practical Commands for Inspecting Configuration Paths

### 🖆 Find GNOME-Related Directories

```bash
find ~/.config ~/.local/share \
    -maxdepth 3 \
    -iname '*gnome*' \
    2>/dev/null
```

### 🖆 Find All User GNOME Extensions

```bash
find ~/.local/share/gnome-shell/extensions/ \
    -mindepth 1 \
    -maxdepth 1 \
    -type d \
    2>/dev/null
```

### 🖆 Find Installed User Themes

```bash
find ~/.themes ~/.local/share/themes \
    -mindepth 1 \
    -maxdepth 1 \
    -type d \
    2>/dev/null
```

### 🖆 Find Installed User Icons

```bash
find ~/.icons ~/.local/share/icons \
    -mindepth 1 \
    -maxdepth 1 \
    -type d \
    2>/dev/null
```

### 🖆 Find Installed User Fonts

```bash
find ~/.local/share/fonts ~/.fonts \
    -type f \
    2>/dev/null
```

### 🖆 Inspect GNOME Configuration Directory Sizes

```bash
du -sh ~/.config ~/.local/share ~/.cache 2>/dev/null
```

### 🖆 Inspect Dconf Configuration Paths

```bash
dconf list /org/gnome/
```

Inspect a specific path:

```bash
dconf list /org/gnome/desktop/
```

### 🖆 Locate a Specific Configuration File

Use `find` to search for a filename:

```bash
find ~/.config /etc/xdg \
    -name 'settings.ini' \
    2>/dev/null
```

### 🖆 Inspect File Ownership

```bash
ls -ld ~/.config ~/.local/share
```

Check ownership of an individual file:

```bash
stat ~/.config/dconf/user
```

# 🗁 Backup and Maintenance Recommendations

### 🖆 Prioritize Important Configuration

For a typical GNOME customization backup, prioritize:

1. Dconf configuration.
2. GNOME Shell extensions.
3. GTK themes.
4. Icon and cursor themes.
5. User-installed fonts.
6. Wallpapers.
7. Important application configuration.

### 🖆 Avoid Backing Up Temporary Runtime Data

The following locations generally do not need to be included in a desktop configuration backup:

* `~/.cache/`
* `$XDG_RUNTIME_DIR`
* Temporary application files.
* Re-creatable thumbnails.
* Temporary sockets and session files.

Some application-specific data stored in cache directories may be useful, but it should be evaluated separately.

### 🖆 Preserve File Permissions

When copying configuration and customization directories, preserve file metadata where appropriate.

For example:

```bash
cp -a ~/.local/share/gnome-shell/extensions \
    ~/gnome-backup/
```

Or create an archive:

```bash
tar -czf ~/gnome-extensions.tar.gz \
    -C ~/.local/share/gnome-shell extensions
```

### 🖆 Avoid Directly Editing Dconf Database Files

Do not manually modify:

```text
~/.config/dconf/user
```

Use supported commands:

```bash
dconf read PATH
```

```bash
dconf write PATH VALUE
```

```bash
dconf dump PATH
```

```bash
dconf load PATH
```

### 🖆 Understand System-Wide and User-Level Configuration

User-level configuration normally belongs to the current user.

System-wide configuration affects multiple users and is often managed by administrators.

For example:

| User-Level | System-Wide |
|---|---|
| `~/.local/share/themes/` | `/usr/share/themes/` |
| `~/.local/share/icons/` | `/usr/share/icons/` |
| `~/.local/share/fonts/` | `/usr/share/fonts/` |
| `~/.local/share/gnome-shell/extensions/` | `/usr/share/gnome-shell/extensions/` |
| `~/.config/` | `/etc/xdg/` |

Choose the correct location based on whether the customization should affect one user or the entire system.

# 🗁 Key Takeaways

* GNOME configuration is distributed across multiple user and system directories.
* `~/.config/` stores application configuration.
* `~/.local/share/` stores user application data.
* `~/.cache/` stores re-creatable cache data.
* `~/.local/state/` stores persistent application state.
* Dconf stores many GNOME desktop preferences.
* GNOME Shell extensions have separate user-level and system-wide installation locations.
* GTK themes, icons, cursors, and fonts have both user-level and system-wide directories.
* GTK 3 and GTK 4 applications may use different configuration files.
* Flatpak and Snap applications have application-specific data locations.
* `/etc/dconf/` is important for system-wide Dconf configuration.
* Use `find`, `ls`, `du`, `dconf`, and `gsettings` to inspect configuration.
* Use application-supported tools instead of editing binary configuration databases directly.

# 🗁 Further Reading

* [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [GNOME Shell Extensions Guide](https://gjs.guide/extensions/)
* [GTK Documentation](https://docs.gtk.org/)
* [Fontconfig Documentation](https://www.freedesktop.org/wiki/Software/fontconfig/)
* [Freedesktop.org Specifications](https://www.freedesktop.org/wiki/Specifications/)
