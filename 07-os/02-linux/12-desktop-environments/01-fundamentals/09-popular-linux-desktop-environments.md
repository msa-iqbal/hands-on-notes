# Popular Linux Desktop Environments

Linux provides a wide range of desktop environments (DEs), each offering a different graphical experience, system architecture, resource footprint, customization level, and workflow.

Some desktop environments prioritize simplicity and consistency, while others focus on extensive customization, lightweight performance, or traditional desktop layouts.

Understanding the popular Linux desktop environments helps users select an environment that matches their hardware, workflow, and preferences.

# 🗁 What Makes a Desktop Environment Different?

A desktop environment is more than its appearance. It combines several graphical components and services into a usable desktop experience.

Important differences include:

* **User interface:** Panels, docks, menus, application launchers, and desktop layouts.
* **Window management:** How application windows are positioned, resized, grouped, and managed.
* **System settings:** How users configure displays, networking, sound, appearance, and other features.
* **Resource consumption:** CPU, memory, graphics, and storage requirements.
* **Customization:** The ability to modify themes, layouts, shortcuts, extensions, and behavior.
* **Application ecosystem:** Availability of integrated applications and desktop utilities.
* **Display technology:** Support for X11, Wayland, or both.

# 🗁 Overview of Popular Desktop Environments

Linux provides several desktop environments, each offering a different interface, customization options, and resource requirements.

### 🖆 Desktop Environment Overview

```mermaid
flowchart TD
    A["Linux Desktop Environments"]

    A --> B["GNOME"]
    A --> C["KDE Plasma"]
    A --> D["Xfce"]
    A --> E["Cinnamon"]
    A --> F["MATE"]
    A --> G["LXQt"]
    A --> H["Budgie"]
    A --> I["COSMIC"]

    B --> B1["Modern and streamlined"]
    C --> C1["Highly customizable"]
    D --> D1["Lightweight and efficient"]
    E --> E1["Traditional desktop layout"]
    F --> F1["Classic GNOME 2 experience"]
    G --> G1["Lightweight Qt-based desktop"]
    H --> H1["Modern and clean interface"]
    I --> I1["Rust-based modern desktop"]
```

### 🖆 GNOME

**GNOME** is a modern desktop environment focused on simplicity, consistency, and workflow integration.

* Modern and streamlined interface.
* Activities overview and virtual workspaces.
* Integrated system settings and applications.
* Commonly used by Ubuntu and Fedora Workstation.

### 🖆 KDE Plasma

**KDE Plasma** is a highly customizable desktop environment with extensive settings, widgets, and visual effects.

* Extensive desktop customization.
* Flexible panels and widgets.
* Powerful system settings.
* Commonly used by Kubuntu and KDE neon.

### 🖆 Xfce

**Xfce** is a lightweight and traditional desktop environment designed for efficiency and stability.

* Low resource consumption.
* Traditional desktop layout.
* Stable and responsive performance.
* Commonly used by Xubuntu.

### 🖆 Cinnamon

**Cinnamon** is a traditional desktop environment with a familiar panel, menu, and system tray.

* Familiar desktop layout.
* Traditional application menu.
* Customizable panels and applets.
* Commonly used by Linux Mint.

### 🖆 MATE

**MATE** is a traditional desktop environment that continues the classic GNOME 2 design philosophy.

* Classic desktop experience.
* Traditional menus and panels.
* Lightweight and straightforward interface.
* Commonly used by Ubuntu MATE.

### 🖆 LXQt

**LXQt** is a lightweight, Qt-based desktop environment focused on low resource consumption.

* Lightweight desktop components.
* Qt-based architecture.
* Low memory and CPU usage.
* Commonly used by Lubuntu.

### 🖆 Budgie

**Budgie** is a modern desktop environment with a clean interface, panel, and integrated Raven sidebar.

* Clean and modern interface.
* Integrated Raven sidebar.
* Customizable panels and applets.
* Used by Ubuntu Budgie and other distributions.

### 🖆 COSMIC

**COSMIC** is a modern desktop environment developed by System76, featuring a Rust-based desktop stack.

* Rust-based desktop architecture.
* Modern and customizable interface.
* Tiling and floating window workflows.
* Used by Pop!_OS and available to other distributions.

### 🖆 Desktop Environment Comparison

| Desktop Environment | Primary Focus | Common Distribution |
|---|---|---|
| GNOME | Simplicity and workflow | Ubuntu, Fedora |
| KDE Plasma | Customization | Kubuntu, KDE neon |
| Xfce | Lightweight performance | Xubuntu |
| Cinnamon | Traditional desktop | Linux Mint |
| MATE | Classic desktop experience | Ubuntu MATE |
| LXQt | Low resource consumption | Lubuntu |
| Budgie | Modern and clean interface | Ubuntu Budgie |
| COSMIC | Modern Rust-based desktop | Pop!_OS |

### 🖆 Key Concept

A Linux desktop environment provides the graphical interface users interact with, including panels, menus, window management, settings, and desktop applications. Different desktop environments offer different approaches to usability, customization, and resource consumption.

# 🗁 GNOME

**GNOME** is a modern desktop environment designed around a streamlined and integrated user experience.

It uses a distinctive Activities Overview, application grid, workspace workflow, and system interface.

```mermaid
flowchart TD
    A["GNOME Desktop Environment"]

    A --> B["GNOME Shell"]
    A --> C["GNOME Applications"]
    A --> D["GNOME Settings"]
    A --> E["GNOME Core Services"]

    B --> F["Activities Overview"]
    B --> G["Application Grid"]
    B --> H["Top Bar and System Menu"]
    B --> I["Window Management"]

    C --> J["Files"]
    C --> K["Terminal"]
    C --> L["Text Editor"]
    C --> M["Software"]

    D --> N["Display Settings"]
    D --> O["Appearance"]
    D --> P["Network and Sound"]

    E --> Q["GNOME Session"]
    E --> R["GSettings and dconf"]
    E --> S["D-Bus Services"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B fill:#dcfce7,stroke:#16a34a,color:#14532d
    style C fill:#fef3c7,stroke:#d97706,color:#78350f
```

Key characteristics:

* Modern and consistent user interface.
* Activities Overview for managing applications and windows.
* Integrated system settings.
* GNOME Shell extensions.
* Strong Wayland integration.
* GTK-based application ecosystem.
* Accessibility and usability features.

Important components include:

| Component | Responsibility |
|---|---|
| GNOME Shell | Desktop shell and user interface |
| Mutter | Window manager and Wayland compositor |
| GTK | Graphical application toolkit |
| Nautilus | File manager |
| GNOME Settings | System configuration interface |
| GDM | Commonly used display manager |

GNOME is a good choice for users who prefer a polished desktop with a consistent workflow and relatively simple default configuration.

# 🗁 KDE Plasma

**KDE Plasma** is a feature-rich desktop environment known for its flexibility and extensive customization options.

It supports traditional desktop layouts, panels, widgets, virtual desktops, advanced window management, and configurable visual effects.

```mermaid
flowchart TD
    A["KDE Plasma Desktop Environment"]

    A --> B["Plasma Session"]
    A --> C["Plasma Shell"]
    A --> D["KDE Applications"]
    A --> E["System Settings"]
    A --> F["KDE Frameworks and Services"]

    B --> B1["Session Management"]
    B --> B2["User Environment"]

    C --> C1["Desktop and Panels"]
    C --> C2["Application Launcher"]
    C --> C3["Widgets and Plasmoids"]
    C --> C4["Window Management"]
    C --> C5["Virtual Desktops"]

    D --> D1["Dolphin File Manager"]
    D --> D2["Konsole Terminal"]
    D --> D3["Kate Text Editor"]
    D --> D4["Discover Software Center"]

    E --> E1["Appearance and Themes"]
    E --> E2["Display and Monitor"]
    E --> E3["Network and Connectivity"]
    E --> E4["Hardware and Power"]

    F --> F1["KDE Frameworks"]
    F --> F2["KConfig"]
    F --> F3["KIO"]
    F --> F4["D-Bus Services"]

    C --> G["KWin Window Manager and Compositor"]
    G --> H["Wayland / X11 Display Session"]
    H --> I["Linux Desktop Display"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style C fill:#dcfce7,stroke:#16a34a,color:#14532d
    style G fill:#fef3c7,stroke:#d97706,color:#78350f
```

Key characteristics:

* Extensive desktop customization.
* Flexible panels and application menus.
* Desktop widgets.
* Advanced window management.
* Strong multi-monitor support.
* Qt-based application ecosystem.
* Wayland and X11 session support, depending on the release.

Important components include:

| Component | Responsibility |
|---|---|
| Plasma Shell | Desktop interface |
| KWin | Window manager and Wayland compositor |
| Qt | Graphical application toolkit |
| Dolphin | File manager |
| System Settings | Desktop configuration |
| SDDM | Commonly used display manager |

KDE Plasma is particularly suitable for users who want control over desktop appearance, behavior, and workflow.

# 🗁 Xfce

**Xfce** is a lightweight desktop environment designed to provide a traditional and responsive graphical experience.

It focuses on simplicity, modularity, and efficient resource usage.

```mermaid
flowchart TD
    A["Xfce Desktop Environment"]

    A --> B["Xfce Session"]
    A --> C["Xfce Desktop"]
    A --> D["Xfce Applications"]
    A --> E["Xfce Settings"]
    A --> F["Xfce Core Components"]

    B --> B1["Session Management"]
    B --> B2["Startup Applications"]

    C --> C1["Xfce Panel"]
    C --> C2["Desktop Manager"]
    C --> C3["Window Manager"]
    C --> C4["Workspace Management"]
    C --> C5["Panel Plugins"]

    D --> D1["Thunar File Manager"]
    D --> D2["Mousepad Text Editor"]
    D --> D3["Xfce Terminal"]
    D --> D4["Ristretto Image Viewer"]

    E --> E1["Appearance Settings"]
    E --> E2["Display Settings"]
    E --> E3["Keyboard and Mouse"]
    E --> E4["Window Manager Settings"]

    F --> F1["xfconf Configuration System"]
    F --> F2["xfce4-session"]
    F --> F3["xfwm4 Window Manager"]
    F --> F4["xfce4-panel"]

    C --> G["X11 / Wayland Compatibility Layer"]
    G --> H["Linux Desktop Display"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style C fill:#dcfce7,stroke:#16a34a,color:#14532d
    style F fill:#fef3c7,stroke:#d97706,color:#78350f
```

Key characteristics:

* Lightweight architecture.
* Traditional desktop layout.
* Modular components.
* Low resource requirements compared with many feature-rich desktops.
* Configurable panels and menus.
* Stable and mature application ecosystem.

Important components include:

| Component | Responsibility |
|---|---|
| Xfce Session Manager | Session management |
| Xfwm4 | Window manager |
| Xfce Panel | Panels and launchers |
| Thunar | File manager |
| Xfce Settings Manager | Desktop configuration |
| Xfce Terminal | Terminal emulator |

Xfce is suitable for older computers, virtual machines, lightweight workstations, and users who prefer a traditional desktop interface.

# 🗁 Cinnamon

```mermaid
flowchart TD
    A["Cinnamon Desktop Environment"]

    A --> B["Cinnamon Session"]
    A --> C["Cinnamon Shell"]
    A --> D["Cinnamon Applications"]
    A --> E["Cinnamon Settings"]
    A --> F["Core Components"]

    B --> B1["Session Management"]
    B --> B2["Startup Applications"]

    C --> C1["Desktop and Panels"]
    C --> C2["Application Menu"]
    C --> C3["Window Management"]
    C --> C4["Applets and Desklets"]
    C --> C5["Workspaces"]

    D --> D1["Nemo File Manager"]
    D --> D2["Terminal"]
    D --> D3["Text Editor"]
    D --> D4["System Applications"]

    E --> E1["Themes and Appearance"]
    E --> E2["Display Settings"]
    E --> E3["Keyboard and Mouse"]
    E --> E4["Network and Power"]

    F --> F1["Muffin Window Manager"]
    F --> F2["Cinnamon Settings Daemon"]
    F --> F3["Cinnamon Extensions"]

    C --> G["Muffin Window Manager and Compositor"]
    G --> H["Display Server (Primarily X11)"]
    H --> I["Linux Desktop"]
```

**Cinnamon** is a desktop environment developed primarily by the Linux Mint project.

It provides a familiar desktop layout with a bottom panel, application menu, system tray, and conventional window management.

Key characteristics:

* Traditional desktop workflow.
* Familiar application menu.
* Applets, desklets, and extensions.
* Integrated desktop settings.
* Nemo file manager.
* Strong integration with Linux Mint.

Important components include:

| Component | Responsibility |
|---|---|
| Cinnamon Shell | Desktop interface |
| Muffin | Window manager |
| GTK | Graphical application toolkit |
| Nemo | File manager |
| Cinnamon Settings | Desktop configuration |

Cinnamon is a good option for users transitioning from Windows or anyone who prefers a conventional desktop layout.

# 🗁 MATE

```mermaid
flowchart TD
    A["MATE Desktop Environment"]

    A --> B["MATE Session"]
    A --> C["MATE Desktop"]
    A --> D["MATE Applications"]
    A --> E["MATE Control Center"]
    A --> F["Core Components"]

    B --> B1["Session Management"]
    B --> B2["Startup Applications"]

    C --> C1["MATE Panel"]
    C --> C2["Application Menu"]
    C --> C3["Window Management"]
    C --> C4["Workspaces"]
    C --> C5["Desktop Icons"]

    D --> D1["Caja File Manager"]
    D --> D2["MATE Terminal"]
    D --> D3["Pluma Text Editor"]
    D --> D4["Eye of MATE Image Viewer"]

    E --> E1["Appearance and Themes"]
    E --> E2["Display Settings"]
    E --> E3["Keyboard and Mouse"]
    E --> E4["Network and Power"]

    F --> F1["Marco Window Manager"]
    F --> F2["MATE Settings Daemon"]
    F --> F3["MATE Libraries"]

    C --> G["Marco Window Manager and Compositor"]
    G --> H["Display Server (Primarily X11)"]
    H --> I["Linux Desktop"]
```

**MATE** continues the traditional GNOME 2 desktop experience.

It provides a familiar interface with panels, menus, desktop icons, and conventional window management.

Key characteristics:

* Traditional desktop workflow.
* Relatively lightweight design.
* Mature and stable components.
* Customizable panels.
* Familiar system administration tools.
* Good compatibility with older hardware.

Important components include:

| Component | Responsibility |
|---|---|
| Marco | Window manager |
| MATE Panel | Desktop panels |
| Caja | File manager |
| MATE Control Center | Desktop configuration |
| MATE Terminal | Terminal emulator |

MATE is suitable for users who prefer a classic desktop interface without the workflow changes introduced by newer desktop designs.

# 🗁 LXQt

**LXQt** is a lightweight desktop environment built primarily with Qt technologies.

It is designed for systems where low resource consumption and responsiveness are important.

```mermaid
flowchart TD
    A["LXQt Desktop Environment"]

    A --> B["LXQt Session"]
    A --> C["LXQt Desktop"]
    A --> D["LXQt Applications"]
    A --> E["LXQt Configuration Center"]
    A --> F["Core Components"]

    B --> B1["Session Management"]
    B --> B2["Startup Applications"]

    C --> C1["LXQt Panel"]
    C --> C2["Application Menu"]
    C --> C3["Desktop Management"]
    C --> C4["Window Management"]
    C --> C5["Workspaces"]

    D --> D1["PCManFM-Qt File Manager"]
    D --> D2["QTerminal"]
    D --> D3["FeatherPad Text Editor"]
    D --> D4["LXImage-Qt Image Viewer"]

    E --> E1["Appearance Settings"]
    E --> E2["Display Settings"]
    E --> E3["Keyboard and Mouse"]
    E --> E4["Session Settings"]

    F --> F1["LXQt Panel"]
    F --> F2["LXQt Runner"]
    F --> F3["LXQt Settings Daemon"]
    F --> F4["Qt Framework"]

    C --> G["External Window Manager"]
    G --> H["Display Server (X11 or Wayland, Depending on Configuration)"]
    H --> I["Linux Desktop"]
```

Key characteristics:

* Lightweight desktop architecture.
* Qt-based components.
* Traditional desktop layout.
* Modular configuration.
* Low resource requirements.
* Suitable for older computers and virtual machines.

Common components include:

| Component | Responsibility |
|---|---|
| LXQt Session | Session management |
| Openbox | Commonly used window manager |
| LXQt Panel | Desktop panel |
| PCManFM-Qt | File manager |
| LXQt Configuration Center | Desktop configuration |

LXQt is a practical choice for lightweight Linux installations and resource-constrained environments.

# 🗁 Budgie

**Budgie** is a modern desktop environment focused on simplicity and visual consistency.

It provides a conventional desktop layout with a panel, application menu, notification handling, and the Raven sidebar.

```mermaid
flowchart TD
    A["Budgie Desktop Environment"]

    A --> B["Budgie Session"]
    A --> C["Budgie Desktop Shell"]
    A --> D["Budgie Applications"]
    A --> E["Budgie Desktop Settings"]
    A --> F["Core Components"]

    B --> B1["Session Management"]
    B --> B2["Startup Applications"]

    C --> C1["Budgie Panel"]
    C --> C2["Application Menu"]
    C --> C3["Raven Sidebar"]
    C --> C4["Notifications"]
    C --> C5["Workspaces"]

    D --> D1["Files Manager"]
    D --> D2["Terminal"]
    D --> D3["Text Editor"]
    D --> D4["System Applications"]

    E --> E1["Themes and Appearance"]
    E --> E2["Panel Configuration"]
    E --> E3["Display Settings"]
    E --> E4["Notifications and Desktop"]

    F --> F1["Budgie Panel"]
    F --> F2["Raven"]
    F --> F3["Budgie Daemon"]
    F --> F4["GTK and GNOME Libraries"]

    C --> G["Window Manager and Compositor"]
    G --> H["Display Server (X11 or Wayland, Depending on Version and Configuration)"]
    H --> I["Linux Desktop"]
```

Key characteristics:

* Clean desktop interface.
* Integrated Raven sidebar.
* Configurable panels and applets.
* Modern desktop appearance.
* GTK-based ecosystem.
* Desktop workflow inspired by conventional desktop interfaces.

Budgie is suitable for users who want a clean desktop without the extensive complexity of a highly configurable environment.

# 🗁 COSMIC

**COSMIC** is a desktop environment developed by System76.

It is built around a modern desktop architecture and uses Rust for much of its implementation.

```mermaid
flowchart TD
    A["COSMIC Desktop Environment"]

    A --> B["COSMIC Session"]
    A --> C["COSMIC Desktop Shell"]
    A --> D["COSMIC Applications"]
    A --> E["COSMIC Settings"]
    A --> F["Core Components"]

    B --> B1["Session Management"]
    B --> B2["Startup Applications"]

    C --> C1["COSMIC Panel"]
    C --> C2["Application Launcher"]
    C --> C3["Workspaces"]
    C --> C4["Window Tiling"]
    C --> C5["Notifications"]

    D --> D1["COSMIC Files"]
    D --> D2["COSMIC Terminal"]
    D --> D3["COSMIC Text Editor"]
    D --> D4["COSMIC Store"]

    E --> E1["Appearance and Themes"]
    E --> E2["Display Settings"]
    E --> E3["Keyboard and Shortcuts"]
    E --> E4["Desktop and Window Management"]

    F --> F1["cosmic-comp"]
    F --> F2["COSMIC Panel"]
    F --> F3["COSMIC Settings Daemon"]
    F --> F4["libcosmic UI Toolkit"]

    C --> G["COSMIC Compositor"]
    G --> H["Wayland Display Protocol"]
    H --> I["Linux Desktop"]
```

Key characteristics:

* Rust-based desktop components.
* Modern Wayland-first architecture.
* Tiling and floating window workflows.
* Configurable panels and workspaces.
* Application launcher.
* Desktop customization.
* Integrated desktop applications.

COSMIC is a modern option for users interested in a desktop environment with flexible window management and a Wayland-oriented design.

# 🗁 Desktop Environment Comparison

The following table summarizes the major differences. Resource usage is qualitative because actual consumption depends on the version, extensions, services, graphics drivers, and running applications.

| Desktop | General Resource Profile | Customization | Common Workflow |
|---|---|---|---|
| GNOME | Moderate | Extensions and settings | Activities and workspaces |
| KDE Plasma | Low to moderate | Extensive | Traditional and configurable |
| Xfce | Low | Moderate | Traditional |
| Cinnamon | Moderate | Moderate to high | Traditional |
| MATE | Low to moderate | Moderate | Classic GNOME-style |
| LXQt | Low | Moderate | Lightweight traditional |
| Budgie | Moderate | Moderate | Modern traditional |
| COSMIC | Version-dependent | Growing | Tiling and floating |

# 🗁 Desktop Environments and Linux Distributions

Many Linux distributions provide a default desktop environment or official editions with alternative environments.

| Distribution | Common Desktop Environment |
|---|---|
| Ubuntu | GNOME |
| Kubuntu | KDE Plasma |
| Xubuntu | Xfce |
| Lubuntu | LXQt |
| Ubuntu MATE | MATE |
| Ubuntu Budgie | Budgie |
| Linux Mint | Cinnamon, MATE, Xfce |
| Fedora Workstation | GNOME |
| Fedora KDE Plasma Desktop | KDE Plasma |
| KDE neon | KDE Plasma |
| Pop!_OS | COSMIC in current COSMIC-based releases |

A distribution is not permanently tied to one desktop environment. Many Linux distributions allow users to install and use alternative desktop environments.

# 🗁 Desktop Environment vs Window Manager

A desktop environment provides a complete graphical working environment.

A window manager focuses primarily on controlling application windows.

For example:

| Desktop Environment | Window Manager or Compositor |
|---|---|
| GNOME | Mutter |
| KDE Plasma | KWin |
| Xfce | Xfwm4 |
| Cinnamon | Muffin |
| MATE | Marco |
| LXQt | Commonly Openbox, configurable |
| Budgie | Mutter-based components |
| COSMIC | COSMIC Compositor |

Some window managers can also be used independently without a complete desktop environment.

Examples include:

* i3.
* Openbox.
* bspwm.
* Sway.
* Hyprland.

# 🗁 Resource Consumption Considerations

Desktop resource consumption depends on more than the desktop environment itself.

Important factors include:

* Number of running background services.
* Installed extensions and applets.
* Window effects and animations.
* Graphics driver behavior.
* Display resolution and scaling.
* Number of open applications.
* Browser tabs and development tools.
* Desktop indexing and search services.

For example, a lightweight desktop can still consume substantial memory when running multiple browsers, IDEs, databases, and containers.

Compare resource usage under similar conditions rather than relying on a single idle-memory measurement.

Useful commands:

```bash
free -h
```

```bash
ps aux --sort=-%mem | head -15
```

```bash
top
```

For interactive process monitoring:

```bash
htop
```

# 🗁 Installing Alternative Desktop Environments on Ubuntu

Ubuntu provides several desktop environment packages.

Install KDE Plasma:

```bash
sudo apt update
sudo apt install kde-standard
```

Install Xfce:

```bash
sudo apt install xfce4
```

Install Cinnamon:

```bash
sudo apt install cinnamon-desktop-environment
```

Install MATE:

```bash
sudo apt install ubuntu-mate-desktop
```

Install LXQt:

```bash
sudo apt install lxqt
```

Package availability and dependencies can vary between Ubuntu releases and enabled repositories.

During installation, you may be asked to choose a display manager.

After installation:

1. Log out of the current session.
2. Open the session selector on the login screen.
3. Select the installed desktop environment.
4. Log in using the selected session.

Multiple desktop environments can coexist, but they may introduce overlapping applications, settings tools, themes, and background services.

# 🗁 Choosing a Desktop Environment

Choose a desktop environment based on your actual requirements.

| Requirement | Suitable Options |
|---|---|
| Modern integrated workflow | GNOME |
| Extensive customization | KDE Plasma |
| Lightweight workstation | Xfce |
| Familiar Windows-like layout | Cinnamon |
| Classic desktop experience | MATE |
| Very lightweight graphical environment | LXQt |
| Clean modern traditional interface | Budgie |
| Modern tiling and Wayland workflow | COSMIC |

For software development, consider:

* IDE and editor compatibility.
* Terminal integration.
* Multi-monitor support.
* Window management.
* Keyboard shortcuts.
* Clipboard behavior.
* Remote desktop compatibility.
* Resource usage during multitasking.

A developer running multiple IDEs, browsers, terminals, databases, and containers may benefit more from efficient window management and stable graphics drivers than from choosing a desktop based only on its idle memory consumption.

# 🗁 Practical Exercises

**Exercise: Identify your current desktop environment**

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$DESKTOP_SESSION"
echo "$XDG_SESSION_TYPE"
```

Record your desktop environment and display session.

**Exercise: Inspect desktop processes**

Run:

```bash
ps aux | grep -E \
'gnome-shell|plasmashell|xfce4-session|cinnamon|mate-session|lxqt-session'
```

Identify the processes associated with your desktop environment.

**Exercise: Compare resource usage**

Run:

```bash
free -h
```

Then inspect the highest memory-consuming processes:

```bash
ps aux --sort=-%mem | head -15
```

Repeat under comparable conditions if you have access to multiple desktop environments.

**Exercise: Explore available desktop sessions**

Run:

```bash
ls /usr/share/xsessions/
ls /usr/share/wayland-sessions/
```

Identify which desktop sessions are available on your system.

**Exercise: Evaluate desktop workflows**

Compare two desktop environments using the following criteria:

* Application launching.
* Window switching.
* Workspace management.
* Multi-monitor behavior.
* Settings organization.
* Resource consumption.
* Customization options.

Document which environment better supports your daily workflow.

# 🗁 Knowledge Check

1. What is a Linux desktop environment?
2. Which desktop environment is commonly associated with Ubuntu?
3. Which desktop environment is known for extensive customization?
4. Which desktop environments are commonly selected for lightweight systems?
5. What is the relationship between Cinnamon and Linux Mint?
6. Which desktop environment continues the traditional GNOME 2 experience?
7. What graphical toolkit is commonly associated with KDE Plasma?
8. Which desktop environment uses the Raven sidebar?
9. What is the primary purpose of COSMIC?
10. Why should desktop resource comparisons use similar workloads?

# 🗁 Key Takeaways

* Linux supports multiple desktop environments with different workflows and architectures.
* GNOME focuses on a modern and integrated user experience.
* KDE Plasma offers extensive customization and advanced desktop features.
* Xfce and LXQt are popular lightweight choices.
* Cinnamon and MATE provide traditional desktop workflows.
* Budgie offers a clean, modern desktop interface.
* COSMIC introduces a modern, Rust-based, Wayland-oriented desktop environment.
* Desktop environments can often be installed independently of the distribution's original default.
* Resource consumption depends on the entire workload, not just the desktop environment.
* The best desktop environment is the one that supports the user's hardware and daily workflow.

# 🗁 Further Reading

* [GNOME](https://www.gnome.org/)
* [KDE Plasma](https://kde.org/plasma-desktop/)
* [Xfce](https://www.xfce.org/)
* [Linux Mint Cinnamon](https://linuxmint.com/)
* [MATE Desktop](https://mate-desktop.org/)
* [LXQt](https://lxqt-project.org/)
* [Budgie Desktop](https://buddiesofbudgie.org/)
* [COSMIC Desktop](https://system76.com/cosmic/)
* [Ubuntu Flavours](https://ubuntu.com/desktop/flavours)
