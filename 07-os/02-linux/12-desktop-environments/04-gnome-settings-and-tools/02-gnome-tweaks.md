# GNOME Tweaks

GNOME Tweaks is an advanced graphical configuration utility for the GNOME desktop environment. It provides additional customization options that are not exposed directly through the standard GNOME Settings application.

While GNOME Settings focuses on common desktop and system configuration, GNOME Tweaks provides more detailed controls for:

* Window appearance and behavior.
* GNOME Shell appearance.
* GTK application themes.
* Icon themes.
* Cursor themes.
* Fonts and typography.
* Keyboard and mouse behavior.
* Startup applications.
* Workspaces and window management.
* Additional desktop preferences.

GNOME Tweaks is particularly useful for users who want greater control over the GNOME desktop without manually editing configuration files.

# 🗁 Learning Objectives

By the end of this document, you will understand:

* What GNOME Tweaks is and why it is used.
* How to install and launch GNOME Tweaks.
* How to customize GNOME appearance.
* How to configure fonts, windows, and input devices.
* How to manage startup applications.
* How GNOME Tweaks differs from GNOME Settings.
* How to troubleshoot common customization problems.

# 🗁 What Is GNOME Tweaks?

GNOME Tweaks is a graphical utility designed to expose additional GNOME configuration options.

The standard GNOME Settings application provides essential configuration interfaces. However, some advanced desktop preferences are not available through its graphical panels.

GNOME Tweaks fills this gap by exposing additional settings through a convenient interface.

For example, GNOME Tweaks can allow users to:

* Change the GTK application theme.
* Change the icon theme.
* Change the cursor theme.
* Customize title-bar buttons.
* Adjust window focus behavior.
* Configure font rendering preferences.
* Manage certain startup applications.

The available options depend on the installed GNOME version, distribution, and supporting desktop components.

# 🗁 Installing GNOME Tweaks

On Ubuntu and other Debian-based distributions, install GNOME Tweaks using APT.

Update the package index:

```bash
sudo apt update
```

Install GNOME Tweaks:

```bash
sudo apt install gnome-tweaks
```

Verify the installation:

```bash
gnome-tweaks --version
```

If the version option is unavailable in a particular release, check the installed package:

```bash
dpkg -l gnome-tweaks
```

# 🗁 Launching GNOME Tweaks

There are several ways to launch GNOME Tweaks.

**Using the application overview**

1. Open the Activities Overview.
2. Search for `Tweaks`.
3. Select the Tweaks application.

**Using the terminal**

```bash
gnome-tweaks
```

GNOME Tweaks can also be launched from a desktop application menu if the distribution exposes it there.

# 🗁 GNOME Tweaks Interface

GNOME Tweaks organizes advanced configuration options into categories.

Depending on the installed version, the interface may contain sections such as:

* Appearance.
* Fonts.
* Keyboard and Mouse.
* Startup Applications.
* Top Bar.
* Window Titlebars.
* Windows.
* Workspaces.

```mermaid
flowchart TD
    A["GNOME Tweaks"] --> B["Appearance"]
    A --> C["Fonts"]
    A --> D["Keyboard and Mouse"]
    A --> E["Startup Applications"]
    A --> F["Top Bar"]
    A --> G["Window Titlebars"]
    A --> H["Windows"]
    A --> I["Workspaces"]

    B --> J["GTK Themes"]
    B --> K["Icons and Cursors"]
    C --> L["Interface and Document Fonts"]
    D --> M["Input Behavior"]
    E --> N["Automatic Application Startup"]
    F --> O["Top Bar Preferences"]
    G --> P["Title Bar Buttons"]
    H --> Q["Window Behavior"]
    I --> R["Workspace Configuration"]
```

Not every GNOME version exposes all these categories.

# 🗁 Appearance

The Appearance section provides controls for customizing the visual appearance of supported desktop components.

Depending on the GNOME version, it may include:

* Applications theme.
* Shell theme.
* Icon theme.
* Cursor theme.

These settings affect different parts of the desktop and should not be treated as interchangeable.

# 🗁 Applications Theme

The applications theme controls the visual style used by GTK-based applications.

It can influence:

* Application backgrounds.
* Buttons.
* Input fields.
* Menus.
* Dialogs.
* Scrollbars.
* Other GTK interface elements.

For example, a GTK theme may change the appearance of file managers, text editors, and other GTK applications.

Theme compatibility depends on the GTK version used by each application.

# 🗁 GNOME Shell Theme

The GNOME Shell theme controls the visual appearance of GNOME Shell interface elements.

Depending on the theme and GNOME version, this may include:

* Top bar.
* Activities Overview.
* Application grid.
* System menus.
* Shell notifications.
* Other desktop shell elements.

Changing the Shell theme generally requires GNOME Shell theme support and a compatible theme.

On some systems, the Shell theme option may be unavailable until the required extension support is installed and enabled.

# 🗁 Icon Theme

An icon theme changes the icons used by supported desktop applications and interfaces.

It can affect:

* Application icons.
* Folder icons.
* File-type icons.
* Device icons.
* Common interface icons.

An icon theme is usually installed as a collection of icon resources in a recognized icon-theme directory.

Common locations include:

```text
~/.local/share/icons/
```

and:

```text
/usr/share/icons/
```

User-installed icon themes generally belong in the user's home directory.

# 🗁 Cursor Theme

The cursor theme controls the visual appearance of the mouse pointer.

It may change:

* Normal pointer.
* Text selection pointer.
* Resize pointers.
* Busy indicators.
* Link pointer.
* Drag-and-drop indicators.

Cursor themes are commonly installed in:

```text
~/.local/share/icons/
```

or:

```text
/usr/share/icons/
```

A compatible cursor theme should include the required cursor resources and theme metadata.

# 🗁 Fonts

The Fonts section provides additional typography configuration.

Depending on the GNOME Tweaks version, available settings may include:

* Interface font.
* Document font.
* Monospace font.
* Legacy window title font.
* Font scaling factor.
* Antialiasing.
* Hinting.
* Subpixel rendering options.

The exact options depend on the installed GNOME and font-rendering stack.

# 🗁 Interface Font

The interface font is used by desktop interface elements and supported applications.

Examples include:

* Menus.
* Dialogs.
* Labels.
* Application controls.
* Desktop interface text.

Changing the interface font can make desktop text easier to read or create a different visual style.

# 🗁 Document Font

The document font is used by applications that respect the corresponding desktop preference.

It may influence the default typography of certain document-oriented applications.

Not all applications follow this preference. Many applications manage their own fonts.

# 🗁 Monospace Font

A monospace font assigns the same horizontal width to each character.

It is commonly used in:

* Terminal applications.
* Source-code editors.
* Programming environments.
* Log viewers.
* Configuration editors.

Examples of monospace fonts include:

* DejaVu Sans Mono.
* Ubuntu Mono.
* JetBrains Mono.
* Fira Code.
* Cascadia Mono.

# 🗁 Font Scaling

The font scaling factor adjusts the apparent size of text in supported desktop interfaces.

For example, increasing the scaling factor can make text easier to read on high-resolution displays.

Font scaling is different from display scaling:

| Setting | Purpose |
|---|---|
| Font scaling | Changes the apparent size of text |
| Display scaling | Changes the overall scale of interface elements |
| Font selection | Changes the typeface |
| Font hinting | Adjusts glyph rendering against the pixel grid |

# 🗁 Antialiasing and Hinting

Font rendering preferences affect how text appears on the display.

**Antialiasing**

Antialiasing smooths the edges of rendered text to reduce visible pixelation.

**Hinting**

Hinting adjusts font rendering so that glyphs align more effectively with the display's pixel grid.

**Subpixel rendering**

Subpixel rendering uses the physical subpixel arrangement of a display to improve perceived text sharpness.

Its availability and usefulness depend on the display technology and rendering environment.

Modern desktop configurations may use different rendering behavior depending on the display server and graphics stack.

# 🗁 Keyboard and Mouse

The Keyboard and Mouse section exposes additional input-device preferences.

Depending on the installed version, it may provide controls for:

* Keyboard behavior.
* Mouse behavior.
* Touchpad behavior.
* Middle-click paste.
* Mouse acceleration.
* Pointer-related preferences.
* Additional input-device options.

Some controls may overlap with options available in GNOME Settings.

# 🗁 Mouse Behavior

Mouse-related options can affect how the pointer responds to movement and input.

Examples include:

* Acceleration behavior.
* Middle-click paste.
* Pointer-related preferences.

Mouse acceleration changes the relationship between physical mouse movement and pointer movement on the screen.

# 🗁 Touchpad Behavior

Touchpad options depend on hardware capabilities and the active input stack.

Some supported preferences may include:

* Tap-to-click.
* Natural scrolling.
* Touchpad behavior.
* Additional gesture-related settings.

GNOME Settings may provide the primary touchpad configuration interface on modern releases.

# 🗁 Startup Applications

The Startup Applications section allows users to configure applications that should launch automatically when they log in.

Examples include:

* Communication applications.
* Cloud synchronization clients.
* Clipboard managers.
* Development utilities.
* Background productivity applications.

A startup application can be useful when a program needs to be available immediately after login.

However, unnecessary startup applications can increase login time and consume system resources.

# 🗁 Adding a Startup Application

A typical graphical workflow is:

1. Open GNOME Tweaks.
2. Select Startup Applications.
3. Choose the option to add an application.
4. Select the desired application.
5. Confirm the selection.

The exact interface depends on the GNOME Tweaks version.

# 🗁 Managing Startup Applications with Desktop Files

Linux desktop applications commonly use `.desktop` launcher files.

User-specific autostart entries are typically stored in:

```text
~/.config/autostart/
```

System-wide desktop launchers may be stored in:

```text
/usr/share/applications/
```

A user-specific autostart entry can reference an executable or an installed desktop application.

Example:

```ini
[Desktop Entry]
Type=Application
Name=Example Application
Exec=example-app
Terminal=false
X-GNOME-Autostart-enabled=true
```

Save this file as:

```text
~/.config/autostart/example-app.desktop
```

Create the directory if it does not exist:

```bash
mkdir -p ~/.config/autostart
```

The application must be installed and its executable must be available.

# 🗁 Disabling Unnecessary Startup Applications

To reduce unnecessary startup activity:

1. Open Startup Applications.
2. Review the configured entries.
3. Identify applications that do not need to launch automatically.
4. Disable or remove unnecessary entries.
5. Log out and back in to test the result.

Do not disable essential desktop services or applications without understanding their purpose.

# 🗁 Top Bar

The Top Bar section exposes additional GNOME Shell top-bar preferences when supported.

Depending on the GNOME version, options may include:

* Clock visibility.
* Date visibility.
* Weekday visibility.
* Calendar-related display preferences.
* Battery percentage.

Some of these options may already be available through GNOME Settings or distribution-specific tools.

# 🗁 Window Titlebars

The Window Titlebars section manages selected title-bar preferences.

Depending on the environment, it may allow users to configure the visibility or position of common window controls.

Common title-bar buttons include:

* Minimize.
* Maximize.
* Close.

For example, users may choose to display minimize and maximize buttons if they are not visible by default.

# 🗁 Window Behavior

The Windows section provides additional window-management preferences.

Depending on the installed version, these may include:

* Window focus behavior.
* Window actions.
* Resize behavior.
* Title-bar interactions.
* Additional window-related preferences.

The exact controls depend on the GNOME Shell and Mutter versions.

# 🗁 Focus Behavior

Window focus determines which window receives keyboard input.

Common focus models include:

**Click to focus**

A window becomes active when the user clicks it.

**Focus on hover**

A window becomes active when the pointer moves over it.

Focus behavior can affect multitasking and desktop navigation.

# 🗁 Workspaces

Workspaces provide separate virtual desktop areas for organizing application windows.

For example, a developer might organize workspaces as follows:

| Workspace | Purpose |
|---|---|
| Workspace 1 | Web browser and research |
| Workspace 2 | Code editor and development tools |
| Workspace 3 | Terminal and system administration |
| Workspace 4 | Communication applications |

Depending on the GNOME version, GNOME Tweaks may expose additional workspace preferences.

Modern GNOME versions commonly manage dynamic workspace behavior through GNOME Shell.

# 🗁 GNOME Tweaks and GNOME Settings

GNOME Tweaks and GNOME Settings serve related but different purposes.

| Feature | GNOME Settings | GNOME Tweaks |
|---|---|---|
| Network configuration | Yes | No |
| Display configuration | Yes | No |
| Sound configuration | Yes | No |
| Bluetooth configuration | Yes | No |
| Accessibility | Yes | Limited or no |
| GTK theme selection | Version-dependent | Supported where available |
| Icon theme selection | Limited | Supported |
| Cursor theme selection | Limited | Supported |
| Font customization | Basic options | Additional options |
| Window behavior | Basic options | Additional options |
| Startup applications | Version-dependent | Supported in versions that include the panel |
| Workspace preferences | Basic options | Additional options in supported versions |

GNOME Settings is intended for general desktop and system configuration. GNOME Tweaks focuses on additional customization.

# 🗁 GNOME Tweaks and GNOME Extensions

GNOME Tweaks and GNOME Extensions are separate tools.

GNOME Tweaks modifies supported configuration preferences.

GNOME Extensions add or modify desktop functionality through extension-based customization.

For example:

| Tool | Example |
|---|---|
| GNOME Tweaks | Change the icon theme |
| GNOME Tweaks | Adjust title-bar buttons |
| GNOME Tweaks | Configure interface fonts |
| GNOME Extensions | Add a clipboard manager |
| GNOME Extensions | Customize the desktop panel |
| GNOME Extensions | Add additional shell functionality |

Some appearance options, especially GNOME Shell themes, may require extension support.

# 🗁 Configuration Through the Terminal

Some GNOME preferences can also be managed through command-line configuration tools.

Inspect a setting:

```bash
gsettings get org.gnome.desktop.interface font-name
```

Change the interface font:

```bash
gsettings set org.gnome.desktop.interface font-name 'Ubuntu 11'
```

Inspect the icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Change the icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwaita'
```

Inspect the cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Change the cursor theme:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

The selected theme must be installed and available to the desktop session.

Reset a preference:

```bash
gsettings reset org.gnome.desktop.interface font-name
```

These examples use common GNOME schemas and keys. Available keys and accepted values can vary by GNOME version.

# 🗁 Inspecting Available Configuration Keys

Use `gsettings list-schemas` to inspect installed schemas:

```bash
gsettings list-schemas
```

Inspect keys in a particular schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Display the available value and description for a key:

```bash
gsettings describe org.gnome.desktop.interface font-name
```

Inspect the complete schema:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

These commands are useful when investigating settings that are not directly exposed in GNOME Tweaks.

# 🗁 Troubleshooting GNOME Tweaks

# 🗁 GNOME Tweaks Is Not Installed

If the command is unavailable, check whether the package is installed:

```bash
dpkg -l gnome-tweaks
```

On Ubuntu, install it with:

```bash
sudo apt update
sudo apt install gnome-tweaks
```

# 🗁 Theme Options Are Missing

If theme options are unavailable or do not appear to work:

1. Verify that the theme is installed.
2. Check that the theme supports the relevant GTK version.
3. Confirm that the theme is installed in a recognized directory.
4. Check whether GNOME Shell theme support requires an extension.
5. Log out and back in if necessary.

Inspect common theme directories:

```bash
ls ~/.local/share/themes/
ls /usr/share/themes/
```

Inspect icon themes:

```bash
ls ~/.local/share/icons/
ls /usr/share/icons/
```

# 🗁 GNOME Shell Theme Cannot Be Changed

GNOME Shell themes are different from GTK application themes.

A GTK theme may change application appearance without changing the top bar or Activities Overview.

To customize GNOME Shell:

1. Verify the installed GNOME Shell version.
2. Check whether compatible Shell theme support is available.
3. Install a compatible theme.
4. Enable the required extension if applicable.
5. Select the Shell theme through a supported configuration tool.

Shell theme compatibility can be affected by GNOME Shell version changes.

# 🗁 Font Changes Are Not Visible

If a font change does not affect an application:

* Check whether the application uses GTK.
* Determine whether the application manages its own fonts.
* Verify the selected font is installed.
* Restart the affected application.
* Check whether the setting applies to the current session.

Some applications, particularly those using different UI toolkits, may not follow GNOME font preferences.

# 🗁 Startup Applications Do Not Launch

If a configured startup application does not launch:

1. Confirm that the application is installed.
2. Verify that its executable is available.
3. Inspect its `.desktop` file.
4. Check whether the autostart entry is enabled.
5. Look for application errors in the system journal.

Check the user autostart directory:

```bash
ls -la ~/.config/autostart/
```

Inspect a specific entry:

```bash
cat ~/.config/autostart/example-app.desktop
```

# 🗁 Restoring Default Settings

If a customization produces an unexpected result, restore the affected preference rather than resetting the entire desktop configuration.

For example:

```bash
gsettings reset org.gnome.desktop.interface font-name
```

Restore the default icon theme preference:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Restore the default cursor theme preference:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

The default value is determined by the installed schema and desktop distribution.

# 🗁 Practical Exercises

# 🗁 Exercise: Install and Explore GNOME Tweaks

1. Install GNOME Tweaks.
2. Launch the application.
3. Explore all available sections.
4. Identify settings that are not available in GNOME Settings.
5. Record your GNOME Tweaks version.

# 🗁 Exercise: Customize Desktop Appearance

1. Open the Appearance section.
2. Inspect the available GTK themes.
3. Inspect the available icon themes.
4. Inspect the available cursor themes.
5. Change one setting at a time.
6. Observe which desktop components are affected.
7. Restore your preferred appearance.

# 🗁 Exercise: Configure Fonts

1. Open the Fonts section.
2. Inspect the interface font.
3. Inspect the document font.
4. Select a monospace font.
5. Adjust the font scaling factor if available.
6. Compare the appearance of text before and after the changes.

# 🗁 Exercise: Manage Startup Applications

1. Open Startup Applications.
2. Review the configured applications.
3. Identify unnecessary startup entries.
4. Disable an application that does not need to launch automatically.
5. Log out and back in.
6. Verify that the application no longer starts automatically.

# 🗁 Exercise: Configure GNOME Through GSettings

Inspect the current interface font:

```bash
gsettings get org.gnome.desktop.interface font-name
```

Inspect available keys:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Inspect the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Restore the default icon theme preference:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Compare the terminal configuration with the corresponding graphical preferences.

# 🗁 Knowledge Check

1. What is GNOME Tweaks?
2. How does GNOME Tweaks differ from GNOME Settings?
3. Which package installs GNOME Tweaks on Ubuntu?
4. What is the difference between GTK themes and GNOME Shell themes?
5. What does an icon theme control?
6. What is a monospace font?
7. What is font scaling?
8. What is the purpose of Startup Applications?
9. Where are user-specific autostart entries stored?
10. What is the difference between GNOME Tweaks and GNOME Extensions?
11. Which command displays available GSettings keys?
12. Why might an application ignore a font preference configured in GNOME Tweaks?

# 🗁 Key Takeaways

* GNOME Tweaks is an advanced customization utility for GNOME.
* It exposes additional preferences that may not be available in GNOME Settings.
* It supports customization of GTK themes, icons, cursors, fonts, and selected window behaviors.
* It can manage startup applications in versions that include the corresponding panel.
* GNOME Shell themes are different from GTK application themes.
* GNOME Extensions provide additional desktop functionality and are separate from GNOME Tweaks.
* GSettings allows users to inspect and modify many GNOME configuration values.
* Available options depend on the GNOME version, distribution, installed extensions, and desktop configuration.

# 🗁 Further Reading

* [GNOME Tweaks Source Code](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [GNOME Documentation](https://developer.gnome.org/)
* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [GNOME Shell Documentation](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Ubuntu Documentation](https://help.ubuntu.com/)
