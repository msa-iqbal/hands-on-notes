# Backing Up and Restoring GNOME Settings

GNOME stores desktop configuration across several settings systems, primarily:

* **GSettings:** The configuration API used by GNOME applications and desktop components.
* **dconf:** A backend commonly used by GSettings to store user preferences.
* **Configuration files:** Application-specific settings stored under the user's home directory.
* **Extension settings:** Preferences belonging to installed GNOME Shell extensions.

Backing up these settings allows you to preserve your desktop configuration before reinstalling Ubuntu, migrating to another computer, experimenting with customization, or troubleshooting configuration problems.

This guide covers how to back up, restore, inspect, and manage GNOME settings safely.

# 🗁 Where GNOME Stores Settings

GNOME configuration is distributed across several locations.

| Location | Purpose |
|---|---|
| `~/.config/` | User-specific application configuration |
| `~/.local/share/` | User-specific application data |
| `~/.local/state/` | Application state information |
| `~/.config/dconf/user` | User's dconf database |
| `~/.config/gnome-shell/` | GNOME Shell-related user configuration |
| `~/.local/share/gnome-shell/extensions/` | User-installed GNOME Shell extensions |

The dconf database is particularly important because it stores many GNOME desktop preferences.

You can inspect its location with:

```bash
ls -lh ~/.config/dconf/
```

Check whether the database exists:

```bash
test -f ~/.config/dconf/user && echo "dconf database found"
```

# 🗁 Backing Up GNOME Settings with dconf

The `dconf dump` command exports settings into a text-based representation.

To back up all GNOME settings:

```bash
dconf dump / > gnome-settings.ini
```

This creates `gnome-settings.ini` in the current directory.

The exported file contains settings organized by dconf paths.

Example:

```ini
[org/gnome/desktop/interface]
color-scheme='prefer-dark'
clock-show-weekday=true
show-battery-percentage=true

[org/gnome/desktop/wm/preferences]
button-layout='appmenu:minimize,maximize,close'
```

The actual contents depend on your desktop configuration.

# 🗁 Backing Up a Specific Settings Path

You do not always need to export the entire dconf database.

To back up GNOME interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ > interface-settings.ini
```

To back up GNOME window manager preferences:

```bash
dconf dump /org/gnome/desktop/wm/preferences/ > window-manager-settings.ini
```

To back up GNOME Shell preferences:

```bash
dconf dump /org/gnome/shell/ > gnome-shell-settings.ini
```

To back up GNOME Mutter preferences:

```bash
dconf dump /org/gnome/mutter/ > mutter-settings.ini
```

Specific-path backups are useful when you want to preserve only selected parts of your desktop configuration.

# 🗁 Backing Up GNOME Extensions

GNOME extensions contain both extension files and configuration settings.

Back up the installed user extensions:

```bash
mkdir -p ~/gnome-backup/extensions

cp -a ~/.local/share/gnome-shell/extensions/. \
  ~/gnome-backup/extensions/
```

Export extension settings:

```bash
dconf dump /org/gnome/shell/extensions/ \
  > ~/gnome-backup/extensions-settings.ini
```

Back up GNOME Shell extension-related configuration:

```bash
mkdir -p ~/gnome-backup/config

cp -a ~/.config/gnome-shell \
  ~/gnome-backup/config/ 2>/dev/null || true
```

The extension directory contains extension code, while dconf stores many extension preferences. Both may be needed to reproduce the previous setup.

Some extensions also store data outside these locations.

# 🗁 Creating a Complete GNOME Settings Backup

Create a dedicated backup directory:

```bash
mkdir -p ~/gnome-backup
```

Export all dconf settings:

```bash
dconf dump / > ~/gnome-backup/dconf-settings.ini
```

Back up GNOME extension files:

```bash
mkdir -p ~/gnome-backup/extensions

if [ -d ~/.local/share/gnome-shell/extensions ]; then
  cp -a ~/.local/share/gnome-shell/extensions/. \
    ~/gnome-backup/extensions/
fi
```

Back up GNOME Shell configuration:

```bash
if [ -d ~/.config/gnome-shell ]; then
  cp -a ~/.config/gnome-shell \
    ~/gnome-backup/
fi
```

Record the installed extension list:

```bash
gnome-extensions list \
  > ~/gnome-backup/installed-extensions.txt
```

Record the Ubuntu and GNOME versions:

```bash
{
  echo "Ubuntu:"
  lsb_release -ds

  echo
  echo "GNOME:"
  gnome-shell --version
} > ~/gnome-backup/system-information.txt
```

Create an archive:

```bash
tar -czf ~/gnome-backup.tar.gz \
  -C "$HOME" gnome-backup
```

You now have a portable archive containing the exported settings and selected GNOME configuration data.

# 🗁 Backing Up Settings to an External Location

A backup stored only in your home directory may be lost if the disk is damaged or the operating system is reinstalled.

Copy the archive to another storage location:

```bash
cp ~/gnome-backup.tar.gz /path/to/external-drive/
```

Alternatively, use `rsync`:

```bash
rsync -avh ~/gnome-backup.tar.gz \
  /path/to/external-drive/
```

For long-term storage, consider keeping multiple copies:

* External storage.
* Another computer or NAS.
* Encrypted cloud storage.
* A version-controlled private repository for carefully selected text configuration files.

Avoid publishing a complete home-directory backup because it may contain private information, application tokens, and other sensitive data.

# 🗁 Restoring All GNOME Settings

Before restoring, make sure the backup file exists:

```bash
ls -lh ~/gnome-backup/dconf-settings.ini
```

Load the exported settings:

```bash
dconf load / < ~/gnome-backup/dconf-settings.ini
```

This imports the settings represented in the backup.

It does not necessarily remove settings that exist in the current database but are absent from the backup.

Some changes take effect immediately, while others require restarting the affected application or GNOME session.

# 🗁 Restoring a Specific Settings Path

You can restore individual settings groups instead of importing everything.

Restore GNOME interface settings:

```bash
dconf load /org/gnome/desktop/interface/ \
  < interface-settings.ini
```

Restore window manager settings:

```bash
dconf load /org/gnome/desktop/wm/preferences/ \
  < window-manager-settings.ini
```

Restore GNOME Shell settings:

```bash
dconf load /org/gnome/shell/ \
  < gnome-shell-settings.ini
```

This approach is useful when troubleshooting a specific configuration area without overwriting unrelated preferences.

# 🗁 Restoring GNOME Extensions

Restore extension files from the backup:

```bash
mkdir -p ~/.local/share/gnome-shell/extensions

cp -a ~/gnome-backup/extensions/. \
  ~/.local/share/gnome-shell/extensions/
```

Restore extension preferences:

```bash
dconf load /org/gnome/shell/extensions/ \
  < ~/gnome-backup/extensions-settings.ini
```

Check installed extensions:

```bash
gnome-extensions list
```

Inspect extension status:

```bash
gnome-extensions list --enabled
```

If an extension is installed but disabled, enable it using its UUID:

```bash
gnome-extensions enable extension-uuid
```

For example:

```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

Extension compatibility depends on the installed GNOME Shell version. An extension copied from an older Ubuntu installation may not work correctly on a newer release.

# 🗁 Resetting GNOME Settings Before Restoring

Sometimes you want to replace the current GNOME configuration completely rather than merge the backup into it.

First, export the current configuration:

```bash
dconf dump / > ~/current-gnome-settings.ini
```

Then reset the dconf database:

```bash
dconf reset -f /
```

Restore the backup:

```bash
dconf load / < ~/gnome-backup/dconf-settings.ini
```

Resetting the entire dconf database removes user-configured settings across many applications and desktop components.

It can also affect applications that use dconf independently of GNOME Shell.

Use this procedure only when you intentionally want a broad reset. A selective reset is preferable when troubleshooting an individual setting.

# 🗁 Resetting a Specific Settings Path

You can reset a particular settings group without affecting the entire database.

Reset GNOME interface preferences:

```bash
dconf reset -f /org/gnome/desktop/interface/
```

Reset GNOME window manager preferences:

```bash
dconf reset -f /org/gnome/desktop/wm/preferences/
```

Reset GNOME Shell preferences:

```bash
dconf reset -f /org/gnome/shell/
```

Reset an individual key:

```bash
dconf reset /org/gnome/desktop/interface/clock-show-weekday
```

After resetting, GNOME uses the applicable default values for the affected settings.

# 🗁 Verifying a Backup

A backup should be checked before it is trusted.

Verify that the exported file is not empty:

```bash
test -s ~/gnome-backup/dconf-settings.ini \
  && echo "Backup file exists and is not empty"
```

Inspect the exported settings:

```bash
less ~/gnome-backup/dconf-settings.ini
```

Check the archive contents:

```bash
tar -tzf ~/gnome-backup.tar.gz
```

Compare the backup checksum:

```bash
sha256sum ~/gnome-backup.tar.gz
```

Store the checksum separately if you want to verify the archive after transferring it to another device.

# 🗁 Automating GNOME Settings Backups

You can create a reusable shell script for exporting GNOME settings.

Create the script:

```bash
nano ~/backup-gnome-settings.sh
```

Add the following content:

```bash
#!/usr/bin/env bash

set -euo pipefail

BACKUP_DIR="$HOME/gnome-backups"
TIMESTAMP="$(date +%Y-%m-%d_%H-%M-%S)"
CURRENT_BACKUP="$BACKUP_DIR/gnome-$TIMESTAMP"

mkdir -p "$CURRENT_BACKUP"

echo "Backing up GNOME settings..."

dconf dump / > "$CURRENT_BACKUP/dconf-settings.ini"

if [ -d "$HOME/.local/share/gnome-shell/extensions" ]; then
    mkdir -p "$CURRENT_BACKUP/extensions"

    cp -a "$HOME/.local/share/gnome-shell/extensions/." \
        "$CURRENT_BACKUP/extensions/"
fi

if [ -d "$HOME/.config/gnome-shell" ]; then
    cp -a "$HOME/.config/gnome-shell" \
        "$CURRENT_BACKUP/"
fi

gnome-extensions list \
    > "$CURRENT_BACKUP/installed-extensions.txt"

{
    echo "Ubuntu:"
    lsb_release -ds

    echo
    echo "GNOME:"
    gnome-shell --version
} > "$CURRENT_BACKUP/system-information.txt"

tar -czf "$CURRENT_BACKUP.tar.gz" \
    -C "$BACKUP_DIR" "$(basename "$CURRENT_BACKUP")"

echo "Backup completed:"
echo "$CURRENT_BACKUP.tar.gz"
```

Make the script executable:

```bash
chmod +x ~/backup-gnome-settings.sh
```

Run it:

```bash
~/backup-gnome-settings.sh
```

Each execution creates a separate timestamped backup.

# 🗁 Automating Backups with cron

You can schedule the backup script using cron.

Open your user crontab:

```bash
crontab -e
```

Add an entry to run the backup every day at 2:00 AM:

```cron
0 2 * * * /home/USER/backup-gnome-settings.sh
```

Replace `USER` with your Linux username.

Cron runs the script independently of your interactive terminal. The script uses absolute paths and does not require a graphical session to export dconf settings, but scheduled execution should be tested under the same user account that owns the desktop configuration.

For a more advanced setup, consider using a systemd user timer.

# 🗁 Restoring GNOME Settings on Another Computer

A GNOME settings backup can be migrated to another Ubuntu installation.

A practical migration sequence is:

1. Install Ubuntu on the destination computer.
2. Log in using the target user account.
3. Install compatible GNOME extensions.
4. Copy the backup archive to the destination.
5. Extract the archive.
6. Review the exported settings.
7. Import the dconf settings.
8. Restore extension files if needed.
9. Log out and log back in if some changes do not take effect.

Extract the archive:

```bash
tar -xzf gnome-backup.tar.gz -C "$HOME"
```

Restore the dconf settings:

```bash
dconf load / < ~/gnome-backup/dconf-settings.ini
```

You may need to adapt settings when migrating between different Ubuntu or GNOME versions.

Some settings keys may no longer exist, and extension preferences may depend on specific extension versions.

# 🗁 Important Backup Considerations

**dconf backups are not complete system backups.**

They do not automatically preserve every application configuration, installed package, user account, system service, or desktop dependency.

Consider these distinctions:

| Backup method | What it preserves |
|---|---|
| `dconf dump /` | Exported dconf settings |
| Copying `~/.config/` | Many user application configurations |
| Copying `~/.local/share/` | Many user application data files |
| Copying extension directories | Installed user extension files |
| System backup | Potentially the complete operating system and user data |

Additional considerations:

* Keep a backup before experimenting with `dconf` or `gsettings`.
* Restore settings using the same user account whenever possible.
* Install required extensions before restoring their preferences.
* Check GNOME and extension compatibility after migration.
* Do not overwrite the entire `~/.config` directory blindly.
* Preserve a copy of the existing configuration before replacing files.
* Keep backups outside the operating system disk.
* Test restoration periodically instead of assuming the backup works.

# 🗁 Troubleshooting

**Problem: `dconf: command not found`**

Install the dconf utilities:

```bash
sudo apt update
sudo apt install dconf-cli
```

**Problem: Backup file is empty**

Check whether the current user has access to the dconf database:

```bash
echo "$HOME"
ls -lh ~/.config/dconf/user
```

Run the export as the desktop user:

```bash
dconf dump / > gnome-settings.ini
```

**Problem: Restored settings do not take effect**

Try restarting the affected application.

If desktop-wide changes remain unapplied, log out and log back in.

**Problem: GNOME extensions do not work after restoration**

Check the installed GNOME Shell version:

```bash
gnome-shell --version
```

List installed extensions:

```bash
gnome-extensions list
```

Inspect extension status:

```bash
gnome-extensions list --enabled
```

Check extension compatibility and update or reinstall incompatible extensions.

**Problem: Some settings are missing after migration**

The destination GNOME version may use different schemas or keys.

Inspect available schemas:

```bash
gsettings list-schemas
```

Check whether a particular schema exists:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Compare the source and destination GNOME versions before attempting to restore obsolete settings.

# 🗁 Practical Exercise

Complete the following exercise to practice backing up and restoring GNOME settings.

**Task 1: Export GNOME settings**

```bash
mkdir -p ~/gnome-lab

dconf dump / > ~/gnome-lab/settings.ini
```

**Task 2: Inspect the exported configuration**

```bash
less ~/gnome-lab/settings.ini
```

**Task 3: Change a GNOME setting**

```bash
gsettings set org.gnome.desktop.interface clock-show-weekday true
```

Verify the value:

```bash
gsettings get org.gnome.desktop.interface clock-show-weekday
```

**Task 4: Restore the original backup**

```bash
dconf load / < ~/gnome-lab/settings.ini
```

Verify the setting again:

```bash
gsettings get org.gnome.desktop.interface clock-show-weekday
```

**Task 5: Create an archive**

```bash
tar -czf ~/gnome-lab-backup.tar.gz \
  -C "$HOME" gnome-lab
```

**Expected outcome:**

You should understand how to export GNOME settings, modify a preference, restore the previous configuration, and create a portable backup archive.

# 🗁 Knowledge Check

1. What is the purpose of `dconf dump /`?
2. What is the difference between `dconf dump` and `dconf load`?
3. Where is the user's dconf database commonly stored?
4. How can you back up only GNOME interface preferences?
5. Why should GNOME extension files and extension settings be backed up separately?
6. What does `dconf reset -f /` do?
7. Why should you inspect a backup before restoring it?
8. Why might a GNOME settings backup behave differently on another Ubuntu release?
9. Why should you keep backups outside the operating system disk?
10. What information is not included in a normal dconf backup?

# 🗁 Key Takeaways

* GNOME uses GSettings and dconf to manage many desktop preferences.
* `dconf dump` exports settings, while `dconf load` imports them.
* You can back up the entire dconf database or individual settings paths.
* GNOME extensions require both extension files and their configuration to be preserved.
* `dconf reset` can reset individual keys, settings groups, or the complete database.
* Shell scripts and scheduled tasks can automate recurring backups.
* Settings migration requires attention to GNOME versions, schemas, and extension compatibility.
* A dconf backup preserves configuration, not the entire operating system.

# 🗁 Further Reading

* [GNOME dconf Documentation](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html.en)
* [dconf Project](https://gitlab.gnome.org/GNOME/dconf)
* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [Ubuntu Documentation](https://help.ubuntu.com/)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
