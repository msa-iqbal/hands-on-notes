# Customizing GNOME Top Bar

The GNOME Top Bar is the horizontal panel displayed along the upper edge of the GNOME desktop. It provides access to important desktop information and frequently used system controls.

The standard GNOME Top Bar commonly contains:

* Activities button or overview access.
* Application name or application menu, depending on the GNOME version and application.
* Clock and calendar.
* System status indicators.
* Quick Settings.
* Network, sound, and power controls.

Ubuntu uses GNOME Shell with its own desktop integrations. Some top-bar behaviors and appearance options therefore depend on the Ubuntu release and installed GNOME Shell extensions.

This practical lab explains how to inspect, configure, and customize the GNOME Top Bar using GNOME Settings, GNOME Tweaks, GNOME Shell extensions, GSettings, and Dconf.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand the GNOME Top Bar and its components.
* Inspect installed GNOME Shell extensions.
* Configure clock and calendar preferences.
* Display the date, weekday, seconds, and week numbers.
* Configure the battery percentage indicator.
* Understand Quick Settings and system indicators.
* Customize the Top Bar using GNOME Shell extensions.
* Inspect relevant settings through GSettings.
* Back up and restore related configuration.
* Troubleshoot common Top Bar problems.

# 🗁 Understanding the GNOME Top Bar

### 🖆 What Is the GNOME Top Bar?

The GNOME Top Bar is part of GNOME Shell. It provides persistent access to desktop navigation, system status, and common controls.

Unlike an ordinary application window, the Top Bar belongs to the desktop shell itself.

Its appearance and behavior can be affected by:

* GNOME Shell version.
* Ubuntu desktop customizations.
* Installed GNOME Shell extensions.
* Display scaling.
* Monitor configuration.
* Session type, such as Wayland or X11.

### 🖆 Main Components

| Component | Purpose |
|---|---|
| Activities | Opens the Activities Overview |
| Application indicator | Displays application-related information where supported |
| Clock | Displays the current time |
| Calendar | Provides calendar and notification access |
| System indicators | Display network, sound, battery, and other status information |
| Quick Settings | Provides access to common system controls |

The exact arrangement changes between GNOME releases.

### 🖆 Top Bar vs Quick Settings

The Top Bar is the persistent panel at the top of the desktop.

Quick Settings is the interactive system menu opened from the status area.

Quick Settings commonly provides controls for:

* Wi-Fi and network connections.
* Bluetooth.
* Volume.
* Screen brightness.
* Power mode.
* Battery status.
* Settings access.

These components are related, but they are not the same interface.

# 🗁 Inspecting the GNOME Shell Environment

### 🖆 Check the GNOME Shell Version

Run:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

The actual version depends on the Ubuntu release.

### 🖆 Identify the Desktop Session

Inspect the desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Inspect the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Typical session types include:

```text
wayland
```

and:

```text
x11
```

Session information is useful when troubleshooting shell behavior.

### 🖆 List Enabled GNOME Extensions

Run:

```bash
gnome-extensions list --enabled
```

Extensions can modify the Top Bar by adding indicators, changing its appearance, or altering its behavior.

### 🖆 Inspect Installed Extensions

Run:

```bash
gnome-extensions list
```

Look for extensions related to:

* Top Bar customization.
* Clock and calendar.
* System indicators.
* Application menus.
* Status icons.
* Panel appearance.

# 🗁 Configuring Clock and Calendar

### 🖆 Display the Date

GNOME provides a setting that controls whether the date appears alongside the clock.

Inspect its current value:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Enable the date:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
```

Disable the date:

```bash
gsettings set org.gnome.desktop.interface clock-show-date false
```

### 🖆 Display the Weekday

The weekday can be displayed as part of the clock presentation.

Inspect the setting:

```bash
gsettings get org.gnome.desktop.interface clock-show-weekday
```

Enable the weekday:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

Disable the weekday:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday false
```

### 🖆 Display Seconds

GNOME supports a preference for displaying seconds in the clock.

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface clock-show-seconds
```

Enable seconds:

```bash
gsettings set org.gnome.desktop.interface clock-show-seconds true
```

Disable seconds:

```bash
gsettings set org.gnome.desktop.interface clock-show-seconds false
```

Displaying seconds causes the clock to update more frequently. Enable this option only when the additional precision is useful.

### 🖆 Display Calendar Week Numbers

GNOME Calendar and the Top Bar calendar popover can display week numbers.

Inspect the setting:

```bash
gsettings get org.gnome.desktop.calendar show-weekdate
```

Enable week numbers:

```bash
gsettings set org.gnome.desktop.calendar show-weekdate true
```

Disable week numbers:

```bash
gsettings set org.gnome.desktop.calendar show-weekdate false
```

Week numbering conventions can differ by locale and calendar standard.

### 🖆 Configure the Clock Format

GNOME uses the system locale and regional preferences to determine the default clock format.

Inspect the current time format:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Set a 24-hour clock:

```bash
gsettings set org.gnome.desktop.interface clock-format '24h'
```

Set a 12-hour clock:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

Use the graphical interface when you prefer to configure regional formats through the system's language and region settings.

### 🖆 Verify Clock Preferences

Inspect all related interface settings:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
gsettings get org.gnome.desktop.interface clock-show-weekday
gsettings get org.gnome.desktop.interface clock-show-seconds
gsettings get org.gnome.desktop.interface clock-format
```

Inspect the calendar setting:

```bash
gsettings get org.gnome.desktop.calendar show-weekdate
```

# 🗁 Configuring Battery Information

### 🖆 Understand Battery Indicators

On supported laptops and devices, GNOME displays battery information in the system status area.

Battery information can include:

* Battery percentage.
* Charging state.
* Remaining battery information.
* Low-battery notifications.
* Power-related controls.

Desktop computers without a battery may not display battery-related options.

### 🖆 Inspect Battery Percentage Settings

GNOME commonly stores the battery percentage preference under:

```text
org.gnome.desktop.interface show-battery-percentage
```

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface show-battery-percentage
```

Enable percentage display:

```bash
gsettings set org.gnome.desktop.interface show-battery-percentage true
```

Disable percentage display:

```bash
gsettings set org.gnome.desktop.interface show-battery-percentage false
```

### 🖆 Verify Battery Information

If your system has a battery, inspect its information with:

```bash
upower -e
```

Find the battery device path in the output, then inspect it:

```bash
upower -i /org/freedesktop/UPower/devices/battery_BAT0
```

The actual device path may differ.

Look for properties such as:

* State.
* Percentage.
* Energy.
* Time to empty.
* Time to full.

# 🗁 Understanding Quick Settings

### 🖆 What Is Quick Settings?

Quick Settings is GNOME Shell's system-control interface.

It is opened by selecting the status area on the right side of the Top Bar.

It consolidates frequently used controls into one menu.

### 🖆 Common Quick Settings Controls

| Control | Purpose |
|---|---|
| Wi-Fi | Manage wireless connections |
| Wired Network | Inspect wired network connectivity |
| Bluetooth | Manage Bluetooth devices |
| Sound | Adjust output and input volume |
| Brightness | Adjust display brightness |
| Power Mode | Select an available power profile |
| Battery | Inspect battery status on supported devices |
| Settings | Open GNOME Settings |

The available controls depend on the hardware, system services, and GNOME version.

### 🖆 Open Quick Settings

You can open Quick Settings by:

1. Selecting the system status area in the Top Bar.
2. Using the appropriate keyboard or accessibility controls.
3. Using supported desktop shortcuts.

Explore each available control without changing settings you do not intend to modify.

### 🖆 Understand Quick Settings Customization

GNOME provides a standard Quick Settings layout.

Some aspects can be customized through GNOME Shell extensions, but modifying the underlying system menu is different from changing ordinary GSettings preferences.

Before installing a customization extension, verify:

* Its supported GNOME Shell versions.
* Whether it modifies the Top Bar or Quick Settings.
* Whether it conflicts with Ubuntu-specific extensions.
* Whether it is actively maintained.

# 🗁 Customizing the Top Bar with GNOME Tweaks

### 🖆 Open GNOME Tweaks

Launch GNOME Tweaks:

```bash
gnome-tweaks
```

Explore its available sections.

Some GNOME Tweaks versions provide a Top Bar section containing controls for:

* Clock visibility.
* Date display.
* Weekday display.
* Calendar week numbers.
* Battery percentage.

The available controls vary by version.

### 🖆 Configure Top Bar Preferences

If the Top Bar section is available:

1. Open GNOME Tweaks.
2. Select Top Bar.
3. Inspect the available controls.
4. Enable or disable the desired preferences.
5. Observe the result on the desktop.

For preferences not exposed in GNOME Tweaks, use GSettings when the corresponding schema key exists.

### 🖆 Understand Version Differences

GNOME Tweaks does not expose every GNOME Shell setting.

Some settings have moved between GNOME releases, while others are managed by GNOME Settings or extensions.

Always inspect the installed schema rather than assuming that an option exists.

# 🗁 Customizing the Top Bar with GNOME Shell Extensions

### 🖆 Why Use Extensions?

GNOME Shell extensions can add functionality that is not available in the default desktop interface.

Top Bar customization extensions may provide:

* Additional status indicators.
* CPU and memory information.
* Network monitoring.
* System temperature information.
* Clipboard indicators.
* Application menus.
* Clock customization.
* Panel appearance controls.

### 🖆 Browse Available Extensions

Open the official GNOME Extensions website:

[https://extensions.gnome.org/](https://extensions.gnome.org/)

You can also use Extension Manager:

```bash
gnome-extension-manager
```

Search for extensions related to Top Bar customization.

### 🖆 Inspect Extension Compatibility

Before installing an extension, check:

* Supported GNOME Shell versions.
* Extension maintenance status.
* Recent updates.
* Known compatibility problems.
* Required dependencies.
* User feedback.

Avoid installing several extensions that modify the same Top Bar component because they may conflict.

### 🖆 Install an Extension

Using Extension Manager:

1. Open Extension Manager.
2. Select Browse.
3. Search for the desired extension.
4. Open its details.
5. Review compatibility information.
6. Select Install.
7. Open the Installed section.
8. Enable the extension if necessary.

### 🖆 Configure an Installed Extension

Open Extension Manager and select Installed.

Find the extension and open its preferences.

Depending on the extension, configuration may include:

* Indicator position.
* Information displayed.
* Update interval.
* Panel visibility.
* Icon appearance.
* Display format.

Not every extension provides preferences.

### 🖆 Disable an Extension

If an extension causes problems, disable it through Extension Manager.

You can also use its UUID:

```bash
gnome-extensions list --enabled
```

Then disable the extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual identifier.

# 🗁 Adding System Monitoring Indicators

### 🖆 Understand System Monitoring Indicators

Some GNOME Shell extensions display real-time system information in the Top Bar.

Examples include:

* CPU utilization.
* Memory consumption.
* Network throughput.
* Disk activity.
* CPU temperature.
* GPU utilization.

These indicators can be useful for developers, administrators, and users who monitor system resources.

### 🖆 Inspect System Resource Usage

Before installing an indicator, inspect system resource usage from the terminal.

CPU and memory:

```bash
top
```

Interactive process monitoring:

```bash
htop
```

Install `htop` if needed:

```bash
sudo apt install htop
```

Memory information:

```bash
free -h
```

Network interface information:

```bash
ip -s link
```

Disk usage:

```bash
df -h
```

### 🖆 Select a Monitoring Extension

Use Extension Manager to search for a maintained system-monitoring extension.

Review its compatibility and resource requirements.

Avoid installing multiple extensions that poll the same hardware sensors unnecessarily.

### 🖆 Understand Sensor Requirements

Some monitoring extensions require sensor support.

Install sensor utilities when appropriate:

```bash
sudo apt install lm-sensors
```

Detect available sensors:

```bash
sudo sensors-detect
```

Inspect available readings:

```bash
sensors
```

The available readings depend on hardware support and kernel drivers.

# 🗁 Managing Top Bar Configuration with GSettings

### 🖆 Understand GSettings

GSettings provides a structured interface for reading and changing desktop configuration values.

Each setting belongs to a schema.

The schema defines:

* Setting names.
* Data types.
* Default values.
* Valid ranges or choices.
* Descriptions.

GSettings is preferable to directly editing configuration database files.

### 🖆 List Relevant Interface Settings

Run:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Filter clock-related keys:

```bash
gsettings list-keys org.gnome.desktop.interface | grep clock
```

Inspect battery-related settings:

```bash
gsettings list-keys org.gnome.desktop.interface | grep battery
```

### 🖆 Read a Setting Description

Use:

```bash
gsettings describe org.gnome.desktop.interface clock-show-date
```

This provides information about the selected key.

### 🖆 Inspect the Current Value

Use:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

### 🖆 Change a Setting

Use:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
```

### 🖆 Reset a Setting

Restore the schema default:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

Resetting a preference restores its default value, which may differ across Ubuntu and GNOME releases.

### 🖆 Inspect All Relevant Preferences

Run:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

For calendar preferences:

```bash
gsettings list-recursively org.gnome.desktop.calendar
```

Use these commands to understand the current configuration before making changes.

# 🗁 Backing Up Top Bar Preferences

### 🖆 Understand Configuration Backups

Backing up desktop configuration is useful before experimenting with advanced settings or extensions.

GNOME stores settings across several schemas and configuration paths.

A targeted backup is preferable to exporting unrelated desktop settings.

### 🖆 Back Up Interface Preferences

Export the interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ > interface-backup.ini
```

### 🖆 Back Up Calendar Preferences

Export calendar settings:

```bash
dconf dump /org/gnome/desktop/calendar/ > calendar-backup.ini
```

### 🖆 Restore Interface Preferences

Restore the saved interface settings:

```bash
dconf load /org/gnome/desktop/interface/ < interface-backup.ini
```

### 🖆 Restore Calendar Preferences

Restore the calendar configuration:

```bash
dconf load /org/gnome/desktop/calendar/ < calendar-backup.ini
```

Only restore backups created from a compatible desktop configuration.

### 🖆 Reset Individual Preferences

Reset the clock date setting:

```bash
gsettings reset org.gnome.desktop.interface clock-show-date
```

Reset the weekday setting:

```bash
gsettings reset org.gnome.desktop.interface clock-show-weekday
```

Reset the seconds setting:

```bash
gsettings reset org.gnome.desktop.interface clock-show-seconds
```

Reset the battery percentage setting:

```bash
gsettings reset org.gnome.desktop.interface show-battery-percentage
```

Reset the calendar week-number setting:

```bash
gsettings reset org.gnome.desktop.calendar show-weekdate
```

# 🗁 Troubleshooting GNOME Top Bar Problems

### 🖆 Top Bar Is Missing

Check the GNOME Shell version:

```bash
gnome-shell --version
```

Inspect the current desktop session:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

Check GNOME Shell logs:

```bash
journalctl -b | grep -i gnome-shell
```

A missing Top Bar may indicate a Shell problem, an extension conflict, or an issue with the current desktop session.

### 🖆 Clock Does Not Display the Date

Inspect the setting:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
```

Enable the date:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
```

If the date still does not appear, inspect the GNOME Shell version and any extensions that modify the clock.

### 🖆 Weekday Is Not Visible

Inspect the weekday preference:

```bash
gsettings get org.gnome.desktop.interface clock-show-weekday
```

Enable it:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

### 🖆 Battery Percentage Is Missing

Inspect the setting:

```bash
gsettings get org.gnome.desktop.interface show-battery-percentage
```

Enable it:

```bash
gsettings set org.gnome.desktop.interface show-battery-percentage true
```

If the option is unavailable or has no visible effect, verify that the device exposes battery information through UPower:

```bash
upower -e
```

### 🖆 Quick Settings Does Not Open

Try opening the system status menu again.

If it remains unresponsive:

1. Check whether GNOME Shell is responding.
2. Inspect enabled extensions.
3. Temporarily disable recently installed extensions.
4. Review GNOME Shell logs.
5. Test whether the problem persists after logging out and back in.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Inspect recent Shell messages:

```bash
journalctl -b | grep -iE 'gnome-shell|quick.settings|extension'
```

### 🖆 Top Bar Icons Are Missing

Possible causes include:

* An extension is disabled.
* An extension is incompatible.
* An application uses an unsupported tray mechanism.
* A status indicator is unavailable.
* An extension conflict affects panel rendering.

Inspect installed extensions:

```bash
gnome-extensions list
```

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Review recent desktop logs:

```bash
journalctl -b | grep -iE 'indicator|status|extension|gnome-shell'
```

### 🖆 Top Bar Appearance Is Broken

Check whether a recently installed Shell theme or extension is responsible.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable a suspected extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

If a custom Shell theme is active, temporarily restore a known compatible theme through GNOME Tweaks.

On Wayland, log out and back in if the Shell session needs to be restarted. The `Alt+F2`, `r` restart method is intended for X11 sessions and is not available in a standard Wayland session.

### 🖆 GNOME Shell Errors

Inspect recent GNOME Shell messages:

```bash
journalctl -b | grep -i gnome-shell
```

Inspect user-session logs:

```bash
journalctl --user -b -n 150
```

Look for:

* Extension loading errors.
* JavaScript exceptions.
* Missing dependencies.
* Theme errors.
* Shell rendering problems.

Use the logs to identify the actual cause rather than disabling unrelated extensions.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect the Top Bar Environment

Collect desktop information:

```bash
gnome-shell --version
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Record the GNOME Shell version, session type, and extensions that may affect the Top Bar.

### 🖆 Exercise: Configure the Clock

Enable the date:

```bash
gsettings set org.gnome.desktop.interface clock-show-date true
```

Enable the weekday:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

Enable seconds:

```bash
gsettings set org.gnome.desktop.interface clock-show-seconds true
```

Set a 24-hour clock:

```bash
gsettings set org.gnome.desktop.interface clock-format '24h'
```

Observe the Top Bar and verify the result.

### 🖆 Exercise: Configure Calendar Week Numbers

Enable week numbers:

```bash
gsettings set org.gnome.desktop.calendar show-weekdate true
```

Open the calendar popover and inspect the result.

### 🖆 Exercise: Configure Battery Percentage

Inspect the current value:

```bash
gsettings get org.gnome.desktop.interface show-battery-percentage
```

Enable percentage display:

```bash
gsettings set org.gnome.desktop.interface show-battery-percentage true
```

If your system has a battery, verify the result in the Top Bar or Quick Settings.

### 🖆 Exercise: Install a Top Bar Extension

1. Open Extension Manager.
2. Search for a maintained Top Bar or system-monitoring extension.
3. Inspect its supported GNOME Shell versions.
4. Install it.
5. Enable it.
6. Open its preferences, if available.
7. Verify that the new indicator appears.

Record the extension name and UUID.

### 🖆 Exercise: Inspect GSettings Preferences

List clock-related settings:

```bash
gsettings list-keys org.gnome.desktop.interface | grep clock
```

Read their descriptions:

```bash
gsettings describe org.gnome.desktop.interface clock-show-date
gsettings describe org.gnome.desktop.interface clock-show-weekday
gsettings describe org.gnome.desktop.interface clock-show-seconds
```

Inspect the current values:

```bash
gsettings get org.gnome.desktop.interface clock-show-date
gsettings get org.gnome.desktop.interface clock-show-weekday
gsettings get org.gnome.desktop.interface clock-show-seconds
```

### 🖆 Exercise: Back Up and Restore Preferences

Create a backup directory:

```bash
mkdir -p ~/gnome-top-bar-backup
```

Back up interface preferences:

```bash
dconf dump /org/gnome/desktop/interface/ > ~/gnome-top-bar-backup/interface.ini
```

Back up calendar preferences:

```bash
dconf dump /org/gnome/desktop/calendar/ > ~/gnome-top-bar-backup/calendar.ini
```

Change one or more clock settings.

Restore the saved interface preferences:

```bash
dconf load /org/gnome/desktop/interface/ < ~/gnome-top-bar-backup/interface.ini
```

Restore the calendar preferences:

```bash
dconf load /org/gnome/desktop/calendar/ < ~/gnome-top-bar-backup/calendar.ini
```

Verify that the original settings have returned.

### 🖆 Exercise: Create a Top Bar Configuration Report

Collect the following information:

```bash
gnome-shell --version
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
gsettings get org.gnome.desktop.interface clock-show-date
gsettings get org.gnome.desktop.interface clock-show-weekday
gsettings get org.gnome.desktop.interface clock-show-seconds
gsettings get org.gnome.desktop.interface clock-format
gsettings get org.gnome.desktop.interface show-battery-percentage
gsettings get org.gnome.desktop.calendar show-weekdate
gnome-extensions list --enabled
```

Prepare a report containing:

* GNOME Shell version.
* Desktop session type.
* Clock configuration.
* Calendar configuration.
* Battery percentage preference.
* Enabled Top Bar extensions.
* Custom indicators.
* Any compatibility or display problems.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the GNOME Top Bar?
2. Which desktop component manages the Top Bar?
3. What is the difference between the Top Bar and Quick Settings?
4. Which command displays the GNOME Shell version?
5. Which environment variable identifies the current session type?
6. Which GSettings key controls date visibility?
7. Which key controls weekday visibility?
8. Which key controls seconds visibility?
9. Which key controls the clock format?
10. Which GSettings schema stores calendar preferences?
11. Which key controls calendar week numbers?
12. Which key controls battery percentage visibility?
13. What is the purpose of GNOME Shell extensions?
14. How can you list enabled GNOME Shell extensions?
15. Why should extension compatibility be checked?
16. What is the purpose of system-monitoring indicators?
17. How can you inspect available hardware sensors?
18. What does GSettings provide?
19. How can you back up interface preferences using Dconf?
20. Why should extensions that modify the same Top Bar component be evaluated carefully?

### 🖆 Answers

1. It is the horizontal desktop panel at the top of the GNOME interface.
2. GNOME Shell.
3. The Top Bar is the persistent panel; Quick Settings is the interactive system-control menu opened from its status area.
4. `gnome-shell --version`.
5. `XDG_SESSION_TYPE`.
6. `org.gnome.desktop.interface clock-show-date`.
7. `org.gnome.desktop.interface clock-show-weekday`.
8. `org.gnome.desktop.interface clock-show-seconds`.
9. `org.gnome.desktop.interface clock-format`.
10. `org.gnome.desktop.calendar`.
11. `show-weekdate`.
12. `org.gnome.desktop.interface show-battery-percentage`.
13. They extend or modify GNOME Shell functionality.
14. Run `gnome-extensions list --enabled`.
15. GNOME Shell APIs change between releases, which can make extensions incompatible.
16. They display information such as CPU, memory, network, and temperature readings.
17. Use `sensors` after installing and configuring `lm-sensors` when supported.
18. It provides a structured interface for reading and modifying desktop settings.
19. Run `dconf dump /org/gnome/desktop/interface/ > interface-backup.ini`.
20. They may conflict, duplicate indicators, or cause rendering and behavior problems.

# 🗁 Key Takeaways

* The GNOME Top Bar is managed by GNOME Shell.
* It provides desktop navigation, clock information, and system status controls.
* Quick Settings provides access to common system controls.
* Clock and calendar preferences can be configured through GSettings.
* Battery percentage can be enabled through the interface schema on supported systems.
* GNOME Tweaks exposes some additional Top Bar preferences, depending on the version.
* GNOME Shell extensions can add indicators and customization features.
* Extension compatibility depends on the GNOME Shell version.
* Dconf can back up and restore relevant desktop preferences.
* GNOME Shell logs help identify extension and panel problems.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Shell Documentation](https://gjs.guide/extensions/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GNOME GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [GNOME Dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html)
* [Extension Manager](https://github.com/mjakeman/extension-manager)
* [Ubuntu Desktop Documentation](https://help.ubuntu.com/)
