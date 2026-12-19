# Installing and Applying Themes

Linux desktop environments provide several ways to customize the appearance of the graphical interface. Themes can change application widgets, window decorations, desktop panels, icons, cursors, and other visual components.

In Ubuntu's GNOME desktop, themes are commonly installed through APT packages, manually downloaded archives, Git repositories, or desktop customization tools such as GNOME Tweaks and Extension Manager.

This guide explains how to find, install, apply, verify, and remove themes safely.

# 🗁 Understanding Theme Components

### 🖆 GTK Themes

GTK themes control the appearance of GTK application interfaces.

They can customize:

* Buttons and input fields.
* Menus and popovers.
* Scrollbars.
* Tabs and switches.
* Application backgrounds.
* Widget borders and highlights.

GTK 3 and GTK 4 have different styling systems, so theme compatibility matters.

### 🖆 GNOME Shell Themes

GNOME Shell themes customize the desktop shell.

They can change:

* Top panel appearance.
* Activities Overview.
* Application grid.
* System menus.
* Notifications.
* Shell interface elements.

GNOME Shell theme customization generally requires the User Themes extension.

### 🖆 Icon Themes

Icon themes change the visual appearance of application, folder, device, and system icons.

Examples include:

* Papirus.
* Yaru.
* Tela.
* Colloid.
* WhiteSur.

### 🖆 Cursor Themes

Cursor themes customize the mouse pointer.

They can change:

* Pointer shape.
* Text-selection cursor.
* Resize indicators.
* Busy indicators.
* Link-selection pointer.

### 🖆 Theme Directory Structure

A typical theme installation contains separate directories for different components.

```text
Theme-Name/
├── gtk-3.0/
├── gtk-4.0/
├── gnome-shell/
├── metacity-1/
└── index.theme
```

Not every theme contains all these directories.

An icon theme commonly has a different structure:

```text
Icon-Theme/
├── 16x16/
├── 22x22/
├── 24x24/
├── 32x32/
├── 48x48/
├── scalable/
└── index.theme
```

A cursor theme commonly contains:

```text
Cursor-Theme/
├── cursors/
└── index.theme
```

# 🗁 Understanding Theme Installation Locations

### 🖆 System-Wide Theme Directory

System-wide themes are generally installed under:

```text
/usr/share/themes/
```

Icon themes are generally installed under:

```text
/usr/share/icons/
```

These locations make themes available to multiple user accounts.

Installing files in these directories usually requires administrative privileges.

### 🖆 User-Level Theme Directory

Themes can also be installed for a single user.

Create the required directories:

```bash
mkdir -p ~/.themes
mkdir -p ~/.icons
```

Use these locations:

| Theme type | User-level directory |
|---|---|
| GTK themes | `~/.themes/` |
| GNOME Shell themes | `~/.themes/` |
| Icon themes | `~/.icons/` |
| Cursor themes | `~/.icons/` |

Some newer desktop components also use XDG data directories:

```text
~/.local/share/themes/
~/.local/share/icons/
```

These are valid locations for user-installed themes when supported by the relevant desktop component.

### 🖆 Comparing System-Wide and User-Level Installation

| Feature | System-wide | User-level |
|---|---|---|
| Location | `/usr/share/` | User home directory |
| Administrative access | Usually required | Not required |
| Availability | Multiple users | Current user |
| Management | Package manager or administrator | Current user |
| Isolation | Shared system resources | User-specific files |

For manual theme installation, user-level directories are usually easier to manage and reverse.

# 🗁 Installing Themes with APT

### 🖆 Searching for Theme Packages

Ubuntu repositories provide several desktop themes and icon packages.

Search for GTK themes:

```bash
apt search gtk theme
```

Search for icon themes:

```bash
apt search icon theme
```

Search for cursor themes:

```bash
apt search cursor theme
```

Package availability depends on the Ubuntu release and enabled repositories.

### 🖆 Installing the Yaru Theme

Ubuntu's default Yaru theme is commonly available through the `yaru-theme-gtk` package.

Install it:

```bash
sudo apt update
sudo apt install yaru-theme-gtk
```

Check installed Yaru-related packages:

```bash
apt list --installed | grep yaru
```

### 🖆 Installing Papirus Icons

Papirus is a popular icon theme with a large collection of application and folder icons.

Check whether the package is available:

```bash
apt search papirus-icon-theme
```

Install it when available:

```bash
sudo apt install papirus-icon-theme
```

### 🖆 Installing GNOME Tweaks

GNOME Tweaks provides additional desktop customization controls.

Install it:

```bash
sudo apt update
sudo apt install -y gnome-tweaks
```

Launch it:

```bash
gnome-tweaks
```

### 🖆 Advantages of APT Installation

Installing themes through APT provides several benefits:

* Package dependencies are handled automatically.
* Installed files are tracked by the package manager.
* Package updates can provide theme improvements.
* Uninstallation is straightforward.
* Files are installed in standard system locations.

# 🗁 Installing Themes Manually

### 🖆 Downloading a Theme Archive

Themes are commonly distributed as ZIP or compressed TAR archives.

A typical download might contain:

```text
Colloid-theme.zip
```

After downloading, inspect the archive before installing it.

For ZIP files:

```bash
unzip -l Colloid-theme.zip
```

For TAR archives:

```bash
tar -tf Colloid-theme.tar.gz
```

Check that the archive contains a valid theme directory.

### 🖆 Extracting a GTK Theme

Create the user theme directory:

```bash
mkdir -p ~/.themes
```

Extract the archive:

```bash
unzip Colloid-theme.zip -d ~/.themes/
```

Inspect the result:

```bash
find ~/.themes -maxdepth 3 -type d
```

A typical result might look like:

```text
~/.themes/
└── Colloid-Dark/
    ├── gtk-3.0/
    ├── gtk-4.0/
    └── gnome-shell/
```

The actual structure depends on the theme package.

### 🖆 Extracting an Icon Theme

Create the icon directory:

```bash
mkdir -p ~/.icons
```

Extract the archive:

```bash
unzip Papirus.zip -d ~/.icons/
```

Inspect the result:

```bash
find ~/.icons -maxdepth 2 -type f -name index.theme
```

The icon theme's main directory should contain an `index.theme` file.

### 🖆 Installing a Theme from a TAR Archive

For a GTK theme:

```bash
mkdir -p ~/.themes

tar -xzf theme.tar.gz -C ~/.themes/
```

For an icon or cursor theme:

```bash
mkdir -p ~/.icons

tar -xzf icon-theme.tar.gz -C ~/.icons/
```

Always inspect the archive structure first to avoid creating unnecessary nested directories.

### 🖆 Correcting Nested Directory Structures

Sometimes an extracted archive creates an unexpected directory structure.

For example:

```text
~/.themes/
└── Colloid/
    └── Colloid/
        ├── gtk-3.0/
        └── gtk-4.0/
```

The actual theme directory is nested one level too deeply.

Move the inner directory to the correct location:

```bash
mv ~/.themes/Colloid/Colloid ~/.themes/Colloid-Dark
```

Remove the empty parent directory if necessary:

```bash
rmdir ~/.themes/Colloid
```

Verify the final structure:

```bash
ls ~/.themes/Colloid-Dark/
```

# 🗁 Installing Themes from Git Repositories

### 🖆 Understanding Git-Based Theme Installation

Some theme projects distribute their source files through Git repositories.

This approach provides access to:

* Latest development versions.
* Installation scripts.
* Theme variants.
* Documentation.
* Release history.

Install Git if necessary:

```bash
sudo apt install git
```

### 🖆 Cloning a Theme Repository

A typical installation process looks like this:

```bash
git clone https://github.com/example/theme-project.git
```

The URL above is a placeholder. Replace it with the actual repository URL.

Inspect the repository:

```bash
cd theme-project
ls -la
```

Read the installation instructions:

```bash
less README.md
```

### 🖆 Installing a Theme from Its Repository

Some repositories provide an installation script.

For example:

```bash
./install.sh
```

Other projects may provide scripts with options:

```bash
./install.sh --help
```

Read the project's documentation before executing installation scripts.

Do not run an unfamiliar script with `sudo` unless the project explicitly requires administrative privileges and you have inspected what it does.

### 🖆 Updating a Git-Based Theme

Enter the cloned repository:

```bash
cd ~/theme-project
```

Fetch and merge the latest changes:

```bash
git pull
```

If the project requires a separate installation command after updating, follow its documentation.

# 🗁 Applying GNOME Themes in Ubuntu

Ubuntu's GNOME desktop provides multiple ways to apply themes. The appropriate method depends on the type of theme you want to change.

The following methods cover GTK application themes, GNOME Shell themes, and GTK 4 theme management.

### 🖆 Method 1: Apply a Theme Using GNOME Tweaks

GNOME Tweaks allows you to change GTK application themes and other appearance settings easily.

**Step 1: Install GNOME Tweaks**

Open Terminal and run:

```bash
sudo apt update
sudo apt install -y gnome-tweaks
```

**Step 2: Install Your Theme**

Download your preferred GTK theme from a trusted source, such as the project's official GitHub repository.

Follow the project's installation instructions.

For themes that provide an installation script, open the extracted or cloned theme directory and run the corresponding installer as instructed by the developer.

For a manually installed theme, verify that its directory is available under:

```text
~/.themes/
```

Or, for a system-wide installation:

```text
/usr/share/themes/
```

**Step 3: Apply Your Theme**

1. Open **GNOME Tweaks**.
2. Navigate to **Appearance**.
3. Under **Applications**, select your installed theme.
4. Open or restart the affected applications to inspect the result.

The theme selection may use a different label depending on the GNOME Tweaks version.

**Important:** GTK 4 and Libadwaita applications may not fully follow third-party GTK themes. Some newer GNOME applications retain their default appearance because Libadwaita provides its own styling system.

### 🖆 Method 2: Apply a GNOME Shell Theme Using Extension Manager

The **User Themes** extension allows you to apply custom GNOME Shell themes, particularly to the top bar, Activities Overview, and other Shell interface elements.

A GNOME Shell theme is different from a GTK application theme.

**Step 1: Install Extension Manager**

Open Terminal and run:

```bash
sudo apt update
sudo apt install -y gnome-shell-extension-manager
```

**Step 2: Install the User Themes Extension**

You can install the extension from the GNOME Extensions website:

[User Themes Extension](https://extensions.gnome.org/extension/19/user-themes/)

Alternatively:

1. Open **Extension Manager**.
2. Navigate to the Browse section.
3. Search for **User Themes**.
4. Select the extension.
5. Install it if it supports your GNOME version.

**Step 3: Enable the User Themes Extension**

Open Extension Manager and ensure that User Themes is enabled.

You can also inspect installed extensions:

```bash
gnome-extensions list
```

Enable the extension using its UUID:

```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

The UUID may differ depending on the installed extension package. Use the actual UUID reported by your system.

**Step 4: Apply Your Shell Theme**

1. Open **GNOME Tweaks**.
2. Navigate to **Appearance**.
3. Locate the **Shell** option.
4. Select your installed GNOME Shell theme.

If the Shell option is unavailable, ensure that the User Themes extension is installed and enabled.

**Important:** GNOME Shell themes are different from GTK application themes. You may need to install both to achieve a consistent desktop appearance.

On Wayland sessions, log out and back in when a Shell restart is required. The `Alt + F2`, `r` restart method is generally not supported on Wayland.

### 🖆 Method 3: Manage GTK 4 Themes Using GTK4 Theme Manager

GTK4 Theme Manager is a graphical utility intended to help manage compatible GTK 4 themes.

Depending on the tool's version, it may help you preview, install, or link themes without manually moving theme directories.

The project discussed in this section is **GTK4 Theme Manager**:

[GTK4 Theme Manager GitHub Repository](https://github.com/aleritty/gtk4-theme-manager)

**Step 1: Install the Build Dependencies**

Open Terminal and run:

```bash
sudo apt update

sudo apt install \
  git \
  python3-gi \
  libglib2.0-dev \
  meson \
  gcc \
  python3-dev \
  libxcursor-dev \
  libgdk-pixbuf2.0-dev
```

Package availability and names can vary between Ubuntu releases. If a dependency cannot be found, consult the project's current README for the corresponding package name.

**Step 2: Download the Source Code**

Clone the project's GitHub repository:

```bash
git clone https://github.com/aleritty/gtk4-theme-manager.git
```

Enter the project directory:

```bash
cd gtk4-theme-manager
```

Inspect its documentation before building:

```bash
less README.md
```

**Step 3: Build and Install GTK4 Theme Manager**

The project's documented script-based workflow for the relevant version uses:

```bash
./script.sh build
```

Then:

```bash
./script.sh install
```

These commands build and install the application according to the project's script.

Review the script and its README before executing it. The build and installation procedure may change as the project evolves.

**Step 4: Open GTK4 Theme Manager**

After installation, open the Ubuntu Applications menu and search for **GTK4 Theme Manager** or the application name provided by the installed version.

You can also inspect the project's README for its launch command.

**Step 5: Install and Apply a Theme**

1. Select a compatible GTK 4 theme.
2. Follow the application's instructions to install or link the theme.
3. Apply the theme using the available controls.
4. Restart the affected application if necessary.
5. Verify the appearance in applications that support the selected theme.

**Important:** GTK4 Theme Manager is not a universal theme switcher. GTK 4 and Libadwaita applications may ignore third-party themes, and the manager cannot guarantee that every application will use the same appearance.

### 🖆 Understanding the Differences Between the Three Methods

| Method | Main purpose | Theme component |
|---|---|---|
| GNOME Tweaks | Select installed application themes | GTK themes and supported appearance settings |
| Extension Manager + User Themes | Install and enable Shell theme support | GNOME Shell themes |
| GTK4 Theme Manager | Manage compatible GTK 4 themes | GTK 4 themes |

These methods complement one another. They do not replace each other because they manage different parts of the desktop appearance.

# 🗁 Applying GTK Themes

### 🖆 Applying a GTK Theme with gsettings

Read the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Set a theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Adwaita-dark'
```

Replace `Adwaita-dark` with the exact installed theme name.

Verify the setting:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

### 🖆 Applying a Dark GTK Theme

If the theme provides a dark variant, select its exact directory name.

For example:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru-dark'
```

A dark GTK theme does not automatically guarantee that every application will use dark mode.

Some applications use their own color-scheme preferences or GTK 4 styling.

# 🗁 Applying Icon Themes

### 🖆 Using GNOME Tweaks

To change the icon theme:

1. Open GNOME Tweaks.
2. Navigate to Appearance.
3. Locate the Icons option.
4. Select an installed icon theme.

The icon appearance should update in applications and desktop components that use the selected icon theme.

### 🖆 Applying an Icon Theme with gsettings

Read the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Apply Papirus:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Papirus'
```

Apply Yaru:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

The theme name must match the installed icon theme's internal name.

### 🖆 Verifying an Icon Theme

Read the selected value:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Inspect installed icon themes:

```bash
ls /usr/share/icons/
ls ~/.icons/
```

You can also inspect user-level XDG icon themes:

```bash
ls ~/.local/share/icons/
```

# 🗁 Applying Cursor Themes

### 🖆 Using GNOME Tweaks

To select a cursor theme:

1. Open GNOME Tweaks.
2. Navigate to Appearance.
3. Locate the Cursor option.
4. Select the desired cursor theme.

The cursor appearance may not update consistently in every application until the session or application is restarted.

### 🖆 Applying a Cursor Theme with gsettings

Read the current cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Set a cursor theme:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Bibata-Modern-Classic'
```

The selected theme must be installed and its internal name must match the value.

### 🖆 Configuring Cursor Size

Read the current cursor size:

```bash
gsettings get org.gnome.desktop.interface cursor-size
```

Set a larger cursor:

```bash
gsettings set org.gnome.desktop.interface cursor-size 32
```

Reset the cursor size:

```bash
gsettings reset org.gnome.desktop.interface cursor-size
```

Available cursor sizes depend on the desktop environment and cursor theme.

# 🗁 Applying Themes with dconf

### 🖆 Inspecting Theme Settings

You can inspect GNOME appearance settings through dconf.

Read the GTK theme:

```bash
dconf read /org/gnome/desktop/interface/gtk-theme
```

Read the icon theme:

```bash
dconf read /org/gnome/desktop/interface/icon-theme
```

Read the cursor theme:

```bash
dconf read /org/gnome/desktop/interface/cursor-theme
```

### 🖆 Changing Theme Settings

Set a GTK theme:

```bash
dconf write /org/gnome/desktop/interface/gtk-theme "'Adwaita-dark'"
```

Set an icon theme:

```bash
dconf write /org/gnome/desktop/interface/icon-theme "'Papirus'"
```

Set a cursor theme:

```bash
dconf write /org/gnome/desktop/interface/cursor-theme "'Bibata-Modern-Classic'"
```

For routine desktop customization, prefer GNOME Settings, GNOME Tweaks, or `gsettings`. Direct dconf modification is useful when working with lower-level configuration.

# 🗁 Understanding Flatpak Theme Integration

### 🖆 Why Flatpak Themes Can Behave Differently

Flatpak applications run in a sandbox.

They may not have access to every theme installed on the host system.

As a result:

* GTK applications may use a fallback theme.
* Custom icon themes may not appear.
* Dark mode may behave differently.
* Theme extensions may be required.

### 🖆 Inspecting Flatpak Applications

List installed applications:

```bash
flatpak list --app
```

List installed runtimes:

```bash
flatpak list --runtime
```

Inspect an application's permissions:

```bash
flatpak info --show-permissions APP_ID
```

Replace `APP_ID` with the actual application ID.

### 🖆 Checking Theme Extensions

List installed Flatpak runtimes and extensions:

```bash
flatpak list --runtime
```

Look for compatible GTK theme extensions.

The extension must match the application's runtime and the theme's supported version.

Avoid assuming that installing a host GTK theme automatically makes it available inside every Flatpak application.

# 🗁 Updating and Removing Themes

### 🖆 Updating APT-Installed Themes

Update package information:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade
```

APT-managed themes are updated through the package manager.

### 🖆 Updating Manually Installed Themes

For manually installed themes, download the latest release from the project's official source.

Extract the new version into the appropriate user-level directory.

Before replacing an existing installation, consider backing up the current theme directory.

### 🖆 Removing a User-Level GTK Theme

Remove a theme directory:

```bash
rm -rf ~/.themes/Theme-Name
```

Replace `Theme-Name` with the exact directory name.

### 🖆 Removing a User-Level Icon Theme

Run:

```bash
rm -rf ~/.icons/Icon-Theme
```

For themes installed under XDG data directories:

```bash
rm -rf ~/.local/share/icons/Icon-Theme
```

### 🖆 Removing APT-Installed Themes

Find the installed package:

```bash
apt list --installed | grep -i theme
```

Remove the appropriate package:

```bash
sudo apt remove PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the actual package name.

### 🖆 Restoring the Default Appearance

For a typical Ubuntu Yaru installation:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

Restore the default cursor theme:

```bash
gsettings set org.gnome.desktop.interface cursor-theme 'Yaru'
```

Restore the default color scheme:

```bash
gsettings reset org.gnome.desktop.interface color-scheme
```

The exact default theme names depend on the Ubuntu release and installed packages.

# 🗁 Troubleshooting Theme Installation

### 🖆 Theme Does Not Appear in GNOME Tweaks

Check the installation directory:

```bash
ls ~/.themes/
ls /usr/share/themes/
```

Verify that the theme directory contains its expected files.

For GTK themes, inspect:

```bash
find ~/.themes/Theme-Name -maxdepth 2 -type d
```

For icon themes, inspect:

```bash
find ~/.icons/Icon-Theme -maxdepth 2 -name index.theme
```

Check that the theme's internal name matches the name you are selecting.

### 🖆 GTK Theme Is Not Applied

Check the selected GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Verify that the theme supports the relevant GTK version.

Some applications may use GTK 4 while the installed theme only provides GTK 3 styling.

Restart the affected application after changing the theme.

### 🖆 Libadwaita Applications Ignore the Theme

Libadwaita applications use their own design system and styling conventions.

They may not follow traditional third-party GTK themes selected through GNOME Tweaks.

Check whether the application uses Libadwaita before attempting to force a theme through GTK configuration.

### 🖆 GNOME Shell Theme Is Missing

Check the User Themes extension:

```bash
gnome-extensions list
```

Check whether it is enabled:

```bash
gnome-extensions info user-theme@gnome-shell-extensions.gcampax.github.com
```

If the extension is unavailable, install a compatible version for the current GNOME release.

### 🖆 Icon Theme Is Not Applied

Check the selected icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Verify that the theme contains an `index.theme` file:

```bash
find ~/.icons ~/.local/share/icons /usr/share/icons \
  -name index.theme 2>/dev/null
```

Confirm that the internal theme name is correct.

Some applications cache icons or use application-specific icon resources.

### 🖆 Cursor Theme Is Not Applied

Check the selected cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Verify that the theme directory contains a `cursors` directory:

```bash
find ~/.icons /usr/share/icons \
  -maxdepth 3 -type d -name cursors 2>/dev/null
```

Restart affected applications or log out and back in if necessary.

### 🖆 Theme Looks Broken or Inconsistent

Possible causes include:

* GTK 3 and GTK 4 incompatibility.
* An outdated theme.
* Missing theme dependencies.
* Unsupported GNOME Shell versions.
* Flatpak sandbox restrictions.
* Conflicting CSS overrides.
* Application-specific styling.

Test with the default Adwaita or Yaru theme to determine whether the problem is caused by the custom theme.

# 🗁 Best Practices

### 🖆 Prefer Official Sources

Download themes from their official repositories or recognized distribution sources.

Check project documentation, release information, and supported desktop versions.

### 🖆 Prefer User-Level Installation

Use `~/.themes/` and `~/.icons/` for manually installed themes whenever possible.

This avoids unnecessary administrative access and makes removal easier.

### 🖆 Verify Theme Compatibility

Before installing a theme, check whether it supports:

* Your GNOME Shell version.
* GTK 3.
* GTK 4.
* Your Ubuntu release.
* Wayland or X11, where relevant.

### 🖆 Keep a Default Theme Available

Keep the default Ubuntu or Adwaita theme available as a fallback.

This makes it easier to troubleshoot incompatible themes.

### 🖆 Avoid Unnecessary Root Installation Scripts

Do not execute arbitrary theme installation scripts with administrative privileges.

Inspect installation scripts and understand where they copy files before running them.

### 🖆 Keep Theme Components Consistent

A coherent desktop appearance generally uses compatible:

* GTK theme.
* GNOME Shell theme.
* Icon theme.
* Cursor theme.
* Accent color.
* Wallpaper.

Different components can be mixed, but incompatible combinations may produce inconsistent visual results.

# 🗁 Practical Exercises

### 🖆 Exercise: Install a GTK Theme Manually

1. Download a GTK theme archive from its official source.
2. Inspect its contents.
3. Create `~/.themes/`.
4. Extract the theme.
5. Inspect its GTK 3 and GTK 4 directories.
6. Apply it through GNOME Tweaks.
7. Open several applications and compare their appearance.

### 🖆 Exercise: Apply a GTK Theme with GNOME Tweaks

1. Install GNOME Tweaks.
2. Download a compatible GTK theme.
3. Install the theme using its documented method.
4. Open GNOME Tweaks.
5. Navigate to Appearance.
6. Select the theme under Applications.
7. Verify the result in GTK applications.

### 🖆 Exercise: Apply a GNOME Shell Theme

1. Install Extension Manager.
2. Find and install User Themes.
3. Enable the extension.
4. Install a compatible GNOME Shell theme.
5. Open GNOME Tweaks.
6. Select the theme under Shell.
7. Verify the top bar and Activities Overview appearance.

### 🖆 Exercise: Manage a GTK 4 Theme

1. Read the GTK4 Theme Manager documentation.
2. Install its documented dependencies.
3. Clone the repository.
4. Inspect the build and installation scripts.
5. Build and install the utility.
6. Select a compatible GTK 4 theme.
7. Test the result in applications that support third-party styling.

### 🖆 Exercise: Install an Icon Theme

1. Download an icon theme.
2. Create `~/.icons/`.
3. Extract the archive.
4. Locate its `index.theme` file.
5. Apply the icon theme through GNOME Tweaks.
6. Verify application and folder icons.

### 🖆 Exercise: Change Themes with gsettings

Inspect the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Inspect the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Inspect the cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Change one setting at a time and verify the results.

### 🖆 Exercise: Restore the Default Appearance

1. Restore the default GTK theme.
2. Restore the default icon theme.
3. Restore the default cursor theme.
4. Reset the color-scheme preference.
5. Verify that the desktop uses the expected default appearance.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the difference between GTK themes and GNOME Shell themes?
2. Where are system-wide GTK themes commonly installed?
3. Where can a user install a GTK theme without administrative privileges?
4. Which directory is commonly used for user-level icon themes?
5. Which tool provides additional GNOME appearance controls?
6. What extension is commonly required for GNOME Shell theme selection?
7. Which GSettings key controls the GTK theme?
8. Which GSettings key controls the icon theme?
9. Why might a Flatpak application ignore a host theme?
10. Why should installation scripts be inspected before execution?
11. What is the purpose of an `index.theme` file?
12. Why do GTK 3 and GTK 4 theme compatibility matter?
13. What is the primary purpose of GNOME Tweaks in theme customization?
14. What does the User Themes extension enable?
15. Why might a Libadwaita application ignore a third-party GTK theme?
16. What is GTK4 Theme Manager intended to manage?

### 🖆 Answers

1. GTK themes customize application widgets, while GNOME Shell themes customize the desktop shell.
2. `/usr/share/themes/`.
3. `~/.themes/`.
4. `~/.icons/` or `~/.local/share/icons/`.
5. GNOME Tweaks.
6. User Themes.
7. `org.gnome.desktop.interface gtk-theme`.
8. `org.gnome.desktop.interface icon-theme`.
9. Flatpak sandbox restrictions may prevent access to host theme resources.
10. A script may modify system files, install unwanted components, or require unnecessary privileges.
11. It describes an icon or cursor theme and its metadata.
12. GTK 3 and GTK 4 use different styling systems and may require separate theme resources.
13. It provides graphical controls for selecting supported GTK and desktop appearance settings.
14. It enables custom GNOME Shell theme selection.
15. Libadwaita applications use their own design system and styling conventions.
16. It provides a graphical way to manage compatible GTK 4 themes.

# 🗁 Key Takeaways

* Linux desktop themes consist of several independent visual components.
* GTK, GNOME Shell, icon, and cursor themes have different responsibilities.
* System-wide themes are commonly installed under `/usr/share/`.
* User-level themes can be installed under `~/.themes/` and `~/.icons/`.
* APT provides package-managed theme installation.
* Manual archives and Git repositories provide alternative installation methods.
* GNOME Tweaks provides graphical theme selection.
* Extension Manager can install and manage the User Themes extension.
* User Themes enables custom GNOME Shell theme selection.
* GTK4 Theme Manager can help manage compatible GTK 4 themes.
* `gsettings` can configure GTK, icon, and cursor themes.
* Flatpak applications may need compatible theme extensions.
* Libadwaita applications may not follow third-party GTK themes.
* Always verify theme compatibility before installation.

# 🗁 Further Reading

* [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [User Themes Extension](https://extensions.gnome.org/extension/19/user-themes/)
* [GNOME Extension Manager](https://github.com/mjakeman/extension-manager)
* [GTK4 Theme Manager](https://github.com/aleritty/gtk4-theme-manager)
* [GNOME Shell Documentation](https://gnome.pages.gitlab.gnome.org/gnome-shell/)
* [GTK Documentation](https://docs.gtk.org/)
* [Yaru Theme](https://github.com/ubuntu/yaru)
* [Papirus Icon Theme](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme)
* [Colloid GTK Theme](https://github.com/vinceliuice/Colloid-gtk-theme)
* [WhiteSur GTK Theme](https://github.com/vinceliuice/WhiteSur-gtk-theme)
* [Flatpak Documentation](https://docs.flatpak.org/)
