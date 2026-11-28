# Title Bar and Window Decorations

A title bar is the area at the top of an application window that commonly displays the application name, document name, and window controls.

Window decorations provide the visual elements surrounding an application window, including its borders, title bar, buttons, and resizing handles.

In Ubuntu GNOME, window decorations are managed through a combination of GNOME Shell, Mutter, and the application itself.

Understanding title bars and window decorations helps you customize the desktop appearance, manage window controls, and troubleshoot inconsistent application interfaces.

# 🗁 Understanding the Title Bar

The title bar is the upper section of a traditional application window.

It commonly contains:

* Application or document title.
* Application menu or window menu.
* Minimize button.
* Maximize or restore button.
* Close button.

A typical window layout looks like this:

```text
┌──────────────────────────────────────────────────────┐
│ Application Name             _       □       X       │
├──────────────────────────────────────────────────────┤
│                                                      │
│                 Application Content                  │
│                                                      │
│                                                      │
└──────────────────────────────────────────────────────┘
```

The actual layout depends on the application, toolkit, and desktop environment.

# 🗁 Understanding Window Decorations

Window decorations are the graphical elements that surround an application window.

They provide visual feedback and controls for interacting with windows.

Common decoration elements include:

| Element | Purpose |
|---|---|
| Title bar | Displays the window title |
| Window border | Defines the window boundaries |
| Minimize button | Hides the window from the current desktop view |
| Maximize button | Expands the window |
| Restore button | Returns a maximized window to its previous size |
| Close button | Closes the window |
| Resize handle | Allows changing window dimensions |
| Window menu | Provides additional window-management operations |

Window decorations may be provided by the application or the window manager.

# 🗁 Client-Side Decorations and Server-Side Decorations

Linux graphical applications commonly use two approaches to window decorations.

**Client-Side Decorations (CSD)**

With client-side decorations, the application draws its own title bar and window controls.

Characteristics include:

* Application controls its title bar appearance.
* Window buttons may be integrated into application toolbars.
* Different applications can have different decoration styles.
* Commonly used by modern GTK applications.

**Server-Side Decorations (SSD)**

With server-side decorations, the window manager or compositor provides the window frame and title bar.

Characteristics include:

* Window manager controls the decoration frame.
* Applications can use a more consistent title bar.
* Window controls are provided outside the application content area.
* Commonly associated with traditional desktop window management.

Compare the two approaches:

| Feature | Client-Side Decorations | Server-Side Decorations |
|---|---|---|
| Decoration provider | Application | Window manager or compositor |
| Title bar styling | Application-controlled | Desktop-controlled |
| Window controls | Integrated into application UI | Usually provided by the window manager |
| Appearance consistency | Can vary between applications | Generally more consistent |
| Common integration | GTK applications | Traditional X11 and compositor-managed windows |

Some applications support both approaches.

# 🗁 Understand GNOME Window Decorations

GNOME uses Mutter for window management and composition.

Depending on the application and session, decorations may be drawn by:

* The application itself.
* GTK or another application toolkit.
* Mutter through compositor-supported decoration mechanisms.

GNOME applications frequently use client-side decorations.

This explains why some applications display their own title bars while others use different window decoration styles.

# 🗁 Understand Header Bars

A header bar is a modern application interface element that combines the title area with application controls.

GTK applications commonly use header bars to integrate:

* Application titles.
* Navigation controls.
* Search buttons.
* Application menus.
* Window controls.

A header bar can reduce the amount of vertical space occupied by traditional toolbars and title bars.

Example:

```text
┌──────────────────────────────────────────────────────┐
│ ←  Application Name       Search       ☰       X    │
├──────────────────────────────────────────────────────┤
│                                                      │
│                 Application Content                 │
│                                                      │
└──────────────────────────────────────────────────────┘
```

The exact appearance depends on the GTK version and application design.

# 🗁 Show or Hide Window Buttons

GNOME does not always display minimize and maximize buttons by default.

You can customize the title bar buttons through GNOME Tweaks.

Install GNOME Tweaks:

```bash
sudo apt update
sudo apt install gnome-tweaks
```

Launch GNOME Tweaks:

```bash
gnome-tweaks
```

Navigate to:

**Windows → Titlebar Buttons**

Depending on the GNOME Tweaks version, you can configure:

* Minimize button visibility.
* Maximize button visibility.
* Button placement.
* Other supported title bar options.

Enable the minimize and maximize buttons if you prefer traditional window controls.

# 🗁 Configure Title Bar Buttons with GSettings

GNOME exposes window button configuration through GSettings.

The commonly used schema is:

```bash
org.gnome.desktop.wm.preferences
```

Inspect the current button layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

The layout uses a colon to separate left-side and right-side buttons.

For example:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

This places minimize, maximize, and close buttons on the right side.

To place the buttons on the left:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

To use only the close button on the right:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close'
```

Restore the default layout:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

The application may still control its own header bar buttons when using client-side decorations.

# 🗁 Understand Button Layout Syntax

The `button-layout` setting defines the position and order of window controls.

The supported button names commonly include:

| Button name | Purpose |
|---|---|
| `minimize` | Minimizes the window |
| `maximize` | Maximizes or restores the window |
| `close` | Closes the window |
| `menu` | Displays a window menu |
| `appmenu` | Displays an application menu |

Example:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'menu:minimize,maximize,close'
```

The colon separates the left and right sides of the title bar.

For example:

```text
menu:minimize,maximize,close
```

* `menu` appears on the left.
* `minimize`, `maximize`, and `close` appear on the right.

Not every application displays all configured buttons.

# 🗁 Understand Double-Click Title Bar Behavior

GNOME supports configurable actions when users double-click a window title bar.

Inspect the current action:

```bash
gsettings get org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Possible actions include:

| Action | Behavior |
|---|---|
| `toggle-maximize` | Maximizes or restores the window |
| `toggle-maximize-horizontally` | Maximizes or restores window width |
| `toggle-maximize-vertically` | Maximizes or restores window height |
| `minimize` | Minimizes the window |
| `shade` | Rolls up the window where supported |
| `menu` | Opens the window menu |
| `lower` | Lowers the window in the stacking order |
| `none` | Performs no action |

Set double-click behavior to maximize or restore:

```bash
gsettings set org.gnome.desktop.wm.preferences action-double-click-titlebar 'toggle-maximize'
```

Set double-click behavior to minimize:

```bash
gsettings set org.gnome.desktop.wm.preferences action-double-click-titlebar 'minimize'
```

Disable the action:

```bash
gsettings set org.gnome.desktop.wm.preferences action-double-click-titlebar 'none'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.wm.preferences action-double-click-titlebar
```

# 🗁 Understand Middle-Click and Right-Click Title Bar Actions

GNOME also supports configurable actions for middle-clicking and right-clicking the title bar.

Inspect the middle-click action:

```bash
gsettings get org.gnome.desktop.wm.preferences action-middle-click-titlebar
```

Inspect the right-click action:

```bash
gsettings get org.gnome.desktop.wm.preferences action-right-click-titlebar
```

Configure middle-click to minimize:

```bash
gsettings set org.gnome.desktop.wm.preferences action-middle-click-titlebar 'minimize'
```

Configure right-click to open the window menu:

```bash
gsettings set org.gnome.desktop.wm.preferences action-right-click-titlebar 'menu'
```

Restore the default values:

```bash
gsettings reset org.gnome.desktop.wm.preferences action-middle-click-titlebar
gsettings reset org.gnome.desktop.wm.preferences action-right-click-titlebar
```

Available actions depend on the installed GNOME and Mutter versions.

# 🗁 Customize Window Decorations with GTK Themes

GTK themes can influence the appearance of application interfaces and client-side window decorations.

You can use GNOME Tweaks to select an available GTK theme.

Install GNOME Tweaks if necessary:

```bash
sudo apt install gnome-tweaks
```

Open it:

```bash
gnome-tweaks
```

Navigate to:

**Appearance → Legacy Applications**

Select a compatible GTK theme if the option is available.

Modern GTK applications may use different styling mechanisms, so changing the legacy GTK theme does not necessarily change every application's title bar.

# 🗁 Understand Window Decorations in Wayland

Wayland uses a compositor-based architecture.

In GNOME, Mutter acts as the Wayland compositor and manages application windows.

Applications may use client-side decorations or request compositor-provided decorations through supported protocols.

The decoration approach depends on:

* Application toolkit.
* Application implementation.
* Wayland protocols supported by the compositor.
* Application configuration.

Traditional X11 window decoration tools do not necessarily work under Wayland.

Check the current session:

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

# 🗁 Troubleshooting Title Bar and Window Decorations

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Minimize button is missing | GNOME default button layout | Configure `button-layout` |
| Maximize button is missing | Button layout customization | Add the maximize button |
| Title bars look different between applications | Different decoration implementations | Check CSD and SSD behavior |
| GTK theme does not change every title bar | Application uses its own header bar | Check application-specific appearance |
| Double-click does not maximize a window | Title bar action was changed | Inspect `action-double-click-titlebar` |
| Window buttons appear on the wrong side | Custom button layout | Adjust `button-layout` |
| Title bar controls are missing in an application | Application-specific interface design | Inspect application preferences |
| Decoration tools do not work | Wayland session restrictions | Use supported GNOME settings |

Inspect the current window button layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Inspect title bar actions:

```bash
gsettings list-recursively org.gnome.desktop.wm.preferences | grep titlebar
```

Inspect GNOME Shell logs:

```bash
journalctl --user -b | grep -iE 'gnome-shell|mutter'
```

# 🗁 Practical Lab

**Objective:** Customize title bar controls and window decoration behavior in Ubuntu GNOME.

**STEP 1: INSTALL GNOME TWEAKS**

Run:

```bash
sudo apt update
sudo apt install gnome-tweaks
```

**STEP 2: OPEN GNOME TWEAKS**

Run:

```bash
gnome-tweaks
```

Navigate to the Windows section and inspect title bar controls.

**STEP 3: INSPECT THE CURRENT BUTTON LAYOUT**

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

**STEP 4: ENABLE MINIMIZE AND MAXIMIZE BUTTONS**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

Open an application and inspect its window controls.

**STEP 5: CHANGE DOUBLE-CLICK BEHAVIOR**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences action-double-click-titlebar 'toggle-maximize'
```

Double-click the title bar of a traditional decorated window.

**STEP 6: CONFIGURE MIDDLE-CLICK BEHAVIOR**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences action-middle-click-titlebar 'minimize'
```

Test middle-clicking the title bar.

**STEP 7: RESTORE DEFAULT SETTINGS**

Restore the button layout:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

Restore double-click behavior:

```bash
gsettings reset org.gnome.desktop.wm.preferences action-double-click-titlebar
```

Restore middle-click behavior:

```bash
gsettings reset org.gnome.desktop.wm.preferences action-middle-click-titlebar
```

# 🗁 Knowledge Check

1. What is a title bar?
2. What are window decorations?
3. What is the difference between client-side and server-side decorations?
4. What is a GTK header bar?
5. Which application can be used to configure GNOME title bar buttons graphically?
6. Which GSettings key controls window button placement?
7. What does the colon represent in the `button-layout` value?
8. Which setting controls double-click title bar behavior?
9. Why might GTK theme changes not affect every application?
10. How does window decoration management differ between X11 and Wayland?

# 🗁 Key Takeaways

* Title bars provide window titles and controls.
* Window decorations include title bars, borders, and window buttons.
* Client-side decorations are drawn by applications, while server-side decorations are provided by the window manager or compositor.
* GTK applications commonly use header bars.
* GNOME Tweaks provides graphical controls for supported title bar options.
* GSettings allows users to customize button placement and title bar actions.
* Application toolkits and decoration implementations affect visual consistency.
* Wayland uses compositor-based window management through Mutter.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [Mutter Documentation](https://gitlab.gnome.org/GNOME/mutter)
* [GTK Documentation](https://docs.gtk.org/)
* [Wayland Documentation](https://wayland.freedesktop.org/)
