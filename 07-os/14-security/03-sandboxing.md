# Sandboxing

Sandboxing is a security technique that executes applications, processes, or programs inside restricted environments.

A sandbox limits what an application can access or modify, reducing the potential damage caused by software vulnerabilities, malicious code, or programming errors.

Operating systems use sandboxing to isolate applications from sensitive resources such as files, devices, networks, processes, and system configuration.

# 🗁 Sandboxing Fundamentals

### 🖆 What Is a Sandbox?

A sandbox is an isolated execution environment that applies restrictions to a program.

Instead of allowing unrestricted access to the operating system, the sandbox provides only the resources and permissions required by the application.

Examples include:

* Running an untrusted application with restricted permissions.
* Executing browser processes in isolated environments.
* Running applications inside containers.
* Testing potentially unsafe programs.
* Restricting access to sensitive directories.
* Limiting system calls.

### 🖆 Why Sandboxing Is Important

Sandboxing helps reduce the impact of security incidents.

Its objectives include:

* Restricting unauthorized file access.
* Limiting network communication.
* Preventing unauthorized system modifications.
* Containing application vulnerabilities.
* Reducing privilege escalation opportunities.
* Protecting other processes.
* Limiting resource consumption.

### 🖆 Sandboxing Architecture

```mermaid
flowchart TD
    A["Operating System"] --> B["Sandbox Manager"]
    B --> C["Security Policy"]
    B --> D["Restricted Environment"]
    D --> E["Application Process"]
    E --> F["Allowed Resources"]
    E -. "Restricted Access" .-> G["Protected System Resources"]
```

The sandbox manager establishes restrictions before or during application execution.

# 🗁 Sandboxing Mechanisms

### 🖆 Process Restrictions

A sandbox can restrict process behavior through operating system security mechanisms.

Examples include:

* Restricting process privileges.
* Limiting system calls.
* Preventing process tracing.
* Restricting access to other processes.
* Limiting process creation.

### 🖆 Filesystem Restrictions

A sandbox can limit which files and directories an application can access.

For example, an application may receive read-only access to its installation directory and write access to a dedicated application data directory.

Filesystem restrictions help prevent unauthorized modification of system files.

### 🖆 Network Restrictions

Network restrictions control communication from a sandboxed application.

Possible restrictions include:

* Blocking all network access.
* Allowing only selected destinations.
* Restricting listening ports.
* Limiting access to local network resources.
* Preventing unauthorized network services.

### 🖆 System Call Restrictions

System calls allow applications to request services from the kernel.

A sandbox can restrict which system calls a process may execute.

Linux provides mechanisms such as seccomp for filtering system calls.

### 🖆 Resource Restrictions

Sandboxes can limit resource consumption.

Examples include:

* CPU usage.
* Memory consumption.
* Number of processes.
* File descriptor limits.
* Disk usage.
* Network bandwidth through external controls.

# 🗁 Linux Sandboxing

### 🖆 Linux Security Mechanisms

Linux provides several mechanisms that can be combined to build sandboxed environments.

| Mechanism | Purpose |
|---|---|
| Namespaces | Isolate system resource views |
| Cgroups | Control resource consumption |
| Seccomp | Restrict system calls |
| Linux capabilities | Limit privileged operations |
| AppArmor | Enforce application security profiles |
| SELinux | Enforce mandatory access control |
| Landlock | Restrict filesystem access for applications |
| Chroot | Change the apparent root directory |

These mechanisms provide different security properties and are often used together.

### 🖆 Chroot

`chroot` changes the apparent root directory for a process and its descendants.

This can help create a restricted filesystem view.

Example:

```bash
sudo chroot /mnt/recovery /bin/bash
```

This starts a shell using `/mnt/recovery` as its root directory.

Important characteristics:

* Changes pathname resolution for the process.
* Does not create a separate kernel.
* Does not isolate network namespaces.
* Does not independently restrict system calls.
* Does not provide complete process isolation.

Chroot is primarily a filesystem-view mechanism, not a complete security boundary.

### 🖆 Create a Chroot Environment

A simplified Debian-based example:

```bash
sudo mkdir -p /srv/chroot
sudo debootstrap stable /srv/chroot http://deb.debian.org/debian
```

Enter the environment:

```bash
sudo chroot /srv/chroot /bin/bash
```

Exit:

```bash
exit
```

The `debootstrap` package must be installed, and the target distribution and architecture must be compatible.

### 🖆 Linux Namespaces

Namespaces isolate selected system resources by providing processes with separate views.

Common namespace types include:

| Namespace | Isolated resource |
|---|---|
| Mount | Filesystem mount points |
| PID | Process ID visibility |
| Network | Network interfaces and routing |
| IPC | Interprocess communication |
| UTS | Hostname and domain name |
| User | User and group identity mappings |
| Cgroup | Cgroup hierarchy view |
| Time | System and boot time views |

### 🖆 Create a Namespace Sandbox

A basic example using `unshare`:

```bash
sudo unshare --fork --pid --mount-proc --uts --ipc --net /bin/bash
```

Inside the new environment, inspect:

```bash
hostname
ps aux
ip address
```

The environment has separate PID, UTS, IPC, and network namespace views.

Exit the environment:

```bash
exit
```

Namespaces alone do not provide a complete security boundary. Additional restrictions are needed for stronger isolation.

### 🖆 Seccomp

Seccomp stands for Secure Computing Mode.

It allows processes to restrict the system calls they can execute.

Linux supports two major seccomp interfaces:

* Strict mode.
* Filter mode using Berkeley Packet Filter-based rules.

Seccomp is commonly used by browsers, container runtimes, and other security-sensitive applications.

Inspect seccomp information for a process:

```bash
grep Seccomp /proc/self/status
```

The value indicates whether seccomp is disabled, operating in strict mode, or using filter mode.

### 🖆 Linux Capabilities

Linux capabilities divide traditional root privileges into smaller permissions.

A sandbox can remove unnecessary capabilities to reduce the impact of a compromised process.

Inspect the current process capability information:

```bash
grep Cap /proc/self/status
```

Inspect a program's capabilities:

```bash
getcap /usr/bin/ping
```

A container or sandbox should retain only the capabilities required by its workload.

### 🖆 AppArmor

AppArmor provides mandatory access control using application-specific security profiles.

A profile can restrict:

* File access.
* Network operations.
* Capabilities.
* Process execution.
* Other application activities.

Inspect AppArmor status:

```bash
sudo aa-status
```

Inspect available profiles:

```bash
ls /etc/apparmor.d/
```

### 🖆 SELinux

SELinux provides mandatory access control based on security labels and policy rules.

It can restrict application access even when traditional Unix permissions would otherwise allow it.

Inspect SELinux status:

```bash
sestatus
```

Inspect the current process security context:

```bash
id -Z
```

# 🗁 Container Sandboxing

### 🖆 What Is Container Sandboxing?

Containers provide isolated application environments that share the host operating system kernel.

They commonly combine:

* Namespaces.
* Cgroups.
* Capabilities.
* Seccomp.
* Filesystem restrictions.
* Mandatory access control policies.

Containers provide lightweight isolation compared with traditional virtual machines.

### 🖆 Container Architecture

```mermaid
flowchart TD
    A["Host Operating System"] --> B["Container Runtime"]
    B --> C["Container A"]
    B --> D["Container B"]
    B --> E["Container C"]
    C --> F["Application A"]
    D --> G["Application B"]
    E --> H["Application C"]
    C --> I["Shared Host Kernel"]
    D --> I
    E --> I
```

Containers share the host kernel, so kernel vulnerabilities and incorrect runtime configuration can affect the isolation boundary.

### 🖆 Docker Security Restrictions

Docker provides options to restrict container privileges.

Run a container with a read-only root filesystem:

```bash
docker run --read-only nginx
```

Drop all Linux capabilities:

```bash
docker run --cap-drop=ALL nginx
```

Prevent privilege escalation:

```bash
docker run --security-opt=no-new-privileges nginx
```

Restrict memory:

```bash
docker run --memory=256m nginx
```

Restrict CPU usage:

```bash
docker run --cpus=1.0 nginx
```

These examples demonstrate individual controls. A production container should combine restrictions according to application requirements.

### 🖆 Rootless Containers

Rootless containers run container management and workloads without requiring a root-owned container daemon for ordinary operation.

Benefits include:

* Reduced dependence on host root privileges.
* Smaller impact from certain container runtime compromises.
* Improved isolation between users.
* More restricted host access.

Rootless operation does not eliminate all container security risks.

# 🗁 Application Sandboxing

### 🖆 Browser Sandboxing

Modern web browsers commonly use sandboxing to isolate browser components.

For example, a browser may separate:

* Browser management processes.
* Web content processes.
* Renderer processes.
* GPU processes.
* Extension processes.

This limits the impact of compromised web content.

### 🖆 Flatpak Sandboxing

Flatpak provides application distribution and sandboxing on Linux desktop systems.

Applications can run with restricted filesystem and device access.

Inspect installed applications:

```bash
flatpak list
```

Inspect application permissions:

```bash
flatpak info --show-permissions org.example.Application
```

The application identifier is an example and should be replaced with an installed Flatpak application.

### 🖆 Firejail

Firejail is a Linux sandboxing utility that can restrict application access through namespaces, filesystem restrictions, and other security mechanisms.

Example:

```bash
firejail firefox
```

Inspect available options:

```bash
firejail --help
```

The effectiveness of the sandbox depends on the applied profile and configuration.

### 🖆 Bubblewrap

Bubblewrap is a low-level sandboxing tool that uses Linux namespaces and filesystem restrictions.

A simple example:

```bash
bwrap \
  --ro-bind /usr /usr \
  --ro-bind /bin /bin \
  --ro-bind /lib /lib \
  --proc /proc \
  --dev /dev \
  --tmpfs /tmp \
  /bin/sh
```

This is an illustrative minimal environment. Depending on the distribution, additional filesystem paths, runtime libraries, environment variables, and namespace settings may be required.

# 🗁 Virtual Machine Sandboxing

### 🖆 What Is a Virtual Machine Sandbox?

A virtual machine provides an isolated operating system environment through hardware virtualization.

Each virtual machine has its own guest kernel and operating system.

A hypervisor manages virtual CPU, memory, storage, and device access.

### 🖆 Virtual Machine Architecture

```mermaid
flowchart TD
    A["Physical Hardware"] --> B["Hypervisor"]
    B --> C["Virtual Machine A"]
    B --> D["Virtual Machine B"]
    C --> E["Guest Operating System A"]
    D --> F["Guest Operating System B"]
    E --> G["Guest Application A"]
    F --> H["Guest Application B"]
```

### 🖆 Containers vs Virtual Machines

| Feature | Containers | Virtual Machines |
|---|---|---|
| Kernel | Shared host kernel | Separate guest kernel |
| Resource overhead | Usually lower | Usually higher |
| Startup time | Usually faster | Usually slower |
| Isolation boundary | Kernel and runtime mechanisms | Hypervisor and virtual hardware |
| Operating system | Usually compatible with host kernel | Can run a different guest OS |
| Typical use | Application deployment | OS-level isolation and testing |

Neither technology is automatically secure. Configuration, vulnerabilities, and the threat model determine the actual security level.

# 🗁 Sandboxing Security Considerations

### 🖆 Attack Surface

Attack surface refers to the components and interfaces that an attacker may use to compromise a system.

A sandbox should reduce unnecessary access to:

* Filesystems.
* Network interfaces.
* Kernel interfaces.
* Devices.
* Process information.
* Privileged capabilities.

### 🖆 Sandbox Escape

A sandbox escape occurs when an attacker breaks out of the restricted environment and accesses resources outside the intended boundary.

Potential causes include:

* Kernel vulnerabilities.
* Runtime vulnerabilities.
* Incorrect namespace configuration.
* Excessive capabilities.
* Insecure filesystem mounts.
* Weak device restrictions.
* Exposed management interfaces.

### 🖆 Defense in Depth

Sandboxing should be combined with other security mechanisms.

Useful controls include:

* Least privilege.
* Mandatory access control.
* Seccomp filtering.
* Resource limits.
* Network restrictions.
* Regular software updates.
* Logging and monitoring.
* Secure container configuration.

### 🖆 Sandboxing Limitations

Sandboxing does not guarantee that an application is completely safe.

Its effectiveness depends on:

* The strength of the isolation mechanisms.
* The security of the underlying kernel.
* Runtime configuration.
* Available system interfaces.
* The privileges granted to the application.
* The application's attack surface.

# 🗁 Practical Sandboxing Investigation

### 🖆 Inspect Namespace Information

Display namespace links for the current process:

```bash
ls -l /proc/self/ns/
```

Inspect namespaces for a specific process:

```bash
ls -l /proc/1/ns/
```

Different namespace identifiers indicate separate namespace instances.

### 🖆 Inspect Cgroups

Display the current process cgroup:

```bash
cat /proc/self/cgroup
```

Inspect the cgroup mount:

```bash
findmnt -t cgroup,cgroup2
```

### 🖆 Inspect Seccomp Status

```bash
grep Seccomp /proc/self/status
```

### 🖆 Inspect Process Capabilities

```bash
grep -E "^(CapInh|CapPrm|CapEff|CapBnd|CapAmb):" /proc/self/status
```

### 🖆 Inspect Container Runtime

For Docker:

```bash
docker ps
```

Inspect a container:

```bash
docker inspect container_name
```

Review the container's security configuration, namespace settings, mounts, and capabilities.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore Linux Namespaces

Create a new UTS namespace:

```bash
sudo unshare --uts /bin/bash
```

Inside the namespace, change the hostname:

```bash
hostname sandbox-lab
```

Inspect the hostname:

```bash
hostname
```

Exit the namespace:

```bash
exit
```

Compare the hostname inside and outside the namespace.

### 🖆 Exercise: Explore Process Isolation

Inspect the current process namespaces:

```bash
ls -l /proc/self/ns/
```

Create a separate PID namespace:

```bash
sudo unshare --fork --pid --mount-proc /bin/bash
```

Inspect visible processes:

```bash
ps aux
```

Exit the environment:

```bash
exit
```

### 🖆 Exercise: Create a Restricted Docker Container

Run a container with reduced privileges:

```bash
docker run --rm \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --memory=256m \
  --cpus=1.0 \
  nginx
```

Observe which operations are restricted and inspect the resulting container configuration.

### 🖆 Exercise: Inspect Application Sandbox Permissions

List Flatpak applications:

```bash
flatpak list
```

Inspect the permissions of an installed application:

```bash
flatpak info --show-permissions application_id
```

Identify which filesystem, device, and network permissions are granted.

# 🗁 Summary

Sandboxing restricts application execution to reduce the impact of vulnerabilities and malicious behavior.

Important sandboxing mechanisms include:

* Chroot.
* Linux namespaces.
* Cgroups.
* Seccomp.
* Linux capabilities.
* AppArmor.
* SELinux.
* Landlock.
* Containers.
* Virtual machines.
* Application-specific sandboxing.

Effective sandboxing combines multiple security controls to restrict access, isolate workloads, and reduce the attack surface.

# 🗁 Further Learning

* [Linux Namespaces Documentation](https://man7.org/linux/man-pages/man7/namespaces.7.html)
* [Linux Seccomp Documentation](https://docs.kernel.org/userspace-api/seccomp_filter.html)
* [Linux Capabilities Documentation](https://man7.org/linux/man-pages/man7/capabilities.7.html)
* [Linux Landlock Documentation](https://docs.kernel.org/userspace-api/landlock.html)
* [Docker Security Documentation](https://docs.docker.com/engine/security/)
* [Flatpak Documentation](https://docs.flatpak.org/)
* [Firejail Documentation](https://firejail.wordpress.com/)
