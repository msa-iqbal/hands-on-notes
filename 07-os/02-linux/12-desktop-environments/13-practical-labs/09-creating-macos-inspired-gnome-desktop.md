# Creating a macOS-Inspired GNOME Desktop

GNOME can be customized to create a desktop experience inspired by macOS.

By combining GTK themes, icon packs, cursor themes, GNOME Shell extensions, dock customization, and panel adjustments, you can create a visually consistent desktop with familiar macOS-style elements.

A typical macOS-inspired GNOME desktop may include:

* A top panel with centered or carefully arranged indicators.
* A dock positioned at the bottom of the screen.
* Rounded application icons.
* A macOS-inspired GTK application theme.
* A matching icon and cursor theme.
* Window controls positioned on the left.
* Desktop blur and transparency effects.
* macOS-inspired wallpapers.
* Workspace and window-management enhancements.

This lab uses Ubuntu with GNOME as its primary example. Most techniques also apply to other GNOME-based Linux distributions, although package names, default extensions, and configuration paths may differ.

The objective is to customize the appearance while preserving GNOME's underlying desktop functionality.

### 🖆 Objectives

By completing this lab, you will be able to:

* Prepare GNOME for extensive desktop customization.
* Install suitable themes and icon packs.
* Configure a macOS-inspired dock.
* Customize the top panel.
* Change window button placement.
* Configure application and Shell themes.
* Apply matching fonts, cursors, and wallpapers.
* Add visual effects using GNOME Extensions.
* Create a consistent desktop appearance.
* Restore the original desktop configuration.

# 🗁 Understanding the macOS-Inspired Layout

### 🖆 Common macOS Desktop Elements

A macOS-inspired Linux desktop usually combines several visual components.

| Component | macOS-inspired appearance |
|---|---|
| Top panel | Thin panel across the top |
| Application menu | Application name or menu indicator |
| Status indicators | Network, sound, battery, and clock |
| Dock | Bottom-centered application launcher |
| Application icons | Consistent rounded icon designs |
| Window controls | Close, minimize, and maximize on the left |
| Wallpaper | Minimalist landscape or gradient |
| Window effects | Subtle shadows, transparency, and blur |
| Workspaces | Smooth workspace navigation |

These are visual design choices, not requirements for making GNOME behave exactly like macOS.

### 🖆 Understand the GNOME Components

The following GNOME components are involved in the customization:

| Component | Responsibility |
|---|---|
| GNOME Shell | Desktop shell, overview, panel, and window management |
| GTK | Application interface widgets |
| GTK theme | Appearance of compatible GTK applications |
| Icon theme | Application and system icons |
| Cursor theme | Mouse pointer appearance |
| GNOME Extensions | Additional Shell functionality |
| Dock | Application launcher and running application indicators |
| GSettings | Configuration of desktop preferences |
| Dconf | Configuration storage backend commonly used by GNOME |

A consistent result requires matching these components rather than changing only the wallpaper or dock.

### 🖆 Understand GTK and GNOME Shell Themes

GTK themes and GNOME Shell themes are different.

A GTK theme controls the appearance of supported application interfaces.

A GNOME Shell theme controls Shell elements such as:

* Top panel.
* Overview.
* Application grid.
* System menus.
* Shell notifications.

A theme may provide both GTK and Shell styling, but they are applied separately.

Some modern GNOME applications use Libadwaita, which does not necessarily follow traditional third-party GTK theme settings.

# 🗁 Preparing the GNOME Environment

### 🖆 Check the GNOME Shell Version

Run:

```bash
gnome-shell --version
```

Record the installed version.

This information helps you choose compatible extensions and themes.

### 🖆 Check the Desktop Session

Run:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

GNOME customization techniques may behave differently under Wayland and X11.

### 🖆 Install GNOME Tweaks

GNOME Tweaks provides additional appearance and desktop configuration options.

Update package information:

```bash
sudo apt update
```

Install GNOME Tweaks:

```bash
sudo apt install -y gnome-tweaks
```

Launch it:

```bash
gnome-tweaks
```

### 🖆 Install Extension Manager

Extension Manager provides a graphical interface for installing and managing GNOME Extensions.

On Ubuntu releases where the package is available:

```bash
sudo apt install -y gnome-shell-extension-manager
```

Launch it:

```bash
extension-manager
```

If the package is unavailable, use another supported installation method for your Ubuntu release.

### 🖆 Create a Customization Workspace

Create a directory for downloaded themes, icons, and other customization resources:

```bash
mkdir -p ~/Downloads/gnome-customization
```

Create a directory for documentation and backups:

```bash
mkdir -p ~/gnome-customization-backup
```

Keeping customization resources organized makes it easier to reproduce or reverse the setup.

# 🗁 Installing macOS-Inspired GTK Themes

### 🖆 Understand macOS-Inspired GTK Themes

A GTK theme can make supported applications resemble macOS interfaces.

Common visual characteristics include:

* Rounded window corners.
* Subtle borders.
* Soft background colors.
* Modern header bars.
* Carefully styled buttons.
* Consistent light and dark appearances.

Popular theme projects may include WhiteSur and other macOS-inspired GTK themes.

<text></text>

### 🖆 Download a GTK Theme

Choose a maintained theme repository and inspect its installation instructions.

For example, WhiteSur GTK Theme:

<https://github.com/vinceliuice/WhiteSur-gtk-theme>

Clone the repository:

```bash
cd ~/Downloads/gnome-customization

git clone https://github.com/vinceliuice/WhiteSur-gtk-theme.git
```

Inspect the project:

```bash
cd WhiteSur-gtk-theme

ls -lah
```

Read the installation instructions:

```bash
less README.md
```

### 🖆 Install Theme Dependencies

Some theme installation scripts require additional packages.

Common tools include:

```bash
sudo apt install -y git sassc
```

The exact dependencies depend on the theme version and installation method.

Check the repository documentation before installing optional dependencies.

### 🖆 Install the GTK Theme

Follow the installation instructions provided by the theme repository.

For the WhiteSur theme, inspect its available options:

```bash
./install.sh --help
```

A typical installation for the current user can be performed using the repository's documented default options:

```bash
./install.sh
```

Do not assume that every theme uses the same installer or command-line options.

### 🖆 Verify the Theme Installation

Inspect the user theme directory:

```bash
ls -lah ~/.themes/
```

Some installers use:

```bash
ls -lah ~/.local/share/themes/
```

The installed theme location depends on the installer.

### 🖆 Apply the GTK Theme

Open GNOME Tweaks:

```bash
gnome-tweaks
```

Navigate to Appearance.

Under the Legacy Applications or Applications theme setting, select the installed GTK theme when the option is available.

The exact label depends on the GNOME Tweaks and GTK versions.

### 🖆 Understand Libadwaita Compatibility

Modern GNOME applications using Libadwaita may not follow traditional GTK theme settings.

Changing the GTK theme does not guarantee that every GNOME application will adopt the same appearance.

For a consistent desktop:

* Prefer applications that support the selected theme.
* Use supported application appearance preferences.
* Avoid assuming that a GTK 3 theme automatically styles GTK 4 and Libadwaita applications.
* Check the theme project's compatibility documentation.

# 🗁 Installing macOS-Inspired Icon Packs

### 🖆 Understand Icon Themes

An icon theme changes the appearance of application launchers, folders, system actions, and file types.

A macOS-inspired icon pack can make the desktop more visually consistent.

Popular options include:

* WhiteSur Icon Theme.
* Cupertino-inspired icon packs.
* Other maintained macOS-style icon collections.

### 🖆 Download WhiteSur Icons

Use the project's official repository:

<https://github.com/vinceliuice/WhiteSur-icon-theme>

Clone it:

```bash
cd ~/Downloads/gnome-customization

git clone https://github.com/vinceliuice/WhiteSur-icon-theme.git
```

Inspect the installation instructions:

```bash
cd WhiteSur-icon-theme

less README.md
```

### 🖆 Install the Icon Theme

Inspect the installer options:

```bash
./install.sh --help
```

Follow the repository's documented installation procedure.

For a typical current-user installation:

```bash
./install.sh
```

The installer may provide options for different icon variants.

Choose the variant that matches your preferred desktop appearance.

### 🖆 Verify the Icon Installation

List installed icon themes:

```bash
ls -lah ~/.icons/
```

Also inspect:

```bash
ls -lah ~/.local/share/icons/
```

An icon theme may be installed in either location.

### 🖆 Apply the Icon Theme

Open GNOME Tweaks:

```bash
gnome-tweaks
```

Navigate to Appearance.

Under Icons, select the installed icon theme.

Open the application grid and Files to inspect the results.

### 🖆 Understand Icon Cache Behavior

Some icon changes may not appear immediately because applications cache icon resources.

Try closing and reopening the affected application.

If the theme provides an icon cache update procedure, follow its documentation.

Avoid deleting unrelated icon directories or application caches.

# 🗁 Installing a macOS-Inspired Cursor Theme

### 🖆 Understand Cursor Themes

A cursor theme changes the appearance of the mouse pointer.

macOS-inspired cursor packs commonly include:

* Arrow pointer.
* Text selection cursor.
* Resize indicators.
* Hand pointer.
* Busy indicator.
* Drag-and-drop indicators.

A matching cursor theme helps maintain visual consistency.

### 🖆 Download a Cursor Theme

Choose a maintained cursor theme repository.

For example, a macOS-inspired cursor theme can be obtained from:

<https://github.com/ful1e5/Bibata_Cursor>

Inspect the repository and its installation instructions.

### 🖆 Install the Cursor Theme

Use the project's documented installation procedure.

User-level cursor themes are commonly stored in:

```text
~/.icons/
```

or:

```text
~/.local/share/icons/
```

Verify the installed directory:

```bash
find ~/.icons ~/.local/share/icons -maxdepth 1 -type d 2>/dev/null
```

### 🖆 Apply the Cursor Theme

Open GNOME Tweaks:

```bash
gnome-tweaks
```

Navigate to Appearance.

Under Cursor, select the installed cursor theme.

Move the pointer across different interface elements to verify the change.

# 🗁 Configuring a macOS-Inspired Dock

### 🖆 Understand the Dock Layout

The macOS Dock is commonly positioned at the bottom of the screen.

A similar GNOME layout can be created using Ubuntu Dock or another compatible dock extension.

A typical configuration includes:

* Bottom placement.
* Centered icons.
* Moderate icon size.
* Intelligent auto-hide.
* Running application indicators.
* Favorites for frequently used applications.

### 🖆 Use Ubuntu Dock

Ubuntu Dock is commonly included in Ubuntu's GNOME desktop configuration.

Check its extension status:

```bash
gnome-extensions list
```

Look for:

```text
ubuntu-dock@ubuntu.com
```

If the extension is available, inspect its information:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

### 🖆 Configure Dock Position

Ubuntu Dock uses the `org.gnome.shell.extensions.dash-to-dock` schema on installations that provide it.

Inspect the schema:

```bash
gsettings list-schemas | grep dash-to-dock
```

Read the current position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Set the dock to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

### 🖆 Configure Dock Icon Size

Read the current icon size:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dash-max-icon-size
```

Set a smaller icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

The ideal size depends on display resolution and personal preference.

### 🖆 Enable Dock Auto-Hide

Inspect the relevant setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-fixed
```

Disable the fixed dock:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-fixed false
```

Inspect the available auto-hide setting:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep hide
```

The exact available keys depend on the installed Ubuntu Dock version.

Use GNOME Tweaks, Extension Manager, or the extension's preferences interface to configure additional auto-hide behavior.

### 🖆 Configure Dock Transparency

Some Ubuntu Dock versions provide transparency settings.

Inspect available keys:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock | grep -E 'transparency|background|alpha'
```

Use the extension's preferences interface to configure supported transparency options.

Avoid copying settings from a different extension version without verifying the schema.

### 🖆 Configure Favorite Applications

Pin frequently used applications to the dock.

For example:

1. Open the application grid.
2. Find the application.
3. Right-click its icon.
4. Select Add to Favorites when available.
5. Verify that the application appears in the dock.

Remove unnecessary favorites by using the dock's context menu.

### 🖆 Understand Dock Alternatives

If you want a different dock experience, you can explore:

* Dash to Dock.
* Plank.
* Other maintained GNOME-compatible dock extensions.

Do not run multiple dock implementations without understanding how they interact.

Multiple docks can create duplicated launchers and inconsistent window indicators.

# 🗁 Customizing the GNOME Top Panel

### 🖆 Understand the Top Panel

The macOS menu bar is positioned at the top of the display.

GNOME already provides a top panel containing:

* Activities or application indicators.
* Date and time.
* System status indicators.
* Quick Settings.

You can retain the GNOME panel and customize its appearance through compatible extensions.

### 🖆 Install a Panel Customization Extension

Open Extension Manager:

```bash
extension-manager
```

Search for a maintained extension that supports your GNOME Shell version.

Examples include:

* Just Perfection.
* Open Bar.
* Other compatible panel customization extensions.

Check the extension's compatibility and maintenance status before installing it.

### 🖆 Customize Panel Visibility

Some extensions allow you to:

* Hide the Activities indicator.
* Change panel element visibility.
* Modify panel spacing.
* Adjust panel height.
* Customize clock placement.
* Change panel background appearance.

Use the extension's preferences interface to configure the available options.

### 🖆 Configure Clock Appearance

Open GNOME Settings or use GNOME Tweaks where appropriate.

You can also inspect GNOME's clock settings through GSettings.

For example:

```bash
gsettings get org.gnome.desktop.interface clock-show-weekday
```

Enable weekday display:

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

Inspect additional clock settings:

```bash
gsettings list-keys org.gnome.desktop.interface | grep clock
```

Available keys depend on the installed GNOME version.

### 🖆 Configure Panel Transparency

Some panel customization extensions support:

* Transparent backgrounds.
* Dynamic transparency.
* Blur effects.
* Custom background colors.
* Different panel appearances for overview and desktop states.

Configure these effects through the extension's preferences.

Avoid installing multiple extensions that modify the same panel properties unless they are known to work together.

# 🗁 Moving Window Controls to the Left

### 🖆 Understand Window Button Placement

macOS traditionally places window controls on the left side of application title bars.

GNOME can use a similar layout.

The relevant setting is:

```text
org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Inspect the Current Layout

Run:

```bash
gsettings get org.gnome.desktop.wm.preferences button-layout
```

The result may look similar to:

```text
':minimize,maximize,close'
```

The colon separates the left and right sides of the title bar.

### 🖆 Move Window Buttons to the Left

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

This places the close, minimize, and maximize buttons on the left where supported by the window decoration.

### 🖆 Use a macOS-Inspired Button Order

A common arrangement is:

```text
close,minimize,maximize:
```

The exact visual appearance depends on the application and its window decoration implementation.

Some client-side decorated applications manage their own title bars and may ignore this setting.

### 🖆 Restore the Default Window Button Layout

To restore the system default:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

# 🗁 Applying macOS-Inspired Wallpapers

### 🖆 Choose a Suitable Wallpaper

A suitable wallpaper can significantly influence the overall desktop appearance.

Common styles include:

* Minimalist landscapes.
* Abstract gradients.
* Dark mountain scenery.
* Ocean and coastal photography.
* Soft geometric patterns.
* macOS-inspired color gradients.

Choose a wallpaper that complements the installed GTK and icon themes.

### 🖆 Organize Wallpaper Files

Create a wallpaper directory:

```bash
mkdir -p ~/Pictures/Wallpapers
```

Place downloaded wallpaper files in this directory.

For example:

```text
~/Pictures/Wallpapers/
├── landscape-dark.jpg
├── gradient-light.jpg
└── abstract-blue.jpg
```

### 🖆 Apply a Wallpaper Through GNOME Settings

1. Open Settings.
2. Navigate to Appearance.
3. Locate the Background section.
4. Select a built-in wallpaper or add an image.
5. Choose the desired image.
6. Verify the desktop appearance.

### 🖆 Apply a Wallpaper Through GSettings

Set the desktop background using a local image URI:

```bash
gsettings set org.gnome.desktop.background picture-uri 'file:///home/USER/Pictures/Wallpapers/landscape-dark.jpg'
```

Replace `USER` with your actual Linux username.

For the dark desktop background setting, inspect the available key:

```bash
gsettings list-keys org.gnome.desktop.background | grep picture-uri
```

If `picture-uri-dark` is available, it can be configured separately:

```bash
gsettings set org.gnome.desktop.background picture-uri-dark 'file:///home/USER/Pictures/Wallpapers/landscape-dark.jpg'
```

# 🗁 Configuring macOS-Inspired Fonts

### 🖆 Understand Typography

Typography affects the visual consistency of a customized desktop.

A macOS-inspired setup commonly uses clean sans-serif fonts with balanced spacing.

Possible alternatives include:

* Inter.
* Noto Sans.
* Cantarell.
* IBM Plex Sans.

These fonts provide a similar modern interface style without requiring proprietary system fonts.

### 🖆 Install Inter

Check whether the package is available:

```bash
apt search fonts-inter
```

If available, install it:

```bash
sudo apt install fonts-inter
```

Alternatively, download the font from its official project:

<https://github.com/rsms/inter>

### 🖆 Install Noto Fonts

Install the commonly available Noto Sans package:

```bash
sudo apt install fonts-noto-core
```

Additional Noto font packages can be installed when required for other scripts.

### 🖆 Apply the Interface Font

Open GNOME Tweaks:

```bash
gnome-tweaks
```

Navigate to Fonts.

Configure the available font categories:

* Interface Text.
* Document Text.
* Monospace Text.
* Legacy Window Titles.

Choose a font and size that remain readable across your display.

### 🖆 Refresh the Font Cache

After manually installing fonts, run:

```bash
fc-cache -f
```

Verify that the font is available:

```bash
fc-list | grep -i 'Inter'
```

# 🗁 Adding macOS-Inspired Visual Effects

### 🖆 Understand Blur and Transparency

macOS uses visual effects such as translucent surfaces and background blur.

GNOME can reproduce some similar effects through compatible Shell extensions.

Possible effects include:

* Translucent top panels.
* Blurred overview backgrounds.
* Transparent menus.
* Rounded visual elements.
* Subtle shadows.
* Dynamic panel backgrounds.

These effects depend on the GNOME Shell version, graphics stack, extension implementation, and session type.

### 🖆 Install Blur my Shell

Open Extension Manager:

```bash
extension-manager
```

Search for:

```text
Blur my Shell
```

Verify the extension's GNOME Shell compatibility.

Install and enable it.

### 🖆 Configure Blur Effects

Open Extension Manager.

1. Select Installed.
2. Find Blur my Shell.
3. Open its preferences.
4. Inspect the available blur sections.
5. Configure supported panel, overview, and application effects.
6. Apply the changes.
7. Verify the results.

Use moderate blur settings to avoid excessive visual effects.

### 🖆 Configure Window Appearance

Some visual extensions provide rounded corners, shadows, or additional window effects.

Before installing them, check:

* GNOME Shell compatibility.
* Wayland or X11 support.
* Maintenance status.
* Performance impact.
* Conflicts with other Shell extensions.

### 🖆 Keep Effects Consistent

A polished desktop generally uses a restrained visual style.

For example:

* Use one primary accent color.
* Keep dock transparency consistent with panel transparency.
* Avoid combining unrelated icon styles.
* Use subtle shadows.
* Avoid excessive blur.
* Keep text readable against translucent backgrounds.

# 🗁 Configuring Workspaces and Multitasking

### 🖆 Understand macOS-Style Workspace Navigation

macOS uses virtual desktops to organize applications and tasks.

GNOME provides workspaces as a built-in feature.

You can use workspaces to separate:

* Development tools.
* Browser windows.
* Communication applications.
* Documentation.
* Terminal sessions.

### 🖆 Enable Dynamic Workspaces

Inspect the current setting:

```bash
gsettings get org.gnome.mutter dynamic-workspaces
```

Enable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

Dynamic workspaces allow GNOME to manage workspace creation and removal automatically.

### 🖆 Configure Workspace Navigation

Common GNOME workspace shortcuts include:

| Shortcut | Action |
|---|---|
| Super + Page Up | Move to the workspace above |
| Super + Page Down | Move to the workspace below |
| Ctrl + Alt + Arrow | Navigate between workspaces on configurations that support it |
| Super + Tab | Switch applications |

Shortcut behavior can vary depending on the GNOME version and desktop configuration.

Inspect shortcuts under Settings → Keyboard.

### 🖆 Organize Applications by Workspace

A practical workspace layout could be:

| Workspace | Applications |
|---|---|
| Workspace 1 | Browser and documentation |
| Workspace 2 | Code editor and terminal |
| Workspace 3 | Communication tools |
| Workspace 4 | File manager and system utilities |

This arrangement creates a clean multitasking workflow.

# 🗁 Creating a Consistent macOS-Inspired Theme

### 🖆 Choose a Unified Color Scheme

Select a consistent color palette.

For example:

| Element | Suggested appearance |
|---|---|
| Desktop background | Dark blue or neutral gradient |
| GTK theme | WhiteSur Dark |
| Icon theme | WhiteSur |
| Cursor | Matching modern cursor pack |
| Dock | Dark translucent background |
| Top panel | Subtle transparent appearance |
| Accent color | Blue |
| Interface font | Inter |

The exact choices are subjective. The important point is consistency.

### 🖆 Configure Light and Dark Appearance

GNOME provides appearance settings that may include light and dark styles.

Open Settings:

```bash
gnome-control-center
```

Navigate to Appearance.

Select the desired style when the option is available.

Some GTK themes provide separate light and dark variants.

Applications using Libadwaita may follow the system appearance preference, but third-party themes may not control their appearance.

### 🖆 Verify Application Consistency

Open several applications:

* Files.
* Terminal.
* Settings.
* Text Editor.
* Browser.
* Code editor.

Check whether their interfaces use compatible:

* Background colors.
* Text colors.
* Icons.
* Fonts.
* Window decorations.
* Accent colors.

Some applications will retain their own appearance settings.

### 🖆 Verify Desktop Consistency

Inspect the entire desktop:

1. Check the top panel.
2. Check the dock.
3. Open the application grid.
4. Open the Files application.
5. Open Settings.
6. Open a terminal.
7. Switch workspaces.
8. Open and close several windows.

Make adjustments where visual inconsistencies are noticeable.

# 🗁 Saving and Restoring the Customization

### 🖆 Back Up Appearance Settings

Create a backup directory:

```bash
mkdir -p ~/gnome-customization-backup
```

Export interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ > ~/gnome-customization-backup/interface.ini
```

Export window manager settings:

```bash
dconf dump /org/gnome/desktop/wm/ > ~/gnome-customization-backup/window-manager.ini
```

Export background settings:

```bash
dconf dump /org/gnome/desktop/background/ > ~/gnome-customization-backup/background.ini
```

Export dock settings when the schema is available:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ > ~/gnome-customization-backup/dock.ini
```

These backups contain configuration values, not the actual theme, icon, wallpaper, or extension files.

### 🖆 Back Up GNOME Shell Extension Settings

Run:

```bash
dconf dump /org/gnome/shell/ > ~/gnome-customization-backup/gnome-shell.ini
```

This includes settings stored beneath the selected path.

### 🖆 Restore Appearance Settings

Restore interface settings:

```bash
dconf load /org/gnome/desktop/interface/ < ~/gnome-customization-backup/interface.ini
```

Restore window manager settings:

```bash
dconf load /org/gnome/desktop/wm/ < ~/gnome-customization-backup/window-manager.ini
```

Restore background settings:

```bash
dconf load /org/gnome/desktop/background/ < ~/gnome-customization-backup/background.ini
```

Restore dock settings:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ < ~/gnome-customization-backup/dock.ini
```

Restore extension settings only after the corresponding extensions are installed.

### 🖆 Restore Default Window Button Layout

Run:

```bash
gsettings reset org.gnome.desktop.wm.preferences button-layout
```

### 🖆 Restore Default Appearance Preferences

For individual settings, use:

```bash
gsettings reset SCHEMA_ID KEY
```

For all settings in a schema:

```bash
gsettings reset-recursively SCHEMA_ID
```

Do not reset entire GNOME configuration trees unless you intend to remove all custom settings in those trees.

# 🗁 Troubleshooting Customization Problems

### 🖆 GTK Theme Does Not Apply

Possible causes:

* Theme installed in an incorrect directory.
* Theme does not support the installed GTK version.
* Application uses Libadwaita.
* Theme installation was incomplete.
* Application caches its appearance.

Check installed themes:

```bash
ls ~/.themes ~/.local/share/themes 2>/dev/null
```

Reopen the affected application after changing its theme.

### 🖆 Icon Theme Does Not Apply

Check the installed icon directories:

```bash
ls ~/.icons ~/.local/share/icons 2>/dev/null
```

Verify the selected icon theme in GNOME Tweaks.

If the theme is missing, inspect the installer output and repeat the documented installation procedure.

### 🖆 Dock Is Missing

Inspect enabled extensions:

```bash
gnome-extensions list --enabled
```

Check whether Ubuntu Dock is installed:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

If it is installed but disabled:

```bash
gnome-extensions enable ubuntu-dock@ubuntu.com
```

### 🖆 Dock Settings Are Not Available

Check whether the schema exists:

```bash
gsettings list-schemas | grep dash-to-dock
```

If no matching schema exists, the expected extension may not be installed.

Do not attempt to set keys from an unavailable schema.

### 🖆 Panel or Blur Effects Are Broken

Disable the recently installed extension:

```bash
gnome-extensions disable EXTENSION_UUID
```

Inspect GNOME Shell logs:

```bash
journalctl -b --no-pager | grep -iE 'gnome-shell|extension|javascript'
```

Check the extension's compatibility with the installed GNOME Shell version.

### 🖆 Theme Looks Different Across Applications

Different applications may use different UI toolkits and rendering systems.

For example:

* GTK 3 applications use GTK 3 styling.
* GTK 4 applications use GTK 4 styling.
* Libadwaita applications follow their own design and appearance conventions.
* Qt applications use Qt styling.

A single GTK theme cannot guarantee identical styling across all applications.

# 🗁 Practical Exercises

### 🖆 Exercise: Prepare GNOME

Install GNOME Tweaks and Extension Manager.

Run:

```bash
gnome-shell --version
```

Record:

* Ubuntu version.
* GNOME Shell version.
* Session type.
* Installed GNOME Extensions.

### 🖆 Exercise: Install a GTK Theme

Choose a maintained macOS-inspired GTK theme.

Install it using the project's official instructions.

Apply the theme through GNOME Tweaks.

Open Files and Settings to inspect the result.

### 🖆 Exercise: Install an Icon Pack

Install a compatible icon theme.

Apply it through GNOME Tweaks.

Inspect the application grid and file manager.

### 🖆 Exercise: Customize the Dock

Set the dock position to the bottom:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Set the icon size:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 48
```

Add your frequently used applications to Favorites.

### 🖆 Exercise: Move Window Buttons

Run:

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:'
```

Open several windows and verify the result.

### 🖆 Exercise: Customize the Top Panel

Install a compatible panel customization extension.

Configure its available settings.

Verify that the panel remains readable and that system indicators continue to function.

### 🖆 Exercise: Apply a Matching Wallpaper

Choose a wallpaper that complements your theme.

Apply it through GNOME Settings.

Check both light and dark appearance modes if supported by your configuration.

### 🖆 Exercise: Configure Workspace Navigation

Enable dynamic workspaces:

```bash
gsettings set org.gnome.mutter dynamic-workspaces true
```

Open several applications and organize them into separate workspaces.

### 🖆 Exercise: Back Up the Configuration

Export the desktop settings:

```bash
dconf dump /org/gnome/desktop/interface/ > ~/gnome-customization-backup/interface.ini
```

Export Shell settings:

```bash
dconf dump /org/gnome/shell/ > ~/gnome-customization-backup/gnome-shell.ini
```

Inspect both backup files.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of a GTK theme?
2. What is the difference between a GTK theme and a GNOME Shell theme?
3. What does an icon theme customize?
4. Which application provides additional GNOME appearance settings?
5. What is Extension Manager used for?
6. Where are user-installed themes commonly stored?
7. Where are user-installed icon themes commonly stored?
8. What does Ubuntu Dock provide?
9. Which GSettings schema is commonly used by Ubuntu Dock?
10. How can you move Ubuntu Dock to the bottom?
11. How can you change the dock icon size?
12. Which GSettings key controls window button placement?
13. How can you move window buttons to the left?
14. What is the purpose of a cursor theme?
15. Why might a Libadwaita application ignore a traditional GTK theme?
16. What is the purpose of Blur my Shell?
17. How can you enable dynamic workspaces?
18. Which command exports Dconf settings?
19. Why should extension settings be backed up separately from extension source files?
20. Why should you verify extension compatibility before installing it?

### 🖆 Answers

1. It controls the appearance of supported GTK application interfaces.
2. GTK themes style applications, while GNOME Shell themes style the desktop shell.
3. Application, file, folder, and system icons.
4. GNOME Tweaks.
5. It provides a graphical interface for managing GNOME Extensions.
6. Commonly `~/.themes/` or `~/.local/share/themes/`.
7. Commonly `~/.icons/` or `~/.local/share/icons/`.
8. An application launcher and running application dock.
9. `org.gnome.shell.extensions.dash-to-dock`.
10. Set `dock-position` to `BOTTOM`.
11. Set `dash-max-icon-size` to the desired supported size.
12. `org.gnome.desktop.wm.preferences button-layout`.
13. Set the button layout to `close,minimize,maximize:`.
14. It changes the appearance of the mouse pointer.
15. Libadwaita uses its own appearance conventions and does not necessarily follow traditional third-party GTK theme settings.
16. It adds blur effects to supported GNOME Shell elements.
17. Set `org.gnome.mutter dynamic-workspaces` to `true`.
18. `dconf dump`.
19. They represent different data: configuration values and installed extension code.
20. Incompatible extensions can fail or cause desktop instability.

# 🗁 Key Takeaways

* A macOS-inspired GNOME desktop is created by combining several independent customization components.
* GTK themes customize compatible application interfaces.
* Icon and cursor themes provide a consistent visual identity.
* Ubuntu Dock can be positioned and styled to resemble a bottom-centered dock.
* GNOME Shell extensions provide additional panel and visual effects.
* Window controls can be moved to the left through GSettings.
* GNOME workspaces provide useful multitasking capabilities.
* Libadwaita applications may not follow traditional GTK themes.
* Extension compatibility depends on the GNOME Shell version.
* Dconf backups make it easier to reproduce or restore desktop configuration.

# 🗁 Further Reading

* [GNOME Tweaks](https://apps.gnome.org/Tweaks/)
* [GNOME Extensions](https://extensions.gnome.org/)
* [Extension Manager](https://github.com/mjakeman/extension-manager)
* [WhiteSur GTK Theme](https://github.com/vinceliuice/WhiteSur-gtk-theme)
* [WhiteSur Icon Theme](https://github.com/vinceliuice/WhiteSur-icon-theme)
* [Bibata Cursor](https://github.com/ful1e5/Bibata_Cursor)
* [Blur my Shell](https://github.com/aunetx/blur-my-shell)
* [GNOME Shell Extensions Guide](https://gjs.guide/extensions/)
* [GNOME Documentation](https://www.gnome.org/)
