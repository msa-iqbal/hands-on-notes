# macOS System Settings

System Settings is the central graphical interface for configuring and managing macOS.

It allows users and administrators to control hardware, software, networking, security, privacy, accounts, and other operating-system features without relying entirely on command-line tools.

System Settings replaced the older System Preferences application in macOS Ventura (macOS 13).

### 🖆 Main Responsibilities

* Configure system-wide settings.
* Manage user accounts and login options.
* Configure network connections.
* Manage display and audio devices.
* Configure privacy and security permissions.
* Control application behavior.
* Manage software updates.
* Configure accessibility features.
* Customize the macOS user interface.

# 🗁 Opening System Settings

There are several ways to open System Settings.

### 🖆 Using the Apple Menu

1. Click the Apple menu in the menu bar.
2. Select **System Settings**.

### 🖆 Using Spotlight

1. Press `Command + Space`.
2. Type `System Settings`.
3. Press `Enter`.

### 🖆 Using Terminal

Run:

```bash
open -a "System Settings"
```

This launches System Settings.

# 🗁 System Settings Interface

System Settings uses a sidebar-based navigation interface.

The left sidebar contains configuration categories, while the main panel displays the selected category's options.

### 🖆 Main Interface Components

| Component | Purpose |
|---|---|
| Sidebar | Navigates between settings categories |
| Search | Finds settings and configuration options |
| Main Panel | Displays selected settings |
| Back and Forward Navigation | Navigates previously visited settings |
| User Account Area | Provides access to Apple Account-related settings |

The exact layout and available categories depend on the macOS release and hardware.

# 🗁 General Settings

The General category contains several system-wide configuration options.

### 🖆 About

The About section displays information about the Mac.

Common information includes:

* macOS version.
* Mac model.
* Chip or processor.
* Installed memory.
* Serial number.
* Storage information.

Some hardware details are available through System Information.

### 🖆 Software Update

Software Update checks for available macOS updates.

It can provide:

* macOS version updates.
* Security updates.
* System component updates.
* Automatic update configuration.

Open the Software Update interface:

```bash
open "x-apple.systempreferences:com.apple.Software-Update-Settings.extension"
```

Check the installed macOS version:

```bash
sw_vers
```

### 🖆 Storage

The Storage section displays information about disk usage.

Common storage categories include:

* Applications.
* Documents.
* Photos.
* Mail.
* System Data.
* macOS.
* Other user data.

Storage management helps identify large files and unnecessary data.

Inspect available disk space:

```bash
df -h
```

Inspect directory sizes:

```bash
du -sh ~/Downloads
```

### 🖆 Login Items

Login Items controls applications and services that start or operate when a user logs in.

It can manage:

* Applications that open at login.
* Background application activity.
* Registered background services.

Managing unnecessary login items can reduce startup activity.

# 🗁 Appearance Settings

Appearance controls the visual presentation of macOS.

### 🖆 Light and Dark Appearance

macOS supports different appearance modes.

**Light Mode**

Uses light backgrounds and dark text across supported interface elements.

**Dark Mode**

Uses darker backgrounds and lighter text across supported interface elements.

**Auto**

Automatically changes appearance according to the configured schedule and system behavior.

### 🖆 Accent Color

Accent Color controls the color used by supported interface elements.

Examples include:

* Buttons.
* Selection indicators.
* Checkboxes.
* Selected controls.

### 🖆 Highlight Color

Highlight Color controls the color used when selecting text and other supported content.

### 🖆 Sidebar Icon Size

The sidebar icon size setting adjusts the visual size of sidebar elements in supported applications and interfaces.

# 🗁 Desktop and Dock Settings

Desktop and Dock settings control the desktop environment and application launcher.

### 🖆 Dock Configuration

The Dock provides quick access to applications, folders, and minimized windows.

Common settings include:

* Dock position.
* Dock size.
* Magnification.
* Automatically hide and show.
* Minimize window effect.
* Animation behavior.

### 🖆 Dock Position

The Dock can be positioned at:

* Bottom.
* Left.
* Right.

### 🖆 Automatically Hide and Show

When enabled, the Dock hides when it is not being used and appears when the pointer reaches its screen edge.

### 🖆 Desktop Configuration

Desktop-related settings control how desktop content is displayed.

Depending on the macOS version, options can include:

* Desktop icon visibility.
* Wallpaper behavior.
* Widgets.
* Stage Manager.
* Desktop and window management behavior.

# 🗁 Display Settings

Display settings configure connected screens and visual output.

### 🖆 Resolution

Resolution determines the number of pixels used to render the display.

Higher resolutions provide more workspace detail but can make interface elements appear smaller.

### 🖆 Scaling

macOS provides scaled display modes to balance workspace size and visual clarity.

### 🖆 Refresh Rate

Refresh rate determines how frequently the display updates its image.

It is measured in hertz (Hz).

For example:

* 60 Hz means 60 display updates per second.
* 120 Hz means 120 display updates per second.

Available refresh rates depend on the display and Mac hardware.

### 🖆 Multiple Displays

macOS supports external displays and display arrangement configuration.

Users can configure:

* Display arrangement.
* Main display.
* Extended desktop.
* Mirroring.
* Resolution.
* Refresh rate.

Inspect display information:

```bash
system_profiler SPDisplaysDataType
```

# 🗁 Network Settings

Network settings manage wired and wireless connectivity.

### 🖆 Wi-Fi

Wi-Fi settings control wireless network connections.

Users can:

* Enable or disable Wi-Fi.
* Select a wireless network.
* Connect to secured networks.
* Configure known networks.
* Review network connection details.

### 🖆 Ethernet

Ethernet settings configure wired network connections.

Depending on the interface and network environment, users can configure:

* IPv4 addressing.
* IPv6 addressing.
* DNS servers.
* Proxy settings.
* Network service order.

### 🖆 TCP/IP Configuration

macOS supports automatic and manual IP configuration.

Common configuration methods include:

* DHCP.
* Manual IPv4 configuration.
* Link-local addressing.
* IPv6 automatic configuration.
* Manual IPv6 configuration.

Inspect network interfaces:

```bash
networksetup -listallhardwareports
```

Display IP configuration:

```bash
ifconfig
```

Display the routing table:

```bash
netstat -rn
```

### 🖆 DNS Configuration

DNS translates domain names into IP addresses.

Display configured DNS servers:

```bash
scutil --dns
```

Inspect a specific network service:

```bash
networksetup -getdnsservers Wi-Fi
```

Replace `Wi-Fi` with the actual network service name when necessary.

# 🗁 VPN and Proxy Settings

macOS supports VPN and proxy configuration through its network settings.

### 🖆 VPN

A Virtual Private Network creates an encrypted or otherwise protected network connection according to the selected VPN protocol and configuration.

VPN settings may include:

* VPN protocol.
* Server address.
* Authentication information.
* Connection credentials.
* Configuration profiles.

Supported VPN technologies depend on the macOS version and installed software.

### 🖆 Proxy

Proxy settings allow network traffic to pass through an intermediary server.

Common proxy types include:

* HTTP proxy.
* HTTPS proxy.
* SOCKS proxy.
* Automatic proxy configuration.
* Automatic proxy discovery.

Proxy configuration is commonly used in enterprise networks and controlled environments.

# 🗁 Privacy and Security Settings

Privacy and Security provides controls for protecting user data and managing application access.

### 🖆 Privacy Permissions

macOS allows users to control which applications can access sensitive resources.

Examples include:

| Permission | Purpose |
|---|---|
| Location Services | Access to location information |
| Contacts | Access to contact records |
| Calendars | Access to calendar information |
| Photos | Access to photo libraries |
| Camera | Access to the camera |
| Microphone | Access to microphone input |
| Accessibility | Control or observe supported interface interactions |
| Screen Recording | Capture screen content |
| Full Disk Access | Access to protected user data |

### 🖆 Location Services

Location Services controls whether applications can request location information.

Users can enable or disable location access and review individual application permissions.

### 🖆 File and Folder Access

macOS protects certain folders and user data through privacy permissions.

Applications may require authorization to access locations such as:

* Desktop.
* Documents.
* Downloads.
* Network volumes.
* Removable volumes.

### 🖆 Firewall

The built-in macOS firewall controls incoming network connections for supported applications and services.

Users can enable or disable the firewall and configure application-level connection rules.

Inspect firewall configuration:

```bash
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
```

### 🖆 FileVault

FileVault provides full-volume encryption for supported Mac startup disks.

It helps protect stored data when the Mac is lost or accessed without authorization.

Check FileVault status:

```bash
fdesetup status
```

### 🖆 System Integrity Protection

System Integrity Protection protects critical system files and directories against unauthorized modification.

Check its status:

```bash
csrutil status
```

These security technologies operate at different levels and complement one another.

# 🗁 Users and Groups Settings

Users and Groups manages local accounts and group membership.

### 🖆 User Accounts

A user account provides an identity for accessing the Mac.

Common account types include:

* Administrator.
* Standard user.
* Guest user.

### 🖆 Administrator Account

An administrator account can perform privileged configuration and management tasks.

Examples include:

* Installing software.
* Managing users.
* Changing system-wide settings.
* Administering certain security configurations.

### 🖆 Standard Account

A standard account is intended for everyday use with more restricted administrative privileges.

### 🖆 Guest User

Guest access allows temporary use of a Mac without requiring a permanent personal account.

Its availability and behavior depend on the system configuration.

### 🖆 Inspect Local Users

List local user accounts:

```bash
dscl . -list /Users
```

Display information about the current user:

```bash
id
```

Display the current username:

```bash
whoami
```

# 🗁 Lock Screen Settings

Lock Screen settings control behavior when the Mac is locked or inactive.

Common options include:

* Start screen saver when inactive.
* Turn display off when inactive.
* Require a password after the screen saver begins or the display is turned off.
* Display a message on the lock screen.
* Show or hide certain information on the locked screen.

### 🖆 Automatic Locking

Automatic locking helps prevent unauthorized access when a user leaves the Mac unattended.

The available timeout options depend on hardware, macOS version, and organizational policies.

# 🗁 Keyboard and Trackpad Settings

macOS provides configuration options for keyboard and pointing devices.

### 🖆 Keyboard

Keyboard settings may include:

* Key repeat rate.
* Delay until repeat.
* Keyboard shortcuts.
* Input sources.
* Text input behavior.
* Modifier keys.

### 🖆 Input Sources

Input sources control the keyboard layouts and languages available to the user.

Users can add multiple layouts and switch between them.

### 🖆 Trackpad

Trackpad settings control pointer and gesture behavior.

Common options include:

* Tracking speed.
* Click behavior.
* Tap to click.
* Secondary click.
* Scrolling.
* Multi-touch gestures.

# 🗁 Sound Settings

Sound settings manage audio input and output devices.

### 🖆 Output Devices

Output devices produce audio.

Examples include:

* Built-in speakers.
* Headphones.
* HDMI displays.
* USB audio interfaces.
* Bluetooth speakers.

### 🖆 Input Devices

Input devices capture audio.

Examples include:

* Built-in microphone.
* USB microphone.
* Headset microphone.
* External audio interfaces.

### 🖆 Sound Configuration

Users can configure:

* Output volume.
* Input volume.
* Alert sounds.
* Default audio devices.
* Audio balance.

Inspect audio hardware:

```bash
system_profiler SPAudioDataType
```

# 🗁 Bluetooth Settings

Bluetooth settings manage wireless peripherals.

Supported device categories can include:

* Keyboards.
* Mice.
* Trackpads.
* Headphones.
* Speakers.
* Controllers.
* Other compatible accessories.

Users can pair, connect, disconnect, and remove Bluetooth devices.

Inspect Bluetooth-related hardware information:

```bash
system_profiler SPBluetoothDataType
```

The exact command output depends on the hardware and macOS release.

# 🗁 Accessibility Settings

Accessibility provides features that make macOS easier to use for people with different needs.

### 🖆 Vision

Vision-related features can include:

* VoiceOver.
* Zoom.
* Display contrast.
* Color filters.
* Text size.
* Motion reduction.

### 🖆 Hearing

Hearing-related features can include:

* Live Captions on supported systems.
* Audio adjustments.
* Sound recognition.
* Hearing-device integration.

### 🖆 Motor

Motor-related features can include:

* Voice Control.
* Switch Control.
* Keyboard accessibility.
* Pointer control.
* Alternative input methods.

### 🖆 Speech

Speech-related features can include:

* Spoken content.
* Live speech.
* Voice Control.
* Text-to-speech options.

Available accessibility features vary by macOS version, hardware, and language.

# 🗁 Apple Account and iCloud Settings

Apple Account settings manage account-related services and synchronization.

### 🖆 Apple Account

An Apple Account provides access to Apple services.

Depending on configuration, it can be used for:

* iCloud.
* App Store.
* Apple Music.
* Find My.
* Device synchronization.
* Account security.

### 🖆 iCloud

iCloud provides cloud-based storage and synchronization.

Supported features include:

* iCloud Drive.
* Photos.
* Contacts.
* Calendars.
* Notes.
* Keychain.
* Device backups where supported.

### 🖆 iCloud Drive

iCloud Drive synchronizes supported files across devices signed in to the same Apple Account.

Users can configure which applications and folders use iCloud Drive.

# 🗁 Printers and Scanners

Printers and Scanners settings manage connected printing and scanning devices.

### 🖆 Printer Management

Users can:

* Add printers.
* Remove printers.
* Select default printers.
* Manage printer queues.
* Configure available printer options.

### 🖆 Scanners

Supported scanners can be used to capture documents and images.

Device availability depends on hardware support, drivers, and network configuration.

### 🖆 Inspect Printing Information

List configured printers:

```bash
lpstat -p
```

Display the default printer:

```bash
lpstat -d
```

Show print queues:

```bash
lpstat -o
```

# 🗁 Login and Startup Configuration

macOS provides several mechanisms that control application and service startup.

### 🖆 Login Items

Login Items opens selected applications when a user signs in.

### 🖆 Background Items

Background Items controls or reports applications and services that operate in the background.

### 🖆 Startup Security

Startup security settings control how supported Macs validate and load operating-system software.

Apple silicon and Intel Macs have different startup security mechanisms.

# 🗁 Managing Settings with Terminal

Many macOS settings can be inspected or managed through command-line utilities.

### 🖆 defaults

The `defaults` command reads and writes supported preference values.

Read a preference domain:

```bash
defaults read com.apple.finder
```

Read a specific preference:

```bash
defaults read NSGlobalDomain AppleShowAllExtensions
```

Write a preference:

```bash
defaults write NSGlobalDomain AppleShowAllExtensions -bool true
```

Changes may require restarting the relevant application or logging out and back in.

### 🖆 networksetup

The `networksetup` command manages network configuration.

List network services:

```bash
networksetup -listallnetworkservices
```

Display hardware ports:

```bash
networksetup -listallhardwareports
```

Display Wi-Fi power status:

```bash
networksetup -getairportpower Wi-Fi
```

### 🖆 systemsetup

The `systemsetup` utility provides access to supported system configuration settings.

Display available options:

```bash
systemsetup -help
```

Some operations require administrator privileges.

### 🖆 system_profiler

The `system_profiler` command provides detailed information about hardware and selected system components.

Display an overview:

```bash
system_profiler SPHardwareDataType
```

Display network information:

```bash
system_profiler SPNetworkDataType
```

Display storage information:

```bash
system_profiler SPStorageDataType
```

# 🗁 Managing Settings with Configuration Profiles

Configuration profiles allow administrators to distribute predefined settings to supported Apple devices.

They are commonly used in organizational environments.

### 🖆 Profile Capabilities

Depending on the payload and platform, profiles can configure:

* Wi-Fi.
* VPN.
* Certificates.
* Email accounts.
* Security restrictions.
* Password policies.
* Device management settings.

### 🖆 Mobile Device Management

Mobile Device Management (MDM) allows organizations to centrally manage enrolled Apple devices.

MDM solutions can distribute configuration profiles, manage supported settings, and enforce organizational policies.

### 🖆 Profile Inspection

Installed profiles can be inspected through the available device management interfaces.

On supported macOS versions, the following command displays profile information:

```bash
profiles show
```

Available commands and profile-management behavior depend on the macOS release and enrollment state.

# 🗁 Troubleshooting System Settings

System Settings can occasionally become unresponsive or fail to display updated configuration information.

### 🖆 Restart System Settings

Quit System Settings and reopen it:

```bash
killall "System Settings"
open -a "System Settings"
```

### 🖆 Inspect System Information

```bash
sw_vers
system_profiler SPHardwareDataType
```

These commands help identify the operating-system version and hardware environment.

### 🖆 Inspect Network Configuration

```bash
ifconfig
scutil --dns
networksetup -listallnetworkservices
```

These commands help investigate network configuration issues.

### 🖆 Check Available Storage

```bash
df -h
```

Insufficient disk space can affect software updates and other system operations.

### 🖆 Inspect System Logs

The `log` utility provides access to the unified logging system.

Display recent system logs:

```bash
log show --last 10m
```

Filter logs for a process:

```bash
log show --last 10m --predicate 'process == "System Settings"'
```

Log visibility depends on permissions and the information available in the logging system.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore System Settings

Open System Settings and inspect the following categories:

* General.
* Appearance.
* Desktop and Dock.
* Display.
* Network.
* Privacy and Security.
* Users and Groups.

Record the purpose of each category.

### 🖆 Exercise: Inspect Hardware Information

Run:

```bash
system_profiler SPHardwareDataType
```

Identify the Mac model, processor or chip, memory, and hardware model identifier.

### 🖆 Exercise: Inspect Network Settings

Run:

```bash
networksetup -listallhardwareports
networksetup -listallnetworkservices
scutil --dns
```

Identify available network interfaces, configured services, and DNS servers.

### 🖆 Exercise: Inspect Security Settings

Run:

```bash
csrutil status
fdesetup status
```

Record the status of System Integrity Protection and FileVault.

### 🖆 Exercise: Inspect Login Items

Open System Settings and navigate to General and Login Items.

Identify applications configured to open at login and background items currently allowed to operate.

### 🖆 Exercise: Explore Command-Line Preferences

Read a Finder preference:

```bash
defaults read com.apple.finder
```

Find a preference value and investigate what it controls.

# 🗁 Key Takeaways

* System Settings is the central graphical configuration interface in modern macOS.
* It replaced System Preferences beginning with macOS Ventura.
* General settings provide system information, storage management, software updates, and login item configuration.
* Appearance and Desktop and Dock settings control the graphical environment.
* Network settings manage Wi-Fi, Ethernet, DNS, VPN, and proxy configuration.
* Privacy and Security controls application permissions and important security features.
* Users and Groups manages local accounts.
* Display, Sound, Bluetooth, and Accessibility settings configure hardware and user experience.
* Apple Account and iCloud settings manage supported Apple services.
* Terminal utilities such as `defaults`, `networksetup`, `systemsetup`, and `system_profiler` provide additional administrative capabilities.
* Configuration profiles and MDM support centralized device management.

# 🗁 Further Reading

* [Apple macOS User Guide](https://support.apple.com/guide/mac-help/welcome/mac)
* [Apple Platform Deployment](https://support.apple.com/guide/deployment/welcome/web)
* [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
* [Apple Developer Documentation](https://developer.apple.com/documentation/)
* [macOS Command-Line Manual Pages](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/)
