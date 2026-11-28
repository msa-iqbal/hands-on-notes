# Flatpak and Desktop Integration

Flatpak is a cross-distribution application packaging and deployment system for Linux. It allows applications to run in isolated environments while accessing selected system resources through controlled permissions.

Desktop integration ensures that Flatpak applications behave naturally within the Linux desktop environment.

This includes application launchers, icons, file associations, notifications, themes, fonts, file access, URL handling, and desktop portals.

Understanding Flatpak desktop integration is particularly useful when running sandboxed applications in GNOME, KDE Plasma, and other Linux desktop environments.

# 🗁 What Is Flatpak?

Flatpak is a system for building, distributing, installing, and running Linux desktop applications.

Unlike traditional distribution packages, Flatpak applications commonly use shared runtimes that provide their required libraries.

Applications run inside a sandbox with controlled access to host resources.

Important Flatpak concepts include:

| Component | Purpose |
|---|---|
| Application | The software installed by the user |
| Runtime | Shared libraries and dependencies required by applications |
| Repository | A source from which applications and runtimes are distributed |
| Remote | A configured Flatpak repository |
| Sandbox | An isolated execution environment |
| Portal | A controlled interface between an application and desktop services |
| Application ID | A unique identifier for an application |

Flatpak is commonly used to distribute desktop applications independently of the host distribution's package versions.

# 🗁 How Flatpak Desktop Integration Works

A Flatpak application needs more than its executable files to behave like a native desktop application.

It also needs integration with the desktop environment.

A simplified integration process looks like this:

```mermaid
flowchart TD
    A[Install Flatpak Application] --> B[Install Required Runtime]
    B --> C[Export Desktop Entry and Icon]
    C --> D[Desktop Environment Discovers Application]
    D --> E[Application Appears in Application Menu]
    E --> F[User Launches Application]
    F --> G[Flatpak Sandbox Starts]
    G --> H[Application Uses Desktop Portals]
    H --> I[Desktop Services Handle Requests]
```

Depending on the application and runtime, Flatpak also provides access to shared libraries, themes, fonts, and other desktop resources.

# 🗁 Understanding Flatpak Application IDs

Every Flatpak application has a unique application ID.

Application IDs usually follow a reverse-domain naming convention.

Examples:

```text
org.mozilla.firefox
org.gimp.GIMP
org.inkscape.Inkscape
org.videolan.VLC
com.visualstudio.code
```

The application ID is used when installing, launching, inspecting, and managing Flatpak applications.

List installed applications:

```bash
flatpak list --app
```

Launch an application:

```bash
flatpak run org.mozilla.firefox
```

Inspect an application:

```bash
flatpak info org.mozilla.firefox
```

Application IDs are case-sensitive in practice and should be copied exactly from the installed application information.

# 🗁 Understanding Flatpak Application Export Directories

Flatpak exports desktop entries and icons so that desktop environments can discover installed applications.

System-wide application exports are commonly stored under:

```text
/var/lib/flatpak/exports/share/
```

User-level application exports are commonly stored under:

```text
~/.local/share/flatpak/exports/share/
```

Important subdirectories include:

```text
applications/
icons/
```

For example:

```text
/var/lib/flatpak/exports/share/applications/
/var/lib/flatpak/exports/share/icons/

/home/USER/.local/share/flatpak/exports/share/applications/
/home/USER/.local/share/flatpak/exports/share/icons/
```

These exported files allow GNOME, KDE Plasma, and other desktop environments to display Flatpak applications in their application menus.

# 🗁 Understanding Flatpak Desktop Entries

A desktop entry describes an application to the Linux desktop environment.

Flatpak exports desktop entries that contain information such as:

* Application name.
* Application icon.
* Launch command.
* Application categories.
* Supported MIME types.
* Application visibility.
* Startup behavior.

A simplified desktop entry might look like this:

```ini
[Desktop Entry]
Type=Application
Name=Example Application
Exec=flatpak run com.example.Application
Icon=com.example.Application
Terminal=false
Categories=Utility;
```

Actual Flatpak-exported desktop entries can contain additional fields and Flatpak-specific launch information.

The desktop environment uses these entries to display and launch applications.

# 🗁 Understanding Flatpak Application Launchers

When a Flatpak application is installed, its exported desktop entry allows it to appear in the application launcher.

In GNOME:

1. Open the Activities Overview.
2. Search for the installed application.
3. Select its application icon.
4. The desktop environment launches it through its exported desktop entry.

In KDE Plasma:

1. Open the application launcher.
2. Search for the application.
3. Select its entry.
4. Plasma launches the application.

You can also launch applications manually:

```bash
flatpak run org.gimp.GIMP
```

If an application does not appear in the application menu, inspect its exported desktop entry and icon files.

# 🗁 Understanding Flatpak Application Icons

Flatpak exports application icons into directories following the standard icon-theme structure.

Common locations:

```text
/var/lib/flatpak/exports/share/icons/
/home/USER/.local/share/flatpak/exports/share/icons/
```

Inspect exported icons:

```bash
find /var/lib/flatpak/exports/share/icons \
  -type f 2>/dev/null
```

Inspect user-level icons:

```bash
find ~/.local/share/flatpak/exports/share/icons \
  -type f 2>/dev/null
```

If an application appears without an icon, check whether its exported icon exists and whether the desktop environment can discover the export directory.

# 🗁 Understanding Flatpak User and System Installations

Flatpak supports two main installation scopes.

**System installation**

Applications are installed for all users.

Typical application location:

```text
/var/lib/flatpak/
```

Install an application system-wide:

```bash
sudo flatpak install flathub org.gimp.GIMP
```

**User installation**

Applications are installed for the current user.

Typical application location:

```text
~/.local/share/flatpak/
```

Install an application for the current user:

```bash
flatpak install --user flathub org.gimp.GIMP
```

List system-installed applications:

```bash
flatpak list --system --app
```

List user-installed applications:

```bash
flatpak list --user --app
```

User installations do not require administrator privileges for ordinary application management.

# 🗁 Understanding Flatpak Remotes

A remote is a configured source of Flatpak applications and runtimes.

Flathub is a widely used Flatpak repository.

List configured remotes:

```bash
flatpak remotes
```

Display detailed remote information:

```bash
flatpak remotes --show-details
```

Add Flathub for the system installation:

```bash
sudo flatpak remote-add --if-not-exists flathub \
  https://flathub.org/repo/flathub.flatpakrepo
```

Add Flathub for the current user:

```bash
flatpak remote-add --user --if-not-exists flathub \
  https://flathub.org/repo/flathub.flatpakrepo
```

Search for an application:

```bash
flatpak search gimp
```

A configured remote makes its available applications and runtimes discoverable through Flatpak.

# 🗁 Understanding Flatpak Runtimes

A runtime provides shared libraries and system components required by Flatpak applications.

Instead of packaging every dependency separately, applications can use a compatible runtime.

Common runtime families include:

* Freedesktop Platform.
* GNOME Platform.
* KDE Platform.

List installed runtimes:

```bash
flatpak list --runtime
```

Inspect an application's runtime requirements:

```bash
flatpak info org.gimp.GIMP
```

The output includes runtime information when available.

Runtimes help applications remain independent of many host distribution library versions.

# 🗁 Understanding Desktop Portals

XDG Desktop Portals provide standardized interfaces between sandboxed applications and desktop environments.

They allow applications to request desktop functionality without requiring unrestricted access to the host system.

Common portal interfaces include:

| Portal | Purpose |
|---|---|
| FileChooser | Select files and directories |
| OpenURI | Open URLs and files through desktop handlers |
| Notification | Display desktop notifications |
| Screenshot | Capture screenshots |
| ScreenCast | Share screens or windows |
| Settings | Access selected desktop settings |
| Background | Request background execution |
| Documents | Manage controlled document access |

For example, a Flatpak text editor can request access to a document through the file chooser portal instead of receiving unrestricted access to the user's home directory.

The desktop environment or portal backend handles the request.

# 🗁 Understanding XDG Desktop Portal Architecture

A simplified portal architecture:

```mermaid
flowchart TD
    A[Flatpak Application] --> B[Portal API]
    B --> C[XDG Desktop Portal Service]
    C --> D{Active Desktop Environment}
    D --> E[GNOME Portal Backend]
    D --> F[KDE Portal Backend]
    E --> G[Desktop Service]
    F --> G
    G --> H[User Approval or Result]
    H --> A
```

The portal service acts as an intermediary between the sandboxed application and desktop functionality.

The actual backend depends on the active desktop environment and installed portal implementations.

# 🗁 Understanding Portal Backends

Different desktop environments can provide their own portal implementations.

Common implementations include:

| Portal backend | Desktop environment |
|---|---|
| `xdg-desktop-portal-gnome` | GNOME |
| `xdg-desktop-portal-kde` | KDE Plasma |
| `xdg-desktop-portal-gtk` | GTK-based portal implementation |

The generic portal service is commonly provided by:

```text
xdg-desktop-portal
```

Inspect installed portal packages:

```bash
dpkg -l | grep xdg-desktop-portal
```

Inspect portal-related user services:

```bash
systemctl --user status xdg-desktop-portal.service
```

Check the GNOME backend if installed:

```bash
systemctl --user status xdg-desktop-portal-gnome.service
```

Check the KDE backend if installed:

```bash
systemctl --user status xdg-desktop-portal-kde.service
```

Some distributions and versions may use different service activation arrangements. A backend does not necessarily need to appear as a permanently running service.

# 🗁 Understanding File Access Permissions

Flatpak applications operate with restricted filesystem access.

An application may have access to:

* Its own application data.
* Its runtime.
* Explicitly granted directories.
* Files selected through a document portal.
* Other filesystem locations granted through permissions.

Inspect an application's permissions:

```bash
flatpak info --show-permissions org.gimp.GIMP
```

Display filesystem permissions:

```bash
flatpak info --show-permissions org.gimp.GIMP | grep filesystems
```

An application may have access to directories such as:

```text
home
downloads
documents
```

The actual permissions depend on the application's manifest, installed configuration, and user overrides.

# 🗁 Understanding Flatpak Permission Overrides

Users can modify application permissions using Flatpak commands.

Inspect application permissions:

```bash
flatpak info --show-permissions org.gimp.GIMP
```

Grant access to the Downloads directory:

```bash
flatpak override --user \
  --filesystem=xdg-download \
  org.gimp.GIMP
```

Grant access to a specific directory:

```bash
flatpak override --user \
  --filesystem="$HOME/Projects" \
  org.gimp.GIMP
```

Grant read-only access to a directory:

```bash
flatpak override --user \
  --filesystem="$HOME/Documents:ro" \
  org.gimp.GIMP
```

Remove a specific user override:

```bash
flatpak override --user \
  --nofilesystem="$HOME/Projects" \
  org.gimp.GIMP
```

Reset all user overrides for an application:

```bash
flatpak override --user --reset org.gimp.GIMP
```

Permission changes should be limited to the resources the application actually needs.

# 🗁 Understanding Flatpak and File Choosers

File choosers are an important part of desktop integration.

A sandboxed application may not have direct access to every host directory.

When the application uses the file chooser portal, the desktop environment displays a native file selection dialog.

After the user selects a file, the portal grants controlled access to the selected document.

This allows applications to work with files without receiving unrestricted filesystem access.

Portal-based file selection also improves consistency between GNOME, KDE Plasma, and other supported desktop environments.

# 🗁 Understanding Flatpak and Default Applications

Flatpak applications can integrate with the host's default application associations.

For example, a Flatpak application may request the desktop environment to open a web address using the configured browser.

The application can use desktop integration mechanisms such as the OpenURI portal.

Inspect the default HTTPS handler:

```bash
xdg-mime query default x-scheme-handler/https
```

Inspect the default PDF handler:

```bash
xdg-mime query default application/pdf
```

Open a URL using the desktop default:

```bash
xdg-open https://example.com
```

The host desktop environment determines which application handles the request, subject to the application's integration mechanism and permissions.

# 🗁 Understanding Flatpak and Notifications

Flatpak applications can display desktop notifications through supported notification services and portal integration.

For example, an email client may display a notification when a new message arrives.

Notifications are generally handled by the desktop environment's notification service.

In GNOME, notifications appear through GNOME Shell.

In KDE Plasma, notifications are managed by Plasma's notification system.

If notifications do not appear, investigate:

* Application notification settings.
* Desktop notification settings.
* Portal services.
* Application permissions.
* Do Not Disturb mode.
* Background execution behavior.

# 🗁 Understanding Flatpak Theme Integration

Flatpak applications use themes and assets available inside their runtime environment.

A host desktop theme is not automatically available to every Flatpak application.

Theme integration may depend on:

* The application runtime.
* Installed theme extensions.
* Host theme availability.
* GTK or Qt toolkit versions.
* Desktop portal settings.
* Application-specific styling.

A GTK Flatpak application may use a GNOME or Freedesktop runtime.

A Qt Flatpak application may use a KDE runtime.

This explains why some Flatpak applications do not immediately match the host desktop appearance.

# 🗁 Understanding Flatpak GTK Theme Extensions

Flatpak supports theme extensions that make compatible GTK themes available inside sandboxed applications.

A theme extension generally targets a particular runtime and GTK version.

For example, a theme extension may provide GTK theme resources to applications using a compatible GNOME runtime.

Inspect installed extensions and runtimes:

```bash
flatpak list --runtime
```

Search for available theme extensions:

```bash
flatpak search theme
```

Theme extension names and availability depend on the configured remotes and runtime versions.

A theme extension designed for one runtime may not work with another.

# 🗁 Understanding Flatpak Icon Integration

Flatpak applications can use icon themes exported by the host desktop environment or included in their runtime.

If an application icon is missing or inconsistent, investigate:

* Whether the application icon is installed.
* Whether its desktop entry references the correct icon.
* Whether the host icon theme is available.
* Whether the Flatpak runtime includes compatible icon resources.
* Whether the desktop environment has refreshed its application metadata.

Inspect exported Flatpak icon directories:

```bash
ls /var/lib/flatpak/exports/share/icons/
```

```bash
ls ~/.local/share/flatpak/exports/share/icons/ 2>/dev/null
```

# 🗁 Understanding Flatpak Font Integration

Flatpak applications need access to suitable fonts to render text correctly.

Runtimes provide common font infrastructure, while host font integration can make additional installed fonts available.

Common host font directories include:

```text
/usr/share/fonts/
/usr/local/share/fonts/
~/.local/share/fonts/
```

List installed fonts:

```bash
fc-list | head -n 20
```

Inspect font configuration:

```bash
fc-match sans-serif
```

If a Flatpak application displays missing glyphs or unexpected typography, inspect its runtime, available fonts, and font configuration.

# 🗁 Understanding Flatpak and Clipboard Integration

Clipboard access allows applications to exchange copied text, images, and other supported data with the desktop environment.

Examples include:

* Copying text from a browser into a text editor.
* Copying an image from an image editor into another application.
* Pasting terminal commands into a graphical application.

Clipboard integration depends on the application toolkit, display session, and desktop environment.

Wayland sessions use compositor-mediated clipboard handling, while X11 sessions use the X selection mechanisms.

Sandbox permissions and application behavior can also affect clipboard functionality.

# 🗁 Understanding Flatpak and Screen Sharing

Screen sharing is important for applications such as:

* Video conferencing clients.
* Remote desktop applications.
* Screen recording software.
* Presentation tools.

On Wayland, applications generally use the ScreenCast portal to request access to screens or windows.

The desktop environment can display a selection dialog that lets the user choose what to share.

This controlled approach avoids giving sandboxed applications unrestricted access to the entire desktop.

Inspect the installed portal packages:

```bash
dpkg -l | grep -E 'xdg-desktop-portal|pipewire'
```

Screen sharing may also require a working PipeWire configuration and compatible desktop portal backend.

# 🗁 Understanding Flatpak and Background Applications

Some applications need to continue running after their main window closes.

Examples include:

* Messaging clients.
* Synchronization tools.
* Email clients.
* Background download managers.

Flatpak applications may request background execution support through desktop integration mechanisms.

Actual behavior depends on the application, desktop environment, Flatpak permissions, and session configuration.

If an application stops unexpectedly after closing its window, inspect its background execution settings and application-specific behavior.

# 🗁 Managing Flatpak Applications

List installed applications:

```bash
flatpak list --app
```

Install an application:

```bash
flatpak install flathub org.gimp.GIMP
```

Run an application:

```bash
flatpak run org.gimp.GIMP
```

Update installed applications and runtimes:

```bash
flatpak update
```

Remove an application:

```bash
flatpak uninstall org.gimp.GIMP
```

Remove unused runtimes and dependencies:

```bash
flatpak uninstall --unused
```

Inspect application details:

```bash
flatpak info org.gimp.GIMP
```

These commands provide the foundation for Flatpak application management.

# 🗁 Troubleshooting Flatpak Applications Missing from the Application Menu

If a Flatpak application is installed but does not appear in the application menu, investigate its exported desktop entry.

Check installed applications:

```bash
flatpak list --app
```

Find the application desktop entry:

```bash
find /var/lib/flatpak/exports/share/applications \
  ~/.local/share/flatpak/exports/share/applications \
  -iname '*.desktop' 2>/dev/null
```

Search for a particular application:

```bash
find /var/lib/flatpak/exports/share/applications \
  ~/.local/share/flatpak/exports/share/applications \
  -iname '*gimp*.desktop' 2>/dev/null
```

Check the exported icon directory:

```bash
find /var/lib/flatpak/exports/share/icons \
  ~/.local/share/flatpak/exports/share/icons \
  -iname '*gimp*' 2>/dev/null
```

If the application is installed correctly but the desktop environment has not refreshed its application list, log out and back in.

# 🗁 Troubleshooting Flatpak Theme Problems

A Flatpak application may appear different from native applications.

Possible causes include:

* Missing theme extensions.
* Runtime incompatibility.
* GTK version differences.
* Libadwaita styling.
* Qt runtime styling.
* Missing icon themes.
* Missing host fonts.

First identify the application runtime:

```bash
flatpak info org.gimp.GIMP
```

Inspect installed runtimes:

```bash
flatpak list --runtime
```

Inspect available theme extensions:

```bash
flatpak search theme
```

Do not assume that installing a host GTK theme automatically makes it available inside every Flatpak runtime.

# 🗁 Troubleshooting Flatpak File Access Problems

A Flatpak application may be unable to access a file or directory.

Inspect its permissions:

```bash
flatpak info --show-permissions org.gimp.GIMP
```

Inspect filesystem overrides:

```bash
flatpak override --show org.gimp.GIMP
```

Grant access to a specific project directory:

```bash
flatpak override --user \
  --filesystem="$HOME/Projects" \
  org.gimp.GIMP
```

If the application only needs access to a file selected by the user, prefer its portal-based file chooser rather than granting broad filesystem permissions.

# 🗁 Troubleshooting Flatpak Portal Problems

If file selection, screen sharing, or URL handling does not work correctly, investigate the portal service.

Check the main portal service:

```bash
systemctl --user status xdg-desktop-portal.service
```

Inspect recent portal logs:

```bash
journalctl --user -u xdg-desktop-portal.service -n 100
```

Check installed portal backends:

```bash
dpkg -l | grep xdg-desktop-portal
```

Inspect the desktop session:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

After correcting a portal configuration problem, restart the relevant user service when appropriate:

```bash
systemctl --user restart xdg-desktop-portal.service
```

Some portal backends are activated on demand, so their service state may change depending on application activity.

# 🗁 Troubleshooting Flatpak Applications That Cannot Launch

If a Flatpak application fails to launch, start it from the terminal to inspect error messages.

```bash
flatpak run org.gimp.GIMP
```

Inspect application information:

```bash
flatpak info org.gimp.GIMP
```

Check installed runtimes:

```bash
flatpak list --runtime
```

Update the application and its dependencies:

```bash
flatpak update
```

Inspect user-level application data:

```bash
ls ~/.var/app/org.gimp.GIMP/
```

Application data is commonly stored under:

```text
~/.var/app/APP_ID/
```

Do not delete this directory when troubleshooting unless you intend to remove the application's local data.

# 🗁 Understanding Flatpak and GNOME Integration

GNOME provides several features that improve Flatpak application integration.

These include:

* Application launcher discovery.
* GTK application styling.
* GNOME portal backend.
* Desktop notifications.
* File chooser integration.
* Icon and font integration.
* Application permission management.

GNOME Software can also provide a graphical interface for discovering and managing Flatpak applications when the relevant Flatpak support is installed.

# 🗁 Understanding Flatpak and KDE Plasma Integration

KDE Plasma supports Flatpak applications through its application launcher, desktop services, and portal integration.

Important integration components include:

* KDE portal backend.
* Plasma application launcher.
* Breeze styling.
* KDE application settings.
* KDE Discover.
* Desktop notifications.
* File selection dialogs.

KDE Discover can manage Flatpak applications when Flatpak support is available and configured.

# 🗁 Practical Lab: Install and Inspect a Flatpak Application

**Objective:** Install a Flatpak application and inspect its desktop integration.

Check whether Flatpak is installed:

```bash
flatpak --version
```

If it is not installed:

```bash
sudo apt update
sudo apt install flatpak
```

Add Flathub if it is not already configured:

```bash
sudo flatpak remote-add --if-not-exists flathub \
  https://flathub.org/repo/flathub.flatpakrepo
```

Search for GIMP:

```bash
flatpak search gimp
```

Install GIMP:

```bash
flatpak install flathub org.gimp.GIMP
```

Inspect the application:

```bash
flatpak info org.gimp.GIMP
```

Launch it:

```bash
flatpak run org.gimp.GIMP
```

Find its desktop entry:

```bash
find /var/lib/flatpak/exports/share/applications \
  ~/.local/share/flatpak/exports/share/applications \
  -iname '*gimp*.desktop' 2>/dev/null
```

Observe whether it appears in the desktop application launcher.

# 🗁 Practical Lab: Inspect Flatpak Permissions

**Objective:** Understand the filesystem permissions of a sandboxed application.

Inspect GIMP permissions:

```bash
flatpak info --show-permissions org.gimp.GIMP
```

Inspect filesystem overrides:

```bash
flatpak override --show org.gimp.GIMP
```

Grant access to a test directory:

```bash
mkdir -p ~/Flatpak-Test
```

```bash
flatpak override --user \
  --filesystem="$HOME/Flatpak-Test" \
  org.gimp.GIMP
```

Inspect the updated overrides:

```bash
flatpak override --show org.gimp.GIMP
```

Remove the test permission:

```bash
flatpak override --user \
  --nofilesystem="$HOME/Flatpak-Test" \
  org.gimp.GIMP
```

This exercise demonstrates how filesystem permissions can be configured without granting unrestricted access to the home directory.

# 🗁 Practical Lab: Inspect Desktop Portals

**Objective:** Investigate portal integration in the current desktop session.

Check the desktop environment:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Inspect installed portal packages:

```bash
dpkg -l | grep xdg-desktop-portal
```

Check the portal service:

```bash
systemctl --user status xdg-desktop-portal.service
```

Inspect portal logs:

```bash
journalctl --user -u xdg-desktop-portal.service -n 50
```

Open a Flatpak application that uses file selection.

Observe whether the desktop environment displays its native file chooser.

# 🗁 Practical Lab: Inspect Flatpak Exported Desktop Entries

**Objective:** Understand how Flatpak applications appear in desktop menus.

Inspect system-wide desktop exports:

```bash
ls /var/lib/flatpak/exports/share/applications/
```

Inspect user-level desktop exports:

```bash
ls ~/.local/share/flatpak/exports/share/applications/ 2>/dev/null
```

Inspect exported icons:

```bash
find /var/lib/flatpak/exports/share/icons \
  -type f 2>/dev/null | head -n 20
```

Find a specific application entry:

```bash
find /var/lib/flatpak/exports/share/applications \
  ~/.local/share/flatpak/exports/share/applications \
  -iname '*gimp*.desktop' 2>/dev/null
```

Inspect its desktop entry:

```bash
cat /var/lib/flatpak/exports/share/applications/org.gimp.GIMP.desktop
```

If the application is installed per-user, use the corresponding path under `~/.local/share/flatpak/exports/share/applications/`.

# 🗁 Best Practices

* Understand the difference between Flatpak applications and runtimes.
* Use application IDs when managing Flatpak applications.
* Keep Flatpak remotes limited to trusted sources.
* Prefer portal-based file access when applications support it.
* Grant filesystem permissions only when required.
* Avoid granting unrestricted home-directory access without a clear need.
* Understand the difference between user and system installations.
* Keep applications and runtimes updated.
* Investigate runtime compatibility when themes do not match the host desktop.
* Check desktop entries when applications do not appear in the launcher.
* Inspect portal services when file selection or screen sharing fails.
* Preserve application data when troubleshooting launch problems.
* Avoid manually editing Flatpak-managed export files.

# 🗁 Knowledge Check

1. What is Flatpak?
2. What is the difference between an application and a runtime?
3. What is a Flatpak remote?
4. What is the purpose of an application ID?
5. Where are system-wide Flatpak exports stored?
6. Where are user-level Flatpak exports stored?
7. What information does a desktop entry provide?
8. What is an XDG Desktop Portal?
9. Why do sandboxed applications use portals?
10. What is the difference between system and user Flatpak installations?
11. How can you inspect an application's permissions?
12. How can you grant access to a specific directory?
13. Why might a Flatpak application not match the host GTK theme?
14. What is the purpose of a portal backend?
15. How does Flatpak integrate with the GNOME and KDE application launchers?
16. Why should unnecessary filesystem permissions be avoided?
17. How can you troubleshoot an application missing from the application menu?
18. Where is Flatpak application-specific user data commonly stored?

# 🗁 Key Takeaways

* Flatpak provides a distribution-independent application packaging and deployment system.
* Applications commonly use shared runtimes for libraries and dependencies.
* Flatpak exports desktop entries and icons for application launcher integration.
* Applications can be installed system-wide or for an individual user.
* XDG Desktop Portals provide controlled access to desktop services.
* Portal backends provide desktop-specific integration for GNOME, KDE Plasma, and other environments.
* Filesystem permissions control which host directories sandboxed applications can access.
* GTK and Qt theme compatibility depends on runtimes, extensions, and desktop integration.
* Flatpak applications can integrate with default applications, notifications, file choosers, and screen-sharing services.
* Understanding exported desktop entries and portal services makes Flatpak troubleshooting much easier.

# 🗁 Further Reading

* Flatpak Documentation: <https://docs.flatpak.org/>
* Flatpak Command Reference: <https://docs.flatpak.org/en/latest/flatpak-command-reference.html>
* Flatpak Sandbox Permissions: <https://docs.flatpak.org/en/latest/sandbox-permissions.html>
* Flatpak Desktop Integration: <https://docs.flatpak.org/en/latest/desktop-integration.html>
* Flathub: <https://flathub.org/>
* XDG Desktop Portal Documentation: <https://flatpak.github.io/xdg-desktop-portal/>
* XDG Desktop Portal Specification: <https://flatpak.github.io/xdg-desktop-portal/docs/>
* GNOME Documentation: <https://developer.gnome.org/>
* KDE Documentation: <https://develop.kde.org/>
