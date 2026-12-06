# pnpm Installation

pnpm can be installed on Linux, macOS, and Windows using several installation methods.

The recommended approach depends on the operating system, Node.js installation method, team requirements, and whether pnpm should be managed independently or through the project's package manager configuration.

This document covers pnpm installation, version management, configuration, verification, and troubleshooting.

# 🗁 Prerequisites

Before installing pnpm, ensure that the required environment is available.

Check Node.js:

```bash
node --version
```

Check npm:

```bash
npm --version
```

Check Git:

```bash
git --version
```

Node.js is required to run pnpm. npm is useful for installing pnpm globally, although alternative installation methods are available.

# 🗁 Installation Methods

Common pnpm installation methods include:

| Method | Description |
|---|---|
| Corepack | Manages package manager versions |
| npm | Installs pnpm globally |
| Standalone installer | Installs pnpm without requiring npm |
| Package manager | Uses platform-specific package management tools |

Choose one installation method to avoid unnecessary conflicts between multiple pnpm installations.

# 🗁 Installing pnpm with Corepack

Corepack is a package manager version-management tool that can select and activate package managers such as pnpm.

Its availability depends on the installed Node.js distribution and version. Some Node.js installations do not include Corepack, and newer distributions may require a separate installation.

Check Corepack:

```bash
corepack --version
```

If Corepack is available, enable its package manager shims:

```bash
corepack enable
```

Prepare and activate a pnpm version:

```bash
corepack prepare pnpm@latest --activate
```

Check the installed version:

```bash
pnpm --version
```

If the `prepare` command is unavailable in your Corepack version, use its supported installation or activation commands.

# 🗁 Installing pnpm with npm

A straightforward installation method is npm.

Install pnpm globally:

```bash
npm install --global pnpm
```

Short form:

```bash
npm install -g pnpm
```

Verify the installation:

```bash
pnpm --version
```

Display the pnpm executable location:

```bash
which pnpm
```

On Windows:

```powershell
where.exe pnpm
```

Inspect the global npm installation prefix:

```bash
npm prefix -g
```

# 🗁 Installing pnpm on Ubuntu and Linux

On Ubuntu and other Linux distributions, pnpm can be installed using npm or the official standalone installation method.

**Method 1: Using npm**

```bash
npm install --global pnpm
```

Verify:

```bash
pnpm --version
```

**Method 2: Using the standalone installer**

The official pnpm installation documentation provides platform-specific installation instructions and installer scripts.

A commonly used Linux installation command is:

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

The installer may update shell configuration files to add pnpm to the `PATH`.

Restart the terminal or reload the relevant shell configuration:

```bash
source ~/.bashrc
```

For Zsh:

```bash
source ~/.zshrc
```

Verify:

```bash
pnpm --version
```

Review the installer source before executing remote scripts, especially on production systems.

# 🗁 Installing pnpm on macOS

pnpm can be installed through npm:

```bash
npm install --global pnpm
```

Alternatively, use Homebrew:

```bash
brew install pnpm
```

Verify:

```bash
pnpm --version
```

Check the executable location:

```bash
which pnpm
```

# 🗁 Installing pnpm on Windows

On Windows, pnpm can be installed using npm or Windows package-management tools.

**Method 1: Using npm**

Open PowerShell:

```powershell
npm install --global pnpm
```

Verify:

```powershell
pnpm --version
```

**Method 2: Using WinGet**

```powershell
winget install pnpm.pnpm
```

**Method 3: Using Scoop**

```powershell
scoop install pnpm
```

Check the executable location:

```powershell
where.exe pnpm
```

Restart the terminal if the executable is not immediately recognized.

# 🗁 Installing a Specific pnpm Version

Projects may require a particular pnpm version for compatibility and reproducibility.

Install a specific version globally with npm:

```bash
npm install --global pnpm@10
```

Install an exact version:

```bash
npm install --global pnpm@10.5.2
```

Using Corepack, activate a specific version:

```bash
corepack prepare pnpm@10.5.2 --activate
```

Verify:

```bash
pnpm --version
```

Use the version required by the project rather than automatically selecting the newest release.

# 🗁 Managing pnpm Through package.json

The `packageManager` field declares the package manager and version expected by a project.

Example:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "private": true,
  "packageManager": "pnpm@10.5.2"
}
```

This metadata can be used by compatible Corepack installations and other tooling to select the intended pnpm version.

For projects using pnpm, this helps communicate the expected package manager version to contributors and CI/CD environments.

# 🗁 Checking the pnpm Installation

Display the installed version:

```bash
pnpm --version
```

Display the pnpm executable location:

```bash
which pnpm
```

On Windows:

```powershell
where.exe pnpm
```

Display pnpm configuration:

```bash
pnpm config list
```

Display the global package directory:

```bash
pnpm root -g
```

Display the pnpm store location:

```bash
pnpm store path
```

# 🗁 Creating a Test Project

Create a project directory:

```bash
mkdir pnpm-demo
cd pnpm-demo
```

Initialize the project:

```bash
pnpm init
```

Install Express:

```bash
pnpm add express
```

Install Nodemon as a development dependency:

```bash
pnpm add -D nodemon
```

Inspect the project:

```bash
ls -la
```

Expected structure:

```text
pnpm-demo/
├── node_modules/
│   └── .pnpm/
├── package.json
└── pnpm-lock.yaml
```

The exact contents of `node_modules` depend on the installed packages.

# 🗁 Configuring the pnpm Store

pnpm stores reusable package content in a central location.

Display the current store path:

```bash
pnpm store path
```

Set a custom store directory:

```bash
pnpm config set store-dir ~/.local/share/pnpm/store
```

Read the configuration:

```bash
pnpm config get store-dir
```

The store should normally reside on a filesystem compatible with the linking strategy pnpm uses. Keeping it on the same filesystem as project dependencies can help avoid fallback copying when hard links are unavailable.

# 🗁 Configuring the pnpm Registry

The default npm-compatible registry is:

```text
https://registry.npmjs.org/
```

Display the configured registry:

```bash
pnpm config get registry
```

Set the registry:

```bash
pnpm config set registry https://registry.npmjs.org/
```

Check connectivity by requesting package metadata:

```bash
pnpm view express version
```

For private registries, configure authentication using the registry provider's recommended credential mechanism.

# 🗁 Updating pnpm

Update a globally installed pnpm using npm:

```bash
npm install --global pnpm@latest
```

Check the version:

```bash
pnpm --version
```

When using Corepack, activate the required version through Corepack rather than independently updating a conflicting global installation.

For project-specific version management, update the `packageManager` field intentionally and ensure that development and CI environments use the same version.

# 🗁 Removing pnpm

The removal method depends on how pnpm was installed.

**Installed through npm:**

```bash
npm uninstall --global pnpm
```

**Installed through Homebrew:**

```bash
brew uninstall pnpm
```

**Installed through WinGet:**

```powershell
winget uninstall pnpm.pnpm
```

**Installed through Scoop:**

```powershell
scoop uninstall pnpm
```

For standalone installations, follow the official uninstall instructions for the installer and remove any shell configuration entries that were added specifically for pnpm.

Check whether pnpm remains available:

```bash
pnpm --version
```

# 🗁 Understanding PATH Configuration

The `PATH` environment variable determines where the operating system searches for executable commands.

If pnpm is installed but the terminal cannot find it, its installation directory may not be included in `PATH`.

Display the current PATH on Linux:

```bash
echo "$PATH"
```

Check the executable:

```bash
command -v pnpm
```

On Windows:

```powershell
$env:Path -split ';'
```

Check:

```powershell
Get-Command pnpm
```

After modifying PATH, open a new terminal session or reload the relevant shell configuration.

# 🗁 Installation Workflow

```mermaid
flowchart TD
    A["Check Node.js Installation"] --> B["Choose Installation Method"]
    B --> C{"Selected Method"}
    C --> D["Corepack"]
    C --> E["npm"]
    C --> F["Standalone Installer"]
    C --> G["System Package Manager"]
    D --> H["Activate pnpm Version"]
    E --> I["Install pnpm Globally"]
    F --> J["Run Installer"]
    G --> K["Install pnpm Package"]
    H --> L["Verify Installation"]
    I --> L
    J --> L
    K --> L
    L --> M["Create Test Project"]
    M --> N["Install Dependencies"]
```

# 🗁 Common Installation Problems

**pnpm: command not found**

Check whether pnpm is installed:

```bash
npm list --global pnpm
```

Check PATH:

```bash
echo "$PATH"
```

On Linux, reload the shell configuration:

```bash
source ~/.bashrc
```

Open a new terminal if necessary.

**Permission denied during global installation**

Inspect the npm global prefix:

```bash
npm prefix -g
```

Use a user-owned Node.js installation or a properly configured package manager. Avoid routinely using `sudo npm install -g`.

**Corepack command not found**

Check:

```bash
corepack --version
```

If Corepack is not available, install it using a supported method for the installed Node.js distribution or install pnpm directly.

**Different pnpm versions on different machines**

Check:

```bash
pnpm --version
```

Inspect the project's `packageManager` field:

```bash
node -p "require('./package.json').packageManager"
```

Standardize the pnpm version across developer machines and CI/CD environments.

**pnpm installation conflicts**

Check which executable is being used:

```bash
which -a pnpm
```

On Windows:

```powershell
where.exe pnpm
```

Remove obsolete installations or correct PATH ordering so that the intended executable is selected.

**Registry connection problems**

Inspect registry configuration:

```bash
pnpm config get registry
```

Check package metadata access:

```bash
pnpm view express version
```

Verify network connectivity, proxy configuration, and registry authentication.

# 🗁 Best Practices

* Use one primary pnpm installation method per development environment.
* Select a pnpm version compatible with the installed Node.js release.
* Declare the intended version in `package.json` using `packageManager`.
* Keep pnpm versions consistent across team environments.
* Use Corepack where supported and appropriate for project version management.
* Avoid unnecessary global installations.
* Keep registry credentials outside source-controlled files.
* Verify the executable location when multiple installations exist.
* Use the official pnpm installation documentation for platform-specific updates.

# 🗁 Practice Exercises

1. Check your Node.js and npm versions.
2. Install pnpm using npm.
3. Verify the pnpm version and executable location.
4. Create a directory named `pnpm-practice`.
5. Initialize a project with `pnpm init`.
6. Install Express as a production dependency.
7. Install TypeScript as a development dependency.
8. Inspect `package.json` and `pnpm-lock.yaml`.
9. Display the pnpm store path.
10. Configure a custom store directory.
11. Check the configured package registry.
12. Set the project's `packageManager` field to the pnpm version you installed.

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Install through npm | `npm install -g pnpm` |
| Install through Homebrew | `brew install pnpm` |
| Install through WinGet | `winget install pnpm.pnpm` |
| Check version | `pnpm --version` |
| Find executable | `which pnpm` |
| Initialize project | `pnpm init` |
| Install dependencies | `pnpm install` |
| Display store path | `pnpm store path` |
| Display configuration | `pnpm config list` |
| Get registry | `pnpm config get registry` |
| Update global pnpm | `npm install -g pnpm@latest` |
| Remove global pnpm | `npm uninstall -g pnpm` |

# 🗁 Conclusion

Installing pnpm is straightforward across Linux, macOS, and Windows. The most important installation decision is how to manage its version consistently across development and deployment environments.

For team projects, declaring the expected pnpm version in `package.json` and using a consistent installation strategy helps maintain reliable dependency management.
