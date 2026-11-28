# Window Button Layout

Window button layout determines the position and order of controls displayed in an application's title bar.

In Ubuntu GNOME, these controls commonly include:

* Minimize
* Maximize
* Close
* Window menu
* Application menu

GNOME allows users to customize the placement of supported window-manager buttons through GNOME Tweaks or GSettings.

Understanding window button layout helps you create a desktop interface that matches your preferred workflow.

# 🗁 Understanding Window Button Placement

Traditional application windows commonly display their controls on either the left or right side of the title bar.

For example, a right-aligned layout looks like this:

```text
┌──────────────────────────────────────────────────────┐
│ Application Name             _       □       X       │
└──────────────────────────────────────────────────────┘
```

A left-aligned layout looks like this:

```text
┌──────────────────────────────────────────────────────┐
│ X       _       □             Application Name       │
└──────────────────────────────────────────────────────┘
```

The position and order depend on the configured button layout.

# 🗁 Understand the GSettings Button Layout

GNOME stores the window button layout in the following setting:

```bash
org.gnome.desktop.wm.preferences button-layout
```

Inspect the current configuration:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

A common default value is:

```text
'appmenu:minimize,maximize,close'
```

The exact default may differ between Ubuntu releases and desktop configurations.

The value uses a colon (`:`) to separate the left and right sides of the title bar.

General syntax:

```text
left-side-buttons:right-side-buttons
```

For example:

```text
'appmenu:minimize,maximize,close'
```

This places the application menu on the left and the window controls on the right.

# 🗁 Understand Available Button Names

The `button-layout` setting supports several button identifiers.

| Button identifier | Purpose |
|---|---|
| `minimize` | Minimizes the window |
| `maximize` | Maximizes or restores the window |
| `close` | Closes the window |
| `menu` | Displays the window menu |
| `appmenu` | Displays an application menu where supported |

Not every application or decoration implementation displays every configured button.

# 🗁 Move All Window Buttons to the Left

To place minimize, maximize, and close buttons on the left:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

The resulting layout is:

```text
┌──────────────────────────────────────────────────────┐
│ X       _       □             Application Name      │
└──────────────────────────────────────────────────────┘
```

The empty area after the colon means that no buttons are assigned to the right side.

# 🗁 Move All Window Buttons to the Right

To place all three controls on the right:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

The resulting layout is:

```text
┌──────────────────────────────────────────────────────┐
│ Application Name             _       □       X       │
└──────────────────────────────────────────────────────┘
```

# 🗁 Display Only the Close Button

If you prefer a minimal title bar, configure only the close button:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close'
```

This removes minimize and maximize from the window-manager-provided button layout.

You can still use supported keyboard shortcuts to manage windows.

# 🗁 Display Only Minimize and Close Buttons

To display minimize and close buttons:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,close'
```

# 🗁 Display Only Maximize and Close Buttons

To display maximize and close buttons:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':maximize,close'
```

# 🗁 Add a Window Menu

You can include the window menu in the title bar.

For example, place the menu on the left and the standard controls on the right:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'menu:minimize,maximize,close'
```

The menu provides access to supported window operations.

Its availability and appearance depend on the application and decoration implementation.

# 🗁 Change Button Order

The order of button identifiers determines their arrangement within each side.

For example:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close,maximize,minimize'
```

This places the close button before maximize and minimize on the right.

Another example:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'minimize,maximize,close:'
```

This places all three buttons on the left.

# 🗁 Customize Button Layout Using GNOME Tweaks

GNOME Tweaks provides a graphical interface for supported window controls.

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

Depending on the installed version, you can configure:

* Minimize button visibility.
* Maximize button visibility.
* Button placement.
* Other supported title bar options.

For exact button ordering and menu placement, GSettings provides more direct control.

# 🗁 Restore the Default Button Layout

If you want to undo your custom configuration, reset the setting:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

Inspect the resulting value:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

The reset restores the default defined by the active GNOME configuration and schema.

# 🗁 Apply and Verify Button Layout Changes

GSettings normally applies changes immediately.

You do not usually need to restart GNOME Shell or log out.

To verify the configuration:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

To inspect the schema and available keys:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

To inspect the setting description and allowed values:

```bash
gsettings describe org.gnome.desktop.wm.preferences button-layout
gsettings range org.gnome.desktop.wm.preferences button-layout
```

# 🗁 Understand Client-Side Decoration Limitations

The GNOME `button-layout` setting primarily controls window-manager-provided decorations.

Some applications draw their own title bars and controls using client-side decorations.

Consequently:

* Some applications follow the configured button layout.
* Some applications display their own button arrangement.
* Some applications provide independent title bar preferences.
* Some applications combine application controls with window controls.

Changing the GSettings value does not guarantee that every application will use the same layout.

This behavior is particularly common with modern GTK applications using header bars.

# 🗁 Troubleshooting Window Button Layout

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Buttons remain on the right | Application uses client-side decorations | Check application-specific settings |
| Minimize button is missing | Button layout excludes minimize | Add `minimize` |
| Maximize button is missing | Button layout excludes maximize | Add `maximize` |
| Buttons appear in an unexpected order | Incorrect identifier ordering | Reconfigure the layout string |
| Buttons do not move after changing settings | Application controls its own title bar | Test with a traditional decorated window |
| Invalid layout value | Incorrect syntax or unsupported identifier | Check the setting description and supported values |
| Customization disappears after reset | Default configuration was restored | Apply the preferred layout again |

# 🗁 Practical Lab

**Objective:** Customize the position and order of window buttons using GSettings.

**STEP 1: CHECK THE CURRENT LAYOUT**

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Record the current value.

**STEP 2: MOVE BUTTONS TO THE LEFT**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

Open a traditionally decorated application window and inspect the title bar.

**STEP 3: MOVE BUTTONS TO THE RIGHT**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

Inspect the new arrangement.

**STEP 4: CHANGE BUTTON ORDER**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close,maximize,minimize'
```

Observe the new order.

**STEP 5: DISPLAY A MINIMAL LAYOUT**

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close'
```

Check which controls remain visible.

**STEP 6: RESTORE THE DEFAULT**

Run:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

Verify the restored configuration:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

# 🗁 Knowledge Check

1. What does window button layout control?
2. Which GSettings key stores the button layout?
3. What does the colon represent in the layout string?
4. How can you move all window buttons to the left?
5. How can you display only the close button?
6. Which identifiers represent minimize and maximize?
7. How can you inspect the current button layout?
8. How can you restore the default configuration?
9. Why might some applications ignore the configured button layout?
10. What is the difference between client-side and window-manager-provided decorations?

# 🗁 Key Takeaways

* Window button layout controls the position and order of supported title bar buttons.
* GNOME uses `org.gnome.desktop.wm.preferences button-layout` for this configuration.
* The colon separates left-side and right-side button groups.
* GSettings supports changing button placement and ordering.
* GNOME Tweaks provides graphical controls for supported title bar options.
* Client-side decorated applications may use their own button layouts.
* Resetting the GSettings key restores its default configuration.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [GNOME Settings](https://gitlab.gnome.org/GNOME/gsettings-desktop-schemas)
* [Mutter](https://gitlab.gnome.org/GNOME/mutter)
