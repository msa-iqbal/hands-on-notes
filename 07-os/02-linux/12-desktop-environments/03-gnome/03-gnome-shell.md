# GNOME Shell

GNOME Shell is the primary graphical interface of the GNOME desktop environment. It provides the environment through which users interact with applications, windows, workspaces, notifications, system controls, and desktop features.

Unlike a traditional desktop interface built around a permanent taskbar and application menu, GNOME Shell emphasizes an integrated overview-based workflow. Users can launch applications, search for files, switch workspaces, and manage running windows through the Activities Overview.

Understanding GNOME Shell is essential for customizing the GNOME desktop, managing extensions, troubleshooting interface problems, and understanding how GNOME handles user interaction.

# 🗁 What Is GNOME Shell?

### 🖆 Definition

GNOME Shell is the graphical user interface and desktop shell of GNOME.

It is responsible for presenting the desktop interface and coordinating user interactions with the underlying desktop infrastructure.

Its main responsibilities include:

* Displaying the top bar.
* Providing the Activities Overview.
* Displaying the application grid.
* Providing application search.
* Managing desktop notifications.
* Displaying quick settings.
* Supporting workspace navigation.
* Providing application and window interaction.
* Supporting GNOME Shell extensions.

GNOME Shell is built primarily using JavaScript and GNOME's underlying platform technologies.

### 🖆 GNOME Shell and Other Components

GNOME Shell works closely with other GNOME components.

| Component | Responsibility |
|---|---|
| GNOME Shell | Main graphical interface |
| Mutter | Window management and compositing |
| GDM | Graphical login and session startup |
| GNOME Settings | Desktop and system configuration |
| GSettings | Application and desktop configuration API |
| dconf | Configuration storage backend |
| D-Bus | Inter-process communication |

GNOME Shell and Mutter are closely integrated. Mutter provides the window management and compositing functionality that GNOME Shell relies on.

# 🗁 GNOME Shell Interface

### 🖆 Main Interface Components

The GNOME Shell interface consists of several major elements.

```mermaid
flowchart TD
    A["GNOME Shell Interface"]
    A --> B["Top Bar"]
    A --> C["Activities Overview"]
    A --> D["Application Grid"]
    A --> E["Quick Settings"]
    A --> F["Notifications"]
    A --> G["Workspace Interface"]
    A --> H["Extensions"]
```

### 🖆 Top Bar

The top bar is displayed along the upper edge of the GNOME desktop.

Depending on the distribution and GNOME version, it commonly contains:

* Activities indicator.
* Current date and time.
* Calendar and notification access.
* System status indicators.
* Quick Settings access.

The top bar provides access to important desktop functions without requiring users to open separate applications.

### 🖆 Activities Overview

Activities Overview provides a centralized view of the desktop.

Users can access it by:

* Clicking Activities in the top bar.
* Pressing the Super key.
* Moving the pointer to the configured hot corner, when enabled.

It commonly displays:

* Running application windows.
* Available workspaces.
* Application search.
* Access to the application grid.

### 🖆 Application Grid

The application grid displays installed graphical applications.

Users can launch applications by selecting their icons.

It also provides application search and navigation between pages when multiple pages are available.

### 🖆 Quick Settings

Quick Settings provides access to frequently used system controls.

Depending on the system configuration, these may include:

* Wi-Fi.
* Bluetooth.
* Volume.
* Brightness.
* Power mode.
* Night Light.
* Settings access.
* Power and session actions.

### 🖆 Notifications

GNOME Shell displays notifications from applications and desktop services.

Notifications can provide information about:

* Incoming messages.
* Software updates.
* Completed downloads.
* Calendar events.
* Device connections.
* Background application activity.

# 🗁 GNOME Shell Architecture

### 🖆 Main Architecture

GNOME Shell runs as part of the graphical user session and integrates with Mutter and other GNOME services.

```mermaid
flowchart TD
    U["User Input"]
    S["GNOME Shell"]
    M["Mutter"]
    A["Applications"]
    D["D-Bus"]
    G["GNOME Services"]
    W["Wayland or X11 Display Infrastructure"]
    K["Linux Kernel"]

    U --> S
    S <--> M
    S <--> D
    D <--> G
    A <--> M
    M <--> W
    W --> K
```

The diagram represents logical relationships rather than every internal communication path. The exact architecture differs between Wayland and X11 sessions.

### 🖆 GNOME Shell Technologies

GNOME Shell uses several technologies:

| Technology | Purpose |
|---|---|
| JavaScript | Shell interface and behavior |
| GJS | JavaScript bindings for GNOME libraries |
| GTK | Graphical application toolkit used throughout GNOME |
| Mutter | Window management and compositing |
| D-Bus | Communication with desktop services |
| GObject | Object system used by GNOME libraries |
| GSettings | Access to application and desktop settings |

### 🖆 GJS

GJS is a JavaScript runtime that provides bindings to GNOME's GObject-based libraries.

It allows GNOME Shell and other GNOME software to use JavaScript while interacting with native GNOME technologies.

This is different from JavaScript running inside a web browser. GJS provides access to desktop libraries and system integration APIs rather than the browser DOM.

# 🗁 Activities Overview

### 🖆 Purpose

Activities Overview is one of the most important features of GNOME Shell.

It provides a centralized workspace for application launching, window management, and application search.

Users can open it using:

```text
Super
```

The Super key is commonly the Windows key on standard PC keyboards.

### 🖆 Main Activities Overview Areas

The overview commonly includes:

* Search field.
* Window previews.
* Workspace thumbnails.
* Application grid navigation.

The exact layout can change between GNOME releases.

### 🖆 Activities Overview Workflow

```mermaid
flowchart TD
    A["Desktop"]
    B["Open Activities Overview"]
    C["Choose an Action"]
    D["Search Applications"]
    E["Select Window"]
    F["Switch Workspace"]
    G["Open Application"]
    H["Return to Desktop"]

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    D --> G
    E --> H
    F --> H
    G --> H
```

### 🖆 Practical Example

Suppose a browser and code editor are running.

1. Press the Super key.
2. Open Activities Overview.
3. Locate the browser or code editor preview.
4. Select the application window.
5. GNOME returns to the selected application.

This workflow makes it possible to switch between applications without relying entirely on a traditional taskbar.

# 🗁 GNOME Shell Application Search

### 🖆 Search Functionality

GNOME Shell includes integrated search functionality.

Users can search for applications, files, and other available search results directly from the Activities Overview.

Search providers determine which categories of information can appear.

Common search targets include:

* Installed applications.
* Files and folders.
* Settings panels.
* Calendar information.
* Contacts.
* Other provider-supported content.

Available search categories depend on installed applications and enabled search providers.

### 🖆 Searching for Applications

1. Press the Super key.
2. Start typing an application name.
3. Review the matching results.
4. Press Enter or select the desired result.

For example, search for:

```text
Terminal
```

GNOME Shell can display the Terminal application as a matching result.

### 🖆 Searching for System Settings

You can also search for settings-related features.

Examples:

```text
Display
Keyboard
Bluetooth
Sound
```

This can be faster than navigating through multiple Settings categories.

# 🗁 Application Grid

### 🖆 Purpose

The application grid provides a visual collection of installed graphical applications.

It is accessible through Activities Overview using the application grid control.

Applications are generally represented by icons and names.

### 🖆 Application Grid Features

Common features include:

* Viewing installed applications.
* Launching applications.
* Searching for applications.
* Navigating application pages.
* Organizing applications into folders.
* Reordering application icons.

The available organization features depend on the GNOME version and distribution.

### 🖆 Application Launching

An application can be launched by selecting its icon.

Alternatively, users can launch applications through the terminal:

```bash
gnome-terminal
```

The command above applies only when GNOME Terminal is installed and its executable is available.

For other applications, use their actual executable command.

# 🗁 GNOME Shell Keyboard Shortcuts

### 🖆 Common Shortcuts

GNOME Shell provides keyboard shortcuts for common desktop operations.

| Shortcut | Action |
|---|---|
| Super | Open Activities Overview |
| Super + A | Open application grid |
| Super + Tab | Switch between applications |
| Alt + Tab | Switch between windows |
| Super + Page Up | Move to the workspace above |
| Super + Page Down | Move to the workspace below |
| Ctrl + Alt + Tab | Move focus between interface areas, where supported |
| Super + L | Lock the screen |
| Alt + F2 | Open command entry dialog on supported X11 sessions |
| Print Screen | Open screenshot functionality, depending on configuration |

Shortcuts can vary between GNOME releases, distributions, and keyboard configurations.

### 🖆 Inspect Keyboard Shortcuts

Open the keyboard settings panel:

```bash
gnome-control-center keyboard
```

You can inspect and customize many keyboard shortcuts through the Settings interface.

### 🖆 Inspect Shortcut Configuration

GNOME stores many keyboard shortcut preferences through GSettings.

For example, inspect application switching shortcuts:

```bash
gsettings get org.gnome.desktop.wm.keybindings switch-applications
```

Inspect window switching shortcuts:

```bash
gsettings get org.gnome.desktop.wm.keybindings switch-windows
```

The exact schema and keys depend on the installed GNOME configuration.

# 🗁 GNOME Shell Extensions

### 🖆 Extension Integration

GNOME Shell extensions add or modify desktop functionality.

They can customize the interface and introduce additional features.

Examples include:

* Additional top bar indicators.
* Application menus.
* Dock customization.
* Workspace enhancements.
* Window management improvements.
* System monitoring indicators.

### 🖆 Extension Compatibility

GNOME Shell extensions interact with GNOME Shell APIs.

A new GNOME release may introduce changes that affect extension compatibility.

Before installing an extension, check:

* Supported GNOME Shell versions.
* Extension maintenance status.
* Required dependencies.
* Known compatibility issues.
* Permissions and source reliability.

### 🖆 List Installed Extensions

```bash
gnome-extensions list
```

### 🖆 Check an Extension

```bash
gnome-extensions info EXTENSION_UUID
```

### 🖆 Enable an Extension

```bash
gnome-extensions enable EXTENSION_UUID
```

### 🖆 Disable an Extension

```bash
gnome-extensions disable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

# 🗁 GNOME Shell Configuration

### 🖆 Configuration Management

GNOME Shell uses GSettings and dconf-backed configuration for many desktop preferences.

These settings can control:

* Desktop behavior.
* Keyboard shortcuts.
* Application search.
* Notifications.
* Workspace preferences.
* Interface appearance.

### 🖆 Inspect GNOME Shell Schema

List available Shell-related schemas:

```bash
gsettings list-schemas | grep gnome.shell
```

List keys in the GNOME Shell schema:

```bash
gsettings list-keys org.gnome.shell
```

Inspect a specific setting:

```bash
gsettings get org.gnome.shell disable-user-extensions
```

The setting controls whether user-installed Shell extensions are disabled globally.

### 🖆 Change a GNOME Shell Setting

For example, disable user-installed extensions globally:

```bash
gsettings set org.gnome.shell disable-user-extensions true
```

Re-enable user-installed extensions:

```bash
gsettings set org.gnome.shell disable-user-extensions false
```

This setting does not uninstall extensions. It controls whether user-installed extensions are enabled by GNOME Shell.

# 🗁 GNOME Shell and Display Protocols

### 🖆 Wayland Session

In a Wayland session, Mutter acts as the compositor and Wayland display server.

GNOME Shell integrates with Mutter to provide desktop interaction and interface functionality.

The compositor manages graphical surfaces and coordinates input and display output.

### 🖆 X11 Session

In an X11 session, Mutter operates as the window manager and compositor within the X server architecture.

GNOME Shell still provides the main desktop interface, but the display architecture differs from Wayland.

### 🖆 Identify the Current Session

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible output:

```text
wayland
```

or:

```text
x11
```

### 🖆 Wayland and X11 Comparison

| Feature | Wayland | X11 |
|---|---|---|
| Display architecture | Wayland protocol | X Window System |
| GNOME compositor | Mutter | Mutter |
| Display server role | Mutter | X server |
| Input handling | Compositor-managed | X server architecture |
| Application compatibility | Native Wayland or XWayland | X11 applications |

The application compatibility layer XWayland allows many X11 applications to run inside a Wayland session.

# 🗁 Inspecting and Troubleshooting GNOME Shell

### 🖆 Check GNOME Shell Version

```bash
gnome-shell --version
```

### 🖆 Check GNOME Shell Process

```bash
pgrep -a gnome-shell
```

### 🖆 Inspect GNOME Shell Logs

View current boot's user-session logs:

```bash
journalctl --user -b | grep -i gnome-shell
```

Follow user-session logs:

```bash
journalctl --user -f
```

### 🖆 Check Extension Status

```bash
gnome-extensions list
```

Inspect an extension:

```bash
gnome-extensions info EXTENSION_UUID
```

### 🖆 Common Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| Top bar becomes unresponsive | Shell issue or extension conflict | Inspect Shell logs |
| Activities Overview fails | Shell or graphics problem | Check user-session logs |
| Application search returns no results | Search provider or indexing issue | Check search configuration |
| Desktop becomes unstable after extension installation | Incompatible extension | Disable the extension |
| Interface animations become slow | Graphics or compositor performance | Inspect system resource usage |
| Shell crashes repeatedly | Software, extension, or graphics driver issue | Review journal logs |

### 🖆 Restarting GNOME Shell

On some X11 GNOME sessions, the following command can restart GNOME Shell:

```text
Alt + F2
```

Then enter:

```text
r
```

Press Enter.

This restart mechanism is not supported in Wayland sessions. On Wayland, log out and sign back in to restart the complete graphical session.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore GNOME Shell

Perform the following tasks:

* Press Super to open Activities Overview.
* Search for Terminal.
* Open the application grid.
* Launch an installed application.
* Switch between two running applications.
* Open Quick Settings.
* Open the calendar from the top bar.
* Navigate between available workspaces.

### 🖆 Exercise: Inspect GNOME Shell

Run:

```bash
gnome-shell --version
```

```bash
pgrep -a gnome-shell
```

```bash
gsettings list-keys org.gnome.shell
```

```bash
gnome-extensions list
```

Record the output and identify the installed GNOME Shell version and extensions.

### 🖆 Exercise: Manage an Extension

Choose an installed extension and inspect it:

```bash
gnome-extensions info EXTENSION_UUID
```

Disable it:

```bash
gnome-extensions disable EXTENSION_UUID
```

Enable it again:

```bash
gnome-extensions enable EXTENSION_UUID
```

Observe how the desktop interface changes.

# 🗁 Knowledge Check

### 🖆 Questions

* What is GNOME Shell?
* What is the purpose of Activities Overview?
* Which key commonly opens Activities Overview?
* What is the difference between GNOME Shell and Mutter?
* What does the application grid provide?
* What are GNOME Shell extensions?
* Which technology provides JavaScript bindings to GNOME libraries?
* How can you check the installed GNOME Shell version?
* How can you list installed GNOME Shell extensions?
* Why does the `Alt + F2`, followed by `r`, restart method not work in Wayland sessions?

### 🖆 Answers

* GNOME Shell is the primary graphical interface of the GNOME desktop environment.
* Activities Overview provides centralized access to windows, workspaces, application search, and application launching.
* The Super key.
* GNOME Shell provides the desktop interface, while Mutter handles window management and compositing.
* The application grid displays installed graphical applications.
* Extensions add or modify GNOME Shell functionality.
* GJS provides JavaScript bindings to GNOME libraries.
* Run `gnome-shell --version`.
* Run `gnome-extensions list`.
* That restart mechanism is specific to supported X11 sessions and is not available in Wayland sessions.

# 🗁 Key Takeaways

* GNOME Shell is the central graphical interface of GNOME.
* It provides the top bar, Activities Overview, application grid, notifications, and quick settings.
* Mutter provides window management and compositing functionality.
* Activities Overview supports application launching and window switching.
* GNOME Shell integrates application search and workspace navigation.
* Extensions provide additional customization and functionality.
* GJS enables JavaScript-based development using GNOME libraries.
* GNOME Shell operates differently depending on whether the session uses Wayland or X11.
* GNOME Shell logs and extension information are useful for troubleshooting.

# 🗁 Further Reading

* [GNOME Shell Documentation](https://gnome.pages.gitlab.gnome.org/gnome-shell/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Mutter Documentation](https://gnome.pages.gitlab.gnome.org/mutter/)
* [GJS Documentation](https://gjs.guide/)
* [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
* [GNOME Extensions](https://extensions.gnome.org/)
