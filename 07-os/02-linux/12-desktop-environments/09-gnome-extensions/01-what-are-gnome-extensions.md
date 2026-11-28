# What Are GNOME Extensions?

GNOME Extensions are small software components that extend or modify the functionality and appearance of the GNOME desktop environment.

They allow users to customize the desktop beyond the options available in the standard GNOME Settings application.

With extensions, you can modify the Ubuntu Dock, customize the top bar, add system indicators, manage workspaces, improve window management, and introduce additional desktop features.

# 🗁 Understanding GNOME Extensions

GNOME Shell provides the desktop interface, including:

* Top bar and system indicators.
* Activities Overview.
* Application launcher.
* Workspaces.
* Window management.
* Quick Settings.
* Desktop notifications.

GNOME Extensions interact with GNOME Shell to add new functionality or modify existing behavior.

For example, an extension can:

* Add a customizable application dock.
* Display CPU, RAM, and network usage.
* Add a clipboard manager.
* Change the appearance of the top bar.
* Provide additional workspace controls.
* Add application menus and system indicators.

# 🗁 How GNOME Extensions work

GNOME Extensions use JavaScript and GNOME Shell APIs to interact with the desktop environment.

An extension typically contains:

* `metadata.json`: Defines extension information and compatibility.
* `extension.js`: Contains the extension's main implementation.
* `stylesheet.css`: Defines optional visual styling.
* `prefs.js`: Implements an optional preferences interface.
* `schemas/`: Contains GSettings schemas for extension configuration.
* Additional assets such as icons, images, and supporting files.

A simplified extension structure:

```text
my-extension/
├── metadata.json
├── extension.js
├── prefs.js
├── stylesheet.css
└── schemas/
    └── org.gnome.shell.extensions.my-extension.gschema.xml
```

Not every extension requires all these files. The actual structure depends on its features and implementation.

# 🗁 Understanding extension metadata

The `metadata.json` file describes the extension and its compatibility.

Example:

```json
{
  "uuid": "my-extension@example.com",
  "name": "My GNOME Extension",
  "description": "An example GNOME Shell extension",
  "shell-version": [
    "46",
    "47"
  ],
  "version": 1
}
```

Important fields:

| Field | Description |
|---|---|
| `uuid` | Unique identifier of the extension |
| `name` | Extension name |
| `description` | Explanation of its functionality |
| `shell-version` | GNOME Shell versions supported by the extension |
| `version` | Extension version |

The UUID is particularly important because GNOME uses it to identify and manage extensions.

# 🗁 Understanding extension.js

The `extension.js` file contains the extension's main functionality.

A simplified example:

```javascript
import { Extension } from 'resource:///org/gnome/shell/extensions/extension.js';

export default class MyExtension extends Extension {
    enable() {
        console.log('My GNOME extension enabled');
    }

    disable() {
        console.log('My GNOME extension disabled');
    }
}
```

The `enable()` method runs when GNOME activates the extension.

The `disable()` method runs when the extension is disabled or unloaded.

Modern GNOME Shell extensions commonly use this extension class structure. Older extensions may use different APIs.

# 🗁 Understanding GNOME Extension UUIDs

Every GNOME extension has a unique identifier called a UUID.

Examples:

```text
ubuntu-dock@example.com
user-theme@gnome-shell-extensions.gcampax.github.com
```

UUIDs are used when:

* Listing installed extensions.
* Enabling or disabling extensions.
* Inspecting extension settings.
* Removing extension directories.
* Troubleshooting extension compatibility.

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

List disabled extensions:

```bash
gnome-extensions list --disabled
```

# 🗁 GNOME Extensions and Ubuntu Dock

Ubuntu includes its own customized GNOME desktop experience.

The Ubuntu Dock is commonly provided by the Ubuntu Dock GNOME Shell extension.

Check whether its extension UUID is installed:

```bash
gnome-extensions list | grep -i dock
```

Inspect the extension status:

```bash
gnome-extensions info ubuntu-dock@ubuntu.com
```

Ubuntu Dock provides features such as:

* Application launching.
* Running application indicators.
* Application favorites.
* Dock positioning.
* Auto-hide behavior.
* Icon size customization.
* Multi-monitor behavior.

Its settings can be managed through GNOME Settings, compatible customization tools, and GSettings.

# 🗁 GNOME Extensions and GSettings

Many extensions provide configurable settings through GSettings schemas.

For example, inspect the Ubuntu Dock schema:

```bash
gsettings list-keys org.gnome.shell.extensions.dash-to-dock
```

Read its Dock position:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock dock-position
```

Change the Dock position:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
```

Not every extension provides a GSettings schema. Some use other configuration mechanisms.

# 🗁 Where GNOME Extensions are installed

GNOME extensions can be installed system-wide or for an individual user.

**User-installed extensions:**

```text
~/.local/share/gnome-shell/extensions/
```

**System-wide extensions:**

```text
/usr/share/gnome-shell/extensions/
```

List user-installed extensions:

```bash
ls -la ~/.local/share/gnome-shell/extensions/
```

List system-wide extensions:

```bash
ls -la /usr/share/gnome-shell/extensions/
```

The user directory is generally used for extensions installed by an individual account, while system-wide extensions may be provided by distribution packages.

# 🗁 GNOME Extensions and Extension Manager

<text></text>

Extension Manager is a graphical application for discovering, installing, updating, and managing GNOME Shell extensions.

Its main features include:

* Browsing available extensions.
* Installing extensions.
* Enabling and disabling extensions.
* Updating installed extensions.
* Managing extension preferences.
* Removing user-installed extensions.

It provides an alternative to managing extensions entirely through terminal commands.

# 🗁 GNOME Extensions website

<text></text>

The official GNOME Extensions website provides an online catalog of GNOME Shell extensions.

Website:

<https://extensions.gnome.org/>

Users can browse extensions, inspect descriptions, and install compatible extensions through the supported browser integration or Extension Manager.

Before installing an extension, inspect its compatibility with your GNOME Shell version and review its maintenance status.

# 🗁 GNOME Extensions versus GNOME Themes

GNOME Extensions and GNOME Themes serve different purposes.

| Feature | GNOME Extensions | GNOME Themes |
|---|---|---|
| Primary purpose | Add or modify desktop functionality | Change visual appearance |
| Main technologies | JavaScript, GNOME Shell APIs, CSS | GTK CSS, GNOME Shell CSS, assets |
| Can add features | Yes | No, generally |
| Can modify appearance | Yes | Yes |
| Can add desktop indicators | Yes | No |
| Can change application styling | Sometimes, indirectly | Yes, for compatible applications |

Examples:

* Dash to Dock: Extension.
* User Themes: Extension.
* Yaru GTK: Theme.
* Papirus: Icon theme.
* Bibata: Cursor theme.

An extension may provide visual customization, but it is not equivalent to a GTK or icon theme.

# 🗁 Advantages of GNOME Extensions

**Desktop customization**

Extensions provide additional control over the appearance and behavior of GNOME.

**Productivity improvements**

Window management, workspace controls, clipboard tools, and application launchers can improve workflow efficiency.

**Additional system information**

Extensions can display resource usage, network activity, weather information, and other indicators.

**Flexible desktop behavior**

Users can change features without modifying GNOME Shell source code directly.

**Modular functionality**

Extensions can generally be enabled, disabled, updated, or removed independently.

# 🗁 Limitations of GNOME Extensions

**Version compatibility**

Extensions may stop working after GNOME Shell updates.

**Performance overhead**

Extensions that frequently update information or perform expensive operations can consume additional CPU or memory.

**Stability problems**

A faulty extension can cause desktop behavior problems or interfere with GNOME Shell.

**Maintenance dependency**

Extensions maintained by individual developers may become outdated or abandoned.

**Security considerations**

Extensions execute code within the desktop environment and may have access to sensitive user-session functionality.

Install extensions from trusted sources and review their maintenance and permissions where available.

# 🗁 Checking your GNOME Shell version

Before installing extensions, identify your GNOME Shell version:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

You can also inspect the desktop session:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check the session type:

```bash
echo "$XDG_SESSION_TYPE"
```

These commands help identify the environment in which an extension will run.

# 🗁 Practical extension inspection commands

List installed extensions:

```bash
gnome-extensions list
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

Display extension information:

```bash
gnome-extensions info EXTENSION_UUID
```

Inspect an extension's files:

```bash
ls -la ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/
```

Inspect system-wide extension files:

```bash
ls -la /usr/share/gnome-shell/extensions/EXTENSION_UUID/
```

Replace `EXTENSION_UUID` with the actual identifier.

# 🗁 Knowledge check

1. What is a GNOME Extension?
2. Which programming language is commonly used to implement GNOME Shell extensions?
3. What is the purpose of `metadata.json`?
4. What is an extension UUID?
5. Where are user-installed extensions stored?
6. What is the difference between GNOME Extensions and GTK Themes?
7. Why is GNOME Shell version compatibility important?
8. Which command lists enabled extensions?

# 🗁 Practical exercises

1. Check your GNOME Shell version.
2. List all installed extensions.
3. Display only enabled extensions.
4. Find the UUID of Ubuntu Dock.
5. Inspect the Ubuntu Dock extension information.
6. Explore the user and system-wide extension directories.
7. Visit the official GNOME Extensions website and inspect several extensions compatible with your GNOME version.
8. Identify which installed extensions provide GSettings schemas.

# 🗁 Key takeaways

* GNOME Extensions add functionality and customization to the GNOME desktop.
* Extensions commonly use JavaScript and GNOME Shell APIs.
* Every extension has a unique UUID.
* User-installed and system-wide extensions use different directories.
* Extension Manager and the GNOME Extensions website provide graphical extension management.
* Compatibility, maintenance, and security should be considered before installing extensions.
