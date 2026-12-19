# NPM Installation

NPM is the standard package manager for Node.js and is normally installed automatically when Node.js is installed.

To use NPM effectively, you need a working Node.js environment, a compatible NPM version, and a properly configured system PATH.

This document covers NPM installation on Linux, Windows, and macOS, including version management, verification, configuration, and troubleshooting.

# 🗁 Prerequisites

Before installing NPM, understand the following requirements:

| Requirement | Description |
|---|---|
| Operating system | Linux, Windows, or macOS |
| Node.js | JavaScript runtime environment |
| NPM | Package manager distributed with Node.js |
| Terminal | Command-line interface |
| Internet connection | Required for downloading packages |
| PATH configuration | Allows commands to run from the terminal |

NPM is bundled with Node.js, so installing Node.js is generally sufficient.

# 🗁 Check Existing Installation

Before installing Node.js, check whether it is already available.

Check Node.js:

```bash
node --version
```

Check NPM:

```bash
npm --version
```

Check executable locations on Linux and macOS:

```bash
command -v node
command -v npm
```

On Windows Command Prompt:

```cmd
where node
where npm
```

If both Node.js and NPM are installed and working, a new installation is unnecessary.

# 🗁 Install NPM on Ubuntu and Debian

There are several ways to install Node.js and NPM on Linux.

The recommended method for developers who need multiple Node.js versions is a version manager such as NVM.

# 🗁 Method 1: Install Using NVM

NVM (Node Version Manager) allows developers to install and switch between multiple Node.js versions without requiring a system-wide installation.

Official project:

<https://github.com/nvm-sh/nvm>

Install the prerequisites on Ubuntu:

```bash
sudo apt update
sudo apt install -y curl
```

Download and execute the official NVM installation script using the instructions from its repository.

The following command uses the current upstream installer URL; review the script before executing it:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
```

Load NVM into the current shell:

```bash
source ~/.bashrc
```

If you use Zsh:

```bash
source ~/.zshrc
```

Verify NVM:

```bash
command -v nvm
```

List available Node.js releases:

```bash
nvm ls-remote
```

Install the latest LTS release:

```bash
nvm install --lts
```

Use the installed LTS version:

```bash
nvm use --lts
```

Set it as the default:

```bash
nvm alias default 'lts/*'
```

Verify Node.js and NPM:

```bash
node --version
npm --version
```

NVM installs Node.js and its bundled NPM version.

# 🗁 Method 2: Install Using Ubuntu APT

Ubuntu provides Node.js and NPM packages through its configured repositories.

Update package information:

```bash
sudo apt update
```

Install Node.js and NPM:

```bash
sudo apt install -y nodejs npm
```

Verify the installation:

```bash
node --version
npm --version
```

Check package information:

```bash
apt show nodejs
apt show npm
```

The versions available through Ubuntu repositories depend on the Ubuntu release and configured repositories. They may be older than current upstream releases.

This method is suitable when the distribution-maintained versions meet your project requirements.

# 🗁 Method 3: Install Using NodeSource

NodeSource provides Node.js packages for supported Linux distributions.

Installation instructions and supported releases:

<https://github.com/nodesource/distributions>

Follow the current instructions for your Ubuntu version and the desired Node.js release.

For example, the repository's Node.js 22 setup workflow uses:

```bash
sudo apt update
sudo apt install -y curl

curl -fsSL https://deb.nodesource.com/setup_22.x -o nodesource_setup.sh

sudo -E bash nodesource_setup.sh

sudo apt install -y nodejs
```

Verify:

```bash
node --version
npm --version
```

The NodeSource setup script configures the package repository. Review the official instructions before running it, and select a supported Node.js release appropriate for your application.

# 🗁 Install NPM on Fedora

Fedora provides Node.js and NPM packages through its package manager.

Update package metadata:

```bash
sudo dnf check-update
```

Install Node.js and NPM:

```bash
sudo dnf install nodejs npm
```

Verify:

```bash
node --version
npm --version
```

For projects requiring multiple Node.js versions, consider using a version manager instead.

# 🗁 Install NPM on Arch Linux

Update the package database and installed packages:

```bash
sudo pacman -Syu
```

Install Node.js and NPM:

```bash
sudo pacman -S nodejs npm
```

Verify:

```bash
node --version
npm --version
```

# 🗁 Install NPM on Windows

On Windows, the simplest approach is to install Node.js using the official installer.

Official website:

<https://nodejs.org/>

Installation procedure:

1. Open the official Node.js website.
2. Select an appropriate supported LTS release.
3. Download the Windows installer.
4. Run the installer.
5. Follow the installation wizard.
6. Keep the NPM package manager component enabled.
7. Ensure the installer configures the PATH environment variable.
8. Complete the installation.
9. Open a new terminal.

Verify the installation:

```powershell
node --version
npm --version
```

Check executable paths:

```powershell
where.exe node
where.exe npm
```

# 🗁 Install NPM on macOS

macOS supports several installation methods.

**Using the official Node.js installer**

1. Visit <https://nodejs.org/>.
2. Download the appropriate macOS LTS installer.
3. Open the downloaded package.
4. Follow the installation instructions.
5. Open a new terminal.

Verify:

```bash
node --version
npm --version
```

**Using Homebrew**

If Homebrew is installed:

```bash
brew update
brew install node
```

Verify:

```bash
node --version
npm --version
```

Upgrade the installed Node.js package:

```bash
brew upgrade node
```

Homebrew manages Node.js and its bundled NPM installation.

# 🗁 Install NPM Using a Node.js Version Manager

Version managers are useful when different projects require different Node.js versions.

Common tools include:

| Tool | Platform | Description |
|---|---|---|
| NVM | Linux, macOS, WSL | Manage Node.js versions per user |
| nvm-windows | Windows | Windows implementation of NVM-style version management |
| fnm | Cross-platform | Fast Node.js version manager |
| Volta | Cross-platform | Manage Node.js tools and project versions |
| asdf | Cross-platform | Manage multiple programming-language runtimes |

Official resources:

* NVM: <https://github.com/nvm-sh/nvm>
* nvm-windows: <https://github.com/coreybutler/nvm-windows>
* fnm: <https://github.com/Schniz/fnm>
* Volta: <https://volta.sh/>
* asdf: <https://asdf-vm.com/>

Avoid installing multiple independent Node.js distributions without understanding how their PATH entries and global package directories interact.

# 🗁 Install Multiple Node.js Versions with NVM

List installed versions:

```bash
nvm ls
```

Install a specific Node.js major version:

```bash
nvm install 22
```

Install another version:

```bash
nvm install 20
```

Switch to Node.js 20:

```bash
nvm use 20
```

Switch to Node.js 22:

```bash
nvm use 22
```

Set Node.js 22 as the default:

```bash
nvm alias default 22
```

Display the active version:

```bash
node --version
```

Each NVM-managed Node.js version has its own associated NPM installation and global package directory.

# 🗁 Verify NPM Installation

After installation, verify the main commands.

**Check Node.js version:**

```bash
node --version
```

**Check NPM version:**

```bash
npm --version
```

**Check Node.js executable path:**

```bash
command -v node
```

**Check NPM executable path:**

```bash
command -v npm
```

**Check NPM installation prefix:**

```bash
npm prefix -g
```

**Check global package directory:**

```bash
npm root -g
```

**Check registry configuration:**

```bash
npm config get registry
```

Expected default registry:

```text
https://registry.npmjs.org/
```

# 🗁 Test NPM with a New Project

Create a project:

```bash
mkdir npm-installation-test
cd npm-installation-test
```

Initialize NPM:

```bash
npm init -y
```

Install Express:

```bash
npm install express
```

Create an application file:

```bash
cat > index.js <<'EOF'
const express = require('express');

const app = express();
const port = 3000;

app.get('/', (req, res) => {
    res.send('NPM installation successful!');
});

app.listen(port, () => {
    console.log(`Server running at http://localhost:${port}`);
});
EOF
```

Run the application:

```bash
node index.js
```

Open the following URL in a browser:

```text
http://localhost:3000
```

Expected response:

```text
NPM installation successful!
```

Stop the server:

```text
Ctrl + C
```

This verifies that Node.js can execute JavaScript and NPM can install and manage packages.

# 🗁 Configure NPM PATH on Linux

When NPM is installed through NVM, its commands are normally configured through the shell initialization file.

Check the active command paths:

```bash
command -v node
command -v npm
```

Inspect the shell:

```bash
echo "$SHELL"
```

For Bash, NVM initialization is generally placed in `~/.bashrc`.

For Zsh, it is generally placed in `~/.zshrc`.

Reload the appropriate file:

```bash
source ~/.bashrc
```

or:

```bash
source ~/.zshrc
```

Open a new terminal if necessary.

# 🗁 Configure NPM PATH on Windows

If Windows cannot find `node` or `npm`, inspect the PATH environment variable.

Open PowerShell:

```powershell
$env:Path -split ';'
```

Check whether the Node.js installation directory is present.

A typical installation directory is:

```text
C:\Program Files\nodejs\
```

If the directory is missing:

1. Open Windows Environment Variables.
2. Edit the system or user `Path`.
3. Add the actual Node.js installation directory.
4. Save the changes.
5. Open a new terminal.

Verify:

```powershell
node --version
npm --version
```

Do not add directories blindly. Confirm the actual installation location first.

# 🗁 Update NPM

Check the installed version:

```bash
npm --version
```

Display the latest version available from the configured registry:

```bash
npm view npm version
```

Update NPM within the current Node.js installation:

```bash
npm install --global npm@latest
```

Verify:

```bash
npm --version
```

When using NVM, the update applies to the active Node.js installation. Different Node.js versions may have different NPM versions.

For some Node.js releases, NPM compatibility may constrain which NPM versions can be installed. Consult the official NPM and Node.js release information when selecting a version.

# 🗁 Uninstall NPM and Node.js

The removal procedure depends on the installation method.

**Ubuntu APT installation:**

```bash
sudo apt remove nodejs npm
```

Remove unused dependencies:

```bash
sudo apt autoremove
```

**NVM installation:**

List installed versions:

```bash
nvm ls
```

Uninstall a specific Node.js version:

```bash
nvm uninstall 20
```

**Windows installation:**

1. Open Windows Settings.
2. Navigate to Installed Apps.
3. Find Node.js.
4. Select Uninstall.
5. Follow the removal instructions.

**macOS Homebrew installation:**

```bash
brew uninstall node
```

Before uninstalling, consider whether other applications or projects depend on the existing Node.js installation.

# 🗁 Common Installation Problems

**Problem: `node: command not found`**

Possible causes:

* Node.js is not installed.
* The executable directory is missing from PATH.
* The shell configuration has not been loaded.

Check:

```bash
command -v node
echo "$PATH"
```

**Problem: `npm: command not found`**

Check:

```bash
command -v npm
```

If Node.js was installed through a version manager, activate the intended version and reload the shell configuration.

**Problem: Permission denied during global installation**

Inspect the global prefix:

```bash
npm prefix -g
```

For user-managed installations, prefer a version manager such as NVM instead of repeatedly using `sudo npm install -g`.

**Problem: Different Node.js versions appear in different terminals**

Inspect the executable location:

```bash
command -v node
command -v npm
```

For NVM:

```bash
nvm current
nvm ls
```

Check shell initialization and PATH ordering.

**Problem: NPM cannot connect to the registry**

Check the configured registry:

```bash
npm config get registry
```

Test registry access:

```bash
npm ping
```

Check DNS, proxy, firewall, and network connectivity if the registry cannot be reached.

**Problem: NPM cache errors**

Verify the cache:

```bash
npm cache verify
```

If an installation still fails, inspect the complete error output before taking further action.

# 🗁 Installation Workflow

```mermaid
flowchart TD
    A["Start"] --> B["Check Existing Node.js"]
    B --> C{"Node.js Installed?"}
    C -->|Yes| D["Check NPM Version"]
    C -->|No| E["Choose Installation Method"]
    E --> F["Install Node.js"]
    F --> G["Configure PATH"]
    G --> D
    D --> H["Verify Node.js and NPM"]
    H --> I{"Commands Work?"}
    I -->|No| J["Troubleshoot Installation"]
    J --> G
    I -->|Yes| K["Create Test Project"]
    K --> L["Install a Package"]
    L --> M["Run Application"]
    M --> N["Installation Complete"]
```

# 🗁 Best Practices

* Prefer an actively supported Node.js LTS release for production applications.
* Use NVM or another version manager when maintaining multiple projects with different runtime requirements.
* Avoid mixing package-manager installations without understanding their PATH and package locations.
* Verify Node.js and NPM versions after installation.
* Keep Node.js and NPM versions compatible with project requirements.
* Avoid unnecessary global package installations.
* Prefer user-managed version managers over routine use of `sudo npm install -g`.
* Review installation scripts before executing them.
* Keep the project lockfile under version control.
* Use `npm ci` in suitable automated build environments.

# 🗁 Practical Exercises

1. Check whether Node.js and NPM are installed on your system.
2. Identify the executable paths of Node.js and NPM.
3. Install Node.js using NVM on Ubuntu.
4. Install the latest LTS version using NVM.
5. Install two different Node.js major versions.
6. Switch between the installed versions.
7. Set a default Node.js version.
8. Install Node.js using the official installer on Windows.
9. Install Node.js using Homebrew on macOS.
10. Verify the configured NPM registry.
11. Create a test project using `npm init -y`.
12. Install Express and verify the installation.
13. Update NPM and verify its version.
14. Identify the global NPM package directory.
15. Troubleshoot a simulated PATH configuration problem.

# 🗁 Summary

Node.js installation normally includes NPM, making the runtime and package manager available together.

| Topic | Key Command or Method |
|---|---|
| Check Node.js | `node --version` |
| Check NPM | `npm --version` |
| Ubuntu APT | `sudo apt install nodejs npm` |
| Ubuntu NVM | `nvm install --lts` |
| Fedora | `sudo dnf install nodejs npm` |
| Arch Linux | `sudo pacman -S nodejs npm` |
| Windows | Official Node.js installer |
| macOS | Official installer or `brew install node` |
| Check executable path | `command -v node` |
| Check registry | `npm config get registry` |
| Update NPM | `npm install -g npm@latest` |

A correctly configured Node.js and NPM environment provides the foundation for installing packages, managing project dependencies, and developing JavaScript applications.
