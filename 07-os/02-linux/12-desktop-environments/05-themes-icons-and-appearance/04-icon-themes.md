# Icon Themes

Icon themes control the visual appearance of icons throughout a Linux desktop environment. They customize application icons, folder icons, device icons, file types, system actions, and other graphical elements.

On Ubuntu and GNOME, icon themes are commonly used to personalize the application grid, dock, file manager, and application menus.

# 🗁 What an Icon Theme Changes

An icon theme can customize:

* Application icons.
* Folder and directory icons.
* File type icons.
* Storage device icons.
* Network and removable device icons.
* System action icons.
* Status and symbolic icons.
* Icons displayed in application menus and launchers.

Icon themes generally do not change application interface styling, window decorations, or the GNOME Shell layout.

# 🗁 Icon Theme Architecture

Linux icon themes generally follow the freedesktop.org icon theme specification.

A typical icon theme contains directories organized by icon size, category, and rendering context.

```text
MyIconTheme/
├── index.theme
├── scalable/
│   ├── apps/
│   ├── actions/
│   ├── devices/
│   └── mimetypes/
├── 16x16/
│   ├── apps/
│   └── status/
├── 24x24/
├── 32x32/
├── 48x48/
└── 256x256/
```

The `index.theme` file describes the icon theme, its directories, and its inheritance relationships.

The directory names and available icon sizes depend on the theme.

# 🗁 Icon Theme Locations

Icon themes can be installed for an individual user or system-wide.

| Location | Purpose |
|---|---|
| `~/.icons/` | Traditional user-specific icon theme directory |
| `~/.local/share/icons/` | Standard user-specific icon theme directory |
| `/usr/share/icons/` | System-wide icon themes |

For new user-specific installations, `~/.local/share/icons/` is generally the preferred location.

Create the directory if it does not exist:

```bash
mkdir -p ~/.local/share/icons
```

# 🗁 Popular Linux Icon Packs

Ubuntu lets you change your desktop icons to make your system look more modern and attractive. The following five icon packs are popular choices for Ubuntu and GNOME.

### 🖆 Papirus Icon Theme

<text>Colorful, modern icons with excellent application and folder coverage.</text>

**Features:**

* Flat and modern icon design.
* Large collection of application icons.
* Multiple color variants.
* Good integration with popular Linux applications.
* Support for several desktop environments.

**Installation:**

```bash
sudo apt update
sudo apt install -y papirus-icon-theme
```

Available variants commonly include:

* `Papirus`
* `Papirus-Dark`
* `Papirus-Light`

**GitHub Repository:** <https://github.com/PapirusDevelopmentTeam/papirus-icon-theme>

### 🖆 Yaru Icon Theme (Ubuntu Default)

Yaru is Ubuntu's original icon theme. Choose it if you prefer the familiar default Ubuntu appearance.

**Features:**

* Official Ubuntu visual identity.
* Consistent application and folder icons.
* Integration with Ubuntu's desktop appearance.
* Designed to complement the Yaru GTK theme.

**Installation:**

```bash
sudo apt update
sudo apt install -y yaru-theme-icon
```

**GitHub Repository:** <https://github.com/ubuntu/yaru>

### 🖆 Tela Icon Theme

Tela provides beautiful, flat icons with bright colors and clean designs.

**Features:**

* Flat and colorful design.
* Rounded application icons.
* Multiple color variants.
* Modern folder appearance.
* Designed for several Linux desktop environments.

**Installation:**

```bash
sudo apt install -y git

git clone https://github.com/vinceliuice/Tela-icon-theme.git

cd Tela-icon-theme

./install.sh

cd ..

rm -rf Tela-icon-theme
```

**GitHub Repository:** <https://github.com/vinceliuice/Tela-icon-theme>

### 🖆 Colloid Icon Theme 🔥

Colloid is a modern icon theme that looks great with a matching desktop theme.

**Features:**

* Modern and consistent icon design.
* Multiple color variants.
* Matching folder and application icons.
* Designed to complement the Colloid GTK theme.

**Installation:**

```bash
sudo apt install -y git

git clone --depth=1 https://github.com/vinceliuice/Colloid-icon-theme.git

cd Colloid-icon-theme

./install.sh

cd ..

rm -rf Colloid-icon-theme
```

**GitHub Repository:** <https://github.com/vinceliuice/Colloid-icon-theme>

### 🖆 WhiteSur Icon Theme

WhiteSur provides a macOS-inspired appearance with matching icons and desktop styling.

**Features:**

* macOS-inspired application icons.
* Consistent visual styling.
* Modern folder icons.
* Designed to complement the WhiteSur GTK and GNOME Shell themes.

**Installation:**

```bash
sudo apt install -y git

git clone --depth=1 https://github.com/vinceliuice/WhiteSur-icon-theme.git

cd WhiteSur-icon-theme

./install.sh

cd ..

rm -rf WhiteSur-icon-theme
```

**GitHub Repository:** <https://github.com/vinceliuice/WhiteSur-icon-theme>

# 🗁 Other Popular Icon Themes

Additional icon themes worth exploring include:

**Numix Circle**

* Circular application icons.
* Minimal and colorful appearance.
* Suitable for several Linux desktop environments.

Installation:

```bash
sudo apt update
sudo apt install -y numix-icon-theme-circle
```

**Adwaita**

Adwaita is the standard GNOME icon theme and provides the default GNOME visual experience. It is normally installed with GNOME.

Select it using:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwaita'
```

# 🗁 Install an Icon Theme Manually

Icon themes distributed as archives can be installed manually.

Create the user icon directory:

```bash
mkdir -p ~/.local/share/icons
```

Extract an archive into that directory:

```bash
tar -xf MyIconTheme.tar.xz -C ~/.local/share/icons/
```

For ZIP archives:

```bash
unzip MyIconTheme.zip -d ~/.local/share/icons/
```

Verify the installation:

```bash
ls ~/.local/share/icons/
```

Check that the theme directory contains an `index.theme` file:

```bash
find ~/.local/share/icons -maxdepth 3 -name index.theme
```

Some archives contain an additional top-level directory. Ensure the actual theme directory is placed correctly.

# 🗁 How to Change Icons Using GNOME Tweaks

After installing an icon pack, you can change the desktop icons through GNOME Tweaks.

**Install GNOME Tweaks:**

```bash
sudo apt update
sudo apt install -y gnome-tweaks
```

**Change the icon theme:**

1. Open **Tweaks**.
2. Select **Appearance**.
3. Find the **Icons** option.
4. Choose your installed icon theme.
5. Check the application grid, dock, and file manager to see the changes.

The available themes depend on which icon packs are installed and recognized by GNOME.

# 🗁 Apply an Icon Theme Using GSettings

GNOME stores the selected icon theme in the `org.gnome.desktop.interface` settings schema.

**Check the current icon theme:**

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

**Apply Papirus:**

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Papirus'
```

**Apply Yaru:**

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

**Apply Tela:**

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Tela'
```

**Apply Colloid:**

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Colloid'
```

**Restore Adwaita:**

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwaita'
```

Use the exact icon theme name defined by its installation. It may differ from the repository name or package name.

# 🗁 Icon Theme Inheritance

Icon themes can inherit icons from other themes.

For example, a custom icon theme may define only a small collection of icons and inherit the remaining icons from Adwaita.

A simplified `index.theme` example:

```ini
[Icon Theme]
Name=MyIconTheme
Comment=Custom icon theme
Inherits=Adwaita,hicolor
Directories=scalable/apps

[scalable/apps]
Size=48
Type=Scalable
MinSize=16
MaxSize=512
```

Important properties:

| Property | Description |
|---|---|
| `Name` | Display name of the theme |
| `Comment` | Theme description |
| `Inherits` | Parent themes used for missing icons |
| `Directories` | Icon directories included in the theme |
| `Size` | Preferred icon size |
| `Type` | Directory type, such as `Fixed`, `Scalable`, or `Threshold` |

The `hicolor` theme is an important fallback theme in the freedesktop icon specification.

# 🗁 Inspect Installed Icon Themes

List user-specific icon themes:

```bash
ls ~/.local/share/icons/
```

Check traditional user icon themes:

```bash
ls ~/.icons/
```

List system-wide icon themes:

```bash
ls /usr/share/icons/
```

Find installed theme metadata:

```bash
find ~/.local/share/icons /usr/share/icons \
  -maxdepth 2 -name index.theme 2>/dev/null
```

Check the currently selected icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

# 🗁 Troubleshooting Icon Themes

**Icon theme does not appear in GNOME Tweaks**

Check whether the theme is installed in a recognized directory and contains a valid `index.theme` file.

```bash
find ~/.local/share/icons /usr/share/icons \
  -maxdepth 3 -name index.theme 2>/dev/null
```

**Some application icons are missing**

The theme may not include every application icon. Its `Inherits` property determines which themes are searched for missing icons.

Check the theme metadata:

```bash
grep -E '^(Name|Inherits|Directories)=' \
  ~/.local/share/icons/MyIconTheme/index.theme
```

**Icons do not update immediately**

Some applications cache icons. Restarting the affected application or logging out and back in may refresh the displayed icons.

**Icon theme looks inconsistent**

Check whether the theme provides icons for the applications and desktop components you use. Some themes are designed primarily for GNOME, while others target multiple desktop environments.

# 🗁 Restore the Default Ubuntu Icon Theme

To restore Ubuntu's default Yaru icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

Alternatively, restore the standard GNOME Adwaita icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Adwaita'
```

Verify the selected theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

These commands change the icon theme setting without removing installed icon theme files.

# 🗁 GTK Themes vs GNOME Shell Themes vs Icon Themes

| Customization | Main Purpose |
|---|---|
| GTK theme | Application interface appearance |
| GNOME Shell theme | GNOME desktop interface appearance |
| Icon theme | Application, folder, device, and system icons |
| Cursor theme | Mouse pointer appearance |
| Font configuration | Text appearance and typography |

These customization components can be combined to create a consistent desktop appearance.

# 🗁 Best Practices

* Download icon themes from their official repositories.
* Prefer `~/.local/share/icons/` for user-specific installations.
* Check the theme's `index.theme` file when troubleshooting.
* Use icon themes with appropriate inheritance.
* Choose themes that support the applications you use.
* Keep Yaru or Adwaita available as a fallback.
* Avoid deleting system-wide icon directories manually.
* Check whether the theme is maintained before installing it.

# 🗁 Knowledge Check

1. What is the purpose of a Linux icon theme?
2. What information does `index.theme` contain?
3. Where should user-specific icon themes normally be installed?
4. What is the purpose of the `Inherits` property?
5. Why is the `hicolor` icon theme important?
6. How can you change the icon theme using `gsettings`?
7. What is the difference between a GTK theme and an icon theme?
8. Which icon theme is the default Ubuntu icon theme?

# 🗁 Practical Exercises

1. Install Papirus using APT.
2. Install Yaru using APT.
3. Install Tela from its official repository.
4. Install Colloid from its official repository.
5. Inspect the installed theme directories.
6. Find the `index.theme` file.
7. Change the icon theme using GNOME Tweaks.
8. Change the icon theme using `gsettings`.
9. Restore the Yaru icon theme.
10. Compare the appearance of different icon packs.

# 🗁 Further Reading

* Freedesktop Icon Theme Specification: <https://specifications.freedesktop.org/icon-theme/latest/>
* Papirus Icon Theme: <https://github.com/PapirusDevelopmentTeam/papirus-icon-theme>
* Ubuntu Yaru: <https://github.com/ubuntu/yaru>
* Tela Icon Theme: <https://github.com/vinceliuice/Tela-icon-theme>
* Colloid Icon Theme: <https://github.com/vinceliuice/Colloid-icon-theme>
* WhiteSur Icon Theme: <https://github.com/vinceliuice/WhiteSur-icon-theme>
* GNOME Desktop Documentation: <https://help.gnome.org/>
