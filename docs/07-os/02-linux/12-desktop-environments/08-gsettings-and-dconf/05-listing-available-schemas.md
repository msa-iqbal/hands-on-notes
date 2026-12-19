# Listing Available Schemas

GSettings schemas define the configuration settings available to GNOME applications and desktop components.

Before reading or modifying a setting, you need to identify the schema that contains it.

Ubuntu provides several commands for discovering installed schemas, filtering schema names, inspecting schema keys, and exploring configuration definitions.

This document covers practical methods for listing and identifying available GSettings schemas.

# 🗁 Understand Available Schemas

An available schema is a GSettings schema installed on the system and discoverable through the GSettings schema sources.

Examples of GNOME schemas include:

```text
org.gnome.desktop.interface
org.gnome.desktop.wm.preferences
org.gnome.desktop.session
org.gnome.mutter
org.gnome.shell
org.gnome.settings-daemon.plugins.power
```

Each schema groups related configuration settings.

For example:

* `org.gnome.desktop.interface` manages desktop interface preferences.
* `org.gnome.desktop.wm.preferences` manages window manager preferences.
* `org.gnome.mutter` contains Mutter window manager and compositor settings.
* `org.gnome.shell` contains GNOME Shell configuration.
* `org.gnome.settings-daemon.plugins.power` contains power-management settings.

The available schemas depend on installed packages and software versions.

# 🗁 List All Available Schemas

Use `gsettings list-schemas` to display all installed non-relocatable schemas.

```bash
gsettings list-schemas
```

Example output:

```text
org.gnome.desktop.interface
org.gnome.desktop.wm.preferences
org.gnome.desktop.session
org.gnome.mutter
org.gnome.shell
org.gnome.settings-daemon.plugins.power
```

Your output may contain many additional schemas.

The command is useful when exploring the configuration capabilities of a GNOME installation.

# 🗁 List Relocatable Schemas

Some schemas do not define a fixed configuration path.

These are called relocatable schemas.

List them separately:

```bash
gsettings list-relocatable-schemas
```

Relocatable schemas require an application-provided path when creating a GSettings instance.

This is useful for applications that maintain multiple configuration instances, such as separate profiles or objects.

# 🗁 Search for a Specific Schema

Use `grep` to filter the schema list.

Find GNOME desktop schemas:

```bash
gsettings list-schemas | grep 'org.gnome.desktop'
```

Find window manager schemas:

```bash
gsettings list-schemas | grep 'org.gnome.desktop.wm'
```

Find Mutter schemas:

```bash
gsettings list-schemas | grep 'org.gnome.mutter'
```

Find power-management schemas:

```bash
gsettings list-schemas | grep 'org.gnome.settings-daemon.plugins.power'
```

This approach is useful when the complete schema list is too large.

# 🗁 Search Schemas Using Case-Insensitive Matching

Use `grep -i` when you do not want the search to depend on letter case.

Example:

```bash
gsettings list-schemas | grep -i 'gnome'
```

Search for schemas containing the word `power`:

```bash
gsettings list-schemas | grep -i 'power'
```

Search for schemas containing `shell`:

```bash
gsettings list-schemas | grep -i 'shell'
```

# 🗁 Count Available Schemas

Use `wc -l` to count the schemas returned by GSettings.

Count non-relocatable schemas:

```bash
gsettings list-schemas | wc -l
```

Count relocatable schemas:

```bash
gsettings list-relocatable-schemas | wc -l
```

Count both categories:

```bash
{
  gsettings list-schemas
  gsettings list-relocatable-schemas
} | sort -u | wc -l
```

The final command counts unique schema IDs across both lists.

# 🗁 Save the Schema List to a File

Export the installed non-relocatable schema list:

```bash
gsettings list-schemas > ~/available-schemas.txt
```

Save relocatable schemas separately:

```bash
gsettings list-relocatable-schemas \
  > ~/relocatable-schemas.txt
```

Display the saved file:

```bash
cat ~/available-schemas.txt
```

Search the saved list:

```bash
grep 'org.gnome.desktop' ~/available-schemas.txt
```

This is useful when documenting a system or comparing schema availability between installations.

# 🗁 List Schemas in Alphabetical Order

GSettings normally returns schema IDs in a predictable listing, but you can explicitly sort the output.

```bash
gsettings list-schemas | sort
```

Sort relocatable schemas:

```bash
gsettings list-relocatable-schemas | sort
```

Save a sorted list:

```bash
gsettings list-schemas | sort > ~/available-schemas-sorted.txt
```

# 🗁 Explore GNOME Desktop Schemas

The `org.gnome.desktop` namespace contains schemas used by GNOME desktop components.

List them:

```bash
gsettings list-schemas | grep '^org.gnome.desktop'
```

Some commonly encountered schemas include:

| Schema | Purpose |
|---|---|
| `org.gnome.desktop.interface` | Interface appearance and behavior |
| `org.gnome.desktop.wm.preferences` | Window manager preferences |
| `org.gnome.desktop.wm.keybindings` | Window manager keyboard shortcuts |
| `org.gnome.desktop.session` | Desktop session configuration |
| `org.gnome.desktop.background` | Desktop background preferences |
| `org.gnome.desktop.screensaver` | Screen lock and screensaver preferences |
| `org.gnome.desktop.input-sources` | Keyboard input sources |
| `org.gnome.desktop.peripherals.mouse` | Mouse preferences |
| `org.gnome.desktop.peripherals.touchpad` | Touchpad preferences |
| `org.gnome.desktop.sound` | Desktop sound preferences |

Schema availability and individual keys can vary by GNOME version.

# 🗁 Explore GNOME Shell Schemas

GNOME Shell provides schemas for shell behavior and configuration.

Find related schemas:

```bash
gsettings list-schemas | grep '^org.gnome.shell'
```

The primary GNOME Shell schema is commonly:

```text
org.gnome.shell
```

List its keys:

```bash
gsettings list-keys org.gnome.shell
```

Display its current settings:

```bash
gsettings list-recursively org.gnome.shell
```

GNOME Shell extensions may install additional schemas under their own schema namespaces.

# 🗁 Explore Mutter Schemas

Mutter is the window manager and compositor used by GNOME.

Find its schemas:

```bash
gsettings list-schemas | grep '^org.gnome.mutter'
```

List keys in the main Mutter schema:

```bash
gsettings list-keys org.gnome.mutter
```

Display its settings:

```bash
gsettings list-recursively org.gnome.mutter
```

Some Mutter settings affect:

* Window behavior.
* Workspaces.
* Display configuration.
* Keyboard shortcuts.
* Compositor behavior.

The exact settings depend on the installed Mutter version.

# 🗁 Explore Power Management Schemas

GNOME Settings Daemon provides power-management configuration.

Find related schemas:

```bash
gsettings list-schemas | grep 'plugins.power'
```

Inspect a commonly available power-management schema:

```bash
gsettings list-keys org.gnome.settings-daemon.plugins.power
```

Display its settings:

```bash
gsettings list-recursively org.gnome.settings-daemon.plugins.power
```

These settings may control actions associated with:

* Battery operation.
* Power buttons.
* Low battery behavior.
* Automatic suspend.
* Power-saving preferences.

Some power-management behavior is also managed by other system components.

# 🗁 Explore Keyboard Shortcut Schemas

GNOME stores keyboard shortcut configuration across several schemas.

Find keyboard-related schemas:

```bash
gsettings list-schemas | grep -E 'keybindings|input-sources'
```

Inspect window manager shortcuts:

```bash
gsettings list-keys org.gnome.desktop.wm.keybindings
```

Inspect keyboard-related settings:

```bash
gsettings list-keys org.gnome.desktop.peripherals.keyboard
```

Inspect custom GNOME Shell shortcut configuration:

```bash
gsettings list-keys org.gnome.settings-daemon.plugins.media-keys
```

The exact schemas installed depend on the desktop environment and package versions.

# 🗁 Find a Schema in Installed XML Files

GSettings schema definitions are commonly installed under:

```text
/usr/share/glib-2.0/schemas/
```

List schema XML files:

```bash
find /usr/share/glib-2.0/schemas/ \
  -type f -name '*.gschema.xml'
```

Search for a specific schema ID:

```bash
grep -R -l 'org.gnome.desktop.interface' \
  /usr/share/glib-2.0/schemas/
```

Search for schema files related to Mutter:

```bash
find /usr/share/glib-2.0/schemas/ \
  -type f -name '*mutter*.gschema.xml'
```

This helps locate the source XML definition behind an installed schema.

A schema can also be installed in an application-specific directory rather than the main system schema directory.

# 🗁 Inspect a Schema's Keys

After finding a schema, use `gsettings list-keys` to inspect its available keys.

Example:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Inspect the window manager preferences:

```bash
gsettings list-keys org.gnome.desktop.wm.preferences
```

Inspect the GNOME Shell schema:

```bash
gsettings list-keys org.gnome.shell
```

This is the next step after discovering a schema.

# 🗁 Display All Settings in a Schema

Use `gsettings list-recursively` to display all keys and their effective values.

Example:

```bash
gsettings list-recursively org.gnome.desktop.interface
```

Output may look like:

```text
org.gnome.desktop.interface clock-format '24h'
org.gnome.desktop.interface enable-animations true
org.gnome.desktop.interface cursor-size 24
org.gnome.desktop.interface icon-theme 'Yaru'
```

Actual values depend on your Ubuntu configuration.

This command is particularly useful for documenting and comparing desktop preferences.

# 🗁 Check Whether a Schema Exists

Use `gsettings list-schemas` and filter for an exact schema ID.

Example:

```bash
gsettings list-schemas | grep -Fx 'org.gnome.desktop.interface'
```

The `-F` option treats the search pattern as a fixed string.

The `-x` option requires an exact matching line.

For a relocatable schema, check the separate list:

```bash
gsettings list-relocatable-schemas \
  | grep -Fx 'com.example.MyApplication.Profile'
```

Replace the example ID with the schema you want to inspect.

# 🗁 Understand Why a Schema May Be Missing

A schema may not appear in the list for several reasons:

1. The application providing the schema is not installed.
2. The schema belongs to an extension that has not been installed.
3. The schema XML file has not been installed in a recognized schema directory.
4. The schema has not been compiled.
5. The schema ID is incorrect.
6. The application uses a different configuration mechanism.

Check whether a relevant package is installed:

```bash
dpkg -l | grep -i gnome
```

Search for a specific schema definition:

```bash
grep -R -n 'schema-id-here' \
  /usr/share/glib-2.0/schemas/
```

If you have installed a custom schema, verify that its XML file is valid and that the schema database has been compiled.

# 🗁 Useful Schema Discovery Commands

| Task | Command |
|---|---|
| List schemas | `gsettings list-schemas` |
| List relocatable schemas | `gsettings list-relocatable-schemas` |
| Search GNOME schemas | `gsettings list-schemas \| grep gnome` |
| List schema keys | `gsettings list-keys SCHEMA` |
| Display all schema values | `gsettings list-recursively SCHEMA` |
| Sort schema names | `gsettings list-schemas \| sort` |
| Count schemas | `gsettings list-schemas \| wc -l` |
| Find XML definitions | `find /usr/share/glib-2.0/schemas/ -name '*.gschema.xml'` |
| Check exact schema ID | `gsettings list-schemas \| grep -Fx 'SCHEMA'` |

# 🗁 Practical Lab

**Objective:** Discover installed GNOME schemas and explore their configuration keys.

**STEP 1: LIST ALL AVAILABLE SCHEMAS**

```bash
gsettings list-schemas
```

**STEP 2: LIST RELOCATABLE SCHEMAS**

```bash
gsettings list-relocatable-schemas
```

**STEP 3: FILTER GNOME DESKTOP SCHEMAS**

```bash
gsettings list-schemas | grep '^org.gnome.desktop'
```

**STEP 4: FIND THE INTERFACE SCHEMA**

```bash
gsettings list-schemas \
  | grep -Fx 'org.gnome.desktop.interface'
```

**STEP 5: LIST ITS KEYS**

```bash
gsettings list-keys org.gnome.desktop.interface
```

**STEP 6: DISPLAY ALL INTERFACE SETTINGS**

```bash
gsettings list-recursively org.gnome.desktop.interface
```

**STEP 7: EXPLORE WINDOW MANAGER SCHEMAS**

```bash
gsettings list-schemas | grep 'org.gnome.desktop.wm'
```

**STEP 8: EXPLORE MUTTER SCHEMAS**

```bash
gsettings list-schemas | grep '^org.gnome.mutter'
```

**STEP 9: COUNT INSTALLED SCHEMAS**

```bash
gsettings list-schemas | wc -l
```

**STEP 10: SAVE THE SCHEMA LIST**

```bash
gsettings list-schemas | sort \
  > ~/available-schemas.txt
```

**STEP 11: FIND THE INTERFACE SCHEMA XML FILE**

```bash
grep -R -l 'org.gnome.desktop.interface' \
  /usr/share/glib-2.0/schemas/
```

**STEP 12: INSPECT THE SCHEMA XML**

Open the file returned by the previous command:

```bash
less /usr/share/glib-2.0/schemas/org.gnome.desktop.interface.gschema.xml
```

If that filename does not exist on your installation, use the actual path returned by the search command.

# 🗁 Knowledge Check

1. What is a GSettings schema?
2. Which command lists installed non-relocatable schemas?
3. Which command lists relocatable schemas?
4. How can you search for schemas related to GNOME desktop?
5. How do you count available schemas?
6. What is the purpose of `gsettings list-keys`?
7. What does `gsettings list-recursively` display?
8. Where are system-installed GSettings schema definitions commonly stored?
9. How can you locate the XML definition of a schema?
10. What is the difference between a fixed-path schema and a relocatable schema?
11. Why might a schema be missing from the available list?
12. How can you verify that a schema ID exists?
13. Which schemas commonly contain GNOME interface preferences?
14. Which schema namespace is associated with Mutter?
15. Why is schema discovery useful before changing desktop settings?

# 🗁 Key Takeaways

* GSettings schemas define configuration groups used by applications.
* `gsettings list-schemas` lists installed non-relocatable schemas.
* `gsettings list-relocatable-schemas` lists relocatable schemas.
* `grep` filters schema names.
* `gsettings list-keys` displays keys inside a schema.
* `gsettings list-recursively` displays keys and their effective values.
* GNOME desktop schemas commonly use the `org.gnome.desktop` namespace.
* GNOME Shell and Mutter provide additional configuration schemas.
* Schema XML definitions are commonly installed under `/usr/share/glib-2.0/schemas/`.
* Schema discovery should precede configuration changes.

# 🗁 Further Reading

* [GSettings API Reference](https://docs.gtk.org/gio/class.Settings.html)
* [GLib Documentation](https://docs.gtk.org/glib/)
* [GSettings Schema Documentation](https://docs.gtk.org/gio/struct.SettingsSchema.html)
* [GLib Compile Schemas Manual](https://manpages.ubuntu.com/manpages/noble/en/man1/glib-compile-schemas.1.html)
* [GNOME System Administration Guide](https://help.gnome.org/admin/system-admin-guide/stable/dconf.html.en)
