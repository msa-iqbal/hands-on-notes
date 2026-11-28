# GNOME Workspaces and Multitasking

GNOME Workspaces provide virtual desktops that allow users to organize application windows into separate working areas.

Instead of keeping every application on one desktop, users can distribute related tasks across multiple workspaces.

For example, a software developer might use one workspace for coding, another for browser testing, and a third for documentation and communication.

GNOME integrates workspace management with the Activities Overview, making it possible to switch between workspaces, move windows, and manage multiple tasks efficiently.

This document explains workspace concepts, navigation, window organization, keyboard shortcuts, configuration, and practical multitasking workflows.

# 🗁 Understanding GNOME Workspaces

A workspace is a virtual desktop containing its own arrangement of application windows.

Workspaces share the same physical display but provide separate working areas.

They do not create additional physical monitors or independent operating system sessions.

### 🖆 Why Use Workspaces?

Workspaces help users organize applications according to their tasks.

Common benefits include:

* Reducing desktop clutter.
* Separating unrelated activities.
* Switching between different projects.
* Organizing application windows.
* Improving multitasking workflows.
* Maintaining a focused working environment.

### 🖆 Workspace Example

A developer could organize workspaces as follows:

| Workspace | Applications | Purpose |
|---|---|---|
| Workspace 1 | VS Code, Terminal | Software development |
| Workspace 2 | Firefox, Chromium | Browser testing |
| Workspace 3 | Documentation editor, PDF viewer | Research and documentation |
| Workspace 4 | Email, Messaging | Communication |

Each workspace provides a different arrangement of windows.

### 🖆 Workspace Architecture

```mermaid
flowchart TD
    A["GNOME Desktop Session"] --> B["GNOME Shell"]
    B --> C["Workspace Management"]
    C --> D["Workspace 1"]
    C --> E["Workspace 2"]
    C --> F["Workspace 3"]
    D --> G["Code Editor"]
    D --> H["Terminal"]
    E --> I["Web Browser"]
    E --> J["Testing Tools"]
    F --> K["Documentation"]
    F --> L["PDF Viewer"]
```

# 🗁 Dynamic Workspaces

Modern GNOME versions use dynamic workspaces by default.

Dynamic workspaces allow GNOME to automatically adjust the number of available workspaces based on usage.

Rather than requiring users to create every workspace manually, GNOME can provide additional workspaces as needed.

### 🖆 How Dynamic Workspaces Work

The general behavior is:

1. GNOME provides an initial workspace.
2. Users open applications and create additional workspaces through navigation or window movement.
3. GNOME maintains an available empty workspace at the end of the workspace sequence.
4. When a workspace becomes occupied, another empty workspace can be made available.

The exact behavior and workspace presentation can vary across GNOME releases.

### 🖆 Dynamic Workspace Example

```mermaid
flowchart TD
    A["Initial Workspace"] --> B["Workspace 1"]
    B --> C["Open Applications"]
    C --> D["Create or Access Another Workspace"]
    D --> E["Workspace 2"]
    E --> F["Move or Open Windows"]
    F --> G["Additional Empty Workspace Available"]
```

Dynamic workspaces reduce the need for manual workspace-count management.

### 🖆 Fixed Workspaces

Some GNOME configurations allow users to use a fixed number of workspaces.

With fixed workspaces, the number of available workspaces remains constant until the configuration changes.

This can be useful when users prefer a predictable desktop layout.

# 🗁 Accessing Workspace Overview

GNOME integrates workspace navigation into the Activities Overview.

### 🖆 Open the Activities Overview

Press:

```text
Super
```

The Activities Overview displays the available workspace thumbnails and application windows.

### 🖆 Workspace Overview

The workspace overview provides a visual representation of desktop workspaces.

Users can:

* View available workspaces.
* Select a workspace.
* Inspect windows within each workspace.
* Move windows between workspaces.
* Navigate between working areas.

The arrangement of workspace thumbnails depends on the GNOME version and display configuration.

### 🖆 Workspace Navigation Layout

```mermaid
flowchart TD
    A["Activities Overview"] --> B["Workspace Overview"]
    B --> C["Workspace 1"]
    B --> D["Workspace 2"]
    B --> E["Workspace 3"]
    C --> F["Select Workspace"]
    D --> F
    E --> F
    F --> G["Display Selected Workspace"]
```

# 🗁 Switching Between Workspaces

GNOME supports several methods for switching between workspaces.

### 🖆 Using the Activities Overview

1. Press `Super`.
2. Locate the workspace thumbnails.
3. Select the desired workspace.
4. GNOME switches to that workspace.

This method is useful when users want to inspect the windows available in each workspace.

### 🖆 Using Keyboard Shortcuts

GNOME provides keyboard shortcuts for workspace navigation.

Common default shortcuts include:

| Shortcut | Action |
|---|---|
| `Ctrl + Alt + Up` | Switch to the workspace above |
| `Ctrl + Alt + Down` | Switch to the workspace below |
| `Super + Page Up` | Switch to the workspace above in supported configurations |
| `Super + Page Down` | Switch to the workspace below in supported configurations |
| `Ctrl + Alt + Shift + Up` | Move the active window to the workspace above in supported configurations |
| `Ctrl + Alt + Shift + Down` | Move the active window to the workspace below in supported configurations |

Shortcut availability depends on GNOME version, distribution, keyboard configuration, and session type.

### 🖆 Using Touchpad Gestures

GNOME supports workspace navigation through touchpad gestures on compatible hardware.

In Wayland sessions, GNOME commonly supports a three-finger horizontal swipe to move between workspaces.

The exact gesture behavior can depend on GNOME version and touchpad configuration.

### 🖆 Using Mouse Navigation

Users can switch workspaces through the workspace thumbnails in the Activities Overview.

Some extensions also provide workspace navigation controls directly on the desktop.

# 🗁 Moving Windows Between Workspaces

GNOME allows application windows to be moved between workspaces.

This makes it possible to reorganize tasks without closing and reopening applications.

### 🖆 Dragging Windows Between Workspaces

To move a window:

1. Open the Activities Overview.
2. Locate the application window.
3. Drag the window thumbnail to the target workspace.
4. Release the mouse button.

The window is moved to the selected workspace.

### 🖆 Moving Windows with Keyboard Shortcuts

Depending on the active keyboard configuration, GNOME supports shortcuts for moving the active window between workspaces.

Common combinations include:

```text
Ctrl + Alt + Shift + Up
Ctrl + Alt + Shift + Down
```

If these shortcuts do not work, inspect the configured keyboard shortcuts in GNOME Settings.

### 🖆 Window Movement Example

```mermaid
flowchart TD
    A["Application Window"] --> B["Workspace 1"]
    B --> C["Move Window"]
    C --> D["Workspace 2"]
    D --> E["Window Available in Workspace 2"]
```

# 🗁 Managing Windows Within Workspaces

Workspaces organize groups of windows, while GNOME window management controls how individual windows are displayed.

### 🖆 Window Switching

Users can switch between applications within the current workspace using:

```text
Alt + Tab
```

The application switcher displays running applications and allows users to select another application.

### 🖆 Window Tiling

Window tiling allows two or more windows to share the available display area.

For example, a developer can place a code editor on the left and a terminal on the right.

Depending on GNOME version and configuration, built-in tiling features and extensions may provide different arrangements.

### 🖆 Maximizing and Restoring Windows

Common window-management shortcuts include:

| Shortcut | Action |
|---|---|
| `Super + Up` | Maximize a window in supported configurations |
| `Super + Down` | Restore or unmaximize a window in supported configurations |
| `Super + Left` | Tile a window to the left in supported configurations |
| `Super + Right` | Tile a window to the right in supported configurations |
| `Alt + F10` | Toggle maximization in standard GNOME configurations |
| `Alt + F4` | Close the active window |

These shortcuts may vary with distribution-specific settings and extensions.

# 🗁 Workspaces and Multiple Monitors

GNOME supports multi-monitor desktop configurations.

Workspaces and monitors work together to organize application windows across multiple displays.

### 🖆 Multiple Monitor Concepts

A multi-monitor setup may include:

* A primary display.
* One or more secondary displays.
* Application windows distributed across monitors.
* Workspace navigation.
* Display-specific positioning and scaling.

### 🖆 Workspaces Across Monitors

GNOME's workspace behavior depends on the display configuration and GNOME version.

In many modern GNOME configurations, workspaces are switched across all monitors together.

This means that changing workspaces can change the window arrangement on every connected display.

Some extensions and alternative desktop environments provide different workspace-per-monitor behavior.

### 🖆 Example Multi-Monitor Workflow

```mermaid
flowchart TD
    A["GNOME Desktop"] --> B["Workspace 1"]
    A --> C["Workspace 2"]
    B --> D["Primary Monitor"]
    B --> E["Secondary Monitor"]
    D --> F["Code Editor"]
    E --> G["Terminal"]
    C --> H["Primary Monitor"]
    C --> I["Secondary Monitor"]
    H --> J["Browser"]
    I --> K["Documentation"]
```

# 🗁 Workspace Configuration

GNOME provides settings for controlling workspace behavior.

Some options are available through the graphical settings interface, while others can be configured using GSettings.

### 🖆 Open Multitasking Settings

On supported GNOME versions:

1. Open Settings.
2. Navigate to Multitasking.
3. Inspect workspace-related options.
4. Adjust the available configuration.

Depending on the release, these settings may include:

* Dynamic workspaces.
* Fixed workspace count.
* Workspace switching behavior.
* Hot-corner behavior.
* Application switching configuration.

### 🖆 Inspect Workspace Settings with gsettings

GNOME uses GSettings to manage desktop configuration.

List keys in the workspace schema:

```bash
gsettings list-keys org.gnome.mutter
```

Read the dynamic workspace setting:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

A typical result is:

```text
true
```

This indicates that dynamic workspaces are enabled.

### 🖆 Enable Dynamic Workspaces

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

### 🖆 Disable Dynamic Workspaces

```bash
gsettings set org.gnome.mutter dynamic-workspaces false
```

When dynamic workspaces are disabled, GNOME uses a fixed workspace configuration.

### 🖆 Configure the Number of Workspaces

The number of workspaces is controlled through the `num-workspaces` key when fixed workspaces are used.

Inspect the current value:

```bash
gsettings get org.gnome.mutter num-workspaces
```

Set the number of workspaces:

```bash
gsettings set org.gnome.mutter num-workspaces 4
```

This sets the configured workspace count to four when fixed workspace behavior is active.

### 🖆 Restore Default Workspace Configuration

Enable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

The appropriate defaults may vary across GNOME releases and distributions.

# 🗁 Workspace Extensions

GNOME Shell extensions can add features that are not available in the standard desktop.

Workspace-related extensions may provide:

* Additional workspace indicators.
* Alternative workspace navigation.
* Workspace naming.
* Advanced workspace switching.
* Per-monitor workspace management.
* Custom workspace layouts.
* Application-specific workspace behavior.

### 🖆 Inspect Installed Extensions

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

### 🖆 Extension Compatibility

GNOME Shell extensions interact with desktop components and can affect window management.

Before installing an extension:

1. Check compatibility with the installed GNOME version.
2. Review its supported functionality.
3. Inspect its maintenance status.
4. Avoid installing multiple extensions that modify the same workspace behavior.

# 🗁 Multitasking Workflows

Workspaces become especially useful when users regularly switch between different types of tasks.

### 🖆 Software Development Workflow

A software developer can organize a project using three workspaces.

| Workspace | Applications | Activity |
|---|---|---|
| 1 | VS Code, Terminal | Coding and command execution |
| 2 | Firefox, Chromium | Testing and debugging |
| 3 | Documentation, PDF Viewer | Research and technical documentation |

Workflow:

1. Open the development environment in Workspace 1.
2. Open browsers in Workspace 2.
3. Keep documentation in Workspace 3.
4. Switch between workspaces as needed.
5. Move windows when the task organization changes.

### 🖆 System Administration Workflow

A system administrator may organize tasks as follows:

| Workspace | Applications | Activity |
|---|---|---|
| 1 | Terminal, SSH client | Server administration |
| 2 | Browser | Documentation and dashboards |
| 3 | Monitoring tools | Performance monitoring |
| 4 | Text editor | Configuration and reports |

This separation makes it easier to manage multiple administrative activities.

### 🖆 Research Workflow

A research-oriented workflow may use:

* One workspace for browser research.
* One workspace for documents and notes.
* One workspace for communication.
* One workspace for data analysis.

This reduces the need to keep all windows visible simultaneously.

# 🗁 Troubleshooting Workspaces

### 🖆 Workspace Shortcuts Do Not Work

Possible causes include:

* Keyboard shortcuts were changed.
* Another application uses the same key combination.
* An extension modifies workspace navigation.
* The current GNOME version uses different defaults.

Check keyboard shortcuts:

1. Open Settings.
2. Navigate to Keyboard.
3. Inspect navigation and window-management shortcuts.
4. Restore or configure the desired combinations.

### 🖆 Workspaces Are Not Created Automatically

Check the dynamic workspace setting:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

Enable it if required:

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

### 🖆 Workspace Count Does Not Change

Check whether dynamic workspaces are disabled:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

When using fixed workspaces, inspect the configured count:

```bash
gsettings get org.gnome.mutter num-workspaces
```

### 🖆 Windows Appear on Every Workspace

Some applications can request that their windows appear on all workspaces.

In GNOME, this behavior is commonly referred to as showing a window on all workspaces.

Inspect the window's context menu for options such as:

* Always on Visible Workspace.
* Move to Another Workspace.

The exact wording depends on GNOME version and window-manager behavior.

### 🖆 Workspace Navigation Is Slow

Possible causes include:

* Graphics driver problems.
* Resource-intensive Shell extensions.
* High system resource usage.
* Display configuration problems.
* Excessive background activity.

Inspect system resources:

```bash
top
```

Check memory usage:

```bash
free -h
```

Inspect GNOME Shell logs:

```bash
journalctl -b /usr/bin/gnome-shell
```

# 🗁 Best Practices

* Organize workspaces around tasks rather than individual applications.
* Keep frequently related applications in the same workspace.
* Use keyboard shortcuts for fast navigation.
* Use dynamic workspaces when automatic workspace management is preferred.
* Use fixed workspaces when a predictable desktop layout is required.
* Avoid creating unnecessary workspace complexity.
* Keep unrelated development, research, and communication activities separate.
* Use window tiling when comparing information across applications.
* Check extension compatibility before modifying workspace behavior.
* Review keyboard shortcuts after changing desktop configurations.

# 🗁 Knowledge Check

1. What is a GNOME workspace?
2. How do virtual workspaces differ from physical monitors?
3. What is the purpose of dynamic workspaces?
4. How can users open the workspace overview?
5. How can an application window be moved between workspaces?
6. Which keyboard shortcut commonly switches between applications?
7. What is the difference between dynamic and fixed workspaces?
8. Which GSettings schema contains important Mutter workspace settings?
9. Which key controls dynamic workspace behavior?
10. How can users configure a fixed number of workspaces?
11. How does GNOME handle workspaces across multiple monitors?
12. How can extensions modify workspace behavior?

### 🖆 Practical Exercises

**Exercise 1: Explore Workspaces**

* Open the Activities Overview.
* Inspect the workspace thumbnails.
* Open applications in different workspaces.
* Switch between workspaces.
* Observe how each workspace maintains its window arrangement.

**Exercise 2: Move Windows Between Workspaces**

* Open a browser and terminal.
* Move the terminal to another workspace.
* Switch between the workspaces.
* Verify that the terminal appears in the destination workspace.

**Exercise 3: Inspect Dynamic Workspaces**

Run:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

If appropriate, enable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

Observe how GNOME manages the available workspace sequence.

**Exercise 4: Configure Fixed Workspaces**

Disable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces false
```

Configure four workspaces:

```bash
gsettings set org.gnome.mutter num-workspaces 4
```

Inspect the workspace overview and verify the configured count.

Restore dynamic workspace behavior afterward if preferred.

**Exercise 5: Build a Development Workspace Layout**

Create a workspace arrangement for:

* Coding.
* Browser testing.
* Documentation.
* Communication.

Move the relevant application windows into each workspace and practice switching between them.

# 🗁 Key Takeaways

* GNOME Workspaces provide virtual desktops for organizing application windows.
* Dynamic workspaces automatically adjust the available workspace sequence.
* Fixed workspaces provide a predictable number of desktop areas.
* The Activities Overview provides visual workspace navigation.
* Windows can be moved between workspaces using drag-and-drop or keyboard shortcuts.
* GNOME supports multitasking across multiple monitors.
* GSettings provides access to workspace configuration through the `org.gnome.mutter` schema.
* GNOME Shell extensions can provide additional workspace-management features.

# 🗁 Further Reading

* [GNOME Desktop Documentation](https://help.gnome.org/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GSettings Documentation](https://developer.gnome.org/gio/stable/GSettings.html)
