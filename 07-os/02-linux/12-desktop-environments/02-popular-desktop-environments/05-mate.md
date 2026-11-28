# MATE

**MATE** is a free and open-source desktop environment for Linux and other Unix-like operating systems. It provides a traditional desktop experience based on the classic GNOME 2 desktop.

MATE was created after GNOME 3 introduced a substantially different desktop interface. Its developers continued the traditional GNOME 2 design, preserving familiar desktop components such as panels, menus, desktop icons, and configurable window management.

MATE focuses on simplicity, stability, usability, and efficient resource consumption.

It is particularly suitable for users who prefer a conventional desktop workflow without requiring a modern, resource-intensive graphical interface.

# 🗁 What Is MATE?

MATE is a complete desktop environment consisting of multiple applications, libraries, and desktop components.

Its primary characteristics include:

* Traditional desktop layout.
* Application menus.
* Customizable desktop panels.
* Window management.
* Desktop icons.
* File management.
* Integrated system settings.
* Lightweight desktop components.
* Multiple workspace support.
* Traditional keyboard shortcuts.

MATE is available in several Linux distributions, including Ubuntu MATE, Linux Mint MATE Edition, and Debian.

# 🗁 History of MATE

MATE originated as a continuation of the GNOME 2 desktop environment.

When GNOME 3 replaced the traditional GNOME 2 interface with GNOME Shell, some users preferred the older desktop workflow.

The MATE project was created to preserve and continue developing that traditional experience.

The project retained many familiar GNOME 2 applications and components while maintaining them as an independent desktop environment.

The name MATE comes from the yerba mate plant.

# 🗁 MATE Desktop Architecture

MATE consists of several components that work together to provide a complete graphical desktop.

```mermaid
flowchart TD
    A["MATE Desktop Environment"] --> B["MATE Panel"]
    A --> C["Marco Window Manager"]
    A --> D["Caja File Manager"]
    A --> E["MATE Settings"]
    A --> F["MATE Applications"]
    A --> G["MATE Libraries"]

    B --> H["Menus and Applets"]
    B --> I["Taskbar and System Tray"]

    C --> J["Window Management"]
    C --> K["Compositing and Effects"]

    D --> L["File and Directory Management"]

    E --> M["Appearance and Desktop Configuration"]

    F --> N["Text Editor and Document Viewer"]
    F --> O["System Utilities"]

    J --> P["Display Server"]
    K --> P
    P --> Q["Graphics Drivers"]
    Q --> R["Display Hardware"]
```

Important components include:

| Component | Responsibility |
|---|---|
| MATE Panel | Desktop panels, menus, and applets |
| Marco | Window manager |
| Caja | File manager |
| MATE Control Center | Centralized desktop settings |
| MATE Terminal | Terminal emulator |
| Pluma | Text editor |
| Atril | Document viewer |
| Engrampa | Archive manager |
| MATE Screensaver | Screen locking and screensaver functionality |
| MATE Libraries | Shared desktop functionality |

# 🗁 MATE Panel

The MATE Panel provides the main desktop interface for launching applications and accessing desktop controls.

A typical configuration includes:

* Main menu.
* Application launchers.
* Window list.
* Workspace switcher.
* Notification area.
* Clock.
* System indicators.

Users can configure multiple panels and customize their position, size, and contents.

Panels can be placed at the top, bottom, or sides of the screen.

The panel also supports applets that provide additional functionality.

# 🗁 MATE Main Menu

The MATE menu provides access to installed applications and desktop functions.

Applications are organized into categories such as:

* Accessories.
* Graphics.
* Internet.
* Office.
* Programming.
* Sound and Video.
* System Tools.
* Preferences.
* Administration.

Depending on the distribution and configuration, the menu may also provide shortcuts to:

* File manager.
* Control Center.
* Terminal.
* Lock Screen.
* Log Out.
* Shut Down.

The traditional menu structure makes MATE familiar to users of classic desktop environments.

# 🗁 MATE Applets

MATE applets are small components that run inside desktop panels.

They provide additional functionality without requiring a separate application window.

Examples include:

* Clock.
* Workspace switcher.
* Window list.
* System monitor.
* Network monitor.
* Notification area.
* Hardware sensors.
* Application launchers.
* Volume controls.

Applets can be added, removed, moved, and configured through the panel context menu.

# 🗁 Marco Window Manager

**Marco** is the default window manager for MATE.

It is derived from Metacity, the traditional GNOME window manager.

Marco manages:

* Application windows.
* Window positioning.
* Window resizing.
* Window focus.
* Window decorations.
* Window stacking.
* Workspace integration.
* Basic graphical effects.

Marco can provide a lightweight window management experience without requiring a complex compositing configuration.

Its compositing capabilities depend on the installed version and configuration.

Inspect the running process:

```bash
pgrep -a marco
```

Check its version:

```bash
marco --version
```

# 🗁 Caja File Manager

**Caja** is the default file manager for MATE.

It originated as a fork of Nautilus and maintains the traditional file management experience associated with GNOME 2.

Caja provides:

* File and directory management.
* Multiple tabs.
* File and directory permissions.
* Network locations.
* Bookmarks.
* File search.
* File previews.
* Context menu actions.
* Desktop icon management.
* Removable media management.

Launch Caja:

```bash
caja
```

Open a specific directory:

```bash
caja ~/Documents
```

Check its version:

```bash
caja --version
```

Caja also supports extensions that add functionality to file management operations.

# 🗁 MATE Control Center

The MATE Control Center provides centralized access to desktop configuration.

Launch it:

```bash
mate-control-center
```

Common configuration categories include:

* Appearance.
* Background.
* Keyboard.
* Mouse.
* Display.
* Windows.
* Workspaces.
* Power Management.
* Preferred Applications.
* Screensaver.
* Sound.
* User Interface.

The exact configuration options depend on the installed MATE version and Linux distribution.

# 🗁 MATE Configuration System

MATE uses GSettings and dconf for much of its desktop configuration.

GSettings provides an API for reading and modifying application settings.

dconf provides a configuration storage backend.

List MATE-related schemas:

```bash
gsettings list-schemas | grep mate
```

Inspect available keys in the interface schema:

```bash
gsettings list-keys org.mate.interface
```

Read a setting:

```bash
gsettings get org.mate.interface gtk-theme
```

List all settings in a schema:

```bash
gsettings list-recursively org.mate.interface
```

The exact schemas and keys depend on the installed MATE version.

# 🗁 MATE Appearance and Themes

MATE supports desktop appearance customization through themes and related settings.

Users can configure:

* GTK themes.
* Window border themes.
* Icon themes.
* Cursor themes.
* Fonts.
* Desktop backgrounds.
* Panel appearance.
* Window decorations.

Open the appearance settings:

```bash
mate-appearance-properties
```

Users can also access appearance configuration through the MATE Control Center.

Theme compatibility depends on the installed GTK version and the theme implementation.

# 🗁 MATE Window Management

Marco provides the window management functionality used by MATE.

Users can configure:

* Window focus behavior.
* Window placement.
* Window resizing.
* Window title bars.
* Window decorations.
* Keyboard shortcuts.
* Workspace behavior.
* Compositing effects.

Window settings are available through the MATE Control Center.

Inspect Marco's available command-line options:

```bash
marco --help
```

# 🗁 MATE Workspaces

MATE supports virtual workspaces for organizing application windows.

Each workspace can contain a different set of windows.

For example:

| Workspace | Purpose |
|---|---|
| Workspace 1 | Development environment |
| Workspace 2 | Browser and documentation |
| Workspace 3 | Terminal and system monitoring |
| Workspace 4 | Communication applications |

Users can switch between workspaces through the workspace switcher or configured keyboard shortcuts.

The number of workspaces and their behavior can be configured through desktop settings.

# 🗁 MATE Keyboard Shortcuts

MATE supports configurable keyboard shortcuts for common desktop operations.

Typical shortcuts include:

| Shortcut | Action |
|---|---|
| `Alt + Tab` | Switch between application windows |
| `Alt + F4` | Close the active window |
| `Alt + F2` | Open the application launcher |
| `Super` | Open the main menu in common configurations |
| `Ctrl + Alt + Left` | Switch to the previous workspace in common configurations |
| `Ctrl + Alt + Right` | Switch to the next workspace in common configurations |

Shortcuts can differ depending on distribution defaults and user configuration.

Keyboard shortcuts can be configured through the MATE Control Center.

# 🗁 MATE Applications

MATE includes several applications that integrate with its desktop environment.

| Application | Purpose |
|---|---|
| Caja | File manager |
| Pluma | Text editor |
| Atril | Document viewer |
| Engrampa | Archive manager |
| MATE Terminal | Terminal emulator |
| Eye of MATE | Image viewer |
| MATE System Monitor | Resource monitoring |
| MATE Calculator | Calculator |
| MATE Dictionary | Dictionary application |
| MATE Search Tool | File and directory search |

Some applications may be distributed as separate packages or replaced by distribution-specific alternatives.

# 🗁 Pluma Text Editor

**Pluma** is the traditional text editor associated with MATE.

It provides:

* Syntax highlighting.
* Multiple document tabs.
* Search and replace.
* Line numbering.
* Configurable fonts.
* Text editing preferences.
* Plugin support.

Launch Pluma:

```bash
pluma
```

Open a file:

```bash
pluma example.txt
```

Pluma is useful for general text editing and lightweight programming tasks.

# 🗁 Atril Document Viewer

**Atril** is the document viewer associated with MATE.

It supports common document formats, including:

* PDF.
* PostScript.
* DjVu.
* DVI.
* XPS, depending on installed support.

Launch Atril:

```bash
atril
```

Open a PDF:

```bash
atril document.pdf
```

Its supported formats depend on installed document backend libraries.

# 🗁 MATE Terminal

MATE Terminal provides a graphical interface for command-line operations.

Launch it:

```bash
mate-terminal
```

Open a new terminal window:

```bash
mate-terminal --window
```

Open a terminal with a specified working directory:

```bash
mate-terminal --working-directory="$HOME/Documents"
```

The available command-line options depend on the installed version.

# 🗁 MATE Screensaver and Screen Locking

MATE includes screensaver and screen-locking functionality.

The screensaver can be configured to:

* Activate after inactivity.
* Lock the desktop.
* Display a blank screen.
* Control screen-locking behavior.

Configuration is available through the MATE Control Center.

The screen-locking mechanism is separate from the display manager and login manager.

# 🗁 MATE and X11

MATE has traditionally been designed around the X11 display server architecture.

Its desktop components commonly use X11 libraries and related technologies.

Check the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

A typical X11 session returns:

```text
x11
```

Wayland support and compatibility depend on the individual MATE components, distribution, and session configuration.

Do not assume that every MATE installation provides a complete native Wayland session.

# 🗁 MATE Performance and Resource Usage

MATE is generally considered a lightweight desktop environment compared with some feature-rich desktop environments.

However, actual resource usage depends on:

* Installed applications.
* Running background services.
* Desktop effects.
* Panel applets.
* Display resolution.
* Graphics drivers.
* Hardware capabilities.

Check system memory:

```bash
free -h
```

Inspect MATE-related processes:

```bash
ps aux | grep -E 'mate|marco|caja'
```

Monitor resource usage:

```bash
top
```

Inspect memory-heavy processes:

```bash
ps aux --sort=-%mem | head -15
```

For performance troubleshooting, inspect desktop logs and identify extensions or background applications consuming excessive resources.

# 🗁 Install MATE on Ubuntu

MATE can be installed on Ubuntu through APT when the appropriate packages are available in the configured repositories.

Update package information:

```bash
sudo apt update
```

Install the MATE desktop environment:

```bash
sudo apt install ubuntu-mate-desktop
```

For a smaller installation, the available MATE desktop packages can be inspected:

```bash
apt search mate-desktop
```

Package names and installation options vary between Ubuntu releases.

During installation, the package manager may ask you to select a display manager.

After installation:

1. Log out of the current desktop session.
2. Open the login screen.
3. Select the MATE session.
4. Enter your credentials.

Ubuntu MATE is also available as a dedicated Ubuntu flavor with an integrated MATE desktop experience.

# 🗁 Inspect the MATE Desktop Session

Several commands can help identify the active MATE environment.

Check the current desktop:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Check the session name:

```bash
echo "$DESKTOP_SESSION"
```

Inspect the desktop environment version:

```bash
mate-about --version
```

Inspect important processes:

```bash
pgrep -a -f 'mate|marco|caja'
```

The output depends on the distribution and active desktop session.

# 🗁 Troubleshooting MATE

**MATE Panel disappears**

Check whether the panel process is running:

```bash
pgrep -a mate-panel
```

Inspect user session logs:

```bash
journalctl --user -b | grep -i mate-panel
```

Investigate recently installed applets or configuration changes.

**Caja does not open**

Launch Caja from a terminal:

```bash
caja
```

Inspect its running process:

```bash
pgrep -a caja
```

Check terminal output for errors.

**Marco window manager problems**

Inspect the running process:

```bash
pgrep -a marco
```

Inspect session logs:

```bash
journalctl --user -b | grep -i marco
```

Check whether recent window manager configuration changes caused the problem.

**MATE settings do not apply**

Inspect available schemas:

```bash
gsettings list-schemas | grep mate
```

Inspect a relevant configuration schema:

```bash
gsettings list-recursively org.mate.interface
```

Check whether the selected setting is supported by the installed version.

**Desktop session fails to start**

Inspect failed system services:

```bash
systemctl --failed
```

Inspect user session logs:

```bash
journalctl --user -b
```

Check the display manager:

```bash
systemctl status display-manager
```

# 🗁 MATE vs Cinnamon

MATE and Cinnamon are both popular desktop environments associated with Linux Mint, but they have different design goals.

| Feature | MATE | Cinnamon |
|---|---|---|
| Historical foundation | GNOME 2 | GNOME Shell |
| Default window manager | Marco | Muffin |
| File manager | Caja | Nemo |
| Desktop workflow | Traditional | Traditional with modern features |
| Customization | Panels, applets, themes | Panels, applets, desklets, extensions, themes |
| Resource usage | Generally lightweight | Generally moderate |
| Visual effects | Relatively simple | More extensive |
| Main development association | MATE Project | Linux Mint team |

MATE is a good choice for users who prefer a straightforward desktop with modest resource requirements.

Cinnamon is suitable for users who want a traditional interface with a broader collection of integrated customization features.

# 🗁 Practical Exercises

**Exercise: Explore MATE Components**

Explore the following components:

* MATE Panel.
* Main Menu.
* Marco.
* Caja.
* MATE Control Center.
* Pluma.
* Atril.
* MATE Terminal.

Describe the responsibility of each component.

**Exercise: Inspect MATE Processes**

Run:

```bash
ps aux | grep -E 'mate|marco|caja'
```

Identify the main desktop processes and explain their responsibilities.

**Exercise: Configure MATE Appearance**

Open:

```bash
mate-appearance-properties
```

Change:

* GTK theme.
* Icon theme.
* Cursor theme.
* Fonts.
* Desktop background.

Observe how the changes affect the desktop.

**Exercise: Explore MATE Settings**

Launch:

```bash
mate-control-center
```

Explore the keyboard, display, appearance, mouse, and workspace settings.

**Exercise: Explore GSettings**

Run:

```bash
gsettings list-schemas | grep mate
```

Select an available schema and inspect its configuration keys.

**Exercise: Configure Virtual Workspaces**

Create multiple workspaces.

Open different applications in each workspace and practice switching between them.

**Exercise: Monitor Resource Usage**

Run:

```bash
free -h
ps aux --sort=-%mem | head -15
```

Identify the applications and desktop components consuming the most memory.

# 🗁 Knowledge Check

1. What is MATE?
2. Why was the MATE project created?
3. Which desktop environment is MATE historically based on?
4. What is the responsibility of MATE Panel?
5. What is Marco?
6. What is Caja?
7. Which application provides centralized desktop settings?
8. What is the purpose of MATE applets?
9. What is Pluma?
10. What is Atril?
11. Which configuration system does MATE use?
12. What is the difference between MATE and Cinnamon?
13. Which display server architecture has traditionally been associated with MATE?
14. Why is MATE commonly considered a lightweight desktop environment?

# 🗁 Key Takeaways

* MATE is a traditional Linux desktop environment derived from the GNOME 2 desktop.
* It was created to continue the classic GNOME desktop experience.
* MATE Panel provides menus, applets, and desktop controls.
* Marco is the default window manager.
* Caja is the integrated file manager.
* MATE Control Center provides centralized desktop configuration.
* Pluma is the text editor.
* Atril is the document viewer.
* GSettings and dconf provide desktop configuration infrastructure.
* MATE supports themes, applets, keyboard shortcuts, and virtual workspaces.
* MATE is generally lightweight and suitable for conventional desktop workflows.
* Ubuntu MATE provides an integrated distribution experience based on MATE.

# 🗁 Further Reading

* [MATE Desktop Official Website](https://mate-desktop.org/)
* [MATE Desktop Source Code](https://github.com/mate-desktop)
* [Ubuntu MATE](https://ubuntu-mate.org/)
* [MATE Documentation](https://wiki.mate-desktop.org/)
* [Caja File Manager](https://github.com/mate-desktop/caja)
* [Marco Window Manager](https://github.com/mate-desktop/marco)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
