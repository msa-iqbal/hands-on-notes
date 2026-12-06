# Terraform Installation

Terraform is a command-line infrastructure-as-code (IaC) tool developed by HashiCorp. It allows you to define, provision, and manage infrastructure using declarative configuration files.

Before using Terraform, you need to install its CLI on your development machine or automation environment.

Terraform supports multiple operating systems:

* Windows
* Linux
* macOS
* FreeBSD
* Other supported platforms

# 🗁 Installation Methods

Terraform can be installed using several methods:

* Official precompiled binaries
* Operating-system package managers
* HashiCorp repositories
* Package managers such as Homebrew and Chocolatey

For consistent environments, prefer installing Terraform through a package manager or a controlled binary distribution process.

# 🗁 Windows Installation

### 🖆 Using Chocolatey

If Chocolatey is installed, open PowerShell as an administrator and execute:

```powershell
choco install terraform
```

Verify the installation:

```powershell
terraform version
```

Upgrade Terraform:

```powershell
choco upgrade terraform
```

### 🖆 Using Winget

On supported Windows installations:

```powershell
winget install Hashicorp.Terraform
```

Verify:

```powershell
terraform version
```

### 🖆 Manual Installation

1. Visit the official Terraform downloads page.
2. Select the Windows architecture matching your system.
3. Download the ZIP archive.
4. Extract `terraform.exe`.
5. Move it into a directory included in your system PATH.
6. Open a new terminal.

Verify:

```powershell
terraform version
```

If Windows cannot find the command, check whether the installation directory is included in the PATH environment variable.

# 🗁 Linux Installation

HashiCorp provides official Linux packages through distribution-specific repositories.

### 🖆 Ubuntu and Debian

Install the required utilities:

```bash
sudo apt-get update
sudo apt-get install -y gnupg software-properties-common
```

Add the HashiCorp repository signing key:

```bash
wget -O- https://apt.releases.hashicorp.com/gpg \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```

Add the repository:

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com \
$(. /etc/os-release && echo "$VERSION_CODENAME") main" \
| sudo tee /etc/apt/sources.list.d/hashicorp.list
```

Install Terraform:

```bash
sudo apt-get update
sudo apt-get install terraform
```

Verify:

```bash
terraform version
```

### 🖆 Fedora and RHEL-Based Distributions

Configure the HashiCorp repository using the official repository instructions for your distribution.

Then install Terraform:

```bash
sudo dnf install terraform
```

Verify:

```bash
terraform version
```

Package names and repository configuration can vary between distributions.

# 🗁 macOS Installation

### 🖆 Using Homebrew

Install Terraform:

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

Verify:

```bash
terraform version
```

Upgrade:

```bash
brew upgrade hashicorp/tap/terraform
```

# 🗁 Installing from the Official Binary

The official Terraform binary is useful when you need a specific version or want to manage installations manually.

General installation process:

1. Identify your operating system and CPU architecture.
2. Download the appropriate Terraform archive from HashiCorp.
3. Verify the downloaded archive's checksum or signature using HashiCorp's published verification information.
4. Extract the executable.
5. Place it in a directory included in PATH.
6. Run the version command.

Example Linux extraction:

```bash
unzip terraform_<VERSION>_linux_amd64.zip
```

Move the executable:

```bash
sudo install terraform /usr/local/bin/terraform
```

Verify:

```bash
terraform version
```

Replace `<VERSION>` with the version included in the downloaded archive.

# 🗁 Verify the Installation

Run:

```bash
terraform version
```

Example output:

```text
Terraform v1.x.x
on linux_amd64
```

The exact version and platform information depend on your installation.

Check the executable location on Linux and macOS:

```bash
which terraform
```

On Windows:

```powershell
where.exe terraform
```

These commands help determine which executable your shell is using.

# 🗁 Terraform Command Availability

If the terminal reports that Terraform is not recognized, check the following:

* Terraform is installed successfully.
* The executable exists in the expected directory.
* The directory is included in the PATH environment variable.
* The terminal was restarted after changing PATH.
* No conflicting Terraform executable appears earlier in PATH.

On Linux and macOS, inspect PATH:

```bash
echo "$PATH"
```

On PowerShell:

```powershell
$env:Path
```

# 🗁 Managing Terraform Versions

Different projects may require different Terraform versions.

For example:

* A production project may use a tested version.
* A development project may evaluate a newer version.
* An older project may depend on compatibility with a previous release.

A version manager can simplify switching between installations.

Another approach is to use version-controlled development environments or CI/CD images with an explicitly pinned Terraform version.

Avoid relying on an unspecified latest version in production automation.

# 🗁 Terraform Version Constraints

Terraform projects can declare compatible Terraform versions in configuration.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
}
```

This constraint allows compatible Terraform versions within the specified range.

For reproducible infrastructure workflows, select and test a specific version rather than allowing uncontrolled upgrades.

# 🗁 Terraform Installation in Docker

Terraform can also run inside a Docker container.

Example:

```bash
docker run --rm hashicorp/terraform version
```

For repeatable automation, pin the image version:

```bash
docker run --rm hashicorp/terraform:<VERSION> version
```

A mounted working directory can be used to run Terraform against local configuration files:

```bash
docker run --rm \
  -v "$PWD:/workspace" \
  -w /workspace \
  hashicorp/terraform:<VERSION> init
```

On Windows, volume mount paths may need adjustment depending on the terminal and Docker environment.

# 🗁 Installation Verification Workflow

```mermaid
flowchart TD
    A["Identify Operating System"] --> B["Choose Installation Method"]
    B --> C["Download or Install Terraform"]
    C --> D["Configure PATH"]
    D --> E["Open Terminal"]
    E --> F["Run terraform version"]
    F --> G{"Command Works?"}
    G -->|Yes| H["Installation Complete"]
    G -->|No| I["Check PATH and Executable"]
    I --> E
```

# 🗁 Best Practices

* Install Terraform from official HashiCorp distribution channels.
* Verify binary checksums or signatures when installing manually.
* Pin Terraform versions in development and automation environments.
* Keep local and CI/CD Terraform versions consistent.
* Avoid placing executable binaries in temporary directories.
* Use version control for infrastructure configuration, not downloaded executables.
* Upgrade deliberately and test infrastructure plans before production use.
* Document the required Terraform version for each project.

# 🗁 Common Installation Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Command not found | PATH is not configured | Add the executable directory to PATH |
| Permission denied | Insufficient execution permissions | Correct file permissions or installation location |
| Unsupported architecture | Incorrect binary downloaded | Select the correct OS and CPU architecture |
| Package unavailable | Repository not configured | Configure the official package repository |
| Unexpected version | Multiple installations | Inspect PATH and executable location |
| CI/CD version mismatch | Different installation sources | Pin a consistent Terraform version |

# 🗁 Quick Reference

| Task | Command |
|---|---|
| Check version | `terraform version` |
| Locate executable (Linux/macOS) | `which terraform` |
| Locate executable (Windows) | `where.exe terraform` |
| Install on Ubuntu/Debian | `sudo apt-get install terraform` |
| Install on macOS | `brew install hashicorp/tap/terraform` |
| Install on Windows | `choco install terraform` |
| Run Docker version | `docker run --rm hashicorp/terraform version` |

# 🗁 Summary

Terraform installation is the first practical step toward managing infrastructure as code.

After installation, verify the executable, configure PATH when necessary, and establish a consistent Terraform version across development and automation environments.

The next topic introduces Terraform providers, which connect Terraform configurations to infrastructure platforms and external services.
