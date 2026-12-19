# Application Launchers in Linux

Application launchers provide a convenient way to start graphical applications in a Linux desktop environment. They connect desktop menus, application grids, docks, search interfaces, keyboard shortcuts, and file managers to executable programs.

In GNOME and Ubuntu, application launchers are primarily defined through Desktop Entry files (`.desktop`). These files describe an application's name, icon, executable command, categories, supported file types, and other desktop integration properties.

Understanding application launchers is useful when installing software, creating custom shortcuts, integrating scripts into the desktop, troubleshooting missing applications, and organizing application menus.

# 🗁 What Is an Application Launcher?

An application launcher is a desktop entry or shortcut that allows users to start an application without manually locating and executing its binary.

For example, when you click Firefox in the GNOME application grid, the desktop environment uses an application launcher to determine which command should run.

A launcher typically provides:

* Application name.
* Application icon.
* Executable command.
* Optional command-line arguments.
* Application category.
* Startup behavior.
* Visibility settings.
* Desktop integration metadata.

A launcher is not necessarily the application itself. It is a configuration entry that tells the desktop environment how to start or represent an application.

# 🗁 How Application Launchers Work

Linux desktop environments commonly discover graphical applications through `.desktop` files.

The general process is:

```mermaid
flowchart TD
    A[User Selects Application] --> B[Desktop Environment Finds Desktop Entry]
    B --> C[Read Launcher Metadata]
    C --> D[Read Exec Command]
    D --> E[Expand Supported Field Codes]
    E --> F[Launch Application]
    F --> G[Application Starts]
```

For example, selecting a browser launcher may cause GNOME to execute a command such as:

```bash
firefox
```

The actual command is defined by the launcher's `Exec` field.

# 🗁 Desktop Entry Files

A desktop entry is a text-based configuration file that follows the Desktop Entry Specification.

Its filename usually ends with:

```text
.desktop
```

Common examples include:

```text
firefox.desktop
org.gnome.Nautilus.desktop
org.gnome.Terminal.desktop
org.gnome.TextEditor.desktop
```

The filename is also used as the desktop entry identifier in many application association configurations.

Desktop entry files can describe:

* Applications.
* Links to websites or other resources.
* Directories and other desktop objects.

For application launchers, the most important entry type is:

```ini
Type=Application
```

# 🗁 Standard Application Launcher Structure

A basic application launcher looks like this:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Example Application
Comment=Launch an example application
Exec=example-app
Icon=applications-system
Terminal=false
Categories=Utility;
```

Explanation:

| Key | Purpose |
|---|---|
| `Version` | Desktop Entry specification version |
| `Type` | Entry type |
| `Name` | Application name displayed in menus |
| `Comment` | Short application description |
| `Exec` | Command used to launch the application |
| `Icon` | Icon name or icon path |
| `Terminal` | Whether to launch through a terminal |
| `Categories` | Application menu categories |

The `[Desktop Entry]` group is required for a standard desktop application launcher.

# 🗁 Important Desktop Entry Properties

Several additional properties control launcher behavior.

**GenericName**

Provides a generic description of the application.

```ini
GenericName=Text Editor
```

**Comment**

Provides a short explanation.

```ini
Comment=Edit text files
```

**Path**

Specifies the working directory for the launched application.

```ini
Path=/home/user/Projects
```

**StartupNotify**

Controls startup notification behavior when supported.

```ini
StartupNotify=true
```

**NoDisplay**

Hides an application from normal application menus while keeping its desktop entry available to supporting desktop components.

```ini
NoDisplay=true
```

**Hidden**

Marks a desktop entry as deleted or hidden in desktop-entry lookup behavior.

```ini
Hidden=true
```

`Hidden=true` is commonly used in user-level desktop entries to suppress a corresponding system-wide entry.

**Terminal**

Determines whether the application should run in a terminal window.

```ini
Terminal=true
```

These properties should be used according to their intended semantics rather than as arbitrary visibility or execution switches.

# 🗁 The Exec Field

The `Exec` field defines the command executed when a launcher is activated.

Example:

```ini
Exec=firefox
```

It can also include arguments:

```ini
Exec=firefox --new-window
```

Launch an application with a specific file:

```ini
Exec=gedit /home/user/Documents/notes.txt
```

Launch a terminal command:

```ini
Exec=gnome-terminal
```

The `Exec` field follows Desktop Entry command-line parsing rules. It is not interpreted as a general shell command.

For example, shell operators such as pipes, redirects, and variable expansion do not automatically work as they would in Bash.

This command is not a reliable way to execute a shell pipeline directly:

```ini
Exec=command-one | command-two
```

For shell operations, explicitly invoke a shell:

```ini
Exec=bash -c "command-one | command-two"
```

Complex commands require careful quoting and argument handling. For maintainable launchers, a dedicated executable script is often preferable.

# 🗁 Desktop Entry Field Codes

Desktop Entry files support field codes that allow applications to receive files and URLs.

Common field codes include:

| Field code | Description |
|---|---|
| `%f` | One local file |
| `%F` | Multiple local files |
| `%u` | One URL |
| `%U` | Multiple URLs |
| `%i` | Application icon information |
| `%c` | Application name |
| `%k` | Location of the desktop entry |

Example:

```ini
[Desktop Entry]
Type=Application
Name=Text Editor
Exec=gedit %F
Icon=accessories-text-editor
Terminal=false
```

When files are selected and opened with this launcher, the desktop environment can pass their paths as arguments.

Field codes must be supported and expanded according to the Desktop Entry Specification.

# 🗁 Application Categories

The `Categories` property determines where an application can appear in categorized application menus.

Example:

```ini
Categories=Development;IDE;
```

Common categories include:

| Category | Purpose |
|---|---|
| `AudioVideo` | Audio and video applications |
| `Development` | Development tools |
| `Education` | Educational applications |
| `Game` | Games |
| `Graphics` | Graphics applications |
| `Network` | Network applications |
| `Office` | Office software |
| `Science` | Scientific applications |
| `Settings` | Configuration utilities |
| `System` | System administration tools |
| `Utility` | General-purpose utilities |

An application may belong to more than one category.

Categories are separated by semicolons:

```ini
Categories=Development;Utility;
```

The desktop environment determines how these categories are presented in its application menu.

# 🗁 Where Application Launchers Are Stored

Linux desktop environments search several directories for application entries.

**System-wide application launchers**

```text
/usr/share/applications/
```

Applications installed through distribution packages commonly place their launchers here.

**User-specific application launchers**

```text
~/.local/share/applications/
```

This location is appropriate for custom launchers created by an individual user.

**Flatpak application launchers**

System-wide Flatpak exports:

```text
/var/lib/flatpak/exports/share/applications/
```

User-level Flatpak exports:

```text
~/.local/share/flatpak/exports/share/applications/
```

**Snap application launchers**

Snap applications commonly expose desktop entries through:

```text
/var/lib/snapd/desktop/applications/
```

The exact locations depend on the installation method and desktop integration.

# 🗁 Listing Installed Application Launchers

List system-wide application entries:

```bash
ls /usr/share/applications/
```

List user-specific application entries:

```bash
ls ~/.local/share/applications/
```

List Flatpak application entries:

```bash
ls ~/.local/share/flatpak/exports/share/applications/ 2>/dev/null
```

List Snap application entries:

```bash
ls /var/lib/snapd/desktop/applications/ 2>/dev/null
```

Search for Firefox launchers:

```bash
find /usr/share/applications \
  ~/.local/share/applications \
  -iname '*firefox*.desktop' 2>/dev/null
```

Find entries containing a particular application name:

```bash
grep -il 'firefox' /usr/share/applications/*.desktop 2>/dev/null
```

These commands help identify where an application's launcher is installed.

# 🗁 Creating a Custom Application Launcher

You can create a custom launcher for an installed application.

For example, create a launcher for Firefox.

Create the user application directory if necessary:

```bash
mkdir -p ~/.local/share/applications
```

Create the desktop entry:

```bash
nano ~/.local/share/applications/my-firefox.desktop
```

Add the following content:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=My Firefox
Comment=Launch Firefox Web Browser
Exec=firefox --new-window
Icon=firefox
Terminal=false
Categories=Network;WebBrowser;
StartupNotify=true
```

Save the file.

The launcher should now be discoverable by the desktop environment.

Check whether Firefox is available:

```bash
command -v firefox
```

If the application is installed through Flatpak or Snap, use its appropriate launch command instead.

# 🗁 Creating a Launcher for a Custom Script

A desktop launcher can execute a shell script.

This is useful for:

* Starting development environments.
* Running maintenance scripts.
* Launching local servers.
* Opening frequently used project directories.
* Executing repetitive administrative tasks.

First, create a script:

```bash
mkdir -p ~/Scripts
nano ~/Scripts/start-development.sh
```

Example script:

```bash
#!/usr/bin/env bash

cd "$HOME/Projects" || exit 1

echo "Development environment started."
exec bash
```

Make the script executable:

```bash
chmod +x ~/Scripts/start-development.sh
```

Create a launcher:

```bash
nano ~/.local/share/applications/start-development.desktop
```

Add:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Start Development Environment
Comment=Open a development shell
Exec=/home/USERNAME/Scripts/start-development.sh
Icon=utilities-terminal
Terminal=true
Categories=Development;
```

Replace `USERNAME` with the actual username or use the real absolute path.

For a shell script that requires a terminal, `Terminal=true` allows the desktop environment to launch it in a terminal emulator.

# 🗁 Creating a Launcher for a Website

Desktop launchers can open websites using the system's URL handler.

Create a launcher:

```bash
nano ~/.local/share/applications/my-website.desktop
```

Add:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Open My Website
Comment=Open the development website
Exec=xdg-open https://example.com/
Icon=web-browser
Terminal=false
Categories=Network;
```

When selected, the launcher uses the default application associated with the URL scheme.

This is useful for frequently accessed websites and internal development dashboards.

# 🗁 Creating a Launcher for a Specific Directory

You can create a launcher that opens a frequently used directory in the default file manager.

Create a desktop entry:

```bash
nano ~/.local/share/applications/open-projects.desktop
```

Add:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Open Projects
Comment=Open the Projects directory
Exec=xdg-open /home/USERNAME/Projects
Icon=folder
Terminal=false
Categories=Utility;
```

Replace `USERNAME` with the correct account name.

The launcher opens the directory through the desktop environment's default file manager.

# 🗁 Adding a Launcher to the Ubuntu Dock

GNOME Shell and Ubuntu's Dash to Dock extension provide application favorites.

To add an application to the Dock:

1. Open the Activities Overview.
2. Search for the application.
3. Right-click its icon.
4. Select Add to Favorites.

The application icon should now appear in the Dock.

You can also add an application to favorites using its desktop entry identifier.

Inspect the current favorites:

```bash
gsettings get org.gnome.shell favorite-apps
```

Example output:

```text
['org.gnome.Nautilus.desktop', 'firefox.desktop', 'org.gnome.Terminal.desktop']
```

Add a favorite while preserving existing entries:

```bash
gsettings set org.gnome.shell favorite-apps \
"$(gsettings get org.gnome.shell favorite-apps | sed "s/]$/, 'my-firefox.desktop']/")"
```

This example assumes the existing value is a normal nonempty list and that the desktop entry identifier is correct. For routine Dock management, the graphical interface is generally safer.

# 🗁 Removing an Application from the Dock

To remove an application from Ubuntu's Dock:

1. Right-click its Dock icon.
2. Select Remove from Favorites.

Inspect the resulting favorite list:

```bash
gsettings get org.gnome.shell favorite-apps
```

Removing an application from favorites does not uninstall it.

It only removes the pinned launcher from the Dock.

# 🗁 Understanding the Difference Between Launchers and Executables

An executable is a program or script that the operating system can run.

A launcher is a desktop integration entry that describes how the application should be presented and started.

For example:

```text
/usr/bin/firefox
```

is an executable command, while:

```text
/usr/share/applications/firefox.desktop
```

is a desktop launcher.

The launcher may execute the binary directly or invoke a wrapper command.

This distinction is important when troubleshooting applications that are installed but missing from the GNOME application grid.

# 🗁 Understanding Hidden and NoDisplay Launchers

Two desktop entry properties can affect application visibility.

**NoDisplay**

```ini
NoDisplay=true
```

The application is not normally shown in application menus, but the desktop entry remains available to supporting desktop components.

This is useful for internal utilities or helper applications.

**Hidden**

```ini
Hidden=true
```

This marks an entry as deleted or hidden for desktop-entry lookup purposes.

A user-level desktop entry with `Hidden=true` can suppress a system-wide entry with the same identifier.

These properties have different meanings and should not be treated as interchangeable.

# 🗁 Understanding Application Actions

Desktop Entry files can define additional actions that appear in an application's context menu.

For example, a terminal launcher could provide a separate action for opening a terminal as an administrator.

Example:

```ini
[Desktop Entry]
Type=Application
Name=Terminal
Exec=gnome-terminal
Icon=utilities-terminal
Terminal=false
Actions=NewWindow;

[Desktop Action NewWindow]
Name=Open New Window
Exec=gnome-terminal --window
```

The `Actions` property identifies additional actions.

Each action has its own group:

```ini
[Desktop Action ActionName]
```

The action can define properties such as:

* `Name`
* `Exec`
* `Icon`

The desktop environment determines how these actions are presented.

# 🗁 Understanding DBus-Activatable Applications

Some Linux desktop applications support D-Bus activation.

D-Bus is an inter-process communication system used by desktop components and applications.

A desktop entry can declare:

```ini
DBusActivatable=true
```

When supported, the desktop environment may activate the application through its D-Bus service rather than relying exclusively on the `Exec` command.

This is common in applications integrated with GNOME and other modern Linux desktop environments.

A launcher should only declare D-Bus activation when the application actually provides the required service.

# 🗁 Making a Custom Launcher Executable

For ordinary application launchers stored in the standard applications directories, the `.desktop` file does not generally need executable permission to appear in application menus.

However, some desktop environments and file managers require executable permission before treating a desktop file placed on the desktop as a trusted launcher.

Set executable permission when needed:

```bash
chmod +x ~/Desktop/my-firefox.desktop
```

If the desktop displays an untrusted launcher prompt, use the available option to allow launching or trust the launcher.

The exact interaction depends on the desktop environment and its security behavior.

# 🗁 Refreshing Application Launcher Visibility

After creating or modifying a desktop entry, the desktop environment may need to refresh its application information.

Start by validating the launcher:

```bash
desktop-file-validate \
  ~/.local/share/applications/my-firefox.desktop
```

If the command is unavailable, install the validation utility:

```bash
sudo apt install desktop-file-utils
```

Update the desktop application database when appropriate:

```bash
update-desktop-database ~/.local/share/applications
```

For system-wide desktop entries:

```bash
sudo update-desktop-database /usr/share/applications
```

The application grid may refresh automatically. If it does not, close and reopen the Activities Overview or log out and log back in.

Do not restart GNOME Shell blindly. The restart procedure differs between X11 and Wayland sessions.

# 🗁 Troubleshooting Missing Application Launchers

An application may be installed but missing from the GNOME application grid.

Possible causes include:

* No desktop entry was installed.
* The desktop entry is malformed.
* `NoDisplay=true` hides the entry.
* A user-level `Hidden=true` entry suppresses it.
* The launcher points to a nonexistent executable.
* The application was installed through a package format with a different export location.
* The desktop environment has not refreshed its application database.

Check whether the application is installed:

```bash
command -v firefox
```

Find its desktop entry:

```bash
find /usr/share/applications \
  ~/.local/share/applications \
  -iname '*firefox*.desktop' 2>/dev/null
```

Inspect its visibility settings:

```bash
grep -E '^(Name|Exec|NoDisplay|Hidden)=' \
  /usr/share/applications/firefox.desktop
```

Validate the entry:

```bash
desktop-file-validate \
  /usr/share/applications/firefox.desktop
```

Check whether a user-level entry with the same filename overrides the system entry:

```bash
ls -l ~/.local/share/applications/firefox.desktop
```

If an application is installed through Flatpak or Snap, inspect its exported desktop entry rather than assuming the APT location.

# 🗁 Troubleshooting a Launcher That Does Not Start

A launcher may appear correctly but fail when selected.

Inspect its `Exec` command:

```bash
grep '^Exec=' \
  ~/.local/share/applications/my-firefox.desktop
```

Check whether the executable exists:

```bash
command -v firefox
```

Run the command directly in a terminal:

```bash
firefox --new-window
```

Check script permissions when the launcher runs a custom script:

```bash
ls -l ~/Scripts/start-development.sh
```

Make the script executable if necessary:

```bash
chmod +x ~/Scripts/start-development.sh
```

Also verify:

* The command uses a valid executable.
* File paths are correct.
* Arguments are properly quoted.
* Required environment variables are available.
* The launcher uses the correct terminal setting.
* The application is installed and accessible to the current user.

Running the command manually is often the quickest way to identify the underlying problem.

# 🗁 Removing a Custom Application Launcher

To remove a custom launcher, delete its user-level desktop entry.

For example:

```bash
rm ~/.local/share/applications/my-firefox.desktop
```

Refresh the application database if necessary:

```bash
update-desktop-database ~/.local/share/applications
```

Removing a launcher does not uninstall the application.

It only removes the custom desktop entry.

Avoid deleting system-wide launcher files under `/usr/share/applications/` unless you are intentionally managing a system package or custom system configuration.

# 🗁 Best Practices for Custom Launchers

* Store personal launchers in `~/.local/share/applications/`.
* Use unique and descriptive desktop entry filenames.
* Use absolute paths for custom scripts and resources.
* Ensure the executable command exists.
* Use correct MIME types and application categories.
* Avoid treating the `Exec` field as a general shell command.
* Use a dedicated script for complex startup operations.
* Validate launchers with `desktop-file-validate`.
* Use `NoDisplay` and `Hidden` according to their distinct purposes.
* Avoid modifying package-managed launchers directly.
* Back up custom desktop entries before making substantial changes.
* Use the actual desktop entry identifier when configuring Dock favorites or MIME associations.

# 🗁 Practical Lab: Create a Development Environment Launcher

**Objective:** Create a custom launcher that opens a development project in a terminal.

Create a project directory:

```bash
mkdir -p ~/Projects/demo-app
```

Create a startup script:

```bash
mkdir -p ~/Scripts
nano ~/Scripts/open-demo-app.sh
```

Add:

```bash
#!/usr/bin/env bash

PROJECT_DIR="$HOME/Projects/demo-app"

if [[ ! -d "$PROJECT_DIR" ]]; then
    echo "Project directory does not exist: $PROJECT_DIR"
    exit 1
fi

cd "$PROJECT_DIR" || exit 1

echo "Development project: $PROJECT_DIR"

exec bash
```

Make it executable:

```bash
chmod +x ~/Scripts/open-demo-app.sh
```

Create the desktop launcher:

```bash
nano ~/.local/share/applications/open-demo-app.desktop
```

Add:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Open Demo Project
Comment=Open the demo project in a terminal
Exec=/home/USERNAME/Scripts/open-demo-app.sh
Icon=utilities-terminal
Terminal=true
Categories=Development;
StartupNotify=true
```

Replace `USERNAME` with the correct Linux username.

Validate the launcher:

```bash
desktop-file-validate \
  ~/.local/share/applications/open-demo-app.desktop
```

Open the application grid and search for:

```text
Open Demo Project
```

Launch it and verify that the terminal opens in the expected directory.

# 🗁 Practical Lab: Create a Custom Website Launcher

**Objective:** Create an application-grid shortcut for a frequently used website.

Create the launcher:

```bash
nano ~/.local/share/applications/open-development-dashboard.desktop
```

Add:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Development Dashboard
Comment=Open the development dashboard
Exec=xdg-open https://example.com/
Icon=web-browser
Terminal=false
Categories=Development;Network;
```

Validate the entry:

```bash
desktop-file-validate \
  ~/.local/share/applications/open-development-dashboard.desktop
```

Search for Development Dashboard in the application grid and launch it.

The URL should open using the default web browser.

# 🗁 Knowledge Check

1. What is an application launcher?
2. What is the purpose of a `.desktop` file?
3. Where are user-specific application launchers stored?
4. What does the `Exec` field define?
5. What is the difference between a launcher and an executable?
6. What is the purpose of the `Categories` property?
7. What does `Terminal=true` do?
8. What is the difference between `NoDisplay` and `Hidden`?
9. What are Desktop Entry field codes?
10. How can you create a custom launcher?
11. How can you validate a desktop entry?
12. How can you add an application to the Ubuntu Dock?
13. Why might an installed application be missing from the application grid?
14. Why should complex shell commands be placed in a separate script?
15. What is the purpose of the `Actions` property?

# 🗁 Key Takeaways

* Application launchers provide desktop shortcuts for starting graphical applications.
* Linux desktop environments commonly use `.desktop` files to define application launchers.
* The `Exec` property specifies the command used to start an application.
* Desktop entries can include icons, categories, startup behavior, and supported file types.
* System-wide launchers are commonly stored in `/usr/share/applications/`.
* User-specific launchers belong in `~/.local/share/applications/`.
* Custom launchers can start applications, scripts, websites, and frequently used directories.
* GNOME uses desktop entries to populate application menus and the application grid.
* `desktop-file-validate` helps identify malformed desktop entries.
* Custom launchers should use correct paths, valid commands, and appropriate permissions.

# 🗁 Further Reading

* Desktop Entry Specification: <https://specifications.freedesktop.org/desktop-entry-spec/latest/>
* Desktop Menu Specification: <https://specifications.freedesktop.org/menu-spec/latest/>
* XDG Base Directory Specification: <https://specifications.freedesktop.org/basedir-spec/latest/>
* GNOME Documentation: <https://help.gnome.org/>
* Ubuntu Desktop Documentation: <https://documentation.ubuntu.com/desktop/>
* `desktop-file-validate` Manual: <https://manpages.ubuntu.com/manpages/noble/en/man1/desktop-file-validate.1.html>
* `update-desktop-database` Manual: <https://manpages.ubuntu.com/manpages/noble/en/man1/update-desktop-database.1.html>
