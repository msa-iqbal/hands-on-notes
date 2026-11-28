# Resetting Individual GNOME Settings

GNOME stores desktop preferences such as appearance, keyboard shortcuts, window behavior, accessibility options, and interface configuration.

Sometimes a setting becomes incorrect, stops working as expected, or conflicts with another configuration. In these situations, resetting the entire desktop configuration is usually unnecessary.

GNOME provides several tools for inspecting and resetting individual settings:

* `gsettings` for reading, changing, and resetting individual configuration keys.
* `dconf` for accessing the underlying configuration database.
* GNOME Tweaks for managing supported desktop preferences through a graphical interface.
* GNOME Extensions tools for resetting extension-specific preferences.

This document explains how GNOME settings are stored, how to identify the correct schema and key, and how to reset individual preferences safely.

### 🖆 Why Reset Individual Settings?

Resetting an individual setting is useful when:

* A desktop preference has an unexpected value.
* A keyboard shortcut no longer works correctly.
* A panel or interface component behaves incorrectly.
* A theme or appearance setting causes visual problems.
* A window-management preference produces unexpected behavior.
* An extension configuration becomes inconsistent.
* A setting was changed accidentally.
* You want to restore one preference without affecting the rest of the desktop.

For example, if the GNOME interface has an incorrect clock format, resetting the clock format is preferable to resetting every GNOME setting.

### 🖆 Understanding the Relationship Between GSettings and dconf

GSettings is the configuration API used by GNOME applications and components.

dconf is a configuration storage system commonly used by GNOME to persist settings.

The relationship can be summarized as:

```mermaid
flowchart TD
    A[GNOME Application] --> B[GSettings API]
    B --> C[Schema and Key]
    C --> D[dconf Backend]
    D --> E[User Configuration Database]
```

You normally interact with GNOME preferences through `gsettings`. The `dconf` command provides lower-level access to the configuration database.

### 🖆 Important Difference: Reset Versus Set

Setting a value explicitly assigns a new value.

Example:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
```

Resetting a key removes the user's custom value and restores the schema's default value.

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

These operations are not equivalent.

A reset does not necessarily mean setting a value to `false`, `0`, or an empty string. It means returning the key to its configured default.

# 🗁 Understanding GNOME Schemas and Keys

### 🖆 What Is a Schema?

A GSettings schema defines a group of related configuration keys.

For example:

```text
org.gnome.desktop.interface
```

This schema contains interface-related settings such as:

* Clock display preferences.
* Color scheme preferences.
* Interface scaling-related options.
* Cursor theme.
* Icon theme.
* Sound theme.

### 🖆 What Is a Key?

A key represents an individual configuration option inside a schema.

Examples:

```text
clock-show-date
clock-show-weekday
gtk-theme
icon-theme
cursor-theme
```

A complete setting is identified by its schema and key.

For example:

```text
Schema: org.gnome.desktop.interface
Key:    clock-show-date
```

### 🖆 List Available Schemas

Run:

```bash
gsettings list-schemas
```

Search for interface-related schemas:

```bash
gsettings list-schemas | grep interface
```

Search for GNOME Shell schemas:

```bash
gsettings list-schemas | grep gnome.shell
```

### 🖆 List Keys in a Schema

Run:

```bash
gsettings list-keys org.gnome.desktop.interface
```

For GNOME Shell:

```bash
gsettings list-keys org.gnome.shell
```

### 🖆 Inspect a Key's Current Value

Use:

```bash
gsettings get SCHEMA KEY
```

Example:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

The command returns the currently effective value.

### 🖆 Inspect a Key's Default Value

Use:

```bash
gsettings get-default SCHEMA KEY
```

Example:

```bash
gsettings get-default org.gnome.desktop.interface clock-show-date
```

This helps you compare the current user value with the schema default.

### 🖆 Inspect Key Metadata

Use:

```bash
gsettings range SCHEMA KEY
```

This displays the permitted value type or range.

For example:

```bash
gsettings range org.gnome.desktop.interface clock-show-date
```

A Boolean key accepts:

```text
type b
```

A string key accepts:

```text
type s
```

Understanding the key type helps prevent invalid configuration changes.

# 🗁 Resetting Individual Settings with gsettings

### 🖆 Basic Reset Syntax

The general syntax is:

```bash
gsettings reset SCHEMA KEY
```

Replace:

* `SCHEMA` with the schema name.
* `KEY` with the setting key.

Example:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

This resets only the selected key.

### 🖆 Reset a Single Interface Setting

Reset the clock date display:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

Reset the clock weekday display:

```bash
gsettings reset org.gnome.desktop.interface clock-show-weekday
```

Reset the cursor theme:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

Reset the icon theme:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Reset the GTK theme preference:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

The resulting appearance depends on the installed themes and the schema defaults.

### 🖆 Reset GNOME Shell Preferences

GNOME Shell has its own settings schema.

List its keys:

```bash
gsettings list-keys org.gnome.shell
```

Reset an individual key:

```bash
gsettings reset org.gnome.shell KEY
```

Replace `KEY` with an actual key from the schema.

Do not assume that every GNOME Shell preference exists on every GNOME version.

### 🖆 Reset Keyboard Preferences

Keyboard-related settings are distributed across multiple schemas.

Inspect available keyboard schemas:

```bash
gsettings list-schemas | grep keyboard
```

For example, inspect keyboard repeat settings:

```bash
gsettings get org.gnome.desktop.peripherals.keyboard repeat
```

Reset the repeat setting:

```bash
gsettings reset org.gnome.desktop.peripherals.keyboard repeat
```

Inspect the repeat interval:

```bash
gsettings get org.gnome.desktop.peripherals.keyboard repeat-interval
```

Reset it:

```bash
gsettings reset org.gnome.desktop.peripherals.keyboard repeat-interval
```

### 🖆 Reset Mouse and Touchpad Preferences

Mouse and touchpad settings are commonly stored under:

```text
org.gnome.desktop.peripherals
```

Inspect available keys:

```bash
gsettings list-keys org.gnome.desktop.peripherals.mouse
```

Inspect touchpad keys:

```bash
gsettings list-keys org.gnome.desktop.peripherals.touchpad
```

Reset a mouse preference:

```bash
gsettings reset org.gnome.desktop.peripherals.mouse KEY
```

Reset a touchpad preference:

```bash
gsettings reset org.gnome.desktop.peripherals.touchpad KEY
```

Replace `KEY` with the specific setting you want to restore.

### 🖆 Reset Accessibility Preferences

Accessibility settings are available through schemas such as:

```text
org.gnome.desktop.a11y
org.gnome.desktop.a11y.applications
org.gnome.desktop.a11y.interface
```

List keys:

```bash
gsettings list-keys org.gnome.desktop.a11y.interface
```

Reset an individual key:

```bash
gsettings reset org.gnome.desktop.a11y.interface KEY
```

This is useful when a particular accessibility preference behaves unexpectedly.

### 🖆 Reset Window Manager Preferences

Window-management settings are commonly stored under:

```text
org.gnome.desktop.wm.preferences
```

List available keys:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

Inspect the current focus mode:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

Reset it:

```bash
gsettings reset org.gnome.desktop.wm.preferences focus-mode
```

The default behavior is determined by the installed schema.

# 🗁 Resetting Settings with dconf

### 🖆 Understanding dconf Paths

dconf stores settings using hierarchical paths.

For example:

```text
/org/gnome/desktop/interface/
```

This path contains interface-related preferences.

Another example:

```text
/org/gnome/desktop/wm/preferences/
```

This path contains window-manager preferences.

The dconf path is different from the GSettings schema name, even though they often correspond to similar configuration areas.

### 🖆 Inspect a dconf Value

Use:

```bash
dconf read /org/gnome/desktop/interface/clock-show-date
```

If the user has no explicit stored value, the command may produce no output.

### 🖆 Write a dconf Value

Use:

```bash
dconf write /org/gnome/desktop/interface/clock-show-date true
```

The value must use the appropriate GVariant representation.

For a Boolean value:

```text
true
false
```

For a string:

```text
'Yaru'
```

### 🖆 Reset an Individual dconf Key

Use:

```bash
dconf reset /org/gnome/desktop/interface/clock-show-date
```

This removes the explicit stored value for that key.

The effective value then falls back to the schema default, subject to any applicable system-level configuration or policy.

### 🖆 Reset a dconf Directory

Use:

```bash
dconf reset -f /org/gnome/desktop/interface/
```

This resets all user-stored settings beneath the specified directory.

Be careful: this is broader than resetting one key.

A directory reset may affect multiple preferences, including themes, fonts, cursor settings, and other interface options.

### 🖆 Inspect a dconf Directory

Use:

```bash
dconf list /org/gnome/desktop/interface/
```

Read a complete directory:

```bash
dconf dump /org/gnome/desktop/interface/
```

This is useful for reviewing existing custom values before making changes.

# 🗁 Resetting Common GNOME Preferences

### 🖆 Reset Theme Preferences

GNOME interface appearance settings commonly use:

```text
org.gnome.desktop.interface
```

Inspect the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Reset it:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

Inspect the icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Reset it:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Inspect the cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Reset it:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

A reset does not uninstall any theme. It only restores the preference to its schema default.

### 🖆 Reset Font Preferences

Inspect font-related keys:

```bash
gsettings list-keys org.gnome.desktop.interface | grep font
```

Reset the document font:

```bash
gsettings reset org.gnome.desktop.interface document-font-name
```

Reset the interface font:

```bash
gsettings reset org.gnome.desktop.interface font-name
```

Reset the monospace font:

```bash
gsettings reset org.gnome.desktop.interface monospace-font-name
```

The available keys depend on the installed schema version.

### 🖆 Reset Dark and Light Appearance Preference

Inspect the color scheme:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Reset it:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

The default appearance behavior depends on the desktop version and installed applications.

### 🖆 Reset Animation Preference

Inspect the animation setting:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Reset it:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

This restores the schema default for the interface animation preference.

### 🖆 Reset Clock Preferences

Reset date display:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

Reset weekday display:

```bash
gsettings reset org.gnome.desktop.interface clock-show-weekday
```

Reset seconds display:

```bash
gsettings reset org.gnome.desktop.interface clock-show-seconds
```

Check that each key exists before resetting it:

```bash
gsettings list-keys org.gnome.desktop.interface | grep clock
```

### 🖆 Reset Workspaces Preferences

Inspect the workspace schema:

```bash
gsettings list-keys org.gnome.mutter
```

Inspect dynamic workspace configuration:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

Reset it:

```bash
gsettings reset org.gnome.mutter dynamic-workspaces
```

Inspect workspace behavior and available keys before changing related preferences.

### 🖆 Reset Keyboard Shortcut Preferences

Keyboard shortcuts are stored in several schemas, including:

```text
org.gnome.desktop.wm.keybindings
org.gnome.settings-daemon.plugins.media-keys
```

List window-manager shortcuts:

```bash
gsettings list-keys org.gnome.desktop.wm.keybindings
```

List media-key shortcuts:

```bash
gsettings list-keys org.gnome.settings-daemon.plugins.media-keys
```

Reset an individual shortcut:

```bash
gsettings reset org.gnome.desktop.wm.keybindings switch-to-workspace-left
```

The example restores only the specified shortcut.

Do not reset an entire shortcut schema unless you intend to restore all its user-customized bindings.

### 🖆 Reset Notification Preferences

Notification preferences may be stored in application-specific schemas and desktop settings.

Find relevant schemas:

```bash
gsettings list-schemas | grep notification
```

Inspect a schema's keys:

```bash
gsettings list-keys SCHEMA
```

Reset an individual notification setting:

```bash
gsettings reset SCHEMA KEY
```

Application notification settings may use different schemas, so identify the correct application and key first.

# 🗁 Resetting GNOME Extension Preferences

### 🖆 Understand Extension Settings

GNOME Shell extensions often store preferences in their own schemas.

A typical extension schema might look like:

```text
org.gnome.shell.extensions.example
```

Its settings may control:

* Dock position.
* Panel appearance.
* Icon visibility.
* Window behavior.
* Animation.
* Extension-specific shortcuts.
* Appearance and layout.

The actual schema and keys depend on the extension.

### 🖆 Find Extension Schemas

List extension schemas:

```bash
gsettings list-schemas | grep org.gnome.shell.extensions
```

Inspect a particular extension:

```bash
gsettings list-keys org.gnome.shell.extensions.EXTENSION
```

Replace `EXTENSION` with the actual schema identifier.

### 🖆 Reset One Extension Setting

Use:

```bash
gsettings reset org.gnome.shell.extensions.EXTENSION KEY
```

For example, if an extension has a key named `position`, reset it with:

```bash
gsettings reset org.gnome.shell.extensions.example position
```

The schema and key in this example are illustrative. Use the identifiers provided by the installed extension.

### 🖆 Reset All Settings for One Extension

If the extension's settings are stored beneath a dedicated dconf path, inspect that path first:

```bash
dconf dump /org/gnome/shell/extensions/EXTENSION/
```

To reset all settings under that specific path:

```bash
dconf reset -f /org/gnome/shell/extensions/EXTENSION/
```

This affects only settings stored beneath that path.

Some extensions use different schema paths or storage arrangements. Verify the actual configuration path before running the reset.

### 🖆 Reset Dash to Dock Preferences

The Ubuntu Dock and compatible Dash to Dock installations commonly use:

```text
/org/gnome/shell/extensions/dash-to-dock/
```

Inspect stored settings:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/
```

Reset all settings under that directory:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This restores the stored preferences in that directory to their defaults.

It does not uninstall the extension.

The exact behavior depends on the installed extension version and Ubuntu configuration.

### 🖆 Verify Extension Settings After Reset

Inspect the extension's stored values:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/
```

Check whether the expected default behavior has returned.

If the extension does not immediately reflect the reset, disable and re-enable it or restart the GNOME session as appropriate.

# 🗁 Backing Up Settings Before Resetting

### 🖆 Why Back Up First?

A configuration backup allows you to restore custom preferences if a reset produces an unexpected result.

Before changing multiple settings, export the relevant configuration.

### 🖆 Back Up a Specific dconf Directory

Example for GNOME interface preferences:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/gnome-interface-backup.dconf
```

Back up window-manager preferences:

```bash
dconf dump /org/gnome/desktop/wm/preferences/ \
    > ~/gnome-window-backup.dconf
```

Back up Dash to Dock preferences:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ \
    > ~/dash-to-dock-backup.dconf
```

### 🖆 Restore a dconf Backup

Restore interface preferences:

```bash
dconf load /org/gnome/desktop/interface/ \
    < ~/gnome-interface-backup.dconf
```

Restore window-manager preferences:

```bash
dconf load /org/gnome/desktop/wm/preferences/ \
    < ~/gnome-window-backup.dconf
```

Restore Dash to Dock preferences:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ \
    < ~/dash-to-dock-backup.dconf
```

Restore only the backup corresponding to the configuration you intend to recover.

### 🖆 Verify the Backup File

Check that the backup exists:

```bash
ls -lh ~/gnome-interface-backup.dconf
```

Inspect its contents:

```bash
cat ~/gnome-interface-backup.dconf
```

A dconf dump contains configuration data, not a complete backup of GNOME, installed extensions, themes, or application files.

# 🗁 Applying Reset Changes

### 🖆 Do Settings Apply Immediately?

Many GSettings changes take effect immediately.

However, some components read settings only during startup or session initialization.

The behavior depends on the application and setting.

### 🖆 Restart the Affected Application

If a setting does not take effect immediately, close and reopen the affected application.

For example:

```bash
gnome-control-center
```

If it is already running, close it before reopening.

### 🖆 Restart a User Service

For a specific user service, inspect its status first:

```bash
systemctl --user status SERVICE_NAME
```

If restarting it is appropriate:

```bash
systemctl --user restart SERVICE_NAME
```

Only restart the service responsible for the affected functionality.

### 🖆 Reload GNOME Shell

On an X11 GNOME session, pressing `Alt + F2`, entering `r`, and pressing Enter may reload GNOME Shell.

This method is not supported for reloading GNOME Shell in a Wayland session.

For Wayland, log out and log back in when a complete Shell session restart is required.

### 🖆 Log Out and Log Back In

A fresh session can ensure that desktop components reload their configuration.

Before logging out, save open work and close applications that may contain unsaved data.

# 🗁 Troubleshooting Reset Problems

### 🖆 Key Does Not Exist

If a reset returns an error indicating that a key is unavailable, inspect the schema:

```bash
gsettings list-keys SCHEMA
```

Possible causes include:

* Incorrect schema name.
* Incorrect key name.
* Different GNOME version.
* Missing application or extension.
* Schema not installed.

Use the exact schema and key names reported by the installed system.

### 🖆 Schema Does Not Exist

Inspect available schemas:

```bash
gsettings list-schemas | grep -i KEYWORD
```

For extension settings, verify that the extension is installed and that its schema files are available.

### 🖆 Setting Changes Back Automatically

A setting may be controlled by:

* A GNOME extension.
* A startup application.
* A configuration management tool.
* A system administrator policy.
* A login script.
* A desktop environment component.

Check whether the value changes again after logging in or restarting the affected component.

### 🖆 Setting Cannot Be Changed

Inspect the key's writability:

```bash
gsettings writable SCHEMA KEY
```

If the result is `false`, the key may be locked by a system administrator or controlled by a configuration policy.

Check for system-level dconf configuration:

```text
/etc/dconf/db/
```

System administrators can enforce settings through dconf profiles and lock files.

### 🖆 Changes Do Not Appear in the Interface

First, verify the effective value:

```bash
gsettings get SCHEMA KEY
```

Then inspect whether the relevant application or extension is running.

If necessary, restart the affected application or start a new desktop session.

Also check whether the interface is controlled by a different configuration key.

### 🖆 dconf Reset Does Not Restore the Expected Value

A reset removes the user-stored value, but the resulting effective value may be affected by:

* The schema default.
* System-wide dconf configuration.
* Locked settings.
* Application-specific behavior.

Inspect the schema default:

```bash
gsettings get-default SCHEMA KEY
```

Inspect the effective value:

```bash
gsettings get SCHEMA KEY
```

If the values differ, investigate system policy and other configuration sources.

# 🗁 Safe Resetting Workflow

### 🖆 Recommended Procedure

Use this sequence when troubleshooting an individual setting:

```mermaid
flowchart TD
    A[Identify the Problem] --> B[Find the Relevant Schema]
    B --> C[Find the Setting Key]
    C --> D[Inspect Current Value]
    D --> E[Inspect Default Value]
    E --> F[Back Up Relevant Configuration]
    F --> G[Reset Individual Key]
    G --> H[Verify Effective Value]
    H --> I[Restart Affected Component if Needed]
    I --> J[Test the Desktop Behavior]
```

### 🖆 Practical Command Sequence

For a hypothetical interface setting:

```bash
SCHEMA="org.gnome.desktop.interface"
KEY="clock-show-date"
```

Inspect the current value:

```bash
gsettings get "$SCHEMA" "$KEY"
```

Inspect the default value:

```bash
gsettings get-default "$SCHEMA" "$KEY"
```

Check whether the key is writable:

```bash
gsettings writable "$SCHEMA" "$KEY"
```

Reset the key:

```bash
gsettings reset "$SCHEMA" "$KEY"
```

Verify the resulting value:

```bash
gsettings get "$SCHEMA" "$KEY"
```

This sequence keeps the operation limited to one setting.

### 🖆 When to Use gsettings and dconf

| Requirement | Recommended tool |
|---|---|
| Read a setting | `gsettings get` |
| Read its default | `gsettings get-default` |
| Check its type or range | `gsettings range` |
| Check whether it is writable | `gsettings writable` |
| Set a value | `gsettings set` |
| Reset one key | `gsettings reset` |
| Inspect stored values in a directory | `dconf dump` |
| Reset one stored key | `dconf reset` |
| Reset a complete configuration directory | `dconf reset -f` |
| Back up a configuration directory | `dconf dump` |
| Restore a configuration directory | `dconf load` |

Use GSettings for normal preference management. Use dconf when you need to inspect, export, restore, or reset lower-level configuration paths.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Interface Preferences

List the available keys:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Inspect these settings:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
```

Record their current values.

### 🖆 Exercise: Reset One Clock Preference

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Reset it:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

Verify the effective value:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Observe the desktop clock.

### 🖆 Exercise: Back Up and Restore Interface Settings

Create a backup:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/interface-backup.dconf
```

Inspect the backup:

```bash
cat ~/interface-backup.dconf
```

Restore it:

```bash
dconf load /org/gnome/desktop/interface/ \
    < ~/interface-backup.dconf
```

Verify that the original custom preferences are restored.

### 🖆 Exercise: Reset an Extension Preference

List extension schemas:

```bash
gsettings list-schemas | grep org.gnome.shell.extensions
```

Choose an installed extension and inspect its keys:

```bash
gsettings list-keys EXTENSION_SCHEMA
```

Inspect one key:

```bash
gsettings get EXTENSION_SCHEMA KEY
```

Back up the extension's dconf directory if applicable, then reset the individual key:

```bash
gsettings reset EXTENSION_SCHEMA KEY
```

Verify the result.

### 🖆 Exercise: Compare gsettings and dconf

Inspect a setting using GSettings:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Inspect its stored dconf value:

```bash
dconf read /org/gnome/desktop/interface/clock-show-date
```

Compare the results.

If dconf returns no value, the setting may be using its schema default rather than an explicit user-stored value.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of resetting individual GNOME settings?
2. What is the difference between GSettings and dconf?
3. What is a GSettings schema?
4. What is a GSettings key?
5. How can you list available schemas?
6. How can you list keys in a schema?
7. How can you inspect the current value of a setting?
8. How can you inspect a setting's default value?
9. What does `gsettings reset` do?
10. Does resetting a key necessarily set it to `false`?
11. How can you reset an individual dconf key?
12. What does `dconf reset -f` do?
13. Why should you inspect a dconf directory before resetting it?
14. How can you back up interface preferences?
15. How can you restore a dconf backup?
16. How can you inspect GNOME extension schemas?
17. Does resetting extension settings uninstall the extension?
18. Why might a setting be locked?
19. Why might a setting return to its previous value?
20. Why might a reset not immediately change the interface?
21. Which tool is generally recommended for normal GNOME preference management?
22. Why should you avoid resetting the entire GNOME configuration when only one setting is broken?

### 🖆 Answers

1. It restores a specific preference without unnecessarily changing unrelated desktop configuration.
2. GSettings is the configuration API; dconf is a configuration storage system commonly used as its backend.
3. A schema defines a group of related settings.
4. A key represents one configuration option within a schema.
5. Use `gsettings list-schemas`.
6. Use `gsettings list-keys SCHEMA`.
7. Use `gsettings get SCHEMA KEY`.
8. Use `gsettings get-default SCHEMA KEY`.
9. It removes the user's explicit value and restores the schema default, subject to applicable system configuration.
10. No. It restores the schema default, which may be a different value.
11. Use `dconf reset PATH`.
12. It resets all user-stored values beneath the specified dconf directory.
13. A directory reset can affect many unrelated preferences.
14. Use `dconf dump /org/gnome/desktop/interface/ > backup.dconf`.
15. Use `dconf load PATH < backup.dconf`.
16. Use `gsettings list-schemas | grep org.gnome.shell.extensions`.
17. No. It resets configuration values, not the installed extension.
18. A system administrator may enforce the setting through dconf policy or locks.
19. An extension, startup script, application, or system policy may be changing it again.
20. The affected application or desktop component may need to reload its configuration.
21. GSettings.
22. A broad reset can remove useful custom preferences and introduce additional problems.

# 🗁 Key Takeaways

* GNOME settings are organized into schemas and keys.
* GSettings provides a convenient interface for managing individual preferences.
* dconf provides lower-level access to stored configuration values.
* `gsettings reset SCHEMA KEY` restores one setting to its default.
* `dconf reset PATH` resets one stored value.
* `dconf reset -f PATH` resets all user-stored values beneath a directory.
* A reset does not uninstall themes or extensions.
* Extension preferences may use dedicated schemas and dconf paths.
* Back up configuration before performing broader resets.
* A setting may be controlled by system policies or other applications.
* Some changes require restarting an application or beginning a new desktop session.
* Reset only the configuration area relevant to the problem.

# 🗁 Further Reading

* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [gsettings Manual](https://manpages.ubuntu.com/manpages/latest/en/man1/gsettings.1.html)
* [dconf Manual](https://manpages.ubuntu.com/manpages/latest/en/man1/dconf.1.html)
* [dconf Documentation](https://wiki.gnome.org/Projects/dconf)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
