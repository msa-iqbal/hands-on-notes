# DPKG — Debian Package Manager

`dpkg` is the low-level package management system used by Debian-based Linux distributions, including Ubuntu, Debian, and Linux Mint.

It manages software packages distributed as `.deb` files. These packages contain application binaries, configuration files, metadata, and installation scripts.

DPKG is responsible for installing, removing, inspecting, and managing individual Debian packages.

APT and DPKG work together:

* **APT** handles repositories, downloads packages, and resolves dependencies.
* **DPKG** performs the actual installation, configuration, and removal of `.deb` packages.

Understanding DPKG is useful when installing software manually, troubleshooting package installation problems, and inspecting packages installed on a Linux system.

# 🗁 DPKG vs APT

| Feature | DPKG | APT |
|---|---|---|
| Package format | `.deb` | `.deb` |
| Installs local packages | Yes | Yes |
| Downloads packages | No | Yes |
| Resolves dependencies | No | Yes |
| Manages repositories | No | Yes |
| Queries installed packages | Yes | Yes |
| Removes packages | Yes | Yes |

DPKG does not automatically download missing dependencies. If a package requires another package that is not installed, DPKG may report a dependency error.

APT is generally preferable for normal software installation because it resolves dependencies automatically.

# 🗁 Check the DPKG Version

Display the installed DPKG version:

```bash
dpkg --version
```

Display DPKG help:

```bash
dpkg --help
```

Display the manual:

```bash
man dpkg
```

# 🗁 List Installed Packages

Display all packages currently known to DPKG:

```bash
dpkg -l
```

The output includes package status, package name, version, architecture, and description.

Display only packages with the installed status:

```bash
dpkg -l | grep '^ii'
```

Search for a specific package:

```bash
dpkg -l firefox
```

Search for packages containing a keyword:

```bash
dpkg -l | grep -i firefox
```

The status columns provide useful information:

| Status | Meaning |
|---|---|
| `ii` | Package is installed and configured |
| `rc` | Package was removed, but configuration files remain |
| `un` | Package is not installed |
| `iU` | Package is unpacked but not configured |
| `iF` | Package configuration failed |

The exact status combinations depend on the package's current state.

# 🗁 Inspect Package Information

Display detailed information about an installed package:

```bash
dpkg -s firefox
```

Display package information using its exact name:

```bash
dpkg-query -s firefox
```

Display the installed package version:

```bash
dpkg-query -W -f='${Version}\n' firefox
```

Display package name and version:

```bash
dpkg-query -W -f='${Package} ${Version}\n' firefox
```

Display package architecture:

```bash
dpkg-query -W -f='${Architecture}\n' firefox
```

Replace `firefox` with the package name you want to inspect.

# 🗁 Find Which Package Owns a File

Use `dpkg -S` to identify which installed package owns a particular file.

```bash
dpkg -S /usr/bin/bash
```

Example output:

```text
bash: /usr/bin/bash
```

Search using a file path:

```bash
dpkg -S /usr/bin/python3
```

Search using a filename:

```bash
dpkg -S bash
```

This is useful when investigating executable files, shared libraries, and system configuration files.

# 🗁 List Files Installed by a Package

Display every file installed by a package:

```bash
dpkg -L bash
```

Display files belonging to another package:

```bash
dpkg -L firefox
```

Filter the results for a specific directory:

```bash
dpkg -L bash | grep '/bin/'
```

This helps locate executables, configuration files, documentation, and other package resources.

# 🗁 Download a DEB Package

DPKG does not download packages from repositories. You must obtain the `.deb` file separately.

You can download a package using a browser or a command-line download utility.

Example:

```bash
wget https://example.com/application.deb
```

The URL above is a placeholder. Replace it with the actual package download URL.

Check the downloaded file:

```bash
ls -lh application.deb
```

Inspect its package metadata:

```bash
dpkg-deb --info application.deb
```

# 🗁 Install a DEB Package

Install a local `.deb` package:

```bash
sudo dpkg -i application.deb
```

The `-i` option means install.

For example:

```bash
sudo dpkg -i google-chrome-stable_current_amd64.deb
```

If the package has missing dependencies, DPKG may leave it unpacked or unconfigured and report an error.

Resolve missing dependencies through APT:

```bash
sudo apt --fix-broken install
```

Then check the package status:

```bash
dpkg -s package-name
```

Replace `package-name` with the actual package name.

For routine installation of a local `.deb` package, APT can also be used:

```bash
sudo apt install ./application.deb
```

APT is usually more convenient because it can resolve dependencies automatically.

# 🗁 Reconfigure an Installed Package

Some packages require configuration after installation.

Reconfigure a package:

```bash
sudo dpkg-reconfigure package-name
```

Example:

```bash
sudo dpkg-reconfigure tzdata
```

This opens the configuration interface for the selected package when applicable.

Reconfigure all unpacked but unconfigured packages:

```bash
sudo dpkg --configure -a
```

The `--configure` operation runs the package configuration process.

# 🗁 Remove a Package

Remove an installed package while keeping its system-wide configuration files:

```bash
sudo dpkg -r package-name
```

Example:

```bash
sudo dpkg -r firefox
```

This removes the package but may leave configuration files behind.

# 🗁 Purge a Package

Remove a package and its package-managed configuration files:

```bash
sudo dpkg -P package-name
```

Example:

```bash
sudo dpkg -P firefox
```

The `-P` option means purge.

Purging does not necessarily remove files created manually by an application or user data stored outside the package-managed files.

# 🗁 Remove or Purge Multiple Packages

Remove multiple packages:

```bash
sudo dpkg -r package-one package-two
```

Purge multiple packages:

```bash
sudo dpkg -P package-one package-two
```

Always verify package names before removing software.

# 🗁 Inspect a DEB Package Before Installation

DPKG includes the `dpkg-deb` utility for inspecting and manipulating Debian package archives.

Display package information:

```bash
dpkg-deb --info application.deb
```

Display the package control information:

```bash
dpkg-deb --field application.deb
```

Display a specific metadata field:

```bash
dpkg-deb --field application.deb Package
```

Display the package version:

```bash
dpkg-deb --field application.deb Version
```

Display the package architecture:

```bash
dpkg-deb --field application.deb Architecture
```

List files contained in the package:

```bash
dpkg-deb --contents application.deb
```

These commands allow you to inspect a package without installing it.

# 🗁 Extract a DEB Package Without Installing It

Extract the contents of a `.deb` package:

```bash
dpkg-deb -x application.deb extracted/
```

Extract its control information:

```bash
dpkg-deb -e application.deb control/
```

The extracted package contains its filesystem contents, while the control directory contains package metadata and maintainer scripts.

You can inspect the extracted files:

```bash
ls -la extracted/
```

This is useful when examining package contents or recovering a particular file without installing the application.

# 🗁 Verify Package Integrity

Verify installed package files against information recorded by DPKG:

```bash
sudo dpkg -V
```

Verify a specific package:

```bash
sudo dpkg -V package-name
```

No output generally means that no discrepancies were detected by the checks performed.

Display package verification information:

```bash
dpkg --verify package-name
```

Verification is useful when investigating modified or missing package-managed files.

# 🗁 Check Package Installation State

Display the status of a package:

```bash
dpkg -s package-name
```

Check whether a package is installed:

```bash
dpkg-query -W -f='${Status}\n' package-name
```

A successfully installed package commonly reports:

```text
install ok installed
```

Check whether a package exists in the installed package database:

```bash
dpkg-query -W package-name
```

If the package is not known to DPKG, the command reports that it cannot find the package.

# 🗁 Find Packages That Are Not Fully Installed

List packages with unusual or incomplete states:

```bash
dpkg -l | grep -v '^ii'
```

Review package configuration problems:

```bash
sudo dpkg --audit
```

The audit command identifies partially installed packages and other package database inconsistencies.

Attempt to configure unpacked packages:

```bash
sudo dpkg --configure -a
```

Repair dependency problems using APT:

```bash
sudo apt --fix-broken install
```

# 🗁 Understand the DPKG Database

DPKG maintains package information and installation state on the local filesystem.

Important locations include:

| Path | Purpose |
|---|---|
| `/var/lib/dpkg/` | Main package database |
| `/var/lib/dpkg/status` | Installed package status information |
| `/var/lib/dpkg/info/` | Package-specific file lists and scripts |
| `/var/cache/apt/archives/` | Cached downloaded package archives |
| `/var/log/dpkg.log` | DPKG operation history |

Inspect the package database:

```bash
ls -lah /var/lib/dpkg/
```

Inspect package status information:

```bash
less /var/lib/dpkg/status
```

Inspect package-specific metadata:

```bash
ls -lah /var/lib/dpkg/info/
```

Do not manually edit or delete DPKG database files. Doing so can corrupt package management state.

# 🗁 Review DPKG Logs

DPKG records package operations in its log file.

Display recent entries:

```bash
sudo tail -n 50 /var/log/dpkg.log
```

Follow the log in real time:

```bash
sudo tail -f /var/log/dpkg.log
```

Search for installation operations:

```bash
grep ' install ' /var/log/dpkg.log
```

Search for package removal operations:

```bash
grep ' remove ' /var/log/dpkg.log
```

Search for a particular package:

```bash
grep 'firefox' /var/log/dpkg.log
```

Logs are useful for identifying when a package was installed, upgraded, or removed.

# 🗁 DPKG Architecture

Debian packages are built for specific processor architectures.

Display the system's native architecture:

```bash
dpkg --print-architecture
```

Display additional architectures enabled on the system:

```bash
dpkg --print-foreign-architectures
```

List architectures supported by the system's package configuration:

```bash
dpkg-architecture -L
```

For example, common architecture identifiers include:

| Architecture | Description |
|---|---|
| `amd64` | 64-bit x86 processors |
| `i386` | 32-bit x86 processors |
| `arm64` | 64-bit ARM processors |
| `armhf` | 32-bit ARM hard-float |

Inspect a package's architecture:

```bash
dpkg-deb --field application.deb Architecture
```

A package built for an incompatible architecture cannot normally be installed as a native package.

# 🗁 Multiarch Support

Multiarch allows a Debian-based system to install packages for multiple architectures when supported.

Display the native architecture:

```bash
dpkg --print-architecture
```

Enable an additional architecture:

```bash
sudo dpkg --add-architecture i386
```

Update package indexes after enabling it:

```bash
sudo apt update
```

List enabled foreign architectures:

```bash
dpkg --print-foreign-architectures
```

Remove an additional architecture after removing all packages belonging to it:

```bash
sudo dpkg --remove-architecture i386
```

Multiarch is commonly used when applications require libraries from another architecture, such as certain 32-bit applications running on 64-bit Linux.

# 🗁 Common DPKG Troubleshooting

### 🖆 Dependency Problems

**Problem:** DPKG reports that a package depends on another package that is not installed.

Repair the dependency state:

```bash
sudo apt --fix-broken install
```

Then configure pending packages:

```bash
sudo dpkg --configure -a
```

### 🖆 Package Is Unpacked but Not Configured

**Problem:** A package appears with the `iU` status.

Configure all unpacked packages:

```bash
sudo dpkg --configure -a
```

Check the package state again:

```bash
dpkg -s package-name
```

### 🖆 Package Configuration Failed

**Problem:** A package configuration script fails.

Inspect the package state:

```bash
dpkg -s package-name
```

Review recent package operations:

```bash
sudo tail -n 100 /var/log/dpkg.log
```

Try reconfiguring the package:

```bash
sudo dpkg-reconfigure package-name
```

If the failure is caused by missing dependencies, repair them through APT.

### 🖆 Package Is Already Installed

**Problem:** DPKG reports that the package is already installed.

Inspect its current version:

```bash
dpkg-query -W package-name
```

Reinstall the package if necessary:

```bash
sudo apt install --reinstall package-name
```

### 🖆 Corrupted or Inconsistent Package State

**Problem:** Package installation or removal repeatedly fails.

Run the package audit:

```bash
sudo dpkg --audit
```

Attempt to complete pending configurations:

```bash
sudo dpkg --configure -a
```

Repair dependencies:

```bash
sudo apt --fix-broken install
```

Review the DPKG log to identify the package or script causing the failure.

### 🖆 Package Cannot Be Found

**Problem:** DPKG cannot find the requested package.

Search the installed package database:

```bash
dpkg -l | grep -i keyword
```

If you are looking for a package available from repositories, use APT:

```bash
apt search keyword
```

DPKG only manages packages known to its local database; it does not search online repositories.

# 🗁 Useful DPKG Command Reference

| Command | Description |
|---|---|
| `dpkg --version` | Display DPKG version |
| `dpkg --help` | Display command help |
| `dpkg -l` | List packages |
| `dpkg -s package` | Show package status |
| `dpkg -L package` | List package files |
| `dpkg -S file` | Find the owner of a file |
| `dpkg -i file.deb` | Install a DEB package |
| `dpkg -r package` | Remove a package |
| `dpkg -P package` | Purge a package |
| `dpkg --configure -a` | Configure pending packages |
| `dpkg --audit` | Audit package database |
| `dpkg -V package` | Verify package files |
| `dpkg --print-architecture` | Display native architecture |
| `dpkg-deb --info file.deb` | Inspect a DEB package |
| `dpkg-deb --contents file.deb` | List archive contents |
| `dpkg-deb -x file.deb directory/` | Extract package contents |

# 🗁 Practical Exercises

**Exercise 1: Inspect Installed Packages**

1. Display all installed packages.
2. Search for the `bash` package.
3. Display its installed version.
4. Display its architecture.
5. List files installed by the package.

**Exercise 2: Inspect a DEB Archive**

1. Download a trusted `.deb` package.
2. Inspect its metadata using `dpkg-deb`.
3. Display its architecture.
4. List its archive contents.
5. Extract its files into a temporary directory.
6. Inspect the extracted directory.

**Exercise 3: Install and Remove a Package**

1. Choose a small application available as a local `.deb` package.
2. Install it using DPKG.
3. Check its installation status.
4. Find its executable location.
5. Remove it using DPKG.
6. Check whether its configuration files remain.
7. Purge it if complete package-managed configuration removal is required.

**Exercise 4: Investigate Package History**

1. Open `/var/log/dpkg.log`.
2. Find a recent installation operation.
3. Identify the package name and version.
4. Find a recent removal operation.
5. Explain how the log helps diagnose package management problems.

# 🗁 Knowledge Check

1. What is the main responsibility of DPKG?
2. What is the difference between DPKG and APT?
3. Which command installs a local `.deb` package?
4. Why does DPKG not automatically resolve dependencies?
5. What is the difference between `dpkg -r` and `dpkg -P`?
6. Which command lists all files installed by a package?
7. How can you identify the package that owns a system file?
8. What does the `iU` package status indicate?
9. Which command configures all unpacked but unconfigured packages?
10. Where does DPKG store its package operation history?

# 🗁 Key Takeaways

* DPKG is the low-level package manager used by Debian-based Linux distributions.
* It manages packages distributed in `.deb` format.
* APT uses DPKG to perform package installation and removal operations.
* DPKG does not automatically download or resolve missing dependencies.
* `dpkg -i` installs a local package.
* `dpkg -r` removes a package, while `dpkg -P` purges package-managed configuration files.
* `dpkg -L` lists package files, and `dpkg -S` identifies file ownership.
* `dpkg-deb` provides tools for inspecting and extracting package archives.
* `/var/lib/dpkg/` contains the package database.
* `/var/log/dpkg.log` records package management operations.

# 🗁 Further Reading

* [Debian DPKG Documentation](https://www.dpkg.org/)
* [Debian Package Management Guide](https://www.debian.org/doc/manuals/debian-reference/ch02.en.html)
* [Ubuntu Community Help Wiki — Package Management](https://help.ubuntu.com/community/PackageManagement)
* [Ubuntu Manpage — dpkg](https://manpages.ubuntu.com/manpages/)
