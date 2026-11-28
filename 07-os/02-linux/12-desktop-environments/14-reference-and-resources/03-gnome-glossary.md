# GNOME Glossary

GNOME is a complete desktop environment built around a collection of graphical components, system services, libraries, applications, and configuration tools.

Understanding GNOME terminology makes it easier to:

* Configure and customize the desktop.
* Understand Linux desktop architecture.
* Troubleshoot graphical session problems.
* Work with GNOME Shell extensions.
* Understand GTK application development.
* Manage desktop settings using GSettings and Dconf.
* Follow GNOME documentation and development discussions.

This glossary provides definitions of important GNOME, Linux desktop, GTK, and graphical-session terms.

# 🗁 GNOME Core Concepts

### 🖆 GNOME

**GNOME (GNU Network Object Model Environment)** is a free and open-source desktop environment for Linux and other Unix-like operating systems.

It provides:

* A graphical desktop interface.
* Application launching and management.
* Window management.
* Desktop settings.
* System integration.
* Accessibility features.
* Desktop applications.

GNOME uses GNOME Shell as its primary graphical desktop interface.

### 🖆 GNOME Shell

GNOME Shell is the graphical shell responsible for the main GNOME desktop experience.

It provides:

* Top bar.
* Activities Overview.
* Application grid.
* Workspaces.
* Notifications.
* Quick Settings.
* Window management integration.

GNOME Shell is primarily written using JavaScript and GJS.

### 🖆 Mutter

Mutter is the window manager and compositor used by GNOME Shell.

Its responsibilities include:

* Managing application windows.
* Compositing graphical output.
* Handling window positioning.
* Managing display-related behavior.
* Supporting Wayland sessions.
* Providing window-management functionality.

### 🖆 Desktop Environment (DE)

A desktop environment is a collection of graphical components that provides a complete desktop experience.

Examples include:

* GNOME.
* KDE Plasma.
* Xfce.
* Cinnamon.
* MATE.
* LXQt.

A desktop environment typically includes a window manager, panel or shell, settings applications, file manager, and other utilities.

### 🖆 Desktop Shell

A desktop shell provides the primary interactive interface of a desktop environment.

GNOME Shell is GNOME's desktop shell.

It is responsible for elements such as the overview, top bar, application launcher, and desktop interactions.

### 🖆 Activities Overview

Activities Overview is GNOME's workspace and application navigation interface.

It provides access to:

* Open windows.
* Workspaces.
* Application search.
* Application grid.
* Window switching.

It can be opened using the Super key or the Activities button, depending on the configuration.

### 🖆 Application Grid

The Application Grid displays installed graphical applications in a launcher interface.

Users can:

* Launch applications.
* Browse installed applications.
* Search for applications.
* Organize applications into folders.

### 🖆 Top Bar

The top bar is the horizontal panel at the top of the GNOME desktop.

It commonly contains:

* Activities.
* Clock and calendar.
* System indicators.
* Quick Settings.
* Application status information.

Its appearance and available indicators depend on the GNOME version and extensions.

### 🖆 Quick Settings

Quick Settings is a GNOME Shell interface for accessing frequently used system controls.

Common controls include:

* Wi-Fi.
* Bluetooth.
* Sound volume.
* Screen brightness.
* Power mode.
* Accessibility.
* Settings shortcuts.

Available controls depend on the system and hardware.

### 🖆 Workspace

A workspace is a virtual desktop used to organize application windows.

GNOME supports multiple workspaces so users can separate different activities without requiring additional physical displays.

### 🖆 Dynamic Workspaces

Dynamic workspaces are automatically managed workspaces.

GNOME can create additional workspaces when needed and remove unused ones, depending on the configured workspace behavior and GNOME version.

### 🖆 Overview

The Overview is GNOME's interface for navigating open windows, workspaces, and applications.

It is closely associated with Activities Overview.

### 🖆 Hot Corner

A hot corner is a screen corner that triggers a desktop action when the pointer moves into it.

GNOME commonly uses the upper-left corner for Activities Overview, although behavior can be changed or extended.

### 🖆 Notification

A notification is a temporary message displayed by an application or system service.

Notifications may include:

* Application alerts.
* Download status.
* Calendar reminders.
* System events.
* Messaging updates.

### 🖆 Notification Center

The notification center provides access to recent notifications and calendar information.

Its exact behavior and interface vary across GNOME releases.

# 🗁 GNOME Desktop Architecture

### 🖆 Display Server

A display server manages graphical communication between applications and display hardware.

Linux desktop environments commonly use:

* X11.
* Wayland.

GNOME supports both display-server technologies, depending on the distribution and session configuration.

### 🖆 X11

X11, also called X Window System, is a mature window-system protocol used by traditional Linux graphical desktops.

It provides a client-server architecture for graphical applications.

### 🖆 Xorg

Xorg is a widely used implementation of the X Window System.

It provides an X11 display server for Linux graphical sessions.

### 🖆 Wayland

Wayland is a modern display protocol designed to provide communication between graphical clients and a compositor.

GNOME uses Mutter as its Wayland compositor.

### 🖆 Compositor

A compositor combines application window surfaces into the final image displayed on the screen.

It can provide:

* Window animations.
* Transparency.
* Shadows.
* Visual effects.
* Display composition.
* Frame scheduling.

Mutter performs this role in GNOME.

### 🖆 Window Manager

A window manager controls application windows.

Its responsibilities commonly include:

* Window placement.
* Window resizing.
* Focus management.
* Minimize and maximize behavior.
* Window decorations.
* Workspace management.

Mutter provides GNOME's window-management functionality.

### 🖆 Display Manager

A display manager provides the graphical login screen and starts graphical user sessions.

Examples include:

* GDM.
* SDDM.
* LightDM.

GNOME commonly uses GDM.

### 🖆 GDM

GDM stands for GNOME Display Manager.

It manages graphical login sessions and can provide the GNOME login screen.

### 🖆 Session

A desktop session represents a running graphical user environment.

A GNOME session may include:

* GNOME Shell.
* Mutter.
* Session services.
* D-Bus services.
* Desktop applications.
* User-specific configuration.

### 🖆 Login Session

A login session begins when a user successfully authenticates through a login manager or another supported mechanism.

It establishes the user's graphical or terminal environment.

### 🖆 Graphical Session

A graphical session is an interactive desktop environment that provides a display, window management, and graphical applications.

### 🖆 XDG

XDG refers to specifications maintained by freedesktop.org for interoperability among Linux desktop environments.

These specifications cover areas such as:

* User configuration directories.
* Application desktop entries.
* MIME types.
* Autostart applications.
* Desktop integration.

### 🖆 XDG Base Directory Specification

This specification defines standard directories for user configuration, application data, cache, and state.

Important environment variables include:

* `XDG_CONFIG_HOME`
* `XDG_DATA_HOME`
* `XDG_CACHE_HOME`
* `XDG_STATE_HOME`

### 🖆 Desktop Entry

A desktop entry is a metadata file describing a graphical application or desktop action.

Desktop entries commonly use the `.desktop` extension.

Example:

```ini
[Desktop Entry]
Name=Example Application
Exec=example-app
Icon=example-app
Type=Application
Categories=Utility;
```

### 🖆 Autostart

Autostart refers to applications or services configured to start automatically when a user logs in.

User-level autostart entries are commonly stored in:

```text
~/.config/autostart/
```

System-wide entries may be stored in:

```text
/etc/xdg/autostart/
```

# 🗁 GNOME Configuration Technologies

### 🖆 GSettings

GSettings is a settings API provided by GIO.

It allows applications to read and modify structured configuration values.

Example:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 Dconf

Dconf is a configuration storage system commonly used by GNOME.

It stores settings in a database and provides command-line tools for inspecting and modifying configuration.

Example:

```bash
dconf dump /org/gnome/
```

### 🖆 GSettings Schema

A GSettings schema defines the available settings for an application or component.

A schema specifies:

* Setting names.
* Data types.
* Default values.
* Descriptions.
* Optional constraints.

### 🖆 GSettings Key

A GSettings key represents an individual configuration value inside a schema.

For example, `gtk-theme` is a key in the `org.gnome.desktop.interface` schema.

### 🖆 Schema ID

A schema ID uniquely identifies a GSettings schema.

Example:

```text
org.gnome.desktop.interface
```

### 🖆 Dconf Database

A Dconf database stores configuration values.

The common user database is:

```text
~/.config/dconf/user
```

### 🖆 Dconf Profile

A Dconf profile specifies which configuration databases should be used.

A profile can combine user and system databases.

### 🖆 Dconf Lock

A Dconf lock is an administrator-enforced restriction that prevents users from changing selected settings.

Locks are useful in managed desktop environments.

### 🖆 GVariant

GVariant is a data type system used by GLib and GIO.

GSettings uses GVariant types to represent configuration values.

Examples include:

* Strings.
* Booleans.
* Integers.
* Arrays.
* Tuples.
* Dictionaries.

### 🖆 GLib

GLib is a foundational library used by GNOME and many other Linux applications.

It provides:

* Data structures.
* Main event loop.
* Object system integration.
* File utilities.
* Threading utilities.
* Platform abstractions.

### 🖆 GIO

GIO is a library built on GLib that provides APIs for file operations, networking, application information, and other system integration features.

### 🖆 D-Bus

D-Bus is an inter-process communication system used by Linux desktop applications and services.

It enables applications to communicate through messages.

### 🖆 Session Bus

The session bus provides communication between applications and services belonging to a user session.

### 🖆 System Bus

The system bus provides communication with system-level services.

It is commonly used for hardware, network, power, and other privileged operations.

# 🗁 GTK and GNOME Application Development

### 🖆 GTK

GTK is a cross-platform graphical user interface toolkit used by GNOME applications.

It provides widgets and components such as:

* Buttons.
* Text fields.
* Windows.
* Dialogs.
* Menus.
* Lists.
* Layout containers.

### 🖆 GTK 3

GTK 3 is an earlier major version of GTK.

Many traditional Linux desktop applications use GTK 3.

### 🖆 GTK 4

GTK 4 is a newer major version of GTK.

It includes improvements to rendering, widgets, layout management, and application development APIs.

### 🖆 Libadwaita

Libadwaita is a library that provides GNOME-oriented application design components and styling conventions.

It is commonly used by modern GNOME applications built with GTK 4.

### 🖆 Adwaita

Adwaita is GNOME's default visual design theme.

It provides the standard appearance used by many GNOME applications.

### 🖆 GNOME Human Interface Guidelines (HIG)

The GNOME Human Interface Guidelines describe design principles and recommendations for GNOME applications.

They cover:

* Application layout.
* Navigation.
* Typography.
* Controls.
* Accessibility.
* Interaction design.
* Visual consistency.

### 🖆 Widget

A widget is a graphical interface component.

Examples include buttons, labels, switches, text fields, and menus.

### 🖆 Window

A window is a graphical container that displays an application's interface.

### 🖆 Dialog

A dialog is a secondary window or interface used to display information or request user input.

### 🖆 Header Bar

A header bar is a GTK interface component commonly used at the top of GNOME application windows.

It may contain:

* Window controls.
* Application title.
* Navigation controls.
* Menus.
* Action buttons.

### 🖆 CSS

CSS stands for Cascading Style Sheets.

GTK supports CSS-based styling for application interfaces.

GNOME Shell also uses CSS for styling shell components and extension interfaces.

### 🖆 GTK CSS

GTK CSS controls the visual appearance of GTK widgets.

A user-level stylesheet may be located at:

```text
~/.config/gtk-3.0/gtk.css
```

or:

```text
~/.config/gtk-4.0/gtk.css
```

The extent to which applications honor custom CSS depends on their toolkit and design framework.

# 🗁 GNOME Shell Extensions

### 🖆 GNOME Extension

A GNOME Shell extension is an add-on that modifies or extends GNOME Shell functionality.

Extensions can customize:

* Top bar.
* Dock.
* Application menu.
* Workspaces.
* Window behavior.
* Desktop appearance.
* Productivity features.

### 🖆 Extension UUID

UUID stands for Universally Unique Identifier.

GNOME Shell extensions use a UUID to identify each extension.

Example:

```text
example-extension@example.com
```

The UUID is commonly used as the extension directory name.

### 🖆 Extension Metadata

Extension metadata is information stored in a file named `metadata.json`.

It identifies the extension and describes compatibility information.

### 🖆 Extension Manager

Extension Manager is a graphical application for managing GNOME Shell extensions.

It can support:

* Installing extensions.
* Enabling extensions.
* Disabling extensions.
* Removing extensions.
* Managing extension preferences.

### 🖆 User Themes Extension

User Themes is a GNOME Shell extension that enables shell theme selection through supported GNOME appearance settings.

It is commonly used when customizing GNOME Shell themes.

### 🖆 Extension Compatibility

Extension compatibility refers to whether an extension works with a particular GNOME Shell version.

An extension may stop working after a GNOME upgrade because internal APIs or shell behavior have changed.

### 🖆 Extension Preferences

Extension preferences are configurable options exposed by an extension.

They may be implemented using GSettings and a preferences interface.

### 🖆 Extension API

The extension API provides interfaces through which extensions interact with GNOME Shell.

Internal APIs can change between GNOME releases, so extensions must be maintained for compatibility.

### 🖆 GJS

GJS is the GNOME JavaScript binding for the GNOME platform.

It allows JavaScript applications and extensions to use GNOME libraries such as GLib, GObject, and GTK.

### 🖆 JavaScript Extension

GNOME Shell extensions are commonly written in JavaScript using GJS.

They interact with shell components through the extension system and supported APIs.

# 🗁 GNOME Customization Terminology

### 🖆 GTK Theme

A GTK theme changes the appearance of GTK application interfaces.

It may control:

* Widget colors.
* Button appearance.
* Window decorations.
* Input controls.
* Application interface styling.

### 🖆 GNOME Shell Theme

A GNOME Shell theme changes the appearance of GNOME Shell components.

It may affect:

* Top bar.
* Activities Overview.
* Application grid.
* Notifications.
* Quick Settings.
* Shell menus.

### 🖆 Icon Theme

An icon theme provides graphical icons used by applications and desktop components.

Examples include:

* Adwaita.
* Papirus.
* Tela.
* Numix.

### 🖆 Cursor Theme

A cursor theme changes the appearance of the mouse pointer.

It can include different pointer shapes for:

* Normal selection.
* Text selection.
* Resizing.
* Dragging.
* Loading.

### 🖆 Font Family

A font family is a collection of typefaces sharing a common design.

Examples include:

* Ubuntu.
* Noto Sans.
* Cantarell.
* DejaVu Sans.

### 🖆 Fontconfig

Fontconfig is a library and configuration system used by Linux applications to discover and select fonts.

### 🖆 Wallpaper

Wallpaper is the image or visual background displayed on the desktop.

### 🖆 Accent Color

An accent color is a color used to highlight selected interface elements.

Its availability and implementation depend on the GNOME version, distribution, and application toolkit.

### 🖆 Dark Mode

Dark mode uses a darker interface color scheme.

GNOME provides a color-scheme preference that compatible applications can follow.

### 🖆 Scaling Factor

Scaling controls the size of graphical interface elements relative to display resolution.

It is especially useful on high-density displays.

### 🖆 Fractional Scaling

Fractional scaling uses scaling values between whole-number factors, such as 125% or 150%.

Support and rendering behavior depend on the display server, GNOME version, and graphics hardware.

# 🗁 Linux Desktop and System Services

### 🖆 systemd

systemd is a system and service manager used by many Linux distributions.

It manages:

* System services.
* User services.
* Boot processes.
* Targets.
* Logging integration.
* Session-related resources.

### 🖆 systemd User Service

A user service is a systemd-managed service running within an individual user's service manager.

Inspect user services:

```bash
systemctl --user list-units --type=service
```

### 🖆 systemd Target

A target is a systemd unit used to group other units and represent a particular system state.

### 🖆 journald

journald is the logging service provided by systemd.

It collects system and service logs.

### 🖆 journalctl

`journalctl` is the command-line utility used to query systemd journal logs.

Example:

```bash
journalctl -b
```

### 🖆 Polkit

Polkit is an authorization framework used by desktop applications and system services to determine whether an operation is permitted.

It can trigger authentication prompts when administrative privileges are required.

### 🖆 NetworkManager

NetworkManager manages network connections on Linux systems.

It supports:

* Ethernet.
* Wi-Fi.
* VPN.
* Mobile broadband.
* Network connection profiles.

### 🖆 UPower

UPower provides information about power devices and battery status.

It is commonly integrated into desktop environments.

### 🖆 PipeWire

PipeWire is a multimedia processing framework used for audio and video handling on modern Linux desktops.

### 🖆 WirePlumber

WirePlumber is a session manager for PipeWire.

It manages multimedia devices, policies, and routing behavior.

### 🖆 PulseAudio

PulseAudio is an older but widely used Linux sound server.

Some applications and systems continue to use its compatibility interface through PipeWire.

### 🖆 Xwayland

Xwayland allows X11 applications to run within a Wayland session.

It provides compatibility for applications that have not been migrated to native Wayland support.

# 🗁 Linux Desktop Application Distribution

### 🖆 APT

APT stands for Advanced Package Tool.

It is commonly used on Debian-based distributions such as Ubuntu to manage software packages.

### 🖆 DEB Package

A DEB package is a software package format used by Debian and Ubuntu.

### 🖆 Flatpak

Flatpak is a framework for distributing and running desktop applications in isolated environments.

It uses runtimes and application permissions to manage application dependencies and access.

### 🖆 Snap

Snap is a software packaging and distribution system developed by Canonical.

Snap applications are distributed as self-contained packages and managed through the Snap service.

### 🖆 AppImage

AppImage is a portable application distribution format for Linux.

An AppImage commonly contains an application and many of its dependencies in a single executable file.

### 🖆 Sandbox

A sandbox restricts an application's access to system resources.

Flatpak and other application technologies use sandboxing mechanisms to isolate applications.

### 🖆 Runtime

A runtime provides shared libraries and dependencies required by applications.

Flatpak applications commonly depend on Flatpak runtimes.

### 🖆 Desktop Integration

Desktop integration allows applications to interact with the desktop environment.

Examples include:

* Application launchers.
* Notifications.
* File associations.
* Icons.
* System tray or status integration where supported.

# 🗁 Common GNOME Commands and Terms

### 🖆 `gsettings`

A command-line utility for reading and modifying GSettings values.

Example:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 `dconf`

A command-line utility for interacting directly with the Dconf configuration system.

Example:

```bash
dconf dump /org/gnome/
```

### 🖆 `gnome-extensions`

A command-line utility for managing GNOME Shell extensions.

Example:

```bash
gnome-extensions list
```

### 🖆 `gnome-shell`

The main GNOME desktop shell executable.

It can also be used to inspect shell-related version information and session behavior.

### 🖆 `gnome-session`

The component responsible for managing GNOME desktop sessions.

### 🖆 `gnome-tweaks`

A graphical utility for adjusting additional GNOME desktop preferences.

### 🖆 `gdm3`

The Ubuntu package name commonly associated with GNOME Display Manager.

### 🖆 `gsettings list-schemas`

Lists available GSettings schemas.

```bash
gsettings list-schemas
```

### 🖆 `dconf dump`

Exports settings from a Dconf path.

```bash
dconf dump /org/gnome/
```

### 🖆 `dconf load`

Loads settings into a Dconf path.

```bash
dconf load /org/gnome/ < gnome-settings.ini
```

### 🖆 `journalctl`

Queries system and user journal logs.

```bash
journalctl -b
```

### 🖆 `systemctl --user`

Manages services belonging to the current user's systemd manager.

```bash
systemctl --user list-units
```

# 🗁 Abbreviations and Acronyms

### 🖆 Desktop and Display Terminology

| Abbreviation | Full Form | Meaning |
|---|---|---|
| DE | Desktop Environment | Complete graphical desktop environment |
| WM | Window Manager | Manages application windows |
| DM | Display Manager | Provides graphical login |
| GDM | GNOME Display Manager | GNOME login manager |
| X11 | X Window System | Traditional Linux window-system protocol |
| Xorg | X.Org Server | X11 server implementation |
| XWayland | X11 compatibility on Wayland | Runs X11 applications under Wayland |
| GUI | Graphical User Interface | Visual interface for users |
| DPI | Dots Per Inch | Display density measurement |
| HiDPI | High Dots Per Inch | High-density display category |

### 🖆 GNOME Development Terminology

| Abbreviation | Full Form | Meaning |
|---|---|---|
| GTK | GIMP Toolkit | Graphical user interface toolkit |
| GJS | GNOME JavaScript | JavaScript bindings for GNOME |
| GLib | GNOME Library | Foundational GNOME development library |
| GIO | GLib Input/Output | GLib-based I/O and integration APIs |
| HIG | Human Interface Guidelines | Application design recommendations |
| API | Application Programming Interface | Interface for software interaction |
| CSS | Cascading Style Sheets | Styling language |
| UUID | Universally Unique Identifier | Unique extension identifier |
| ABI | Application Binary Interface | Binary-level software interface |

### 🖆 Configuration and System Terminology

| Abbreviation | Full Form | Meaning |
|---|---|---|
| XDG | Cross-Desktop Group | Freedesktop desktop interoperability standards |
| IPC | Inter-Process Communication | Communication between processes |
| D-Bus | Desktop Bus | Message-based IPC system |
| XDG Base Directory | XDG Base Directory Specification | Standard user directory locations |
| GSettings | GNOME Settings API | Structured settings interface |
| Dconf | Dconf Configuration System | Configuration storage system |
| GVariant | GLib Variant | Structured data type system |
| CLI | Command-Line Interface | Text-based command interface |
| TTY | Teletypewriter | Terminal interface |
| FHS | Filesystem Hierarchy Standard | Linux filesystem layout standard |

# 🗁 Knowledge Check

### 🖆 Multiple-Choice Questions

**1. Which component provides the primary GNOME desktop interface?**

* A. GDM
* B. GNOME Shell
* C. GTK
* D. Dconf

**Answer:** B. GNOME Shell

**2. Which component manages GNOME windows and performs compositing?**

* A. Mutter
* B. Nautilus
* C. GSettings
* D. Polkit

**Answer:** A. Mutter

**3. Which technology stores many GNOME desktop preferences?**

* A. APT
* B. Dconf
* C. GRUB
* D. OpenSSH

**Answer:** B. Dconf

**4. Which library is commonly used to build GNOME graphical applications?**

* A. GTK
* B. OpenSSL
* C. GCC
* D. curl

**Answer:** A. GTK

**5. What is the primary purpose of GDM?**

* A. Managing application windows
* B. Managing fonts
* C. Providing graphical login sessions
* D. Managing application packages

**Answer:** C. Providing graphical login sessions

**6. Which command reads a GSettings value?**

* A. `gsettings get`
* B. `apt show`
* C. `systemctl status`
* D. `journalctl -f`

**Answer:** A. `gsettings get`

**7. Which directory commonly stores user-installed GNOME Shell extensions?**

* A. `/etc/gnome/`
* B. `~/.local/share/gnome-shell/extensions/`
* C. `/usr/bin/`
* D. `/var/log/`

**Answer:** B. `~/.local/share/gnome-shell/extensions/`

**8. What does Xwayland provide?**

* A. A package manager
* B. X11 application compatibility within Wayland sessions
* C. A display manager
* D. A font manager

**Answer:** B. X11 application compatibility within Wayland sessions

### 🖆 Practical Exercises

**Exercise 1: Identify the GNOME Components**

Run:

```bash
gnome-shell --version
```

```bash
mutter --version
```

```bash
gnome-session --version
```

Record the versions available on your system.

**Exercise 2: Explore GNOME Settings**

Run:

```bash
gsettings list-schemas | grep '^org.gnome'
```

Identify five schemas and inspect their available keys.

**Exercise 3: Inspect Dconf**

Run:

```bash
dconf list /org/gnome/
```

Then inspect:

```bash
dconf dump /org/gnome/desktop/interface/
```

Identify three settings that influence desktop appearance.

**Exercise 4: Inspect GNOME Extensions**

Run:

```bash
gnome-extensions list
```

Identify enabled extensions:

```bash
gnome-extensions list --enabled
```

**Exercise 5: Identify the Display Session**

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Determine whether the current session uses Wayland or X11.

**Exercise 6: Explore the Desktop Configuration**

Inspect:

```bash
ls -lah ~/.config/
```

Then inspect:

```bash
ls -lah ~/.local/share/
```

Identify directories associated with GNOME and desktop applications.

# 🗁 Key Takeaways

* GNOME is a complete Linux desktop environment.
* GNOME Shell provides the primary desktop interface.
* Mutter handles window management and compositing.
* GDM provides graphical login management.
* GTK is the primary graphical toolkit used by GNOME applications.
* GSettings provides an API for structured application settings.
* Dconf provides configuration storage.
* GJS enables JavaScript development for GNOME.
* D-Bus enables communication between applications and system services.
* Wayland and X11 are display-system technologies.
* GNOME extensions add functionality and customization.
* GTK themes, icon themes, cursor themes, and fonts control different aspects of desktop appearance.
* systemd, journald, PipeWire, NetworkManager, and Polkit provide important system integration.
* Flatpak, Snap, APT, and AppImage are different software distribution technologies.

# 🗁 Further Reading

* [GNOME Official Website](https://www.gnome.org/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
* [GNOME Shell Documentation](https://gjs.guide/)
* [GTK Documentation](https://docs.gtk.org/)
* [GJS Documentation](https://gjs.guide/)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [GIO Documentation](https://docs.gtk.org/gio/)
* [Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [Freedesktop.org Specifications](https://www.freedesktop.org/wiki/Specifications/)
* [Wayland Documentation](https://wayland.freedesktop.org/)
* [PipeWire Documentation](https://pipewire.org/)
