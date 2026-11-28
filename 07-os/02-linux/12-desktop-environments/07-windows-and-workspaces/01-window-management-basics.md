# Window Management Basics

Window management is a fundamental part of a graphical desktop environment. It determines how application windows are created, displayed, positioned, resized, minimized, maximized, and organized.

In Ubuntu GNOME, window management is handled primarily by GNOME Shell and its integrated window manager, Mutter.

Understanding window management helps you work efficiently with multiple applications, organize your workspace, and improve desktop productivity.

# 🗁 Understanding Application Windows

An application window is a graphical container that displays an application's interface and allows users to interact with its functionality.

Examples include:

* Terminal windows.
* Web browser windows.
* File manager windows.
* Text editor windows.
* Code editor windows.
* System Settings windows.

Each window generally contains a title bar, application content area, and window controls.

The exact appearance depends on the application toolkit, desktop environment, and window decoration configuration.

# 🗁 Understanding Window Management

Window management controls how application windows behave within the desktop environment.

Common window management operations include:

| Operation | Description |
|---|---|
| Open | Creates or displays an application window |
| Close | Terminates or closes a window |
| Minimize | Hides a window while keeping the application available |
| Maximize | Expands a window to occupy the available workspace |
| Unmaximize | Restores a maximized window to its previous size |
| Resize | Changes window dimensions |
| Move | Changes window position |
| Focus | Makes a window the active input target |
| Switch | Changes the active window |
| Tile | Arranges windows side by side |
| Snap | Aligns a window with a screen edge or predefined layout |

These operations help users organize their applications and manage screen space.

# 🗁 Understanding Mutter

Mutter is the window manager and compositor used by GNOME Shell.

It provides several important desktop functions:

* Window creation and management.
* Window positioning and resizing.
* Keyboard-driven window operations.
* Display composition.
* Animation and visual effects.
* Workspace management integration.
* Display output management.

Mutter combines window-management and compositing responsibilities.

A simplified relationship looks like this:

```mermaid
flowchart TD
    A[User Input] --> B[GNOME Shell]
    B --> C[Mutter]
    C --> D[Window Management]
    C --> E[Display Composition]
    D --> F[Application Windows]
    E --> G[Display Output]
```

# 🗁 Understand Window Focus

Window focus determines which application window receives keyboard input.

For example:

1. Open a web browser.
2. Open a terminal.
3. Click inside the terminal.
4. The terminal becomes the focused window.
5. Keyboard input is sent to the terminal.

Only one ordinary application window generally has keyboard focus at a time.

GNOME supports different ways to change focus, including:

* Clicking a window.
* Using keyboard shortcuts.
* Selecting a window from the Activities overview.
* Switching between applications.
* Using the application switcher.

# 🗁 Switch Between Application Windows

GNOME provides keyboard shortcuts for switching between open windows.

Common shortcuts include:

| Shortcut | Action |
|---|---|
| `Alt + Tab` | Switch between applications |
| `Alt + Shift + Tab` | Switch applications in reverse order |
| `Super + Tab` | Commonly switches applications in GNOME |
| `Alt + Esc` | Cycle through windows |
| `Super` | Open the Activities overview |

The `Super` key is usually the Windows logo key on a standard PC keyboard.

Keyboard shortcuts may vary depending on Ubuntu release, keyboard layout, and custom settings.

# 🗁 Open and Close Application Windows

You can open an application from several locations:

* Application grid.
* Activities search.
* Ubuntu Dock.
* Terminal.
* Keyboard shortcuts.

For example, open the terminal:

```bash
gnome-terminal
```

Open the file manager:

```bash
nautilus
```

Open the text editor if installed:

```bash
gedit
```

The available application commands depend on installed packages and desktop configuration.

Close the focused window using:

```text
Alt + F4
```

You can also close an application using its window close button.

Closing a window does not always terminate the application process. Some applications continue running in the background.

# 🗁 Minimize Application Windows

Minimizing a window hides it from the current desktop view while keeping the application available.

To minimize a window:

1. Use the minimize button when available.
2. Use the application's supported keyboard shortcut.
3. Use the window menu or desktop extension controls.

GNOME does not always display minimize buttons by default.

You can configure window button visibility through GNOME Tweaks or supported desktop settings.

Minimizing a window does not normally terminate the application.

# 🗁 Maximize and Restore Windows

Maximizing a window expands it to occupy the available workspace area.

To maximize a window:

* Double-click its title bar.
* Use the window menu.
* Use a supported keyboard shortcut.
* Drag the window to the top edge when edge snapping is enabled.

To restore a maximized window:

* Double-click the title bar again.
* Use the restore control.
* Use the corresponding keyboard shortcut.

Maximizing a window is useful when working with applications that need more screen space, such as code editors, spreadsheets, and web browsers.

# 🗁 Move Application Windows

You can move application windows using the mouse or keyboard.

Using the mouse:

1. Place the pointer over the window title bar.
2. Hold the primary mouse button.
3. Drag the window to the desired location.
4. Release the mouse button.

GNOME also supports moving windows using a keyboard modifier.

A common shortcut is:

```text
Alt + F7
```

After activating the move operation, use the arrow keys or mouse to reposition the window, then confirm the new position.

The exact behavior may depend on the active GNOME configuration.

# 🗁 Resize Application Windows

Resizing changes the width and height of an application window.

Using the mouse:

1. Move the pointer to a window edge or corner.
2. Wait for the resize cursor.
3. Hold the primary mouse button.
4. Drag the edge or corner.
5. Release the button.

A common keyboard shortcut for entering resize mode is:

```text
Alt + F8
```

Use the keyboard or mouse to adjust the window dimensions, then confirm the new size.

Some applications have minimum or maximum dimensions that restrict resizing.

# 🗁 Understand Window Stacking

Window stacking determines which windows appear in front of or behind other windows.

For example:

* A browser may appear in front of a terminal.
* A terminal may appear behind a code editor.
* A dialog may appear above its parent application.

Common stacking concepts include:

| Concept | Description |
|---|---|
| Raise | Bring a window to the front |
| Lower | Move a window behind other windows |
| Always on Top | Keep a window above ordinary windows |
| Modal Dialog | Require interaction with a dialog before returning to its parent |
| Transient Window | A secondary window associated with another window |

Window stacking helps users manage overlapping applications.

# 🗁 Understand Window Types

Linux graphical environments support different window types.

Common examples include:

| Window type | Purpose |
|---|---|
| Normal | Standard application window |
| Dialog | Displays a message or requests input |
| Utility | Provides auxiliary application functionality |
| Menu | Displays application or contextual menu options |
| Tooltip | Displays contextual information |
| Notification | Displays a temporary message |
| Splash | Displays application startup information |

Applications and window managers use window metadata to determine how windows should behave.

# 🗁 Inspect Window Information

GNOME uses Mutter to manage windows, but you can inspect some window information through desktop utilities.

On an X11 session, install `wmctrl`:

```bash
sudo apt update
sudo apt install wmctrl
```

List available windows:

```bash
wmctrl -l
```

Display additional window information:

```bash
wmctrl -lp
```

Display the active window:

```bash
xdotool getactivewindow
```

Install `xdotool` if required:

```bash
sudo apt install xdotool
```

These X11-oriented tools have limited or unavailable functionality under Wayland because Wayland does not expose unrestricted access to other applications' windows.

For Wayland-compatible inspection, use GNOME's graphical interfaces and supported desktop APIs.

# 🗁 Understand X11 and Wayland Window Management

Window management differs between X11 and Wayland.

| Feature | X11 | Wayland |
|---|---|---|
| Window management | Managed by an X11 window manager | Managed by a Wayland compositor |
| GNOME implementation | Mutter with X11 support | Mutter as Wayland compositor |
| Window inspection tools | Many traditional X11 tools available | Access is more restricted |
| Application isolation | Traditional X11 model | Stronger client isolation |
| Screen capture | Traditional X11 capture mechanisms | Usually requires supported portal or compositor interfaces |
| Input simulation | Tools such as `xdotool` are commonly used | Generally restricted without supported interfaces |

Check the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible results include:

```text
x11
```

or:

```text
wayland
```

This distinction is important when troubleshooting window management tools.

# 🗁 Window Management and Workspaces

GNOME workspaces provide separate virtual desktop areas for organizing application windows.

For example:

* Workspace 1: Development tools.
* Workspace 2: Browser and research.
* Workspace 3: Communication applications.
* Workspace 4: Documentation and office applications.

You can move between workspaces using GNOME keyboard shortcuts or the Activities overview.

Workspaces help reduce desktop clutter and make multitasking easier.

Workspace management is covered in detail in the dedicated workspace section of this curriculum.

# 🗁 Troubleshooting Window Management

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Window does not respond | Application is frozen | Inspect the application process |
| Window cannot be resized | Application enforces fixed dimensions | Check application settings |
| Minimize button is missing | GNOME default window button configuration | Configure title bar buttons |
| Window opens outside the visible screen | Previous display geometry was retained | Use the window move shortcut |
| Keyboard shortcuts do not work | Shortcut conflict or changed configuration | Inspect keyboard settings |
| Window switching behaves differently | Custom keyboard shortcuts or extension | Review GNOME settings |
| `wmctrl` cannot inspect windows | Wayland session restrictions | Use supported GNOME interfaces |
| Window decorations are inconsistent | Different application toolkits or themes | Inspect application-specific appearance |

Inspect running applications:

```bash
ps aux
```

Inspect GNOME Shell logs:

```bash
journalctl --user -b | grep -i gnome-shell
```

Inspect the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

# 🗁 Practical Lab

**Objective:** Practice basic window management operations in Ubuntu GNOME.

**STEP 1: OPEN MULTIPLE APPLICATIONS**

Open a terminal:

```bash
gnome-terminal
```

Open the file manager:

```bash
nautilus
```

Open a web browser from the application grid.

**STEP 2: SWITCH BETWEEN WINDOWS**

Use:

```text
Alt + Tab
```

Switch between the open applications.

**STEP 3: MAXIMIZE AND RESTORE**

Maximize a window by double-clicking its title bar.

Double-click again to restore its previous size.

**STEP 4: MOVE A WINDOW**

Use:

```text
Alt + F7
```

Move the selected window to another screen position.

**STEP 5: RESIZE A WINDOW**

Use:

```text
Alt + F8
```

Resize the selected window.

**STEP 6: CLOSE A WINDOW**

Use:

```text
Alt + F4
```

Close the focused application window.

**STEP 7: IDENTIFY THE WINDOW MANAGER**

Run:

```bash
gnome-shell --version
```

Inspect the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Understand how GNOME Shell and Mutter work together to manage application windows.

# 🗁 Knowledge Check

1. What is window management?
2. Which component manages windows in GNOME?
3. What is the difference between minimizing and closing a window?
4. What does window focus mean?
5. Which keyboard shortcut switches between applications?
6. How can you maximize and restore a window?
7. What is window stacking?
8. What is the difference between a normal window and a modal dialog?
9. Why do some X11 window-management tools have limited functionality on Wayland?
10. How do workspaces improve multitasking?

# 🗁 Key Takeaways

* Window management controls the behavior and arrangement of application windows.
* GNOME uses Mutter for window management and display composition.
* Windows can be moved, resized, minimized, maximized, restored, and closed.
* Window focus determines which application receives keyboard input.
* Keyboard shortcuts provide efficient window-management operations.
* Window stacking controls the front-to-back order of windows.
* X11 and Wayland have different window-management architectures and security models.
* Workspaces help organize application windows and reduce desktop clutter.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [Mutter Repository](https://gitlab.gnome.org/GNOME/mutter)
* [GNOME Shell Repository](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Wayland Documentation](https://wayland.freedesktop.org/)
* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
