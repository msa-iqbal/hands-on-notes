# SSH (Secure Shell) in Linux

SSH stands for Secure Shell.

It is a cryptographic network protocol used to securely access and manage remote computers over an unsecured network.

SSH provides encrypted communication between a client and a server.

It is commonly used for:

* Remote Linux server administration.
* Secure command-line access.
* Remote command execution.
* File transfers.
* Secure file synchronization.
* SSH tunneling and port forwarding.
* Git operations using SSH authentication.
* Automated server management.

SSH typically uses TCP port `22`.

# 🗁 Understand SSH Architecture

### 🖆 SSH Client

An SSH client initiates a connection to a remote SSH server.

Common Linux SSH client commands:

```bash
ssh
scp
sftp
ssh-keygen
ssh-agent
ssh-add
```

### 🖆 SSH Server

The SSH server accepts incoming connections and provides remote access.

The commonly used Linux SSH server implementation is OpenSSH.

Its server daemon is:

```text
sshd
```

The main configuration file is:

```text
/etc/ssh/sshd_config
```

### 🖆 SSH Connection Flow

A typical SSH connection follows these steps:

1. The client connects to the server's SSH port.
2. The client and server negotiate protocol and cryptographic algorithms.
3. They establish encrypted communication.
4. The server proves its identity using its host key.
5. The client authenticates using a password, public key, or another supported method.
6. The server grants access according to the authenticated account's permissions.

### 🖆 SSH Authentication Methods

Common authentication methods include:

* Password authentication.
* Public-key authentication.
* Host-based authentication.
* Keyboard-interactive authentication.
* Certificate-based authentication.

Public-key authentication is widely used for server administration and automation.

# 🗁 Install OpenSSH

Ubuntu separates SSH client and server functionality into different packages.

### 🖆 Install the SSH Client

```bash
sudo apt update
sudo apt install openssh-client
```

Verify installation:

```bash
ssh -V
```

### 🖆 Install the SSH Server

```bash
sudo apt update
sudo apt install openssh-server
```

The SSH server provides the `sshd` service.

### 🖆 Check SSH Service Status

```bash
sudo systemctl status ssh
```

On Ubuntu, the service is commonly named `ssh`.

The daemon executable itself is named `sshd`.

### 🖆 Start SSH

```bash
sudo systemctl start ssh
```

### 🖆 Enable SSH at Boot

```bash
sudo systemctl enable ssh
```

### 🖆 Restart SSH

```bash
sudo systemctl restart ssh
```

### 🖆 Reload SSH Configuration

```bash
sudo systemctl reload ssh
```

Reloading applies supported configuration changes without a full service restart.

### 🖆 Stop SSH

```bash
sudo systemctl stop ssh
```

# 🗁 Understand SSH Configuration Files

OpenSSH uses different configuration files for clients and servers.

### 🖆 Server Configuration

Main server configuration:

```text
/etc/ssh/sshd_config
```

This controls settings such as:

* Listening port.
* Authentication methods.
* Root login.
* Public-key authentication.
* Password authentication.
* Allowed users and groups.
* Session and connection behavior.

Edit the server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

### 🖆 Client Configuration

System-wide client configuration:

```text
/etc/ssh/ssh_config
```

Per-user client configuration:

```text
~/.ssh/config
```

Client configuration can define:

* Default usernames.
* Remote hostnames.
* SSH ports.
* Identity files.
* Connection timeouts.
* Proxy commands.
* Host-specific settings.

### 🖆 Inspect SSH Host Keys

SSH servers use host keys to establish their identity.

Inspect available host keys:

```bash
sudo ls -l /etc/ssh/ssh_host_*
```

These keys are different from the user authentication keys stored in `~/.ssh/`.

# 🗁 Connect to a Remote Linux Server

### 🖆 Basic SSH Connection

```bash
ssh username@server_ip
```

Example:

```bash
ssh admin@192.168.1.100
```

Replace the username and IP address with the actual remote account and server address.

### 🖆 Connect Using a Hostname

```bash
ssh admin@server.example.com
```

The hostname must resolve to the server's IP address.

### 🖆 Connect Using a Custom Port

If the server listens on port `2222`:

```bash
ssh -p 2222 admin@192.168.1.100
```

### 🖆 Connect with a Specific Username

```bash
ssh -l admin 192.168.1.100
```

### 🖆 Execute a Remote Command

```bash
ssh admin@192.168.1.100 "hostname"
```

Execute multiple commands:

```bash
ssh admin@192.168.1.100 "whoami && uptime && df -h"
```

### 🖆 Run a Remote Command with Elevated Privileges

```bash
ssh admin@192.168.1.100 "sudo systemctl status nginx"
```

The remote account must have permission to execute the requested command through `sudo`.

# 🗁 Understand SSH Host Verification

When connecting to an SSH server for the first time, the client may display a message similar to:

```text
The authenticity of host '192.168.1.100' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

This message indicates that the client has not yet established trust for the server's host key.

### 🖆 Understand Known Hosts

SSH stores trusted server host keys in:

```text
~/.ssh/known_hosts
```

System-wide known hosts may also be configured.

After accepting a host key, the client records it so that future connections can detect unexpected changes.

### 🖆 Verify the Server Fingerprint

Before trusting a server for the first time, compare the displayed fingerprint with one obtained through a trusted channel.

On the server, inspect host key fingerprints:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

A matching fingerprint helps establish that the client is connecting to the intended server.

### 🖆 Understand Host Key Changes

If a server is reinstalled or its host keys are replaced, the client may display a warning:

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

Do not automatically ignore this warning.

First verify whether the server's host key change is legitimate.

If the change is confirmed, remove the old entry:

```bash
ssh-keygen -R 192.168.1.100
```

For a custom port:

```bash
ssh-keygen -R "[192.168.1.100]:2222"
```

Reconnect and verify the new fingerprint.

# 🗁 Generate SSH Keys

Public-key authentication uses a key pair:

* Private key: remains secret on the client.
* Public key: is installed on the remote server.

### 🖆 Generate an ED25519 Key Pair

```bash
ssh-keygen -t ed25519 -C "admin@example.com"
```

The command asks where to save the key.

The default location is:

```text
~/.ssh/id_ed25519
```

The public key is saved as:

```text
~/.ssh/id_ed25519.pub
```

### 🖆 Set a Passphrase

During key generation, SSH asks for an optional passphrase.

A passphrase encrypts the private key at rest.

It provides additional protection if someone obtains a copy of the private key file.

### 🖆 Understand RSA Keys

RSA keys are another supported SSH key type.

Generate a 4096-bit RSA key:

```bash
ssh-keygen -t rsa -b 4096 -C "admin@example.com"
```

ED25519 is generally a good default for modern OpenSSH deployments.

### 🖆 List Generated Keys

```bash
ls -la ~/.ssh/
```

### 🖆 Display a Public Key

```bash
cat ~/.ssh/id_ed25519.pub
```

A public key can be shared with servers and Git hosting services.

Never share the private key:

```text
~/.ssh/id_ed25519
```

# 🗁 Configure Public-Key Authentication

Public-key authentication allows users to connect without entering their account password each time.

### 🖆 Understand Authorized Keys

The remote SSH server checks authorized public keys in:

```text
~/.ssh/authorized_keys
```

Each authorized public key is normally stored on a separate line.

### 🖆 Copy a Public Key to a Remote Server

Use:

```bash
ssh-copy-id username@server_ip
```

Example:

```bash
ssh-copy-id admin@192.168.1.100
```

Specify a public key:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub admin@192.168.1.100
```

This command connects to the server and installs the public key in the account's authorized keys.

### 🖆 Install a Public Key Manually

Display the public key on the client:

```bash
cat ~/.ssh/id_ed25519.pub
```

On the remote server, create the SSH directory:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Open the authorized keys file:

```bash
nano ~/.ssh/authorized_keys
```

Paste the complete public key on a single line.

Set permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

The directory and file must be owned by the appropriate remote user.

### 🖆 Connect Using the Private Key

```bash
ssh -i ~/.ssh/id_ed25519 admin@192.168.1.100
```

### 🖆 Verify Public-Key Authentication

Run:

```bash
ssh -v admin@192.168.1.100
```

Look for messages indicating that the public key was offered and accepted.

# 🗁 Manage SSH Permissions

OpenSSH checks permissions on important SSH files.

Incorrect permissions or ownership can cause authentication failures.

### 🖆 Recommended Client Permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/known_hosts
chmod 600 ~/.ssh/config
```

Only apply commands to files that exist.

### 🖆 Recommended Server Permissions

On the remote account:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Check ownership:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

The SSH directory and authorized keys file should be owned by the account that uses them.

# 🗁 Manage SSH Keys with ssh-agent

`ssh-agent` stores unlocked private keys in memory so that users do not need to enter their key passphrase repeatedly.

### 🖆 Start ssh-agent

```bash
eval "$(ssh-agent -s)"
```

### 🖆 Add a Private Key

```bash
ssh-add ~/.ssh/id_ed25519
```

Enter the passphrase if requested.

### 🖆 List Loaded Keys

```bash
ssh-add -l
```

### 🖆 Display Public Keys from Loaded Identities

```bash
ssh-add -L
```

### 🖆 Remove a Specific Key

```bash
ssh-add -d ~/.ssh/id_ed25519
```

### 🖆 Remove All Loaded Keys

```bash
ssh-add -D
```

# 🗁 Configure SSH Client Shortcuts

The SSH client configuration file allows users to define reusable connection profiles.

### 🖆 Create the SSH Configuration File

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/config
```

### 🖆 Configure a Host Alias

Example:

```sshconfig
Host production
    HostName 192.168.1.100
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Connect using the alias:

```bash
ssh production
```

### 🖆 Configure Multiple Servers

```sshconfig
Host production
    HostName 192.168.1.100
    User admin
    IdentityFile ~/.ssh/id_ed25519

Host staging
    HostName 192.168.1.110
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519

Host database
    HostName db.example.local
    User dbadmin
    IdentityFile ~/.ssh/database_key
```

Connect:

```bash
ssh production
ssh staging
ssh database
```

### 🖆 Set Global Client Options

```sshconfig
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    ConnectTimeout 10
```

These settings apply to matching hosts unless overridden by more specific configuration.

Set restrictive permissions:

```bash
chmod 600 ~/.ssh/config
```

# 🗁 Transfer Files with SCP

SCP stands for Secure Copy Protocol.

The `scp` command transfers files between local and remote systems over SSH.

### 🖆 Copy a Local File to a Remote Server

```bash
scp report.txt admin@192.168.1.100:/home/admin/
```

### 🖆 Copy a Remote File to the Local System

```bash
scp admin@192.168.1.100:/home/admin/report.txt .
```

### 🖆 Copy a Directory Recursively

```bash
scp -r website/ admin@192.168.1.100:/home/admin/
```

### 🖆 Use a Custom SSH Port

```bash
scp -P 2222 report.txt admin@192.168.1.100:/home/admin/
```

Notice that SCP uses uppercase `-P` for the port option.

### 🖆 Specify a Private Key

```bash
scp -i ~/.ssh/id_ed25519 report.txt admin@192.168.1.100:/home/admin/
```

Modern OpenSSH SCP uses SFTP internally by default. The `scp` command name remains available for compatibility.

# 🗁 Transfer Files with SFTP

SFTP stands for SSH File Transfer Protocol.

It provides an interactive interface for transferring files over SSH.

### 🖆 Connect to an SFTP Server

```bash
sftp admin@192.168.1.100
```

### 🖆 List Remote Files

```text
ls
```

### 🖆 Display Remote Working Directory

```text
pwd
```

### 🖆 Display Local Working Directory

```text
lpwd
```

### 🖆 Upload a File

```text
put report.txt
```

### 🖆 Download a File

```text
get report.txt
```

### 🖆 Upload a Directory

```text
put -r website/
```

### 🖆 Download a Directory

```text
get -r website/
```

### 🖆 Exit SFTP

```text
exit
```

# 🗁 Securely Synchronize Files with rsync over SSH

`rsync` synchronizes files and directories efficiently.

It transfers only the necessary changes when possible.

### 🖆 Install rsync

```bash
sudo apt update
sudo apt install rsync
```

### 🖆 Synchronize a Local Directory to a Remote Server

```bash
rsync -avz website/ admin@192.168.1.100:/var/www/website/
```

Options:

| Option | Meaning |
|---|---|
| `-a` | Archive mode |
| `-v` | Verbose output |
| `-z` | Compress data during transfer |

### 🖆 Synchronize a Remote Directory to the Local System

```bash
rsync -avz admin@192.168.1.100:/var/www/website/ ./website/
```

### 🖆 Use a Custom SSH Port

```bash
rsync -avz -e "ssh -p 2222" website/ admin@192.168.1.100:/var/www/website/
```

### 🖆 Preview Changes Before Synchronization

```bash
rsync -avzn website/ admin@192.168.1.100:/var/www/website/
```

The `-n` option performs a dry run.

Review the planned changes before executing a real synchronization.

### 🖆 Understand Trailing Slashes

Compare:

```bash
rsync -av source/ destination/
```

This copies the contents of `source` into `destination`.

```bash
rsync -av source destination/
```

This copies the `source` directory itself into `destination`.

# 🗁 Configure SSH Server Security

SSH server security should follow the principle of least privilege.

### 🖆 Edit the SSH Server Configuration

```bash
sudo nano /etc/ssh/sshd_config
```

Common settings include:

```text
Port 22
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes
```

These settings are examples, not a complete security policy.

`PasswordAuthentication yes` allows password-based authentication.

If public-key-only authentication is required, configure:

```text
PasswordAuthentication no
```

Before disabling password authentication, verify that public-key access works for every required administrative account.

### 🖆 Disable Direct Root Login

Configure:

```text
PermitRootLogin no
```

Administrators can connect using an ordinary account and use `sudo` for privileged operations.

### 🖆 Restrict Allowed Users

Example:

```text
AllowUsers admin deploy
```

Only the specified accounts are allowed to authenticate through SSH.

### 🖆 Restrict Allowed Groups

Example:

```text
AllowGroups sshusers
```

Only members of the specified group are allowed to authenticate.

### 🖆 Configure an SSH Login Banner

Configure:

```text
Banner /etc/issue.net
```

Create or edit the banner:

```bash
sudo nano /etc/issue.net
```

A banner can display an administrative access notice before authentication.

### 🖆 Change the SSH Listening Port

Example:

```text
Port 2222
```

Changing the port can reduce automated scanning noise but does not replace authentication controls or firewall restrictions.

When changing the port, update the firewall and any network security rules.

### 🖆 Validate SSH Configuration

Before reloading or restarting SSH:

```bash
sudo sshd -t
```

No output normally indicates that the configuration passed syntax validation.

Inspect the effective configuration:

```bash
sudo sshd -T
```

### 🖆 Apply SSH Configuration

```bash
sudo systemctl reload ssh
```

Keep an existing administrative session open while testing a new connection.

This helps avoid losing access because of a configuration error.

# 🗁 Configure the Linux Firewall for SSH

A firewall must allow incoming SSH traffic on the configured port.

### 🖆 Check UFW Status

```bash
sudo ufw status verbose
```

### 🖆 Allow the Default SSH Service

```bash
sudo ufw allow OpenSSH
```

Alternatively:

```bash
sudo ufw allow 22/tcp
```

### 🖆 Allow a Custom SSH Port

For an SSH server listening on port `2222`:

```bash
sudo ufw allow 2222/tcp
```

### 🖆 Restrict SSH to a Specific Network

Example:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

This permits SSH connections from the specified subnet.

### 🖆 Enable UFW

```bash
sudo ufw enable
```

Before enabling a firewall on a remote server, ensure that the active SSH connection is permitted.

### 🖆 Verify Firewall Rules

```bash
sudo ufw status numbered
```

# 🗁 Inspect SSH Network Connections

### 🖆 Check the SSH Listening Port

```bash
sudo ss -tlnp | grep ssh
```

This helps identify whether the SSH daemon is listening.

### 🖆 Display SSH Connections

```bash
sudo ss -tnp
```

Look for established TCP connections involving the SSH port.

### 🖆 Check the SSH Server Process

```bash
ps aux | grep '[s]shd'
```

### 🖆 Check SSH Logs

On Ubuntu systems using systemd:

```bash
sudo journalctl -u ssh
```

Show recent logs:

```bash
sudo journalctl -u ssh -n 50
```

Follow logs in real time:

```bash
sudo journalctl -u ssh -f
```

Authentication messages may also be recorded in:

```text
/var/log/auth.log
```

Inspect:

```bash
sudo tail -f /var/log/auth.log
```

# 🗁 Troubleshoot SSH Connections

### 🖆 Problem: Connection Refused

Example:

```text
ssh: connect to host 192.168.1.100 port 22: Connection refused
```

Possible causes:

* SSH server is not running.
* SSH server is not listening on the requested port.
* The destination address is incorrect.
* A firewall is actively rejecting the connection.

Inspect the server:

```bash
sudo systemctl status ssh
sudo ss -tlnp | grep ssh
```

### 🖆 Problem: Connection Timed Out

Example:

```text
ssh: connect to host 192.168.1.100 port 22: Connection timed out
```

Check:

```bash
ping -c 4 192.168.1.100
ip route
```

Inspect firewall configuration:

```bash
sudo ufw status verbose
```

Also check:

* Network connectivity.
* Server IP address.
* Router and firewall rules.
* SSH listening port.
* Cloud firewall or security group rules.

A failed ping does not necessarily mean the server is unavailable because ICMP may be blocked.

### 🖆 Problem: Permission Denied

Example:

```text
Permission denied (publickey,password).
```

Check:

* Username.
* Authentication method.
* Public key installation.
* Private key selection.
* File ownership.
* SSH directory permissions.
* Server authentication settings.

Use verbose debugging:

```bash
ssh -vvv admin@192.168.1.100
```

### 🖆 Problem: Public Key Authentication Fails

Inspect client keys:

```bash
ls -la ~/.ssh/
```

Inspect remote authorized keys:

```bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

Verify ownership and permissions.

Check the server logs:

```bash
sudo journalctl -u ssh -n 100
```

### 🖆 Problem: SSH Host Key Verification Failed

Inspect the known-host entry:

```bash
ssh-keygen -F 192.168.1.100
```

Verify the server fingerprint through a trusted channel.

If the key change is legitimate, remove the outdated entry:

```bash
ssh-keygen -R 192.168.1.100
```

### 🖆 Problem: SSH Service Fails to Start

Validate the configuration:

```bash
sudo sshd -t
```

Inspect service logs:

```bash
sudo journalctl -u ssh -n 100
```

Check:

* Invalid configuration directives.
* Port conflicts.
* Missing host keys.
* Incorrect file permissions.
* Address binding problems.

# 🗁 Understand SSH Tunneling

SSH tunneling forwards network traffic through an encrypted SSH connection.

It is useful for securely accessing services that are not directly exposed to the network.

### 🖆 Local Port Forwarding

Local forwarding exposes a remote service through a local port.

Example:

```bash
ssh -L 8080:127.0.0.1:80 admin@192.168.1.100
```

The local system can access the remote server's web service through:

```text
http://127.0.0.1:8080
```

The connection path is:

```text
Local application
      |
      v
127.0.0.1:8080
      |
      v
SSH encrypted tunnel
      |
      v
Remote server:127.0.0.1:80
```

### 🖆 Remote Port Forwarding

Remote forwarding exposes a service from the SSH client side through a port on the SSH server side.

Example:

```bash
ssh -R 9000:127.0.0.1:3000 admin@192.168.1.100
```

This forwards connections to the server's remote port `9000` to port `3000` on the SSH client's machine.

The server's SSH configuration may restrict remote forwarding and network binding.

### 🖆 Dynamic Port Forwarding

Dynamic forwarding creates a local SOCKS proxy.

Example:

```bash
ssh -D 1080 admin@192.168.1.100
```

Configure an application to use:

```text
SOCKS5
127.0.0.1
1080
```

Application traffic configured to use this proxy travels through the SSH connection.

### 🖆 Create a Tunnel Without an Interactive Shell

Use:

```bash
ssh -N -L 8080:127.0.0.1:80 admin@192.168.1.100
```

The `-N` option prevents execution of a remote command.

The connection is used only for forwarding.

# 🗁 Understand SSH Jump Hosts

A jump host is an intermediate server used to reach another server.

It is commonly used in private infrastructure environments.

### 🖆 Connect Through a Jump Host

```bash
ssh -J gateway@203.0.113.10 admin@192.168.1.100
```

The client connects through the gateway to reach the internal server.

### 🖆 Configure a Jump Host in SSH Config

```sshconfig
Host gateway
    HostName 203.0.113.10
    User gateway

Host internal-server
    HostName 192.168.1.100
    User admin
    ProxyJump gateway
```

Connect:

```bash
ssh internal-server
```

The `ProxyJump` directive simplifies access to private servers.

# 🗁 Use SSH for Git Operations

SSH authentication is widely used with Git hosting platforms.

### 🖆 Generate a Dedicated Git SSH Key

```bash
ssh-keygen -t ed25519 -C "git@example.com"
```

Save it using a dedicated filename:

```text
~/.ssh/id_ed25519_git
```

### 🖆 Add the Key to ssh-agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_git
```

### 🖆 Configure Git SSH Identity

Edit:

```bash
nano ~/.ssh/config
```

Add:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_git
    IdentitiesOnly yes
```

### 🖆 Copy the Public Key

```bash
cat ~/.ssh/id_ed25519_git.pub
```

Add the public key to the SSH key settings of the relevant Git hosting account.

### 🖆 Test Git Hosting Authentication

```bash
ssh -T git@github.com
```

The hosting service should return an authentication confirmation.

Many Git hosting services do not provide interactive shell access through SSH.

### 🖆 Clone a Repository Using SSH

```bash
git clone git@github.com:username/repository.git
```

### 🖆 Verify the Git Remote URL

```bash
git remote -v
```

# 🗁 Automate SSH Tasks

SSH can execute remote commands without an interactive shell.

### 🖆 Run Multiple Remote Commands

```bash
ssh admin@192.168.1.100 \
  "uptime && free -h && df -h"
```

### 🖆 Execute a Remote Script

```bash
ssh admin@192.168.1.100 'bash -s' < maintenance.sh
```

The script is executed by the remote shell.

### 🖆 Use Batch Mode

```bash
ssh -o BatchMode=yes admin@192.168.1.100 "hostname"
```

Batch mode prevents interactive password or passphrase prompts.

The required key must already be available to the SSH client, typically through an agent or another supported key-loading mechanism.

### 🖆 Configure Connection Keepalive

```bash
ssh -o ServerAliveInterval=60 \
    -o ServerAliveCountMax=3 \
    admin@192.168.1.100
```

These options send periodic messages to detect an unresponsive connection.

# 🗁 Practical Exercises

### 🖆 Exercise: Install an SSH Server

Install OpenSSH Server on an Ubuntu machine:

```bash
sudo apt update
sudo apt install openssh-server
```

Enable and start the service:

```bash
sudo systemctl enable --now ssh
```

Verify:

```bash
sudo systemctl status ssh
```

### 🖆 Exercise: Connect to Another Linux Machine

Find the server's IP address:

```bash
ip -br address
```

Connect from another machine:

```bash
ssh username@server_ip
```

Verify the remote identity:

```bash
hostname
whoami
```

### 🖆 Exercise: Configure Key-Based Authentication

Generate a key:

```bash
ssh-keygen -t ed25519
```

Copy the public key:

```bash
ssh-copy-id username@server_ip
```

Connect:

```bash
ssh username@server_ip
```

### 🖆 Exercise: Configure an SSH Alias

Create:

```text
~/.ssh/config
```

Add:

```sshconfig
Host lab-server
    HostName 192.168.1.100
    User admin
    IdentityFile ~/.ssh/id_ed25519
```

Connect:

```bash
ssh lab-server
```

### 🖆 Exercise: Transfer Files

Create a test file:

```bash
echo "SSH file transfer test" > test.txt
```

Upload:

```bash
scp test.txt admin@192.168.1.100:/home/admin/
```

Download:

```bash
scp admin@192.168.1.100:/home/admin/test.txt .
```

### 🖆 Exercise: Create an SSH Tunnel

Forward a remote web service:

```bash
ssh -N -L 8080:127.0.0.1:80 admin@192.168.1.100
```

Open:

```text
http://127.0.0.1:8080
```

Use `Ctrl + C` to close the tunnel.

### 🖆 Exercise: Troubleshoot SSH

Investigate a failed SSH connection using:

```bash
ssh -vvv admin@192.168.1.100
sudo systemctl status ssh
sudo ss -tlnp | grep ssh
sudo journalctl -u ssh -n 50
sudo ufw status verbose
```

Identify whether the issue is related to:

* Network connectivity.
* Server availability.
* Port configuration.
* Firewall rules.
* Authentication.
* Host key verification.

# 🗁 Knowledge Check

### 🖆 Questions

1. What does SSH stand for?
2. What is the default SSH server port?
3. What is the difference between SSH client and SSH server?
4. What is the purpose of `sshd`?
5. Where is the main SSH server configuration file?
6. How do you install OpenSSH Server on Ubuntu?
7. What is the purpose of `known_hosts`?
8. What is the difference between a private key and a public key?
9. What does `ssh-keygen` do?
10. What is the purpose of `ssh-copy-id`?
11. Why are SSH file permissions important?
12. What does `ssh-agent` do?
13. What is the purpose of `~/.ssh/config`?
14. What is the difference between SCP and SFTP?
15. What is the purpose of `rsync` over SSH?
16. What does `PermitRootLogin no` do?
17. Why should SSH configuration be validated before reloading?
18. What is SSH local port forwarding?
19. What is a jump host?
20. How can SSH be used for Git authentication?

# 🗁 Key Takeaways

* SSH provides encrypted remote access to Linux systems.
* OpenSSH is a widely used SSH implementation.
* The SSH server daemon is called `sshd`.
* Ubuntu commonly manages the server through the `ssh` systemd service.
* SSH uses host keys to establish server identity.
* Public-key authentication uses a private and public key pair.
* The `authorized_keys` file stores permitted public keys.
* `ssh-agent` manages unlocked private keys in memory.
* `~/.ssh/config` provides reusable client connection settings.
* SCP and SFTP transfer files securely over SSH.
* rsync can synchronize files through SSH.
* SSH tunneling supports local, remote, and dynamic port forwarding.
* SSH jump hosts provide access to private network systems.
* Firewall rules must permit the configured SSH port.
* SSH configuration should be validated before applying changes.
* Strong authentication, restricted access, and host key verification are essential parts of SSH administration.

# 🗁 Further Reading

* OpenSSH Manual Pages: <https://www.openssh.com/manual.html>
* OpenSSH Project: <https://www.openssh.com/>
* Ubuntu OpenSSH Documentation: <https://documentation.ubuntu.com/server/how-to/security/openssh-server/>
* SSH Protocol Architecture — RFC 4251: <https://www.rfc-editor.org/rfc/rfc4251>
* SSH Transport Layer Protocol — RFC 4253: <https://www.rfc-editor.org/rfc/rfc4253>
* SSH Authentication Protocol — RFC 4252: <https://www.rfc-editor.org/rfc/rfc4252>
* SSH Connection Protocol — RFC 4254: <https://www.rfc-editor.org/rfc/rfc4254>
* rsync Documentation: <https://rsync.samba.org/documentation.html>
