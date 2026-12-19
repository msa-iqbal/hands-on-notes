# GTK vs Qt Applications in Linux

GTK and Qt are two major cross-platform graphical user interface (GUI) toolkits used by Linux desktop applications.

They provide the components and libraries developers use to build graphical interfaces, including windows, buttons, menus, dialogs, text fields, and other interactive elements.

GTK is strongly associated with GNOME and applications such as Files, Settings, and GNOME Text Editor. Qt is strongly associated with KDE Plasma and applications such as Dolphin, System Settings, and KDE Connect.

Both toolkits are widely used across Linux distributions and desktop environments. Understanding their differences helps explain application appearance, theme compatibility, dependencies, performance characteristics, and desktop integration.

# 🗁 What Is GTK?

GTK, originally called the GIMP Toolkit, is a cross-platform GUI toolkit used to develop graphical applications.

It provides a collection of reusable interface components and supporting libraries.

GTK is closely associated with the GNOME desktop environment.

Examples of GTK-based applications include:

* GNOME Files (Nautilus).
* GNOME Settings.
* GNOME Text Editor.
* GIMP.
* GNOME Terminal.
* GNOME Calculator.
* File Roller.

```mermaid
flowchart TD
    A["GNOME Desktop Environment"]

    A --> B["GNOME Applications"]

    B --> C["File Management"]
    B --> D["System Configuration"]
    B --> E["Text Editing"]
    B --> F["Terminal"]
    B --> G["Software Management"]

    C --> C1["GNOME Files (Nautilus)"]
    D --> D1["GNOME Settings"]
    E --> E1["GNOME Text Editor"]
    F --> F1["GNOME Console"]
    G --> G1["GNOME Software"]

    C1 --> H["GTK Toolkit"]
    D1 --> H
    E1 --> H
    F1 --> H
    G1 --> H

    H --> I["GNOME Platform Libraries"]
    I --> J["Linux Operating System"]
```

GTK supports several programming languages through language bindings, including:

* C.
* C++ through bindings such as gtkmm.
* Python through PyGObject.
* JavaScript through GJS.
* Rust through gtk-rs.

# 🗁 What Is Qt?

Qt is a cross-platform application development framework that provides GUI components, application infrastructure, and additional libraries.

It is widely used by KDE applications and the KDE Plasma desktop environment.

Examples of Qt-based applications include:

* Dolphin File Manager.
* KDE System Settings.
* KDE Connect.
* Okular.
* Kdenlive.
* Krita.
* VLC.

```mermaid
flowchart TD
    A["KDE Plasma Desktop Environment"]

    A --> B["KDE Applications"]

    B --> C["File Management"]
    B --> D["System Configuration"]
    B --> E["Text Editing"]
    B --> F["Terminal"]
    B --> G["Document Management"]
    B --> H["Software Management"]

    C --> C1["Dolphin"]
    D --> D1["System Settings"]
    E --> E1["Kate"]
    F --> F1["Konsole"]
    G --> G1["Okular"]
    H --> H1["Discover"]

    C1 --> I["Qt Framework"]
    D1 --> I
    E1 --> I
    F1 --> I
    G1 --> I
    H1 --> I

    I --> J["KDE Frameworks"]
    J --> K["Linux Operating System"]
```

Qt supports multiple programming languages, including:

* C++.
* Python through PySide and PyQt.
* QML and JavaScript for declarative user interfaces.
* Other language bindings maintained by the community.

# 🗁 GTK vs Qt: Main Differences

GTK and Qt solve similar problems but have different architectures, APIs, design systems, and desktop integrations.

| Feature | GTK | Qt |
|---|---|---|
| Primary association | GNOME | KDE Plasma |
| Main development language | C | C++ |
| Other language support | Python, Rust, JavaScript | Python, QML, JavaScript |
| Interface definition | GTK widgets and UI descriptions | Widgets and QML |
| Styling | CSS-like GTK styling | Qt Style Sheets and platform styles |
| Common desktop integration | GNOME | KDE |
| Application examples | Nautilus, GNOME Settings | Dolphin, Okular |
| Cross-platform support | Linux, Windows, macOS | Linux, Windows, macOS and other platforms |
| Typical design direction | GNOME Human Interface Guidelines | KDE Human Interface Guidelines and Qt design tools |

Neither toolkit is inherently better for every application. The choice depends on application requirements, development architecture, target platforms, and user experience goals.

# 🗁 Understanding GTK Versions

GTK has evolved through several major versions.

Important generations include:

* GTK 2.
* GTK 3.
* GTK 4.

Each generation introduces changes to APIs, rendering, widgets, styling, and application development practices.

**GTK 2**

GTK 2 is an older generation that remains relevant to legacy applications.

It is generally not the preferred foundation for new application development.

**GTK 3**

GTK 3 introduced significant improvements to rendering, CSS-based styling, HiDPI support, and widget functionality.

Many established Linux applications continue to use GTK 3.

**GTK 4**

GTK 4 introduced architectural improvements to rendering, input handling, layout, and widget development.

It is the modern GTK generation for new application development.

Check the installed GTK versions:

```bash
pkg-config --modversion gtk+-2.0 2>/dev/null
pkg-config --modversion gtk+-3.0 2>/dev/null
pkg-config --modversion gtk4 2>/dev/null
```

A version is displayed only when the corresponding development metadata is installed.

# 🗁 Understanding Qt Versions

Qt also has multiple major versions.

The most important generations are:

* Qt 4.
* Qt 5.
* Qt 6.

**Qt 4**

Qt 4 is an older generation that appears in legacy Linux software.

**Qt 5**

Qt 5 introduced substantial improvements to graphics, multimedia, networking, and cross-platform application development.

It remains relevant for applications that have not migrated to Qt 6.

**Qt 6**

Qt 6 is the modern major generation of the Qt framework.

It includes architectural improvements, updated graphics infrastructure, and changes to several APIs.

Check installed Qt versions:

```bash
qmake --version 2>/dev/null
```

For Qt 6:

```bash
qmake6 --version 2>/dev/null
```

Check installed Qt-related packages:

```bash
dpkg -l | grep -E 'libqt[56]|qt[56]-'
```

The installed package set depends on the applications and development tools available on the system.

# 🗁 Understanding GTK Widgets

GTK provides reusable graphical components called widgets.

Common widgets include:

| Widget | Purpose |
|---|---|
| `GtkWindow` | Application window |
| `GtkButton` | Clickable button |
| `GtkLabel` | Text display |
| `GtkEntry` | Single-line text input |
| `GtkTextView` | Multiline text editing |
| `GtkCheckButton` | Checkbox |
| `GtkDropDown` | Selection control |
| `GtkListView` | List-based presentation |
| `GtkBox` | Container with box layout |
| `GtkGrid` | Grid-based layout |

GTK applications compose these widgets into complete user interfaces.

A simple GTK application might contain a window, a label, and a button.

# 🗁 Understanding Qt Widgets

Qt provides its own widget system.

Common Qt Widgets classes include:

| Widget | Purpose |
|---|---|
| `QMainWindow` | Main application window |
| `QWidget` | Base GUI component |
| `QPushButton` | Clickable button |
| `QLabel` | Text or image display |
| `QLineEdit` | Single-line text input |
| `QTextEdit` | Rich text editor |
| `QCheckBox` | Checkbox |
| `QComboBox` | Selection control |
| `QListView` | List-based presentation |
| `QVBoxLayout` | Vertical layout |
| `QGridLayout` | Grid-based layout |

Qt Widgets is a mature system for building traditional desktop interfaces.

Qt also provides QML and Qt Quick for declarative, fluid, and animated interfaces.

# 🗁 Comparing Application Architecture

GTK and Qt use different application programming interfaces and development models.

A simplified GTK application structure:

```mermaid
flowchart TD
    A[GTK Application] --> B[GTK Application API]
    B --> C[GTK Widgets]
    C --> D[GDK]
    D --> E[Rendering and Window Integration]
    E --> F[Linux Display System]
```

A simplified Qt application structure:

```mermaid
flowchart TD
    A[Qt Application] --> B[Qt Application API]
    B --> C[Qt Widgets or Qt Quick]
    C --> D[Qt GUI and Platform Abstraction]
    D --> E[Rendering and Window Integration]
    E --> F[Linux Display System]
```

These diagrams represent simplified conceptual architectures. Actual implementations contain additional libraries, rendering backends, platform integrations, and services.

# 🗁 Understanding GTK Styling

GTK uses a CSS-like styling system for many widget appearance properties.

GTK themes can define:

* Widget colors.
* Backgrounds.
* Borders.
* Padding.
* Margins.
* Font properties.
* Widget states.
* Interface element appearance.

GTK 3 and GTK 4 have different styling implementations and compatibility considerations.

A GTK theme designed for GTK 3 should not automatically be assumed to work correctly with GTK 4.

GTK 4 applications can also use Libadwaita, which provides GNOME-oriented widgets and design conventions.

# 🗁 Understanding Qt Styling

Qt supports several approaches to application styling.

Important mechanisms include:

* Native platform styles.
* Qt built-in widget styles.
* Qt Style Sheets.
* KDE Plasma integration.
* Application-specific themes.

Qt Style Sheets use a CSS-like syntax.

Example:

```css
QPushButton {
    background-color: #3584e4;
    color: white;
    border-radius: 6px;
    padding: 8px 14px;
}

QPushButton:hover {
    background-color: #1c71d8;
}
```

Qt Style Sheets can customize supported widgets, but they are not identical to browser CSS.

Qt applications may also use KDE-specific styling and configuration tools.

# 🗁 GTK and Qt Theme Compatibility

GTK and Qt applications do not automatically share the same theme system.

A GTK theme primarily affects GTK applications.

A Qt theme primarily affects Qt applications.

For example:

* Changing a GTK theme does not automatically change Dolphin's Qt interface.
* Changing a Qt style does not automatically change GNOME Files.
* A unified desktop appearance requires separate configuration for both toolkits.

GNOME generally provides stronger native integration for GTK applications, while KDE Plasma generally provides stronger native integration for Qt applications.

Both desktop environments can run applications built with either toolkit.

# 🗁 Understanding Libadwaita

Libadwaita is a library built on GTK 4 that provides GNOME-oriented application widgets, styling, and design conventions.

It is commonly used by modern GNOME applications.

Libadwaita provides:

* GNOME Human Interface Guidelines components.
* Adaptive layouts.
* Modern application controls.
* Consistent interface styling.
* Integration with GNOME design conventions.

Some GTK 4 applications use Libadwaita, while others use GTK 4 without it.

This distinction matters when customizing application appearance.

A traditional GTK theme may not fully control the appearance of Libadwaita applications.

For example, changing the GTK 3 theme does not automatically restyle a modern GNOME application built with GTK 4 and Libadwaita.

# 🗁 Understanding KDE's Qt Integration

KDE Plasma provides extensive integration for Qt applications.

Important components include:

* KDE Frameworks.
* Breeze visual style.
* KDE configuration services.
* KDE application integration.
* Plasma desktop settings.

KDE applications commonly use Qt together with KDE Frameworks.

KDE Frameworks provides additional functionality such as file management integration, configuration management, notifications, and desktop services.

However, Qt applications do not necessarily require KDE Plasma to run.

They can also operate in GNOME, XFCE, Cinnamon, and other Linux desktop environments.

# 🗁 Running GTK Applications in KDE Plasma

GTK applications can run in KDE Plasma.

For example, Firefox, GIMP, and GNOME applications can operate in a KDE session.

Potential integration differences include:

* GTK theme appearance.
* Icon theme selection.
* Font configuration.
* File chooser appearance.
* Desktop notifications.
* Portal integration.
* Color scheme consistency.

Install GTK configuration tools when needed:

```bash
sudo apt install gnome-tweaks
```

Depending on the distribution and desktop configuration, additional GTK settings utilities may be available.

You can configure GTK appearance separately from KDE's native Qt settings.

# 🗁 Running Qt Applications in GNOME

Qt applications can also run in GNOME.

Examples include:

* Dolphin.
* Okular.
* Kdenlive.
* Krita.
* VLC.

Potential integration differences include:

* Widget styling.
* Icon appearance.
* Font rendering.
* File dialogs.
* Color schemes.
* Desktop notifications.

GNOME can run Qt applications without requiring the complete KDE Plasma desktop.

However, additional Qt libraries and platform integration components may be installed as dependencies.

# 🗁 Understanding GTK and Qt Dependencies

GTK and Qt applications require their respective runtime libraries.

A GTK application may depend on packages such as:

```text
libgtk-3-0
libgtk-4-1
libglib2.0-0
```

A Qt application may depend on packages such as:

```text
libqt5core5a
libqt5widgets5
libqt6core6
libqt6widgets6
```

The actual package names depend on the Ubuntu release and available package versions.

Inspect installed GTK packages:

```bash
dpkg -l | grep -E 'libgtk|gtk-[34]'
```

Inspect installed Qt packages:

```bash
dpkg -l | grep -E 'libqt[56]'
```

Inspect a specific application's dependencies:

```bash
ldd /usr/bin/application-name
```

For dynamically linked executables, `ldd` can display shared libraries required by the program.

Use the actual executable path for the application being inspected.

# 🗁 Understanding GTK and Qt Runtime Footprints

Installing a GTK or Qt application may introduce additional libraries and supporting packages.

For example:

* Installing a Qt application in GNOME may install Qt runtime libraries.
* Installing a GTK application in KDE may install GTK runtime libraries.
* Installing KDE applications may introduce KDE Frameworks dependencies.
* Installing GNOME applications may introduce GNOME-related libraries.

This is normal Linux package management behavior.

It does not mean that installing one Qt application requires replacing GNOME or installing the complete KDE desktop environment.

Similarly, installing a GTK application does not require replacing KDE Plasma.

# 🗁 Understanding Application Performance

GTK and Qt are both mature GUI toolkits.

Neither toolkit is universally faster in every situation.

Application performance depends on several factors:

* Application architecture.
* Rendering implementation.
* Widget complexity.
* Graphics drivers.
* CPU and GPU capabilities.
* Memory usage.
* Application-specific algorithms.
* Background services.
* Display server and compositor behavior.

A simple GTK application may consume fewer resources than a complex Qt application, but this does not establish a general performance advantage for GTK.

Likewise, a Qt application can be highly efficient depending on its implementation.

Evaluate actual applications rather than judging performance solely by their GUI toolkit.

# 🗁 Understanding GTK and Qt Under Wayland

Modern Linux desktop environments increasingly use Wayland sessions.

GTK and Qt both support Wayland.

GTK uses its display and rendering infrastructure to integrate with the selected backend.

Qt uses platform plugins to communicate with the display system.

For Qt, the Wayland platform plugin is commonly named:

```text
wayland
```

The X11 platform plugin is commonly named:

```text
xcb
```

Inspect the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Inspect Qt platform plugin-related environment variables:

```bash
echo "$QT_QPA_PLATFORM"
```

An empty value means the application may use automatic platform selection.

Applications can also run through XWayland when they do not use native Wayland integration.

# 🗁 Understanding GTK and Qt Environment Variables

Some environment variables influence how applications select themes, display backends, and configuration paths.

Examples include:

| Variable | Purpose |
|---|---|
| `GTK_THEME` | Requests a GTK theme for supported GTK applications |
| `GTK_USE_PORTAL` | Controls portal usage in supported GTK versions |
| `QT_QPA_PLATFORM` | Selects a Qt platform plugin |
| `QT_STYLE_OVERRIDE` | Requests a Qt widget style override |
| `QT_PLUGIN_PATH` | Influences Qt plugin discovery |

Inspect the current environment:

```bash
env | grep -E '^(GTK|QT)_'
```

Set a temporary GTK theme for a test application:

```bash
GTK_THEME=Adwaita:dark gnome-text-editor
```

Set a temporary Qt platform backend:

```bash
QT_QPA_PLATFORM=wayland application-name
```

Environment variable behavior depends on toolkit versions and application implementations.

Avoid setting global overrides without understanding their effects because they can cause inconsistent application behavior.

# 🗁 Understanding XDG Desktop Portals

XDG Desktop Portals provide standardized interfaces between sandboxed applications and desktop environments.

They are particularly important for Flatpak applications.

Portals can provide controlled access to desktop functionality such as:

* File selection.
* Opening URLs.
* Notifications.
* Screen sharing.
* Screenshot capture.
* Desktop settings.
* File access permissions.

GTK and Qt applications can interact with portal services through their respective integration mechanisms.

On GNOME, the GNOME portal implementation is commonly used.

On KDE Plasma, the KDE portal implementation provides desktop-specific integration.

Inspect installed portal packages:

```bash
dpkg -l | grep xdg-desktop-portal
```

Inspect portal-related services:

```bash
systemctl --user status xdg-desktop-portal.service
```

The exact portal backend and service configuration depend on the active desktop session.

# 🗁 Understanding GTK and Qt in Flatpak Applications

Flatpak applications commonly use runtime platforms that provide the required toolkit libraries.

For example, a GTK application may use a GNOME runtime, while a Qt application may use a KDE runtime.

List installed Flatpak applications:

```bash
flatpak list --app
```

List installed runtimes:

```bash
flatpak list --runtime
```

Inspect a specific application:

```bash
flatpak info APPLICATION_ID
```

Flatpak runtimes help isolate application dependencies from the host operating system.

This can reduce conflicts between applications that require different toolkit versions.

# 🗁 Identifying Whether an Application Uses GTK or Qt

There are several ways to investigate an application's GUI toolkit.

**Inspect package dependencies**

```bash
apt show firefox
```

Review the dependencies for GTK, Qt, or related libraries.

**Inspect linked libraries**

```bash
ldd /usr/bin/application-name | grep -Ei 'gtk|Qt'
```

This method works for dynamically linked executables.

**Inspect running processes**

Find the process ID:

```bash
pgrep -a application-name
```

Inspect its mapped libraries:

```bash
grep -Ei 'libgtk|libQt' /proc/PROCESS_ID/maps
```

Replace `PROCESS_ID` with the actual process ID.

**Inspect package metadata**

```bash
dpkg -l | grep -Ei 'gtk|qt'
```

These methods provide evidence of toolkit dependencies, although a complex application may use several libraries or an embedded rendering engine.

# 🗁 GTK vs Qt for Developers

Both toolkits provide mature development ecosystems.

The choice depends on the type of application and the development requirements.

**GTK may be appropriate when:**

* Building applications that closely follow GNOME design conventions.
* Developing applications using C or GTK language bindings.
* Integrating with GNOME desktop components.
* Creating lightweight native Linux desktop interfaces.
* Using GNOME-oriented widgets and libraries.

**Qt may be appropriate when:**

* Building cross-platform desktop applications.
* Developing traditional desktop applications with Qt Widgets.
* Building declarative interfaces with QML and Qt Quick.
* Using KDE Frameworks.
* Developing applications with extensive multimedia, networking, or device integration requirements.

Qt is also widely used in embedded systems and industrial applications.

GTK is also cross-platform, although its ecosystem and common usage patterns are particularly prominent in Linux desktop development.

# 🗁 GTK vs Qt in GNOME and KDE

The relationship between toolkits and desktop environments can be summarized as follows:

| Desktop environment | Primary toolkit ecosystem | Common applications |
|---|---|---|
| GNOME | GTK | Files, Settings, Text Editor |
| KDE Plasma | Qt | Dolphin, Okular, System Settings |
| XFCE | GTK | Thunar, Mousepad |
| Cinnamon | GTK | Nemo, Cinnamon Settings |
| MATE | GTK | Caja, MATE Control Center |
| LXQt | Qt | PCManFM-Qt, QTerminal |
| Budgie | GTK-oriented ecosystem | Budgie Desktop components |

This table describes common toolkit associations, not exclusive requirements. Desktop environments can run applications built with other toolkits.

# 🗁 Practical Lab: Identify GTK and Qt Libraries

**Objective:** Inspect installed GTK and Qt runtime libraries.

List GTK-related packages:

```bash
dpkg -l | grep -E 'libgtk|gtk-[34]'
```

List Qt-related packages:

```bash
dpkg -l | grep -E 'libqt[56]'
```

Inspect the installed package versions:

```bash
apt list --installed 2>/dev/null | grep -Ei 'gtk|qt'
```

Identify the libraries used by an application:

```bash
ldd /usr/bin/gnome-text-editor | grep -Ei 'gtk|glib'
```

If GNOME Text Editor is not installed, use the executable path of another GTK application.

Inspect a Qt application:

```bash
ldd /usr/bin/dolphin | grep -Ei 'Qt|KDE'
```

If Dolphin is not installed, use another available Qt application.

Record the libraries and compare the results.

# 🗁 Practical Lab: Inspect GTK and Qt Theme Settings

**Objective:** Understand how GTK and Qt applications obtain their appearance configuration.

Inspect the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Inspect the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Inspect the GTK color scheme preference:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Inspect the Qt-related environment:

```bash
env | grep '^QT_'
```

Inspect GTK-related environment variables:

```bash
env | grep '^GTK_'
```

If KDE configuration tools are installed, inspect available Qt style settings through KDE System Settings.

Compare the appearance of a GTK application and a Qt application.

Observe:

1. Window decorations.
2. Buttons and controls.
3. Fonts and text rendering.
4. Icon appearance.
5. Light and dark mode behavior.
6. File selection dialogs.

# 🗁 Practical Lab: Test Applications from Both Toolkits

**Objective:** Compare the behavior of GTK and Qt applications in the same desktop session.

Install example applications:

```bash
sudo apt update
sudo apt install evince dolphin
```

Launch the GTK-based PDF viewer:

```bash
evince
```

Launch the Qt-based file manager:

```bash
dolphin
```

Compare their interface behavior.

Observe:

* Application startup.
* Theme consistency.
* Font appearance.
* File dialogs.
* Keyboard shortcuts.
* Desktop notifications.
* Resource consumption.

This exercise demonstrates how applications from different toolkit ecosystems coexist in the same Linux desktop environment.

# 🗁 Best Practices

* Understand the toolkit used by applications before troubleshooting their appearance.
* Do not assume GTK and Qt share the same theme configuration.
* Use GNOME-oriented styling tools for GTK applications.
* Use KDE or Qt styling tools for Qt applications.
* Distinguish GTK 3, GTK 4, and Libadwaita compatibility.
* Distinguish Qt 5 and Qt 6 dependencies.
* Avoid installing a complete desktop environment merely to run one application.
* Inspect runtime dependencies before troubleshooting missing libraries.
* Use desktop portals for standardized sandboxed application integration.
* Evaluate real application performance instead of assuming one toolkit is faster.
* Prefer native desktop integration when consistent application behavior is important.

# 🗁 Knowledge Check

1. What is GTK?
2. What is Qt?
3. Which desktop environment is strongly associated with GTK?
4. Which desktop environment is strongly associated with Qt?
5. What are the major GTK generations?
6. What are the major Qt generations?
7. What is the difference between GTK 3 and GTK 4?
8. What is Libadwaita?
9. What are Qt Widgets and Qt Quick?
10. Why do GTK and Qt applications sometimes look different in the same desktop environment?
11. Can Qt applications run in GNOME?
12. Can GTK applications run in KDE Plasma?
13. What is the purpose of XDG Desktop Portals?
14. How can you identify an application's linked GTK or Qt libraries?
15. What is the role of Qt platform plugins?
16. Why is it incorrect to assume that one toolkit is always faster than the other?

# 🗁 Key Takeaways

* GTK and Qt are major cross-platform GUI toolkits used by Linux applications.
* GTK is strongly associated with GNOME, while Qt is strongly associated with KDE Plasma.
* Both toolkits provide widgets, layouts, styling, and application development infrastructure.
* GTK 3 and GTK 4 have different styling and compatibility characteristics.
* Libadwaita provides GNOME-oriented components built on GTK 4.
* Qt provides both traditional widgets and declarative QML interfaces.
* GTK and Qt applications can run together in the same desktop environment.
* Their themes and configuration systems are separate.
* XDG Desktop Portals improve desktop integration, particularly for sandboxed applications.
* Application performance depends on implementation and system conditions, not simply the toolkit.

# 🗁 Further Reading

* GTK Documentation: <https://docs.gtk.org/>
* GTK 4 Documentation: <https://docs.gtk.org/gtk4/>
* Libadwaita Documentation: <https://gnome.pages.gitlab.gnome.org/libadwaita/>
* Qt Documentation: <https://doc.qt.io/>
* Qt Widgets Documentation: <https://doc.qt.io/qt-6/qtwidgets-index.html>
* Qt Quick Documentation: <https://doc.qt.io/qt-6/qtquick-index.html>
* KDE Frameworks: <https://develop.kde.org/products/frameworks/>
* KDE Human Interface Guidelines: <https://develop.kde.org/hig/>
* GNOME Human Interface Guidelines: <https://developer.gnome.org/hig/>
* XDG Desktop Portals: <https://flatpak.github.io/xdg-desktop-portal/>
