# Introduction to dconf

dconf is a low-level configuration storage system used by GNOME and other Linux desktop applications.

It stores desktop and application preferences in a database and provides tools for inspecting, modifying, exporting, and resetting configuration values.

On Ubuntu GNOME, dconf commonly acts as the storage backend for GSettings.

Understanding dconf is useful when customizing Ubuntu, troubleshooting desktop configuration, managing GNOME preferences, and automating desktop settings.

# 🗁 What Is dconf?

dconf is a configuration database system designed for storing application and desktop environment preferences.

It provides:

* Configuration storage.
* Fast access to settings.
* Configuration change notifications.
* Database export and import.
* Command-line configuration management.
* Integration with GSettings.

Unlike GSettings, which provides a schema-based configuration API, dconf works closer to the underlying configuration database.

# 🗁 Understand the Relationship Between GSettings and dconf

GSettings and dconf have different responsibilities.

**GSettings**

GSettings provides applications with a structured interface for accessing configuration values.

It uses schemas to define:

* Setting names.
* Data types.
* Default values.
* Descriptions.
* Allowed values and constraints.

**dconf**

dconf provides the underlying configuration storage mechanism commonly used by GSettings.

It stores configuration values in a database and provides low-level tools for managing them.

The relationship can be represented as:

```text
GNOME Applications
        |
        v
    GSettings API
        |
        v
    GSettings Backend
        |
        v
       dconf
        |
        v
 Configuration Database
```

Applications generally use GSettings rather than accessing the dconf database directly.

# 🗁 Understand the dconf Database

dconf stores configuration data in a binary database.

For a typical GNOME user session, the database is located at:

```text
~/.config/dconf/user
```

This database contains configuration values for the current user.

It is not a normal text configuration file.

You should use supported tools such as `dconf`, `gsettings`, or `dconf-editor` instead of manually editing the database.

Inspect the database file:

```bash
ls -lh ~/.config/dconf/user
```

Check its file type:

```bash
file ~/.config/dconf/user
```

The database is managed by the dconf system and should not be modified with ordinary text editors.

# 🗁 Check Whether dconf Is Installed

Ubuntu GNOME normally includes dconf-related components.

Check whether the command-line utility is available:

```bash
command -v dconf
```

Check its version:

```bash
dconf --version
```

Display command help:

```bash
dconf --help
```

If the command-line utility is missing, install it:

```bash
sudo apt update
sudo apt install dconf-cli
```

For the graphical configuration editor, install:

```bash
sudo apt install dconf-editor
```

# 🗁 Understand Common dconf Commands

The `dconf` utility provides several commands for accessing configuration data.

| Command | Purpose |
|---|---|
| `read` | Read a configuration value |
| `write` | Write a configuration value |
| `reset` | Reset a configuration value |
| `reset -f` | Reset a configuration path recursively |
| `list` | List entries under a configuration path |
| `dump` | Export configuration data |
| `load` | Import configuration data |
| `watch` | Monitor configuration changes |
| `update` | Update the configuration database from pending changes |

Display available commands:

```bash
dconf help
```

Get help for an individual command:

```bash
dconf help write
```

# 🗁 Understand dconf Paths

dconf organizes configuration values using hierarchical paths.

Paths normally begin and end with `/`.

For example:

```text
/org/gnome/desktop/interface/
```

This path contains desktop interface configuration values.

Another example:

```text
/org/gnome/desktop/wm/preferences/
```

This path contains window manager preferences.

A specific key can be represented as:

```text
/org/gnome/desktop/interface/clock-format
```

The general structure is:

```text
/org/gnome/SCHEMA_NAME/KEY/
```

Actual paths depend on the schema and its settings.

# 🗁 Read a Configuration Value

Use the `read` command to retrieve a value.

Syntax:

```bash
dconf read PATH
```

Example:

```bash
dconf read /org/gnome/desktop/interface/clock-format
```

Possible output:

```text
'24h'
```

Read the desktop animation setting:

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

Possible output:

```text
true
```

An empty result can indicate that no user value is stored at that path.

In that case, the effective value may come from the GSettings schema default or another configuration source.

# 🗁 Write a Configuration Value

Use the `write` command to store a value.

Syntax:

```bash
dconf write PATH VALUE
```

Example: Change the clock format.

```bash
dconf write /org/gnome/desktop/interface/clock-format "'12h'"
```

Example: Disable desktop animations.

```bash
dconf write /org/gnome/desktop/interface/enable-animations false
```

Example: Enable battery percentage display.

```bash
dconf write /org/gnome/desktop/interface/show-battery-percentage true
```

Values must use valid GVariant syntax.

For string values, quotation marks must be included inside the shell argument.

For example:

```bash
dconf write /org/gnome/desktop/interface/clock-format "'12h'"
```

The outer quotation marks are interpreted by the shell, while the inner quotation marks identify a GVariant string.

For schema-aware changes, prefer `gsettings set` because it validates values against the corresponding schema.

# 🗁 Reset a Configuration Value

Use `reset` to remove a stored user value.

Syntax:

```bash
dconf reset PATH
```

Example:

```bash
dconf reset /org/gnome/desktop/interface/clock-format
```

Reset the animation setting:

```bash
dconf reset /org/gnome/desktop/interface/enable-animations
```

Resetting a dconf value does not necessarily mean that the effective setting becomes empty.

When the user value is removed, the setting may fall back to its schema default or another applicable configuration source.

# 🗁 Reset an Entire Configuration Path

The `-f` option allows you to reset all user values below a specified path.

Syntax:

```bash
dconf reset -f PATH
```

Example: Reset GNOME desktop interface settings.

```bash
dconf reset -f /org/gnome/desktop/interface/
```

Example: Reset GNOME window manager preferences.

```bash
dconf reset -f /org/gnome/desktop/wm/preferences/
```

Example: Reset GNOME Shell settings.

```bash
dconf reset -f /org/gnome/shell/
```

These commands can remove multiple customizations.

Export important settings before performing a recursive reset.

# 🗁 List Configuration Entries

Use `list` to display entries under a dconf path.

Syntax:

```bash
dconf list PATH
```

Example:

```bash
dconf list /org/gnome/desktop/interface/
```

The output may contain keys and child directories.

List window manager preferences:

```bash
dconf list /org/gnome/desktop/wm/preferences/
```

List GNOME Shell configuration entries:

```bash
dconf list /org/gnome/shell/
```

A listed key can be inspected using `dconf read`.

# 🗁 Export Configuration with dconf Dump

The `dump` command exports configuration values below a specified path.

Syntax:

```bash
dconf dump PATH
```

Example:

```bash
dconf dump /org/gnome/desktop/interface/
```

The output uses a key-file-style format.

Example:

```ini
[org/gnome/desktop/interface]
clock-format='12h'
enable-animations=false
show-battery-percentage=true
```

Export GNOME desktop interface settings to a file:

```bash
dconf dump /org/gnome/desktop/interface/ > interface-settings.ini
```

Export all user configuration:

```bash
dconf dump / > dconf-backup.ini
```

A full export may contain personal desktop preferences and application configuration values.

Store backups securely.

# 🗁 Import Configuration with dconf Load

The `load` command imports configuration values from a file or standard input.

Syntax:

```bash
dconf load PATH < FILE
```

Example:

```bash
dconf load /org/gnome/desktop/interface/ < interface-settings.ini
```

Import a complete configuration backup:

```bash
dconf load / < dconf-backup.ini
```

The imported values are written under the specified path.

Importing configuration can overwrite existing user values at matching paths.

Use a backup and review the configuration file before importing it.

# 🗁 Back Up dconf Configuration

A backup allows you to restore desktop settings after accidental changes or system reconfiguration.

Create a backup directory:

```bash
mkdir -p ~/dconf-backups
```

Export GNOME interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ \
  > ~/dconf-backups/interface-settings.ini
```

Export window manager preferences:

```bash
dconf dump /org/gnome/desktop/wm/preferences/ \
  > ~/dconf-backups/window-manager-settings.ini
```

Export GNOME Shell settings:

```bash
dconf dump /org/gnome/shell/ \
  > ~/dconf-backups/gnome-shell-settings.ini
```

Export all user settings:

```bash
dconf dump / > ~/dconf-backups/full-dconf-backup.ini
```

List the generated backups:

```bash
ls -lh ~/dconf-backups/
```

# 🗁 Restore dconf Configuration

Restore the GNOME interface configuration:

```bash
dconf load /org/gnome/desktop/interface/ \
  < ~/dconf-backups/interface-settings.ini
```

Restore window manager preferences:

```bash
dconf load /org/gnome/desktop/wm/preferences/ \
  < ~/dconf-backups/window-manager-settings.ini
```

Restore GNOME Shell settings:

```bash
dconf load /org/gnome/shell/ \
  < ~/dconf-backups/gnome-shell-settings.ini
```

Restore the complete backup:

```bash
dconf load / < ~/dconf-backups/full-dconf-backup.ini
```

A full restore can replace many existing user preferences. Review the backup before importing it.

# 🗁 Monitor Configuration Changes

The `watch` command monitors changes below a specified dconf path.

Syntax:

```bash
dconf watch PATH
```

Example:

```bash
dconf watch /org/gnome/desktop/interface/
```

Open another terminal and change a setting:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

The monitoring terminal can display the affected configuration path and new value.

Stop monitoring:

```text
Ctrl + C
```

This is useful for discovering which dconf paths are affected when changing settings through GNOME Settings or another application.

# 🗁 Understand dconf and GSettings Together

Both tools can access the same underlying configuration values.

For example, read the clock format using GSettings:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Read the corresponding dconf value:

```bash
dconf read /org/gnome/desktop/interface/clock-format
```

Change it using GSettings:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

Read it again using dconf:

```bash
dconf read /org/gnome/desktop/interface/clock-format
```

This demonstrates how GSettings and dconf interact.

Prefer GSettings for normal application configuration because it provides schema-aware validation and clearer setting identifiers.

Use dconf when you need low-level inspection, bulk export, import, or database-oriented configuration management.

# 🗁 Understand dconf Editor

dconf Editor is a graphical utility for browsing and modifying dconf settings.

It provides a visual interface for:

* Navigating configuration paths.
* Inspecting stored values.
* Viewing setting descriptions when available.
* Changing configuration values.
* Restoring individual settings.

Install it:

```bash
sudo apt update
sudo apt install dconf-editor
```

Launch it:

```bash
dconf-editor
```

You can also find it in the Ubuntu application grid.

Example configuration path:

```text
/org/gnome/desktop/interface/
```

Use the editor carefully because changing low-level settings can affect desktop behavior.

# 🗁 Understand dconf User and System Configuration

dconf supports multiple configuration sources.

The user database normally stores personal preferences:

```text
~/.config/dconf/user
```

System administrators can also provide system-wide defaults and mandatory settings.

System-wide dconf configuration commonly uses:

```text
/etc/dconf/
```

Important directories include:

```text
/etc/dconf/profile/
/etc/dconf/db/
```

System-wide configuration is useful for managed desktops, laboratories, and enterprise environments.

The system database configuration mechanism is different from directly editing a user's database.

# 🗁 Understand dconf Locks

Administrators can lock selected settings so users cannot change them through normal GSettings or dconf interfaces.

Locks are commonly defined through files under:

```text
/etc/dconf/db/
```

For example, a lock entry might contain:

```text
/org/gnome/desktop/interface/clock-format
```

A system configuration can use this mechanism to enforce specific desktop preferences.

After modifying system dconf configuration, administrators generally need to update the database:

```bash
sudo dconf update
```

The applicable profile and database must be configured correctly for the lock to take effect.

# 🗁 Troubleshoot Common dconf Problems

| Problem | Possible cause | Recommended solution |
|---|---|---|
| `dconf: command not found` | dconf command-line utility is missing | Install `dconf-cli` |
| Empty output from `dconf read` | No user value is stored | Check the effective value with GSettings |
| Invalid value error | Incorrect GVariant syntax | Use valid GVariant representation |
| Setting does not change | Setting is locked or restricted | Check system policies and writability |
| Configuration is not restored | Incorrect import path or backup format | Verify the file and target path |
| Graphical editor is unavailable | dconf Editor is not installed | Install `dconf-editor` |
| Settings unexpectedly reset | Recursive reset or configuration import | Restore a previous backup |
| System policy does not apply | Incorrect profile or database configuration | Inspect `/etc/dconf/` and run `dconf update` when appropriate |

Useful diagnostic commands:

```bash
command -v dconf
dconf --version
dconf list /org/gnome/desktop/
dconf read /org/gnome/desktop/interface/clock-format
gsettings get org.gnome.desktop.interface clock-format
```

# 🗁 Practical Lab

**Objective:** Use dconf to inspect, modify, export, import, and monitor GNOME desktop configuration.

**STEP 1: VERIFY DCONF**

```bash
command -v dconf
dconf --version
```

**STEP 2: INSPECT THE GNOME INTERFACE PATH**

```bash
dconf list /org/gnome/desktop/interface/
```

**STEP 3: READ THE CLOCK FORMAT**

```bash
dconf read /org/gnome/desktop/interface/clock-format
```

**STEP 4: CHANGE THE CLOCK FORMAT**

```bash
dconf write /org/gnome/desktop/interface/clock-format "'12h'"
```

**STEP 5: VERIFY THE CHANGE**

```bash
gsettings get org.gnome.desktop.interface clock-format
```

**STEP 6: CREATE A BACKUP**

```bash
mkdir -p ~/dconf-backups

dconf dump /org/gnome/desktop/interface/ \
  > ~/dconf-backups/interface-settings.ini
```

**STEP 7: INSPECT THE BACKUP**

```bash
cat ~/dconf-backups/interface-settings.ini
```

**STEP 8: RESET THE CLOCK FORMAT**

```bash
dconf reset /org/gnome/desktop/interface/clock-format
```

**STEP 9: RESTORE THE BACKUP**

```bash
dconf load /org/gnome/desktop/interface/ \
  < ~/dconf-backups/interface-settings.ini
```

**STEP 10: MONITOR CONFIGURATION CHANGES**

```bash
dconf watch /org/gnome/desktop/interface/
```

Change a setting from another terminal and observe the output.

**STEP 11: INSTALL DCONF EDITOR**

```bash
sudo apt install dconf-editor
```

Launch it:

```bash
dconf-editor
```

Explore the GNOME interface configuration.

# 🗁 Knowledge Check

1. What is dconf?
2. What is the difference between GSettings and dconf?
3. Where is the typical per-user dconf database stored?
4. Why should the dconf database not be edited with a text editor?
5. What does `dconf read` do?
6. How do you write a configuration value?
7. What is the purpose of `dconf reset`?
8. What does the `-f` option do?
9. How do you list entries under a configuration path?
10. What is the purpose of `dconf dump`?
11. How do you restore a configuration backup using `dconf load`?
12. What does `dconf watch` do?
13. What is dconf Editor?
14. Where are system-wide dconf configuration files commonly stored?
15. What is the purpose of dconf locks?
16. When should you prefer GSettings over dconf?

# 🗁 Key Takeaways

* dconf is a low-level configuration storage system.
* It commonly acts as the backend for GNOME's GSettings API.
* User configuration is normally stored in `~/.config/dconf/user`.
* Configuration values are organized into hierarchical paths.
* `dconf read` retrieves a stored value.
* `dconf write` changes a value.
* `dconf reset` removes a stored user value.
* `dconf reset -f` recursively resets a configuration path.
* `dconf dump` exports configuration data.
* `dconf load` imports configuration data.
* `dconf watch` monitors configuration changes.
* dconf Editor provides a graphical configuration interface.
* Administrators can manage system-wide defaults and mandatory settings.

# 🗁 Further Reading

* [dconf Project](https://gitlab.gnome.org/GNOME/dconf)
* [dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html.en)
* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [Ubuntu dconf Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/dconf.1.html)
