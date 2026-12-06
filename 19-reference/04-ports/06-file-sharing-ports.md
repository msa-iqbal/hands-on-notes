# File Sharing Ports

File sharing protocols allow computers, servers, and network devices to transfer files, access shared directories, and synchronize data across networks.

Different protocols use different transport protocols and port numbers. Some use fixed ports, while others may require additional dynamically assigned ports or configurable service ports.

This reference covers commonly used file sharing protocols, their default ports, security considerations, firewall requirements, and troubleshooting commands.

# 🗁 File Sharing Ports Overview

| Protocol / Service | Port | Transport | Purpose |
|---|---:|---|---|
| FTP Data | 20 | TCP | Traditional FTP active-mode data transfer |
| FTP Control | 21 | TCP | FTP command and control connection |
| SFTP | 22 | TCP | Secure file transfer over SSH |
| TFTP | 69 | UDP | Simple file transfer, commonly used for network booting |
| SMB / CIFS | 445 | TCP | Windows file and printer sharing |
| NetBIOS Name Service | 137 | UDP | Legacy NetBIOS name resolution |
| NetBIOS Datagram Service | 138 | UDP | Legacy NetBIOS datagram communication |
| NetBIOS Session Service | 139 | TCP | Legacy SMB communication over NetBIOS |
| NFS | 2049 | TCP/UDP | Network File System access |
| RPC Bind / Portmapper | 111 | TCP/UDP | RPC service discovery, commonly used by NFS |
| FTPS Data | 989 | TCP | Implicit FTPS data connection |
| FTPS Control | 990 | TCP | Implicit FTPS control connection |
| AFP | 548 | TCP | Apple Filing Protocol |
| WebDAV over HTTP | 80 | TCP | Web-based file access and management |
| WebDAV over HTTPS | 443 | TCP | Encrypted WebDAV file access |
| rsync | 873 | TCP | Remote file synchronization daemon |

Port numbers represent common defaults. Administrators can configure some services to use different ports.

# 🗁 FTP (File Transfer Protocol)

FTP is a traditional protocol for transferring files between clients and servers.

| Port | Transport | Purpose |
|---:|---|---|
| 20 | TCP | Data connection in active mode |
| 21 | TCP | Control connection |

**FTP characteristics:**

* Uses separate control and data connections.
* Supports active and passive transfer modes.
* Supports uploading, downloading, renaming, and deleting files.
* Does not encrypt credentials or file contents by default.

**Active mode:**

The client establishes a control connection to the server on TCP port 21. The server initiates the data connection back to the client, traditionally using TCP port 20 as its source port.

**Passive mode:**

The client establishes both control and data connections. The server provides a data port, often selected from a configurable range.

Passive mode is generally easier to use through NAT and client-side firewalls, but the server's passive port range must be configured and allowed through the firewall.

**Security considerations:**

* Avoid exposing unencrypted FTP to untrusted networks.
* Prefer SFTP or FTPS for secure transfers.
* Restrict access to trusted clients where possible.
* Use strong authentication and appropriate file permissions.

# 🗁 FTPS (FTP over TLS)

FTPS extends FTP with TLS encryption to protect authentication and data transfers.

| Port | Transport | Purpose |
|---:|---|---|
| 989 | TCP | Common implicit FTPS data port |
| 990 | TCP | Common implicit FTPS control port |
| 21 | TCP | Common explicit FTPS control port |

**Explicit FTPS:**

* Uses the normal FTP control port, usually TCP 21.
* The client requests TLS using the `AUTH TLS` command.
* The server upgrades the control connection to TLS.
* Data connections can also be protected with TLS.

**Implicit FTPS:**

* Commonly uses TCP port 990 for the control connection.
* TLS is established immediately when the connection begins.
* The data connection commonly uses TCP port 989, subject to the server configuration.

**Firewall considerations:**

FTPS can require additional data ports, especially in passive mode. Allow the configured passive port range rather than assuming that opening ports 989 and 990 is sufficient.

# 🗁 SFTP (SSH File Transfer Protocol)

SFTP is a secure file transfer protocol that operates over SSH.

| Port | Transport | Purpose |
|---:|---|---|
| 22 | TCP | Default SSH and SFTP connection |

**SFTP characteristics:**

* Encrypts authentication and file transfers.
* Supports uploading and downloading files.
* Supports remote directory operations.
* Can use password or SSH public-key authentication.
* Uses the SSH transport layer rather than FTP connections.

**Example commands:**

```bash
# Connect to an SFTP server
sftp username@192.0.2.10

# Connect using a custom port
sftp -P 2222 username@192.0.2.10

# Upload a file
put report.pdf

# Download a file
get report.pdf

# List remote files
ls

# Change remote directory
cd /var/www/uploads

# Upload a directory recursively
put -r ./documents

# Exit the SFTP session
exit
```

**Firewall rule example using UFW:**

```bash
# Allow SSH and SFTP on the default port
sudo ufw allow 22/tcp

# Allow SSH and SFTP from a trusted network
sudo ufw allow from 192.0.2.0/24 to any port 22 proto tcp
```

SFTP is generally a good default choice for secure administrative file transfers.

# 🗁 TFTP (Trivial File Transfer Protocol)

TFTP is a lightweight file transfer protocol that uses UDP.

| Port | Transport | Purpose |
|---:|---|---|
| 69 | UDP | Initial TFTP request |

**TFTP characteristics:**

* Uses a simple request-and-response mechanism.
* Does not provide built-in authentication.
* Does not encrypt transferred files.
* Supports basic file upload and download operations.
* Commonly used for network booting, firmware updates, and device configuration.

**Important port behavior:**

Port 69/UDP is used for the initial request. The server and client generally use additional transfer identifiers and UDP ports for the actual data exchange.

Therefore, allowing only UDP port 69 may not be sufficient when configuring a firewall.

**Example client commands:**

```bash
# Install TFTP client on Ubuntu
sudo apt install tftp-hpa

# Connect to a TFTP server
tftp 192.0.2.10

# Download a file
get firmware.bin

# Upload a file
put configuration.cfg

# Exit
quit
```

**Security considerations:**

* Use TFTP only in trusted or isolated networks.
* Do not expose it directly to the public internet.
* Restrict accessible directories and client networks.
* Prefer authenticated and encrypted alternatives for sensitive files.

# 🗁 SMB / CIFS (Server Message Block)

SMB is a network file-sharing protocol commonly used by Windows systems and supported by Linux through Samba.

| Port | Transport | Purpose |
|---:|---|---|
| 445 | TCP | Direct-hosted SMB |
| 139 | TCP | Legacy SMB over NetBIOS |
| 137 | UDP | NetBIOS Name Service |
| 138 | UDP | NetBIOS Datagram Service |

**SMB characteristics:**

* Provides shared folders and network drives.
* Supports file and printer sharing.
* Supports authentication and access permissions.
* Supports file locking and concurrent access.
* Supports modern SMB security features, including signing and encryption.

Modern SMB deployments generally use direct-hosted SMB over TCP port 445.

Legacy NetBIOS-based SMB communication may use ports 137–139.

**Accessing a Windows share from Linux:**

```bash
# Install SMB client utilities
sudo apt install smbclient cifs-utils

# List available shares
smbclient -L //192.0.2.10 -U username

# Connect to a shared directory
smbclient //192.0.2.10/shared -U username

# Mount a shared directory
sudo mount -t cifs //192.0.2.10/shared /mnt/share \
  -o username=username
```

For production systems, avoid placing passwords directly in shell commands. Use a protected credentials file or an appropriate secrets-management mechanism.

**Mounting with a credentials file:**

Create a credentials file:

```bash
sudo nano /etc/samba/credentials
```

Example contents:

```ini
username=your_username
password=your_password
domain=WORKGROUP
```

Restrict its permissions:

```bash
sudo chmod 600 /etc/samba/credentials
```

Mount the share:

```bash
sudo mount -t cifs //192.0.2.10/shared /mnt/share \
  -o credentials=/etc/samba/credentials
```

**Firewall example:**

```bash
# Allow SMB from a trusted LAN
sudo ufw allow from 192.0.2.0/24 to any port 445 proto tcp
```

Avoid exposing SMB ports directly to the public internet. Use a VPN or another controlled access mechanism for remote file sharing.

# 🗁 NFS (Network File System)

NFS allows Unix-like systems to access remote directories as if they were local file systems.

| Port | Transport | Purpose |
|---:|---|---|
| 2049 | TCP/UDP | NFS service |
| 111 | TCP/UDP | RPC Bind / Portmapper |
| Dynamic / Configurable | TCP/UDP | Additional RPC services, depending on NFS version and configuration |

**NFS characteristics:**

* Provides remote directory mounting.
* Commonly used in Linux and Unix environments.
* Supports shared storage for servers and application environments.
* Supports file permissions and access controls.
* Can be used with centralized storage systems.

**NFS versions:**

| Version | Port and Service Behavior |
|---|---|
| NFSv3 | Commonly uses port 2049 and additional RPC services |
| NFSv4 | Primarily uses TCP port 2049 |
| NFSv4.1 / NFSv4.2 | Commonly use TCP port 2049 |

NFSv3 commonly relies on RPC services such as `rpcbind`, `mountd`, and `statd`. Some of these services may use dynamically assigned ports unless explicitly configured.

NFSv4 simplifies firewall configuration by consolidating most operations over port 2049.

**Example commands:**

```bash
# Install NFS client utilities on Ubuntu
sudo apt install nfs-common

# Display exports from an NFS server
showmount -e 192.0.2.10

# Mount an NFS export
sudo mount -t nfs 192.0.2.10:/srv/nfs/shared /mnt/nfs

# Display mounted filesystems
findmnt /mnt/nfs

# Unmount the NFS share
sudo umount /mnt/nfs
```

**Firewall example for NFSv4:**

```bash
# Allow NFS from a trusted network
sudo ufw allow from 192.0.2.0/24 to any port 2049 proto tcp
```

For NFSv3, configure and allow the required RPC services and their assigned ports. Opening port 2049 alone may not be sufficient.

**Security considerations:**

* Restrict exports to trusted client addresses or networks.
* Apply appropriate filesystem permissions.
* Use root squashing where appropriate.
* Consider Kerberos-based authentication and protection where supported.
* Avoid exposing NFS services to untrusted networks.

# 🗁 AFP (Apple Filing Protocol)

AFP is a file-sharing protocol historically used by Apple systems.

| Port | Transport | Purpose |
|---:|---|---|
| 548 | TCP | AFP file-sharing service |

**AFP characteristics:**

* Supports file sharing between Apple systems.
* Provides remote file and directory access.
* Was commonly used with older macOS file servers.
* Has largely been superseded by SMB in modern macOS environments.

**Operational note:**

For new macOS file-sharing deployments, SMB is generally preferred. AFP is mainly relevant when maintaining legacy Apple environments.

# 🗁 WebDAV (Web Distributed Authoring and Versioning)

WebDAV extends HTTP to support remote file management and collaborative editing.

| Port | Transport | Purpose |
|---:|---|---|
| 80 | TCP | WebDAV over HTTP |
| 443 | TCP | WebDAV over HTTPS |

**WebDAV characteristics:**

* Supports remote file access over HTTP.
* Supports file upload, download, and deletion.
* Supports directory creation and management.
* Supports file locking.
* Can integrate with web servers and document-management systems.

**Security considerations:**

* Prefer HTTPS on TCP port 443.
* Require authentication.
* Restrict write access to authorized users.
* Apply appropriate directory permissions.
* Avoid exposing unrestricted write-enabled WebDAV services.

**Example connectivity test:**

```bash
# Test HTTP connectivity
curl -I http://192.0.2.10/

# Test HTTPS connectivity
curl -I https://example.com/

# Check WebDAV OPTIONS support
curl -i -X OPTIONS https://example.com/webdav/
```

A successful HTTP response does not necessarily mean that WebDAV operations are enabled. The server must be configured to support the required methods.

# 🗁 rsync

rsync is a file synchronization utility that efficiently transfers files between local and remote systems.

| Port | Transport | Purpose |
|---:|---|---|
| 873 | TCP | rsync daemon |

**rsync connection methods:**

**1. Over SSH**

When rsync uses SSH, it normally uses TCP port 22 or the configured SSH port.

```bash
# Copy a local directory to a remote server
rsync -av ./website/ username@192.0.2.10:/var/www/website/

# Download a remote directory
rsync -av username@192.0.2.10:/var/www/backup/ ./backup/

# Use a custom SSH port
rsync -av -e "ssh -p 2222" ./website/ \
  username@192.0.2.10:/var/www/website/
```

**2. Using rsync daemon mode**

Daemon mode normally listens on TCP port 873.

```bash
# Connect to an rsync daemon
rsync rsync://192.0.2.10/

# List available modules
rsync rsync://192.0.2.10/backups/

# Download a module
rsync -av rsync://192.0.2.10/backups/ ./backups/
```

**Security considerations:**

* Prefer rsync over SSH for secure remote transfers.
* Restrict daemon access to trusted networks.
* Configure module-level access controls.
* Avoid exposing writable daemon modules publicly.
* Protect transferred data with appropriate encryption.

# 🗁 Common Firewall Requirements

The following table summarizes typical firewall requirements for file-sharing services.

| Service | Port | Protocol | Typical Firewall Direction |
|---|---:|---|---|
| FTP Control | 21 | TCP | Client to server |
| FTP Active Data | 20 | TCP | Server to client, as the data connection source port |
| FTP Passive Data | Configurable range | TCP | Client to server |
| Explicit FTPS | 21 | TCP | Client to server |
| Implicit FTPS | 990 | TCP | Client to server |
| FTPS Data | 989 / Configurable | TCP | Depends on mode and server configuration |
| SFTP | 22 | TCP | Client to server |
| TFTP | 69 | UDP | Client to server for initial request |
| SMB | 445 | TCP | Client to server |
| Legacy NetBIOS | 137–139 | TCP/UDP | Client to server, as required |
| NFS | 2049 | TCP/UDP | Client to server |
| RPC Bind | 111 | TCP/UDP | Client to server, when required |
| AFP | 548 | TCP | Client to server |
| WebDAV | 80 | TCP | Client to server |
| WebDAV over TLS | 443 | TCP | Client to server |
| rsync Daemon | 873 | TCP | Client to server |
| rsync over SSH | 22 | TCP | Client to server |

**Important firewall principles:**

* Allow only the protocols and ports required by the deployment.
* Restrict file-sharing services to trusted source IP addresses or subnets.
* Consider both inbound and outbound firewall policies.
* Account for stateful connection tracking and related data connections.
* Configure passive FTP/FTPS port ranges explicitly.
* Avoid exposing SMB, NFS, FTP, and rsync daemon services directly to the public internet.
* Use VPN access for remote users when appropriate.

# 🗁 Checking Listening Ports

Use these commands to inspect file-sharing services on Linux servers.

**Using `ss`:**

```bash
# Display listening TCP and UDP ports
sudo ss -tulnp

# Check SSH / SFTP
sudo ss -tlnp | grep ':22'

# Check SMB
sudo ss -tlnp | grep ':445'

# Check NFS
sudo ss -tulnp | grep ':2049'

# Check rsync daemon
sudo ss -tlnp | grep ':873'
```

**Using `lsof`:**

```bash
# Find processes listening on TCP port 445
sudo lsof -iTCP:445 -sTCP:LISTEN

# Find processes using UDP port 69
sudo lsof -iUDP:69
```

**Using `nmap`:**

```bash
# Scan common file-sharing TCP ports
nmap -sT -p 21,22,80,139,443,445,548,873,990,2049 \
  192.0.2.10

# Scan common file-sharing UDP ports
sudo nmap -sU -p 69,111,137,138,2049 192.0.2.10

# Detect service versions on selected TCP ports
nmap -sV -p 21,22,445,873,2049 192.0.2.10
```

A port scan can identify accessible ports, but it does not prove that authentication, permissions, file operations, or application-level access are working correctly.

# 🗁 Troubleshooting File Sharing Connections

| Problem | Possible Cause | Recommended Check |
|---|---|---|
| FTP connection fails | Port 21 blocked or FTP service stopped | Check the control connection and server status |
| FTP directory listing hangs | Passive data ports blocked | Check the configured passive port range |
| FTPS connection fails | TLS configuration or certificate issue | Verify TLS settings and certificate validity |
| SFTP connection refused | SSH service stopped or port blocked | Check SSH service and TCP port 22 |
| TFTP transfer fails | UDP port or transfer ports blocked | Check UDP traffic and server transfer configuration |
| SMB share unavailable | SMB service stopped or TCP 445 blocked | Check Samba/SMB service and firewall rules |
| SMB authentication fails | Incorrect credentials or domain configuration | Verify user account and authentication settings |
| NFS mount fails | Export configuration or RPC service issue | Check exports, NFS version, and required RPC services |
| WebDAV upload fails | Write permissions or HTTP method restrictions | Check authentication, directory permissions, and server configuration |
| rsync connection fails | Daemon unavailable or SSH access blocked | Check TCP 873 or the SSH connection |

**Useful diagnostic commands:**

```bash
# Test TCP connectivity
nc -vz 192.0.2.10 445

# Test SSH connectivity
ssh -v username@192.0.2.10

# Check Samba service status
sudo systemctl status smbd

# Check NFS service status
sudo systemctl status nfs-server

# Check FTP service status
sudo systemctl status vsftpd

# Check recent service logs
sudo journalctl -u smbd -n 50 --no-pager
```

Service names vary by distribution and implementation. For example, Debian and Ubuntu systems commonly use `nfs-kernel-server` for the NFS server service.

# 🗁 Choosing the Right File Sharing Protocol

| Requirement | Recommended Protocol | Default Port |
|---|---|---:|
| Secure Linux-to-Linux file transfer | SFTP | 22/TCP |
| Secure automated file synchronization | rsync over SSH | 22/TCP |
| Windows network file sharing | SMB | 445/TCP |
| Linux network filesystem | NFS | 2049/TCP |
| Legacy network booting | TFTP | 69/UDP |
| Secure FTP compatibility | FTPS | 21/TCP or 990/TCP |
| Web-based file management | WebDAV over HTTPS | 443/TCP |
| Legacy Apple file sharing | AFP | 548/TCP |

**General recommendations:**

* Use SFTP instead of unencrypted FTP for secure file transfers.
* Use SMB for Windows-compatible network shares.
* Use NFS for suitable Linux and Unix shared-storage environments.
* Use rsync over SSH for backups and efficient file synchronization.
* Use TFTP only for specialized tasks in controlled networks.
* Use HTTPS for WebDAV deployments.
* Retain legacy protocols only when application compatibility requires them.

# 🗁 Quick Reference Commands

```bash
# Check common file-sharing ports
sudo ss -tulnp | grep -E ':(20|21|22|69|111|137|138|139|443|445|548|873|989|990|2049)\b'

# Test SFTP connectivity
sftp username@192.0.2.10

# Test SMB connectivity
smbclient -L //192.0.2.10 -U username

# Test NFS exports
showmount -e 192.0.2.10

# Test rsync daemon
rsync rsync://192.0.2.10/

# Test TCP port connectivity
nc -vz 192.0.2.10 445

# Scan common file-sharing ports
nmap -sV -p 21,22,445,548,873,2049 192.0.2.10
```

# 🗁 Key Takeaways

* FTP uses TCP ports 20 and 21 in traditional active-mode operation.
* FTPS adds TLS encryption to FTP and may require additional data ports.
* SFTP uses SSH, normally on TCP port 22.
* TFTP uses UDP port 69 for its initial request.
* SMB primarily uses TCP port 445 in modern environments.
* NetBIOS ports 137–139 are associated with legacy SMB networking.
* NFS primarily uses port 2049, while NFSv3 may require additional RPC ports.
* WebDAV commonly uses HTTP port 80 or HTTPS port 443.
* rsync uses TCP port 873 in daemon mode and commonly uses SSH port 22 when tunneled through SSH.
* Firewall configuration must account for the protocol's actual connection behavior, not just its initial destination port.
