# Set Up a Samba File Share on Linux

Samba allows Linux systems to share files and directories with Windows, Linux, and macOS clients over a network using the SMB/CIFS protocol.

This guide explains how to install Samba, create a shared directory, configure access permissions, manage Samba users, define shares, configure firewall rules, and connect to the share from client systems.

# 🗁 Objectives

By the end of this guide, you will be able to:

* Understand Samba and SMB/CIFS.
* Install and configure Samba on Linux.
* Create shared directories.
* Configure Linux filesystem permissions.
* Create and manage Samba users.
* Define public and authenticated shares.
* Configure Samba access restrictions.
* Allow Samba traffic through a firewall.
* Connect to Samba shares from Windows and Linux.
* Troubleshoot common sharing problems.

# 🗁 Understand Samba

Samba is an open-source implementation of the Server Message Block (SMB) protocol. It allows Linux and Unix systems to provide file and printer-sharing services to other devices on a network.

Common use cases include:

* Sharing files between Linux and Windows computers.
* Creating centralized network storage.
* Providing shared directories for office teams.
* Exchanging files between different operating systems.
* Hosting network shares on a Linux server.

# 🗁 Samba Architecture

A typical Samba file-sharing environment contains a Linux server, Samba services, shared directories, and network clients.

```mermaid
flowchart TD
    A[Windows Client] -->|SMB/CIFS| D[Linux Samba Server]
    B[Linux Client] -->|SMB/CIFS| D
    C[macOS Client] -->|SMB/CIFS| D
    D --> E[smbd Service]
    E --> F[Samba Configuration]
    F --> G[Authentication]
    G --> H[Linux Filesystem Permissions]
    H --> I[Shared Directories]
```

Important Samba components:

| Component | Description |
|---|---|
| `smbd` | Provides SMB file and printer-sharing services |
| `nmbd` | Provides legacy NetBIOS name services where enabled |
| `smbclient` | Command-line SMB client |
| `smb.conf` | Main Samba configuration file |
| `testparm` | Validates Samba configuration |
| `pdbedit` | Manages Samba user account information |

Modern SMB environments generally rely on DNS and direct SMB connections rather than legacy NetBIOS name discovery.

# 🗁 Install Samba

On Ubuntu or Debian-based distributions, update the package index:

```bash
sudo apt update
```

Install Samba:

```bash
sudo apt install samba
```

Install the Samba client utilities if they are not already available:

```bash
sudo apt install smbclient
```

Verify the installed version:

```bash
smbd --version
```

Check the Samba service:

```bash
sudo systemctl status smbd
```

# 🗁 Start and Enable Samba Services

Start the Samba service:

```bash
sudo systemctl start smbd
```

Enable it at boot:

```bash
sudo systemctl enable smbd
```

On systems using the NetBIOS name service, `nmbd` may also be available:

```bash
sudo systemctl status nmbd
```

Enable it only when the network requires its legacy name-discovery functionality:

```bash
sudo systemctl enable --now nmbd
```

Check enabled services:

```bash
systemctl is-enabled smbd
```

# 🗁 Understand the Samba Configuration File

The main Samba configuration file is:

```text
/etc/samba/smb.conf
```

Create a backup before modifying it:

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.backup
```

Open the configuration file:

```bash
sudo nano /etc/samba/smb.conf
```

Samba configuration is organized into sections.

The `[global]` section contains server-wide settings. Other sections define individual shared resources.

Example:

```ini
[global]
   workgroup = WORKGROUP
   server string = Linux File Server
   security = user

[shared]
   path = /srv/samba/shared
   browseable = yes
   read only = no
   guest ok = no
```

The `[shared]` section defines a network share named `shared`.

# 🗁 Create a Shared Directory

Create a directory for shared files:

```bash
sudo mkdir -p /srv/samba/shared
```

Create a dedicated Linux group:

```bash
sudo groupadd sambashare
```

Assign the directory to that group:

```bash
sudo chown root:sambashare /srv/samba/shared
```

Set directory permissions:

```bash
sudo chmod 2770 /srv/samba/shared
```

The `2` in `2770` enables the setgid bit. New files and directories created inside the shared directory inherit the directory's group ownership.

Verify the directory:

```bash
ls -ld /srv/samba/shared
```

Expected permissions resemble:

```text
drwxrws--- root sambashare /srv/samba/shared
```

# 🗁 Create a Linux User for Samba Access

Create a dedicated Linux account:

```bash
sudo adduser alice
```

Add the user to the Samba group:

```bash
sudo usermod -aG sambashare alice
```

The user must also have appropriate Linux filesystem permissions to access the shared directory.

Check group membership:

```bash
id alice
```

A Samba account is associated with a Linux user account. Samba maintains its own authentication credentials, which are managed separately from the Linux account password.

# 🗁 Create a Samba User

Add the Linux user to Samba's password database:

```bash
sudo smbpasswd -a alice
```

Enter and confirm a Samba password when prompted.

Enable the Samba account:

```bash
sudo smbpasswd -e alice
```

List Samba users:

```bash
sudo pdbedit -L
```

Disable a Samba account:

```bash
sudo smbpasswd -d alice
```

Enable it again:

```bash
sudo smbpasswd -e alice
```

Remove a Samba account:

```bash
sudo smbpasswd -x alice
```

Removing a Samba account does not automatically remove the corresponding Linux account or its files.

# 🗁 Configure an Authenticated Share

Open the Samba configuration file:

```bash
sudo nano /etc/samba/smb.conf
```

Add the following share definition:

```ini
[shared]
   path = /srv/samba/shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = @sambashare
   force group = sambashare
   create mask = 0660
   directory mask = 2770
```

Configuration details:

| Option | Purpose |
|---|---|
| `path` | Filesystem directory exposed through the share |
| `browseable` | Controls whether the share appears in share listings |
| `read only` | Makes the share read-only when enabled |
| `guest ok` | Allows unauthenticated guest access when enabled |
| `valid users` | Restricts access to specified users or groups |
| `force group` | Sets the effective group for files created through the share |
| `create mask` | Limits permissions on newly created files |
| `directory mask` | Limits permissions on newly created directories |

The `@sambashare` notation refers to the Linux group named `sambashare`.

Filesystem permissions still apply. Samba access permissions do not override Linux ownership, ACLs, or other filesystem restrictions.

# 🗁 Validate Samba Configuration

Before applying configuration changes, validate the file:

```bash
sudo testparm
```

Display the parsed configuration:

```bash
sudo testparm -s
```

If the configuration contains syntax errors or invalid options, correct them before restarting Samba.

# 🗁 Restart Samba

Restart the Samba service:

```bash
sudo systemctl restart smbd
```

Check its status:

```bash
sudo systemctl status smbd
```

Review recent service logs:

```bash
sudo journalctl -u smbd -n 50
```

# 🗁 Configure a Public Read-Only Share

A public share can allow users to read files without individual Samba authentication.

Create a directory:

```bash
sudo mkdir -p /srv/samba/public
```

Set ownership and permissions:

```bash
sudo chown root:root /srv/samba/public
sudo chmod 755 /srv/samba/public
```

Add the following configuration:

```ini
[public]
   path = /srv/samba/public
   browseable = yes
   read only = yes
   guest ok = yes
```

Validate and reload the configuration:

```bash
sudo testparm
sudo systemctl restart smbd
```

This configuration permits guest read access. It does not permit guest uploads or modifications.

Public shares should contain only information intended for unauthenticated network access.

# 🗁 Configure a Public Read-Write Share

If anonymous users need to upload files, create a separate directory and configure its permissions deliberately.

For example:

```bash
sudo mkdir -p /srv/samba/public-upload
sudo chown root:sambashare /srv/samba/public-upload
sudo chmod 2770 /srv/samba/public-upload
```

A guest-writable Samba share requires additional guest mapping and filesystem permission configuration. Do not simply enable `guest ok = yes` and assume that anonymous users will have write access.

For environments that genuinely require guest access, use a dedicated unprivileged guest account and restrict the share to a controlled network.

Example configuration:

```ini
[public-upload]
   path = /srv/samba/public-upload
   browseable = yes
   read only = no
   guest ok = yes
   guest account = nobody
   force group = sambashare
   create mask = 0660
   directory mask = 2770
```

Ensure that the configured guest account has the necessary filesystem access. Test the effective permissions from a client before using this configuration.

# 🗁 Restrict Share Access by IP Address

Samba can restrict clients based on their network addresses.

For example:

```ini
[shared]
   path = /srv/samba/shared
   browseable = yes
   read only = no
   guest ok = no
   valid users = @sambashare
   hosts allow = 192.168.1.0/24 127.0.0.1
```

The `hosts allow` option limits connections to the specified addresses or network.

You can also use `hosts deny` to define denied sources. Avoid conflicting allow and deny definitions; validate the effective configuration and test from both permitted and prohibited clients.

Network-level firewall restrictions should also be applied.

# 🗁 Configure the Samba Firewall

Samba uses TCP port 445 for modern direct-hosted SMB connections.

Legacy NetBIOS-based services may also use:

| Port | Protocol | Purpose |
|---:|---|---|
| 137 | UDP | NetBIOS name service |
| 138 | UDP | NetBIOS datagram service |
| 139 | TCP | NetBIOS session service |
| 445 | TCP | Direct-hosted SMB |

For a modern network, TCP 445 is generally the essential file-sharing port.

If UFW is installed, allow Samba traffic only from the trusted local network:

```bash
sudo ufw allow from 192.168.1.0/24 to any app Samba
```

If the Samba application profile is unavailable, allow TCP 445 explicitly:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 445 proto tcp
```

Check the firewall:

```bash
sudo ufw status numbered
```

Do not expose SMB directly to the public internet. For remote access, use a VPN or another secure network-access solution.

# 🗁 Find the Samba Server IP Address

Display network interfaces and addresses:

```bash
ip addr
```

Alternatively:

```bash
hostname -I
```

Suppose the server address is:

```text
192.168.1.10
```

The share can then be accessed using:

```text
\\192.168.1.10\shared
```

# 🗁 Connect from Windows

On a Windows client:

1. Press `Win + R`.
2. Enter the network path:

```text
\\192.168.1.10\shared
```

1. Press Enter.
2. Enter the Samba username and password when prompted.
3. Browse or modify files according to the share permissions.

Replace the example IP address with the actual Linux server address.

You can also connect through File Explorer's address bar.

# 🗁 Map a Samba Share as a Windows Network Drive

Open File Explorer.

1. Select **This PC**.
2. Choose **Map network drive**.
3. Select an available drive letter.
4. Enter the folder path:

```text
\\192.168.1.10\shared
```

1. Enable **Reconnect at sign-in** if required.
2. Select **Connect using different credentials** if necessary.
3. Enter the Samba username and password.

The share will appear as a network drive.

You can also map it through PowerShell:

```powershell
New-PSDrive -Name "S" -PSProvider FileSystem -Root "\\192.168.1.10\shared" -Persist -Credential (Get-Credential)
```

Remove the mapped drive:

```powershell
Remove-PSDrive -Name "S"
```

# 🗁 Connect from Linux

Install the SMB client utilities:

```bash
sudo apt install smbclient
```

List available shares:

```bash
smbclient -L //192.168.1.10 -U alice
```

Connect to a specific share:

```bash
smbclient //192.168.1.10/shared -U alice
```

You will be prompted for the Samba password.

Common interactive commands include:

| Command | Description |
|---|---|
| `ls` | List remote files |
| `cd` | Change remote directory |
| `get file.txt` | Download a file |
| `put file.txt` | Upload a file |
| `mkdir folder` | Create a remote directory |
| `del file.txt` | Delete a remote file |
| `exit` | Close the SMB session |

# 🗁 Mount a Samba Share on Linux

Create a local mount point:

```bash
sudo mkdir -p /mnt/shared
```

Install CIFS utilities:

```bash
sudo apt install cifs-utils
```

Mount the remote share:

```bash
sudo mount -t cifs //192.168.1.10/shared /mnt/shared -o username=alice
```

Enter the Samba password when prompted.

Verify the mounted filesystem:

```bash
df -h /mnt/shared
```

List the files:

```bash
ls -la /mnt/shared
```

Unmount the share:

```bash
sudo umount /mnt/shared
```

# 🗁 Mount a Samba Share Using a Credentials File

For automated mounts, avoid putting passwords directly in shell commands or `/etc/fstab`.

Create a credentials file:

```bash
sudo nano /root/.smbcredentials
```

Add:

```ini
username=alice
password=YOUR_SAMBA_PASSWORD
```

Restrict access to the file:

```bash
sudo chmod 600 /root/.smbcredentials
sudo chown root:root /root/.smbcredentials
```

Test the mount:

```bash
sudo mount -t cifs //192.168.1.10/shared /mnt/shared \
  -o credentials=/root/.smbcredentials
```

For persistent mounts, add an entry to `/etc/fstab`:

```fstab
//192.168.1.10/shared /mnt/shared cifs credentials=/root/.smbcredentials,_netdev,nofail 0 0
```

Test the configuration:

```bash
sudo mount -a
```

The `_netdev` option identifies the mount as network-dependent. The `nofail` option allows the system to continue booting if the network share is unavailable.

For production systems, consider systemd automount options to avoid delaying boot while waiting for an unavailable network server.

# 🗁 Configure SMB Protocol Security

Modern Samba installations support SMB2 and SMB3. Avoid enabling obsolete SMB1 unless a specific legacy device requires it and the associated risk has been explicitly accepted.

Example global configuration:

```ini
[global]
   server min protocol = SMB2
   server max protocol = SMB3
```

The exact protocol capabilities depend on the installed Samba version and client compatibility.

Use authenticated access for private shares, strong passwords, and network restrictions. Where appropriate, consider SMB encryption for sensitive data.

# 🗁 Troubleshoot Samba Problems

**Samba service is not running**

Check the service:

```bash
sudo systemctl status smbd
```

Inspect logs:

```bash
sudo journalctl -u smbd -n 100
```

Restart the service after correcting configuration errors:

```bash
sudo systemctl restart smbd
```

**Windows cannot access the share**

Check:

* Whether the server and client can communicate over the network.
* Whether TCP port 445 is allowed.
* Whether the Samba service is running.
* Whether the share name is correct.
* Whether the client has valid credentials.
* Whether the share and filesystem permissions permit access.

Test connectivity from Windows:

```powershell
Test-NetConnection 192.168.1.10 -Port 445
```

**Access is denied**

Inspect the directory permissions:

```bash
ls -ld /srv/samba/shared
```

Check the user's group membership:

```bash
id alice
```

Verify Samba account status:

```bash
sudo pdbedit -L
```

Confirm that the user is permitted by the share's `valid users` setting.

**Share is not visible in Windows**

Try accessing it directly:

```text
\\192.168.1.10\shared
```

Network discovery and automatic browsing may not work in every environment. Direct access by IP address or DNS hostname is often more reliable.

**Configuration changes are not applied**

Validate the configuration:

```bash
sudo testparm
```

Restart Samba:

```bash
sudo systemctl restart smbd
```

**Cannot mount the share on Linux**

Check the CIFS utilities:

```bash
which mount.cifs
```

Verify server connectivity:

```bash
smbclient -L //192.168.1.10 -U alice
```

Inspect kernel messages:

```bash
sudo dmesg | tail -n 30
```

Confirm that the credentials, SMB protocol compatibility, share path, and filesystem permissions are correct.

# 🗁 Useful Samba Command Reference

| Command | Description |
|---|---|
| `smbd --version` | Display Samba version |
| `sudo systemctl status smbd` | Check Samba service status |
| `sudo systemctl restart smbd` | Restart Samba |
| `sudo testparm` | Validate Samba configuration |
| `sudo smbpasswd -a alice` | Add a Samba user |
| `sudo smbpasswd -e alice` | Enable a Samba user |
| `sudo smbpasswd -d alice` | Disable a Samba user |
| `sudo pdbedit -L` | List Samba accounts |
| `smbclient -L //SERVER -U USER` | List available shares |
| `smbclient //SERVER/SHARE -U USER` | Connect to a share |
| `sudo mount -t cifs ...` | Mount a CIFS share |
| `sudo umount /mnt/shared` | Unmount a share |
| `sudo journalctl -u smbd` | Inspect Samba service logs |

# 🗁 Security Best Practices

* Use authenticated access for private shares.
* Create dedicated Linux and Samba accounts for file-sharing users.
* Restrict access with `valid users`.
* Use Linux groups to manage shared-directory permissions.
* Avoid giving unnecessary write permissions.
* Do not expose SMB ports directly to the public internet.
* Restrict TCP port 445 to trusted networks.
* Prefer SMB2 or SMB3 over obsolete SMB1.
* Use strong Samba passwords.
* Protect credentials files with restrictive permissions.
* Keep Samba packages updated.
* Back up `/etc/samba/smb.conf` before making changes.
* Validate configuration with `testparm`.
* Monitor Samba service logs.
* Review share permissions regularly.
* Separate public and private shares.
* Consider SMB encryption when transmitting sensitive information.

# 🗁 Final Checklist

* [ ] Samba is installed.
* [ ] The `smbd` service is running and enabled.
* [ ] The Samba configuration file is backed up.
* [ ] Shared directories are created.
* [ ] Linux ownership and permissions are configured.
* [ ] Samba users are created and enabled.
* [ ] Share definitions are configured.
* [ ] Configuration passes `testparm`.
* [ ] Samba is restarted successfully.
* [ ] Firewall rules allow access from trusted networks.
* [ ] Windows or Linux clients can connect.
* [ ] Read and write permissions have been tested.
* [ ] Credentials are stored securely.
* [ ] SMB protocol settings are appropriate.
* [ ] Samba logs have been checked.

# 🗁 Summary

Samba provides a practical way to share files between Linux and other operating systems using SMB. A reliable configuration requires more than defining a share: Samba authentication, Linux filesystem permissions, firewall rules, and network accessibility must all work together.

By separating public and private shares, restricting access to trusted users and networks, and validating configurations before applying them, administrators can build a manageable and secure network file-sharing service.
