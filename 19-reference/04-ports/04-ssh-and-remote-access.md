# SSH and Remote Access Ports

SSH and remote access ports enable administrators, developers, and users to connect to remote computers, execute commands, transfer files, manage servers, and establish secure network sessions.

Understanding these ports is essential for:

* Managing Linux and Windows servers remotely.
* Configuring SSH, RDP, and VNC access.
* Transferring files between systems.
* Setting up VPN connections and secure tunnels.
* Configuring firewalls and network security policies.
* Troubleshooting remote connectivity.
* Securing infrastructure and administrative access.

# 🗁 Common SSH and Remote Access Ports

| Service / Protocol | Default Port | Transport | Description |
|---|---:|---|---|
| SSH | 22 | TCP | Secure remote shell access |
| Telnet | 23 | TCP | Unencrypted remote terminal access |
| FTP Data | 20 | TCP | Conventional active-mode FTP data connection |
| FTP Control | 21 | TCP | FTP command and control connection |
| TFTP | 69 | UDP | Simple file transfer protocol |
| RSH | 514 | TCP | Remote shell access |
| Syslog | 514 | UDP / TCP | System logging, not remote shell |
| RDP | 3389 | TCP / UDP | Windows Remote Desktop |
| VNC | 5900+ | TCP | Remote graphical desktop access |
| WinRM HTTP | 5985 | TCP | Windows Remote Management over HTTP |
| WinRM HTTPS | 5986 | TCP | Windows Remote Management over HTTPS |
| SFTP | 22 | TCP | Secure file transfer over SSH |
| SCP | 22 | TCP | Secure file copy over SSH |
| rsync Daemon | 873 | TCP | Remote file synchronization |
| NFS | 2049 | TCP / UDP | Network File System |
| SMB | 445 | TCP | Windows file and printer sharing |
| WireGuard | 51820 | UDP | Common default VPN endpoint |
| OpenVPN | 1194 | UDP / TCP | Common default VPN endpoint |
| IKE / IPsec | 500 | UDP | IPsec key exchange |
| IPsec NAT Traversal | 4500 | UDP | IPsec communication through NAT |
| L2TP | 1701 | UDP | Layer 2 tunneling protocol |
| PPTP Control | 1723 | TCP | Point-to-Point Tunneling Protocol |
| Mosh | 60000–61000 | UDP | Mobile shell communication |
| RDP Gateway | 443 | TCP | Remote Desktop access through HTTPS |

These are conventional defaults. Actual ports and transport protocols can vary according to software versions and administrator configuration.

# 🗁 SSH — Port 22

SSH (Secure Shell) is a cryptographic network protocol used to securely access and manage remote systems.

It is commonly used for:

* Remote Linux server administration.
* Executing commands on remote machines.
* Secure file transfers.
* Git operations over SSH.
* SSH tunneling and port forwarding.
* Automated deployment and infrastructure management.

**Default port:** `22`

**Protocol:** TCP

**Connect to a remote server:**

```bash
ssh username@192.168.1.100
```

**Connect using a custom port:**

```bash
ssh -p 2222 username@192.168.1.100
```

**Connect using a private key:**

```bash
ssh -i ~/.ssh/id_ed25519 username@192.168.1.100
```

**Generate an SSH key pair:**

```bash
ssh-keygen -t ed25519 -C "admin@example.com"
```

**Copy a public key to a remote server:**

```bash
ssh-copy-id username@192.168.1.100
```

**Check the SSH service:**

```bash
sudo systemctl status ssh
```

On some distributions, the service name is `sshd`:

```bash
sudo systemctl status sshd
```

**Check the listening port:**

```bash
sudo ss -lntp | grep ':22'
```

**SSH server configuration:**

```text
/etc/ssh/sshd_config
```

Example settings:

```ini
Port 22
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

Apply configuration changes after validating the configuration:

```bash
sudo sshd -t
sudo systemctl reload ssh
```

Changing the SSH port does not replace authentication and firewall security controls.

# 🗁 SFTP — Port 22

SFTP (SSH File Transfer Protocol) provides secure file transfers over an SSH connection.

Unlike traditional FTP, SFTP encrypts its communication through SSH.

**Default port:** `22`

**Protocol:** TCP

**Connect to an SFTP server:**

```bash
sftp username@192.168.1.100
```

**Connect using a custom port:**

```bash
sftp -P 2222 username@192.168.1.100
```

**Upload a file:**

```text
put local-file.txt
```

**Download a file:**

```text
get remote-file.txt
```

**Upload a directory recursively:**

```text
put -r local-directory
```

**List remote files:**

```text
ls
```

**Exit the session:**

```text
exit
```

SFTP uses the SSH server and generally does not require a separate network service or port.

# 🗁 SCP — Port 22

SCP (Secure Copy Protocol) transfers files between local and remote systems using SSH.

**Default port:** `22`

**Protocol:** TCP

**Copy a local file to a remote server:**

```bash
scp file.txt username@192.168.1.100:/home/username/
```

**Copy a remote file locally:**

```bash
scp username@192.168.1.100:/home/username/file.txt .
```

**Copy a directory recursively:**

```bash
scp -r project/ username@192.168.1.100:/home/username/
```

**Use a custom SSH port:**

```bash
scp -P 2222 file.txt username@192.168.1.100:/home/username/
```

Modern OpenSSH versions implement SCP using SFTP by default. Legacy SCP protocol behavior can differ.

# 🗁 Telnet — Port 23

Telnet provides remote terminal access over an unencrypted TCP connection.

**Default port:** `23`

**Protocol:** TCP

**Connect to a remote system:**

```bash
telnet 192.168.1.100 23
```

**Test a TCP service using Telnet:**

```bash
telnet example.com 80
```

Telnet can be useful for basic TCP connectivity testing, but it should not be used for sensitive remote administration.

Its traffic, including credentials, is not encrypted.

Prefer SSH for remote terminal access.

# 🗁 RDP — Port 3389

RDP (Remote Desktop Protocol) is used to access Windows desktops and servers remotely.

It supports graphical interaction with a remote Windows session.

**Default port:** `3389`

**Protocols:** TCP and UDP

RDP uses TCP for connection establishment and reliable communication. UDP can be used for additional transport performance when available and supported.

**Connect from Windows:**

```powershell
mstsc
```

**Connect to a specific host:**

```powershell
mstsc /v:192.168.1.100
```

**Test RDP connectivity:**

```powershell
Test-NetConnection -ComputerName 192.168.1.100 -Port 3389
```

**Check the RDP listener:**

```powershell
Get-NetTCPConnection -LocalPort 3389 -State Listen
```

**Check the RDP service:**

```powershell
Get-Service TermService
```

**Enable Remote Desktop using PowerShell:**

```powershell
Set-ItemProperty `
  -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' `
  -Name 'fDenyTSConnections' `
  -Value 0
```

**Enable the Windows Firewall rules for Remote Desktop:**

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

RDP should be protected with strong authentication, Network Level Authentication (NLA), firewall restrictions, and preferably VPN or Remote Desktop Gateway access.

# 🗁 VNC — Ports 5900+

VNC (Virtual Network Computing) provides remote graphical desktop access using the Remote Framebuffer (RFB) protocol.

**Common port range:** `5900+`

**Protocol:** TCP

Traditional VNC display numbering commonly maps as follows:

| Display | Default Port |
|---|---:|
| `:0` | 5900 |
| `:1` | 5901 |
| `:2` | 5902 |
| `:3` | 5903 |
| `:4` | 5904 |

The actual port depends on the VNC server implementation and configuration.

**Connect to a VNC display:**

```text
192.168.1.100:5900
```

**Check connectivity:**

```bash
nc -zv 192.168.1.100 5900
```

**Example VNC server configuration:**

```bash
vncserver :1
```

This commonly starts a display on port `5901`, depending on the implementation.

VNC traffic may not be encrypted by default. Use an encrypted VNC configuration, SSH tunneling, or a VPN when connecting across untrusted networks.

# 🗁 WinRM — Ports 5985 and 5986

WinRM (Windows Remote Management) provides remote administration through Microsoft's WS-Management protocol.

It is commonly used with PowerShell remoting.

| Port | Protocol | Description |
|---:|---|---|
| 5985 | TCP | WinRM over HTTP |
| 5986 | TCP | WinRM over HTTPS |

**Check WinRM service:**

```powershell
Get-Service WinRM
```

**Enable WinRM configuration:**

```powershell
Enable-PSRemoting -Force
```

**Check WinRM listeners:**

```powershell
winrm enumerate winrm/config/listener
```

**Test WinRM connectivity:**

```powershell
Test-NetConnection -ComputerName 192.168.1.100 -Port 5985
```

**Connect through PowerShell remoting:**

```powershell
Enter-PSSession -ComputerName 192.168.1.100
```

**Execute a remote command:**

```powershell
Invoke-Command `
  -ComputerName 192.168.1.100 `
  -ScriptBlock { Get-Service }
```

For production environments, configure appropriate authentication, trusted hosts or Kerberos-based authentication, firewall restrictions, and HTTPS where required.

# 🗁 FTP — Ports 20 and 21

FTP (File Transfer Protocol) transfers files between a client and server.

| Port | Protocol | Purpose |
|---:|---|---|
| 20 | TCP | Conventional active-mode data connection |
| 21 | TCP | Control connection |

FTP supports active and passive transfer modes.

**Active mode:**

* The client establishes the control connection to server TCP port `21`.
* The server initiates the data connection from TCP port `20` to a client-selected port.

**Passive mode:**

* The client establishes the control connection to server TCP port `21`.
* The client opens a separate data connection to a server-selected passive port.

Passive FTP commonly requires a configured data-port range on the server firewall.

**Connect using an FTP client:**

```bash
ftp 192.168.1.100
```

**List files using curl:**

```bash
curl ftp://192.168.1.100/
```

Traditional FTP does not encrypt credentials or data. Prefer SFTP or properly configured FTPS for secure file transfers.

# 🗁 FTPS — Ports 21 and 990

FTPS adds TLS encryption to FTP.

There are two common modes:

| Mode | Conventional Port | Description |
|---|---:|---|
| Explicit FTPS | 21 | Client requests TLS on the FTP control connection |
| Implicit FTPS | 990 | TLS is established immediately when connecting |

FTPS also requires data connections, which may use additional configured ports.

**Explicit FTPS example using curl:**

```bash
curl --ssl-reqd \
  --user username \
  ftp://ftp.example.com/
```

**Implicit FTPS example:**

```bash
curl --ssl-reqd \
  --user username \
  ftps://ftp.example.com:990/
```

The server's passive port range and firewall configuration must be coordinated with the FTPS server settings.

# 🗁 TFTP — Port 69

TFTP (Trivial File Transfer Protocol) is a lightweight file transfer protocol commonly used for network booting, firmware updates, and device configuration transfers.

**Default port:** `69`

**Protocol:** UDP

TFTP uses UDP port `69` for its initial request. Subsequent data and acknowledgment packets use dynamically selected transfer ports.

**Example command:**

```bash
tftp 192.168.1.100
```

TFTP does not provide built-in authentication or encryption. Restrict it to trusted networks and specific operational requirements.

# 🗁 RSH — Port 514

RSH (Remote Shell) is an older Unix remote command execution protocol.

**Default port:** `514`

**Protocol:** TCP

RSH allows users to execute commands on remote systems.

It relies on older trust-based authentication mechanisms and does not provide the security properties of SSH.

**Example legacy command:**

```bash
rsh hostname command
```

Avoid deploying RSH for modern remote administration. Use SSH instead.

**Important distinction:**

UDP port `514` is conventionally associated with Syslog, while TCP port `514` is traditionally associated with RSH. Port numbers alone do not identify the application protocol.

# 🗁 rsync — Port 873

rsync is a file synchronization utility used to efficiently transfer and synchronize files between systems.

It can operate through SSH or as a standalone rsync daemon.

| Mode | Default Port | Transport |
|---|---:|---|
| rsync over SSH | 22 | TCP |
| rsync daemon | 873 | TCP |

**Synchronize a local directory with a remote directory over SSH:**

```bash
rsync -avz ./project/ username@192.168.1.100:/var/www/project/
```

**Connect to an rsync daemon:**

```bash
rsync rsync://192.168.1.100/module/
```

**Check daemon connectivity:**

```bash
nc -zv 192.168.1.100 873
```

For secure remote synchronization, rsync over SSH is commonly preferred.

# 🗁 Mosh — UDP Ports 60000–61000

Mosh (Mobile Shell) provides resilient remote terminal sessions over changing or unreliable network connections.

It uses SSH for initial authentication and session establishment, then communicates through UDP.

**Common configuration:**

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | Initial SSH connection |
| 60000–61000 | UDP | Mosh session traffic |

**Connect to a remote server:**

```bash
mosh username@192.168.1.100
```

Mosh requires the corresponding UDP port range to be permitted between the client and server.

The actual port range may vary according to the Mosh server configuration.

# 🗁 VPN and Secure Tunneling Ports

VPN protocols create encrypted or tunneled network connections between clients, servers, and networks.

| VPN / Tunneling Protocol | Port / Protocol | Purpose |
|---|---|---|
| WireGuard | UDP 51820 | Common default WireGuard endpoint |
| OpenVPN | UDP 1194 | Common default OpenVPN endpoint |
| OpenVPN | TCP 1194 | OpenVPN over TCP when configured |
| IKE / ISAKMP | UDP 500 | IPsec key exchange |
| IPsec NAT-T | UDP 4500 | IPsec through NAT |
| L2TP | UDP 1701 | Layer 2 tunneling |
| PPTP Control | TCP 1723 | PPTP control connection |
| GRE | IP protocol 47 | PPTP data encapsulation |
| ESP | IP protocol 50 | IPsec Encapsulating Security Payload |
| AH | IP protocol 51 | IPsec Authentication Header |

IP protocol numbers `47`, `50`, and `51` are not TCP or UDP port numbers. Firewall policies must support the corresponding IP protocols when required.

# 🗁 WireGuard — UDP 51820

WireGuard is a modern VPN protocol designed for encrypted network communication.

**Common default port:** `51820`

**Protocol:** UDP

The listening port is configurable.

**Check connectivity:**

```bash
nc -zvu vpn.example.com 51820
```

UDP checks cannot reliably establish that a service is accepting valid application traffic. A lack of response does not necessarily mean the port is closed.

**Inspect WireGuard interface status:**

```bash
sudo wg show
```

**Example interface configuration:**

```ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <server-private-key>
```

# 🗁 OpenVPN — UDP or TCP 1194

OpenVPN supports VPN connections using UDP or TCP.

**Common default port:** `1194`

**Default transport:** UDP

TCP can also be configured.

**Check a TCP-based OpenVPN endpoint:**

```bash
nc -zv vpn.example.com 1194
```

**Inspect OpenVPN service:**

```bash
sudo systemctl status openvpn
```

Service names vary according to the installation and instance configuration.

When OpenVPN uses UDP, a simple TCP connection test is not applicable.

# 🗁 IPsec and IKE — UDP 500 and 4500

IPsec provides network-layer security for IP communications.

IKE negotiates security associations and cryptographic parameters.

| Protocol | Number / Port | Purpose |
|---|---:|---|
| IKE / ISAKMP | UDP 500 | Initial negotiation |
| NAT Traversal | UDP 4500 | Encapsulated IPsec traffic through NAT |
| ESP | IP protocol 50 | Encrypted payload transport |
| AH | IP protocol 51 | Authentication and integrity |

**Check IKE port reachability:**

```bash
nc -zvu vpn.example.com 500
```

**Check NAT Traversal port reachability:**

```bash
nc -zvu vpn.example.com 4500
```

IPsec configurations may require firewall support for both UDP ports and the relevant IP protocols.

# 🗁 L2TP and PPTP

L2TP and PPTP are tunneling protocols historically used for VPN connectivity.

| Protocol | Port / IP Protocol | Transport |
|---|---:|---|
| L2TP | 1701 | UDP |
| PPTP Control | 1723 | TCP |
| PPTP Data | 47 | GRE |

L2TP is commonly paired with IPsec for encryption. PPTP is considered obsolete for secure VPN deployments.

For modern VPN implementations, prefer WireGuard, OpenVPN, or appropriately configured IPsec.

# 🗁 Remote Access Through SSH Tunneling

SSH tunneling forwards network connections through an encrypted SSH connection.

It can provide controlled access to services without exposing their application ports directly to an untrusted network.

**Local port forwarding:**

```bash
ssh -L 5433:localhost:5432 username@server.example.com
```

This forwards local port `5433` to port `5432` on the remote server.

The application can connect through:

```text
localhost:5433
```

**Remote port forwarding:**

```bash
ssh -R 8080:localhost:3000 username@server.example.com
```

This exposes a remote-side listening port `8080` that forwards traffic to port `3000` on the SSH client's machine, subject to SSH server forwarding configuration.

**Dynamic port forwarding:**

```bash
ssh -D 1080 username@server.example.com
```

This creates a local SOCKS proxy on port `1080`.

**SSH tunneling overview:**

```mermaid
flowchart TD
    A["Local Application"] --> B["Local Forwarded Port"]
    B --> C["Encrypted SSH Connection"]
    C --> D["Remote SSH Server"]
    D --> E["Target Service"]
    E --> F["Remote Database or Application"]
```

SSH forwarding permissions can be controlled through server configuration, including `AllowTcpForwarding`, `PermitOpen`, and related restrictions.

# 🗁 Checking SSH and Remote Access Ports on Linux

Linux provides several tools for inspecting listening services and testing remote endpoints.

**List listening TCP ports:**

```bash
sudo ss -lntp
```

**List listening UDP ports:**

```bash
sudo ss -lnup
```

**Find SSH listener:**

```bash
sudo ss -lntp | grep ':22'
```

**Find RDP-related TCP listener:**

```bash
sudo ss -lntp | grep ':3389'
```

**Find VNC listeners:**

```bash
sudo ss -lntp | grep -E ':59[0-9][0-9]'
```

**Check a remote SSH port:**

```bash
nc -zv server.example.com 22
```

**Check multiple remote TCP ports:**

```bash
for port in 22 23 21 3389 5985 5986 873 445; do
    nc -zvw3 server.example.com "$port"
done
```

**Check a UDP endpoint:**

```bash
nc -zvu vpn.example.com 51820
```

UDP scanning results are less conclusive than TCP connection tests because UDP services do not necessarily respond to probes.

# 🗁 Checking Remote Access Ports on Windows

PowerShell provides built-in tools for testing TCP connectivity and inspecting network endpoints.

**Test SSH:**

```powershell
Test-NetConnection -ComputerName server.example.com -Port 22
```

**Test RDP:**

```powershell
Test-NetConnection -ComputerName server.example.com -Port 3389
```

**Test WinRM:**

```powershell
Test-NetConnection -ComputerName server.example.com -Port 5985
```

**Test SMB:**

```powershell
Test-NetConnection -ComputerName server.example.com -Port 445
```

**List listening TCP connections:**

```powershell
Get-NetTCPConnection -State Listen
```

**Find a process using a port:**

```powershell
Get-NetTCPConnection -LocalPort 3389 |
    Select-Object LocalAddress, LocalPort, State, OwningProcess
```

**Find the process name:**

```powershell
Get-Process -Id <PID>
```

Replace `<PID>` with the process ID returned by the previous command.

# 🗁 Firewall Configuration for Remote Access

Firewall rules should allow only the remote access services that are actually required.

**UFW — Allow SSH:**

```bash
sudo ufw allow 22/tcp
```

**Allow SSH from a trusted IP address:**

```bash
sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
```

**Allow RDP:**

```bash
sudo ufw allow 3389/tcp
sudo ufw allow 3389/udp
```

**Allow VNC:**

```bash
sudo ufw allow 5900/tcp
```

**Allow WireGuard:**

```bash
sudo ufw allow 51820/udp
```

**Allow OpenVPN over UDP:**

```bash
sudo ufw allow 1194/udp
```

**Allow WinRM over HTTPS:**

```bash
sudo ufw allow 5986/tcp
```

**List firewall rules:**

```bash
sudo ufw status numbered
```

**Remove a rule:**

```bash
sudo ufw delete <rule-number>
```

Before enabling or modifying firewall rules on a remote server, ensure that the active administration connection will remain permitted. Otherwise, the firewall change can interrupt remote access.

# 🗁 Windows Firewall Configuration

Windows Defender Firewall can manage inbound remote access rules.

**Allow SSH inbound:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow SSH" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 22 `
  -Action Allow
```

**Allow RDP inbound:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow RDP" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 3389 `
  -Action Allow
```

**Restrict SSH to a trusted IP address:**

```powershell
New-NetFirewallRule `
  -DisplayName "Allow SSH from Trusted Host" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 22 `
  -RemoteAddress 192.168.1.100 `
  -Action Allow
```

**List matching firewall rules:**

```powershell
Get-NetFirewallRule -DisplayName "*SSH*"
```

**Remove a firewall rule:**

```powershell
Remove-NetFirewallRule -DisplayName "Allow SSH"
```

# 🗁 Remote Access Troubleshooting

Remote access failures can originate from DNS, routing, firewall rules, service configuration, authentication, or encryption settings.

| Symptom | Possible Cause | Investigation |
|---|---|---|
| Connection refused | Service not listening or actively rejecting connections | Check service status and listening port |
| Connection timed out | Firewall or routing problem | Check network path and firewall rules |
| SSH permission denied | Incorrect credentials or key permissions | Verify username, key, and authentication settings |
| SSH host key warning | Server identity changed or known-host entry differs | Verify server identity before updating known hosts |
| RDP connection unavailable | Remote Desktop disabled or blocked | Check TermService, RDP settings, and firewall |
| VNC connection failure | Incorrect display or server configuration | Verify VNC display and port |
| WinRM authentication failure | Authentication or policy mismatch | Inspect WinRM configuration and authentication settings |
| VPN tunnel unavailable | Incorrect endpoint, keys, routes, or firewall rules | Inspect VPN configuration and logs |
| SFTP authentication failure | Invalid credentials or SSH restrictions | Verify account permissions and SSH server configuration |
| Intermittent SSH sessions | Network instability or idle timeout | Inspect network quality and SSH keepalive settings |

**Troubleshooting workflow:**

```mermaid
flowchart TD
    A["Remote connection fails"] --> B["Check hostname and DNS"]
    B --> C["Check network reachability"]
    C --> D["Test the destination port"]
    D --> E{"Port reachable?"}
    E -->|No| F["Inspect firewall, routing and service listener"]
    F --> G["Verify remote service status"]
    G --> D
    E -->|Yes| H["Attempt protocol-level connection"]
    H --> I{"Authentication successful?"}
    I -->|No| J["Inspect credentials, keys and authentication policy"]
    I -->|Yes| K["Check permissions and application configuration"]
```

**Check SSH logs on Linux:**

```bash
sudo journalctl -u ssh -n 100 --no-pager
```

On systems using the `sshd` service name:

```bash
sudo journalctl -u sshd -n 100 --no-pager
```

**Check SSH configuration syntax:**

```bash
sudo sshd -t
```

**Check Windows Remote Desktop service:**

```powershell
Get-Service TermService
```

**Check WinRM service:**

```powershell
Get-Service WinRM
```

# 🗁 Remote Access Security Best Practices

Remote access services provide powerful administrative capabilities. Exposing them without appropriate controls creates significant security risks.

1. **Prefer SSH over Telnet and RSH:** Use encrypted protocols for remote command execution.
2. **Use SSH public-key authentication:** Prefer managed keys over password-only authentication where practical.
3. **Disable direct root login:** Use individual administrative accounts and controlled privilege escalation.
4. **Restrict source IP addresses:** Permit remote administration only from trusted networks or VPN endpoints.
5. **Protect RDP:** Enable Network Level Authentication and use VPN or Remote Desktop Gateway access.
6. **Encrypt VNC sessions:** Use secure transport or an encrypted tunnel.
7. **Secure WinRM:** Configure authentication policies and HTTPS where required.
8. **Avoid obsolete protocols:** Do not deploy Telnet, RSH, or PPTP for modern administrative access.
9. **Use VPNs for private access:** Keep management interfaces off public networks whenever possible.
10. **Monitor authentication attempts:** Review failed logins and unexpected remote sessions.
11. **Use multi-factor authentication:** Apply MFA to remote access systems where supported.
12. **Manage SSH keys:** Rotate, revoke, and audit authorized keys.
13. **Keep remote access software updated:** Patch SSH servers, VPN software, remote desktop services, and clients.
14. **Limit port forwarding:** Restrict unnecessary SSH tunneling and forwarding capabilities.
15. **Document access policies:** Maintain records of permitted users, source networks, ports, and service owners.

# 🗁 Quick Reference

| Service | Port | Protocol |
|---|---:|---|
| SSH | 22 | TCP |
| SFTP | 22 | TCP |
| SCP | 22 | TCP |
| Telnet | 23 | TCP |
| FTP Control | 21 | TCP |
| FTP Active Data | 20 | TCP |
| FTPS Explicit | 21 | TCP |
| FTPS Implicit | 990 | TCP |
| TFTP | 69 | UDP |
| RSH | 514 | TCP |
| RDP | 3389 | TCP / UDP |
| VNC | 5900+ | TCP |
| WinRM HTTP | 5985 | TCP |
| WinRM HTTPS | 5986 | TCP |
| rsync Daemon | 873 | TCP |
| Mosh | 60000–61000 | UDP |
| WireGuard | 51820 | UDP |
| OpenVPN | 1194 | UDP / TCP |
| IKE / ISAKMP | 500 | UDP |
| IPsec NAT-T | 4500 | UDP |
| L2TP | 1701 | UDP |
| PPTP Control | 1723 | TCP |
| PPTP Data | 47 | GRE |
| SMB | 445 | TCP |
| NFS | 2049 | TCP / UDP |

# 🗁 Important Notes

* SSH, SFTP, and SCP normally share TCP port `22`.
* RDP commonly uses TCP and UDP port `3389`.
* VNC commonly uses TCP port `5900` and subsequent ports for additional displays.
* WinRM uses TCP `5985` for HTTP and TCP `5986` for HTTPS by default.
* FTP passive mode requires additional configured data ports.
* TFTP uses UDP `69` for initial requests, while transfer traffic uses negotiated ports.
* WireGuard and OpenVPN ports are configurable; their listed values are common defaults.
* IPsec ESP and AH use IP protocol numbers, not TCP or UDP ports.
* A successful port test does not guarantee successful authentication or an operational remote session.
* Always verify the actual service configuration before creating firewall rules.
