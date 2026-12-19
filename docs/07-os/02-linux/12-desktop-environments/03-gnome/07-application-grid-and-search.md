# GNOME Application Grid and Search

The GNOME Application Grid provides a visual interface for browsing and launching installed graphical applications. It is accessible through the Activities Overview and allows users to find applications without remembering their executable names or navigating the command line.

GNOME Search complements the application grid by allowing users to locate applications and other supported content by typing keywords.

This document explains how the application grid is organized, how application search works, how to manage application launchers, and how to troubleshoot common search problems.

# 🗁 Understanding the Application Grid

The Application Grid is a full-screen application launcher displayed within GNOME Shell.

It presents installed applications as icons, usually arranged in rows and columns.

Users can open the grid to:

* Browse installed applications.
* Launch graphical programs.
* Search for applications.
* Navigate between application pages.
* Access application folders where supported.
* Find applications without using the terminal.

### 🖆 Opening the Application Grid

There are several ways to open the application grid.

**Using the Activities Overview:**

1. Press `Super` to open the Activities Overview.
2. Select the application grid button, usually represented by a grid of dots.
3. Browse the installed applications.

**Using the keyboard shortcut:**

```text
Super + A
```

This shortcut opens the application grid directly in standard GNOME configurations.

**Using the mouse:**

1. Open the Activities Overview.
2. Select the application grid icon.
3. Browse the available applications.

The exact appearance and navigation behavior may differ between GNOME versions and distributions.

### 🖆 Application Grid Layout

The application grid organizes application icons into a visual layout.

```mermaid
flowchart TD
    A["GNOME Shell"] --> B["Application Grid"]
    B --> C["Application Icons"]
    B --> D["Application Folders"]
    B --> E["Application Pages"]
    C --> F["Launch Application"]
    D --> G["Open Folder"]
    G --> H["Select Application"]
    H --> F
    E --> I["Navigate Between Pages"]
    I --> C
```

Each application icon represents an application launcher registered with the desktop environment.

# 🗁 Application Launchers

GNOME uses desktop entry files to identify and launch graphical applications.

These files commonly use the `.desktop` extension and follow the Desktop Entry Specification.

### 🖆 What Is a Desktop Entry File?

A desktop entry file contains metadata about an application.

It can define:

* Application name.
* Application description.
* Executable command.
* Application icon.
* Application category.
* Startup behavior.
* Whether the application should appear in menus.

Example:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=Example Editor
Comment=An example text editor
Exec=example-editor
Icon=accessories-text-editor
Terminal=false
Categories=Utility;TextEditor;
```

Important fields:

| Field | Purpose |
|---|---|
| `Type` | Defines the desktop entry type |
| `Name` | Application name displayed in menus |
| `Comment` | Application description |
| `Exec` | Command used to launch the application |
| `Icon` | Application icon identifier or path |
| `Terminal` | Specifies whether to launch through a terminal |
| `Categories` | Application categories used by menus |

### 🖆 Desktop Entry File Locations

Desktop application launchers are commonly stored in these locations:

| Location | Purpose |
|---|---|
| `/usr/share/applications/` | System-wide application launchers |
| `/usr/local/share/applications/` | Locally installed system-wide launchers |
| `~/.local/share/applications/` | User-specific application launchers |

User-specific launchers can override system-wide launchers with the same desktop file ID.

Flatpak and other application packaging systems may also provide desktop entries through their own installation locations.

### 🖆 Inspecting Application Launchers

List system-wide application launchers:

```bash
ls /usr/share/applications/
```

List user-specific launchers:

```bash
ls ~/.local/share/applications/
```

Search for a particular application:

```bash
find /usr/share/applications ~/.local/share/applications \
  -iname '*firefox*.desktop' 2>/dev/null
```

The result depends on how the application was installed.

### 🖆 Launching an Application from a Desktop File

The `gtk-launch` command can launch applications using their desktop entry IDs.

For example:

```bash
gtk-launch firefox
```

The desktop entry ID is generally the desktop file name without the `.desktop` suffix.

If the application uses a different desktop entry ID, use that ID instead.

# 🗁 Navigating the Application Grid

### 🖆 Browsing Applications

Users can browse applications visually by opening the application grid.

Typical interactions include:

* Clicking an icon to launch an application.
* Scrolling to navigate through application pages.
* Selecting a folder to view grouped applications.
* Returning to the previous grid view.

The exact controls depend on the GNOME version and input device.

### 🖆 Application Pages

When many applications are installed, GNOME may distribute application icons across multiple pages.

Users can navigate between pages using the page indicators or supported touchpad and mouse gestures.

This makes the grid useful even when a system has a large application collection.

### 🖆 Application Folders

GNOME can group applications into folders.

Folders help organize related applications and reduce clutter.

Examples include:

| Folder | Example Applications |
|---|---|
| Utilities | Calculator, Text Editor |
| Internet | Web Browser, Email Client |
| Graphics | Image Editor, Image Viewer |
| Development | IDEs, Code Editors |
| Multimedia | Audio Player, Video Player |

Folder organization can be managed through supported GNOME interfaces, desktop customization tools, or extensions.

### 🖆 Moving Applications into Folders

In GNOME versions that support drag-and-drop application organization:

1. Open the application grid.
2. Select and hold an application icon.
3. Drag it onto another application or an existing folder.
4. Release the icon to create or update the folder.

To remove an application from a folder, open the folder and drag the application back into the main grid where supported.

# 🗁 GNOME Application Search

GNOME Search allows users to find applications and other supported content directly from the Activities Overview.

Instead of browsing application pages, users can type a search query.

### 🖆 Searching for Applications

To search for an application:

1. Press `Super`.
2. Start typing the application name.
3. Review the matching results.
4. Select the application or press `Enter` when the desired result is selected.

For example:

```text
firefox
```

GNOME displays matching application results when Firefox is installed and its launcher is available.

Other examples:

```text
terminal
calculator
files
text editor
settings
```

### 🖆 Searching for Application Categories

Search can also help users find applications by their names and descriptions.

For example:

```text
image editor
music player
web browser
system monitor
```

Results depend on the metadata exposed by installed desktop entries and the available search providers.

### 🖆 Search Results

Search results may include different types of content.

| Result Type | Example |
|---|---|
| Applications | Firefox, Terminal |
| Files | Documents and folders |
| Settings | Display, Keyboard |
| Contacts | People from supported contact services |
| Other content | Results supplied by installed search providers |

Not every GNOME installation provides every result type.

# 🗁 How GNOME Search Works

GNOME Shell uses search providers to collect results from different desktop components.

When a user enters a query, GNOME Shell communicates with available providers and displays their results.

### 🖆 Search Architecture

```mermaid
flowchart TD
    A["User"] --> B["Activities Overview"]
    B --> C["Search Entry"]
    C --> D["GNOME Shell Search"]
    D --> E["Search Providers"]
    E --> F["Application Search"]
    E --> G["File Search"]
    E --> H["Settings Search"]
    E --> I["Other Providers"]
    F --> J["Search Results"]
    G --> J
    H --> J
    I --> J
    J --> K["Display Results"]
    K --> L["User Selects Result"]
    L --> M["Launch Application or Open Content"]
```

### 🖆 Application Search Provider

The application search provider searches registered application launchers.

It uses application metadata to identify matching programs.

For example, a search for `terminal` may match an application whose desktop entry contains the name or description of a terminal emulator.

### 🖆 File Search Provider

File search can locate documents and folders.

Its behavior depends on the installed search infrastructure and configuration.

Some GNOME environments use Tracker-based indexing services for content discovery.

### 🖆 Settings Search Provider

The settings search provider can expose relevant configuration pages.

For example, searching for `keyboard` may display keyboard-related system settings.

### 🖆 Search Provider Extensions

Additional applications may integrate with GNOME Shell search through supported provider mechanisms.

These integrations can expand search beyond the default application and system results.

# 🗁 Managing Application Visibility

Not every desktop entry must appear in the application grid.

Desktop entry files can contain settings that influence application visibility.

### 🖆 The NoDisplay Key

The `NoDisplay` key controls whether an application should be displayed in application menus.

Example:

```ini
[Desktop Entry]
Type=Application
Name=Internal Utility
Exec=internal-utility
Icon=application-x-executable
NoDisplay=true
```

When `NoDisplay=true` is set, the application is generally hidden from normal application menus.

It may still be accessible through other mechanisms.

### 🖆 The Hidden Key

The `Hidden` key can be used in desktop entry files to indicate that an entry should be treated as deleted.

This is particularly relevant when a user-specific desktop entry overrides a system-wide entry.

Example:

```ini
[Desktop Entry]
Hidden=true
```

Unlike `NoDisplay`, `Hidden` is not simply a presentation preference. It can act as a deletion marker for desktop entry lookup.

### 🖆 The OnlyShowIn and NotShowIn Keys

These keys restrict application visibility to specified desktop environments.

Example:

```ini
[Desktop Entry]
OnlyShowIn=GNOME;
```

The application is intended to appear only in the GNOME desktop environment.

Another example:

```ini
[Desktop Entry]
NotShowIn=GNOME;
```

The application is intended not to appear in GNOME menus.

These keys are interpreted according to the Desktop Entry Specification.

# 🗁 Creating a Custom Application Launcher

Users can create custom desktop entries to launch scripts, development tools, or applications with specific arguments.

### 🖆 Create a Desktop Entry File

Create a user-specific applications directory if it does not already exist:

```bash
mkdir -p ~/.local/share/applications
```

Create a new launcher:

```bash
nano ~/.local/share/applications/my-tool.desktop
```

Add the following content:

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=My Development Tool
Comment=Launch my development script
Exec=/home/username/scripts/my-tool.sh
Icon=utilities-terminal
Terminal=true
Categories=Development;Utility;
```

Replace the example path with the actual script location.

### 🖆 Make the Script Executable

If the launcher runs a shell script, ensure the script has executable permissions.

```bash
chmod +x ~/scripts/my-tool.sh
```

### 🖆 Make the Launcher Executable

Set executable permissions on the desktop entry:

```bash
chmod +x ~/.local/share/applications/my-tool.desktop
```

### 🖆 Validate the Desktop Entry

Use the desktop-file validation utility:

```bash
desktop-file-validate ~/.local/share/applications/my-tool.desktop
```

If the command is unavailable, install the package providing it:

```bash
sudo apt install desktop-file-utils
```

Correct any reported desktop entry specification errors.

### 🖆 Launch the Custom Application

The application should become available through GNOME application search and the application grid after the desktop environment recognizes the entry.

It can also be launched using:

```bash
gtk-launch my-tool
```

Here, `my-tool` is the desktop entry ID derived from `my-tool.desktop`.

# 🗁 Managing Applications Installed Through Different Package Systems

Ubuntu and other Linux distributions support multiple application packaging systems.

These systems may install application launchers in different locations.

### 🖆 APT Applications

Applications installed through APT commonly provide desktop entries under:

```text
/usr/share/applications/
```

Example:

```bash
sudo apt install gnome-calculator
```

### 🖆 Flatpak Applications

Flatpak applications commonly provide desktop entries under:

```text
/var/lib/flatpak/exports/share/applications/
```

For user-installed Flatpak applications, the location commonly includes:

```text
~/.local/share/flatpak/exports/share/applications/
```

Install a Flatpak application:

```bash
flatpak install flathub org.gimp.GIMP
```

Launch it:

```bash
flatpak run org.gimp.GIMP
```

### 🖆 Snap Applications

Snap applications integrate with the desktop through their installed application launchers and desktop integration mechanisms.

List installed Snap packages:

```bash
snap list
```

Search for Snap desktop entries:

```bash
find /var/lib/snapd/desktop/applications \
  -name '*.desktop' 2>/dev/null
```

The exact launcher names depend on the installed Snap applications.

# 🗁 Troubleshooting Application Grid and Search

### 🖆 Application Does Not Appear in the Grid

Possible causes include:

* The application is not installed.
* Its desktop entry file is missing.
* The desktop entry contains invalid metadata.
* The application is hidden using `NoDisplay` or `Hidden`.
* The desktop session has not refreshed its application information.

Check whether the application launcher exists:

```bash
find /usr/share/applications ~/.local/share/applications \
  -iname '*application-name*.desktop' 2>/dev/null
```

Validate the launcher:

```bash
desktop-file-validate /path/to/application.desktop
```

Replace the example path with the actual desktop entry file.

### 🖆 Application Search Does Not Find an Installed Program

Check whether the application has a desktop entry:

```bash
ls /usr/share/applications/
```

Check whether its launcher contains the expected application name:

```bash
grep -i 'Name=' /usr/share/applications/example.desktop
```

Replace `example.desktop` with the actual desktop entry filename.

If the application was installed through Flatpak or Snap, inspect the corresponding launcher location.

### 🖆 Application Appears More Than Once

Duplicate entries can occur when:

* Multiple package systems install launchers for the same application.
* User-specific and system-wide launchers have different desktop IDs.
* An application provides multiple launchers.
* Old desktop entries remain after an application is removed.

Inspect matching entries:

```bash
find /usr/share/applications ~/.local/share/applications \
  -iname '*application-name*.desktop' 2>/dev/null
```

Determine which package or application owns each entry before removing anything.

### 🖆 Application Icon Is Missing

Check the `Icon` field:

```bash
grep '^Icon=' /path/to/application.desktop
```

The icon value may be:

* An icon theme name.
* An absolute path to an image.
* A symbolic icon identifier.

Verify that the referenced icon is available in the system or current icon theme.

### 🖆 Application Grid Does Not Refresh

If a newly installed application does not immediately appear:

1. Confirm that its installation completed successfully.
2. Check whether the desktop entry exists.
3. Validate the desktop entry.
4. Wait briefly for desktop application discovery to update.
5. Log out and log back in if necessary.

On Wayland sessions, restarting GNOME Shell through the traditional X11 `Alt + F2`, `r` workflow is generally unavailable. Logging out and back in is a practical way to restart the desktop session.

# 🗁 Practical Examples

### 🖆 Example: Find and Launch a Terminal

1. Press `Super`.
2. Type `terminal`.
3. Select the terminal application.
4. Start working in the terminal.

This avoids navigating through multiple application pages.

### 🖆 Example: Create a Development Launcher

Create a launcher for a development script:

```ini
[Desktop Entry]
Type=Application
Name=Start Development Environment
Comment=Start local development services
Exec=/home/username/projects/start-dev.sh
Icon=utilities-terminal
Terminal=true
Categories=Development;
```

Ensure that the script exists and has executable permissions.

After creating and validating the desktop entry, locate it using GNOME Search.

### 🖆 Example: Inspect All Available Application Launchers

Search the common desktop entry locations:

```bash
find \
  /usr/share/applications \
  /usr/local/share/applications \
  ~/.local/share/applications \
  -type f \
  -name '*.desktop' 2>/dev/null
```

This provides a useful overview of the launchers available in those locations.

It does not include every possible launcher location used by all packaging systems.

# 🗁 Best Practices

* Use GNOME Search for frequently launched applications.
* Organize related applications into folders when useful.
* Keep custom launchers in `~/.local/share/applications/`.
* Use valid desktop entry fields.
* Validate custom desktop entries with `desktop-file-validate`.
* Use absolute paths for custom scripts and executables when appropriate.
* Avoid modifying system-wide desktop entries unless necessary.
* Investigate duplicate launchers before deleting files.
* Understand the difference between `NoDisplay` and `Hidden`.
* Check the installation source when an application launcher cannot be found.

# 🗁 Knowledge Check

1. What is the purpose of the GNOME Application Grid?
2. Which keyboard shortcut commonly opens the application grid?
3. What is a desktop entry file?
4. Where are system-wide desktop entry files commonly stored?
5. Where should user-specific application launchers be stored?
6. What is the purpose of the `Exec` field?
7. What is the difference between `NoDisplay` and `Hidden`?
8. What is a GNOME Shell search provider?
9. Which command validates a desktop entry file?
10. How can users create a custom application launcher?

### 🖆 Practical Exercises

**Exercise 1: Explore the Application Grid**

* Open the GNOME Application Grid.
* Browse installed applications.
* Navigate between application pages.
* Open an application.
* Return to the application grid.

**Exercise 2: Search for Applications**

Search for the following applications:

```text
terminal
calculator
files
settings
```

Observe how GNOME presents matching results.

**Exercise 3: Inspect Desktop Entries**

Run:

```bash
ls /usr/share/applications/
```

Choose an application launcher and inspect its metadata:

```bash
cat /usr/share/applications/example.desktop
```

Replace `example.desktop` with an existing filename.

**Exercise 4: Create a Custom Launcher**

* Create a simple shell script.
* Make the script executable.
* Create a corresponding `.desktop` file.
* Validate the desktop entry.
* Launch it from GNOME Search.

**Exercise 5: Investigate Application Visibility**

Find a desktop entry containing `NoDisplay`, `Hidden`, `OnlyShowIn`, or `NotShowIn`.

Explain how its visibility is affected by those fields.

# 🗁 Key Takeaways

* The GNOME Application Grid provides a visual interface for launching installed applications.
* GNOME Search provides a faster way to locate applications and supported content.
* Desktop entry files describe how graphical applications are presented and launched.
* System-wide and user-specific launchers are stored in different locations.
* The Desktop Entry Specification defines fields such as `Name`, `Exec`, `Icon`, `NoDisplay`, and `Hidden`.
* Applications installed through APT, Flatpak, and Snap can use different launcher locations.
* Custom desktop entries make it possible to integrate scripts and development tools into the desktop environment.

# 🗁 Further Reading

* [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/)
* [GNOME Desktop Documentation](https://help.gnome.org/)
* [GNOME Shell Source Code](https://gitlab.gnome.org/GNOME/gnome-shell)
* [Flatpak Documentation](https://docs.flatpak.org/)
* [Snap Documentation](https://snapcraft.io/docs)
