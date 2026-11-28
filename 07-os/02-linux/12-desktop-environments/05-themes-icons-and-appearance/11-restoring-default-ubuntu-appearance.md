# Restoring Default Ubuntu Appearance

Ubuntu's GNOME desktop allows extensive customization through GTK themes, GNOME Shell themes, icon packs, cursor themes, fonts, extensions, and desktop settings.

Sometimes a custom theme may cause visual problems, inconsistent application appearances, missing icons, or unexpected desktop behavior. You may also simply want to return to Ubuntu's original appearance.

This guide explains how to restore the default Ubuntu appearance without unnecessarily resetting your entire desktop configuration.

# 🗁 Understanding What Needs to Be Restored

Ubuntu's appearance consists of several independent settings.

| Component | What to restore |
|---|---|
| GTK application theme | Default GTK theme |
| GNOME Shell theme | Default GNOME Shell styling |
| Icon theme | Default Ubuntu icon theme |
| Cursor theme | Default cursor theme |
| Fonts | Default interface and document fonts |
| Color scheme | Default light or dark appearance |
| Wallpaper | Default Ubuntu wallpaper |
| GNOME extensions | Disable extensions that modify appearance |
| Dock | Restore default Ubuntu Dock settings |

You do not need to reset every component if only one part of your desktop is experiencing problems.

# 🗁 Restore the Default Appearance Using GNOME Tweaks

GNOME Tweaks provides a graphical interface for changing several appearance settings.

**STEP 1: OPEN GNOME TWEAKS**

Open the Applications menu and search for:

```text
GNOME Tweaks
```

If it is not installed, run:

```bash
sudo apt update
sudo apt install -y gnome-tweaks
```

**STEP 2: RESTORE THE DEFAULT APPLICATION THEME**

1. Open GNOME Tweaks.
2. Select Appearance.
3. Find the Applications option.
4. Select the default Ubuntu theme available on your installation.

Ubuntu's default theme commonly uses Yaru variants, such as:

```text
Yaru
Yaru-dark
```

The exact available names depend on the installed Ubuntu release and theme packages.

**STEP 3: RESTORE THE DEFAULT ICON THEME**

Under the Appearance section:

1. Find Icons.
2. Select the default Ubuntu icon theme, commonly `Yaru`.

**STEP 4: RESTORE THE DEFAULT CURSOR THEME**

Under the same section:

1. Find Cursor.
2. Select the default cursor theme available on your system.

Ubuntu installations commonly provide the `Yaru` cursor theme.

**STEP 5: RESTORE THE DEFAULT GNOME SHELL THEME**

If you previously enabled a custom GNOME Shell theme through the User Themes extension:

1. Open GNOME Tweaks.
2. Select Appearance.
3. Under Shell, select the default theme if the option is available.
4. Alternatively, disable the User Themes extension to return to the default Shell styling.

The Shell option may not be available unless the User Themes extension is installed and enabled.

# 🗁 Restore Default Appearance Using gsettings

GNOME stores many desktop preferences through GSettings.

You can use the `gsettings` command to inspect and restore individual appearance settings.

**STEP 1: CHECK CURRENT SETTINGS**

Check the current GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Check the current icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Check the current cursor theme:

```bash
gsettings get org.gnome.desktop.interface cursor-theme
```

Check the current color scheme:

```bash
gsettings get org.gnome.desktop.interface color-scheme
```

**STEP 2: RESTORE DEFAULT THEME VALUES**

Ubuntu commonly uses Yaru for its default application and icon themes.

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
gsettings set org.gnome.desktop.interface cursor-theme 'Yaru'
```

These commands assume that the corresponding Yaru theme resources are installed.

If your Ubuntu release uses different default theme names, select the appropriate values for that installation.

**STEP 3: RESTORE THE DEFAULT COLOR SCHEME**

To follow the desktop's standard light appearance:

```bash
gsettings set org.gnome.desktop.interface color-scheme 'default'
```

The `default` value represents the standard color scheme preference. It does not necessarily force every application into light mode if the application has its own appearance settings.

# 🗁 Restore Default Fonts

Custom fonts can make Ubuntu's interface look inconsistent or difficult to read.

GNOME stores several font preferences in the desktop interface schema.

Inspect the current font settings:

```bash
gsettings get org.gnome.desktop.interface font-name
gsettings get org.gnome.desktop.interface document-font-name
gsettings get org.gnome.desktop.interface monospace-font-name
```

Restore commonly used Ubuntu defaults:

```bash
gsettings reset org.gnome.desktop.interface font-name
gsettings reset org.gnome.desktop.interface document-font-name
gsettings reset org.gnome.desktop.interface monospace-font-name
```

Resetting these keys returns them to their schema defaults. The actual fonts depend on the installed desktop configuration and Ubuntu release.

# 🗁 Restore the Default Wallpaper

You can restore the wallpaper through Ubuntu Settings.

1. Open Settings.
2. Select Appearance.
3. Open the Background section.
4. Select an available Ubuntu default wallpaper.

You can also inspect the current wallpaper URI:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

For the dark appearance wallpaper setting:

```bash
gsettings get org.gnome.desktop.background picture-uri-dark
```

To reset both settings to their schema defaults:

```bash
gsettings reset org.gnome.desktop.background picture-uri
gsettings reset org.gnome.desktop.background picture-uri-dark
```

The actual wallpaper depends on the wallpaper resources installed on your Ubuntu system.

# 🗁 Disable Custom GNOME Extensions

GNOME extensions can modify the top bar, dock, overview, panel, and other desktop elements.

If your desktop still looks different after restoring the themes, check the installed extensions.

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Disable a specific extension:

```bash
gnome-extensions disable extension-name@developer
```

Replace the example extension identifier with the actual identifier shown by the list command.

To disable all enabled user extensions:

```bash
gnome-extensions disable --all
```

This command disables extensions; it does not uninstall them.

You can enable an extension again when needed:

```bash
gnome-extensions enable extension-name@developer
```

Some Ubuntu desktop features are provided by system extensions. Avoid indiscriminately removing system extensions because they may provide important desktop functionality.

# 🗁 Restore Ubuntu Dock Settings

Ubuntu Dock settings are stored separately from GTK and GNOME Shell theme preferences.

Inspect the current dock configuration:

```bash
gsettings list-recursively org.gnome.shell.extensions.dash-to-dock
```

To restore the dock schema's default values:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This resets the settings stored under that path, including custom dock position, size, visibility, and other preferences.

It does not uninstall the Ubuntu Dock extension.

# 🗁 Remove Custom Themes and Icon Packs

If you no longer need custom themes, you can remove them from your personal theme directories.

Inspect installed user themes:

```bash
ls ~/.themes/
ls ~/.local/share/themes/
```

Inspect installed user icon themes:

```bash
ls ~/.local/share/icons/
```

Remove a specific custom theme:

```bash
rm -rf ~/.local/share/themes/Example-Theme
```

Remove a specific custom icon theme:

```bash
rm -rf ~/.local/share/icons/Example-Icons
```

Replace the example directory names with the actual theme names.

Be careful with `rm -rf`. Verify the exact directory before executing the command.

Do not delete system theme directories such as `/usr/share/themes/` or `/usr/share/icons/` indiscriminately. They may contain resources required by Ubuntu and installed applications.

# 🗁 Reset All GNOME Settings

If individual changes do not resolve the problem, you can reset the GNOME configuration database.

First, back up your current configuration:

```bash
dconf dump / > ~/dconf-backup.ini
```

To restore the configuration later:

```bash
dconf load / < ~/dconf-backup.ini
```

If you intentionally want to reset all settings stored in the user's dconf database:

```bash
dconf reset -f /
```

This is a broad reset. It can remove many personal desktop preferences, including settings unrelated to appearance.

It does not reinstall GNOME, remove installed applications, or delete your personal files. It also does not automatically remove installed themes or extensions.

Use this only when a complete settings reset is actually necessary.

# 🗁 Apply Changes and Restart the Session

Some appearance changes apply immediately. Others may require restarting an application or starting a new desktop session.

For a reliable refresh:

1. Close affected applications.
2. Log out of Ubuntu.
3. Log back in.
4. Check the appearance of the desktop and applications.

On an X11 session, `Alt + F2`, followed by `r`, can restart GNOME Shell on supported GNOME versions.

This restart method is not available in a Wayland session. Logging out and back in is the appropriate alternative.

# 🗁 Verify the Restored Appearance

After restoring the default settings, inspect the main appearance values:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface cursor-theme
gsettings get org.gnome.desktop.interface color-scheme
```

Check enabled extensions:

```bash
gnome-extensions list --enabled
```

Open several applications and verify:

* Application windows use the expected default appearance.
* Icons are displayed correctly.
* The mouse cursor uses the expected theme.
* GNOME Shell uses its standard appearance.
* The dock and top bar behave normally.
* Fonts are readable and consistent.

# 🗁 Common Problems During Restoration

| Problem | Possible reason | Solution |
|---|---|---|
| Yaru is not available in GNOME Tweaks | Theme package is missing | Check installed Yaru packages |
| GTK applications retain custom styling | Application is using another toolkit or theme mechanism | Inspect its toolkit and appearance settings |
| GNOME Shell remains customized | User Themes extension is enabled | Disable the extension |
| Dock settings remain customized | Dock configuration is stored separately | Reset the Dash to Dock settings |
| Icons do not return to default | Custom icon theme remains selected | Restore the default icon theme |
| Wallpaper does not change | Wallpaper resource or URI is unavailable | Choose an installed wallpaper through Settings |
| Some applications remain dark | Application-specific appearance preference | Change the application's own appearance setting |
| Desktop changes are not visible | Application or session has not refreshed | Restart the application or log out and back in |

# 🗁 Practical Restoration Checklist

* [ ] Restore the default GTK application theme.
* [ ] Restore the default icon theme.
* [ ] Restore the default cursor theme.
* [ ] Restore the default GNOME Shell appearance.
* [ ] Reset custom fonts if necessary.
* [ ] Restore the default color scheme.
* [ ] Select an Ubuntu default wallpaper.
* [ ] Disable unwanted appearance extensions.
* [ ] Restore Ubuntu Dock settings if necessary.
* [ ] Remove unused custom themes and icon packs.
* [ ] Log out and log back in.
* [ ] Verify the appearance across multiple applications.

# 🗁 Knowledge Check

1. Which tool provides a graphical interface for restoring GTK and icon themes?
2. What does `gsettings reset` do?
3. Why should you avoid deleting everything inside `/usr/share/themes/`?
4. How can you disable all enabled user extensions?
5. Where are Ubuntu Dock preferences stored?
6. What is the purpose of backing up dconf settings before a reset?
7. Why does restarting GNOME Shell with `Alt + F2` and `r` not work in Wayland?

# 🗁 Key Takeaways

* Ubuntu appearance settings are distributed across multiple GNOME components.
* GNOME Tweaks is useful for restoring GTK, icon, cursor, and Shell theme selections.
* GSettings and dconf allow precise control over desktop preferences.
* GNOME extensions and Ubuntu Dock settings may need separate restoration.
* Removing custom themes is different from resetting desktop settings.
* A complete dconf reset should be treated as a last resort because it affects more than appearance.
* Logging out and back in provides a reliable way to refresh the desktop session.
