# Backing Up and Restoring GNOME Configuration

GNOME stores desktop preferences, interface settings, extension configurations, and other application preferences through GSettings and dconf.

Before making significant desktop customizations, it is useful to create a backup of your existing configuration. A backup allows you to restore your previous settings if an experiment causes unexpected behavior or you want to migrate your preferences to another installation.

This document explains how to back up, export, restore, compare, and manage GNOME configuration using `dconf`, `gsettings`, and shell scripts.

# 🗁 Understanding GNOME configuration storage

GNOME configuration is primarily managed through two related technologies:

* **GSettings:** Provides a schema-based API for accessing and modifying application and desktop preferences.
* **dconf:** Provides the configuration storage backend commonly used by GNOME applications.

The user's dconf database is normally stored at:

```text
~/.config/dconf/user
```

This database contains user-specific configuration values.

The dconf command-line utility can export and import configuration using a human-readable format.

# 🗁 Checking the dconf configuration directory

Inspect the configuration directory:

```bash
ls -la ~/.config/dconf/
```

Check the database file:

```bash
ls -lh ~/.config/dconf/user
```

The file may not exist until an application has written configuration data.

Check your current user:

```bash
whoami
```

GNOME configuration is generally specific to the logged-in user account.

# 🗁 Backing up GNOME configuration with dconf

The recommended approach for creating a logical GNOME configuration backup is `dconf dump`.

Export the entire configuration database:

```bash
dconf dump / > gnome-backup.ini
```

This creates a human-readable configuration file containing the exported dconf settings.

Check the generated file:

```bash
ls -lh gnome-backup.ini
```

Inspect its contents:

```bash
less gnome-backup.ini
```

The exported file contains configuration data, not a complete backup of installed applications, themes, extensions, or desktop files.

# 🗁 Backing up a specific configuration section

You do not always need to export the entire configuration database.

For example, back up GNOME interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ > interface-backup.ini
```

Back up GNOME Shell settings:

```bash
dconf dump /org/gnome/shell/ > shell-backup.ini
```

Back up Ubuntu Dock settings:

```bash
dconf dump /org/gnome/shell/extensions/dash-to-dock/ > dock-backup.ini
```

Back up window manager preferences:

```bash
dconf dump /org/gnome/desktop/wm/preferences/ > window-manager-backup.ini
```

Each file contains settings from its corresponding configuration subtree.

# 🗁 Creating a timestamped backup

A timestamped backup helps maintain multiple configuration snapshots.

Create a backup directory:

```bash
mkdir -p ~/gnome-backups
```

Generate a timestamp:

```bash
DATE=$(date +%Y-%m-%d_%H-%M-%S)
```

Export the configuration:

```bash
dconf dump / > ~/gnome-backups/gnome-backup-$DATE.ini
```

Verify the generated file:

```bash
ls -lh ~/gnome-backups/
```

Example filename:

```text
gnome-backup-2026-11-28_10-30-00.ini
```

The timestamp is generated automatically from the system clock.

# 🗁 Creating a complete backup script

You can automate the backup process with a shell script.

Create a file:

```bash
nano backup-gnome.sh
```

Add the following content:

```bash
#!/usr/bin/env bash

set -euo pipefail

BACKUP_DIR="$HOME/gnome-backups"
DATE=$(date +%Y-%m-%d_%H-%M-%S)
BACKUP_FILE="$BACKUP_DIR/gnome-backup-$DATE.ini"

mkdir -p "$BACKUP_DIR"

echo "Creating GNOME configuration backup..."

dconf dump / > "$BACKUP_FILE"

echo "Backup completed successfully."
echo "Backup location: $BACKUP_FILE"

ls -lh "$BACKUP_FILE"
```

Make it executable:

```bash
chmod +x backup-gnome.sh
```

Run it:

```bash
./backup-gnome.sh
```

Every execution creates a new timestamped backup.

# 🗁 Restoring GNOME configuration with dconf

Use `dconf load` to import previously exported configuration.

The general syntax is:

```bash
dconf load PATH < BACKUP_FILE
```

Restore the complete configuration:

```bash
dconf load / < gnome-backup.ini
```

Restore only GNOME interface settings:

```bash
dconf load /org/gnome/desktop/interface/ < interface-backup.ini
```

Restore Ubuntu Dock settings:

```bash
dconf load /org/gnome/shell/extensions/dash-to-dock/ < dock-backup.ini
```

The path must correspond to the configuration subtree represented by the backup file.

Restoring a configuration file imports its values into the current user's dconf database. Existing values at matching paths may be replaced, while unrelated settings are not intentionally reset.

# 🗁 Creating a restoration script

You can automate restoration from a selected backup file.

Create a file:

```bash
nano restore-gnome.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

BACKUP_FILE="${1:-}"

if [[ -z "$BACKUP_FILE" ]]; then
    echo "Usage: $0 BACKUP_FILE"
    exit 1
fi

if [[ ! -f "$BACKUP_FILE" ]]; then
    echo "Backup file not found: $BACKUP_FILE"
    exit 1
fi

echo "Backup file:"
echo "$BACKUP_FILE"

echo
echo "Review the backup before restoring it."

read -r -p "Continue with restoration? [y/N] " CONFIRM

if [[ "$CONFIRM" != "y" && "$CONFIRM" != "Y" ]]; then
    echo "Restoration cancelled."
    exit 0
fi

dconf load / < "$BACKUP_FILE"

echo "GNOME configuration restored."
```

Make it executable:

```bash
chmod +x restore-gnome.sh
```

Restore a backup:

```bash
./restore-gnome.sh ~/gnome-backups/gnome-backup-2026-11-28_10-30-00.ini
```

Replace the example filename with an existing backup.

# 🗁 Backing up and restoring individual settings with GSettings

You can also record individual settings using `gsettings`.

Read a setting:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Save the value:

```bash
gsettings get org.gnome.desktop.interface enable-animations > animation-backup.txt
```

To restore a known value, use `gsettings set` with the saved value.

For example:

```bash
gsettings set org.gnome.desktop.interface enable-animations true
```

A text file created with `gsettings get` contains a GVariant representation. It is not automatically a complete GSettings backup and should not be passed directly to `gsettings set` without checking the schema, key, and value.

# 🗁 Creating a selective GSettings backup

The following script exports selected keys and their values.

```bash
#!/usr/bin/env bash

set -euo pipefail

OUTPUT="interface-settings-backup.txt"
SCHEMA="org.gnome.desktop.interface"

KEYS=(
    "gtk-theme"
    "icon-theme"
    "cursor-theme"
    "cursor-size"
    "font-name"
    "enable-animations"
    "color-scheme"
    "text-scaling-factor"
)

{
    echo "# GNOME Interface Settings Backup"
    echo "# Schema: $SCHEMA"
    echo

    for KEY in "${KEYS[@]}"; do
        if gsettings list-keys "$SCHEMA" | grep -Fxq "$KEY"; then
            VALUE=$(gsettings get "$SCHEMA" "$KEY")
            printf '%s=%s\n' "$KEY" "$VALUE"
        fi
    done
} > "$OUTPUT"

echo "Backup saved to: $OUTPUT"
```

This format is useful for documenting selected values and reviewing them before restoration.

# 🗁 Comparing two GNOME configuration backups

You can compare two exported configuration files with `diff`.

For example:

```bash
diff -u backup-before.ini backup-after.ini
```

The output highlights differences between the two files.

To compare only GNOME interface settings:

```bash
dconf dump /org/gnome/desktop/interface/ > interface-current.ini
```

Then compare:

```bash
diff -u interface-backup.ini interface-current.ini
```

This is useful when identifying which settings changed after installing a theme, extension, or desktop customization tool.

# 🗁 Backing up configuration before customization

A practical workflow is to create a backup before applying desktop modifications.

```bash
mkdir -p ~/gnome-backups

dconf dump / > ~/gnome-backups/before-customization.ini
```

Apply your changes:

```bash
gsettings set org.gnome.desktop.interface enable-animations false

gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
```

If the changes cause problems, restore the previous configuration:

```bash
dconf load / < ~/gnome-backups/before-customization.ini
```

This provides a straightforward recovery method.

# 🗁 Managing multiple backup versions

Keep backups organized by date or purpose.

Example directory structure:

```text
gnome-backups/
├── before-theme-installation.ini
├── before-extension-installation.ini
├── before-dock-customization.ini
├── before-gnome-update.ini
└── daily/
    ├── gnome-backup-2026-11-27.ini
    └── gnome-backup-2026-11-28.ini
```

Create the directories:

```bash
mkdir -p ~/gnome-backups/daily
```

Create a daily-style backup:

```bash
DATE=$(date +%Y-%m-%d)

dconf dump / > ~/gnome-backups/daily/gnome-backup-$DATE.ini
```

Avoid overwriting a backup you may need for recovery.

# 🗁 Copying backups to another computer

You can transfer a dconf backup to another Linux installation.

For example, copy it using SSH:

```bash
scp ~/gnome-backups/gnome-backup.ini USER@HOST:/home/USER/
```

On the destination computer, inspect the file:

```bash
less ~/gnome-backup.ini
```

Import it:

```bash
dconf load / < ~/gnome-backup.ini
```

Replace `USER` and `HOST` with the destination username and hostname or IP address.

Configuration portability depends on the destination system having compatible schemas, GNOME versions, extensions, and applications.

# 🗁 Backing up the dconf database file directly

You can also make a file-level copy of the dconf database:

```bash
cp ~/.config/dconf/user ~/gnome-backups/dconf-user-database
```

However, this is different from exporting configuration with `dconf dump`.

A direct database copy is a binary snapshot. For consistency, copy it while the relevant desktop session is logged out and applications are no longer writing to it.

To restore a direct database snapshot, replace the database file while logged out of the graphical session, preserving appropriate ownership and permissions.

For most configuration backup and migration tasks, `dconf dump` and `dconf load` are easier to inspect and manage.

# 🗁 Important considerations

* `dconf dump /` exports dconf configuration, not the entire operating system.
* Themes, icon packs, fonts, extensions, and applications are not included as installed files.
* A restored configuration may reference extensions or themes that are not installed on the destination system.
* GNOME versions may use different schemas, keys, or default values.
* Importing a backup can overwrite customized values at matching paths.
* Keep a separate backup of the current configuration before restoring an older one.
* Do not manually replace the active dconf database while the desktop session is running.
* Store backups in a safe location and avoid exposing configuration files that may contain private application preferences.

# 🗁 Knowledge check

1. Which command exports GNOME configuration through dconf?
2. Where is the user's dconf database normally stored?
3. What is the difference between `dconf dump` and `dconf load`?
4. How can you back up only Ubuntu Dock settings?
5. Why is a dconf text export more convenient than copying the database file?
6. What is the difference between a dconf backup and a complete system backup?
7. Why should you back up the current configuration before restoring an older snapshot?

# 🗁 Practical exercises

1. Export your complete dconf configuration.
2. Back up only GNOME interface settings.
3. Create a timestamped backup script.
4. Change two GNOME interface settings.
5. Restore the original settings from your backup.
6. Export Ubuntu Dock settings separately.
7. Compare two configuration snapshots using `diff`.
8. Transfer a backup to another Linux machine and inspect its compatibility before importing it.
9. Create a restoration script that asks for confirmation before importing a backup.

# 🗁 Key takeaways

* `dconf dump` exports GNOME configuration.
* `dconf load` imports previously exported settings.
* You can back up the entire configuration database or individual subtrees.
* Timestamped backups make configuration recovery and comparison easier.
* GSettings can also be used to record individual values.
* Configuration backups do not include installed applications, themes, extensions, or other system files.
* Backing up before customization provides a reliable way to recover your previous desktop configuration.
