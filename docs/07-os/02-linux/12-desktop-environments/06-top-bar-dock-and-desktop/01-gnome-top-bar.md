# GNOME Top Bar

The GNOME Top Bar is the horizontal panel displayed at the top of the GNOME desktop. It provides quick access to system information, notifications, the calendar, application activities, and system controls.

In Ubuntu, the top bar is an important part of the GNOME Shell interface. It remains visible by default and provides a consistent way to interact with the desktop.

# 🗁 Understanding the GNOME Top Bar

The default GNOME Top Bar contains three main areas:

1. **Left section:** Activities overview and application-related indicators.
2. **Center section:** Date and time.
3. **Right section:** System status indicators and Quick Settings.

The exact appearance and available indicators depend on the GNOME version, Ubuntu configuration, installed extensions, and running applications.

# 🗁 GNOME Top Bar Components

The top bar contains several interface elements.

| Component | Purpose |
|---|---|
| Activities | Opens the Activities overview |
| Application menu | Displays application-specific options when supported |
| Clock and calendar | Displays date, time, notifications, and calendar events |
| Network indicator | Shows network connection status |
| Sound indicator | Provides audio controls |
| Battery indicator | Displays battery status on supported devices |
| System menu | Opens Quick Settings and system controls |

A simplified layout looks like this:

```text
+--------------------------------------------------------------+
| Activities       Application       Date & Time       System  |
|                                                        Menu  |
+--------------------------------------------------------------+
```

# 🗁 Activities Overview

The Activities button is located on the left side of the top bar.

Clicking it opens the Activities overview, which provides access to:

* Open application windows.
* Workspaces.
* Application search.
* Application grid.
* Running applications.

You can also open the Activities overview using the `Super` key.

The Super key is usually the Windows key on a standard PC keyboard.

# 🗁 Application Menu

Some GNOME applications display an application menu in the top bar.

This menu can provide application-specific actions and information.

The application menu is not displayed by every application. Its availability depends on the application and GNOME version.

Modern GNOME applications commonly place their menus and controls directly inside application windows rather than relying on a global application menu.

# 🗁 Date and Time

The date and time appear in the center of the GNOME Top Bar.

Clicking the clock opens the calendar and notification panel.

Depending on the GNOME configuration, this area can display:

* Current date.
* Current time.
* Monthly calendar.
* Upcoming calendar events.
* Notifications.
* Notification history.

You can configure date and time preferences through Ubuntu Settings.

# 🗁 System Status Area

The right side of the top bar displays system status information.

Common indicators include:

* Network connectivity.
* Wi-Fi status.
* Bluetooth status.
* Audio output and volume.
* Battery level.
* Power status.
* Accessibility options.
* Session and power controls.

The available indicators depend on the hardware and enabled desktop services.

# 🗁 Quick Settings

Quick Settings is opened by clicking the system status area on the right side of the top bar.

It provides convenient access to commonly used controls.

Typical controls include:

* Wi-Fi.
* Bluetooth.
* Airplane mode, where supported.
* Power mode.
* Volume.
* Screen brightness.
* Dark mode or appearance controls, depending on the Ubuntu version.
* Settings shortcuts.
* Power and session actions.

Quick Settings reduces the need to open the full Settings application for common operations.

# 🗁 Notifications Integration

GNOME integrates notifications with the top bar and calendar panel.

Notifications may appear when:

* An application receives a new message.
* A download completes.
* A system event occurs.
* An application requires attention.
* A reminder or calendar event is triggered.

Clicking the clock opens the notification area.

You can configure notification permissions through:

**Settings → Notifications**

Individual applications can have separate notification preferences.

# 🗁 Interacting with the Top Bar

You can interact with the top bar using a mouse or keyboard.

| Action | Result |
|---|---|
| Click Activities | Opens Activities overview |
| Press Super | Opens Activities overview |
| Click the clock | Opens calendar and notifications |
| Click system status area | Opens Quick Settings |
| Press Esc | Closes an open menu or overview in supported contexts |
| Click outside a menu | Usually closes the menu |

Keyboard shortcuts and behavior can vary slightly between GNOME versions.

# 🗁 Customizing the GNOME Top Bar

GNOME provides some top bar configuration through Settings, GNOME Tweaks, and extensions.

Common customization options include:

* Clock format.
* Date visibility.
* Weekday visibility.
* Seconds display.
* Calendar settings.
* Top bar indicators.
* Panel appearance.
* Activities button visibility.

Some options require GNOME Shell extensions because the standard GNOME interface does not expose every customization.

For example, extensions can add additional indicators, change panel behavior, or provide advanced clock formatting.

# 🗁 Inspect Top Bar-Related GNOME Settings

You can inspect clock-related preferences using GSettings.

Display the clock schema keys:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Check the clock format:

```bash
gsettings get org.gnome.desktop.interface clock-format
```

Set the clock to 24-hour format:

```bash
gsettings set org.gnome.desktop.interface clock-format '24h'
```

Set the clock to 12-hour format:

```bash
gsettings set org.gnome.desktop.interface clock-format '12h'
```

Reset the clock format to its default:

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

The clock format preference is shared by GNOME interface components that use this setting.

# 🗁 Show or Hide Date and Weekday

GNOME Shell provides clock-related settings under the `org.gnome.desktop.interface` schema on supported versions.

Inspect the available clock keys:

```bash
gsettings list-keys org.gnome.desktop.interface | grep clock
```

Some GNOME versions expose additional clock display settings through the Shell interface schema.

Inspect the Shell clock schema:

```bash
gsettings list-schemas | grep clock
```

If a setting is unavailable on your installed version, use GNOME Tweaks or a compatible extension rather than assuming the key exists.

# 🗁 GNOME Top Bar and Extensions

Extensions can modify the appearance and behavior of the top bar.

Common extension categories include:

* Clock customization.
* System monitor indicators.
* Weather indicators.
* Clipboard indicators.
* Workspace indicators.
* Application menus.
* Panel transparency.
* Panel positioning.

Extensions are maintained independently and may become incompatible after GNOME upgrades.

Before installing an extension, verify that it supports your installed GNOME Shell version.

# 🗁 GNOME Top Bar Architecture

The top bar is part of GNOME Shell rather than a separate traditional desktop panel application.

Its interface is managed by GNOME Shell, which coordinates desktop components and system integration.

```mermaid
flowchart TD
    A[GNOME Desktop] --> B[GNOME Shell]
    B --> C[Top Bar]
    C --> D[Activities]
    C --> E[Clock and Calendar]
    C --> F[System Status Area]
    C --> G[Application Indicators]
    E --> H[Notifications]
    F --> I[Quick Settings]
    I --> J[Network and Bluetooth]
    I --> K[Audio and Brightness]
    I --> L[Power and Session Controls]
```

# 🗁 Troubleshooting Top Bar Problems

| Problem | Possible reason | Recommended solution |
|---|---|---|
| Top bar disappears | Shell or extension problem | Check GNOME Shell and enabled extensions |
| Clock does not display correctly | Incorrect clock format or locale | Check date and time settings |
| Network indicator is missing | Network service or Shell integration issue | Check NetworkManager status |
| Quick Settings does not open | Shell interface problem | Check GNOME Shell logs |
| Extension indicator is missing | Extension disabled or incompatible | Check extension status |
| Top bar appearance is inconsistent | Incompatible Shell theme | Restore the default Shell theme |
| Notifications do not appear | Application notification permissions | Check notification settings |

Check the NetworkManager service:

```bash
systemctl status NetworkManager
```

List enabled GNOME extensions:

```bash
gnome-extensions list --enabled
```

Check recent GNOME Shell messages:

```bash
journalctl --user -b | grep -i gnome-shell
```

These commands help identify common integration and extension problems.

# 🗁 Practical Lab

**Objective:** Explore the GNOME Top Bar and customize its clock.

**STEP 1: IDENTIFY THE TOP BAR COMPONENTS**

Locate the following elements:

* Activities.
* Clock and calendar.
* System status area.

**STEP 2: OPEN QUICK SETTINGS**

1. Click the system status area.
2. Inspect the available controls.
3. Open the full Settings application.

**STEP 3: CHANGE THE CLOCK FORMAT**

Open Terminal and execute:

```bash
gsettings set org.gnome.desktop.interface clock-format '24h'
```

Observe the change in the top bar.

**STEP 4: RESTORE THE ORIGINAL CLOCK FORMAT**

Execute:

```bash
gsettings reset org.gnome.desktop.interface clock-format
```

**STEP 5: INSPECT ENABLED EXTENSIONS**

Run:

```bash
gnome-extensions list --enabled
```

Identify extensions that modify the top bar.

# 🗁 Knowledge Check

1. What is the GNOME Top Bar?
2. What happens when you click Activities?
3. Where is the date and time displayed?
4. What is the purpose of Quick Settings?
5. Which GNOME component manages the top bar?
6. Which command changes the clock to 24-hour format?
7. How can extensions customize the top bar?

# 🗁 Key Takeaways

* The GNOME Top Bar is an integral part of GNOME Shell.
* It provides access to Activities, the clock, notifications, and system indicators.
* Quick Settings provides convenient access to frequently used system controls.
* GSettings allows users to configure supported clock preferences.
* GNOME extensions provide additional top bar customization.
* Extension compatibility depends on the installed GNOME Shell version.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Shell](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Extensions](https://extensions.gnome.org/)
* [GSettings Documentation](https://docs.gtk.org/gio/class.Settings.html)
