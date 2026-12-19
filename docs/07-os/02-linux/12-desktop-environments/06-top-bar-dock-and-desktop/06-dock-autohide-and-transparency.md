# Dock Auto-Hide and Transparency

Ubuntu Dock provides customization options that control when the dock appears and how its background looks.

By default, the dock remains visible along the edge of the desktop. However, users can enable auto-hide to reclaim screen space and configure transparency to create a cleaner desktop appearance.

These features are particularly useful on laptops, smaller displays, and desktops where applications use the entire screen.

# 🗁 Understanding Dock Auto-Hide

Auto-hide automatically hides the dock when it is not needed.

When the pointer moves toward the dock's screen edge, the dock appears again.

This behavior helps:

* Increase available workspace.
* Reduce desktop clutter.
* Improve the viewing area for applications.
* Create a cleaner desktop layout.
* Make better use of smaller displays.

Ubuntu Dock provides several settings that control its visibility behavior.

# 🗁 Enable Auto-Hide Through Ubuntu Settings

You can enable auto-hide through the graphical settings interface.

Follow these steps:

1. Open **Settings**.
2. Navigate to **Ubuntu Desktop → Dock**.
3. Locate the **Auto-hide the Dock** option.
4. Enable it.
5. Move the pointer away from the dock.
6. Move the pointer toward the dock's screen edge to make it appear again.

The exact option names may differ between Ubuntu releases.

```mermaid
flowchart TD
    A["Ubuntu GNOME Desktop"]
    A --> B["Ubuntu Dock"]
    B --> C{"Auto-Hide Enabled?"}

    C -->|"Yes"| D["Dock Hidden Automatically"]
    C -->|"No"| E["Dock Remains Visible"]

    D --> F{"Move Pointer to Dock Edge?"}
    F -->|"Yes"| G["Dock Becomes Visible"]
    F -->|"No"| D

    G --> H["Interact with Applications"]
    H --> I["Pointer Moves Away"]
    I --> D

    E --> J["Dock Always Visible"]
```

# 🗁 Enable or Disable Auto-Hide Using GSettings

Ubuntu Dock commonly uses the `autohide` setting to control automatic visibility.

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
```

Enable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
```

Disable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide false
```

Restore the default value:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock autohide
```

When auto-hide is disabled, the dock generally remains visible unless another visibility setting changes its behavior.

# 🗁 Understanding Dock Visibility Modes

Ubuntu Dock supports different visibility behaviors.

Common configuration concepts include:

| Setting | Purpose |
|---|---|
| Auto-hide | Automatically hides the dock when appropriate |
| Intelligent hide | Hides the dock when application windows overlap its area |
| Fullscreen auto-hide | Hides the dock while an application is in fullscreen mode |
| Fixed dock | Keeps the dock visible instead of automatically hiding it |

The exact behavior depends on the Ubuntu Dock version and its configuration.

# 🗁 Understanding Intelligent Auto-Hide

Intelligent auto-hide controls dock visibility based on the position of application windows.

For example, when an application window overlaps the dock's screen area, the dock can automatically move out of the way.

When the overlapping window is moved or minimized, the dock can become visible again.

The `intellihide` setting controls this behavior in supported Dash-to-Dock implementations.

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock intellihide
```

Enable intelligent auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

Disable intelligent auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

This setting is relevant when auto-hide is enabled and the installed Dock implementation supports intelligent visibility behavior.

# 🗁 Configure Fullscreen Auto-Hide

Fullscreen applications often need the entire screen for displaying content.

Ubuntu Dock can hide itself automatically when an application enters fullscreen mode.

The `autohide-in-fullscreen` setting controls this behavior in supported versions.

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen
```

Enable fullscreen auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen true
```

Disable fullscreen auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen false
```

If the setting is unavailable, inspect the installed Dock schema for supported options.

# 🗁 Understanding Dock Transparency

Dock transparency controls how much of the desktop background is visible through the dock.

A transparent dock creates a lightweight appearance, while an opaque dock provides a solid background behind application icons.

Common transparency styles include:

* Fixed transparency.
* Dynamic transparency.
* Fully opaque background.
* Fully transparent background.
* Custom background opacity.

The available options depend on the Dock implementation and theme.

```mermaid
flowchart TD
    A["Ubuntu GNOME Desktop"]
    A --> B["Ubuntu Dock"]
    B --> C["Transparency Settings"]

    C --> D["Default Transparency"]
    C --> E["Fixed Transparency"]
    C --> F["Custom Transparency"]

    D --> G["Dynamic Background Appearance"]
    E --> H["Consistent Background Opacity"]
    F --> I["User-Defined Opacity"]

    G --> J["Desktop Appearance"]
    H --> J
    I --> J
```

# 🗁 Understanding Transparency Modes

Ubuntu Dock commonly exposes a `transparency-mode` setting.

Typical modes include:

| Mode | Description |
|---|---|
| `DEFAULT` | Uses the default theme or desktop appearance |
| `FIXED` | Uses a consistent background appearance |
| `DYNAMIC` | Changes the background appearance according to desktop conditions |

The exact visual behavior can vary between Ubuntu releases and Dock themes.

Check the current transparency mode:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Set dynamic transparency:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'DYNAMIC'
```

Set fixed transparency:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'FIXED'
```

Restore the default transparency mode:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock transparency-mode
```

# 🗁 Configure Dock Background Opacity

When fixed transparency is supported, the `background-opacity` setting controls the dock background's opacity.

Opacity values generally range from `0.0` to `1.0`.

| Value | Appearance |
|---|---|
| `0.0` | Fully transparent |
| `0.25` | Mostly transparent |
| `0.50` | Half opacity |
| `0.75` | Mostly opaque |
| `1.0` | Fully opaque |

Check the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock background-opacity
```

Set the dock background to 50 percent opacity:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 0.5
```

Make the dock background fully transparent:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 0.0
```

Make the dock background fully opaque:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 1.0
```

Restore the default opacity:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock background-opacity
```

**Important:** The opacity setting is generally relevant when the Dock uses a fixed or custom transparency mode. Its effect can depend on the active theme.

# 🗁 Customize Dock Background Color

Some Dash-to-Dock implementations support a custom background color.

The `custom-background-color` setting can be used to define the dock's background color when the corresponding customization is enabled.

Check whether the setting exists:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep custom-background-color
```

If supported, inspect its current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock custom-background-color
```

Set a custom background color:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-background-color '#202020'
```

Restore the default color:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-background-color
```

The active theme and other Dock settings may affect whether this color is displayed.

# 🗁 Understanding Fixed and Dynamic Transparency

Fixed and dynamic transparency provide different visual experiences.

**Fixed transparency:**

* Uses a consistent background appearance.
* Does not rely on window overlap to determine transparency.
* Provides a predictable desktop layout.
* Works well with custom background colors and opacity values when supported.

**Dynamic transparency:**

* Changes the dock appearance according to desktop conditions.
* Can provide a more opaque background when windows overlap the dock.
* Can make the dock more transparent when the desktop background is visible.
* Provides a visual connection between the dock and desktop environment.

Choose the mode that best matches your preferred desktop appearance.

# 🗁 Inspecting Dock Visibility and Transparency Settings

Before applying advanced customization, inspect the available GSettings keys.

Check whether the Dash-to-Dock schema exists:

```bash
gsettings list-schemas | grep dash-to-dock
```

List available settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Filter visibility-related settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -E 'autohide|intellihide|dock-fixed'
```

Filter transparency-related settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -E 'transparency|opacity|background'
```

Display the complete Dock configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/
```

These commands help identify which settings are available in the installed Ubuntu Dock version.

# 🗁 Troubleshooting Auto-Hide and Transparency

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Dock does not hide | Auto-hide disabled | Enable `autohide` |
| Dock remains visible over application windows | Intelligent hide configuration | Check `intellihide` |
| Dock does not hide in fullscreen | Fullscreen auto-hide disabled | Check `autohide-in-fullscreen` |
| Dock does not appear when moving the pointer | Extension or Shell issue | Inspect GNOME Shell logs |
| Dock remains opaque | Incorrect transparency mode | Check `transparency-mode` |
| Background opacity has no effect | Dynamic mode or unsupported theme | Try fixed mode |
| Custom background color is ignored | Theme or customization setting | Inspect supported Dock settings |
| Setting command reports an unknown key | Different Dock version | List available GSettings keys |

Inspect the current auto-hide setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
```

Inspect the current transparency mode:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Inspect recent GNOME Shell messages:

```bash
journalctl --user -b | grep -i gnome-shell
```

# 🗁 Practical Lab

**Objective:** Configure Ubuntu Dock auto-hide and transparency.

**STEP 1: INSPECT AUTO-HIDE**

Run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
```

Record the current value.

**STEP 2: ENABLE AUTO-HIDE**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
```

Move the pointer away from the dock and observe its behavior.

**STEP 3: TEST INTELLIGENT AUTO-HIDE**

If supported, enable intelligent hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

Open a window and move it toward the dock.

Observe whether the dock moves out of the window's way.

**STEP 4: ENABLE FULLSCREEN AUTO-HIDE**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen true
```

Open an application in fullscreen mode and inspect the dock's behavior.

**STEP 5: SET DYNAMIC TRANSPARENCY**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'DYNAMIC'
```

Observe how the dock background changes when windows overlap its area.

**STEP 6: TEST FIXED TRANSPARENCY**

Run:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'FIXED'
```

Set the background opacity:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 0.5
```

Observe the dock appearance.

**STEP 7: RESTORE DEFAULT SETTINGS**

Restore auto-hide:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock autohide
```

Restore intelligent hide:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock intellihide
```

Restore fullscreen auto-hide:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen
```

Restore transparency mode:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Restore background opacity:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock background-opacity
```

# 🗁 Knowledge Check

1. What is the purpose of Dock auto-hide?
2. Which GSettings key controls automatic dock visibility?
3. What is the difference between auto-hide and intelligent auto-hide?
4. Which setting controls Dock visibility in fullscreen applications?
5. What is the purpose of Dock transparency?
6. What is the difference between fixed and dynamic transparency?
7. Which GSettings key controls the transparency mode?
8. What does an opacity value of `0.0` represent?
9. What does an opacity value of `1.0` represent?
10. Why might the background-opacity setting have no visible effect?
11. How can you inspect all available Dock settings?
12. Why can transparency behavior differ between Ubuntu releases?

# 🗁 Key Takeaways

* Ubuntu Dock supports automatic visibility and appearance customization.
* The `autohide` setting controls automatic dock visibility.
* The `intellihide` setting controls intelligent hiding behavior.
* Fullscreen auto-hide can keep the entire screen available for applications.
* Fixed and dynamic transparency provide different visual behaviors.
* Background opacity controls the dock's background appearance when supported.
* Dock themes and extension versions influence customization options.
* GSettings and Dconf provide command-line access to Dock configuration.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [Dash to Dock](https://github.com/micheleg/dash-to-dock)
* [GNOME GSettings](https://developer.gnome.org/gio/stable/GSettings.html)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
