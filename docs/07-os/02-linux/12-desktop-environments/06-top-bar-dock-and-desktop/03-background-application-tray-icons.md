# Background Application Tray Icons

Background application tray icons provide visual indicators and quick-access controls for applications running in the background.

These icons are commonly associated with messaging applications, synchronization tools, clipboard managers, media players, and other desktop utilities.

In Linux desktop environments, tray icons are often implemented through application indicators or the Status Notifier protocol.

GNOME handles these features differently from traditional desktop environments, so understanding the underlying mechanisms is important when configuring Ubuntu.

# 🗁 Understanding Background Applications

A background application is a program that continues running without requiring its main window to remain visible.

Examples include:

* Messaging applications.
* Cloud synchronization clients.
* Download managers.
* Clipboard managers.
* Media players.
* Network monitoring utilities.
* Password managers.
* Backup applications.

A background application may provide a tray icon to indicate its status and offer quick actions.

For example, a messaging application might display an icon when a new message arrives, while a synchronization application might indicate whether files are currently uploading.

# 🗁 Understanding System Tray Icons

A system tray is an area traditionally used by desktop environments to display application status icons.

Typical tray functionality includes:

* Displaying application status.
* Opening an application window.
* Showing notifications.
* Providing quick application actions.
* Indicating background activity.
* Opening application-specific menus.

Traditional desktop environments such as KDE Plasma and XFCE provide built-in system tray support.

GNOME Shell does not provide the same traditional application tray experience by default.

# 🗁 GNOME and Legacy System Tray Support

Older Linux applications commonly use the XEmbed system tray protocol.

This protocol allows applications to embed small icons into a desktop panel.

However, GNOME Shell does not provide native support for traditional XEmbed tray icons.

Modern GNOME environments can use extensions to provide compatible tray functionality.

It is important to distinguish between three technologies:

| Technology | Purpose |
|---|---|
| XEmbed | Legacy system tray embedding protocol |
| Status Notifier Item | Modern application status notification protocol |
| AppIndicator | Application indicator integration commonly used by desktop applications |

These technologies are related but are not interchangeable.

# 🗁 Understanding AppIndicator

AppIndicator is a mechanism that allows applications to expose status information and menus through desktop panels.

Applications using AppIndicator can provide:

* Application status icons.
* Context menus.
* Quick actions.
* Application state information.

Ubuntu commonly uses AppIndicator integration to support applications that provide tray-style indicators.

Examples of applications that may use this integration include:

* Messaging clients.
* Cloud storage clients.
* Password managers.
* Clipboard utilities.
* Desktop synchronization tools.

The availability of an indicator depends on the application, its integration method, and the desktop environment.

# 🗁 Understanding the Status Notifier Protocol

Status Notifier is a D-Bus-based protocol for communicating application status information to desktop environments.

It allows applications to expose status items without relying on the older XEmbed mechanism.

A status notifier item can provide information such as:

* Application identity.
* Icon information.
* Current status.
* Tooltips.
* Menu interfaces.
* Activation actions.

The desktop environment or a compatible extension can display these items.

# 🗁 Enabling Tray Icon Support in GNOME

Ubuntu installations may require an extension to display application indicators in the GNOME top bar.

One commonly used extension is AppIndicator and KStatusNotifierItem Support.

You can install the extension through Ubuntu's Extension Manager or another compatible GNOME extension management method.

**Using Extension Manager:**

1. Open Extension Manager.
2. Select the Browse section.
3. Search for `AppIndicator and KStatusNotifierItem Support`.
4. Install the extension.
5. Enable it.
6. Restart the affected application if its indicator does not appear.

The extension's compatibility depends on the installed GNOME Shell version.

You can inspect your GNOME version:

```bash
gnome-shell --version
```

List installed GNOME extensions:

```bash
gnome-extensions list
```

Inspect the extension status:

```bash
gnome-extensions info appindicatorsupport@rgcjonas.gmail.com
```

The extension UUID can vary between releases or implementations. Use the UUID shown by `gnome-extensions list` if the command reports that the extension cannot be found.

# 🗁 Installing AppIndicator Support Through APT

Ubuntu repositories may provide the AppIndicator extension package.

Check whether the package is available:

```bash
apt search gnome-shell-extension-appindicator
```

Install it if available:

```bash
sudo apt install gnome-shell-extension-appindicator
```

On some Ubuntu releases, the package may be named differently or may not be available in the enabled repositories.

After installation, enable the extension using Extension Manager or the GNOME Extensions application.

Inspect its installed files:

```bash
dpkg -L gnome-shell-extension-appindicator
```

# 🗁 Hiding All AppIndicator and System Tray Icons

Ubuntu uses the AppIndicator GNOME extension to display supported application tray icons.

If you want to hide all icons provided through this extension, you can disable it.

**STEP 1: CHECK THE INSTALLED EXTENSION**

Open Terminal and run:

```bash
gnome-extensions list | grep -i indicator
```

You may see an output similar to:

```text
ubuntu-appindicators@ubuntu.com
```

The UUID can differ depending on the installed extension and Ubuntu release.

**STEP 2: DISABLE THE EXTENSION**

If the extension UUID is `ubuntu-appindicators@ubuntu.com`, run:

```bash
gnome-extensions disable ubuntu-appindicators@ubuntu.com
```

This disables the AppIndicator extension and hides the tray icons it provides.

**STEP 3: RESTART THE DESKTOP SESSION**

Apply the change by restarting the GNOME session.

* On X11, press `Alt + F2`, enter `r`, and press Enter.
* On Wayland, log out and log in again.

The GNOME Shell restart shortcut is not supported in the same way on Wayland.

**STEP 4: ENABLE THE EXTENSION AGAIN**

To restore tray icon support, run:

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

If your extension has a different UUID, replace the example UUID with the one reported by `gnome-extensions list`.

Log out and log in again if the change does not immediately appear.

**Important:** Disabling the extension affects all compatible application indicators provided through it. It does not terminate the background applications themselves or necessarily disable their notifications.

# 🗁 Hiding Only a Specific Tray Icon

If you want to hide only one application's tray icon, disabling the entire AppIndicator extension is usually unnecessary.

Applications such as Telegram, Discord, Dropbox, and other applications distributed as AppImages may provide their own tray icon settings.

Instead, open the application's preferences or settings and look for options such as:

* **Show tray icon**
* **Minimize to tray**
* **Start minimized**
* **Show status icon**

Disable the relevant option if the application provides one.

The exact setting depends on the application and its version.

This approach preserves tray icon support for other applications while hiding only the selected application's icon.

**Example workflow:**

1. Open the application.
2. Navigate to its Settings or Preferences.
3. Look for tray icon or system integration settings.
4. Disable the option that displays its tray icon.
5. Restart the application if required.
6. Verify that its icon is no longer displayed.

Some applications do not provide an option to hide their tray icon. In that case, check whether the application supports another configuration method.

# 🗁 Managing Background Applications

Applications can continue running after their main windows are closed.

However, behavior depends on the application.

Some applications:

* Minimize to the system tray.
* Continue running when their window closes.
* Start automatically when the user logs in.
* Run as background services.
* Display notifications without opening a window.

Closing an application window does not always terminate its process.

To inspect running processes:

```bash
ps aux
```

Search for a particular application:

```bash
pgrep -a firefox
```

To inspect user-level services:

```bash
systemctl --user list-units --type=service
```

# 🗁 Managing Startup Applications

Some applications automatically start when a user signs in.

This behavior is commonly configured through XDG autostart desktop entries or user-level systemd services.

Autostart desktop entries are commonly stored in:

```text
/etc/xdg/autostart/
/home/USERNAME/.config/autostart/
```

Inspect system-wide autostart entries:

```bash
ls /etc/xdg/autostart/
```

Inspect user-specific autostart entries:

```bash
ls ~/.config/autostart/
```

An application can be configured to start automatically through its own preferences or the desktop environment's startup application manager.

Before disabling an entry, identify which application or service depends on it.

# 🗁 Understanding Tray Icons and Notifications

Tray icons and notifications serve different purposes.

A tray icon represents an application's ongoing status or provides access to its controls.

A notification communicates an event or message to the user.

For example:

* A messaging tray icon may indicate that the application is running.
* A notification may announce a newly received message.
* A cloud synchronization icon may indicate upload activity.
* A notification may report that synchronization has completed.

An application can support notifications without providing a tray icon, and it can provide a tray icon without generating notifications.

# 🗁 Background Application Architecture

The following diagram illustrates how background applications can communicate with a desktop environment.

```mermaid
flowchart TD
    A[Background Application] --> B[Application Indicator Interface]
    A --> C[Notification Service]
    B --> D[D-Bus]
    C --> D
    D --> E[GNOME Shell]
    E --> F[AppIndicator Extension]
    E --> G[Notification Panel]
    F --> H[Top Bar Indicator]
    G --> I[Notification Display]
```

This is a simplified architecture. Actual communication depends on the application toolkit, indicator implementation, notification service, and desktop environment.

# 🗁 Troubleshooting Missing or Unwanted Tray Icons

| Problem | Possible cause | Recommended solution |
|---|---|---|
| Tray icons are missing | GNOME lacks compatible indicator support | Install a compatible extension |
| Only some icons appear | Applications use different indicator protocols | Check application compatibility |
| Indicator disappears | Application process terminated | Inspect the running process |
| Extension does not enable | GNOME version incompatibility | Check extension compatibility |
| Icon appears without a menu | Application indicator implementation issue | Restart or update the application |
| Application does not start automatically | Missing or disabled autostart entry | Inspect startup configuration |
| Duplicate tray icons appear | Multiple indicator implementations | Review enabled extensions |
| All tray icons disappear | AppIndicator extension disabled | Enable the extension again |
| One unwanted icon remains | Application-specific tray behavior | Check application preferences |

Inspect GNOME Shell errors:

```bash
journalctl --user -b | grep -i gnome-shell
```

Inspect application processes:

```bash
pgrep -a APPLICATION_NAME
```

Replace `APPLICATION_NAME` with the actual process name.

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Check for AppIndicator extensions:

```bash
gnome-extensions list | grep -i indicator
```

# 🗁 Practical Lab

**Objective:** Enable, disable, and inspect background application indicators in Ubuntu GNOME.

**STEP 1: CHECK THE GNOME VERSION**

Run:

```bash
gnome-shell --version
```

Record the installed GNOME Shell version.

**STEP 2: INSPECT INSTALLED EXTENSIONS**

Run:

```bash
gnome-extensions list
```

Identify whether an AppIndicator extension is installed.

**STEP 3: INSTALL INDICATOR SUPPORT**

Open Extension Manager and search for:

```text
AppIndicator and KStatusNotifierItem Support
```

Install and enable a compatible version.

**STEP 4: TEST AN APPLICATION**

Open an application that supports a tray indicator.

Observe whether its icon appears in the GNOME top bar.

**STEP 5: HIDE ALL APPINDICATOR ICONS**

Check the extension UUID:

```bash
gnome-extensions list | grep -i indicator
```

If the UUID is `ubuntu-appindicators@ubuntu.com`, disable it:

```bash
gnome-extensions disable ubuntu-appindicators@ubuntu.com
```

Log out and log in again if necessary.

**STEP 6: RESTORE APPINDICATOR SUPPORT**

Run:

```bash
gnome-extensions enable ubuntu-appindicators@ubuntu.com
```

Verify that the extension is enabled:

```bash
gnome-extensions list --enabled
```

**STEP 7: HIDE ONE APPLICATION'S TRAY ICON**

Open an application that provides tray icon preferences.

Find its tray or status icon setting and disable it.

Verify that other applications' tray icons remain available.

**STEP 8: INSPECT AUTOSTART CONFIGURATION**

Run:

```bash
ls ~/.config/autostart/
```

Review any user-specific startup entries.

**STEP 9: VERIFY NOTIFICATION BEHAVIOR**

Generate a notification from a compatible application.

Compare the notification behavior with the application's tray indicator.

# 🗁 Knowledge Check

1. What is a background application?
2. What is the purpose of a system tray icon?
3. Does GNOME Shell provide traditional XEmbed tray support by default?
4. What is the difference between XEmbed and Status Notifier?
5. What is AppIndicator?
6. What is the purpose of the AppIndicator GNOME extension?
7. How can you list installed indicator-related GNOME extensions?
8. Which command disables Ubuntu's AppIndicator extension?
9. How can you restore AppIndicator support?
10. Why is disabling the entire extension unnecessary when hiding only one application's icon?
11. What is the difference between a tray icon and a notification?
12. Where are system-wide XDG autostart entries stored?
13. Which command lists enabled GNOME extensions?
14. How can you check whether an application is still running?

# 🗁 Key Takeaways

* Background applications can continue running without displaying their main windows.
* System tray icons provide status information and quick application controls.
* GNOME Shell does not provide traditional XEmbed tray support by default.
* AppIndicator and Status Notifier provide modern application indicator integration.
* GNOME extensions can provide compatible tray functionality.
* Ubuntu's AppIndicator extension can be disabled to hide all indicators it manages.
* Individual applications may provide their own settings to hide their tray icons.
* Disabling an indicator extension does not necessarily stop the associated background applications.
* Startup applications can be managed through XDG autostart entries and application preferences.
* Tray indicators and desktop notifications serve different purposes.

# 🗁 Further Reading

* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [AppIndicator Project](https://github.com/ubuntu/gnome-shell-extension-appindicator)
* [Status Notifier Specification](https://www.freedesktop.org/wiki/Specifications/StatusNotifierItem/)
* [Desktop Application Autostart Specification](https://specifications.freedesktop.org/autostart-spec/latest/)
* [Desktop Notifications Specification](https://specifications.freedesktop.org/notification-spec/latest/)
