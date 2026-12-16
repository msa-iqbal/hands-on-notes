# VS Code Installation

Installing Visual Studio Code involves downloading the appropriate installer, configuring the application for the operating system, and preparing the development environment.

VS Code supports Windows, macOS, and Linux. Each platform provides installation options suited to its package management and system configuration.

This guide covers installation methods, command-line integration, initial setup, updates, and verification.

# 🗁 System Requirements

VS Code is designed to run on modern desktop operating systems.

| Component | Requirement |
|---|---|
| Operating System | Supported Windows, macOS, or Linux release |
| Processor | Compatible 64-bit processor |
| Memory | Sufficient RAM for the editor and development tools |
| Storage | Space for the editor, extensions, and project files |
| Internet | Required for downloading installers and online extensions |

Actual resource requirements depend on the operating system, extensions, project size, and development workload.

For current platform requirements, consult the official documentation:

* [VS Code Requirements](https://code.visualstudio.com/docs/supporting/requirements)

# 🗁 Download VS Code

The official download page provides installers and packages for supported operating systems.

Official website:

[https://code.visualstudio.com/](https://code.visualstudio.com/)

```mermaid
flowchart TD
    A["Open Visual Studio Code Website"] --> B["Select Download"]
    B --> C["Choose Operating System"]
    C --> D{"Available Platform"}
    D --> E["Windows"]
    D --> F["macOS"]
    D --> G["Linux"]
    E --> H["Select Installer or User Setup"]
    F --> I["Download macOS Package"]
    G --> J["Choose .deb, .rpm, or .tar.gz"]
    H --> K["Download VS Code"]
    I --> K
    J --> K
    K --> L["Run Installer or Extract Package"]
    L --> M["Launch Visual Studio Code"]
```

Available installation packages include:

| Platform | Common Package |
|---|---|
| Windows | User Installer, System Installer, ZIP archive |
| macOS | Universal or architecture-specific archive |
| Debian / Ubuntu | `.deb` package |
| Fedora / RHEL | `.rpm` package |
| Other Linux distributions | Distribution-specific packages or archive |

Always select a package compatible with your operating system and processor architecture.

# 🗁 Installing on Windows

VS Code provides User Installer and System Installer options for Windows.

**User Installer**

The User Installer installs VS Code for the current Windows user.

Typical installation location:

```text
%LOCALAPPDATA%\Programs\Microsoft VS Code
```

Advantages:

* Does not normally require administrator privileges.
* Installs independently for each user.
* Simplifies updates for individual users.

**System Installer**

The System Installer installs VS Code for all users of the machine.

Typical installation location:

```text
C:\Program Files\Microsoft VS Code
```

Advantages:

* Makes the application available to multiple users.
* Suitable for centrally managed systems.
* Can be deployed through organizational software management.

**Installation Steps**

1. Visit the official VS Code download page.
2. Download the Windows installer.
3. Run the downloaded installer.
4. Accept the license agreement.
5. Select the installation destination.
6. Configure additional installation options.
7. Complete the installation.
8. Launch Visual Studio Code.

```mermaid
flowchart TD
    A["Run VS Code Windows Installer"] --> B["Welcome to Setup"]
    B --> C["Accept License Agreement"]
    C --> D["Choose Installation Location"]
    D --> E["Select Start Menu Folder"]
    E --> F["Configure Additional Tasks"]
    F --> G["Add to PATH"]
    F --> H["Add 'Open with Code' Context Menu"]
    F --> I["Create Desktop Icon"]
    G --> J["Ready to Install"]
    H --> J
    I --> J
    J --> K["Install Visual Studio Code"]
    K --> L["Complete Setup"]
    L --> M["Launch Visual Studio Code"]
```

**Recommended Installation Options**

During installation, useful options may include:

* Add to PATH.
* Add Open with Code action to file context menu.
* Add Open with Code action to directory context menu.
* Register Code as an editor for supported file types.
* Create a desktop icon.

The available options can vary between installer versions.

**Verify Installation**

Open PowerShell or Command Prompt:

```powershell
code --version
```

To open the current directory:

```powershell
code .
```

If the command is not recognized, verify that the VS Code installation directory is available in the system PATH and restart the terminal.

# 🗁 Installing on macOS

VS Code can be installed on macOS using the official archive or package distribution.

**Installation Steps**

1. Visit the official VS Code download page.
2. Download the macOS package.
3. Open the downloaded archive.
4. Move Visual Studio Code into the Applications directory.
5. Launch Visual Studio Code.
6. Approve the application if macOS requests confirmation.

```mermaid
flowchart TD
    A["Download VS Code for macOS"] --> B["Choose Universal ZIP or Apple Silicon / Intel Build"]
    B --> C["Download ZIP Archive"]
    C --> D["Extract Archive"]
    D --> E["Locate Visual Studio Code.app"]
    E --> F["Move Application to Applications Folder"]
    F --> G["Open Applications"]
    G --> H["Launch Visual Studio Code"]
    H --> I["macOS Security Verification"]
    I --> J["VS Code Running on macOS"]
```

**Enable the `code` Command**

To launch VS Code from a terminal, open the Command Palette:

```text
Cmd + Shift + P
```

Search for:

```text
Shell Command: Install 'code' command in PATH
```

Execute the command.

Open a new terminal session and verify:

```bash
code --version
```

Open the current directory:

```bash
code .
```

# 🗁 Installing on Ubuntu and Debian

Ubuntu and Debian-based distributions support installation through `.deb` packages and configured APT repositories.

**Method: Download the DEB Package**

1. Visit the official download page.
2. Download the appropriate `.deb` package.
3. Open a terminal in the download directory.
4. Install the package.

```bash
sudo apt install ./code_*.deb
```

APT resolves package dependencies during installation.

**Method: Configure the Official Repository**

The official VS Code repository can be configured for package-manager-based installation and updates.

Install prerequisite tools:

```bash
sudo apt update

sudo apt install wget gpg apt-transport-https
```

Create a directory for repository keys:

```bash
sudo install -d -m 0755 /etc/apt/keyrings
```

Download and register the Microsoft signing key:

```bash
wget -qO- https://packages.microsoft.com/keys/microsoft.asc \
    | gpg --dearmor \
    | sudo tee /etc/apt/keyrings/packages.microsoft.gpg > /dev/null

sudo chmod 644 /etc/apt/keyrings/packages.microsoft.gpg
```

Add the repository:

```bash
echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" \
    | sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
```

Update package information:

```bash
sudo apt update
```

Install VS Code:

```bash
sudo apt install code
```

The repository configuration supports the architectures listed in its package metadata. Verify architecture availability against the official installation documentation.

**Verify Installation**

```bash
code --version
```

Launch VS Code:

```bash
code
```

Open the current directory:

```bash
code .
```

# 🗁 Installing on Fedora and RHEL-Based Distributions

Fedora and supported RHEL-based distributions can install VS Code through an RPM package or configured repository.

**Method: Install an RPM Package**

Download the appropriate RPM package from the official VS Code website.

Install it using DNF:

```bash
sudo dnf install ./code-*.rpm
```

**Method: Configure the RPM Repository**

Create the repository configuration:

```bash
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
```

```bash
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\nautorefresh=1\ntype=rpm-md\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'
```

Refresh repository metadata:

```bash
sudo dnf check-update
```

Install VS Code:

```bash
sudo dnf install code
```

**Verify Installation**

```bash
code --version
```

Launch the editor:

```bash
code .
```

# 🗁 Installing on Other Linux Distributions

Linux distributions that do not use Debian or RPM package management can use other supported distribution methods.

Common options include:

* Official archive packages.
* Distribution-specific package repositories.
* Snap packages.
* Other supported community package formats.

For example, on a system with Snap installed:

```bash
sudo snap install --classic code
```

Package availability and update behavior depend on the distribution and package manager.

Consult the official installation documentation before selecting a package:

[VS Code on Linux](https://code.visualstudio.com/docs/setup/linux)

# 🗁 Command-Line Interface

The `code` command provides terminal access to VS Code.

It is useful for opening files, directories, comparing content, and managing extensions.

**Open the Current Directory**

```bash
code .
```

**Open a Specific Directory**

```bash
code /path/to/project
```

**Open a File**

```bash
code app.js
```

**Open Multiple Files**

```bash
code app.js package.json README.md
```

**Open a New Window**

```bash
code -n .
```

**Reuse the Existing Window**

```bash
code -r .
```

**Open a File at a Specific Line**

```bash
code -g app.js:25
```

**Compare Two Files**

```bash
code --diff original.js updated.js
```

**List Installed Extensions**

```bash
code --list-extensions
```

**Install an Extension**

```bash
code --install-extension publisher.extension-name
```

**Uninstall an Extension**

```bash
code --uninstall-extension publisher.extension-name
```

# 🗁 Understanding Important CLI Options

| Option | Purpose |
|---|---|
| `.` | Open the current directory |
| `-n` | Open a new window |
| `-r` | Reuse an existing window |
| `-g` | Open a file at a specified location |
| `--diff` | Compare two files |
| `--wait` | Wait for opened files to be closed before returning |
| `--version` | Display version information |
| `--list-extensions` | List installed extensions |
| `--install-extension` | Install an extension |
| `--uninstall-extension` | Uninstall an extension |
| `--disable-extensions` | Start without extensions |
| `--help` | Display command-line help |

CLI options can vary with application versions and distributions. Use the built-in help output to inspect the options available in your installation.

```bash
code --help
```

# 🗁 Initial Setup

After installation, prepare the editor for development.

**Choose a Theme**

VS Code provides built-in themes and supports additional themes through extensions.

Open the Command Palette and search for:

```text
Preferences: Color Theme
```

**Configure Editor Settings**

Open Settings:

| Platform | Shortcut |
|---|---|
| Windows / Linux | `Ctrl + ,` |
| macOS | `Cmd + ,` |

Useful initial settings include:

```json
{
    "editor.fontSize": 14,
    "editor.tabSize": 2,
    "editor.wordWrap": "on",
    "editor.minimap.enabled": false,
    "editor.formatOnSave": true,
    "files.autoSave": "afterDelay"
}
```

These are example preferences, not universal requirements. Adjust them according to project conventions.

**Configure the Integrated Terminal**

Open the terminal:

```text
Ctrl + `
```

On macOS, use the corresponding Command-based shortcut.

Select an appropriate shell profile for the development environment.

**Install Essential Extensions**

Install only the extensions required by your technology stack.

Examples include:

* Language support extensions.
* Prettier for formatting.
* ESLint for JavaScript and TypeScript linting.
* Git-related tools.
* Docker tooling.
* Remote Development extensions.

Detailed extension selection and configuration are covered in `05-extensions.md`.

# 🗁 Updating VS Code

Keeping VS Code updated provides access to bug fixes, performance improvements, and new features.

**Windows and macOS**

VS Code normally provides update notifications and built-in update functionality, depending on the installation method and system policies.

**Ubuntu and Debian**

For repository-based installations:

```bash
sudo apt update
sudo apt upgrade code
```

**Fedora**

For repository-based installations:

```bash
sudo dnf upgrade code
```

**Snap**

```bash
sudo snap refresh code
```

The update mechanism for manually installed packages depends on how the original application was installed.

# 🗁 Verify the Installation

After installation, verify the application and command-line tools.

**Check Version**

```bash
code --version
```

**Check Installed Extensions**

```bash
code --list-extensions
```

**Open a Test Project**

```bash
mkdir vscode-test

cd vscode-test

code .
```

Create a JavaScript file named `index.js`:

```javascript
console.log("VS Code installation successful!");
```

Run it using Node.js:

```bash
node index.js
```

Expected output:

```text
VS Code installation successful!
```

This verifies that VS Code is installed and that the Node.js runtime is available independently.

# 🗁 Installation Architecture Overview

The installation process differs by operating system, but the general workflow is similar.

```mermaid
flowchart TD
    A["Choose Operating System"] --> B["Download Compatible Package"]
    B --> C["Install VS Code"]
    C --> D["Configure System Integration"]
    D --> E["Verify Application"]
    E --> F["Configure CLI"]
    F --> G["Open Development Workspace"]
    G --> H["Install Required Extensions"]
    H --> I["Begin Development"]
```

# 🗁 Common Installation Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| `code` command not found | PATH not configured | Configure PATH and restart the terminal |
| Installation permission denied | Insufficient privileges | Use the appropriate installer or administrator permissions |
| Linux dependency errors | Missing package dependencies | Refresh package metadata and resolve dependencies |
| Application fails to launch | Corrupted installation or incompatible environment | Review logs and reinstall the appropriate package |
| Extension installation fails | Network or marketplace connectivity | Check connectivity and retry |
| Updates fail | Package repository or permission issue | Verify repository configuration and update permissions |
| Wrong architecture package | Installer does not match CPU architecture | Download the compatible package |

For detailed diagnostics, consult:

[VS Code Troubleshooting](https://code.visualstudio.com/docs/supporting/troubleshoot)

# 🗁 Installation Best Practices

* Download VS Code from its official distribution channels.
* Select the correct installer for the operating system and architecture.
* Prefer package-manager installation on managed Linux systems when appropriate.
* Keep the `code` command available in the terminal.
* Avoid unnecessary system-wide installation when user-level installation is sufficient.
* Keep the application updated.
* Install extensions from trusted publishers.
* Verify the installation before configuring a development workspace.
* Use consistent installation procedures across team development machines.

# 🗁 Expected Learning Outcomes

After completing this topic, you should be able to:

* Identify the appropriate VS Code installer for each operating system.
* Install VS Code on Windows, macOS, and Linux.
* Configure the `code` command-line interface.
* Open files, folders, and workspaces from a terminal.
* Install and uninstall extensions through CLI commands.
* Configure initial editor preferences.
* Update VS Code through supported package-management methods.
* Verify installation and diagnose common installation problems.

A correctly installed VS Code environment provides the foundation for the remaining editor configuration and development workflow topics.
