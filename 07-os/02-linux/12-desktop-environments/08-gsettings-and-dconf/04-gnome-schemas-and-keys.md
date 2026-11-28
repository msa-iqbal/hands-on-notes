# GNOME Schemas and Keys

GNOME uses GSettings schemas and keys to define, organize, and manage desktop and application configuration.

A schema describes a collection of related settings, while each key represents an individual configurable value within that schema.

Understanding schemas and keys is essential when customizing Ubuntu, automating desktop configuration, troubleshooting GNOME settings, and developing applications that use GSettings.

# 🗁 What Is a GSettings Schema?

A GSettings schema is a structured definition of configuration settings used by an application or desktop component.

It defines information such as:

* Schema identifier.
* Configuration keys.
* Data types.
* Default values.
* Descriptions.
* Allowed values.
* Optional validation constraints.

For example:

```text
org.gnome.desktop.interface
```

This schema defines settings related to the GNOME desktop interface.

Some settings include:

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

The installed schema definitions determine which keys are available.

# 🗁 Understand Schema IDs

A schema ID uniquely identifies a GSettings schema.

GNOME schema IDs commonly use reverse-domain-style naming.

Examples:

```text
org.gnome.desktop.interface
org.gnome.desktop.wm.preferences
org.gnome.mutter
org.gnome.shell
org.gnome.settings-daemon.plugins.power
```

A schema ID helps applications and administrators identify a particular configuration group.

For example:

```bash
gsettings list-keys org.gnome.desktop.interface
```

This command lists the keys defined by the selected schema.

# 🗁 Understand Setting Keys

A setting key identifies an individual configuration value inside a schema.

For example:

```text
Schema: org.gnome.desktop.interface
Key:    clock-format
```

The complete setting is accessed through both identifiers:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Other examples:

| Schema | Key | Purpose |
|---|---|---|
| `org.gnome.desktop.interface` | `clock-format` | Clock display format |
| `org.gnome.desktop.interface` | `enable-animations` | Desktop animations |
| `org.gnome.desktop.interface` | `cursor-size` | Mouse cursor size |
| `org.gnome.desktop.interface` | `icon-theme` | Icon theme |
| `org.gnome.desktop.wm.preferences` | `num-workspaces` | Number of workspaces |
| `org.gnome.mutter` | `dynamic-workspaces` | Dynamic workspace behavior |

Key availability depends on the installed schema version.

# 🗁 Understand the Relationship Between Schema and Key

A schema groups related configuration keys.

For example:

```text
org.gnome.desktop.interface
│
├── clock-format
├── color-scheme
├── cursor-size
├── cursor-theme
├── enable-animations
├── font-name
├── icon-theme
└── show-battery-percentage
```

The schema identifies the configuration group, while each key identifies one setting.

The general structure is:

```text
SCHEMA_ID + KEY
```

Example:

```text
org.gnome.desktop.interface + clock-format
```

# 🗁 Understand GSettings Schema Definition Files

GSettings schemas are defined using XML files.

These files normally use the `.gschema.xml` extension.

A schema definition describes the settings available to an application.

Example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<schemalist>
  <schema id="com.example.MyApplication" path="/com/example/MyApplication/">

    <key name="enable-feature" type="b">
      <default>true</default>
      <summary>Enable application feature</summary>
      <description>
        Controls whether the application feature is enabled.
      </description>
    </key>

    <key name="window-width" type="i">
      <default>900</default>
      <summary>Window width</summary>
      <description>
        Defines the preferred application window width.
      </description>
    </key>

  </schema>
</schemalist>
```

This example defines:

* A schema named `com.example.MyApplication`.
* A Boolean key named `enable-feature`.
* An integer key named `window-width`.
* Default values and descriptions for both keys.

The schema XML file is source configuration, not the database where user preferences are stored.

# 🗁 Understand Schema Compilation

GSettings schema XML files are compiled into a binary database named:

```text
gschemas.compiled
```

The compiled database allows applications to load schema definitions efficiently.

On Ubuntu, schema files are commonly installed under:

```text
/usr/share/glib-2.0/schemas/
```

Inspect the directory:

```bash
ls /usr/share/glib-2.0/schemas/
```

Find schema XML files:

```bash
find /usr/share/glib-2.0/schemas/ -name '*.gschema.xml'
```

Find the compiled schema database:

```bash
find /usr/share/glib-2.0/schemas/ -name 'gschemas.compiled'
```

When installing a custom schema, its XML definition must be compiled before applications can use it.

Compile installed schemas:

```bash
sudo glib-compile-schemas /usr/share/glib-2.0/schemas/
```

This command is normally handled automatically by package installation scripts.

Avoid running it unnecessarily on a production system.

# 🗁 Understand Schema Paths

Some schemas define a fixed configuration path.

For example:

```xml
<schema
  id="com.example.MyApplication"
  path="/com/example/MyApplication/">
```

This associates the schema with a particular dconf path.

The corresponding configuration values may be stored below:

```text
/com/example/MyApplication/
```

A schema with a fixed path is commonly called a non-relocatable schema.

# 🗁 Understand Relocatable Schemas

A relocatable schema does not define a fixed path.

Instead, the application supplies the path when creating a GSettings instance.

Relocatable schemas are useful when an application manages multiple objects with similar settings.

For example, a browser might store separate configuration for multiple profiles or accounts.

A relocatable schema definition can look like this:

```xml
<schemalist>
  <schema id="com.example.MyApplication.Profile">
    <key name="display-name" type="s">
      <default>'Default'</default>
      <summary>Profile display name</summary>
    </key>
  </schema>
</schemalist>
```

Notice that the schema does not include a fixed `path` attribute.

Applications must provide an appropriate path when using a relocatable schema.

List relocatable schemas:

```bash
gsettings list-relocatable-schemas
```

This helps distinguish fixed-path schemas from schemas that require an application-provided path.

# 🗁 Understand GSettings Data Types

Each schema key has a defined data type.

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

The schema determines which type is valid for a particular key.

For example:

```xml
<key name="enable-feature" type="b">
  <default>true</default>
</key>
```

This defines a Boolean setting.

A valid update would be:

```bash
gsettings set com.example.MyApplication enable-feature false
```

A string such as `'false'` would not represent the same Boolean value.

# 🗁 Understand Default Values

Every required GSettings key must define a default value in its schema.

Example:

```xml
<key name="clock-format" type="s">
  <default>'24h'</default>
</key>
```

The default value is:

```text
24h
```

Read the effective setting:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

If no user-specific value has been stored, GSettings normally returns the schema default, subject to applicable system configuration and overrides.

Reset a user value:

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

Resetting removes the explicit user-level override and allows the effective value to come from the applicable defaults and configuration sources.

# 🗁 Understand Enumerated Values

Some schema keys accept a predefined set of values.

For example, the clock format setting supports enumerated values.

Inspect the allowed values:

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

The values can be used with:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

An enumeration prevents applications from accepting arbitrary unsupported values.

# 🗁 Understand Key Constraints

Schema keys can define additional restrictions.

Examples include:

* Minimum numeric value.
* Maximum numeric value.
* Allowed enumeration values.
* Required data type.
* Valid ranges for arrays and other supported types.

For example:

```xml
<key name="cursor-size" type="i">
  <range min="16" max="128"/>
  <default>24</default>
</key>
```

This defines an integer setting with a permitted range from 16 to 128.

Inspect the actual range:

```bash
gsettings range org.gnome.desktop.interface cursor-size
```

The result depends on the installed schema definition.

# 🗁 Understand Key Descriptions

Schema definitions can include summary and description elements.

Example:

```xml
<key name="enable-animations" type="b">
  <default>true</default>
  <summary>Enable animations</summary>
  <description>
    Controls whether desktop interface animations are enabled.
  </description>
</key>
```

These descriptions help developers and administrators understand the purpose of individual keys.

Some graphical configuration tools display this information when browsing settings.

# 🗁 Understand the Relationship Between Schemas and dconf Paths

GSettings identifies a setting using a schema ID and key.

dconf accesses the corresponding stored value through a hierarchical path.

Example:

| GSettings | dconf |
|---|---|
| Schema: `org.gnome.desktop.interface` | `/org/gnome/desktop/interface/` |
| Key: `clock-format` | `clock-format` |
| Complete setting | `/org/gnome/desktop/interface/clock-format` |

Read the setting using GSettings:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Read the stored user value using dconf:

```bash
dconf read /org/gnome/desktop/interface/clock-format
```

For fixed-path schemas, the schema path and key provide the mapping.

Relocatable schemas require an instance path supplied by the application.

# 🗁 Inspect a Schema Using GSettings

List all installed schemas:

```bash
gsettings list-schemas
```

List keys in a specific schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Display all settings and their effective values:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Inspect the allowed range of a key:

```bash
gsettings range org.gnome.desktop.interface clock-format
```

Check whether a key is writable:

```bash
gsettings writable org.gnome.desktop.interface clock-format
```

These commands provide useful information without requiring direct inspection of XML schema definitions.

# 🗁 Find the XML Definition of a Schema

You can search installed schema files to locate the definition of a particular schema.

Example:

```bash
grep -R -n 'org.gnome.desktop.interface' \
  /usr/share/glib-2.0/schemas/
```

Find a specific key:

```bash
grep -R -n 'clock-format' \
  /usr/share/glib-2.0/schemas/
```

Inspect the schema XML file:

```bash
less /usr/share/glib-2.0/schemas/org.gnome.desktop.interface.gschema.xml
```

The exact filename can vary between package versions.

Find the file containing the schema instead of assuming a specific filename:

```bash
find /usr/share/glib-2.0/schemas/ \
  -name '*.gschema.xml' \
  -print
```

# 🗁 Understand GSettings Overrides

System administrators and distribution packages can provide schema overrides.

Overrides can change default values without modifying the original schema definition.

On Ubuntu, override files commonly reside in:

```text
/usr/share/glib-2.0/schemas/
```

They typically use the `.gschema.override` extension.

Example:

```ini
[org.gnome.desktop.interface]
clock-format='12h'
enable-animations=false
```

This example changes the schema defaults for the specified keys.

Overrides are applied during schema compilation.

Recompile the schemas after creating or modifying an override:

```bash
sudo glib-compile-schemas /usr/share/glib-2.0/schemas/
```

Distribution packages may manage these files automatically.

A schema override changes the default value; it is not the same as a mandatory dconf lock.

# 🗁 Understand Schema and Key Naming Conventions

GNOME schemas commonly use reverse-domain-style identifiers.

Examples:

```text
org.gnome.desktop.interface
org.gnome.desktop.wm.preferences
org.gnome.mutter
```

Keys usually use lowercase words separated by hyphens.

Examples:

```text
clock-format
enable-animations
cursor-size
show-battery-percentage
```

Consistent naming makes configuration easier to understand and maintain.

# 🗁 Troubleshoot Schema and Key Problems

| Problem | Possible cause | Recommended solution |
|---|---|---|
| `No such schema` | Schema is not installed or identifier is incorrect | Check `gsettings list-schemas` |
| `No such key` | Key does not exist in the selected schema | Check `gsettings list-keys` |
| Invalid value | Incorrect data type | Inspect the schema definition |
| Value out of range | Value violates schema constraints | Use `gsettings range` |
| Custom schema is unavailable | XML schema has not been compiled | Run `glib-compile-schemas` |
| Schema file cannot be found | Incorrect package or schema location | Search installed schema directories |
| Setting is not writable | System policy or configuration lock | Inspect writability and dconf policy |
| Unexpected default value | Schema override or system configuration | Inspect schema overrides and system defaults |

Useful diagnostic commands:

```bash
gsettings list-schemas
gsettings list-keys org.gnome.desktop.interface
gsettings range org.gnome.desktop.interface clock-format
gsettings writable org.gnome.desktop.interface clock-format
```

# 🗁 Practical Lab

**Objective:** Explore GNOME schemas, keys, data types, defaults, and schema definitions.

**STEP 1: LIST INSTALLED SCHEMAS**

```bash
gsettings list-schemas
```

**STEP 2: FIND THE GNOME INTERFACE SCHEMA**

```bash
gsettings list-schemas | grep 'org.gnome.desktop.interface'
```

**STEP 3: LIST ITS KEYS**

```bash
gsettings list-keys org.gnome.desktop.interface
```

**STEP 4: READ THE CLOCK FORMAT**

```bash
gsettings get org.gnome.desktop.interface clock-format
```

**STEP 5: INSPECT THE ALLOWED VALUES**

```bash
gsettings range org.gnome.desktop.interface clock-format
```

**STEP 6: CHECK KEY WRITABILITY**

```bash
gsettings writable org.gnome.desktop.interface clock-format
```

**STEP 7: DISPLAY ALL INTERFACE SETTINGS**

```bash
gsettings list-recursively org.gnome.desktop.interface
```

**STEP 8: LOCATE THE XML SCHEMA DEFINITION**

```bash
grep -R -n 'org.gnome.desktop.interface' \
  /usr/share/glib-2.0/schemas/
```

**STEP 9: INSPECT THE COMPILED SCHEMA DATABASE**

```bash
ls -lh /usr/share/glib-2.0/schemas/gschemas.compiled
```

**STEP 10: LIST RELOCATABLE SCHEMAS**

```bash
gsettings list-relocatable-schemas
```

**STEP 11: INSPECT THE CORRESPONDING DCONF PATH**

```bash
dconf list /org/gnome/desktop/interface/
```

**STEP 12: RESTORE THE CLOCK FORMAT**

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

# 🗁 Knowledge Check

1. What is a GSettings schema?
2. What is a schema ID?
3. What is a setting key?
4. How do schema IDs and keys work together?
5. What is a `.gschema.xml` file?
6. What is the purpose of `gschemas.compiled`?
7. Where are system-installed schema definitions commonly stored?
8. What is a relocatable schema?
9. How does a relocatable schema differ from a non-relocatable schema?
10. What are GVariant data types?
11. What is the purpose of a schema default value?
12. What is an enumerated setting?
13. How can you inspect the allowed values of a key?
14. What is the purpose of a schema override?
15. How does a GSettings schema relate to a dconf path?

# 🗁 Key Takeaways

* GSettings schemas define groups of related configuration settings.
* Schema IDs identify configuration groups.
* Keys identify individual settings inside schemas.
* Schema XML files define data types, defaults, descriptions, and constraints.
* Schema definitions are compiled into `gschemas.compiled`.
* Non-relocatable schemas define fixed paths.
* Relocatable schemas require an application-provided path.
* GSettings uses GVariant data types.
* Enumerations and ranges restrict accepted values.
* Schema overrides can change default values.
* GSettings and dconf use different identifiers to access related configuration values.

# 🗁 Further Reading

* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [GLib GVariant Documentation](https://docs.gtk.org/glib/struct.Variant.html)
* [GSettings Schema XML Reference](https://docs.gtk.org/gio/struct.SettingsSchema.html)
* [GLib Compile Schemas Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/glib-compile-schemas.1.html)
* [GNOME dconf System Administration Guide](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html.en)
