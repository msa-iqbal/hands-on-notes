# GTK Themes

GTK themes control the visual appearance of GTK-based applications in Linux desktop environments. They define elements such as window backgrounds, buttons, menus, dialogs, input fields, borders, and other interface components.

On GNOME and Ubuntu, GTK themes are commonly used to customize the desktop's application appearance.

# 🗁 What a GTK Theme Changes

A GTK theme can customize:

* Application window backgrounds and foregrounds.
* Buttons, switches, checkboxes, and radio buttons.
* Menus, dropdowns, and context menus.
* Text fields, search boxes, and scrollbars.
* Window borders and other application decorations.
* Visual styling for GTK applications.

A GTK theme does not necessarily change the GNOME Shell interface, icons, cursors, or wallpapers. Those are generally managed separately.

# 🗁 GTK Theme Locations

GTK themes can be installed for an individual user or system-wide.

| Location | Purpose |
| --- | --- |
| `~/.themes/` | User-specific themes; supported by many theme installers and tools |
| `~/.local/share/themes/` | User-specific themes using the XDG data directory |
| `/usr/share/themes/` | Themes available system-wide |

For user-specific installations, no administrator privileges are normally required.

# 🗁 Popular GTK Themes

The following themes provide different visual styles for GNOME and other GTK-based desktop environments.

### 🖆 Colloid GTK Theme 🔥

Modern, stylish, and customizable — a strong choice for a contemporary Linux desktop.

**Features:**

* Modern and clean interface.
* Rounded visual elements.
* Multiple color variants.
* Light and dark theme variants.
* Designed for GTK-based desktop applications.

**Installation:**

```bash
sudo apt install -y git

git clone https://github.com/vinceliuice/Colloid-gtk-theme.git

cd Colloid-gtk-theme

./install.sh

cd ..

rm -rf Colloid-gtk-theme
```

**Source:** <https://github.com/vinceliuice/Colloid-gtk-theme>

### 🖆 WhiteSur GTK Theme 🔥

A macOS-inspired GTK theme with a polished appearance.

**Features:**

* macOS-inspired window styling.
* Rounded interface elements.
* Light and dark variants.
* Multiple customization options.
* Designed to provide a consistent visual experience.

**Installation:**

```bash
git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git

cd WhiteSur-gtk-theme

./install.sh

cd ..

rm -rf WhiteSur-gtk-theme
```

**Source:** <https://github.com/vinceliuice/WhiteSur-gtk-theme>

### 🖆 Orchis GTK Theme

A rounded, Material-inspired GTK theme with a modern visual style.

**Features:**

* Material-inspired design.
* Rounded interface elements.
* Multiple color variants.
* Light and dark variants.
* Clean application styling.

**Installation:**

```bash
git clone https://github.com/vinceliuice/Orchis-theme.git

cd Orchis-theme

./install.sh

cd ..

rm -rf Orchis-theme
```

**Source:** <https://github.com/vinceliuice/Orchis-theme>

#### 🗎 Orchis GTK theme: Green version

**Orchis Green** is the green-accent variant of Orchis, a Material Design–inspired theme for GNOME and other GTK-based desktops. The installer can create it alongside dark or light styles and standard or compact sizing.

```bash
sudo apt update && sudo apt install -y git sassc libglib2.0-dev-bin gnome-tweaks && git clone https://github.com/vinceliuice/Orchis-theme.git && cd Orchis-theme && ./install.sh -c dark -t green
```

### 🖆 Adwaita (Default GNOME Theme)

Adwaita is the default GTK theme used by GNOME. It is normally preinstalled and provides the standard GNOME application appearance.

**Restore the default GTK theme:**

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita'
```

**Restore the default color scheme:**

```bash
gsettings set org.gnome.desktop.interface color-scheme 'default'
```

These settings restore the default GTK theme and color-scheme preference. Other appearance settings, such as icons, cursors, and GNOME Shell styling, may need to be restored separately.

# 🗁 Applying a GTK Theme

On GNOME, GTK theme selection can be managed through GNOME Tweaks when the relevant theme and extension support are available.

You can also inspect and change the GTK theme using `gsettings`.

**Check the current GTK theme:**

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

**Set a GTK theme:**

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Colloid-Dark'
```

Replace `Colloid-Dark` with the exact installed theme directory name.

**Check the color scheme:**

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

**Set dark mode preference:**

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

**Set light mode preference:**

```bash
gsettings set org.gnome.desktop.interface color-scheme 'prefer-light'
```

The available theme names depend on the installed theme directories. The color-scheme preference is separate from the GTK theme name.

# 🗁 Verify Installed GTK Themes

List themes installed for the current user:

```bash
ls ~/.themes/
```

```bash
ls ~/.local/share/themes/
```

List system-wide themes:

```bash
ls /usr/share/themes/
```

Check the currently selected GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

# 🗁 GTK Theme Troubleshooting

**Theme does not appear in GNOME Tweaks**

Check whether the theme was installed in a supported theme directory:

```bash
ls ~/.themes/
ls ~/.local/share/themes/
ls /usr/share/themes/
```

**Theme does not affect an application**

Some applications use different interface technologies or GTK versions. A GTK theme may not affect applications built with Qt, Electron, or other toolkits.

**Theme looks inconsistent**

A theme may provide separate GTK 3 and GTK 4 styling. Its appearance can also depend on the application toolkit version and the theme's compatibility with the installed GNOME release.

**Theme name is incorrect**

Use the exact directory name of the installed theme:

```bash
find ~/.themes ~/.local/share/themes /usr/share/themes \
  -maxdepth 1 -type d 2>/dev/null
```

# 🗁 Best Practices

* Install themes from their official project repositories.
* Prefer user-specific installation when system-wide availability is unnecessary.
* Check whether a theme supports the GTK versions used by your applications.
* Keep GTK themes, GNOME Shell themes, icon themes, and cursor themes conceptually separate.
* Use Adwaita when troubleshooting theme-related application appearance.
* Keep the exact installed theme directory name when configuring it with `gsettings`.
