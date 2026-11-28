# GNOME Shell Themes

GNOME Shell themes control the visual appearance of the GNOME desktop interface. Unlike GTK themes, which primarily style application interfaces, GNOME Shell themes customize desktop components such as the top bar, Activities Overview, application grid, system menus, notifications, and on-screen dialogs.

GNOME Shell theming is particularly useful when you want to customize the desktop independently of the applications running on it.

# 🗁 What a GNOME Shell Theme Changes

A GNOME Shell theme can customize:

* Top bar appearance, including its background, text, and indicators.
* Activities Overview and workspace switcher.
* Application grid and application folders.
* Quick Settings and system menus.
* Calendar and notification menus.
* System dialogs and on-screen notifications.
* GNOME Shell buttons, panels, and interface elements.

A GNOME Shell theme does not automatically change GTK application styling, icon themes, cursor themes, or wallpapers.

# 🗁 GNOME Shell Theme Architecture

GNOME Shell themes use CSS to define the appearance of desktop interface elements. Their styles are applied to GNOME Shell components rather than directly to application windows.

A typical GNOME Shell theme contains:

```text
theme-name/
├── gnome-shell/
│   ├── gnome-shell.css
│   ├── assets/
│   └── ...
└── index.theme
```

The `gnome-shell.css` file contains the styles used by GNOME Shell. The `assets/` directory may contain images and other resources referenced by the stylesheet.

The exact directory structure depends on the theme.

# 🗁 GNOME Shell Theme Locations

GNOME Shell themes can be installed for an individual user or system-wide.

| Location | Purpose |
|---|---|
| `~/.themes/` | User-specific themes supported by many GNOME theme tools |
| `~/.local/share/themes/` | User-specific themes using the XDG data directory |
| `/usr/share/themes/` | Themes available system-wide |

A theme generally needs a `gnome-shell` subdirectory containing `gnome-shell.css` to provide GNOME Shell styling.

# 🗁 Enable GNOME Shell Theme Support

GNOME Tweaks can provide a graphical interface for selecting GNOME Shell themes, but the Shell theme option may require the User Themes extension.

Install GNOME Tweaks:

```bash
sudo apt update
sudo apt install -y gnome-tweaks
```

Install Extension Manager if it is available for your Ubuntu release:

```bash
sudo apt install -y gnome-shell-extension-manager
```

Alternatively, search for Extension Manager in Ubuntu's application launcher.

Open Extension Manager and search for **User Themes**. Install and enable it.

The User Themes extension allows GNOME Shell to load user-installed Shell themes.

# 🗁 Install a GNOME Shell Theme

A theme can be installed manually or through an installation script provided by its author.

For a manual installation, create the user theme directory:

```bash
mkdir -p ~/.themes
```

Copy the theme directory into `~/.themes/`.

For example:

```bash
cp -r MyShellTheme ~/.themes/
```

Verify that the theme contains its GNOME Shell stylesheet:

```bash
ls ~/.themes/MyShellTheme/gnome-shell/
```

Look for:

```text
gnome-shell.css
```

Some themes include installation scripts that handle directory placement and theme variants. Follow the instructions in the theme's official repository.

# 🗁 Select a GNOME Shell Theme

After installing and enabling the User Themes extension:

1. Open GNOME Tweaks.
2. Select the **Appearance** section.
3. Locate the **Shell** theme option.
4. Select the installed GNOME Shell theme.

The available choices depend on the themes installed on your system and whether the User Themes extension is working correctly.

You can also inspect the current Shell theme setting:

```bash
gsettings get org.gnome.shell.extensions.user-theme name
```

Set a theme by its exact installed name:

```bash
gsettings set org.gnome.shell.extensions.user-theme name 'MyShellTheme'
```

This setting belongs to the User Themes extension. It will not work as expected if the extension is unavailable or disabled.

# 🗁 Popular GNOME Shell Themes

Several third-party projects provide GNOME Shell themes that can be installed alongside GTK themes.

**Examples include:**

* **WhiteSur:** A macOS-inspired desktop appearance.
* **Orchis:** A rounded, Material-inspired visual style.
* **Colloid:** A modern interface with multiple color variants.
* **Adwaita:** The standard GNOME visual style.

Some theme repositories provide both GTK and GNOME Shell styles. Check the repository's installation instructions to determine which components are included.

# 🗁 Inspect GNOME Shell Theme Files

Inspect the installed theme directory:

```bash
find ~/.themes -maxdepth 3 -type f \
  -name 'gnome-shell.css'
```

Search system-wide themes:

```bash
find /usr/share/themes -maxdepth 3 -type f \
  -name 'gnome-shell.css'
```

Read the beginning of a theme stylesheet:

```bash
head -n 40 ~/.themes/MyShellTheme/gnome-shell/gnome-shell.css
```

Search for a particular CSS selector:

```bash
grep -n 'panel' \
  ~/.themes/MyShellTheme/gnome-shell/gnome-shell.css
```

These commands help identify the theme files and inspect the styles applied to GNOME Shell components.

# 🗁 GNOME Shell Theme Compatibility

GNOME Shell themes are closely tied to GNOME Shell versions and internal interface changes.

A theme designed for an older GNOME release may not work correctly on a newer release.

Common compatibility problems include:

* Missing or incorrectly displayed interface elements.
* Broken top bar styling.
* Incorrect spacing and alignment.
* Missing CSS selectors.
* Styles that no longer match the current Shell interface.
* Theme assets that cannot be loaded.

Before installing a theme, check its supported GNOME Shell versions in the project's documentation or release notes.

Check your GNOME Shell version:

```bash
gnome-shell --version
```

Check your desktop session:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

# 🗁 Troubleshooting GNOME Shell Themes

**Shell theme option is missing in GNOME Tweaks**

Check whether the User Themes extension is installed and enabled.

```bash
gnome-extensions list
```

Look for an extension identifier containing `user-theme`.

You can also inspect the extension status:

```bash
gnome-extensions info user-theme@gnome-shell-extensions.gcampax.github.com
```

The exact extension identifier may differ depending on the installation source and version.

**Theme does not appear in the theme selector**

Check the directory structure:

```text
~/.themes/
└── MyShellTheme/
    └── gnome-shell/
        └── gnome-shell.css
```

Make sure the theme is installed in a directory that GNOME Shell and the theme-management tool recognize.

**Theme appears broken after a GNOME update**

The theme may not support the installed GNOME Shell version. Check for an updated release from the theme maintainer or switch back to the default theme.

**Theme changes do not appear immediately**

Some GNOME Shell changes may require reloading the desktop session. On X11, `Alt` + `F2`, followed by `r` and Enter, can restart GNOME Shell. This restart method is not supported on Wayland.

On Wayland, log out and log back in to start a fresh GNOME Shell session.

# 🗁 Restore the Default GNOME Shell Theme

To restore the default Shell theme, reset the User Themes extension setting:

```bash
gsettings reset org.gnome.shell.extensions.user-theme name
```

If you no longer need the User Themes extension, disable it:

```bash
gnome-extensions disable user-theme@gnome-shell-extensions.gcampax.github.com
```

The extension identifier can vary by installation source. Use `gnome-extensions list` to identify the correct installed identifier.

The default GNOME Shell appearance is then used instead of the custom Shell theme.

# 🗁 GTK Theme vs GNOME Shell Theme

| Feature | GTK Theme | GNOME Shell Theme |
|---|---|---|
| Application windows | Yes | No |
| Application buttons and menus | Yes | No |
| Top bar | No | Yes |
| Activities Overview | No | Yes |
| Application grid | No | Yes |
| Quick Settings | No | Yes |
| GNOME Shell notifications | No | Yes |
| Main styling technology | GTK theme resources and CSS | GNOME Shell CSS |

A complete desktop customization may require a GTK theme and a GNOME Shell theme that are designed to work together.

# 🗁 Best Practices

* Use themes that explicitly support your installed GNOME Shell version.
* Download themes from their official repositories.
* Keep GTK and GNOME Shell themes separate when troubleshooting.
* Enable the User Themes extension only when you need custom Shell styling.
* Keep a copy of the default appearance settings so you can restore them.
* Avoid manually editing GNOME Shell system files.
* Test custom themes after major GNOME upgrades.
* Prefer themes maintained by active developers.

# 🗁 Knowledge Check

1. What is the primary purpose of a GNOME Shell theme?
2. How does a GNOME Shell theme differ from a GTK theme?
3. What is the purpose of the User Themes extension?
4. Which file commonly contains GNOME Shell theme styles?
5. Why might a GNOME Shell theme stop working after a desktop upgrade?
6. How can you check the installed GNOME Shell version?
7. Why does restarting GNOME Shell with `Alt` + `F2`, `r` not work on Wayland?

# 🗁 Practical Exercises

1. Install GNOME Tweaks and Extension Manager.
2. Find and enable the User Themes extension.
3. Install a GNOME Shell theme in your user theme directory.
4. Select the theme through GNOME Tweaks.
5. Inspect its `gnome-shell.css` file.
6. Check your GNOME Shell version.
7. Restore the default Shell theme.

# 🗁 Further Reading

* GNOME Shell: <https://gitlab.gnome.org/GNOME/gnome-shell>
* GNOME Shell Extensions: <https://extensions.gnome.org/>
* GNOME Shell Extensions Documentation: <https://gjs.guide/extensions/>
* GNOME Tweaks: <https://gitlab.gnome.org/GNOME/gnome-tweaks>
