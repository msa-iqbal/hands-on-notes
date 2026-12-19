# Listing GNOME Settings Keys

GNOME desktop settings are organized into schemas, and each schema contains individual settings keys. A schema identifies a group of related configuration options, while a key represents one specific setting within that group.

For example, the `org.gnome.desktop.interface` schema contains keys for interface preferences such as the color scheme, font scaling, cursor size, and clock display.

This document explains how to discover available keys, inspect their descriptions and data types, and identify the settings you can manage with `gsettings`.

# 🗁 Understanding schemas and keys

A schema groups related settings:

```text
org.gnome.desktop.interface
```

Individual keys inside this schema include:

```text
color-scheme
cursor-size
enable-animations
font-name
gtk-theme
show-battery-percentage
```

The complete setting path is formed from the schema and key:

```text
org.gnome.desktop.interface color-scheme
```

The schema identifies the configuration group, and the key identifies the individual setting.

# 🗁 Listing all keys in a schema

Use `gsettings list-keys` followed by the schema name:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Example output may include:

```text
color-scheme
cursor-size
cursor-theme
enable-animations
font-name
gtk-theme
icon-theme
show-battery-percentage
text-scaling-factor
```

The exact keys depend on the installed GNOME version and available schemas.

# 🗁 Listing keys from other schemas

You can inspect different configuration areas by specifying their schemas.

**Desktop interface settings:**

```bash
gsettings list-keys org.gnome.desktop.interface
```

**GNOME Shell settings:**

```bash
gsettings list-keys org.gnome.shell
```

**GNOME window manager settings:**

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

**GNOME background settings:**

```bash
gsettings list-keys org.gnome.desktop.background
```

**Ubuntu Dock settings:**

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

The Ubuntu Dock schema is available when the corresponding extension is installed and its schema is registered.

# 🗁 Displaying key descriptions

Use `gsettings describe` to display the description of an individual key:

```bash
gsettings describe org.gnome.desktop.interface enable-animations
```

This provides a human-readable explanation of what the setting controls.

Another example:

```bash
gsettings describe org.gnome.desktop.interface color-scheme
```

Descriptions are useful when a key name is unclear or when you need to understand its purpose before changing it.

# 🗁 Listing keys with their descriptions

You can combine `gsettings list-keys` with a shell loop to display every key alongside its description:

```bash
SCHEMA="org.gnome.desktop.interface"

for KEY in $(gsettings list-keys "$SCHEMA"); do
    echo "Key: $KEY"
    gsettings describe "$SCHEMA" "$KEY"
    echo
done
```

This produces a more readable overview of the schema.

# 🗁 Listing keys with their current values

To inspect each key and its current value, use:

```bash
SCHEMA="org.gnome.desktop.interface"

for KEY in $(gsettings list-keys "$SCHEMA"); do
    printf "%-35s " "$KEY"
    gsettings get "$SCHEMA" "$KEY"
done
```

Example output:

```text
color-scheme                       'prefer-dark'
cursor-size                        24
enable-animations                  true
font-name                          'Ubuntu 11'
gtk-theme                          'Yaru'
text-scaling-factor                1.0
```

The actual values depend on your desktop configuration.

# 🗁 Listing keys with types and ranges

The `gsettings range` command displays the allowed value type or range for a key:

```bash
gsettings range org.gnome.desktop.interface enable-animations
```

Example:

```text
type b
```

Here, `b` represents a Boolean value.

For a string-based setting:

```bash
gsettings range org.gnome.desktop.interface color-scheme
```

For an integer setting:

```bash
gsettings range org.gnome.desktop.interface cursor-size
```

Depending on the key, the output may show a type, an enumeration, or an allowed range.

You can inspect the type and range of every key in a schema:

```bash
SCHEMA="org.gnome.desktop.interface"

for KEY in $(gsettings list-keys "$SCHEMA"); do
    printf "%-35s " "$KEY"
    gsettings range "$SCHEMA" "$KEY"
done
```

# 🗁 Listing keys from relocatable schemas

Some schemas are relocatable. Unlike regular schemas, they do not have a fixed path and require a specific path when accessed.

Check whether a schema has a fixed path:

```bash
gsettings list-relocatable-schemas
```

To list keys from a relocatable schema, supply its path:

```bash
gsettings list-keys SCHEMA_NAME
```

For operations that require a relocatable schema path, use the appropriate `--path` option:

```bash
gsettings --path /example/path get SCHEMA_NAME KEY_NAME
```

The schema and path must correspond to the actual configuration schema. Do not assume that an arbitrary path is valid.

# 🗁 Finding a specific key

You can filter the output of `gsettings list-keys` with standard shell utilities.

Find keys containing the word `theme`:

```bash
gsettings list-keys org.gnome.desktop.interface | grep theme
```

Find keys related to animations:

```bash
gsettings list-keys org.gnome.desktop.interface | grep animation
```

Find keys related to the clock:

```bash
gsettings list-keys org.gnome.desktop.interface | grep clock
```

Use case-insensitive matching when necessary:

```bash
gsettings list-keys org.gnome.desktop.interface | grep -i font
```

# 🗁 Exploring Ubuntu Dock settings

The Ubuntu Dock extension provides many configurable options.

List its available keys:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Find keys related to the Dock position:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -i position
```

Find keys related to auto-hide:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -i auto
```

Find keys related to transparency:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -i transparency
```

Inspect a specific key:

```bash
gsettings describe org.gnome.shell.extensions.dash-to-dock dock-position
```

Check its current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

# 🗁 Exporting a schema's keys to a text file

You can save a list of keys for later reference:

```bash
gsettings list-keys org.gnome.desktop.interface > interface-keys.txt
```

To export keys with their current values:

```bash
SCHEMA="org.gnome.desktop.interface"
OUTPUT="interface-settings.txt"

for KEY in $(gsettings list-keys "$SCHEMA"); do
    printf "%-35s " "$KEY"
    gsettings get "$SCHEMA" "$KEY"
done > "$OUTPUT"
```

Read the generated file:

```bash
cat interface-settings.txt
```

This is useful when documenting configuration or comparing settings across desktop environments.

# 🗁 Practical command reference

| Command | Purpose |
|---|---|
| `gsettings list-keys SCHEMA` | List keys in a schema |
| `gsettings describe SCHEMA KEY` | Display a key's description |
| `gsettings range SCHEMA KEY` | Show the allowed type or range |
| `gsettings get SCHEMA KEY` | Read the current value |
| `gsettings list-schemas` | List available schemas |
| `gsettings list-relocatable-schemas` | List relocatable schemas |

# 🗁 Important considerations

* Schema names and keys are case-sensitive.
* Available keys depend on installed applications, GNOME components, extensions, and software versions.
* An extension's schema may not be available until the extension is installed and its schema is registered.
* `gsettings list-keys` displays keys, not their current values.
* Use `gsettings range` to understand acceptable values before changing a setting.
* Some settings may have application-specific behavior or require restarting an application or desktop session before changes become fully visible.
* Do not modify settings simply because their names appear relevant. Inspect their descriptions, types, ranges, and current values first.

# 🗁 Knowledge check

1. What is the difference between a schema and a key?
2. Which command lists all keys inside a schema?
3. How can you inspect the description of a specific key?
4. Which command displays the allowed type or range of a setting?
5. How can you list all Ubuntu Dock configuration keys?
6. How can you display every key with its current value?

# 🗁 Practical exercises

1. List all keys in `org.gnome.desktop.interface`.
2. Find every key containing `font`.
3. Inspect the description of `enable-animations`.
4. Check the allowed range of `cursor-size`.
5. List all keys in `org.gnome.shell`.
6. Export the current interface settings to a text file.
7. List Ubuntu Dock keys and identify settings related to auto-hide and transparency.

# 🗁 Key takeaways

* GNOME settings are organized into schemas containing individual keys.
* `gsettings list-keys` discovers the keys available in a schema.
* `gsettings describe` explains what a key controls.
* `gsettings range` identifies acceptable value types and ranges.
* Combining `gsettings` with shell utilities makes configuration discovery and documentation easier.
* Understanding a key before modifying it helps prevent incorrect configuration changes.
