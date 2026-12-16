# SSH on macOS

Secure Shell (SSH) is a cryptographic network protocol used to securely access remote computers, execute commands, transfer files, and manage servers over an untrusted network.

macOS includes an OpenSSH client and supports running an OpenSSH server through its Remote Login feature.

SSH is particularly useful for:

* Managing Linux and Unix servers.
* Connecting to remote macOS systems.
* Accessing development environments.
* Transferring files securely.
* Managing Git repositories over SSH.
* Running remote commands.
* Creating secure network tunnels.
* Automating administrative tasks.

# 🗁 SSH Architecture

SSH uses a client-server architecture.

```text
+----------------------------+
|       Local Mac            |
|                            |
|       SSH Client           |
|       ssh                  |
+----------------------------+
              |
              | Encrypted SSH Connection
              | TCP Port 22 (default)
              |
              v
+----------------------------+
|       Remote System        |
|                            |
|       SSH Server           |
|       sshd                 |
+----------------------------+
              |
              v
+----------------------------+
| Authentication             |
|                            |
| Password / Public Key      |
+----------------------------+
              |
              v
+----------------------------+
| Remote Shell or Service    |
+----------------------------+
```

The SSH client initiates a connection to the SSH server. The two systems negotiate cryptographic algorithms, establish an encrypted session, and authenticate the client.

# 🗁 OpenSSH on macOS

macOS includes OpenSSH utilities.

Important commands and components:

| Component | Purpose |
|---|---|
| `ssh` | SSH client |
| `sshd` | SSH server |
| `ssh-keygen` | Generate SSH keys |
| `ssh-add` | Manage keys in an authentication agent |
| `ssh-agent` | Manage loaded private keys |
| `ssh-keyscan` | Retrieve public host keys |
| `scp` | Secure file copying |
| `sftp` | Interactive secure file transfer |
| `ssh-keygen -R` | Remove a known host entry |

Check the installed SSH client version:

```zsh
ssh -V
```

Check the location of the SSH client:

```zsh
which ssh
```

Inspect the SSH server binary:

```zsh
which sshd
```

# 🗁 Connecting to a Remote Server

The basic SSH syntax is:

```zsh
ssh username@hostname
```

Connect using an IP address:

```zsh
ssh user@192.168.1.100
```

Connect using a domain name:

```zsh
ssh user@example.com
```

Connect using a custom port:

```zsh
ssh -p 2222 user@example.com
```

SSH normally uses TCP port `22`.

When connecting to a host for the first time, SSH may display its host key fingerprint and ask whether the host should be trusted.

Verify the fingerprint through a trusted channel before accepting it.

# 🗁 SSH Authentication

SSH supports several authentication mechanisms.

Common methods include:

* Password authentication.
* Public-key authentication.
* Certificate-based authentication.
* Keyboard-interactive authentication.
* Hardware-backed authentication.

Public-key authentication is commonly preferred for server administration and Git hosting because it avoids repeatedly transmitting account passwords.

# 🗁 Password Authentication

A basic SSH connection may request the remote account password:

```zsh
ssh user@192.168.1.100
```

The password is used for authentication and is not displayed while typing.

Password authentication depends on the remote server's SSH configuration.

# 🗁 Generating SSH Keys

SSH key pairs contain:

* A private key that must remain protected.
* A public key that can be installed on remote servers.

Generate an Ed25519 key pair:

```zsh
ssh-keygen -t ed25519 -C "macbook-ssh-key"
```

The command prompts for a file location.

The default location is generally:

```text
~/.ssh/id_ed25519
```

The corresponding public key is:

```text
~/.ssh/id_ed25519.pub
```

You can also specify the output file:

```zsh
ssh-keygen -t ed25519 -f ~/.ssh/server_key -C "server-access"
```

# 🗁 Understanding SSH Key Files

A typical SSH directory:

```text
~/.ssh/
|
+-- id_ed25519
+-- id_ed25519.pub
+-- known_hosts
+-- config
+-- authorized_keys
```

| File | Purpose |
|---|---|
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |
| `known_hosts` | Previously trusted server host keys |
| `config` | Client connection configuration |
| `authorized_keys` | Public keys authorized by an SSH server |

The `authorized_keys` file normally exists on the remote account, not necessarily on the local Mac.

Never share or upload a private key.

# 🗁 Protecting SSH Private Keys

Private keys should have restrictive filesystem permissions.

Set the private key permission:

```zsh
chmod 600 ~/.ssh/id_ed25519
```

Set the public key permission:

```zsh
chmod 644 ~/.ssh/id_ed25519.pub
```

Protect the SSH directory:

```zsh
chmod 700 ~/.ssh
```

A passphrase can also protect a private key if the key file is copied or accessed by someone else.

# 🗁 Installing a Public Key on a Remote Server

The public key must be added to the remote account's `authorized_keys` file.

If `ssh-copy-id` is installed, use:

```zsh
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@example.com
```

Some macOS installations do not include `ssh-copy-id` by default.

A portable alternative is:

```zsh
cat ~/.ssh/id_ed25519.pub | ssh user@example.com \
  'umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys'
```

The remote account must have permission to create and modify its SSH configuration directory.

After installation, connect using the corresponding private key:

```zsh
ssh -i ~/.ssh/id_ed25519 user@example.com
```

# 🗁 SSH Agent

The SSH agent stores decrypted private keys in memory so that users do not need to enter the key passphrase for every connection.

Start an SSH agent when needed:

```zsh
eval "$(ssh-agent -s)"
```

Add a private key:

```zsh
ssh-add ~/.ssh/id_ed25519
```

List loaded identities:

```zsh
ssh-add -l
```

Remove a specific identity:

```zsh
ssh-add -d ~/.ssh/id_ed25519
```

Remove all identities from the agent:

```zsh
ssh-add -D
```

macOS also integrates SSH key management with Keychain.

Add a key to the agent and request Keychain storage:

```zsh
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

The option is available in Apple-provided OpenSSH builds. Check the local `ssh-add` manual if using a different OpenSSH distribution.

# 🗁 SSH Configuration File

The SSH client configuration file simplifies connections to frequently used servers.

Location:

```text
~/.ssh/config
```

Create or edit it:

```zsh
mkdir -p ~/.ssh
nano ~/.ssh/config
```

Example configuration:

```sshconfig
Host production
    HostName 203.0.113.10
    User deploy
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Connect using the alias:

```zsh
ssh production
```

The SSH client reads the configuration and applies the matching settings.

# 🗁 Multiple SSH Hosts

A single SSH configuration file can define multiple hosts.

Example:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_ed25519
    IdentitiesOnly yes

Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/gitlab_ed25519
    IdentitiesOnly yes

Host production
    HostName 203.0.113.10
    User deploy
    IdentityFile ~/.ssh/production_ed25519
    IdentitiesOnly yes

Host development
    HostName 192.168.1.100
    User developer
    IdentityFile ~/.ssh/development_ed25519
    IdentitiesOnly yes
```

Now connections can be made using short aliases:

```zsh
ssh production
ssh development
ssh github.com
ssh gitlab.com
```

For Git hosting services, the SSH username is commonly `git`, while repository access is determined by the public key associated with the hosting account.

# 🗁 SSH Host Key Verification

SSH servers have host keys that identify the server.

When connecting for the first time, SSH normally records the server's host key in:

```text
~/.ssh/known_hosts
```

This helps detect unexpected changes to a server's identity.

If the server's host key changes, SSH may display a warning.

Possible reasons include:

* Server reinstallation.
* Host key rotation.
* DNS or IP address changes.
* Connecting to a different machine.
* A possible interception attempt.

Verify the new host key fingerprint through a trusted source before updating the stored entry.

Remove a specific host entry:

```zsh
ssh-keygen -R example.com
```

Remove an entry associated with a non-default port:

```zsh
ssh-keygen -R '[example.com]:2222'
```

Do not blindly disable host key checking to bypass a warning.

# 🗁 Executing Remote Commands

SSH can execute commands without opening an interactive shell.

Example:

```zsh
ssh user@example.com "hostname"
```

Display remote system information:

```zsh
ssh user@example.com "uname -a"
```

Check disk usage:

```zsh
ssh user@example.com "df -h"
```

Restart a remote service:

```zsh
ssh user@example.com "sudo systemctl restart nginx"
```

The remote account must have the required permissions.

# 🗁 Secure File Transfer with scp

`scp` copies files between local and remote systems over SSH.

Upload a file:

```zsh
scp document.txt user@example.com:/home/user/
```

Download a file:

```zsh
scp user@example.com:/home/user/document.txt .
```

Copy a directory recursively:

```zsh
scp -r project/ user@example.com:/home/user/
```

Use a custom SSH port:

```zsh
scp -P 2222 document.txt user@example.com:/home/user/
```

Specify a private key:

```zsh
scp -i ~/.ssh/id_ed25519 document.txt user@example.com:/home/user/
```

Modern OpenSSH `scp` uses SFTP by default for file transfers.

# 🗁 Secure File Transfer with sftp

SFTP provides an interactive file transfer session over SSH.

Connect:

```zsh
sftp user@example.com
```

Common commands:

| Command | Purpose |
|---|---|
| `pwd` | Show remote directory |
| `lpwd` | Show local directory |
| `ls` | List remote files |
| `lls` | List local files |
| `cd` | Change remote directory |
| `lcd` | Change local directory |
| `get` | Download a file |
| `put` | Upload a file |
| `mkdir` | Create a remote directory |
| `rm` | Delete a remote file |
| `exit` | Close the session |

Download a file:

```text
get document.txt
```

Upload a file:

```text
put report.pdf
```

SFTP is useful when users need an interactive file transfer interface.

# 🗁 SSH Tunneling

SSH tunneling forwards network traffic through an encrypted SSH connection.

Common tunneling types include:

* Local port forwarding.
* Remote port forwarding.
* Dynamic port forwarding.

# 🗁 Local Port Forwarding

Local forwarding exposes a remote service through a local port.

Example:

```zsh
ssh -L 8080:localhost:80 user@example.com
```

The local Mac can now access:

```text
http://localhost:8080
```

Traffic is forwarded through the SSH connection to port `80` on the remote server.

Typical use cases:

* Accessing a remote database.
* Connecting to an internal web application.
* Accessing a service that is not publicly exposed.

# 🗁 Remote Port Forwarding

Remote forwarding exposes a service running on the local Mac through a port on the remote SSH server.

Example:

```zsh
ssh -R 9000:localhost:3000 user@example.com
```

The remote server can potentially access the local development service through its port `9000`, depending on the server's forwarding and binding configuration.

Typical use cases:

* Demonstrating a local development application.
* Allowing a remote environment to access a local service.
* Connecting services across restricted networks.

# 🗁 Dynamic Port Forwarding

Dynamic forwarding creates a local SOCKS proxy.

Example:

```zsh
ssh -D 1080 user@example.com
```

Applications configured to use a SOCKS proxy at:

```text
127.0.0.1:1080
```

can route their supported traffic through the SSH connection.

Dynamic forwarding is useful for testing network access through a remote host.

# 🗁 Running SSH in the Background

The `-f` option can send an SSH connection into the background.

Example:

```zsh
ssh -f -N -L 8080:localhost:80 user@example.com
```

Options:

| Option | Purpose |
|---|---|
| `-f` | Move SSH into the background |
| `-N` | Do not execute a remote command |
| `-L` | Configure local port forwarding |
| `-R` | Configure remote port forwarding |
| `-D` | Configure dynamic port forwarding |

The resulting tunnel can be used without maintaining an interactive remote shell.

# 🗁 SSH Server on macOS

macOS includes the OpenSSH server.

The server can be enabled through Remote Login.

Steps:

1. Open System Settings.
2. Select General.
3. Open Sharing.
4. Enable Remote Login.
5. Configure which users can access the Mac.

```mermaid
flowchart TD
    A["macOS System Settings"] --> B["General"]
    B --> C["Sharing"]
    C --> D["Remote Login"]

    D --> E{"Remote Login Enabled?"}

    E -->|Yes| F["Start SSH Service"]
    E -->|No| G["Stop SSH Service"]

    F --> H["Allow SSH Connections"]
    H --> I["Configure Authorized Users"]
    I --> J["Connect Using SSH Client"]

    J --> K["Remote Terminal Access"]
    G --> L["SSH Access Disabled"]
```

When Remote Login is enabled, the Mac can accept incoming SSH connections.

# 🗁 Managing Remote Login with System Settings

Remote Login controls SSH server access.

Available options commonly include:

* Allow access for all users.
* Allow access for specified users.
* Disable remote access.

Restricting access to selected users reduces the number of accounts that can connect remotely.

# 🗁 Checking the SSH Server

Check whether the SSH server process is running:

```zsh
pgrep -fl sshd
```

Inspect listening TCP port `22`:

```zsh
sudo lsof -nP -iTCP:22 -sTCP:LISTEN
```

Test the local SSH server:

```zsh
ssh localhost
```

If the connection fails, verify that Remote Login is enabled and that the service is listening.

# 🗁 SSH Server Configuration

The OpenSSH server configuration file is commonly located at:

```text
/etc/ssh/sshd_config
```

Inspect the file:

```zsh
sudo less /etc/ssh/sshd_config
```

Common configuration directives include:

| Directive | Purpose |
|---|---|
| `Port` | SSH listening port |
| `PermitRootLogin` | Controls root login |
| `PasswordAuthentication` | Controls password authentication |
| `PubkeyAuthentication` | Controls public-key authentication |
| `AllowUsers` | Restricts allowed users |
| `AllowGroups` | Restricts allowed groups |
| `MaxAuthTries` | Limits authentication attempts |
| `X11Forwarding` | Controls X11 forwarding |

Actual defaults and effective settings can vary by macOS version and included configuration files.

Inspect effective server configuration:

```zsh
sudo sshd -T
```

Do not modify system SSH settings without understanding their impact on remote access.

# 🗁 SSH Security Best Practices

Recommended practices include:

* Prefer Ed25519 or other currently approved strong public-key algorithms.
* Protect private keys with passphrases.
* Use restrictive file permissions.
* Verify server host key fingerprints.
* Restrict Remote Login to required users.
* Keep macOS and OpenSSH updated.
* Avoid exposing SSH directly to untrusted networks unless necessary.
* Use a firewall and network access controls.
* Disable unnecessary authentication methods.
* Monitor authentication logs.
* Use separate keys for different services and environments.

For server administration, public-key authentication is commonly preferred over password-based authentication.

# 🗁 SSH Troubleshooting

When SSH connections fail, investigate the problem systematically.

**Check basic connectivity:**

```zsh
ping -c 4 example.com
```

**Check whether the SSH port is reachable:**

```zsh
nc -vz example.com 22
```

**Enable verbose SSH diagnostics:**

```zsh
ssh -v user@example.com
```

Increase verbosity:

```zsh
ssh -vvv user@example.com
```

**Inspect SSH configuration:**

```zsh
ssh -G example.com
```

**Check available private keys:**

```zsh
ls -la ~/.ssh
```

**Inspect loaded agent identities:**

```zsh
ssh-add -l
```

**Verify the server host key:**

```zsh
ssh-keyscan -t ed25519 example.com
```

Use `ssh-keyscan` to retrieve a key for comparison, not as independent proof that the server is trustworthy.

# 🗁 Common SSH Errors

| Error | Possible Cause |
|---|---|
| Connection refused | SSH server is not listening |
| Connection timed out | Firewall or routing issue |
| Permission denied | Authentication failure |
| Host key verification failed | Host key mismatch |
| No route to host | Network routing problem |
| Could not resolve hostname | DNS resolution failure |
| Too many authentication failures | Too many identities offered |
| Identity file not accessible | Incorrect key path or permissions |

# 🗁 Git Hosting with SSH

SSH is commonly used to authenticate with Git hosting platforms.

Generate a dedicated key:

```zsh
ssh-keygen -t ed25519 -C "git-hosting"
```

Display the public key:

```zsh
cat ~/.ssh/id_ed25519.pub
```

Add the public key to the appropriate Git hosting account.

Test authentication with GitHub:

```zsh
ssh -T git@github.com
```

Test authentication with GitLab:

```zsh
ssh -T git@gitlab.com
```

Clone a repository using its SSH URL:

```zsh
git clone git@github.com:username/repository.git
```

The hosting service authenticates the SSH key and determines repository access based on the associated account and permissions.

# 🗁 SSH Configuration for Git Development

A dedicated SSH configuration can simplify Git operations.

Example:

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_ed25519
    IdentitiesOnly yes

Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/gitlab_ed25519
    IdentitiesOnly yes
```

Check the effective configuration:

```zsh
ssh -G github.com
```

Test authentication:

```zsh
ssh -T git@github.com
```

Using separate keys for different Git hosting accounts helps maintain identity separation.

# 🗁 Practical Exercises

1. Check the installed OpenSSH version.
2. Connect to a remote Linux server.
3. Connect using a custom SSH port.
4. Generate an Ed25519 key pair.
5. Protect the private key with a passphrase.
6. Inspect SSH key file permissions.
7. Install a public key on a test server.
8. Connect using public-key authentication.
9. Configure multiple SSH host aliases.
10. Add a private key to the SSH agent.
11. Inspect loaded SSH identities.
12. Execute a remote command.
13. Transfer files using `scp`.
14. Transfer files using `sftp`.
15. Create a local port-forwarding tunnel.
16. Create a dynamic SOCKS proxy.
17. Enable Remote Login on a test Mac.
18. Connect to the Mac using SSH from another device.
19. Inspect the SSH server's effective configuration.
20. Diagnose a failed SSH connection using verbose output.
21. Configure a Git hosting account to use SSH authentication.
22. Test Git hosting authentication.

# 🗁 Summary

SSH provides secure remote access and file transfer capabilities on macOS.

Important components include:

| Component | Purpose |
|---|---|
| `ssh` | Remote login and command execution |
| `sshd` | SSH server |
| `ssh-keygen` | Key generation and management |
| `ssh-agent` | Private key management |
| `ssh-add` | Add or remove identities |
| `scp` | Secure file copying |
| `sftp` | Secure file transfer |
| `~/.ssh/config` | Client configuration |
| `known_hosts` | Trusted server host keys |

SSH is an essential tool for software development, server administration, remote infrastructure management, and secure Git operations.
