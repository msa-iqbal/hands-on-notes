# Reading Current GNOME Settings Values

After identifying GNOME schemas and their available keys, the next step is learning how to read their current values.

GNOME stores many desktop configuration preferences through GSettings. The `gsettings get` command allows you to inspect individual settings without modifying them.

This is useful when troubleshooting desktop behavior, documenting configurations, comparing settings, and preparing changes.

# 🗁 Reading an individual setting

Use the following syntax:

```bash
gsettings get SCHEMA KEY
```

For example, read the current GNOME animation setting:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Example output:

```text
true
```

Read the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Example output:

```text
'Yaru'
```

Read the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Example output:

```text
'Yaru'
```

The output represents the value currently stored for that setting.

# 🗁 Reading common GNOME interface settings

You can inspect several interface preferences individually.

**Enable animations:**

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

**Color scheme:**

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

**GTK theme:**

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

**Icon theme:**

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

**Cursor theme:**

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

**Cursor size:**

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

**Text scaling factor:**

```bash
gsettings get org.gnome.desktop.interface text-scaling-factor
```

**Clock format:**

```bash
gsettings get org.gnome.desktop.interface clock-format
```

These settings provide examples of how GNOME stores interface preferences. The available keys depend on the installed GNOME version.

# 🗁 Reading all values from a schema

To inspect every key and its current value, combine `gsettings list-keys` with a shell loop.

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
cursor-theme                       'Yaru'
enable-animations                  true
font-name                          'Ubuntu 11'
gtk-theme                          'Yaru'
icon-theme                         'Yaru'
text-scaling-factor                1.0
```

The values shown are illustrative. Your actual output may differ.

# 🗁 Reading values from multiple schemas

You can inspect several GNOME configuration areas using a shell loop:

```bash
SCHEMAS=(
    "org.gnome.desktop.interface"
    "org.gnome.desktop.background"
    "org.gnome.desktop.wm.preferences"
    "org.gnome.shell"
)

for SCHEMA in "${SCHEMAS[@]}"; do
    echo
    echo "======================================"
    echo "Schema: $SCHEMA"
    echo "======================================"

    for KEY in $(gsettings list-keys "$SCHEMA"); do
        printf "%-35s " "$KEY"
        gsettings get "$SCHEMA" "$KEY"
    done
done
```

This provides a combined overview of several desktop configuration groups.

# 🗁 Reading Ubuntu Dock settings

Ubuntu Dock settings are managed through the `org.gnome.shell.extensions.dash-to-dock` schema when the extension is installed and its schema is available.

Read the Dock position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Read the Dock icon size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Read the auto-hide setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-fixed
```

Read the intelligent auto-hide setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock intellihide
```

Read the transparency mode:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Read whether running application indicators are enabled:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock show-running
```

# 🗁 Reading GNOME Shell settings

Inspect GNOME Shell configuration values:

```bash
gsettings get org.gnome.shell disable-user-extensions
```

Read the enabled extensions:

```bash
gsettings get org.gnome.shell enabled-extensions
```

Read the disabled extensions:

```bash
gsettings get org.gnome.shell disabled-extensions
```

These values can help diagnose extension-related problems.

# 🗁 Reading window manager preferences

GNOME window manager preferences are stored in the following schema:

```text
org.gnome.desktop.wm.preferences
```

Read the window focus mode:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

Read the window title-bar action:

```bash
gsettings get org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Read the button layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Read the number of workspaces:

```bash
gsettings get org.gnome.desktop.wm.preferences num-workspaces
```

Some window manager settings may be controlled or interpreted differently depending on the desktop environment and GNOME version.

# 🗁 Saving current values to a file

You can export the current values of a schema into a text file.

```bash
SCHEMA="org.gnome.desktop.interface"
OUTPUT="gnome-interface-settings.txt"

for KEY in $(gsettings list-keys "$SCHEMA"); do
    printf "%s = " "$KEY"
    gsettings get "$SCHEMA" "$KEY"
done > "$OUTPUT"
```

Read the generated file:

```bash
cat gnome-interface-settings.txt
```

This creates a simple human-readable record of the schema's current values.

# 🗁 Exporting multiple schemas

The following script exports several GNOME configuration groups:

```bash
#!/usr/bin/env bash

OUTPUT="gnome-settings-report.txt"

SCHEMAS=(
    "org.gnome.desktop.interface"
    "org.gnome.desktop.background"
    "org.gnome.desktop.wm.preferences"
    "org.gnome.shell"
)

{
    echo "GNOME SETTINGS REPORT"
    echo "Generated: $(date)"
    echo

    for SCHEMA in "${SCHEMAS[@]}"; do
        echo "======================================"
        echo "Schema: $SCHEMA"
        echo "======================================"

        if ! gsettings list-keys "$SCHEMA" >/dev/null 2>&1; then
            echo "Schema unavailable."
            echo
            continue
        fi

        while IFS= read -r KEY; do
            printf "%-40s " "$KEY"
            gsettings get "$SCHEMA" "$KEY"
        done < <(gsettings list-keys "$SCHEMA")

        echo
    done
} > "$OUTPUT"

echo "Settings report saved to: $OUTPUT"
```

Save it as:

```text
export-gnome-settings.sh
```

Make it executable:

```bash
chmod +x export-gnome-settings.sh
```

Run it:

```bash
./export-gnome-settings.sh
```

The report is saved in the current working directory.

# 🗁 Understanding the output data types

GSettings uses GVariant values. The output format depends on the data type of the setting.

| Data type | Example output | Description |
|---|---|---|
| Boolean | `true` | Enabled |
| Boolean | `false` | Disabled |
| String | `'Yaru'` | Text value |
| Integer | `24` | Whole number |
| Double | `1.0` | Decimal number |
| Array | `['value1', 'value2']` | Collection of values |
| Enumeration | `'prefer-dark'` | One value from predefined choices |
| Dictionary | `{'key': 'value'}` | Key-value collection |

Use the following command to inspect a setting's permitted type or values:

```bash
gsettings range SCHEMA KEY
```

For example:

```bash
gsettings range org.gnome.desktop.interface color-scheme
```

This helps you understand the output and determine which values are valid.

# 🗁 Reading settings with dconf

You can also inspect GNOME configuration through `dconf`.

For example:

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

Read the GTK theme:

```bash
dconf read /org/gnome/desktop/interface/gtk-theme
```

Read the Dock position:

```bash
dconf read /org/gnome/shell/extensions/dash-to-dock/dock-position
```

Unlike GSettings, dconf uses configuration paths rather than schema-and-key arguments.

A dconf read may return no output when no explicit value is stored at that path. This does not necessarily mean the setting has no effective value; it may be using its schema default.

# 🗁 Reading default values

Use `gsettings get` to read the effective value and `gsettings get` with `--default` to inspect the schema default:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

```bash
gsettings get --default org.gnome.desktop.interface enable-animations
```

Compare the outputs to determine whether the current value differs from the default.

# 🗁 Comparing current and default values

You can automate the comparison for an individual key:

```bash
SCHEMA="org.gnome.desktop.interface"
KEY="enable-animations"

CURRENT=$(gsettings get "$SCHEMA" "$KEY")
DEFAULT=$(gsettings get --default "$SCHEMA" "$KEY")

echo "Current value: $CURRENT"
echo "Default value: $DEFAULT"

if [ "$CURRENT" = "$DEFAULT" ]; then
    echo "The setting matches its default."
else
    echo "The setting differs from its default."
fi
```

This is useful when investigating unexpected desktop customization or preparing to restore default settings.

# 🗁 Important considerations

* `gsettings get` reads a setting without changing it.
* The schema and key must exist in the current environment.
* Some schemas are provided by extensions and may be unavailable when those extensions are not installed.
* `gsettings get` displays the effective value, which may come from the schema default when no user override exists.
* `dconf read` reads explicitly stored values and may return no output when a value is not explicitly stored.
* Exporting settings to a text file creates a report, not a complete backup that can automatically restore every setting.
* Settings can differ between user accounts, desktop sessions, and GNOME versions.

# 🗁 Knowledge check

1. Which command reads the current value of a GNOME setting?
2. How can you display every key and value in a schema?
3. Which schema contains Ubuntu Dock settings?
4. What is the difference between `gsettings get` and `dconf read`?
5. How can you inspect a setting's default value?
6. Why might `dconf read` return no output even when a setting has an effective value?

# 🗁 Practical exercises

1. Read the current GTK theme.
2. Check whether GNOME animations are enabled.
3. Read the current cursor size and text scaling factor.
4. Export all values from `org.gnome.desktop.interface`.
5. Inspect the current Ubuntu Dock position and icon size.
6. Read the enabled GNOME extensions.
7. Compare the current animation setting with its default.
8. Generate a report containing values from at least three GNOME schemas.

# 🗁 Key takeaways

* `gsettings get` reads individual GNOME configuration values.
* Shell loops can retrieve every key and value from a schema.
* GNOME Dock, Shell, interface, and window manager settings are stored in different schemas.
* `gsettings get --default` helps compare current values with schema defaults.
* `dconf read` accesses explicitly stored values using configuration paths.
* Exporting settings makes configuration inspection and documentation easier.
