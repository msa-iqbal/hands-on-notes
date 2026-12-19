# GNOME

**GNOME** is one of the most widely used desktop environments in the Linux ecosystem. It provides a modern graphical interface, integrated system settings, application management, workspace navigation, and a consistent application ecosystem.

GNOME is designed around simplicity, accessibility, and a focused desktop workflow. It is the default desktop environment in distributions such as Ubuntu and Fedora Workstation.

This guide explores GNOME's architecture, components, configuration, applications, extensions, command-line tools, and practical administration.

# 🗁 What Is GNOME?

GNOME is a free and open-source desktop environment developed by the GNOME Project.

Its goal is to provide a usable, consistent, and accessible graphical environment for Linux and other Unix-like operating systems.

Key characteristics include:

* Modern graphical interface.
* Activities Overview and application launcher.
* Integrated virtual workspaces.
* GNOME Shell extensions.
* GTK application ecosystem.
* Integrated system settings.
* Strong Wayland support.
* Accessibility features.
* Desktop search and notifications.

GNOME is more than a graphical shell. It includes a collection of applications, libraries, background services, configuration tools, and desktop infrastructure.

# 🗁 GNOME Desktop Architecture

GNOME consists of several cooperating components.

```mermaid
flowchart TD
    A["GNOME Desktop Environment"] --> B["GNOME Shell"]
    A --> C["GNOME Applications"]
    A --> D["GNOME Settings"]
    A --> E["GNOME Services and Libraries"]

    B --> F["Mutter"]
    B --> G["Activities Overview"]
    B --> H["Panels and Application Launcher"]

    F --> I["Wayland Compositor / X11 Window Manager"]

    C --> J["GTK"]
    D --> J
    E --> K["GLib and GIO"]

    I --> L["Graphics Drivers"]
    L --> M["Display Hardware"]
```

The major components have distinct responsibilities.

| Component | Responsibility |
|---|---|
| GNOME Shell | Main desktop interface |
| Mutter | Window manager and Wayland compositor |
| GTK | Graphical application toolkit |
| GLib | Core application infrastructure |
| GIO | Filesystem, networking, and application I/O abstractions |
| GNOME Settings | System configuration |
| GNOME Control Center | Settings application |
| GDM | Common GNOME display manager |
| Nautilus | File management |

# 🗁 GNOME Shell

**GNOME Shell** provides the primary graphical interface.

It manages the desktop experience and integrates several important features:

* Top bar.
* Activities Overview.
* Application launcher.
* Workspace navigation.
* Application switching.
* Notifications.
* Quick settings.
* System status indicators.

GNOME Shell is designed to provide a consistent interface without requiring users to manage every desktop component independently.

# 🗁 Mutter

**Mutter** is GNOME's window manager and Wayland compositor.

It is responsible for managing application windows and coordinating graphical output.

Its responsibilities include:

* Window positioning.
* Window resizing.
* Focus management.
* Window decorations.
* Display composition.
* Input coordination.
* Workspace integration.
* Graphics rendering coordination.

Under Wayland, Mutter performs the compositor responsibilities required to manage the graphical session.

Under X11, it functions as the window manager and works with the X server.

# 🗁 GTK

**GTK** is a cross-platform graphical application toolkit used by GNOME applications.

It provides reusable graphical components for building desktop applications.

Examples include:

* Buttons.
* Menus.
* Dialogs.
* Text fields.
* Application windows.
* Lists and tables.
* Navigation components.

GTK allows developers to build applications that integrate with the GNOME desktop experience.

GTK is also used by applications outside GNOME.

Official documentation: [GTK](https://www.gtk.org/).

# 🗁 GNOME User Interface

The GNOME interface emphasizes a clean layout and application-focused workflow.

Important interface elements include:

**Top Bar**

The top bar provides access to:

* Activities.
* Clock and calendar.
* System status.
* Quick settings.
* Notifications.

**Activities Overview**

The Activities Overview provides a centralized view of:

* Open application windows.
* Virtual workspaces.
* Application search.
* Application launcher.

**Application Grid**

The application grid displays installed graphical applications.

**Quick Settings**

Quick Settings provides convenient access to supported system controls, such as:

* Network connections.
* Audio volume.
* Screen brightness.
* Power controls.
* Settings shortcuts.

The available controls depend on the hardware and installed system components.

# 🗁 Activities Overview

Activities Overview is one of GNOME's central workflow features.

It provides a visual overview of the current desktop.

Users can:

* Switch between open windows.
* Search for applications.
* Launch applications.
* Move windows between workspaces.
* Navigate virtual desktops.

Common ways to open Activities Overview include:

* Pressing the Super key.
* Moving the pointer to the Activities hot corner, when enabled.
* Using the configured keyboard shortcut.

The Super key is usually the Windows key on a standard PC keyboard.

# 🗁 Application Launcher

GNOME includes an application launcher that displays installed graphical applications.

Applications can be searched by name or other indexed information.

The launcher also supports organizing applications into folders, depending on the GNOME version and desktop configuration.

Open Activities Overview and select the application grid to browse installed applications.

# 🗁 Virtual Workspaces

GNOME supports virtual workspaces, allowing users to organize windows into separate working areas.

For example:

| Workspace | Purpose |
|---|---|
| Workspace 1 | Code editor and development |
| Workspace 2 | Browser and documentation |
| Workspace 3 | Terminal and system monitoring |
| Workspace 4 | Communication and meetings |

Workspaces reduce desktop clutter and improve multitasking.

Users can navigate workspaces using keyboard shortcuts, touchpad gestures, or the Activities Overview.

Common keyboard shortcuts include:

| Shortcut | Action |
|---|---|
| `Super` | Open Activities Overview |
| `Super + Page Up` | Move to previous workspace |
| `Super + Page Down` | Move to next workspace |
| `Alt + Tab` | Switch between applications |
| `Super + A` | Open application grid in common GNOME configurations |

Keyboard behavior may vary by GNOME version, distribution, and customized shortcuts.

# 🗁 GNOME System Settings

GNOME Settings provides a graphical interface for configuring the desktop and supported system features.

Common configuration categories include:

* Network.
* Bluetooth.
* Background.
* Appearance.
* Notifications.
* Search.
* Multitasking.
* Applications.
* Privacy.
* Online Accounts.
* Sharing.
* Sound.
* Power.
* Displays.
* Mouse and Touchpad.
* Keyboard.
* Printers.
* Users.
* Accessibility.

Open Settings from the application launcher or run:

```bash
gnome-control-center
```

Some settings are managed by system services or hardware drivers, so available controls depend on the system.

# 🗁 GNOME Applications

GNOME provides a collection of integrated desktop applications.

| Application | Purpose |
|---|---|
| Files (Nautilus) | File and directory management |
| GNOME Console / Terminal | Command-line access |
| Text Editor | Editing text files and configuration files |
| GNOME Software | Graphical software management |
| Calendar | Managing calendar events |
| System Monitor | Monitoring processes and system resources |
| Calculator | Performing calculations |
| Clocks | Managing clocks, alarms, and timers |
| Document Viewer | Viewing supported document formats |
| Disks | Managing storage devices and partitions |

The installed application collection depends on the distribution and package selection.

# 🗁 GNOME Settings and Configuration Tools

GNOME provides several tools for inspecting and modifying desktop configuration.

**GNOME Settings**

The graphical settings application:

```bash
gnome-control-center
```

**GNOME Tweaks**

GNOME Tweaks exposes additional configuration options that are not always available in the standard Settings application.

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install gnome-tweaks
```

Launch it:

```bash
gnome-tweaks
```

Common uses include:

* Font configuration.
* Window titlebar behavior.
* Keyboard and mouse options.
* Appearance settings.
* Startup applications.

Available features depend on the GNOME version.

**Dconf Editor**

Dconf Editor provides access to advanced GNOME configuration settings.

Install it:

```bash
sudo apt install dconf-editor
```

Launch it:

```bash
dconf-editor
```

Changing low-level settings can affect desktop behavior. Understand the setting and its original value before modifying it.

# 🗁 GSettings

**GSettings** is a configuration system used by GNOME applications and components.

It provides a structured interface for reading and modifying settings stored through configuration backends, commonly dconf.

List available schemas:

```bash
gsettings list-schemas
```

Inspect keys in a schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read a setting:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Modify a setting:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Reset a setting to its default:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

List all values in a schema:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

GSettings is useful for desktop configuration, automation, and troubleshooting.

# 🗁 GNOME Extensions

GNOME Shell Extensions allow users to modify or extend the desktop interface.

Extensions can add features such as:

* Alternative docks and panels.
* Application indicators.
* System monitoring widgets.
* Window management enhancements.
* Workspace controls.
* Additional system menus.
* Appearance modifications.

Examples include:

* Dash to Dock.
* AppIndicator and KStatusNotifierItem Support.
* Caffeine.
* Clipboard Indicator.
* User Themes.

An extension management application may be available through the distribution's repositories.

For example, on supported Ubuntu releases:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Extension compatibility depends on the installed GNOME Shell version.

Official extension website: [GNOME Extensions](https://extensions.gnome.org/).

# 🗁 Manage GNOME Extensions

List installed extensions:

```bash
gnome-extensions list
```

Show enabled extensions:

```bash
gnome-extensions list --enabled
```

Show disabled extensions:

```bash
gnome-extensions list --disabled
```

Enable an extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

Disable an extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Inspect an extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

Extension management commands and available options can differ between GNOME Shell releases.

# 🗁 GNOME Appearance and Themes

GNOME supports customization of several visual elements.

Common customization areas include:

* GTK application themes.
* Icons.
* Cursor themes.
* Fonts.
* Wallpaper.
* Light and dark appearance.
* Shell appearance through supported extensions.

Install GNOME Tweaks:

```bash
sudo apt install gnome-tweaks
```

Open the application:

```bash
gnome-tweaks
```

For GNOME Shell themes, additional extension support may be necessary.

Theme compatibility depends on GTK version, GNOME Shell version, and the theme's implementation.

# 🗁 GNOME File Manager

**GNOME Files**, also known as Nautilus, is the default file manager in many GNOME-based distributions.

Features include:

* Directory navigation.
* File copying and moving.
* File search.
* Network location access.
* File permissions.
* Archive integration.
* Bookmarks.
* Multiple tabs and windows.

Launch it:

```bash
nautilus
```

Open a specific directory:

```bash
nautilus ~/Documents
```

Check its version:

```bash
nautilus --version
```

# 🗁 GNOME Session and Environment Information

You can inspect the current GNOME session through environment variables and system tools.

Check the desktop identifier:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Check the desktop session:

```bash
echo "$DESKTOP_SESSION"
```

Inspect GNOME Shell:

```bash
gnome-shell --version
```

Inspect Mutter:

```bash
mutter --version
```

Check the current login session:

```bash
loginctl
```

Inspect the GNOME display manager:

```bash
systemctl status gdm3
```

The exact environment variable values and command availability depend on the distribution and session.

# 🗁 GNOME Startup Applications

Applications can be configured to start automatically when a user logs in.

GNOME startup entries commonly use desktop entry files stored in:

```text
~/.config/autostart/
```

System-wide entries may be installed under:

```text
/etc/xdg/autostart/
/usr/share/applications/
```

Inspect user startup entries:

```bash
ls -la ~/.config/autostart/
```

Create a startup directory if needed:

```bash
mkdir -p ~/.config/autostart
```

A sample startup entry:

```ini
[Desktop Entry]
Type=Application
Name=Development Tools
Comment=Start development tools after login
Exec=gnome-terminal
X-GNOME-Autostart-enabled=true
```

Save the file as:

```text
~/.config/autostart/development-tools.desktop
```

The executable in `Exec` must exist and be accessible to the user.

To prevent an application from starting automatically, inspect its desktop entry and disable or remove the relevant user-level startup configuration.

# 🗁 GNOME Notifications

GNOME provides an integrated notification system.

Notifications can be generated by:

* Applications.
* Calendar events.
* Messaging tools.
* System services.
* Background tasks.

Users can configure notification behavior through Settings.

You can inspect relevant notification settings using:

```bash
gsettings list-recursively org.gnome.desktop.notifications
```

The available keys depend on the GNOME version.

# 🗁 GNOME and Wayland

GNOME has strong integration with Wayland.

In a typical GNOME Wayland session:

* Mutter acts as the compositor.
* GNOME Shell provides the desktop interface.
* Native Wayland applications communicate with the compositor.
* XWayland supports many legacy X11 applications.

Check the active session:

```bash
echo "$XDG_SESSION_TYPE"
```

Check the Wayland display variable:

```bash
echo "$WAYLAND_DISPLAY"
```

A GNOME Wayland session generally provides modern display scaling, input handling, and application isolation.

# 🗁 GNOME Performance Monitoring

GNOME performance can be monitored through command-line tools and graphical applications.

Check memory:

```bash
free -h
```

Inspect GNOME processes:

```bash
ps aux | grep -E 'gnome-shell|mutter|nautilus'
```

Monitor CPU and memory usage:

```bash
top
```

Check system logs:

```bash
journalctl -b
```

Inspect GNOME Shell-related errors:

```bash
journalctl -b | grep -i gnome-shell
```

For application-specific problems, inspect the application's logs rather than assuming that GNOME Shell is responsible.

# 🗁 Install GNOME on Ubuntu

On Ubuntu, GNOME is commonly installed as part of the default desktop experience.

To install a GNOME desktop package:

```bash
sudo apt update
sudo apt install gnome-shell
```

To install a fuller GNOME desktop environment package set:

```bash
sudo apt install ubuntu-desktop
```

The `ubuntu-desktop` metapackage installs Ubuntu's integrated desktop selection and may include Ubuntu-specific customizations.

A more upstream-oriented GNOME package selection may be available through:

```bash
sudo apt install vanilla-gnome-desktop
```

Package availability depends on the Ubuntu release and enabled repositories.

After installation, log out and select the appropriate GNOME session at the login screen.

# 🗁 Troubleshooting GNOME

**GNOME Shell becomes unresponsive**

Inspect system errors:

```bash
journalctl -b -p err
```

Inspect GNOME Shell logs:

```bash
journalctl -b | grep -i gnome-shell
```

**Extensions stop working after an update**

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable a problematic extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

**Settings do not apply**

Inspect the relevant configuration value:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Reset the affected key if necessary:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

**GNOME session fails to start**

Inspect the display manager:

```bash
systemctl status gdm3
```

Inspect session logs:

```bash
journalctl --user -b
```

Check system errors:

```bash
systemctl --failed
```

**File manager does not respond**

Inspect Nautilus:

```bash
ps aux | grep nautilus
```

Launch it from a terminal to observe error messages:

```bash
nautilus
```

# 🗁 Practical Exercises

**Exercise: Explore GNOME**

Explore the following desktop components:

* Activities Overview.
* Application Grid.
* Top Bar.
* Quick Settings.
* Virtual Workspaces.
* GNOME Settings.

Write a short explanation of each component.

**Exercise: Inspect GNOME versions**

Run:

```bash
gnome-shell --version
mutter --version
```

Record the installed versions.

**Exercise: Explore GSettings**

Run:

```bash
gsettings list-schemas
```

Then inspect:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Choose a non-critical setting, read its current value, change it, and restore its default.

**Exercise: Manage extensions**

Run:

```bash
gnome-extensions list
gnome-extensions list --enabled
```

Inspect an installed extension and identify its UUID.

**Exercise: Inspect startup applications**

Run:

```bash
ls -la ~/.config/autostart/
```

Identify any user-configured startup applications.

**Exercise: Monitor GNOME resources**

Run:

```bash
free -h
ps aux --sort=-%mem | head -15
```

Identify the processes consuming the most memory.

# 🗁 Knowledge Check

1. What is GNOME?
2. What is the responsibility of GNOME Shell?
3. What role does Mutter perform?
4. What is GTK?
5. What is the Activities Overview?
6. How do virtual workspaces improve productivity?
7. What is GSettings?
8. What is the relationship between GSettings and dconf?
9. What are GNOME Shell Extensions?
10. Where are user-level startup applications configured?
11. How can you inspect the current GNOME session type?
12. Which component provides Wayland compositing in GNOME?

# 🗁 Key Takeaways

* GNOME is a complete Linux desktop environment.
* GNOME Shell provides the main graphical interface.
* Mutter manages windows and performs Wayland compositing.
* GTK provides graphical components for GNOME applications.
* Activities Overview and virtual workspaces support application and window management.
* GNOME Settings provides the primary graphical configuration interface.
* GSettings and dconf provide structured desktop configuration.
* GNOME Extensions allow users to extend desktop functionality.
* Nautilus is GNOME's integrated file manager.
* GNOME has strong Wayland integration and supports many X11 applications through XWayland.
* GNOME can be customized and administered through graphical tools, command-line utilities, and configuration systems.

# 🗁 Further Reading

* [GNOME Official Website](https://www.gnome.org/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GNOME Shell](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Mutter](https://gitlab.gnome.org/GNOME/mutter)
* [GTK Documentation](https://docs.gtk.org/)
* [GNOME Extensions](https://extensions.gnome.org/)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [GNOME Help](https://help.gnome.org/)
