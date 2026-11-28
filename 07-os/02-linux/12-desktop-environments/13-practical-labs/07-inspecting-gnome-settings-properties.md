# Inspecting GNOME Settings Properties

GNOME stores desktop preferences in a structured configuration system. These preferences control many aspects of the desktop environment, including appearance, keyboard behavior, window management, notifications, accessibility, and application integration.

Understanding GNOME settings properties is essential when customizing Ubuntu beyond the graphical Settings application.

GNOME provides several tools for inspecting and managing these preferences:

* **GSettings:** A high-level API and command-line interface for accessing settings.
* **Dconf:** A configuration database and command-line utility used by GNOME.
* **Dconf Editor:** A graphical application for browsing and modifying Dconf settings.
* **GSettings schemas:** Definitions describing available settings, their data types, defaults, and valid values.

This practical lab focuses on discovering GNOME schemas, inspecting properties, understanding data types, and identifying which settings control particular desktop behaviors.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand GNOME settings architecture.
* Identify GSettings schemas and keys.
* List available schemas.
* Inspect settings properties and descriptions.
* Read current values and default values.
* Understand GSettings data types.
* Inspect allowed values and ranges.
* Explore settings through Dconf Editor.
* Identify settings associated with GNOME components.
* Export configuration information for analysis.

# 🗁 Understanding GNOME Settings Architecture

### 🖆 What Are GNOME Settings?

GNOME settings are configuration values used by desktop components and applications.

They define how the desktop behaves and appears.

Examples include:

| Category | Example settings |
|---|---|
| Appearance | Theme, icons, accent colors |
| Interface | Clock format, animations, cursor size |
| Window management | Button layout, focus behavior |
| Keyboard | Key repeat, keyboard shortcuts |
| Mouse and touchpad | Pointer speed, natural scrolling |
| Notifications | Notification visibility and behavior |
| Calendar | Week numbers and calendar preferences |
| Power | Sleep and idle behavior |
| Accessibility | Text scaling and accessibility features |

Applications and desktop components read these values to determine their behavior.

### 🖆 Understand the Relationship Between GSettings and Dconf

GSettings provides a structured interface for accessing configuration settings.

Dconf is a configuration database commonly used as the storage backend for GNOME settings.

The relationship can be represented as:

```text
GNOME Applications and Desktop Components
                  |
                  v
              GSettings
                  |
                  v
           GSettings Schemas
                  |
                  v
                Dconf
                  |
                  v
       User Configuration Database
```

GSettings provides schema validation and typed access, while Dconf stores configuration values.

Not every GSettings backend uses Dconf, but Dconf is the standard backend in many GNOME desktop installations.

### 🖆 Understand Schemas and Keys

A schema is a collection of related settings.

A key represents an individual setting inside a schema.

For example:

```text
Schema:
org.gnome.desktop.interface

Key:
clock-show-date

Complete setting:
org.gnome.desktop.interface clock-show-date
```

The schema identifies the configuration category, while the key identifies a specific property.

### 🖆 Understand Setting Properties

A GSettings key has several important properties:

| Property | Description |
|---|---|
| Schema | Identifies the setting category |
| Key | Identifies an individual setting |
| Type | Defines the data type |
| Default value | Defines the schema's default |
| Current value | Defines the active configured value |
| Range | Defines allowed values or constraints |
| Description | Explains the setting's purpose |

These properties help determine how a setting can be inspected and modified.

# 🗁 Preparing the Environment

### 🖆 Check Whether GSettings Is Available

Run:

```bash
command -v gsettings
```

Display its version information:

```bash
gsettings --version
```

GSettings is normally available on GNOME-based Ubuntu installations.

### 🖆 Check Whether Dconf Is Available

Run:

```bash
command -v dconf
```

Display its version:

```bash
dconf --version
```

If the Dconf command-line utility is unavailable, install it:

```bash
sudo apt update
sudo apt install dconf-cli
```

### 🖆 Install Dconf Editor

Dconf Editor provides a graphical interface for browsing configuration settings.

Install it:

```bash
sudo apt install dconf-editor
```

Launch it:

```bash
dconf-editor
```

You can also search for Dconf Editor through the application launcher.

### 🖆 Understand the Current Desktop Session

Inspect the desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Inspect the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Display the GNOME Shell version:

```bash
gnome-shell --version
```

These details help determine which schemas and settings are relevant to your desktop.

# 🗁 Listing Available GSettings Schemas

### 🖆 List All Installed Schemas

Run:

```bash
gsettings list-schemas
```

This displays the schemas available through the installed GSettings schema sources.

The output may contain hundreds of entries depending on installed desktop components and applications.

### 🖆 Search for GNOME Desktop Schemas

Filter the schema list:

```bash
gsettings list-schemas | grep '^org.gnome.desktop'
```

This helps locate settings related to the GNOME desktop.

Common schemas include:

```text
org.gnome.desktop.interface
org.gnome.desktop.wm.preferences
org.gnome.desktop.calendar
org.gnome.desktop.notifications
org.gnome.desktop.input-sources
org.gnome.desktop.peripherals.mouse
org.gnome.desktop.peripherals.touchpad
org.gnome.desktop.session
```

The available schemas depend on the installed GNOME components.

### 🖆 Search for Application Schemas

Search for application-related schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

For example, GNOME Files may provide settings under a schema associated with Nautilus.

Search specifically for Nautilus:

```bash
gsettings list-schemas | grep -i nautilus
```

### 🖆 Search for a Specific Schema

You can use `grep` to locate a schema by keyword.

For example, search for window-related schemas:

```bash
gsettings list-schemas | grep -i window
```

Search for keyboard-related schemas:

```bash
gsettings list-schemas | grep -i keyboard
```

Search for display-related schemas:

```bash
gsettings list-schemas | grep -i display
```

### 🖆 Understand Relocatable Schemas

Some schemas are relocatable, meaning they do not have one fixed path in the Dconf database.

These schemas require an explicit path when accessed through GSettings.

Inspect a schema with:

```bash
gsettings list-relocatable-schemas
```

When working with a relocatable schema, use the appropriate schema path supported by its application.

# 🗁 Inspecting Keys Within a Schema

### 🖆 List All Keys in a Schema

Use:

```bash
gsettings list-keys org.gnome.desktop.interface
```

This displays the keys belonging to the interface schema.

Example keys may include:

```text
clock-format
clock-show-date
clock-show-seconds
clock-show-weekday
cursor-size
cursor-theme
enable-animations
font-name
icon-theme
show-battery-percentage
text-scaling-factor
```

The exact list depends on the installed GNOME version.

### 🖆 List Window Management Keys

Run:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

This schema contains preferences related to window management.

Possible settings include:

* Window button layout.
* Focus behavior.
* Window placement.
* Workspace-related behavior.

### 🖆 List Calendar Keys

Run:

```bash
gsettings list-keys org.gnome.desktop.calendar
```

This schema contains calendar-related preferences.

For example:

```text
show-weekdate
```

### 🖆 List Notification Keys

Run:

```bash
gsettings list-keys org.gnome.desktop.notifications
```

This helps identify settings related to desktop notifications.

### 🖆 Search for a Specific Key

You can filter the keys in a schema.

For example:

```bash
gsettings list-keys org.gnome.desktop.interface | grep clock
```

Search for cursor-related keys:

```bash
gsettings list-keys org.gnome.desktop.interface | grep cursor
```

Search for font-related keys:

```bash
gsettings list-keys org.gnome.desktop.interface | grep font
```

Search for animation-related keys:

```bash
gsettings list-keys org.gnome.desktop.interface | grep animation
```

# 🗁 Inspecting Setting Descriptions

### 🖆 Read a Setting Description

GSettings provides a command for displaying the description of an individual key.

General syntax:

```bash
gsettings describe SCHEMA KEY
```

For example:

```bash
gsettings describe org.gnome.desktop.interface clock-show-date
```

The description explains what the setting controls.

### 🖆 Inspect Multiple Descriptions

Inspect clock-related preferences:

```bash
gsettings describe org.gnome.desktop.interface clock-format
gsettings describe org.gnome.desktop.interface clock-show-date
gsettings describe org.gnome.desktop.interface clock-show-weekday
gsettings describe org.gnome.desktop.interface clock-show-seconds
```

Inspect appearance preferences:

```bash
gsettings describe org.gnome.desktop.interface gtk-theme
gsettings describe org.gnome.desktop.interface icon-theme
gsettings describe org.gnome.desktop.interface cursor-theme
```

### 🖆 Understand Why Descriptions Matter

A setting name does not always explain its complete behavior.

For example, a setting may:

* Affect only a particular application.
* Apply only to one desktop session.
* Require an extension.
* Be ignored by a newer GNOME component.
* Support only a limited set of values.

Reading the description before modifying a setting helps prevent incorrect assumptions.

# 🗁 Reading Current Setting Values

### 🖆 Read an Individual Setting

General syntax:

```bash
gsettings get SCHEMA KEY
```

Example:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Possible output:

```text
true
```

This means the date display preference is enabled.

### 🖆 Inspect Clock Preferences

Run:

```bash
gsettings get org.gnome.desktop.interface clock-format
gsettings get org.gnome.desktop.interface clock-show-date
gsettings get org.gnome.desktop.interface clock-show-weekday
gsettings get org.gnome.desktop.interface clock-show-seconds
```

### 🖆 Inspect Appearance Preferences

Run:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
```

These commands display the currently configured theme names.

### 🖆 Inspect Window Button Layout

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Example output:

```text
'appmenu:minimize,maximize,close'
```

### 🖆 Inspect Animation Preferences

Run:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Possible output:

```text
true
```

### 🖆 Read All Values in a Schema

Use:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

This displays the keys and their current values.

The output can be useful when auditing desktop configuration.

### 🖆 Read Window Manager Preferences

Run:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences
```

This displays the available values for the window manager preference schema.

# 🗁 Understanding GSettings Data Types

### 🖆 Why Data Types Matter

Every GSettings key has a defined data type.

The data type determines which values are valid.

For example:

* A Boolean key accepts `true` or `false`.
* A string key accepts text.
* An integer key accepts an integer.
* An enumeration key accepts one of its predefined choices.
* An array key stores a collection of values.

Using the correct data type is essential when reading or modifying settings.

### 🖆 Boolean Values

Boolean values represent two states:

```text
true
false
```

Example:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

A Boolean setting can be changed with:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

### 🖆 String Values

String settings store text.

For example:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Example output:

```text
'24h'
```

The string value must be quoted when passed to GSettings.

### 🖆 Integer Values

Integer settings store whole numbers.

For example, inspect cursor size:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

Example output:

```text
24
```

The available values depend on the schema definition.

### 🖆 Floating-Point Values

Some settings use decimal numbers.

For example:

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

Possible output:

```text
1.0
```

This setting controls text scaling.

### 🖆 Array Values

Some settings contain multiple values.

For example, keyboard shortcut configurations may use arrays of strings.

Inspect the key's type before attempting to modify an array.

### 🖆 Inspect a Key's Data Type

Use:

```bash
gsettings range SCHEMA KEY
```

The output identifies the accepted value type or range.

For example:

```bash
gsettings range org.gnome.desktop.interface clock-show-date
```

A Boolean setting may report:

```text
type b
```

Common GVariant type identifiers include:

| Type identifier | Meaning |
|---|---|
| `b` | Boolean |
| `s` | String |
| `i` | Signed integer |
| `u` | Unsigned integer |
| `d` | Double-precision floating-point |
| `as` | Array of strings |

The actual type depends on the schema.

# 🗁 Inspecting Default Values and Allowed Ranges

### 🖆 Understand Default Values

The default value is the value defined by the installed schema.

It may differ from the current value because a user or administrator has customized the setting.

### 🖆 Inspect a Default Value

Use:

```bash
gsettings get-default SCHEMA KEY
```

For example:

```bash
gsettings get-default org.gnome.desktop.interface clock-show-date
```

Compare the default value with the current value:

```bash
gsettings get-default org.gnome.desktop.interface clock-show-date
gsettings get org.gnome.desktop.interface clock-show-date
```

### 🖆 Inspect Allowed Values

Use:

```bash
gsettings range SCHEMA KEY
```

For example:

```bash
gsettings range org.gnome.desktop.interface clock-format
```

An enumeration setting may return a list of allowed choices.

### 🖆 Understand Enumerations

An enumeration restricts a setting to predefined values.

For example, the clock format setting may support:

```text
12h
24h
```

The schema determines the accepted choices.

Do not assume that an arbitrary string is valid simply because the key uses a string data type.

### 🖆 Understand Numeric Ranges

Some settings accept numeric values within a defined range.

Inspect the range before changing such settings.

For example:

```bash
gsettings range org.gnome.desktop.interface text-scaling-factor
```

The schema determines the valid numeric constraints.

# 🗁 Exploring Settings with Dconf Editor

### 🖆 Open Dconf Editor

Launch:

```bash
dconf-editor
```

The application displays a navigable configuration hierarchy.

### 🖆 Browse GNOME Desktop Settings

Navigate to:

```text
/org/gnome/desktop/
```

You will find configuration groups associated with desktop components.

Common locations include:

```text
/org/gnome/desktop/interface/
/org/gnome/desktop/wm/preferences/
/org/gnome/desktop/calendar/
/org/gnome/desktop/notifications/
```

### 🖆 Inspect an Individual Property

Navigate to:

```text
/org/gnome/desktop/interface/
```

Select a setting such as:

```text
clock-show-date
```

Inspect:

* Current value.
* Default value.
* Data type.
* Description.
* Whether the value is writable.

### 🖆 Understand the Warning About Editing

Dconf Editor can modify configuration directly.

Changing a setting may immediately affect the desktop.

When experimenting:

1. Inspect the current value.
2. Record the original value.
3. Read the description.
4. Verify the data type.
5. Change one setting at a time.
6. Confirm the result.

### 🖆 Understand the Difference Between GSettings and Dconf Editor

| Feature | GSettings | Dconf Editor |
|---|---|---|
| Interface | Command line or application API | Graphical |
| Schema awareness | Yes | Displays schema-backed configuration |
| Read settings | Yes | Yes |
| Modify settings | Yes | Yes |
| Reset settings | Yes | Yes |
| Best use | Automation and precise commands | Visual exploration |

Use GSettings for repeatable command-line configuration and Dconf Editor for visual inspection.

# 🗁 Inspecting Dconf Configuration Paths

### 🖆 Understand Dconf Paths

Dconf stores configuration in a hierarchical path structure.

For example:

```text
/org/gnome/desktop/interface/
```

This path corresponds to a group of desktop interface preferences.

A setting may be represented as:

```text
/org/gnome/desktop/interface/clock-show-date
```

### 🖆 Read an Individual Dconf Value

Run:

```bash
dconf read /org/gnome/desktop/interface/clock-show-date
```

### 🖆 List Values Under a Path

Run:

```bash
dconf list /org/gnome/desktop/interface/
```

This displays the keys and subdirectories available at that path.

### 🖆 Read a Complete Configuration Group

Use:

```bash
dconf dump /org/gnome/desktop/interface/
```

This prints the settings stored under the specified path.

### 🖆 Understand Missing Values

A Dconf key may not have an explicitly stored user value.

When a key has no user override, GSettings may return the schema default.

Therefore, the output of `dconf read` can be empty even when `gsettings get` returns a valid value.

This is normal behavior.

# 🗁 Identifying Settings for Common Desktop Components

### 🖆 Interface Settings

Schema:

```text
org.gnome.desktop.interface
```

Inspect:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Common areas include:

* Clock display.
* Theme selection.
* Icon theme.
* Cursor theme.
* Font configuration.
* Text scaling.
* Animations.
* Battery percentage.

### 🖆 Window Manager Settings

Schema:

```text
org.gnome.desktop.wm.preferences
```

Inspect:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences
```

Common areas include:

* Window button layout.
* Window focus behavior.
* Window placement.
* Workspace behavior.

### 🖆 Calendar Settings

Schema:

```text
org.gnome.desktop.calendar
```

Inspect:

```bash
gsettings list-recursively org.gnome.desktop.calendar
```

This schema includes calendar-related preferences such as week-number visibility.

### 🖆 Mouse Settings

Schema:

```text
org.gnome.desktop.peripherals.mouse
```

Inspect:

```bash
gsettings list-recursively org.gnome.desktop.peripherals.mouse
```

Possible settings include:

* Mouse speed.
* Acceleration profile.
* Left-handed configuration.

### 🖆 Touchpad Settings

Schema:

```text
org.gnome.desktop.peripherals.touchpad
```

Inspect:

```bash
gsettings list-recursively org.gnome.desktop.peripherals.touchpad
```

Possible settings include:

* Natural scrolling.
* Tap-to-click.
* Two-finger scrolling.
* Click method.
* Disable-while-typing behavior.

### 🖆 Keyboard Settings

Schema:

```text
org.gnome.desktop.peripherals.keyboard
```

Inspect:

```bash
gsettings list-recursively org.gnome.desktop.peripherals.keyboard
```

Available settings depend on the installed GNOME version and hardware.

### 🖆 Notification Settings

Schema:

```text
org.gnome.desktop.notifications
```

Inspect:

```bash
gsettings list-recursively org.gnome.desktop.notifications
```

Some notification preferences are also stored in application-specific schemas.

### 🖆 Application-Specific Settings

Applications can provide their own schemas.

For example, GNOME Files may use Nautilus-related schemas.

Find installed Nautilus schemas:

```bash
gsettings list-schemas | grep -i nautilus
```

Inspect an available schema:

```bash
gsettings list-keys org.gnome.nautilus.preferences
```

The exact schema name and available keys depend on the installed Nautilus version.

# 🗁 Generating a GNOME Settings Inspection Report

### 🖆 Create a Report Directory

Create a directory:

```bash
mkdir -p ~/gnome-settings-report
```

### 🖆 Save the Installed Schema List

Run:

```bash
gsettings list-schemas > ~/gnome-settings-report/schemas.txt
```

### 🖆 Save Interface Properties

Run:

```bash
gsettings list-recursively org.gnome.desktop.interface > ~/gnome-settings-report/interface.txt
```

### 🖆 Save Window Manager Properties

Run:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences > ~/gnome-settings-report/window-manager.txt
```

### 🖆 Save Calendar Properties

Run:

```bash
gsettings list-recursively org.gnome.desktop.calendar > ~/gnome-settings-report/calendar.txt
```

### 🖆 Save Desktop Environment Information

Run:

```bash
{
    echo "Desktop: $XDG_CURRENT_DESKTOP"
    echo "Session: $XDG_SESSION_TYPE"
    gnome-shell --version
} > ~/gnome-settings-report/desktop-info.txt
```

### 🖆 Review the Report

List the generated files:

```bash
ls -lh ~/gnome-settings-report/
```

Inspect the interface report:

```bash
less ~/gnome-settings-report/interface.txt
```

This report provides a useful snapshot of selected desktop configuration information.

# 🗁 Troubleshooting GNOME Settings Inspection

### 🖆 Schema Not Found

If GSettings reports that a schema is unavailable:

1. Verify the schema name.
2. List installed schemas.
3. Check whether the related application or desktop component is installed.
4. Verify that the schema belongs to the installed software version.

Search for a schema:

```bash
gsettings list-schemas | grep -i KEYWORD
```

Replace `KEYWORD` with a relevant term.

### 🖆 Key Not Found

If a key cannot be found, inspect the schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

The key may have been renamed, removed, or replaced in a newer release.

### 🖆 Settings Command Returns a Type Error

Inspect the key's type:

```bash
gsettings range SCHEMA KEY
```

Read the description:

```bash
gsettings describe SCHEMA KEY
```

Use a value that matches the required type and accepted range.

### 🖆 Settings Do Not Affect the Desktop

Possible reasons include:

* The setting is not used by the installed GNOME version.
* Another desktop component controls the behavior.
* A GNOME Shell extension overrides the behavior.
* The application uses its own configuration.
* The setting requires a new application session.
* The current desktop session does not support the expected behavior.

Inspect the setting's description and identify the component responsible for the feature.

### 🖆 Dconf Editor Shows an Empty Value

An empty Dconf value does not necessarily mean the setting is broken.

The setting may not have an explicit user override.

Compare both commands:

```bash
dconf read /org/gnome/desktop/interface/clock-show-date
```

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

GSettings can return the schema default even when Dconf has no stored user value.

### 🖆 Schema Definitions Are Missing or Outdated

Some software packages install GSettings schema definitions.

If a schema is missing after installing or updating an application, verify that the application package is installed correctly.

For custom schemas, the schema compiler may be required:

```bash
glib-compile-schemas --version
```

System-managed schema files should normally be installed and compiled by the package manager.

Avoid manually modifying system schema directories unless you are developing or packaging software that provides those schemas.

# 🗁 Practical Exercises

### 🖆 Exercise: List GNOME Schemas

Run:

```bash
gsettings list-schemas
```

Filter GNOME desktop schemas:

```bash
gsettings list-schemas | grep '^org.gnome.desktop'
```

Record at least five schemas and identify the desktop components they represent.

### 🖆 Exercise: Inspect Interface Properties

List the keys:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read the current values:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Identify five settings related to appearance or desktop behavior.

### 🖆 Exercise: Inspect Setting Descriptions

Run:

```bash
gsettings describe org.gnome.desktop.interface clock-show-date
gsettings describe org.gnome.desktop.interface clock-show-weekday
gsettings describe org.gnome.desktop.interface enable-animations
```

Record what each setting controls.

### 🖆 Exercise: Compare Current and Default Values

Run:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
gsettings get-default org.gnome.desktop.interface clock-show-date
```

Repeat for:

```bash
gsettings get org.gnome.desktop.interface enable-animations
gsettings get-default org.gnome.desktop.interface enable-animations
```

Explain why current and default values may differ.

### 🖆 Exercise: Inspect Data Types

Run:

```bash
gsettings range org.gnome.desktop.interface clock-show-date
gsettings range org.gnome.desktop.interface clock-format
gsettings range org.gnome.desktop.interface cursor-size
gsettings range org.gnome.desktop.interface text-scaling-factor
```

Record the type or range returned for each key.

### 🖆 Exercise: Explore Dconf Editor

Launch:

```bash
dconf-editor
```

Navigate to:

```text
/org/gnome/desktop/interface/
```

Inspect the following properties:

* `clock-show-date`
* `clock-show-weekday`
* `enable-animations`
* `gtk-theme`
* `icon-theme`

Record their current values and descriptions.

### 🖆 Exercise: Compare GSettings and Dconf

Inspect the clock-date setting through GSettings:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Inspect the corresponding Dconf value:

```bash
dconf read /org/gnome/desktop/interface/clock-show-date
```

Explain why the commands may return different results.

### 🖆 Exercise: Generate a Settings Report

Create the report directory:

```bash
mkdir -p ~/gnome-settings-report
```

Export the schema list:

```bash
gsettings list-schemas > ~/gnome-settings-report/schemas.txt
```

Export interface settings:

```bash
gsettings list-recursively org.gnome.desktop.interface > ~/gnome-settings-report/interface.txt
```

Export window manager settings:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences > ~/gnome-settings-report/window-manager.txt
```

Export calendar settings:

```bash
gsettings list-recursively org.gnome.desktop.calendar > ~/gnome-settings-report/calendar.txt
```

Review the generated reports and identify useful customization properties.

### 🖆 Exercise: Identify a Setting Before Customizing It

Choose a desktop feature, such as:

* Clock display.
* Window button layout.
* Cursor size.
* Text scaling.
* Desktop animations.

Use the following workflow:

1. Identify the relevant schema.
2. List its keys.
3. Locate the setting.
4. Read its description.
5. Inspect its current value.
6. Inspect its default value.
7. Inspect its data type and allowed range.
8. Document the property before changing it.

This workflow is useful when exploring unfamiliar GNOME configuration options.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are GNOME settings?
2. What is a GSettings schema?
3. What is a GSettings key?
4. What is the relationship between GSettings and Dconf?
5. Which command lists available schemas?
6. Which command lists keys inside a schema?
7. Which command displays a setting's description?
8. Which command reads the current value?
9. Which command displays the default value?
10. Which command inspects a setting's accepted type or range?
11. What does the Boolean type represent?
12. What does the string type represent?
13. Why should you inspect a setting's data type before changing it?
14. What is Dconf Editor used for?
15. Why might `dconf read` return an empty result?
16. Which schema contains common GNOME interface preferences?
17. Which schema contains window manager preferences?
18. Which schema contains calendar preferences?
19. How can you export a complete schema's current values?
20. Why should you inspect a setting's description before modifying it?

### 🖆 Answers

1. Configuration values that control desktop and application behavior.
2. A collection of related settings and their definitions.
3. An individual configuration property within a schema.
4. GSettings provides typed access to settings, while Dconf commonly stores their values.
5. `gsettings list-schemas`.
6. `gsettings list-keys SCHEMA`.
7. `gsettings describe SCHEMA KEY`.
8. `gsettings get SCHEMA KEY`.
9. `gsettings get-default SCHEMA KEY`.
10. `gsettings range SCHEMA KEY`.
11. A true or false value.
12. Text data.
13. To ensure the supplied value matches the schema's requirements.
14. It provides a graphical interface for browsing and modifying Dconf settings.
15. The key may not have an explicit user override.
16. `org.gnome.desktop.interface`.
17. `org.gnome.desktop.wm.preferences`.
18. `org.gnome.desktop.calendar`.
19. `gsettings list-recursively SCHEMA`.
20. The description explains the purpose and behavior of the setting.

# 🗁 Key Takeaways

* GNOME stores desktop preferences through a structured configuration system.
* GSettings provides typed access to configuration properties.
* Dconf is a common configuration storage backend.
* Schemas organize related settings.
* Keys represent individual properties.
* GSettings can inspect current values, defaults, descriptions, and allowed ranges.
* Data types determine which values are valid.
* Dconf Editor provides graphical configuration exploration.
* A missing Dconf value does not necessarily mean a setting is unavailable.
* Inspecting settings before changing them helps prevent configuration errors.

# 🗁 Further Reading

* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [GVariant Type System](https://docs.gtk.org/glib/struct.Variant.html)
* [Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [Dconf Editor](https://apps.gnome.org/DconfEditor/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [Ubuntu Desktop Documentation](https://help.ubuntu.com/)
