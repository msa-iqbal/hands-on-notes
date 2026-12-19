# GNOME Activities Overview

The GNOME Activities Overview is a central workspace for navigating the GNOME desktop. It provides a visual overview of open windows, workspaces, installed applications, and application search.

Instead of managing every window directly from the desktop, users can enter the Activities Overview to find applications, switch between tasks, organize windows, and move between workspaces.

This document explains how the Activities Overview works, how to access it, and how to use its features effectively.

# 🗁 What Is the Activities Overview?

The Activities Overview is a GNOME Shell interface that presents an overview of the current desktop session.

It provides access to several important desktop features:

* Open application windows.
* Workspace navigation.
* Application search.
* Application launcher.
* Window selection and management.
* Access to applications and system tools.

The overview is designed to make multitasking easier by providing a single place to navigate between running applications and available workspaces.

### 🖆 Main Components

The Activities Overview generally contains the following components:

| Component | Purpose |
|---|---|
| Search field | Searches for applications, files, settings, and other supported content |
| Window overview | Displays currently open application windows |
| Workspace thumbnails | Shows available workspaces and their windows |
| Application grid | Provides access to installed applications |
| Dash | Provides quick access to favorite and running applications |

The exact appearance can vary depending on the GNOME version, distribution, extensions, and desktop configuration.

### 🖆 Activities Overview Architecture

The Activities Overview is part of GNOME Shell rather than a separate application.

```mermaid
flowchart TD
    A["GNOME Desktop Session"] --> B["GNOME Shell"]
    B --> C["Activities Overview"]
    C --> D["Window Overview"]
    C --> E["Workspace Navigation"]
    C --> F["Application Search"]
    C --> G["Application Grid"]
    C --> H["Dash"]
    D --> I["Window Management"]
    E --> I
    F --> J["Search Providers"]
    G --> K["Application Launcher"]
    H --> K
```

# 🗁 Opening the Activities Overview

GNOME provides several ways to open the Activities Overview.

### 🖆 Using the Activities Button

On a standard GNOME desktop, the Activities button is located in the upper-left corner of the top bar.

To open the overview:

1. Move the pointer to the Activities button.
2. Click Activities.
3. The desktop transitions into the Activities Overview.

Click Activities again or select a window to leave the overview.

The Activities button may look different or be absent in customized GNOME environments.

### 🖆 Using the Super Key

The Super key is usually the Windows key on a standard PC keyboard.

Pressing it opens the Activities Overview.

```text
Super
```

This is one of the fastest ways to access the overview.

### 🖆 Using Keyboard Shortcuts

GNOME provides keyboard shortcuts for opening the overview and navigating desktop features.

| Shortcut | Action |
|---|---|
| `Super` | Open Activities Overview |
| `Super + A` | Open the application grid |
| `Super + S` | Open workspace overview in supported GNOME versions |
| `Esc` | Close or exit the current overview interface |
| `Alt + Tab` | Switch between open applications |
| `Super + Tab` | Switch between applications in supported configurations |

Keyboard shortcuts can differ between GNOME versions and distributions. They may also be changed through keyboard settings or extensions.

### 🖆 Using Hot Corners

GNOME supports hot-corner behavior that can open the Activities Overview when the pointer reaches the upper-left corner of the screen.

On Ubuntu GNOME, this behavior may be enabled by default or controlled through desktop settings and extensions.

To use a hot corner:

1. Move the pointer to the configured screen corner.
2. Wait for the overview to appear.
3. Select the desired window, workspace, or application.

Hot-corner behavior is configurable and may differ across distributions.

# 🗁 Understanding the Activities Overview Interface

The Activities Overview organizes desktop navigation into several visual areas.

### 🖆 Search Field

The search field allows users to find applications and other content without manually browsing application menus.

For example, entering:

```text
terminal
```

may display installed terminal applications.

Entering:

```text
settings
```

may display system configuration tools.

Depending on enabled search providers, search can also return:

* Installed applications.
* Files and folders.
* System settings.
* Contacts.
* Calendar information.
* Other searchable content.

The available results depend on the GNOME version, installed applications, search-provider configuration, and distribution.

### 🖆 Window Overview

The window overview displays open application windows as thumbnails.

This makes it easier to identify and switch between running applications.

For example, if a user has a browser, code editor, and terminal open, the overview can display all three windows simultaneously.

```mermaid
flowchart TD
    A["Activities Overview"] --> B["Open Windows"]
    B --> C["Web Browser"]
    B --> D["Code Editor"]
    B --> E["Terminal"]
    C --> F["Select Window"]
    D --> F
    E --> F
    F --> G["Return to Selected Application"]
```

Selecting a window returns the desktop to that application.

### 🖆 Workspace Thumbnails

Workspace thumbnails appear in the overview and represent virtual desktops.

Each workspace can contain its own collection of application windows.

For example:

| Workspace | Example Tasks |
|---|---|
| Workspace 1 | Web development |
| Workspace 2 | Documentation and research |
| Workspace 3 | Communication |
| Workspace 4 | System administration |

Workspace navigation helps separate unrelated activities without requiring multiple physical monitors.

### 🖆 Dash

The Dash is an application launcher displayed in the Activities Overview.

It commonly contains:

* Favorite applications.
* Running applications.
* Application icons.
* Application launch shortcuts.

Users can select an application icon to open it or switch to an existing instance.

In Ubuntu, the Dash may also be visible on the desktop as the Ubuntu Dock, depending on the desktop configuration.

### 🖆 Application Grid

The application grid displays installed graphical applications.

It provides an alternative to searching for an application by name.

Users can browse application icons, navigate between application pages, and launch programs.

The application grid is explained in detail in the next document.

# 🗁 Working with Windows

The Activities Overview provides visual window management.

### 🖆 Selecting an Open Window

To switch to an open application:

1. Open the Activities Overview.
2. Locate the desired application window.
3. Click its thumbnail.
4. GNOME returns to the selected window.

This is useful when several applications are open simultaneously.

### 🖆 Moving Windows Between Workspaces

GNOME allows users to move application windows between workspaces.

A typical workflow is:

1. Open the Activities Overview.
2. Locate the window.
3. Drag the window thumbnail to another workspace.
4. Release the mouse button.

The window is moved to the selected workspace.

The available drag-and-drop behavior can vary depending on GNOME version and desktop configuration.

### 🖆 Opening Multiple Application Windows

Applications can have multiple windows open at the same time.

For example, a browser may have separate windows for development documentation and application testing.

The overview displays these windows individually, making it easier to select the correct one.

### 🖆 Managing Windows with the Keyboard

Keyboard navigation can reduce the need for mouse interaction.

Useful shortcuts include:

| Shortcut | Action |
|---|---|
| `Alt + Tab` | Switch between applications |
| `Alt +` | Switch between windows of the current application on some configurations |
| `Super + Up` | Maximize the current window in supported configurations |
| `Super + Down` | Restore or unmaximize the current window in supported configurations |
| `Super + Left` | Tile the current window to the left in supported configurations |
| `Super + Right` | Tile the current window to the right in supported configurations |

Shortcut behavior depends on the desktop environment and configured keyboard bindings.

# 🗁 Searching from Activities Overview

GNOME integrates application and content search into the Activities Overview.

### 🖆 Searching for Applications

To launch an application:

1. Press `Super`.
2. Start typing the application name.
3. Review the search results.
4. Select the desired application.

For example:

```text
Super
firefox
Enter
```

GNOME searches for Firefox and can launch it from the results.

### 🖆 Searching for System Settings

Users can also search for system configuration tools.

Examples:

```text
display
keyboard
network
bluetooth
sound
power
```

Selecting a matching result opens the relevant settings interface when the corresponding search provider is available.

### 🖆 Searching for Files

GNOME can search for files and folders through supported search providers.

For example:

```text
project-notes
```

The results depend on file indexing, search configuration, and the availability of the relevant search provider.

### 🖆 Search Providers

Search providers are components that supply results to the GNOME Shell search interface.

They allow different applications and desktop services to contribute searchable information.

```mermaid
flowchart TD
    A["User Search Query"] --> B["GNOME Shell Search"]
    B --> C["Search Providers"]
    C --> D["Application Provider"]
    C --> E["File Provider"]
    C --> F["Settings Provider"]
    C --> G["Other Providers"]
    D --> H["Combined Search Results"]
    E --> H
    F --> H
    G --> H
    H --> I["Display Results"]
```

The available providers depend on installed software and system configuration.

# 🗁 Customizing Activities Overview

GNOME provides several ways to customize the overview experience.

Some settings are available through GNOME Settings, while advanced behavior may require GNOME Tweaks, extensions, or configuration tools.

### 🖆 Hot Corner Configuration

Users may enable or disable hot-corner behavior depending on their GNOME version and installed extensions.

On Ubuntu, the Extensions application or Extension Manager may provide additional controls.

### 🖆 Dash Customization

The Dash can be customized through supported desktop settings and extensions.

Common customization options include:

* Changing its position.
* Adjusting icon size.
* Configuring auto-hide behavior.
* Managing favorite applications.
* Changing visibility.
* Adjusting panel appearance.

Ubuntu Dock settings provide several of these options in Ubuntu's GNOME-based desktop.

### 🖆 Overview Extensions

GNOME Shell extensions can modify the Activities Overview.

Examples of possible modifications include:

* Alternative workspace layouts.
* Additional overview controls.
* Improved window navigation.
* Custom application launchers.
* Additional search functionality.
* Overview appearance adjustments.

Extensions should be compatible with the installed GNOME Shell version.

### 🖆 Configuration Through gsettings

GNOME uses GSettings as a configuration system for many desktop components.

The `gsettings` command-line utility can inspect and modify supported settings.

Check the available schemas:

```bash
gsettings list-schemas
```

Inspect keys in a schema:

```bash
gsettings list-keys org.gnome.desktop.interface
```

Read a setting:

```bash
gsettings get org.gnome.desktop.interface enable-animations
```

Change a setting:

```bash
gsettings set org.gnome.desktop.interface enable-animations false
```

This example disables interface animations. It is not a dedicated Activities Overview setting.

To restore the default value:

```bash
gsettings reset org.gnome.desktop.interface enable-animations
```

Always inspect the relevant schema and key before changing desktop configuration.

# 🗁 Troubleshooting Activities Overview

The Activities Overview is part of GNOME Shell. Problems with the overview may therefore be related to Shell extensions, graphics drivers, session configuration, or the desktop session itself.

### 🖆 Activities Overview Does Not Open

Possible causes include:

* GNOME Shell becoming unresponsive.
* A keyboard shortcut being reassigned.
* An extension interfering with Shell behavior.
* A desktop session problem.

Try the following checks:

1. Click the Activities button.
2. Press the Super key.
3. Check the keyboard shortcut configuration.
4. Disable recently installed GNOME Shell extensions.
5. Log out and start a new desktop session if necessary.

### 🖆 Search Does Not Return Applications

Possible causes include:

* The application is not installed.
* Its desktop launcher file is missing or invalid.
* Search providers are disabled.
* GNOME Shell has not refreshed its application information.

Check whether the application is installed:

```bash
which firefox
```

For applications installed through Ubuntu packages:

```bash
dpkg -l | grep firefox
```

The `which` command checks whether an executable is available through the current `PATH`. It does not verify every possible graphical application installation.

### 🖆 Activities Overview Becomes Slow

Potential causes include:

* Too many active applications.
* Resource-intensive GNOME Shell extensions.
* High CPU or memory usage.
* Graphics driver problems.
* Large numbers of windows or workspaces.

Inspect system resource usage:

```bash
top
```

Check memory usage:

```bash
free -h
```

Inspect GNOME Shell-related processes:

```bash
ps aux | grep gnome-shell
```

On systems using GNOME Shell, excessive extension activity or graphics rendering issues can contribute to poor overview performance.

### 🖆 Disable Extensions for Troubleshooting

List enabled GNOME Shell extensions:

```bash
gnome-extensions list --enabled
```

Disable a specific extension:

```bash
gnome-extensions disable extension-name@example.com
```

Re-enable it:

```bash
gnome-extensions enable extension-name@example.com
```

Replace the example extension identifier with the actual identifier returned by the extension list.

If the problem disappears after disabling an extension, investigate its compatibility and configuration before removing it.

# 🗁 Practical Examples

### 🖆 Example: Switching Between Development Applications

Suppose a developer is working with:

* Visual Studio Code.
* Firefox.
* GNOME Terminal.
* A file manager.

A practical workflow is:

1. Open the Activities Overview using `Super`.
2. Select the required application window.
3. Switch between applications as needed.
4. Use workspace thumbnails to move between separate tasks.

This approach reduces the need to minimize and maximize windows repeatedly.

### 🖆 Example: Organizing Development Workspaces

A developer can separate activities into virtual desktops.

```mermaid
flowchart TD
    A["GNOME Desktop"] --> B["Workspace 1"]
    A --> C["Workspace 2"]
    A --> D["Workspace 3"]
    B --> E["Code Editor"]
    B --> F["Terminal"]
    C --> G["Browser"]
    C --> H["Documentation"]
    D --> I["Email"]
    D --> J["Communication Tools"]
```

This arrangement keeps development, research, and communication tasks organized.

### 🖆 Example: Launching an Application Without the Mouse

To open a terminal quickly:

1. Press `Super`.
2. Type `terminal`.
3. Select the terminal result or press `Enter` when it is selected.

This workflow is particularly useful for keyboard-oriented users.

# 🗁 Best Practices

* Use the Super key to access the overview quickly.
* Keep unrelated tasks on separate workspaces.
* Use application search instead of manually browsing large application lists.
* Keep the Dash limited to frequently used applications.
* Avoid installing unnecessary GNOME Shell extensions.
* Check extension compatibility after GNOME upgrades.
* Use keyboard shortcuts for frequent window-management operations.
* Investigate Shell extensions when the overview becomes unstable or slow.

# 🗁 Knowledge Check

1. What is the primary purpose of the GNOME Activities Overview?
2. Which keyboard key commonly opens the Activities Overview?
3. What information is displayed in the window overview?
4. What are workspace thumbnails used for?
5. What is the purpose of the Dash?
6. How can users search for installed applications?
7. What is a GNOME Shell search provider?
8. How can an application window be moved to another workspace?
9. Which command lists enabled GNOME Shell extensions?
10. How can extensions affect Activities Overview performance?

### 🖆 Practical Exercises

**Exercise 1: Open the Activities Overview**

* Open the GNOME desktop.
* Press the Super key.
* Identify the search field, window overview, Dash, and workspace thumbnails.
* Exit the overview.

**Exercise 2: Launch Applications**

* Open the Activities Overview.
* Search for Terminal.
* Launch it.
* Repeat the process for a web browser and file manager.

**Exercise 3: Manage Workspaces**

* Open multiple applications.
* Create or access additional workspaces.
* Move an application window to another workspace.
* Switch between the workspaces.

**Exercise 4: Inspect GNOME Extensions**

Run:

```bash
gnome-extensions list --enabled
```

Identify the enabled extensions and investigate which ones modify desktop navigation or window management.

# 🗁 Key Takeaways

* The Activities Overview is a central GNOME Shell navigation interface.
* It provides access to open windows, workspaces, application search, and the application grid.
* The Super key is the primary keyboard shortcut for opening it.
* Search providers allow different desktop components to contribute search results.
* GNOME Shell extensions can customize the overview and its behavior.
* Troubleshooting often involves checking extensions, keyboard shortcuts, and GNOME Shell performance.

# 🗁 Further Reading

* [GNOME Desktop Documentation](https://help.gnome.org/)
* [GNOME Shell](https://gitlab.gnome.org/GNOME/gnome-shell)
* [GNOME Shell Extensions](https://extensions.gnome.org/)
* [GNOME Developer Documentation](https://developer.gnome.org/)
* [Ubuntu Desktop Documentation](https://documentation.ubuntu.com/desktop/)
