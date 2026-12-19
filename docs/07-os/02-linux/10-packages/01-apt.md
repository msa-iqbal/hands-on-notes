# APT Package Management

**APT (Advanced Package Tool)** is the package-management system used by Debian-based Linux distributions, including Ubuntu.

APT allows you to install, update, upgrade, remove, and manage software packages from configured software repositories.

A package usually contains:

* Application executables
* Configuration files
* Libraries and dependencies
* Documentation
* Package metadata

APT automatically resolves dependencies and coordinates package installation through the underlying `dpkg` package-management system.

This guide covers practical APT commands, package repositories, package maintenance, troubleshooting, and useful package-management workflows.

# 🗁 Understand APT

### 🖆 What Is APT?

APT provides a high-level interface for managing software packages.

It communicates with configured repositories, retrieves package information, downloads packages, resolves dependencies, and installs or removes software.

The main APT commands include:

| Command | Purpose |
|---|---|
| `apt update` | Refresh package indexes |
| `apt upgrade` | Upgrade installed packages |
| `apt install` | Install packages |
| `apt remove` | Remove installed packages |
| `apt purge` | Remove packages and their system configuration |
| `apt search` | Search available packages |
| `apt show` | Display package information |
| `apt autoremove` | Remove automatically installed packages no longer required |

### 🖆 Understand APT and DPKG

APT and DPKG work together but serve different purposes.

| Tool | Responsibility |
|---|---|
| APT | High-level package management and dependency resolution |
| DPKG | Low-level installation and management of Debian packages |

APT downloads packages from repositories and uses DPKG to install them.

For example:

```bash
sudo apt install curl
```

APT resolves the dependencies and invokes the necessary package-management operations.

### 🖆 Understand Package Repositories

A package repository is a server or collection of servers that provides software packages and metadata.

Ubuntu repositories commonly include:

| Repository Component | Description |
|---|---|
| Main | Officially supported open-source software |
| Universe | Community-maintained open-source software |
| Restricted | Software with restricted licensing or redistribution conditions |
| Multiverse | Software with licensing or legal restrictions |

The repositories available depend on the Ubuntu release and its configuration.

### 🖆 Understand Package Indexes

APT maintains local package indexes containing information about available packages.

These indexes include:

* Package names
* Available versions
* Dependencies
* Repository locations
* Package descriptions

Refresh the local package indexes with:

```bash
sudo apt update
```

This command does not upgrade installed applications. It only retrieves updated package information.

# 🗁 Update Package Information

### 🖆 Refresh Package Lists

Run:

```bash
sudo apt update
```

APT contacts the configured repositories and downloads updated package indexes.

Typical output includes repository information and the number of packages that can be upgraded.

### 🖆 Check Available Upgrades

After refreshing package information, check which packages have available upgrades:

```bash
apt list --upgradable
```

This displays installed packages for which newer versions are available from configured repositories.

### 🖆 Understand Update vs Upgrade

These commands perform different operations:

| Command | Function |
|---|---|
| `sudo apt update` | Refreshes package indexes |
| `sudo apt upgrade` | Installs available upgrades without removing installed packages |
| `sudo apt full-upgrade` | Performs upgrades that may install or remove packages to resolve dependency changes |

A common maintenance workflow is:

```bash
sudo apt update
sudo apt upgrade
```

Use `full-upgrade` when the upgrade requires dependency changes that ordinary `upgrade` cannot perform.

Review the proposed package changes before confirming.

# 🗁 Install Packages

### 🖆 Install a Single Package

Use:

```bash
sudo apt install package-name
```

Example:

```bash
sudo apt install curl
```

APT will:

1. Locate the package in configured repositories.
2. Determine its dependencies.
3. Calculate the required changes.
4. Download the package files.
5. Install the package and its dependencies.

### 🖆 Install Multiple Packages

You can install multiple packages in one command:

```bash
sudo apt install curl wget git
```

APT processes all requested packages together and resolves their dependencies.

### 🖆 Install a Specific Package Version

First, inspect available versions:

```bash
apt policy package-name
```

Install a particular version:

```bash
sudo apt install package-name=version
```

Example:

```bash
sudo apt install curl=version-number
```

Replace `version-number` with an actual version shown by APT.

The requested version must be available from a configured repository or another supported package source.

### 🖆 Reinstall a Package

If a package installation is damaged or you need to restore its package-managed files, reinstall it:

```bash
sudo apt install --reinstall package-name
```

Example:

```bash
sudo apt install --reinstall curl
```

Reinstallation does not necessarily reset the application's configuration files.

### 🖆 Install a Package Without Automatically Installing Recommended Packages

APT may install recommended packages in addition to required dependencies.

To skip recommended packages:

```bash
sudo apt install --no-install-recommends package-name
```

APT still installs dependencies required for the requested package to function.

# 🗁 Search and Inspect Packages

### 🖆 Search for a Package

Use:

```bash
apt search keyword
```

Example:

```bash
apt search text editor
```

Search results include packages whose names or descriptions match the search terms.

### 🖆 Display Package Information

Use:

```bash
apt show package-name
```

Example:

```bash
apt show curl
```

The output can include:

* Package name
* Version
* Architecture
* Maintainer
* Installed size
* Dependencies
* Description
* Repository information

### 🖆 Check Package Versions and Sources

Use:

```bash
apt policy package-name
```

Example:

```bash
apt policy git
```

This displays the installed version, candidate version, and available versions from configured repositories.

The candidate version is the version APT would normally select for installation or upgrade.

### 🖆 List Installed Packages

Use:

```bash
apt list --installed
```

Filter the output:

```bash
apt list --installed | grep -i package-name
```

Example:

```bash
apt list --installed | grep -i curl
```

### 🖆 Check Whether a Package Is Installed

Use:

```bash
dpkg -s package-name
```

Example:

```bash
dpkg -s curl
```

You can also use:

```bash
dpkg -l package-name
```

The output shows the package's installation status.

# 🗁 Remove Packages

### 🖆 Remove a Package

Use:

```bash
sudo apt remove package-name
```

Example:

```bash
sudo apt remove curl
```

This removes the package while generally retaining system-wide configuration files managed by the package.

### 🖆 Purge a Package

Use:

```bash
sudo apt purge package-name
```

Example:

```bash
sudo apt purge curl
```

Purge removes the package and its package-managed system configuration files.

It does not automatically remove every user-created file or configuration stored in a user's home directory.

### 🖆 Remove Multiple Packages

You can remove multiple packages together:

```bash
sudo apt remove package-one package-two
```

Example:

```bash
sudo apt remove curl wget
```

### 🖆 Remove Unused Dependencies

When you install a package, APT may automatically install additional dependencies.

After removing applications, some automatically installed packages may no longer be needed.

Run:

```bash
sudo apt autoremove
```

Review the proposed removal list before confirming.

To also remove configuration files associated with those automatically removable packages:

```bash
sudo apt autoremove --purge
```

### 🖆 Understand Remove vs Purge

| Command | Package | System Configuration |
|---|---|---|
| `apt remove` | Removed | Generally retained |
| `apt purge` | Removed | Package-managed configuration removed |
| `apt autoremove` | Unneeded automatic dependencies removed | Depends on package state |
| `apt autoremove --purge` | Unneeded automatic dependencies removed | Purged |

# 🗁 Manage APT Package Cache

### 🖆 Understand the APT Cache

APT downloads package archives and stores them locally.

On Ubuntu, downloaded package archives are commonly stored in:

```text
/var/cache/apt/archives/
```

These cached files can be useful when reinstalling packages, but they also consume disk space.

### 🖆 Clean the Package Cache

Use:

```bash
sudo apt clean
```

This removes downloaded package archives from the local cache.

It does not uninstall installed applications.

### 🖆 Remove Obsolete Cached Packages

Use:

```bash
sudo apt autoclean
```

This removes cached package archives that can no longer be downloaded from configured repositories.

### 🖆 Check Package Cache Size

Use:

```bash
sudo du -sh /var/cache/apt/archives
```

This displays the approximate disk space used by the package archive cache.

# 🗁 Manage Package Repositories

### 🖆 Understand Repository Configuration

APT uses repository configuration files to determine where packages and package indexes are retrieved.

Traditional repository configuration is commonly stored in:

```text
/etc/apt/sources.list
```

Additional repository definitions are commonly stored in:

```text
/etc/apt/sources.list.d/
```

Modern Ubuntu installations may also use deb822-style `.sources` files in `/etc/apt/sources.list.d/`.

### 🖆 Inspect Configured Repositories

List repository configuration files:

```bash
ls -l /etc/apt/sources.list.d/
```

Inspect traditional configuration:

```bash
cat /etc/apt/sources.list
```

Inspect a repository file:

```bash
cat /etc/apt/sources.list.d/example.sources
```

The actual filenames and configuration format vary by Ubuntu release.

### 🖆 Understand Repository Components

A traditional Ubuntu repository entry may look like:

```text
deb http://archive.ubuntu.com/ubuntu noble main universe
```

Its fields represent:

| Field | Meaning |
|---|---|
| `deb` | Binary package repository |
| Repository URL | Package server |
| `noble` | Ubuntu release codename |
| `main universe` | Repository components |

Use the correct release codename and repository URL for your system.

### 🖆 Add a Repository Using a PPA

A Personal Package Archive (PPA) is a software repository hosted through Launchpad.

The `add-apt-repository` command can add a PPA.

Example:

```bash
sudo add-apt-repository ppa:owner/archive
```

Then refresh package information:

```bash
sudo apt update
```

Install the required package:

```bash
sudo apt install package-name
```

Only add repositories from sources you trust. Third-party repositories can provide packages that differ from the official Ubuntu versions.

### 🖆 Remove a PPA

Use:

```bash
sudo add-apt-repository --remove ppa:owner/archive
```

Refresh package indexes:

```bash
sudo apt update
```

Removing a repository does not automatically downgrade or remove packages previously installed from it.

If you need to revert packages to official Ubuntu versions, investigate the appropriate package versions and repository priorities.

# 🗁 Manage Package Holds

### 🖆 Understand Package Holds

A package hold prevents APT from automatically upgrading that package.

Holds are useful when a particular software version must remain installed temporarily.

### 🖆 Hold a Package

Use:

```bash
sudo apt-mark hold package-name
```

Example:

```bash
sudo apt-mark hold linux-generic
```

APT will avoid automatically upgrading the held package.

### 🖆 List Held Packages

Use:

```bash
apt-mark showhold
```

### 🖆 Remove a Package Hold

Use:

```bash
sudo apt-mark unhold package-name
```

Example:

```bash
sudo apt-mark unhold linux-generic
```

The package can then participate in normal upgrade operations.

# 🗁 Manage Packages Using DPKG

### 🖆 Understand DPKG

`dpkg` is the low-level package manager used by Debian-based distributions.

It manages local `.deb` packages and package installation states.

Unlike APT, DPKG does not automatically retrieve and resolve dependencies from online repositories.

### 🖆 Install a Local DEB Package

Use:

```bash
sudo dpkg -i package-name.deb
```

Example:

```bash
sudo dpkg -i example.deb
```

If required dependencies are missing, DPKG may report dependency errors.

### 🖆 Resolve Missing Dependencies

After a DPKG installation reports missing dependencies, run:

```bash
sudo apt --fix-broken install
```

APT attempts to resolve the broken dependency state using available package repositories.

### 🖆 Remove a Package Using DPKG

Remove a package:

```bash
sudo dpkg -r package-name
```

Remove a package and its package-managed configuration:

```bash
sudo dpkg -P package-name
```

APT is generally preferable for ordinary package installation and removal because it provides dependency resolution.

### 🖆 List Installed DEB Packages

Use:

```bash
dpkg -l
```

List files installed by a package:

```bash
dpkg -L package-name
```

Example:

```bash
dpkg -L curl
```

Inspect which package owns a file:

```bash
dpkg -S /usr/bin/curl
```

# 🗁 Simulate Package Operations

### 🖆 Understand APT Simulation

APT can simulate an operation without actually applying package changes.

This is useful when reviewing the expected result before installing, upgrading, or removing software.

### 🖆 Simulate Package Installation

Use:

```bash
apt install --simulate package-name
```

Example:

```bash
apt install --simulate nginx
```

### 🖆 Simulate Package Removal

Use:

```bash
apt remove --simulate package-name
```

Example:

```bash
apt remove --simulate nginx
```

### 🖆 Simulate a System Upgrade

Use:

```bash
apt upgrade --simulate
```

Review the output to understand which packages would be upgraded.

Simulation does not replace reviewing the actual changes when running the real operation.

# 🗁 Troubleshoot APT

### 🖆 Fix Broken Dependencies

If package operations fail because of dependency problems, run:

```bash
sudo apt --fix-broken install
```

This asks APT to resolve broken dependencies using available repositories.

### 🖆 Configure Unconfigured Packages

If a previous installation was interrupted, run:

```bash
sudo dpkg --configure -a
```

This attempts to configure packages that have been unpacked but not fully configured.

Afterward, refresh package information:

```bash
sudo apt update
```

### 🖆 Fix Package Lock Errors

APT and DPKG use lock files to prevent simultaneous package-management operations.

A lock error may appear when another package-management process is running.

Check active package-management processes:

```bash
ps aux | grep -E 'apt|dpkg'
```

You can also inspect lock ownership:

```bash
sudo fuser -v /var/lib/dpkg/lock-frontend
```

If another package operation is running, allow it to finish.

Do not delete package lock files while a package-management process is active.

### 🖆 Resolve Repository Errors

If `apt update` reports repository errors:

1. Check the internet connection.
2. Verify the repository URL.
3. Confirm the Ubuntu release codename.
4. Check whether the repository is still maintained.
5. Review repository signing-key configuration.
6. Run `sudo apt update` again.

### 🖆 Resolve Missing Package Errors

If APT cannot locate a package:

```text
E: Unable to locate package package-name
```

Try:

```bash
sudo apt update
```

Then search:

```bash
apt search package-name
```

Also verify the package name and whether the required repository component is enabled.

### 🖆 Inspect APT Logs

APT and DPKG maintain logs that help investigate package-management problems.

Inspect APT history:

```bash
less /var/log/apt/history.log
```

Inspect APT terminal output:

```bash
less /var/log/apt/term.log
```

Inspect DPKG activity:

```bash
less /var/log/dpkg.log
```

Search for a package in the DPKG log:

```bash
grep -i package-name /var/log/dpkg.log
```

Rotated logs may also be available with compressed filenames such as `.gz`.

# 🗁 Useful APT Commands Reference

### 🖆 Package Management Commands

| Command | Description |
|---|---|
| `sudo apt update` | Refresh package indexes |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt full-upgrade` | Upgrade packages with dependency changes |
| `sudo apt install package` | Install a package |
| `sudo apt install package1 package2` | Install multiple packages |
| `sudo apt install --reinstall package` | Reinstall a package |
| `sudo apt remove package` | Remove a package |
| `sudo apt purge package` | Remove a package and package-managed configuration |
| `sudo apt autoremove` | Remove unused automatic dependencies |
| `sudo apt autoremove --purge` | Remove unused automatic dependencies and purge their configuration |
| `sudo apt clean` | Clear downloaded package archives |
| `sudo apt autoclean` | Remove obsolete cached package archives |

### 🖆 Package Inspection Commands

| Command | Description |
|---|---|
| `apt search keyword` | Search available packages |
| `apt show package` | Display package information |
| `apt policy package` | Show installed and candidate versions |
| `apt list --installed` | List installed packages |
| `apt list --upgradable` | List packages with available upgrades |
| `apt-mark showhold` | List held packages |
| `dpkg -l` | List package installation states |
| `dpkg -L package` | List files installed by a package |
| `dpkg -S /path/to/file` | Identify the package owning a file |

### 🖆 Troubleshooting Commands

| Command | Description |
|---|---|
| `sudo apt --fix-broken install` | Attempt to repair broken dependencies |
| `sudo dpkg --configure -a` | Configure unpacked packages |
| `sudo apt update` | Refresh repository indexes |
| `sudo fuser -v /var/lib/dpkg/lock-frontend` | Inspect processes using the DPKG frontend lock |
| `less /var/log/apt/history.log` | Inspect APT history |
| `less /var/log/dpkg.log` | Inspect DPKG activity |

# 🗁 Practical Exercises

### 🖆 Exercise 1: Update Package Information

Run:

```bash
sudo apt update
```

Observe the repository information and package-index updates.

### 🖆 Exercise 2: Search for Packages

Search for Git:

```bash
apt search git
```

Inspect its package information:

```bash
apt show git
```

### 🖆 Exercise 3: Install a Package

Install `tree`:

```bash
sudo apt install tree
```

Verify the installation:

```bash
tree --version
```

### 🖆 Exercise 4: Inspect Installed Packages

Run:

```bash
apt list --installed
```

Then inspect the installed package:

```bash
dpkg -s tree
```

### 🖆 Exercise 5: Simulate a Package Removal

Run:

```bash
apt remove --simulate tree
```

Review the packages that would be affected.

### 🖆 Exercise 6: Remove a Package

Remove `tree`:

```bash
sudo apt remove tree
```

Check whether unused dependencies remain:

```bash
sudo apt autoremove
```

### 🖆 Exercise 7: Inspect Package Logs

Run:

```bash
less /var/log/apt/history.log
```

Find the installation and removal operations performed during the exercises.

### 🖆 Exercise 8: Practice Package Holds

Select a non-critical installed package and hold it:

```bash
sudo apt-mark hold package-name
```

List held packages:

```bash
apt-mark showhold
```

Remove the hold:

```bash
sudo apt-mark unhold package-name
```

# 🗁 Knowledge Check

1. What is APT?
2. What is the difference between APT and DPKG?
3. What does `sudo apt update` do?
4. Does `apt update` upgrade installed software?
5. What is the difference between `apt upgrade` and `apt full-upgrade`?
6. How do you install multiple packages using one command?
7. What is the difference between `apt remove` and `apt purge`?
8. What does `apt autoremove` do?
9. Where are APT repository configurations commonly stored?
10. What is a PPA?
11. What does `apt-mark hold` do?
12. How do you inspect the candidate version of a package?
13. What is the purpose of `apt --fix-broken install`?
14. Why should package lock files not be deleted while APT or DPKG is running?
15. Where can you find APT and DPKG logs?

# 🗁 Key Takeaways

* APT is the high-level package manager used by Ubuntu and other Debian-based distributions.
* DPKG performs low-level Debian package operations.
* `apt update` refreshes package indexes but does not upgrade installed applications.
* `apt upgrade` installs available upgrades without removing installed packages.
* `apt full-upgrade` can make additional dependency changes, including removing packages.
* `apt install` installs packages and resolves dependencies.
* `apt remove` removes packages while generally retaining package-managed configuration.
* `apt purge` also removes package-managed system configuration.
* `apt autoremove` removes automatically installed dependencies that are no longer required.
* Repository configuration determines where APT retrieves software.
* Package holds prevent automatic upgrades of selected packages.
* DPKG can install local `.deb` files but does not independently resolve repository dependencies.
* APT simulation helps review package operations before applying them.
* APT and DPKG logs help troubleshoot package-management problems.

# 🗁 Further Reading

* [Ubuntu APT Documentation](https://help.ubuntu.com/community/AptGet/Howto)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
* [Debian APT User's Guide](https://www.debian.org/doc/manuals/apt-guide/)
* [APT Manual](https://manpages.ubuntu.com/manpages/)
* [DPKG Manual](https://manpages.debian.org/dpkg)
* [Ubuntu Package Search](https://packages.ubuntu.com/)
