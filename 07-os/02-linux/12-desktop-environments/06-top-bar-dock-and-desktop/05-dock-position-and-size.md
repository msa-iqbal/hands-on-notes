# Dock Position and Size

The Ubuntu Dock provides several customization options that control its position, icon size, and overall appearance.

By default, Ubuntu typically displays the dock vertically along the left side of the desktop.

Users can move it to another screen edge and adjust its icon dimensions to match their desktop layout and personal preferences.

Dock positioning and sizing are useful when configuring multiple monitors, maximizing screen space, or creating a customized desktop environment.

# 🗁 Understanding Dock Position

Ubuntu Dock supports different screen positions.

Common positions include:

* Left
* Right
* Bottom

The available positions depend on the installed Ubuntu Dock implementation.

The dock position affects how application icons are arranged and how much screen space the dock occupies.

# 🗁 Change Dock Position Through Settings

Ubuntu provides graphical controls for changing the dock position.

Follow these steps:

1. Open **Settings**.
2. Navigate to **Ubuntu Desktop → Dock**.
3. Find the **Position on screen** option.
4. Select your preferred position.
5. Observe the dock after applying the change.

Depending on the Ubuntu release, the settings interface and option names may differ.

```mermaid
flowchart TD
    A["Ubuntu GNOME Desktop"]
    A --> B["Ubuntu Dock"]
    B --> C{"Choose Dock Position"}

    C --> D["Left"]
    C --> E["Right"]
    C --> F["Bottom"]

    D --> G["Vertical Dock on Left Edge"]
    E --> H["Vertical Dock on Right Edge"]
    F --> I["Horizontal Dock at Bottom"]

    G --> J["Desktop Workspace"]
    H --> J
    I --> J
```

# 🗁 Change Dock Position Using GSettings

Ubuntu Dock commonly exposes its position through the following GSettings schema:

```bash
org.gnome.shell.extensions.dash-to-dock
```

Check the current position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Move the dock to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Move the dock to the right:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'RIGHT'
```

Move the dock to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Restore the default position:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-position
```

The accepted values are case-sensitive.

# 🗁 Understanding Dock Icon Size

Dock icon size controls the dimensions of application icons displayed in the dock.

A smaller icon size allows more applications to fit into the available space.

A larger icon size makes applications easier to recognize and select.

Common reasons to change icon size include:

* Improving desktop appearance.
* Fitting more application shortcuts into the dock.
* Improving usability on high-resolution displays.
* Adjusting the dock for touch-enabled screens.
* Creating a consistent desktop layout.

# 🗁 Change Dock Icon Size Through Settings

To change icon size graphically:

1. Open **Settings**.
2. Navigate to **Ubuntu Desktop → Dock**.
3. Locate the **Icon size** or equivalent option.
4. Adjust the available slider.
5. Observe the changes in the dock.

The maximum and minimum values depend on the Ubuntu release.

```mermaid
flowchart TD
    A["Ubuntu GNOME Desktop"]
    A --> B["Ubuntu Dock"]
    B --> C["Icon Size Configuration"]

    C --> D["Small Icons"]
    C --> E["Medium Icons"]
    C --> F["Large Icons"]

    D --> G["Compact Dock"]
    E --> H["Balanced Dock"]
    F --> I["Prominent Dock"]

    G --> J["Desktop Workspace"]
    H --> J
    I --> J
```

# 🗁 Change Dock Icon Size Using GSettings

Ubuntu Dock commonly uses the `dash-max-icon-size` setting to control the maximum application icon size.

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Set the icon size to 32 pixels:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 32
```

Set the icon size to 48 pixels:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

Set the icon size to 64 pixels:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 64
```

Restore the default icon size:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

The dock may scale icons dynamically depending on available screen space and the number of displayed items.

# 🗁 Understanding Dock Panel Mode

Ubuntu Dock can operate in different layout modes.

One important setting is `extend-height`.

When enabled, the dock can extend along the available screen edge rather than wrapping tightly around its icons.

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock extend-height
```

Enable the setting:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock extend-height true
```

Disable the setting:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock extend-height false
```

This setting affects the dock's layout and appearance.

The exact behavior depends on the installed Dock version and its theme.

# 🗁 Understanding Dock Icon Scaling

The actual displayed icon size can depend on more than the configured maximum icon size.

Relevant factors include:

* Display resolution.
* Display scaling.
* Number of dock items.
* Available screen height or width.
* Dock orientation.
* Dock theme.
* GNOME Shell version.

For example, a dock containing many application icons may scale or compress its contents to fit the available space.

Changing the maximum icon size does not guarantee that every icon will always appear at exactly that size.

# 🗁 Dock Position and Multiple Monitors

Ubuntu can display the dock on different monitors depending on the desktop configuration.

Users working with multiple displays may prefer:

* Keeping the dock on the primary monitor.
* Moving the dock to a secondary monitor.
* Using the bottom edge for a horizontal layout.
* Reducing icon size to preserve screen space.

The available multi-monitor dock settings depend on the Ubuntu release and Dock extension version.

Check the available configuration keys:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Look for settings related to monitors and dock positioning.

# 🗁 Inspecting Dock Configuration

You can inspect the complete set of available Dock settings through GSettings.

Check whether the schema is installed:

```bash
gsettings list-schemas | grep dash-to-dock
```

List its configuration keys:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Display the complete Dock configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/
```

These commands help identify the available options before applying advanced customization.

# 🗁 Troubleshooting Dock Position and Size

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Dock does not move | Incorrect setting or unsupported position | Check supported Dock values |
| Dock icons are too large | Maximum icon size is too high | Reduce `dash-max-icon-size` |
| Dock icons are too small | Maximum icon size is too low | Increase `dash-max-icon-size` |
| Dock does not fill the screen edge | Panel mode configuration | Inspect `extend-height` |
| Dock position resets | Configuration reset or extension issue | Review GSettings values |
| Dock layout changes on another monitor | Display scaling or monitor configuration | Inspect display settings |
| Settings command reports an unknown key | Different Dock version or missing schema | Inspect available keys |

Inspect the current position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Inspect the current icon size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Inspect recent GNOME Shell messages:

```bash
journalctl --user -b | grep -i gnome-shell
```

# 🗁 Practical Lab

**Objective:** Customize the Ubuntu Dock position and icon size.

**STEP 1: INSPECT THE CURRENT POSITION**

Run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Record the current value.

**STEP 2: MOVE THE DOCK TO THE BOTTOM**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Observe the dock.

**STEP 3: MOVE THE DOCK TO THE RIGHT**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'RIGHT'
```

Compare the layout with the previous position.

**STEP 4: SET THE DOCK ICON SIZE**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 32
```

Observe the icon dimensions.

**STEP 5: INCREASE THE ICON SIZE**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

Compare the result.

**STEP 6: INSPECT PANEL MODE**

Run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock extend-height
```

Experiment with the setting if supported.

**STEP 7: RESTORE THE DEFAULT SETTINGS**

Restore the default dock position:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-position
```

Restore the default icon size:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Restore the default panel behavior:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock extend-height
```

# 🗁 Knowledge Check

1. What is the default Ubuntu Dock position?
2. Which positions can the Ubuntu Dock use?
3. Which GSettings key controls the dock position?
4. Which GSettings key controls the maximum dock icon size?
5. How can you move the dock to the bottom using Terminal?
6. How can you restore the default dock position?
7. What is the purpose of the `extend-height` setting?
8. Why might icons appear smaller than the configured maximum size?
9. How can you inspect all available Dock settings?
10. How can display scaling affect Dock appearance?

# 🗁 Key Takeaways

* Ubuntu Dock supports different screen positions.
* Dock position can be configured through Ubuntu Desktop settings or GSettings.
* The `dash-max-icon-size` setting controls the maximum application icon size.
* The `extend-height` setting influences dock layout.
* Display scaling, resolution, and the number of icons affect the final appearance.
* GSettings and Dconf provide command-line access to Dock configuration.
* Resetting individual settings is preferable when only one customization needs to be reverted.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [Dash to Dock](https://github.com/micheleg/dash-to-dock)
* [GNOME GSettings](https://developer.gnome.org/gio/stable/GSettings.html)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
