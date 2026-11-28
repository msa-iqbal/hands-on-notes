# Theme Compatibility in Ubuntu

Customizing Ubuntu's appearance involves several independent technologies, including GTK 3, GTK 4, Libadwaita, GNOME Shell, icon themes, cursor themes, and desktop extensions.

A theme that works perfectly with one application may not affect another. Understanding these differences helps you choose compatible themes and avoid inconsistent desktop appearances.

# 🗁 Understanding Theme Compatibility

Ubuntu's GNOME desktop uses multiple visual components. Each component may use a different theming mechanism.

| Component | What it controls | Compatibility considerations |
|---|---|---|
| GTK 3 | Older GTK applications | Supports traditional GTK themes |
| GTK 4 | Modern GTK applications | Requires GTK 4-compatible theme resources |
| Libadwaita | Many modern GNOME applications | Uses its own design system and generally does not support arbitrary third-party GTK themes |
| GNOME Shell | Top bar, Activities overview, system interface | Requires a compatible GNOME Shell theme |
| Icon theme | Application and file icons | Applications may use bundled or symbolic icons |
| Cursor theme | Mouse pointer appearance | Depends on desktop and toolkit support |
| Qt | Applications built with Qt | Uses separate theming mechanisms |

# 🗁 GTK 3 Theme Compatibility

GTK 3 themes customize the appearance of applications built with GTK 3.

They can change elements such as:

* Window backgrounds.
* Buttons and input fields.
* Menus and dropdowns.
* Scrollbars.
* Header bars.
* Application controls.

GTK 3 themes are commonly installed in:

```text
~/.themes/
```

or:

```text
~/.local/share/themes/
```

System-wide themes may be installed in:

```text
/usr/share/themes/
```

A typical GTK 3 theme contains a `gtk-3.0` directory:

```text
Example-Theme/
├── gtk-3.0/
│   ├── gtk.css
│   └── assets/
├── gtk-4.0/
└── index.theme
```

A theme containing only GTK 3 resources cannot automatically style GTK 4 applications.

# 🗁 GTK 4 Theme Compatibility

GTK 4 uses a newer rendering and styling architecture than GTK 3.

GTK 4 themes commonly provide resources in a `gtk-4.0` directory:

```text
Example-Theme/
├── gtk-3.0/
│   └── gtk.css
├── gtk-4.0/
│   ├── gtk.css
│   └── assets/
└── index.theme
```

A theme may support both GTK 3 and GTK 4, but this does not guarantee that every application will use it.

Some GTK 4 applications use Libadwaita, which follows GNOME's own visual design system.

# 🗁 Understanding Libadwaita Compatibility

Libadwaita is a GNOME library that provides a consistent interface and design system for modern GNOME applications.

It builds on GTK 4 and provides components such as:

* Adaptive application layouts.
* Header bars.
* Preferences pages.
* Dialogs.
* Navigation views.
* Consistent light and dark appearance.

Many Libadwaita applications do not follow traditional third-party GTK theme selection.

For example:

* Changing the GTK 3 theme does not change Libadwaita applications.
* Installing a GTK 4 theme does not guarantee that Libadwaita applications will use it.
* GNOME applications may retain their standard appearance even when other applications use a custom theme.

Some applications provide their own supported appearance options. Prefer those options rather than relying on unsupported overrides.

# 🗁 GNOME Shell Theme Compatibility

GNOME Shell themes control the desktop shell rather than ordinary application interfaces.

They can customize:

* Top bar.
* Activities overview.
* Application grid.
* System menus.
* Notifications.
* Shell panels and interface elements.

GNOME Shell themes are commonly installed under:

```text
~/.themes/
```

A theme may contain a `gnome-shell` directory:

```text
Example-Theme/
├── gnome-shell/
│   ├── gnome-shell.css
│   └── assets/
└── index.theme
```

GNOME Shell themes must be compatible with the installed GNOME Shell version.

A theme designed for an older GNOME release may contain outdated CSS selectors or interface assumptions.

# 🗁 Icon Theme Compatibility

Icon themes provide visual icons for applications, files, folders, and system actions.

They commonly use the Freedesktop Icon Theme specification.

Typical installation locations include:

```text
~/.local/share/icons/
```

and:

```text
/usr/share/icons/
```

A typical icon theme structure looks like this:

```text
Example-Icons/
├── index.theme
├── scalable/
│   ├── apps/
│   ├── mimetypes/
│   └── places/
└── 48x48/
    ├── apps/
    ├── mimetypes/
    └── places/
```

An icon theme may not contain every icon required by every application.

When an icon is missing, the desktop may use an icon inherited from another theme or fall back to a generic icon.

# 🗁 Cursor Theme Compatibility

Cursor themes customize the mouse pointer.

They are generally stored in:

```text
~/.local/share/icons/
```

or:

```text
/usr/share/icons/
```

Cursor themes commonly contain a `cursors` directory and an `index.theme` file.

A cursor theme may work in one application but appear differently in another because of toolkit behavior, display-server integration, or application-specific settings.

# 🗁 Qt Application Compatibility

Qt applications use a separate widget and styling system.

Installing a GTK theme does not automatically change the appearance of Qt applications.

Qt applications may use:

* Qt widget styles.
* Qt platform themes.
* KDE configuration.
* Application-specific appearance settings.

If your desktop contains both GTK and Qt applications, you may need separate configuration for each toolkit.

# 🗁 Check Your GTK and GNOME Versions

Before installing a theme, identify your desktop and toolkit versions.

Check the Ubuntu version:

```bash
lsb_release -a
```

Check the GNOME Shell version:

```bash
gnome-shell --version
```

Check the GTK 3 version:

```bash
pkg-config --modversion gtk+-3.0
```

Check the GTK 4 version:

```bash
pkg-config --modversion gtk4
```

Check the installed Libadwaita version, if its development metadata is available:

```bash
pkg-config --modversion libadwaita-1
```

Check your desktop session:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check whether the session uses Wayland or X11:

```bash
echo "$XDG_SESSION_TYPE"
```

These commands help establish which technologies are available on your system.

# 🗁 Check Theme Directory Structure

Before applying a theme, inspect its extracted directory.

For example:

```bash
find ~/.local/share/themes -maxdepth 3 -type f
```

Check whether a specific theme provides GTK 3 and GTK 4 resources:

```bash
ls ~/.local/share/themes/Example-Theme/
```

Look for directories such as:

```text
gtk-3.0/
gtk-4.0/
gnome-shell/
```

A missing directory usually means that the theme does not provide resources for that component.

The exact directory structure depends on the theme developer.

# 🗁 Common Theme Compatibility Problems

| Problem | Possible reason | Recommended approach |
|---|---|---|
| GTK 3 applications change, but GTK 4 applications do not | Theme only supports GTK 3 | Install a theme with GTK 4 resources |
| Libadwaita applications retain their default appearance | Libadwaita uses its own design system | Use application-supported appearance settings |
| GNOME Shell theme does not appear | User Themes extension is missing or disabled | Install and enable the extension |
| Shell theme looks broken | Theme is incompatible with the GNOME version | Install a compatible release |
| Some icons remain unchanged | Icon theme does not provide those icons | Use a more complete icon theme |
| Cursor does not change everywhere | Cursor configuration differs between applications or sessions | Check desktop and toolkit settings |
| Qt applications look different | Qt uses a separate styling system | Configure the Qt theme independently |

# 🗁 Best Practices for Theme Compatibility

Follow these practices when customizing Ubuntu:

1. Check the theme's supported GTK and GNOME versions before installation.
2. Prefer actively maintained themes.
3. Read the theme developer's installation instructions.
4. Use separate themes when GTK 3, GTK 4, and GNOME Shell require different resources.
5. Do not assume that every GTK 4 application supports third-party themes.
6. Configure Qt applications separately when necessary.
7. Keep a copy of the original theme settings so you can restore them.
8. Test themes with several applications rather than relying on one application.

# 🗁 Practical Compatibility Checklist

Use this checklist before applying a custom desktop appearance:

* [ ] Identify the installed GNOME Shell version.
* [ ] Identify whether the target applications use GTK 3 or GTK 4.
* [ ] Check whether GTK 4 applications use Libadwaita.
* [ ] Confirm that the theme includes the required toolkit resources.
* [ ] Check GNOME Shell theme compatibility.
* [ ] Verify icon and cursor theme directory structures.
* [ ] Configure Qt applications separately if needed.
* [ ] Test the theme with multiple applications.
* [ ] Keep the default Ubuntu appearance available for recovery.

# 🗁 Knowledge Check

1. Why does a GTK 3 theme not automatically affect GTK 4 applications?
2. What is the difference between GTK 4 and Libadwaita?
3. Which component controls the GNOME top bar and Activities overview?
4. Why might some application icons remain unchanged after installing an icon theme?
5. Why do Qt applications require separate theme configuration?
6. Which command displays the installed GNOME Shell version?

# 🗁 Key Takeaways

* GTK 3, GTK 4, and Libadwaita have different theming behavior.
* GNOME Shell themes customize the desktop interface rather than ordinary application widgets.
* Icon and cursor themes follow separate installation and configuration mechanisms.
* Qt applications generally require independent styling configuration.
* Theme compatibility depends on the toolkit, desktop version, and implementation of each application.
* A consistent desktop appearance requires understanding the different visual components rather than installing a single theme.

# 🗁 Further Reading

* [GTK Documentation](https://docs.gtk.org/)
* [GTK 4 Documentation](https://docs.gtk.org/gtk4/)
* [Libadwaita Documentation](https://gnome.pages.gitlab.gnome.org/libadwaita/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [Freedesktop Icon Theme Specification](https://specifications.freedesktop.org/icon-theme/latest/)
