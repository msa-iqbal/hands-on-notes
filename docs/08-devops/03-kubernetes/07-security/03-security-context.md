# Kubernetes Security Context

A Kubernetes Security Context defines security-related settings for a Pod or an individual container.

It controls how processes run inside containers, including their user identity, group permissions, Linux capabilities, privilege escalation behavior, filesystem access, and security restrictions.

Security Contexts help enforce container isolation and reduce the impact of compromised applications.

# 🗁 What Is a Security Context?

A Security Context is a collection of security settings applied to a Pod or container.

It allows administrators to control:

* User ID (UID).
* Group ID (GID).
* Filesystem group ownership.
* Privileged container execution.
* Linux capabilities.
* Privilege escalation.
* Root filesystem write access.
* Seccomp profiles.
* SELinux options.
* Windows security options.

For example, a container can run as a non-root user instead of the default root user.

This reduces the privileges available to an application if it becomes compromised.

# 🗁 Pod-Level and Container-Level Security Contexts

Kubernetes supports two levels of Security Context configuration.

| Level | Field | Scope |
|---|---|---|
| Pod-level | `spec.securityContext` | Applies to supported settings for all containers in the Pod |
| Container-level | `spec.containers[].securityContext` | Applies to an individual container |

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: security-example

spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000

  containers:
    - name: application
      image: nginx:alpine

      securityContext:
        allowPrivilegeEscalation: false
```

Pod-level settings provide common defaults.

Container-level settings allow individual containers to have more specific security configurations.

For settings supported at both levels, the container-level setting generally takes precedence.

# 🗁 Security Context Architecture

```mermaid
flowchart TD
    A["Kubernetes Pod"] --> B["Pod Security Context"]
    B --> C["Container A"]
    B --> D["Container B"]
    C --> E["Container Security Context"]
    D --> F["Container Security Context"]
    E --> G["Linux Process Security"]
    F --> H["Linux Process Security"]
```

The Pod security context establishes shared security-related settings.

Container security contexts configure individual containers.

# 🗁 Running Containers as Non-Root Users

By default, container processes may run as root depending on the image configuration.

Running applications as non-root reduces unnecessary privileges.

Use `runAsUser` to specify the Linux user ID.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: non-root-pod

spec:
  securityContext:
    runAsUser: 1000

  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine
```

The container process runs with UID `1000`, provided the image and runtime support the requested configuration.

Verify the process identity:

```bash
kubectl exec non-root-pod -- id
```

Example output:

```text
uid=1000 gid=0(root) groups=0(root)
```

The exact output depends on the image and its configured user and group.

The important point is that UID `1000` is not root, even if the process belongs to a group named `root`.

# 🗁 runAsUser

The `runAsUser` field specifies the numeric Linux user ID used to run container processes.

Example:

```yaml
securityContext:
  runAsUser: 1001
```

A user ID of `0` represents root.

Non-zero IDs are commonly used for application processes.

# 🗁 runAsGroup

The `runAsGroup` field specifies the primary group ID for container processes.

Example:

```yaml
securityContext:
  runAsUser: 1001
  runAsGroup: 3001
```

The process runs with:

* UID `1001`.
* Primary GID `3001`.

This helps control access to files and directories based on Linux ownership and permissions.

# 🗁 runAsNonRoot

The `runAsNonRoot` field requires Kubernetes to verify that the container does not run as UID `0`.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: non-root-enforced

spec:
  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine

      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
```

If Kubernetes determines that the container would run as root, container startup is rejected.

Using an explicit non-zero `runAsUser` makes the intended identity clear.

# 🗁 fsGroup

The `fsGroup` field specifies an additional group ID associated with Pod processes and supported volume ownership behavior.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: filesystem-group-example

spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000

  containers:
    - name: application
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]

      volumeMounts:
        - name: shared-data
          mountPath: /data

  volumes:
    - name: shared-data
      emptyDir: {}
```

The `fsGroup` setting can influence supported volume ownership and access permissions.

Exact behavior depends on the volume type and storage driver.

Some CSI drivers handle filesystem group ownership themselves through CSI support.

# 🗁 supplementalGroups

The `supplementalGroups` field adds supplementary Linux group IDs to container processes.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: supplemental-groups-example

spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    supplementalGroups:
      - 4000
      - 5000

  containers:
    - name: application
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
```

The process receives the configured supplementary groups.

Inspect the identity:

```bash
kubectl exec supplemental-groups-example -- id
```

This is useful when an application needs access to files owned by multiple Linux groups.

# 🗁 allowPrivilegeEscalation

The `allowPrivilegeEscalation` field controls whether a process can gain additional privileges through mechanisms such as setuid executables.

Example:

```yaml
securityContext:
  allowPrivilegeEscalation: false
```

This sets the Linux `no_new_privs` behavior for the container process.

It is a useful hardening setting for applications that do not require privilege escalation.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: restricted-privileges

spec:
  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine

      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        allowPrivilegeEscalation: false
```

This setting does not replace the need for appropriate Linux capabilities and filesystem permissions.

# 🗁 privileged Containers

The `privileged` field controls whether a container runs in privileged mode.

Example:

```yaml
securityContext:
  privileged: true
```

Privileged containers receive substantially expanded access to host resources and Linux capabilities.

They can undermine the isolation normally provided by containers.

A normal application container should generally use:

```yaml
securityContext:
  privileged: false
```

Privileged mode may be required for specialized infrastructure workloads, but it should be restricted and carefully reviewed.

# 🗁 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller units.

Instead of granting broad privileged access, Kubernetes can add or remove individual capabilities.

Examples include:

| Capability | Purpose |
|---|---|
| `NET_ADMIN` | Configure network interfaces and related networking settings |
| `NET_RAW` | Use raw and packet sockets |
| `SYS_ADMIN` | Perform many administrative operations |
| `CHOWN` | Change file ownership |
| `DAC_OVERRIDE` | Bypass certain discretionary access checks |
| `SETUID` | Change process user IDs |
| `SETGID` | Change process group IDs |
| `NET_BIND_SERVICE` | Bind to privileged network ports |

A container can drop unnecessary capabilities.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: capability-example

spec:
  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine

      securityContext:
        capabilities:
          drop:
            - ALL
```

Dropping all capabilities is a strong starting point for applications that do not require them.

If an application needs a particular capability, add only that capability.

```yaml
securityContext:
  capabilities:
    drop:
      - ALL

    add:
      - NET_BIND_SERVICE
```

# 🗁 Dropping Linux Capabilities

The `drop` field removes capabilities from the container's permitted capability set.

Example:

```yaml
securityContext:
  capabilities:
    drop:
      - ALL
```

This reduces the privileges available to container processes.

Applications that require additional capabilities should receive only the specific capabilities needed.

Avoid adding broad capabilities such as `SYS_ADMIN` without a well-defined requirement.

# 🗁 readOnlyRootFilesystem

The `readOnlyRootFilesystem` field makes the container's root filesystem read-only.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: read-only-filesystem

spec:
  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine

      securityContext:
        readOnlyRootFilesystem: true

      volumeMounts:
        - name: temporary-data
          mountPath: /tmp

  volumes:
    - name: temporary-data
      emptyDir: {}
```

The container cannot modify its root filesystem.

Writable directories must be provided through mounted volumes.

Common writable locations include:

* `/tmp`
* Application cache directories.
* Temporary upload directories.
* Runtime data directories.

The exact paths depend on the application and image.

# 🗁 Seccomp Profiles

Seccomp stands for Secure Computing Mode.

It is a Linux kernel security mechanism that restricts which system calls a process can execute.

Kubernetes supports Seccomp configuration through Security Contexts.

Common profile types include:

| Profile | Meaning |
|---|---|
| `RuntimeDefault` | Uses the container runtime's default Seccomp profile |
| `Localhost` | Uses a profile installed on the node |
| `Unconfined` | Disables Seccomp restrictions for the container |

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: seccomp-example

spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine
```

`RuntimeDefault` is a useful baseline for many workloads.

A custom local profile can be configured:

```yaml
securityContext:
  seccompProfile:
    type: Localhost
    localhostProfile: profiles/application.json
```

The referenced profile must exist at the appropriate location on the node.

# 🗁 SELinux Options

SELinux stands for Security-Enhanced Linux.

It provides mandatory access control through security labels and policies.

Kubernetes supports SELinux-related settings through `seLinuxOptions`.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: selinux-example

spec:
  securityContext:
    seLinuxOptions:
      level: "s0:c123,c456"

  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine
```

Depending on the node operating system and container runtime, SELinux can restrict which files and resources a container may access.

The exact supported options and behavior depend on the cluster environment.

# 🗁 AppArmor Profiles

AppArmor is a Linux security module that restricts program behavior using application-specific security profiles.

Kubernetes supports AppArmor configuration through container annotations on applicable Kubernetes versions and configurations.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: apparmor-example
  annotations:
    container.apparmor.security.beta.kubernetes.io/application: runtime/default

spec:
  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine
```

The annotation associates the named container with the runtime's default AppArmor profile.

AppArmor must be supported and enabled on the relevant nodes.

# 🗁 Windows Security Contexts

Kubernetes supports Windows-specific container security settings.

For Windows workloads, `windowsOptions` can configure settings such as:

* Windows user identity.
* Host process container behavior.
* GMSA credential specifications.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: windows-security-example

spec:
  securityContext:
    windowsOptions:
      runAsUserName: "ContainerUser"

  containers:
    - name: application
      image: mcr.microsoft.com/windows/servercore:ltsc2022
```

Windows security configuration differs from Linux UID, GID, and capability mechanisms.

The cluster must support the relevant Windows node and container features.

# 🗁 Pod-Level Security Context Example

The following example combines several Pod-level security settings.

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secure-pod

spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000

    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true

        capabilities:
          drop:
            - ALL

      volumeMounts:
        - name: temporary-data
          mountPath: /tmp

  volumes:
    - name: temporary-data
      emptyDir: {}
```

This configuration provides:

* Non-root process execution.
* Explicit user and group IDs.
* Filesystem group configuration.
* Runtime-default Seccomp restrictions.
* Disabled privilege escalation.
* Read-only container root filesystem.
* Dropped Linux capabilities.
* A dedicated writable temporary directory.

The image must support the configured user and filesystem requirements.

# 🗁 Security Context Precedence

Pod-level and container-level Security Contexts serve different purposes.

For example:

```yaml
spec:
  securityContext:
    runAsUser: 1000

  containers:
    - name: application
      image: nginxinc/nginx-unprivileged:stable-alpine

      securityContext:
        runAsUser: 2000
```

The container-level `runAsUser` overrides the Pod-level value for that container.

A useful distinction:

* Pod-level settings establish defaults or shared settings.
* Container-level settings configure individual containers.
* Not every Security Context field is supported at both levels.
* Container-level settings should be reviewed carefully to avoid weakening Pod-level security expectations.

# 🗁 Security Context and Pod Security Standards

Kubernetes Pod Security Standards define security requirements for workloads.

They provide three main profiles:

| Profile | Description |
|---|---|
| Privileged | Unrestricted policy |
| Baseline | Prevents known privilege escalations |
| Restricted | Applies stronger security restrictions |

The Restricted profile generally expects controls such as:

* Running as non-root.
* Disallowing privilege escalation.
* Dropping unnecessary capabilities.
* Using an approved Seccomp profile.
* Restricting privileged containers.
* Enforcing appropriate volume and host namespace restrictions.

Security Context settings help satisfy these requirements.

# 🗁 Security Context and Pod Security Admission

Pod Security Admission enforces Pod Security Standards at the namespace level.

Example:

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: production

  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

The three modes have different purposes:

| Mode | Purpose |
|---|---|
| `enforce` | Rejects non-compliant Pod creation or updates |
| `audit` | Records policy violations in audit events |
| `warn` | Returns warnings to the requesting user |

The policy version can also be pinned using labels such as:

```yaml
pod-security.kubernetes.io/enforce-version: latest
```

For stable production policy behavior, consider pinning an explicit Kubernetes minor version rather than relying indefinitely on `latest`.

# 🗁 Validating Security Context Settings

Inspect the Pod:

```bash
kubectl get pod secure-pod -o yaml
```

Inspect container configuration:

```bash
kubectl describe pod secure-pod
```

Check the running process identity:

```bash
kubectl exec secure-pod -- id
```

Check root filesystem permissions:

```bash
kubectl exec secure-pod -- \
  sh -c 'touch /application-test'
```

If the root filesystem is read-only, this operation should fail unless the target path is mounted as writable.

Inspect the effective process capabilities from inside a compatible container:

```bash
kubectl exec secure-pod -- \
  sh -c 'grep CapEff /proc/self/status'
```

The effective capabilities are represented as a hexadecimal bitmask.

# 🗁 Security Context Troubleshooting

**1. Container fails to start**

Check the Pod events:

```bash
kubectl describe pod secure-pod
```

Possible causes include an image configured to run as root while `runAsNonRoot` is enabled.

**2. Permission denied when writing files**

Check:

* `runAsUser`.
* `runAsGroup`.
* `fsGroup`.
* Directory ownership.
* Filesystem permissions.
* Mounted volume permissions.
* `readOnlyRootFilesystem`.

**3. Application cannot bind to a privileged port**

A non-root process generally cannot bind to privileged ports without an appropriate capability or another supported configuration.

Consider using an unprivileged application port instead of granting additional capabilities.

**4. Application fails after dropping capabilities**

Determine which Linux capability the application actually requires.

Add only that capability if necessary.

**5. Seccomp blocks system calls**

Inspect runtime and node security logs.

Determine whether the application requires a system call blocked by the active profile.

**6. SELinux denies file access**

Inspect SELinux policy and audit information on the relevant node.

**7. Pod rejected by Pod Security Admission**

Inspect the namespace policy and the warning or rejection message.

Adjust the Pod configuration to satisfy the enforced security profile.

# 🗁 Common Security Context Mistakes

| Mistake | Consequence |
|---|---|
| Running every container as root | Unnecessary process privileges |
| Setting `runAsNonRoot` without a compatible image | Container startup failure |
| Using `privileged: true` unnecessarily | Reduced container isolation |
| Keeping all Linux capabilities | Larger attack surface |
| Ignoring filesystem permissions | Application access failures |
| Enabling read-only root filesystem without writable mounts | Application startup or runtime failures |
| Applying incompatible Seccomp profiles | Application system-call failures |
| Misconfiguring `fsGroup` | Unexpected volume permission behavior |
| Assuming Pod-level settings override everything | Container-level overrides may change effective settings |
| Ignoring Windows-specific requirements | Incorrect security configuration for Windows workloads |

# 🗁 Security Context Best Practices

* Run application containers as non-root users.
* Set `runAsNonRoot: true` where compatible.
* Use explicit UID and GID values.
* Disable privilege escalation.
* Avoid privileged containers.
* Drop all unnecessary Linux capabilities.
* Add capabilities only when explicitly required.
* Use `readOnlyRootFilesystem: true` when supported by the application.
* Provide dedicated writable volumes for temporary and application data.
* Use `RuntimeDefault` Seccomp profiles as a baseline.
* Configure SELinux or AppArmor where supported.
* Apply Pod Security Standards to namespaces.
* Validate workloads against the Restricted profile where practical.
* Test security restrictions before production deployment.
* Keep container images compatible with the selected user and filesystem settings.
* Review exceptions regularly.

# 🗁 Key Takeaways

* Security Contexts control security-related settings for Pods and containers.
* Pod-level settings provide shared configuration.
* Container-level settings configure individual containers.
* `runAsUser` and `runAsGroup` define process identity.
* `runAsNonRoot` prevents containers from running as root.
* `fsGroup` influences supported volume ownership and access behavior.
* `allowPrivilegeEscalation: false` prevents processes from gaining additional privileges through supported escalation mechanisms.
* Linux capabilities provide granular privilege control.
* `readOnlyRootFilesystem` restricts filesystem modifications.
* Seccomp, SELinux, and AppArmor provide additional security controls.
* Pod Security Standards and Pod Security Admission help enforce workload security policies.
* A carefully configured Security Context reduces the attack surface of Kubernetes workloads.
