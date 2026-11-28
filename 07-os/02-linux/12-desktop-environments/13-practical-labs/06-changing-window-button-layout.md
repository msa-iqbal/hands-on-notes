# Changing GNOME Window Button Layout

GNOME window buttons control the basic operations of application windows. They are normally displayed in the title bar or header bar, depending on the application and its window-decoration style.

The common window buttons are:

* **Close:** Closes the current window.
* **Minimize:** Hides the window while keeping the application running.
* **Maximize:** Expands the window to occupy the available workspace.
* **Restore:** Returns a maximized window to its previous size.

GNOME allows users to customize the position and visibility of supported window buttons.

For example, you can:

* Place buttons on the left side of the title bar.
* Place buttons on the right side.
* Display minimize, maximize, and close buttons.
* Hide minimize or maximize buttons.
* Use a macOS-inspired left-side button arrangement.
* Restore the default Ubuntu window-button layout.

This practical lab explains how to customize window-button layouts using GNOME Tweaks, GSettings, and Dconf.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand GNOME window decorations.
* Identify the available window buttons.
* Inspect the current button layout.
* Move buttons between the left and right sides.
* Enable or disable individual buttons.
* Configure the layout using GNOME Tweaks.
* Modify the layout using GSettings.
* Back up and restore window-button preferences.
* Troubleshoot common window-decoration problems.

# 🗁 Understanding GNOME Window Decorations

### 🖆 What Are Window Decorations?

Window decorations are the visual elements surrounding an application window.

Depending on the application and toolkit, they may include:

* Title bar.
* Window title.
* Minimize button.
* Maximize button.
* Close button.
* Application-specific controls.

GNOME applications may use client-side decorations, where the application draws its own header bar and controls.

Other applications may use server-side decorations managed by the window manager or desktop environment.

This distinction matters because changing the GNOME window-button layout does not necessarily change the controls inside every application.

### 🖆 Understand the Window Buttons

| Button | Function | Typical symbol |
|---|---|---|
| Minimize | Hides the window | Minus |
| Maximize | Expands the window | Square |
| Close | Closes the window | X |

The exact symbols and appearance depend on the application theme and desktop environment.

### 🖆 Understand Button Placement

GNOME supports placing window buttons on either side of the title bar.

For example:

```text
Left side:   [Close] [Minimize] [Maximize]   Window Title
```

Or:

```text
Window Title   [Minimize] [Maximize] [Close]
```

The position is controlled by the `button-layout` preference.

# 🗁 Inspecting the Current Window Button Layout

### 🖆 Read the Current Configuration

Open Terminal and run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Example output:

```text
'appmenu:minimize,maximize,close'
```

The exact default value depends on the Ubuntu and GNOME configuration.

### 🖆 Understand the Configuration Format

The value uses a colon to separate the left and right sides.

General syntax:

```text
LEFT_BUTTONS:RIGHT_BUTTONS
```

For example:

```text
close,minimize,maximize:
```

Places all three buttons on the left side.

Another example:

```text
:minimize,maximize,close
```

Places the buttons on the right side.

The order of button names determines their visual order.

### 🖆 Inspect the Available Setting

Display the description:

```bash
gsettings describe org.gnome.desktop.wm.preferences button-layout
```

Inspect the available choices:

```bash
gsettings range org.gnome.desktop.wm.preferences button-layout
```

This helps verify that the key exists and identifies its supported value type.

# 🗁 Changing Window Button Position

### 🖆 Move Buttons to the Left

To place the minimize, maximize, and close buttons on the left side, run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

The resulting layout is:

```text
[Close] [Minimize] [Maximize]   Window Title
```

### 🖆 Move Buttons to the Right

To place all three buttons on the right side, run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

The resulting layout is:

```text
Window Title   [Minimize] [Maximize] [Close]
```

### 🖆 Change the Button Order

You can rearrange buttons by changing their order.

For example:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close,maximize,minimize'
```

The resulting order is:

```text
Window Title   [Close] [Maximize] [Minimize]
```

Use this customization when you prefer a different control arrangement.

### 🖆 Apply a macOS-Inspired Layout

macOS commonly places its window controls on the left side.

You can create a similar arrangement:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

The result is a left-aligned group of window controls.

The symbols and behavior remain those of GNOME rather than macOS.

# 🗁 Enabling and Disabling Individual Buttons

### 🖆 Display Only the Close Button

To display only the close button on the right side:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close'
```

### 🖆 Display Close and Maximize Buttons

To display the close and maximize buttons:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':maximize,close'
```

### 🖆 Display Minimize and Close Buttons

To display the minimize and close buttons:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,close'
```

### 🖆 Display All Three Buttons

To restore all three buttons on the right side:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

### 🖆 Hide All Window Buttons

You can remove the standard window buttons from both sides:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':'
```

This removes the buttons from window decorations managed by the relevant window manager.

Some applications may continue displaying their own header-bar controls.

# 🗁 Customizing Window Buttons with GNOME Tweaks

### 🖆 Open GNOME Tweaks

Launch GNOME Tweaks:

```bash
gnome-tweaks
```

If it is not installed:

```bash
sudo apt update
sudo apt install gnome-tweaks
```

### 🖆 Open the Window Titlebars Section

Depending on the installed GNOME Tweaks version:

1. Open GNOME Tweaks.
2. Select the Windows section.
3. Locate the Titlebar Buttons or Titlebar Buttons section.
4. Inspect the available options.
5. Enable or disable the desired controls.

The exact interface and available options vary between GNOME Tweaks releases.

### 🖆 Configure Button Placement

If the interface provides a placement option:

1. Locate the placement control.
2. Select Left or Right.
3. Observe the title-bar button arrangement.
4. Open several applications to verify the result.

### 🖆 Configure Individual Buttons

If supported by the installed version, enable or disable:

* Minimize.
* Maximize.

The close button may remain available as a separate or essential window control, depending on the interface.

### 🖆 Verify the Result

Open multiple applications and inspect their title bars.

Remember that applications using client-side decorations may not follow the window manager's button layout.

# 🗁 Managing Window Button Layout with GSettings

### 🖆 Understand the GSettings Schema

The window-button layout belongs to:

```text
org.gnome.desktop.wm.preferences
```

The relevant key is:

```text
button-layout
```

The complete setting is:

```text
org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Inspect the Current Value

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Inspect the Setting Description

Run:

```bash
gsettings describe org.gnome.desktop.wm.preferences button-layout
```

### 🖆 List Schema Keys

Run:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

This displays the available settings in the schema.

### 🖆 Change the Layout

Set the left-side layout:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

Set the right-side layout:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

### 🖆 Verify the New Configuration

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

The output should reflect the configured layout.

### 🖆 Reset the Setting

To restore the schema's default value:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

The default may differ between Ubuntu releases and desktop configurations.

# 🗁 Managing Window Button Layout with Dconf

### 🖆 Understand Dconf

Dconf is a configuration database used by GNOME applications and desktop components.

GSettings provides a higher-level interface for accessing settings, while Dconf is one of the configuration backends commonly used by GNOME.

You can inspect and modify the window-button layout through Dconf.

### 🖆 Inspect the Current Value

Run:

```bash
dconf read /org/gnome/desktop/wm/preferences/button-layout
```

Example output:

```text
'appmenu:minimize,maximize,close'
```

### 🖆 Change the Layout with Dconf

Set the left-side layout:

```bash
dconf write /org/gnome/desktop/wm/preferences/button-layout "'close,minimize,maximize:'"
```

Set the right-side layout:

```bash
dconf write /org/gnome/desktop/wm/preferences/button-layout "':minimize,maximize,close'"
```

The additional quotation marks are required because Dconf expects a serialized string value.

### 🖆 Verify the Configuration

Run:

```bash
dconf read /org/gnome/desktop/wm/preferences/button-layout
```

### 🖆 Reset the Dconf Key

Restore the default value:

```bash
dconf reset /org/gnome/desktop/wm/preferences/button-layout
```

You can also use GSettings for the same reset operation.

# 🗁 Backing Up and Restoring Window Button Preferences

### 🖆 Back Up the Window Manager Preferences

Create a backup directory:

```bash
mkdir -p ~/gnome-window-backup
```

Export the window manager preferences:

```bash
dconf dump /org/gnome/desktop/wm/preferences/ > ~/gnome-window-backup/wm-preferences.ini
```

### 🖆 Inspect the Backup

Display the saved configuration:

```bash
cat ~/gnome-window-backup/wm-preferences.ini
```

Look for:

```ini
button-layout='appmenu:minimize,maximize,close'
```

The actual value depends on your configuration.

### 🖆 Restore the Backup

Restore the saved preferences:

```bash
dconf load /org/gnome/desktop/wm/preferences/ < ~/gnome-window-backup/wm-preferences.ini
```

### 🖆 Back Up Only the Button Layout

If you only want to save the button layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout > ~/gnome-window-backup/button-layout.txt
```

Read the saved value:

```bash
cat ~/gnome-window-backup/button-layout.txt
```

### 🖆 Restore the Saved Button Layout

You can restore the saved value manually using GSettings.

For example:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

Use the actual value from your backup rather than assuming this example matches your original configuration.

# 🗁 Understanding Application Compatibility

### 🖆 Server-Side Decorations

Server-side decorations are managed by the window manager or desktop environment.

Applications using these decorations generally follow the configured GNOME window-button layout.

The window manager controls the title bar and standard window controls.

### 🖆 Client-Side Decorations

Client-side decorations are drawn by the application itself.

Applications using client-side decorations may control:

* Header-bar appearance.
* Button placement.
* Available window controls.
* Application-specific title-bar actions.

Consequently, changing `button-layout` may not affect every application.

### 🖆 GTK Applications

GTK applications may use header bars that combine the title bar and application toolbar.

Their appearance depends on the GTK version and application design.

Some GTK applications respect desktop decoration preferences, while others define their own header-bar layout.

### 🖆 Qt Applications

Qt applications can use different window-decoration approaches depending on their configuration and desktop integration.

Their title-bar behavior may not exactly match GTK applications.

### 🖆 Browser Applications

Web browsers such as Firefox and Chromium-based browsers may provide their own title-bar and window-control behavior.

Inspect the browser's appearance settings if its controls do not follow the GNOME layout.

# 🗁 Troubleshooting Window Button Problems

### 🖆 Button Layout Does Not Change

Inspect the current setting:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Set a known layout:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

Open an application that uses window-manager decorations and verify the result.

If the change works only in some applications, those applications may use client-side decorations.

### 🖆 Minimize Button Is Missing

Inspect the current layout:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Enable the minimize button:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

### 🖆 Maximize Button Is Missing

Enable the maximize button:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

If the button remains unavailable in a particular application, inspect its own window-decoration behavior.

### 🖆 Buttons Appear on the Wrong Side

Set the desired placement explicitly.

For the left side:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

For the right side:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

### 🖆 GNOME Tweaks Does Not Show Button Options

The available GNOME Tweaks controls vary between versions.

Use GSettings directly:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

### 🖆 Different Applications Show Different Layouts

Check whether the applications use server-side or client-side decorations.

Test with multiple applications that use different toolkits.

Do not assume that an inconsistent layout necessarily indicates a broken GNOME configuration.

### 🖆 Restore the Default Layout

Run:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

Verify the result:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect the Existing Layout

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

Record the existing value.

Identify:

* Buttons displayed on the left.
* Buttons displayed on the right.
* Button order.
* Whether any standard button is missing.

### 🖆 Exercise: Move Buttons to the Left

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

Open several applications and inspect their window controls.

Record which applications follow the new layout.

### 🖆 Exercise: Move Buttons to the Right

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
```

Verify the result.

### 🖆 Exercise: Hide the Minimize Button

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':maximize,close'
```

Inspect the result in applications using window-manager decorations.

### 🖆 Exercise: Create a macOS-Inspired Layout

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

Observe the left-aligned button arrangement.

Compare the appearance with your original layout.

### 🖆 Exercise: Back Up and Restore the Configuration

Create a backup directory:

```bash
mkdir -p ~/gnome-window-backup
```

Export the configuration:

```bash
dconf dump /org/gnome/desktop/wm/preferences/ > ~/gnome-window-backup/wm-preferences.ini
```

Change the button layout:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout ':close'
```

Restore the original configuration:

```bash
dconf load /org/gnome/desktop/wm/preferences/ < ~/gnome-window-backup/wm-preferences.ini
```

Verify the original layout.

### 🖆 Exercise: Compare Application Decoration Behavior

Open applications from different toolkits.

For example:

* GNOME Files.
* GNOME Terminal.
* Firefox.
* A Qt-based application, if installed.

Change the window-button layout and observe which applications follow the preference.

Record the differences and explain whether they are likely caused by client-side or server-side decorations.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are GNOME window decorations?
2. What is the purpose of the minimize button?
3. What is the purpose of the maximize button?
4. Which GSettings schema stores the window-button layout?
5. What is the name of the window-button layout key?
6. Which command reads the current layout?
7. What does the colon separate in the layout string?
8. How do you place all three buttons on the left?
9. How do you place all three buttons on the right?
10. How can you hide the minimize button?
11. What is the difference between client-side and server-side decorations?
12. Why might some applications ignore the GNOME button layout?
13. Which application can provide a graphical interface for customization?
14. How can you inspect the setting description?
15. How can you restore the schema default?
16. What is the purpose of Dconf?
17. How can you export window manager preferences?
18. Why should you test the layout with multiple applications?

### 🖆 Answers

1. Visual elements surrounding application windows, including title bars and window controls.
2. Hides the window without closing the application.
3. Expands the window to occupy the available workspace.
4. `org.gnome.desktop.wm.preferences`.
5. `button-layout`.
6. `gsettings get org.gnome.desktop.wm.preferences button-layout`.
7. It separates the left-side and right-side button groups.
8. Use `close,minimize,maximize:`.
9. Use `:minimize,maximize,close`.
10. Exclude `minimize` from the layout string.
11. Server-side decorations are managed by the window manager; client-side decorations are drawn by the application.
12. They may use their own client-side header bars and controls.
13. GNOME Tweaks, when the installed version exposes the relevant options.
14. Run `gsettings describe org.gnome.desktop.wm.preferences button-layout`.
15. Run `gsettings reset org.gnome.desktop.wm.preferences button-layout`.
16. It provides a configuration database used by GNOME and related applications.
17. Run `dconf dump /org/gnome/desktop/wm/preferences/ > wm-preferences.ini`.
18. Different applications may use different window-decoration systems.

# 🗁 Key Takeaways

* GNOME window buttons control common window operations.
* The `button-layout` key controls the placement and order of standard window buttons.
* The setting belongs to `org.gnome.desktop.wm.preferences`.
* A colon separates left-side and right-side button groups.
* GSettings provides a convenient way to configure the layout.
* GNOME Tweaks provides graphical controls in versions that support them.
* Dconf can back up and restore window manager preferences.
* Client-side decorations may not follow the GNOME window-button layout.
* Application-specific behavior should be considered when troubleshooting inconsistent layouts.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [GTK Documentation](https://docs.gtk.org/)
* [Ubuntu Desktop Documentation](https://help.ubuntu.com/)
