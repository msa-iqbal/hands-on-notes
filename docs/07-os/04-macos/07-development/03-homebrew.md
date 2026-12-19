# Homebrew on macOS

Homebrew is a popular package manager for macOS. It simplifies the installation, configuration, updating, and removal of command-line tools, development libraries, and applications.

Homebrew is particularly useful for developers who need to manage software dependencies and maintain a consistent development environment.

Common use cases include:

* Installing programming languages.
* Installing development tools.
* Managing command-line utilities.
* Installing databases.
* Managing software libraries.
* Installing macOS applications.
* Updating and removing packages.
* Automating development environment setup.

Official website: <https://brew.sh/>

Official documentation: <https://docs.brew.sh/>

# 🗁 What Is a Package Manager?

A package manager automates software installation and maintenance.

It manages tasks such as:

* Downloading software packages.
* Resolving dependencies.
* Installing executable files.
* Managing package versions.
* Updating installed software.
* Removing packages.
* Maintaining package metadata.

Without a package manager, developers may need to download, configure, and install software manually.

Homebrew provides a centralized way to manage many development tools on macOS.

# 🗁 Homebrew Architecture

Homebrew uses several important components.

| Component | Purpose |
|---|---|
| Formula | Defines how a command-line package is installed |
| Cask | Defines how an application or binary distribution is installed |
| Tap | Additional repository of formulas and casks |
| Cellar | Stores installed formula versions |
| Prefix | Main Homebrew installation directory |
| Bottle | Precompiled binary package |
| Bundle | Describes a collection of dependencies |

A simplified architecture:

```text
Homebrew
   |
   +-- Formulae
   |      |
   |      +-- Git
   |      +-- Node.js
   |      +-- Python
   |      +-- PostgreSQL
   |
   +-- Casks
   |      |
   |      +-- Visual Studio Code
   |      +-- Firefox
   |      +-- Docker Desktop
   |
   +-- Taps
   |      |
   |      +-- Third-party repositories
   |
   +-- Cellar
          |
          +-- Installed packages
```

# 🗁 Installing Homebrew

Homebrew provides an installation script through its official website.

Install using the official installation command:

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

The installer:

1. Checks the macOS environment.
2. Determines the installation prefix.
3. Installs required files.
4. Downloads Homebrew components.
5. Displays any additional configuration instructions.

Review installation scripts and their source before executing them.

# 🗁 Homebrew Installation Paths

Homebrew uses different default installation prefixes depending on the processor architecture.

| Architecture | Default Prefix |
|---|---|
| Apple Silicon | `/opt/homebrew` |
| Intel | `/usr/local` |

Apple Silicon example:

```text
/opt/homebrew/
|
+-- bin/
+-- sbin/
+-- Cellar/
+-- Caskroom/
+-- Library/
+-- Homebrew/
```

Intel example:

```text
/usr/local/
|
+-- bin/
+-- sbin/
+-- Cellar/
+-- Caskroom/
+-- Library/
+-- Homebrew/
```

The prefix is important because it determines where Homebrew stores packages and exposes installed commands.

# 🗁 Verifying Installation

Check the Homebrew version:

```zsh
brew --version
```

Display the Homebrew installation prefix:

```zsh
brew --prefix
```

Display the Homebrew repository location:

```zsh
brew --repository
```

Check the Homebrew executable location:

```zsh
which brew
```

Display the Homebrew configuration:

```zsh
brew config
```

Run the diagnostic command:

```zsh
brew doctor
```

`brew doctor` checks the environment for common configuration problems.

# 🗁 Understanding Formulae

A formula is a Ruby-based package definition used by Homebrew.

It describes how a software package is downloaded, built or installed, and configured.

Formulae are commonly used for:

* Command-line applications.
* Development tools.
* Programming languages.
* Libraries.
* Database servers.
* System utilities.

Examples:

```zsh
brew install git
brew install node
brew install python
brew install wget
```

Homebrew resolves and installs required dependencies automatically.

# 🗁 Understanding Casks

Casks manage applications and other binary distributions.

They are commonly used to install graphical macOS applications.

Examples:

```zsh
brew install --cask visual-studio-code
brew install --cask firefox
brew install --cask docker
```

Casks can also install fonts, plugins, and other supported distributions.

A formula and a cask serve different installation purposes:

| Formula | Cask |
|---|---|
| Commonly installs command-line software | Commonly installs applications |
| Managed through the Cellar | Managed through the Caskroom and installation locations |
| Often provides executable links | Often installs application bundles |
| Example: `git` | Example: `visual-studio-code` |

# 🗁 Searching for Packages

Search available formulae:

```zsh
brew search git
```

Search for a graphical application:

```zsh
brew search --cask firefox
```

Search across Homebrew package names:

```zsh
brew search python
```

Search results can include both formulae and casks.

# 🗁 Installing Packages

Install a formula:

```zsh
brew install git
```

Install multiple formulae:

```zsh
brew install git wget curl
```

Install a cask:

```zsh
brew install --cask visual-studio-code
```

Install a specific package version when that version is available through an appropriate formula:

```zsh
brew install postgresql@16
```

The exact available versions depend on the current Homebrew repositories.

# 🗁 Listing Installed Packages

List installed formulae:

```zsh
brew list
```

List installed casks:

```zsh
brew list --cask
```

Display installed formulae with versions:

```zsh
brew list --versions
```

Inspect a specific package:

```zsh
brew info git
```

Inspect a cask:

```zsh
brew info --cask visual-studio-code
```

# 🗁 Updating Homebrew

Homebrew uses repository metadata to discover available package updates.

Update Homebrew and its package definitions:

```zsh
brew update
```

Display outdated formulae and casks:

```zsh
brew outdated
```

Update a specific formula:

```zsh
brew upgrade git
```

Update all outdated formulae and casks:

```zsh
brew upgrade
```

Updating package definitions and upgrading installed packages are separate operations.

# 🗁 Uninstalling Packages

Remove a formula:

```zsh
brew uninstall git
```

Remove a cask:

```zsh
brew uninstall --cask visual-studio-code
```

Uninstall a package while retaining its dependencies:

```zsh
brew uninstall --ignore-dependencies package-name
```

This option should be used carefully because other packages may depend on the software being removed.

# 🗁 Cleaning Homebrew

Homebrew may retain downloaded files and older package versions.

Clean cached files:

```zsh
brew cleanup
```

Preview cleanup operations:

```zsh
brew cleanup --dry-run
```

Display the Homebrew cache directory:

```zsh
brew --cache
```

Inspect cache contents:

```zsh
ls -lah "$(brew --cache)"
```

Cleanup helps recover storage space.

# 🗁 Managing Dependencies

Homebrew automatically resolves dependencies required by installed formulae.

Inspect a package's dependencies:

```zsh
brew deps git
```

Display dependencies recursively:

```zsh
brew deps --tree git
```

Display packages that depend on a formula:

```zsh
brew uses openssl@3
```

Display installed packages that depend on a formula:

```zsh
brew uses --installed openssl@3
```

Dependency information is useful when troubleshooting installations and package conflicts.

# 🗁 Homebrew Services

Homebrew includes a service-management command for supported formulae.

It can manage background services such as:

* PostgreSQL
* MySQL
* Redis
* Other service-enabled packages

List Homebrew-managed services:

```zsh
brew services list
```

Start a service:

```zsh
brew services start postgresql@16
```

Stop a service:

```zsh
brew services stop postgresql@16
```

Restart a service:

```zsh
brew services restart postgresql@16
```

Start a service without registering it to launch automatically at login:

```zsh
brew services run postgresql@16
```

The exact behavior and available services depend on the formula and Homebrew version.

# 🗁 Homebrew Taps

A tap is an additional Homebrew repository that provides formulae or casks.

Official and third-party repositories can extend the available package collection.

Add a tap:

```zsh
brew tap user/repository
```

List configured taps:

```zsh
brew tap
```

Remove a tap:

```zsh
brew untap user/repository
```

Install a formula from a tap:

```zsh
brew install user/repository/package
```

Only add repositories from sources you trust because package definitions can execute installation and build commands.

# 🗁 Installing Software from Source

Homebrew normally prefers precompiled bottles when compatible packages are available.

A bottle is a precompiled package that reduces installation time.

For supported formulae, installation from source can be requested:

```zsh
brew install --build-from-source package-name
```

Building from source may require additional compilers, libraries, and development dependencies.

# 🗁 Homebrew Environment Variables

Homebrew uses environment variables to control certain behaviors.

Examples include:

| Variable | Purpose |
|---|---|
| `HOMEBREW_PREFIX` | Installation prefix |
| `HOMEBREW_CELLAR` | Cellar directory |
| `HOMEBREW_CACHE` | Download cache |
| `HOMEBREW_NO_AUTO_UPDATE` | Controls automatic update behavior |
| `HOMEBREW_NO_INSTALL_CLEANUP` | Controls automatic cleanup behavior |

Inspect environment variables:

```zsh
env | grep HOMEBREW
```

Display the installation prefix:

```zsh
echo "$HOMEBREW_PREFIX"
```

Environment configuration should be used deliberately because it can affect package-management behavior.

# 🗁 Homebrew PATH Configuration

Homebrew commands must be accessible through the shell's `PATH`.

For Apple Silicon, the recommended shell environment setup is commonly:

```zsh
eval "$(/opt/homebrew/bin/brew shellenv)"
```

For Intel installations:

```zsh
eval "$(/usr/local/bin/brew shellenv)"
```

To configure Homebrew for Zsh persistently, add the appropriate command to:

```text
~/.zprofile
```

Example for Apple Silicon:

```zsh
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
```

Reload the shell configuration:

```zsh
source ~/.zprofile
```

Verify:

```zsh
which brew
brew --prefix
```

The installation prefix should match the intended Homebrew installation.

# 🗁 Managing Multiple Homebrew Installations

Some systems may contain both Apple Silicon and Intel Homebrew installations.

This can happen when developers use Rosetta 2 or maintain separate native and translated environments.

Inspect the active architecture:

```zsh
uname -m
```

Check the Homebrew executable:

```zsh
which brew
```

Check its prefix:

```zsh
brew --prefix
```

On Apple Silicon, an Intel Homebrew installation commonly uses `/usr/local`, while native Apple Silicon Homebrew uses `/opt/homebrew`.

Maintaining separate installations requires careful PATH configuration to avoid mixing packages and architectures.

# 🗁 Homebrew Bundle

Homebrew Bundle allows developers to describe development dependencies in a `Brewfile`.

A Brewfile can define:

* Formulae.
* Casks.
* Taps.
* Mac App Store applications when supported by the required tooling.

Create a Brewfile:

```ruby
tap "homebrew/bundle"

brew "git"
brew "node"
brew "python"
brew "wget"

cask "visual-studio-code"
cask "firefox"
```

Install dependencies:

```zsh
brew bundle
```

Create a Brewfile from installed packages:

```zsh
brew bundle dump
```

Force replacement of an existing Brewfile:

```zsh
brew bundle dump --force
```

Check whether dependencies are installed:

```zsh
brew bundle check
```

Remove packages not defined in the Brewfile:

```zsh
brew bundle cleanup
```

Review cleanup operations carefully before removing software.

# 🗁 Reproducing Development Environments

A Brewfile makes it easier to reproduce a development environment on another Mac.

A basic workflow:

```zsh
mkdir ~/development-environment
cd ~/development-environment

brew bundle dump --force
```

Store the Brewfile in a Git repository.

On another Mac:

```zsh
git clone https://github.com/username/development-environment.git

cd development-environment

brew bundle
```

This approach helps standardize developer workstations.

A Brewfile describes Homebrew-managed dependencies, but it does not guarantee that every application setting, credential, SDK, or system configuration will be identical.

# 🗁 Homebrew and Development Tools

Homebrew can install many tools commonly used in software development.

Examples:

**Node.js**

```zsh
brew install node
```

Verify:

```zsh
node --version
npm --version
```

**Python**

```zsh
brew install python
```

Verify:

```zsh
python3 --version
pip3 --version
```

**Git**

```zsh
brew install git
```

Verify:

```zsh
git --version
```

**PostgreSQL**

```zsh
brew install postgresql@16
```

**Redis**

```zsh
brew install redis
```

**Docker Desktop**

```zsh
brew install --cask docker
```

These examples demonstrate how Homebrew can simplify the installation of a development stack.

# 🗁 Troubleshooting Homebrew

Common issues include:

| Problem | Possible Cause |
|---|---|
| `brew: command not found` | Homebrew missing from PATH |
| Permission denied | Incorrect filesystem permissions |
| Formula installation fails | Dependency or build error |
| Download failure | Network or repository issue |
| Wrong package architecture | Native and Intel installations mixed |
| Service fails to start | Port conflict or invalid configuration |
| Outdated package definitions | Homebrew metadata needs updating |
| Disk space exhausted | Cached files or installed packages |

Useful diagnostic commands:

Check the environment:

```zsh
brew config
```

Run diagnostics:

```zsh
brew doctor
```

Update package definitions:

```zsh
brew update
```

Inspect a formula:

```zsh
brew info package-name
```

Inspect installed packages:

```zsh
brew list --versions
```

Inspect Homebrew's cache:

```zsh
brew --cache
```

Inspect the active prefix:

```zsh
brew --prefix
```

# 🗁 Homebrew Best Practices

* Install Homebrew from its official source.
* Keep Homebrew updated.
* Use `brew doctor` to diagnose configuration problems.
* Understand the difference between formulae and casks.
* Review package information before installation.
* Avoid untrusted third-party taps.
* Use Brewfiles to document development dependencies.
* Keep native and Intel installations separate when necessary.
* Review cleanup operations before removing packages.
* Manage background services intentionally.
* Avoid modifying Homebrew-managed files directly.
* Keep development environment documentation in version control.

# 🗁 Practical Exercises

1. Install Homebrew.
2. Verify the Homebrew version.
3. Inspect the installation prefix.
4. Run `brew doctor`.
5. Search for Git.
6. Install Git using Homebrew.
7. Install Node.js and verify its version.
8. Install Python and verify its version.
9. Install a graphical application using a cask.
10. List installed formulae.
11. List installed casks.
12. Inspect a package using `brew info`.
13. Update Homebrew.
14. Find outdated packages.
15. Upgrade an installed formula.
16. Uninstall a test package.
17. Inspect package dependencies.
18. Add and remove a trusted tap.
19. Start and stop a supported Homebrew service.
20. Create a Brewfile.
21. Reproduce a development environment using `brew bundle`.
22. Inspect Homebrew's cache and perform cleanup.
23. Configure Homebrew in Zsh.
24. Compare Homebrew installation prefixes on Intel and Apple Silicon Macs.

# 🗁 Summary

Homebrew is a package manager that simplifies software installation and maintenance on macOS.

Important concepts include:

| Concept | Description |
|---|---|
| Formula | Definition for installing command-line packages |
| Cask | Definition for installing applications and binary distributions |
| Tap | Additional package repository |
| Cellar | Installed formula storage |
| Bottle | Precompiled package |
| Prefix | Main installation directory |
| Bundle | Dependency management through Brewfiles |
| Services | Management of supported background services |

Homebrew is an essential tool for maintaining macOS development environments and managing software dependencies efficiently.
