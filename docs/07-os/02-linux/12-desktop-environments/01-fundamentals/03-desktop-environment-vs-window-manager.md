# Desktop Environment vs Window Manager

Linux provides flexible graphical environments because desktop functionality is built from components that can work together or independently.

Two important concepts are the **Desktop Environment (DE)** and the **Window Manager (WM)**. They are closely related, but they serve different purposes.

Understanding their differences helps you choose a desktop setup, customize Linux, troubleshoot graphical problems, and build a lightweight workstation.

# 🗁 What Is a Desktop Environment?

A **Desktop Environment (DE)** is a collection of graphical components and applications that provides a complete desktop experience.

It usually includes:

* Window manager.
* Desktop shell.
* Panel or taskbar.
* Application launcher.
* File manager.
* System settings.
* Notification system.
* Session management tools.
* Desktop utilities.

A desktop environment integrates these components so users can interact with the operating system through a consistent graphical interface.

### 🖆 Examples

* GNOME
* KDE Plasma
* XFCE
* Cinnamon
* MATE
* LXQt
* Budgie

For example, GNOME provides a complete desktop experience with GNOME Shell, window management, system settings, application launching, notifications, and other desktop services.

# 🗁 What Is a Window Manager?

A **Window Manager (WM)** is a graphical component responsible for controlling application windows.

Its primary responsibility is to determine how application windows appear, behave, and interact with one another.

Common responsibilities include:

* Creating and managing window placement.
* Moving and resizing windows.
* Maximizing and minimizing windows.
* Managing window focus.
* Handling window decorations.
* Switching between windows.
* Organizing windows into workspaces.
* Supporting keyboard-based window management.

A window manager does not necessarily provide a complete desktop environment.

Some window managers operate independently and rely on additional applications or utilities to provide panels, launchers, notifications, and desktop settings.

### 🖆 Examples of Window Managers

| Window manager | Window management style |
|---|---|
| Mutter | Traditional floating window management and compositing |
| KWin | Floating and configurable tiling features |
| Xfwm | Traditional floating window management |
| Openbox | Lightweight floating window management |
| i3 | Tiling window management |
| Sway | Wayland-based tiling window management |
| bspwm | Binary-space-partitioning tiling |
| Awesome | Highly configurable tiling |

# 🗁 Main Differences

| Feature | Desktop Environment | Window Manager |
|---|---|---|
| Scope | Complete desktop experience | Window management |
| Window handling | Included | Primary responsibility |
| Application launcher | Usually included | May require another application |
| File manager | Usually included | Not inherently included |
| System settings | Usually included | Usually configured separately |
| Notifications | Usually integrated | May require another service |
| Panel or dock | Usually included | May require another application |
| Customization | Integrated settings and tools | Often configuration-file driven |
| Resource usage | Depends on components and configuration | Often lower for minimal setups |
| Complexity | Integrated ecosystem | Requires assembling additional components when used alone |

The distinction is architectural rather than absolute. Some window managers provide additional functionality, and some desktop environments integrate their window manager deeply into the desktop shell.

# 🗁 How They Work Together

A desktop environment commonly uses a window manager as one of its components.

For example:

```mermaid
flowchart TD
    A["Desktop Environment"] --> B["Desktop Shell"]
    A --> C["Window Manager"]
    A --> D["Panel / Dock"]
    A --> E["File Manager"]
    A --> F["System Settings"]
    A --> G["Notification Services"]

    C --> H["Application Windows"]
    B --> I["User Interaction"]
    D --> I
    E --> I
    F --> I
    G --> I
```

The desktop environment coordinates the overall experience, while the window manager handles application windows.

### 🖆 Example: GNOME

GNOME uses:

* GNOME Shell for the desktop interface.
* Mutter for window management and compositing.
* GNOME Files for file management.
* GNOME Settings for system configuration.
* GNOME services for notifications and session functionality.

Mutter is an important part of GNOME's graphical architecture.

### 🖆 Example: KDE Plasma

KDE Plasma commonly uses:

* Plasma Shell for the desktop interface.
* KWin for window management and compositing.
* Dolphin for file management.
* KDE System Settings for configuration.
* KDE applications and background services.

KWin provides window management and compositing functionality.

### 🖆 Example: XFCE

XFCE commonly uses:

* Xfce Desktop Manager for desktop functionality.
* Xfwm for window management.
* Xfce Panel for panels and launchers.
* Thunar for file management.
* Xfce Settings Manager for configuration.

# 🗁 Floating Window Managers

A floating window manager allows application windows to overlap.

This is the familiar window management model used by many traditional desktop environments.

Common operations include:

* Dragging a window anywhere on the screen.
* Resizing windows manually.
* Maximizing a window.
* Minimizing a window.
* Placing one window over another.

Examples include:

* Openbox.
* Mutter.
* KWin.
* Xfwm.

### 🖆 Example Layout

```text
+------------------------------------------------+
| Desktop Panel                                  |
+------------------------------------------------+
|                                                |
|       +------------------------+               |
|       | Browser                |               |
|       |                        |               |
|       |                        |               |
|       +------------------------+               |
|                 +-------------------------+    |
|                 | Terminal                |    |
|                 |                         |    |
|                 +-------------------------+    |
|                                                |
+------------------------------------------------+
```

Floating window management is useful when users prefer manual control over window placement.

# 🗁 Tiling Window Managers

A tiling window manager automatically arranges application windows into non-overlapping regions of the screen.

Instead of manually positioning every window, the window manager organizes available screen space.

Common characteristics include:

* Automatic window arrangement.
* Keyboard-driven navigation.
* Workspace management.
* Configurable layouts.
* Minimal graphical overhead.
* Efficient use of screen space.

Examples include:

* i3.
* Sway.
* bspwm.
* Awesome.

### 🖆 Example Layout

```text
+------------------------------------------------+
| Desktop Panel                                  |
+-------------------------+----------------------+
|                         |                      |
| Browser                 | Terminal             |
|                         |                      |
|                         |                      |
+-------------------------+----------------------+
|                                                |
| Code Editor                                    |
|                                                |
+------------------------------------------------+
```

Tiling window managers are particularly useful for developers, administrators, and keyboard-oriented workflows.

# 🗁 Hybrid Window Management

Some window managers support both floating and tiling behavior.

For example:

* KWin supports configurable window layouts and tiling features.
* Awesome supports configurable tiling and floating layouts.
* i3 allows individual windows to float when necessary.

This allows users to combine automatic window placement with manual positioning.

# 🗁 Window Managers and Wayland

The relationship between a window manager and a display server depends on the graphical technology being used.

### 🖆 X11

Under X11, the X server provides the display infrastructure, while a separate window manager commonly manages application windows.

A simplified architecture:

```mermaid
flowchart TD
    A["Applications"] --> B["X11 Window System"]
    B --> C["Window Manager"]
    C --> D["Compositor (Optional or Integrated)"]
    D --> E["Display Hardware"]
```

The window manager and compositor may be separate programs.

### 🖆 Wayland

Under Wayland, a compositor acts as the display server and manages the presentation of application surfaces.

It is responsible for functionality such as:

* Window positioning.
* Input handling.
* Surface composition.
* Display output.
* Focus management.

Wayland compositors often include window management functionality.

Examples include:

* Mutter.
* KWin.
* Sway.
* Hyprland.

A Wayland compositor is therefore more than a traditional X11 window manager.

# 🗁 Desktop Environment vs Standalone Window Manager

A standalone window manager can provide a graphical session without installing a complete desktop environment.

However, additional components are usually needed for a comfortable everyday experience.

For example, a minimal Openbox setup might use:

| Component | Example |
|---|---|
| Window manager | Openbox |
| Panel | Tint2 |
| Application launcher | Rofi |
| File manager | Thunar |
| Terminal | XFCE Terminal |
| Notification daemon | Dunst |
| Wallpaper utility | Nitrogen |
| Display manager | LightDM |

The exact combination is configurable.

This approach gives users greater control over which components run in their graphical session.

# 🗁 Advantages and Disadvantages

### 🖆 Desktop Environment

Advantages:

* Complete graphical experience.
* Integrated system settings.
* Consistent application behavior.
* Convenient application launching.
* Integrated notifications and session management.
* Easier initial configuration.

Disadvantages:

* More installed components.
* Potentially higher resource usage.
* Some components may duplicate functionality.
* Less control over individual implementation choices.

### 🖆 Standalone Window Manager

Advantages:

* Highly customizable.
* Can use fewer resources in minimal configurations.
* Flexible component selection.
* Efficient keyboard-driven workflows.
* Greater control over window behavior.

Disadvantages:

* More manual configuration.
* Additional applications may be required.
* Inconsistent integration between components.
* More responsibility for troubleshooting.
* A steeper learning curve for beginners.

# 🗁 Identifying Your Window Manager

Linux provides several ways to inspect the current graphical environment.

### 🖆 Identify the Desktop Environment

```bash
echo "$XDG_CURRENT_DESKTOP"
```

### 🖆 Identify the Session Type

```bash
echo "$XDG_SESSION_TYPE"
```

### 🖆 Inspect Running Window Manager Processes

```bash
ps -e | grep -Ei 'mutter|kwin|xfwm|openbox|i3|sway|bspwm|awesome'
```

This is a simple process-name search. It may not identify every window manager or compositor, and a matching process does not necessarily mean it manages the current session.

### 🖆 Inspect the Current Session

```bash
loginctl show-session "$XDG_SESSION_ID" \
  -p Desktop \
  -p Type \
  -p Class \
  -p State
```

### 🖆 Inspect Installed Desktop Components

On Ubuntu and other Debian-based distributions:

```bash
dpkg -l | grep -Ei 'gnome-shell|mutter|plasma-workspace|kwin|xfce4|xfwm4|openbox|i3'
```

This displays matching installed packages, not necessarily the components currently running.

# 🗁 Choosing Between a Desktop Environment and a Window Manager

Choose a complete desktop environment when you want:

* A ready-to-use graphical workstation.
* Integrated settings and applications.
* Convenient graphical administration.
* Minimal manual configuration.
* A consistent user experience.

Choose a standalone window manager when you want:

* A minimal graphical environment.
* Highly customized window behavior.
* Keyboard-driven workflows.
* Control over individual desktop components.
* A system assembled around your own preferences.

For general software development, GNOME, KDE Plasma, and XFCE provide practical complete desktop environments.

For users who prefer a highly customized keyboard-driven workflow, i3 or Sway can be excellent alternatives.

# 🗁 Practical Exercises

### 🖆 Exercise 1: Identify Your Desktop Environment

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Record the desktop environment reported by your session.

### 🖆 Exercise 2: Inspect Window Manager Processes

Run:

```bash
ps -e | grep -Ei 'mutter|kwin|xfwm|openbox|i3|sway'
```

Identify any matching processes.

### 🖆 Exercise 3: Explore Window Behavior

Open three applications and experiment with:

1. Moving windows.
2. Resizing windows.
3. Maximizing and minimizing windows.
4. Switching between windows.
5. Moving windows between workspaces.

Observe which component is responsible for managing their behavior.

### 🖆 Exercise 4: Compare Floating and Tiling Layouts

Draw two desktop layouts:

* One using floating windows.
* One using tiling windows.

Explain which layout is more suitable for multitasking and why.

### 🖆 Exercise 5: Explore a Standalone Window Manager

Research Openbox or i3.

Identify the additional components needed to create a complete graphical working environment.

# 🗁 Knowledge Check

1. What is a Desktop Environment?
2. What is the primary responsibility of a Window Manager?
3. Can a window manager operate without a complete desktop environment?
4. Which window manager is commonly used by GNOME?
5. Which window manager is commonly used by KDE Plasma?
6. What is the difference between floating and tiling window management?
7. Why does a Wayland compositor provide functionality beyond a traditional X11 window manager?
8. Name three components commonly used alongside a standalone window manager.
9. Which approach generally requires more manual configuration?
10. Can a desktop environment use a different file manager from its default one?

# 🗁 Key Takeaways

* A desktop environment provides a complete graphical desktop experience.
* A window manager primarily controls application windows.
* Desktop environments commonly integrate a window manager.
* Floating window managers allow overlapping windows.
* Tiling window managers automatically arrange windows.
* Standalone window managers can be combined with independent desktop utilities.
* Wayland compositors combine display-server and window-management responsibilities.
* GNOME uses Mutter, KDE Plasma uses KWin, and XFCE uses Xfwm.
* Choosing between a desktop environment and a standalone window manager depends on workflow, customization, and integration requirements.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [Mutter Project](https://gitlab.gnome.org/GNOME/mutter)
* [KDE Plasma Documentation](https://docs.kde.org/)
* [KWin Documentation](https://develop.kde.org/docs/)
* [XFCE Documentation](https://docs.xfce.org/)
* [Openbox Documentation](http://openbox.org/wiki/Main_Page)
* [i3 User Guide](https://i3wm.org/docs/userguide.html)
* [Sway Documentation](https://swaywm.org/)
