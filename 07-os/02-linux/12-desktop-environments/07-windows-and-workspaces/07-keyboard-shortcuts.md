# Keyboard Shortcuts

Keyboard shortcuts are key combinations that allow users to perform desktop and application operations without navigating menus or clicking interface controls.

In Ubuntu GNOME, keyboard shortcuts help manage application windows, switch between workspaces, launch applications, control the desktop, and perform common system operations.

Learning these shortcuts can significantly improve productivity, especially when working with multiple applications.

# 🗁 Understanding Keyboard Shortcuts

A keyboard shortcut combines one or more keys to trigger an operation.

For example:

```text
Alt + Tab
```

Switches between open applications or windows.

Common modifier keys include:

| Key | Description |
|---|---|
| `Super` | Usually the Windows or Command-logo key |
| `Ctrl` | Control key |
| `Alt` | Alternate key |
| `Shift` | Shift key |
| `Tab` | Tab key |
| `Esc` | Escape key |
| `Enter` | Enter or Return key |

The `Super` key is particularly important in GNOME because it opens the Activities Overview.

# 🗁 Understand the Super Key

The Super key is commonly represented by the Windows logo key on PC keyboards.

In Ubuntu GNOME, pressing it normally opens the Activities Overview.

From there, you can:

* Search for applications.
* Find open windows.
* Switch between workspaces.
* Launch installed applications.
* Access desktop search.

The Super key is also used in many window-management shortcuts.

# 🗁 Window Management Shortcuts

These shortcuts help control application windows.

| Shortcut | Action |
|---|---|
| `Alt + Tab` | Switch between applications or windows |
| `Alt + Shift + Tab` | Switch in reverse order |
| `Super + Tab` | Commonly switch between applications |
| `Alt + F4` | Close the focused window |
| `Super + H` | Hide or minimize the focused window |
| `Super + Up` | Maximize the focused window |
| `Super + Down` | Restore or unmaximize the focused window |
| `Super + Left` | Tile the window to the left |
| `Super + Right` | Tile the window to the right |
| `Alt + F7` | Move the focused window using the keyboard |
| `Alt + F8` | Resize the focused window using the keyboard |

Some shortcuts depend on the GNOME version and desktop configuration.

# 🗁 Application Switching Shortcuts

GNOME provides application-switching shortcuts that make multitasking easier.

**Switch between applications**

Press:

```text
Alt + Tab
```

Hold `Alt` and press `Tab` repeatedly to cycle through available applications.

Release the keys to activate the selected application.

**Switch in reverse order**

Press:

```text
Alt + Shift + Tab
```

This moves through the application switcher in the opposite direction.

**Switch between windows of the same application**

On common GNOME configurations, use:

```text
Alt + `
```

The backtick key is normally located above the Tab key on many keyboard layouts.

This shortcut can cycle between windows belonging to the same application.

# 🗁 Workspace Navigation Shortcuts

Workspaces allow you to organize applications into separate desktop areas.

Common GNOME workspace shortcuts include:

| Shortcut | Action |
|---|---|
| `Super + Page Up` | Move to the workspace above |
| `Super + Page Down` | Move to the workspace below |
| `Ctrl + Alt + Up` | Switch to the workspace above in supported configurations |
| `Ctrl + Alt + Down` | Switch to the workspace below in supported configurations |
| `Super + Shift + Page Up` | Move the focused window to the workspace above |
| `Super + Shift + Page Down` | Move the focused window to the workspace below |

The available shortcuts can differ between GNOME versions and Ubuntu configurations.

You can also use the Activities Overview to navigate workspaces visually.

# 🗁 Application Launching Shortcuts

GNOME provides shortcuts for launching common applications and opening system interfaces.

| Shortcut | Action |
|---|---|
| `Super` | Open Activities Overview |
| `Super + A` | Open the application grid in common configurations |
| `Ctrl + Alt + T` | Open Terminal in standard Ubuntu configurations |
| `Super + L` | Lock the screen |
| `Super + D` | Show the desktop where supported |

Some shortcuts are Ubuntu-specific or may be changed by user configuration.

# 🗁 Screenshot Shortcuts

Ubuntu GNOME includes screenshot and screen-recording functionality.

Common shortcuts include:

| Shortcut | Action |
|---|---|
| `Print Screen` | Open the screenshot interface |
| `Shift + Print Screen` | Capture a selected screen region in configurations that support it |
| `Alt + Print Screen` | Capture the focused window in configurations that support it |
| `Ctrl + Alt + Shift + R` | Start or stop screen recording in supported GNOME configurations |

The screenshot interface and available keyboard combinations can vary by Ubuntu release.

Modern Ubuntu versions commonly provide an interactive screenshot interface through the Print Screen key.

# 🗁 System and Session Shortcuts

These shortcuts help manage the desktop session.

| Shortcut | Action |
|---|---|
| `Super + L` | Lock the screen |
| `Ctrl + Alt + Delete` | Display session or system options in configurations that support it |
| `Alt + F2` | Open the command-entry dialog in supported GNOME X11 sessions |
| `Esc` | Close menus or cancel certain operations |

The `Alt + F2` command dialog is not available in the same way under every Wayland configuration.

# 🗁 Customize Keyboard Shortcuts Using GNOME Settings

Ubuntu provides a graphical interface for managing keyboard shortcuts.

Follow these steps:

**STEP 1: OPEN SETTINGS**

Open the application grid and launch Settings.

**STEP 2: OPEN KEYBOARD SETTINGS**

Navigate to:

**Settings → Keyboard**

**STEP 3: VIEW SHORTCUTS**

Select:

**View and Customize Shortcuts**

**STEP 4: SELECT A SHORTCUT CATEGORY**

Available categories may include:

* Launchers.
* Navigation.
* Screenshots.
* Sound and Media.
* System.
* Windows.
* Accessibility.
* Custom Shortcuts.

**STEP 5: CHANGE A SHORTCUT**

1. Select the desired operation.
2. Follow the interface instructions to assign a new key combination.
3. Press the desired shortcut.
4. Save or confirm the change.

The exact interface depends on the Ubuntu and GNOME versions.

# 🗁 Create a Custom Keyboard Shortcut

You can create shortcuts for applications or shell commands.

For example, create a shortcut to open Visual Studio Code.

**STEP 1: OPEN KEYBOARD SETTINGS**

Navigate to:

**Settings → Keyboard → View and Customize Shortcuts**

**STEP 2: FIND CUSTOM SHORTCUTS**

Open the Custom Shortcuts section.

**STEP 3: ADD A SHORTCUT**

Select the option to add a new custom shortcut.

Enter the following information:

| Field | Value |
|---|---|
| Name | Visual Studio Code |
| Command | `code` |
| Shortcut | `Ctrl + Alt + V` |

**STEP 4: SAVE THE SHORTCUT**

Save the configuration and press the assigned key combination.

If the `code` command is not available in your terminal, use the executable's full path or configure the application launcher command.

# 🗁 Configure Custom Shortcuts Using GSettings

GNOME also stores custom shortcut configurations through GSettings.

Inspect the custom shortcut schema:

```bash
gsettings list-schemas | grep custom-keybinding
```

Inspect the custom keybindings directory:

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings
```

Custom keybindings are stored using paths such as:

```text
/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/
```

Each custom shortcut has properties such as:

* `name`
* `command`
* `binding`

For example, after configuring the shortcut path, you can inspect its properties:

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ name
```

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command
```

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ binding
```

For most users, the graphical shortcut editor is simpler and less error-prone.

# 🗁 Understand Keyboard Shortcut Conflicts

A keyboard shortcut conflict occurs when multiple applications or desktop components attempt to use the same key combination.

For example:

* GNOME assigns `Alt + Tab` to application switching.
* An application attempts to use the same combination for an internal operation.
* The desktop may intercept the shortcut before the application receives it.

To avoid conflicts:

1. Check existing system shortcuts.
2. Choose unused key combinations.
3. Avoid overriding essential desktop shortcuts.
4. Review application-specific keyboard settings.
5. Test custom shortcuts after assigning them.

# 🗁 Understand Keyboard Shortcuts in X11 and Wayland

Keyboard shortcut behavior can differ between X11 and Wayland.

**X11**

* Applications traditionally have broader access to global keyboard events.
* Some applications can register global shortcuts directly.
* Window-management behavior is handled through the X11 window manager.

**Wayland**

* The compositor manages keyboard input and global shortcuts.
* Applications have more restricted access to global keyboard events.
* Global shortcuts generally require compositor support or approved interfaces.
* Some X11-specific tools do not work under Wayland.

Check your current session:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible results:

```text
wayland
```

or:

```text
x11
```

# 🗁 Useful Keyboard Shortcuts for Developers

Developers frequently work with several applications simultaneously.

These shortcuts are particularly useful:

| Shortcut | Purpose |
|---|---|
| `Ctrl + C` | Copy selected content |
| `Ctrl + V` | Paste copied content |
| `Ctrl + X` | Cut selected content |
| `Ctrl + Z` | Undo |
| `Ctrl + Shift + Z` | Redo in applications that support it |
| `Ctrl + S` | Save |
| `Ctrl + F` | Find |
| `Ctrl + P` | Print or open the print dialog |
| `Ctrl + T` | Open a new tab in many applications |
| `Ctrl + W` | Close the current tab or document |
| `Ctrl + Shift + T` | Reopen a recently closed tab in supported applications |
| `Ctrl + Alt + T` | Open Terminal in standard Ubuntu configurations |

Application-specific shortcuts can differ.

# 🗁 Troubleshooting Keyboard Shortcut Problems

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Shortcut does not work | Incorrect or changed keybinding | Inspect Keyboard settings |
| Shortcut launches the wrong application | Conflicting custom shortcut | Review custom keybindings |
| `Alt + Tab` does not switch windows | Modified navigation shortcut | Check the Navigation category |
| `Super` key does not open Activities | Key remapping or desktop configuration | Inspect keyboard and GNOME settings |
| Custom shortcut does not launch an application | Invalid command | Test the command in Terminal |
| Screenshot shortcut behaves differently | Ubuntu or GNOME version differences | Check the screenshot interface |
| Shortcut works in X11 but not Wayland | Different global shortcut permissions | Use compositor-supported shortcuts |
| Shortcut is intercepted by an application | Keyboard shortcut conflict | Change one of the conflicting bindings |

# 🗁 Inspect Keyboard Shortcuts Using GSettings

List GNOME window-management shortcuts:

```bash
gsettings list-recursively org.gnome.desktop.wm.keybindings
```

List GNOME media-key shortcuts:

```bash
gsettings list-recursively org.gnome.settings-daemon.plugins.media-keys
```

Inspect the navigation shortcuts:

```bash
gsettings list-recursively org.gnome.desktop.wm.keybindings | grep -E 'switch|workspace'
```

Inspect custom shortcut configuration:

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings
```

These commands help identify configured shortcuts and diagnose conflicts.

# 🗁 Practical Lab

**Objective:** Practice GNOME keyboard shortcuts and create a custom application shortcut.

**STEP 1: OPEN MULTIPLE APPLICATIONS**

Open:

* A web browser.
* Terminal.
* A text editor.

**STEP 2: SWITCH BETWEEN APPLICATIONS**

Press:

```text
Alt + Tab
```

Cycle through the open applications.

**STEP 3: MAXIMIZE AND RESTORE A WINDOW**

Press:

```text
Super + Up
```

Then press:

```text
Super + Down
```

**STEP 4: TILE TWO APPLICATIONS**

Focus the browser and press:

```text
Super + Left
```

Focus the terminal and press:

```text
Super + Right
```

**STEP 5: OPEN TERMINAL USING A SHORTCUT**

Press:

```text
Ctrl + Alt + T
```

**STEP 6: OPEN KEYBOARD SETTINGS**

Navigate to:

**Settings → Keyboard → View and Customize Shortcuts**

Explore the available shortcut categories.

**STEP 7: CREATE A CUSTOM SHORTCUT**

Create a shortcut for an installed application.

For example:

```text
Name: Visual Studio Code
Command: code
Shortcut: Ctrl + Alt + V
```

Save and test it.

**STEP 8: INSPECT THE SESSION TYPE**

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Identify whether the current session uses Wayland or X11.

# 🗁 Knowledge Check

1. What is a keyboard shortcut?
2. What is the purpose of the Super key in GNOME?
3. Which shortcut switches between applications?
4. Which shortcut closes the focused window?
5. Which shortcuts tile windows to the left and right?
6. How can you open Terminal using a keyboard shortcut?
7. Where can you customize GNOME keyboard shortcuts?
8. What is a custom keyboard shortcut?
9. What causes keyboard shortcut conflicts?
10. How does global keyboard shortcut handling differ between X11 and Wayland?
11. Which GSettings schema contains GNOME window-management shortcuts?

# 🗁 Key Takeaways

* Keyboard shortcuts provide faster access to desktop and application operations.
* The Super key is central to GNOME navigation and window management.
* `Alt + Tab` switches between applications.
* `Super + Left` and `Super + Right` arrange windows side by side.
* GNOME Settings provides a graphical interface for managing shortcuts.
* Custom shortcuts can launch applications and execute commands.
* GSettings provides access to many GNOME keyboard shortcut configurations.
* Wayland and X11 differ in how applications access global keyboard events.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Help](https://help.gnome.org/)
* [GNOME Settings](https://gitlab.gnome.org/GNOME/gnome-control-center)
* [GNOME Settings Daemon](https://gitlab.gnome.org/GNOME/gnome-settings-daemon)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
