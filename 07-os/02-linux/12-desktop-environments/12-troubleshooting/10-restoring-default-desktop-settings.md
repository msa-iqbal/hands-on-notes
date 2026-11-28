# Restoring Default Desktop Settings

GNOME provides several ways to customize the desktop environment, including themes, icons, fonts, keyboard shortcuts, window behavior, panels, extensions, notifications, and system preferences.

Over time, these customizations can cause unexpected behavior. A theme may break the interface, an extension may interfere with GNOME Shell, or several configuration changes may make the desktop difficult to use.

Restoring default desktop settings means returning selected or broader parts of the desktop configuration to their original state.

The appropriate recovery method depends on the problem:

* Reset one setting when only a single preference is incorrect.
* Reset an extension when its configuration causes problems.
* Restore default appearance when themes, icons, or fonts are incorrect.
* Reset selected GNOME configuration directories when multiple related preferences are broken.
* Create a fresh user profile when the existing profile has widespread configuration problems.

This document explains these approaches, how to back up existing settings, and how to recover an Ubuntu GNOME desktop without unnecessarily reinstalling the operating system.

### 🖆 What Does Restoring Default Settings Mean?

Restoring defaults does not always mean returning the entire desktop to its original installation state.

GNOME configuration is distributed across multiple locations and systems.

| Configuration area | Examples |
|---|---|
| GNOME interface | Fonts, icons, themes, color scheme |
| GNOME Shell | Top bar, overview, Shell behavior |
| Window management | Focus mode, workspace behavior |
| Keyboard | Keyboard layout and shortcuts |
| Mouse and touchpad | Pointer and gesture preferences |
| GNOME extensions | Dock, panel, and customization settings |
| Application preferences | Files, Terminal, Text Editor settings |
| User appearance | Wallpapers and desktop icons |
| System configuration | Display manager and login settings |

A targeted reset restores only the selected configuration area.

A complete user-profile reset is much broader and can affect application preferences and other personal configuration.

### 🖆 Understand the Main Configuration Locations

GNOME and Ubuntu store configuration in several locations.

| Location | Purpose |
|---|---|
| `~/.config/` | User application and desktop configuration |
| `~/.local/share/` | User application data and extension-related data |
| `~/.cache/` | Temporary application and desktop cache |
| `~/.themes/` | User-installed themes |
| `~/.icons/` | User-installed icon and cursor themes |
| `~/.local/share/themes/` | Themes installed in the user data directory |
| `~/.local/share/icons/` | Icons installed in the user data directory |
| `~/.local/share/gnome-shell/` | User-level GNOME Shell extension data |
| `~/.config/dconf/` | User dconf database |

Not every GNOME setting is stored in a separate file under `~/.config/`. Many desktop preferences are managed through GSettings and dconf.

Avoid deleting these directories indiscriminately. They may contain application data, customizations, and configuration unrelated to the problem.

# 🗁 Backing Up Before Restoring Defaults

### 🖆 Why a Backup Is Important

A backup allows you to recover custom settings if a reset removes something you still need.

Before performing a broad reset, preserve:

* GNOME interface preferences.
* GNOME Shell preferences.
* Extension settings.
* Theme and icon configurations.
* Application configuration.
* Important desktop files and personal data.

### 🖆 Create a Backup Directory

Create a timestamped backup directory:

```bash
BACKUP_DIR="$HOME/gnome-backup-$(date +%Y%m%d-%H%M%S)"

mkdir -p "$BACKUP_DIR"

echo "$BACKUP_DIR"
```

The variable stores the backup location for subsequent commands in the same terminal session.

### 🖆 Back Up dconf Configuration

Export the complete user dconf configuration:

```bash
dconf dump / > "$BACKUP_DIR/dconf-backup.ini"
```

This preserves the user's stored dconf values.

It does not back up installed applications, extension files, themes, or every application configuration file.

### 🖆 Back Up Important User Directories

Create an archive of common desktop configuration locations:

```bash
tar -czf "$BACKUP_DIR/desktop-config.tar.gz" \
    -C "$HOME" \
    .config \
    .local/share/gnome-shell \
    .themes \
    .icons
```

Some listed directories may not exist. If so, adjust the archive command to include only directories that are present.

For a more controlled backup, inspect the directories first:

```bash
ls -ld \
    ~/.config \
    ~/.local/share/gnome-shell \
    ~/.themes \
    ~/.icons
```

### 🖆 Verify the Backup

List the backup files:

```bash
ls -lh "$BACKUP_DIR"
```

Inspect the archive:

```bash
tar -tzf "$BACKUP_DIR/desktop-config.tar.gz" | head -30
```

Inspect the dconf backup:

```bash
head -30 "$BACKUP_DIR/dconf-backup.ini"
```

Keep the backup outside any directory that will be reset.

# 🗁 Restoring Default GNOME Interface Settings

### 🖆 Reset the Interface Schema

The primary GNOME interface schema is:

```text
org.gnome.desktop.interface
```

Reset all user-stored values under its corresponding dconf directory:

```bash
dconf reset -f /org/gnome/desktop/interface/
```

This restores settings such as:

* GTK theme preference.
* Icon theme preference.
* Cursor theme preference.
* Font preferences.
* Clock display preferences.
* Color scheme preference.
* Other interface-related options.

The exact settings depend on the installed GNOME version.

### 🖆 Reset Window Manager Preferences

GNOME window-manager preferences commonly use:

```text
org.gnome.desktop.wm.preferences
```

Reset the corresponding configuration directory:

```bash
dconf reset -f /org/gnome/desktop/wm/preferences/
```

This may restore preferences related to:

* Window focus behavior.
* Window titlebar actions.
* Window placement.
* Mouse button behavior.
* Other window-management options.

### 🖆 Reset GNOME Mutter Preferences

Mutter is GNOME's window manager and compositor.

Its settings are commonly stored under:

```text
/org/gnome/mutter/
```

Reset the directory:

```bash
dconf reset -f /org/gnome/mutter/
```

This can affect compositor and workspace-related preferences.

Because Mutter settings can influence display and window behavior, use this reset only when the affected configuration is relevant to the problem.

### 🖆 Reset GNOME Desktop Preferences

The general GNOME desktop schema uses:

```text
org.gnome.desktop
```

Its configuration includes several subdirectories for:

* Background.
* Screensaver.
* Notifications.
* Input devices.
* Accessibility.
* Session preferences.
* Other desktop features.

A broad reset of this directory can affect many unrelated preferences.

Use targeted directory resets whenever possible.

# 🗁 Restoring the Default Ubuntu Dock

### 🖆 Understand Ubuntu Dock Configuration

Ubuntu Dock is based on the Dash to Dock GNOME Shell extension.

Its common configuration path is:

```text
/org/gnome/shell/extensions/dash-to-dock/
```

The Dock settings may include:

* Dock position.
* Icon size.
* Autohide behavior.
* Intellihide behavior.
* Background transparency.
* Running application indicators.
* Monitor placement.
* Click behavior.

### 🖆 Back Up Dock Preferences

Export the Dock configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ \
    > ~/dash-to-dock-backup.dconf
```

### 🖆 Reset Dock Preferences

Run:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

This removes user-stored preferences under the Dock configuration path.

It does not uninstall Ubuntu Dock.

### 🖆 Restore the Dock Backup

If you need to recover the previous configuration:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ \
    < ~/dash-to-dock-backup.dconf
```

### 🖆 Verify Dock Behavior

Inspect the resulting configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/
```

Some settings may not appear because they are using their schema defaults.

If the Dock does not reflect the expected behavior, restart the relevant session or disable and re-enable the extension.

# 🗁 Restoring Default GNOME Shell Settings

### 🖆 Understand GNOME Shell Configuration

GNOME Shell provides the desktop interface, including:

* Top bar.
* Activities Overview.
* Application grid.
* System menus.
* Workspaces.
* Shell extensions.

Its main settings schema is:

```text
org.gnome.shell
```

Its corresponding dconf path is:

```text
/org/gnome/shell/
```

### 🖆 Back Up GNOME Shell Preferences

Run:

```bash
dconf dump /org/gnome/shell/ \
    > ~/gnome-shell-backup.dconf
```

### 🖆 Reset GNOME Shell Preferences

Run:

```bash
dconf reset -f /org/gnome/shell/
```

This is a broad operation.

It can reset Shell preferences and extension-related configuration stored beneath this path. It may therefore affect multiple extensions, not just the core Shell interface.

Use it only when you intend to reset the entire configuration subtree.

### 🖆 Restore GNOME Shell Preferences

Restore the backup:

```bash
dconf load /org/gnome/shell/ \
    < ~/gnome-shell-backup.dconf
```

### 🖆 Restart the Desktop Session

After resetting Shell preferences, log out and log back in if the affected components do not reload automatically.

On an X11 session, GNOME Shell may be reloaded using `Alt + F2`, then `r`, then Enter.

This reload method is not supported on Wayland.

# 🗁 Restoring Default Themes and Icons

### 🖆 Reset GTK Theme Preference

Inspect the current theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Reset the preference:

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
```

### 🖆 Reset Icon Theme Preference

Run:

```bash
gsettings reset org.gnome.desktop.interface icon-theme
```

### 🖆 Reset Cursor Theme Preference

Run:

```bash
gsettings reset org.gnome.desktop.interface cursor-theme
```

### 🖆 Reset Font Preferences

Reset the interface font:

```bash
gsettings reset org.gnome.desktop.interface font-name
```

Reset the document font:

```bash
gsettings reset org.gnome.desktop.interface document-font-name
```

Reset the monospace font:

```bash
gsettings reset org.gnome.desktop.interface monospace-font-name
```

### 🖆 Understand the Difference Between Resetting and Uninstalling Themes

Resetting a theme preference does not remove the theme files.

For example, resetting the GTK theme preference does not uninstall a theme stored under:

```text
~/.themes/
```

or:

```text
~/.local/share/themes/
```

Likewise, resetting the icon theme does not remove installed icon packs.

If you want to remove a custom theme, inspect its installation location and remove only the specific theme directory.

### 🖆 Restore Ubuntu's Default Appearance

On Ubuntu installations using the standard Yaru theme, you can explicitly select the theme:

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru'
```

Select the standard icon theme:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'Yaru'
```

The exact theme names depend on the installed Ubuntu release and available theme packages.

For the schema-defined defaults instead, use `gsettings reset` rather than assuming that a particular theme name is universal.

# 🗁 Restoring Default Wallpapers and Desktop Appearance

### 🖆 Reset the Background Picture

GNOME background settings commonly use:

```text
org.gnome.desktop.background
```

Inspect the current picture URI:

```bash
gsettings get org.gnome.desktop.background picture-uri
```

Reset the light-mode picture preference:

```bash
gsettings reset org.gnome.desktop.background picture-uri
```

Reset the dark-mode picture preference:

```bash
gsettings reset org.gnome.desktop.background picture-uri-dark
```

The active wallpaper depends on the desktop's appearance mode and the available background configuration.

### 🖆 Reset Background Display Options

Inspect the available keys:

```bash
gsettings list-keys org.gnome.desktop.background
```

Reset an individual option:

```bash
gsettings reset org.gnome.desktop.background KEY
```

Replace `KEY` with an existing key from the schema.

### 🖆 Understand Desktop Icons

Desktop icons on Ubuntu may be provided by an extension or a desktop component rather than GNOME Shell itself.

Depending on the Ubuntu release, desktop icon functionality may use an extension such as Desktop Icons NG.

Resetting GNOME background settings does not necessarily reset desktop icon layout or extension preferences.

Inspect installed extensions:

```bash
gnome-extensions list
```

Identify the extension responsible for desktop icons before changing its configuration.

# 🗁 Restoring Default GNOME Extension Settings

### 🖆 Identify Installed Extensions

List installed extensions:

```bash
gnome-extensions list
```

Show enabled extensions:

```bash
gnome-extensions list --enabled
```

Show disabled extensions:

```bash
gnome-extensions list --disabled
```

### 🖆 Disable a Problematic Extension

Use:

```bash
gnome-extensions disable EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

For example, an extension UUID may look like:

```text
example-extension@example.com
```

Disabling an extension helps determine whether it is responsible for a desktop problem.

### 🖆 Reset an Extension's Configuration

Identify the extension's schema and dconf path.

For a dedicated dconf directory, inspect its values:

```bash
dconf dump /org/gnome/shell/extensions/EXTENSION/
```

Reset the extension configuration:

```bash
dconf reset -f /org/gnome/shell/extensions/EXTENSION/
```

Replace `EXTENSION` with the actual directory name.

Not all extensions use the same storage layout. Verify the path before resetting it.

### 🖆 Re-enable the Extension

After testing or resetting its preferences:

```bash
gnome-extensions enable EXTENSION_UUID
```

If the extension still behaves incorrectly, check its compatibility with the installed GNOME version and inspect system logs.

### 🖆 Reset Extension Settings Without Removing Extensions

A configuration reset and an extension uninstall are different operations.

| Operation | Result |
|---|---|
| Disable extension | Stops the extension from running |
| Reset extension settings | Removes stored custom preferences |
| Re-enable extension | Starts the extension again |
| Uninstall extension | Removes the extension package or user-installed files |

Use the least destructive operation that addresses the problem.

# 🗁 Restoring Default Settings Through GNOME Tweaks

### 🖆 What GNOME Tweaks Can Manage

GNOME Tweaks provides a graphical interface for selected desktop preferences.

Depending on the installed version, it can manage:

* Appearance.
* Fonts.
* Keyboard and mouse behavior.
* Window titlebar actions.
* Startup applications.
* GNOME Shell extensions.

It does not provide a universal factory-reset function for the complete desktop.

### 🖆 Inspect Appearance Settings

Open GNOME Tweaks:

```bash
gnome-tweaks
```

If it is not installed on Ubuntu:

```bash
sudo apt update
sudo apt install gnome-tweaks
```

Open the Appearance section and select an installed default-compatible theme, icon theme, and cursor theme.

### 🖆 Restore Font Preferences

Open the Fonts section and inspect:

* Interface Text.
* Document Text.
* Monospace Text.
* Legacy Window Titles.

Select the appropriate defaults for the installed desktop.

### 🖆 Restore Window Preferences

Open the Windows section and inspect titlebar and window behavior options.

Restore only the preferences that are causing problems.

### 🖆 Manage Extensions

Open the Extensions section to disable extensions that may be interfering with the desktop.

For detailed extension configuration and troubleshooting, use the dedicated extension-management tools.

# 🗁 Resetting the User dconf Database

### 🖆 Understand the User dconf Database

The user dconf database is commonly stored at:

```text
~/.config/dconf/user
```

It contains persistent user configuration managed by dconf.

Removing or replacing this database is much broader than resetting one schema or directory.

It can reset many GNOME and application preferences simultaneously.

### 🖆 Back Up the Database

First, create a backup:

```bash
mkdir -p ~/gnome-recovery-backup

cp ~/.config/dconf/user \
    ~/gnome-recovery-backup/dconf-user-backup
```

If the file does not exist, there may be no user database to copy.

### 🖆 Prefer a Full dconf Reset Over Manual Database Deletion

The supported dconf reset operation is:

```bash
dconf reset -f /
```

This resets user-stored dconf values throughout the configuration database.

It is a broad reset and can affect many applications and desktop preferences.

Use this only when you deliberately want to reset the entire user dconf configuration.

Do not manually delete the database while GNOME applications or services are actively using it.

### 🖆 Restore the Database Backup

If you need to recover the original database, first log out of the graphical session and ensure that processes using the database are no longer active.

From a separate recovery session, restore the backup:

```bash
mkdir -p ~/.config/dconf

cp ~/gnome-recovery-backup/dconf-user-backup \
    ~/.config/dconf/user
```

The backup should be restored to the same user's configuration directory.

Log back into the desktop and verify the settings.

For most troubleshooting cases, restoring a specific dconf directory is safer than replacing the entire database.

# 🗁 Creating a Fresh GNOME User Profile

### 🖆 When a New Profile Is Useful

A new user profile is useful when:

* Many unrelated desktop settings are broken.
* GNOME behaves incorrectly only for one user.
* The existing dconf configuration is severely inconsistent.
* Application preferences are interfering with desktop behavior.
* You want to determine whether the problem is user-specific or system-wide.

A new profile provides a clean environment without reinstalling Ubuntu.

### 🖆 Create a Test User

Create a temporary user:

```bash
sudo adduser gnome-test
```

Follow the prompts to create the account.

If administrative privileges are not needed, do not add the account to the `sudo` group.

### 🖆 Log Into the New User

Log out of the current session.

At the login screen:

1. Select the new user.
2. Enter its password.
3. Start the GNOME session.
4. Test the desktop behavior.

A new user normally receives fresh user-level GNOME settings.

### 🖆 Compare Both Profiles

Check whether the same problem occurs in the new account.

| Result | Likely area to investigate |
|---|---|
| Problem disappears | Original user's configuration or application data |
| Problem remains | System-wide configuration, drivers, packages, or desktop components |
| Problem appears only after enabling an extension | Extension compatibility or extension settings |
| Problem appears only in one application | Application-specific configuration |

This comparison is useful for narrowing down the source of a problem.

### 🖆 Remove the Temporary User

After testing and preserving any useful diagnostic information:

```bash
sudo deluser --remove-home gnome-test
```

This removes the temporary account and its home directory.

Use the command only after confirming that the account contains no data you need.

# 🗁 Restoring Desktop Configuration Selectively

### 🖆 Reset Only the Affected Configuration Area

A targeted reset is generally the best recovery approach.

Examples:

Reset interface preferences:

```bash
dconf reset -f /org/gnome/desktop/interface/
```

Reset window-manager preferences:

```bash
dconf reset -f /org/gnome/desktop/wm/preferences/
```

Reset background preferences:

```bash
dconf reset -f /org/gnome/desktop/background/
```

Reset Ubuntu Dock preferences:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

Reset GNOME Shell preferences:

```bash
dconf reset -f /org/gnome/shell/
```

These commands affect different configuration areas. Do not execute all of them automatically as a universal repair procedure.

### 🖆 Inspect Configuration Before Resetting

Use `dconf dump` to inspect a directory:

```bash
dconf dump /org/gnome/desktop/interface/
```

Use `gsettings` to inspect individual settings:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Then inspect a specific key:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

This helps identify the smallest configuration area that needs recovery.

### 🖆 Avoid Resetting System-Wide Configuration

User-level resets do not automatically repair every system-wide problem.

System-wide configuration may be stored under locations such as:

```text
/etc/dconf/
```

These files may be managed by the operating system or administrator.

Do not delete or overwrite system configuration files simply because a user-level preference is incorrect.

# 🗁 Applying and Verifying Restored Settings

### 🖆 Verify the Configuration Values

After a reset, inspect the affected settings:

```bash
gsettings get org.gnome.desktop.interface gtk-theme

gsettings get org.gnome.desktop.interface icon-theme

gsettings get org.gnome.desktop.interface cursor-theme
```

Compare the effective values with their schema defaults:

```bash
gsettings get-default org.gnome.desktop.interface gtk-theme

gsettings get-default org.gnome.desktop.interface icon-theme

gsettings get-default org.gnome.desktop.interface cursor-theme
```

### 🖆 Restart the Affected Component

Many changes apply immediately.

If a desktop component does not reflect the restored settings:

* Close and reopen the affected application.
* Disable and re-enable the affected extension.
* Restart the relevant user service when appropriate.
* Log out and log back in when a fresh desktop session is required.

### 🖆 Verify the Desktop Appearance

Check:

* GTK theme.
* Icon theme.
* Cursor theme.
* Fonts.
* Wallpaper.
* Dock position and behavior.
* Top bar appearance.
* Application grid.
* Window focus behavior.
* Keyboard shortcuts.
* Extension status.

### 🖆 Verify Desktop Logs

If the problem continues, inspect GNOME Shell logs:

```bash
journalctl -b /usr/bin/gnome-shell
```

You can also search the current boot for relevant messages:

```bash
journalctl -b | grep -iE 'gnome-shell|extension|gsettings|dconf'
```

Use the logs to identify errors rather than repeatedly resetting unrelated settings.

# 🗁 Common Mistakes to Avoid

### 🖆 Resetting Everything for a Small Problem

Resetting the entire dconf database because one theme preference is incorrect can remove many useful customizations.

Prefer:

```bash
gsettings reset SCHEMA KEY
```

or a narrowly scoped dconf directory reset.

### 🖆 Assuming Every Default Is the Ubuntu Default

A schema default is not necessarily identical to the appearance or configuration used by every Ubuntu release.

Ubuntu may customize GNOME through packages, extensions, and system configuration.

Use the appropriate Ubuntu theme and extension configuration when you specifically want Ubuntu's default desktop appearance.

### 🖆 Deleting Configuration Directories Without a Backup

Deleting `~/.config/` can affect many applications beyond GNOME.

It may remove:

* Terminal preferences.
* Editor configuration.
* Browser-related settings.
* Application-specific preferences.
* Desktop configuration.

Inspect and back up directories before changing them.

### 🖆 Confusing Extension Reset with Extension Removal

Resetting extension settings does not uninstall the extension.

Likewise, disabling an extension does not remove its stored configuration.

Choose the correct operation for the problem.

### 🖆 Forgetting System-Wide Policies

An administrator may lock a setting through dconf policies.

Resetting the user's value cannot override an enforced system policy.

Inspect the effective value and relevant system configuration when a setting refuses to change.

### 🖆 Ignoring Session Differences

Some GNOME settings behave differently depending on the session type.

Check the current session:

```bash
echo "$XDG_SESSION_TYPE"
```

The result is typically:

```text
wayland
```

or:

```text
x11
```

Use the appropriate session restart method when testing changes.

# 🗁 Recommended Recovery Strategy

### 🖆 Recovery Decision Tree

```mermaid
flowchart TD
    A[GNOME Desktop Problem] --> B{Is the Problem Limited to One Setting?}
    B -->|Yes| C[Reset Individual GSettings Key]
    B -->|No| D{Is It Related to an Extension?}
    D -->|Yes| E[Disable and Reset Extension]
    D -->|No| F{Is It Limited to Appearance?}
    F -->|Yes| G[Restore Theme, Icon and Font Preferences]
    F -->|No| H{Is It Limited to One Configuration Area?}
    H -->|Yes| I[Back Up and Reset Relevant dconf Directory]
    H -->|No| J{Does a New User Profile Work?}
    J -->|Yes| K[Investigate Original User Configuration]
    J -->|No| L[Investigate System-Wide Desktop Components]
```

### 🖆 Recommended Recovery Order

Follow this order when troubleshooting:

1. Identify the exact desktop behavior that is incorrect.
2. Determine whether the problem is caused by an application, extension, or GNOME preference.
3. Inspect the relevant schema, key, or configuration directory.
4. Back up the affected settings.
5. Reset the smallest relevant configuration area.
6. Restart the affected component if necessary.
7. Verify that the original problem is resolved.
8. Test with a fresh user profile if the problem persists.
9. Investigate system-wide configuration only when user-level recovery is insufficient.

This approach minimizes unnecessary changes and makes troubleshooting easier to reproduce.

# 🗁 Practical Exercises

### 🖆 Exercise: Back Up GNOME Configuration

Create a backup directory:

```bash
mkdir -p ~/gnome-recovery-backup
```

Export the interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ \
    > ~/gnome-recovery-backup/interface.dconf
```

Export GNOME Shell settings:

```bash
dconf dump /org/gnome/shell/ \
    > ~/gnome-recovery-backup/shell.dconf
```

Verify both files:

```bash
ls -lh ~/gnome-recovery-backup/
```

### 🖆 Exercise: Restore Default Interface Preferences

Reset the interface configuration:

```bash
dconf reset -f /org/gnome/desktop/interface/
```

Inspect the effective GTK theme:

```bash
gsettings get org.gnome.desktop.interface gtk-theme
```

Inspect the effective icon theme:

```bash
gsettings get org.gnome.desktop.interface icon-theme
```

Compare the values with the schema defaults.

### 🖆 Exercise: Restore Ubuntu Dock Preferences

Back up the Dock configuration:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ \
    > ~/gnome-recovery-backup/dock.dconf
```

Reset the Dock:

```bash
dconf reset -f /org/gnome/shell/extensions/dash-to-dock/
```

Inspect the result:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/
```

Restore the original configuration:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ \
    < ~/gnome-recovery-backup/dock.dconf
```

### 🖆 Exercise: Test with a Fresh User Profile

Create a temporary user:

```bash
sudo adduser gnome-test
```

Log into the account and compare its desktop behavior with the original account.

Record whether the problem appears in both profiles.

Remove the temporary account after completing the test:

```bash
sudo deluser --remove-home gnome-test
```

### 🖆 Exercise: Design a Targeted Recovery Plan

Consider these scenarios:

* The Dock has an incorrect position.
* The GTK theme no longer applies.
* A GNOME extension crashes the Shell.
* The desktop clock displays an incorrect format.
* Multiple desktop preferences are broken.
* The problem occurs in one user account but not another.

For each scenario, identify:

1. The likely configuration area.
2. The command or tool needed to inspect it.
3. The smallest appropriate reset operation.
4. Whether a session restart is necessary.
5. How you would verify the recovery.

# 🗁 Knowledge Check

### 🖆 Questions

1. What does restoring default desktop settings mean?
2. Why should you identify the affected configuration area before resetting it?
3. Where are common GNOME user configuration files stored?
4. What is the purpose of the dconf database?
5. How can you back up all user dconf settings?
6. How can you restore a dconf backup?
7. Which configuration path is commonly used for GNOME interface preferences?
8. Which path is commonly used for Ubuntu Dock preferences?
9. Does resetting Dock settings uninstall Ubuntu Dock?
10. What is the difference between resetting and uninstalling a GNOME extension?
11. Why should you avoid deleting the entire `~/.config/` directory?
12. What is the purpose of creating a fresh test user?
13. What does it suggest if the problem disappears in a fresh user profile?
14. What does it suggest if the problem also occurs in a fresh profile?
15. Why might resetting a user setting fail to change its effective value?
16. How can you inspect the current GTK theme?
17. How can you reset GNOME Shell preferences?
18. Why should broad dconf resets be performed carefully?
19. When should you log out and back in?
20. What is the recommended recovery order for GNOME desktop problems?

### 🖆 Answers

1. It means returning selected or broader desktop configuration to its default state.
2. A targeted reset avoids removing unrelated custom preferences.
3. Common locations include `~/.config/`, `~/.local/share/`, and `~/.config/dconf/`.
4. It stores persistent user configuration values used by GNOME and other applications.
5. Use `dconf dump / > backup.ini`.
6. Use `dconf load / < backup.ini`.
7. `/org/gnome/desktop/interface/`.
8. `/org/gnome/shell/extensions/dash-to-dock/`.
9. No. It resets stored preferences, not the installed extension.
10. Resetting removes custom settings; uninstalling removes the extension itself.
11. It may remove configuration for many unrelated applications.
12. It helps determine whether a problem is limited to the original user's profile.
13. The original user's configuration or application data is a likely cause.
14. A system-wide component, package, driver, or configuration may be responsible.
15. A system policy or another application may control the setting.
16. Use `gsettings get org.gnome.desktop.interface gtk-theme`.
17. Use `dconf reset -f /org/gnome/shell/`.
18. They can reset many preferences and extension configurations simultaneously.
19. When affected components do not reload their settings automatically or a fresh session is required.
20. Identify the problem, inspect the configuration, back it up, perform a targeted reset, and verify the result.

# 🗁 Key Takeaways

* GNOME configuration is distributed across GSettings, dconf, application files, and extension-specific locations.
* Back up configuration before broad recovery operations.
* Prefer resetting one setting or one configuration directory instead of the entire desktop.
* Ubuntu Dock settings are commonly stored under the Dash to Dock configuration path.
* Resetting a theme preference does not uninstall the theme.
* Resetting extension preferences does not remove the extension.
* A fresh user profile helps distinguish user-specific problems from system-wide problems.
* System policies can override or lock user preferences.
* Some configuration changes require restarting applications or starting a fresh desktop session.
* Avoid deleting entire configuration directories without understanding their contents.

# 🗁 Further Reading

* [GNOME Documentation](https://help.gnome.org/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [GSettings API Documentation](https://docs.gtk.org/gio/class.Settings.html)
* [dconf Documentation](https://wiki.gnome.org/Projects/dconf)
* [dconf Manual](https://manpages.ubuntu.com/manpages/latest/en/man1/dconf.1.html)
* [gsettings Manual](https://manpages.ubuntu.com/manpages/latest/en/man1/gsettings.1.html)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [Ubuntu Documentation](https://help.ubuntu.com/)
