# NGINX Installation

Installing NGINX is the first practical step toward building a web server, reverse proxy, or load-balancing infrastructure.

NGINX can be installed using Linux package managers, official repositories, source compilation, or container images. For most production environments, installing a maintained package from the operating system or official NGINX repository is the simplest approach.

This document covers installation methods, service management, firewall configuration, verification, and initial operational checks.

# 🗁 Learning Objectives

By completing this document, you will understand how to:

* Install NGINX on Debian-based and RHEL-based Linux systems.
* Understand package repositories and installation sources.
* Start, stop, restart, and reload NGINX.
* Enable NGINX at system startup.
* Verify that NGINX is running correctly.
* Configure firewall access for HTTP and HTTPS.
* Identify important installation directories.
* Perform basic installation troubleshooting.

# 🗁 System Requirements

NGINX can run on relatively modest hardware.

Typical requirements depend on workload, traffic, enabled modules, and operating system.

| Component | Requirement |
|---|---|
| Operating System | Linux, Windows, or supported Unix-like system |
| CPU | One or more CPU cores |
| Memory | Depends on workload |
| Storage | Space for binaries, configuration, logs, and website files |
| Network | Access to required package repositories |
| Permissions | Administrative privileges for system installation |

For production environments, also consider:

* Expected concurrent connections.
* TLS encryption overhead.
* Reverse proxy traffic volume.
* Logging and retention requirements.
* Available network bandwidth.
* Operating system support lifecycle.

# 🗁 Identify the Linux Distribution

Before installation, identify the operating system.

Display distribution information:

```bash
cat /etc/os-release
```

Display the kernel version:

```bash
uname -r
```

Display system architecture:

```bash
uname -m
```

Check available disk space:

```bash
df -h
```

These commands help determine which package manager and repository configuration to use.

# 🗁 Installation on Ubuntu and Debian

Ubuntu and Debian provide NGINX through their APT package repositories.

Update package indexes:

```bash
sudo apt update
```

Install NGINX:

```bash
sudo apt install nginx
```

Verify the installed version:

```bash
nginx -v
```

Display detailed build information:

```bash
nginx -V
```

Check package information:

```bash
apt show nginx
```

Check the installed package:

```bash
dpkg -l nginx
```

The distribution repository normally provides a package maintained for that operating system release.

# 🗁 Installation on Fedora

Fedora uses DNF for package management.

Update package metadata:

```bash
sudo dnf check-update
```

Install NGINX:

```bash
sudo dnf install nginx
```

Verify installation:

```bash
nginx -v
```

Inspect package information:

```bash
dnf info nginx
```

Check installed package details:

```bash
rpm -qi nginx
```

# 🗁 Installation on RHEL and Rocky Linux

Red Hat Enterprise Linux and compatible distributions commonly use DNF.

Install NGINX:

```bash
sudo dnf install nginx
```

On systems using older package-management workflows, YUM may also be available:

```bash
sudo yum install nginx
```

Verify installation:

```bash
nginx -v
```

Check package details:

```bash
rpm -qi nginx
```

Repository availability can depend on the operating system release and enabled repositories.

# 🗁 Installation on Arch Linux

Arch Linux uses Pacman.

Synchronize package databases and install NGINX:

```bash
sudo pacman -Syu nginx
```

Verify installation:

```bash
nginx -v
```

Inspect package information:

```bash
pacman -Qi nginx
```

# 🗁 Installation Using the Official NGINX Repository

Some environments require newer NGINX packages or specific package-release channels.

NGINX provides official repositories for supported operating systems.

Official documentation:

<https://nginx.org/en/linux_packages.html>

Before adding a repository:

1. Identify the exact operating system and release.
2. Check whether the release is supported.
3. Follow the repository instructions for that distribution.
4. Configure the repository signing key.
5. Install the required package.
6. Verify the package version and repository origin.

Avoid mixing packages from incompatible repositories because package conflicts can affect upgrades and dependencies.

# 🗁 NGINX Open Source and NGINX Plus

NGINX has two major product editions.

| Edition | Description |
|---|---|
| NGINX Open Source | Free, open-source web server and reverse proxy |
| NGINX Plus | Commercial edition with additional enterprise capabilities and support |

NGINX Open Source is sufficient for many web hosting, reverse proxy, and load-balancing use cases.

NGINX Plus provides additional capabilities such as advanced monitoring, enterprise support, and enhanced load-balancing features.

# 🗁 Start the NGINX Service

After installation, start the service:

```bash
sudo systemctl start nginx
```

Check service status:

```bash
sudo systemctl status nginx
```

A successfully started service should report:

```text
Active: active (running)
```

Check whether the service is active:

```bash
sudo systemctl is-active nginx
```

# 🗁 Enable NGINX at System Startup

Enable NGINX to start automatically during system boot:

```bash
sudo systemctl enable nginx
```

Enable and start it immediately:

```bash
sudo systemctl enable --now nginx
```

Check whether automatic startup is enabled:

```bash
sudo systemctl is-enabled nginx
```

This is important for production servers because the web server should normally recover automatically after a system reboot.

# 🗁 NGINX Service Management

NGINX is managed through systemd on most modern Linux distributions.

| Operation | Command |
|---|---|
| Start | `sudo systemctl start nginx` |
| Stop | `sudo systemctl stop nginx` |
| Restart | `sudo systemctl restart nginx` |
| Reload | `sudo systemctl reload nginx` |
| Enable | `sudo systemctl enable nginx` |
| Disable | `sudo systemctl disable nginx` |
| Status | `sudo systemctl status nginx` |
| Check active state | `sudo systemctl is-active nginx` |

**Restart vs Reload**

A restart stops and starts the service. Existing connections may be interrupted.

A reload applies configuration changes without performing a full service restart. NGINX validates and applies the new configuration while allowing existing workers to finish their current work.

For routine configuration changes, prefer:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

# 🗁 Verify the NGINX Installation

Check the NGINX version:

```bash
nginx -v
```

Validate the configuration:

```bash
sudo nginx -t
```

Display the complete effective configuration:

```bash
sudo nginx -T
```

Check listening TCP ports:

```bash
sudo ss -lntp
```

Filter for port 80:

```bash
sudo ss -lntp | grep ':80'
```

Check the running processes:

```bash
ps aux | grep '[n]ginx'
```

A normal master-worker installation typically displays one master process and one or more worker processes.

# 🗁 Test NGINX Locally

Use `curl` to send an HTTP request to the local server:

```bash
curl -I http://localhost
```

The response should contain an HTTP status such as:

```text
HTTP/1.1 200 OK
Server: nginx
```

The exact headers and response status depend on the active configuration.

Request the full response:

```bash
curl http://localhost
```

Test the server using its loopback address:

```bash
curl -I http://127.0.0.1
```

If the server responds successfully, NGINX is accepting HTTP requests locally.

# 🗁 Configure Firewall Access

A running NGINX service does not automatically mean that remote clients can access it.

The firewall must allow the required network traffic.

Common ports:

| Port | Protocol | Purpose |
|---|---|---|
| 80 | TCP | HTTP |
| 443 | TCP | HTTPS |

**UFW on Ubuntu**

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Allow both using the NGINX application profile:

```bash
sudo ufw app list
sudo ufw allow 'Nginx Full'
```

Check firewall status:

```bash
sudo ufw status
```

**Firewalld on Fedora and RHEL-based systems**

Allow HTTP:

```bash
sudo firewall-cmd --permanent --add-service=http
```

Allow HTTPS:

```bash
sudo firewall-cmd --permanent --add-service=https
```

Apply changes:

```bash
sudo firewall-cmd --reload
```

Check active firewall rules:

```bash
sudo firewall-cmd --list-all
```

For cloud servers, also check the provider's security groups, network ACLs, and other external firewall controls.

# 🗁 Important Installation Directories

The locations of NGINX files depend on the operating system and package.

Common paths on Debian-based systems:

| Path | Purpose |
|---|---|
| `/etc/nginx/` | Main configuration directory |
| `/etc/nginx/nginx.conf` | Main configuration file |
| `/etc/nginx/conf.d/` | Additional configuration |
| `/etc/nginx/sites-available/` | Available website configurations |
| `/etc/nginx/sites-enabled/` | Enabled website configurations |
| `/var/www/html/` | Common default website root |
| `/var/log/nginx/` | Access and error logs |
| `/usr/sbin/nginx` | NGINX executable |

Common paths on some RHEL-based systems:

| Path | Purpose |
|---|---|
| `/etc/nginx/` | Main configuration directory |
| `/etc/nginx/nginx.conf` | Main configuration file |
| `/etc/nginx/conf.d/` | Additional configuration |
| `/usr/share/nginx/html/` | Common default website root |
| `/var/log/nginx/` | Log directory |
| `/usr/sbin/nginx` | NGINX executable |

Find the installed executable:

```bash
command -v nginx
```

Find package-owned files on Debian-based systems:

```bash
dpkg -L nginx
```

Find package-owned files on RPM-based systems:

```bash
rpm -ql nginx
```

# 🗁 Inspect the Default Website

Many package installations provide a default website.

Open the server locally:

```bash
curl http://localhost
```

From another machine, access:

```text
http://SERVER_IP
```

If a browser displays the default NGINX welcome page, the web server is serving its default content.

The default page location varies by distribution and package configuration.

# 🗁 Run NGINX in Docker

NGINX can also be installed and tested without modifying the host operating system.

Pull the official image:

```bash
docker pull nginx
```

Start a container:

```bash
docker run -d \
  --name nginx-server \
  -p 8080:80 \
  nginx
```

Check the container:

```bash
docker ps
```

Test the server:

```bash
curl -I http://localhost:8080
```

View container logs:

```bash
docker logs nginx-server
```

Stop the container:

```bash
docker stop nginx-server
```

Remove the container:

```bash
docker rm nginx-server
```

This method is useful for development, testing, and learning containerized web server deployments.

# 🗁 Basic Installation Troubleshooting

**NGINX package not found**

Possible causes:

* Package indexes are outdated.
* Required repositories are disabled.
* The distribution release does not provide the expected package.

On Debian-based systems:

```bash
sudo apt update
apt search nginx
```

**Service fails to start**

Inspect service status:

```bash
sudo systemctl status nginx
```

Inspect detailed logs:

```bash
sudo journalctl -u nginx -xe
```

Validate configuration:

```bash
sudo nginx -t
```

**Port 80 is already in use**

Check listening processes:

```bash
sudo ss -lntp | grep ':80'
```

Another web server or application may already be listening on the port.

**Remote access fails**

Check:

* NGINX service status.
* Listening addresses and ports.
* Host firewall rules.
* Cloud security groups.
* Server network configuration.
* DNS records, if using a domain name.

**Permission errors**

Inspect directory permissions:

```bash
ls -ld /var/www/html
```

Inspect the NGINX process identity:

```bash
ps aux | grep '[n]ginx'
```

Ensure that the worker process has the required read and execute permissions for website files and directories.

# 🗁 Production Installation Checklist

Before using NGINX in production:

* [ ] Install NGINX from a trusted, maintained repository.
* [ ] Verify the installed version.
* [ ] Enable NGINX at system startup.
* [ ] Confirm that the service is running.
* [ ] Validate the default configuration.
* [ ] Verify HTTP connectivity.
* [ ] Configure firewall rules.
* [ ] Confirm the correct document root.
* [ ] Review access and error log locations.
* [ ] Establish an update and patching process.
* [ ] Plan HTTPS configuration.
* [ ] Configure monitoring and log rotation.

# 🗁 Practical Exercises

**Exercise 1: Install NGINX**

Install NGINX on a Linux virtual machine and verify the installed version.

**Exercise 2: Manage the Service**

Start, stop, restart, reload, and inspect the NGINX service using systemd.

**Exercise 3: Verify HTTP Connectivity**

Use `curl` to inspect the response headers and content returned by the default website.

**Exercise 4: Configure Firewall Access**

Allow HTTP and HTTPS traffic through the host firewall and test connectivity from another machine.

**Exercise 5: Run NGINX in Docker**

Start an NGINX container on host port `8080` and verify that it serves the default page.

# 🗁 Key Takeaways

* NGINX can be installed through distribution repositories or official packages.
* APT, DNF, YUM, and Pacman are common Linux package managers.
* `systemctl` manages the NGINX service on systemd-based systems.
* `nginx -t` validates configuration syntax.
* `systemctl reload nginx` applies configuration changes gracefully.
* HTTP normally uses TCP port 80, while HTTPS uses TCP port 443.
* Firewall rules and cloud security controls determine remote accessibility.
* Installation directories vary across operating systems.
* Docker provides an alternative way to run NGINX without installing it directly on the host.
