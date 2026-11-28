# What Is a Desktop Environment?

A **Desktop Environment (DE)** is a collection of graphical components, applications, libraries, and system services that provides users with a complete graphical workspace for interacting with an operating system.

In Linux, a desktop environment makes it possible to perform everyday tasks through graphical interfaces instead of relying exclusively on terminal commands.

A desktop environment typically provides:

* Desktop interface and panels.
* Application launcher.
* Window management.
* File manager.
* System settings.
* Notifications.
* Desktop icons.
* Application menus.
* Display and input configuration.
* Session management.
* Background desktop services.

Popular Linux desktop environments include GNOME, KDE Plasma, XFCE, Cinnamon, MATE, and LXQt.

# 🗁 Understanding the Desktop Environment

When Linux starts in graphical mode, several components work together to create the desktop experience.

A simplified architecture looks like this:

```mermaid
flowchart TD
    A["Linux Operating System"] --> B["Linux Kernel"]
    B --> C["Display System"]

    C --> D["Wayland"]
    C --> E["X11"]

    D --> F["Compositor"]
    E --> G["X Server"]

    F --> H["Desktop Environment"]
    G --> H

    H --> I["Desktop Shell"]
    H --> J["Window Management"]
    H --> K["Application Launcher"]

    I --> L["Desktop Applications"]
    J --> L
    K --> L

    L --> M["File Manager"]
    L --> N["Terminal"]
    L --> O["Settings"]
```

This is a conceptual architecture. The exact implementation differs between desktop environments and display systems.

For example:

* GNOME integrates its shell, window management, and compositor through Mutter.
* KDE Plasma uses KWin for window management and compositing.
* XFCE commonly uses Xfwm as its window manager.
* Wayland compositors provide functionality that traditionally belonged to several separate X11 components.

# 🗁 Why Do We Need a Desktop Environment?

Linux can operate without a graphical desktop environment.

A server installation, for example, often provides only a command-line interface.

However, desktop environments are useful when users need graphical interaction with applications and system features.

Consider common activities:

| Activity | Desktop Environment Component |
|---|---|
| Open files and directories | File Manager |
| Launch applications | Application Launcher |
| Switch between applications | Window Manager |
| Configure network connections | Network Settings |
| Change display resolution | Display Settings |
| Adjust sound volume | Sound Settings |
| View system notifications | Notification Service |
| Manage desktop appearance | Appearance Settings |
| Switch between workspaces | Workspace Manager |

Without a desktop environment, users can still perform many of these tasks through command-line tools, but graphical workflows become less convenient.

# 🗁 Main Components of a Desktop Environment

A desktop environment is not a single application. It consists of multiple components working together.

**Desktop Shell**

The desktop shell provides the main graphical interface.

It may include:

* Top panel.
* Application overview.
* Activities interface.
* Application grid.
* Search functionality.
* Quick settings.
* Notifications.

GNOME Shell is an example of a desktop shell.

**Window Manager**

The window manager controls application windows.

Its responsibilities commonly include:

* Window positioning.
* Window resizing.
* Window focus.
* Minimizing and maximizing.
* Window decorations.
* Workspace integration.

Examples include Mutter, KWin, and Xfwm.

**Compositor**

A compositor combines graphical surfaces into the final image displayed on the screen.

It can provide:

* Window composition.
* Visual effects.
* Transparency.
* Shadows.
* Animations.
* Screen transformations.

In Wayland-based desktops, the compositor also plays a central role in managing the graphical session and communicating with clients.

**Panel or Taskbar**

A panel provides quick access to common desktop functionality.

It may display:

* Application launchers.
* Running applications.
* System indicators.
* Clock and calendar.
* Network status.
* Sound controls.
* Notifications.

**Application Launcher**

An application launcher helps users locate and start installed applications.

Examples include:

* GNOME Activities overview.
* KDE Application Launcher.
* XFCE Whisker Menu.
* Cinnamon application menu.

**File Manager**

A file manager provides graphical access to files and directories.

Examples include:

* GNOME Files (Nautilus).
* KDE Dolphin.
* XFCE Thunar.
* Cinnamon Nemo.
* MATE Caja.

**System Settings**

System settings provide graphical controls for configuring the operating system and desktop environment.

Typical settings include:

* Display.
* Keyboard.
* Mouse.
* Touchpad.
* Network.
* Sound.
* Power.
* Appearance.
* Privacy.
* Users.

**Notification System**

The notification system displays messages from applications and desktop services.

Examples include:

* Download notifications.
* Network connection messages.
* Software update notifications.
* Calendar reminders.
* Application alerts.

**Session Manager**

The session manager coordinates the startup and shutdown of desktop applications and services.

It helps establish the graphical user session after login and manages the session lifecycle.

# 🗁 Desktop Environment vs Operating System

A desktop environment is not an operating system.

An operating system provides the core software infrastructure required to run applications and manage hardware.

A Linux distribution combines the Linux kernel, system utilities, package management, libraries, applications, and other components.

A desktop environment is one component that can be installed as part of a Linux distribution.

| Operating System / Distribution | Desktop Environment |
|---|---|
| Ubuntu | GNOME |
| Kubuntu | KDE Plasma |
| Xubuntu | XFCE |
| Lubuntu | LXQt |
| Linux Mint Cinnamon Edition | Cinnamon |
| Fedora Workstation | GNOME |
| Fedora KDE Plasma Desktop | KDE Plasma |

These are common default configurations. Linux distributions can support additional desktop environments.

# 🗁 Desktop Environment vs Graphical User Interface

A Graphical User Interface (GUI) is a way of interacting with a computer through visual elements.

A GUI can consist of:

* Windows.
* Buttons.
* Menus.
* Icons.
* Text fields.
* Dialog boxes.
* Graphical controls.

A desktop environment is a complete graphical workspace that integrates these elements with window management, applications, system settings, and background services.

Therefore, every desktop environment provides a GUI, but not every GUI is a complete desktop environment.

For example, an individual graphical application can run without a complete desktop environment.

# 🗁 Desktop Environment vs Desktop Shell

These terms are related but have different meanings.

A desktop shell provides the primary graphical interface through which users interact with the desktop.

A desktop environment includes the shell and other supporting components.

| Desktop Shell | Desktop Environment |
|---|---|
| Provides the main graphical interface | Provides a complete graphical workspace |
| Focuses on user interaction and desktop presentation | Includes shell, applications, services, and settings |
| May manage application overview and panels | Integrates multiple desktop components |
| Example: GNOME Shell | Example: GNOME |

GNOME Shell is an important component of GNOME, but GNOME includes more than the shell itself.

# 🗁 Desktop Environment vs Window Manager

A window manager primarily controls application windows.

A desktop environment provides a broader graphical experience.

| Desktop Environment | Window Manager |
|---|---|
| Complete graphical workspace | Manages application windows |
| Includes settings and desktop utilities | Focuses on window behavior |
| Usually integrates panels and launchers | Can operate without a complete desktop |
| Examples: GNOME, KDE Plasma, XFCE | Examples: Mutter, KWin, Xfwm, Openbox |

Some desktop environments integrate their own window managers.

Other Linux configurations use standalone window managers such as i3 or Openbox with separate desktop utilities.

# 🗁 Desktop Environment vs Display Server

A display server or display-system architecture provides the infrastructure through which graphical applications communicate with the graphical display system.

Two important technologies in Linux are:

* X11.
* Wayland.

They are not desktop environments.

A desktop environment uses the available display infrastructure to render windows, handle input, and manage the graphical session.

| Display Technology | Purpose |
|---|---|
| X11 | Traditional window-system architecture |
| Wayland | Modern display protocol using a compositor |

Examples:

* GNOME can operate using Wayland or X11 sessions where supported.
* KDE Plasma supports Wayland and X11 sessions depending on the installed version and configuration.
* XFCE traditionally uses X11, with Wayland support developing through newer components and releases.

# 🗁 Popular Linux Desktop Environments

Linux supports multiple desktop environments.

Each provides a different design philosophy and user experience.

**GNOME**

GNOME is a modern desktop environment focused on simplicity, consistency, and a workflow based on the Activities overview.

Common features:

* Activities overview.
* Application grid.
* Dynamic workspaces.
* Integrated system settings.
* GNOME Shell extensions.
* Modern Wayland support.

<text color="secondary" size="sm">Official website: https://www.gnome.org/</text>

**KDE Plasma**

KDE Plasma is a feature-rich desktop environment with extensive customization options.

Common features:

* Highly customizable panels.
* Desktop widgets.
* Application launcher.
* KWin window management.
* KDE applications.
* Flexible desktop layouts.

<text color="secondary" size="sm">Official website: https://kde.org/plasma-desktop/</text>

**XFCE**

XFCE is a lightweight desktop environment designed to provide a traditional and efficient desktop experience.

Common features:

* Traditional panel.
* Application menu.
* Thunar file manager.
* Xfwm window manager.
* Lightweight desktop utilities.
* Extensive configuration options.

<text color="secondary" size="sm">Official website: https://www.xfce.org/</text>

**Cinnamon**

Cinnamon provides a traditional desktop layout with a modern graphical interface.

Common features:

* Application menu.
* Desktop panel.
* Window management.
* Nemo file manager.
* Desktop applets.
* Themes and customization.

<text color="secondary" size="sm">Official website: https://projects.linuxmint.com/cinnamon/</text>

**MATE**

MATE is a traditional desktop environment that continues the classic GNOME 2 desktop experience.

Common features:

* Traditional panel layout.
* Caja file manager.
* MATE Control Center.
* Desktop applets.
* Classic window management.

<text color="secondary" size="sm">Official website: https://mate-desktop.org/</text>

**LXQt**

LXQt is a lightweight desktop environment built using Qt technologies.

Common features:

* Lightweight desktop components.
* Panel and application menu.
* PCManFM-Qt file manager.
* Configurable appearance.
* Efficient resource usage.

<text color="secondary" size="sm">Official website: https://lxqt-project.org/</text>

# 🗁 Ubuntu and Its Desktop Environment

Standard Ubuntu Desktop uses GNOME with Ubuntu-specific customization.

Its graphical experience includes:

* GNOME Shell.
* Ubuntu Dock.
* Top bar.
* Activities overview.
* Application grid.
* GNOME Settings.
* GNOME applications.
* Ubuntu-specific themes and extensions.

Ubuntu also provides official desktop flavors with different desktop environments.

| Ubuntu Flavor | Desktop Environment |
|---|---|
| Ubuntu | GNOME |
| Kubuntu | KDE Plasma |
| Xubuntu | XFCE |
| Lubuntu | LXQt |
| Ubuntu MATE | MATE |
| Ubuntu Cinnamon | Cinnamon |
| Ubuntu Budgie | Budgie |

A desktop environment can also be installed manually on an existing Ubuntu installation.

# 🗁 Can Multiple Desktop Environments Be Installed?

Yes. Linux supports installing multiple desktop environments on the same system.

For example, an Ubuntu installation can have GNOME and XFCE installed together.

At the login screen, the user can select an available desktop session.

Different sessions may use different:

* Desktop shells.
* Window managers.
* Panels.
* Application launchers.
* Configuration systems.
* Desktop utilities.

However, multiple desktop environments can introduce overlapping applications, themes, settings, and services.

Installing several environments does not automatically make the system faster or better.

For a stable workstation, choose a primary desktop environment and install additional environments only when needed.

# 🗁 Identifying the Current Desktop Environment

Linux exposes environment variables that applications and desktop components use to identify the graphical session.

Display the current desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Example output:

```text
ubuntu:GNOME
```

Display the current session type:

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

Display the session name:

```bash
echo "$DESKTOP_SESSION"
```

Inspect the current login sessions:

```bash
loginctl
```

Inspect detailed information about the current session:

```bash
loginctl show-session "$XDG_SESSION_ID"
```

Inspect desktop-related processes:

```bash
ps -ef | grep -E 'gnome-shell|plasmashell|xfce4-session|cinnamon'
```

These commands help identify the desktop environment and graphical session currently in use.

# 🗁 Checking the Installed Desktop Environment

Installed packages can help identify which desktop environments are available.

Search for GNOME packages:

```bash
apt list --installed 2>/dev/null | grep -i gnome
```

Search for KDE Plasma packages:

```bash
apt list --installed 2>/dev/null | grep -i plasma
```

Search for XFCE packages:

```bash
apt list --installed 2>/dev/null | grep -i xfce
```

Search for Cinnamon packages:

```bash
apt list --installed 2>/dev/null | grep -i cinnamon
```

These searches may display individual applications and libraries, not necessarily a complete installed desktop environment.

To inspect available session definitions:

```bash
ls -la /usr/share/xsessions/
```

Inspect Wayland session definitions:

```bash
ls -la /usr/share/wayland-sessions/
```

Available directories depend on the installed display manager and desktop packages.

# 🗁 Choosing a Desktop Environment

The best desktop environment depends on hardware, workflow, usability, customization preferences, and application requirements.

Consider the following factors:

| Requirement | Desktop Environments to Consider |
|---|---|
| Modern integrated workflow | GNOME |
| Extensive customization | KDE Plasma |
| Lightweight traditional desktop | XFCE |
| Very lightweight desktop | LXQt |
| Traditional user experience | Cinnamon |
| Classic desktop workflow | MATE |

**For modern development workstations**

GNOME and KDE Plasma are both capable choices.

They provide modern graphical interfaces and integrate well with contemporary Linux applications.

**For older hardware**

XFCE and LXQt are useful alternatives when reducing desktop resource consumption is important.

**For customization**

KDE Plasma provides extensive configuration options, while GNOME supports additional customization through extensions and related tools.

The actual resource usage of a desktop environment depends on its version, hardware, running applications, and configuration.

# 🗁 Installing a Desktop Environment on Ubuntu

Ubuntu provides desktop packages that can be installed through APT.

For example, XFCE can be installed using:

```bash
sudo apt update
sudo apt install xfce4
```

KDE Plasma can be installed using:

```bash
sudo apt update
sudo apt install kde-plasma-desktop
```

The exact package set depends on the desired desktop experience and Ubuntu release.

After installation, log out and select the desired session from the display manager's session selector.

Do not install multiple desktop environments simply to experiment on an important production workstation without considering their additional packages and configuration changes.

# 🗁 Practical Exercises

**Exercise 1: Identify Your Desktop Environment**

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
echo "$DESKTOP_SESSION"
```

Record the desktop environment, session type, and session name.

**Exercise 2: Explore Desktop Components**

Identify the following components in your current graphical session:

* Desktop shell.
* Panel or top bar.
* Application launcher.
* Window manager.
* File manager.
* System settings.
* Notification system.

**Exercise 3: Identify the Display System**

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Determine whether your graphical session uses Wayland or X11.

**Exercise 4: Inspect Desktop Processes**

Run:

```bash
ps -ef | grep -E 'gnome-shell|plasmashell|xfce4-session|cinnamon'
```

Identify which desktop-related processes are running.

**Exercise 5: Inspect Available Desktop Sessions**

Run:

```bash
ls -la /usr/share/xsessions/
ls -la /usr/share/wayland-sessions/
```

Record the available session definitions.

**Exercise 6: Compare Desktop Environments**

Research GNOME, KDE Plasma, XFCE, Cinnamon, MATE, and LXQt.

Compare:

* Interface design.
* Resource consumption.
* Customization.
* Application ecosystem.
* Window management.
* Display-system support.

**Exercise 7: Inspect Ubuntu Desktop Packages**

Run:

```bash
apt list --installed 2>/dev/null | grep -i gnome
```

Identify several installed GNOME-related packages.

# 🗁 Knowledge Check

1. What is a Linux desktop environment?
2. Why do Linux desktop environments exist?
3. What are the major components of a desktop environment?
4. What is the purpose of a desktop shell?
5. What is the role of a window manager?
6. What does a compositor do?
7. What is the difference between a desktop environment and a GUI?
8. How is a desktop environment different from an operating system?
9. What is the difference between a desktop environment and a desktop shell?
10. What is the difference between a window manager and a desktop environment?
11. Are X11 and Wayland desktop environments?
12. Which desktop environment is used by standard Ubuntu Desktop?
13. Name six popular Linux desktop environments.
14. Can multiple desktop environments coexist on one Ubuntu installation?
15. What is the purpose of a display manager?
16. Which environment variable identifies the current desktop environment?
17. Which environment variable identifies the current display session type?
18. Why might someone choose XFCE or LXQt?
19. Why might a developer choose GNOME or KDE Plasma?
20. What are the advantages of selecting one primary desktop environment?

# 🗁 Key Takeaways

* A desktop environment provides a complete graphical workspace for Linux.
* It consists of multiple integrated components rather than a single application.
* Common components include desktop shells, window managers, compositors, panels, launchers, and system settings.
* A desktop environment provides a GUI but is not itself an operating system.
* A desktop shell provides the primary desktop interface.
* A window manager controls application windows.
* A compositor combines graphical surfaces into the final display.
* X11 and Wayland provide graphical display-system technologies.
* GNOME, KDE Plasma, XFCE, Cinnamon, MATE, and LXQt are popular Linux desktop environments.
* Ubuntu's standard desktop uses GNOME with Ubuntu-specific customization.
* Multiple desktop environments can coexist on one Linux installation.
* Environment variables such as `XDG_CURRENT_DESKTOP` and `XDG_SESSION_TYPE` help identify the active graphical session.
* Desktop environment selection should depend on hardware, workflow, and personal requirements.

# 🗁 Further Reading

* GNOME: <https://www.gnome.org/>
* GNOME Documentation: <https://help.gnome.org/>
* KDE Plasma: <https://kde.org/plasma-desktop/>
* XFCE: <https://www.xfce.org/>
* Cinnamon: <https://projects.linuxmint.com/cinnamon/>
* MATE: <https://mate-desktop.org/>
* LXQt: <https://lxqt-project.org/>
* Wayland: <https://wayland.freedesktop.org/>
* X.Org Foundation: <https://www.x.org/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
