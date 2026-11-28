# GNOME Settings Not Applying

GNOME uses several configuration systems to manage desktop behavior, appearance, application preferences, extensions, and session settings.

Most GNOME settings are managed through GSettings, while dconf commonly acts as the configuration storage backend.

Sometimes a setting appears to change successfully but does not affect the desktop. In other cases, a setting reverts after logging out, restarting the computer, or updating GNOME.

Common symptoms include:

* Changes made through GNOME Settings are not applied.
* `gsettings set` succeeds, but the desktop does not change.
* Settings revert after restarting the session.
* GNOME Tweaks changes do not take effect.
* Theme or icon selections are ignored.
* Dock configuration does not update.
* Custom keyboard shortcuts stop working.
* Settings appear different between terminal sessions.
* Some settings are read-only.
* A configuration change affects one user but not another.

This document explains how to diagnose GNOME configuration problems and restore normal settings behavior.

### 🖆 Understanding GNOME Configuration Components

GNOME configuration involves several related components.

| Component | Responsibility |
|---|---|
| GSettings | Provides an API for reading and changing application settings |
| dconf | Common configuration storage backend |
| GSettings schemas | Define available settings, types, and default values |
| dconf database | Stores configuration values |
| GNOME Shell | Uses settings to control desktop behavior |
| GNOME applications | Read their own application and interface settings |
| dconf profiles | Determine which configuration databases are used |
| dconf locks | Prevent users from modifying selected settings |

A simplified relationship:

```mermaid
flowchart TD
    A[User or Application] --> B[GSettings API]
    B --> C[GSettings Schema]
    B --> D[dconf Backend]
    D --> E[User Configuration Database]
    D --> F[System Configuration Database]
    E --> G[GNOME Shell and Applications]
    F --> G
    G --> H[Desktop Behavior]
```

GSettings is the configuration interface, while dconf is a commonly used backend. Not every GSettings backend uses dconf, so the distinction matters when troubleshooting.

### 🖆 Understanding GSettings

GSettings provides a standardized interface for application configuration.

It allows users and applications to:

* Read configuration values.
* Change configuration values.
* Reset individual settings.
* Inspect available schemas.
* Subscribe to configuration changes.

Example:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Change a setting:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

Reset the setting:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

### 🖆 Understanding dconf

dconf is commonly used to store GNOME configuration values.

User configuration is normally stored in:

```text
~/.config/dconf/user
```

The file is a binary database. It should be managed through dconf tools rather than edited directly.

Inspect configuration:

```bash
dconf dump /org/gnome/desktop/interface/
```

Read an individual value:

```bash
dconf read /org/gnome/desktop/interface/gtk-theme
```

Write a value:

```bash
dconf write /org/gnome/desktop/interface/gtk-theme "'Adwaita'"
```

Reset a value:

```bash
dconf reset /org/gnome/desktop/interface/gtk-theme
```

For normal GNOME application settings, prefer GSettings when a corresponding schema and key are available.

# 🗁 Initial Diagnosis

### 🖆 Identify the Current Desktop Session

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Inspect the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Inspect the current session:

```bash
loginctl show-session "$XDG_SESSION_ID" -p Type -p Desktop -p State
```

These commands help establish which desktop session is currently active.

### 🖆 Check the GNOME Shell Version

Run:

```bash
gnome-shell --version
```

Also inspect the installed GNOME components:

```bash
dpkg -l | grep -E 'gnome-shell|gnome-settings-daemon|dconf|gsettings'
```

Version differences matter because schemas and available settings can change between GNOME releases.

### 🖆 Check Whether GSettings Is Available

Run:

```bash
command -v gsettings
```

Check its version:

```bash
gsettings --version
```

If the command is unavailable, inspect the relevant GLib installation:

```bash
dpkg -l | grep libglib2.0
```

On Ubuntu, GSettings is provided by GLib libraries.

### 🖆 Check Whether dconf Is Available

Run:

```bash
command -v dconf
```

Check the installed package:

```bash
dpkg -l | grep dconf
```

If the command-line tools are missing, install the package:

```bash
sudo apt update
sudo apt install dconf-cli
```

### 🖆 Check Whether the User Configuration Directory Exists

Run:

```bash
ls -ld ~/.config
```

Inspect the dconf directory:

```bash
ls -ld ~/.config/dconf
```

Check ownership:

```bash
stat ~/.config/dconf
```

The configuration files should normally be owned by the user running the desktop session.

# 🗁 Troubleshooting GSettings Problems

### 🖆 Problem: GSettings Command Is Not Found

If the terminal displays:

```text
gsettings: command not found
```

Check whether the required GLib tools are installed.

On Ubuntu:

```bash
sudo apt update
sudo apt install libglib2.0-bin
```

Verify:

```bash
gsettings --version
```

### 🖆 Problem: GSettings Schema Is Not Installed

A common error is:

```text
No such schema 'org.example.application'
```

Possible causes include:

* The application is not installed.
* Its schema package is missing.
* The schema name is incorrect.
* The schema installation directory is not being searched.
* The schema cache has not been compiled.

List available schemas:

```bash
gsettings list-schemas
```

Search for a schema:

```bash
gsettings list-schemas | grep -i gnome
```

Inspect application packages:

```bash
dpkg -l | grep APPLICATION_NAME
```

Replace `APPLICATION_NAME` with the relevant package or application name.

If the application is missing, install it through the appropriate package manager.

### 🖆 Problem: GSettings Key Does Not Exist

Example error:

```text
No such key 'example-key'
```

Possible causes include:

* Incorrect key name.
* Key removed in a newer GNOME version.
* Wrong schema selected.
* Extension not installed.
* Extension version does not provide the expected key.

Inspect available keys:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read all values:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Inspect the schema definition:

```bash
gsettings describe org.gnome.desktop.interface gtk-theme
```

Use the exact schema and key names supported by the installed system.

### 🖆 Problem: GSettings Value Has an Incorrect Type

GSettings validates values against the schema.

For example, a boolean setting accepts:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

A string setting requires a string:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

A string-array setting requires an array:

```bash
gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"
```

Inspect the key's expected type:

```bash
gsettings range org.gnome.desktop.interface enable-animations
```

Inspect its description:

```bash
gsettings describe org.gnome.desktop.interface enable-animations
```

Always use a value that matches the schema's expected type and allowed range.

### 🖆 Problem: GSettings Changes Do Not Affect the Desktop

A successful `gsettings set` operation does not guarantee that the visible desktop component will immediately reflect the change.

Possible causes include:

* The application does not monitor the setting dynamically.
* The setting requires an application restart.
* GNOME Shell needs to reload the relevant component.
* Another extension overrides the behavior.
* The selected theme or resource is unavailable.
* The setting belongs to a different GNOME component.

Check the current value:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Monitor changes:

```bash
gsettings monitor org.gnome.desktop.interface
```

In another terminal, change the setting:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

The monitor command should report the configuration change.

If the value changes but the interface does not, investigate the component that consumes the setting.

### 🖆 Problem: GSettings Setting Is Read-Only

A setting may be controlled by a system administrator or locked through dconf policy.

Check whether the key is writable:

```bash
gsettings writable org.gnome.desktop.interface gtk-theme
```

Possible results:

```text
true
```

or:

```text
false
```

If the result is `false`, inspect system dconf policies and configuration.

Do not attempt to bypass organization-managed restrictions by modifying unrelated user settings.

# 🗁 Troubleshooting dconf Problems

### 🖆 Problem: dconf Command Is Not Found

Install the dconf command-line tools:

```bash
sudo apt update
sudo apt install dconf-cli
```

Verify:

```bash
dconf --version
```

### 🖆 Problem: dconf Cannot Access the User Database

Possible causes include:

* Incorrect file ownership.
* Missing configuration directories.
* Invalid dconf profile.
* Broken user session environment.
* Database corruption.
* Missing session D-Bus connection.

Inspect the directory:

```bash
ls -la ~/.config/dconf/
```

Check the database file:

```bash
stat ~/.config/dconf/user
```

Check the current user's identity:

```bash
id
```

The dconf database should normally be accessible to the user who owns the desktop session.

### 🖆 Problem: dconf Changes Are Not Persisted

First, verify whether the change is visible through GSettings.

For example:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

Read the value again:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Inspect the corresponding dconf value:

```bash
dconf read /org/gnome/desktop/interface/gtk-theme
```

If the value is not retained, investigate:

* dconf database access.
* User configuration ownership.
* dconf profile selection.
* System-level locks.
* Session D-Bus availability.

### 🖆 Problem: dconf Database Has Incorrect Ownership

Inspect ownership:

```bash
stat ~/.config/dconf/user
```

Inspect the configuration directory:

```bash
stat ~/.config/dconf
```

If ownership is incorrect, repair only the affected user's configuration directory.

For example:

```bash
sudo chown -R "$USER":"$(id -gn)" ~/.config/dconf
```

This command assumes the current account owns the desktop session and the affected files belong to that account.

Avoid running GNOME configuration commands with `sudo`. Doing so can create root-owned files or modify the wrong user's configuration.

### 🖆 Problem: dconf Database May Be Corrupted

Before attempting recovery, create a backup:

```bash
mkdir -p ~/gnome-config-backups
dconf dump / > ~/gnome-config-backups/dconf-full-backup.ini
```

If `dconf dump` reports errors, investigate the database and session logs before replacing it.

A database backup is preferable to immediately deleting the existing file.

If the database is confirmed to be unusable, recovery can involve moving the database aside and allowing dconf to create a new one after logging out.

For example, from a separate recovery session:

```bash
mv ~/.config/dconf/user ~/.config/dconf/user.corrupt
```

Then log in again.

This creates a fresh user configuration database, but existing desktop preferences stored in the old database will no longer be active. Restore only verified settings from the backup.

# 🗁 Understanding dconf Profiles and System Defaults

### 🖆 What Is a dconf Profile?

A dconf profile defines the databases used by dconf.

The default profile commonly includes:

```text
user-db:user
system-db:local
```

The user database stores personal configuration.

The system database can provide administrator-managed defaults and policies.

Inspect the active profile:

```bash
cat /etc/dconf/profile/user
```

If the file does not exist, dconf may use its built-in default profile behavior.

### 🖆 Understanding System dconf Databases

System-wide dconf configuration is commonly managed through:

```text
/etc/dconf/
```

A typical structure is:

```text
/etc/dconf/
├── db/
│   └── local
└── profile/
    └── user
```

The `local` database may contain system defaults and locks.

System configuration can affect multiple user accounts.

### 🖆 Problem: System Defaults Override User Settings

A system administrator can provide default values through dconf databases.

A user may be able to change a setting temporarily or may be prevented from changing it, depending on how the policy is configured.

Inspect the system configuration:

```bash
find /etc/dconf -maxdepth 3 -type f -print
```

Inspect the profile:

```bash
cat /etc/dconf/profile/user
```

Inspect available lock files:

```bash
find /etc/dconf/db -type f -name '*locks*' -print
```

Check the setting's writability:

```bash
gsettings writable org.gnome.desktop.interface gtk-theme
```

### 🖆 Problem: A dconf Lock Prevents Changes

System administrators can lock settings using dconf lock files.

A lock file may contain paths such as:

```text
/org/gnome/desktop/interface/gtk-theme
```

Inspect system lock definitions:

```bash
find /etc/dconf/db -type f -name '*locks*' -exec cat {} \;
```

If the computer is personally administered, review the relevant policy configuration and remove only the unintended lock.

After modifying system dconf configuration, update its databases:

```bash
sudo dconf update
```

Log out and back in so the desktop session uses the updated configuration.

On managed computers, system policy changes should be performed by the administrator responsible for the device.

# 🗁 Troubleshooting Settings That Revert After Restart

### 🖆 Problem: Settings Work Until Logout

Possible causes include:

* Changes were made in a temporary session.
* Configuration database problems.
* Different user accounts or environments.
* Startup scripts overriding values.
* System policy enforcing defaults.
* Applications restoring their own configuration.

First, verify the active user:

```bash
whoami
```

Inspect the home directory:

```bash
echo "$HOME"
```

Check the setting:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Then log out and back in and check it again.

If the value changes, investigate session startup configuration and system policy.

### 🖆 Problem: Startup Scripts Override GNOME Settings

Applications or user scripts may apply configuration values during login.

Inspect common user startup locations:

```bash
ls -la ~/.config/autostart/
```

Inspect shell startup files:

```bash
ls -la ~/.*profile ~/.*rc 2>/dev/null
```

Search for GSettings commands:

```bash
grep -Rni 'gsettings set\|dconf write' \
  ~/.config/autostart \
  ~/.profile \
  ~/.bashrc \
  ~/.config 2>/dev/null
```

Review matching files before changing them.

Also inspect system-managed startup applications and services if the setting continues to revert.

### 🖆 Problem: Settings Differ Between Users

GNOME user preferences are generally stored separately for each account.

Check the active user:

```bash
id
```

Inspect the home directory:

```bash
echo "$HOME"
```

Compare the setting under each account:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Do not assume that changing one user's dconf database changes another user's preferences.

# 🗁 Troubleshooting GNOME Appearance Settings

### 🖆 Problem: GTK Theme Does Not Apply

Inspect the current theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

List installed system themes:

```bash
ls /usr/share/themes/
```

List user-installed themes:

```bash
ls ~/.themes/ ~/.local/share/themes/ 2>/dev/null
```

Set an installed GTK theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

If the setting changes but applications retain their previous appearance:

* Restart the affected application.
* Check whether the application uses GTK 3 or GTK 4.
* Check whether the application uses Libadwaita.
* Verify that the selected theme supports the application's toolkit.
* Check for application-specific appearance preferences.

### 🖆 Problem: Icon Theme Does Not Apply

Inspect the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

List installed icon themes:

```bash
ls /usr/share/icons/
```

List user-installed icon themes:

```bash
ls ~/.icons/ ~/.local/share/icons/ 2>/dev/null
```

Set an installed icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwaita'
```

If some icons remain unchanged, the application may use bundled icons, symbolic icons, or icon names not provided by the selected theme.

### 🖆 Problem: Cursor Theme Does Not Apply

Inspect the cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Inspect cursor size:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

Set an installed cursor theme:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

Set a cursor size:

```bash
gsettings set org.gnome.desktop.interface cursor-size 24
```

Some applications and display sessions may require a restart or a new login before cursor changes are fully reflected.

### 🖆 Problem: Dark Mode Does Not Apply

Inspect the preferred color scheme:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Set the dark preference:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Set the light preference:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

Applications must support the relevant color-scheme preference to respond to it.

Some applications provide independent appearance settings.

# 🗁 Troubleshooting GNOME Shell and Extension Settings

### 🖆 Problem: Extension Settings Do Not Apply

GNOME extensions often provide their own GSettings schemas.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect an extension:

```bash
gnome-extensions info EXTENSION_UUID
```

List schemas related to an extension:

```bash
gsettings list-schemas | grep -i EXTENSION_NAME
```

Replace the placeholder with a relevant extension name.

If the extension is disabled, its settings may still exist, but its behavior will not be active.

Enable it when appropriate:

```bash
gnome-extensions enable EXTENSION_UUID
```

### 🖆 Problem: Extension Schema Is Missing

Possible causes include:

* Extension installation is incomplete.
* The extension was removed.
* Its schema directory is missing.
* Its schema cache is outdated.
* The extension version is incompatible with GNOME.

Inspect the extension directory:

```bash
ls ~/.local/share/gnome-shell/extensions/
```

Inspect the extension's metadata and schema directory:

```bash
find ~/.local/share/gnome-shell/extensions/EXTENSION_UUID -maxdepth 3 -type f
```

System-wide extensions may be installed under:

```text
/usr/share/gnome-shell/extensions/
```

If the extension includes a GSettings schema, inspect its schema XML and installation instructions.

### 🖆 Problem: GNOME Shell Does Not Reflect Extension Changes

Some extensions require a Shell reload or a complete session restart.

On X11, GNOME Shell can be restarted with:

1. Press `Alt + F2`.
2. Enter `r`.
3. Press Enter.

On Wayland, log out and back in to reload GNOME Shell.

Inspect extension-related errors:

```bash
journalctl -b | grep -iE 'gnome-shell|extension|gsettings|schema'
```

# 🗁 Understanding GSettings Schema Compilation

### 🖆 What Is a GSettings Schema?

A schema defines configuration keys and their properties.

A schema can specify:

* Schema identifier.
* Key names.
* Data types.
* Default values.
* Descriptions.
* Allowed ranges.
* Enumerated values.

For example, a schema may define a boolean key:

```xml
<key name="enable-animations" type="b">
  <default>true</default>
  <summary>Enable animations</summary>
  <description>Controls desktop animations.</description>
</key>
```

The type `b` represents a boolean value.

### 🖆 Where Are Schemas Installed?

System schemas are commonly installed under:

```text
/usr/share/glib-2.0/schemas/
```

Inspect available schema files:

```bash
ls /usr/share/glib-2.0/schemas/
```

Search for a particular schema:

```bash
grep -Rni 'org.gnome.desktop.interface' /usr/share/glib-2.0/schemas/
```

### 🖆 Problem: Schema Cache Is Outdated

GSettings uses a compiled schema database.

The compiled cache is commonly located at:

```text
/usr/share/glib-2.0/schemas/gschemas.compiled
```

If a package installs or removes schema XML files but the cache is not updated, the schema may not be available.

Recompile system schemas:

```bash
sudo glib-compile-schemas /usr/share/glib-2.0/schemas/
```

For a user-installed extension schema, use its own schema directory.

For example:

```bash
glib-compile-schemas ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/schemas/
```

Run the command only when the directory contains schema XML files and compilation is required by the extension's installation method.

Do not recompile unrelated schema directories unnecessarily.

# 🗁 Troubleshooting Session D-Bus Problems

### 🖆 Understanding Session D-Bus

GNOME applications use D-Bus for communication between desktop components and background services.

Session D-Bus provides a communication channel for processes belonging to a desktop user session.

Configuration services and desktop applications may rely on a working session bus.

### 🖆 Problem: Settings Commands Behave Differently in Different Environments

A terminal opened inside GNOME normally inherits the session environment.

A terminal launched through SSH, a recovery console, or a root shell may not have the same environment.

Inspect:

```bash
echo "$DBUS_SESSION_BUS_ADDRESS"
```

Inspect the session bus:

```bash
busctl --user status
```

If the user session bus is unavailable, investigate the session and user service manager rather than manually assigning an arbitrary D-Bus address.

### 🖆 Problem: dconf or GSettings Fails in a Script

A script executed outside the graphical session may not have access to the expected user environment.

Check:

```bash
whoami
echo "$HOME"
echo "$DBUS_SESSION_BUS_ADDRESS"
echo "$XDG_RUNTIME_DIR"
```

Run user configuration commands as the intended desktop user.

Avoid using `sudo gsettings` to modify a user's desktop configuration.

For administrative automation, use the correct user session or an appropriate user-level systemd service.

# 🗁 Inspecting GNOME Configuration Logs

### 🖆 Inspect GNOME Shell Logs

Run:

```bash
journalctl -b | grep -iE 'gnome-shell|gsettings|dconf'
```

### 🖆 Inspect dconf-Related Errors

Run:

```bash
journalctl -b | grep -i dconf
```

### 🖆 Inspect User Session Services

Run:

```bash
systemctl --user --failed
```

Inspect the user manager:

```bash
systemctl --user status
```

### 🖆 Inspect Recent Session Messages

Run:

```bash
journalctl --user -b -n 200
```

Look for:

* Permission errors.
* Missing schema messages.
* D-Bus connection failures.
* Configuration database errors.
* Application startup failures.
* Repeated service crashes.

# 🗁 Safe GNOME Settings Recovery

### 🖆 Step 1: Identify the Affected Setting

Determine:

* Which application owns the setting?
* Which schema contains it?
* Which key controls it?
* Is the setting writable?
* Does the setting affect GNOME Shell or an individual application?

### 🖆 Step 2: Record the Current Value

Example:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Record the result before changing anything.

### 🖆 Step 3: Check the Setting's Default and Type

Run:

```bash
gsettings range org.gnome.desktop.interface gtk-theme
```

Inspect its description:

```bash
gsettings describe org.gnome.desktop.interface gtk-theme
```

### 🖆 Step 4: Check Whether the Setting Is Writable

Run:

```bash
gsettings writable org.gnome.desktop.interface gtk-theme
```

If it is not writable, inspect system policies and dconf locks.

### 🖆 Step 5: Back Up Relevant Configuration

Back up the affected configuration path:

```bash
mkdir -p ~/gnome-config-backups

dconf dump /org/gnome/desktop/interface/ \
  > ~/gnome-config-backups/interface-settings.ini
```

### 🖆 Step 6: Change or Reset the Individual Setting

Change the value:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

Or reset it:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

### 🖆 Step 7: Verify the Result

Read the value again:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Observe whether the application or desktop component reflects the change.

### 🖆 Step 8: Reload the Affected Component

Restart the affected application if necessary.

If the change affects GNOME Shell, log out and back in when a session restart is required.

### 🖆 Step 9: Restore Configuration if Necessary

If a change causes problems, restore the backup:

```bash
dconf load /org/gnome/desktop/interface/ \
  < ~/gnome-config-backups/interface-settings.ini
```

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Available GNOME Schemas

Run:

```bash
gsettings list-schemas
```

Find:

```text
org.gnome.desktop.interface
org.gnome.desktop.wm.preferences
org.gnome.mutter
```

Record which schemas are available on your system.

### 🖆 Exercise: Inspect GNOME Interface Settings

Run:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Identify:

* GTK theme.
* Icon theme.
* Cursor theme.
* Cursor size.
* Text scaling factor.
* Animation preference.
* Color scheme.

### 🖆 Exercise: Change and Reset a Setting

Read the current animation setting:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Disable animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Verify the value:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

### 🖆 Exercise: Monitor Configuration Changes

Open one terminal and run:

```bash
gsettings monitor org.gnome.desktop.interface
```

Open another terminal and change a setting:

```bash
gsettings set org.gnome.desktop.interface cursor-size 32
```

Observe the reported change.

Restore the original cursor size after the test.

### 🖆 Exercise: Inspect dconf Configuration

Run:

```bash
dconf dump /org/gnome/desktop/interface/
```

Read the GTK theme directly:

```bash
dconf read /org/gnome/desktop/interface/gtk-theme
```

Compare the results with GSettings.

### 🖆 Exercise: Back Up and Restore Configuration

Create a backup:

```bash
mkdir -p ~/gnome-config-backups

dconf dump /org/gnome/desktop/interface/ \
  > ~/gnome-config-backups/interface-settings.ini
```

Change a setting:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Restore the backup:

```bash
dconf load /org/gnome/desktop/interface/ \
  < ~/gnome-config-backups/interface-settings.ini
```

Verify that the original values are restored.

### 🖆 Exercise: Diagnose a Read-Only Setting

Check writability:

```bash
gsettings writable org.gnome.desktop.interface gtk-theme
```

If the setting is read-only:

1. Inspect the active dconf profile.
2. Inspect system dconf databases.
3. Inspect lock files.
4. Identify whether an administrator policy controls the setting.
5. Document the cause.

Do not remove system policies on a managed computer.

### 🖆 Exercise: Investigate a Setting That Reverts

Choose a harmless setting and change it.

Log out and back in.

Compare the value before and after login:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

Inspect startup scripts and system policies if the value unexpectedly reverts.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is GSettings?
2. What is dconf?
3. How are GSettings and dconf related?
4. Where is the user dconf database normally stored?
5. What is a GSettings schema?
6. How can you list available schemas?
7. How can you inspect all keys in a schema?
8. How can you check whether a setting is writable?
9. What does a read-only setting usually indicate?
10. What is a dconf profile?
11. What is the purpose of a dconf lock?
12. Why can a setting change successfully without changing the visible desktop?
13. How can you monitor GSettings changes?
14. Where are system GSettings schema files commonly installed?
15. What is `gschemas.compiled`?
16. Why should `sudo gsettings` generally be avoided for personal desktop settings?
17. How can you back up a GNOME configuration path?
18. How can you restore a dconf backup?
19. Why might settings revert after login?
20. What should you inspect if settings behave differently in an SSH session?

### 🖆 Answers

1. GSettings is an API for reading and modifying application configuration.
2. dconf is a configuration storage and retrieval system commonly used by GNOME.
3. GSettings provides the configuration interface, while dconf is a commonly used storage backend.
4. `~/.config/dconf/user`.
5. A schema defines setting names, types, defaults, descriptions, and constraints.
6. `gsettings list-schemas`.
7. `gsettings list-keys SCHEMA_NAME`.
8. `gsettings writable SCHEMA_NAME KEY_NAME`.
9. A system policy, dconf lock, or backend restriction may prevent modification.
10. A dconf profile defines which databases are used.
11. It prevents users from changing specified configuration paths.
12. The consuming application may need a restart, or another component may override the behavior.
13. `gsettings monitor SCHEMA_NAME`.
14. `/usr/share/glib-2.0/schemas/`.
15. It is the compiled schema cache used by GSettings.
16. It may modify the wrong user's configuration or create incorrect file ownership.
17. Use `dconf dump /PATH/`.
18. Use `dconf load /PATH/` with the backup file.
19. Startup scripts, system policies, temporary sessions, or database problems may overwrite or discard changes.
20. Check the user identity, home directory, session D-Bus environment, and user service manager.

# 🗁 Key Takeaways

* GSettings is the main configuration API used by GNOME applications.
* dconf is a common backend for storing GNOME configuration.
* GSettings schemas define keys, types, defaults, and descriptions.
* `gsettings` is generally preferable for changing individual settings.
* `dconf dump` and `dconf load` are useful for configuration backups and restoration.
* A successful configuration write does not guarantee that a desktop component immediately reflects the change.
* Read-only settings may be controlled by system policies or dconf locks.
* User and system configuration databases have different responsibilities.
* GSettings schema compilation problems can cause missing-schema errors.
* D-Bus and user-session environment problems can affect configuration commands.
* Avoid running personal desktop configuration commands through `sudo`.
* Back up configuration before performing broad recovery operations.
* Prefer targeted resets instead of deleting the entire GNOME configuration database.

# 🗁 Further Reading

* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [dconf Project](https://gitlab.gnome.org/GNOME/dconf)
* [dconf Documentation](https://wiki.gnome.org/Projects/dconf)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GNOME Shell Extensions Guide](https://gjs.guide/extensions/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
