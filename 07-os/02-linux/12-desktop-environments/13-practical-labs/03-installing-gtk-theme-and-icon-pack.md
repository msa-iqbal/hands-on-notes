# Installing GTK Theme and Icon Pack

GTK themes and icon packs are two important parts of Linux desktop customization.

A GTK theme changes the visual appearance of supported graphical applications, including:

* Window backgrounds.
* Buttons and input fields.
* Menus and popovers.
* Scrollbars.
* Application-side decorations.
* Widget spacing and visual states.

An icon pack changes the icons used by applications, folders, files, and desktop interface components.

On Ubuntu, GNOME Tweaks provides a convenient interface for selecting installed GTK and icon themes.

This practical lab covers how to find, install, apply, verify, and remove GTK themes and icon packs.

### 🖆 Objectives

By completing this lab, you will be able to:

* Understand GTK themes and icon themes.
* Identify the supported theme installation directories.
* Install themes from Ubuntu packages.
* Install themes manually from downloaded archives.
* Install icon packs.
* Apply themes using GNOME Tweaks.
* Verify theme settings using GSettings.
* Troubleshoot theme compatibility problems.
* Restore the default Ubuntu appearance.

# 🗁 Understanding GTK Themes

### 🖆 What Is a GTK Theme?

GTK is a graphical user interface toolkit used by many Linux applications.

A GTK theme controls the visual styling of GTK widgets and application interfaces.

Examples of elements affected by GTK themes include:

* Buttons.
* Text fields.
* Checkboxes.
* Menus.
* Scrollbars.
* Dialogs.
* Application backgrounds.
* Selection and hover states.

A GTK theme can make applications look modern, minimal, colorful, or similar to another desktop operating system.

### 🖆 GTK 3 and GTK 4 Themes

GTK has multiple major versions, and theme compatibility depends on the toolkit version.

| Toolkit | Theme characteristics |
|---|---|
| GTK 3 | Commonly uses `gtk.css` and `gtk-dark.css` |
| GTK 4 | Uses a different styling system and theme structure |
| Libadwaita | Provides GNOME's application design system and has its own styling conventions |

A theme designed for GTK 3 may not work correctly with GTK 4 applications.

Similarly, a traditional GTK theme may not fully control applications built with Libadwaita.

### 🖆 Common GTK Theme Examples

Popular GTK theme families include:

* Adwaita.
* Yaru.
* Orchis.
* WhiteSur.
* Nordic.
* Fluent.
* Arc.

The availability and maintenance status of these themes vary.

Before installing a theme, inspect its documentation and supported GTK versions.

# 🗁 Understanding Icon Themes

### 🖆 What Is an Icon Theme?

An icon theme changes the visual representation of icons throughout the desktop environment.

It may provide icons for:

* Applications.
* Directories.
* Documents.
* Archives.
* Devices.
* File types.
* System actions.
* Desktop interface components.

Unlike GTK themes, icon themes primarily affect icon artwork rather than widget styling.

### 🖆 Common Icon Pack Examples

Popular Linux icon themes include:

* Papirus.
* Tela.
* Numix.
* Qogir.
* WhiteSur.
* Elementary.

Different icon packs use different visual styles, such as flat, colorful, monochrome, or rounded designs.

### 🖆 GTK Theme vs Icon Theme

| Feature | GTK Theme | Icon Theme |
|---|---|---|
| Changes application widgets | Yes | No |
| Changes buttons and menus | Yes | No |
| Changes folder icons | Usually no | Yes |
| Changes application icons | Usually no | Yes |
| Changes file-type icons | No | Yes |
| Selected through GNOME Tweaks | Applications | Icons |

A GTK theme and an icon theme can be installed and configured independently.

# 🗁 Understanding Theme Installation Locations

### 🖆 System-Wide Theme Directory

System-wide themes are commonly installed under:

```text
/usr/share/themes/
```

They are available to all users.

Inspect the directory:

```bash
ls -la /usr/share/themes/
```

### 🖆 User Theme Directory

Themes installed for the current user can be stored under:

```text
~/.themes/
```

A modern alternative is:

```text
~/.local/share/themes/
```

These directories allow users to install themes without modifying system-wide theme files.

Create the preferred user theme directory:

```bash
mkdir -p ~/.local/share/themes
```

### 🖆 System-Wide Icon Directory

System-wide icon themes are commonly stored under:

```text
/usr/share/icons/
```

Inspect the directory:

```bash
ls -la /usr/share/icons/
```

### 🖆 User Icon Directory

User-installed icon themes can be stored under:

```text
~/.icons/
```

A modern alternative is:

```text
~/.local/share/icons/
```

Create the user icon directory:

```bash
mkdir -p ~/.local/share/icons
```

### 🖆 Understanding the Directory Structure

A theme directory should contain the expected theme metadata and resources.

A simplified GTK theme structure may look like:

```text
Example-GTK-Theme/
├── gtk-3.0/
│   ├── gtk.css
│   └── gtk-dark.css
├── gtk-4.0/
│   └── gtk.css
└── index.theme
```

A simplified icon theme structure may look like:

```text
Example-Icon-Theme/
├── index.theme
├── scalable/
│   ├── apps/
│   ├── actions/
│   └── devices/
├── 16x16/
├── 24x24/
├── 32x32/
└── 48x48/
```

Actual theme structures vary.

For icon themes, `index.theme` is an important metadata file describing the theme and its inheritance.

# 🗁 Installing GTK Themes Using APT

### 🖆 Search Available Theme Packages

Ubuntu repositories may provide several GTK themes.

Search for theme packages:

```bash
apt search gtk-theme
```

You can also search for specific theme families:

```bash
apt search yaru-theme
apt search adwaita
```

Package names and availability depend on the Ubuntu release and enabled repositories.

### 🖆 Install a GTK Theme Package

For example, Ubuntu's Yaru theme family can be installed using:

```bash
sudo apt update
sudo apt install yaru-theme-gtk
```

If the package is already installed, APT will report its current status.

### 🖆 Verify Installed Theme Files

Inspect the Yaru theme directory:

```bash
ls -la /usr/share/themes/ | grep Yaru
```

You can inspect the package files with:

```bash
dpkg -L yaru-theme-gtk
```

This shows files installed by the package.

# 🗁 Installing GTK Themes Manually

### 🖆 Download a Theme

GTK themes are often distributed through Git repositories or release archives.

For example, you can explore the Orchis GTK theme project:

[Orchis GTK Theme](https://github.com/vinceliuice/Orchis-theme)

Before downloading a theme, review:

* Its installation instructions.
* Supported GTK versions.
* Required dependencies.
* Release information.
* Maintenance status.

### 🖆 Extract a Downloaded Archive

Suppose the downloaded file is:

```text
orchis-theme.tar.xz
```

Extract it:

```bash
tar -xf orchis-theme.tar.xz
```

Inspect the extracted files:

```bash
find . -maxdepth 2 -type f | head -50
```

The extracted directory should contain the actual theme directory or an installer.

### 🖆 Install a Theme for the Current User

Create the destination directory:

```bash
mkdir -p ~/.local/share/themes
```

Copy the extracted theme directory:

```bash
cp -r Orchis ~/.local/share/themes/
```

The exact source directory name depends on the downloaded archive.

Verify the installation:

```bash
ls ~/.local/share/themes/
```

### 🖆 Install a Theme System-Wide

If you want the theme available to every user, install it under `/usr/share/themes/`.

For example:

```bash
sudo cp -r Orchis /usr/share/themes/
```

System-wide installation requires administrative privileges.

For easier package management and removal, prefer an Ubuntu package when one is available.

### 🖆 Verify Theme Structure

Inspect the theme directory:

```bash
find ~/.local/share/themes/Orchis -maxdepth 2 -type f
```

Look for the expected GTK stylesheet files.

For GTK 3:

```text
gtk-3.0/gtk.css
```

For GTK 4, a compatible theme may provide:

```text
gtk-4.0/gtk.css
```

The presence of a GTK 4 stylesheet does not guarantee compatibility with every GTK 4 or Libadwaita application.

# 🗁 Installing Icon Packs Using APT

### 🖆 Search Available Icon Packages

Search Ubuntu repositories:

```bash
apt search icon-theme
```

You can also search for Papirus:

```bash
apt search papirus
```

### 🖆 Install Papirus Icon Theme

Papirus is a popular icon theme with a broad collection of application and file icons.

If the package is available in your configured repositories, install it:

```bash
sudo apt update
sudo apt install papirus-icon-theme
```

### 🖆 Verify the Installed Icon Theme

Inspect the icon directory:

```bash
ls -la /usr/share/icons/
```

Check the package files:

```bash
dpkg -L papirus-icon-theme | head -50
```

You should find the installed Papirus icon theme directories.

# 🗁 Installing Icon Packs Manually

### 🖆 Download an Icon Pack

For example, explore the official Papirus project:

[Papirus Icon Theme](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme)

Review its installation instructions and supported distributions.

### 🖆 Extract the Downloaded Archive

For a compressed archive:

```bash
tar -xf icon-theme.tar.xz
```

Inspect the extracted directory:

```bash
find . -maxdepth 2 -name index.theme
```

The icon theme directory should contain an `index.theme` file.

### 🖆 Install for the Current User

Create the destination directory:

```bash
mkdir -p ~/.local/share/icons
```

Copy the extracted icon theme:

```bash
cp -r Papirus ~/.local/share/icons/
```

Replace `Papirus` with the actual directory name from the downloaded package.

Verify the installation:

```bash
ls ~/.local/share/icons/
```

### 🖆 Install System-Wide

To make the icon pack available to all users:

```bash
sudo cp -r Papirus /usr/share/icons/
```

Verify:

```bash
ls /usr/share/icons/
```

### 🖆 Validate Icon Theme Metadata

Check for the metadata file:

```bash
test -f ~/.local/share/icons/Papirus/index.theme && echo "Icon theme metadata found"
```

If the theme was installed system-wide:

```bash
test -f /usr/share/icons/Papirus/index.theme && echo "Icon theme metadata found"
```

A valid theme structure is important for GNOME to recognize and display the icon pack.

# 🗁 Applying GTK Themes with GNOME Tweaks

### 🖆 Open GNOME Tweaks

Launch the application:

```bash
gnome-tweaks
```

Navigate to the Appearance section.

### 🖆 Select the Applications Theme

Find the Applications option.

Select an installed GTK theme from the available list.

For example:

```text
Yaru
Orchis
Adwaita
```

The available options depend on the installed theme packages.

### 🖆 Apply the Theme

After selecting a theme, supported GTK applications should use the new styling.

You may need to close and reopen an application before its appearance changes.

Some applications may not follow traditional GTK theme selection because they use GTK 4 or Libadwaita styling.

### 🖆 Select a Shell Theme

If you want to customize the GNOME Shell interface itself, such as the overview and top panel, you need a compatible GNOME Shell theme.

This is different from a GTK Applications theme.

The User Themes extension may be required to enable Shell theme selection.

Install the GNOME Shell extensions package if it is available for your Ubuntu release:

```bash
sudo apt install gnome-shell-extensions
```

Inspect the installed extensions:

```bash
gnome-extensions list
```

Find the User Themes extension UUID:

```text
user-theme@gnome-shell-extensions.gcampax.github.com
```

Enable it if it is installed:

```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

Reopen GNOME Tweaks and inspect the Shell theme option.

The User Themes extension and theme support depend on the GNOME Shell version.

# 🗁 Applying Icon Packs with GNOME Tweaks

### 🖆 Open the Appearance Section

Launch GNOME Tweaks:

```bash
gnome-tweaks
```

Navigate to Appearance.

### 🖆 Select the Icons Option

Find the Icons setting.

Select the installed icon theme.

For example:

```text
Papirus
Yaru
Adwaita
```

The selected icon theme should affect supported desktop icons and applications.

### 🖆 Verify the Icon Theme

Inspect the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

For example:

```text
'Papirus'
```

The exact value depends on your selection.

# 🗁 Applying Themes Using GSettings

### 🖆 Inspect the Current GTK Theme

Run:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Example output:

```text
'Yaru'
```

### 🖆 Change the GTK Theme

If the theme is installed and recognized, you can select it using:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Orchis'
```

Replace `Orchis` with the exact theme name.

### 🖆 Inspect the Current Icon Theme

Run:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

### 🖆 Change the Icon Theme

For example:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Papirus'
```

Replace `Papirus` with the installed icon theme name.

### 🖆 Inspect the Cursor Theme

Run:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

### 🖆 Change the Cursor Theme

If the selected cursor theme is installed:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'
```

### 🖆 Reset Theme Preferences

To restore the default value of a specific preference:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

Reset the icon theme:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Reset the cursor theme:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

Resetting a GSettings key restores its schema default, which may differ between Ubuntu releases or desktop configurations.

# 🗁 Understanding Theme Compatibility

### 🖆 GTK Theme Compatibility

A GTK theme may support only one toolkit version or a limited range of versions.

Before installation, check whether the theme provides:

* GTK 3 styling.
* GTK 4 styling.
* GNOME Shell styling, if required.
* Support for the current GNOME release.

Do not assume that a GTK 3 theme will automatically style GTK 4 applications.

### 🖆 Libadwaita Compatibility

Libadwaita is used by many modern GNOME applications.

It provides a consistent design system and manages much of the application's appearance.

Traditional GTK theme selection may not fully control Libadwaita applications.

Some applications support their own appearance preferences, while others follow GNOME's standard color-scheme preference.

### 🖆 Icon Theme Compatibility

An icon theme may not contain an icon for every application or file type.

In such cases, the icon theme can inherit icons from another theme.

Inspect the theme metadata:

```bash
cat ~/.local/share/icons/Papirus/index.theme
```

Look for an `Inherits` entry.

The inherited themes must also be available for missing icons to resolve correctly.

### 🖆 GNOME Shell Theme Compatibility

GNOME Shell themes depend on Shell styling and internal interfaces.

A Shell theme may become incompatible after a GNOME upgrade.

Check the theme's documentation and supported GNOME versions before applying it.

# 🗁 Troubleshooting Theme Problems

### 🖆 Theme Does Not Appear in GNOME Tweaks

Check the installation directory:

```bash
ls ~/.local/share/themes/
ls /usr/share/themes/
```

Verify the theme structure:

```bash
find ~/.local/share/themes/ -maxdepth 3 -name gtk.css
```

Check whether the theme directory contains the expected metadata and stylesheet files.

If you installed a theme manually, make sure you copied the actual theme directory rather than its parent archive directory.

### 🖆 Icon Pack Does Not Appear

Check the installation directories:

```bash
ls ~/.local/share/icons/
ls /usr/share/icons/
```

Look for `index.theme`:

```bash
find ~/.local/share/icons/ -maxdepth 3 -name index.theme
```

Verify that the selected theme name matches the installed directory and metadata.

### 🖆 Some Application Icons Do Not Change

Possible reasons include:

* The icon pack does not contain the required icon.
* The application uses a custom icon.
* The desktop entry references a different icon.
* The icon theme relies on inherited themes.
* The application or desktop cache has not refreshed.

Inspect an application's desktop entry:

```bash
grep -E '^(Name|Icon)=' /usr/share/applications/firefox.desktop
```

Replace the desktop entry path with the application you want to inspect.

### 🖆 GTK Theme Does Not Affect an Application

Check which GTK version the application uses.

You can inspect package dependencies:

```bash
ldd "$(command -v gnome-tweaks)" | grep -E 'gtk-3|gtk-4'
```

For another application, replace the executable path.

Remember that applications using Libadwaita may not follow traditional GTK theme selection.

### 🖆 Theme Looks Broken

Common causes include:

* Incomplete theme installation.
* Unsupported GTK version.
* Missing theme assets.
* Incorrect directory structure.
* Incompatible GNOME Shell theme.
* Conflicting customization extensions.

Switch back to a known compatible theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
```

If Yaru is installed, this provides a useful baseline for troubleshooting.

### 🖆 Theme Changes Are Not Immediately Visible

Close and reopen affected applications.

For GNOME Shell theme changes, the session may need to be refreshed.

On X11, restarting GNOME Shell may be possible with `Alt+F2`, followed by `r` and Enter.

This restart method is not supported in a standard Wayland GNOME session. On Wayland, log out and log back in when a Shell restart is necessary.

# 🗁 Removing GTK Themes and Icon Packs

### 🖆 Remove a User-Installed GTK Theme

For example:

```bash
rm -rf ~/.local/share/themes/Orchis
```

Replace `Orchis` with the actual theme directory.

### 🖆 Remove a User-Installed Icon Pack

For example:

```bash
rm -rf ~/.local/share/icons/Papirus
```

Only remove the intended user-installed theme directory.

### 🖆 Remove a System-Wide Theme

If you installed a theme manually under `/usr/share/themes/`, remove that specific directory:

```bash
sudo rm -rf /usr/share/themes/Orchis
```

For a manually installed icon theme:

```bash
sudo rm -rf /usr/share/icons/Papirus
```

Do not manually remove directories owned by Ubuntu packages.

### 🖆 Remove a Theme Installed Through APT

If a theme was installed through APT, remove it using the package manager.

For example:

```bash
sudo apt remove yaru-theme-gtk
```

For Papirus:

```bash
sudo apt remove papirus-icon-theme
```

Before removing a package, inspect which other packages depend on it.

### 🖆 Restore Default Appearance

Reset the GTK theme:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

Reset the icon theme:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

Reset the cursor theme:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

The resulting appearance depends on the default settings provided by your Ubuntu release.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Installed Themes

List system-wide GTK themes:

```bash
ls /usr/share/themes/
```

List user-installed GTK themes:

```bash
ls ~/.local/share/themes/ 2>/dev/null
```

List system-wide icon themes:

```bash
ls /usr/share/icons/
```

List user-installed icon themes:

```bash
ls ~/.local/share/icons/ 2>/dev/null
```

Record the theme names available on your system.

### 🖆 Exercise: Install a GTK Theme

Choose a maintained GTK theme.

Download its official release or repository archive.

Extract it:

```bash
tar -xf theme-archive.tar.xz
```

Create the user theme directory:

```bash
mkdir -p ~/.local/share/themes
```

Copy the actual theme directory:

```bash
cp -r THEME_DIRECTORY ~/.local/share/themes/
```

Verify the installation and inspect its GTK stylesheet files.

### 🖆 Exercise: Install an Icon Pack

Install Papirus through APT if available:

```bash
sudo apt update
sudo apt install papirus-icon-theme
```

Verify its installation:

```bash
ls /usr/share/icons/ | grep -i papirus
```

### 🖆 Exercise: Apply a GTK Theme

Open GNOME Tweaks:

```bash
gnome-tweaks
```

Navigate to Appearance and select the installed GTK theme.

Open a few GTK applications and compare their appearance.

Record which applications follow the selected theme.

### 🖆 Exercise: Apply an Icon Theme

Select Papirus or another installed icon pack in GNOME Tweaks.

Verify the active setting:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Inspect application icons, folders, and file types.

### 🖆 Exercise: Configure Themes Using GSettings

Inspect the current values:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
```

Select installed themes:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
gsettings set org.gnome.desktop.interface icon-theme 'Papirus'
```

Replace the example values with themes installed on your system.

### 🖆 Exercise: Restore Default Appearance

Reset the theme preferences:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
gsettings reset org.gnome.desktop.interface icon-theme
gsettings reset org.gnome.desktop.interface cursor-theme
```

Verify the resulting values:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
```

Record the differences between the customized and default appearance.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a GTK theme?
2. What is an icon theme?
3. Which directory stores system-wide GTK themes?
4. Which directory is commonly used for user-installed GTK themes?
5. Where are system-wide icon themes stored?
6. What is the purpose of `index.theme`?
7. What is the difference between GTK 3 and GTK 4 theme support?
8. Why might a GTK 3 theme not work with a GTK 4 application?
9. What is Libadwaita?
10. Which application provides a graphical interface for selecting GTK and icon themes?
11. Which GNOME Tweaks setting changes the GTK theme?
12. Which GNOME Tweaks setting changes application and file icons?
13. Which GSettings key stores the GTK theme?
14. Which GSettings key stores the icon theme?
15. How can you install Papirus using APT?
16. Why should you inspect a theme's installation instructions?
17. What can cause an icon pack to display missing icons?
18. Why might a GTK theme not affect every GNOME application?
19. How can you reset the GTK theme preference?
20. Why should package-managed theme files not be manually deleted?

### 🖆 Answers

1. A GTK theme controls the appearance of supported GTK application widgets and interfaces.
2. An icon theme changes application, file, folder, and desktop icons.
3. `/usr/share/themes/`.
4. `~/.local/share/themes/` or `~/.themes/`.
5. `/usr/share/icons/`.
6. It provides metadata describing an icon theme and its properties, including inheritance.
7. They use different styling systems and require compatible theme resources.
8. GTK 3 and GTK 4 have different theme implementations and stylesheet requirements.
9. It is a design library used by many modern GNOME applications.
10. GNOME Tweaks.
11. Applications.
12. Icons.
13. `org.gnome.desktop.interface gtk-theme`.
14. `org.gnome.desktop.interface icon-theme`.
15. Run `sudo apt install papirus-icon-theme` when the package is available.
16. Themes can have different installation methods, dependencies, and compatibility requirements.
17. Missing icon assets, incorrect inheritance, or incomplete installation.
18. Some applications use GTK 4, Libadwaita, or application-specific styling.
19. Run `gsettings reset org.gnome.desktop.interface gtk-theme`.
20. Package-managed files should be controlled by APT to preserve package integrity and dependency management.

# 🗁 Key Takeaways

* GTK themes customize supported application interfaces and widgets.
* Icon themes customize application, folder, and file icons.
* System-wide themes are commonly stored in `/usr/share/themes/` and `/usr/share/icons/`.
* User themes are commonly stored in `~/.local/share/themes/` and `~/.local/share/icons/`.
* GNOME Tweaks provides graphical controls for selecting installed themes.
* GSettings provides command-line access to theme preferences.
* GTK 3, GTK 4, and Libadwaita have different styling behavior.
* Theme compatibility must be checked before installation.
* A theme's directory structure and metadata affect whether GNOME can recognize it.
* APT-managed themes should be installed and removed through the package manager.

# 🗁 Further Reading

* [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [GTK Documentation](https://docs.gtk.org/)
* [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
* [Orchis GTK Theme](https://github.com/vinceliuice/Orchis-theme)
* [Papirus Icon Theme](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme)
* [Yaru Theme](https://github.com/ubuntu/yaru)
* [GNOME Documentation](https://help.gnome.org/)
