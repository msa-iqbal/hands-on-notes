# Minimize, Maximize, and Close Buttons

Minimize, maximize, and close buttons are standard window-management controls used to manage application windows in a graphical desktop environment.

In Ubuntu GNOME, these controls allow users to hide windows, expand them to use available screen space, restore their previous dimensions, and close applications.

Understanding how these buttons work helps you manage desktop windows efficiently and customize the GNOME desktop experience.

# 🗁 Understanding Minimize

The minimize button hides an application window from the current desktop view without normally terminating the application.

When a window is minimized:

* The window disappears from the visible workspace.
* The application usually continues running.
* Background operations can continue.
* The application can be restored from the Ubuntu Dock or application switcher.

For example, minimizing a browser does not normally stop downloads or close its tabs.

**Minimize using the title bar**

If the application displays a minimize button:

1. Open the application.
2. Locate the minimize button in its title bar.
3. Click the button.
4. The window disappears from the current desktop view.

**Minimize using a keyboard shortcut**

GNOME commonly supports:

```text
Super + H
```

This hides or minimizes the focused application window, depending on the application and desktop configuration.

**Minimize using the window menu**

Some applications expose a window menu through the title bar or application menu. Select the Minimize option when available.

# 🗁 Understanding Maximize

The maximize button expands an application window to occupy the available screen area.

A maximized window normally uses the available workspace while respecting desktop panels and reserved screen areas.

To maximize a window:

1. Open an application.
2. Click the maximize button in the title bar.
3. The window expands to the available workspace area.

You can also double-click the title bar when its configured action is `toggle-maximize`.

Configure this behavior:

```bash
gsettings set org.gnome.desktop.wm.preferences action-double-click-titlebar 'toggle-maximize'
```

# 🗁 Understanding Restore

Restore returns a maximized window to its previous window size and position.

When a window is maximized, its maximize button commonly changes into a restore button.

Clicking it restores the previous dimensions.

You can also double-click the title bar to toggle between maximized and restored states.

# 🗁 Understanding Close

The close button closes the current application window.

Its behavior depends on the application:

* An application with one window may terminate when its window closes.
* An application with multiple windows may remain running after one window closes.
* Some applications continue running in the background.
* Applications may ask you to save unsaved changes before closing.

For example, closing a text editor containing unsaved changes may display a confirmation dialog.

**Close using the title bar**

Click the close button, usually represented by an `X`.

**Close using a keyboard shortcut**

The common GNOME shortcut is:

```text
Alt + F4
```

It closes the currently focused window.

**Close using the application menu**

Some applications provide a Quit or Close option in their application menu.

# 🗁 Keyboard Shortcuts for Window Controls

GNOME provides keyboard shortcuts for managing application windows.

| Shortcut | Action |
|---|---|
| `Alt + F4` | Close the focused window |
| `Super + H` | Hide or minimize the focused window |
| `Super + Up` | Maximize the focused window |
| `Super + Down` | Restore or unmaximize the focused window |
| `Alt + F10` | Toggle maximization in common GNOME configurations |
| `Alt + F5` | Unmaximize the focused window in common GNOME configurations |
| `Super + Left` | Tile the window to the left |
| `Super + Right` | Tile the window to the right |

Shortcut behavior can vary by Ubuntu release, GNOME version, keyboard configuration, and application.

You can inspect and customize shortcuts through:

**Settings → Keyboard → View and Customize Shortcuts → Windows**

# 🗁 Configure Minimize and Maximize Buttons

GNOME does not necessarily display minimize and maximize buttons by default.

You can enable them using GNOME Tweaks.

Install GNOME Tweaks:

```bash
sudo apt update
sudo apt install gnome-tweaks
```

Launch it:

```bash
gnome-tweaks
```

Navigate to:

**Windows → Titlebar Buttons**

Enable:

* Minimize
* Maximize

The exact options depend on the installed GNOME Tweaks version.

# 🗁 Configure Buttons Using GSettings

You can configure the title bar button layout directly through GSettings.

Inspect the current configuration:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Enable minimize, maximize, and close buttons on the right:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

Place all three buttons on the left:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

Display only the close button:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close'
```

Restore the default configuration:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

These settings primarily affect window-manager-provided decorations. Applications using their own client-side decorations may not follow the configured layout.

# 🗁 Configure Double-Click to Maximize or Restore

Double-clicking a traditional title bar can toggle a window between maximized and restored states.

Set the action:

```bash
gsettings set org.gnome.desktop.wm.preferences action-double-click-titlebar 'toggle-maximize'
```

Check the current value:

```bash
gsettings get org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.wm.preferences action-double-click-titlebar
```

# 🗁 Understand Minimize, Maximize, and Close Behavior

These three controls perform different operations.

| Operation | Window visibility | Application process |
|---|---|---|
| Minimize | Hidden from the current desktop view | Normally continues running |
| Maximize | Expanded to available workspace area | Continues running |
| Restore | Returns to previous size and position | Continues running |
| Close | Window is closed | May continue or terminate, depending on the application |

Minimizing and closing are not equivalent.

A minimized application is still available for restoration. A closed application window must generally be reopened if you want to use it again.

# 🗁 Restore Minimized Windows

You can restore a minimized application through several methods.

**Method 1: Ubuntu Dock**

1. Locate the application's icon in the Dock.
2. Click its icon.
3. The application window should become visible again.

**Method 2: Application Switcher**

Press:

```text
Alt + Tab
```

Select the application you want to activate.

**Method 3: Activities Overview**

1. Press the `Super` key.
2. Locate the application window.
3. Select it to restore or activate it.

# 🗁 Understand Application Closing and Background Processes

Closing a window does not always terminate the corresponding application process.

Some applications continue running because they support:

* Background synchronization.
* System tray integration.
* Notifications.
* File transfers.
* Background services.
* Multiple application windows.

You can inspect running processes using:

```bash
ps aux
```

Search for a particular application:

```bash
ps aux | grep -i firefox
```

For a more interactive process viewer:

```bash
gnome-system-monitor
```

Install it if necessary:

```bash
sudo apt install gnome-system-monitor
```

Use the process viewer to inspect application processes and their resource consumption.

Avoid assuming that a visible window's disappearance means its process has terminated.

# 🗁 Troubleshooting Window Control Problems

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Minimize button is missing | Default GNOME button layout | Enable it through GNOME Tweaks or GSettings |
| Maximize button is missing | Custom title bar configuration | Add `maximize` to `button-layout` |
| Close button is missing | Custom button layout or application design | Inspect GNOME and application settings |
| Double-click does not maximize | Different title bar action | Configure `action-double-click-titlebar` |
| Minimize shortcut does not work | Shortcut configuration differs | Check Keyboard settings |
| Application remains running after closing | Background application behavior | Inspect its preferences and running processes |
| Minimized window cannot be found | Application is on another workspace | Check the Activities Overview and workspaces |
| Buttons differ between applications | Client-side and server-side decorations | Check the application's decoration implementation |

Inspect the button layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Inspect title bar actions:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences | grep titlebar
```

Inspect available GNOME window shortcuts:

```bash
gsettings list-recursively org.gnome.desktop.wm.keybindings
```

# 🗁 Practical Lab

**Objective:** Practice minimizing, maximizing, restoring, and closing application windows in Ubuntu GNOME.

**STEP 1: OPEN MULTIPLE APPLICATIONS**

Open a web browser, file manager, and text editor.

**STEP 2: MINIMIZE A WINDOW**

Use the title bar minimize button if available, or press:

```text
Super + H
```

Observe the application's behavior.

**STEP 3: RESTORE THE WINDOW**

Click its icon in the Ubuntu Dock or locate it through the Activities Overview.

**STEP 4: MAXIMIZE THE WINDOW**

Click the maximize button or press:

```text
Super + Up
```

**STEP 5: RESTORE THE PREVIOUS SIZE**

Double-click the title bar or use:

```text
Super + Down
```

**STEP 6: CONFIGURE TITLE BAR BUTTONS**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

Inspect the title bar of a window using traditional window-manager decorations.

**STEP 7: TEST THE CLOSE SHORTCUT**

Press:

```text
Alt + F4
```

Observe how the focused application responds.

**STEP 8: RESTORE THE DEFAULT BUTTON LAYOUT**

Run:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

# 🗁 Knowledge Check

1. What happens when an application window is minimized?
2. Does minimizing an application normally terminate its process?
3. What is the difference between maximizing and restoring a window?
4. Which keyboard shortcut closes the focused window?
5. Which keyboard shortcut commonly maximizes a window in GNOME?
6. Which GSettings key controls the title bar button layout?
7. How can you enable minimize and maximize buttons?
8. Why might an application continue running after its window is closed?
9. How can you restore a minimized application?
10. Why might window controls behave differently between applications?

# 🗁 Key Takeaways

* Minimize hides a window without normally terminating its application.
* Maximize expands a window to use the available workspace area.
* Restore returns a maximized window to its previous size and position.
* Close closes the current application window and may or may not terminate the application process.
* GNOME supports keyboard shortcuts for common window-management operations.
* GNOME Tweaks and GSettings can customize supported title bar buttons.
* Application-specific background behavior determines whether an application continues running after its window closes.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Help](https://help.gnome.org/)
* [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [Mutter](https://gitlab.gnome.org/GNOME/mutter)
