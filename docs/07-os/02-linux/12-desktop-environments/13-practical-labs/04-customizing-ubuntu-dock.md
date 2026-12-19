# Customizing Ubuntu Dock

Ubuntu Dock is one of the most visible components of the Ubuntu GNOME desktop. It provides quick access to favorite applications, running applications, and the application grid.

Ubuntu uses a customized GNOME Shell dock based on the Dash to Dock extension. This integration provides a persistent or auto-hidden application dock, depending on the desktop configuration.

Ubuntu Dock can be customized through:

* GNOME Settings.
* GNOME Tweaks, where applicable.
* Dconf Editor.
* GSettings commands.
* GNOME Shell extension configuration.

This practical lab explains how to configure the dock's position, size, visibility, appearance, application behavior, and monitor placement.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand Ubuntu Dock and its relationship with GNOME Shell.
* Inspect the current dock configuration.
* Change dock position and icon size.
* Configure dock visibility and auto-hide behavior.
* Customize dock appearance.
* Manage favorite applications.
* Configure multi-monitor behavior.
* Customize Ubuntu Dock using GSettings.
* Back up and restore dock configuration.
* Troubleshoot common dock problems.

# 🗁 Understanding Ubuntu Dock

### 🖆 What Is Ubuntu Dock?

Ubuntu Dock is a desktop launcher and application switcher integrated into Ubuntu's GNOME desktop.

It typically appears along the left or bottom edge of the screen.

Its main functions include:

* Launching favorite applications.
* Displaying currently running applications.
* Switching between application windows.
* Opening the application grid.
* Displaying application indicators.
* Providing quick access to mounted devices and removable media, depending on configuration.

### 🖆 Ubuntu Dock and Dash to Dock

Ubuntu Dock is based on the GNOME Shell extension known as Dash to Dock.

The upstream Dash to Dock project provides dock functionality for GNOME Shell.

Ubuntu integrates and customizes this functionality as part of its desktop experience.

This distinction matters because Ubuntu-specific dock settings may differ from the configuration available in a separately installed upstream Dash to Dock extension.

### 🖆 Ubuntu Dock Components

A typical Ubuntu Dock contains:

| Component | Purpose |
|---|---|
| Application icons | Launch or switch to applications |
| Running indicators | Show which applications are running |
| Favorite applications | Keep frequently used applications accessible |
| Application grid icon | Open the application overview |
| Mounted device icons | Provide access to supported mounted volumes |
| Dock background | Visually separates the dock from the desktop |

The exact appearance depends on the Ubuntu release and desktop configuration.

# 🗁 Inspecting Ubuntu Dock Configuration

### 🖆 Identify the GNOME Shell Version

Run:

```bash
gnome-shell --version
```

This helps identify the GNOME Shell version used by the current desktop.

### 🖆 Inspect the Dock Extension

List enabled GNOME extensions:

```bash
gnome-extensions list --enabled
```

Look for an Ubuntu Dock extension identifier, commonly:

```text
ubuntu-dock@ubuntu.com
```

The identifier may vary across desktop configurations.

### 🖆 Inspect the Dock Configuration Schema

Ubuntu Dock commonly uses the following GSettings schema:

```text
org.gnome.shell.extensions.dash-to-dock
```

Check whether it is available:

```bash
gsettings list-schemas | grep dash-to-dock
```

List its available settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

If the schema is unavailable, the installed Ubuntu Dock implementation may use a different schema or may not be installed.

### 🖆 Read Current Dock Settings

Inspect the current dock configuration:

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

This displays the available keys and their current values.

To inspect an individual setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

This is useful when comparing graphical configuration changes with their underlying settings.

# 🗁 Opening Ubuntu Dock Settings

### 🖆 Open GNOME Settings

Open the Settings application:

```bash
gnome-control-center
```

You can also open it from the Activities Overview.

### 🖆 Navigate to Appearance

Select the Appearance section.

On Ubuntu versions that expose dock controls there, you can configure options such as:

* Dock position.
* Icon size.
* Auto-hide behavior.
* Panel mode.
* Dock appearance.
* Multi-monitor visibility.

The available controls vary by Ubuntu release.

### 🖆 Understand Graphical and Advanced Settings

GNOME Settings provides common dock controls.

Some advanced options may require GSettings or Dconf Editor.

The availability of individual settings depends on the installed Ubuntu Dock version.

# 🗁 Customizing Dock Position

### 🖆 Available Dock Positions

Ubuntu Dock commonly supports these positions:

* Left.
* Bottom.
* Right.

The default Ubuntu configuration commonly places the dock on the left.

### 🖆 Change Position Through GNOME Settings

1. Open Settings.
2. Select Appearance.
3. Locate the Dock position option.
4. Select Left, Bottom, or Right.
5. Observe the dock's new location.

### 🖆 Change Position Using GSettings

Inspect the current position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Set the dock to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Set it to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Set it to the right:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'RIGHT'
```

### 🖆 Verify the Position

Run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

The output should reflect the selected position.

# 🗁 Customizing Dock Icon Size

### 🖆 Understand Icon Size

Dock icon size determines the dimensions of application icons.

A smaller icon size allows more applications to fit into the dock.

A larger icon size makes icons easier to recognize and interact with.

### 🖆 Change Icon Size Through GNOME Settings

1. Open Settings.
2. Select Appearance.
3. Locate the Dock icon size control.
4. Adjust the size.
5. Observe the result.

### 🖆 Change Icon Size Using GSettings

Inspect the current size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Set a smaller icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 32
```

Set a larger icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

The value represents the maximum icon size in pixels.

### 🖆 Verify Icon Size

Run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

The result should match the configured value.

# 🗁 Configuring Dock Visibility

### 🖆 Understand Dock Visibility

Dock visibility determines when the dock appears on the desktop.

Common behaviors include:

* Always visible.
* Automatically hidden.
* Hidden until the pointer approaches the screen edge.

The exact behavior depends on the Ubuntu Dock configuration.

### 🖆 Enable Auto-Hide Through GNOME Settings

1. Open Settings.
2. Select Appearance.
3. Locate the Auto-hide the Dock option.
4. Enable it.
5. Move the pointer away from the dock.
6. Move the pointer toward the dock's screen edge to reveal it.

### 🖆 Enable Auto-Hide Using GSettings

Inspect the current setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
```

Enable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
```

Disable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide false
```

### 🖆 Understand Intelligent Auto-Hide

Some dock implementations support intelligent hiding.

This behavior hides the dock when it would overlap an application window.

Inspect the relevant setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock intellihide
```

Enable intelligent hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

Disable intelligent hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

Intelligent hiding and basic auto-hide are related but distinct behaviors. Their interaction depends on the installed extension version.

# 🗁 Customizing Dock Appearance

### 🖆 Understand Dock Background

The dock background visually separates the dock from the desktop wallpaper.

Depending on the Ubuntu Dock version, its appearance may include:

* A solid background.
* A translucent background.
* A dynamic background.
* A background that changes with desktop conditions.

### 🖆 Configure Panel Mode

Panel mode can make the dock extend across the available screen edge rather than appearing as a compact group of icons.

Inspect its current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock extend-height
```

Enable the setting:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock extend-height true
```

Disable it:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock extend-height false
```

The exact visual effect depends on the dock implementation and its other settings.

### 🖆 Inspect Transparency Settings

Some Dash to Dock versions expose transparency-related settings.

List relevant keys:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -i transparency
```

If a transparency-related key exists, inspect its supported values:

```bash
gsettings describe org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Do not assume every Ubuntu Dock version provides the same transparency controls.

### 🖆 Configure Background Opacity

Some extension versions expose a background opacity setting.

Check whether the key exists:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep background-opacity
```

If available, inspect its current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock background-opacity
```

Only change it after confirming the key's type and supported range.

### 🖆 Understand Theme Integration

Ubuntu Dock generally follows the Ubuntu desktop's appearance and theme integration.

Changing the GTK theme does not necessarily change every aspect of the dock because the dock is part of GNOME Shell rather than an ordinary GTK application.

For Shell-level customization, use compatible GNOME Shell extensions and themes.

# 🗁 Managing Favorite Applications

### 🖆 Add an Application to Favorites

To add an application:

1. Open the Activities Overview.
2. Search for the application.
3. Open its context menu.
4. Select Add to Favorites.

The application should appear in the dock.

You can also drag a supported application icon into the dock.

### 🖆 Remove an Application from Favorites

To remove an application:

1. Right-click its dock icon.
2. Select Remove from Favorites.

The application is removed from the favorites list.

Removing an application from favorites does not uninstall it.

### 🖆 Rearrange Favorite Applications

You can reorder dock icons by dragging them to different positions.

This lets you organize frequently used applications according to your workflow.

### 🖆 Distinguish Favorites from Running Applications

A favorite application remains in the dock even when it is closed.

A non-favorite application may appear in the dock while it is running and disappear after it is closed.

Running indicators help distinguish active applications from inactive favorites.

# 🗁 Configuring Multi-Monitor Dock Behavior

### 🖆 Understand Multi-Monitor Support

Ubuntu can use multiple monitors with different display arrangements.

The dock may be configured to appear on the primary monitor or on multiple monitors, depending on the available settings.

### 🖆 Inspect the Primary Monitor

Open Settings and navigate to Displays.

Identify which monitor is configured as the primary display.

The primary monitor commonly hosts the main desktop interface.

### 🖆 Inspect Multi-Monitor Dock Settings

Check whether the dock schema provides a multi-monitor setting:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -i monitor
```

If a key named `multi-monitor` exists, inspect it:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock multi-monitor
```

Enable multi-monitor dock visibility when supported:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock multi-monitor true
```

Disable it:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock multi-monitor false
```

The exact behavior depends on the extension version and the monitor layout.

### 🖆 Test Dock Behavior

After changing the configuration:

1. Connect a second monitor.
2. Open Display Settings.
3. Configure the monitor arrangement.
4. Move the pointer between displays.
5. Observe where the dock appears.
6. Verify whether the dock behaves as expected.

# 🗁 Configuring Dock Behavior with Dconf Editor

### 🖆 What Is Dconf Editor?

Dconf Editor is a graphical utility for inspecting and modifying settings stored in the Dconf configuration database.

It is useful when a setting is not exposed through GNOME Settings.

Dconf Editor should be used carefully because incorrect configuration changes can affect desktop behavior.

### 🖆 Install Dconf Editor

If it is not already installed:

```bash
sudo apt update
sudo apt install dconf-editor
```

### 🖆 Open Dconf Editor

Launch it:

```bash
dconf-editor
```

Navigate to:

```text
/org/gnome/shell/extensions/dash-to-dock/
```

Inspect the available settings.

### 🖆 Modify a Dock Setting

Select the desired key.

Review its current value and description.

Change the value only when you understand its purpose and accepted data type.

### 🖆 Compare Dconf and GSettings

GSettings provides a higher-level interface to configuration schemas.

Dconf is one of the backends that can store GSettings values.

For everyday administration, GSettings is generally preferable because it validates values against the installed schema.

# 🗁 Backing Up Ubuntu Dock Configuration

### 🖆 Export Dock Settings

You can export the dock configuration using Dconf:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ > ubuntu-dock-backup.ini
```

The file stores the configuration values in a format that can be restored later.

### 🖆 Inspect the Backup

Display the backup:

```bash
cat ubuntu-dock-backup.ini
```

Review the stored keys and values.

### 🖆 Restore Dock Configuration

Restore the saved configuration:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ < ubuntu-dock-backup.ini
```

This imports the saved values into the current user's Dconf database.

Only restore a backup that matches the expected schema and desktop configuration.

### 🖆 Reset Dock Settings

To reset the entire dock configuration subtree:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets the settings under that path to their schema defaults.

It does not uninstall Ubuntu Dock.

After resetting, inspect the dock and reapply any required preferences.

# 🗁 Troubleshooting Ubuntu Dock

### 🖆 Dock Is Missing

Check whether the Ubuntu Dock extension is installed:

```bash
gnome-extensions list
```

Check whether it is enabled:

```bash
gnome-extensions list --enabled
```

If the extension is installed but disabled, enable its actual UUID:

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

If the UUID is different, use the identifier returned by the extension list.

### 🖆 Dock Settings Are Not Available

Check whether the expected schema exists:

```bash
gsettings list-schemas | grep dash-to-dock
```

If the schema is unavailable:

* Verify the Ubuntu release.
* Check whether Ubuntu Dock is installed.
* Inspect the installed extension identifiers.
* Check whether the extension package is available through APT.

### 🖆 Dock Position Does Not Change

Inspect the current position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Verify that the selected value is supported.

If the setting changes but the visual position does not, inspect GNOME Shell logs:

```bash
journalctl -b | grep -iE 'gnome-shell|dock'
```

### 🖆 Dock Does Not Auto-Hide

Inspect the auto-hide settings:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
gsettings get org.gnome.shell.extensions.dash-to-dock intellihide
```

Verify that the intended behavior is enabled.

Also inspect the dock's graphical settings and any installed dock-related extensions that might modify visibility.

### 🖆 Dock Icons Are Too Large or Too Small

Inspect the maximum icon size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Set a suitable value:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 40
```

Adjust the value according to screen resolution and personal preference.

### 🖆 Dock Appears on the Wrong Monitor

Inspect the multi-monitor setting if available:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -i monitor
```

Open Display Settings and verify the primary monitor.

Check the dock's multi-monitor configuration and test the display arrangement again.

### 🖆 Dock Behaves Unexpectedly After Installing Extensions

Another GNOME Shell extension may conflict with Ubuntu Dock.

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Temporarily disable a suspected conflicting extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Observe whether the dock returns to normal behavior.

Re-enable the extension after testing:

```bash
gnome-extensions enable EXTENSION_UUID
```

### 🖆 Inspect GNOME Shell Logs

Check recent GNOME Shell messages:

```bash
journalctl -b | grep -i gnome-shell
```

Filter for extension-related messages:

```bash
journalctl -b | grep -iE 'extension|dash-to-dock|ubuntu-dock'
```

These logs can reveal extension loading failures and configuration errors.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Current Dock Configuration

Identify the GNOME Shell version:

```bash
gnome-shell --version
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect the dock schema:

```bash
gsettings list-schemas | grep dash-to-dock
```

List all dock settings:

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

Record the current configuration.

### 🖆 Exercise: Change Dock Position

Inspect the current value:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Change the dock position:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Verify the change and then return it to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

### 🖆 Exercise: Adjust Icon Size

Inspect the current size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Set the icon size to 40 pixels:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 40
```

Observe the dock and compare the result with the original configuration.

### 🖆 Exercise: Configure Auto-Hide

Enable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
```

Move the pointer away from the dock and observe its behavior.

Disable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide false
```

### 🖆 Exercise: Manage Favorite Applications

1. Open the Activities Overview.
2. Add a frequently used application to favorites.
3. Move its icon to a different position.
4. Remove it from favorites.
5. Verify that the application remains installed.

### 🖆 Exercise: Back Up Dock Settings

Export the configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ > ubuntu-dock-backup.ini
```

Inspect the backup:

```bash
cat ubuntu-dock-backup.ini
```

Change one dock setting.

Restore the saved configuration:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ < ubuntu-dock-backup.ini
```

Verify that the original settings have returned.

### 🖆 Exercise: Create a Dock Configuration Report

Collect the following information:

```bash
gnome-shell --version
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
gnome-extensions list --enabled
```

Record:

* GNOME Shell version.
* Ubuntu Dock extension identifier.
* Dock position.
* Maximum icon size.
* Auto-hide state.
* Multi-monitor configuration, if supported.
* Enabled dock-related extensions.

Save the results as a desktop customization report.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Ubuntu Dock?
2. Which GNOME Shell extension project is Ubuntu Dock based on?
3. What are the primary functions of Ubuntu Dock?
4. Which GNOME Settings section commonly provides dock configuration?
5. Which GSettings schema commonly stores Ubuntu Dock preferences?
6. How can you list the available keys in the dock schema?
7. Which key controls the dock position?
8. Which values commonly represent left, bottom, and right positions?
9. Which key controls maximum dock icon size?
10. What does the `autohide` setting control?
11. What is intelligent auto-hide?
12. How can you add an application to favorites?
13. Does removing an application from favorites uninstall it?
14. How can you identify enabled GNOME Shell extensions?
15. What is Dconf Editor?
16. How can you export dock settings?
17. How can you restore an exported dock configuration?
18. What does `dconf reset -f` do when used on the dock configuration path?
19. Why might a dock setting be unavailable?
20. How can you investigate a dock extension problem?

### 🖆 Answers

1. Ubuntu Dock is a desktop launcher and application switcher integrated into Ubuntu's GNOME desktop.
2. Dash to Dock.
3. It launches applications, displays running applications, manages favorites, and provides access to the application grid.
4. Appearance.
5. `org.gnome.shell.extensions.dash-to-dock`.
6. Run `gsettings list-keys org.gnome.shell.extensions.dash-to-dock`.
7. `dock-position`.
8. `LEFT`, `BOTTOM`, and `RIGHT`.
9. `dash-max-icon-size`.
10. It controls whether the dock automatically hides.
11. It hides the dock when it would overlap application windows.
12. Use the application's context menu and select Add to Favorites.
13. No. It only removes the application from the favorites list.
14. Run `gnome-extensions list --enabled`.
15. It is a graphical editor for inspecting and modifying Dconf configuration values.
16. Use `dconf dump /org/gnome/shell/extensions/dash-to-dock/ > ubuntu-dock-backup.ini`.
17. Use `dconf load /org/gnome/shell/extensions/dash-to-dock/ < ubuntu-dock-backup.ini`.
18. It resets all settings under that configuration path to their schema defaults.
19. The installed Ubuntu Dock version may use a different schema or may not provide the requested feature.
20. Inspect enabled extensions and review GNOME Shell logs using `journalctl`.

# 🗁 Key Takeaways

* Ubuntu Dock is integrated into the GNOME Shell desktop.
* It is based on Dash to Dock but includes Ubuntu-specific integration.
* GNOME Settings provides common dock customization options.
* GSettings provides command-line access to supported dock preferences.
* Dock position, icon size, visibility, and appearance can be customized.
* Favorite applications can be added, removed, and rearranged.
* Multi-monitor behavior depends on the installed dock implementation.
* Dconf Editor provides access to advanced configuration values.
* Dconf can export, restore, and reset dock configuration.
* Extension compatibility and GNOME Shell logs are important when troubleshooting dock problems.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://help.ubuntu.com/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [Dash to Dock](https://github.com/micheleg/dash-to-dock)
* [GNOME GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [GNOME Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [GNOME Shell Documentation](https://gjs.guide/extensions/)
