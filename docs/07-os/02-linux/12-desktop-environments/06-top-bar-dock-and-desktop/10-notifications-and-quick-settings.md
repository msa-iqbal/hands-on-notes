# Notifications and Quick Settings

GNOME provides a notification system and Quick Settings panel that allow users to monitor application events and quickly control common desktop features.

In Ubuntu, these features are integrated into the GNOME Shell top bar.

Notifications display information about application activities, system events, reminders, and background operations. Quick Settings provides convenient access to controls such as Wi-Fi, Bluetooth, sound, power mode, and other system features.

Understanding these components helps you manage desktop notifications, customize system behavior, and troubleshoot common GNOME desktop issues.

# 🗁 Understanding GNOME Notifications

Notifications are messages displayed by the desktop environment when applications or system services need to communicate information to the user.

Common notification examples include:

* New email messages.
* Incoming chat messages.
* Download completion.
* Software updates.
* Calendar reminders.
* Battery status changes.
* Network connectivity events.
* Application alerts.

GNOME displays notifications through its notification system, which integrates with applications using desktop notification services.

# 🗁 Understanding the GNOME Notification Area

GNOME provides a notification area integrated with the top bar and calendar interface.

You can access notifications by clicking the clock and calendar area in the top bar.

Depending on your GNOME version, the panel may contain:

* Current date and time.
* Calendar.
* Notification history.
* Upcoming events.
* Do Not Disturb controls.

The exact layout can differ between GNOME releases and Ubuntu customizations.

# 🗁 View Notifications

To view notifications:

1. Click the clock and calendar area in the GNOME top bar.
2. Inspect the notification area.
3. Select a notification to open its associated application or content.
4. Dismiss notifications that are no longer needed.

You can also use the keyboard shortcut supported by your GNOME version to open the notification calendar or panel.

# 🗁 Dismiss Individual Notifications

Notifications can usually be dismissed individually.

Depending on the notification type:

* Click its close button.
* Use the notification's dismissal action.
* Open the notification panel and clear the item.

Some notifications may remain available in notification history, while transient notifications disappear automatically.

# 🗁 Clear All Notifications

GNOME provides a way to clear accumulated notifications.

To clear notifications:

1. Open the clock and calendar panel.
2. Locate the notification section.
3. Select the clear or dismiss-all option if available.

The exact interface depends on the GNOME version and notification type.

Clearing notifications does not delete the original messages, emails, or files from their applications.

# 🗁 Enable or Disable Do Not Disturb

Do Not Disturb prevents ordinary application notifications from interrupting your work.

When enabled, notifications may be suppressed from appearing as pop-up banners.

To enable it:

1. Open the clock and calendar panel.
2. Locate the Do Not Disturb control.
3. Enable the option.

To disable it, repeat the process and turn the option off.

Do Not Disturb generally affects notification presentation rather than stopping applications from receiving messages.

Some important system notifications may still be handled differently.

# 🗁 Configure Application Notifications

GNOME allows users to control notification behavior for individual applications.

Open Ubuntu Settings:

```bash
gnome-control-center notifications
```

The Notifications panel may provide options such as:

* Enable or disable notifications.
* Show notification banners.
* Display notifications on the lock screen.
* Show notification content.
* Configure application-specific notification behavior.

Available options depend on the application and GNOME version.

# 🗁 Manage Notifications Through Settings

You can manage notifications through the graphical interface.

Follow these steps:

1. Open **Settings**.
2. Select **Notifications**.
3. Review the available notification options.
4. Select an application.
5. Enable or disable its notifications.
6. Configure banner and lock-screen behavior when available.

For example, you may disable notification banners for a development application while keeping notifications enabled for email and messaging applications.

# 🗁 Understand Notification Permissions

Applications can request permission to display notifications.

The notification system determines whether an application can present notifications based on its integration with the desktop environment.

Applications may use:

* Desktop notification APIs.
* D-Bus notification services.
* Application-specific notification settings.
* Desktop portal interfaces.

The D-Bus notification service commonly uses this interface:

```text
org.freedesktop.Notifications
```

Inspect the notification service:

```bash
busctl --user list | grep -i notification
```

The service name and implementation may vary by desktop environment.

# 🗁 Understanding Quick Settings

Quick Settings is a GNOME Shell interface that provides quick access to commonly used system controls.

It is integrated into the system status area of the top bar.

Common controls include:

| Control | Purpose |
|---|---|
| Wi-Fi | Manage wireless network connections |
| Bluetooth | Enable or disable Bluetooth |
| Sound | Adjust audio output and volume |
| Microphone | Manage microphone input |
| Power Mode | Select available power profiles |
| Battery | Inspect battery information |
| Night Light | Reduce blue-light output |
| Airplane Mode | Disable wireless communication features |
| Accessibility | Access supported accessibility features |
| Settings | Open system configuration |

The available controls depend on hardware, installed services, and Ubuntu version.

# 🗁 Open Quick Settings

To open Quick Settings:

1. Locate the system status area on the right side of the GNOME top bar.
2. Click the combined system status area.
3. The Quick Settings panel appears.
4. Select a control to access its options.

You can use the panel to manage frequently used system features without opening the full Settings application.

# 🗁 Manage Wi-Fi Through Quick Settings

Quick Settings provides convenient access to wireless networking.

To manage Wi-Fi:

1. Open Quick Settings.
2. Select the Wi-Fi control.
3. Enable or disable wireless networking.
4. Select an available network.
5. Enter the network password when required.

You can inspect network devices from the terminal:

```bash
nmcli device status
```

Display available wireless networks:

```bash
nmcli device wifi list
```

Display the active network connection:

```bash
nmcli connection show --active
```

Connect to a wireless network:

```bash
nmcli device wifi connect "NETWORK_NAME" password "NETWORK_PASSWORD"
```

Replace the placeholders with your network details.

# 🗁 Manage Bluetooth Through Quick Settings

Quick Settings allows you to enable or disable Bluetooth and access connected devices.

To manage Bluetooth:

1. Open Quick Settings.
2. Select Bluetooth.
3. Enable or disable Bluetooth.
4. Open Bluetooth settings to manage paired devices.

Inspect Bluetooth service status:

```bash
systemctl status bluetooth
```

Inspect Bluetooth adapters:

```bash
bluetoothctl list
```

Open the Bluetooth interactive interface:

```bash
bluetoothctl
```

Inside the interface, run:

```text
show
devices
paired-devices
exit
```

# 🗁 Control Sound and Audio Devices

The sound control provides access to volume and audio device selection.

You can use it to:

* Increase or decrease output volume.
* Mute or unmute sound.
* Select an audio output device.
* Manage microphone input.
* Open detailed sound settings.

To inspect audio devices, use:

```bash
wpctl status
```

On systems using PipeWire, this command displays available audio devices and streams.

You can also inspect PulseAudio-compatible information:

```bash
pactl info
pactl list short sinks
pactl list short sources
```

Ubuntu releases commonly use PipeWire with PulseAudio compatibility, although the actual audio configuration depends on the installation.

# 🗁 Manage Power Mode

Some Ubuntu systems provide power profiles through Quick Settings.

Common profiles include:

| Power profile | Purpose |
|---|---|
| Power Saver | Reduces energy consumption |
| Balanced | Balances performance and power usage |
| Performance | Prioritizes system performance when supported |

Available profiles depend on hardware and power-management support.

Inspect available power profiles:

```bash
powerprofilesctl list
```

Display the active profile:

```bash
powerprofilesctl get
```

Change the power profile:

```bash
powerprofilesctl set balanced
```

Other possible values include:

```bash
powerprofilesctl set power-saver
```

```bash
powerprofilesctl set performance
```

Only profiles supported by the system can be selected.

# 🗁 Configure Night Light

Night Light adjusts the display color temperature to make the screen appear warmer.

This feature can be useful when working in low-light environments.

To configure Night Light:

1. Open **Settings**.
2. Select **Displays**.
3. Locate **Night Light**.
4. Enable or disable the feature.
5. Configure the schedule and color temperature.

The exact controls depend on the GNOME version and display configuration.

# 🗁 Manage Airplane Mode

Airplane Mode provides a convenient way to disable wireless communication features.

Depending on hardware and system configuration, it may affect:

* Wi-Fi.
* Bluetooth.
* Mobile broadband.

To enable or disable Airplane Mode:

1. Open Quick Settings.
2. Locate Airplane Mode.
3. Toggle the control.

Inspect wireless device states:

```bash
nmcli radio all
```

Enable Wi-Fi:

```bash
nmcli radio wifi on
```

Disable Wi-Fi:

```bash
nmcli radio wifi off
```

Enable Bluetooth:

```bash
rfkill unblock bluetooth
```

Disable Bluetooth:

```bash
rfkill block bluetooth
```

The `rfkill` commands control radio blocking where supported. They do not replace all device-specific Bluetooth configuration.

# 🗁 Configure Quick Settings and System Extensions

GNOME Shell extensions can modify the top bar and system status area.

Examples include extensions that:

* Add additional system indicators.
* Display CPU and memory usage.
* Add clipboard history.
* Customize the top bar.
* Provide additional power controls.
* Modify the Quick Settings interface.

Before installing an extension, verify that it supports your GNOME Shell version.

List enabled extensions:

```bash
gnome-extensions list --enabled
```

List all installed extensions:

```bash
gnome-extensions list
```

Inspect a specific extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Extensions that modify the system status area may conflict with other extensions.

# 🗁 Inspect Notification and Quick Settings Services

GNOME relies on several desktop services and system components to provide notifications and Quick Settings functionality.

Inspect the user D-Bus services:

```bash
busctl --user list
```

Search for notification-related services:

```bash
busctl --user list | grep -i notification
```

Inspect NetworkManager:

```bash
systemctl status NetworkManager
```

Inspect Bluetooth:

```bash
systemctl status bluetooth
```

Inspect power profile management:

```bash
systemctl status power-profiles-daemon
```

A service may be absent when its corresponding feature or package is not installed.

# 🗁 Troubleshooting Notifications and Quick Settings

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Notifications do not appear | Application notifications are disabled | Check notification settings |
| Notification banners are missing | Do Not Disturb is enabled | Disable Do Not Disturb |
| Notifications appear on the lock screen | Lock-screen notification display is enabled | Change notification privacy settings |
| Quick Settings does not open | GNOME Shell issue or extension conflict | Inspect extensions and logs |
| Wi-Fi control is unavailable | Network device or NetworkManager issue | Inspect `nmcli device status` |
| Bluetooth control is missing | Bluetooth adapter or service issue | Inspect `bluetoothctl list` and service status |
| Sound control is missing | Audio service or device issue | Inspect `wpctl status` |
| Power profiles are unavailable | Hardware or service does not support them | Inspect `powerprofilesctl list` |
| System indicators disappear | Conflicting GNOME extensions | Disable recently installed extensions |

Inspect GNOME Shell logs:

```bash
journalctl --user -b | grep -i gnome-shell
```

Inspect NetworkManager logs:

```bash
journalctl -u NetworkManager -b
```

Inspect Bluetooth logs:

```bash
journalctl -u bluetooth -b
```

Inspect notification-related messages:

```bash
journalctl --user -b | grep -i notification
```

# 🗁 Practical Lab

**Objective:** Manage notifications and Quick Settings in Ubuntu GNOME.

**STEP 1: OPEN NOTIFICATION SETTINGS**

Run:

```bash
gnome-control-center notifications
```

Inspect application notification permissions.

**STEP 2: CONFIGURE DO NOT DISTURB**

Open the clock and calendar panel.

Enable Do Not Disturb and observe how notification banners behave.

Disable it again after testing.

**STEP 3: INSPECT NETWORK DEVICES**

Run:

```bash
nmcli device status
```

Identify the available network interfaces.

**STEP 4: INSPECT BLUETOOTH**

Run:

```bash
bluetoothctl list
```

Identify available Bluetooth adapters.

**STEP 5: INSPECT AUDIO DEVICES**

Run:

```bash
wpctl status
```

Identify the available audio output and input devices.

**STEP 6: INSPECT POWER PROFILES**

Run:

```bash
powerprofilesctl list
```

Check which power profiles your system supports.

**STEP 7: INSPECT GNOME EXTENSIONS**

Run:

```bash
gnome-extensions list --enabled
```

Identify extensions that modify the top bar or system status area.

**STEP 8: INSPECT GNOME SHELL LOGS**

Run:

```bash
journalctl --user -b | grep -i gnome-shell
```

Review relevant messages.

# 🗁 Knowledge Check

1. What is the purpose of GNOME notifications?
2. Where can you access the GNOME notification panel?
3. What does Do Not Disturb control?
4. How can you configure notifications for individual applications?
5. What is Quick Settings?
6. Which network-management command displays available devices?
7. How can you inspect Bluetooth adapters?
8. Which command displays PipeWire audio devices?
9. What does `powerprofilesctl` manage?
10. How can GNOME Shell extensions affect Quick Settings?

# 🗁 Key Takeaways

* GNOME notifications display application events and system messages.
* The clock and calendar area provides access to notifications.
* Do Not Disturb controls notification interruptions.
* Application notification behavior can be configured through Ubuntu Settings.
* Quick Settings provides convenient access to frequently used system controls.
* NetworkManager, Bluetooth, PipeWire, and power-management services support many Quick Settings features.
* GNOME Shell extensions can customize the top bar and system status area.
* System logs and command-line utilities help diagnose notification and Quick Settings problems.

# 🗁 Further Reading

* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [NetworkManager Documentation](https://networkmanager.dev/docs/)
* [PipeWire Documentation](https://pipewire.org/)
* [BlueZ Documentation](http://www.bluez.org/)
