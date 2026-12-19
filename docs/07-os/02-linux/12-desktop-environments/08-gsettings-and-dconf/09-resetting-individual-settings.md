# Resetting Individual GNOME Settings

GNOME allows you to restore individual configuration settings to their default values without resetting the entire desktop environment.

The `gsettings reset` command removes a user's customized value for a specific key and allows the setting to fall back to its schema default.

This is useful when troubleshooting configuration problems, undoing unwanted customization, or restoring a particular desktop feature without affecting unrelated settings.

# 🗁 Understanding gsettings reset

The general syntax is:

```bash
gsettings reset SCHEMA KEY
```

For example, reset the GNOME animation setting:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

This removes the customized value for `enable-animations` and restores the effective default defined by its schema.

Check the resulting value:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

# 🗁 Understanding current, default, and reset values

Before resetting a setting, understand the difference between its current value and its schema default.

Read the current value:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Read the schema default:

```bash
gsettings get --default org.gnome.desktop.interface enable-animations
```

Reset the setting:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

Read the value again:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

The resulting value should normally match the schema default.

A reset does not necessarily mean that a setting becomes `true`, `false`, or an empty string. It restores the default defined by the installed schema.

# 🗁 Resetting GNOME interface settings

You can reset individual appearance and interface preferences.

**Reset GTK theme:**

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

**Reset icon theme:**

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

**Reset cursor theme:**

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

**Reset cursor size:**

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

**Reset font name:**

```bash
gsettings reset org.gnome.desktop.interface font-name
```

**Reset text scaling:**

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

**Reset color scheme:**

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

**Reset animation preference:**

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

These commands affect only the specified keys.

# 🗁 Resetting GNOME Shell settings

GNOME Shell configuration can also be reset one key at a time.

Reset the enabled extensions list:

```bash
gsettings reset org.gnome.shell enabled-extensions
```

Reset the disabled extensions list:

```bash
gsettings reset org.gnome.shell disabled-extensions
```

Reset the setting that disables user extensions:

```bash
gsettings reset org.gnome.shell disable-user-extensions
```

Resetting extension lists may change which extensions are active. Inspect the current values before resetting them.

# 🗁 Resetting Ubuntu Dock settings

Ubuntu Dock settings use the following schema when the extension is installed:

```text
org.gnome.shell.extensions.dash-to-dock
```

Reset the Dock position:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-position
```

Reset the Dock icon size:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Reset Dock auto-hide behavior:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-fixed
```

Reset intelligent auto-hide:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock intellihide
```

Reset transparency mode:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Reset running application indicators:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock show-running
```

Each command resets only its specified Dock setting.

# 🗁 Resetting window manager preferences

Window manager preferences are stored in:

```text
org.gnome.desktop.wm.preferences
```

Reset the window focus mode:

```bash
gsettings reset org.gnome.desktop.wm.preferences focus-mode
```

Reset the title-bar double-click action:

```bash
gsettings reset org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Reset the window button layout:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

Reset the workspace count:

```bash
gsettings reset org.gnome.desktop.wm.preferences num-workspaces
```

# 🗁 Resetting multiple individual settings

You can execute multiple reset commands in sequence.

For example, reset several GNOME interface preferences:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme

gsettings reset org.gnome.desktop.interface icon-theme

gsettings reset org.gnome.desktop.interface cursor-theme

gsettings reset org.gnome.desktop.interface cursor-size

gsettings reset org.gnome.desktop.interface enable-animations

gsettings reset org.gnome.desktop.interface color-scheme
```

This restores the selected settings to their schema defaults without resetting other keys in the same schema.

# 🗁 Resetting every key in a schema

If you want to reset every key in a schema, use `gsettings reset-recursively`.

Syntax:

```bash
gsettings reset-recursively SCHEMA
```

For example:

```bash
gsettings reset-recursively org.gnome.desktop.interface
```

This resets all user-customized keys in that schema to their defaults.

Another example:

```bash
gsettings reset-recursively org.gnome.desktop.wm.preferences
```

This affects the entire specified schema, not just one setting.

Be careful when using this command because it can undo many customizations at once.

# 🗁 Resetting Ubuntu Dock configuration

To reset all settings in the Ubuntu Dock schema:

```bash
gsettings reset-recursively org.gnome.shell.extensions.dash-to-dock
```

This restores the Dock extension's settings to their schema defaults.

If the schema is unavailable, check whether the extension is installed and its settings schema is registered:

```bash
gsettings list-schemas | grep -i dash-to-dock
```

# 🗁 Understanding gsettings reset and dconf reset

Both commands can restore configuration values, but they operate through different interfaces.

**Reset an individual setting with GSettings:**

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

**Reset an individual setting with dconf:**

```bash
dconf reset /org/gnome/desktop/interface/enable-animations
```

**Reset a configuration subtree with dconf:**

```bash
dconf reset -f /org/gnome/desktop/interface/
```

The `-f` option allows dconf to reset a directory and its stored values recursively.

Unlike `gsettings`, dconf uses configuration paths rather than schema-and-key arguments.

# 🗁 Creating a selective reset script

You can create a reusable script to restore selected GNOME settings.

Create a file:

```bash
nano reset-gnome-interface.sh
```

Add:

```bash
#!/usr/bin/env bash

set -e

SCHEMA="org.gnome.desktop.interface"

KEYS=(
    "gtk-theme"
    "icon-theme"
    "cursor-theme"
    "cursor-size"
    "font-name"
    "text-scaling-factor"
    "enable-animations"
    "color-scheme"
)

echo "Resetting selected GNOME interface settings..."

for KEY in "${KEYS[@]}"; do
    if gsettings list-keys "$SCHEMA" | grep -Fxq "$KEY"; then
        echo "Resetting: $KEY"
        gsettings reset "$SCHEMA" "$KEY"
    else
        echo "Skipping unavailable key: $KEY"
    fi
done

echo "Selected settings have been reset."
```

Make it executable:

```bash
chmod +x reset-gnome-interface.sh
```

Run it:

```bash
./reset-gnome-interface.sh
```

The script resets only the keys listed in its `KEYS` array.

# 🗁 Creating a reset script for Ubuntu Dock

You can use the same approach for Ubuntu Dock.

Create a file:

```bash
nano reset-ubuntu-dock.sh
```

Add:

```bash
#!/usr/bin/env bash

set -e

SCHEMA="org.gnome.shell.extensions.dash-to-dock"

if ! gsettings list-schemas | grep -Fxq "$SCHEMA"; then
    echo "Ubuntu Dock schema is unavailable."
    exit 1
fi

KEYS=(
    "dock-position"
    "dash-max-icon-size"
    "dock-fixed"
    "intellihide"
    "transparency-mode"
    "show-running"
)

echo "Resetting selected Ubuntu Dock settings..."

for KEY in "${KEYS[@]}"; do
    if gsettings list-keys "$SCHEMA" | grep -Fxq "$KEY"; then
        echo "Resetting: $KEY"
        gsettings reset "$SCHEMA" "$KEY"
    else
        echo "Skipping unavailable key: $KEY"
    fi
done

echo "Dock settings reset completed."
```

Run it:

```bash
chmod +x reset-ubuntu-dock.sh
./reset-ubuntu-dock.sh
```

The script checks whether the schema and individual keys are available before resetting them.

# 🗁 Verifying reset operations

After resetting a setting, inspect its current and default values:

```bash
SCHEMA="org.gnome.desktop.interface"
KEY="enable-animations"

echo "Current value:"
gsettings get "$SCHEMA" "$KEY"

echo "Default value:"
gsettings get --default "$SCHEMA" "$KEY"
```

You can also inspect the stored value directly through dconf:

```bash
dconf read /org/gnome/desktop/interface/enable-animations
```

If the reset removed the explicit user value, `dconf read` may return no output because the setting now uses its schema default.

# 🗁 Common errors and troubleshooting

**Error: No such schema**

Example:

```text
No such schema 'org.gnome.shell.extensions.dash-to-dock'
```

Check the installed schemas:

```bash
gsettings list-schemas | grep -i dock
```

The extension may be missing or its schema may not be registered.

**Error: No such key**

Example:

```text
No such key 'cursor-size'
```

List available keys:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Verify the exact key name.

**The reset value looks unchanged**

A setting may already be using its schema default. In that case, resetting it may not produce a visible difference.

Compare the current and default values:

```bash
gsettings get org.gnome.desktop.interface enable-animations

gsettings get --default org.gnome.desktop.interface enable-animations
```

**The desktop appearance does not change**

Some applications cache appearance settings or require a restart before displaying changes. Verify the configuration value first, then investigate application-specific behavior.

# 🗁 Important considerations

* `gsettings reset` affects only one key.
* `gsettings reset-recursively` affects all keys in the specified schema.
* A reset removes a user override rather than assigning an arbitrary value.
* Schema defaults can vary between GNOME versions, distributions, and installed extensions.
* Resetting GNOME Shell extension lists can change extension activation.
* A dconf subtree reset can remove many customizations, so verify the target path carefully.
* Resetting settings does not uninstall themes, remove extensions, or delete application data.
* Record important current values before performing bulk resets.

# 🗁 Knowledge check

1. What is the syntax for resetting an individual GNOME setting?
2. What is the difference between `gsettings reset` and `gsettings reset-recursively`?
3. How can you reset only the Ubuntu Dock position?
4. What does `dconf reset -f` do?
5. Why might a reset operation produce the same value as before?
6. How can you compare a current value with its schema default?

# 🗁 Practical exercises

1. Change the GNOME animation setting and then reset it.
2. Change the cursor size and restore its default.
3. Reset the GTK theme without affecting the icon theme.
4. Reset the Ubuntu Dock icon size.
5. Create a script that resets three selected interface settings.
6. Compare `gsettings reset` with `dconf reset` for the same setting.
7. Inspect the current and default values before and after a reset.
8. Reset an entire test schema and identify which customizations were removed.

# 🗁 Key takeaways

* `gsettings reset` restores an individual key to its schema default.
* `gsettings reset-recursively` resets every key in a schema.
* `dconf reset` provides an alternative path-based reset mechanism.
* Selective reset scripts make desktop recovery repeatable.
* Always verify the target schema, key, and current value before performing bulk resets.
