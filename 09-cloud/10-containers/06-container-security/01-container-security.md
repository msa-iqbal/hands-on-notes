# Container Security

Container security is the practice of protecting containerized applications, container images, runtime environments, orchestration platforms, and their supporting infrastructure against security threats.

Containers provide application isolation and portability, but they introduce security considerations across the entire application lifecycle.

A secure container environment requires protection at multiple layers:

* Container images.
* Container build processes.
* Container registries.
* Container runtime.
* Host operating system.
* Container networking.
* Secrets and configuration.
* Kubernetes workloads.
* Access control and permissions.
* Monitoring and incident response.

Container security is not a single configuration or scanning tool. It is a continuous process that begins during development and continues through deployment and runtime operations.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* Container security fundamentals.
* Container isolation and its limitations.
* Container attack surfaces.
* Secure container configuration.
* Runtime security.
* Linux capabilities and namespaces.
* Seccomp and security profiles.
* Non-root container execution.
* Secrets management.
* Container networking security.
* Kubernetes security controls.
* Image and registry security.
* Container monitoring and incident response.
* Practical container security testing.

# 🗁 Container Security Architecture

Container security involves several interconnected layers.

```mermaid
flowchart TB
    DEV["Development Environment"] --> BUILD["Secure Image Build"]
    BUILD --> SCAN["Image Security Scanning"]
    SCAN --> REG["Trusted Container Registry"]
    REG --> DEPLOY["Secure Deployment"]

    DEPLOY --> RUNTIME["Container Runtime"]
    RUNTIME --> HOST["Host Operating System"]
    RUNTIME --> NETWORK["Container Networking"]
    RUNTIME --> ORCH["Container Orchestration"]

    ORCH --> MON["Security Monitoring"]
    HOST --> MON
    NETWORK --> MON
    RUNTIME --> MON
```

Each layer must be protected because a weakness in one component can affect the entire environment.

# 🗁 Container Security vs Virtual Machine Security

Containers and virtual machines provide different isolation models.

**Containers**

* Share the host operating system kernel.
* Use namespaces and control groups for isolation and resource management.
* Usually start quickly.
* Have a smaller operating-system footprint.
* Depend heavily on kernel and runtime security.

**Virtual Machines**

* Run a guest operating system.
* Use a hypervisor for isolation.
* Have a separate guest kernel.
* Usually require more resources.
* Provide a different isolation boundary from containers.

| Feature | Containers | Virtual Machines |
|---|---|---|
| Kernel | Shared host kernel | Separate guest kernel |
| Isolation | OS-level | Hardware virtualization |
| Startup | Usually faster | Usually slower |
| Resource usage | Generally lower | Generally higher |
| Security boundary | Container runtime and kernel isolation | Hypervisor and guest OS |
| Operating system | Shares host kernel | Guest OS per VM |

Containers are not automatically insecure, but sharing the host kernel means a kernel vulnerability or runtime escape can have consequences beyond an individual container.

# 🗁 Container Attack Surface

An attack surface is the collection of components and interfaces that an attacker may attempt to exploit.

Common container attack surfaces include:

| Attack Surface | Potential Risk |
|---|---|
| Container image | Vulnerable packages or malicious components |
| Dockerfile | Embedded secrets or insecure configuration |
| Registry | Unauthorized image access or modification |
| Container runtime | Runtime vulnerabilities or misconfiguration |
| Host kernel | Kernel exploitation |
| Container privileges | Excessive permissions |
| Network interfaces | Unauthorized communication |
| Kubernetes API | Unauthorized cluster operations |
| Secrets | Credential exposure |
| Build pipeline | Compromised dependencies or artifacts |
| Monitoring system | Undetected malicious activity |

A comprehensive security strategy must cover these areas rather than focusing exclusively on image scanning.

# 🗁 Container Isolation Mechanisms

Linux provides several mechanisms that help isolate containers.

# 🗁 Linux Namespaces

Namespaces isolate different system resources between processes.

Important namespace types include:

| Namespace | Purpose |
|---|---|
| PID | Isolates process identifiers |
| NET | Isolates network interfaces and routing |
| MNT | Isolates mount points |
| UTS | Isolates hostname and domain name |
| IPC | Isolates inter-process communication |
| USER | Isolates user and group identifiers |
| CGROUP | Isolates control group views |
| TIME | Isolates system time views where supported |

Namespaces help make processes inside a container operate within an isolated environment.

# 🗁 Control Groups

Control groups, commonly called cgroups, manage and limit resource consumption.

They can control:

* CPU usage.
* Memory consumption.
* Process counts.
* I/O resources.
* Other supported resource limits.

Resource limits help reduce denial-of-service risks caused by workloads consuming excessive host resources.

Example Docker resource limits:

```bash
docker run -d \
  --name web-app \
  --memory=512m \
  --cpus=1.0 \
  --pids-limit=100 \
  nginx:stable
```

These limits should be selected according to application requirements and monitored under realistic workloads.

# 🗁 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller permission units.

Instead of granting a process unrestricted root privileges, administrators can provide only the capabilities it needs.

Examples include:

| Capability | Purpose |
|---|---|
| CAP_NET_BIND_SERVICE | Bind to privileged network ports |
| CAP_NET_ADMIN | Perform network administration |
| CAP_SYS_ADMIN | Perform many system administration operations |
| CAP_CHOWN | Change file ownership |
| CAP_SETUID | Change process user identity |
| CAP_SETGID | Change process group identity |
| CAP_DAC_OVERRIDE | Bypass certain file permission checks |

Excessive capabilities increase the impact of a compromised container.

A secure container should drop unnecessary capabilities.

Example:

```bash
docker run -d \
  --name secure-web \
  --cap-drop=ALL \
  --cap-add=NET_BIND_SERVICE \
  nginx:stable
```

Only add capabilities that the application genuinely requires.

# 🗁 Seccomp

Seccomp is a Linux kernel security facility that restricts the system calls a process can make.

A seccomp profile can reduce the number of kernel interfaces available to a container.

Docker supports seccomp profiles.

Inspect Docker security options:

```bash
docker info
```

Run a container with a custom profile:

```bash
docker run \
  --security-opt seccomp=./seccomp-profile.json \
  nginx:stable
```

A custom profile must be tested carefully because blocking required system calls can prevent applications from functioning.

# 🗁 AppArmor and SELinux

AppArmor and SELinux are Linux security mechanisms that enforce mandatory access control.

They can restrict what processes are allowed to access, even when ordinary file permissions would permit access.

**AppArmor**

Uses security profiles to define allowed and denied operations.

**SELinux**

Uses labels and security policies to enforce access control.

These controls can provide additional protection against unauthorized file access, process behavior, and other operations.

Availability and enforcement behavior depend on the host operating system and container runtime configuration.

# 🗁 Run Containers as Non-Root

Running an application as root inside a container increases the potential impact of application compromise.

Prefer a dedicated non-root user whenever possible.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

EXPOSE 3000

CMD ["node", "server.js"]
```

The exact user and filesystem permissions depend on the selected base image and application.

Verify the runtime identity:

```bash
docker run --rm node:22-alpine id
```

For an application image:

```bash
docker exec CONTAINER_NAME id
```

# 🗁 Read-Only Root Filesystem

A read-only root filesystem prevents the application from modifying its container root filesystem.

This reduces the risk of unauthorized changes to application files and installed binaries.

Example:

```bash
docker run -d \
  --name read-only-web \
  --read-only \
  --tmpfs /tmp \
  nginx:stable
```

Some applications require writable directories for temporary files, caches, or runtime data.

Provide narrowly scoped writable mounts where necessary instead of making the entire filesystem writable.

# 🗁 Privileged Containers

Privileged containers receive extensive access to host resources and capabilities.

Example of an unsafe configuration:

```bash
docker run --privileged nginx:stable
```

Privileged mode significantly weakens container isolation.

Avoid it unless a specific infrastructure requirement justifies the access and appropriate compensating controls are implemented.

Prefer narrowly scoped device access and capabilities.

# 🗁 Docker Security Best Practices

Use the following practices when running Docker containers:

* Run applications as non-root users.
* Avoid privileged containers.
* Drop unnecessary Linux capabilities.
* Use resource limits.
* Apply seccomp and mandatory access control profiles where supported.
* Use read-only root filesystems where practical.
* Avoid mounting sensitive host directories.
* Protect the Docker daemon.
* Keep the host kernel and runtime updated.
* Use trusted and maintained images.
* Do not expose the Docker daemon to untrusted networks.
* Avoid storing secrets in image layers.
* Monitor container activity.

# 🗁 Protect the Docker Socket

The Docker socket commonly provides access to the Docker daemon.

On Linux, it is often located at:

```text
/var/run/docker.sock
```

Mounting this socket into a container can give that container extensive control over the host's Docker environment.

For example:

```bash
docker run \
  -v /var/run/docker.sock:/var/run/docker.sock \
  some-image
```

This configuration should be treated as highly privileged.

Avoid exposing the Docker socket to ordinary application containers. Use restricted APIs or dedicated management mechanisms when container orchestration requires access to runtime operations.

# 🗁 Container Networking Security

Container networking controls communication between:

* Containers.
* Host systems.
* Internal services.
* External networks.
* Databases.
* Kubernetes workloads.

Security measures include:

* Isolating application networks.
* Restricting unnecessary inbound ports.
* Controlling outbound traffic.
* Applying firewall policies.
* Using encrypted communication.
* Separating development and production networks.
* Restricting administrative endpoints.
* Monitoring network traffic.

Example Docker network:

```bash
docker network create \
  --driver bridge \
  application-network
```

Run a container on the isolated network:

```bash
docker run -d \
  --name application \
  --network application-network \
  nginx:stable
```

Containers attached to the same user-defined bridge network can communicate through that network.

Network isolation alone does not replace application authentication, authorization, or encryption.

# 🗁 Kubernetes Container Security

Kubernetes provides several mechanisms for protecting containerized workloads.

Important security components include:

* Kubernetes RBAC.
* Pod Security Standards.
* Security contexts.
* Network policies.
* Secrets management.
* Admission controls.
* Service accounts.
* Workload identity integrations.
* Audit logging.
* Runtime monitoring.

# 🗁 Kubernetes Security Context

A Kubernetes security context defines security-related settings for a Pod or container.

Example:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-web
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:stable
      ports:
        - containerPort: 8080
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

This configuration demonstrates several security controls:

* Non-root execution.
* Runtime-default seccomp profile.
* Disabled privilege escalation.
* Read-only root filesystem.
* Dropped Linux capabilities.

The selected image must support the configured user and filesystem behavior.

Validate and deploy:

```bash
kubectl apply -f secure-web.yaml
kubectl get pod secure-web
kubectl describe pod secure-web
```

# 🗁 Pod Security Standards

Kubernetes Pod Security Standards define security profiles for workloads.

The three main profiles are:

**Privileged**

Allows broad permissions and is intended for workloads requiring extensive access.

**Baseline**

Prevents known privilege escalations while allowing common workload configurations.

**Restricted**

Applies stronger security requirements, including restrictions on privilege escalation, capabilities, and user execution.

For ordinary application workloads, Restricted is a useful security target when application compatibility permits.

# 🗁 Pod Security Admission

Pod Security Admission enforces Pod Security Standards at the namespace level.

Example:

```bash
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted
```

Additional labels can configure audit and warning behavior:

```bash
kubectl label namespace production \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted \
  --overwrite
```

Workloads that violate the enforced profile may be rejected.

Test security policies in non-production environments before enforcing them across production namespaces.

# 🗁 Kubernetes Network Policies

NetworkPolicies control network communication involving selected Pods.

They can restrict ingress and egress traffic when the cluster networking implementation supports NetworkPolicy enforcement.

Example policy allowing ingress only from Pods labeled `role=frontend`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
  namespace: production
spec:
  podSelector:
    matchLabels:
      role: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: frontend
      ports:
        - protocol: TCP
          port: 8080
```

Apply:

```bash
kubectl apply -f network-policy.yaml
```

Inspect:

```bash
kubectl get networkpolicies -n production
```

NetworkPolicies are additive. Multiple policies selecting the same Pod can collectively allow traffic.

# 🗁 Kubernetes Secrets Security

Kubernetes Secrets store sensitive configuration data such as passwords, tokens, and certificates.

However, a Secret is not automatically protected simply because it uses a dedicated Kubernetes resource.

Security practices include:

* Enable encryption at rest for the cluster's Secret storage.
* Apply restrictive RBAC permissions.
* Avoid committing Secret manifests containing real credentials.
* Use external secret management integrations where appropriate.
* Rotate credentials.
* Prevent unnecessary environment-variable exposure.
* Restrict access to API responses and logs.

Example Secret creation:

```bash
kubectl create secret generic database-credentials \
  --from-literal=username=appuser \
  --from-literal=password=REPLACE_WITH_SECRET
```

Avoid placing actual production credentials directly in shell history or source-controlled manifests.

# 🗁 Container Secrets Management

Applications frequently require credentials to access databases, APIs, message brokers, and cloud services.

Never embed sensitive credentials in:

* Dockerfiles.
* Container image layers.
* Source code.
* Public repositories.
* Build arguments used as a secret-storage mechanism.
* Plaintext configuration files included in images.

Prefer managed secret services and workload identity mechanisms.

Examples include:

* AWS Secrets Manager.
* Azure Key Vault.
* Google Secret Manager.
* HashiCorp Vault.

Use short-lived credentials where supported and grant applications only the permissions they need.

# 🗁 Container Runtime Security

Runtime security protects containers while they are executing.

Important runtime security activities include:

* Detecting unexpected processes.
* Monitoring file modifications.
* Detecting suspicious system calls.
* Identifying unexpected network connections.
* Monitoring privilege changes.
* Detecting unauthorized container creation.
* Identifying abnormal resource consumption.
* Monitoring host and container events.

Runtime security tools may use kernel instrumentation, audit events, runtime policies, or agent-based monitoring.

Examples of technologies include:

* Falco.
* Tetragon.
* eBPF-based security monitoring.
* Runtime security capabilities provided by cloud platforms.

These tools provide detection and visibility; they do not replace secure configuration and access control.

# 🗁 Container Security Monitoring

Monitoring helps identify security incidents and misconfigurations.

Monitor:

| Area | Security Signals |
|---|---|
| Containers | Unexpected processes and privilege changes |
| Host | Kernel events and suspicious activity |
| Network | Unexpected outbound connections |
| Kubernetes | Unauthorized API operations |
| Registry | Unexpected image uploads or downloads |
| Images | Newly discovered vulnerabilities |
| IAM | Unusual access and permission changes |
| Secrets | Unauthorized access attempts |

Centralize relevant logs and define alerts for suspicious activity.

# 🗁 Container Supply Chain Security

Container supply chain security protects the software and artifacts used to build and deploy container images.

Important controls include:

* Trusted source repositories.
* Dependency pinning.
* Reproducible build practices.
* Protected CI/CD pipelines.
* Image vulnerability scanning.
* Software Bill of Materials.
* Image signing.
* Provenance verification.
* Controlled registry access.
* Deployment admission policies.

A secure deployment pipeline should verify that the image being deployed is the expected artifact from an authorized build process.

# 🗁 Container Security Incident Response

A container security incident may involve:

* Compromised container images.
* Unauthorized workloads.
* Credential theft.
* Container escape attempts.
* Malicious processes.
* Unexpected network communication.
* Kubernetes privilege escalation.
* Compromised build pipelines.

A response process should include:

```mermaid
flowchart TD
    DETECT["Detect Suspicious Activity"] --> TRIAGE["Triage and Assess Impact"]
    TRIAGE --> CONTAIN["Contain Affected Workloads"]
    CONTAIN --> INVESTIGATE["Collect Logs and Evidence"]
    INVESTIGATE --> ERADICATE["Remove Malicious Components"]
    ERADICATE --> RECOVER["Restore Trusted Workloads"]
    RECOVER --> REVIEW["Review and Improve Controls"]
```

Useful response actions include:

1. Identify affected containers, Pods, nodes, and identities.
2. Restrict suspicious network communication.
3. Revoke compromised credentials.
4. Preserve relevant logs and forensic evidence.
5. Determine the affected image and deployment source.
6. Rebuild from trusted source code and dependencies.
7. Replace compromised workloads.
8. Verify system integrity.
9. Review the root cause.
10. Improve preventive and detective controls.

Avoid destroying potentially useful forensic evidence before collecting the required information.

# 🗁 Container Security Checklist

Use this checklist when reviewing a container environment.

**Image Security**

* [ ] Use trusted and maintained base images.
* [ ] Scan images for known vulnerabilities.
* [ ] Remove unnecessary packages.
* [ ] Pin important dependencies.
* [ ] Verify image provenance where available.
* [ ] Avoid embedding secrets in images.

**Runtime Security**

* [ ] Run containers as non-root.
* [ ] Drop unnecessary capabilities.
* [ ] Avoid privileged mode.
* [ ] Disable privilege escalation where possible.
* [ ] Apply resource limits.
* [ ] Use read-only filesystems where practical.
* [ ] Apply seccomp and mandatory access controls where supported.

**Network Security**

* [ ] Isolate application networks.
* [ ] Restrict inbound traffic.
* [ ] Restrict unnecessary outbound traffic.
* [ ] Encrypt sensitive communication.
* [ ] Protect administrative interfaces.
* [ ] Monitor unexpected connections.

**Kubernetes Security**

* [ ] Apply least-privilege RBAC.
* [ ] Use appropriate Pod Security Standards.
* [ ] Configure security contexts.
* [ ] Apply NetworkPolicies.
* [ ] Protect Kubernetes Secrets.
* [ ] Use dedicated service accounts.
* [ ] Enable appropriate audit logging.

**Operations**

* [ ] Keep hosts and runtimes updated.
* [ ] Monitor container activity.
* [ ] Maintain incident response procedures.
* [ ] Rotate credentials.
* [ ] Review access permissions.
* [ ] Test backup and recovery procedures.

# 🗁 Practical Lab: Secure a Docker Container

**Objective**

Run an application container using non-root execution, resource limits, restricted capabilities, and a read-only filesystem.

**Step 1: Create a restricted container**

```bash
docker run -d \
  --name secure-nginx \
  --memory=256m \
  --cpus=0.5 \
  --pids-limit=100 \
  --cap-drop=ALL \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  -p 8080:8080 \
  nginxinc/nginx-unprivileged:stable
```

**Step 2: Inspect the container**

```bash
docker inspect secure-nginx
```

**Step 3: Verify the running identity**

```bash
docker exec secure-nginx id
```

**Step 4: Inspect container processes**

```bash
docker top secure-nginx
```

**Step 5: Inspect resource usage**

```bash
docker stats secure-nginx
```

**Step 6: Test application access**

```bash
curl http://localhost:8080
```

**Step 7: Review container configuration**

```bash
docker inspect secure-nginx \
  --format='User: {{.Config.User}}'
```

Inspect the configured security options and resource limits:

```bash
docker inspect secure-nginx \
  --format='SecurityOpt: {{.HostConfig.SecurityOpt}}'
```

**Step 8: Clean up**

```bash
docker stop secure-nginx
docker rm secure-nginx
```

The lab uses an unprivileged NGINX image and a read-only root filesystem. If the selected image version changes its runtime requirements, adjust temporary writable paths accordingly.

# 🗁 Practical Lab: Apply Kubernetes Security Context

**Objective**

Deploy a Kubernetes Pod with non-root execution, dropped capabilities, disabled privilege escalation, and a read-only root filesystem.

Create `secure-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-application
  namespace: default
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable
      ports:
        - containerPort: 8080
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

Deploy:

```bash
kubectl apply -f secure-pod.yaml
```

Inspect:

```bash
kubectl get pod secure-application
kubectl describe pod secure-application
```

Check the security context:

```bash
kubectl get pod secure-application \
  -o jsonpath='{.spec.securityContext}'
```

Clean up:

```bash
kubectl delete pod secure-application
```

# 🗁 Common Container Security Mistakes

| Mistake | Security Impact | Better Practice |
|---|---|---|
| Running as root | Increases impact of compromise | Use non-root users |
| Privileged mode | Weakens isolation | Avoid privileged containers |
| Exposing Docker socket | Can expose host control | Restrict runtime administration |
| Hardcoded credentials | Credentials may leak | Use secret management |
| Untrusted images | Introduces malicious components | Use trusted image sources |
| No resource limits | Enables resource exhaustion | Configure limits |
| Excessive capabilities | Expands process privileges | Drop unnecessary capabilities |
| No network isolation | Increases lateral movement | Apply network segmentation |
| No runtime monitoring | Delays threat detection | Monitor workloads and hosts |
| Unrestricted Kubernetes RBAC | Enables unauthorized operations | Apply least privilege |

# 🗁 Summary

Container security protects container images, build pipelines, registries, runtime environments, hosts, networks, and orchestration platforms.

Important security controls include:

* Trusted and scanned container images.
* Non-root execution.
* Linux capabilities management.
* Seccomp and mandatory access controls.
* Read-only root filesystems.
* Resource limits.
* Restricted networking.
* Kubernetes security contexts and RBAC.
* Secure secrets management.
* Runtime monitoring.
* Incident response procedures.

Container security must be integrated throughout the software delivery lifecycle. Combining preventive controls, continuous monitoring, and effective incident response helps reduce the risk of container compromise.
