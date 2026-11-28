# GTK 3 vs GTK 4 Themes

GTK (GIMP Toolkit) is a cross-platform graphical user interface toolkit used to build desktop applications, particularly in Linux desktop environments such as GNOME.

GTK provides the visual components used by applications, including:

* Windows and dialogs
* Buttons and input fields
* Menus and toolbars
* Lists and tables
* Scrollbars
* Application layouts
* Typography and colors

GTK applications use themes to control their visual appearance. However, GTK 3 and GTK 4 have different theming architectures and customization mechanisms.

Understanding these differences is important when customizing Ubuntu because a theme that works correctly with GTK 3 applications may not work correctly with GTK 4 applications.

# 🗁 What Is GTK 3?

GTK 3 is the third major generation of the GTK toolkit.

It introduced CSS-based styling, allowing themes to customize application components through CSS selectors and properties.

GTK 3 themes commonly use:

```text
ThemeName/
├── gtk-3.0/
│   ├── gtk.css
│   ├── gtk-dark.css
│   └── assets/
├── index.theme
└── ...
```

The `gtk-3.0/` directory contains the styling rules and assets used by GTK 3 applications.

GTK 3 themes can customize many interface elements through CSS.

Example:

```css
button {
    background-color: #3584e4;
    color: white;
    border-radius: 8px;
    padding: 8px 12px;
}

button:hover {
    background-color: #1c71d8;
}
```

GTK 3 themes are commonly installed in:

```text
~/.themes/
~/.local/share/themes/
```

System-wide themes are commonly installed in:

```text
/usr/share/themes/
```

# 🗁 What Is GTK 4?

GTK 4 is the fourth major generation of the GTK toolkit.

It introduced significant architectural changes, including a redesigned rendering model, improved widget architecture, and updated CSS styling behavior.

GTK 4 themes commonly use:

```text
ThemeName/
├── gtk-4.0/
│   ├── gtk.css
│   ├── gtk-dark.css
│   └── assets/
├── index.theme
└── ...
```

The `gtk-4.0/` directory contains GTK 4-specific styling rules and resources.

Example:

```css
button {
    background-color: #3584e4;
    color: white;
    border-radius: 10px;
    padding: 10px 14px;
}

button:hover {
    background-color: #1c71d8;
}
```

Although GTK 3 and GTK 4 both use CSS for styling, their CSS implementations, supported selectors, widget structures, and rendering behavior differ.

A GTK 3 stylesheet should not be assumed to work with GTK 4.

# 🗁 GTK 3 vs GTK 4 Architecture

The two versions share a common purpose but use different internal architectures.

| Feature | GTK 3 | GTK 4 |
|---|---|---|
| Major generation | Third | Fourth |
| Styling | CSS-based | CSS-based |
| Rendering architecture | Older rendering model | Redesigned rendering model |
| Widget architecture | GTK 3 widget model | Updated widget model |
| Theme directory | `gtk-3.0/` | `gtk-4.0/` |
| CSS compatibility | GTK 3-specific | GTK 4-specific |
| Legacy theme support | Designed for GTK 3 | Requires GTK 4 support |
| Modern GNOME integration | Supported | Primary direction of modern GTK development |

GTK 4 is not simply GTK 3 with a different version number. Its internal changes affect how applications are rendered and how themes are implemented.

# 🗁 Understanding GTK Theme Directories

A theme can contain separate directories for different GTK generations.

Example:

```text
Adwaita/
├── index.theme
├── gtk-3.0/
│   ├── gtk.css
│   ├── gtk-dark.css
│   └── assets/
├── gtk-4.0/
│   ├── gtk.css
│   ├── gtk-dark.css
│   └── assets/
└── ...
```

Each directory serves a different purpose.

| Directory | Purpose |
|---|---|
| `gtk-3.0/` | GTK 3 application styling |
| `gtk-4.0/` | GTK 4 application styling |
| `index.theme` | Theme metadata and inheritance information |

A theme may support both GTK versions, only one version, or neither version on a particular system.

The presence of a directory does not guarantee that every stylesheet and asset is compatible with the installed GTK release.

# 🗁 Understanding GTK CSS

GTK uses CSS-like rules to define the appearance of application widgets.

However, GTK CSS is not identical to browser CSS.

GTK supports a subset of CSS concepts and provides toolkit-specific selectors, properties, and rendering behavior.

Example:

```css
button {
    color: white;
    background-color: #3584e4;
    border-radius: 6px;
}

button:disabled {
    opacity: 0.5;
}

button:hover {
    background-color: #1c71d8;
}
```

Common styling concepts include:

| CSS concept | Purpose |
|---|---|
| Selectors | Target widgets |
| Properties | Define visual characteristics |
| Colors | Set foreground and background colors |
| Borders | Customize widget boundaries |
| Padding | Control internal spacing |
| Pseudo-classes | Style widget states |
| Assets | Provide images and graphical resources |

GTK also provides toolkit-specific CSS nodes and widget names.

For example, a GTK application may expose CSS nodes such as `button`, `entry`, `headerbar`, and `window`.

The available nodes depend on the widget hierarchy and GTK version.

# 🗁 GTK 3 Theme Customization

GTK 3 themes commonly provide a stylesheet named `gtk.css`.

Example location:

```text
~/.themes/MyTheme/gtk-3.0/gtk.css
```

You can create a custom theme directory:

```bash
mkdir -p ~/.themes/MyTheme/gtk-3.0
```

Create the stylesheet:

```bash
nano ~/.themes/MyTheme/gtk-3.0/gtk.css
```

Add a basic example:

```css
button {
    background-color: #3584e4;
    color: #ffffff;
    border-radius: 8px;
    padding: 8px 12px;
}

button:hover {
    background-color: #1c71d8;
}
```

The theme may also include a dark stylesheet:

```text
~/.themes/MyTheme/gtk-3.0/gtk-dark.css
```

GTK 3 applications can use these stylesheets when the theme is selected and the application supports the relevant styling behavior.

# 🗁 GTK 4 Theme Customization

GTK 4 themes use a separate directory and stylesheet.

Example location:

```text
~/.themes/MyTheme/gtk-4.0/gtk.css
```

Create the directory:

```bash
mkdir -p ~/.themes/MyTheme/gtk-4.0
```

Create the stylesheet:

```bash
nano ~/.themes/MyTheme/gtk-4.0/gtk.css
```

Example:

```css
button {
    background-color: #3584e4;
    color: #ffffff;
    border-radius: 10px;
    padding: 10px 14px;
}

button:hover {
    background-color: #1c71d8;
}
```

GTK 4 applications use their own CSS engine and widget structures. Therefore, a stylesheet copied from GTK 3 may require substantial adaptation.

Some GTK 4 applications also use custom widgets or application-specific styling that may not follow the desktop theme completely.

# 🗁 Identifying the GTK Version Used by an Application

Different applications on the same Ubuntu installation may use different GTK versions.

To inspect an application's linked GTK libraries, first find its process ID:

```bash
pgrep -a application-name
```

Inspect the process mappings:

```bash
grep -E 'libgtk-3|libgtk-4' /proc/PID/maps
```

Replace `PID` with the actual process ID.

For example:

```bash
grep -E 'libgtk-3|libgtk-4' /proc/1234/maps
```

You can also inspect installed GTK packages:

```bash
dpkg -l | grep -E 'libgtk-3|libgtk-4'
```

Check the GTK 3 version:

```bash
pkg-config --modversion gtk+-3.0
```

Check the GTK 4 version:

```bash
pkg-config --modversion gtk4
```

These commands require the relevant development metadata packages to be installed for `pkg-config` queries.

# 🗁 Understanding GNOME's Adwaita Theme

Adwaita is GNOME's standard visual theme.

It provides the default appearance for many GTK applications and is designed to integrate with GNOME's interface conventions.

Modern GNOME applications commonly use GTK 4 and libadwaita.

Important components include:

* Adwaita: GNOME's standard GTK theme.
* GTK: The graphical toolkit.
* libadwaita: A library providing GNOME-specific application widgets and design patterns.
* GNOME Shell: The desktop shell responsible for the main desktop interface.

These components are related but serve different purposes.

A GTK theme controls application styling, while GNOME Shell themes control elements such as the top bar, overview, and shell menus.

libadwaita applications may use application-level styling and color-scheme preferences that are not controlled by the traditional GTK theme selection mechanism.

# 🗁 Understanding libadwaita

libadwaita is a library built on GTK 4 that provides GNOME-specific widgets and design conventions.

It is used by many modern GNOME applications.

Examples of its features include:

* Adaptive layouts
* Modern application windows
* Header bars
* Preferences pages
* Consistent GNOME design patterns
* Light and dark appearance support

libadwaita applications generally use the Adwaita visual design rather than arbitrary third-party GTK themes.

This means changing the traditional GTK theme does not necessarily change the appearance of every modern GNOME application.

Forcing unsupported themes through workarounds can produce inconsistent results.

# 🗁 How GTK Theme Selection Works

GTK applications obtain their visual configuration from several sources, including:

* The selected GTK theme.
* GTK settings.
* Desktop environment configuration.
* Application-specific styling.
* System-wide defaults.

For traditional GTK theme selection, the `gtk-theme` setting is commonly used.

Inspect the configured theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Set a theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

The selected theme must be installed and supported by the application.

For GTK 4 applications using libadwaita, the traditional theme setting may not control their complete appearance.

# 🗁 GTK 3 and GTK 4 Theme Compatibility

A theme must provide compatible resources for the GTK version used by an application.

Consider the following scenarios:

| Theme support | GTK 3 application | GTK 4 application |
|---|---|---|
| GTK 3 only | Supported | Not necessarily supported |
| GTK 4 only | Not necessarily supported | Supported |
| GTK 3 and GTK 4 | Supported | Supported |
| Neither | Uses fallback or default styling | Uses fallback or default styling |

A theme designed for GTK 3 may contain selectors, assets, and widget assumptions that do not exist in GTK 4.

Similarly, GTK 4-specific styling cannot automatically be used by GTK 3 applications.

# 🗁 Troubleshooting GTK Theme Problems

**Problem: GTK 3 applications change appearance, but GTK 4 applications do not.**

Possible cause:

The installed theme may only contain GTK 3 resources.

Inspect the theme directories:

```bash
find ~/.themes ~/.local/share/themes /usr/share/themes \
  -maxdepth 3 -type d \
  \( -name 'gtk-3.0' -o -name 'gtk-4.0' \) \
  2>/dev/null
```

**Problem: GTK 4 applications use Adwaita instead of the selected theme.**

Possible cause:

The application may use libadwaita and follow its own supported appearance model.

Check whether the application uses GTK 4 and libadwaita before attempting theme modifications.

**Problem: A custom theme looks broken.**

Possible causes:

* Incorrect GTK version support.
* Missing theme assets.
* Unsupported CSS selectors.
* Incorrect stylesheet syntax.
* Outdated theme resources.
* Application-specific styling.

Check the GTK theme files and compare them with the toolkit version used by the application.

**Problem: Some applications use different colors.**

Possible cause:

Different applications may use different GTK versions, toolkits, or application-specific stylesheets.

Not every Linux desktop application follows the same theme configuration.

# 🗁 Best Practices

* Install themes that explicitly support the GTK versions used by your applications.
* Prefer themes maintained for current GTK and GNOME releases.
* Do not assume GTK 3 and GTK 4 stylesheets are interchangeable.
* Keep GTK theme resources in their appropriate directories.
* Understand the difference between GTK themes and GNOME Shell themes.
* Recognize that libadwaita applications may not follow traditional GTK theme selection.
* Avoid modifying system theme files directly when user-level customization is sufficient.
* Keep a copy of the original configuration before experimenting.

# 🗁 Practical Exercise

Complete the following exercise to understand GTK versions and theme directories.

**Task 1: Inspect installed GTK libraries**

```bash
dpkg -l | grep -E 'libgtk-3|libgtk-4'
```

**Task 2: Check GTK development versions**

```bash
pkg-config --modversion gtk+-3.0
pkg-config --modversion gtk4
```

**Task 3: Inspect installed themes**

```bash
ls /usr/share/themes/
```

**Task 4: Find GTK-specific theme directories**

```bash
find /usr/share/themes \
  -maxdepth 2 \
  -type d \
  \( -name 'gtk-3.0' -o -name 'gtk-4.0' \)
```

**Task 5: Inspect the current GTK theme setting**

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

**Task 6: Inspect an application's GTK libraries**

Open a GTK application and identify its process ID:

```bash
pgrep -a nautilus
```

Then inspect its mapped libraries:

```bash
grep -E 'libgtk-3|libgtk-4' /proc/PID/maps
```

Replace `PID` with the process ID returned by the previous command.

**Expected outcome:**

You should understand how GTK 3 and GTK 4 differ, how themes are organized, and why applications on the same desktop may have different visual appearances.

# 🗁 Knowledge Check

1. What is GTK?
2. What are the main differences between GTK 3 and GTK 4?
3. Which directory contains GTK 3 theme resources?
4. Which directory contains GTK 4 theme resources?
5. Why can a GTK 3 theme fail to style a GTK 4 application?
6. What is Adwaita?
7. What is libadwaita?
8. Why might a libadwaita application ignore a traditional GTK theme selection?
9. How can you inspect the GTK libraries used by a running application?
10. What is the difference between a GTK theme and a GNOME Shell theme?

# 🗁 Key Takeaways

* GTK 3 and GTK 4 are different generations of the GTK graphical toolkit.
* Both use CSS-based styling, but their CSS implementations and widget architectures differ.
* GTK 3 themes use `gtk-3.0/`, while GTK 4 themes use `gtk-4.0/`.
* A theme should explicitly support the GTK version used by an application.
* Adwaita is GNOME's standard visual theme.
* libadwaita provides GNOME-specific widgets and design conventions on top of GTK 4.
* Modern libadwaita applications may not follow traditional GTK theme selection.
* Different applications can have different appearances because they use different toolkits and styling systems.

# 🗁 Further Reading

* [GTK 3 Documentation](https://docs.gtk.org/gtk3/)
* [GTK 4 Documentation](https://docs.gtk.org/gtk4/)
* [GTK CSS Overview](https://docs.gtk.org/gtk4/css-overview.html)
* [GNOME Adwaita](https://gnome.pages.gitlab.gnome.org/libadwaita/)
* [libadwaita Documentation](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.0/)
* [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
