# GTK 3 and GTK 4 Theme Compatibility

GTK is a cross-platform graphical user interface toolkit used by many Linux desktop applications, including applications in the GNOME ecosystem.

GTK 3 and GTK 4 are different major versions of the toolkit. They share concepts and design principles, but their rendering systems, CSS behavior, widgets, and theme integration are not identical.

A theme designed for GTK 3 cannot automatically style GTK 4 applications. Similarly, a GTK 4 theme may not provide the resources required by GTK 3 applications.

Understanding these differences is essential when customizing a GNOME desktop, troubleshooting inconsistent application appearances, or developing themes.

# 🗁 Understanding GTK Versions

### 🖆 GTK 3

GTK 3 is a widely used version of the GTK toolkit.

It provides:

* CSS-based application styling.
* Widgets for desktop applications.
* Theme integration.
* Support for traditional GNOME applications.
* A mature ecosystem of third-party themes.

GTK 3 themes commonly provide their styling resources in:

```text
gtk-3.0/
```

A typical theme structure:

```text
ExampleTheme/
├── index.theme
└── gtk-3.0/
    ├── gtk.css
    └── assets/
```

### 🖆 GTK 4

GTK 4 is the newer major version of GTK.

It introduces changes to:

* Rendering architecture.
* Widget implementation.
* Layout and rendering behavior.
* CSS styling and selectors.
* Graphics and input handling.
* Application development APIs.

GTK 4 themes commonly provide resources in:

```text
gtk-4.0/
```

Example structure:

```text
ExampleTheme/
├── index.theme
├── gtk-3.0/
│   └── gtk.css
└── gtk-4.0/
    └── gtk.css
```

A theme may support both versions, but each version needs compatible styling resources.

### 🖆 GTK 3 vs GTK 4

| Feature | GTK 3 | GTK 4 |
|---|---|---|
| Major version | 3.x | 4.x |
| Theme resources | `gtk-3.0/` | `gtk-4.0/` |
| Styling | CSS | CSS |
| Rendering architecture | Older rendering model | Updated rendering architecture |
| Widget implementation | GTK 3 widgets | Updated GTK 4 widgets |
| Theme compatibility | GTK 3 themes | GTK 4 themes |
| GNOME integration | Legacy and existing applications | Modern GNOME applications |

Both versions use CSS for styling, but their CSS implementations and supported selectors are not interchangeable in every case.

# 🗁 Understanding GTK Theme Architecture

### 🖆 Theme Directory Structure

A theme supporting multiple GTK versions may look like this:

```text
ExampleTheme/
├── index.theme
├── gtk-3.0/
│   ├── gtk.css
│   └── assets/
├── gtk-4.0/
│   ├── gtk.css
│   └── assets/
└── gnome-shell/
    └── gnome-shell.css
```

Each directory serves a different purpose:

* `gtk-3.0/` contains GTK 3 styling resources.
* `gtk-4.0/` contains GTK 4 styling resources.
* `gnome-shell/` may contain GNOME Shell styling resources.
* `index.theme` provides theme metadata.

Not every theme contains all these directories.

### 🖆 GTK CSS

GTK themes use CSS-like syntax to style application widgets.

Example:

```css
button {
    border-radius: 8px;
    padding: 8px 12px;
}

entry {
    border-radius: 6px;
}
```

Although GTK CSS resembles web CSS, it is not a complete implementation of browser CSS.

GTK supports its own selectors, properties, rendering behavior, and widget-specific styling rules.

### 🖆 GTK 3 CSS Compatibility

GTK 3 themes may use selectors and styling rules specific to GTK 3 widgets.

Example:

```css
headerbar {
    background-color: #303030;
    color: #ffffff;
}

button {
    border-radius: 6px;
}
```

A GTK 3 stylesheet should not be assumed to work correctly when copied directly into a GTK 4 theme directory.

### 🖆 GTK 4 CSS Compatibility

GTK 4 uses updated widget implementations and styling behavior.

A GTK 4 stylesheet must target GTK 4 widgets and supported CSS properties.

Example:

```css
button {
    border-radius: 10px;
    padding: 8px 14px;
}
```

The example illustrates basic styling only. A complete theme requires appropriate selectors, colors, assets, and state definitions.

# 🗁 Understanding Libadwaita

### 🖆 What Is Libadwaita?

Libadwaita is a GNOME library built on GTK 4.

It provides reusable application interface components and design conventions for modern GNOME applications.

It includes:

* Adaptive application layouts.
* GNOME-style widgets.
* Consistent spacing and typography.
* Light and dark appearance support.
* Standardized interface components.
* GNOME design-system integration.

Many modern GNOME applications use Libadwaita instead of implementing their own complete interface styling.

### 🖆 Why Libadwaita Applications Ignore Custom GTK Themes

A traditional GTK theme may work with GTK 3 applications but have little or no effect on modern Libadwaita applications.

This is intentional design behavior.

Libadwaita applications use their own supported styling and appearance conventions. They are not designed to support arbitrary third-party GTK theme overrides as a general customization mechanism.

Consequently, the following situation is possible:

* A GTK 3 application uses a custom theme.
* A GTK 4 application uses a different appearance.
* A Libadwaita application follows the GNOME light or dark preference.

This does not necessarily indicate a broken theme.

### 🖆 Libadwaita Appearance Preferences

GNOME exposes a system color-scheme preference.

Inspect the current preference:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Possible values include:

```text
'default'
'prefer-dark'
'prefer-light'
```

Request dark appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Request light appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

Restore the default preference:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

Applications must support this preference to respond to it.

### 🖆 GTK Theme vs Libadwaita Styling

| Area | Traditional GTK Theme | Libadwaita |
|---|---|---|
| Main styling target | GTK application widgets | GNOME application components |
| GTK version | GTK 3 and GTK 4, depending on theme | GTK 4 |
| Custom theme support | Depends on toolkit and theme | Not arbitrary third-party theme overrides |
| Light and dark appearance | Theme-dependent | Supported appearance preferences |
| Visual consistency | Depends on theme implementation | Follows GNOME design conventions |
| Customization approach | Theme resources and GTK settings | Supported application and system preferences |

# 🗁 Identifying GTK Versions Used by Applications

### 🖆 Check Installed GTK Libraries

List installed GTK packages:

```bash
dpkg -l | grep -E 'libgtk-3|libgtk-4'
```

Check installed GTK 3 library files:

```bash
ldconfig -p | grep libgtk-3
```

Check installed GTK 4 library files:

```bash
ldconfig -p | grep libgtk-4
```

These commands show installed libraries, not necessarily which toolkit a particular application is using.

### 🖆 Inspect a Running Application

Find the process ID:

```bash
pgrep -a APPLICATION_NAME
```

Replace `APPLICATION_NAME` with the process name.

Inspect loaded GTK libraries:

```bash
grep -E 'libgtk-3|libgtk-4|libadwaita' /proc/PROCESS_ID/maps
```

Replace `PROCESS_ID` with the actual process ID.

This method can help identify whether a running application has loaded GTK 3, GTK 4, or Libadwaita libraries.

Some applications use multiple processes, so inspect the relevant process.

### 🖆 Inspect Package Dependencies

For an APT package:

```bash
apt-cache depends PACKAGE_NAME
```

For an installed package:

```bash
dpkg -s PACKAGE_NAME
```

Dependency information can provide clues about the toolkit used by an application.

However, dependencies alone do not always establish the application's actual runtime interface implementation.

### 🖆 Inspect GTK Runtime Information

If GTK development utilities are installed, inspect the available GTK version information through the corresponding package and development tools.

For GTK 3 development packages:

```bash
pkg-config --modversion gtk+-3.0
```

For GTK 4 development packages:

```bash
pkg-config --modversion gtk4
```

Install the development packages when these commands are unavailable:

```bash
sudo apt install libgtk-3-dev libgtk-4-dev pkg-config
```

These commands report the installed development library versions, not the toolkit version used by every running application.

# 🗁 Installing Themes with GTK 3 and GTK 4 Support

### 🖆 Find a Compatible Theme

Before installing a theme, inspect its documentation and verify:

* Supported GTK versions.
* Supported GNOME versions.
* Whether GTK 3 resources are included.
* Whether GTK 4 resources are included.
* Whether Libadwaita applications are supported.
* Required dependencies.
* Installation instructions.

A theme advertised as GTK 3 and GTK 4 compatible may still have limitations with specific applications.

### 🖆 Install a Theme for the Current User

Create the user theme directory:

```bash
mkdir -p ~/.local/share/themes
```

Extract the theme into that directory:

```bash
unzip ExampleTheme.zip -d ~/.local/share/themes/
```

Inspect the extracted structure:

```bash
find ~/.local/share/themes/ExampleTheme -maxdepth 2 -type d
```

Confirm that the theme contains the appropriate resources.

### 🖆 Install a Theme System-Wide

System-wide themes are commonly stored in:

```text
/usr/share/themes/
```

For a manually installed theme:

```bash
sudo mkdir -p /usr/share/themes
```

Copy the theme directory:

```bash
sudo cp -r ExampleTheme /usr/share/themes/
```

Use system-wide installation only when the theme is intended to be available to multiple users.

### 🖆 Apply the GTK Theme

Set the theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'ExampleTheme'
```

Verify:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

The setting selects the theme name, but applications still need compatible theme resources for their toolkit version.

# 🗁 Troubleshooting GTK 3 and GTK 4 Compatibility

### 🖆 Problem: GTK 3 Applications Use the Custom Theme but GTK 4 Applications Do Not

**Possible cause:**

The theme contains GTK 3 resources but lacks compatible GTK 4 resources.

**Inspect the theme:**

```bash
find ~/.local/share/themes/ExampleTheme -maxdepth 2 -type d
```

Look for:

```text
gtk-3.0/
gtk-4.0/
```

**Resolution:**

* Install a theme with GTK 4 support.
* Verify the theme's compatibility documentation.
* Avoid copying GTK 3 stylesheets directly into GTK 4 directories.
* Restart the affected application.

### 🖆 Problem: GTK 4 Applications Use the Theme but GNOME Applications Do Not

**Possible cause:**

The affected applications use Libadwaita and follow its supported appearance behavior.

**Resolution:**

Inspect the system appearance preference:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Set a supported light or dark preference:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

For arbitrary custom styling, use application-supported customization options rather than assuming that a GTK theme will override Libadwaita.

### 🖆 Problem: Theme Controls Look Incorrect

**Possible causes:**

* Unsupported GTK CSS selectors.
* Missing theme assets.
* Incompatible widget styling.
* Theme designed for a different GTK version.
* Incomplete theme installation.

**Resolution:**

* Verify the GTK version.
* Inspect the relevant theme directory.
* Check the theme's release notes.
* Reinstall a compatible version.
* Test with the default theme to isolate the issue.

### 🖆 Problem: GTK 4 Theme Is Not Recognized

**Possible causes:**

* Incorrect installation location.
* Missing GTK 4 stylesheet.
* Incorrect directory structure.
* Incorrect theme name.
* Unsupported theme implementation.

**Inspect the directory:**

```bash
find ~/.local/share/themes/ExampleTheme -maxdepth 2 -type f
```

Verify that the GTK 4 resources are present.

Also inspect the theme metadata:

```bash
cat ~/.local/share/themes/ExampleTheme/index.theme
```

### 🖆 Problem: Different Applications Have Different Appearance

This can be normal when applications use different interface technologies.

For example:

| Application Type | Possible Appearance Behavior |
|---|---|
| GTK 3 application | Uses GTK 3 theme |
| Traditional GTK 4 application | Uses compatible GTK 4 styling |
| Libadwaita application | Follows supported GNOME appearance preferences |
| Qt application | Uses Qt style and configuration |
| Electron application | Uses application-specific web-based styling |

Do not assume every application must use the same theme engine.

# 🗁 Inspecting GTK Theme Diagnostics

### 🖆 Run an Application with GTK Debugging

GTK provides diagnostic facilities that can help investigate application behavior.

For GTK 3, inspect available debugging options:

```bash
GTK_DEBUG=help application-name
```

For GTK 4:

```bash
GTK_DEBUG=help application-name
```

The available debugging options depend on the GTK version and build.

### 🖆 Inspect Application Logs

View recent user-session messages:

```bash
journalctl --user -b
```

Search for GTK-related messages:

```bash
journalctl --user -b | grep -iE 'gtk|theme|css|adwaita'
```

For GNOME Shell messages:

```bash
journalctl -b | grep -i gnome-shell
```

Look for stylesheet parsing errors, missing resources, and application warnings.

### 🖆 Compare Against the Default Theme

Temporarily restore the default GTK theme preference:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

Restart the affected application.

If the application works correctly with the default appearance, investigate the custom theme's compatibility.

# 🗁 GTK Theme Development Considerations

### 🖆 Maintain Separate GTK Version Resources

A theme supporting both GTK versions should maintain separate stylesheets:

```text
ExampleTheme/
├── index.theme
├── gtk-3.0/
│   └── gtk.css
└── gtk-4.0/
    └── gtk.css
```

Do not assume that a single stylesheet can be used unchanged by both versions.

### 🖆 Validate CSS Against the Target GTK Version

When developing a theme:

* Use selectors supported by the target GTK version.
* Test common widgets.
* Test focused, hovered, active, and disabled states.
* Verify contrast and readability.
* Check scrollbars, menus, dialogs, and header bars.
* Validate asset references.
* Test with real applications.

### 🖆 Avoid Unsupported Libadwaita Overrides

Libadwaita applications are not intended to be arbitrarily restyled through traditional third-party GTK themes.

Avoid building a theme workflow that depends on unsupported overrides.

For applications that expose supported appearance options, use those options instead.

### 🖆 Test Across Multiple Applications

A theme that looks correct in one application may fail in another because applications can use different widgets and styling patterns.

A useful compatibility test includes:

* A GTK 3 application.
* A GTK 4 application.
* A Libadwaita application.
* A file manager.
* A settings application.
* An application with complex menus and dialogs.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Installed GTK Versions

Run:

```bash
dpkg -l | grep -E 'libgtk-3|libgtk-4'
```

Record the installed GTK 3 and GTK 4 package versions.

### 🖆 Exercise: Inspect a Theme Directory

Choose an installed theme:

```bash
find /usr/share/themes/Yaru -maxdepth 2 -type d
```

Identify whether it contains GTK 3 and GTK 4 resources.

### 🖆 Exercise: Inspect GTK Runtime Libraries

Open a GTK application and find its process ID:

```bash
pgrep -a nautilus
```

Inspect the relevant process:

```bash
grep -E 'libgtk-3|libgtk-4|libadwaita' /proc/PROCESS_ID/maps
```

Replace `PROCESS_ID` with the actual process ID.

### 🖆 Exercise: Inspect the GNOME Color Scheme

Run:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

Switch to dark appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

Observe the applications that respond to the preference.

Restore the default:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

### 🖆 Exercise: Compare GTK 3 and GTK 4 Applications

Choose two applications that use different GTK versions.

Compare:

* Window decorations.
* Buttons.
* Menus.
* Header bars.
* Dialogs.
* Light and dark appearance.

Record which styling differences are caused by toolkit versions and which are caused by application-specific design.

### 🖆 Exercise: Diagnose a Theme Compatibility Problem

Use this workflow:

1. Identify the affected application.
2. Determine its toolkit version.
3. Inspect the installed theme structure.
4. Check whether the theme supports that toolkit.
5. Check whether the application uses Libadwaita.
6. Compare its appearance with the default theme.
7. Review application logs.
8. Document the cause and resolution.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is GTK?
2. What is the main difference between GTK 3 and GTK 4 theme resources?
3. Where are GTK 3 theme stylesheets commonly stored?
4. Where are GTK 4 theme stylesheets commonly stored?
5. Why can a GTK 3 theme fail to style a GTK 4 application?
6. What is Libadwaita?
7. Why might a Libadwaita application ignore a custom GTK theme?
8. Which GNOME setting controls the preferred light or dark appearance?
9. How can you inspect the GTK libraries loaded by a running process?
10. Does installing GTK 4 automatically make every application use GTK 4?
11. Why should GTK 3 and GTK 4 stylesheets be maintained separately?
12. What should you inspect when a theme is not recognized?
13. Why can different applications have different appearances on the same desktop?
14. How can you compare a custom theme with the default theme?
15. Why should theme developers test multiple applications?

### 🖆 Answers

1. GTK is a cross-platform toolkit for building graphical user interfaces.
2. GTK 3 uses resources under `gtk-3.0/`, while GTK 4 uses resources under `gtk-4.0/`.
3. Inside the theme's `gtk-3.0/` directory.
4. Inside the theme's `gtk-4.0/` directory.
5. The versions have different styling behavior, widget implementations, and compatibility requirements.
6. Libadwaita is a GNOME library built on GTK 4 that provides application interface components and design conventions.
7. Libadwaita follows supported GNOME appearance behavior and is not designed for arbitrary third-party GTK theme overrides.
8. `org.gnome.desktop.interface color-scheme`.
9. Inspect `/proc/PROCESS_ID/maps` and search for GTK libraries.
10. No. Applications must be built to use GTK 4.
11. Their CSS implementations and widget styling requirements differ.
12. Installation location, directory structure, metadata, permissions, and required stylesheet files.
13. Applications may use different toolkits, widget libraries, and styling systems.
14. Reset the GTK theme preference and restart the affected application.
15. Different applications exercise different widgets, states, and styling features.

# 🗁 Key Takeaways

* GTK 3 and GTK 4 are separate major versions with different theme compatibility requirements.
* GTK 3 themes commonly use `gtk-3.0/`, while GTK 4 themes use `gtk-4.0/`.
* Both versions use CSS-based styling, but their implementations are not fully interchangeable.
* Libadwaita provides modern GNOME application components and appearance conventions.
* Libadwaita applications generally do not support arbitrary third-party GTK theme overrides.
* GNOME's `color-scheme` preference provides a supported way to request light or dark appearance.
* Inspecting loaded libraries can help identify the toolkit used by a running application.
* Different applications may legitimately have different appearances because they use different UI technologies.
* Theme developers should test GTK 3, GTK 4, and Libadwaita applications separately.
* Compatibility should be verified rather than inferred from a theme's name or installation directory.

# 🗁 Further Reading

* [GTK 3 Documentation](https://docs.gtk.org/gtk3/)
* [GTK 4 Documentation](https://docs.gtk.org/gtk4/)
* [GTK CSS Overview](https://docs.gtk.org/gtk4/css-overview.html)
* [Libadwaita Documentation](https://gnome.pages.gitlab.gnome.org/libadwaita/)
* [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
