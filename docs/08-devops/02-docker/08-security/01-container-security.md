# Container Security

Container security is the practice of protecting containerized applications, images, runtime environments, infrastructure, and communication channels from security threats.

Containers provide process isolation and resource control, but they share the host operating system kernel. This makes container security an important part of the overall infrastructure security strategy.

A secure container environment requires protection throughout the application lifecycle, from image creation to production deployment.

# 🗁 What Is Container Security?

Container security covers the technologies, configurations, and operational practices used to protect container environments.

It includes:

* Container image security.
* Runtime security.
* Host operating system security.
* Network security.
* Access control.
* Secrets management.
* Vulnerability management.
* Container isolation.
* Monitoring and auditing.

Container security is not a single configuration option. It is a collection of controls applied across the container lifecycle.

# 🗁 Container Security Lifecycle

Container security begins during development and continues throughout deployment and operation.

```mermaid
flowchart TD
    A["Source Code"] --> B["Secure Build Process"]
    B --> C["Image Vulnerability Scanning"]
    C --> D["Image Registry"]
    D --> E["Secure Deployment"]
    E --> F["Container Runtime"]
    F --> G["Monitoring and Auditing"]
    G --> H["Updates and Remediation"]
    H --> B
```

Each stage introduces different security requirements.

| Lifecycle stage | Security focus |
|---|---|
| Development | Secure application code and dependencies |
| Build | Trusted base images and reproducible builds |
| Image storage | Registry authentication and access control |
| Deployment | Secure configuration and least privilege |
| Runtime | Isolation, monitoring, and resource controls |
| Maintenance | Patching, scanning, and incident response |

# 🗁 Container Security Architecture

A containerized application depends on multiple infrastructure layers.

```mermaid
flowchart TD
    A["Application Security"] --> B["Container Security"]
    B --> C["Container Runtime"]
    C --> D["Host Operating System"]
    D --> E["Infrastructure Security"]
    F["Network Security"] --> B
    G["Identity and Access Control"] --> B
    H["Monitoring and Auditing"] --> B
```

Security controls must cover all these layers.

For example, a secure application image cannot compensate for an unpatched host operating system or unrestricted container privileges.

# 🗁 Container Isolation

Containers isolate processes using Linux kernel features.

Two important mechanisms are namespaces and control groups.

**Namespaces**

Namespaces provide isolation between groups of processes.

Important namespace types include:

| Namespace | Purpose |
|---|---|
| PID | Isolates process identifiers |
| NET | Isolates network interfaces and networking resources |
| MNT | Isolates mount points |
| UTS | Isolates hostname and domain information |
| IPC | Isolates interprocess communication resources |
| USER | Isolates user and group identifiers |
| CGROUP | Isolates the view of control group resources |

**Control Groups**

Control groups, commonly called cgroups, control and account for resource consumption.

They help limit:

* CPU usage.
* Memory consumption.
* Process counts.
* I/O activity.

Namespaces provide isolation, while cgroups provide resource control.

Together, they form important foundations of Linux container isolation.

# 🗁 Root User and Privilege Management

By default, containers may run processes as the root user inside their namespaces.

Although container root is not automatically equivalent to unrestricted host root, running applications as root increases the potential impact of container compromise.

A safer approach is to use a dedicated non-root user.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

EXPOSE 3000

CMD ["node", "src/server.js"]
```

The `USER` instruction defines the user that runs subsequent commands and the default container process.

Verify the running user:

```bash
docker exec my-app id
```

Using a non-root user helps reduce unnecessary privileges.

# 🗁 Running Containers with a Read-Only Filesystem

A read-only root filesystem prevents processes from modifying the container's root filesystem.

This reduces the impact of attacks that attempt to write malicious files or modify application binaries.

Example:

```bash
docker run -d \
  --name secure-app \
  --read-only \
  nginx:stable
```

Some applications require writable temporary directories.

A temporary filesystem can be mounted for those operations:

```bash
docker run -d \
  --name secure-app \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  nginx:stable
```

Docker Compose example:

```yaml
services:
  app:
    image: nginx:stable
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
```

Applications should be tested carefully because a read-only filesystem may prevent software from writing caches, temporary files, or runtime data.

Persistent application data should be mounted through appropriately secured volumes.

# 🗁 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller permissions.

Instead of granting a process every root capability, Docker can provide only the capabilities it requires.

For example, containers commonly receive a default set of capabilities.

A more restrictive configuration can remove all capabilities and add back only necessary ones.

```bash
docker run -d \
  --name secure-app \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  nginx:stable
```

The `NET_BIND_SERVICE` capability allows a process to bind to privileged network ports.

Docker Compose example:

```yaml
services:
  app:
    image: nginx:stable
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE
```

The correct capabilities depend on application requirements.

Avoid adding capabilities without understanding their security implications.

# 🗁 Privileged Containers

The `--privileged` option gives a container extensive access to host capabilities and devices.

Example:

```bash
docker run --privileged nginx:stable
```

Privileged containers significantly weaken isolation and can expose the host to serious security risks.

Avoid privileged mode for ordinary application workloads.

If a container requires access to a particular device or capability, grant only the specific permission required.

For example:

```bash
docker run \
  --device=/dev/example \
  my-device-app
```

This is preferable to granting unrestricted privileged access when device access is the only requirement.

# 🗁 Seccomp Security Profiles

Seccomp, short for Secure Computing Mode, restricts which system calls a process can execute.

Docker uses a default seccomp profile to block or restrict certain system calls.

This helps reduce the kernel attack surface available to containers.

Run a container with Docker's default seccomp behavior:

```bash
docker run -d nginx:stable
```

Specify a custom seccomp profile:

```bash
docker run -d \
  --security-opt seccomp=./seccomp-profile.json \
  nginx:stable
```

A custom profile can restrict system calls further according to application requirements.

Avoid disabling seccomp without a specific technical reason.

# 🗁 AppArmor and SELinux

AppArmor and SELinux provide mandatory access control mechanisms for Linux systems.

They can restrict the resources and operations available to container processes.

**AppArmor**

AppArmor uses security profiles to control application behavior.

Docker supports AppArmor profiles through security options.

Example:

```bash
docker run -d \
  --security-opt apparmor=docker-default \
  nginx:stable
```

**SELinux**

SELinux uses security labels and policies to enforce access control.

Docker supports SELinux labeling options for containers and mounted volumes.

Example:

```bash
docker run -d \
  --security-opt label=level:s0:c100,c200 \
  nginx:stable
```

The exact configuration depends on the host distribution and security policy.

These mechanisms add defense in depth beyond ordinary filesystem permissions.

# 🗁 Resource Limits and Denial of Service Protection

A compromised or malfunctioning container can consume excessive host resources.

Resource limits help reduce this risk.

Example:

```bash
docker run -d \
  --name limited-app \
  --memory=512m \
  --cpus=1.0 \
  --pids-limit=100 \
  nginx:stable
```

Docker Compose example:

```yaml
services:
  app:
    image: nginx:stable
    mem_limit: 512m
    cpus: 1.0
    pids_limit: 100
```

Important controls include:

* Memory limits.
* CPU limits.
* Process count limits.
* Storage quotas where supported.
* Network rate controls through appropriate host-level tooling.

Resource constraints reduce the likelihood that one container can exhaust resources needed by other services.

# 🗁 Container Network Security

Container networking determines how containers communicate with each other and with external systems.

Unrestricted communication increases the potential impact of compromised services.

Security practices include:

* Use separate networks for unrelated services.
* Avoid publishing unnecessary ports.
* Restrict access to databases.
* Use firewalls and network policies.
* Encrypt sensitive network communication.
* Limit outbound connections when appropriate.

Example Compose configuration:

```yaml
services:
  proxy:
    image: nginx:stable
    ports:
      - "443:443"
    networks:
      - frontend

  app:
    image: example-app:1.0.0
    expose:
      - "3000"
    networks:
      - frontend
      - backend

  database:
    image: postgres:17
    networks:
      - backend

networks:
  frontend:
  backend:
    internal: true
```

The database is isolated from direct external access.

Only the reverse proxy publishes an external port.

# 🗁 Docker Socket Security

The Docker daemon socket commonly exists at:

```text
/var/run/docker.sock
```

It allows authorized clients to communicate with the Docker daemon.

Mounting the Docker socket into a container can effectively grant extensive control over the Docker host.

Example:

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock my-app
```

This pattern is sometimes used by automation tools, but it introduces significant security risk.

An application with access to the Docker socket may be able to create privileged containers, mount host directories, or otherwise gain control over the host.

Recommended practices:

* Avoid mounting the Docker socket into application containers.
* Restrict access to Docker daemon APIs.
* Use dedicated build infrastructure.
* Prefer narrowly scoped automation interfaces.
* Protect remote Docker daemon endpoints.

Docker socket access should be treated as highly privileged access.

# 🗁 Container Secrets Security

Applications frequently require sensitive information such as:

* Database passwords.
* API tokens.
* Private keys.
* Authentication credentials.
* TLS certificates.

Avoid embedding secrets directly into Dockerfiles.

Incorrect example:

```dockerfile
ENV DATABASE_PASSWORD=my-password
```

Secrets included in image layers or metadata may remain accessible even if later commands attempt to remove them.

A better approach is to provide secrets at runtime through an appropriate secret-management mechanism.

Docker Compose example:

```yaml
services:
  app:
    image: example-app:1.0.0
    secrets:
      - database_password

secrets:
  database_password:
    file: ./secrets/database_password.txt
```

The application reads the secret from:

```text
/run/secrets/database_password
```

Production deployments should use controlled secret storage, restricted access, and regular credential rotation.

# 🗁 Container Image Security

Container images are the foundation of running containers.

An insecure image can introduce vulnerabilities into every environment where it is deployed.

Important image security practices include:

* Use trusted base images.
* Keep dependencies updated.
* Scan images for vulnerabilities.
* Remove unnecessary packages.
* Avoid embedding credentials.
* Use multi-stage builds.
* Pin important dependency versions.
* Verify image provenance where available.
* Publish images through controlled CI/CD pipelines.

Example of a smaller multi-stage Dockerfile:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev

COPY --from=build /app/dist ./dist

USER node

CMD ["node", "dist/server.js"]
```

This example separates the build environment from the production runtime environment.

A smaller runtime image generally reduces unnecessary components and the potential attack surface.

# 🗁 Docker Daemon Security

The Docker daemon manages images, containers, networks, and volumes.

Access to the daemon is highly privileged because it can create containers with extensive host access.

Important security practices include:

* Restrict membership in the Docker group.
* Protect Docker socket permissions.
* Secure remote daemon connections.
* Use TLS when exposing remote Docker APIs.
* Keep Docker Engine updated.
* Monitor daemon activity.
* Avoid exposing the daemon directly to untrusted networks.

On many Linux systems, membership in the `docker` group effectively grants root-equivalent control over the host.

Therefore, Docker group membership should be granted only to trusted administrators and automation identities.

# 🗁 Docker Content Trust and Image Verification

Image verification helps establish confidence in the origin and integrity of container images.

Important concepts include:

* Image signatures.
* Cryptographic verification.
* Image provenance.
* Trusted publishers.
* Software supply-chain metadata.

Docker Content Trust historically provided image signing and verification through Notary-based mechanisms.

For modern supply-chain workflows, tools such as Cosign and Sigstore can sign container images and verify their authenticity.

Example Cosign verification:

```bash
cosign verify \
  registry.example.com/company/my-app:1.0.0
```

The verification policy must identify trusted signing identities and authorities. Running verification without a suitable trust policy does not establish that an image is safe.

# 🗁 Runtime Monitoring

Container security does not end after deployment.

Runtime monitoring helps detect suspicious behavior and unexpected changes.

Monitor:

* Unexpected process execution.
* Unusual network connections.
* Privilege escalation attempts.
* Unexpected filesystem modifications.
* Resource consumption anomalies.
* Container restarts and failures.
* Unauthorized image changes.

Useful tools include:

| Tool | Purpose |
|---|---|
| Docker logs | Application and container logs |
| Docker events | Runtime event monitoring |
| Falco | Runtime threat detection |
| Prometheus | Metrics collection |
| Grafana | Metrics visualization |
| Auditd | Linux system auditing |
| OpenTelemetry | Application telemetry |

Example Docker event monitoring:

```bash
docker events
```

Inspect running containers:

```bash
docker ps
```

Inspect resource usage:

```bash
docker stats
```

Runtime monitoring should be integrated with centralized alerting and incident response processes.

# 🗁 Secure Docker Compose Configuration

Docker Compose supports several security-related settings.

Example:

```yaml
services:
  app:
    image: registry.example.com/company/my-app:1.0.0

    user: "1000:1000"

    read_only: true

    cap_drop:
      - ALL

    security_opt:
      - no-new-privileges:true

    init: true

    mem_limit: 512m

    cpus: 1.0

    pids_limit: 100

    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m

    networks:
      - frontend

networks:
  frontend:
    internal: true
```

Important settings:

| Setting | Purpose |
|---|---|
| `user` | Runs the process with a specified user |
| `read_only` | Makes the container root filesystem read-only |
| `cap_drop` | Removes Linux capabilities |
| `security_opt` | Configures additional security options |
| `init` | Uses a small init process |
| `mem_limit` | Limits memory consumption |
| `cpus` | Limits CPU allocation |
| `pids_limit` | Limits the number of processes |
| `tmpfs` | Provides temporary filesystem storage |

These settings should be tested against application requirements before production deployment.

# 🗁 Common Container Security Threats

| Threat | Description | Mitigation |
|---|---|---|
| Vulnerable images | Known vulnerabilities in image packages | Image scanning and patching |
| Privileged containers | Excessive host-level access | Avoid privileged mode |
| Root execution | Unnecessary process privileges | Use non-root users |
| Exposed Docker socket | Unauthorized daemon control | Restrict socket access |
| Secret leakage | Credentials exposed in images or logs | Secret management |
| Network exposure | Unnecessary service accessibility | Network isolation |
| Resource exhaustion | Excessive CPU or memory consumption | Resource limits |
| Untrusted images | Images from unknown sources | Verify image provenance |
| Outdated runtime | Vulnerabilities in Docker Engine or host | Regular updates |
| Runtime compromise | Malicious container behavior | Runtime monitoring |

# 🗁 Container Security Best Practices

**Image security**

* Use trusted and maintained base images.
* Scan images before deployment.
* Remove unnecessary packages.
* Avoid embedding secrets.
* Use immutable image references.
* Verify image signatures and provenance.
* Rebuild images regularly to incorporate security updates.

**Runtime security**

* Run containers as non-root users.
* Avoid privileged containers.
* Drop unnecessary Linux capabilities.
* Enable appropriate security profiles.
* Use read-only root filesystems where possible.
* Apply CPU, memory, and process limits.
* Monitor unexpected runtime behavior.

**Infrastructure security**

* Keep the host operating system updated.
* Restrict Docker daemon access.
* Secure registry communication with TLS.
* Segment container networks.
* Protect persistent volumes.
* Centralize logs and security events.
* Back up important application data.

**Operational security**

* Automate vulnerability scanning.
* Define image approval policies.
* Rotate credentials regularly.
* Audit access permissions.
* Maintain incident response procedures.
* Review container configurations before deployment.

# 🗁 Container Security Checklist

Before deploying a containerized application, verify:

* [ ] Trusted base images are used.
* [ ] Images are scanned for vulnerabilities.
* [ ] Application dependencies are updated.
* [ ] Containers run as non-root users.
* [ ] Privileged mode is disabled unless explicitly required.
* [ ] Unnecessary capabilities are removed.
* [ ] Read-only filesystems are enabled where practical.
* [ ] Docker's default or an appropriate custom seccomp profile is used.
* [ ] AppArmor or SELinux is configured where supported.
* [ ] Resource limits are configured.
* [ ] Unnecessary ports are not published.
* [ ] Internal services use isolated networks.
* [ ] Secrets are not embedded in images.
* [ ] Docker socket access is restricted.
* [ ] Docker daemon access is controlled.
* [ ] Logs and runtime events are monitored.
* [ ] Images and infrastructure receive regular security updates.

# 🗁 Summary

Container security protects applications, images, runtime environments, and the infrastructure that supports them.

Important security concepts include:

* Linux namespaces and control groups.
* Non-root container execution.
* Linux capabilities.
* Seccomp, AppArmor, and SELinux.
* Read-only filesystems.
* Resource limits.
* Network isolation.
* Docker socket protection.
* Secrets management.
* Image verification.
* Runtime monitoring.
* Secure Docker Compose configuration.

A strong container security strategy applies defense in depth: reduce privileges, minimize attack surfaces, protect credentials, verify images, isolate workloads, and continuously monitor deployed containers.
