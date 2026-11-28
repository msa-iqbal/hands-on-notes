# Cursor Themes

Cursor themes control the appearance of the mouse pointer in a Linux desktop environment. They determine how the pointer looks when selecting text, resizing windows, clicking buttons, waiting for an operation, or interacting with desktop applications.

On Ubuntu and GNOME, cursor themes can be customized independently of GTK themes, GNOME Shell themes, and icon themes.

# 🗁 What a Cursor Theme Changes

A cursor theme can customize:

* Default mouse pointer.
* Text selection pointer.
* Link and hand pointers.
* Busy and loading indicators.
* Window resizing pointers.
* Drag-and-drop pointers.
* Crosshair and precision pointers.
* Other application interaction cursors.

Cursor themes improve desktop appearance and can also make pointers easier to recognize.

# 🗁 Cursor Theme Architecture

Linux cursor themes commonly follow the freedesktop.org cursor theme specification.

A typical cursor theme contains a directory structure similar to:

```text
MyCursorTheme/
├── index.theme
└── cursors/
    ├── left_ptr
    ├── hand
    ├── text
    ├── watch
    ├── crosshair
    ├── move
    └── ...
```

The `index.theme` file describes the theme and its inheritance relationship.

The `cursors/` directory contains the actual cursor image files, commonly stored in Xcursor format.

# 🗁 Cursor Theme Locations

Cursor themes can be installed for an individual user or system-wide.

| Location | Purpose |
|---|---|
| `~/.icons/` | Traditional user-specific cursor themes |
| `~/.local/share/icons/` | Standard user-specific icon and cursor themes |
| `/usr/share/icons/` | System-wide cursor and icon themes |

Cursor themes are commonly distributed alongside icon themes, but they are separate customization resources.

Create the user-specific directory:

```bash
mkdir -p ~/.local/share/icons
```

# 🗁 Popular Linux Cursor Themes

Several cursor themes provide different visual styles for Ubuntu and other Linux desktop environments.

### 🖆 Bibata Cursor Theme

Bibata is a modern cursor theme with a clean and distinctive appearance.

**Features:**

* Modern cursor design.
* Multiple cursor variants.
* Light and dark options.
* Different cursor sizes.
* Designed for several Linux desktop environments.

**Installation:**

```bash
sudo apt install -y git

git clone https://github.com/ful1e5/Bibata_Cursor.git

cd Bibata_Cursor

./install.sh

cd ..

rm -rf Bibata_Cursor
```

Follow the repository instructions if the installation script requires additional arguments or dependencies.

**Project:** <https://github.com/ful1e5/Bibata_Cursor>

### 🖆 WhiteSur Cursor Theme

WhiteSur Cursor complements the macOS-inspired WhiteSur desktop appearance.

**Features:**

* macOS-inspired cursor styling.
* Consistent visual design.
* Designed to complement WhiteSur themes.
* Suitable for coordinated desktop customization.

**Installation:**

```bash
git clone https://github.com/vinceliuice/WhiteSur-cursors.git

cd WhiteSur-cursors

./install.sh

cd ..

rm -rf WhiteSur-cursors
```

**Project:** <https://github.com/vinceliuice/WhiteSur-cursors>

### 🖆 Breeze Cursor Theme

Breeze is the default cursor theme associated with KDE Plasma. It can also be used in other Linux desktop environments.

**Features:**

* Clean and minimal design.
* Consistent pointer appearance.
* Available in different variants.
* Integration with KDE Plasma.

**Installation on Ubuntu:**

```bash
sudo apt update
sudo apt install -y breeze-cursor-theme
```

Package availability may vary by Ubuntu release.

### 🖆 Adwaita Cursor Theme

Adwaita is the standard GNOME cursor theme and is normally available with GNOME installations.

To select it:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

# 🗁 Install a Cursor Theme Manually

Cursor themes distributed as archives can be installed manually.

Create the user-specific icon directory:

```bash
mkdir -p ~/.local/share/icons
```

Extract a ZIP archive:

```bash
unzip MyCursorTheme.zip -d ~/.local/share/icons/
```

Extract a compressed TAR archive:

```bash
tar -xf MyCursorTheme.tar.xz -C ~/.local/share/icons/
```

Verify the installation:

```bash
ls ~/.local/share/icons/
```

Check the theme structure:

```bash
find ~/.local/share/icons/MyCursorTheme -maxdepth 2 -type f
```

A valid cursor theme should generally contain:

```text
MyCursorTheme/
├── index.theme
└── cursors/
```

Some themes include additional files and directories.

# 🗁 Apply a Cursor Theme

GNOME stores the cursor theme setting in the `org.gnome.desktop.interface` schema.

**Check the current cursor theme:**

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

**Apply Bibata:**

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Bibata-Modern-Ice'
```

**Apply WhiteSur:**

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'WhiteSur-cursors'
```

**Apply Breeze:**

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Breeze'
```

**Restore Adwaita:**

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

Use the exact installed theme directory name. Theme names can differ from repository names and package names.

# 🗁 Change Cursor Size

GNOME also provides a setting for cursor size.

Check the current size:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

Set a larger cursor:

```bash
gsettings set org.gnome.desktop.interface cursor-size 32
```

Restore the default size:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

The supported cursor sizes depend on the desktop environment and display configuration.

# 🗁 Change Cursor Themes Using GNOME Tweaks

GNOME Tweaks provides a graphical interface for changing cursor themes.

Install GNOME Tweaks:

```bash
sudo apt install -y gnome-tweaks
```

Then:

1. Open GNOME Tweaks.
2. Select the **Appearance** section.
3. Find the **Cursor** option.
4. Select the installed cursor theme.
5. Move the pointer to different desktop areas to inspect its appearance.

# 🗁 Inspect Installed Cursor Themes

List user-specific themes:

```bash
ls ~/.local/share/icons/
```

List traditional user-specific themes:

```bash
ls ~/.icons/
```

List system-wide themes:

```bash
ls /usr/share/icons/
```

Find cursor theme metadata:

```bash
find ~/.local/share/icons /usr/share/icons \
  -maxdepth 3 -name index.theme 2>/dev/null
```

Inspect the cursor directory:

```bash
ls ~/.local/share/icons/MyCursorTheme/cursors/
```

Check the current theme and size:

```bash
gsettings get org.gnome.desktop.interface cursor-theme

gsettings get org.gnome.desktop.interface cursor-size
```

# 🗁 Cursor Theme Inheritance

Cursor themes can inherit missing cursor shapes from other themes.

A simplified `index.theme` example:

```ini
[Icon Theme]
Name=MyCursorTheme
Comment=Custom cursor theme
Inherits=Adwaita
```

If a cursor shape is missing from the selected theme, the desktop environment can look for it in the inherited theme.

This helps cursor themes avoid duplicating every possible cursor image.

# 🗁 X11 and Wayland Cursor Behavior

Cursor appearance can depend on the display protocol and application toolkit.

**X11:**

* Applications commonly obtain cursor information through X11 cursor mechanisms.
* Cursor theme changes are generally applied through desktop environment settings.
* Some applications may require restarting before changes appear.

**Wayland:**

* The compositor manages pointer rendering.
* GTK and other toolkits may obtain cursor settings through desktop environment configuration.
* Applications using different toolkits may not always display cursor changes consistently.

Check the current session type:

```bash
echo "$XDG_SESSION_TYPE"
```

Possible output:

```text
wayland
```

or:

```text
x11
```

# 🗁 Troubleshooting Cursor Themes

**Cursor theme does not appear in GNOME Tweaks**

Check whether the theme is installed in a recognized directory:

```bash
find ~/.local/share/icons ~/.icons /usr/share/icons \
  -maxdepth 3 -name index.theme 2>/dev/null
```

**Cursor theme does not change**

Check the selected theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Verify that the selected name matches the installed directory name.

**Some cursor shapes are missing**

Check whether the theme contains the required cursor files and whether its `index.theme` file specifies an inheritance theme.

**Cursor changes are not visible in an application**

Some applications cache cursor information or use different toolkit implementations. Restart the affected application or log out and back in.

**Cursor size does not change**

Check whether the desktop environment and application toolkit support the selected cursor size. Some applications may use their own pointer rendering behavior.

# 🗁 Restore Default Cursor Settings

Restore the default cursor theme:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

Reset the cursor size:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

Verify the settings:

```bash
gsettings get org.gnome.desktop.interface cursor-theme

gsettings get org.gnome.desktop.interface cursor-size
```

These commands restore the default GNOME cursor configuration without deleting installed themes.

# 🗁 Icon Themes vs Cursor Themes

| Feature | Icon Theme | Cursor Theme |
|---|---|---|
| Application icons | Yes | No |
| Folder icons | Yes | No |
| File type icons | Yes | No |
| Mouse pointer | No | Yes |
| Text selection pointer | No | Yes |
| Window resize pointer | No | Yes |
| Drag-and-drop pointer | No | Yes |
| Common directory | `~/.local/share/icons/` | `~/.local/share/icons/` |

Both theme types can use the same parent directory, but their internal structures and purposes are different.

# 🗁 Best Practices

* Download cursor themes from their official repositories.
* Prefer user-specific installation.
* Check that the theme contains a valid `index.theme` file and `cursors/` directory.
* Choose a cursor size appropriate for your display resolution.
* Use themes compatible with your desktop environment.
* Keep Adwaita available as a fallback.
* Restart affected applications when cursor changes are not reflected.
* Avoid manually modifying system-wide cursor files.

# 🗁 Knowledge Check

1. What is the purpose of a cursor theme?
2. Which directory contains the cursor image files?
3. What is the purpose of the `index.theme` file?
4. How can you change the cursor theme using `gsettings`?
5. How can you increase the cursor size?
6. What is cursor theme inheritance?
7. Why can cursor appearance differ between X11 and Wayland applications?

# 🗁 Practical Exercises

1. Install the Bibata cursor theme.
2. Inspect its installation directory.
3. Change the cursor theme using `gsettings`.
4. Increase the cursor size.
5. Compare different cursor variants.
6. Restore the Adwaita cursor theme.
7. Reset the cursor size to its default value.

# 🗁 Further Reading

* Freedesktop Icon Theme Specification: <https://specifications.freedesktop.org/icon-theme/latest/>
* Bibata Cursor Theme: <https://github.com/ful1e5/Bibata_Cursor>
* WhiteSur Cursor Theme: <https://github.com/vinceliuice/WhiteSur-cursors>
* GNOME Desktop Documentation: <https://help.gnome.org/>
