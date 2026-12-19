# Window Focus and Placement

Window focus and placement are fundamental concepts in graphical desktop environments.

Window focus determines which application window currently receives keyboard and mouse input. Window placement determines where application windows appear on the desktop and how they are positioned relative to other windows.

In Ubuntu GNOME, Mutter manages window focus, stacking order, placement, and interactions between application windows.

Understanding these concepts helps you manage multiple applications efficiently and customize your desktop workflow.

# 🗁 Understanding Window Focus

Window focus identifies the currently active application window.

The focused window normally receives:

* Keyboard input.
* Keyboard shortcuts.
* Text input.
* Window-management commands.
* Application-specific keyboard interactions.

For example, if a browser and text editor are open, clicking inside the text editor usually gives it focus.

Subsequent keyboard input is directed to the text editor.

A focused window may have a visually highlighted title bar or other indication, depending on the desktop theme.

# 🗁 Understanding Focused and Unfocused Windows

Desktop environments distinguish between focused and unfocused windows.

| Window state | Description |
|---|---|
| Focused | Currently receives keyboard input |
| Unfocused | Visible but does not currently receive normal keyboard input |
| Minimized | Hidden from the current desktop view |
| Maximized | Expanded to use the available workspace |
| Active | Usually refers to the window currently receiving user interaction |

A window can remain visible without being focused.

Likewise, a minimized application can continue running without having a visible window.

# 🗁 Activate a Window Using the Mouse

The most common way to focus a window is to click it.

Procedure:

1. Open multiple applications.
2. Click inside the first application.
3. Type some text or use a keyboard shortcut.
4. Click the second application.
5. Observe how keyboard input is directed to the newly focused window.

Depending on GNOME configuration, clicking a window's title bar may activate it without performing an action on its content.

# 🗁 Switch Between Windows Using Keyboard Shortcuts

GNOME provides several shortcuts for changing window focus.

| Shortcut | Action |
|---|---|
| `Alt + Tab` | Switch between applications or windows |
| `Alt + Shift + Tab` | Switch in reverse order |
| `Super + Tab` | Commonly switches applications |
| `Super + `` ` | Switch between windows of the same application on supported keyboard layouts |
| `Alt + Esc` | Cycle through windows |

Shortcut behavior can vary depending on the GNOME version, keyboard layout, and configured keybindings.

You can inspect and customize shortcuts through:

**Settings → Keyboard → View and Customize Shortcuts → Windows**

# 🗁 Understand Focus-Follows-Mouse

Focus-follows-mouse is a window-management behavior in which moving the pointer over a window gives it focus.

Depending on the implementation, the user may not need to click the window first.

This behavior is commonly associated with tiling window managers and some traditional desktop environments.

GNOME's normal interaction model generally uses click-to-focus.

You can inspect the available focus mode:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

Common values include:

| Value | Behavior |
|---|---|
| `click` | Focus changes when the user clicks a window |
| `sloppy` | Focus follows the pointer, usually when it enters a window |
| `mouse` | Focus follows the pointer more directly |

Set click-to-focus:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-mode 'click'
```

Set sloppy focus:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-mode 'sloppy'
```

Set mouse focus:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-mode 'mouse'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.wm.preferences focus-mode
```

Availability and behavior depend on the GNOME and Mutter versions.

# 🗁 Understand Focus Stealing

Focus stealing occurs when an application unexpectedly takes keyboard focus away from the application currently being used.

For example:

1. You are typing in a text editor.
2. Another application opens a notification or dialog.
3. The new window becomes focused unexpectedly.
4. Your next keyboard input goes to the wrong application.

This can interrupt work and create usability problems.

GNOME provides focus-stealing prevention through window-management policies.

Inspect the focus-stealing prevention setting:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-new-windows
```

Common values include:

| Value | Behavior |
|---|---|
| `smart` | Uses focus-stealing prevention policies |
| `strict` | Applies stricter rules to newly opened windows |

Configure smart focus handling:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-new-windows 'smart'
```

Configure strict focus handling:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-new-windows 'strict'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.wm.preferences focus-new-windows
```

The exact behavior depends on the application, window activation request, and GNOME version.

# 🗁 Understanding Window Placement

Window placement determines where an application window appears on the desktop.

Common placement behaviors include:

* Centering new windows.
* Remembering the previous window position.
* Opening windows near the pointer.
* Opening windows on a specific monitor.
* Opening windows on a particular workspace.
* Restoring previous window dimensions.

Applications may manage their own window positions, while Mutter handles window placement and constraints.

# 🗁 Understand Centered Window Placement

Some desktop environments support opening new application windows near the center of the screen.

GNOME provides a setting for centering new windows.

Enable centered placement:

```bash
gsettings set org.gnome.mutter center-new-windows true
```

Check the current value:

```bash
gsettings get org.gnome.mutter center-new-windows
```

Disable centered placement:

```bash
gsettings set org.gnome.mutter center-new-windows false
```

Restore the default:

```bash
gsettings reset org.gnome.mutter center-new-windows
```

This setting influences eligible new windows. Applications may still control their own initial positions.

# 🗁 Understand Window Stacking Order

Window stacking order determines which window appears in front of another.

For example:

```text
┌──────────────────────────────────────┐
│          Window A                    │
│                                      │
│    ┌─────────────────────────────┐   │
│    │        Window B             │   │
│    │                             │   │
│    └─────────────────────────────┘   │
│                                      │
└──────────────────────────────────────┘
```

Window B appears above Window A.

Common stacking operations include:

| Operation | Description |
|---|---|
| Raise | Bring a window toward the front |
| Lower | Move a window behind other windows |
| Always on Top | Keep a window above normal windows |
| Activate | Give a window keyboard focus |
| Minimize | Remove a window from the visible desktop view |

Some operations are available through the window menu or keyboard shortcuts.

# 🗁 Understand Always on Top

Always on Top keeps a selected window above other normal windows.

This is useful for:

* Calculator windows.
* Reference documents.
* Monitoring dashboards.
* Video playback windows.
* Small utility applications.

Some GNOME applications expose this option through the window menu.

You can also inspect the available window-management actions provided by individual applications.

Always on Top is different from keyboard focus: a window can remain visually above others without receiving keyboard input.

# 🗁 Move a Window Using the Keyboard

GNOME supports keyboard-based window movement.

A common method is:

1. Focus the desired window.
2. Press `Alt + F7`.
3. Move the window using the arrow keys.
4. Press `Enter` to finish.

Shortcut availability can vary by GNOME version and keyboard configuration.

You can also use the mouse to move a window by dragging its title bar.

# 🗁 Move a Window Using the Mouse

To move a traditional decorated window:

1. Position the pointer over its title bar.
2. Hold the primary mouse button.
3. Drag the window to the desired location.
4. Release the button.

GNOME also supports moving a window using a keyboard modifier and mouse drag.

The commonly used combination is:

```text
Super + Left Mouse Button + Drag
```

This allows moving a window even when its title bar is difficult to reach.

The modifier can be customized in GNOME settings on supported versions.

# 🗁 Understand Window Placement Across Multiple Monitors

When multiple monitors are connected, window placement becomes more complex.

A window can appear on:

* The primary monitor.
* A secondary monitor.
* The monitor where it was previously located.
* The monitor containing the pointer or active workspace, depending on the application and desktop behavior.

You can configure monitor arrangements through:

**Settings → Displays**

Common display operations include:

* Set the primary display.
* Change monitor arrangement.
* Adjust display resolution.
* Configure scaling.
* Select display orientation.

Window placement can also depend on whether a monitor was disconnected or its resolution changed.

# 🗁 Inspect Window and Focus Settings

You can inspect the relevant GNOME window-management settings using GSettings.

Check the focus mode:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

Check new-window focus behavior:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-new-windows
```

Check centered window placement:

```bash
gsettings get org.gnome.mutter center-new-windows
```

List available window preference keys:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

List Mutter settings:

```bash
gsettings list-keys org.gnome.mutter
```

# 🗁 Troubleshooting Window Focus and Placement

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Wrong application receives keyboard input | Another window has focus | Activate the intended window |
| Window focus changes unexpectedly | Focus-stealing behavior | Inspect `focus-new-windows` |
| Pointer movement changes focus | Focus mode is configured to follow the mouse | Set `focus-mode` to `click` |
| New windows appear in unexpected positions | Application-controlled placement | Check application preferences |
| New windows do not appear centered | Centered placement is disabled | Enable `center-new-windows` |
| Window opens on another monitor | Previous position or application placement behavior | Inspect display arrangement and application behavior |
| Keyboard window switching does not work | Shortcut configuration differs | Inspect GNOME keyboard shortcuts |
| Window is hidden behind another window | Stacking order | Activate or raise the desired window |

# 🗁 Practical Lab

**Objective:** Experiment with window focus, placement, and stacking behavior in Ubuntu GNOME.

**STEP 1: OPEN MULTIPLE APPLICATIONS**

Open a browser, terminal, and text editor.

Arrange them so that some windows overlap.

**STEP 2: TEST CLICK-TO-FOCUS**

Click each application and observe which window receives keyboard input.

**STEP 3: TEST KEYBOARD WINDOW SWITCHING**

Press:

```text
Alt + Tab
```

Switch between the open applications.

**STEP 4: CHECK THE FOCUS MODE**

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences focus-mode
```

Configure click-to-focus:

```bash
gsettings set org.gnome.desktop.wm.preferences focus-mode 'click'
```

**STEP 5: TEST CENTERED WINDOW PLACEMENT**

Enable centered placement:

```bash
gsettings set org.gnome.mutter center-new-windows true
```

Open another application window and observe its initial position.

**STEP 6: TEST KEYBOARD WINDOW MOVEMENT**

Focus a window and press:

```text
Alt + F7
```

Use the arrow keys to move it, then press `Enter`.

**STEP 7: RESTORE DEFAULT SETTINGS**

Run:

```bash
gsettings reset org.gnome.desktop.wm.preferences focus-mode
gsettings reset org.gnome.desktop.wm.preferences focus-new-windows
gsettings reset org.gnome.mutter center-new-windows
```

# 🗁 Knowledge Check

1. What is window focus?
2. Which application receives keyboard input when multiple windows are open?
3. What is the difference between click-to-focus and focus-follows-mouse?
4. What is focus stealing?
5. Which GSettings key controls the focus mode?
6. What does `focus-new-windows` control?
7. Which Mutter setting controls centered placement of new windows?
8. What is window stacking order?
9. How does Always on Top differ from window focus?
10. How can you move a window using the keyboard?
11. How does multiple-monitor configuration influence window placement?

# 🗁 Key Takeaways

* Window focus determines which application receives keyboard input.
* GNOME supports click-to-focus and configurable focus modes.
* Focus stealing occurs when an application unexpectedly takes keyboard focus.
* Window placement determines where application windows appear.
* Mutter manages window placement and stacking in GNOME.
* The `center-new-windows` setting controls centered placement for eligible new windows.
* Keyboard shortcuts and mouse operations provide different ways to move and activate windows.
* Multiple monitors introduce additional window-placement considerations.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
* [GNOME Settings](https://gitlab.gnome.org/GNOME/gsettings-desktop-schemas)
* [GNOME Help](https://help.gnome.org/)
