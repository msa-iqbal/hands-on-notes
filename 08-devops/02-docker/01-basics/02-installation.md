# Docker Installation

Docker installation involves setting up the Docker Engine, Docker CLI, container runtime, and supporting components required to build and run containers.

Docker provides different installation methods depending on the operating system.

The two main installation options are:

* **Docker Engine:** A standalone container platform commonly used on Linux servers.
* **Docker Desktop:** A desktop application that includes Docker Engine, Docker CLI, Docker Compose, and additional development tools.

This chapter explains how to install Docker on Linux, Windows, and macOS, configure the Docker service, and verify the installation.

# 🗁 Docker Installation Components

A typical Docker installation includes the following components:

| Component | Purpose |
|---|---|
| Docker Engine | Builds and runs containers. |
| Docker CLI | Provides commands to manage Docker. |
| Docker Daemon | Manages Docker resources. |
| containerd | Manages container lifecycle operations. |
| runc | Creates and runs containers using operating-system features. |
| Docker Buildx | Provides advanced image-building capabilities. |
| Docker Compose | Defines and manages multi-container applications. |

# 🗁 Installation Methods

Choose an installation method based on your environment.

| Environment | Recommended Installation |
|---|---|
| Ubuntu Server | Docker Engine |
| Debian Server | Docker Engine |
| Fedora Server | Docker Engine |
| Windows Desktop | Docker Desktop with WSL 2 |
| macOS | Docker Desktop |
| Linux Desktop | Docker Engine or Docker Desktop |

Docker Engine is generally suitable for Linux servers without a graphical desktop environment.

Docker Desktop is convenient for local application development.

# 🗁 System Requirements

Before installing Docker, verify that your system meets the relevant requirements.

### 🖆 Linux Requirements

Typical requirements include:

* A supported Linux distribution.
* A compatible 64-bit processor architecture.
* A supported Linux kernel.
* Sufficient memory and disk space.
* Administrative privileges for installation.
* Package manager access to the required repositories.

Check operating system information:

```bash
cat /etc/os-release
```

Check processor architecture:

```bash
uname -m
```

Check kernel version:

```bash
uname -r
```

Check available memory:

```bash
free -h
```

Check available disk space:

```bash
df -h
```

### 🖆 Windows Requirements

Docker Desktop on Windows requires a supported Windows version and an appropriate virtualization environment.

Important requirements include:

* Supported Windows 10 or Windows 11 editions and builds.
* WSL 2 support for the recommended Linux-container workflow.
* Hardware virtualization enabled.
* Sufficient memory and disk space.
* Administrative privileges for installation and configuration.

Check Windows version using PowerShell:

```powershell
winver
```

Check WSL status:

```powershell
wsl --status
```

Check installed WSL distributions:

```powershell
wsl --list --verbose
```

### 🖆 macOS Requirements

Docker Desktop for macOS requires:

* A supported macOS release.
* Compatible Intel or Apple Silicon hardware.
* Sufficient memory and disk space.
* Permission to install and run desktop applications.

Choose the installer matching your processor architecture.

# 🗁 Install Docker Engine on Ubuntu

Docker Engine can be installed through Docker's official APT repository.

The following procedure is suitable for supported Ubuntu releases.

### 🖆 Step 1: Update Package Information

```bash
sudo apt update
```

Upgrade installed packages if appropriate:

```bash
sudo apt upgrade
```

### 🖆 Step 2: Remove Conflicting Packages

Older or distribution-provided Docker packages may conflict with Docker's official packages.

Remove common conflicting packages if they are installed:

```bash
sudo apt remove \
  docker.io \
  docker-compose \
  docker-compose-v2 \
  docker-doc \
  docker-buildx \
  podman-docker \
  containerd \
  runc
```

Removing these packages does not automatically remove Docker data stored in `/var/lib/docker/`.

### 🖆 Step 3: Install Required Packages

```bash
sudo apt install ca-certificates curl
```

These packages provide certificate management and HTTP download functionality.

### 🖆 Step 4: Add Docker's Official GPG Key

Create the keyring directory:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's official signing key:

```bash
sudo curl -fsSL \
  https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
```

Set readable permissions:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 🖆 Step 5: Add the Docker APT Repository

Create the repository configuration:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Update package information:

```bash
sudo apt update
```

### 🖆 Step 6: Install Docker Engine

Install the official Docker packages:

```bash
sudo apt install \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Installed components include:

* Docker Engine.
* Docker CLI.
* containerd.
* Docker Buildx.
* Docker Compose plugin.

### 🖆 Step 7: Verify the Docker Service

Check the Docker service:

```bash
sudo systemctl status docker
```

If Docker is not running, start it:

```bash
sudo systemctl start docker
```

Enable Docker to start automatically during system boot:

```bash
sudo systemctl enable docker
```

### 🖆 Step 8: Run a Test Container

```bash
sudo docker run hello-world
```

Docker downloads the test image if it is not available locally, creates a container, and executes it.

A successful execution displays a confirmation message.

# 🗁 Install Docker Engine on Debian

Docker Engine can also be installed through Docker's official APT repository on supported Debian releases.

### 🖆 Step 1: Update the System

```bash
sudo apt update
```

### 🖆 Step 2: Remove Conflicting Packages

```bash
sudo apt remove \
  docker.io \
  docker-compose \
  docker-doc \
  docker-buildx \
  podman-docker \
  containerd \
  runc
```

### 🖆 Step 3: Install Required Packages

```bash
sudo apt install ca-certificates curl
```

### 🖆 Step 4: Add Docker's GPG Key

```bash
sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL \
  https://download.docker.com/linux/debian/gpg \
  -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 🖆 Step 5: Configure the Repository

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

Update package information:

```bash
sudo apt update
```

### 🖆 Step 6: Install Docker

```bash
sudo apt install \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

### 🖆 Step 7: Verify Installation

```bash
sudo systemctl status docker

sudo docker run hello-world
```

# 🗁 Install Docker Engine on Fedora

Fedora uses the DNF package manager.

### 🖆 Step 1: Remove Conflicting Packages

```bash
sudo dnf remove \
  docker \
  docker-client \
  docker-client-latest \
  docker-common \
  docker-latest \
  docker-latest-logrotate \
  docker-logrotate \
  docker-selinux \
  docker-engine \
  podman \
  runc
```

Review the proposed package removal before confirming.

### 🖆 Step 2: Install Repository Management Tools

```bash
sudo dnf -y install dnf-plugins-core
```

### 🖆 Step 3: Add Docker Repository

```bash
sudo dnf config-manager \
  --add-repo \
  https://download.docker.com/linux/fedora/docker-ce.repo
```

### 🖆 Step 4: Install Docker Packages

```bash
sudo dnf install \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

### 🖆 Step 5: Start Docker

```bash
sudo systemctl enable --now docker
```

### 🖆 Step 6: Verify Installation

```bash
sudo docker run hello-world
```

# 🗁 Install Docker Desktop on Windows

Docker Desktop provides a graphical interface and Docker development environment for Windows.

The recommended setup uses the WSL 2 backend for Linux containers.

### 🖆 Step 1: Enable Hardware Virtualization

Ensure virtualization is enabled in the computer's firmware settings.

Common virtualization technologies include:

* Intel VT-x.
* AMD-V.

Check virtualization status in Windows Task Manager under the CPU performance section.

### 🖆 Step 2: Install or Update WSL

Open PowerShell as Administrator:

```powershell
wsl --install
```

Update WSL:

```powershell
wsl --update
```

Check WSL status:

```powershell
wsl --status
```

List installed distributions:

```powershell
wsl --list --verbose
```

A distribution intended for the Docker development environment should use WSL version 2.

If an existing distribution uses WSL 1, convert it:

```powershell
wsl --set-version Ubuntu 2
```

Replace `Ubuntu` with the actual distribution name.

### 🖆 Step 3: Download Docker Desktop

Open the official Docker Desktop download page:

<https://docs.docker.com/get-docker/desktop/>

Select the Windows installer that matches your processor architecture.

### 🖆 Step 4: Install Docker Desktop

1. Run the downloaded installer.
2. Follow the installation instructions.
3. Select the WSL 2 backend when offered.
4. Complete installation.
5. Restart Windows if required.

### 🖆 Step 5: Start Docker Desktop

Open Docker Desktop from the Windows Start menu.

Wait until Docker Engine reports that it is running.

### 🖆 Step 6: Configure WSL Integration

Open Docker Desktop settings.

Navigate to:

```text
Settings
  -> Resources
  -> WSL Integration
```

Enable integration for the Linux distribution you intend to use.

Apply the settings and restart Docker Desktop if necessary.

### 🖆 Step 7: Verify Installation

Open PowerShell or the integrated Linux terminal:

```powershell
docker version
```

Run a test container:

```powershell
docker run hello-world
```

# 🗁 Install Docker Desktop on macOS

Docker Desktop provides Docker Engine and development tools for macOS.

### 🖆 Step 1: Identify Processor Architecture

Open Terminal:

```bash
uname -m
```

Common results:

| Output | Architecture |
|---|---|
| `arm64` | Apple Silicon |
| `x86_64` | Intel |

### 🖆 Step 2: Download Docker Desktop

Visit the official Docker Desktop download page:

<https://docs.docker.com/get-docker/desktop/>

Choose the appropriate installer for Intel or Apple Silicon.

### 🖆 Step 3: Install Docker Desktop

1. Open the downloaded DMG file.
2. Drag Docker into the Applications folder.
3. Open Docker from Applications.
4. Accept the required terms.
5. Complete the initial setup.

### 🖆 Step 4: Start Docker

Wait until Docker Desktop indicates that the Docker Engine is running.

### 🖆 Step 5: Verify Installation

Open Terminal:

```bash
docker version
```

Run the test container:

```bash
docker run hello-world
```

# 🗁 Docker Service Management on Linux

On Linux systems using systemd, Docker Engine is commonly managed through `systemctl`.

### 🖆 Check Docker Status

```bash
sudo systemctl status docker
```

### 🖆 Start Docker

```bash
sudo systemctl start docker
```

### 🖆 Stop Docker

```bash
sudo systemctl stop docker
```

### 🖆 Restart Docker

```bash
sudo systemctl restart docker
```

### 🖆 Enable Docker at Boot

```bash
sudo systemctl enable docker
```

### 🖆 Disable Docker at Boot

```bash
sudo systemctl disable docker
```

### 🖆 Check containerd Status

```bash
sudo systemctl status containerd
```

# 🗁 Configure Docker for Non-Root Users

On Linux, Docker commands normally require root privileges or access to the Docker daemon socket.

The Docker group allows users to execute Docker commands without adding `sudo` to every command.

### 🖆 Step 1: Create the Docker Group

```bash
sudo groupadd docker
```

If the group already exists, the command may report that it already exists.

### 🖆 Step 2: Add Your User to the Group

```bash
sudo usermod -aG docker "$USER"
```

### 🖆 Step 3: Apply Group Membership

Log out and log back in, or execute:

```bash
newgrp docker
```

### 🖆 Step 4: Verify Access

```bash
docker run hello-world
```

If the command succeeds without `sudo`, group access is working.

**Important:** Membership in the Docker group effectively grants root-level privileges on a conventional rootful Docker Engine installation. Grant access only to trusted users. Rootless Docker is an alternative when a stronger separation from host-root privileges is required.

# 🗁 Docker Installation Verification

After installation, verify the major Docker components.

### 🖆 Check Docker Version

```bash
docker --version
```

Displays the installed Docker CLI version.

### 🖆 Check Client and Server Versions

```bash
docker version
```

Displays both client and server information.

### 🖆 Check Docker System Information

```bash
docker info
```

Displays information about the Docker daemon, containers, images, storage driver, and runtime environment.

### 🖆 Check Docker Compose Version

```bash
docker compose version
```

Displays the Docker Compose plugin version.

### 🖆 Check Docker Buildx Version

```bash
docker buildx version
```

Displays the Docker Buildx version.

### 🖆 Run a Test Container

```bash
docker run hello-world
```

Confirms that the Docker CLI can communicate with the daemon and run a container.

### 🖆 Inspect Running Containers

```bash
docker ps
```

### 🖆 Inspect Downloaded Images

```bash
docker images
```

# 🗁 Docker Installation Workflow

```mermaid
flowchart TD
    A["Identify Operating System"] --> B["Check System Requirements"]
    B --> C["Choose Installation Method"]
    C --> D["Install Docker Packages"]
    D --> E["Configure Docker Service"]
    E --> F["Start Docker Engine"]
    F --> G["Verify Docker Version"]
    G --> H["Run hello-world"]
    H --> I["Installation Successful"]
```

# 🗁 Common Installation Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Docker command not found | Docker CLI is not installed or unavailable in PATH. | Install the Docker CLI and verify PATH. |
| Cannot connect to Docker daemon | Docker service is stopped or inaccessible. | Start Docker and inspect service status. |
| Permission denied | Current user lacks access to the Docker socket. | Use `sudo`, configure access, or use rootless mode. |
| Package not found | Repository configuration is incorrect. | Verify the distribution codename and repository. |
| GPG signature error | Missing or incorrectly configured signing key. | Reconfigure the official repository key. |
| Container fails to start | Image or application configuration problem. | Inspect container logs and exit status. |
| Virtualization unavailable | Hardware virtualization is disabled or unsupported. | Check firmware and virtualization configuration. |
| WSL integration unavailable | WSL 2 is missing or not configured. | Update WSL and enable distribution integration. |
| Insufficient disk space | Docker storage has consumed available space. | Inspect images, containers, and volumes. |

### 🖆 Diagnose Docker Service Problems

Check service status:

```bash
sudo systemctl status docker
```

View recent service logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Follow logs continuously:

```bash
sudo journalctl -u docker -f
```

### 🖆 Diagnose Docker Socket Permissions

Check Docker socket permissions:

```bash
ls -l /var/run/docker.sock
```

Check current group membership:

```bash
groups
```

Check whether the Docker daemon is listening:

```bash
sudo systemctl is-active docker
```

# 🗁 Docker Updates and Maintenance

Keep Docker components updated through the package manager or Docker Desktop update mechanism.

### 🖆 Update Docker on Ubuntu

```bash
sudo apt update

sudo apt upgrade
```

### 🖆 Update Docker on Debian

```bash
sudo apt update

sudo apt upgrade
```

### 🖆 Update Docker on Fedora

```bash
sudo dnf upgrade
```

### 🖆 Verify Updated Versions

```bash
docker version

docker compose version

docker buildx version
```

For production environments, use controlled version updates and test upgrades before applying them to critical systems.

# 🗁 Installation Best Practices

* Use Docker's official installation documentation.
* Select the correct package repository for your Linux distribution.
* Verify processor architecture before downloading installers.
* Keep Docker Engine and supporting components updated.
* Use Docker Desktop for convenient desktop development.
* Prefer Docker Engine for Linux servers without a desktop environment.
* Avoid convenience installation scripts in production environments.
* Restrict access to the Docker daemon.
* Understand the security implications of Docker group membership.
* Verify the installation with a test container.
* Monitor Docker storage consumption.
* Maintain a controlled update strategy.

# 🗁 Practice Exercises

1. Identify your operating system and processor architecture.
2. Check your kernel version and available memory.
3. Install Docker Engine on Ubuntu or Debian using the official repository.
4. Install Docker Desktop on Windows using WSL 2.
5. Install Docker Desktop on macOS using the correct processor architecture.
6. Verify the Docker CLI and daemon versions.
7. Check Docker service status using `systemctl`.
8. Configure Docker to start automatically during Linux boot.
9. Run the `hello-world` container.
10. Configure Docker access for a non-root Linux user.
11. Inspect Docker service logs using `journalctl`.
12. Explain the difference between Docker Engine and Docker Desktop.
13. Explain why Docker group membership has security implications.
14. Identify three common Docker installation problems and their solutions.

# 🗁 Key Takeaways

* Docker Engine is commonly used on Linux servers.
* Docker Desktop provides a convenient development environment for Windows, macOS, and supported Linux distributions.
* Linux installations can use official package repositories.
* Windows installations commonly use WSL 2 for Linux containers.
* macOS installations use Docker Desktop.
* Docker service management on systemd-based Linux systems uses `systemctl`.
* The `hello-world` container provides a basic installation test.
* Docker group membership provides powerful access to the Docker daemon.
* Regular updates and installation verification are important for reliable Docker operations.

# 🗁 Official Documentation

* [Docker Engine Installation](https://docs.docker.com/engine/install/)
* [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
* [Docker Engine on Debian](https://docs.docker.com/engine/install/debian/)
* [Docker Engine on Fedora](https://docs.docker.com/engine/install/fedora/)
* [Docker Desktop Installation](https://docs.docker.com/get-docker/desktop/)
* [Docker Post-Installation Steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/)
