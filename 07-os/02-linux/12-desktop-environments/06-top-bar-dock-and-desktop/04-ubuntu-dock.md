# Ubuntu Dock

The Ubuntu Dock is a graphical application launcher and task management panel integrated into the Ubuntu GNOME desktop.

It provides quick access to favorite applications, running applications, mounted devices, and the application grid.

Ubuntu uses a customized GNOME Shell experience that includes a dock based on GNOME Shell's Dash functionality.

The dock makes it easier to launch applications, switch between running programs, and manage frequently used desktop applications.

# 🗁 Understanding the Ubuntu Dock

The Ubuntu Dock is typically displayed along the left edge of the desktop.

Its main functions include:

* Launching favorite applications.
* Switching between running applications.
* Displaying running application indicators.
* Opening the application grid.
* Accessing mounted drives and removable devices.
* Supporting drag-and-drop operations.
* Providing quick access to frequently used applications.

The dock can be configured to appear on different screen edges and can be customized through Ubuntu settings.

# 🗁 Understanding Dock Components

A typical Ubuntu Dock contains several types of items.

| Component | Purpose |
|---|---|
| Application icons | Launch installed applications |
| Running indicators | Identify applications currently running |
| Favorite applications | Provide persistent shortcuts |
| Application grid icon | Open the installed applications overview |
| Mounted device icons | Access connected storage devices |

The exact appearance depends on the Ubuntu release, installed extensions, and user configuration.

# 🗁 Favorite Applications

Favorite applications remain visible in the dock even when they are not running.

This makes the dock function as an application launcher.

To add an application to favorites:

1. Open the Activities overview.
2. Search for the application.
3. Right-click its icon.
4. Select **Add to Favorites**.

Alternatively, launch the application and right-click its dock icon to access the available application actions.

To remove an application from favorites:

1. Right-click its dock icon.
2. Select **Remove from Favorites**.

Removing an application from favorites does not uninstall it.

# 🗁 Launching Applications from the Dock

Click an application icon to launch it.

If the application is already running, clicking its icon usually brings its existing window to the foreground.

Some applications may have multiple open windows.

Depending on the dock configuration, clicking an application icon can display its available windows or switch between them.

# 🗁 Understanding Running Applications

The dock distinguishes between favorite applications and currently running applications.

An application can be:

* A favorite application that is not running.
* A running application that is not a favorite.
* A favorite application that is currently running.

Running applications generally display a visual indicator beside their icons.

These indicators help users identify which applications are active.

# 🗁 Understanding Running-App Indicator Dots

Ubuntu Dock can display small dots or other visual indicators beside application icons to identify running applications.

Depending on the Dock theme and configuration, these indicators may appear as:

* Small dots.
* Multiple dots for applications with multiple windows.
* Colored indicators.
* Highlighted application icons.
* Backlight or shadow effects.

These indicators are visual decorations. Hiding them does not necessarily hide the application icons or stop the applications.

# 🗁 Hide or Show Running-App Indicator Dots

Ubuntu Dock provides GSettings options for customizing running-application indicators.

The following commands customize the running dots while keeping application icons visible.

**Hide the indicator dots:**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots true
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color '#00000000'
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width 0
```

These settings enable custom running-dot styling, make the dot color fully transparent, and set the border width to zero.

**Restore the default indicator appearance:**

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width
gsettings reset org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots
```

Resetting these keys restores their default values rather than forcing a particular color or indicator style.

**Important:** These keys are associated with particular Dash-to-Dock implementations and versions. If a command reports that a key does not exist, inspect the available keys before applying the customization.

List the available Dock settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Check a specific setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots
```

# 🗁 Hide or Show the Running-App Highlight Shadow

Ubuntu Dock can apply a backlight or highlight effect to running applications.

This effect visually distinguishes active application icons from inactive ones.

The `unity-backlit-items` setting controls this effect in Dock versions that support it.

**Hide the running-app highlight or backlight:**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items false
```

**Restore the running-app highlight:**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items true
```

This setting controls the backlight effect when supported by the active Dock theme.

If the setting is unavailable, inspect the installed schema and its available keys.

# 🗁 Hide or Show Running Applications in the Dock

There is an important difference between hiding running-application indicators and hiding running applications themselves.

* Hiding indicator dots removes the visual running markers.
* Hiding highlight effects removes the visual backlight.
* Hiding running applications removes their icons from the Dock's running-application display.

The `show-running` setting controls whether running applications are displayed in the Dock in implementations that provide this option.

**Hide running applications:**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running false
```

**Show running applications:**

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

This setting affects the Dock's running-application display. Favorite application shortcuts can remain visible independently.

The behavior may vary with the Ubuntu Dock version and its implementation.

# 🗁 Understanding the Application Grid

The application grid provides access to installed graphical applications.

In Ubuntu, the Show Applications icon is usually displayed near the bottom of the dock.

Clicking it opens the application grid.

The application grid allows users to:

* Browse installed applications.
* Search for applications.
* Launch programs.
* Navigate between application pages.

The application grid and the dock serve different purposes:

| Feature | Ubuntu Dock | Application Grid |
|---|---|---|
| Main purpose | Quick launching and switching | Browse installed applications |
| Favorite shortcuts | Yes | No persistent dock-style shortcuts |
| Running indicators | Yes | Not its primary purpose |
| Application search | Limited | Integrated search |
| Application organization | Dock icon order | Application grid layout |

# 🗁 Dock and Mounted Devices

The Ubuntu Dock can display mounted storage devices.

Examples include:

* USB flash drives.
* External hard disks.
* Mounted disk partitions.
* Other supported removable storage devices.

Clicking a device icon can open it in the file manager.

The exact behavior depends on GNOME Shell and the file manager integration.

# 🗁 Managing the Ubuntu Dock Through Settings

Ubuntu provides graphical dock configuration options.

Open:

**Settings → Ubuntu Desktop → Dock**

The exact navigation labels may vary between Ubuntu releases.

Depending on the installed version, available options can include:

* Dock position.
* Icon size.
* Auto-hide behavior.
* Panel mode.
* Dock appearance.
* Multiple monitor behavior.

Some advanced options may require GNOME Extensions or GSettings.

# 🗁 Inspecting Ubuntu Dock Configuration

Ubuntu Dock configuration is commonly exposed through the `org.gnome.shell.extensions.dash-to-dock` GSettings schema.

List available settings:

```bash
gsettings list-schemas | grep dash-to-dock
```

Inspect available keys:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Read the current dock position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Read the current icon size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Read the current favorite application list:

```bash
gsettings get org.gnome.shell favorite-apps
```

The schema and individual keys depend on the installed extension version.

# 🗁 Managing Favorite Applications with GSettings

GNOME stores favorite application identifiers in the `favorite-apps` setting.

Inspect the current favorites:

```bash
gsettings get org.gnome.shell favorite-apps
```

The output contains desktop application identifiers, for example:

```text
['firefox_firefox.desktop', 'org.gnome.Nautilus.desktop', 'org.gnome.Terminal.desktop']
```

The actual identifiers depend on the installed applications and packaging format.

You can modify favorites through the graphical interface or GSettings.

When editing the list through the command line, preserve the existing entries if you want to keep them.

# 🗁 Restore the Default Ubuntu Dock Settings

If you have made several Dock customizations and want to restore the default configuration, you can reset the Dash-to-Dock configuration through Dconf.

**STEP 1: OPEN TERMINAL**

Press:

```text
Ctrl + Alt + T
```

**STEP 2: RESET THE DOCK CONFIGURATION**

Run:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets all settings stored under the Dash-to-Dock configuration path, including custom appearance settings, icon size, position, and other Dock preferences stored there.

It does not uninstall the Dock extension or remove your installed applications.

**STEP 3: RESTART THE DESKTOP SESSION**

Log out of Ubuntu and log back in.

This is the most reliable way to reload GNOME Shell and apply the restored settings.

**Important:** This command resets the entire configuration path, not just the appearance settings. Any custom Dock preferences stored under that path will also be reset.

# 🗁 Restarting the Ubuntu Dock

If the dock becomes unresponsive, restarting GNOME Shell components may help.

The available recovery method depends on the display session.

**On X11:**

Press:

```text
Alt + F2
```

Enter:

```text
r
```

Press Enter.

This restarts GNOME Shell without logging out.

**On Wayland:**

The GNOME Shell restart shortcut is not supported in the same way.

Save your work and log out, then log in again to restart the desktop session.

# 🗁 Troubleshooting Ubuntu Dock Problems

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Dock is missing | Extension disabled or Shell configuration problem | Inspect GNOME extensions |
| Dock icons are too large | Incorrect icon size setting | Adjust dock icon size |
| Favorite icon disappears | Application removed from favorites | Add it again |
| Dock does not respond | GNOME Shell or extension issue | Restart the desktop session |
| Dock appears on the wrong side | Incorrect dock position | Change dock position |
| Application does not launch | Invalid desktop entry or missing application | Inspect the application installation |
| Dock does not hide | Auto-hide configuration or extension conflict | Review dock settings |
| Running dots remain visible | Custom indicator settings unavailable or unsupported | Inspect the GSettings schema |
| Running-app shadow remains visible | Active Dock theme does not use the configured key | Check theme compatibility |
| Running applications remain visible | Running-application display is enabled | Check `show-running` |
| Dock appearance does not reset | Desktop session has not reloaded | Log out and log in again |

Inspect enabled GNOME extensions:

```bash
gnome-extensions list --enabled
```

Inspect the Ubuntu Dock extension:

```bash
gnome-extensions list | grep -i dash-to-dock
```

Check the dock configuration schema:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Inspect recent GNOME Shell messages:

```bash
journalctl --user -b | grep -i gnome-shell
```

# 🗁 Practical Lab

**Objective:** Explore and customize the Ubuntu Dock.

**STEP 1: IDENTIFY THE DOCK**

1. Locate the dock on the desktop.
2. Identify the favorite application icons.
3. Identify the Show Applications icon.
4. Observe which applications display running indicators.

**STEP 2: ADD AN APPLICATION TO FAVORITES**

1. Open the Activities overview.
2. Search for an installed application.
3. Right-click its icon.
4. Select **Add to Favorites**.
5. Verify that the application appears in the dock.

**STEP 3: REMOVE AN APPLICATION FROM FAVORITES**

1. Right-click a favorite application.
2. Select **Remove from Favorites**.
3. Verify that the icon disappears from the dock.
4. Confirm that the application remains installed.

**STEP 4: INSPECT DOCK SETTINGS**

Open:

**Settings → Ubuntu Desktop → Dock**

Explore the available configuration options.

**STEP 5: INSPECT GSETTINGS**

Run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Then run:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

**STEP 6: INSPECT FAVORITE APPLICATIONS**

Run:

```bash
gsettings get org.gnome.shell favorite-apps
```

Identify the desktop application identifiers associated with your favorite applications.

**STEP 7: CUSTOMIZE RUNNING-APP INDICATORS**

First inspect whether the relevant keys are available:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -E 'running-dots|customize-running'
```

If supported, hide the running dots:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots true
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-color '#00000000'
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-running-dots-border-width 0
```

Observe whether the running indicators disappear while the application icons remain visible.

**STEP 8: CUSTOMIZE THE RUNNING-APP HIGHLIGHT**

If the setting is available, hide the backlight:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items false
```

Restore it:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock unity-backlit-items true
```

**STEP 9: TEST RUNNING-APPLICATION VISIBILITY**

Hide running applications:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running false
```

Restore running applications:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

Observe how this differs from hiding only the indicator dots.

**STEP 10: RESTORE DEFAULT DOCK SETTINGS**

Reset the Dock configuration:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

Log out and log in again.

Verify that the Dock has returned to its default configuration.

# 🗁 Knowledge Check

1. What is the primary purpose of the Ubuntu Dock?
2. Which GNOME component provides the foundation for the Ubuntu Dock?
3. What is the difference between a favorite application and a running application?
4. Does removing an application from favorites uninstall it?
5. What is the purpose of the Show Applications icon?
6. Which GSettings schema commonly controls Ubuntu Dock settings?
7. Which GSettings key stores favorite application identifiers?
8. How can you inspect available dock configuration keys?
9. What is the difference between hiding running-app dots and hiding running applications?
10. Which setting controls the running-app backlight effect when supported?
11. How can you hide running applications from the Dock?
12. Which Dconf command resets the entire Dash-to-Dock configuration path?
13. Why should you inspect available GSettings keys before changing advanced Dock settings?
14. Why does restarting GNOME Shell differ between X11 and Wayland?

# 🗁 Key Takeaways

* Ubuntu Dock is an application launcher and task management panel.
* It is based on GNOME Shell's Dash functionality.
* Favorite applications remain available as persistent shortcuts.
* Running indicators help identify active applications.
* Indicator dots and highlight shadows can be customized independently of application visibility.
* The `show-running` setting controls running-application visibility in supported Dock implementations.
* The application grid provides access to installed graphical applications.
* Ubuntu Dock settings are commonly exposed through GSettings.
* Dconf can reset the entire Dock configuration path.
* Dock customization is available through Ubuntu Desktop settings and supported GNOME extensions.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Shell](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Dash to Dock](https://github.com/micheleg/dash-to-dock)
* [GNOME GSettings](https://developer.gnome.org/gio/stable/GSettings.html)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
