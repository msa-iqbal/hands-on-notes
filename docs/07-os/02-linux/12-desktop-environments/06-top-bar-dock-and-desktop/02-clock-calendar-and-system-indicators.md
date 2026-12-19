# Clock, Calendar and System Indicators

The GNOME desktop provides integrated clock, calendar, and system status indicators through the GNOME Top Bar. These components help users monitor time, manage notifications, view calendar information, and access important system controls.

In Ubuntu, the clock appears in the center of the top bar, while system indicators are grouped on the right side.

# 🗁 Understanding the Clock and Calendar

The GNOME clock displays the current date and time.

Clicking the clock opens the calendar and notification panel.

Depending on the GNOME version and configuration, this panel can display:

* Current date and time.
* Monthly calendar.
* Upcoming calendar events.
* Notifications.
* Notification history.
* Do Not Disturb controls.

The calendar provides a quick way to inspect dates without opening a separate calendar application.

# 🗁 Clock Display Configuration

GNOME supports several clock display preferences.

Common options include:

* 12-hour or 24-hour format.
* Date visibility.
* Weekday visibility.
* Seconds visibility.
* Calendar week numbers.

Some options are available through GSettings, while others depend on the GNOME Shell version or installed extensions.

# 🗁 Configure the 12-Hour and 24-Hour Clock

GNOME uses the `clock-format` setting to control the time format.

Check the current value:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Enable the 24-hour format:

```bash
gsettings set org.gnome.desktop.interface clock-format '24h'
```

Enable the 12-hour format:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

# 🗁 Configure Date and Time Settings

Ubuntu provides a graphical interface for managing system date and time.

Open:

**Settings → System → Date and Time**

Depending on the Ubuntu release, the exact navigation labels may differ.

Common settings include:

* Automatic date and time.
* Automatic time zone.
* Manual date and time.
* 12-hour or 24-hour clock format.

When automatic time synchronization is enabled, Ubuntu can synchronize the system clock with network time services.

# 🗁 Understanding the GNOME Calendar Panel

The calendar panel provides a compact monthly calendar.

It helps users:

* Check the current date.
* Navigate between months.
* Identify the selected day.
* View calendar events when supported.
* Access notifications.

Calendar event integration depends on configured online accounts and compatible calendar applications.

For example, GNOME Calendar can integrate with supported online calendar services through GNOME Online Accounts.

# 🗁 Understanding System Indicators

System indicators display the status of important hardware and software services.

They are generally grouped on the right side of the GNOME Top Bar.

Common indicators include:

| Indicator | Purpose |
|---|---|
| Network | Displays network connectivity |
| Wi-Fi | Shows wireless connection status |
| Bluetooth | Displays Bluetooth availability and connection status |
| Sound | Controls audio output and volume |
| Battery | Displays battery charge and power status |
| Power | Provides power and session actions |
| Accessibility | Provides accessibility-related controls |

The available indicators depend on hardware, system services, and GNOME configuration.

# 🗁 Network Indicator

The network indicator provides access to network connection information.

Depending on the system, it can display:

* Connected Wi-Fi networks.
* Available wireless networks.
* Wired network status.
* VPN connections.
* Network settings.

Ubuntu commonly uses NetworkManager to manage network connections.

Check its service status:

```bash
systemctl status NetworkManager
```

List available network devices:

```bash
nmcli device status
```

Display active connections:

```bash
nmcli connection show --active
```

# 🗁 Bluetooth Indicator

The Bluetooth indicator provides access to Bluetooth functionality.

Users can:

* Enable or disable Bluetooth.
* Connect paired devices.
* Disconnect devices.
* Open Bluetooth settings.
* Manage device pairing.

Ubuntu commonly uses BlueZ as its Bluetooth protocol stack.

Check the Bluetooth service:

```bash
systemctl status bluetooth
```

Check Bluetooth controller information:

```bash
bluetoothctl list
```

Open the interactive Bluetooth management interface:

```bash
bluetoothctl
```

# 🗁 Sound Indicator

The sound indicator provides quick access to audio controls.

Typical controls include:

* Output volume.
* Input volume.
* Audio output device selection.
* Microphone settings.
* Sound settings.

Modern Ubuntu releases commonly use PipeWire for audio processing, often with WirePlumber managing audio sessions.

Check available audio devices:

```bash
wpctl status
```

Display the current default audio volume:

```bash
wpctl get-volume @DEFAULT_AUDIO_SINK@
```

Set the default output volume to 50 percent:

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 0.5
```

# 🗁 Battery and Power Indicator

On supported laptops, GNOME displays a battery indicator.

It can provide information about:

* Current battery percentage.
* Charging status.
* Power source.
* Power mode.
* Battery-related settings.

Inspect battery information:

```bash
upower -e
```

Identify the battery device and inspect its properties:

```bash
upower -i /org/freedesktop/UPower/devices/battery_BAT0
```

The device path can differ between computers.

Desktop computers without a supported battery device may not display a battery indicator.

# 🗁 Accessibility Indicator

GNOME provides accessibility features for users who need alternative interaction methods.

Depending on the configuration, available features can include:

* Screen reader.
* Screen magnifier.
* High contrast.
* Large text.
* On-screen keyboard.
* Slow keys.
* Sticky keys.
* Mouse keys.

Accessibility options can be configured through:

**Settings → Accessibility**

The accessibility indicator may appear when relevant features are enabled.

# 🗁 Do Not Disturb and Notifications

GNOME provides notification controls through the calendar and notification panel.

Do Not Disturb can suppress notification pop-ups while allowing users to review notifications later.

Notification behavior can also be configured for individual applications.

Open:

**Settings → Notifications**

You can manage:

* Application notification permissions.
* Notification banners.
* Lock-screen notifications.
* Sound alerts.
* Do Not Disturb behavior.

# 🗁 System Indicator Architecture

GNOME Shell coordinates the top bar interface with underlying system services.

```mermaid
flowchart TD
    A[GNOME Shell] --> B[Top Bar]
    B --> C[Clock and Calendar]
    B --> D[System Indicators]
    C --> E[Calendar Events]
    C --> F[Notifications]
    D --> G[NetworkManager]
    D --> H[BlueZ]
    D --> I[PipeWire]
    D --> J[UPower]
    D --> K[Accessibility Services]
```

The indicators provide graphical access to services that operate independently of the top bar.

# 🗁 Troubleshooting Clock and Indicator Problems

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Incorrect clock format | Incorrect clock preference | Check `clock-format` |
| Wrong system time | Time synchronization problem | Check date and time settings |
| Incorrect time zone | Wrong time zone configuration | Select the correct time zone |
| Missing network indicator | NetworkManager or Shell issue | Check NetworkManager |
| Bluetooth indicator missing | Bluetooth service unavailable | Check BlueZ service |
| No sound controls | Audio service problem | Inspect PipeWire and WirePlumber |
| Battery indicator missing | Unsupported or unavailable battery device | Inspect UPower devices |
| Notifications not appearing | Application notification permissions | Review notification settings |

Check the current system time:

```bash
timedatectl
```

Display available time zones:

```bash
timedatectl list-timezones
```

Set a time zone:

```bash
sudo timedatectl set-timezone Asia/Dhaka
```

Check synchronization status:

```bash
timedatectl show --property=NTPSynchronized
```

Inspect recent GNOME Shell messages:

```bash
journalctl --user -b | grep -i gnome-shell
```

# 🗁 Practical Lab

**Objective:** Explore the GNOME clock, calendar, and system indicators.

**STEP 1: INSPECT THE CLOCK**

1. Locate the clock in the center of the top bar.
2. Click it.
3. Explore the calendar and notification panel.

**STEP 2: CHANGE THE CLOCK FORMAT**

Execute:

```bash
gsettings set org.gnome.desktop.interface clock-format '24h'
```

Verify the result:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

**STEP 3: INSPECT NETWORK STATUS**

Run:

```bash
nmcli device status
```

Compare the output with the network indicator in Quick Settings.

**STEP 4: INSPECT BLUETOOTH STATUS**

Run:

```bash
systemctl status bluetooth
```

Open Bluetooth settings and inspect available devices.

**STEP 5: INSPECT AUDIO DEVICES**

Run:

```bash
wpctl status
```

Identify the default audio output device.

**STEP 6: INSPECT SYSTEM TIME**

Run:

```bash
timedatectl
```

Verify the time zone and synchronization status.

# 🗁 Knowledge Check

1. Where is the GNOME clock displayed?
2. What happens when you click the clock?
3. Which GSettings key controls the 12-hour and 24-hour clock format?
4. Which service manages network connections in Ubuntu?
5. Which Bluetooth protocol stack is commonly used by Ubuntu?
6. What command displays PipeWire audio devices?
7. Which service provides battery information to GNOME?
8. What is the purpose of Do Not Disturb?
9. Which command displays the current system time and time zone?
10. How can you configure the system time zone?

# 🗁 Key Takeaways

* GNOME integrates the clock, calendar, notifications, and system indicators into the top bar.
* The clock panel provides access to calendar information and notifications.
* GSettings controls supported clock preferences.
* NetworkManager manages network connections.
* BlueZ provides Bluetooth functionality.
* PipeWire and WirePlumber provide modern Linux audio infrastructure.
* UPower provides power and battery information.
* System indicators offer graphical access to underlying operating system services.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Shell](https://gitlab.gnome.org/GNOME/gnome-shell)
* [NetworkManager Documentation](https://networkmanager.dev/docs/)
* [BlueZ Project](http://www.bluez.org/)
* [PipeWire Documentation](https://docs.pipewire.org/)
* [UPower Documentation](https://upower.freedesktop.org/)
