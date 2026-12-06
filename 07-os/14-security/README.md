# Security

Operating system security is the practice of protecting an operating system, its resources, processes, users, and data against unauthorized access, misuse, modification, and disruption.

An operating system provides security mechanisms that control access to hardware, files, memory, processes, networks, and system services.

Understanding operating system security is essential for system administration, software development, infrastructure management, and cybersecurity.

# 🗁 Security Fundamentals

### 🖆 What Is Operating System Security?

Operating system security involves implementing mechanisms and policies that protect system resources.

Its main objectives include:

* Preventing unauthorized access.
* Protecting sensitive information.
* Maintaining system integrity.
* Ensuring resource availability.
* Isolating processes and users.
* Detecting suspicious activities.
* Controlling privileged operations.

### 🖆 The CIA Security Triad

The CIA triad represents three fundamental information security objectives.

| Principle | Description | Example |
|---|---|---|
| Confidentiality | Prevents unauthorized information disclosure | File permissions and encryption |
| Integrity | Prevents unauthorized modification | Checksums and access controls |
| Availability | Ensures resources remain accessible | Backups and redundancy |

### 🖆 Security Layers

Operating system security is implemented through multiple layers.

```mermaid
flowchart TD
    A["Operating System Security"] --> B["Hardware Security"]
    A --> C["Firmware Security"]
    A --> D["Kernel Security"]
    A --> E["Process Isolation"]
    A --> F["Access Control"]
    A --> G["Filesystem Security"]
    A --> H["Network Security"]
    A --> I["Application Security"]
```

Each layer contributes to the overall security posture of a system.

# 🗁 Security Architecture

### 🖆 Security Boundaries

A security boundary separates resources or execution environments with different access privileges.

Examples include:

* User space and kernel space.
* Administrator and standard user accounts.
* Isolated processes.
* Virtual machines.
* Containers.
* Network security zones.

### 🖆 Privilege Levels

Operating systems use privilege levels to control access to sensitive operations.

In many processor architectures, execution is separated into privileged and unprivileged modes.

For example, x86 processors provide multiple privilege rings, although general-purpose operating systems commonly use:

* Ring 0 for kernel execution.
* Ring 3 for user applications.

### 🖆 Trusted Computing Base

The Trusted Computing Base (TCB) consists of hardware, software, and firmware components responsible for enforcing a system's security policies.

Examples include:

* Kernel security mechanisms.
* Authentication components.
* Access control systems.
* Security-critical firmware.
* Trusted boot components.

A smaller and well-maintained TCB generally makes security assurance easier.

# 🗁 Security Mechanisms

### 🖆 Authentication

Authentication verifies the identity of a user, process, or system.

Common authentication methods include:

* Passwords.
* Cryptographic keys.
* Smart cards.
* Biometrics.
* Multi-factor authentication.

### 🖆 Authorization

Authorization determines which operations an authenticated identity is allowed to perform.

Examples include:

* Reading files.
* Modifying directories.
* Executing programs.
* Managing system services.
* Changing system configuration.

### 🖆 Access Control

Access control restricts how subjects interact with protected objects.

A subject may be a user or process, while an object may be a file, directory, device, or service.

### 🖆 Auditing and Logging

Security auditing records important system activities.

Examples include:

* Authentication attempts.
* Privileged command execution.
* Permission changes.
* Account modifications.
* Service configuration changes.
* Security policy violations.

# 🗁 Common Security Threats

### 🖆 Malware

Malware is software designed to perform unauthorized or harmful activities.

Common categories include:

* Viruses.
* Worms.
* Trojans.
* Ransomware.
* Spyware.
* Rootkits.
* Bootkits.

### 🖆 Privilege Escalation

Privilege escalation occurs when an attacker obtains permissions beyond those originally granted.

Two common categories are:

| Type | Description |
|---|---|
| Vertical escalation | Obtaining higher privileges |
| Horizontal escalation | Accessing another identity's resources at a similar privilege level |

### 🖆 Unauthorized Access

Unauthorized access occurs when an identity accesses resources without appropriate permission.

Potential causes include:

* Weak passwords.
* Stolen credentials.
* Misconfigured permissions.
* Exposed services.
* Unpatched vulnerabilities.

### 🖆 Denial of Service

A Denial of Service (DoS) attack attempts to make system resources unavailable.

It may target:

* CPU resources.
* Memory.
* Storage.
* Network bandwidth.
* Application processes.

### 🖆 Vulnerabilities and Exploits

A vulnerability is a weakness that may be exploited to compromise a system.

An exploit is a technique or program that takes advantage of a vulnerability.

Security updates and proper configuration help reduce exposure.

# 🗁 Security Best Practices

### 🖆 Least Privilege

Give users, applications, and services only the permissions required to perform their tasks.

Avoid unnecessary administrator or root access.

### 🖆 System Updates

Install security updates to address known vulnerabilities.

Keep the following components updated:

* Operating system kernel.
* System libraries.
* Applications.
* Device drivers.
* Firmware.
* Security tools.

### 🖆 Secure Configuration

Disable unnecessary services and features.

Use secure defaults and review system configuration regularly.

### 🖆 Account Security

Use strong authentication and remove unnecessary accounts.

Review privileged accounts and restrict administrative access.

### 🖆 Backup and Recovery

Maintain regular backups of important data and system configurations.

Test recovery procedures to ensure that backups can be restored successfully.

### 🖆 Security Monitoring

Monitor authentication events, system logs, network activity, and unusual process behavior.

Investigate suspicious activities promptly.

# 🗁 Security Tools

### 🖆 Linux Security Tools

| Tool | Purpose |
|---|---|
| `sudo` | Controlled privileged command execution |
| `passwd` | Password management |
| `chmod` | File permission management |
| `chown` | Ownership management |
| `getfacl` | Inspect access control lists |
| `auditd` | System security auditing |
| `ufw` | Firewall management |
| `nftables` | Network packet filtering |
| `fail2ban` | Respond to repeated suspicious authentication attempts |
| `apparmor` | Mandatory access control |
| `SELinux` | Mandatory access control |

### 🖆 Inspect System Security

Display current user:

```bash
whoami
```

Display user identity and group membership:

```bash
id
```

Inspect active listening sockets:

```bash
ss -tulpen
```

Inspect failed services:

```bash
systemctl --failed
```

Review authentication logs:

```bash
sudo journalctl | grep -i authentication
```

The available logs and commands depend on the distribution and logging configuration.

# 🗁 Security Learning Path

This section explores operating system security through the following topics:

| File | Topic | Main Focus |
|---|---|---|
| `01-security-models.md` | Security Models | Security principles and policy models |
| `02-access-control.md` | Access Control | Permissions and authorization mechanisms |
| `03-sandboxing.md` | Sandboxing | Restricting application execution |
| `04-isolation.md` | Isolation | Separating processes and environments |
| `05-encryption.md` | Encryption | Protecting data and communication |
| `06-secure-boot.md` | Secure Boot | Verifying the boot chain |
| `07-security-hardening.md` | Security Hardening | Reducing system attack surface |

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain operating system security principles.
* Understand security models and policies.
* Distinguish authentication from authorization.
* Configure and inspect access controls.
* Understand sandboxing and process isolation.
* Explain encryption and key management.
* Understand Secure Boot.
* Apply practical system hardening techniques.
* Investigate common security problems.
* Develop a security-focused approach to system administration.

# 🗁 Further Learning

* [NIST Computer Security Resource Center](https://csrc.nist.gov/)
* [OWASP](https://owasp.org/)
* [Linux Security Documentation](https://www.kernel.org/doc/html/latest/admin-guide/LSM/index.html)
* [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
* [MITRE ATT&CK](https://attack.mitre.org/)
