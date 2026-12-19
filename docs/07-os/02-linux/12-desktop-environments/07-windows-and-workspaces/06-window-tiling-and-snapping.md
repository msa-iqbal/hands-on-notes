# Window Tiling and Snapping

Window tiling and snapping are window-management techniques that help organize multiple application windows on the desktop.

Instead of manually resizing and positioning every window, you can arrange windows into predefined screen regions.

In Ubuntu GNOME, window tiling allows you to organize applications side by side, use available screen space efficiently, and improve multitasking.

# 🗁 Understanding Window Tiling

Window tiling is the process of arranging application windows into specific screen regions.

For example, you can place two applications side by side:

```text
┌──────────────────────────┬──────────────────────────┐
│                          │                          │
│       Browser            │       Terminal           │
│                          │                          │
│                          │                          │
│                          │                          │
└──────────────────────────┴──────────────────────────┘
```

You can also arrange four windows in a grid:

```text
┌──────────────────────┬──────────────────────┐
│                      │                      │
│      Window A        │      Window B        │
│                      │                      │
├──────────────────────┼──────────────────────┤
│                      │                      │
│      Window C        │      Window D        │
│                      │                      │
└──────────────────────┴──────────────────────┘
```

Tiling is particularly useful when working with:

* Code editors and terminals.
* Browsers and documentation.
* Database clients and query editors.
* Monitoring dashboards.
* Multiple development tools.

# 🗁 Understanding Window Snapping

Window snapping automatically positions or resizes a window when you drag it toward a screen edge or predefined region.

For example:

1. Open an application.
2. Drag its title bar toward the left edge of the screen.
3. The window may snap into the left half of the display.
4. Select another application for the remaining space.

Snapping reduces the effort required to arrange windows manually.

# 🗁 Understand Tiling and Snapping Differences

Although these terms are related, they describe different operations.

| Feature | Window Tiling | Window Snapping |
|---|---|---|
| Purpose | Organizes windows into screen regions | Automatically positions windows |
| Operation | Can use keyboard shortcuts or drag operations | Commonly triggered by dragging |
| Layout | Half-screen, quarter-screen, or custom regions | Depends on supported snap regions |
| Automation | May be automatic or manual | Usually triggered by pointer movement |
| Example | Arrange four windows in a grid | Drag a window to the screen edge |

Snapping is one way to perform window tiling.

# 🗁 Use GNOME Keyboard Shortcuts for Tiling

GNOME provides keyboard shortcuts for positioning windows.

Common shortcuts include:

| Shortcut | Action |
|---|---|
| `Super + Left` | Tile the window to the left |
| `Super + Right` | Tile the window to the right |
| `Super + Up` | Maximize the window |
| `Super + Down` | Restore or unmaximize the window |

The exact behavior can vary by Ubuntu release and GNOME configuration.

**Example: Arrange two applications side by side**

1. Open a browser.
2. Press `Super + Left`.
3. Open a terminal.
4. Press `Super + Right`.

The browser and terminal should occupy opposite halves of the screen.

# 🗁 Tile Windows Using the Mouse

You can also arrange windows by dragging them.

**Tile to the left**

1. Move the pointer over the window title bar.
2. Hold the primary mouse button.
3. Drag the window toward the left edge.
4. Release the mouse button when the tiling preview appears.

**Tile to the right**

1. Drag the window toward the right edge.
2. Wait for the preview.
3. Release the mouse button.

The exact snap regions and visual feedback depend on the installed GNOME version and enabled extensions.

# 🗁 Understand GNOME Tiling Capabilities

GNOME's built-in window management provides basic tiling and maximization operations.

Depending on the GNOME version, Ubuntu configuration, and installed extensions, additional features may include:

* Half-screen tiling.
* Quarter-screen layouts.
* Edge snapping.
* Custom window regions.
* Advanced tiling layouts.
* Automatic window arrangement.

Basic left and right tiling is sufficient for many everyday multitasking workflows.

For more advanced layouts, GNOME extensions can provide additional functionality.

# 🗁 Use GNOME Extensions for Advanced Tiling

GNOME extensions can expand the default window-management capabilities.

Popular options include:

**Tiling Assistant**

Tiling Assistant extends GNOME's built-in tiling behavior.

Features can include:

* More flexible window snapping.
* Quarter-screen layouts.
* Improved window placement.
* Additional keyboard shortcuts.
* Configurable tiling behavior.

Project:

<https://github.com/Leleat/Tiling-Assistant>

**Forge**

Forge provides advanced tiling window management for GNOME.

Features can include:

* Automatic tiling.
* Keyboard-driven window management.
* Custom layouts.
* Dynamic window arrangements.

Project:

<https://github.com/forge-ext/forge>

Extension compatibility depends on the installed GNOME Shell version.

# 🗁 Install Tiling Extensions

You can install GNOME extensions through Extension Manager.

Install Extension Manager if it is available for your Ubuntu release:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Launch it:

```bash
gnome-extensions-app
```

Alternatively, search for **Extension Manager** in the application grid.

To install an extension:

1. Open Extension Manager.
2. Select the Browse section.
3. Search for Tiling Assistant or Forge.
4. Select the desired extension.
5. Install it.
6. Open its settings if customization is required.

You can also use the GNOME Extensions website:

<https://extensions.gnome.org/>

Always check the extension's supported GNOME Shell versions before installing it.

# 🗁 Manage GNOME Extensions from the Terminal

List installed extensions:

```bash
gnome-extensions list
```

Search for a tiling extension:

```bash
gnome-extensions list | grep -iE 'tiling|forge'
```

Enable an installed extension using its UUID:

```bash
gnome-extensions enable EXTENSION_UUID
```

Disable an extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Check its information:

```bash
gnome-extensions info EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual identifier returned by the extension list.

# 🗁 Understand Window Tiling on Different Displays

Tiling behavior depends on the available screen area.

On a single monitor, windows are generally arranged within that display's workspace.

With multiple monitors, tiling may operate independently on each display.

For example:

* Browser on the primary monitor.
* Code editor on the secondary monitor.
* Terminal tiled beside the editor.
* Documentation displayed on another workspace.

You can configure display arrangements through:

**Settings → Displays**

The available screen area, resolution, scaling, and monitor arrangement influence window placement.

# 🗁 Understand Tiling Limitations

Not every application is suitable for every tile size.

Some applications enforce minimum window dimensions.

For example:

* A database administration tool may require a wide window.
* A mobile-oriented application may not adapt well to narrow layouts.
* A dialog window may have fixed dimensions.
* Some applications may not support resizing in every direction.

Window tiling does not override application-defined size constraints.

# 🗁 Troubleshooting Window Tiling and Snapping

| Problem | Possible cause | Recommended solution |
|---|---|---|
| `Super + Left` does not tile | Shortcut configuration differs | Check Keyboard settings |
| Window does not snap to an edge | Dragging behavior or extension configuration | Check GNOME and extension settings |
| Quarter-screen tiling is unavailable | Basic tiling limitations | Install a compatible tiling extension |
| Tiling extension does not work | GNOME Shell incompatibility | Check supported versions |
| Window does not fit the tile | Application minimum-size constraints | Use a larger tile region |
| Windows overlap unexpectedly | Incorrect placement or stacking order | Reposition the windows |
| Tiling behaves differently across monitors | Display configuration differences | Review monitor arrangement and scaling |

Inspect GNOME keyboard shortcuts:

```bash
gsettings list-recursively org.gnome.desktop.wm.keybindings
```

Check installed extensions:

```bash
gnome-extensions list
```

Inspect GNOME Shell version:

```bash
gnome-shell --version
```

# 🗁 Practical Lab

**Objective:** Practice organizing application windows using GNOME tiling and snapping.

**STEP 1: OPEN MULTIPLE APPLICATIONS**

Open:

* A web browser.
* A terminal.
* A text editor.
* A file manager.

**STEP 2: TILE THE BROWSER TO THE LEFT**

Focus the browser and press:

```text
Super + Left
```

**STEP 3: TILE THE TERMINAL TO THE RIGHT**

Focus the terminal and press:

```text
Super + Right
```

Observe how the two applications share the display.

**STEP 4: TEST WINDOW SNAPPING**

Restore one application to a normal window size.

Drag its title bar toward the left or right edge and observe whether GNOME displays a tiling preview.

**STEP 5: EXPLORE ADVANCED TILING**

Open Extension Manager and search for Tiling Assistant.

Check its supported GNOME version and available features.

**STEP 6: TEST MULTIPLE APPLICATIONS**

Arrange the browser, editor, and terminal to support a development workflow.

**STEP 7: RESTORE NORMAL WINDOW POSITIONS**

Use the restore shortcut:

```text
Super + Down
```

Move or resize the windows as needed.

# 🗁 Knowledge Check

1. What is window tiling?
2. What is window snapping?
3. How are tiling and snapping related?
4. Which shortcut tiles a window to the left?
5. Which shortcut tiles a window to the right?
6. What is the purpose of Tiling Assistant?
7. What additional functionality can Forge provide?
8. How can you install GNOME extensions?
9. Why might an application not fit a quarter-screen layout?
10. How can multiple monitors improve a tiled development workflow?

# 🗁 Key Takeaways

* Window tiling organizes applications into predefined screen regions.
* Window snapping automatically positions windows when they are moved toward supported screen edges or regions.
* GNOME provides basic window tiling through keyboard shortcuts and mouse operations.
* Tiling Assistant and Forge can provide additional window-management features.
* GNOME extension compatibility depends on the installed Shell version.
* Application minimum-size constraints can affect tiling behavior.
* Multiple monitors provide additional space for arranging application windows.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [Tiling Assistant](https://github.com/Leleat/Tiling-Assistant)
* [Forge](https://github.com/forge-ext/forge)
* [GNOME Mutter](https://gitlab.gnome.org/GNOME/mutter)
