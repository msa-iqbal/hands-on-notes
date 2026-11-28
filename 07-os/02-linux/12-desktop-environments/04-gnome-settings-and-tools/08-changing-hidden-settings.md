# Changing Hidden GNOME Settings

GNOME provides several configuration interfaces, including GNOME Settings, GNOME Tweaks, and the Extensions application. These tools expose commonly used desktop preferences through graphical controls.

However, GNOME also contains advanced configuration options that are not available through standard graphical interfaces.

These options are often called **hidden settings** because users must access them through GSettings, dconf, application-specific configuration tools, or extension preferences.

Understanding hidden settings allows you to customize GNOME more deeply without modifying application source code.

This document explains how to discover, inspect, modify, and restore advanced GNOME settings safely.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand hidden GNOME settings.
* Discover configuration schemas and keys.
* Inspect undocumented or less-visible configuration options.
* Modify settings using GSettings and dconf.
* Customize advanced interface behavior.
* Configure window management and workspace preferences.
* Manage hidden application settings.
* Understand GNOME Shell extension configuration.
* Back up and restore advanced settings.
* Troubleshoot configuration problems.

# 🗁 Understanding Hidden GNOME Settings

Hidden settings are configuration options that are not directly exposed through standard graphical interfaces.

They may exist because:

* The setting is intended for advanced users.
* The feature is experimental.
* The setting is primarily used by developers.
* The application exposes only a simplified interface.
* The setting belongs to an internal component.
* The option is rarely needed by ordinary desktop users.

For example, GNOME Settings may expose a basic appearance preference, while additional configuration options are available through GSettings.

### 🖆 Common Categories of Hidden Settings

| Category | Examples |
|---|---|
| Interface | Animation and text scaling |
| Window management | Focus behavior and button layout |
| Workspaces | Workspace behavior and navigation |
| Keyboard | Custom shortcuts and input settings |
| Notifications | Notification visibility and behavior |
| File manager | Advanced Nautilus preferences |
| GNOME Shell | Extension and shell configuration |
| Applications | Application-specific preferences |
| Accessibility | Advanced input and display settings |

Not every hidden setting is supported across all GNOME releases.

# 🗁 Discovering Hidden Settings

The first step is identifying which configuration schemas and keys are available.

GSettings and dconf provide different ways to explore the configuration database.

### 🖆 List Available GSettings Schemas

```bash
gsettings list-schemas
```

Filter GNOME schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

Search for a particular category:

```bash
gsettings list-schemas | grep desktop
```

### 🖆 List Keys in a Schema

For example:

```bash
gsettings list-keys org.gnome.desktop.interface
```

This displays the keys available in the desktop interface schema.

### 🖆 List Keys and Values Recursively

```bash
gsettings list-recursively org.gnome.desktop.interface
```

This displays configuration keys and their current values.

For a broader inspection:

```bash
gsettings list-recursively org.gnome.desktop
```

The amount of output depends on the schemas available in the environment.

### 🖆 Search Configuration Keys

Use `grep` to find relevant configuration options.

Find animation-related settings:

```bash
gsettings list-recursively org.gnome.desktop | grep -i animation
```

Find workspace-related settings:

```bash
gsettings list-recursively org.gnome.desktop | grep -i workspace
```

Find notification-related settings:

```bash
gsettings list-recursively org.gnome.desktop | grep -i notification
```

### 🖆 Browse dconf Configuration Paths

List entries beneath the GNOME desktop path:

```bash
dconf list /org/gnome/desktop/
```

List GNOME Shell configuration:

```bash
dconf list /org/gnome/shell/
```

List extension configuration:

```bash
dconf list /org/gnome/shell/extensions/
```

The `dconf list` command shows entries stored beneath a path. It does not necessarily display every schema or every available default value.

# 🗁 Inspecting Hidden Settings

Before changing a setting, inspect its description, current value, default value, and accepted data type.

### 🖆 Read a Setting

```bash
gsettings get SCHEMA KEY
```

Example:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

### 🖆 Read the Default Value

```bash
gsettings get-default SCHEMA KEY
```

Example:

```bash
gsettings get-default org.gnome.desktop.interface enable-animations
```

### 🖆 Inspect the Setting Description

```bash
gsettings describe SCHEMA KEY
```

Example:

```bash
gsettings describe org.gnome.desktop.interface enable-animations
```

### 🖆 Inspect the Accepted Value Range

```bash
gsettings range SCHEMA KEY
```

Example:

```bash
gsettings range org.gnome.desktop.interface color-scheme
```

### 🖆 Check Whether a Setting Is Writable

```bash
gsettings writable SCHEMA KEY
```

A result of `true` indicates that the setting is writable through GSettings in the current configuration environment.

A result of `false` indicates that it cannot currently be modified through that interface, potentially because it is locked by system policy.

# 🗁 Changing Hidden Interface Settings

The GNOME desktop interface schema contains several preferences that influence the desktop's appearance and behavior.

### 🖆 Disable Interface Animations

Animations can be disabled through:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Verify:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

This changes the general interface animation preference. Individual applications may implement animations independently.

### 🖆 Change the Color Scheme

Prefer a dark appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Prefer a light appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

Applications must support the color-scheme preference to respond to it.

### 🖆 Adjust Text Scaling

Increase interface text scaling:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

The exact visual effect depends on how individual applications implement text scaling.

### 🖆 Change the Cursor Theme

Inspect the current cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Set a different installed cursor theme:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

The theme must be installed and available to the desktop session.

### 🖆 Change the Icon Theme

Inspect the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Set an installed icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwaita'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

# 🗁 Changing Window Management Settings

GNOME's window manager configuration includes preferences that control window focus, titlebar actions, and window behavior.

The commonly used schema is:

```text
org.gnome.desktop.wm.preferences
```

### 🖆 Inspect Window Manager Settings

List available keys:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

Display current values:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences
```

### 🖆 Configure Window Focus Behavior

Inspect the current focus mode:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

Inspect supported values:

```bash
gsettings range org.gnome.desktop.wm.preferences focus-mode
```

The accepted values depend on the installed schema.

### 🖆 Configure Window Titlebar Buttons

Inspect the button layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

A button layout is represented as a string.

For example:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

The colon separates the left and right sides of the titlebar.

The exact appearance depends on the window manager and desktop configuration.

Restore the default:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Configure Window Action Behavior

Inspect the action associated with a double-click on a titlebar:

```bash
gsettings get org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Inspect supported values:

```bash
gsettings range org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Only set a value that appears in the accepted range.

# 🗁 Changing Workspace Settings

Workspaces help organize applications and windows into separate working environments.

GNOME provides settings related to workspace behavior and navigation.

### 🖆 Inspect Workspace Configuration

List relevant schemas:

```bash
gsettings list-schemas | grep workspace
```

Inspect the window manager preference keys:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

### 🖆 Configure Dynamic Workspaces

On GNOME versions that provide the corresponding setting:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

Enable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

Disable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces false
```

Restore the default:

```bash
gsettings reset org.gnome.mutter dynamic-workspaces
```

Dynamic workspace behavior automatically adjusts the number of workspaces according to desktop activity.

### 🖆 Configure a Fixed Number of Workspaces

On GNOME versions that expose `dynamic-workspaces`, disabling it allows the fixed workspace configuration to be used.

Inspect the number of workspaces:

```bash
gsettings get org.gnome.desktop.wm.preferences num-workspaces
```

Set the number of workspaces:

```bash
gsettings set org.gnome.desktop.wm.preferences num-workspaces 4
```

Verify:

```bash
gsettings get org.gnome.desktop.wm.preferences num-workspaces
```

The desktop may enforce a minimum workspace count or adjust the effective workspace configuration.

# 🗁 Changing Nautilus Hidden Settings

Nautilus is the default file manager in Ubuntu's standard GNOME desktop.

It provides additional configuration options through GSettings.

The commonly used schema is:

```text
org.gnome.nautilus.preferences
```

### 🖆 Inspect Nautilus Settings

List available keys:

```bash
gsettings list-keys org.gnome.nautilus.preferences
```

Display current values:

```bash
gsettings list-recursively org.gnome.nautilus.preferences
```

### 🖆 Configure File Sorting Behavior

Inspect the default sorting preference:

```bash
gsettings get org.gnome.nautilus.preferences default-sort-order
```

Inspect supported values:

```bash
gsettings range org.gnome.nautilus.preferences default-sort-order
```

The available values depend on the Nautilus version.

### 🖆 Configure Folder View Behavior

List available view-related schemas:

```bash
gsettings list-schemas | grep nautilus
```

Inspect the available keys for the relevant schema before changing a view preference.

Nautilus separates some settings between general preferences, icon view, and list view schemas.

### 🖆 Configure Nautilus Preferences Carefully

Do not assume that settings from older Nautilus versions still exist.

Use:

```bash
gsettings list-recursively org.gnome.nautilus.preferences
```

to discover the actual settings available in the installed version.

# 🗁 Changing GNOME Shell Settings

GNOME Shell has its own configuration schema.

The main schema is:

```text
org.gnome.shell
```

### 🖆 Inspect GNOME Shell Settings

List available keys:

```bash
gsettings list-keys org.gnome.shell
```

Display current values:

```bash
gsettings list-recursively org.gnome.shell
```

### 🖆 Inspect Enabled Extensions

```bash
gsettings get org.gnome.shell enabled-extensions
```

This displays the extension UUIDs enabled in the user's GNOME Shell configuration.

### 🖆 Inspect Disabled Extensions

```bash
gsettings get org.gnome.shell disabled-extensions
```

This displays UUIDs explicitly listed as disabled.

### 🖆 Inspect Extension Configuration

Extension-specific settings are commonly stored under:

```text
/org/gnome/shell/extensions/
```

List the available entries:

```bash
dconf list /org/gnome/shell/extensions/
```

For a particular extension, inspect its configuration path and available GSettings schema.

Do not modify extension settings without understanding the expected values.

# 🗁 Changing Keyboard and Input Settings

GNOME provides configuration options for keyboard layouts, input sources, and keyboard behavior.

### 🖆 Inspect Input Sources

```bash
gsettings get org.gnome.desktop.input-sources sources
```

This displays configured input sources.

### 🖆 Inspect Current Input Settings

```bash
gsettings list-recursively org.gnome.desktop.input-sources
```

### 🖆 Inspect Keyboard Layout Configuration

The input source configuration is stored as structured values.

A typical value may resemble:

```text
[('xkb', 'us')]
```

The actual value depends on the configured keyboard layouts and input methods.

### 🖆 Inspect Keyboard Behavior Settings

List keyboard-related schemas:

```bash
gsettings list-schemas | grep keyboard
```

Inspect their keys before making changes.

Some keyboard preferences are managed through desktop-specific schemas, while others are controlled by system input configuration.

# 🗁 Changing Notification Settings

GNOME notifications can be customized through GSettings.

### 🖆 Inspect Notification Configuration

```bash
gsettings list-recursively org.gnome.desktop.notifications
```

### 🖆 Inspect Notification Banners

On GNOME versions that provide the relevant key:

```bash
gsettings get org.gnome.desktop.notifications show-banners
```

Disable notification banners:

```bash
gsettings set org.gnome.desktop.notifications show-banners false
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.notifications show-banners
```

This preference affects the desktop notification banner behavior. Application-specific notification controls may also apply.

### 🖆 Inspect Application-Specific Notifications

Some applications have individual notification schemas or settings.

Discover available schemas:

```bash
gsettings list-schemas | grep notification
```

Inspect the relevant application schema before changing its preferences.

# 🗁 Using dconf for Hidden Settings

GSettings is generally preferable for schema-aware configuration.

However, dconf is useful for exploring and managing stored values directly.

### 🖆 Read a dconf Value

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

### 🖆 Write a dconf Value

```bash
dconf write /org/gnome/desktop/interface/enable-animations false
```

### 🖆 Reset a dconf Key

```bash
dconf reset /org/gnome/desktop/interface/enable-animations
```

### 🖆 Export a Configuration Subtree

```bash
dconf dump /org/gnome/desktop/ > desktop-settings.dconf
```

### 🖆 Import a Configuration Subtree

```bash
dconf load /org/gnome/desktop/ < desktop-settings.dconf
```

dconf works at the storage layer. It does not provide the same schema-level validation as GSettings.

Use the correct value syntax and data type when writing values directly.

# 🗁 Discovering Application-Specific Hidden Settings

GNOME applications often define their own GSettings schemas.

These schemas expose application-specific preferences.

### 🖆 Find Application Schemas

Search available schemas:

```bash
gsettings list-schemas | grep -i application
```

Search for Nautilus:

```bash
gsettings list-schemas | grep nautilus
```

Search for GNOME Terminal:

```bash
gsettings list-schemas | grep terminal
```

The result depends on installed applications and their configuration definitions.

### 🖆 Inspect Application Settings

After identifying a schema:

```bash
gsettings list-recursively SCHEMA
```

This displays its keys and current values.

### 🖆 Change Application Preferences

Use the normal GSettings syntax:

```bash
gsettings set SCHEMA KEY VALUE
```

For example, application preferences can be customized without manually editing configuration database files.

# 🗁 Backing Up Hidden Settings

Before making extensive configuration changes, create a backup.

### 🖆 Back Up GNOME Desktop Configuration

```bash
mkdir -p ~/gnome-settings-backup

dconf dump /org/gnome/desktop/ \
    > ~/gnome-settings-backup/desktop.dconf
```

### 🖆 Back Up GNOME Shell Configuration

```bash
dconf dump /org/gnome/shell/ \
    > ~/gnome-settings-backup/shell.dconf
```

### 🖆 Back Up Mutter Configuration

```bash
dconf dump /org/gnome/mutter/ \
    > ~/gnome-settings-backup/mutter.dconf
```

### 🖆 Restore Configuration

Restore desktop settings:

```bash
dconf load /org/gnome/desktop/ \
    < ~/gnome-settings-backup/desktop.dconf
```

Restore GNOME Shell settings:

```bash
dconf load /org/gnome/shell/ \
    < ~/gnome-settings-backup/shell.dconf
```

Restore Mutter settings:

```bash
dconf load /org/gnome/mutter/ \
    < ~/gnome-settings-backup/mutter.dconf
```

A dconf dump contains stored configuration values, not necessarily every default setting defined by installed schemas.

Restoring a backup may also reintroduce settings that are incompatible with a newer GNOME version.

# 🗁 Troubleshooting Hidden Settings

### 🖆 Setting Does Not Exist

Example:

```text
No such key 'example-setting'
```

Check the available keys:

```bash
gsettings list-keys SCHEMA
```

The setting may have been removed, renamed, or never existed in the installed version.

### 🖆 Setting Is Not Writable

Check:

```bash
gsettings writable SCHEMA KEY
```

If it returns `false`, investigate system policy locks or other configuration restrictions.

### 🖆 Invalid Value

Inspect the expected range:

```bash
gsettings range SCHEMA KEY
```

Provide a value compatible with the key's data type and accepted range.

### 🖆 Configuration Change Has No Visible Effect

Possible causes include:

* The application does not use the setting.
* The setting requires an application restart.
* The desktop component has not reloaded its configuration.
* Another configuration mechanism overrides the setting.
* The feature is unavailable in the current GNOME version.

Verify the stored value first:

```bash
gsettings get SCHEMA KEY
```

### 🖆 Restore a Setting to Its Default

```bash
gsettings reset SCHEMA KEY
```

This is generally preferable to resetting an entire schema when troubleshooting one specific setting.

### 🖆 Inspect GNOME Session Logs

```bash
journalctl --user -b
```

For GNOME Shell messages:

```bash
journalctl -b /usr/bin/gnome-shell
```

Use the logs to investigate application errors and desktop component failures.

# 🗁 Best Practices for Advanced GNOME Customization

### 🖆 Discover Before Modifying

Never assume that a key exists just because it appears in an online tutorial.

Check the installed schema:

```bash
gsettings list-keys SCHEMA
```

### 🖆 Record Original Values

Before changing a setting, save its current value.

For example:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

This makes it easier to restore the previous configuration.

### 🖆 Prefer GSettings for Defined Preferences

Use GSettings when a setting belongs to an available schema.

It provides type checking and schema-aware operations.

Use dconf when you specifically need direct database access or subtree import/export.

### 🖆 Avoid Broad Configuration Resets

Reset only the key or subtree that needs to be restored.

A recursive reset can remove many unrelated customizations.

### 🖆 Verify Version Compatibility

GNOME settings can change between releases.

A command that works on one Ubuntu release may fail on another because the schema or key is unavailable.

### 🖆 Keep a Configuration Backup

Store backups outside the configuration directories being modified.

For important environments, keep a separate copy on another storage device or backup location.

### 🖆 Document Customizations

Maintain a list of changed settings, their original values, and the reason for changing them.

This is particularly useful when managing multiple Linux workstations.

# 🗁 Practical Exercises

### 🖆 Exercise: Discover Hidden Settings

1. List available GNOME schemas.
2. Find the desktop interface schema.
3. List its keys.
4. Search for animation-related settings.
5. Inspect a setting's description.
6. Identify its current and default values.

Useful commands:

```bash
gsettings list-schemas | grep '^org.gnome'

gsettings list-keys org.gnome.desktop.interface

gsettings list-recursively org.gnome.desktop.interface | grep -i animation

gsettings describe org.gnome.desktop.interface enable-animations

gsettings get org.gnome.desktop.interface enable-animations

gsettings get-default org.gnome.desktop.interface enable-animations
```

### 🖆 Exercise: Customize Window Management

1. Inspect the window manager schema.
2. List its available keys.
3. Read the current titlebar button layout.
4. Change the button layout.
5. Verify the desktop appearance.
6. Restore the default value.

Useful commands:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences

gsettings get org.gnome.desktop.wm.preferences button-layout

gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'

gsettings reset org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Exercise: Configure Workspaces

1. Inspect dynamic workspace configuration.
2. Read the current number of workspaces.
3. Disable dynamic workspaces if the setting exists.
4. Configure four workspaces.
5. Verify the result.
6. Restore your original configuration.

Useful commands:

```bash
gsettings get org.gnome.mutter dynamic-workspaces

gsettings get org.gnome.desktop.wm.preferences num-workspaces

gsettings set org.gnome.mutter dynamic-workspaces false

gsettings set org.gnome.desktop.wm.preferences num-workspaces 4
```

### 🖆 Exercise: Back Up and Restore GNOME Settings

1. Create a backup directory.
2. Export desktop settings.
3. Change a harmless interface preference.
4. Restore the exported configuration.
5. Verify the original value.

Example:

```bash
mkdir -p ~/gnome-settings-backup

dconf dump /org/gnome/desktop/ \
    > ~/gnome-settings-backup/desktop.dconf

gsettings set org.gnome.desktop.interface enable-animations false

dconf load /org/gnome/desktop/ \
    < ~/gnome-settings-backup/desktop.dconf
```

### 🖆 Exercise: Build a Configuration Inventory

Create a text file containing:

* GNOME Shell version.
* Ubuntu version.
* Important GSettings schemas.
* Customized configuration keys.
* Original values.
* Current values.
* Reasons for each customization.

This inventory will help you reproduce and troubleshoot your desktop configuration.

# 🗁 Knowledge Check

1. What are hidden GNOME settings?
2. Why are some configuration options not exposed in GNOME Settings?
3. How do you list available GSettings schemas?
4. How do you find keys inside a schema?
5. What is the difference between `gsettings get` and `gsettings get-default`?
6. How do you inspect a setting's accepted values?
7. Which schema contains GNOME desktop interface preferences?
8. Which schema contains window manager preferences?
9. How can you inspect extension configuration?
10. What is the difference between GSettings and dconf?
11. How do you back up GNOME desktop settings?
12. How do you restore a dconf backup?
13. Why should you verify settings against the installed GNOME version?
14. Why is changing one setting at a time useful?
15. What information should be included in a GNOME configuration inventory?

# 🗁 Key Takeaways

* Hidden GNOME settings provide advanced desktop customization options.
* GSettings schemas define configuration keys and their accepted values.
* The `gsettings` command is useful for discovering and modifying preferences.
* dconf provides lower-level access to stored configuration.
* Interface, window management, workspace, notification, and application settings can be customized.
* Extension preferences may use GSettings and dconf.
* Configuration options vary between GNOME releases.
* Always inspect a setting before modifying it.
* Back up configuration before making extensive changes.
* Prefer individual resets over broad configuration resets.
* Documenting customizations makes desktop maintenance easier.

# 🗁 Further Reading

* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [dconf Project](https://gitlab.gnome.org/GNOME/dconf)
* [GNOME Shell Documentation](https://gjs.guide/extensions/)
* [GNOME System Administration Guide](https://help.gnome.org/admin/system-admin-guide/stable/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
