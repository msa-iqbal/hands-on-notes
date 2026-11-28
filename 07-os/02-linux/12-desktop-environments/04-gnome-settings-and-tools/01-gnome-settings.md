# GNOME Settings

GNOME Settings is the graphical configuration application used to manage the appearance, behavior, hardware, connectivity, privacy, and user preferences of the GNOME desktop environment.

It provides a centralized interface for configuring the desktop without requiring users to edit configuration files or execute terminal commands.

On Ubuntu, GNOME Settings is commonly available as **Settings** and is integrated with Ubuntu's GNOME-based desktop environment.

# 🗁 Learning Objectives

By the end of this document, you will understand:

* What GNOME Settings is and how it works.
* How to open and navigate GNOME Settings.
* The purpose of its major configuration panels.
* How to configure common desktop settings.
* How GNOME Settings relates to GNOME Shell and other configuration tools.
* How to troubleshoot common settings-related problems.

# 🗁 What Is GNOME Settings?

GNOME Settings is the graphical settings application for GNOME.

It provides configuration interfaces for various desktop and system components, including:

* Display resolution and scaling.
* Keyboard and mouse behavior.
* Network connections.
* Bluetooth devices.
* Sound devices and volume.
* Power management.
* Background and appearance.
* Notifications.
* Privacy and security.
* User accounts.
* Accessibility.

The application communicates with underlying system services and GNOME configuration infrastructure to apply changes.

For example, changing the display resolution through GNOME Settings updates the display configuration used by the active graphical session.

# 🗁 Opening GNOME Settings

There are several ways to open GNOME Settings.

**Using the application overview**

1. Open the Activities Overview.
2. Search for `Settings`.
3. Select the Settings application.

**Using the system menu**

1. Open the system menu from the top-right corner of the desktop.
2. Select Settings.

The exact menu layout can vary between GNOME versions and Linux distributions.

**Using the terminal**

Run:

```bash
gnome-control-center
```

To open a specific settings panel, use its panel identifier:

```bash
gnome-control-center display
```

Other examples:

```bash
gnome-control-center network
gnome-control-center sound
gnome-control-center keyboard
gnome-control-center mouse
gnome-control-center power
gnome-control-center background
gnome-control-center privacy
```

Available panel identifiers depend on the installed GNOME version and distribution.

# 🗁 GNOME Settings Interface

The GNOME Settings interface generally consists of a navigation sidebar and a configuration area.

The sidebar contains categories or panels. Selecting a panel displays its available settings.

```mermaid
flowchart TD
    A["GNOME Settings"] --> B["Navigation Sidebar"]
    A --> C["Configuration Area"]

    B --> D["Network"]
    B --> E["Bluetooth"]
    B --> F["Display"]
    B --> G["Sound"]
    B --> H["Power"]
    B --> I["Appearance"]
    B --> J["Privacy"]

    D --> K["Network Configuration"]
    E --> L["Bluetooth Configuration"]
    F --> M["Display Configuration"]
    G --> N["Audio Configuration"]
    H --> O["Power Configuration"]
    I --> P["Appearance Configuration"]
    J --> Q["Privacy Configuration"]
```

The available panels depend on the GNOME release, distribution, hardware, and installed components.

# 🗁 Major GNOME Settings Panels

# 🗁 Wi-Fi and Network

The Network panel manages network connectivity and connection settings.

Depending on the system, it can provide options for:

* Connecting to Wi-Fi networks.
* Disconnecting from wireless networks.
* Managing wired Ethernet connections.
* Configuring VPN connections.
* Viewing connection information.
* Configuring proxy settings.
* Managing known network connections.

For example, to connect to a wireless network:

1. Open GNOME Settings.
2. Select Wi-Fi or Network.
3. Enable Wi-Fi if it is disabled.
4. Select an available wireless network.
5. Enter its password when required.
6. Connect to the network.

Network management is generally handled through NetworkManager on common GNOME-based Linux distributions.

# 🗁 Bluetooth

The Bluetooth panel manages Bluetooth functionality and connected devices.

Typical operations include:

* Enabling or disabling Bluetooth.
* Discovering nearby Bluetooth devices.
* Pairing new devices.
* Connecting paired devices.
* Disconnecting devices.
* Removing previously paired devices.

Common Bluetooth device categories include:

* Wireless headphones.
* Speakers.
* Keyboards.
* Mice.
* Mobile devices.

Bluetooth functionality depends on compatible hardware and the availability of the required system services.

# 🗁 Background and Appearance

The Background panel manages the desktop wallpaper and related background settings.

Depending on the GNOME version and distribution, it may provide options for:

* Selecting desktop wallpapers.
* Using built-in background images.
* Selecting custom images.
* Configuring light and dark appearance preferences.
* Setting background images for the lock screen.

Ubuntu may provide additional appearance controls through its own desktop integration.

These settings affect the desktop's visual presentation rather than changing the underlying GNOME desktop architecture.

# 🗁 Display

The Display panel manages monitor configuration.

Common options include:

* Screen resolution.
* Display scaling.
* Refresh rate.
* Display orientation.
* Multiple-monitor arrangement.
* Primary display selection.
* Fractional scaling, when supported.

For example, a user with two monitors can arrange them according to their physical positions.

```mermaid
flowchart TD
    A["Display Settings"] --> B["Monitor Configuration"]
    B --> C["Resolution"]
    B --> D["Refresh Rate"]
    B --> E["Scale"]
    B --> F["Orientation"]
    B --> G["Multiple Displays"]

    G --> H["Monitor Arrangement"]
    G --> I["Primary Display"]
    G --> J["Display Mode"]
```

Display configuration is handled through the active display system and compositor. The available options can differ between X11 and Wayland sessions.

# 🗁 Sound

The Sound panel manages audio input and output.

Common options include:

* Selecting an output device.
* Selecting an input device.
* Adjusting output volume.
* Adjusting microphone input level.
* Testing speakers.
* Testing microphones.
* Configuring sound alerts.
* Managing application audio streams, where supported.

Example output devices:

* Built-in speakers.
* Headphones.
* HDMI audio.
* USB audio devices.
* Bluetooth speakers.

Example input devices:

* Built-in microphones.
* USB microphones.
* Headset microphones.
* Webcam microphones.

Modern GNOME systems commonly use PipeWire for multimedia processing, often with WirePlumber managing session policy.

# 🗁 Power

The Power panel provides options related to energy consumption and power management.

Depending on the hardware and distribution, available settings may include:

* Power-saving behavior.
* Automatic screen blanking.
* Screen timeout.
* Automatic suspend.
* Power button behavior.
* Battery information.
* Power profiles.

Laptop systems may expose additional battery-related controls.

For example, automatic suspend can help reduce energy consumption when the system is inactive.

The available power profiles and controls depend on hardware support and the installed power-management components.

# 🗁 Keyboard

The Keyboard panel manages keyboard preferences and shortcuts.

Common options include:

* Keyboard layouts.
* Input sources.
* Keyboard shortcuts.
* Typing behavior.
* Accessibility-related keyboard features.
* Modifier-key behavior.

Keyboard layouts are useful for users who type in multiple languages.

GNOME also provides configurable keyboard shortcuts for common desktop operations, such as:

* Opening the application overview.
* Switching workspaces.
* Taking screenshots.
* Opening a terminal, when configured.
* Managing application windows.

# 🗁 Mouse and Touchpad

The Mouse and Touchpad panel manages pointing-device behavior.

Depending on the hardware, it may provide:

* Pointer speed.
* Primary mouse button selection.
* Natural scrolling.
* Touchpad enablement.
* Tap-to-click.
* Two-finger scrolling.
* Edge scrolling.
* Touchpad gestures.

Touchpad features depend on hardware capabilities and the active input stack.

# 🗁 Printers

The Printers panel manages supported printing devices.

Common operations include:

* Adding printers.
* Viewing installed printers.
* Selecting a default printer.
* Managing printer queues.
* Removing printers.
* Checking printer status.

Printer discovery and configuration depend on installed printing services, drivers, and network availability.

# 🗁 Privacy and Security

The Privacy panel provides controls for managing selected privacy-related features.

Depending on the GNOME release, it may include:

* Screen locking.
* Screen lock timeout.
* Location services.
* Camera access indicators or controls.
* Microphone access indicators or controls.
* File history and temporary file cleanup.
* Diagnostics and usage reporting.
* Application permissions.

Some privacy features are implemented by separate system services or desktop components.

The availability of individual controls depends on the operating system and its configuration.

# 🗁 Online Accounts

The Online Accounts panel allows users to connect supported online services to the desktop environment.

Depending on installed account providers, supported services may include:

* Google.
* Microsoft.
* Nextcloud.
* Other compatible online account providers.

Connected accounts can integrate with desktop applications such as calendars, contacts, and file managers.

The available providers and integration capabilities vary by distribution and installed software.

# 🗁 Users

The Users panel manages local user account settings.

Depending on permissions and distribution configuration, it may provide options for:

* Viewing user accounts.
* Changing account details.
* Changing profile pictures.
* Managing account types.
* Changing passwords.
* Enabling or disabling automatic login.

Administrative operations may require authentication.

System user management is more extensive than the graphical options exposed by this panel.

# 🗁 Accessibility

The Accessibility panel provides assistive features designed to make the desktop easier to use.

Common features include:

* Screen reader.
* Screen magnification.
* Large text.
* High contrast.
* Sound and visual alerts.
* On-screen keyboard.
* Sticky Keys.
* Slow Keys.
* Mouse Keys.
* Reduced animation options, where available.

These features help users adapt the desktop to different visual, auditory, and motor requirements.

# 🗁 Date and Time

The Date and Time panel manages the system's time-related preferences.

Depending on system configuration, it may allow users to:

* Select a time zone.
* Enable automatic date and time.
* Enable automatic time-zone detection.
* Change the time format.
* Configure clock-related preferences.

Some operations require administrative privileges.

Time synchronization is commonly handled by a system service rather than directly by the graphical settings application.

# 🗁 Regional and Language Settings

Regional and language settings control locale-related preferences.

These may include:

* Display language.
* Number formatting.
* Date formatting.
* Measurement units.
* Input sources.
* Regional formats.

Not every language or regional option is managed from the same panel. Some settings may be distributed across Language and Region, Keyboard, and other configuration areas.

# 🗁 Applications and Notifications

GNOME versions that provide application-specific configuration expose controls for managing application behavior.

Depending on the release, users may be able to:

* Configure application notifications.
* Enable or disable notification banners.
* Manage notification sounds.
* Control selected application permissions.
* Configure default applications.

Application-specific settings may also be available through the application's own preferences interface.

# 🗁 Applying and Saving Settings

Most GNOME Settings controls apply changes immediately.

For example:

1. Open Settings.
2. Select Display.
3. Change the resolution.
4. Apply or confirm the new configuration if prompted.
5. Keep the new configuration when it works correctly.

Some changes require additional actions, such as:

* Reconnecting a device.
* Restarting an application.
* Logging out and back in.
* Restarting a desktop session.
* Rebooting the system.

The required action depends on the setting being changed.

# 🗁 GNOME Settings and GNOME Control Center

The graphical application is commonly called GNOME Settings, while its underlying application and package are known as GNOME Control Center.

On Ubuntu and many other distributions, the executable is:

```bash
gnome-control-center
```

The application provides a graphical interface for configuring different parts of the desktop and system.

Its responsibilities should be distinguished from those of GNOME Shell.

| Component | Responsibility |
|---|---|
| GNOME Settings | Provides graphical configuration interfaces |
| GNOME Control Center | Application and package implementing GNOME Settings |
| GNOME Shell | Provides the desktop shell and user interaction environment |
| Mutter | Window manager and compositor |
| GSettings | Configuration access API |
| dconf | Configuration storage backend commonly used with GSettings |

GNOME Settings is not the component responsible for rendering the entire desktop. It configures settings that are consumed by other desktop components and system services.

# 🗁 GNOME Settings and GSettings

GNOME Settings provides graphical controls for many configuration values.

Underneath, GNOME applications commonly use GSettings to access configuration keys defined by schemas.

For example, inspect a GNOME Shell preference:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Change a preference:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Reset a preference to its default value:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

These commands demonstrate the relationship between graphical settings and the underlying configuration system.

Not every option exposed by GNOME Settings maps directly to a single GSettings key. Some settings are managed by other services or configuration mechanisms.

# 🗁 Troubleshooting GNOME Settings

# 🗁 GNOME Settings Does Not Open

If the Settings application does not open, first check whether its executable is available:

```bash
command -v gnome-control-center
```

Then try launching it from a terminal:

```bash
gnome-control-center
```

Terminal output may reveal missing dependencies, application errors, or session-related problems.

On Ubuntu, inspect the installed package:

```bash
dpkg -l gnome-control-center
```

If the package is missing, install it:

```bash
sudo apt update
sudo apt install gnome-control-center
```

# 🗁 A Settings Panel Is Missing

Some panels may be unavailable because:

* The GNOME version does not provide that panel.
* The distribution has customized GNOME Settings.
* Required hardware is unavailable.
* A supporting system service is missing.
* A relevant package has not been installed.

Check the installed GNOME Control Center version:

```bash
gnome-control-center --version
```

Check installed packages:

```bash
apt list --installed 2>/dev/null | grep -E 'gnome-control-center|gnome-settings'
```

The exact package names vary by distribution.

# 🗁 Settings Changes Do Not Take Effect

If a setting does not behave as expected:

1. Verify that the selected value was applied.
2. Check whether the relevant hardware supports the setting.
3. Confirm that the required system service is running.
4. Restart the affected application if necessary.
5. Log out and back in if the setting requires a new session.
6. Inspect relevant system logs.

For example:

```bash
journalctl -b -p warning
```

This displays warning-level and more severe journal messages from the current boot.

# 🗁 GNOME Settings Crashes

If GNOME Settings crashes:

1. Launch it from a terminal.
2. Capture the error output.
3. Check the system journal.
4. Check whether the installed package is consistent.
5. Investigate recent desktop or package changes.

Useful commands:

```bash
gnome-control-center
```

```bash
journalctl -b | grep -i 'gnome-control-center'
```

Avoid deleting configuration directories as an initial troubleshooting step. Identify the cause before changing user configuration.

# 🗁 Practical Exercises

# 🗁 Exercise: Explore GNOME Settings

1. Open GNOME Settings.
2. Explore the available panels.
3. Identify which panels are related to hardware.
4. Identify which panels are related to desktop appearance.
5. Identify which panels are related to privacy and accessibility.
6. Record the panels available on your Linux distribution.

# 🗁 Exercise: Configure Display Settings

1. Open the Display panel.
2. Inspect the current resolution.
3. Check the available refresh rates.
4. Inspect the scaling options.
5. If multiple monitors are connected, explore their arrangement.
6. Restore your preferred display configuration.

# 🗁 Exercise: Configure Audio Devices

1. Open the Sound panel.
2. Inspect available output devices.
3. Select the preferred output device.
4. Test the speakers or headphones.
5. Inspect available input devices.
6. Test the microphone.

# 🗁 Exercise: Explore Settings Through the Terminal

Run:

```bash
gnome-control-center
```

Open individual panels:

```bash
gnome-control-center display
gnome-control-center sound
gnome-control-center network
gnome-control-center keyboard
```

Inspect a configuration value:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Change the value if supported:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

# 🗁 Knowledge Check

1. What is GNOME Settings?
2. What is the executable name used to launch GNOME Settings?
3. Which panel manages monitor resolution and scaling?
4. Which panel manages audio input and output devices?
5. What is the purpose of the Privacy panel?
6. What is the relationship between GNOME Settings and GNOME Control Center?
7. What is GSettings?
8. Does every setting change require a system reboot?
9. Why might a settings panel be unavailable?
10. Which command can be used to launch the Display panel directly?

# 🗁 Key Takeaways

* GNOME Settings is the graphical configuration application for the GNOME desktop environment.
* It is implemented by the GNOME Control Center application.
* Its panels manage display, network, audio, input devices, power, privacy, accessibility, and other settings.
* Most settings changes are applied immediately.
* Some changes require restarting an application, reconnecting a device, or starting a new session.
* GNOME Settings interacts with underlying configuration systems and services.
* GSettings provides an API for accessing many GNOME configuration values.
* The available settings depend on the GNOME version, distribution, installed components, and hardware.

# 🗁 Further Reading

* [GNOME Help](https://help.gnome.org/)
* [GNOME Control Center](https://gitlab.gnome.org/GNOME/gnome-control-center)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [GSettings Command-Line Reference](https://manpages.ubuntu.com/manpages/man1/gsettings.1.html)
