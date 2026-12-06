# Container Security

Container security protects containerized applications, their images, runtime environments, infrastructure, and communication channels from vulnerabilities and unauthorized access.

Containers provide application isolation and portability, but they share the host operating system kernel. This creates security considerations that differ from traditional virtual machines.

A secure container environment requires protection throughout the container lifecycle, from image creation to deployment and runtime operation.

# 🗁 Container Security Architecture

Container security covers several interconnected layers:

* Host operating system.
* Container runtime.
* Container images.
* Running containers.
* Container networks.
* Persistent storage.
* Secrets and credentials.
* Orchestration platforms.
* Monitoring and auditing.

```mermaid
flowchart TD
    A[Container Security] --> H[Host Security]
    A --> R[Runtime Security]
    A --> I[Image Security]
    A --> N[Network Security]
    A --> D[Data and Secrets]
    A --> O[Orchestration Security]
    A --> M[Monitoring and Auditing]
```

Security controls should protect each layer rather than relying on container isolation alone.

# 🗁 Container Isolation

Containers isolate processes and resources using operating-system features.

Two important Linux mechanisms are namespaces and control groups.

**Namespaces**

Namespaces provide isolation between processes and system resources.

Common Linux namespaces include:

| Namespace | Isolation |
|---|---|
| PID | Process identifiers |
| NET | Network interfaces and routing |
| MNT | Filesystem mount points |
| UTS | Hostname and domain name |
| IPC | Interprocess communication |
| USER | User and group identifiers |
| CGROUP | Control-group visibility |
| TIME | System time namespaces |

**Control Groups**

Control groups (cgroups) manage and limit resource consumption.

They can control:

* CPU usage.
* Memory usage.
* Block I/O.
* Process counts.

Namespaces provide resource isolation, while cgroups provide resource accounting and limits.

# 🗁 Container Security Boundaries

A container is not equivalent to a virtual machine.

Containers share the host kernel, so a kernel vulnerability or incorrectly configured runtime can affect multiple containers and potentially the host.

```mermaid
flowchart TD
    H[Host Operating System Kernel]
    H --> R[Container Runtime]
    R --> C1[Container A]
    R --> C2[Container B]
    R --> C3[Container C]
    C1 --> P1[Application Process]
    C2 --> P2[Application Process]
    C3 --> P3[Application Process]
```

Important security boundaries include:

* Container-to-container isolation.
* Container-to-host isolation.
* Container-to-network isolation.
* Container-to-storage isolation.
* Privilege separation.

High-risk workloads may require stronger isolation mechanisms, such as dedicated virtual machines, sandboxed runtimes, or separate worker nodes.

# 🗁 Container Host Security

The container host is a critical security boundary because it provides the kernel and runtime used by containers.

Host security practices include:

* Use a supported and patched operating system.
* Remove unnecessary packages and services.
* Restrict administrative access.
* Disable unused network services.
* Configure host firewalls.
* Protect SSH access.
* Enable security auditing.
* Monitor kernel and runtime events.
* Restrict access to container runtime sockets.
* Apply filesystem permissions carefully.

The Docker daemon socket, commonly `/var/run/docker.sock`, provides powerful control over the Docker environment.

Giving a container access to this socket can effectively grant extensive control over the host.

Avoid mounting the Docker socket into application containers unless there is a carefully justified and controlled requirement.

# 🗁 Container Image Security

A container image contains the application, runtime dependencies, libraries, and filesystem layers required to create a container.

An insecure image can introduce vulnerabilities into every container created from it.

Image security practices include:

* Use trusted base images.
* Prefer minimal images.
* Pin image versions or immutable digests.
* Scan images for vulnerabilities.
* Remove unnecessary packages.
* Avoid embedding secrets.
* Use multi-stage builds.
* Verify image provenance.
* Sign and verify images where appropriate.
* Rebuild images when dependencies require security updates.

Example of a pinned base image:

```dockerfile
FROM node:22-alpine
```

For stronger reproducibility, use an immutable image digest:

```dockerfile
FROM node:22-alpine@sha256:REPLACE_WITH_VERIFIED_DIGEST
```

The digest must be obtained from a trusted registry and maintained through an update process.

# 🗁 Trusted Base Images

A base image establishes the starting point for an application image.

Choose base images according to:

* Publisher reputation.
* Security maintenance history.
* Supported lifecycle.
* Included packages.
* Image size.
* Available vulnerability information.
* Compatibility with application requirements.

Common image sources include:

* Official Docker images.
* Verified publisher images.
* Enterprise-maintained images.
* Minimal distribution images.
* Organization-controlled base images.

Avoid using unknown images simply because they are popular or convenient.

# 🗁 Minimal Container Images

Minimal images reduce the number of installed components and potential vulnerabilities.

For example, a production application may not require:

* Compilers.
* Package managers.
* Debugging tools.
* Documentation.
* Build dependencies.
* Development utilities.

Multi-stage builds can separate build dependencies from runtime dependencies.

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production

COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules

USER node

CMD ["node", "dist/server.js"]
```

This example assumes the application produces `dist/` and requires the copied dependencies at runtime. Production images should include only the files and dependencies actually required.

# 🗁 Non-Root Containers

Running application processes as root increases the potential impact of container compromise.

Use a dedicated non-root user whenever possible.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

Verify that the application can access required files, directories, and network ports using the selected user.

A non-root process inside a container is an important security control, but it does not eliminate all container escape or host-compromise risks.

# 🗁 Read-Only Root Filesystem

A read-only root filesystem prevents application processes from modifying the container's main filesystem.

This reduces the impact of attacks that attempt to:

* Modify application binaries.
* Install unauthorized tools.
* Change system configuration.
* Persist malicious files.

Docker example:

```bash
docker run \
  --read-only \
  --tmpfs /tmp \
  nginx:alpine
```

The `--tmpfs` option provides temporary writable storage for applications that require it.

For production applications, identify all required writable paths and mount dedicated writable volumes or temporary filesystems only where necessary.

# 🗁 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller permission units.

Docker drops many unnecessary capabilities by default, but additional capabilities may be granted depending on the workload and configuration.

Examples include:

* `CAP_NET_ADMIN`: Network administration.
* `CAP_SYS_ADMIN`: Broad system administration privileges.
* `CAP_NET_RAW`: Raw network socket access.
* `CAP_CHOWN`: Change file ownership.

A restrictive container configuration can remove all capabilities and add back only those explicitly required.

```bash
docker run \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  nginx:alpine
```

The example grants permission to bind to privileged network ports without granting the full set of capabilities.

Avoid granting broad capabilities such as `SYS_ADMIN` unless a documented requirement justifies them.

# 🗁 Privileged Containers

Privileged containers receive significantly expanded access to host devices and kernel capabilities.

Example:

```bash
docker run --privileged ubuntu:latest
```

Privileged mode weakens container isolation and can expose the host to serious risks if the container is compromised.

Avoid privileged containers in production application workloads.

When device access or a specific kernel operation is required, prefer narrowly scoped device mappings and individual capabilities.

# 🗁 Security Options

Docker supports security-related runtime options that help restrict container behavior.

Examples include:

**No New Privileges**

Prevents processes from gaining additional privileges through mechanisms such as setuid and setgid execution.

```bash
docker run \
  --security-opt=no-new-privileges:true \
  nginx:alpine
```

**Seccomp**

Secure Computing Mode restricts the system calls that a process can make.

Docker uses a default seccomp profile unless it is disabled or replaced.

**AppArmor**

AppArmor provides mandatory access-control profiles that restrict process access to system resources.

**SELinux**

SELinux applies mandatory access-control policies to processes and resources.

These controls provide additional defense beyond namespaces and cgroups.

# 🗁 Docker Security Configuration

A more restrictive Docker runtime configuration can combine multiple controls.

```bash
docker run -d \
  --name secure-app \
  --user 10001:10001 \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --memory=512m \
  --cpus=1 \
  --pids-limit=100 \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  my-app:1.0
```

This configuration:

* Runs the application using a non-root numeric user.
* Uses a read-only root filesystem.
* Drops Linux capabilities.
* Prevents privilege escalation through setuid and setgid.
* Limits memory and CPU consumption.
* Restricts the number of processes.
* Provides a temporary filesystem for `/tmp`.

The application must be tested against these restrictions because some workloads require writable directories, additional capabilities, or specific system calls.

# 🗁 Container Resource Limits

Resource limits prevent containers from consuming excessive host resources.

Without appropriate limits, a malfunctioning or malicious container can affect other workloads.

Docker examples:

```bash
docker run -d \
  --memory=512m \
  --cpus=1.5 \
  --pids-limit=100 \
  nginx:alpine
```

Important resource controls include:

| Resource | Docker Option | Purpose |
|---|---|---|
| Memory | `--memory` | Limits memory usage |
| CPU | `--cpus` | Limits CPU allocation |
| CPU shares | `--cpu-shares` | Controls relative CPU weight |
| Process count | `--pids-limit` | Restricts process creation |
| Block I/O | `--device-read-bps` | Limits device read bandwidth |
| Block I/O | `--device-write-bps` | Limits device write bandwidth |

Resource limits are both operational and security controls because they reduce resource exhaustion risks.

# 🗁 Container Network Security

Container networking should follow least-privilege principles.

Security practices include:

* Expose only required ports.
* Avoid unnecessary host networking.
* Use dedicated application networks.
* Restrict inter-container communication.
* Apply host firewall rules.
* Avoid exposing administrative interfaces publicly.
* Encrypt sensitive network communication.
* Monitor unexpected outbound traffic.

Example:

```bash
docker network create \
  --driver bridge \
  --internal \
  backend-network
```

An internal Docker network restricts external connectivity for containers attached to that network, subject to the network's configuration and host-level behavior.

Example application network:

```bash
docker network create app-network

docker run -d \
  --name database \
  --network app-network \
  postgres:17

docker run -d \
  --name application \
  --network app-network \
  -p 8080:8080 \
  my-app:1.0
```

Only the application publishes a host port. The database remains accessible through the Docker network rather than being directly published.

# 🗁 Port Exposure

Publishing container ports creates access paths from the host or external networks.

Example:

```bash
docker run -d \
  -p 8080:80 \
  nginx:alpine
```

This publishes container port `80` on host port `8080`, typically on all host interfaces.

To bind the published port only to localhost:

```bash
docker run -d \
  -p 127.0.0.1:8080:80 \
  nginx:alpine
```

Use localhost binding when access should be limited to processes on the same host, such as a local reverse proxy.

Avoid publishing database and administrative ports unless external access is explicitly required and protected.

# 🗁 Container Secrets

Secrets include sensitive information required by applications.

Examples:

* Database passwords.
* API keys.
* TLS private keys.
* Cloud credentials.
* Signing keys.
* Authentication tokens.

Security practices include:

* Never store secrets directly in Dockerfiles.
* Avoid committing credentials to repositories.
* Use dedicated secret-management systems.
* Restrict secret access to required services.
* Rotate exposed credentials.
* Avoid printing secrets in logs.
* Protect temporary secret files.
* Separate secrets across environments.

Docker Compose secrets can be used to expose sensitive values to services through files.

Example:

```yaml
services:
  application:
    image: my-app:1.0
    secrets:
      - database_password

secrets:
  database_password:
    file: ./secrets/database_password.txt
```

The application can read the secret from:

```text
/run/secrets/database_password
```

Local Compose file-backed secrets have different security characteristics from managed platform secrets. Protect the source file and its permissions, and use an appropriate secret-management backend for production requirements.

# 🗁 Container Storage Security

Container storage may contain sensitive application data, credentials, and user information.

Security practices include:

* Restrict volume access.
* Apply appropriate filesystem ownership.
* Encrypt sensitive storage where supported.
* Avoid sharing writable volumes unnecessarily.
* Back up important data securely.
* Separate application and database storage.
* Prevent untrusted containers from mounting sensitive host paths.
* Avoid exposing host filesystem directories without a clear requirement.

Example:

```bash
docker run -d \
  --name database \
  --mount type=volume,source=db-data,target=/var/lib/postgresql/data \
  postgres:17
```

Do not mount sensitive host directories such as `/`, `/etc`, or runtime socket directories into application containers without a carefully evaluated need.

# 🗁 Container Runtime Security

The container runtime creates and manages containers.

Common runtimes and components include:

* Docker Engine.
* containerd.
* CRI-O.
* OCI-compatible runtimes such as `runc`.

Runtime security practices include:

* Keep runtime components patched.
* Restrict access to runtime APIs.
* Avoid unnecessary privileged execution.
* Use supported security profiles.
* Monitor container creation and execution.
* Restrict access to host namespaces.
* Validate runtime configuration.
* Monitor unexpected process activity.

Access to the Docker daemon or container runtime socket should be treated as highly privileged access.

# 🗁 Docker Daemon Security

The Docker daemon manages images, containers, networks, and volumes.

A compromised daemon can expose the entire host environment.

Important practices:

* Restrict membership in the `docker` group.
* Protect `/var/run/docker.sock`.
* Avoid exposing the Docker API over unauthenticated TCP.
* Use TLS when remote daemon access is necessary.
* Restrict daemon administration to trusted operators.
* Monitor daemon activity.
* Review daemon configuration regularly.

Membership in the Docker group generally provides root-equivalent control over a conventional rootful Docker installation.

# 🗁 Container Vulnerability Scanning

Vulnerability scanning identifies known security issues in container images and their dependencies.

Common tools include:

* Trivy.
* Grype.
* Docker Scout.
* Clair.

Example using Trivy:

```bash
trivy image nginx:alpine
```

Scan for vulnerabilities with selected severity levels:

```bash
trivy image \
  --severity HIGH,CRITICAL \
  nginx:alpine
```

A CI pipeline can scan an image before publishing it:

```bash
docker build -t my-app:1.0 .

trivy image \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  my-app:1.0
```

When configured with `--exit-code 1`, Trivy returns a non-zero exit code when matching findings are detected.

Scanning results should be evaluated using:

* Severity.
* Exploitability.
* Whether the vulnerable component is actually used.
* Available fixes.
* Application exposure.
* Compensating controls.

A scanner finding does not automatically mean that an application is exploitable, but unresolved high-risk findings require investigation.

# 🗁 Container Image Signing and Verification

Image signing helps establish artifact authenticity and integrity.

A digital signature can provide evidence that an image was produced or approved by a trusted identity.

Common technologies include:

* Sigstore Cosign.
* Notary-based signing systems.
* OCI artifact signatures.

A simplified workflow:

```mermaid
flowchart TD
    B[Build Image] --> S[Sign Image]
    S --> R[Push to Registry]
    R --> P[Deployment Request]
    P --> V[Verify Signature]
    V --> D{Trusted?}
    D -->|Yes| A[Allow Deployment]
    D -->|No| X[Reject Deployment]
```

Image verification should be connected to trusted identities, signing policies, and deployment admission controls.

A signature alone does not prove that an image is free from vulnerabilities. It establishes a verifiable relationship between an artifact and its signer.

# 🗁 Container Runtime Monitoring

Runtime monitoring detects suspicious behavior after containers start.

Examples of suspicious activity include:

* Unexpected shell execution.
* Unusual network connections.
* Access to sensitive host files.
* Unexpected privilege changes.
* Suspicious process creation.
* Unexpected executable files.
* Attempts to access container runtime sockets.

Tools and technologies include:

* Falco.
* Tetragon.
* eBPF-based monitoring.
* Linux audit frameworks.
* Runtime security platforms.

Monitoring should establish a baseline of normal workload behavior so unusual events can be investigated effectively.

# 🗁 Container Security in Docker Compose

Docker Compose supports several security-related service configuration options.

Example:

```yaml
services:
  application:
    image: my-app:1.0
    user: "10001:10001"
    read_only: true

    cap_drop:
      - ALL

    security_opt:
      - no-new-privileges:true

    pids_limit: 100

    mem_limit: 512m

    cpus: 1.0

    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m

    ports:
      - "127.0.0.1:8080:8080"
```

This configuration applies several security controls:

* Non-root execution.
* Read-only root filesystem.
* Dropped Linux capabilities.
* No-new-privileges enforcement.
* Process limits.
* CPU and memory limits.
* Restricted temporary storage.
* Localhost-only port publishing.

Compose implementation support and resource-limit behavior can vary by version and deployment mode. Validate the configuration with the actual Compose implementation and test the application before production deployment.

# 🗁 Container Security in Kubernetes

Kubernetes introduces additional security controls for containerized workloads.

Important controls include:

* Pod Security Standards.
* Security contexts.
* RBAC.
* Network policies.
* Admission controllers.
* Service accounts.
* Secrets management.
* Image admission and verification.
* Runtime monitoring.

Example Pod security configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
spec:
  automountServiceAccountToken: false

  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: application
      image: my-app:1.0

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL

      resources:
        requests:
          memory: "128Mi"
          cpu: "100m"
        limits:
          memory: "512Mi"
          cpu: "500m"
```

This configuration establishes a restrictive security posture, assuming the image and application support non-root execution and a read-only filesystem.

For production, also configure appropriate image provenance checks, network policies, resource quotas, and access controls.

# 🗁 Container Security Testing Checklist

**Image Security**

* [ ] Base images come from trusted sources.
* [ ] Images use maintained software versions.
* [ ] Vulnerability scanning is automated.
* [ ] Secrets are excluded from image layers.
* [ ] Images are signed or verified where required.
* [ ] Unnecessary packages are removed.

**Runtime Security**

* [ ] Containers run as non-root users.
* [ ] Privileged mode is avoided.
* [ ] Linux capabilities are restricted.
* [ ] Root filesystems are read-only where practical.
* [ ] No-new-privileges is enabled.
* [ ] Resource limits are configured.
* [ ] Security profiles are applied.

**Network and Storage**

* [ ] Only required ports are published.
* [ ] Containers use appropriate network isolation.
* [ ] Sensitive volumes are protected.
* [ ] Host filesystem mounts are restricted.
* [ ] Secrets are delivered securely.

**Host and Runtime**

* [ ] Host operating systems are patched.
* [ ] Container runtimes are updated.
* [ ] Runtime sockets are protected.
* [ ] Administrative access is restricted.
* [ ] Runtime events are monitored.

**Orchestration**

* [ ] Workloads follow restrictive security standards.
* [ ] Service account permissions are limited.
* [ ] Network policies are configured.
* [ ] Image verification is enforced where required.
* [ ] Kubernetes security contexts are reviewed.

# 🗁 Key Takeaways

* Containers share the host operating system kernel.
* Namespaces and cgroups provide isolation and resource control.
* Host security is fundamental to container security.
* Trusted and minimal images reduce attack surface.
* Non-root execution reduces the impact of compromise.
* Read-only filesystems and Linux capabilities restrict runtime privileges.
* Privileged containers weaken isolation and should generally be avoided.
* Resource limits help prevent resource exhaustion.
* Container networks and storage require explicit access controls.
* Runtime sockets and daemon APIs are highly sensitive.
* Image scanning identifies known vulnerabilities.
* Image signing and verification help establish artifact authenticity.
* Runtime monitoring detects suspicious container behavior.
* Kubernetes adds workload, identity, network, and admission controls.
* Container security must be maintained throughout the entire lifecycle.
