# Linux Administration Recipes

This section contains practical, step-by-step Linux administration recipes for configuring, managing, securing, and maintaining Linux systems.

The recipes focus on real-world system administration tasks commonly performed on Linux servers and workstations, including Ubuntu and other systemd-based distributions.

Each document explains a specific task with commands, configuration examples, verification steps, troubleshooting guidance, and operational best practices.

# 🗁 Directory Structure

```text
02-linux/
├── README.md
├── 01-mount-disk.md
├── 02-mount-disk-at-boot.md
├── 03-create-systemd-service.md
├── 04-create-linux-user.md
├── 05-configure-ssh-server.md
├── 06-configure-firewall.md
├── 07-setup-samba-share.md
├── 08-setup-cron-job.md
├── 09-manage-disk-space.md
└── 10-create-backup-script.md
```

# 🗁 Available Recipes

| File | Description |
|---|---|
| `01-mount-disk.md` | Identify disks and partitions, create filesystems, and mount storage devices manually |
| `02-mount-disk-at-boot.md` | Configure persistent disk mounting using `/etc/fstab` and filesystem UUIDs |
| `03-create-systemd-service.md` | Create, configure, start, enable, and troubleshoot custom systemd services |
| `04-create-linux-user.md` | Create Linux users, configure groups, manage permissions, and set account properties |
| `05-configure-ssh-server.md` | Install and configure OpenSSH Server, manage authentication, and secure remote access |
| `06-configure-firewall.md` | Configure firewall rules using UFW and manage network access |
| `07-setup-samba-share.md` | Configure Samba file sharing between Linux and Windows systems |
| `08-setup-cron-job.md` | Schedule recurring tasks using cron and manage scheduled jobs |
| `09-manage-disk-space.md` | Analyze disk usage, identify large files, and manage storage consumption |
| `10-create-backup-script.md` | Create automated backup scripts with logging, retention, and scheduling |

# 🗁 Learning Objectives

After completing these recipes, you should be able to:

* Identify storage devices, partitions, and filesystems.
* Mount and configure disks for persistent access.
* Create and manage systemd services.
* Create Linux user accounts and configure group membership.
* Configure SSH for secure remote administration.
* Manage firewall rules and network access.
* Share files between Linux and Windows systems using Samba.
* Schedule recurring tasks with cron.
* Analyze disk usage and reclaim storage space.
* Automate backups using shell scripts.
* Diagnose common Linux administration problems.

# 🗁 Prerequisites

Before following these recipes, you should have:

* A basic understanding of Linux command-line operations.
* Access to a Linux system such as Ubuntu Server or Ubuntu Desktop.
* A terminal or SSH client.
* An account with `sudo` privileges for administrative operations.
* Basic familiarity with files, directories, permissions, and processes.
* A working understanding of IP addresses and network connectivity.

Some recipes require additional tools or services. Their installation requirements are explained in the corresponding documents.

# 🗁 Recommended Environment

A virtual machine or test server is recommended for practicing system administration.

Example environment:

| Component | Suggested configuration |
|---|---|
| Operating system | Ubuntu Server LTS |
| CPU | 2 virtual CPUs |
| Memory | 2–4 GB RAM |
| Storage | 20 GB system disk |
| Additional storage | Optional secondary virtual disk |
| Network | NAT or bridged networking |
| Access | Local terminal or SSH |
| Privileges | Non-root user with sudo access |

The examples primarily use Ubuntu and common Linux utilities. Commands may require minor adjustments on distributions that use different package managers, firewall tools, or service configurations.

# 🗁 Administrative Command Conventions

The recipes use standard Linux administrative commands.

**Run commands with elevated privileges:**

```bash
sudo command
```

**Open a configuration file with elevated privileges:**

```bash
sudo nano /etc/example.conf
```

**Inspect service status:**

```bash
systemctl status service-name
```

**View system logs:**

```bash
journalctl -xe
```

**Inspect network interfaces:**

```bash
ip address
```

**Inspect mounted filesystems:**

```bash
findmnt
```

**Inspect disk usage:**

```bash
df -h
```

Replace example names, device paths, usernames, IP addresses, and service names with values appropriate for your environment.

# 🗁 Important Operational Practices

* Verify device names before formatting or partitioning disks.
* Prefer filesystem UUIDs over unstable device names when configuring persistent mounts.
* Keep a backup before modifying important system configuration files.
* Use `sudo` only when administrative privileges are required.
* Avoid running routine administrative tasks as the root user.
* Apply least-privilege permissions to users, groups, and shared directories.
* Use SSH key authentication where appropriate.
* Restrict firewall access to required ports and trusted networks.
* Validate configuration files before restarting critical services.
* Check service status and system logs after making configuration changes.
* Test backup restoration rather than assuming that a successful backup command guarantees recoverability.

# 🗁 Recommended Learning Order

Follow the recipes in their numbered order:

1. Mount a disk manually.
2. Configure a disk to mount automatically at boot.
3. Create a systemd service.
4. Create and manage Linux users.
5. Configure the SSH server.
6. Configure the firewall.
7. Set up a Samba share.
8. Schedule tasks with cron.
9. Manage disk space.
10. Create a backup script.

This sequence progresses from storage fundamentals to service management, access control, networking, task scheduling, and backup automation.

# 🗁 Completion Checklist

* [ ] Understand the Linux administration environment.
* [ ] Mount a disk and verify filesystem access.
* [ ] Configure persistent disk mounting.
* [ ] Create and manage a systemd service.
* [ ] Create Linux users and configure groups.
* [ ] Configure and test SSH access.
* [ ] Configure firewall rules.
* [ ] Create and test a Samba file share.
* [ ] Schedule and verify cron jobs.
* [ ] Analyze and manage disk usage.
* [ ] Create and test an automated backup script.

Completing these recipes provides a practical foundation for administering Linux systems and preparing them for reliable day-to-day operation.
