# GNOME Settings

GNOME Settings is the primary graphical configuration application of the GNOME desktop environment. It provides a centralized interface for managing desktop preferences, hardware configuration, network connections, user accounts, privacy, accessibility, and other system features.

Instead of requiring users to edit configuration files or execute terminal commands, GNOME Settings exposes many common configuration options through graphical controls.

Understanding GNOME Settings is useful for configuring Ubuntu and other GNOME-based Linux distributions, troubleshooting desktop problems, and managing the user experience.

# 🗁 Introduction to GNOME Settings

### 🖆 What Is GNOME Settings?

GNOME Settings is a graphical application that allows users to configure the GNOME desktop and supported system features.

Its application name is **Settings**, and its executable command is generally:

```bash
gnome-control-center
```

It is commonly included by default in GNOME-based distributions such as Ubuntu.

### 🖆 Main Responsibilities

GNOME Settings provides configuration interfaces for:

* Display resolution and monitor arrangement.
* Network connections.
* Wi-Fi and Bluetooth.
* Keyboard and mouse.
* Sound devices and volume.
* Power management.
* Appearance and desktop behavior.
* Notifications.
* Privacy and security-related preferences.
* Accessibility.
* User accounts.
* Date and time.
* Region and language.
* Default applications.

The available categories depend on the installed GNOME version, distribution, hardware, and system configuration.

# 🗁 Opening GNOME Settings

### 🖆 Using Activities Overview

1. Press the Super key.
2. Type `Settings`.
3. Select the Settings application.

### 🖆 Using the Application Grid

1. Open Activities Overview.
2. Open the application grid.
3. Locate the Settings icon.
4. Select it.

### 🖆 Using the Terminal

Launch the complete Settings application:

```bash
gnome-control-center
```

Open a specific settings panel:

```bash
gnome-control-center display
```

Other examples:

```bash
gnome-control-center network
gnome-control-center keyboard
gnome-control-center sound
gnome-control-center power
gnome-control-center privacy
```

Panel names can vary across GNOME releases. If a command does not open the expected panel, inspect the available options:

```bash
gnome-control-center --help
```

# 🗁 GNOME Settings Interface

### 🖆 Interface Structure

GNOME Settings generally uses a category-based navigation layout.

The main window contains a navigation area and a configuration area.

```mermaid
flowchart TD
    A["GNOME Settings"]
    A --> B["Navigation Categories"]
    A --> C["Configuration Panel"]
    B --> D["Network"]
    B --> E["Display"]
    B --> F["Sound"]
    B --> G["Keyboard"]
    B --> H["Power"]
    B --> I["Appearance"]
    C --> J["Settings Controls"]
    J --> K["User Preferences"]
    J --> L["Hardware Configuration"]
    J --> M["System Preferences"]
```

### 🖆 Navigation Categories

Categories organize configuration options by functionality.

For example:

* Network contains connection-related settings.
* Display contains monitor and screen configuration.
* Sound contains audio input and output configuration.
* Keyboard contains keyboard layout and shortcut configuration.
* Appearance contains visual preferences.

### 🖆 Configuration Panels

Each category opens a dedicated panel containing controls related to that feature.

Depending on the panel, controls may include:

* Toggle switches.
* Drop-down menus.
* Sliders.
* Text fields.
* Device selectors.
* Configuration buttons.

Changes may be applied immediately or require confirmation, depending on the feature.

# 🗁 Display Settings

### 🖆 Purpose

The Display panel manages connected monitors and graphical display configuration.

Common options include:

* Screen resolution.
* Refresh rate.
* Display scaling.
* Monitor arrangement.
* Primary display selection.
* Screen orientation.
* Night Light, where supported.

### 🖆 Resolution

Resolution determines the number of pixels used to display the desktop.

Common resolutions include:

| Resolution | Pixel Dimensions |
|---|---|
| HD | 1280 × 720 |
| Full HD | 1920 × 1080 |
| QHD | 2560 × 1440 |
| 4K UHD | 3840 × 2160 |

Higher resolutions provide more display detail but may require additional GPU resources.

### 🖆 Display Scaling

Display scaling changes the effective size of graphical interface elements.

It is especially useful for high-resolution displays where text and controls may otherwise appear too small.

### 🖆 Multiple Monitors

GNOME Settings can manage multiple connected displays.

Users can configure:

* Monitor arrangement.
* Primary display.
* Resolution for individual displays.
* Orientation.
* Mirroring or extending the desktop, where supported.

The available options depend on the display hardware, graphics driver, and session type.

# 🗁 Network Settings

### 🖆 Purpose

The Network panel manages network connectivity.

Common configuration options include:

* Ethernet connections.
* Wi-Fi connections.
* VPN connections.
* Network proxy settings.

Bluetooth is generally managed through its own Settings panel.

### 🖆 Ethernet

Ethernet settings allow users to inspect and configure wired network connections.

Depending on the network configuration, options may include:

* Automatic IP configuration using DHCP.
* Manual IPv4 configuration.
* Manual IPv6 configuration.
* DNS servers.
* Network routes.
* Link-related information.

### 🖆 Wi-Fi

The Wi-Fi panel allows users to:

* Enable or disable Wi-Fi.
* View available wireless networks.
* Connect to a wireless network.
* Disconnect from a network.
* Manage saved connections.
* Configure supported wireless security options.

### 🖆 VPN

VPN settings allow users to configure supported virtual private network connections.

Available VPN protocols depend on installed network plugins and system support.

### 🖆 Proxy

Proxy settings control how supported applications access network resources through proxy servers.

Configuration options may include:

* Disabled proxy.
* Automatic proxy configuration.
* Manual proxy configuration.

Not every application necessarily uses the desktop proxy configuration.

# 🗁 Bluetooth Settings

### 🖆 Purpose

The Bluetooth panel manages Bluetooth functionality and supported wireless devices.

Common device types include:

* Keyboards.
* Mice.
* Headphones.
* Speakers.
* Controllers.
* Mobile devices.

### 🖆 Bluetooth Operations

Users can typically:

* Enable or disable Bluetooth.
* Discover nearby devices.
* Pair new devices.
* Connect paired devices.
* Disconnect devices.
* Remove saved device connections.

### 🖆 Inspect Bluetooth from the Terminal

Check the Bluetooth service:

```bash
systemctl status bluetooth
```

List Bluetooth controllers:

```bash
bluetoothctl list
```

Open the Bluetooth command-line interface:

```bash
bluetoothctl
```

GNOME Settings provides the graphical interface, while these commands help inspect and manage the underlying Bluetooth infrastructure.

# 🗁 Sound Settings

### 🖆 Purpose

The Sound panel manages audio input and output devices.

Common settings include:

* Output device selection.
* Input device selection.
* Output volume.
* Input volume.
* Microphone mute.
* System sound volume.
* Application audio streams, depending on the interface and configuration.

### 🖆 Output Devices

Output devices produce audio.

Examples include:

* Built-in speakers.
* Headphones.
* HDMI audio.
* USB audio devices.
* Bluetooth speakers.

### 🖆 Input Devices

Input devices capture audio.

Examples include:

* Built-in microphones.
* USB microphones.
* Headset microphones.
* Webcam microphones.

### 🖆 Audio Architecture

Modern GNOME distributions commonly use PipeWire for audio and multimedia processing, often with WirePlumber managing session policy.

A simplified relationship is:

```mermaid
flowchart TD
    A["GNOME Sound Settings"]
    B["Audio Session Management"]
    C["PipeWire"]
    D["Audio Devices"]
    E["Applications"]

    A --> B
    B --> C
    E <--> C
    C <--> D
```

The exact audio stack depends on the Linux distribution and release.

# 🗁 Keyboard Settings

### 🖆 Purpose

The Keyboard panel manages keyboard input and shortcuts.

Common options include:

* Keyboard layout.
* Input sources.
* Typing preferences.
* Keyboard shortcuts.
* Accessibility-related keyboard features.

### 🖆 Keyboard Layout

Keyboard layouts determine how physical keys map to characters and symbols.

Examples include:

* English (US).
* English (UK).
* Other regional and language-specific layouts.

Multiple input sources can be configured for multilingual typing.

### 🖆 Keyboard Shortcuts

GNOME provides shortcuts for common desktop operations.

Examples include:

| Shortcut | Action |
|---|---|
| Super | Open Activities Overview |
| Super + A | Open application grid |
| Super + L | Lock the screen |
| Alt + Tab | Switch between windows |
| Super + Tab | Switch between applications |
| Print Screen | Open screenshot functionality, depending on configuration |

The actual shortcut behavior can vary by GNOME version and distribution.

### 🖆 Customize Shortcuts

1. Open Settings.
2. Select Keyboard.
3. Locate the keyboard shortcuts section.
4. Choose the shortcut category.
5. Select the action to modify.
6. Enter the desired key combination.

Some shortcuts are controlled by applications or extensions rather than the main GNOME Settings interface.

# 🗁 Mouse and Touchpad Settings

### 🖆 Purpose

The mouse and touchpad settings control pointer and pointing-device behavior.

Common options include:

* Pointer speed.
* Primary mouse button.
* Natural scrolling.
* Touchpad enablement.
* Tap-to-click.
* Two-finger scrolling.
* Multi-finger gestures, where supported.

### 🖆 Mouse Configuration

Mouse settings allow users to adjust pointer behavior and button preferences.

### 🖆 Touchpad Configuration

Touchpad settings are useful for laptop users.

Depending on hardware and session support, users can configure:

* Tap-to-click.
* Scroll direction.
* Pointer speed.
* Touchpad enablement.
* Multi-finger gestures.

# 🗁 Power Settings

### 🖆 Purpose

The Power panel manages power-related desktop preferences.

Available options depend on the hardware and distribution.

Common options include:

* Screen blanking timeout.
* Automatic suspend.
* Power mode.
* Battery information.
* Power-related behavior when the laptop lid is closed.

### 🖆 Power Modes

Some systems provide different power profiles.

Typical modes include:

| Mode | General Behavior |
|---|---|
| Power Saver | Prioritizes energy efficiency |
| Balanced | Balances performance and power consumption |
| Performance | Prioritizes system responsiveness and performance |

Not all hardware exposes all power modes.

### 🖆 Inspect Power Profiles

On systems using power-profiles-daemon:

```bash
powerprofilesctl
```

Show available profiles:

```bash
powerprofilesctl list
```

Inspect the current profile:

```bash
powerprofilesctl get
```

Change the profile, when supported:

```bash
powerprofilesctl set balanced
```

The command-line tool may not be installed on every distribution.

# 🗁 Appearance Settings

### 🖆 Purpose

The Appearance panel manages visual aspects of the GNOME desktop.

Common options include:

* Light and dark appearance.
* Accent colors.
* Wallpaper selection.
* Application appearance preferences.

The exact customization options depend on the GNOME version and distribution.

### 🖆 Light and Dark Appearance

GNOME supports light and dark color schemes.

Applications that respect the desktop color-scheme preference can adjust their appearance accordingly.

The preference can also be inspected using GSettings:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Set dark appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Set light appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

These settings affect applications that honor the color-scheme preference. They do not guarantee that every application will change its appearance.

### 🖆 Wallpaper

Users can select a desktop background image through the Appearance panel.

GNOME may also provide separate options for the lock screen background.

# 🗁 Notifications Settings

### 🖆 Purpose

The Notifications panel controls how applications and system services display notifications.

Common options include:

* Enabling or disabling notifications.
* Application-specific notification preferences.
* Lock-screen notification visibility.
* Notification sound behavior, where supported.

### 🖆 Application Notifications

Users can manage notification behavior for individual applications.

For example, notification preferences can be adjusted for:

* Messaging applications.
* Email clients.
* Calendar applications.
* Web browsers.
* System utilities.

The available controls depend on how each application integrates with the desktop notification system.

# 🗁 Privacy and Security Settings

### 🖆 Purpose

The Privacy panel provides controls for selected privacy-related desktop features.

Depending on the GNOME version, available categories may include:

* Screen lock.
* Location services.
* File history and temporary files.
* Diagnostics and problem reporting.
* Connectivity-related privacy.
* Camera and microphone permissions or access indicators, where supported.

These controls are not a replacement for complete operating-system security administration.

### 🖆 Screen Lock

Screen-lock settings control automatic screen locking and related preferences.

Users can configure supported options such as:

* Automatic screen locking.
* Lock delay.
* Lock-screen notification visibility.

### 🖆 Location Services

Location services allow supported applications and services to request approximate location information through the desktop location infrastructure.

Users can manage the availability of this functionality through the relevant privacy controls.

### 🖆 Diagnostics

Some distributions provide controls for diagnostic reporting and related data collection.

The available options depend on the distribution and installed services.

# 🗁 Accessibility Settings

### 🖆 Purpose

Accessibility settings make the desktop easier to use for people with different physical, visual, and hearing requirements.

Common features include:

* Screen magnification.
* Large text.
* High contrast.
* Screen reader.
* On-screen keyboard.
* Sticky Keys.
* Slow Keys.
* Mouse Keys.
* Visual alerts.

### 🖆 Visual Accessibility

Visual accessibility features can improve readability and interface visibility.

Examples include:

* Increasing text size.
* Enabling high contrast.
* Using screen magnification.

### 🖆 Hearing Accessibility

Visual notification features can provide alternative feedback for certain desktop events.

### 🖆 Motor Accessibility

Keyboard and pointer accessibility features can help users interact with the desktop using different input methods.

# 🗁 Users Settings

### 🖆 Purpose

The Users panel manages local user account information and selected account preferences.

Depending on system permissions and distribution configuration, it may allow administrators to:

* Add user accounts.
* Remove user accounts.
* Change account type.
* Manage automatic login.
* Change account-related settings.

Some account operations require administrative authentication.

### 🖆 Standard and Administrator Accounts

Linux commonly distinguishes between regular user accounts and accounts with administrative privileges.

| Account Type | General Permission |
|---|---|
| Standard | Normal user-level operations |
| Administrator | Can perform privileged system administration |

Ubuntu commonly uses `sudo` to grant authorized users administrative access.

GNOME Settings provides a graphical interface for supported account-management operations, but advanced account administration may require command-line tools.

# 🗁 Date and Time Settings

### 🖆 Purpose

Date and Time settings control the system clock and regional time configuration.

Common options include:

* Automatic date and time.
* Automatic time zone.
* Manual date and time.
* Time format preferences.

### 🖆 Time Zone

The time zone determines how system time is displayed locally.

For example, Bangladesh uses:

```text
Asia/Dhaka
```

Inspect the current time configuration:

```bash
timedatectl
```

List available time zones:

```bash
timedatectl list-timezones
```

Set the time zone from the terminal:

```bash
sudo timedatectl set-timezone Asia/Dhaka
```

GNOME Settings provides a graphical interface for supported date and time configuration.

# 🗁 Region and Language Settings

### 🖆 Purpose

Region and Language settings manage localization preferences.

Common configuration areas include:

* Display language.
* Regional formats.
* Input sources.
* Date and time formats.
* Number formats.
* Measurement units.

### 🖆 Language and Locale

A language preference controls the language used by supported applications and desktop interfaces.

Locale settings influence regional conventions such as:

* Date formatting.
* Number formatting.
* Currency representation.
* Measurement units.

Inspect locale configuration:

```bash
locale
```

List available locales:

```bash
locale -a
```

# 🗁 Default Applications Settings

### 🖆 Purpose

Default Applications settings determine which applications open common types of content.

Depending on the GNOME version and distribution, categories may include:

* Web browser.
* Mail application.
* Calendar.
* Music.
* Video.
* Maps.

### 🖆 Application Associations

Linux desktop environments commonly use MIME types to associate file formats with applications.

For example, a web browser may be configured as the default handler for HTML documents.

Inspect the default handler for HTML files:

```bash
xdg-mime query default text/html
```

Set a default handler:

```bash
xdg-mime default firefox.desktop text/html
```

The desktop file identifier must correspond to an installed application.

# 🗁 Managing GNOME Settings from the Terminal

### 🖆 Launch Settings Panels

Open the complete Settings application:

```bash
gnome-control-center
```

Open selected panels:

```bash
gnome-control-center display
gnome-control-center network
gnome-control-center sound
gnome-control-center keyboard
```

### 🖆 Inspect GSettings Schemas

List available schemas:

```bash
gsettings list-schemas
```

Filter GNOME-related schemas:

```bash
gsettings list-schemas | grep '^org.gnome'
```

### 🖆 Inspect Configuration Keys

List keys in the interface schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read a setting:

```bash
gsettings get org.gnome.desktop.interface clock-show-weekday
```

Change a setting:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

Reset a setting:

```bash
gsettings reset org.gnome.desktop.interface clock-show-weekday
```

### 🖆 Inspect dconf Values

Read a configuration value:

```bash
dconf read /org/gnome/desktop/interface/clock-show-weekday
```

List values under a configuration path:

```bash
dconf list /org/gnome/desktop/interface/
```

GSettings is generally preferable for changing settings associated with a known schema because it provides schema-aware validation.

# 🗁 GNOME Settings and System Services

### 🖆 How Settings Changes Are Applied

GNOME Settings acts as a graphical frontend.

Depending on the feature, it communicates with configuration APIs, desktop services, system services, or hardware-management interfaces.

A simplified workflow:

```mermaid
flowchart TD
    A["User Changes a Setting"]
    B["GNOME Settings"]
    C["Configuration API or Service"]
    D["System or User Configuration"]
    E["Desktop Component or Hardware"]
    F["Updated Behavior"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

Not every setting follows the same implementation path. Some changes are stored through GSettings, while others are applied through services such as NetworkManager or system-level configuration interfaces.

### 🖆 Examples of Related Services

| Feature | Common Supporting Component |
|---|---|
| Network connections | NetworkManager |
| Bluetooth | BlueZ |
| Audio | PipeWire and WirePlumber on many modern systems |
| Power profiles | power-profiles-daemon, where installed |
| Time synchronization | systemd-timesyncd or another time service |
| Display management | Mutter and graphics infrastructure |
| Desktop configuration | GSettings and dconf |

These components may differ between Linux distributions.

# 🗁 Troubleshooting GNOME Settings

### 🖆 Settings Application Does Not Open

Try launching it from the terminal:

```bash
gnome-control-center
```

Inspect user-session logs:

```bash
journalctl --user -b | grep -i gnome-control-center
```

Check whether the application is installed:

```bash
command -v gnome-control-center
```

### 🖆 A Settings Panel Is Missing

Possible causes include:

* The installed GNOME version does not provide that panel.
* The required supporting package is missing.
* The distribution has customized the Settings application.
* The relevant hardware or service is unavailable.

Inspect the installed version:

```bash
gnome-control-center --version
```

### 🖆 Settings Changes Are Not Applied

Investigate the relevant configuration schema:

```bash
gsettings list-schemas
```

Inspect the specific setting:

```bash
gsettings get SCHEMA_NAME KEY_NAME
```

Check whether the supporting system service is running.

For example, inspect NetworkManager:

```bash
systemctl status NetworkManager
```

### 🖆 Settings Application Crashes

Inspect recent application-related logs:

```bash
journalctl --user -b | grep -i control-center
```

Also review general user-session errors:

```bash
journalctl --user -b -p err
```

These commands help identify application errors and related service failures.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore Settings Categories

Open GNOME Settings and inspect the following panels:

* Display.
* Network.
* Bluetooth.
* Sound.
* Keyboard.
* Mouse and Touchpad.
* Power.
* Appearance.
* Notifications.
* Privacy.
* Accessibility.
* Users.

Record the purpose of each category and identify which options are available on your system.

### 🖆 Exercise: Launch Settings from the Terminal

Open the complete Settings application:

```bash
gnome-control-center
```

Open the display panel:

```bash
gnome-control-center display
```

Open the sound panel:

```bash
gnome-control-center sound
```

Observe how the application opens directly into the requested category.

### 🖆 Exercise: Change the Desktop Color Scheme

Read the current setting:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Enable dark appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Restore the default preference:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

Observe how applications that support the preference respond.

### 🖆 Exercise: Inspect System Configuration

Run:

```bash
timedatectl
```

```bash
locale
```

```bash
xdg-mime query default text/html
```

Explain what each command reveals about your system configuration.

# 🗁 Knowledge Check

### 🖆 Questions

* What is GNOME Settings?
* Which command launches the Settings application?
* What is the purpose of the Display panel?
* Which service commonly manages network connections on Ubuntu?
* What is the difference between an input device and an output device in Sound settings?
* What does the Power panel manage?
* What is the purpose of Accessibility settings?
* What is the difference between GSettings and dconf?
* How can you inspect the current system time configuration?
* How can you open the Network panel directly from the terminal?
* Why might a Settings panel be unavailable on a particular distribution?

### 🖆 Answers

* GNOME Settings is the graphical application used to configure the GNOME desktop and supported system features.
* `gnome-control-center`.
* It manages display resolution, scaling, monitor arrangement, and other supported display options.
* NetworkManager.
* An input device captures audio, while an output device plays audio.
* It manages power-related desktop preferences such as screen blanking, suspend, and supported power profiles.
* Accessibility settings provide features that make the desktop easier to use.
* GSettings is a configuration API, while dconf is a common configuration storage backend.
* Run `timedatectl`.
* Run `gnome-control-center network`.
* The panel may depend on GNOME version, distribution customization, installed packages, or available hardware.

# 🗁 Key Takeaways

* GNOME Settings is the central graphical configuration application for GNOME.
* It provides panels for display, network, sound, keyboard, power, appearance, privacy, and other features.
* The application can be launched using `gnome-control-center`.
* Individual settings panels can be opened directly from the terminal.
* GNOME Settings works with supporting desktop and system services.
* GSettings and dconf provide access to many GNOME configuration preferences.
* Some settings depend on external services such as NetworkManager and BlueZ.
* Terminal commands are useful for inspecting configuration and troubleshooting problems.
* Available settings vary across GNOME versions and Linux distributions.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Control Center Source Code](https://gitlab.gnome.org/GNOME/gnome-control-center)
* [GSettings API Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [dconf Documentation](https://wiki.gnome.org/Projects/dconf)
* [NetworkManager Documentation](https://networkmanager.dev/)
* [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
