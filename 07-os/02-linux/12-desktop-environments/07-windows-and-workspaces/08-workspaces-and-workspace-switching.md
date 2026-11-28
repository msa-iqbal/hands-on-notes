# Workspaces and Workspace Switching

Workspaces are virtual desktop areas that allow users to organize application windows into separate working environments.

Instead of keeping every application on one desktop, you can distribute applications across multiple workspaces and switch between them when needed.

Ubuntu GNOME provides built-in workspace management through GNOME Shell and Mutter.

Workspaces are especially useful for multitasking, software development, research, system administration, and other workflows involving multiple applications.

# 🗁 Understanding Workspaces

A workspace is a virtual desktop area containing its own arrangement of application windows.

For example, you can organize your work like this:

| Workspace | Applications |
|---|---|
| Workspace 1 | Browser and documentation |
| Workspace 2 | Code editor and terminal |
| Workspace 3 | Database client and administration tools |
| Workspace 4 | Communication and productivity applications |

Each workspace provides a separate area for organizing windows.

Switching between workspaces changes which group of windows is displayed.

# 🗁 Understanding Virtual Desktops

Virtual desktops are another name for workspaces.

They allow a single physical monitor to provide multiple logical desktop areas.

For example:

```text
┌─────────────────────┐  ┌─────────────────────┐
│                     │  │                     │
│    Workspace 1      │  │    Workspace 2      │
│                     │  │                     │
│    Browser          │  │    Code Editor      │
│    File Manager     │  │    Terminal         │
│                     │  │                     │
└─────────────────────┘  └─────────────────────┘
```

The applications remain open while you move between workspaces.

Virtual desktops do not require additional physical monitors.

# 🗁 Understand GNOME Dynamic Workspaces

GNOME normally uses dynamic workspaces.

Dynamic workspaces means GNOME automatically manages the number of available workspaces based on usage.

For example:

* GNOME starts with a workspace for your applications.
* Opening applications and moving windows can create additional workspaces.
* Empty workspaces may be removed automatically.
* The workspace overview displays the available desktop areas.

This reduces the need to manually create and delete workspaces.

The exact behavior depends on the GNOME version and configuration.

# 🗁 Understand Static Workspaces

Static workspaces use a predefined number of virtual desktops.

Unlike dynamic workspaces, their number remains fixed until the user changes the configuration.

Static workspaces can be useful when you prefer a predictable desktop layout.

Examples:

* Workspace 1 for development.
* Workspace 2 for browsing.
* Workspace 3 for administration.
* Workspace 4 for communication.

GNOME supports configuring a fixed workspace count.

# 🗁 Configure Dynamic or Static Workspaces

GNOME exposes workspace configuration through GSettings.

Check whether dynamic workspaces are enabled:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

Enable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

Disable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces false
```

When dynamic workspaces are disabled, configure the number of workspaces:

```bash
gsettings set org.gnome.desktop.wm.preferences num-workspaces 4
```

Check the configured workspace count:

```bash
gsettings get org.gnome.desktop.wm.preferences num-workspaces
```

Restore the default workspace settings:

```bash
gsettings reset org.gnome.mutter dynamic-workspaces
gsettings reset org.gnome.desktop.wm.preferences num-workspaces
```

The fixed workspace count is relevant when dynamic workspaces are disabled.

# 🗁 Open the Activities Overview

The Activities Overview provides a visual interface for managing workspaces and application windows.

You can open it by:

* Pressing the `Super` key.
* Clicking Activities in the top bar.
* Moving the pointer to the top-left hot corner when enabled.

The overview allows you to:

* View open application windows.
* Navigate between workspaces.
* Move windows between workspaces.
* Launch applications.
* Search for installed applications.

# 🗁 Switch Between Workspaces Using the Mouse

You can switch workspaces through the Activities Overview.

Follow these steps:

1. Press the `Super` key.
2. Locate the workspace thumbnails or workspace strip.
3. Select the workspace you want to open.
4. GNOME displays the selected workspace.

Depending on the GNOME version and monitor configuration, the workspace interface may appear vertically or horizontally.

# 🗁 Switch Between Workspaces Using Keyboard Shortcuts

GNOME provides keyboard shortcuts for workspace navigation.

Common shortcuts include:

| Shortcut | Action |
|---|---|
| `Super + Page Up` | Move to the workspace above |
| `Super + Page Down` | Move to the workspace below |
| `Ctrl + Alt + Up` | Switch to the workspace above in supported configurations |
| `Ctrl + Alt + Down` | Switch to the workspace below in supported configurations |
| `Super + Shift + Page Up` | Move the focused window to the workspace above |
| `Super + Shift + Page Down` | Move the focused window to the workspace below |

The exact shortcuts depend on the GNOME version and configured keybindings.

You can inspect the active workspace navigation shortcuts through:

**Settings → Keyboard → View and Customize Shortcuts → Navigation**

# 🗁 Move Windows Between Workspaces

GNOME allows you to move application windows between workspaces.

Using the Activities Overview:

1. Press `Super`.
2. Locate the application window.
3. Drag it to the desired workspace.
4. Release the mouse button.

You can also use keyboard shortcuts when supported.

For example:

```text
Super + Shift + Page Down
```

This commonly moves the focused window to the workspace below.

Another option is to use the window menu when the application and desktop configuration provide workspace movement options.

# 🗁 Understand Workspaces and Application Windows

Workspaces organize windows, but they do not normally create separate application instances.

For example, if you open a browser in Workspace 1 and move to Workspace 2, the browser continues running.

You can also open multiple windows of the same application across different workspaces.

Example:

```text
Workspace 1:
    Browser Window A
    Terminal

Workspace 2:
    Browser Window B
    Code Editor
```

Both browser windows can belong to the same browser process or application session, depending on the application.

# 🗁 Configure Workspace Behavior Across Monitors

GNOME supports different workspace behavior when multiple monitors are connected.

A relevant setting determines whether workspaces are shared across displays or managed independently.

Inspect the current setting:

```bash
gsettings get org.gnome.mutter workspaces-only-on-primary
```

When enabled, workspaces are generally managed on the primary display, while secondary displays remain available across workspace changes.

When disabled, workspace changes can affect all displays.

Enable workspaces only on the primary display:

```bash
gsettings set org.gnome.mutter workspaces-only-on-primary true
```

Disable the setting:

```bash
gsettings set org.gnome.mutter workspaces-only-on-primary false
```

Restore the default:

```bash
gsettings reset org.gnome.mutter workspaces-only-on-primary
```

The exact behavior depends on the GNOME version and display configuration.

# 🗁 Understand Workspace Names

GNOME's standard workspace interface primarily identifies workspaces by position rather than providing persistent custom names through the default desktop settings.

For example:

* Workspace 1
* Workspace 2
* Workspace 3

Some GNOME extensions provide additional workspace naming and organization features.

If you want named workspaces such as Development, Research, and Administration, check the compatibility and capabilities of available GNOME extensions.

# 🗁 Organize a Development Workflow with Workspaces

Workspaces can help separate different development activities.

A practical organization might look like this:

| Workspace | Purpose | Applications |
|---|---|---|
| 1 | Development | VS Code, Terminal |
| 2 | Research | Browser, Documentation |
| 3 | Database | pgAdmin, Database Terminal |
| 4 | Communication | Email, Messaging |

This organization reduces window clutter and makes it easier to focus on individual tasks.

# 🗁 Understand Workspaces and the Ubuntu Dock

The Ubuntu Dock provides application launching and window access.

Depending on the Dock configuration, application indicators and running-window previews help identify active applications.

When switching workspaces:

* Applications remain open.
* Their windows appear in their assigned workspace.
* Dock indicators may show applications running elsewhere.
* Selecting an application icon may activate an existing window or display available windows.

The exact behavior depends on the application's number of open windows and Dock settings.

# 🗁 Troubleshooting Workspace Problems

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Only one workspace is visible | Dynamic workspace configuration or no additional active workspace | Open Activities Overview and inspect the workspace strip |
| Workspace shortcuts do not work | Keyboard shortcut configuration | Check Navigation shortcuts |
| Number of workspaces keeps changing | Dynamic workspaces are enabled | Disable dynamic workspaces and set a fixed count |
| Cannot move a window to another workspace | Incorrect shortcut or interaction | Use Activities Overview and drag the window |
| Workspace changes affect all monitors | Multi-monitor workspace configuration | Inspect `workspaces-only-on-primary` |
| Application remains open after switching workspaces | Normal workspace behavior | Return to the workspace containing its window |
| Workspace extension does not work | GNOME Shell compatibility issue | Check extension compatibility |
| Unexpected workspace is created | Dynamic workspace behavior | Review GNOME workspace settings |

# 🗁 Inspect Workspace Configuration

Check dynamic workspace behavior:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

Check the configured workspace count:

```bash
gsettings get org.gnome.desktop.wm.preferences num-workspaces
```

Check multi-monitor workspace behavior:

```bash
gsettings get org.gnome.mutter workspaces-only-on-primary
```

Inspect workspace-related settings:

```bash
gsettings list-recursively org.gnome.mutter | grep workspace
```

Inspect workspace-related window-manager settings:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences | grep workspace
```

# 🗁 Practical Lab

**Objective:** Create and organize multiple workspaces in Ubuntu GNOME.

**STEP 1: OPEN ACTIVITIES OVERVIEW**

Press:

```text
Super
```

Inspect the current workspace layout.

**STEP 2: OPEN MULTIPLE APPLICATIONS**

Launch:

* Web browser.
* Terminal.
* Text editor.
* File manager.

**STEP 3: MOVE AN APPLICATION TO ANOTHER WORKSPACE**

Open Activities Overview and drag an application window to another workspace.

**STEP 4: SWITCH BETWEEN WORKSPACES**

Use:

```text
Super + Page Up
```

and:

```text
Super + Page Down
```

Observe how the visible application windows change.

**STEP 5: INSPECT DYNAMIC WORKSPACE CONFIGURATION**

Run:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

**STEP 6: CONFIGURE STATIC WORKSPACES**

Disable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces false
```

Set four workspaces:

```bash
gsettings set org.gnome.desktop.wm.preferences num-workspaces 4
```

Inspect the result:

```bash
gsettings get org.gnome.desktop.wm.preferences num-workspaces
```

**STEP 7: TEST MULTI-MONITOR WORKSPACE BEHAVIOR**

If multiple monitors are available, inspect:

```bash
gsettings get org.gnome.mutter workspaces-only-on-primary
```

**STEP 8: RESTORE DEFAULT WORKSPACE SETTINGS**

Run:

```bash
gsettings reset org.gnome.mutter dynamic-workspaces
gsettings reset org.gnome.desktop.wm.preferences num-workspaces
gsettings reset org.gnome.mutter workspaces-only-on-primary
```

# 🗁 Knowledge Check

1. What is a workspace?
2. What is the difference between a physical desktop and a virtual desktop?
3. What are dynamic workspaces?
4. How do static workspaces differ from dynamic workspaces?
5. Which GSettings key controls dynamic workspaces?
6. How can you configure four static workspaces?
7. How can you open the Activities Overview?
8. Which keyboard shortcuts switch between workspaces?
9. How can you move a window to another workspace?
10. What does `workspaces-only-on-primary` control?
11. Why are workspaces useful for software development?

# 🗁 Key Takeaways

* Workspaces are virtual desktop areas for organizing application windows.
* GNOME normally uses dynamic workspaces.
* Static workspaces allow users to configure a fixed workspace count.
* The Activities Overview provides visual workspace management.
* Keyboard shortcuts allow quick workspace navigation.
* Windows can be moved between workspaces using drag-and-drop or supported shortcuts.
* Multi-monitor workspace behavior can be configured through Mutter.
* Workspaces help reduce desktop clutter and improve multitasking.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Help](https://help.gnome.org/)
* [GNOME Shell](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
* [GNOME Settings](https://gitlab.gnome.org/GNOME/gsettings-desktop-schemas)
