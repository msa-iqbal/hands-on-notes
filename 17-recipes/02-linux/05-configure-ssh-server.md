# Configure an SSH Server on Linux

SSH (Secure Shell) is a cryptographic network protocol used to access and manage remote systems securely over an untrusted network.

Linux administrators commonly use SSH for remote server administration, secure command execution, file transfers, application deployment, and automation.

OpenSSH is the most widely used SSH implementation on Linux. It provides the SSH server daemon (`sshd`), client utilities, secure file transfer, and key-management tools.

This recipe explains how to install, configure, secure, troubleshoot, and manage an OpenSSH server.

# 🗁 Objectives

After completing this recipe, you should be able to:

* Understand SSH and the OpenSSH architecture.
* Install and manage the OpenSSH server.
* Configure SSH server settings.
* Connect to a remote Linux server.
* Authenticate using passwords and SSH keys.
* Configure key-based authentication.
* Change the SSH listening port.
* Restrict user access.
* Configure firewall rules for SSH.
* Inspect SSH logs and troubleshoot connection problems.
* Apply SSH security best practices.

# 🗁 Prerequisites

* A Linux server running Ubuntu, Debian, Fedora, or another supported distribution.
* Administrative privileges through `sudo`.
* Network connectivity between the client and server.
* A client computer with an SSH client installed.
* Access to the server console or another recovery method when changing remote SSH settings.

Check the operating system:

```bash
cat /etc/os-release
```

Check the current hostname:

```bash
hostnamectl
```

Display network addresses:

```bash
ip address
```

# 🗁 Understand SSH

SSH provides encrypted communication between a client and a server.

A typical SSH connection contains three main stages:

1. The client connects to the SSH server.
2. The client and server negotiate encryption and verify the server's host identity.
3. The client authenticates using an approved authentication method.

After authentication, the client can execute commands or transfer files according to the account's permissions.

# 🗁 SSH Architecture

The OpenSSH architecture includes:

| Component | Purpose |
|---|---|
| `ssh` | SSH client used to connect to remote systems |
| `sshd` | SSH server daemon |
| `ssh-keygen` | Generates and manages SSH keys |
| `ssh-agent` | Holds private keys for authentication |
| `ssh-add` | Adds keys to an SSH agent |
| `scp` | Copies files securely over SSH |
| `sftp` | Provides interactive secure file transfer |
| `ssh-keyscan` | Retrieves SSH server public host keys |

# 🗁 SSH Connection Flow

```mermaid
flowchart TD
    A["SSH Client"] --> B["TCP Connection"]
    B --> C["SSH Server: sshd"]
    C --> D["Key Exchange"]
    D --> E["Server Host Verification"]
    E --> F["User Authentication"]
    F --> G{"Authentication Successful?"}
    G -->|Yes| H["Encrypted SSH Session"]
    G -->|No| I["Connection Rejected"]
    H --> J["Remote Shell or Command"]
```

# 🗁 Default SSH Port

SSH uses TCP port `22` by default.

The server normally listens on:

```text
0.0.0.0:22
[::]:22
```

The actual listening addresses depend on the server's network configuration and SSH daemon settings.

Check whether port 22 is listening:

```bash
sudo ss -tlnp | grep ':22'
```

# 🗁 Step 1: Install the OpenSSH Server

The installation command depends on the Linux distribution.

**Ubuntu and Debian**

Update package information:

```bash
sudo apt update
```

Install OpenSSH Server:

```bash
sudo apt install openssh-server -y
```

**Fedora**

```bash
sudo dnf install openssh-server -y
```

**RHEL and compatible distributions**

```bash
sudo dnf install openssh-server -y
```

On older systems using YUM:

```bash
sudo yum install openssh-server -y
```

Verify the SSH daemon binary:

```bash
command -v sshd
```

Check the installed version:

```bash
ssh -V
```

The `ssh -V` command reports the SSH client version. To inspect the server binary version, use:

```bash
sudo sshd -V
```

Some OpenSSH builds write version information to standard error.

# 🗁 Step 2: Start the SSH Service

Start the SSH server:

```bash
sudo systemctl start ssh
```

On Ubuntu and Debian, the service is commonly named `ssh`.

On Fedora, RHEL, and many other distributions, the service is commonly named `sshd`.

For those systems:

```bash
sudo systemctl start sshd
```

Check the service status:

```bash
sudo systemctl status ssh
```

Or:

```bash
sudo systemctl status sshd
```

A running service should report:

```text
Active: active (running)
```

# 🗁 Step 3: Enable SSH at Boot

Enable the SSH service on Ubuntu and Debian:

```bash
sudo systemctl enable ssh
```

Enable it on Fedora and RHEL:

```bash
sudo systemctl enable sshd
```

Enable and start the service together:

```bash
sudo systemctl enable --now ssh
```

Or:

```bash
sudo systemctl enable --now sshd
```

Verify:

```bash
systemctl is-enabled ssh
systemctl is-active ssh
```

Use `sshd` instead of `ssh` when that is the service name on your distribution.

# 🗁 Step 4: Identify the Server IP Address

Display all network interfaces:

```bash
ip address
```

Display assigned IPv4 addresses:

```bash
hostname -I
```

Inspect the default route:

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev enp0s3
```

Assume the server's reachable address is:

```text
192.168.1.100
```

The client will use this address to connect.

For a remote connection over the internet, use the server's reachable public address or an appropriate VPN or private network address. A private LAN address is not directly reachable from the public internet without suitable network routing.

# 🗁 Step 5: Connect to the SSH Server

From a Linux, macOS, or Windows terminal with an SSH client, run:

```bash
ssh username@server-ip
```

Example:

```bash
ssh alice@192.168.1.100
```

The first connection may display a host authenticity message.

Example:

```text
The authenticity of host '192.168.1.100' can't be established.
Are you sure you want to continue connecting?
```

Verify the server's host key fingerprint through a trusted channel before accepting it.

After verification, type:

```text
yes
```

The server's host key is stored in the client's `~/.ssh/known_hosts` file.

Enter the account password if password authentication is enabled.

After successful authentication, the client receives a remote shell.

# 🗁 Step 6: Execute a Remote Command

SSH can execute a command without opening an interactive shell.

Example:

```bash
ssh alice@192.168.1.100 "hostname"
```

Check system uptime:

```bash
ssh alice@192.168.1.100 "uptime"
```

Check disk usage:

```bash
ssh alice@192.168.1.100 "df -h"
```

Run multiple commands:

```bash
ssh alice@192.168.1.100 "whoami && hostname && uptime"
```

This is useful for remote administration and automation.

# 🗁 Step 7: Understand SSH Server Configuration

The main OpenSSH server configuration file is:

```text
/etc/ssh/sshd_config
```

Open it:

```bash
sudo nano /etc/ssh/sshd_config
```

Common settings include:

| Directive | Purpose |
|---|---|
| `Port` | SSH listening port |
| `ListenAddress` | Network address on which SSH listens |
| `PermitRootLogin` | Controls root login |
| `PasswordAuthentication` | Controls password authentication |
| `PubkeyAuthentication` | Controls public-key authentication |
| `PermitEmptyPasswords` | Controls empty-password authentication |
| `AllowUsers` | Restricts login to specified users |
| `AllowGroups` | Restricts login to specified groups |
| `DenyUsers` | Denies specified users |
| `DenyGroups` | Denies specified groups |
| `MaxAuthTries` | Maximum authentication attempts per connection |
| `LoginGraceTime` | Time allowed for authentication |
| `ClientAliveInterval` | Interval for server-side client activity checks |
| `ClientAliveCountMax` | Maximum unanswered client activity checks |
| `X11Forwarding` | Controls X11 forwarding |
| `AllowTcpForwarding` | Controls TCP forwarding |

Configuration directives may be overridden by included configuration files or by earlier matching rules. Review the complete effective configuration rather than assuming one edited line determines the final behavior.

# 🗁 Step 8: Back Up the SSH Configuration

Before making changes, create a backup:

```bash
sudo cp /etc/ssh/sshd_config \
  /etc/ssh/sshd_config.backup
```

Verify the backup:

```bash
sudo ls -l /etc/ssh/sshd_config*
```

On distributions using an `sshd_config.d` directory, inspect the included files as well:

```bash
sudo ls -la /etc/ssh/sshd_config.d/
```

Keep an existing SSH session open while changing remote access settings.

# 🗁 Step 9: Configure the SSH Listening Port

The default SSH port is `22`.

To use port `2222`, edit the configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```text
Port 2222
```

If the existing `Port 22` directive is active, replace it or configure the intended port according to the complete configuration.

Validate the configuration:

```bash
sudo sshd -t
```

If validation succeeds, the command normally produces no output.

Restart the service:

```bash
sudo systemctl restart ssh
```

Or:

```bash
sudo systemctl restart sshd
```

Verify the listening port:

```bash
sudo ss -tlnp | grep sshd
```

Connect using the new port:

```bash
ssh -p 2222 alice@192.168.1.100
```

**Important:** Configure the firewall to allow the new port before restarting SSH. Keep an existing administrative session or console access available until the new connection has been tested successfully.

# 🗁 Step 10: Configure Password Authentication

Password authentication allows users to authenticate with their account passwords.

Open the configuration file:

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```text
PasswordAuthentication yes
```

Validate:

```bash
sudo sshd -t
```

Reload or restart the service:

```bash
sudo systemctl reload ssh
```

Or:

```bash
sudo systemctl reload sshd
```

Password authentication also depends on account status, PAM configuration, and other authentication policies.

# 🗁 Step 11: Generate an SSH Key Pair

SSH key-based authentication uses a cryptographic key pair.

The key pair contains:

* Private key: kept securely on the client.
* Public key: installed on the server.

Generate an Ed25519 key pair:

```bash
ssh-keygen -t ed25519 -C "alice@workstation"
```

The command prompts for a location and an optional passphrase.

The default files are:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

Use a strong passphrase to protect the private key.

List the generated files:

```bash
ls -l ~/.ssh/
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Never share or upload the private key.

# 🗁 Step 12: Install the Public Key on the Server

The easiest method is `ssh-copy-id`.

Run:

```bash
ssh-copy-id alice@192.168.1.100
```

For a custom port:

```bash
ssh-copy-id -p 2222 alice@192.168.1.100
```

The command appends the public key to the remote user's:

```text
~/.ssh/authorized_keys
```

If `ssh-copy-id` is unavailable, install the key manually.

On the client:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the complete public key.

On the server, log in as the target user and run:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
```

Paste the public key as a single line.

Set the correct permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

Verify ownership:

```bash
chown -R "$USER":"$(id -gn)" ~/.ssh
```

For administrators configuring another user's account, use the correct target username and ownership rather than relying on the current shell user.

# 🗁 Step 13: Configure Public-Key Authentication

Open the server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```text
PubkeyAuthentication yes
```

Validate the configuration:

```bash
sudo sshd -t
```

Reload SSH:

```bash
sudo systemctl reload ssh
```

Check the effective configuration:

```bash
sudo sshd -T | grep -i pubkeyauthentication
```

# 🗁 Step 14: Test Key-Based Authentication

From the client:

```bash
ssh -i ~/.ssh/id_ed25519 alice@192.168.1.100
```

For a custom port:

```bash
ssh -i ~/.ssh/id_ed25519 -p 2222 alice@192.168.1.100
```

If the key is configured correctly, the server should authenticate the user using the key.

Test this successfully before disabling password authentication.

# 🗁 Step 15: Disable Password Authentication

After confirming that key-based authentication works, password authentication can be disabled.

Edit:

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```text
PasswordAuthentication no
```

Depending on the distribution and PAM configuration, review related settings such as:

```text
KbdInteractiveAuthentication no
```

Do not disable keyboard-interactive authentication without understanding whether the system relies on it for multi-factor or other authentication mechanisms.

Validate:

```bash
sudo sshd -t
```

Reload:

```bash
sudo systemctl reload ssh
```

Open a new terminal and test key-based access before closing the existing administrative session.

# 🗁 Step 16: Disable Direct Root Login

Direct root login is generally unnecessary for routine administration.

Edit:

```bash
sudo nano /etc/ssh/sshd_config
```

Set:

```text
PermitRootLogin no
```

Validate:

```bash
sudo sshd -t
```

Reload:

```bash
sudo systemctl reload ssh
```

Administrators can connect using their individual accounts and use `sudo` for privileged operations.

# 🗁 Step 17: Restrict SSH Access to Specific Users

The `AllowUsers` directive restricts SSH access to listed accounts.

Example:

```text
AllowUsers alice bob
```

You can also specify users with host restrictions:

```text
AllowUsers alice@192.168.1.*
```

The host pattern is evaluated against the connecting client's host identity as interpreted by OpenSSH.

Validate:

```bash
sudo sshd -t
```

Reload:

```bash
sudo systemctl reload ssh
```

Make sure the administrative account used for remote management is included before applying this restriction.

# 🗁 Step 18: Restrict SSH Access to Groups

Use `AllowGroups` to permit only members of specified groups.

Example:

```text
AllowGroups sshusers administrators
```

Create a dedicated SSH access group:

```bash
sudo groupadd sshusers
```

Add a user:

```bash
sudo usermod -aG sshusers alice
```

Verify membership:

```bash
id alice
```

Validate the SSH configuration and reload the service.

```bash
sudo sshd -t
sudo systemctl reload ssh
```

A user must satisfy the configured access rules to log in.

# 🗁 Step 19: Configure Authentication Limits

Limit authentication attempts:

```text
MaxAuthTries 3
```

Set the authentication time limit:

```text
LoginGraceTime 30
```

Disable empty passwords:

```text
PermitEmptyPasswords no
```

Example configuration:

```text
MaxAuthTries 3
LoginGraceTime 30
PermitEmptyPasswords no
```

Validate:

```bash
sudo sshd -t
```

Reload the service:

```bash
sudo systemctl reload ssh
```

These settings reduce opportunities for repeated authentication attempts but should be combined with appropriate network controls and monitoring.

# 🗁 Step 20: Configure SSH Keepalive Settings

SSH keepalive settings help detect inactive or unreachable clients.

Example:

```text
ClientAliveInterval 300
ClientAliveCountMax 2
```

This configures the server to send an activity check after an interval of inactivity and terminate the connection after the configured number of unanswered checks.

Validate:

```bash
sudo sshd -t
```

Reload:

```bash
sudo systemctl reload ssh
```

These settings do not replace application-level session management or security controls.

# 🗁 Step 21: Configure the Firewall

The SSH service must be reachable through the server firewall.

**Ubuntu and Debian with UFW**

Check firewall status:

```bash
sudo ufw status
```

Allow the default SSH service:

```bash
sudo ufw allow OpenSSH
```

Or allow port 22 directly:

```bash
sudo ufw allow 22/tcp
```

Allow a custom port:

```bash
sudo ufw allow 2222/tcp
```

Enable UFW if it is not already enabled:

```bash
sudo ufw enable
```

Check rules:

```bash
sudo ufw status numbered
```

**Fedora and RHEL with firewalld**

Check firewall status:

```bash
sudo firewall-cmd --state
```

Allow the SSH service:

```bash
sudo firewall-cmd --permanent --add-service=ssh
```

For a custom port:

```bash
sudo firewall-cmd --permanent --add-port=2222/tcp
```

Reload firewall configuration:

```bash
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --list-all
```

When changing SSH ports, make sure the firewall permits the new port before removing the old rule.

# 🗁 Step 22: Connect Using a Custom SSH Port

When the server listens on port `2222`, connect with:

```bash
ssh -p 2222 alice@192.168.1.100
```

For key-based authentication:

```bash
ssh -i ~/.ssh/id_ed25519 \
  -p 2222 \
  alice@192.168.1.100
```

The `-p` option specifies the destination port.

# 🗁 Step 23: Configure an SSH Client Alias

The SSH client supports aliases through:

```text
~/.ssh/config
```

Create or edit the file:

```bash
nano ~/.ssh/config
```

Add:

```sshconfig
Host production-server
    HostName 192.168.1.100
    User alice
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
```

Set secure permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```

Connect using the alias:

```bash
ssh production-server
```

This is useful when managing multiple remote servers.

# 🗁 Step 24: Transfer Files Using SCP

`scp` securely copies files between systems over SSH.

Copy a local file to the server:

```bash
scp file.txt alice@192.168.1.100:/home/alice/
```

Copy a remote file to the local system:

```bash
scp alice@192.168.1.100:/home/alice/file.txt .
```

Copy a directory recursively:

```bash
scp -r project/ alice@192.168.1.100:/home/alice/
```

Use a custom port:

```bash
scp -P 2222 file.txt alice@192.168.1.100:/home/alice/
```

Note that SCP uses uppercase `-P` for the port, unlike SSH's lowercase `-p`.

# 🗁 Step 25: Transfer Files Using SFTP

SFTP provides an interactive file-transfer session over SSH.

Connect:

```bash
sftp alice@192.168.1.100
```

For a custom port:

```bash
sftp -P 2222 alice@192.168.1.100
```

Common SFTP commands:

| Command | Purpose |
|---|---|
| `ls` | List remote files |
| `lls` | List local files |
| `pwd` | Show remote working directory |
| `lpwd` | Show local working directory |
| `cd` | Change remote directory |
| `lcd` | Change local directory |
| `get` | Download a file |
| `put` | Upload a file |
| `mkdir` | Create a remote directory |
| `rm` | Delete a remote file |
| `exit` | Close the session |

Example:

```text
sftp> pwd
sftp> ls
sftp> put report.txt
sftp> get backup.tar.gz
sftp> exit
```

# 🗁 Step 26: Validate SSH Configuration

Before reloading or restarting the server, validate the configuration:

```bash
sudo sshd -t
```

If the configuration contains an error, OpenSSH reports it.

Display the effective configuration:

```bash
sudo sshd -T
```

Inspect a specific setting:

```bash
sudo sshd -T | grep -i permitrootlogin
```

Inspect multiple settings:

```bash
sudo sshd -T | grep -E \
'^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|allowgroups)'
```

When configuration depends on connection-specific conditions, use the `-C` option to evaluate applicable `Match` rules.

Example:

```bash
sudo sshd -T -C user=alice,host=client.example,addr=192.168.1.50
```

# 🗁 Step 27: Reload or Restart SSH

Reload the service after a configuration change when supported:

```bash
sudo systemctl reload ssh
```

Or:

```bash
sudo systemctl reload sshd
```

Restart the service when necessary:

```bash
sudo systemctl restart ssh
```

Or:

```bash
sudo systemctl restart sshd
```

Check service status:

```bash
sudo systemctl status ssh
```

Use the correct service name for your distribution.

Always validate the configuration before applying changes and maintain a recovery path when managing a remote server.

# 🗁 Step 28: Monitor SSH Logs

SSH authentication and service events are useful for troubleshooting and security monitoring.

**Ubuntu and Debian**

Inspect SSH service logs:

```bash
sudo journalctl -u ssh
```

Display recent logs:

```bash
sudo journalctl -u ssh -n 50
```

Follow logs in real time:

```bash
sudo journalctl -u ssh -f
```

Some distributions also log authentication events to:

```text
/var/log/auth.log
```

Inspect:

```bash
sudo tail -f /var/log/auth.log
```

**Fedora and RHEL**

Inspect SSH service logs:

```bash
sudo journalctl -u sshd
```

Follow logs:

```bash
sudo journalctl -u sshd -f
```

Authentication messages may also be stored in:

```text
/var/log/secure
```

Inspect:

```bash
sudo tail -f /var/log/secure
```

The actual logging destination depends on the distribution and logging configuration.

# 🗁 Step 29: Inspect Active SSH Connections

Display listening sockets:

```bash
sudo ss -tlnp
```

Display established SSH connections:

```bash
sudo ss -tnp | grep ':22'
```

For a custom port:

```bash
sudo ss -tnp | grep ':2222'
```

Display logged-in users:

```bash
who
```

Display detailed sessions:

```bash
w
```

Inspect processes associated with the SSH daemon:

```bash
ps aux | grep '[s]shd'
```

# 🗁 Step 30: Manage SSH Host Keys

The SSH server uses host keys to identify itself to clients.

Common host key files include:

```text
/etc/ssh/ssh_host_ed25519_key
/etc/ssh/ssh_host_ed25519_key.pub
/etc/ssh/ssh_host_rsa_key
/etc/ssh/ssh_host_rsa_key.pub
```

List available host keys:

```bash
sudo ls -l /etc/ssh/ssh_host_*
```

Display a host key fingerprint:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Generate missing host keys when necessary:

```bash
sudo ssh-keygen -A
```

Host private keys must remain protected and should never be copied to untrusted systems.

# 🗁 Step 31: Understand known_hosts

The SSH client stores previously trusted server host keys in:

```text
~/.ssh/known_hosts
```

This helps detect unexpected host key changes.

If a server is rebuilt or its host keys are intentionally replaced, the client may report a host identification warning.

Inspect the entry:

```bash
ssh-keygen -F 192.168.1.100
```

Remove an outdated entry only after independently verifying that the server's identity or host key has legitimately changed:

```bash
ssh-keygen -R 192.168.1.100
```

For a custom port, the host entry may be represented as:

```text
[192.168.1.100]:2222
```

Verify the replacement fingerprint through a trusted channel before reconnecting.

# 🗁 Step 32: Troubleshoot SSH Connection Problems

# 🗁 SSH Connection Refused

**Symptom:**

```text
ssh: connect to host 192.168.1.100 port 22: Connection refused
```

Possible causes:

* SSH service is stopped.
* SSH daemon is not listening on the expected port.
* SSH is configured to listen on another address or port.
* A firewall or network device actively rejects the connection.

Check the service:

```bash
sudo systemctl status ssh
```

Or:

```bash
sudo systemctl status sshd
```

Check listening sockets:

```bash
sudo ss -tlnp | grep sshd
```

Validate configuration:

```bash
sudo sshd -t
```

# 🗁 SSH Connection Timed Out

**Symptom:**

```text
ssh: connect to host 192.168.1.100 port 22: Connection timed out
```

Possible causes:

* Incorrect server IP address.
* Network routing problem.
* Firewall blocking the connection.
* Server is offline.
* Network security rules block the destination port.

Test connectivity:

```bash
ping 192.168.1.100
```

Test the SSH port:

```bash
nc -vz 192.168.1.100 22
```

For a custom port:

```bash
nc -vz 192.168.1.100 2222
```

A failed ping does not necessarily mean the server is unreachable because ICMP may be blocked.

# 🗁 Permission Denied

**Symptom:**

```text
Permission denied (publickey,password).
```

Check:

* The username is correct.
* The account exists and is allowed to log in.
* The account is not expired or restricted.
* The public key is installed in the correct account.
* The private key matches the installed public key.
* SSH authentication methods are configured correctly.
* SSH directory and file permissions are acceptable.

Inspect account information:

```bash
getent passwd alice
```

Inspect public-key configuration:

```bash
sudo ls -ld /home/alice/.ssh
sudo ls -l /home/alice/.ssh/authorized_keys
```

Inspect server logs:

```bash
sudo journalctl -u ssh -n 50
```

Use `sshd` instead of `ssh` where appropriate.

# 🗁 SSH Key Authentication Fails

Check the private key:

```bash
ls -l ~/.ssh/id_ed25519
```

Check the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Connect with verbose output:

```bash
ssh -vvv -i ~/.ssh/id_ed25519 alice@192.168.1.100
```

The verbose output helps identify key loading, key offering, and authentication failures.

Check server-side permissions:

```bash
sudo chmod 700 /home/alice/.ssh
sudo chmod 600 /home/alice/.ssh/authorized_keys
```

Verify ownership:

```bash
sudo chown -R alice:alice /home/alice/.ssh
```

Replace the username and group with the correct account values.

Also inspect home-directory ownership and permissions. OpenSSH may reject key authentication when ownership or writable-directory conditions are insecure.

# 🗁 SSH Service Fails to Start

Check service status:

```bash
sudo systemctl status ssh
```

Inspect detailed logs:

```bash
sudo journalctl -u ssh -xe
```

Validate configuration:

```bash
sudo sshd -t
```

Common causes include:

* Invalid configuration directives.
* Incorrect file permissions.
* Invalid host key configuration.
* Port conflicts.
* Missing host keys.

Correct the issue before restarting the service.

# 🗁 SSH Host Key Warning

**Symptom:**

```text
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
```

Possible causes include:

* Server reinstallation.
* Host key regeneration.
* Connecting to a different server using the same IP address.
* DNS or network redirection.
* A possible security incident.

Do not automatically remove the warning. Verify the server identity and fingerprint through a trusted channel first.

After legitimate key replacement, update the client entry:

```bash
ssh-keygen -R 192.168.1.100
```

Reconnect and verify the new fingerprint.

# 🗁 SSH Security Best Practices

* Prefer Ed25519 keys where supported.
* Protect private keys with strong passphrases.
* Never share private keys.
* Use individual accounts instead of shared administrative accounts.
* Disable direct root login.
* Prefer public-key authentication for administrative access.
* Disable password authentication only after verifying an alternative login method.
* Restrict access with `AllowUsers` or `AllowGroups` where appropriate.
* Keep OpenSSH updated.
* Use a firewall to restrict SSH access to trusted networks when possible.
* Consider VPN or private network access for administrative SSH.
* Monitor authentication logs.
* Review active sessions and account access regularly.
* Use rate limiting or intrusion-prevention controls where appropriate.
* Protect SSH host private keys.
* Verify host fingerprints when establishing trust.
* Keep an alternative console or recovery path available.
* Validate configuration changes before reloading the service.

Changing the default SSH port can reduce automated noise, but it is not a replacement for authentication controls, access restrictions, and monitoring.

# 🗁 Practical Example: Configure a Secure SSH Server

The following example configures a server using key-based authentication, a custom port, and restricted user access.

Install OpenSSH Server:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Start and enable the service:

```bash
sudo systemctl enable --now ssh
```

Create a dedicated administrative account if one does not already exist:

```bash
sudo adduser adminuser
```

Generate an SSH key on the client:

```bash
ssh-keygen -t ed25519 -C "adminuser@workstation"
```

Install the public key:

```bash
ssh-copy-id adminuser@192.168.1.100
```

Test key-based login:

```bash
ssh adminuser@192.168.1.100
```

Edit the server configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

Configure the relevant directives:

```text
Port 2222
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
PermitEmptyPasswords no
AllowUsers adminuser
MaxAuthTries 3
LoginGraceTime 30
```

Ensure no conflicting configuration in included files overrides the intended settings.

Allow the new port through UFW:

```bash
sudo ufw allow 2222/tcp
```

Validate the configuration:

```bash
sudo sshd -t
```

Reload SSH:

```bash
sudo systemctl reload ssh
```

Connect using the new port:

```bash
ssh -p 2222 adminuser@192.168.1.100
```

Verify the service and listening port:

```bash
sudo systemctl status ssh
sudo ss -tlnp | grep sshd
```

After confirming successful access through the new port, remove the old firewall rule if it is no longer required:

```bash
sudo ufw delete allow 22/tcp
```

The final configuration should be tested from a separate client session before closing the existing administrative connection.

# 🗁 Completion Checklist

* [ ] Understand SSH and OpenSSH architecture.
* [ ] Install the OpenSSH server.
* [ ] Start and enable the SSH service.
* [ ] Identify the server IP address.
* [ ] Connect to a remote Linux server.
* [ ] Execute remote commands.
* [ ] Understand `sshd_config`.
* [ ] Back up the SSH configuration.
* [ ] Change the SSH listening port.
* [ ] Generate an SSH key pair.
* [ ] Install a public key on the server.
* [ ] Test key-based authentication.
* [ ] Disable password authentication when appropriate.
* [ ] Disable direct root login.
* [ ] Restrict SSH access to users or groups.
* [ ] Configure firewall rules.
* [ ] Transfer files using SCP and SFTP.
* [ ] Validate SSH configuration.
* [ ] Inspect SSH logs and active connections.
* [ ] Understand SSH host keys and `known_hosts`.
* [ ] Troubleshoot common SSH problems.
* [ ] Apply SSH security best practices.

# 🗁 Summary

OpenSSH provides secure remote administration and file transfer for Linux systems.

The essential SSH server management commands are:

```bash
# Install OpenSSH Server on Ubuntu or Debian
sudo apt update
sudo apt install openssh-server -y

# Start and enable SSH
sudo systemctl enable --now ssh

# Check service status
sudo systemctl status ssh

# Validate SSH configuration
sudo sshd -t

# Display effective configuration
sudo sshd -T

# Inspect listening ports
sudo ss -tlnp

# Reload SSH configuration
sudo systemctl reload ssh

# Inspect SSH logs
sudo journalctl -u ssh -n 50

# Connect to a remote server
ssh username@server-ip

# Connect using a custom port
ssh -p 2222 username@server-ip
```

A secure SSH deployment combines strong authentication, restricted access, firewall rules, host-key verification, configuration validation, and continuous monitoring.

The next recipe explains how to configure and manage a Linux firewall using common firewall management tools.
