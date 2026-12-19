# Dock and Top Bar Issues

The GNOME desktop provides several interface components that help users access applications, manage windows, monitor system activity, and control desktop settings.

Two important components are:

* **Top Bar:** Displays the Activities button, clock, calendar, system indicators, and quick settings.
* **Dock:** Provides access to favorite applications and running applications.

Ubuntu uses a customized GNOME desktop that includes the Ubuntu Dock and additional desktop integrations.

Problems with these components can affect everyday desktop usability.

Common symptoms include:

* Dock disappears unexpectedly.
* Dock does not autohide.
* Dock remains visible over fullscreen applications.
* Dock icons disappear or become duplicated.
* Top Bar disappears.
* Clock or system indicators are missing.
* Quick Settings does not open.
* Dock or Top Bar becomes unresponsive.
* Customization settings do not take effect.
* GNOME Shell displays visual glitches after an extension update.

This document explains how to diagnose and repair common Dock and Top Bar problems using GNOME settings, extension management, configuration inspection, and system logs.

# 🗁 Understanding the Ubuntu Dock and GNOME Top Bar

### 🖆 Ubuntu Dock

Ubuntu Dock is a GNOME Shell extension that provides an application launcher and task-management interface.

It commonly supports:

* Favorite application shortcuts.
* Running application indicators.
* Application launching.
* Application switching.
* Window previews.
* Autohide behavior.
* Intelligent hiding.
* Screen-edge positioning.
* Dock size customization.
* Multiple-monitor behavior.

The Ubuntu Dock extension commonly uses this UUID:

```text
ubuntu-dock@ubuntu.com
```

Check whether it is installed:

```bash
gnome-extensions list | grep ubuntu-dock
```

Inspect its status:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

The extension UUID and available features may differ across distributions and releases.

### 🖆 GNOME Top Bar

The GNOME Top Bar is part of GNOME Shell.

It commonly contains:

* Activities button.
* Application or window information.
* Clock and calendar.
* Notification access.
* System status indicators.
* Quick Settings.
* Power and session controls.

Unlike Ubuntu Dock, the standard GNOME Top Bar is not simply a standalone extension that can always be reinstalled independently.

Its behavior is closely integrated with GNOME Shell.

### 🖆 Relationship Between Dock, Top Bar, and Extensions

```mermaid
flowchart TD
    A[GNOME Desktop Session] --> B[GNOME Shell]
    B --> C[Top Bar]
    B --> D[Activities Overview]
    B --> E[System Menus]
    B --> F[Extensions]
    F --> G[Ubuntu Dock]
    F --> H[Top Bar Customization]
    F --> I[Other Desktop Features]
    G --> J[Application Launching]
    G --> K[Running App Indicators]
```

A malfunctioning extension can affect the Dock, Top Bar, or other GNOME Shell components.

# 🗁 Checking Dock and Top Bar Status

### 🖆 Check GNOME Shell Version

Run:

```bash
gnome-shell --version
```

Record the installed version before troubleshooting.

This information helps identify compatibility problems after GNOME or Ubuntu upgrades.

### 🖆 List Enabled Extensions

Run:

```bash
gnome-extensions list --enabled
```

Look for extensions related to:

* Ubuntu Dock.
* Dash to Dock.
* Top Bar customization.
* App indicators.
* User themes.
* Window management.

### 🖆 Inspect Ubuntu Dock Status

Run:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Check the extension state.

If the extension is installed but disabled, it may explain why the Dock is missing.

### 🖆 Inspect Dock Configuration

Ubuntu Dock commonly uses the following GSettings schema:

```text
org.gnome.shell.extensions.dash-to-dock
```

List its settings:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Read all current values:

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

Inspect a specific setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

The available keys depend on the installed extension version.

### 🖆 Inspect GNOME Interface Settings

Read the GNOME interface configuration:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Inspect the current theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Inspect the preferred color scheme:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

These settings can help identify appearance-related problems that affect the desktop interface.

# 🗁 Troubleshooting Ubuntu Dock Problems

### 🖆 Problem: Ubuntu Dock Is Missing

**Possible causes:**

* Ubuntu Dock extension is disabled.
* Extension failed to load.
* Another Dock extension conflicts with Ubuntu Dock.
* GNOME Shell encountered an error.
* Extension files are damaged.

**Step 1: Check whether Ubuntu Dock is installed.**

```bash
gnome-extensions list | grep ubuntu-dock
```

**Step 2: Inspect its status.**

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

**Step 3: Enable the extension if it is disabled.**

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

**Step 4: Inspect GNOME Shell logs.**

```bash
journalctl -b | grep -iE 'dock|dash-to-dock|extension|gnome-shell'
```

**Step 5: Check for conflicting Dock extensions.**

```bash
gnome-extensions list --enabled
```

If another Dock extension is enabled, temporarily disable it and test Ubuntu Dock again.

### 🖆 Problem: Dock Does Not Autohide

Ubuntu Dock supports different visibility behaviors.

Inspect the relevant settings:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-fixed
gsettings get org.gnome.shell.extensions.dash-to-dock autohide
gsettings get org.gnome.shell.extensions.dash-to-dock intellihide
```

Enable autohide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
```

Enable intelligent hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

The exact behavior depends on the extension version and other visibility settings.

### 🖆 Problem: Dock Remains Visible During Fullscreen Applications

Inspect:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen
```

Enable autohide in fullscreen mode:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock autohide-in-fullscreen true
```

This setting controls whether the Dock hides when an application enters fullscreen mode.

### 🖆 Problem: Dock Appears on the Wrong Screen Edge

Inspect its position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Set the Dock to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Set it to the right:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'RIGHT'
```

Set it to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Set it to the top:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'TOP'
```

### 🖆 Problem: Dock Icons Are Missing

Possible causes include:

* Application launchers were removed.
* Desktop files are missing.
* Icon theme is broken.
* Dock configuration is corrupted.
* Application packages were removed.

Inspect favorite applications:

```bash
gsettings get org.gnome.shell favorite-apps
```

The output contains application desktop-file identifiers.

Inspect application launchers:

```bash
ls /usr/share/applications/
```

Inspect user-specific launchers:

```bash
ls ~/.local/share/applications/
```

Verify that the corresponding desktop files exist.

### 🖆 Problem: Dock Icons Are Duplicated

Possible causes include:

* Multiple desktop files representing the same application.
* Applications installed through different packaging systems.
* Duplicate launchers.
* Incorrect desktop-file identifiers.
* Multiple windows or application instances.

Inspect favorite applications:

```bash
gsettings get org.gnome.shell favorite-apps
```

Inspect installed desktop files:

```bash
find ~/.local/share/applications /usr/share/applications -maxdepth 1 -type f -name '*.desktop' 2>/dev/null
```

Compare the desktop-file identifiers and remove only launchers that are confirmed to be unnecessary.

### 🖆 Problem: Dock Does Not Show Running Applications

Inspect:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock show-running
```

Enable running application visibility:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock show-running true
```

This setting controls whether running applications are represented in the Dock.

### 🖆 Problem: Running Application Indicators Are Missing

Inspect:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots
```

Enable customized running dots:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock custom-theme-customize-running-dots true
```

The exact indicator appearance depends on the installed Dock theme and extension version.

### 🖆 Problem: Dock Background Is Incorrect

Inspect the transparency mode:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Inspect background opacity:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock background-opacity
```

Restore the default transparency mode:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock transparency-mode
```

Restore the default background opacity:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock background-opacity
```

The supported values depend on the installed extension version.

# 🗁 Troubleshooting GNOME Top Bar Problems

### 🖆 Problem: Top Bar Is Missing

The Top Bar is part of GNOME Shell, so a missing Top Bar may indicate a broader Shell problem.

Possible causes include:

* GNOME Shell failure.
* An incompatible extension.
* A Top Bar customization extension.
* A JavaScript error.
* A broken desktop session.

First, inspect GNOME Shell:

```bash
pgrep -a gnome-shell
```

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable extensions temporarily:

```bash
gnome-extensions disable --all
```

If the Top Bar returns, enable extensions individually to identify the cause.

Inspect logs:

```bash
journalctl -b | grep -iE 'gnome-shell|panel|topbar|extension'
```

### 🖆 Problem: Clock Is Missing from the Top Bar

The clock is normally managed by GNOME Shell.

Check whether a Top Bar customization extension is modifying its visibility.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable suspicious Top Bar extensions and test again.

For the standard clock display, inspect the clock settings:

```bash
gsettings list-recursively org.gnome.desktop.interface | grep clock
```

Common clock-related settings may include:

```text
clock-show-date
clock-show-seconds
clock-show-weekday
```

Inspect individual values:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
gsettings get org.gnome.desktop.interface clock-show-seconds
gsettings get org.gnome.desktop.interface clock-show-weekday
```

Enable the date:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
```

Enable seconds:

```bash
gsettings set org.gnome.desktop.interface clock-show-seconds true
```

Enable the weekday:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

These settings control clock formatting, not whether the entire clock component exists.

### 🖆 Problem: System Indicators Are Missing

System indicators may be affected by:

* AppIndicator extension problems.
* Application-specific settings.
* Top Bar customization extensions.
* GNOME Shell errors.

Inspect AppIndicator-related extensions:

```bash
gnome-extensions list | grep -i indicator
```

On Ubuntu, the AppIndicator extension commonly uses:

```text
ubuntu-appindicators@ubuntu.com
```

Inspect its status:

```bash
gnome-extensions info ubuntu-appindicators@ubuntu.com
```

Enable it if installed and disabled:

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

Some applications also provide their own tray-icon visibility preferences.

### 🖆 Problem: Quick Settings Does Not Open

Possible causes include:

* GNOME Shell JavaScript errors.
* A Top Bar customization extension.
* An extension modifying system menus.
* A desktop session problem.

Inspect logs:

```bash
journalctl -b | grep -iE 'quick settings|quicksettings|gnome-shell|extension'
```

Disable extensions that modify:

* System menus.
* Status indicators.
* The Top Bar.
* Notifications.

Test Quick Settings again.

### 🖆 Problem: Top Bar Icons Are Overlapping

Possible causes include:

* Too many status indicators.
* Incompatible indicator extensions.
* Custom Top Bar layouts.
* Extension styling conflicts.
* Incorrect icon spacing.

Disable unnecessary Top Bar extensions.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Re-enable extensions individually and check whether the overlap returns.

### 🖆 Problem: Top Bar Appearance Is Incorrect

Possible causes include:

* GNOME Shell theme problems.
* User Themes extension problems.
* GTK and GNOME Shell theme incompatibility.
* Unsupported theme resources.
* Conflicting appearance extensions.

Inspect the current GNOME Shell theme:

```bash
gsettings get org.gnome.shell.extensions.user-theme name
```

If the User Themes extension is installed and the setting exists, reset the Shell theme:

```bash
gsettings reset org.gnome.shell.extensions.user-theme name
```

Also inspect the GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

GTK application themes and GNOME Shell themes are separate styling systems.

# 🗁 Troubleshooting Multiple Dock Extensions

### 🖆 Identify Installed Dock Extensions

Run:

```bash
gnome-extensions list | grep -iE 'dock|dash'
```

Ubuntu may include Ubuntu Dock, while other distributions may provide Dash to Dock or other alternatives.

### 🖆 Avoid Running Multiple Dock Implementations

Multiple Dock extensions may compete over:

* Screen-edge space.
* Window tracking.
* Application indicators.
* Autohide behavior.
* Dock positioning.
* Monitor placement.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable the unwanted Dock extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Use the actual UUID.

### 🖆 Test One Dock at a Time

A useful diagnostic procedure is:

1. Disable all Dock-related extensions.
2. Enable the intended Dock.
3. Test application launching.
4. Test running application indicators.
5. Test autohide.
6. Test fullscreen behavior.
7. Test multiple monitors.
8. Record any errors.

# 🗁 Resetting Dock Configuration

### 🖆 Back Up Current Dock Settings

Before resetting settings, export the current configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ > ~/dock-settings-backup.dconf
```

Inspect the backup:

```bash
cat ~/dock-settings-backup.dconf
```

### 🖆 Reset All Dock Settings

Run:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets settings stored under the Ubuntu Dock or Dash to Dock configuration path.

It does not uninstall the extension.

### 🖆 Restore Dock Settings from a Backup

Restore the saved configuration:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ < ~/dock-settings-backup.dconf
```

The restored settings must be compatible with the installed extension version.

### 🖆 Reset Individual Dock Settings

Instead of resetting everything, reset a specific setting:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dock-position
```

Reset autohide:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock autohide
```

Reset Dock size:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

This approach is useful when only one configuration value is causing the problem.

# 🗁 Restarting GNOME Shell and the Desktop Session

### 🖆 Restart GNOME Shell on X11

On an X11 session:

1. Press `Alt + F2`.
2. Enter `r`.
3. Press Enter.

GNOME Shell restarts without requiring a complete logout.

This method is specific to X11 sessions.

### 🖆 Restarting GNOME Shell on Wayland

The `Alt + F2`, `r` command does not restart GNOME Shell on Wayland.

For Wayland sessions, use one of these approaches:

* Log out and log back in.
* Restart the graphical session through the supported desktop interface.
* Reboot if the desktop is severely unresponsive.

### 🖆 Identify the Current Session Type

Run:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible results:

```text
x11
```

or:

```text
wayland
```

Choose the appropriate recovery method for the current session.

# 🗁 Inspecting GNOME Shell Logs

### 🖆 View Current Boot Logs

Run:

```bash
journalctl -b
```

### 🖆 Search for Dock Errors

Run:

```bash
journalctl -b | grep -iE 'dock|dash-to-dock'
```

### 🖆 Search for Top Bar Errors

Run:

```bash
journalctl -b | grep -iE 'panel|topbar|status area|indicator'
```

### 🖆 Search for GNOME Shell Errors

Run:

```bash
journalctl -b | grep -iE 'gnome-shell|javascript|extension'
```

### 🖆 Follow Logs in Real Time

Run:

```bash
journalctl -f
```

Open the affected desktop component and observe new log entries.

Use `Ctrl + C` to stop following logs.

# 🗁 Practical Troubleshooting Workflow

### 🖆 Step 1: Identify the Component

Determine whether the issue affects:

* Ubuntu Dock.
* GNOME Top Bar.
* Activities Overview.
* Quick Settings.
* App indicators.
* Application launchers.

### 🖆 Step 2: Check GNOME Shell

Run:

```bash
gnome-shell --version
pgrep -a gnome-shell
```

Confirm that the GNOME Shell process is running.

### 🖆 Step 3: Inspect Enabled Extensions

Run:

```bash
gnome-extensions list --enabled
```

Identify extensions that modify the affected component.

### 🖆 Step 4: Disable Suspected Extensions

Disable the relevant extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

If necessary, temporarily disable all extensions:

```bash
gnome-extensions disable --all
```

### 🖆 Step 5: Inspect Configuration

For Ubuntu Dock:

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

For GNOME interface settings:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

### 🖆 Step 6: Inspect Logs

Run:

```bash
journalctl -b | grep -iE 'gnome-shell|dock|panel|extension|indicator'
```

Look for errors that correspond to the time the problem occurred.

### 🖆 Step 7: Reset Only the Affected Settings

Prefer resetting individual settings.

Use a full Dock configuration reset only when necessary and after creating a backup.

### 🖆 Step 8: Verify the Result

Test:

* Dock visibility.
* Application launching.
* Running application indicators.
* Autohide.
* Fullscreen behavior.
* Top Bar clock.
* System indicators.
* Quick Settings.
* Multiple-monitor behavior.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Ubuntu Dock

Run:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Record the extension state and installation path.

### 🖆 Exercise: Inspect Dock Configuration

Run:

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

Identify:

* Dock position.
* Icon size.
* Autohide state.
* Intelligent hiding state.
* Running application visibility.

### 🖆 Exercise: Change Dock Position

Set the Dock to the left:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'LEFT'
```

Then move it to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Observe the change.

### 🖆 Exercise: Configure Dock Autohide

Enable autohide:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
gsettings set org.gnome.shell.extensions.dash-to-dock autohide true
```

Enable intelligent hiding:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock intellihide true
```

Observe the behavior while moving windows near the Dock.

### 🖆 Exercise: Inspect Top Bar Clock Settings

Run:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
gsettings get org.gnome.desktop.interface clock-show-seconds
gsettings get org.gnome.desktop.interface clock-show-weekday
```

Enable the date and weekday:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

### 🖆 Exercise: Back Up and Reset Dock Settings

Create a backup:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ > ~/dock-settings-backup.dconf
```

Reset the Dock configuration:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

Restore the backup:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ < ~/dock-settings-backup.dconf
```

Verify that the original settings return.

### 🖆 Exercise: Diagnose a Dock or Top Bar Failure

Simulate a troubleshooting investigation without deliberately breaking the desktop:

1. Record the GNOME Shell version.
2. List enabled extensions.
3. Inspect Ubuntu Dock status.
4. Inspect Dock settings.
5. Review GNOME Shell logs.
6. Identify extensions that modify the affected component.
7. Write down the safest recovery steps.
8. Document the results.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Ubuntu Dock?
2. What is the relationship between GNOME Shell and the Top Bar?
3. What is the UUID commonly used by Ubuntu Dock?
4. Which GSettings schema stores Ubuntu Dock configuration?
5. How can you inspect all Dock settings?
6. How can you enable Ubuntu Dock?
7. How can you configure Dock autohide?
8. Which setting controls Dock position?
9. How can you inspect favorite applications?
10. How can you enable running application visibility?
11. Why might the Top Bar disappear?
12. How can you inspect AppIndicator extensions?
13. Why can multiple Dock extensions cause problems?
14. How can you back up Dock settings?
15. How can you reset all Dock settings?
16. Why does `Alt + F2`, `r` not work on Wayland?
17. How can you identify whether the session uses X11 or Wayland?
18. Which command helps inspect GNOME Shell errors?

### 🖆 Answers

1. A GNOME Shell extension that provides application launching and task-management functionality in Ubuntu.
2. The Top Bar is an integrated component of GNOME Shell.
3. `ubuntu-dock@ubuntu.com`.
4. `org.gnome.shell.extensions.dash-to-dock`.
5. `gsettings list-recursively org.gnome.shell.extensions.dash-to-dock`.
6. `gnome-extensions enable ubuntu-dock@ubuntu.com`.
7. Configure `dock-fixed` and `autohide`.
8. `dock-position`.
9. `gsettings get org.gnome.shell favorite-apps`.
10. Set `show-running` to `true`.
11. GNOME Shell failures, incompatible extensions, or Top Bar customization conflicts.
12. `gnome-extensions list | grep -i indicator`.
13. They may compete over screen space, window tracking, positioning, and visibility behavior.
14. Use `dconf dump` on the Dock configuration path.
15. Use `dconf reset -f /org/gnome/shell/extensions/dash-to-dock/`.
16. The command relies on an X11-specific GNOME Shell restart mechanism.
17. `echo "$XDG_SESSION_TYPE"`.
18. `journalctl -b | grep -iE 'gnome-shell|extension|javascript'`.

# 🗁 Key Takeaways

* Ubuntu Dock is implemented as a GNOME Shell extension.
* The GNOME Top Bar is integrated into GNOME Shell.
* Dock problems may originate from extension failures, configuration errors, or conflicts.
* `gnome-extensions` provides commands for inspecting and managing extensions.
* The Ubuntu Dock settings are commonly stored under `org.gnome.shell.extensions.dash-to-dock`.
* `gsettings` can inspect and modify individual Dock settings.
* `dconf` can back up, restore, and reset Dock configuration.
* Multiple Dock or Top Bar extensions may conflict.
* GNOME Shell logs help identify extension and interface errors.
* X11 and Wayland require different GNOME Shell recovery approaches.
* Back up configuration before performing a full reset.
* Disable extensions systematically to isolate desktop problems.

# 🗁 Further Reading

* [GNOME Shell Documentation](https://gnome.pages.gitlab.gnome.org/gnome-shell/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GNOME Shell Extensions Guide](https://gjs.guide/extensions/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [GNOME GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [dconf Documentation](https://wiki.gnome.org/Projects/dconf)
* [Ubuntu Dock Source Code](https://github.com/micheleg/dash-to-dock)
