# Rootless Containers

Rootless containers are containers that run without requiring the container runtime or container workloads to have root privileges on the host operating system.

Traditional Docker installations commonly use a privileged daemon to manage containers. Rootless mode changes this architecture by running both the Docker daemon and containers inside a non-root user's environment.

This reduces the potential impact of container vulnerabilities and limits the privileges available to containerized workloads.

Rootless containers are an important security practice for development environments, CI/CD systems, and production infrastructure.

# 🗁 What Are Rootless Containers?

A rootless container environment runs container management processes without host-level root privileges.

In a traditional Docker installation:

* The Docker daemon commonly runs as root.
* The daemon manages container processes.
* Access to the Docker daemon can provide root-equivalent control over the host.

In rootless Docker:

* The Docker daemon runs as an ordinary user.
* Containers run within that user's privilege boundaries.
* User namespaces map container user IDs to unprivileged host user IDs.
* Administrative operations are restricted to what the user is permitted to perform.

The key distinction is that root inside a rootless container does not become root on the host.

# 🗁 Traditional Docker vs Rootless Docker

```mermaid
flowchart TD
    subgraph Traditional["Traditional Docker"]
        A["Host Root User"] --> B["Docker Daemon"]
        B --> C["Container Runtime"]
        C --> D["Container Processes"]
    end

    subgraph Rootless["Rootless Docker"]
        E["Unprivileged Host User"] --> F["Rootless Docker Daemon"]
        F --> G["Rootless Container Runtime"]
        G --> H["Container Processes"]
    end
```

| Feature | Traditional Docker | Rootless Docker |
|---|---|---|
| Docker daemon | Usually runs as root | Runs as non-root |
| Host privilege | Requires privileged daemon access | Uses unprivileged user |
| Container root | Isolated through namespaces and other controls | Mapped through user namespaces |
| Installation | Commonly system-managed | User-managed |
| Network configuration | Native Docker networking options | May require rootless networking components |
| Port binding | Can bind privileged ports with appropriate permissions | Normally restricted for ports below 1024 |
| Security exposure | Daemon compromise can expose host root | Daemon compromise is generally limited to the user account |
| Resource configuration | Broad host-level configuration | Subject to user and system limitations |

Rootless mode reduces privilege exposure but does not eliminate all container security risks.

# 🗁 Linux User Namespaces

User namespaces are a Linux kernel feature that allow a process to have different user and group IDs inside and outside a namespace.

For example, a process may appear as UID `0` inside a container while being mapped to an unprivileged UID on the host.

Example mapping:

```text
Inside container    Host system
----------------    -----------
UID 0               UID 100000
UID 1               UID 100001
UID 2               UID 100002
UID 3               UID 100003
```

The actual mapping depends on the configured subordinate UID and GID ranges.

This mechanism allows container processes to operate with container-level privileges without receiving equivalent privileges on the host.

# 🗁 Subordinate UID and GID Ranges

Rootless Docker commonly uses subordinate user and group ID ranges.

These ranges are configured in:

```text
/etc/subuid
/etc/subgid
```

Inspect the current user's mappings:

```bash
grep "^$USER:" /etc/subuid
grep "^$USER:" /etc/subgid
```

Example:

```text
developer:100000:65536
```

This means the user has an allocated range of 65,536 subordinate IDs beginning at 100000.

The ranges allow Docker to map container identities to unprivileged host identities.

On systems that support the relevant user namespace mechanisms, these mappings are important for rootless operation.

# 🗁 Rootless Docker Architecture

Rootless Docker uses several components to manage containers without a privileged daemon.

Important components include:

| Component | Purpose |
|---|---|
| User namespaces | Map container IDs to unprivileged host IDs |
| Rootless Docker daemon | Manages containers without host root |
| RootlessKit | Creates and manages rootless execution environments |
| containerd | Manages container lifecycle operations |
| runc | Creates and runs containers |
| slirp4netns | Provides user-mode networking |
| pasta | Provides another rootless networking implementation |

The exact components and networking implementation depend on the Docker installation and system configuration.

# 🗁 Rootless Docker Requirements

Before installing Rootless Docker, verify that the system supports the necessary features.

Common requirements include:

* Linux operating system.
* User namespaces enabled.
* `newuidmap` and `newgidmap` utilities.
* Subordinate UID and GID ranges.
* RootlessKit and required networking components.
* Compatible Docker Engine installation.
* A suitable user-level service manager, commonly systemd.

Check the operating system:

```bash
cat /etc/os-release
```

Check kernel information:

```bash
uname -r
```

Check user namespace configuration:

```bash
sysctl kernel.unprivileged_userns_clone
```

This setting is distribution-dependent. Some systems do not expose it, while others may use different controls.

Check subordinate ID mappings:

```bash
grep "^$USER:" /etc/subuid
grep "^$USER:" /etc/subgid
```

# 🗁 Installing Rootless Docker

Docker provides a rootless installation script through its official installation tools.

On a system with Docker Engine already installed, run:

```bash
dockerd-rootless-setuptool.sh install
```

The setup tool configures the rootless Docker environment for the current user.

If the setup utility is unavailable, install the required Docker rootless extras and dependencies using the package manager appropriate to the Linux distribution.

After successful setup, the user can manage the rootless daemon without using `sudo`.

# 🗁 Starting the Rootless Docker Service

Rootless Docker commonly uses a systemd user service.

Enable and start it:

```bash
systemctl --user enable docker
systemctl --user start docker
```

Check its status:

```bash
systemctl --user status docker
```

If the user service must remain available after logout, enable lingering:

```bash
sudo loginctl enable-linger "$USER"
```

Lingering allows the user manager and associated services to continue running without an active login session.

# 🗁 Configuring the Docker Client

The Docker CLI needs to connect to the rootless daemon rather than the system-wide Docker daemon.

The rootless installation usually configures a Docker context automatically.

List available contexts:

```bash
docker context ls
```

Select the rootless context:

```bash
docker context use rootless
```

Inspect the active context:

```bash
docker context show
```

Check the Docker endpoint:

```bash
docker context inspect rootless
```

The rootless Docker socket is commonly located at:

```text
/run/user/1000/docker.sock
```

The numeric directory corresponds to the user's UID and varies between systems.

You can also configure the endpoint through the environment:

```bash
export DOCKER_HOST="unix:///run/user/$(id -u)/docker.sock"
```

This environment variable is useful when a tool needs to communicate directly with the rootless daemon.

# 🗁 Verifying Rootless Docker

After installation, verify that Docker is operating in rootless mode.

Run:

```bash
docker info
```

Look for the security options section:

```text
Security Options:
  seccomp
  rootless
```

The exact output depends on the Docker version and configuration.

Check the daemon process:

```bash
ps -ef | grep dockerd
```

Verify the current user:

```bash
id
```

Run a test container:

```bash
docker run --rm hello-world
```

The container should start successfully through the rootless daemon.

# 🗁 Running Containers in Rootless Mode

Once rootless Docker is configured, ordinary Docker commands can be used.

Run a container:

```bash
docker run -d \
  --name web-server \
  nginx:stable
```

List containers:

```bash
docker ps
```

Inspect a container:

```bash
docker inspect web-server
```

View logs:

```bash
docker logs web-server
```

Stop the container:

```bash
docker stop web-server
```

Remove the container:

```bash
docker rm web-server
```

The Docker CLI workflow remains largely unchanged.

The difference is the privilege context in which the Docker daemon and containers operate.

# 🗁 Rootless Networking

Networking is one of the main differences between rootless and traditional Docker.

Traditional Docker commonly uses kernel-level networking features that require elevated privileges.

Rootless Docker uses user-space networking components to provide network connectivity.

Common implementations include:

* RootlessKit networking.
* slirp4netns.
* pasta.

These components allow containers to communicate without requiring the rootless daemon to configure privileged host networking directly.

Example:

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx:stable
```

Access the application through:

```text
http://localhost:8080
```

Rootless Docker can have networking performance and feature limitations compared with traditional Docker networking.

# 🗁 Privileged Port Restrictions

On Linux, binding to ports below 1024 normally requires additional privileges or a specific system configuration.

For example:

```bash
docker run -d \
  -p 80:80 \
  nginx:stable
```

This may fail in a rootless environment depending on the host configuration.

A common solution is to use a higher host port:

```bash
docker run -d \
  -p 8080:80 \
  nginx:stable
```

Another option is to configure an appropriate host-level mechanism to permit unprivileged binding.

For example, an administrator can adjust the minimum unprivileged port:

```bash
sudo sysctl net.ipv4.ip_unprivileged_port_start=80
```

This is a host-wide networking setting and should be evaluated carefully before applying it.

# 🗁 Rootless Docker Storage

Rootless Docker stores its data within the user's home directory by default.

A common data directory is:

```text
~/.local/share/docker
```

Inspect the Docker root directory:

```bash
docker info --format '{{.DockerRootDir}}'
```

Rootless storage drivers may differ from traditional Docker installations.

The `overlay2` driver may not be available in every rootless configuration. Rootless Docker can use `fuse-overlayfs` or other supported storage implementations depending on the kernel and system environment.

Check the active storage driver:

```bash
docker info --format '{{.Driver}}'
```

Storage performance and compatibility should be tested for workloads with substantial filesystem activity.

# 🗁 Rootless Docker Compose

Docker Compose can be used with a rootless Docker daemon.

Example `compose.yaml`:

```yaml
services:
  web:
    image: nginx:stable
    container_name: rootless-web

    ports:
      - "8080:80"

    restart: unless-stopped
```

Start the application:

```bash
docker compose up -d
```

Inspect the services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Stop the application:

```bash
docker compose down
```

Compose commands operate through the Docker endpoint selected by the CLI context or `DOCKER_HOST` environment variable.

# 🗁 Rootless Containers vs Non-Root Containers

Rootless Docker and non-root containers are related but different security concepts.

**Non-root container**

A non-root container runs its application process as a non-root user inside the container.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

The Docker daemon may still run as host root.

**Rootless Docker**

Rootless Docker runs the Docker daemon itself as an unprivileged host user.

The container runtime and container processes operate within the user's privilege boundaries.

Both approaches can be used together.

| Feature | Non-root container | Rootless Docker |
|---|---|---|
| Application user | Non-root inside container | Can be root or non-root inside mapped namespace |
| Docker daemon | May run as root | Runs as non-root |
| Host daemon privileges | Unchanged | Reduced |
| Main security benefit | Reduces application process privileges | Reduces daemon and container host privileges |
| Can be combined? | Yes | Yes |

For stronger isolation, use rootless Docker and configure application containers to run as non-root users.

# 🗁 Rootless Docker Limitations

Rootless Docker improves security but introduces operational trade-offs.

Common limitations include:

* Networking may have additional overhead.
* Binding privileged ports may require host configuration.
* Some storage drivers require additional dependencies.
* Certain kernel features may not be available.
* Device access can be restricted.
* Some privileged workloads cannot run.
* Resource limits may require additional system configuration.
* Host-level networking and storage integrations may differ.

Applications that require direct access to host devices, kernel features, or specialized networking should be tested carefully.

# 🗁 Troubleshooting Rootless Docker

**Docker daemon is not running**

Check the user service:

```bash
systemctl --user status docker
```

Restart it:

```bash
systemctl --user restart docker
```

Inspect service logs:

```bash
journalctl --user -u docker
```

**Permission or subordinate ID errors**

Check subordinate mappings:

```bash
grep "^$USER:" /etc/subuid
grep "^$USER:" /etc/subgid
```

Verify the mapping utilities:

```bash
command -v newuidmap
command -v newgidmap
```

**Docker client connects to the wrong daemon**

Check the active context:

```bash
docker context show
```

Select the rootless context:

```bash
docker context use rootless
```

Check the Docker endpoint:

```bash
echo "$DOCKER_HOST"
```

**Port binding errors**

Use a higher host port:

```bash
docker run -d -p 8080:80 nginx:stable
```

Check the unprivileged port configuration:

```bash
sysctl net.ipv4.ip_unprivileged_port_start
```

**Storage driver problems**

Check the active driver:

```bash
docker info --format '{{.Driver}}'
```

Inspect available storage components:

```bash
command -v fuse-overlayfs
```

Install compatible storage dependencies when required by the distribution and Docker configuration.

# 🗁 Rootless Docker Security Best Practices

* Run Docker as an unprivileged user.
* Avoid using `sudo` for ordinary rootless Docker operations.
* Use non-root application users inside containers.
* Keep Docker Engine and dependencies updated.
* Restrict access to the user's Docker socket.
* Use trusted and scanned container images.
* Apply container resource limits.
* Avoid privileged containers.
* Use read-only filesystems where practical.
* Restrict network exposure.
* Protect persistent storage.
* Monitor container activity.
* Keep host user accounts secure.

Rootless Docker does not protect against every attack. A compromised application may still access files and resources available to the host user running the daemon.

# 🗁 Rootless Docker Security Checklist

* [ ] Docker daemon runs as a non-root user.
* [ ] User namespaces are configured correctly.
* [ ] Subordinate UID and GID mappings are available.
* [ ] Rootless Docker service starts successfully.
* [ ] Docker CLI uses the rootless context.
* [ ] Container images are trusted and scanned.
* [ ] Applications run as non-root users where possible.
* [ ] Privileged containers are avoided.
* [ ] Host port exposure is controlled.
* [ ] Resource limits are configured.
* [ ] Docker socket access is restricted.
* [ ] Persistent storage permissions are reviewed.
* [ ] Logs and runtime behavior are monitored.

# 🗁 Summary

Rootless containers improve container security by running the Docker daemon and workloads without host-level root privileges.

Important concepts include:

* Linux user namespaces.
* Subordinate UID and GID mappings.
* RootlessKit.
* Rootless networking.
* Rootless storage.
* Docker user services.
* Non-root application execution.
* Rootless Docker Compose.
* Privilege and networking limitations.

Rootless Docker is an effective defense-in-depth measure because it reduces the privileges available to the container management process and limits the potential impact of a daemon compromise.
