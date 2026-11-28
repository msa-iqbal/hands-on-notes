# GSettings Basics

GSettings is the primary configuration API used by GNOME applications and many other applications built with GLib. It provides a structured way to read, modify, monitor, and reset application preferences.

While dconf Editor provides a graphical interface for exploring low-level configuration, the `gsettings` command-line utility allows you to manage configuration directly from the terminal.

Understanding GSettings is useful for:

* Customizing GNOME desktop behavior.
* Managing application preferences.
* Automating desktop configuration.
* Troubleshooting configuration problems.
* Writing scripts that configure Linux desktop environments.
* Understanding how applications store and retrieve settings.

This document covers GSettings architecture, schemas, keys, data types, command syntax, practical configuration examples, and automation techniques.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose of GSettings.
* Explain the relationship between GSettings and dconf.
* Identify schemas, paths, keys, and values.
* List available schemas and configuration keys.
* Read, modify, and reset settings.
* Inspect setting descriptions and default values.
* Work with different configuration data types.
* Monitor configuration changes.
* Automate desktop configuration using shell scripts.
* Troubleshoot common GSettings problems.

# 🗁 What Is GSettings?

GSettings is a configuration API provided by GLib.

It allows applications to define and manage preferences through a consistent interface.

Instead of implementing their own configuration storage mechanisms, applications can use GSettings to:

* Define available configuration options.
* Assign data types to settings.
* Specify default values.
* Validate configuration values.
* Read and modify preferences.
* Monitor configuration changes.
* Organize settings into schemas.

For example, GNOME applications may use GSettings to manage:

* Interface appearance.
* Keyboard shortcuts.
* Window behavior.
* Desktop notifications.
* Application preferences.
* File manager behavior.
* Accessibility options.

GSettings separates the application's configuration interface from its underlying storage backend.

# 🗁 GSettings Architecture

GSettings uses schemas to define available configuration settings.

A schema describes a group of related keys, including their data types and default values.

Applications access these settings through the GSettings API.

On standard GNOME installations, dconf is commonly used as the configuration backend.

### 🖆 Architecture Overview

```mermaid
flowchart TD
    A[GNOME Application] --> B[GSettings API]
    B --> C[Configuration Schema]
    C --> D[Configuration Keys]
    B --> E[Configuration Backend]
    E --> F[dconf]
    F --> G[dconf Database]
    H[gsettings CLI] --> B
    I[dconf Editor] --> F
```

### 🖆 Main Components

| Component | Responsibility |
|---|---|
| Application | Uses configuration preferences |
| GSettings API | Provides configuration operations |
| Schema | Defines related configuration keys |
| Key | Represents an individual setting |
| Value | Stores the current setting value |
| Backend | Provides configuration storage |
| dconf | Common GNOME configuration backend |
| gsettings | Command-line interface for GSettings |

### 🖆 GSettings and dconf

GSettings and dconf are related but different components.

**GSettings** provides a schema-aware API for managing configuration.

**dconf** provides a configuration storage system and lower-level access to stored values.

For example, the following command uses GSettings:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

The equivalent low-level dconf command is:

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

GSettings understands the schema and expected data type. The dconf command accesses the stored value using its configuration path.

# 🗁 Installing and Checking GSettings

GSettings is part of the GLib ecosystem and is normally available on Ubuntu desktop installations.

### 🖆 Check the Command

```bash
gsettings --version
```

Display available command options:

```bash
gsettings --help
```

### 🖆 Check the Installed Package

The command-line utility is provided by the GLib utilities package on Ubuntu.

Check whether it is installed:

```bash
dpkg -l libglib2.0-bin
```

Install it if necessary:

```bash
sudo apt update
sudo apt install libglib2.0-bin
```

### 🖆 Verify GSettings Availability

Run:

```bash
gsettings list-schemas
```

If the command returns a list of schemas, GSettings is available and can access the registered configuration schemas in the current environment.

# 🗁 Understanding GSettings Schemas

A schema defines a group of related configuration keys.

Each schema has a unique identifier.

For example:

```text
org.gnome.desktop.interface
```

This schema contains settings related to the GNOME desktop interface.

Another example:

```text
org.gnome.desktop.wm.preferences
```

This schema contains window manager preferences.

### 🖆 Schema Naming

Schema identifiers commonly use reverse-domain-style naming.

For example:

```text
org.gnome.desktop.interface
```

Its components identify:

* `org`: Organization namespace.
* `gnome`: GNOME project.
* `desktop`: Desktop configuration area.
* `interface`: Specific configuration group.

Schema identifiers are not necessarily filesystem paths.

### 🖆 List Available Schemas

Use:

```bash
gsettings list-schemas
```

This displays the schemas available to the current GSettings environment.

To search for GNOME-related schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

To find schemas related to applications:

```bash
gsettings list-schemas | grep application
```

### 🖆 Inspect a Schema

GSettings provides commands for listing and describing schema settings.

For example:

```bash
gsettings list-keys org.gnome.desktop.interface
```

This displays all keys belonging to the specified schema.

To inspect a schema's relocatable status and path information, use:

```bash
gsettings list-relocatable-schemas
```

This command lists schemas that can be associated with different paths.

# 🗁 Understanding Configuration Keys

A key represents one individual configuration setting within a schema.

For example:

```text
org.gnome.desktop.interface
```

is the schema, while:

```text
enable-animations
```

is a key.

Together, they identify a specific setting:

```text
org.gnome.desktop.interface enable-animations
```

### 🖆 List Keys in a Schema

```bash
gsettings list-keys org.gnome.desktop.interface
```

Example output may include:

```text
color-scheme
cursor-theme
enable-animations
font-name
icon-theme
text-scaling-factor
```

The exact list depends on the installed GNOME and GLib versions.

### 🖆 Inspect a Key Description

Use:

```bash
gsettings describe org.gnome.desktop.interface enable-animations
```

This displays the description defined for the key in its schema.

### 🖆 Inspect the Key Type

Use:

```bash
gsettings range org.gnome.desktop.interface enable-animations
```

For a Boolean key, the accepted range is:

```text
type b
```

The `b` indicates a Boolean data type.

# 🗁 Reading Configuration Values

The `get` command reads the current value of a configuration key.

### 🖆 Basic Syntax

```bash
gsettings get SCHEMA KEY
```

Where:

* `SCHEMA` is the schema identifier.
* `KEY` is the configuration key.

### 🖆 Read a Boolean Setting

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Example output:

```text
true
```

### 🖆 Read a String Setting

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Example output:

```text
'default'
```

### 🖆 Read a Numeric Setting

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Example output:

```text
1.0
```

### 🖆 Read a Window Manager Setting

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

The returned value depends on the current configuration.

# 🗁 Modifying Configuration Values

The `set` command changes a configuration value.

GSettings validates the supplied value against the key's schema.

### 🖆 Basic Syntax

```bash
gsettings set SCHEMA KEY VALUE
```

For example:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

This disables the GNOME interface animation preference.

### 🖆 Modify Boolean Values

Boolean values are:

```text
true
false
```

Example:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

Disable animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

### 🖆 Modify String Values

String values must be quoted.

For example:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

The value must be supported by the schema.

### 🖆 Modify Numeric Values

For a numeric setting:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

This sets the text scaling factor to 1.25.

### 🖆 Verify a Modified Value

After changing a setting, read it again:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

This confirms the stored value.

# 🗁 Understanding GSettings Data Types

GSettings uses the GVariant type system to represent configuration values.

Every key has a defined type.

### 🖆 Common Data Types

| Type | GVariant notation | Example |
|---|---|---|
| Boolean | `b` | `true` |
| Byte | `y` | `0x2a` |
| Signed 16-bit integer | `n` | `10` |
| Unsigned 16-bit integer | `q` | `10` |
| Signed 32-bit integer | `i` | `100` |
| Unsigned 32-bit integer | `u` | `100` |
| Signed 64-bit integer | `x` | `1000` |
| Unsigned 64-bit integer | `t` | `1000` |
| Double | `d` | `1.25` |
| String | `s` | `'hello'` |
| String array | `as` | `['a', 'b']` |

The schema determines which type a particular key accepts.

### 🖆 Boolean Values

A Boolean represents one of two states:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

### 🖆 String Values

A string stores text:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

### 🖆 Numeric Values

Numeric values represent integers or floating-point numbers.

For example:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.5
```

### 🖆 Array Values

Some settings contain arrays.

An example of GVariant array syntax is:

```text
['value-one', 'value-two']
```

Always inspect the schema before modifying an array-valued key.

### 🖆 Inspect an Accepted Value Range

Use:

```bash
gsettings range SCHEMA KEY
```

For example:

```bash
gsettings range org.gnome.desktop.interface color-scheme
```

The output may indicate an enumeration of supported values.

For unrestricted or complex types, the range output may be less descriptive. Use the schema definition and key description to understand the expected structure.

# 🗁 Resetting Configuration Values

GSettings provides reset operations for restoring default values.

### 🖆 Reset an Individual Key

Basic syntax:

```bash
gsettings reset SCHEMA KEY
```

Example:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

This removes the user's custom value for the key so that the schema's default value applies.

### 🖆 Reset All Keys in a Schema

Use:

```bash
gsettings reset-recursively SCHEMA
```

Example:

```bash
gsettings reset-recursively org.gnome.desktop.interface
```

This resets user-modified keys in the specified schema and its applicable child schemas.

Use this operation carefully because it may remove several custom preferences.

### 🖆 Compare Current and Default Values

Read the current value:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Read the schema's default value:

```bash
gsettings get-default org.gnome.desktop.interface enable-animations
```

This helps determine whether the current value differs from the default.

# 🗁 Monitoring Configuration Changes

GSettings can monitor changes to configuration keys.

This is useful when troubleshooting applications or developing software that responds to configuration updates.

### 🖆 Monitor a Specific Key

Use:

```bash
gsettings monitor org.gnome.desktop.interface enable-animations
```

The command remains active and reports changes to the selected key.

Open another terminal and execute:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

The monitoring terminal should report the change.

### 🖆 Monitor All Keys in a Schema

```bash
gsettings monitor org.gnome.desktop.interface
```

This monitors changes across the specified schema.

Stop monitoring with:

```text
Ctrl + C
```

### 🖆 Practical Monitoring Workflow

```mermaid
flowchart TD
    A[Start GSettings Monitor] --> B[Wait for Configuration Change]
    B --> C[Change a Setting]
    C --> D[Receive Change Notification]
    D --> E[Inspect New Value]
    E --> F[Stop Monitoring]
```

# 🗁 Useful GSettings Commands

The following commands cover common configuration operations.

| Command | Purpose |
|---|---|
| `gsettings list-schemas` | List available schemas |
| `gsettings list-relocatable-schemas` | List relocatable schemas |
| `gsettings list-keys SCHEMA` | List keys in a schema |
| `gsettings list-recursively SCHEMA` | List keys and values recursively |
| `gsettings get SCHEMA KEY` | Read a value |
| `gsettings set SCHEMA KEY VALUE` | Modify a value |
| `gsettings reset SCHEMA KEY` | Reset one key |
| `gsettings reset-recursively SCHEMA` | Reset a schema recursively |
| `gsettings get-default SCHEMA KEY` | Read the default value |
| `gsettings describe SCHEMA KEY` | Display the key description |
| `gsettings range SCHEMA KEY` | Display the accepted value range |
| `gsettings writable SCHEMA KEY` | Check whether a key is writable |
| `gsettings monitor SCHEMA [KEY]` | Monitor configuration changes |

For a complete list of available options:

```bash
gsettings --help
```

# 🗁 Practical GNOME Configuration Examples

The following examples demonstrate how GSettings can be used to configure common GNOME preferences.

The availability of individual keys depends on the installed GNOME version and schemas.

### 🖆 Disable Desktop Animations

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

### 🖆 Prefer a Dark Color Scheme

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Prefer a light color scheme:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

Applications must support the color-scheme preference to respond to it.

### 🖆 Change Text Scaling

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

### 🖆 Inspect Window Focus Behavior

Read the current focus mode:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

Inspect its accepted values:

```bash
gsettings range org.gnome.desktop.wm.preferences focus-mode
```

Only assign a value supported by the schema.

### 🖆 Inspect Desktop Notification Preferences

List the available keys:

```bash
gsettings list-keys org.gnome.desktop.notifications
```

Read a particular key after identifying it:

```bash
gsettings get org.gnome.desktop.notifications show-banners
```

The key must exist in the installed schema.

# 🗁 Working with Relocatable Schemas

Most GSettings schemas have a fixed path.

However, some schemas are relocatable, meaning they can be associated with different configuration paths.

This is useful when an application manages multiple instances of the same configuration structure.

### 🖆 Fixed-Path Schema

A fixed-path schema has a predefined path.

For example:

```text
org.gnome.desktop.interface
```

Its configuration is associated with a predefined location.

### 🖆 Relocatable Schema

A relocatable schema does not define one fixed path.

The application supplies a path when creating a GSettings object.

List relocatable schemas:

```bash
gsettings list-relocatable-schemas
```

When using the command-line interface with a relocatable schema, provide the required path:

```bash
gsettings list-keys SCHEMA --path PATH
```

For example, the general structure is:

```bash
gsettings get SCHEMA KEY --path /example/configuration/path/
```

The path must be appropriate for the selected schema.

# 🗁 Schema Definitions and Compiled Schemas

GSettings schemas are usually defined in XML files.

These files describe:

* Schema identifiers.
* Configuration paths.
* Key names.
* Data types.
* Default values.
* Descriptions.
* Enumerated values and constraints.

### 🖆 Example Schema Definition

The following simplified example defines a schema with one Boolean setting:

```xml
<schemalist>
  <schema
    id="com.example.desktop"
    path="/com/example/desktop/">

    <key name="enable-feature" type="b">
      <default>true</default>
      <summary>Enable the example feature</summary>
      <description>
        Controls whether the example feature is enabled.
      </description>
    </key>

  </schema>
</schemalist>
```

### 🖆 Schema Compilation

Schema XML files are compiled into binary database files using:

```bash
glib-compile-schemas
```

For example:

```bash
glib-compile-schemas /path/to/schemas/
```

The command generates a compiled schema database named:

```text
gschemas.compiled
```

Applications use compiled schemas to access their configuration definitions efficiently.

### 🖆 Inspect Installed Schema Locations

Common system schema locations include:

```text
/usr/share/glib-2.0/schemas/
/usr/local/share/glib-2.0/schemas/
```

Applications may also provide schemas in application-specific locations.

### 🖆 Why Schema Compilation Matters

If an application installs a new schema but the compiled database is not updated, GSettings may not recognize the new schema.

This can result in errors such as:

```text
No such schema
```

For application developers and package maintainers, compiling schemas is an important part of the installation process.

# 🗁 Automating Configuration with Shell Scripts

GSettings can be integrated into shell scripts to configure a desktop environment consistently.

This is useful for:

* Setting up new Ubuntu installations.
* Applying development workstation preferences.
* Configuring multiple user accounts.
* Reproducing desktop configurations.
* Automating routine customization.

### 🖆 Basic Configuration Script

Create a script:

```bash
nano configure-gnome.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

echo "Configuring GNOME desktop preferences..."

gsettings set org.gnome.desktop.interface enable-animations false

gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'

gsettings set org.gnome.desktop.interface text-scaling-factor 1.0

echo "GNOME configuration completed."
```

Make it executable:

```bash
chmod +x configure-gnome.sh
```

Run it:

```bash
./configure-gnome.sh
```

### 🖆 Validate a Setting Before Modifying It

A more robust script checks whether a key exists and is writable.

```bash
#!/usr/bin/env bash

set -euo pipefail

SCHEMA="org.gnome.desktop.interface"
KEY="enable-animations"

if ! gsettings list-schemas | grep -Fxq "$SCHEMA"; then
    echo "Schema not available: $SCHEMA"
    exit 1
fi

if ! gsettings list-keys "$SCHEMA" | grep -Fxq "$KEY"; then
    echo "Key not available: $KEY"
    exit 1
fi

if [[ "$(gsettings writable "$SCHEMA" "$KEY")" != "true" ]]; then
    echo "Setting is not writable: $KEY"
    exit 1
fi

gsettings set "$SCHEMA" "$KEY" false

echo "Updated $KEY successfully."
```

This approach reduces errors caused by missing schemas, unavailable keys, or locked settings.

# 🗁 Troubleshooting GSettings

### 🖆 Command Not Found

If the terminal displays:

```text
gsettings: command not found
```

Install the required package:

```bash
sudo apt update
sudo apt install libglib2.0-bin
```

### 🖆 No Such Schema

Example:

```text
No such schema 'org.example.application'
```

Possible causes:

* The application is not installed.
* Its schema is unavailable.
* The schema has a different identifier.
* Its schema files have not been compiled.
* The current environment cannot locate the schema.

Find available schemas:

```bash
gsettings list-schemas
```

### 🖆 No Such Key

Example:

```text
No such key 'example-key'
```

List the keys belonging to the schema:

```bash
gsettings list-keys SCHEMA
```

Check the spelling and confirm that the key exists in the installed version.

### 🖆 Value Is Outside the Allowed Range

Example:

```text
The provided value is outside of the valid range
```

Inspect the expected type and range:

```bash
gsettings range SCHEMA KEY
```

Then provide a supported value.

### 🖆 Setting Is Not Writable

Check:

```bash
gsettings writable SCHEMA KEY
```

If the result is `false`, investigate whether the key is locked by system policy or otherwise unavailable for modification.

### 🖆 Changes Are Not Reflected in the Application

Check the stored value:

```bash
gsettings get SCHEMA KEY
```

If the value is correct but the application does not respond:

1. Confirm that the application supports the setting.
2. Restart the affected application if necessary.
3. Check whether the setting requires a new desktop session.
4. Check for application-specific overrides.
5. Verify that you are modifying the correct user account's configuration.

# 🗁 GSettings Best Practices

### 🖆 Inspect Before Modifying

Always inspect a key before changing it.

Useful commands include:

```bash
gsettings describe SCHEMA KEY

gsettings range SCHEMA KEY

gsettings get SCHEMA KEY

gsettings get-default SCHEMA KEY
```

### 🖆 Prefer GSettings for Schema-Aware Changes

Use GSettings when managing settings defined by a schema.

It validates the value against the expected type and range.

Use dconf directly when you specifically need low-level database operations, such as exporting or importing configuration subtrees.

### 🖆 Avoid Unnecessary Recursive Resets

Do not reset an entire schema when you only need to restore one key.

Prefer:

```bash
gsettings reset SCHEMA KEY
```

over:

```bash
gsettings reset-recursively SCHEMA
```

unless a complete schema reset is intentional.

### 🖆 Make Configuration Scripts Idempotent

A configuration script should produce the same desired configuration when executed multiple times.

For example:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Repeatedly setting the same value does not progressively change the configuration.

### 🖆 Account for GNOME Version Differences

Not every GNOME release exposes identical schemas and keys.

Scripts should inspect the available schemas and keys rather than assuming every Ubuntu installation has the same configuration structure.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore GSettings Schemas

1. List all available schemas.
2. Filter the list for `org.gnome`.
3. Identify the `org.gnome.desktop.interface` schema.
4. List its keys.
5. Inspect the description of `enable-animations`.
6. Identify its data type and default value.

Useful commands:

```bash
gsettings list-schemas

gsettings list-keys org.gnome.desktop.interface

gsettings describe org.gnome.desktop.interface enable-animations

gsettings range org.gnome.desktop.interface enable-animations

gsettings get-default org.gnome.desktop.interface enable-animations
```

### 🖆 Exercise: Modify and Reset a Setting

1. Read the current animation setting.
2. Disable animations.
3. Verify the new value.
4. Observe the desktop behavior.
5. Reset the setting.
6. Verify that the default value is restored.

Commands:

```bash
gsettings get org.gnome.desktop.interface enable-animations

gsettings set org.gnome.desktop.interface enable-animations false

gsettings get org.gnome.desktop.interface enable-animations

gsettings reset org.gnome.desktop.interface enable-animations
```

### 🖆 Exercise: Monitor Configuration Changes

1. Open a terminal.
2. Start monitoring `enable-animations`.
3. Open another terminal.
4. Change the setting.
5. Observe the notification in the first terminal.
6. Stop monitoring.

Monitoring command:

```bash
gsettings monitor org.gnome.desktop.interface enable-animations
```

### 🖆 Exercise: Create a GNOME Configuration Script

Create a script that:

* Checks whether a schema exists.
* Checks whether a key exists.
* Checks whether the key is writable.
* Reads the current value.
* Changes the value.
* Displays the resulting value.

Use `enable-animations` as the test setting.

### 🖆 Exercise: Compare GSettings and dconf

Read the same setting using both tools:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

Explain:

* Why both commands can access the same configuration.
* Why GSettings understands schemas.
* Why dconf uses configuration paths.
* When you would prefer one tool over the other.

# 🗁 Knowledge Check

1. What is GSettings?
2. Which library provides GSettings?
3. What is the purpose of a schema?
4. What is the difference between a schema and a key?
5. Which command lists available schemas?
6. Which command displays keys in a schema?
7. How do you read a configuration value?
8. How do you modify a Boolean setting?
9. How do you inspect the accepted value range?
10. What is the purpose of `gsettings monitor`?
11. What is a relocatable schema?
12. What does `gsettings reset-recursively` do?
13. Why are GSettings schemas compiled?
14. What is the relationship between GSettings and dconf?
15. Why should scripts check whether a key exists before modifying it?

# 🗁 Key Takeaways

* GSettings is a configuration API provided by GLib.
* Applications use GSettings to manage structured preferences.
* Schemas define configuration keys, types, descriptions, and default values.
* Each key represents an individual configuration setting.
* The `gsettings` command provides terminal access to configuration.
* `get`, `set`, and `reset` are fundamental configuration operations.
* `range` and `describe` help identify valid values and key descriptions.
* `monitor` makes it possible to observe configuration changes.
* dconf is a common storage backend used by GSettings in GNOME.
* Compiled schemas allow applications to discover their configuration definitions.
* Shell scripts can automate repeatable GNOME configuration tasks.

# 🗁 Further Reading

* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [GVariant Type System](https://docs.gtk.org/glib/struct.Variant.html)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [dconf Project](https://gitlab.gnome.org/GNOME/dconf)
* [GNOME System Administration Guide](https://help.gnome.org/admin/system-admin-guide/stable/)
