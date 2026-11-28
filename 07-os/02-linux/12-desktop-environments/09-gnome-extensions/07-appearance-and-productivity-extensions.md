# Appearance and Productivity Extensions in Ubuntu

GNOME Extensions allow users to customize the visual appearance and improve the productivity of the GNOME desktop environment.

Appearance extensions modify interface elements such as the top bar, Activities Overview, application grid, and desktop panels. Productivity extensions introduce features that improve window management, clipboard access, workspace organization, application launching, and everyday workflows.

This document explores useful appearance and productivity extensions, their configuration, and practical ways to integrate them into an Ubuntu desktop.

# 🗁 Understanding Appearance Extensions

Appearance extensions modify the visual presentation or behavior of GNOME Shell.

Common customization areas include:

* Top bar appearance.
* Activities Overview layout.
* Application grid.
* Application dock.
* Desktop panels.
* Interface spacing.
* Window animations.
* Background blur.
* Shell theme integration.
* Workspace indicators.

Appearance extensions can complement GTK themes, icon themes, cursor themes, and wallpaper customization.

# 🗁 Just Perfection

**Purpose:** Customize GNOME Shell interface elements.

Just Perfection provides controls for showing, hiding, and adjusting various GNOME Shell components.

Depending on the installed version, it can customize:

* Activities button.
* Application menu.
* Top bar.
* Clock.
* Workspace indicators.
* Application grid.
* Search interface.
* Dash visibility.
* Overview behavior.
* Interface spacing.
* Animation behavior.

**Installation:**

1. Open Extension Manager.
2. Search for `Just Perfection`.
3. Install the compatible extension.
4. Enable it.
5. Open its preferences.
6. Configure the interface elements you want to customize.

Just Perfection is useful for creating a minimal GNOME desktop without manually modifying GNOME Shell source files.

# 🗁 Blur My Shell

**Purpose:** Add blur effects to GNOME Shell interface components.

Blur My Shell provides visual blur effects for supported desktop elements.

Depending on the version, it can customize:

* Top bar.
* Activities Overview.
* Application grid.
* Dash.
* Overview background.
* Lock screen.

**Configuration:**

1. Install Blur My Shell through Extension Manager.
2. Enable the extension.
3. Open its preferences.
4. Select the interface components to customize.
5. Adjust blur intensity and other available effects.
6. Test the appearance under normal desktop usage.

Blur effects can increase graphical rendering workload. Use moderate settings if desktop responsiveness is important.

# 🗁 User Themes

**Purpose:** Apply custom GNOME Shell themes.

The User Themes extension allows compatible custom GNOME Shell themes to be applied.

It is especially useful when customizing:

* Top bar appearance.
* Activities Overview.
* Application grid.
* Shell menus.
* GNOME Shell interface elements.

A typical configuration workflow is:

1. Install the User Themes extension.
2. Enable it.
3. Install a compatible GNOME Shell theme.
4. Open GNOME Tweaks.
5. Navigate to the Appearance section.
6. Select the installed Shell theme.

The extension only enables Shell theme selection. It does not install themes automatically.

# 🗁 Customizing the GNOME Top Bar

Several extensions provide additional top bar customization.

Examples include:

* Just Perfection for hiding or showing interface elements.
* Vitals for displaying hardware statistics.
* Workspace Indicator for workspace navigation.
* Clock-related extensions for additional clock formats.
* AppIndicator support for application tray icons.

Avoid installing several extensions that modify the same top bar components unless their compatibility is established.

# 🗁 Vitals

**Purpose:** Display hardware and system information in the top bar.

Vitals provides system monitoring information directly in the GNOME interface.

Depending on available sensors and extension support, it can display:

* CPU utilization.
* CPU temperature.
* Memory usage.
* Network activity.
* Disk activity.
* Fan speed.
* GPU information.

Install sensor utilities:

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

After installing Vitals:

1. Enable the extension.
2. Open its preferences.
3. Select the sensors to display.
4. Configure the update interval.
5. Adjust the top bar presentation.

Not all hardware exposes every sensor. GPU temperature and fan information depend on hardware drivers and sensor support.

# 🗁 Productivity Extensions

Productivity extensions improve common desktop workflows.

They can help with:

* Managing application windows.
* Switching between workspaces.
* Arranging multiple windows.
* Accessing clipboard history.
* Launching applications.
* Preventing unwanted screen suspension.
* Monitoring background processes.
* Reducing repetitive interactions.

# 🗁 Tiling Assistant

**Purpose:** Improve window tiling and management.

Tiling Assistant enhances GNOME's built-in window snapping functionality.

Features may include:

* Snapping windows into predefined areas.
* Arranging windows into multiple sections.
* Resizing adjacent tiled windows.
* Keyboard shortcuts for window placement.
* Configurable tiling layouts.

**Installation and configuration:**

1. Open Extension Manager.
2. Search for `Tiling Assistant`.
3. Install a compatible version.
4. Enable the extension.
5. Open its preferences.
6. Review available keyboard shortcuts.
7. Configure the desired tiling behavior.

Example development workspace:

* Code editor on the left.
* Browser on the right.
* Terminal in a separate workspace.
* Documentation in another window.

Tiling Assistant is especially useful when working with multiple applications simultaneously.

# 🗁 Auto Move Windows

**Purpose:** Automatically assign applications to specific workspaces.

Auto Move Windows can place selected applications into predefined workspaces when they launch.

Example workspace organization:

| Workspace | Applications |
|---|---|
| Workspace 1 | Browser and documentation |
| Workspace 2 | Code editor and IDE |
| Workspace 3 | Terminal and system tools |
| Workspace 4 | Communication applications |

**Configuration:**

1. Install Auto Move Windows.
2. Enable the extension.
3. Open its preferences.
4. Add an application rule.
5. Select the target workspace.
6. Launch the application to test the rule.

Application matching and workspace behavior can vary depending on the extension version and GNOME Shell release.

# 🗁 Workspace Indicator

**Purpose:** Provide workspace navigation from the top bar.

Workspace Indicator displays workspace information and provides a convenient way to switch between workspaces.

Useful features may include:

* Displaying the active workspace.
* Switching between workspaces.
* Showing workspace names.
* Providing quick workspace navigation.

It is useful for users who regularly separate development, browsing, communication, and administrative tasks.

# 🗁 Clipboard Indicator

**Purpose:** Maintain clipboard history.

Clipboard Indicator provides quick access to previously copied text.

Depending on its version, features can include:

* Clipboard history.
* Search through copied entries.
* Pinned clipboard items.
* Configurable history limits.
* Quick access from the top bar.

**Typical workflow:**

1. Install Clipboard Indicator.
2. Enable the extension.
3. Open its preferences.
4. Configure the history limit.
5. Copy several text entries.
6. Open the clipboard menu.
7. Select a previously copied entry.

Clipboard history should be treated as potentially sensitive data. Avoid retaining passwords, authentication tokens, private keys, and confidential information.

# 🗁 Caffeine

**Purpose:** Temporarily prevent automatic idle behavior.

Caffeine helps prevent the desktop from automatically becoming idle during activities that require the screen to remain available.

Useful situations include:

* Presentations.
* Long-running downloads.
* Watching videos.
* Reading technical documentation.
* Monitoring background operations.
* Running demonstrations.

Install and enable Caffeine through Extension Manager.

Depending on the extension version, it may provide a top bar indicator or quick-settings control.

Caffeine changes idle behavior while active; it does not replace system power-management configuration.

# 🗁 Application Launchers and Search Enhancements

GNOME provides application search through the Activities Overview.

Additional extensions can improve application launching and command access.

Common features include:

* Application search enhancements.
* Custom application shortcuts.
* Quick command execution.
* Keyboard-driven application launching.
* Search providers for additional information.

Before installing a search-related extension, check whether its functionality overlaps with GNOME's built-in search providers.

# 🗁 Customizing Extension Shortcuts

Some productivity extensions provide configurable keyboard shortcuts.

A good shortcut configuration should:

* Avoid conflicts with existing GNOME shortcuts.
* Use consistent key combinations.
* Prefer keyboard-driven operations for frequent actions.
* Keep less frequently used actions accessible through menus.

GNOME keyboard shortcuts can be reviewed through:

**Settings → Keyboard → View and Customize Shortcuts**

Extension-specific shortcuts are usually configured through the extension's preferences.

# 🗁 Combining Appearance and Productivity Extensions

Extensions can be combined to create a customized desktop workflow.

Example configuration:

| Extension | Category | Purpose |
|---|---|---|
| Just Perfection | Appearance | Customize GNOME Shell elements |
| Blur My Shell | Appearance | Add visual blur effects |
| User Themes | Appearance | Apply custom Shell themes |
| Vitals | Monitoring | Display hardware statistics |
| Tiling Assistant | Productivity | Arrange application windows |
| Auto Move Windows | Productivity | Organize applications by workspace |
| Clipboard Indicator | Productivity | Access clipboard history |
| Caffeine | Productivity | Prevent unwanted idle behavior |
| Workspace Indicator | Productivity | Navigate workspaces |

Install and configure extensions individually. This makes it easier to identify conflicts and troubleshoot unexpected behavior.

# 🗁 Extension Compatibility and Performance

GNOME Extensions execute as part of the desktop shell environment. Poorly maintained or incompatible extensions can cause interface problems.

Consider the following factors:

**GNOME Shell Compatibility**

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

**Extension Status**

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

**Extension Information**

Inspect an extension:

```bash
gnome-extensions info EXTENSION_UUID
```

**Performance Considerations**

* Avoid unnecessary visual effects.
* Use reasonable monitoring update intervals.
* Limit the number of continuously active extensions.
* Disable extensions that are no longer needed.
* Prefer actively maintained extensions.
* Check resource usage when the desktop becomes unresponsive.

# 🗁 Managing Extension Preferences

Open Extension Manager:

```bash
extension-manager
```

From the graphical interface, you can:

* Browse extensions.
* Install extensions.
* Enable or disable extensions.
* Open extension preferences.
* Update extensions.
* Remove extensions.

You can also manage extension activation from the terminal.

Enable an extension:

```bash
gnome-extensions enable EXTENSION_UUID
```

Disable an extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

# 🗁 Troubleshooting Appearance and Productivity Extensions

Common problems include:

* Blur effects not appearing.
* Shell themes not applying.
* Window tiling shortcuts not working.
* Applications opening in unexpected workspaces.
* Clipboard history not updating.
* Top bar indicators disappearing.
* GNOME Shell becoming unstable.
* Extension preferences failing to load.

Use the following troubleshooting steps.

**Check GNOME Shell version:**

```bash
gnome-shell --version
```

**List enabled extensions:**

```bash
gnome-extensions list --enabled
```

**Inspect an extension:**

```bash
gnome-extensions info EXTENSION_UUID
```

**Disable a problematic extension:**

```bash
gnome-extensions disable EXTENSION_UUID
```

**Inspect GNOME Shell logs:**

```bash
journalctl -b /usr/bin/gnome-shell
```

**Inspect the user journal:**

```bash
journalctl --user -b
```

If a problem started immediately after installing an extension, disable that extension and test the desktop again.

On X11, GNOME Shell may sometimes be restarted with `Alt + F2`, followed by `r` and Enter.

On Wayland, log out and log back in when a Shell restart is required.

# 🗁 Practical Lab: Create a Customized GNOME Desktop

**Objective:** Configure the appearance of GNOME Shell.

Perform these steps:

1. Install Just Perfection.
2. Install Blur My Shell.
3. Install User Themes.
4. Enable the extensions.
5. Customize the top bar.
6. Configure the Activities Overview.
7. Apply a compatible GNOME Shell theme.
8. Compare the desktop before and after customization.

# 🗁 Practical Lab: Create a Developer Workspace

**Objective:** Improve development productivity with GNOME Extensions.

Perform these steps:

1. Install Tiling Assistant.
2. Install Auto Move Windows.
3. Install Clipboard Indicator.
4. Install Workspace Indicator.
5. Configure application workspace rules.
6. Assign useful keyboard shortcuts.
7. Arrange a code editor and browser side by side.
8. Test clipboard history.
9. Switch between workspaces.
10. Evaluate the workflow during normal development tasks.

# 🗁 Practical Lab: Monitor System Resources

**Objective:** Display hardware information in the GNOME top bar.

1. Install `lm-sensors`.
2. Detect available hardware sensors.
3. Install Vitals.
4. Enable the extension.
5. Select CPU and memory information.
6. Configure the update interval.
7. Compare the extension's readings with command-line tools.

Useful commands:

```bash
sensors
```

```bash
free -h
```

```bash
top
```

# 🗁 Best Practices

* Install extensions from trusted sources.
* Check compatibility with the installed GNOME Shell version.
* Install only extensions that provide useful functionality.
* Avoid overlapping extensions.
* Configure visual effects according to hardware capabilities.
* Use keyboard shortcuts consistently.
* Keep extension preferences simple and manageable.
* Disable extensions when diagnosing desktop problems.
* Back up important configuration before major changes.
* Review extension maintenance and update history.

# 🗁 Knowledge Check

1. What is the purpose of Just Perfection?
2. Which extension provides blur effects for GNOME Shell?
3. What does the User Themes extension enable?
4. Which extension improves window tiling?
5. How can Auto Move Windows improve workspace organization?
6. What is the purpose of Clipboard Indicator?
7. How does Caffeine help during presentations?
8. Which extension can display CPU and memory statistics?
9. How can you inspect the status of an installed extension?
10. Why should visual effects be configured according to hardware capabilities?

# 🗁 Key Takeaways

* Appearance extensions customize GNOME Shell interface components.
* Productivity extensions improve window management, workspace organization, and application workflows.
* Just Perfection, Blur My Shell, and User Themes provide appearance customization.
* Tiling Assistant and Auto Move Windows improve window organization.
* Clipboard Indicator and Caffeine provide useful productivity features.
* Vitals provides system monitoring information in the top bar.
* Extension compatibility and performance should be considered before installation.

# 🗁 Further Reading

* GNOME Extensions: <https://extensions.gnome.org/>
* GNOME Shell: <https://gitlab.gnome.org/GNOME/gnome-shell>
* Just Perfection: <https://gitlab.gnome.org/jrahmatzadeh/just-perfection>
* Blur My Shell: <https://github.com/aunetx/blur-my-shell>
* GNOME Shell Extensions Development: <https://gjs.guide/extensions/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
