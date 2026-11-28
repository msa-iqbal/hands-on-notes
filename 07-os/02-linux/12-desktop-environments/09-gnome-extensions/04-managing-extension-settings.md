# Managing GNOME Extension Settings

GNOME extensions often provide configurable options that allow users to customize their behavior, appearance, shortcuts, and integration with the desktop environment.

For example, a dock extension may provide settings for icon size, position, autohide behavior, transparency, and application indicators. A system-monitor extension may allow you to select which hardware metrics are displayed.

GNOME provides several ways to manage these settings, including graphical preference windows, command-line utilities, GSettings, and Dconf.

This document explains how to inspect, modify, reset, back up, and restore GNOME extension configurations.

# 🗁 Understanding GNOME extension preferences

An extension can provide its own preferences interface.

Depending on the extension, its settings may include:

* Appearance and theme options.
* Panel and dock behavior.
* Application indicators.
* Keyboard shortcuts.
* Animation and transition effects.
* System monitoring options.
* Workspace behavior.
* Notification settings.
* Position, size, and alignment.
* Integration with other desktop components.

Not every extension provides a preferences interface. Some extensions have fixed behavior or expose configuration through other mechanisms.

# 🗁 Method 1: Opening extension preferences graphically

The GNOME Extensions application and Extension Manager can provide access to extension preferences.

Open Extension Manager:

```bash
flatpak run com.mattjakeman.ExtensionManager
```

Alternatively, open it from the application launcher.

To manage an extension:

1. Navigate to the Installed section.
2. Find the extension you want to configure.
3. Select its preferences or settings control.
4. Modify the available options.
5. Close the preferences window.

The changes are generally saved automatically, although some extensions may require an explicit Apply or Save action.

# 🗁 Method 2: Opening extension preferences from the terminal

GNOME provides the `gnome-extensions prefs` command.

Syntax:

```bash
gnome-extensions prefs EXTENSION_UUID
```

For example:

```bash
gnome-extensions prefs ubuntu-dock@ubuntu.com
```

Another example:

```bash
gnome-extensions prefs user-theme@gnome-shell-extensions.gcampax.github.com
```

This command opens the preferences interface when the extension provides one.

If an extension does not implement preferences, the command may report that no preferences are available.

# 🗁 Finding extension UUIDs

Before managing an extension, identify its UUID.

List installed extensions:

```bash
gnome-extensions list
```

Example:

```text
ubuntu-dock@ubuntu.com
ubuntu-appindicators@ubuntu.com
user-theme@gnome-shell-extensions.gcampax.github.com
```

Inspect a specific extension:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Use the UUID exactly as displayed by GNOME.

# 🗁 Method 3: Understanding GSettings schemas

Many GNOME extensions use GSettings to store their configuration.

GSettings is a configuration API that provides a consistent way for applications and extensions to read and modify settings.

Each setting belongs to a schema.

A schema defines:

* The setting's name.
* Its data type.
* Its default value.
* Its allowed values or range.
* Its description.

For example, an extension may define settings for dock position, icon size, and transparency.

# 🗁 Listing available GSettings schemas

List all available schemas:

```bash
gsettings list-schemas
```

Search for extension-related schemas:

```bash
gsettings list-schemas | grep -i extension
```

Search for a particular extension:

```bash
gsettings list-schemas | grep -i dock
```

The schema name depends on the extension developer.

Do not assume that every extension uses a schema containing its UUID or display name.

# 🗁 Listing keys in an extension schema

Once you identify the schema, list its available keys:

```bash
gsettings list-keys SCHEMA_NAME
```

For example:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

This displays the settings exposed by that schema.

# 🗁 Reading extension settings

Read an individual setting:

```bash
gsettings get SCHEMA_NAME KEY_NAME
```

Example:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Read another setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-fixed
```

The output represents the current stored value.

# 🗁 Viewing all settings in a schema

Use:

```bash
gsettings list-recursively SCHEMA_NAME
```

Example:

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

This displays the keys and their current values.

It is useful when you want to inspect an extension's entire configuration.

# 🗁 Method 4: Changing extension settings with GSettings

Use `gsettings set` to change a configuration value.

Syntax:

```bash
gsettings set SCHEMA_NAME KEY_NAME VALUE
```

For example, change the Ubuntu Dock position:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Change the dock icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

Enable a Boolean setting:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
```

Disable a Boolean setting:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
```

The value must match the data type expected by the schema.

# 🗁 Understanding GSettings data types

Common GSettings types include:

| Type | Description | Example |
|---|---|---|
| `b` | Boolean | `true` |
| `s` | String | `'BOTTOM'` |
| `i` | Signed integer | `48` |
| `u` | Unsigned integer | `100` |
| `d` | Double precision number | `0.75` |
| `as` | Array of strings | `['one', 'two']` |

You can inspect the expected type and range of a setting:

```bash
gsettings range SCHEMA_NAME KEY_NAME
```

For more detailed information:

```bash
gsettings describe SCHEMA_NAME KEY_NAME
```

Use these commands before changing unfamiliar settings.

# 🗁 Method 5: Understanding extension-specific schemas

Some extensions use relocatable GSettings schemas.

A relocatable schema does not have a fixed path in its schema definition. Instead, the extension supplies a configuration path when accessing the settings.

This means that the schema may not appear in `gsettings list-schemas` in the same way as a fixed-path schema.

You can inspect an extension's files to understand its configuration structure.

User-installed extensions are normally stored under:

```text
~/.local/share/gnome-shell/extensions/
```

System-installed extensions are commonly stored under:

```text
/usr/share/gnome-shell/extensions/
```

Inspect an extension directory:

```bash
ls -la ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/
```

Look for a `schemas` directory:

```bash
ls -la ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/schemas/
```

A schema directory may contain:

```text
schemas/
├── org.example.extension.gschema.xml
└── gschemas.compiled
```

The XML file defines the schema, while `gschemas.compiled` contains the compiled schema data.

# 🗁 Reading extension schema definitions

Inspect the schema XML:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/schemas/org.example.extension.gschema.xml
```

Look for elements such as:

* `schema`
* `key`
* `default`
* `summary`
* `description`

Example schema definition:

```xml
<schemalist>
  <schema id="org.example.extension" path="/org/example/extension/">
    <key name="show-indicator" type="b">
      <default>true</default>
      <summary>Show indicator</summary>
      <description>Controls indicator visibility.</description>
    </key>
  </schema>
</schemalist>
```

This example defines a Boolean setting named `show-indicator`.

Its default value is `true`.

# 🗁 Method 6: Managing extension settings with Dconf

Dconf is a configuration storage system used by GNOME applications and desktop components.

Some extension settings are stored under paths within the Dconf database.

A common extension configuration path is:

```text
/org/gnome/shell/extensions/
```

The exact path depends on the extension.

# 🗁 Installing Dconf Editor

Install Dconf Editor on Ubuntu:

```bash
sudo apt update
sudo apt install dconf-editor
```

Launch it:

```bash
dconf-editor
```

You can browse configuration paths and inspect available settings.

Be careful when changing unfamiliar values because Dconf Editor exposes low-level configuration.

# 🗁 Inspecting extension configuration with Dconf

List the available Dconf keys under the GNOME extension configuration path:

```bash
dconf list /org/gnome/shell/extensions/
```

Inspect a specific extension path:

```bash
dconf list /org/gnome/shell/extensions/dash-to-dock/
```

Read a value:

```bash
dconf read /org/gnome/shell/extensions/dash-to-dock/dock-position
```

Write a value:

```bash
dconf write /org/gnome/shell/extensions/dash-to-dock/dock-position "'BOTTOM'"
```

The exact path and value type must match the extension's configuration schema.

GSettings is generally the preferred interface when a setting is exposed through a GSettings schema. Dconf is useful when inspecting or managing the underlying configuration database directly.

# 🗁 Method 7: Resetting individual extension settings

You can restore an individual setting to its schema default using GSettings.

Syntax:

```bash
gsettings reset SCHEMA_NAME KEY_NAME
```

Example:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-position
```

Reset every key in a schema:

```bash
gsettings reset-recursively SCHEMA_NAME
```

Example:

```bash
gsettings reset-recursively org.gnome.shell.extensions.dash-to-dock
```

This restores the settings covered by that schema to their default values.

It does not uninstall the extension or remove its installation files.

# 🗁 Resetting extension settings with Dconf

You can reset an individual Dconf key:

```bash
dconf reset /org/gnome/shell/extensions/dash-to-dock/dock-position
```

Reset an entire extension configuration path:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

The `-f` option resets the keys under the specified path.

Use the exact extension path. Resetting a broad configuration directory can remove settings for multiple extensions.

# 🗁 Method 8: Backing up extension settings

Before making substantial configuration changes, create a backup.

Dconf provides a convenient way to export configuration.

Back up all GNOME extension settings:

```bash
dconf dump /org/gnome/shell/extensions/ > ~/gnome-extensions-backup.ini
```

Inspect the backup:

```bash
cat ~/gnome-extensions-backup.ini
```

The file contains the exported configuration for the selected Dconf path.

You can also back up the installed user extension files:

```bash
tar -czf ~/gnome-extensions-files-backup.tar.gz \
-C ~/.local/share/gnome-shell extensions
```

The configuration backup and extension files backup serve different purposes:

* Dconf backup preserves settings stored under the selected path.
* File backup preserves extension files installed in the user extension directory.

Neither backup automatically includes every possible extension setting or system-wide extension file.

# 🗁 Restoring extension settings

Restore the Dconf configuration:

```bash
dconf load /org/gnome/shell/extensions/ < ~/gnome-extensions-backup.ini
```

This imports the saved settings under the specified path.

To restore the user extension files from a backup:

```bash
tar -xzf ~/gnome-extensions-files-backup.tar.gz \
-C ~/.local/share/gnome-shell/
```

The restored files should have the correct ownership and directory structure.

After restoring extension files, verify that GNOME recognizes them:

```bash
gnome-extensions list
```

Enable an extension if necessary:

```bash
gnome-extensions enable EXTENSION_UUID
```

# 🗁 Troubleshooting extension preference problems

**Preferences window does not open**

Possible causes:

* The extension does not provide a preferences interface.
* Its preferences implementation contains an error.
* Required dependencies are missing.
* The extension is incompatible with the installed GNOME version.

Inspect the extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Try opening its preferences from the terminal:

```bash
gnome-extensions prefs EXTENSION_UUID
```

**GSettings schema cannot be found**

Check the available schemas:

```bash
gsettings list-schemas | grep -i KEYWORD
```

Inspect the extension's schema directory:

```bash
ls -la ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/schemas/
```

If the extension includes a schema XML file but lacks a compiled schema, follow the extension's installation instructions to compile or install it correctly.

For a schema directory containing a valid XML definition, compilation can be performed with:

```bash
glib-compile-schemas ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/schemas/
```

Do this only when appropriate for the extension's installation method. Package-managed or developer-managed installations should normally use their documented build or installation procedure.

**Setting changes do not take effect**

Possible causes:

* The extension does not monitor the changed setting dynamically.
* The wrong schema or key was modified.
* The extension is disabled.
* Another extension overrides the same desktop component.
* The extension needs to be reloaded or the session restarted.

Verify the stored value:

```bash
gsettings get SCHEMA_NAME KEY_NAME
```

Inspect the extension state:

```bash
gnome-extensions info EXTENSION_UUID
```

**Extension settings appear to reset**

Possible causes:

* The extension was reinstalled or updated.
* Its configuration schema changed.
* A reset command was executed.
* The extension uses a different Dconf path.
* The extension stores some settings outside GSettings.

Inspect the extension documentation and configuration files to identify where its settings are stored.

# 🗁 Best practices for managing extension settings

* Prefer the extension's own preferences interface when available.
* Inspect GSettings keys before changing values from the terminal.
* Use the correct data type when modifying settings.
* Back up configuration before performing bulk changes.
* Reset individual keys instead of entire configuration trees whenever possible.
* Use Dconf Editor carefully.
* Avoid modifying extension schema files directly unless you understand the extension's implementation.
* Keep configuration backups separate from extension installation backups.
* Check extension compatibility after major GNOME Shell upgrades.

# 🗁 Practical lab: Configuring Ubuntu Dock settings

Use Ubuntu Dock as an example of an extension with configurable settings.

**Step 1: Inspect the extension**

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

**Step 2: List its GSettings keys**

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

**Step 3: Inspect its current settings**

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

**Step 4: Read the dock position**

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

**Step 5: Change the dock position**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

**Step 6: Change the icon size**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

**Step 7: Open the extension preferences**

```bash
gnome-extensions prefs ubuntu-dock@ubuntu.com
```

**Step 8: Back up the extension settings**

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ \
> ~/dash-to-dock-backup.ini
```

**Step 9: Restore the saved settings if needed**

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ \
< ~/dash-to-dock-backup.ini
```

**Step 10: Verify the configuration**

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

# 🗁 Knowledge check

1. What is the purpose of an extension preferences interface?
2. Which command opens an extension's preferences?
3. What is a GSettings schema?
4. Which command lists keys in a schema?
5. How do you read an individual GSettings value?
6. What is the difference between GSettings and Dconf?
7. Where are user-installed extension files normally stored?
8. What is the purpose of `gschemas.compiled`?
9. How do you reset an individual setting?
10. How can you back up all settings under the GNOME extensions Dconf path?
11. Why should you avoid resetting broad configuration paths unnecessarily?
12. What is the difference between backing up extension settings and backing up extension files?

# 🗁 Key takeaways

* GNOME extensions can expose configurable options through graphical preferences.
* The `gnome-extensions prefs` command opens an extension's preferences interface.
* GSettings provides a structured interface for reading and modifying configuration.
* Dconf stores GNOME configuration data and supports exporting and importing settings.
* Extension schemas define available keys, data types, and default values.
* GSettings and Dconf can be used to inspect, modify, and reset extension configuration.
* Backups help preserve customized settings before troubleshooting or changing extensions.
* Extension configuration and extension installation files should be backed up separately.
