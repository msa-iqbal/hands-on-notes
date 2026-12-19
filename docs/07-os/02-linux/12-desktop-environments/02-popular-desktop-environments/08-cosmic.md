# COSMIC Desktop Environment

COSMIC is a modern Linux desktop environment developed by [System76](https://system76.com/), the company behind Pop!_OS. It provides a complete graphical desktop experience with a focus on productivity, customization, keyboard-driven workflows, window management, and modern Linux technologies.

COSMIC is designed primarily for Wayland and is built using the Rust programming language. Its architecture emphasizes modular components, allowing desktop features and applications to work together while remaining independently configurable.

# 🗁 What Is COSMIC?

COSMIC is a desktop environment rather than just a window manager or desktop shell. It provides the graphical components required for everyday desktop usage, including:

* Desktop shell and panel.
* Window management and tiling.
* Application launcher.
* Workspaces and virtual desktops.
* System settings.
* Notifications.
* File manager.
* Terminal emulator.
* Application library and other desktop applications.

COSMIC aims to provide a productive desktop experience without requiring users to install and configure many independent components.

# 🗁 History and Development

COSMIC originally referred to a customized GNOME desktop experience used by Pop!_OS.

System76 later began developing a completely new desktop environment named COSMIC. The new implementation was designed with a different architecture and technology stack, using Rust and the Iced GUI toolkit.

The new COSMIC desktop is developed as an independent project rather than being a collection of GNOME extensions.

Its development focuses on:

* A native Wayland desktop experience.
* Modern application development.
* Flexible window management.
* User interface customization.
* Performance and responsiveness.
* Integration with the Pop!_OS ecosystem.

# 🗁 COSMIC Architecture

COSMIC consists of multiple cooperating components. The desktop shell, compositor, settings applications, and desktop utilities provide different parts of the overall experience.

```mermaid
flowchart TD
    A["COSMIC Desktop Environment"]

    A --> B["COSMIC Shell"]
    A --> C["COSMIC Applications"]
    A --> D["COSMIC Services"]

    B --> E["Panel and Applets"]
    B --> F["Application Launcher"]
    B --> G["Workspaces"]
    B --> H["Window Management"]

    H --> I["COSMIC Compositor"]

    C --> J["COSMIC Settings"]
    C --> K["COSMIC Files"]
    C --> L["COSMIC Terminal"]
    C --> M["Other Applications"]

    D --> N["Notifications"]
    D --> O["Desktop Integration"]
    D --> P["System Services"]

    I --> Q["Wayland"]
    Q --> R["Display Hardware"]
```

The components work together to provide a unified desktop experience.

# 🗁 COSMIC Desktop Shell

The COSMIC shell provides the primary graphical interface through which users interact with the desktop.

Its responsibilities include:

* Displaying the desktop panel.
* Providing access to installed applications.
* Managing workspaces.
* Displaying notifications.
* Providing system status information.
* Integrating desktop applets.

The shell is designed to support both mouse-driven and keyboard-driven workflows.

# 🗁 COSMIC Panel

The panel provides quick access to important desktop features.

Depending on the configuration, it can contain:

* Application launcher.
* Workspaces indicator.
* Active application information.
* System tray.
* Network status.
* Audio controls.
* Battery information.
* Clock and calendar.

Users can customize the panel's appearance, position, and available applets.

# 🗁 Application Launcher

The COSMIC application launcher provides a convenient way to find and start applications.

It supports searching installed applications and provides access to other desktop functions.

Typical uses include:

* Launching applications.
* Searching for installed software.
* Accessing desktop utilities.
* Starting applications without navigating through menus.

Keyboard-driven application launching helps reduce dependence on the mouse.

# 🗁 Window Management

COSMIC provides both floating and tiling window management.

**Floating window management**

Floating windows behave similarly to traditional desktop environments. Users can move, resize, maximize, minimize, and overlap application windows.

**Tiling window management**

Tiling automatically arranges application windows within available screen space.

For example, two applications can occupy separate areas of the display without manually resizing each window.

```mermaid
flowchart TD
    A["COSMIC Window Management"]

    A --> B["Floating Mode"]
    A --> C["Tiling Mode"]

    B --> D["Move Windows"]
    B --> E["Resize Windows"]
    B --> F["Overlap Windows"]

    C --> G["Automatic Layout"]
    C --> H["Split Windows"]
    C --> I["Organize Workspace"]
```

Tiling is particularly useful for software development, terminal-based workflows, documentation, and multitasking.

# 🗁 Workspaces

Workspaces allow users to organize applications into separate working areas.

For example:

| Workspace | Applications |
|---|---|
| Development | Code editor, terminal, browser |
| Communication | Email, messaging applications |
| Research | Browser, documentation, PDF reader |
| Administration | File manager, system settings |

Workspaces help reduce desktop clutter and make it easier to switch between different tasks.

# 🗁 COSMIC Settings

COSMIC Settings provides a centralized interface for configuring desktop and system behavior.

Depending on the installed version, settings include:

* Display configuration.
* Desktop appearance.
* Panel customization.
* Keyboard shortcuts.
* Mouse and touchpad behavior.
* Window management.
* Workspaces.
* Network configuration.
* Sound settings.
* Power management.

The available settings depend on the COSMIC release and Linux distribution.

# 🗁 COSMIC Applications

COSMIC is accompanied by applications designed to integrate with its desktop environment.

Examples include:

| Application | Purpose |
|---|---|
| COSMIC Files | File management |
| COSMIC Terminal | Command-line interface |
| COSMIC Settings | Desktop and system configuration |
| COSMIC App Library | Application discovery and management |
| COSMIC Store | Software discovery and installation, where provided |

The availability and naming of applications may vary between releases and distributions.

# 🗁 COSMIC and Wayland

COSMIC is designed around Wayland rather than treating Wayland as an optional compatibility layer.

Wayland provides the display protocol through which graphical applications communicate with the compositor.

The COSMIC compositor manages responsibilities such as:

* Displaying application windows.
* Handling keyboard and pointer input.
* Managing window placement.
* Supporting workspaces.
* Coordinating display output.
* Applying window effects.

```mermaid
flowchart TD
    A["Graphical Applications"]
    B["Wayland Protocol"]
    C["COSMIC Compositor"]
    D["Display Hardware"]

    A --> B
    B <--> C
    C --> D
```

Wayland architecture differs from the traditional X11 display server model. Applications communicate with the compositor through Wayland protocols instead of relying on a central X server.

XWayland can provide compatibility for many applications that still depend on X11.

# 🗁 COSMIC Technology Stack

COSMIC uses a modern technology stack centered around Rust.

| Technology | Role |
|---|---|
| Rust | Primary programming language |
| Iced | GUI framework used by COSMIC components |
| Wayland | Display protocol |
| COSMIC Compositor | Window and display management |
| systemd | System and service management on supported distributions |

The exact technologies and dependencies can differ between individual COSMIC components.

**Why Rust?**

Rust provides several characteristics useful for desktop software:

* Memory safety without a traditional garbage collector.
* Strong compile-time type checking.
* Efficient native execution.
* Concurrency safety.
* A modern development ecosystem.

These characteristics make Rust suitable for building system-level desktop components.

# 🗁 COSMIC Customization

COSMIC provides customization options for adapting the desktop to different workflows.

Common customization areas include:

* Light and dark appearance.
* Accent colors.
* Panel position and behavior.
* Desktop layout.
* Window tiling.
* Keyboard shortcuts.
* Workspace behavior.
* Display configuration.

The available options depend on the installed version.

# 🗁 COSMIC on Pop!_OS

COSMIC is closely associated with [Pop!_OS](https://system76.com/pop/), a Linux distribution developed by System76.

Pop!_OS integrates COSMIC into its desktop experience and provides distribution-level configuration and software integration.

However, COSMIC is not limited to Pop!_OS. It can also be installed on other compatible Linux distributions when packages and supported installation instructions are available.

# 🗁 Installing COSMIC

Installation procedures vary depending on the Linux distribution and its package repositories.

Before installing COSMIC, check the distribution's official documentation for supported packages and session configuration.

On Pop!_OS, COSMIC is provided as part of the operating system's desktop experience.

On other distributions, installation may involve:

1. Enabling an appropriate software repository.
2. Installing the COSMIC desktop packages.
3. Installing or configuring the required display manager.
4. Selecting the COSMIC session from the login screen.
5. Logging in and completing initial configuration.

Avoid mixing packages from incompatible distribution releases or repositories.

# 🗁 Starting a COSMIC Session

After installation, the display manager may provide a session selector on the login screen.

A typical workflow is:

1. Open the login screen.
2. Select the session menu.
3. Choose COSMIC.
4. Enter your credentials.
5. Log in to the desktop.

The exact session name and login procedure depend on the distribution and display manager.

# 🗁 Advantages of COSMIC

* **Modern architecture:** Designed around Wayland and modern Linux technologies.
* **Rust implementation:** Uses a memory-safe systems programming language.
* **Productivity features:** Includes tiling, workspaces, and keyboard-driven workflows.
* **Customization:** Provides configurable desktop behavior and appearance.
* **Integrated experience:** Combines shell functionality with supporting applications.
* **Active development:** Developed by System76 with an open-source ecosystem.
* **GNOME independence:** Does not depend on the traditional GNOME desktop architecture.

# 🗁 Disadvantages of COSMIC

* **Younger ecosystem:** Its application and extension ecosystem is less mature than long-established desktops.
* **Distribution differences:** Installation and integration vary across Linux distributions.
* **Compatibility considerations:** Some applications and workflows may behave differently under Wayland.
* **Ongoing development:** Features and configuration options can change between releases.
* **Smaller community:** Its user community and third-party customization resources are smaller than those of GNOME and KDE Plasma.

# 🗁 COSMIC vs GNOME vs KDE Plasma

| Feature | COSMIC | GNOME | KDE Plasma |
|---|---|---|---|
| Primary implementation | Rust | Primarily C and JavaScript | Primarily C++ |
| Display architecture | Wayland-focused | Wayland and X11 | Wayland and X11 |
| Window management | Floating and tiling | Traditional, extension-based tiling | Floating and configurable tiling |
| Customization | Configurable | Relatively opinionated | Extensive |
| Default workflow | Productivity-oriented | Activities and overview | Traditional and flexible desktop |
| Ecosystem maturity | Newer | Mature | Mature |
| Development | System76 | GNOME community | KDE community |

# 🗁 When to Choose COSMIC

COSMIC is worth considering when you want:

* A modern Wayland-oriented desktop.
* Integrated tiling and floating window management.
* A productivity-focused workflow.
* A Rust-based desktop environment.
* A desktop closely integrated with Pop!_OS.
* An alternative to GNOME and KDE Plasma.

For software development, COSMIC can provide a useful workspace for combining code editors, terminals, browsers, database tools, and documentation.

# 🗁 Troubleshooting COSMIC

Some common issues and investigation steps are listed below.

**COSMIC session is missing from the login screen**

Check whether the desktop packages and session files are installed correctly.

**Display or graphical problems**

Check the graphics driver, compositor logs, and Wayland compatibility.

**Application does not behave correctly**

Determine whether the application supports Wayland natively or is running through XWayland.

**Panel or desktop component is not responding**

Restarting the session may help. For persistent problems, inspect relevant user-session logs.

Useful diagnostic commands include:

```bash
# Identify the current desktop session
echo "$XDG_CURRENT_DESKTOP"

# Identify the current session type
echo "$XDG_SESSION_TYPE"

# Inspect the current session's systemd journal
journalctl --user -b

# Display graphics hardware
lspci | grep -Ei 'vga|3d|display'
```

These commands help identify the desktop session, inspect user-session logs, and examine graphics hardware.

# 🗁 Learning and Practice

Complete the following exercises to understand COSMIC's workflow.

**Exercise: Explore the desktop**

1. Log in to a COSMIC session.
2. Explore the panel and application launcher.
3. Open COSMIC Settings.
4. Inspect the available customization options.
5. Change the desktop appearance.

**Exercise: Practice window management**

1. Open a terminal.
2. Open a web browser.
3. Open a code editor.
4. Arrange the applications using floating mode.
5. Enable or use tiling mode.
6. Compare the two workflows.

**Exercise: Organize workspaces**

1. Create or access multiple workspaces.
2. Open different applications in each workspace.
3. Move between workspaces.
4. Organize applications according to their purpose.

**Exercise: Investigate the session**

Run the following commands:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
loginctl show-session "$XDG_SESSION_ID"
```

Identify the desktop environment, display session type, and session information.

# 🗁 Knowledge Check

1. What is COSMIC, and which company develops it?
2. Which programming language is primarily used to develop COSMIC?
3. What is the purpose of the COSMIC compositor?
4. How does tiling window management differ from floating window management?
5. What is the role of Wayland in COSMIC?
6. What is the relationship between COSMIC and Pop!_OS?
7. Can COSMIC be installed on Linux distributions other than Pop!_OS?
8. What is XWayland used for?
9. How do workspaces improve productivity?
10. Which characteristics distinguish COSMIC from GNOME and KDE Plasma?

# 🗁 Key Takeaways

* COSMIC is a modern Linux desktop environment developed by System76.
* The new COSMIC desktop is built primarily with Rust.
* It is designed around Wayland and includes its own compositor.
* It supports floating and tiling window management.
* Workspaces help organize applications and multitasking.
* COSMIC includes desktop applications and centralized settings.
* Pop!_OS is its primary distribution integration, but COSMIC is not exclusive to Pop!_OS.
* Its architecture and ecosystem continue to evolve.

# 🗁 Further Reading

* [System76 Official Website](https://system76.com/)
* [COSMIC Desktop Source Code](https://github.com/pop-os/cosmic-epoch)
* [COSMIC Desktop Documentation](https://github.com/pop-os/cosmic-epoch)
* [Pop!_OS Documentation](https://support.system76.com/)
* [Wayland Documentation](https://wayland.freedesktop.org/)
* [Rust Programming Language](https://www.rust-lang.org/)
