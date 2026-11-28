# Useful GNOME Extensions for Ubuntu

GNOME Extensions add functionality to the GNOME desktop environment by modifying or extending GNOME Shell behavior. They can improve productivity, customize the desktop, manage windows, enhance the system tray, and provide additional controls.

Ubuntu uses GNOME as its default desktop environment, with some Ubuntu-specific extensions enabled by default. Additional extensions can be installed according to individual preferences and workflow requirements.

# 🗁 What GNOME Extensions Can Do

GNOME Extensions can provide features such as:

* Advanced application docks and panels.
* Improved window management and workspace navigation.
* System tray and application indicator support.
* Custom desktop layouts.
* Additional system monitoring indicators.
* Clipboard history management.
* Application launchers and search enhancements.
* Window tiling and snapping.
* Customization of the top bar and quick settings.
* Productivity shortcuts and workflow improvements.

Extensions are generally JavaScript-based components that integrate with GNOME Shell.

# 🗁 Recommended Extensions for Ubuntu

The following extensions are useful examples. Availability and compatibility depend on the Ubuntu release and GNOME Shell version.

# 🗁 User Themes

**Purpose:** Customize the GNOME Shell theme.

The User Themes extension allows users to apply custom GNOME Shell themes through GNOME Tweaks or other compatible configuration tools.

Useful for:

* Changing the appearance of the top bar.
* Customizing the Activities Overview.
* Applying custom Shell themes.
* Matching the Shell appearance with GTK themes.

The extension is particularly useful when applying a complete desktop theme.

# 🗁 Dash to Dock

**Purpose:** Customize the application dock.

Dash to Dock transforms the GNOME dash into a persistent application dock.

Features include:

* Positioning the dock on different screen edges.
* Adjusting dock icon size.
* Configuring intelligent auto-hide.
* Customizing transparency.
* Changing dock appearance.
* Displaying running applications.
* Managing running application indicators.

Ubuntu already includes its own Dash to Dock implementation. Installing another dock extension without considering the existing Ubuntu extension can cause conflicts.

For Ubuntu installations, configure the built-in dock first through Settings, GNOME Tweaks, or `gsettings`.

# 🗁 Dash to Panel

**Purpose:** Combine the top bar and application dock into one panel.

Dash to Panel provides a traditional desktop panel layout.

Features include:

* Application launchers.
* Running application indicators.
* Window management.
* System tray integration.
* Panel positioning.
* Clock and system status indicators.

It can be useful for users who prefer a Windows-like taskbar.

Avoid enabling multiple extensions that independently control the same panel or dock functionality.

# 🗁 AppIndicator and KStatusNotifierItem Support

**Purpose:** Display application tray icons.

This extension provides support for applications that use AppIndicator or KStatusNotifierItem interfaces.

Useful for applications such as:

* Messaging clients.
* Cloud synchronization tools.
* Clipboard managers.
* Download managers.
* Background utilities.

Ubuntu commonly includes AppIndicator support through the `ubuntu-appindicators@ubuntu.com` extension.

Check whether it is installed and enabled:

```bash
gnome-extensions list | grep -i indicator
```

Check its status:

```bash
gnome-extensions info ubuntu-appindicators@ubuntu.com
```

Enable it:

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

Disable it:

```bash
gnome-extensions disable ubuntu-appindicators@ubuntu.com
```

The exact extension UUID can differ between distributions and extension packages. Use the UUID returned by `gnome-extensions list` when necessary.

# 🗁 Caffeine

**Purpose:** Prevent automatic screen blanking and suspend behavior.

Caffeine provides a convenient way to temporarily prevent the desktop from becoming idle.

Useful when:

* Watching long videos.
* Giving presentations.
* Running lengthy downloads.
* Reading documentation.
* Monitoring long-running processes.

Depending on the extension version, Caffeine may provide an indicator or quick-settings control.

Remember that preventing automatic suspend does not necessarily prevent every power-management action configured by the system.

# 🗁 Clipboard Indicator

**Purpose:** Manage clipboard history.

Clipboard Indicator can maintain a history of copied text and provide quick access to previously copied entries.

Useful features may include:

* Clipboard history.
* Quick access to copied text.
* Search through clipboard entries.
* Pinning frequently used entries.
* Configurable history limits.

Clipboard history may contain sensitive information. Avoid storing passwords, authentication tokens, private keys, or confidential data in an extension-managed clipboard history.

# 🗁 Vitals

**Purpose:** Display system monitoring information in the top bar.

Vitals can display hardware and system statistics such as:

* CPU utilization.
* CPU temperature.
* Memory usage.
* Network activity.
* Disk activity.
* Fan speed, when supported.
* GPU information, when supported.

The available sensors depend on the hardware, kernel drivers, and sensor configuration.

For command-line hardware sensor information, install `lm-sensors`:

```bash
sudo apt update
sudo apt install lm-sensors
```

Detect available sensors:

```bash
sudo sensors-detect
```

Display sensor readings:

```bash
sensors
```

# 🗁 Just Perfection

**Purpose:** Customize GNOME Shell interface elements.

Just Perfection provides controls for hiding or showing different parts of the GNOME desktop.

Depending on the installed version, configurable elements can include:

* Activities button.
* App menu.
* Top bar.
* Clock.
* Workspace indicators.
* Overview components.
* Search elements.
* Dash visibility.
* Panel behavior.

It is useful when creating a minimal desktop layout.

# 🗁 Blur My Shell

**Purpose:** Add blur effects to GNOME Shell interface elements.

Blur My Shell can apply visual blur effects to supported desktop components.

Depending on its version and configuration, it may customize:

* Top bar.
* Application overview.
* Application grid.
* Dash.
* Overview background.
* Lock screen.

Visual effects may increase rendering workload on some systems, particularly when combined with other graphical effects.

# 🗁 Tiling Assistant

**Purpose:** Improve window tiling and snapping.

Tiling Assistant enhances GNOME's window tiling functionality.

Useful features include:

* Snapping windows into predefined areas.
* Arranging multiple application windows.
* Resizing adjacent tiled windows.
* Using keyboard shortcuts for window placement.

It is useful for development environments where terminals, browsers, editors, and documentation windows are frequently used together.

# 🗁 Auto Move Windows

**Purpose:** Automatically assign applications to specific workspaces.

Auto Move Windows can place selected applications into predefined workspaces when they launch.

For example:

* Browser on workspace one.
* Code editor on workspace two.
* Terminal on workspace three.
* Communication applications on workspace four.

This can help maintain a consistent development workspace.

# 🗁 Workspace Indicator

**Purpose:** Display and manage workspaces from the top bar.

Workspace Indicator provides a convenient workspace indicator and switching interface.

Useful for users who frequently work with multiple virtual desktops.

Some GNOME versions already provide workspace navigation through the Activities Overview, so this extension is optional.

# 🗁 Extension Compatibility Considerations

Before installing an extension, check the following:

* GNOME Shell version compatibility.
* Supported Ubuntu releases.
* Extension maintenance status.
* Recent updates and issue reports.
* Required dependencies.
* Conflicts with Ubuntu-specific extensions.
* Whether the extension supports Wayland sessions.

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

List installed extensions:

```bash
gnome-extensions list
```

Show enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect a particular extension:

```bash
gnome-extensions info EXTENSION_UUID
```

# 🗁 Installing Extensions

GNOME Extensions can be installed using Extension Manager, the GNOME Extensions website, or distribution packages.

Install Extension Manager:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Launch it:

```bash
extension-manager
```

You can also browse compatible extensions through:

<https://extensions.gnome.org/>

Check the extension's compatibility before installing it.

# 🗁 Enabling and Disabling Extensions

List installed extensions:

```bash
gnome-extensions list
```

Enable an extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

Disable an extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Check extension information:

```bash
gnome-extensions info EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

# 🗁 Managing Extensions with Extension Manager

Extension Manager provides a graphical interface for managing GNOME Extensions.

Common operations include:

* Browsing available extensions.
* Installing extensions.
* Enabling and disabling extensions.
* Configuring extension preferences.
* Updating extensions.
* Removing extensions.

To open Extension Manager:

```bash
extension-manager
```

# 🗁 Practical Extension Setup for Developers

A practical development desktop should prioritize usability, stability, and quick access to frequently used applications.

An example configuration:

| Extension | Purpose |
|---|---|
| Dash to Dock | Application launching and window switching |
| AppIndicator Support | Background application tray icons |
| Caffeine | Prevent unwanted idle suspension |
| Clipboard Indicator | Access clipboard history |
| Vitals | Monitor system resources |
| Tiling Assistant | Arrange development windows |
| Just Perfection | Customize the GNOME interface |

Install only the extensions that provide useful functionality. Every extension introduces additional code into the desktop environment and may affect compatibility or stability.

# 🗁 Troubleshooting Extension Problems

If an extension causes unexpected behavior:

1. Disable the recently installed extension.
2. Check whether the problem disappears.
3. Verify compatibility with the installed GNOME Shell version.
4. Check extension preferences and dependencies.
5. Update the extension if a compatible release is available.
6. Review GNOME Shell logs for related errors.

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable a problematic extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

View recent GNOME Shell messages:

```bash
journalctl -b /usr/bin/gnome-shell
```

You can also inspect the user journal:

```bash
journalctl --user -b
```

On X11, the GNOME Shell can sometimes be restarted using `Alt + F2`, entering `r`, and pressing Enter.

On Wayland, use a logout and login cycle when a Shell restart is required.

# 🗁 Best Practices

* Install extensions from trusted sources.
* Prefer actively maintained extensions.
* Check compatibility before installing.
* Avoid installing extensions with overlapping functionality.
* Keep extensions updated.
* Disable extensions that are no longer needed.
* Test newly installed extensions individually.
* Avoid unnecessary visual effects on resource-constrained systems.
* Keep a record of useful extension UUIDs and settings.
* Back up important configuration before making major desktop changes.

# 🗁 Knowledge Check

1. What is the purpose of GNOME Extensions?
2. Which extension can combine the top bar and dock?
3. What is AppIndicator support used for?
4. How can you display the installed GNOME Shell version?
5. Which extension can prevent automatic idle behavior?
6. Why should extension compatibility be checked before installation?
7. Which extension can display CPU and memory statistics?
8. How can you disable an extension from the terminal?

# 🗁 Practical Exercises

**Exercise: Install and configure Extension Manager**

1. Install Extension Manager.
2. Launch it from the application menu.
3. Browse available extensions.
4. Install one extension compatible with your GNOME Shell version.
5. Enable it and inspect its settings.
6. Disable it and verify that the desktop returns to its previous behavior.

**Exercise: Configure a developer desktop**

1. Enable AppIndicator support if available.
2. Configure the Ubuntu Dock.
3. Install a window tiling extension.
4. Configure a system monitoring indicator.
5. Arrange applications across multiple workspaces.
6. Test the desktop after logging out and back in.

**Exercise: Diagnose an extension problem**

1. Install a compatible extension.
2. Enable it.
3. Inspect its status using `gnome-extensions info`.
4. Disable it.
5. Compare the desktop behavior before and after disabling it.
6. Inspect relevant journal messages.

# 🗁 Key Takeaways

* GNOME Extensions expand the functionality of the GNOME desktop.
* Ubuntu includes some GNOME extensions by default.
* Dash to Dock, AppIndicator support, Caffeine, Vitals, and Tiling Assistant provide useful functionality.
* Extension compatibility depends on the GNOME Shell version.
* Extension Manager simplifies installation and maintenance.
* Installing fewer, well-maintained extensions generally improves desktop stability.

# 🗁 Further Reading

* GNOME Extensions: <https://extensions.gnome.org/>
* GNOME Shell: <https://gitlab.gnome.org/GNOME/gnome-shell>
* GNOME Documentation: <https://help.gnome.org/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
* GNOME Shell Extensions Development: <https://gjs.guide/extensions/>
