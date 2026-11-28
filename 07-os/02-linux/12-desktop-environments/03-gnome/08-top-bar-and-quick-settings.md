# GNOME Top Bar and Quick Settings

The GNOME Top Bar is a permanent desktop panel that provides access to important system information, application activities, notifications, and system controls.

It is displayed at the top of the GNOME desktop and remains available while users work with applications.

Modern GNOME versions also provide a Quick Settings menu that groups frequently used system controls into a convenient interface.

This document explains the Top Bar components, system indicators, calendar integration, notifications, Quick Settings, and customization options.

# 🗁 Understanding the GNOME Top Bar

The GNOME Top Bar is part of GNOME Shell. It provides access to desktop navigation and system status information.

Its appearance and available controls depend on the GNOME version, distribution, extensions, and hardware.

### 🖆 Main Components

A typical GNOME Top Bar contains three main areas:

| Area | Common Components | Purpose |
|---|---|---|
| Left | Activities | Opens the Activities Overview |
| Center | Date and time | Opens the calendar and notification interface |
| Right | System status indicators | Provides access to system controls and status information |

On Ubuntu, additional desktop integrations may change the appearance or behavior of these areas.

### 🖆 Top Bar Layout

```mermaid
flowchart TD
    A["GNOME Top Bar"] --> B["Left Section"]
    A --> C["Center Section"]
    A --> D["Right Section"]
    B --> E["Activities"]
    C --> F["Date and Time"]
    D --> G["System Status Area"]
    G --> H["Network"]
    G --> I["Sound"]
    G --> J["Power"]
    G --> K["Bluetooth"]
    G --> L["Other Indicators"]
```

# 🗁 Activities Button

The Activities button provides access to the GNOME Activities Overview.

It is usually located in the upper-left corner of the Top Bar.

### 🖆 Opening Activities

Users can click Activities to open the overview.

The overview provides access to:

* Open application windows.
* Virtual workspaces.
* Application search.
* The application grid.
* The Dash.

The Activities button provides a graphical alternative to pressing the Super key.

### 🖆 Activities Button Behavior

The button is part of GNOME Shell's desktop navigation interface.

Its appearance and behavior may be modified by GNOME Shell extensions or distribution-specific desktop customization.

# 🗁 Date and Time Indicator

The date and time indicator is usually located in the center of the Top Bar.

It provides access to the calendar and notification interface.

### 🖆 Displaying Date and Time

The indicator can display information such as:

* Current time.
* Day of the week.
* Calendar date.
* Notification status.

The exact format depends on regional settings and GNOME configuration.

### 🖆 Opening the Calendar

Clicking the date and time indicator opens the calendar interface.

Users can typically:

* View the current month.
* Navigate between calendar dates.
* Inspect scheduled events when calendar integration is configured.
* View notifications.
* Access calendar-related information.

### 🖆 Calendar Integration

GNOME Calendar integration can connect supported calendar services and display scheduled events.

Available integrations depend on configured online accounts and installed calendar components.

For example, users may connect supported Google or Microsoft accounts through GNOME Online Accounts.

The calendar indicator can then display relevant event information.

# 🗁 System Status Indicators

The right side of the Top Bar contains system status indicators.

Modern GNOME versions group many of these indicators into the System Menu or Quick Settings interface.

### 🖆 Network Indicator

The network indicator provides information about network connectivity.

Depending on the hardware and configuration, it can display:

* Connected Wi-Fi network.
* Available wireless networks.
* Wired network status.
* Connection state.
* Network configuration access.

Users can select network controls to inspect available connections or open network settings.

### 🖆 Sound Indicator

The sound indicator provides access to audio controls.

Common controls include:

* System volume.
* Output device selection.
* Input device selection.
* Microphone status.
* Audio settings.

Available options depend on detected audio hardware and the active sound server.

### 🖆 Bluetooth Indicator

The Bluetooth control provides access to Bluetooth functionality.

Users can:

* Enable or disable Bluetooth.
* Inspect paired devices.
* Connect supported devices.
* Open Bluetooth settings.

Bluetooth controls appear when the system has the required Bluetooth hardware and software support.

### 🖆 Battery and Power Indicator

On laptops and other battery-powered devices, the system menu can display battery information.

Typical information includes:

* Battery percentage.
* Charging status.
* Power source.
* Power-related settings.

The available information depends on hardware support and power-management services.

### 🖆 Accessibility Indicator

Accessibility features provide alternative ways to interact with the desktop.

Depending on the enabled features, the system may expose controls for:

* Screen magnification.
* Screen reader functionality.
* On-screen keyboard.
* High-contrast settings.
* Accessibility preferences.

### 🖆 Other Indicators

Other system indicators may appear depending on installed applications and extensions.

Examples include:

* Input method indicators.
* Screen recording indicators.
* VPN connection information.
* Power management extensions.
* Third-party application indicators.

The availability and placement of indicators vary across GNOME releases.

# 🗁 Quick Settings

Quick Settings is a system control interface introduced in GNOME 43.

It groups commonly used desktop controls into a single menu.

Instead of opening individual settings applications, users can quickly change selected system features.

### 🖆 Opening Quick Settings

To open Quick Settings:

1. Locate the system status area on the right side of the Top Bar.
2. Click the system status area.
3. The Quick Settings menu appears.

Depending on the GNOME version, the menu may contain controls for:

* Network.
* Wi-Fi.
* Bluetooth.
* Audio output.
* Volume.
* Power mode.
* Battery information.
* Screen brightness.
* Airplane mode.
* Background application permissions or status.

Not every control is available on every system.

### 🖆 Quick Settings Layout

```mermaid
flowchart TD
    A["GNOME Top Bar"] --> B["System Status Area"]
    B --> C["Quick Settings"]
    C --> D["Network Controls"]
    C --> E["Bluetooth Controls"]
    C --> F["Audio Controls"]
    C --> G["Power Controls"]
    C --> H["Display Brightness"]
    C --> I["Other System Controls"]
    D --> J["System Configuration"]
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
```

### 🖆 Network Controls

Network controls allow users to manage wireless and wired connections.

Common actions include:

* Enable or disable Wi-Fi.
* Select an available wireless network.
* Disconnect from a network.
* Access network settings.
* Manage VPN connections where supported.

### 🖆 Bluetooth Controls

Bluetooth controls allow users to manage Bluetooth connectivity.

Users can enable or disable Bluetooth and access connected-device information.

Some device-management operations require opening the full Bluetooth settings interface.

### 🖆 Audio Controls

Quick Settings can provide access to sound volume and output-device selection.

For example, users can switch between:

* Built-in speakers.
* Headphones.
* HDMI audio output.
* Bluetooth audio devices.

The available devices depend on the system's audio configuration.

### 🖆 Brightness Controls

On supported devices, Quick Settings can provide a screen brightness slider.

This is commonly available on laptops with compatible display hardware.

External monitors may require separate display controls or hardware buttons.

### 🖆 Power Mode Controls

Some GNOME and Ubuntu configurations expose power profiles.

Examples may include:

* Performance.
* Balanced.
* Power Saver.

Available modes depend on hardware support and the system's power-profile management service.

# 🗁 Notifications

GNOME provides a notification system for displaying information from applications and desktop services.

Notifications can appear temporarily and remain accessible through the notification interface.

### 🖆 Notification Sources

Notifications may be generated by:

* Email applications.
* Messaging applications.
* Calendar services.
* System updates.
* Software installations.
* Background applications.
* Desktop services.

### 🖆 Notification Appearance

A notification may contain:

* Application name.
* Notification title.
* Message text.
* Application icon.
* Action buttons.
* Timestamp.

The appearance depends on the application and GNOME notification implementation.

### 🖆 Notification Center

The notification center provides access to recent notifications and calendar information.

In modern GNOME versions, it is generally accessed through the date and time area of the Top Bar.

Users can inspect available notifications and interact with supported actions.

### 🖆 Managing Notifications

GNOME allows users to configure notification behavior.

Depending on the application and GNOME version, users can:

* Enable or disable notifications.
* Control notification sounds.
* Configure lock-screen visibility.
* Adjust application-specific notification preferences.
* Enable Do Not Disturb.

These options are generally available through GNOME Settings.

# 🗁 Do Not Disturb

Do Not Disturb suppresses normal notification interruptions.

It is useful during meetings, presentations, focused development work, and other situations where notifications should not interrupt the user.

### 🖆 Enabling Do Not Disturb

A typical workflow is:

1. Open Quick Settings or the notification interface.
2. Locate the Do Not Disturb control.
3. Enable it.
4. Disable it when normal notifications are required again.

The control's exact location depends on the GNOME release.

### 🖆 Do Not Disturb Behavior

When enabled, Do Not Disturb generally suppresses notification banners.

The behavior of individual applications and special system notifications may differ.

Do Not Disturb does not necessarily stop applications from receiving messages or generating notifications.

# 🗁 Customizing the Top Bar

GNOME provides a relatively simple default Top Bar, but its appearance and functionality can be extended.

### 🖆 GNOME Settings

Some Top Bar-related behavior can be controlled through GNOME Settings.

Relevant settings may include:

* Date and time format.
* Calendar configuration.
* Notification preferences.
* Accessibility options.
* Power settings.
* Keyboard and input configuration.

Not all Top Bar controls have dedicated settings in GNOME Settings.

### 🖆 GNOME Shell Extensions

GNOME Shell extensions can modify the Top Bar and add additional functionality.

Examples of extension capabilities include:

* Changing the position of the clock.
* Adding system monitoring indicators.
* Displaying CPU and memory usage.
* Customizing the Top Bar appearance.
* Adding additional menus.
* Managing system indicators.

Extensions can significantly change the default GNOME interface.

### 🖆 Inspecting GNOME Extensions

List enabled extensions:

```bash
gnome-extensions list --enabled
```

List all installed extensions:

```bash
gnome-extensions list
```

Inspect an extension:

```bash
gnome-extensions info extension-name@example.com
```

Replace the example identifier with the actual extension UUID.

### 🖆 Enabling an Extension

```bash
gnome-extensions enable extension-name@example.com
```

### 🖆 Disabling an Extension

```bash
gnome-extensions disable extension-name@example.com
```

Extension availability and command behavior depend on the installed GNOME Shell version and extension installation state.

# 🗁 Date and Time Configuration

The Top Bar clock displays the system time, so correct time configuration is important.

Linux systems commonly use systemd services for time synchronization and timezone management.

### 🖆 Check Current Date and Time

```bash
date
```

### 🖆 Check Timezone and Synchronization

```bash
timedatectl status
```

This command displays information such as:

* Local time.
* Universal time.
* RTC time.
* Timezone.
* System clock synchronization.
* NTP service status.

### 🖆 List Available Timezones

```bash
timedatectl list-timezones
```

### 🖆 Set the Timezone

For example:

```bash
sudo timedatectl set-timezone Asia/Dhaka
```

Replace the timezone with the appropriate value for the system's location.

### 🖆 Enable Network Time Synchronization

```bash
sudo timedatectl set-ntp true
```

The actual synchronization mechanism depends on the installed time synchronization service.

# 🗁 Inspecting GNOME Top Bar and Session Information

GNOME Shell and its related services can be inspected using command-line tools.

### 🖆 Check GNOME Version

```bash
gnome-shell --version
```

### 🖆 Check Desktop Session Type

```bash
echo "$XDG_SESSION_TYPE"
```

Typical results include:

```text
wayland
```

or:

```text
x11
```

### 🖆 Check Desktop Environment

```bash
echo "$XDG_CURRENT_DESKTOP"
```

This can return values such as `GNOME` or distribution-specific desktop identifiers.

### 🖆 Inspect GNOME Shell Process

```bash
pgrep -a gnome-shell
```

### 🖆 Inspect Recent GNOME Shell Logs

```bash
journalctl -b /usr/bin/gnome-shell
```

This can help identify errors associated with GNOME Shell during the current boot.

# 🗁 Troubleshooting Top Bar and Quick Settings

### 🖆 Top Bar Is Missing

Possible causes include:

* GNOME Shell problems.
* A customization extension hiding the panel.
* A desktop session issue.
* Distribution-specific panel configuration.

Suggested checks:

1. Confirm that the GNOME desktop session is running.
2. Disable recently installed extensions.
3. Inspect GNOME Shell logs.
4. Log out and start a new desktop session if necessary.

### 🖆 Quick Settings Does Not Open

Possible causes include:

* GNOME Shell becoming unresponsive.
* Extension conflicts.
* Session configuration problems.
* Input or display issues.

Try opening the system menu using the mouse and keyboard.

If the problem continues, inspect GNOME Shell logs:

```bash
journalctl -b /usr/bin/gnome-shell
```

### 🖆 Network Indicator Is Missing

Check whether NetworkManager is running:

```bash
systemctl status NetworkManager
```

Check network devices:

```bash
nmcli device status
```

Check available network connections:

```bash
nmcli connection show
```

These commands help distinguish a missing desktop indicator from an underlying networking problem.

### 🖆 Bluetooth Control Is Missing

Check the Bluetooth service:

```bash
systemctl status bluetooth
```

Check whether a Bluetooth controller is detected:

```bash
bluetoothctl list
```

If no controller is detected, investigate hardware availability, firmware, drivers, and Bluetooth service configuration.

### 🖆 Volume Control Is Not Working

Inspect audio devices:

```bash
pactl list short sinks
```

Inspect audio sources:

```bash
pactl list short sources
```

Check the audio service:

```bash
systemctl --user status pipewire
```

On systems using PipeWire, these commands can help identify audio-device and service problems.

### 🖆 Clock Displays Incorrect Time

Check the current system time:

```bash
date
```

Check timezone configuration:

```bash
timedatectl status
```

Verify that the configured timezone and synchronization status are correct.

# 🗁 Practical Examples

### 🖆 Example: Connect to a Wi-Fi Network

1. Open Quick Settings.
2. Select the network control.
3. Enable Wi-Fi if it is disabled.
4. Select an available wireless network.
5. Enter the required credentials.
6. Confirm that the connection is active.

### 🖆 Example: Switch Audio Output

1. Open Quick Settings.
2. Locate the sound controls.
3. Open the output-device selector.
4. Select the required audio device.
5. Test the audio output.

### 🖆 Example: Enable Do Not Disturb

1. Open the notification interface or Quick Settings.
2. Locate Do Not Disturb.
3. Enable it.
4. Continue working without normal notification banners.
5. Disable it when finished.

### 🖆 Example: Diagnose a Missing Network Indicator

Run:

```bash
systemctl status NetworkManager
nmcli device status
```

Interpret the results:

* If NetworkManager is inactive, investigate the service.
* If the network device is unavailable, investigate hardware and driver detection.
* If networking works but the indicator is missing, investigate GNOME Shell and extensions.

# 🗁 Best Practices

* Keep the Top Bar simple and avoid unnecessary indicators.
* Use Quick Settings for frequently accessed system controls.
* Configure the system timezone correctly.
* Keep notification settings appropriate for focused work.
* Use Do Not Disturb during presentations and meetings.
* Install GNOME Shell extensions only when their functionality is needed.
* Check extension compatibility after GNOME upgrades.
* Use `nmcli`, `bluetoothctl`, and audio diagnostic commands to separate system-service problems from desktop-interface problems.
* Inspect GNOME Shell logs when panel or Quick Settings behavior becomes unstable.

# 🗁 Knowledge Check

1. What is the purpose of the GNOME Top Bar?
2. What are the three common areas of the Top Bar?
3. Where is the Activities button normally located?
4. What happens when users click the date and time indicator?
5. What is Quick Settings?
6. Which GNOME version introduced Quick Settings?
7. What types of controls can appear in Quick Settings?
8. What is the purpose of Do Not Disturb?
9. Which command displays timezone and time synchronization information?
10. How can users inspect enabled GNOME Shell extensions?
11. Which command checks NetworkManager service status?
12. How can users investigate missing Bluetooth controls?

### 🖆 Practical Exercises

**Exercise 1: Explore the Top Bar**

* Identify the Activities button.
* Locate the date and time indicator.
* Open the system status menu.
* Identify available system controls.

**Exercise 2: Explore Quick Settings**

* Open Quick Settings.
* Inspect network controls.
* Inspect Bluetooth controls.
* Inspect audio controls.
* Identify available power and brightness controls.

**Exercise 3: Configure Notifications**

* Open notification settings.
* Inspect application-specific notification options.
* Enable Do Not Disturb.
* Verify the notification behavior.
* Disable Do Not Disturb.

**Exercise 4: Inspect Time Configuration**

Run:

```bash
date
timedatectl status
```

Identify the timezone, local time, and synchronization status.

**Exercise 5: Inspect System Services**

Run:

```bash
systemctl status NetworkManager
systemctl status bluetooth
```

Determine whether the networking and Bluetooth services are active.

# 🗁 Key Takeaways

* The GNOME Top Bar provides access to desktop navigation, date and time, notifications, and system status.
* Quick Settings groups commonly used system controls into one interface.
* The date and time indicator provides access to calendar and notification information.
* System indicators expose features such as networking, audio, Bluetooth, and power management.
* Do Not Disturb helps reduce notification interruptions.
* GNOME Shell extensions can customize the Top Bar and add additional indicators.
* Linux command-line tools can help diagnose problems with the services behind desktop controls.

# 🗁 Further Reading

* [GNOME Desktop Documentation](https://help.gnome.org/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [systemd timedatectl Documentation](https://www.freedesktop.org/software/systemd/man/latest/timedatectl.html)
* [NetworkManager Documentation](https://networkmanager.dev/docs/)
* [PipeWire Documentation](https://docs.pipewire.org/)
