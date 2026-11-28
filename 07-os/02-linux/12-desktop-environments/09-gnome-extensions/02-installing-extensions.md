# Installing GNOME Extensions

GNOME Extensions allow you to customize and extend the functionality of the GNOME desktop environment. You can install extensions to add application docks, system monitors, clipboard managers, workspace controls, and additional desktop features.

GNOME supports several installation methods, including graphical applications, the official GNOME Extensions website, command-line tools, and manual installation.

This document explains these methods and how to verify that an extension has been installed correctly.

# 🗁 Checking GNOME Shell compatibility

Before installing an extension, identify your GNOME Shell version:

```bash
gnome-shell --version
```

Example output:

```text
GNOME Shell 46.0
```

Check your desktop session:

```bash
echo "$XDG_CURRENT_DESKTOP"
```

Check whether you are using Wayland or X11:

```bash
echo "$XDG_SESSION_TYPE"
```

An extension must support your GNOME Shell version and should be compatible with your desktop environment.

# 🗁 Method 1: Installing extensions using Extension Manager

<text></text>

Extension Manager is a graphical application that allows you to browse, install, update, enable, disable, and remove GNOME Shell extensions.

It is one of the easiest methods for managing extensions on Ubuntu.

# 🗁 Installing Extension Manager

On Ubuntu releases that provide the package, install it using APT:

```bash
sudo apt update
sudo apt install gnome-shell-extension-manager
```

Alternatively, install it through Flatpak if Flathub and Flatpak are configured:

```bash
flatpak install flathub com.mattjakeman.ExtensionManager
```

Launch the application:

```bash
gnome-extensions-app
```

If that command is unavailable, open Extension Manager from the application launcher.

For the Flatpak installation, launch it with:

```bash
flatpak run com.mattjakeman.ExtensionManager
```

# 🗁 Browsing and installing an extension

1. Open Extension Manager.
2. Select the Browse section.
3. Search for an extension by name.
4. Open its details.
5. Review its description and supported GNOME Shell versions.
6. Select Install.
7. Enable the extension if it is not activated automatically.

<text></text>

After installation, the extension should appear in the Installed section.

You can manage its activation and preferences from there.

# 🗁 Method 2: Installing extensions from the GNOME Extensions website

<text></text>

The official GNOME Extensions website provides an online catalog of extensions.

Website:

<https://extensions.gnome.org/>

You can use the website to discover extensions, inspect their compatibility, and install supported extensions.

# 🗁 Preparing browser integration

Browser integration allows a supported browser to communicate with GNOME Shell's extension installation service.

Depending on your Ubuntu release and browser, this may require:

* A compatible browser extension or integration component.
* The GNOME browser connector native messaging host.
* A compatible GNOME Shell integration service.

Follow the installation instructions provided by the official GNOME Extensions website for your browser and distribution.

Do not assume that installing a browser add-on alone is sufficient; the native messaging component may also be required.

# 🗁 Installing an extension

1. Open <https://extensions.gnome.org/>.
2. Search for the extension you want.
3. Open its details page.
4. Check its supported GNOME Shell versions.
5. Use the installation switch or installation control when browser integration is available.
6. Confirm the installation if prompted.
7. Open Extension Manager or the GNOME Extensions application to verify its status.

The extension should become available in your installed extensions list.

# 🗁 Method 3: Installing extensions using the terminal

GNOME provides the `gnome-extensions` command-line utility for managing extensions.

Check whether the command is available:

```bash
gnome-extensions --help
```

Display the available commands:

```bash
gnome-extensions
```

# 🗁 Installing an extension from a ZIP archive

If you have downloaded a compatible GNOME extension ZIP archive, install it using:

```bash
gnome-extensions install extension.zip
```

For example:

```bash
gnome-extensions install ~/Downloads/my-extension.zip
```

The command installs the extension for the current user.

If an extension with the same UUID already exists, you may need to use the force option:

```bash
gnome-extensions install --force ~/Downloads/my-extension.zip
```

Use `--force` only when you intentionally want to replace the existing installation.

# 🗁 Finding the installed extension UUID

List installed extensions:

```bash
gnome-extensions list
```

Example output:

```text
my-extension@example.com
another-extension@example.com
```

The UUID is used to identify the extension when enabling or inspecting it.

# 🗁 Enabling the installed extension

After installation, enable it using:

```bash
gnome-extensions enable my-extension@example.com
```

Replace the example UUID with the actual extension UUID.

Verify its information:

```bash
gnome-extensions info my-extension@example.com
```

List enabled extensions:

```bash
gnome-extensions list --enabled
```

# 🗁 Method 4: Manual installation from extracted extension files

You can also install an extension manually by placing its files in the user extension directory.

The default user extension directory is:

```text
~/.local/share/gnome-shell/extensions/
```

Each extension must have its own directory named after its UUID.

Example:

```text
~/.local/share/gnome-shell/extensions/
└── my-extension@example.com/
    ├── metadata.json
    ├── extension.js
    ├── prefs.js
    └── stylesheet.css
```

# 🗁 Creating the extension directory

Create the directory using the extension UUID:

```bash
mkdir -p ~/.local/share/gnome-shell/extensions/my-extension@example.com
```

Copy the extracted extension files:

```bash
cp -r ~/Downloads/my-extension/* \
~/.local/share/gnome-shell/extensions/my-extension@example.com/
```

Inspect the directory:

```bash
ls -la ~/.local/share/gnome-shell/extensions/my-extension@example.com/
```

Check that `metadata.json` exists:

```bash
cat ~/.local/share/gnome-shell/extensions/my-extension@example.com/metadata.json
```

The UUID inside `metadata.json` must match the directory name.

# 🗁 Enabling a manually installed extension

After placing the extension files in the correct directory, enable it:

```bash
gnome-extensions enable my-extension@example.com
```

If GNOME does not recognize the extension immediately, log out and log back in to refresh the desktop session.

# 🗁 Method 5: Installing extensions from source repositories

Some extension developers publish their projects through Git repositories.

For example, you may find an extension's source code on GitHub.

Clone a repository:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

Inspect its contents:

```bash
cd REPOSITORY
ls -la
```

Read its installation instructions:

```bash
less README.md
```

Check whether the repository contains an install script or build instructions.

Some extensions provide a build process that generates a distributable ZIP archive. Others can be installed directly from their source directory.

Do not assume that every Git repository can be installed by simply copying its contents. Follow the developer's documented installation procedure.

# 🗁 Installing extensions system-wide

GNOME extensions can also be installed system-wide.

The standard system extension directory is:

```text
/usr/share/gnome-shell/extensions/
```

System-wide extensions are commonly installed through distribution packages.

For example, Ubuntu provides packages for several GNOME Shell extensions.

Search available packages:

```bash
apt search gnome-shell-extension
```

Inspect a package before installation:

```bash
apt show PACKAGE_NAME
```

Install a selected package:

```bash
sudo apt install PACKAGE_NAME
```

System-wide installation makes an extension available to multiple user accounts, although each user may still need to enable it.

Prefer distribution packages when available because package management can handle installation, updates, and removal.

# 🗁 Verifying installed extensions

After installing an extension, verify that GNOME recognizes it.

List all installed extensions:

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

Inspect an individual extension:

```bash
gnome-extensions info EXTENSION_UUID
```

Replace `EXTENSION_UUID` with the actual extension identifier.

You can also inspect the user extension directory:

```bash
ls -la ~/.local/share/gnome-shell/extensions/
```

And the system extension directory:

```bash
ls -la /usr/share/gnome-shell/extensions/
```

# 🗁 Installing a popular GNOME extension

As an example, consider installing a GNOME extension that adds additional desktop customization features.

The general workflow is:

1. Identify your GNOME Shell version.
2. Find a compatible extension.
3. Choose a trusted installation source.
4. Install the extension.
5. Verify its UUID.
6. Enable it.
7. Inspect its settings.
8. Test the desktop functionality.

For example, after installing an extension:

```bash
gnome-extensions list
```

Enable it:

```bash
gnome-extensions enable EXTENSION_UUID
```

Inspect it:

```bash
gnome-extensions info EXTENSION_UUID
```

Open its preferences if supported:

```bash
gnome-extensions prefs EXTENSION_UUID
```

Not every extension provides a preferences interface.

# 🗁 Refreshing GNOME Shell after installation

Most extensions installed through supported GNOME interfaces can be activated without restarting the entire desktop session.

If an extension does not appear or its changes are not visible, consider refreshing the session.

**On X11:**

Press:

```text
Alt + F2
```

Enter:

```text
r
```

Press Enter.

This restarts GNOME Shell in an X11 session.

**On Wayland:**

Log out and log back in.

Restarting GNOME Shell using the X11 `Alt + F2`, `r` method is not supported in the normal Wayland session.

# 🗁 Common installation problems

**Extension is incompatible with GNOME Shell**

Possible causes:

* The extension does not support your GNOME version.
* The developer has not updated its compatibility metadata.
* The extension uses APIs that changed between GNOME releases.

Check the version:

```bash
gnome-shell --version
```

Inspect extension metadata:

```bash
cat ~/.local/share/gnome-shell/extensions/EXTENSION_UUID/metadata.json
```

Check the supported versions in the `shell-version` field.

**Extension is installed but not enabled**

Inspect its status:

```bash
gnome-extensions info EXTENSION_UUID
```

Enable it:

```bash
gnome-extensions enable EXTENSION_UUID
```

**Extension does not appear in the installed list**

Check the installation directory:

```bash
ls -la ~/.local/share/gnome-shell/extensions/
```

Verify that the directory name matches the UUID in `metadata.json`.

**ZIP archive installation fails**

Check the archive:

```bash
unzip -l ~/Downloads/extension.zip
```

A valid extension archive should contain the extension files in the expected structure, including `metadata.json`.

**Browser installation does not work**

Check that:

* The browser integration extension is installed.
* The native messaging connector is installed.
* The browser and connector are compatible.
* The browser has been restarted after integration setup.

Alternatively, use Extension Manager or install a compatible ZIP archive through the terminal.

# 🗁 Best practices for installing GNOME Extensions

* Prefer trusted sources and maintained projects.
* Check compatibility before installation.
* Read extension descriptions and documentation.
* Install only extensions that provide functionality you actually need.
* Avoid installing several extensions that modify the same GNOME Shell component.
* Keep extensions updated.
* Test new extensions individually to identify conflicts.
* Maintain a record of installed extension UUIDs.
* Prefer distribution packages for extensions maintained by Ubuntu.
* Back up your GNOME configuration before making substantial desktop changes.

# 🗁 Knowledge check

1. What is Extension Manager used for?
2. Where can you find the official GNOME Extensions catalog?
3. Which command installs a ZIP archive?
4. Where are user-installed extensions stored?
5. How do you enable an installed extension?
6. What information does `metadata.json` contain?
7. Why should you check GNOME Shell compatibility before installation?
8. How do you refresh GNOME Shell in an X11 session?
9. Why does the X11 restart shortcut not work in a normal Wayland session?

# 🗁 Practical exercises

1. Check your GNOME Shell version.
2. Install Extension Manager.
3. Browse the GNOME Extensions catalog.
4. Install one compatible extension.
5. List all installed extensions.
6. Identify the UUID of the newly installed extension.
7. Inspect its information using `gnome-extensions info`.
8. Install a compatible extension ZIP archive using the terminal.
9. Inspect the contents of a manually installed extension.
10. Open an extension's preferences if available.

# 🗁 Key takeaways

* GNOME extensions can be installed through Extension Manager, the official website, the terminal, or manually.
* The `gnome-extensions` command provides installation and management capabilities.
* User-installed extensions are normally stored in `~/.local/share/gnome-shell/extensions/`.
* Extension UUIDs identify individual extensions.
* Compatibility with the installed GNOME Shell version is essential.
* X11 and Wayland have different GNOME Shell restart procedures.
* Trusted sources and maintained extensions help keep the desktop stable and manageable.
