# Changing GNOME Settings with GSettings

GSettings provides a command-line interface for modifying GNOME desktop configuration. With the `gsettings set` command, you can change desktop preferences directly from the terminal without opening GNOME Settings or GNOME Tweaks.

You can use it to customize themes, animations, fonts, icons, window behavior, and Ubuntu Dock settings.

This document explains how to change settings safely, verify changes, and automate configuration using shell commands.

# 🗁 Understanding the gsettings set command

The general syntax is:

```bash
gsettings set SCHEMA KEY VALUE
```

Each argument has a specific purpose:

| Argument | Description |
|---|---|
| `SCHEMA` | Configuration group containing the setting |
| `KEY` | Individual setting to modify |
| `VALUE` | New value to apply |

For example, disable GNOME animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Enable them again:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

# 🗁 Changing the GTK theme

The GTK theme controls the appearance of compatible GTK applications.

Check the current theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Apply the Yaru theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
```

Apply another installed GTK theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita-dark'
```

The theme must be installed and compatible with the application toolkit and GNOME version.

# 🗁 Changing the icon theme

Check the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Apply Yaru icons:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

Apply another installed icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Papirus-Dark'
```

Verify the change:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

# 🗁 Changing the cursor theme

Read the current cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Apply a cursor theme:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Yaru'
```

Change the cursor size:

```bash
gsettings set org.gnome.desktop.interface cursor-size 32
```

Restore a smaller cursor size:

```bash
gsettings set org.gnome.desktop.interface cursor-size 24
```

The selected cursor theme must be installed for the change to display correctly.

# 🗁 Enabling and disabling desktop animations

GNOME provides an interface setting for desktop animations.

Disable animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

Enable animations:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

Verify the current value:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

This setting controls animations managed through the GNOME interface schema. Individual applications and extensions may have separate animation settings.

# 🗁 Changing the color scheme

GNOME supports color-scheme preferences through the interface schema.

Apply the dark preference:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Apply the light preference:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Allow applications to follow their default preference:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'default'
```

Check the current preference:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

The actual appearance depends on whether an application supports the GNOME color-scheme preference.

# 🗁 Changing font settings

Read the current interface font:

```bash
gsettings get org.gnome.desktop.interface font-name
```

Set the interface font:

```bash
gsettings set org.gnome.desktop.interface font-name 'Ubuntu 11'
```

Set a larger font:

```bash
gsettings set org.gnome.desktop.interface font-name 'Ubuntu 12'
```

Change the text scaling factor:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

Restore the normal scaling factor:

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.0
```

Font names and sizes must correspond to fonts available on the system.

# 🗁 Changing desktop background settings

The desktop background is managed through the following schema:

```text
org.gnome.desktop.background
```

Set a wallpaper using a local image:

```bash
gsettings set org.gnome.desktop.background picture-uri 'file:///home/USER/Pictures/wallpaper.jpg'
```

Set a dark-mode wallpaper URI:

```bash
gsettings set org.gnome.desktop.background picture-uri-dark 'file:///home/USER/Pictures/dark-wallpaper.jpg'
```

Set the background picture option to centered:

```bash
gsettings set org.gnome.desktop.background picture-options 'centered'
```

Other available picture options can be inspected with:

```bash
gsettings range org.gnome.desktop.background picture-options
```

Replace `USER` with your actual Linux username and use a valid image path.

# 🗁 Changing Ubuntu Dock settings

Ubuntu Dock configuration is managed through the following schema when the extension is installed:

```text
org.gnome.shell.extensions.dash-to-dock
```

**Change Dock position:**

Move the Dock to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Move it to the right:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'RIGHT'
```

Move it to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

**Change Dock icon size:**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

Set a smaller icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 32
```

**Enable or disable Dock auto-hide:**

Enable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
```

Disable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
```

**Enable or disable intelligent auto-hide:**

Enable intelligent auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

Disable intelligent auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

**Show or hide running application indicators:**

Show running application indicators:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

Hide running application indicators:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running false
```

The available Dock keys and their behavior can vary between extension versions.

# 🗁 Changing GNOME window manager preferences

GNOME window manager preferences use this schema:

```text
org.gnome.desktop.wm.preferences
```

Change the window focus mode:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-mode 'click'
```

Other possible focus modes may include `sloppy` and `mouse`.

Change the double-click title-bar action:

```bash
gsettings set org.gnome.desktop.wm.preferences action-double-click-titlebar 'toggle-maximize'
```

Inspect the allowed values before choosing an action:

```bash
gsettings range org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Change the window button layout:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

This places the window controls on the left side of the title bar.

# 🗁 Changing multiple settings with one command sequence

You can execute multiple `gsettings set` commands in a single terminal session.

For example, configure a simple dark desktop appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'

gsettings set org.gnome.desktop.interface enable-animations false

gsettings set org.gnome.desktop.interface gtk-theme 'Yaru-dark'

gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

The selected themes must be installed. The exact theme names available on your system can be checked through your installed theme directories and GNOME configuration.

# 🗁 Creating a reusable configuration script

Instead of entering commands individually, create a shell script.

Create a file:

```bash
nano gnome-customize.sh
```

Add the following content:

```bash
#!/usr/bin/env bash

set -e

echo "Applying GNOME desktop configuration..."

# Interface settings
gsettings set org.gnome.desktop.interface enable-animations false
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
gsettings set org.gnome.desktop.interface cursor-size 24

# Window manager settings
gsettings set org.gnome.desktop.wm.preferences focus-mode 'click'

# Ubuntu Dock settings
DOCK_SCHEMA="org.gnome.shell.extensions.dash-to-dock"

if gsettings list-schemas | grep -Fxq "$DOCK_SCHEMA"; then
    gsettings set "$DOCK_SCHEMA" dock-position 'BOTTOM'
    gsettings set "$DOCK_SCHEMA" dash-max-icon-size 40
    gsettings set "$DOCK_SCHEMA" show-running true
else
    echo "Ubuntu Dock schema is unavailable; skipping Dock settings."
fi

echo "GNOME configuration applied."
```

Save the file and make it executable:

```bash
chmod +x gnome-customize.sh
```

Run it:

```bash
./gnome-customize.sh
```

The script applies the specified settings to the current user account.

# 🗁 Validating values before changing settings

Before modifying a setting, inspect its available values:

```bash
gsettings range org.gnome.desktop.interface color-scheme
```

Check the key description:

```bash
gsettings describe org.gnome.desktop.interface color-scheme
```

Read the current value:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Then apply a supported value:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

This process reduces errors caused by invalid values or incorrect assumptions about a setting.

# 🗁 Verifying configuration changes

After changing a setting, read it again:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

For a Dock setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

You can also inspect the relevant schema using:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

This displays the keys and values recursively for the specified schema.

# 🗁 Common errors and troubleshooting

**Error: No such schema**

Example:

```text
No such schema 'org.gnome.shell.extensions.dash-to-dock'
```

Possible causes:

* Ubuntu Dock or the relevant extension is not installed.
* The extension's GSettings schema is not registered.
* The schema name is incorrect.

Inspect available schemas:

```bash
gsettings list-schemas | grep -i dock
```

**Error: No such key**

Example:

```text
No such key 'some-setting'
```

List the keys in the schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Verify the spelling and availability of the key.

**Error: Invalid value**

Example:

```text
Invalid value for key
```

Inspect the allowed values:

```bash
gsettings range SCHEMA KEY
```

Use a value that matches the expected data type and allowed range.

**Changes are not visible immediately**

Some settings take effect immediately, while others depend on the application, GNOME Shell, extension, or desktop session.

Check the stored value first. If the setting is correct but the visual change is not visible, investigate the relevant application or extension rather than assuming the command failed.

# 🗁 Important considerations

* GSettings changes apply to the current user, not automatically to every account on the system.
* Most desktop configuration changes do not require `sudo`.
* Use the exact schema and key names.
* String values must be quoted appropriately.
* Boolean values use `true` or `false`.
* Numeric settings must use values within their supported ranges.
* Some settings depend on installed themes, extensions, or application versions.
* Record existing values before applying large configuration changes so that you can restore your previous setup.
* Avoid changing undocumented keys without first inspecting their descriptions and permitted values.

# 🗁 Knowledge check

1. What is the syntax of `gsettings set`?
2. How do you disable GNOME animations?
3. Which schema manages Ubuntu Dock settings?
4. How can you inspect the valid values for a setting?
5. How can you verify that a configuration change was applied?
6. Why might a setting change successfully but not immediately affect the desktop?

# 🗁 Practical exercises

1. Disable GNOME animations and verify the new value.
2. Change the cursor size to 32.
3. Set the GNOME color-scheme preference to dark.
4. Change the Ubuntu Dock position to the left.
5. Set the Dock icon size to 40.
6. Change the window focus mode to `click`.
7. Create a shell script that applies at least five GNOME settings.
8. Modify one setting, verify it, and compare it with its default value.

# 🗁 Key takeaways

* `gsettings set` modifies GNOME configuration values.
* Settings are addressed using schema and key names.
* `gsettings range` and `gsettings describe` help validate changes before applying them.
* GNOME interface, Shell, window manager, and Dock settings use different schemas.
* Shell scripts make repeatable desktop customization easier.
* Always verify configuration changes with `gsettings get`.
