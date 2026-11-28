# Introduction to GSettings

GSettings is a configuration system used by GNOME and many Linux desktop applications to store, retrieve, and manage application and desktop environment settings.

It provides a standardized interface for accessing configuration values such as:

* Desktop appearance.
* Window management behavior.
* Keyboard shortcuts.
* Application preferences.
* GNOME Shell configuration.
* Power management preferences.
* Interface behavior.

GSettings is commonly managed through the `gsettings` command-line utility and application programming interfaces provided by GLib.

# 🗁 What Is GSettings?

GSettings is a high-level configuration API provided by GLib.

It allows applications to define settings using schemas and access their values through a consistent interface.

For example, GNOME uses GSettings to manage desktop preferences.

You can inspect the current clock format using:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Example output:

```text
'24h'
```

You can change the clock format:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

Restore the default value:

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

These commands demonstrate how GSettings provides a consistent way to inspect and modify desktop configuration.

# 🗁 Understand the Relationship Between GSettings and dconf

GSettings and dconf are closely related, but they serve different purposes.

**GSettings**

GSettings is the configuration API and schema-based settings interface used by applications.

It provides:

* Schema definitions.
* Data types.
* Default values.
* Validation.
* A consistent application interface.
* Backend-independent configuration access.

**dconf**

dconf is a configuration storage system commonly used as the backend for GSettings on GNOME desktops.

It stores configuration values and provides low-level tools for accessing them.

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

Applications normally interact with GSettings rather than directly modifying dconf databases.

# 🗁 Understand GSettings Schemas

A GSettings schema defines the settings supported by an application or desktop component.

A schema typically describes:

* Schema identifier.
* Setting keys.
* Data types.
* Default values.
* Descriptions.
* Optional validation constraints.

For example, the schema:

```text
org.gnome.desktop.interface
```

contains settings related to the GNOME desktop interface.

Some keys include:

```text
clock-format
color-scheme
cursor-size
cursor-theme
enable-animations
font-name
icon-theme
show-battery-percentage
```

The available keys depend on the installed GNOME and schema versions.

# 🗁 Understand Schema IDs and Setting Keys

GSettings uses two important identifiers:

**Schema ID**

A schema ID identifies a collection of related settings.

Example:

```text
org.gnome.desktop.interface
```

**Setting Key**

A setting key identifies an individual configuration value within a schema.

Example:

```text
clock-format
```

Together, they identify a specific setting:

```text
org.gnome.desktop.interface clock-format
```

The general command structure is:

```bash
gsettings COMMAND SCHEMA KEY [VALUE]
```

For example:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Here:

* `gsettings` invokes the configuration utility.
* `get` retrieves a value.
* `org.gnome.desktop.interface` identifies the schema.
* `clock-format` identifies the key.

# 🗁 Check Whether GSettings Is Available

Ubuntu normally includes GSettings through its GNOME and GLib components.

Check whether the command is available:

```bash
command -v gsettings
```

Inspect its version:

```bash
gsettings --version
```

Display command help:

```bash
gsettings --help
```

If the command is missing, install the package that provides it:

```bash
sudo apt update
sudo apt install libglib2.0-bin
```

The package provides GLib command-line utilities, including `gsettings`.

# 🗁 Understand Common GSettings Commands

The `gsettings` utility provides several commands for inspecting and modifying configuration.

| Command | Purpose |
|---|---|
| `list-schemas` | List available schemas |
| `list-relocatable-schemas` | List relocatable schemas |
| `list-keys` | List keys in a schema |
| `list-recursively` | Display schema settings and values |
| `get` | Read a setting |
| `set` | Change a setting |
| `reset` | Restore a setting's default value |
| `reset-recursively` | Reset settings within a schema |
| `range` | Display the allowed range of a key |
| `writable` | Check whether a key can be modified |
| `monitor` | Monitor setting changes |

Display the available commands:

```bash
gsettings help
```

Get help for a specific command:

```bash
gsettings help set
```

# 🗁 List Available Schemas

A schema represents a group of related configuration settings.

List all installed schemas:

```bash
gsettings list-schemas
```

Filter GNOME-related schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

Find schemas related to desktop appearance:

```bash
gsettings list-schemas | grep -Ei 'interface|appearance|shell'
```

Example schema identifiers include:

```text
org.gnome.desktop.interface
org.gnome.desktop.wm.preferences
org.gnome.mutter
org.gnome.shell
org.gnome.settings-daemon.plugins.power
```

The exact list depends on the installed packages and desktop environment.

# 🗁 Read a Setting

Use the `get` command to retrieve a configuration value.

Syntax:

```bash
gsettings get SCHEMA KEY
```

Example:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Possible output:

```text
true
```

Another example:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

Possible output:

```text
24
```

The output type depends on the schema definition.

# 🗁 Change a Setting

Use the `set` command to change a configuration value.

Syntax:

```bash
gsettings set SCHEMA KEY VALUE
```

Example: Disable desktop animations.

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Example: Enable desktop animations.

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

Example: Change the clock format.

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

Example: Enable the battery percentage indicator.

```bash
gsettings set org.gnome.desktop.interface show-battery-percentage true
```

Use the value type required by the schema. Boolean values, strings, numbers, arrays, and other supported types must follow their expected GVariant representation.

# 🗁 Reset a Setting

The `reset` command restores an individual setting to its schema-defined default value.

Syntax:

```bash
gsettings reset SCHEMA KEY
```

Example:

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

Reset the animation setting:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

A reset does not necessarily restore a distribution-specific value if that value is supplied through a separate system-wide configuration or override.

# 🗁 Inspect the Allowed Range of a Setting

The `range` command displays the supported value range or allowed values for a key.

Syntax:

```bash
gsettings range SCHEMA KEY
```

Example:

```bash
gsettings range org.gnome.desktop.interface clock-format
```

Possible output:

```text
enum
'12h'
'24h'
'locale'
```

This indicates that the setting accepts one of the listed enumeration values.

Another example:

```bash
gsettings range org.gnome.desktop.interface cursor-size
```

The result describes the supported numeric range.

Always inspect the allowed range when you are unsure which values a setting accepts.

# 🗁 Check Whether a Setting Is Writable

Some settings cannot be modified by the current user because they are locked by system configuration, policy, or another restriction.

Use:

```bash
gsettings writable SCHEMA KEY
```

Example:

```bash
gsettings writable org.gnome.desktop.interface clock-format
```

Possible results:

```text
true
```

or:

```text
false
```

A result of `true` means the setting is writable through the current GSettings configuration.

A result of `false` means it cannot currently be changed through the normal user-level interface.

# 🗁 Monitor Setting Changes

The `monitor` command watches a setting or schema for changes.

Monitor one key:

```bash
gsettings monitor org.gnome.desktop.interface clock-format
```

Monitor all keys in a schema:

```bash
gsettings monitor org.gnome.desktop.interface
```

Open another terminal and change a setting:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

The monitoring terminal displays the change.

Stop monitoring with:

```text
Ctrl + C
```

This is useful for debugging desktop settings and understanding which configuration values change when you use graphical settings interfaces.

# 🗁 Understand GSettings Data Types

GSettings uses GVariant types to represent configuration values.

Common types include:

| Type | Description | Example |
|---|---|---|
| `b` | Boolean | `true` |
| `s` | String | `'Ubuntu'` |
| `i` | Signed 32-bit integer | `24` |
| `u` | Unsigned 32-bit integer | `100` |
| `d` | Double-precision floating-point number | `1.5` |
| `as` | Array of strings | `['one', 'two']` |
| `a{sv}` | Dictionary of string keys and variant values | `{'key': <'value'>}` |

The schema defines the expected type for each key.

For example:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

The value `false` is a Boolean, not a string.

For a string setting:

```bash
gsettings set org.gnome.desktop.interface clock-format '24h'
```

The value is a string and therefore requires quotation marks.

# 🗁 Understand User-Level Configuration

GSettings normally manages settings for the current user.

For example:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

changes the current user's configuration rather than automatically changing the preference for every account on the system.

Different user accounts can maintain different desktop preferences.

System administrators can also configure system-wide defaults and mandatory settings through supported dconf configuration mechanisms.

# 🗁 Understand When Changes Take Effect

Many GSettings changes take effect immediately.

For example:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

The clock format may update without restarting the desktop session.

However, some applications read settings only when they start or may need to reload their configuration.

Other settings may require:

* Restarting the affected application.
* Logging out and logging back in.
* Restarting a desktop component.
* Restarting the graphical session.

The behavior depends on the application and the setting being modified.

# 🗁 Understand Common GSettings Errors

| Error | Possible cause | Solution |
|---|---|---|
| `No such schema` | Schema is not installed or schema ID is incorrect | Check installed schemas |
| `No such key` | Key does not exist in the selected schema | List the schema's keys |
| `Invalid type` | Value does not match the expected data type | Inspect the schema and use the correct type |
| `Value out of range` | Value is outside the permitted range | Use `gsettings range` |
| `The key is not writable` | Setting is locked or otherwise restricted | Check writability and system policies |
| Command not found | GSettings utilities are unavailable | Install `libglib2.0-bin` |

Useful diagnostic commands:

```bash
gsettings list-schemas
gsettings list-keys org.gnome.desktop.interface
gsettings writable org.gnome.desktop.interface clock-format
gsettings range org.gnome.desktop.interface clock-format
```

# 🗁 Practical Lab

**Objective:** Use GSettings to inspect, modify, monitor, and reset GNOME desktop preferences.

**STEP 1: VERIFY GSETTINGS**

```bash
command -v gsettings
gsettings --version
```

**STEP 2: LIST GNOME SCHEMAS**

```bash
gsettings list-schemas | grep '^org.gnome'
```

**STEP 3: INSPECT THE INTERFACE SCHEMA**

```bash
gsettings list-keys org.gnome.desktop.interface
```

**STEP 4: READ THE ANIMATION SETTING**

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

**STEP 5: DISABLE ANIMATIONS**

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

**STEP 6: VERIFY THE CHANGE**

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

**STEP 7: INSPECT THE CLOCK FORMAT**

```bash
gsettings get org.gnome.desktop.interface clock-format
```

**STEP 8: CHANGE THE CLOCK FORMAT**

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

**STEP 9: INSPECT THE ALLOWED VALUES**

```bash
gsettings range org.gnome.desktop.interface clock-format
```

**STEP 10: RESET THE CLOCK FORMAT**

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

**STEP 11: MONITOR SETTING CHANGES**

Open a terminal and run:

```bash
gsettings monitor org.gnome.desktop.interface
```

In another terminal, change the animation setting and observe the output.

Stop monitoring with `Ctrl + C`.

**STEP 12: RESTORE THE ANIMATION SETTING**

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

# 🗁 Knowledge Check

1. What is GSettings?
2. Which library provides the GSettings API?
3. What is the difference between GSettings and dconf?
4. What is a GSettings schema?
5. What is a setting key?
6. Which command lists available schemas?
7. How do you retrieve a setting's current value?
8. How do you modify a setting?
9. What does the `reset` command do?
10. How can you inspect the allowed values of a setting?
11. How can you determine whether a key is writable?
12. What is the purpose of the `monitor` command?
13. What is GVariant?
14. Why must configuration values use the correct data type?
15. Why might some settings require an application or session restart?

# 🗁 Key Takeaways

* GSettings is GNOME's schema-based configuration API.
* GLib provides the GSettings implementation.
* dconf is commonly used as the storage backend.
* Schemas organize related configuration keys.
* The `get` command reads a setting.
* The `set` command changes a setting.
* The `reset` command restores a schema-defined default.
* The `range` command inspects supported values.
* The `writable` command checks whether a setting can be modified.
* The `monitor` command watches configuration changes.
* GSettings uses GVariant data types to represent values.
* Most user-level settings apply to the current account.

# 🗁 Further Reading

* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [GVariant Type System](https://docs.gtk.org/glib/struct.Variant.html)
* [GSettings Command-Line Documentation](https://manpages.ubuntu.com/manpages/noble/en/man1/gsettings.1.html)
* [dconf Documentation](https://gitlab.gnome.org/GNOME/dconf)
