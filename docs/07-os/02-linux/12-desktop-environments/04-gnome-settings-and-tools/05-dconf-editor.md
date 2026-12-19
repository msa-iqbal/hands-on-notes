# dconf Editor

The **dconf Editor** is a graphical utility for inspecting and modifying low-level configuration settings in GNOME and other applications that use the GSettings and dconf configuration systems.

GNOME Settings and GNOME Tweaks expose commonly used configuration options. However, some advanced settings are hidden from their interfaces. dconf Editor provides access to these settings through a hierarchical database.

This document explains how dconf Editor works, how to install and use it, how to modify settings safely, and how to restore configuration values.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose of dconf Editor.
* Distinguish between GSettings and dconf.
* Install and launch dconf Editor.
* Navigate configuration paths and inspect keys.
* Modify application and desktop environment settings.
* Understand schemas, keys, and data types.
* Reset individual settings and configuration subtrees.
* Back up and restore dconf configuration.
* Troubleshoot common configuration problems.

# 🗁 What Is dconf Editor?

dconf Editor is a graphical application that provides access to settings stored in the dconf configuration database.

It allows users to:

* Browse configuration paths.
* Inspect available settings.
* View current values.
* Modify supported configuration values.
* Reset settings to their default values.
* Understand the relationship between settings and their schemas.

For example, GNOME Shell has configuration settings related to:

* Desktop appearance.
* Workspaces.
* Keyboard shortcuts.
* Application behavior.
* Window management.
* Notifications.
* System interface preferences.

Some of these settings are not exposed through GNOME Settings or GNOME Tweaks.

dconf Editor makes them accessible through a graphical interface.

# 🗁 Understanding GSettings and dconf

Before using dconf Editor, it is important to understand the configuration architecture.

GNOME applications commonly use **GSettings** as their configuration API. On many GNOME installations, dconf is used as the default backend for storing these settings.

### 🖆 GSettings

GSettings is a configuration API provided by GLib.

Applications use it to:

* Define configuration keys.
* Read and write configuration values.
* Validate values against expected data types.
* Provide default values.
* Organize settings into schemas.

GSettings provides an application-facing interface rather than requiring applications to manage configuration files directly.

### 🖆 dconf

dconf is a configuration storage system commonly used by GNOME.

It stores configuration values in a database and provides tools for reading, writing, and managing those values.

The `dconf` command-line utility allows users to interact with the database.

### 🖆 Relationship Between GSettings and dconf

The relationship can be represented as follows:

```mermaid
flowchart TD
    A[GNOME Application] --> B[GSettings API]
    B --> C[GSettings Backend]
    C --> D[dconf]
    D --> E[dconf Database]
    F[dconf Editor] --> D
    G[dconf CLI] --> D
```

The main distinction is:

| Component | Purpose |
|---|---|
| GSettings | Application-facing configuration API |
| Schema | Defines available settings, types, and defaults |
| dconf | Configuration storage backend |
| dconf database | Stores configuration values |
| dconf Editor | Graphical configuration editor |
| dconf CLI | Command-line configuration utility |

Not every GSettings backend uses dconf. However, dconf is the common backend in standard GNOME desktop installations.

# 🗁 Installing dconf Editor

dconf Editor is available through Ubuntu's package repositories.

### 🖆 Install Using APT

Update the package index:

```bash
sudo apt update
```

Install dconf Editor:

```bash
sudo apt install dconf-editor
```

Verify the installation:

```bash
dconf-editor --version
```

The exact version depends on the Ubuntu release and repository configuration.

### 🖆 Install Using GNOME Software

You can also install dconf Editor through GNOME Software.

1. Open GNOME Software.
2. Search for `dconf Editor`.
3. Select the application.
4. Click Install.
5. Authenticate if requested.

### 🖆 Launch dconf Editor

Open the application through the GNOME application grid.

Alternatively, run:

```bash
dconf-editor
```

You can also launch it from the application overview by searching for:

```text
dconf Editor
```

# 🗁 Understanding the dconf Editor Interface

The dconf Editor interface is organized around configuration paths and their associated keys.

A typical configuration entry contains:

| Element | Description |
|---|---|
| Path | Hierarchical location of a configuration setting |
| Schema | Defines a group of related settings |
| Key | Name of an individual configuration setting |
| Value | Current value stored for the key |
| Default value | Value defined by the schema |
| Description | Explanation of the setting, when available |
| Data type | Expected type of the configuration value |

### 🖆 Configuration Paths

A configuration path identifies where a setting is stored.

For example:

```text
/org/gnome/desktop/interface/
```

This path contains settings related to the GNOME desktop interface.

Another example:

```text
/org/gnome/desktop/wm/preferences/
```

This path contains window manager preferences.

Configuration paths use a hierarchical structure similar to directory paths.

### 🖆 Configuration Keys

A key represents an individual setting inside a configuration path.

For example:

```text
/org/gnome/desktop/interface/color-scheme
```

The final component, `color-scheme`, is the key.

Its value might be:

```text
'default'
```

or:

```text
'prefer-dark'
```

The accepted values depend on the setting's schema.

### 🖆 Configuration Data Types

GSettings supports several data types.

| Data type | Example | Description |
|---|---|---|
| Boolean | `true` | True or false |
| String | `'prefer-dark'` | Text value |
| Integer | `10` | Whole number |
| Double | `0.75` | Floating-point number |
| String array | `['a', 'b']` | Collection of strings |
| Variant | `(true, 10)` | Structured value |

Always use the data type expected by the corresponding schema.

# 🗁 Navigating Configuration Settings

dconf Editor provides a tree-like view of configuration paths.

### 🖆 Browse Configuration Paths

To inspect a setting:

1. Launch dconf Editor.
2. Navigate through the configuration hierarchy.
3. Select a path.
4. Inspect the available keys.
5. Select a key to view its current value and description.

For example, navigate to:

```text
/org/gnome/desktop/interface/
```

You can inspect settings related to:

* Color scheme.
* Font rendering.
* Text scaling.
* Interface animations.
* Icon themes.
* Cursor themes.

### 🖆 Search for Settings

If you know the name of a setting, use the search functionality to locate it.

For example, search for:

```text
color-scheme
```

This is often faster than navigating through several configuration paths.

### 🖆 Inspect a Setting Before Changing It

Before modifying a key, examine:

* Its description.
* Its current value.
* Its default value.
* Its expected data type.
* Its accepted range or possible values.

A setting may be accepted by dconf but still produce unexpected application behavior if its value is inappropriate.

# 🗁 Modifying Configuration Values

dconf Editor allows you to modify configuration values through its graphical interface.

### 🖆 Change a Boolean Setting

Suppose you want to disable GNOME desktop animations.

Navigate to:

```text
/org/gnome/desktop/interface/
```

Find:

```text
enable-animations
```

Change its value from:

```text
true
```

to:

```text
false
```

The corresponding command-line operation is:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

### 🖆 Change a String Setting

For example, GNOME supports different color scheme preferences.

Navigate to:

```text
/org/gnome/desktop/interface/
```

Find:

```text
color-scheme
```

A common value is:

```text
'default'
```

To prefer a dark appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

The available values depend on the installed GNOME version and application support.

### 🖆 Change a Numeric Setting

Some configuration settings accept integer or floating-point values.

For example, text scaling can be configured through GSettings:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

This sets the text scaling factor to 1.25.

To inspect the current value:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

### 🖆 Apply Configuration Changes

Most GSettings changes are applied immediately by the application or desktop component that owns the setting.

However:

* Some applications may need to be restarted.
* Some desktop components may need to reload their configuration.
* Some settings may require logging out and logging back in.
* Some settings may be ignored by applications that do not support them.

Do not assume that every configuration change requires a GNOME Shell restart.

# 🗁 Useful GNOME Configuration Paths

The following paths are useful when exploring GNOME configuration.

### 🖆 Desktop Interface

```text
/org/gnome/desktop/interface/
```

Common settings include:

* `color-scheme`
* `enable-animations`
* `font-name`
* `icon-theme`
* `cursor-theme`
* `text-scaling-factor`

### 🖆 Window Manager Preferences

```text
/org/gnome/desktop/wm/preferences/
```

This path contains settings related to window management.

Examples include:

* Focus behavior.
* Window titlebar actions.
* Button layout.
* Workspace behavior.

### 🖆 Keyboard Settings

```text
/org/gnome/desktop/input-sources/
```

This path contains configuration related to input sources and keyboard layouts.

### 🖆 Notifications

```text
/org/gnome/desktop/notifications/
```

This path contains desktop notification preferences.

### 🖆 Background and Wallpaper

```text
/org/gnome/desktop/background/
```

This path contains desktop background configuration.

### 🖆 Screensaver and Lock Screen

```text
/org/gnome/desktop/screensaver/
```

This path contains settings related to screen locking and the lock screen.

### 🖆 GNOME Shell

```text
/org/gnome/shell/
```

This path contains GNOME Shell configuration, including extension-related settings.

The available paths and keys can differ between GNOME releases and installed applications.

# 🗁 Resetting Configuration Values

dconf Editor allows you to restore a setting to its default value.

This is useful when:

* A configuration change causes unexpected behavior.
* You want to undo a customization.
* You want to restore the application's default configuration.
* You are troubleshooting a desktop environment problem.

### 🖆 Reset an Individual Key

Select a configuration key in dconf Editor.

Use the reset option to restore its default value.

The command-line equivalent is:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

This resets only the specified key.

### 🖆 Reset All Keys in a Schema

To reset all user-modified keys in a particular schema:

```bash
gsettings reset-recursively org.gnome.desktop.interface
```

This affects every user-modified setting in that schema.

Use this command carefully because it may remove several customizations at once.

### 🖆 Reset a dconf Subtree

You can also reset an entire dconf subtree:

```bash
dconf reset -f /org/gnome/desktop/interface/
```

The `-f` option allows recursive resetting of the selected path.

This operation is broader than resetting an individual key.

**Important:** Reset only the configuration path you intend to restore. Resetting a broad subtree can remove many unrelated customizations.

# 🗁 Backing Up and Restoring dconf Settings

Before making extensive changes, create a backup of your configuration.

dconf provides commands for exporting and importing configuration data.

### 🖆 Export Configuration

Export the GNOME desktop interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ > interface-backup.dconf
```

Export the broader GNOME configuration:

```bash
dconf dump /org/gnome/ > gnome-backup.dconf
```

The backup file contains configuration data in a text-based format.

### 🖆 Inspect the Backup

Open the backup file:

```bash
cat interface-backup.dconf
```

You can also use a text editor:

```bash
nano interface-backup.dconf
```

This allows you to inspect the exported paths and values.

### 🖆 Restore Configuration

Restore the interface configuration:

```bash
dconf load /org/gnome/desktop/interface/ < interface-backup.dconf
```

Restore the broader GNOME configuration:

```bash
dconf load /org/gnome/ < gnome-backup.dconf
```

Importing a dump writes the values represented in the backup to the specified path. It does not necessarily remove every existing key that is absent from the dump.

### 🖆 Back Up Multiple Configuration Areas

You can create separate backups for different desktop components:

```bash
mkdir -p ~/dconf-backups

dconf dump /org/gnome/desktop/ > ~/dconf-backups/desktop.dconf

dconf dump /org/gnome/shell/ > ~/dconf-backups/shell.dconf

dconf dump /org/gnome/mutter/ > ~/dconf-backups/mutter.dconf
```

Restore them individually:

```bash
dconf load /org/gnome/desktop/ < ~/dconf-backups/desktop.dconf

dconf load /org/gnome/shell/ < ~/dconf-backups/shell.dconf

dconf load /org/gnome/mutter/ < ~/dconf-backups/mutter.dconf
```

A configuration backup is most reliable when restored to a compatible desktop environment and application version.

# 🗁 Using dconf Editor with the Command Line

dconf Editor is a graphical frontend, but the command-line tools are useful for scripting, automation, and troubleshooting.

### 🖆 List Configuration Paths

```bash
dconf list /org/gnome/desktop/
```

This lists available entries beneath the specified path.

### 🖆 Read a Configuration Value

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

### 🖆 Write a Configuration Value

```bash
dconf write /org/gnome/desktop/interface/enable-animations false
```

### 🖆 Read a GSettings Value

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

### 🖆 Write a GSettings Value

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

### 🖆 Inspect a Schema

```bash
gsettings list-schemas
```

List keys belonging to a schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Inspect the details of a key:

```bash
gsettings describe org.gnome.desktop.interface enable-animations
```

Inspect the default value:

```bash
gsettings get-default org.gnome.desktop.interface enable-animations
```

### 🖆 dconf and gsettings Comparison

| Operation | dconf | gsettings |
|---|---|---|
| Read a value | `dconf read` | `gsettings get` |
| Write a value | `dconf write` | `gsettings set` |
| Reset a value | `dconf reset` | `gsettings reset` |
| List keys | `dconf list` | `gsettings list-keys` |
| Inspect schemas | Not schema-oriented | `gsettings list-schemas` |
| Export configuration | `dconf dump` | Not directly supported |
| Import configuration | `dconf load` | Not directly supported |

For application settings defined by GSettings schemas, prefer `gsettings` when practical because it provides schema-aware validation.

# 🗁 Configuration Safety and Best Practices

dconf Editor exposes low-level settings that are normally hidden from regular desktop configuration interfaces.

Incorrect values can affect application behavior or make parts of the desktop environment unstable.

Follow these practices:

### 🖆 Back Up Before Major Changes

Create a backup before changing several settings.

For example:

```bash
dconf dump /org/gnome/ > ~/gnome-before-customization.dconf
```

### 🖆 Change One Setting at a Time

Avoid changing many unrelated settings simultaneously.

A controlled process makes troubleshooting easier:

1. Inspect the setting.
2. Record its original value.
3. Change one value.
4. Test the result.
5. Restore it if the behavior is unexpected.

### 🖆 Understand the Expected Data Type

Do not enter arbitrary values.

A Boolean key expects `true` or `false`, while a string key expects a string value.

Use the schema information to understand accepted values.

### 🖆 Avoid Unnecessary System-Wide Changes

User-specific GNOME preferences normally belong to the current user's configuration.

Do not modify system configuration or system dconf databases when a user-level setting is sufficient.

### 🖆 Understand Locked Settings

Some dconf settings can be controlled by system administrators through dconf profiles and locks.

When a setting is locked, the user may be unable to modify it.

This behavior is common in managed environments.

# 🗁 Troubleshooting dconf Editor

### 🖆 dconf Editor Is Not Installed

Check whether the package is installed:

```bash
dpkg -l dconf-editor
```

Install it if necessary:

```bash
sudo apt update
sudo apt install dconf-editor
```

### 🖆 A Setting Is Missing

Possible causes include:

* The installed GNOME version does not provide the setting.
* The relevant application is not installed.
* The setting belongs to a different schema.
* The application uses a different configuration backend.
* The setting was removed or renamed in a newer release.

Check available schemas:

```bash
gsettings list-schemas
```

### 🖆 A Setting Cannot Be Modified

Check whether the key is writable:

```bash
gsettings writable org.gnome.desktop.interface enable-animations
```

If it returns:

```text
false
```

The setting may be locked or otherwise unavailable for modification.

### 🖆 Changes Are Not Taking Effect

Try the following:

1. Verify that the value was saved.
2. Confirm that the application supports the setting.
3. Restart the affected application.
4. Log out and log back in if the setting requires a new session.
5. Check whether the setting is overridden by another configuration mechanism.

### 🖆 GNOME Behaves Unexpectedly After a Change

Reset the specific setting to its default:

```bash
gsettings reset SCHEMA KEY
```

For example:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

If you made several changes and have a backup, restore the relevant configuration from that backup.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore GNOME Interface Settings

1. Install dconf Editor.
2. Open the application.
3. Navigate to `/org/gnome/desktop/interface/`.
4. Find `enable-animations`.
5. Record its current value.
6. Change the value.
7. Observe the desktop behavior.
8. Restore the original value.

### 🖆 Exercise: Change the GNOME Color Scheme

1. Open dconf Editor.
2. Navigate to `/org/gnome/desktop/interface/`.
3. Find `color-scheme`.
4. Inspect its current value.
5. Set it to `prefer-dark`, if supported.
6. Observe the appearance of supported applications.
7. Restore the previous value.

### 🖆 Exercise: Export and Restore Configuration

1. Create a directory named `dconf-backups`.
2. Export the GNOME interface configuration.
3. Modify one interface setting.
4. Restore the exported configuration.
5. Verify the resulting values.

Example:

```bash
mkdir -p ~/dconf-backups

dconf dump /org/gnome/desktop/interface/ > ~/dconf-backups/interface.dconf

gsettings set org.gnome.desktop.interface enable-animations false

dconf load /org/gnome/desktop/interface/ < ~/dconf-backups/interface.dconf
```

### 🖆 Exercise: Compare dconf and gsettings

Use both tools to inspect the same setting:

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Compare their output and explain how the configuration path maps to the GSettings schema and key.

# 🗁 Knowledge Check

1. What is the primary purpose of dconf Editor?
2. What is the difference between GSettings and dconf?
3. What is a configuration schema?
4. What is the difference between a configuration path and a key?
5. How do you inspect a setting's default value?
6. What command exports a dconf configuration subtree?
7. How do you restore a dconf backup?
8. What is the difference between `gsettings reset` and `dconf reset -f`?
9. Why should you back up configuration before making extensive changes?
10. Why might a setting be visible but not writable?

# 🗁 Key Takeaways

* dconf Editor is a graphical tool for managing low-level GNOME configuration.
* GSettings provides an application-facing configuration API.
* dconf is a common storage backend for GNOME configuration.
* Configuration settings are organized into paths, schemas, and keys.
* Settings have defined data types and expected values.
* `gsettings` is useful for schema-aware configuration management.
* `dconf` provides low-level access and configuration import/export.
* Individual settings and entire configuration subtrees can be reset.
* Backups make it easier to recover from unwanted changes.
* Low-level configuration changes should be made carefully and tested individually.

# 🗁 Further Reading

* [GNOME dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html.en)
* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [dconf Project](https://gitlab.gnome.org/GNOME/dconf)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
