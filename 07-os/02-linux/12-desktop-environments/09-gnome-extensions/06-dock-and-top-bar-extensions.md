# Dock and Top Bar Extensions in Ubuntu

The GNOME desktop provides a top bar and application dash for accessing applications, managing windows, and viewing system information.

Ubuntu extends the standard GNOME desktop with its own dock implementation and additional desktop integrations.

GNOME Extensions can modify these components to provide additional customization and productivity features.

This document explains common dock and top bar extensions, their configuration, and practical methods for managing them in Ubuntu.

# 🗁 Understanding the GNOME Dock and Top Bar

The GNOME desktop contains several important interface components.

**Top Bar**

The top bar is located at the upper edge of the screen. It commonly contains:

* Activities indicator.
* Application menu, depending on the desktop configuration.
* Clock and calendar.
* System status indicators.
* Quick Settings.
* Notifications and system controls.

**Dash**

The GNOME Dash provides access to favorite and running applications.

In the standard GNOME desktop, it is normally displayed inside the Activities Overview.

**Ubuntu Dock**

Ubuntu provides a persistent dock based on the GNOME Dash to Dock extension.

It commonly appears along the left edge of the desktop and provides:

* Application launchers.
* Running application indicators.
* Favorite applications.
* Application switching.
* Trash and mounted volume shortcuts, depending on configuration.

# 🗁 Ubuntu Dock and Dash to Dock

Ubuntu's dock is implemented using the GNOME Shell extension named:

```text
ubuntu-dock@ubuntu.com
```

The upstream Dash to Dock extension commonly uses:

```text
dash-to-dock@micxgx.gmail.com
```

The Ubuntu implementation includes distribution-specific integration and configuration.

Check installed extensions:

```bash
gnome-extensions list
```

Find dock-related extensions:

```bash
gnome-extensions list | grep -i dock
```

Inspect Ubuntu Dock:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

The Ubuntu Dock schema is commonly exposed through:

```text
org.gnome.shell.extensions.dash-to-dock
```

Check whether the schema is available:

```bash
gsettings list-schemas | grep dash-to-dock
```

List its available settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

# 🗁 Useful Dock Extensions

Several extensions can modify the GNOME dock experience.

**Dash to Dock**

Provides a persistent application dock with configurable position, size, transparency, and visibility.

**Dash to Panel**

Combines the application dock and top bar into a single desktop panel.

**Floating Dock**

Provides a floating dock appearance on supported GNOME Shell versions.

**Dock from Dash**

Offers alternative dock behavior by exposing the GNOME Dash outside the Activities Overview.

Extension availability and compatibility vary across GNOME versions.

Do not enable multiple extensions that control the same dock component simultaneously.

# 🗁 Configuring the Ubuntu Dock

The Ubuntu Dock can be configured using `gsettings`.

First, inspect available settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Read a setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Set the dock position to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Set the dock position to the right:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'RIGHT'
```

Set the dock position to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Set the dock icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 40
```

The icon size is measured in pixels.

# 🗁 Configuring Dock Visibility

The dock can be configured to remain visible or hide automatically.

Enable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
```

Disable auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide false
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed true
```

Enable intelligent auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

Disable intelligent auto-hide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide false
```

Enable auto-hide in fullscreen:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen true
```

Disable auto-hide in fullscreen:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen false
```

The exact interaction between `dock-fixed`, `autohide`, and `intellihide` depends on the extension implementation and version.

# 🗁 Configuring Dock Transparency

The dock background can use different transparency modes.

Inspect the current transparency mode:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Available modes commonly include:

* `DEFAULT`
* `FIXED`
* `DYNAMIC`

Set dynamic transparency:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'DYNAMIC'
```

Set fixed transparency:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'FIXED'
```

Set the default transparency behavior:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock transparency-mode 'DEFAULT'
```

Adjust background opacity when supported:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock background-opacity 0.5
```

The value is typically between `0.0` and `1.0`.

# 🗁 Configuring Dock Running Application Indicators

The dock can display visual indicators for running applications.

Inspect the relevant settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -E 'running|backlit|dot'
```

The following settings may be available depending on the installed Ubuntu Dock or Dash to Dock version.

Show running applications:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

Hide running application indicators:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running false
```

This setting controls the running-application indicator behavior. It does not necessarily remove application icons from the dock.

# 🗁 Hide or Show Running-App Indicator Dots

Some Ubuntu Dock versions provide additional settings for customizing running application dots.

Enable custom running-dot appearance:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots true
```

Set the running-dot color to transparent:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color '#00000000'
```

Set the running-dot border width:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width 0
```

To restore a visible running-dot appearance, use a visible color and a suitable border width.

For example:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color '#ffffff'
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width 1
```

These custom-theme settings are not available in every version. Check the installed schema before using them.

# 🗁 Hide or Show Running-App Highlight Shadows

Some Ubuntu Dock versions support a running application backlight effect through the `unity-backlit-items` setting.

Disable the running application backlight:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items false
```

Enable the running application backlight:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items true
```

This setting controls the background highlight associated with running application icons.

It is separate from the running-dot color and border settings.

# 🗁 Configuring the Top Bar

The GNOME top bar is managed by GNOME Shell and can be modified through compatible extensions.

Common top bar customization features include:

* Hiding or showing the clock.
* Changing clock format.
* Modifying the Activities indicator.
* Adding system monitoring information.
* Displaying additional status indicators.
* Changing panel appearance.
* Adjusting top bar transparency.

GNOME Tweaks can manage some desktop appearance settings, while extensions such as Just Perfection provide additional interface controls.

# 🗁 Just Perfection for Top Bar Customization

Just Perfection provides controls for modifying GNOME Shell interface components.

Depending on the installed version, it may allow you to:

* Hide the top panel.
* Hide the Activities button.
* Hide the application menu.
* Hide the clock.
* Hide workspace indicators.
* Adjust overview behavior.
* Customize interface spacing.

Install it through Extension Manager or the GNOME Extensions website.

After installation:

1. Open Extension Manager.
2. Locate Just Perfection.
3. Enable the extension.
4. Open its preferences.
5. Customize the required interface elements.

Some controls may differ between GNOME Shell releases.

# 🗁 Clock and Calendar Customization

GNOME displays the date and time in the top bar.

The clock can be customized through system settings and supported extensions.

Enable the date in the top bar:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
```

Disable the date:

```bash
gsettings set org.gnome.desktop.interface clock-show-date false
```

Show seconds:

```bash
gsettings set org.gnome.desktop.interface clock-show-seconds true
```

Hide seconds:

```bash
gsettings set org.gnome.desktop.interface clock-show-seconds false
```

Enable weekday display:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

Disable weekday display:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday false
```

# 🗁 System Tray and Application Indicators

Some desktop applications continue running in the background and expose status icons through the system tray.

Examples include:

* Messaging applications.
* Cloud synchronization clients.
* Clipboard managers.
* Download managers.
* Background utilities.

Ubuntu commonly provides AppIndicator support through:

```text
ubuntu-appindicators@ubuntu.com
```

List indicator-related extensions:

```bash
gnome-extensions list | grep -i indicator
```

Inspect the Ubuntu AppIndicator extension:

```bash
gnome-extensions info ubuntu-appindicators@ubuntu.com
```

Enable AppIndicator support:

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

Disable AppIndicator support:

```bash
gnome-extensions disable ubuntu-appindicators@ubuntu.com
```

If the extension is not installed, the command cannot enable it. Install a compatible package or extension for the current Ubuntu release.

# 🗁 Hide or Show All AppIndicator Icons

If you want to hide all application indicator icons while keeping the applications running, disable the AppIndicator extension:

```bash
gnome-extensions disable ubuntu-appindicators@ubuntu.com
```

To show them again:

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

This disables the extension's tray integration. It does not terminate the background applications.

If the change is not reflected immediately, restart the desktop session.

On X11, you can sometimes restart GNOME Shell using:

1. Press `Alt + F2`.
2. Enter `r`.
3. Press Enter.

On Wayland, log out and log back in.

# 🗁 Hide an Individual Application Tray Icon

If you want to hide only one application's tray icon, first check the application's own preferences.

Look for options such as:

* Show tray icon.
* Show status icon.
* Minimize to tray.
* Start minimized.
* Display notification area icon.

Disable the relevant option.

This is preferable to disabling the entire AppIndicator extension when you only want to hide one application's icon.

Not every application provides individual tray icon controls.

# 🗁 Monitoring System Resources in the Top Bar

System monitoring extensions can display live hardware information in the top bar.

For example, Vitals can display:

* CPU usage.
* Memory usage.
* CPU temperature.
* Network throughput.
* Disk activity.
* GPU information, when supported.

Install hardware sensor utilities:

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

The information available to GNOME extensions depends on the hardware sensors and system configuration.

# 🗁 Managing Dock and Top Bar Extensions

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Enable an extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

Disable an extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Inspect extension information:

```bash
gnome-extensions info EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

# 🗁 Backing Up Dock Configuration

Before making major changes, back up the dock settings.

Export the Dash to Dock configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ > ubuntu-dock-settings.ini
```

Restore the configuration:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ < ubuntu-dock-settings.ini
```

This backup covers the specified dconf path. It does not back up installed extensions or their files.

# 🗁 Resetting Dock Configuration

To reset the Dash to Dock configuration to its default values:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets settings under that dconf path.

It does not uninstall the dock extension.

# 🗁 Troubleshooting Dock and Top Bar Problems

Common problems include:

* Dock disappearing unexpectedly.
* Dock auto-hide not working.
* Running application indicators missing.
* Top bar elements disappearing.
* Application tray icons not appearing.
* Extension settings not applying.
* Dock conflicts after installing another extension.

Use the following troubleshooting process.

**Check enabled extensions:**

```bash
gnome-extensions list --enabled
```

**Check the dock extension:**

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

**Check whether the dock schema exists:**

```bash
gsettings list-schemas | grep dash-to-dock
```

**Inspect a specific setting:**

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
```

**Inspect GNOME Shell logs:**

```bash
journalctl -b /usr/bin/gnome-shell
```

**Inspect the user journal:**

```bash
journalctl --user -b
```

If an extension causes a problem, disable it and test the desktop again.

Avoid resetting the entire GNOME configuration when only one extension setting is responsible for the issue.

# 🗁 Practical Lab: Customize the Ubuntu Dock

**Objective:** Configure the dock for a development workstation.

Perform the following steps:

1. Inspect the available Dash to Dock settings.
2. Move the dock to the bottom of the screen.
3. Set the icon size to 40 pixels.
4. Enable intelligent auto-hide.
5. Configure the transparency mode.
6. Inspect running application indicators.
7. Disable the running application backlight if supported.
8. Verify that running applications remain accessible.

Example commands:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'

gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 40

gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true

gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items false
```

Some settings may not exist in every Ubuntu Dock version. Check the schema before applying optional settings.

# 🗁 Practical Lab: Customize the Top Bar

**Objective:** Create a cleaner top bar.

1. Install Just Perfection through Extension Manager.
2. Enable the extension.
3. Open its preferences.
4. Hide unnecessary top bar elements.
5. Configure the clock display.
6. Verify that Quick Settings and required system indicators remain accessible.

# 🗁 Practical Lab: Manage Application Indicators

**Objective:** Control background application tray icons.

1. Check whether AppIndicator support is installed.
2. Inspect its extension status.
3. Disable the extension.
4. Observe the tray icons.
5. Enable the extension again.
6. Test individual application preferences for controlling tray visibility.

Commands:

```bash
gnome-extensions list | grep -i indicator
```

```bash
gnome-extensions disable ubuntu-appindicators@ubuntu.com
```

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

# 🗁 Best Practices

* Prefer Ubuntu's built-in dock implementation when using the default Ubuntu desktop.
* Avoid enabling multiple dock extensions simultaneously.
* Check extension compatibility with the installed GNOME Shell version.
* Back up configuration before major changes.
* Use individual application preferences to hide individual tray icons.
* Avoid disabling AppIndicator support if background applications depend on tray interaction.
* Test dock settings individually.
* Keep GNOME Extensions updated.
* Use GNOME Shell logs to investigate extension failures.

# 🗁 Knowledge Check

1. Which GNOME Shell extension provides the Ubuntu Dock?
2. What is the difference between GNOME Dash and Ubuntu Dock?
3. Which command lists enabled GNOME Extensions?
4. Which setting controls dock icon size?
5. How can you enable intelligent dock auto-hide?
6. What is AppIndicator support used for?
7. How can you hide all AppIndicator icons without terminating applications?
8. How can you hide an individual application's tray icon?
9. Which command backs up the Dash to Dock configuration?
10. How can you reset the Dash to Dock configuration?

# 🗁 Key Takeaways

* Ubuntu Dock is based on GNOME Shell's Dash to Dock functionality.
* Dock configuration is commonly managed through the `org.gnome.shell.extensions.dash-to-dock` schema.
* GNOME Extensions can customize dock and top bar behavior.
* AppIndicator support provides tray integration for compatible applications.
* Running application dots and backlight effects are separate visual features.
* GNOME Shell extensions must be compatible with the installed GNOME version.
* Backing up dconf settings makes configuration changes easier to reverse.

# 🗁 Further Reading

* GNOME Extensions: <https://extensions.gnome.org/>
* GNOME Shell: <https://gitlab.gnome.org/GNOME/gnome-shell>
* Dash to Dock: <https://github.com/micheleg/dash-to-dock>
* GNOME Desktop Documentation: <https://help.gnome.org/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
* GNOME Settings and dconf: <https://help.gnome.org/admin/system-admin-guide/>
