# Homebrew

Homebrew is an open-source package manager for macOS and Linux. It simplifies installing, updating, configuring, and removing command-line tools, developer utilities, and applications.

Homebrew allows developers and system administrators to manage software from the terminal without manually downloading and configuring every package.

Common uses include:

* Installing development tools.
* Managing programming language runtimes.
* Installing command-line utilities.
* Managing software dependencies.
* Updating installed packages.
* Installing macOS applications.
* Maintaining reproducible development environments.

# 🗁 Package Manager Concepts

A package manager automates software installation and maintenance.

Important concepts:

| Concept | Description |
|---|---|
| Package | A software application or library managed by the package manager |
| Formula | A Homebrew definition for installing command-line software |
| Cask | A Homebrew definition for installing macOS applications and other binary software |
| Repository | A collection of package definitions |
| Dependency | Another package required by software |
| Tap | An additional repository containing Homebrew formulae or casks |
| Bottle | A precompiled binary package |
| Prefix | The main directory where Homebrew manages its files |

Homebrew resolves dependencies and installs required packages automatically.

# 🗁 Homebrew Architecture

Homebrew manages software independently of most macOS system files.

Its typical directory layout depends on the processor architecture.

**Apple Silicon**

The default Homebrew prefix is:

```text
/opt/homebrew
```

**Intel Mac**

The default Homebrew prefix is:

```text
/usr/local
```

Typical structure:

```text
Homebrew Prefix
|
+-- bin/
|   +-- Executable commands
|
+-- sbin/
|   +-- System administration commands
|
+-- Cellar/
|   +-- Installed formula packages
|
+-- Caskroom/
|   +-- Installed cask applications
|
+-- opt/
|   +-- Stable package links
|
+-- etc/
|   +-- Configuration files
|
+-- var/
|   +-- Variable application data
|
+-- share/
|   +-- Shared package resources
|
+-- Homebrew/
    +-- Package manager repository
```

The exact directory structure can vary between Homebrew versions and installation configurations.

# 🗁 Installing Homebrew

Homebrew provides an official installation script.

Open Terminal and execute:

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

The installer:

1. Checks the macOS environment.
2. Determines the appropriate installation prefix.
3. Installs required developer tools when necessary.
4. Downloads Homebrew.
5. Configures the installation.
6. Displays any required shell configuration commands.

Review the installation instructions presented by the installer and follow them to configure your environment.

# 🗁 Configure Homebrew PATH

Homebrew must be accessible through the shell's `PATH`.

For Apple Silicon Macs, the typical configuration is:

```zsh
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

For Intel Macs, the typical configuration is:

```zsh
echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/usr/local/bin/brew shellenv)"
```

The `brew shellenv` command prints the environment configuration required to use Homebrew.

Verify the configuration:

```zsh
brew --version
```

Display the Homebrew installation prefix:

```zsh
brew --prefix
```

Find the executable:

```zsh
which brew
```

# 🗁 Verify Installation

Check the installation and environment:

```zsh
brew --version
brew --prefix
brew config
brew doctor
```

These commands provide different information:

| Command | Purpose |
|---|---|
| `brew --version` | Displays the installed Homebrew version |
| `brew --prefix` | Displays the installation prefix |
| `brew config` | Displays Homebrew configuration details |
| `brew doctor` | Checks for common configuration problems |

`brew doctor` may report warnings that are not necessarily installation failures. Review its recommendations to determine whether action is needed.

# 🗁 Installing Formulae

A formula describes how Homebrew installs command-line software.

Search for a package:

```zsh
brew search git
```

Install Git:

```zsh
brew install git
```

Install multiple packages:

```zsh
brew install wget curl jq tree
```

Display package information:

```zsh
brew info git
```

Check whether a package is installed:

```zsh
brew list --formula
```

List installed formulae:

```zsh
brew list --formula
```

Check the installed version:

```zsh
git --version
```

Homebrew downloads and installs the selected package along with its required dependencies.

# 🗁 Installing Casks

Casks are used to install macOS applications and other binary software.

Search for an application:

```zsh
brew search --cask visual-studio-code
```

Install Visual Studio Code:

```zsh
brew install --cask visual-studio-code
```

Install multiple applications:

```zsh
brew install --cask firefox google-chrome iterm2
```

List installed casks:

```zsh
brew list --cask
```

Display application information:

```zsh
brew info --cask visual-studio-code
```

Cask installation behavior depends on the application's distribution method and the cask definition.

# 🗁 Searching Packages

Homebrew supports searching formulae and casks.

Search formulae:

```zsh
brew search nginx
```

Search casks:

```zsh
brew search --cask docker
```

Search both package types:

```zsh
brew search python
```

Display detailed information:

```zsh
brew info python
```

Display cask information:

```zsh
brew info --cask visual-studio-code
```

Search results may include multiple package variants, so inspect package details before installation.

# 🗁 Listing Installed Packages

Display all installed formulae and casks:

```zsh
brew list
```

Display formulae:

```zsh
brew list --formula
```

Display casks:

```zsh
brew list --cask
```

Display dependencies of an installed formula:

```zsh
brew deps git
```

Display reverse dependencies:

```zsh
brew uses openssl
```

Display installed package information:

```zsh
brew info git
```

These commands help identify installed software and dependency relationships.

# 🗁 Updating Homebrew

Homebrew uses repositories to maintain package definitions.

Update Homebrew's local repository information:

```zsh
brew update
```

This refreshes Homebrew and its configured taps.

Check outdated formulae and casks:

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

Homebrew separates repository updates from package upgrades:

* `brew update` updates package definitions.
* `brew upgrade` installs newer versions of outdated packages.

# 🗁 Upgrading Casks

Upgrade an individual cask:

```zsh
brew upgrade --cask visual-studio-code
```

Upgrade all outdated casks:

```zsh
brew upgrade --cask
```

Some applications use automatic updates or distribution mechanisms that Homebrew cannot fully manage.

Check the cask's information before forcing an upgrade.

# 🗁 Uninstalling Packages

Remove an installed formula:

```zsh
brew uninstall wget
```

Remove an installed cask:

```zsh
brew uninstall --cask firefox
```

Remove a package without automatically uninstalling its dependencies:

```zsh
brew uninstall --ignore-dependencies package-name
```

This option should be used carefully because other packages may depend on the removed software.

Check remaining installed packages:

```zsh
brew list
```

# 🗁 Cleaning Package Cache

Homebrew stores downloaded files and older package versions in its cache.

Clean outdated cached files:

```zsh
brew cleanup
```

Clean a specific formula:

```zsh
brew cleanup git
```

Display cache information:

```zsh
brew --cache
```

Remove cached downloads and old versions more aggressively:

```zsh
brew cleanup --prune=all
```

Inspect the cache before removing files manually. Cache cleanup does not replace proper package uninstallation.

# 🗁 Managing Services

Homebrew can manage background services through `brew services`.

List managed services:

```zsh
brew services list
```

Start a service:

```zsh
brew services start postgresql@17
```

Stop a service:

```zsh
brew services stop postgresql@17
```

Restart a service:

```zsh
brew services restart postgresql@17
```

Start a service without registering it to launch automatically at login:

```zsh
brew services run postgresql@17
```

The service name must match an installed formula that provides service configuration.

Homebrew services commonly use macOS `launchd` to manage background processes.

# 🗁 Understanding Formulae and Dependencies

A formula defines package metadata and installation behavior.

It may specify:

* Package name and version.
* Source archive or repository.
* Build instructions.
* Dependencies.
* Installation configuration.
* Test procedures.
* Service definitions.

Inspect a formula:

```zsh
brew info nginx
```

Display its dependencies:

```zsh
brew deps nginx
```

Display dependency relationships recursively:

```zsh
brew deps --tree nginx
```

Display packages that depend on a particular formula:

```zsh
brew uses --installed openssl
```

Dependency information is useful when diagnosing conflicts and understanding why packages are installed.

# 🗁 Managing Taps

A tap is an additional Homebrew repository containing formulae or casks.

List configured taps:

```zsh
brew tap
```

Add a tap:

```zsh
brew tap homebrew/cask-fonts
```

Install software from a tap:

```zsh
brew install --cask font-fira-code
```

Remove a tap:

```zsh
brew untap homebrew/cask-fonts
```

A tap can provide packages that are not available in Homebrew's default repositories.

Use trusted repositories and inspect package definitions before installing third-party software.

# 🗁 Pinning Packages

Homebrew normally upgrades installed formulae when newer versions are available.

Pin a formula to prevent ordinary upgrades:

```zsh
brew pin postgresql@17
```

Unpin the formula:

```zsh
brew unpin postgresql@17
```

Display pinned formulae:

```zsh
brew list --pinned
```

Pinning can help maintain a stable development environment when a newer version introduces compatibility changes.

# 🗁 Versioned Packages

Some packages provide multiple major or minor versions.

For example:

```zsh
brew search postgresql
```

Install a versioned formula:

```zsh
brew install postgresql@17
```

Inspect the installed package:

```zsh
brew info postgresql@17
```

Versioned formulae may be marked as keg-only.

A keg-only formula is installed in Homebrew's Cellar but is not automatically linked into the general Homebrew prefix.

Inspect its installation instructions and use the recommended environment configuration when necessary.

# 🗁 Linking and Unlinking Formulae

Homebrew normally creates symbolic links for installed formulae so their executables can be found through the system's `PATH`.

Link a formula:

```zsh
brew link package-name
```

Unlink a formula:

```zsh
brew unlink package-name
```

Force linking when Homebrew reports conflicts:

```zsh
brew link --overwrite package-name
```

Use overwrite operations carefully because they can replace conflicting files or symbolic links.

Inspect package information before changing links.

# 🗁 Troubleshooting Homebrew

Homebrew provides diagnostic commands for identifying installation problems.

Run the general diagnostic:

```zsh
brew doctor
```

Check Homebrew configuration:

```zsh
brew config
```

Check the package manager version:

```zsh
brew --version
```

Inspect the installation prefix:

```zsh
brew --prefix
```

Check the executable path:

```zsh
command -v brew
```

Common problems include:

| Problem | Possible Cause | Investigation |
|---|---|---|
| `brew: command not found` | Homebrew is missing from `PATH` | Check `brew shellenv` |
| Permission errors | Incorrect ownership or permissions | Inspect the affected directory |
| Package installation failure | Build or dependency problem | Run `brew info` and inspect output |
| Outdated software | Repository information or packages are old | Run `brew update` and `brew upgrade` |
| Link conflicts | Existing files conflict with package links | Inspect the conflicting paths |
| Service fails to start | Invalid configuration or occupied port | Inspect service logs and configuration |

Avoid changing ownership or permissions recursively without understanding the affected paths.

# 🗁 Homebrew and Apple Silicon

Apple Silicon Macs use ARM64 architecture.

Homebrew normally installs under:

```text
/opt/homebrew
```

Check the machine architecture:

```zsh
uname -m
```

Typical output:

```text
arm64
```

Check whether the current shell is running through Rosetta:

```zsh
sysctl -in sysctl.proc_translated
```

A value of `1` indicates a translated process when the setting is available.

Some Intel-only applications and development tools may require Rosetta.

Apple Silicon and Intel installations can coexist, but their prefixes and executable paths should be managed deliberately.

# 🗁 Homebrew Security and Best Practices

Homebrew simplifies software management, but package installation still requires evaluating the software being installed.

Recommended practices:

* Prefer official Homebrew repositories.
* Review package information before installation.
* Inspect third-party taps before trusting them.
* Keep Homebrew and installed packages updated.
* Avoid unnecessary packages and dependencies.
* Use versioned formulae when project compatibility requires them.
* Keep development environments documented.
* Avoid unnecessary `sudo` when running Homebrew commands.
* Review diagnostic output from `brew doctor`.
* Keep application and package configuration under version control when appropriate.

# 🗁 Practical Development Environment

A typical web development environment can be prepared using Homebrew.

Install common command-line utilities:

```zsh
brew install git wget curl jq tree
```

Install development tools:

```zsh
brew install node python go
```

Install applications:

```zsh
brew install --cask visual-studio-code docker
```

Verify installations:

```zsh
git --version
node --version
npm --version
python3 --version
go version
```

The exact package versions depend on the current Homebrew repositories and the macOS environment.

# 🗁 Practical Exercises

1. Install Homebrew on a macOS machine.
2. Verify its version and installation prefix.
3. Configure Homebrew in the Zsh login environment.
4. Install Git and verify its executable path.
5. Search for a command-line package.
6. Install a macOS application using a cask.
7. List all installed formulae and casks.
8. Inspect the dependencies of an installed package.
9. Update Homebrew and upgrade outdated packages.
10. Uninstall a package and clean its cached files.
11. Install a service-providing formula and manage it with `brew services`.
12. Add a trusted tap and inspect its available packages.
13. Investigate a diagnostic message using `brew doctor`.
14. Compare the Homebrew prefix on Apple Silicon and Intel Macs.

# 🗁 Summary

Homebrew is an essential package manager for macOS development and administration.

Its core concepts include:

* Installation prefixes and package directories.
* Formulae and casks.
* Package searching and installation.
* Package upgrades and removal.
* Dependency management.
* Taps and versioned formulae.
* Package linking.
* Background service management.
* Cache cleanup and diagnostics.
* Apple Silicon and Intel architecture differences.

Mastering Homebrew makes software installation, development environment setup, and command-line package management more consistent and efficient.
