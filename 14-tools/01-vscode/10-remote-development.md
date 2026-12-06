# VS Code Remote Development

Visual Studio Code Remote Development allows developers to work with source code, development tools, and execution environments located outside their local machine.

Instead of installing every development dependency locally, VS Code can connect to remote environments and provide a familiar editor experience.

Remote Development is especially useful when working with:

* Linux servers.
* Docker containers.
* Remote virtual machines.
* Cloud development environments.
* Windows Subsystem for Linux (WSL).
* Kubernetes development environments.
* Shared development infrastructure.

VS Code provides remote development capabilities through extensions and its remote architecture.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Understand the Remote Development architecture.
* Work with the Remote Development extension ecosystem.
* Connect to remote Linux machines using SSH.
* Develop inside Docker containers.
* Use Windows Subsystem for Linux.
* Configure remote environments.
* Forward remote ports.
* Manage remote extensions.
* Troubleshoot remote development problems.
* Apply security and performance best practices.

# 🗁 Understanding Remote Development

Remote Development separates the local editor interface from the environment where development tools execute.

The VS Code desktop application runs locally, while a remote component provides access to files, terminals, extensions, and development processes on the target environment.

### 🖆 Local Development vs Remote Development

| Feature | Local Development | Remote Development |
|---|---|---|
| Source code | Local machine | Remote environment |
| Terminal | Local terminal | Remote terminal |
| Runtime | Local runtime | Remote runtime |
| Dependencies | Locally installed | Remotely installed |
| File operations | Local filesystem | Remote filesystem |
| Development tools | Local environment | Remote environment |
| Execution | Local machine | Remote machine or container |

### 🖆 Remote Development Architecture

```mermaid
flowchart TD
    A[Developer] --> B[VS Code Desktop]
    B --> C[Remote Connection]
    C --> D[Remote VS Code Server]
    D --> E[Remote Filesystem]
    D --> F[Remote Terminal]
    D --> G[Remote Extensions]
    F --> H[Build and Runtime Processes]
    G --> I[Language Services]
    H --> J[Application]
```

The local VS Code interface communicates with the remote environment through the selected connection mechanism.

### 🖆 Benefits

* Develop directly on production-like Linux environments.
* Avoid installing large toolchains locally.
* Keep dependencies isolated.
* Work with remote databases and services.
* Develop inside reproducible containers.
* Use powerful remote machines.
* Maintain consistent development environments.
* Reduce differences between local and deployment environments.

# 🗁 Remote Development Extension Ecosystem

Microsoft provides several extensions for remote development.

### 🖆 Remote Development Extension Pack

The Remote Development extension pack provides access to major remote development workflows.

It includes extensions for:

* Remote - SSH.
* Dev Containers.
* WSL.

Extension availability and compatibility depend on the VS Code version and target environment.

### 🖆 Remote - SSH

<text weight="medium">Extension:</text> `Remote - SSH`

Connects VS Code to remote machines through SSH.

Typical use cases:

* Remote Linux development.
* Development on cloud virtual machines.
* Working with dedicated build servers.
* Accessing private development infrastructure.

### 🖆 Dev Containers

<text weight="medium">Extension:</text> `Dev Containers`

Opens a project inside a Docker container.

Typical use cases:

* Reproducible development environments.
* Isolated dependencies.
* Team-wide development configurations.
* Container-based application development.

### 🖆 WSL

<text weight="medium">Extension:</text> `WSL`

Connects VS Code to a Linux environment running through Windows Subsystem for Linux.

Typical use cases:

* Linux development on Windows.
* Node.js and Python development.
* Linux command-line tooling.
* Docker and container workflows.

# 🗁 Remote - SSH

Remote - SSH allows developers to open folders on remote machines through SSH.

The remote machine provides the development environment, while VS Code provides the local interface.

### 🖆 Prerequisites

You need:

* VS Code installed locally.
* Remote - SSH extension.
* An accessible remote machine.
* SSH client installed locally.
* Valid SSH credentials.
* Network access to the SSH server.

On Linux, verify the SSH client:

```bash
ssh -V
```

Verify remote connectivity:

```bash
ssh username@server-ip
```

Example:

```bash
ssh developer@192.168.1.100
```

### 🖆 Install Remote - SSH

1. Open VS Code.
2. Open Extensions.
3. Search for `Remote - SSH`.
4. Install the extension published by Microsoft.
5. Open the Command Palette.
6. Search for `Remote-SSH: Connect to Host`.

### 🖆 Configure SSH Hosts

SSH connection information can be stored in the SSH configuration file.

Linux and macOS:

```text
~/.ssh/config
```

Windows:

```text
%USERPROFILE%\.ssh\config
```

Example:

```sshconfig
Host development-server
    HostName 192.168.1.100
    User developer
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Configuration properties:

| Property | Purpose |
|---|---|
| `Host` | Alias used to identify the connection |
| `HostName` | Remote hostname or IP address |
| `User` | Remote username |
| `Port` | SSH server port |
| `IdentityFile` | Private key path |
| `IdentitiesOnly` | Restricts authentication to configured identities |

### 🖆 Connect to a Remote Host

1. Open the Command Palette.
2. Select `Remote-SSH: Connect to Host`.
3. Choose `development-server`.
4. Select the remote platform if requested.
5. Wait for the remote server component to initialize.
6. Open a remote folder.

The VS Code window will indicate that it is connected to the remote environment.

### 🖆 Open a Remote Project

After connecting:

1. Open the File menu.
2. Select `Open Folder`.
3. Enter the remote project directory.
4. Confirm the selection.
5. Wait for workspace initialization.

Example remote directory:

```text
/home/developer/projects/api-server
```

### 🖆 SSH Connection Flow

```mermaid
sequenceDiagram
    participant D as Developer
    participant V as VS Code
    participant S as SSH Client
    participant R as Remote Server

    D->>V: Connect to Host
    V->>S: Start SSH Connection
    S->>R: Authenticate
    R-->>S: Authentication Accepted
    S->>R: Establish Remote Session
    R-->>V: Initialize VS Code Server
    V-->>D: Open Remote Workspace
```

### 🖆 Remote Terminal

When connected through Remote - SSH, the integrated terminal executes commands on the remote machine.

Example:

```bash
hostname
whoami
pwd
node --version
npm --version
```

The output reflects the remote environment rather than the local machine.

### 🖆 Remote SSH Port Forwarding

Port forwarding allows applications running remotely to be accessed through the local machine.

Suppose a development server runs on remote port `3000`.

```bash
npm run dev
```

If the server listens on port `3000`, use the Ports panel in VS Code to forward that port.

The application may then be accessed through:

```text
http://localhost:3000
```

The forwarded port is a tunnel between the local machine and the remote service.

# 🗁 SSH Configuration and Authentication

SSH provides secure authentication and encrypted communication between the local and remote machines.

### 🖆 Generate an SSH Key

Generate an Ed25519 key:

```bash
ssh-keygen -t ed25519 -C "developer@example.com"
```

The command creates a public and private key pair.

Typical files:

```text
~/.ssh/
├── id_ed25519
└── id_ed25519.pub
```

The private key must remain protected.

### 🖆 Copy the Public Key

On systems with `ssh-copy-id`:

```bash
ssh-copy-id developer@192.168.1.100
```

Alternatively, append the contents of the public key to the remote user's:

```text
~/.ssh/authorized_keys
```

### 🖆 Test Key Authentication

```bash
ssh -i ~/.ssh/id_ed25519 developer@192.168.1.100
```

### 🖆 SSH Agent

An SSH agent can manage loaded private keys.

Start the agent:

```bash
eval "$(ssh-agent -s)"
```

Add the key:

```bash
ssh-add ~/.ssh/id_ed25519
```

List loaded keys:

```bash
ssh-add -l
```

### 🖆 SSH Security Practices

* Prefer public-key authentication.
* Protect private keys with appropriate filesystem permissions.
* Use a passphrase for private keys.
* Avoid sharing private keys between developers.
* Verify remote host fingerprints.
* Use dedicated development accounts.
* Restrict unnecessary SSH access.
* Keep the SSH server and client updated.

# 🗁 Dev Containers

Dev Containers allow VS Code to open a project inside a Docker container.

The project can define its development environment using configuration files.

### 🖆 Understanding Dev Containers

A development container may include:

* Operating system dependencies.
* Programming language runtimes.
* Compilers.
* Package managers.
* Development tools.
* Database clients.
* Project-specific extensions.
* Environment variables.

The development environment is defined declaratively and can be shared with other developers.

### 🖆 Dev Container Architecture

```mermaid
flowchart TD
    A[Developer] --> B[VS Code]
    B --> C[Dev Containers Extension]
    C --> D[Docker Engine]
    D --> E[Development Container]
    E --> F[Project Files]
    E --> G[Runtime and Dependencies]
    E --> H[VS Code Server]
    H --> I[Remote Extensions]
```

### 🖆 Prerequisites

You need:

* VS Code.
* Docker Desktop or Docker Engine.
* Dev Containers extension.
* A project with container configuration or a suitable Dockerfile.

Verify Docker:

```bash
docker --version
```

Check Docker availability:

```bash
docker info
```

### 🖆 Dev Container Directory

A common project structure:

```text
my-project/
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
├── src/
├── package.json
└── README.md
```

The `.devcontainer` directory contains development container configuration.

### 🖆 Create devcontainer.json

Example:

```json
{
  "name": "Node.js Development",
  "build": {
    "dockerfile": "Dockerfile"
  },
  "forwardPorts": [
    3000
  ],
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode"
      ]
    }
  },
  "postCreateCommand": "npm install"
}
```

Important properties:

| Property | Purpose |
|---|---|
| `name` | Development container name |
| `build` | Defines how the container image is built |
| `image` | Uses an existing container image |
| `forwardPorts` | Forwards container ports |
| `customizations` | Configures editor-specific behavior |
| `postCreateCommand` | Runs after container creation |
| `postStartCommand` | Runs when the container starts |
| `postAttachCommand` | Runs when VS Code attaches |
| `remoteUser` | Specifies the user used by VS Code |

### 🖆 Create a Dockerfile

```dockerfile
FROM node:22-bookworm

WORKDIR /workspace

RUN apt-get update \
    && apt-get install -y git curl \
    && rm -rf /var/lib/apt/lists/*

CMD ["sleep", "infinity"]
```

This example creates a Node.js development environment.

The container remains running while VS Code attaches to it.

### 🖆 Open a Project in a Container

1. Install Docker.
2. Install the Dev Containers extension.
3. Create `.devcontainer/devcontainer.json`.
4. Add a Dockerfile or reference an existing image.
5. Open the project in VS Code.
6. Open the Command Palette.
7. Run `Dev Containers: Reopen in Container`.
8. Wait for the image to build and container to start.

### 🖆 Container Lifecycle

```mermaid
flowchart TD
    A[Open Project] --> B[Read Dev Container Configuration]
    B --> C[Build or Pull Image]
    C --> D[Create Container]
    D --> E[Start Container]
    E --> F[Install VS Code Server]
    F --> G[Install Extensions]
    G --> H[Run Lifecycle Commands]
    H --> I[Open Workspace]
```

### 🖆 Attach to an Existing Container

VS Code can attach to an already-running container.

Use:

`Dev Containers: Attach to Running Container`

This is useful when a container is managed independently through Docker or another orchestration system.

### 🖆 Docker Commands for Development

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Build an image:

```bash
docker build -t node-dev .
```

Run a container:

```bash
docker run -d \
  --name node-dev \
  -p 3000:3000 \
  node-dev
```

Inspect logs:

```bash
docker logs node-dev
```

Open a shell:

```bash
docker exec -it node-dev bash
```

Stop a container:

```bash
docker stop node-dev
```

Remove a container:

```bash
docker rm node-dev
```

# 🗁 Windows Subsystem for Linux

Windows Subsystem for Linux allows developers to run a Linux environment directly on Windows.

VS Code can connect to WSL and provide a Linux-based development workflow.

### 🖆 Understanding WSL

WSL allows developers to use:

* Linux distributions.
* Bash and other Linux shells.
* Linux package managers.
* Linux command-line utilities.
* Linux programming runtimes.
* Linux filesystem tools.
* Development services.

WSL 2 uses a lightweight virtualized Linux environment.

### 🖆 WSL Architecture

```mermaid
flowchart TD
    A[Windows Host] --> B[VS Code]
    A --> C[WSL]
    C --> D[Linux Distribution]
    D --> E[Linux Filesystem]
    D --> F[Linux Runtime]
    D --> G[Linux Tools]
    B --> H[WSL Extension]
    H --> D
```

### 🖆 Install WSL

Open PowerShell as an administrator:

```powershell
wsl --install
```

Restart Windows if required.

List installed distributions:

```powershell
wsl --list --verbose
```

Open the default Linux distribution:

```powershell
wsl
```

### 🖆 Install WSL Extension

1. Open VS Code on Windows.
2. Open Extensions.
3. Search for `WSL`.
4. Install the Microsoft extension.
5. Open a WSL terminal.
6. Navigate to a project directory.
7. Execute:

```bash
code .
```

VS Code opens the project using the WSL remote environment.

### 🖆 WSL Development Environment

Example:

```bash
mkdir -p ~/projects/node-api

cd ~/projects/node-api

npm init -y

code .
```

The project and development tools run within Linux.

### 🖆 WSL Filesystem Recommendations

For Linux-based development, keep projects inside the Linux filesystem.

Example:

```text
/home/developer/projects/
```

Accessing Windows files from WSL is possible through mounted paths such as:

```text
/mnt/c/Users/developer/
```

However, Linux filesystem storage generally provides better performance for Linux development workloads.

### 🖆 WSL Useful Commands

Check WSL version:

```powershell
wsl --version
```

List distributions:

```powershell
wsl --list --verbose
```

Shut down WSL:

```powershell
wsl --shutdown
```

Open a specific distribution:

```powershell
wsl -d Ubuntu
```

Update WSL:

```powershell
wsl --update
```

# 🗁 Remote Port Forwarding

Port forwarding allows applications running inside remote environments to be accessed from the local machine.

This is particularly useful for web application development.

### 🖆 Example

Suppose a remote application listens on:

```text
0.0.0.0:3000
```

VS Code can forward remote port `3000` to a local port.

The application becomes accessible through:

```text
http://localhost:3000
```

### 🖆 Forward Ports Through VS Code

1. Connect to the remote environment.
2. Start the application.
3. Open the Ports panel.
4. Select `Forward a Port`.
5. Enter the application port.
6. Open the forwarded address.

### 🖆 Port Forwarding Flow

```mermaid
flowchart LR
    A[Local Browser] --> B[Localhost Port]
    B --> C[VS Code Tunnel]
    C --> D[Remote Port]
    D --> E[Development Server]
```

### 🖆 Port Visibility

Depending on the remote environment, forwarded ports can have different visibility settings.

| Visibility | Purpose |
|---|---|
| Private | Accessible only through the intended local or authenticated environment |
| Public | Accessible to other users when the forwarding provider supports public sharing |

Use private forwarding for internal development services unless external access is explicitly required.

# 🗁 Remote Extensions

VS Code extensions can execute in different environments.

Some extensions run locally, while others run remotely.

### 🖆 Extension Execution Locations

| Location | Purpose |
|---|---|
| Local UI | Provides editor interface features |
| Remote | Accesses remote files, runtimes, and tools |
| Web | Executes in supported browser-based environments |

For example:

* A theme extension usually runs locally.
* A language server may need to run remotely.
* A formatter may execute where the source files are located.
* A remote filesystem extension operates within the remote environment.

### 🖆 Installing Remote Extensions

When connected remotely:

1. Open Extensions.
2. Search for the required extension.
3. Inspect its installation location.
4. Select `Install in SSH: Host`, `Install in Dev Container`, or the relevant remote target.
5. Reload the environment if requested.

### 🖆 Extension Compatibility

Not every extension supports every remote environment.

Check:

* Extension compatibility.
* Required runtime dependencies.
* Operating system support.
* Remote extension execution requirements.
* Whether the extension requires local UI access.

# 🗁 Remote Workspace Configuration

Remote projects can contain workspace-specific configurations.

Common configuration directories include:

```text
.vscode/
├── settings.json
├── extensions.json
├── tasks.json
└── launch.json
```

### 🖆 Remote Settings

Workspace settings can configure:

* Formatting.
* Linting.
* Editor behavior.
* File exclusions.
* Language-specific options.
* Development tooling.

Example:

```json
{
  "editor.formatOnSave": true,
  "editor.tabSize": 2,
  "files.exclude": {
    "**/node_modules": true,
    "**/dist": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true
  }
}
```

### 🖆 Recommended Extensions

Use `extensions.json` to recommend project extensions.

```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "ms-azuretools.vscode-docker"
  ]
}
```

Recommended extensions improve consistency across development environments.

# 🗁 Remote Development Security

Remote development introduces additional security considerations because code, credentials, network connections, and execution environments may exist on different machines.

### 🖆 SSH Security

* Use SSH keys instead of password authentication where appropriate.
* Protect private keys.
* Verify host fingerprints.
* Restrict access to trusted users.
* Use a firewall to control SSH access.
* Keep SSH software updated.

### 🖆 Container Security

* Use trusted base images.
* Avoid running containers as root unnecessarily.
* Do not expose sensitive ports publicly.
* Avoid storing secrets in container images.
* Keep images and dependencies updated.
* Limit container privileges.
* Review mounted host directories.

### 🖆 Secrets Management

Avoid committing secrets to:

```text
.vscode/settings.json
.vscode/tasks.json
.devcontainer/devcontainer.json
Dockerfile
```

Use environment-specific secret management and secure credential providers.

### 🖆 Network Security

* Forward only necessary ports.
* Prefer private access.
* Avoid exposing administrative services.
* Restrict remote network access.
* Use encrypted communication.
* Review firewall and proxy rules.

# 🗁 Remote Development Performance

Remote development performance depends on network quality, remote resources, filesystem behavior, and extension execution.

### 🖆 Network Latency

High network latency can affect:

* File browsing.
* Search operations.
* Terminal responsiveness.
* Language server communication.
* Debugging.
* Large file operations.

Use a stable network connection and choose a geographically appropriate remote environment when possible.

### 🖆 Remote Resource Management

Monitor remote CPU and memory usage.

Linux:

```bash
top
```

Memory:

```bash
free -h
```

Disk:

```bash
df -h
```

Running processes:

```bash
ps aux
```

### 🖆 Filesystem Performance

Large repositories can increase remote indexing and file-watching overhead.

Consider:

* Excluding unnecessary generated directories.
* Avoiding unnecessary filesystem mounts.
* Using native filesystem storage for containers where appropriate.
* Keeping dependencies close to the execution environment.
* Limiting expensive file watchers.

### 🖆 Extension Performance

Install only the extensions required for the project.

Disable unnecessary extensions and inspect extension performance when remote editing becomes slow.

# 🗁 Troubleshooting Remote Development

### 🖆 SSH Connection Failed

Possible causes:

* Incorrect hostname or IP address.
* Incorrect SSH port.
* Network connectivity problems.
* SSH server is unavailable.
* Authentication failure.
* Firewall restrictions.

Test the connection independently:

```bash
ssh -v developer@192.168.1.100
```

The verbose output helps identify authentication and connection failures.

### 🖆 Remote Server Installation Failed

Possible causes:

* Insufficient disk space.
* Missing remote dependencies.
* Unsupported remote operating system.
* Permission problems.
* Network restrictions.
* Interrupted server installation.

Check:

```bash
df -h
uname -a
```

Review the Remote - SSH output channel in VS Code.

### 🖆 Remote Folder Cannot Be Opened

Check:

```bash
pwd
ls -la
```

Verify that the remote user has the required directory permissions.

### 🖆 Port Forwarding Does Not Work

Possible causes:

* Application is not running.
* Incorrect port number.
* Application binds to an unexpected interface.
* Port forwarding is unavailable.
* Another local process occupies the target port.

Check the remote application:

```bash
ss -lntp
```

For container-based applications, also verify Docker port publishing and container networking.

### 🖆 Dev Container Fails to Build

Inspect the Docker build output.

Check:

```bash
docker info
docker images
docker ps -a
```

Common causes include:

* Invalid Dockerfile instructions.
* Missing build dependencies.
* Incorrect image references.
* Docker daemon unavailable.
* Network failures during image downloads.
* Insufficient disk space.

### 🖆 WSL Connection Problems

Check:

```powershell
wsl --list --verbose
wsl --status
```

Restart WSL when appropriate:

```powershell
wsl --shutdown
```

Then reopen the distribution and reconnect VS Code.

### 🖆 Remote Extension Problems

* Check whether the extension supports the remote platform.
* Install it in the correct environment.
* Inspect the extension host logs.
* Reload the VS Code window.
* Update the extension and VS Code.

# 🗁 Practical Exercises

### 🖆 Exercise: Connect to a Linux Server

Requirements:

1. Install Remote - SSH.
2. Configure an SSH host.
3. Connect to a remote Linux machine.
4. Open a remote project.
5. Execute Linux commands through the integrated terminal.

### 🖆 Exercise: Configure SSH Key Authentication

Requirements:

1. Generate an Ed25519 key.
2. Add the public key to the remote account.
3. Configure the SSH host.
4. Authenticate using the private key.
5. Verify that the connection works.

### 🖆 Exercise: Configure a Dev Container

Requirements:

1. Install Docker.
2. Install Dev Containers.
3. Create `.devcontainer/devcontainer.json`.
4. Configure a Node.js development image.
5. Install project dependencies.
6. Open the project inside the container.

### 🖆 Exercise: Configure WSL Development

Requirements:

1. Install WSL 2.
2. Install a Linux distribution.
3. Install the WSL extension.
4. Create a project inside the Linux filesystem.
5. Open the project using `code .`.
6. Execute Node.js commands from the WSL terminal.

### 🖆 Exercise: Forward a Development Port

Requirements:

1. Start a web application on port `3000`.
2. Connect to a remote environment.
3. Forward port `3000`.
4. Access the application through the local browser.
5. Verify the connection.

### 🖆 Exercise: Create a Reproducible Environment

Create a Dev Container configuration that includes:

* Node.js.
* Git.
* ESLint.
* Prettier.
* A forwarded development port.
* An automatic dependency installation command.

# 🗁 Quick Reference

| Feature | Tool or Configuration |
|---|---|
| Remote Linux development | Remote - SSH |
| Container development | Dev Containers |
| Linux development on Windows | WSL |
| SSH configuration | `~/.ssh/config` |
| SSH key generation | `ssh-keygen` |
| SSH key authentication | `ssh-add` |
| SSH connection testing | `ssh -v` |
| Container configuration | `.devcontainer/devcontainer.json` |
| Container image | `Dockerfile` |
| Running containers | `docker ps` |
| Container logs | `docker logs` |
| Container shell | `docker exec -it` |
| WSL distributions | `wsl --list --verbose` |
| WSL shutdown | `wsl --shutdown` |
| Remote port forwarding | VS Code Ports panel |
| Remote task execution | `.vscode/tasks.json` |
| Remote debugging | `.vscode/launch.json` |

# 🗁 Summary

VS Code Remote Development allows developers to work in environments outside their local operating system.

Its primary capabilities include:

* Remote Linux development through SSH.
* Container-based development through Dev Containers.
* Linux development on Windows through WSL.
* Remote terminal and filesystem access.
* Port forwarding.
* Remote extension execution.
* Shared workspace configuration.
* Integration with tasks and debugging.

For professional development workflows, Remote Development helps maintain consistent environments, isolate dependencies, and work directly with the infrastructure where applications are built and executed.

# 🗁 Further Learning

* [VS Code Remote Development Documentation](https://code.visualstudio.com/docs/remote/remote-overview)
* [Remote - SSH Documentation](https://code.visualstudio.com/docs/remote/ssh)
* [Dev Containers Documentation](https://code.visualstudio.com/docs/devcontainers/containers)
* [WSL Documentation](https://code.visualstudio.com/docs/remote/wsl)
* [Microsoft WSL Documentation](https://learn.microsoft.com/en-us/windows/wsl/)
* [Docker Documentation](https://docs.docker.com/)
* [OpenSSH Documentation](https://www.openssh.com/manual.html)
