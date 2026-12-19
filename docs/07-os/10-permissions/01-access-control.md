# Access Control

Access control is the security mechanism that determines which users, processes, and systems can access specific resources and which operations they are allowed to perform.

Operating systems use access-control mechanisms to protect files, directories, devices, memory, processes, system services, and other resources.

Access control is a fundamental component of operating-system security because authentication alone does not determine what an authenticated identity is allowed to do.

# 🗁 Access Control Fundamentals

### 🖆 What Is Access Control?

Access control is the process of evaluating and enforcing permissions before allowing an operation on a protected resource.

For example, when a user attempts to open a protected file, the operating system evaluates whether that user has the required access.

An access-control decision generally considers:

* The identity requesting access.
* The resource being accessed.
* The requested operation.
* Applicable security policies.
* The context in which access is requested.

### 🖆 Objectives of Access Control

The primary objectives include:

* Preventing unauthorized access.
* Protecting confidential information.
* Preventing unauthorized modification.
* Restricting destructive operations.
* Separating administrative responsibilities.
* Isolating applications and processes.
* Enforcing organizational security policies.
* Supporting accountability and auditing.

### 🖆 Authentication vs Authorization

Authentication and authorization are related but different security concepts.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verifies identity | Checking a username and password |
| Authorization | Determines permitted actions | Allowing a user to read a file |
| Accounting | Records activities | Logging file access or administrative actions |

Authentication answers:

**Who are you?**

Authorization answers:

**What are you allowed to do?**

Accounting answers:

**What did you do?**

### 🖆 Access Control Components

An access-control system commonly involves:

| Component | Description |
|---|---|
| Subject | Entity requesting access |
| Object | Protected resource |
| Operation | Requested action |
| Policy | Rules governing access |
| Reference monitor | Mechanism enforcing access decisions |

A subject may be a user, process, service, or application.

An object may be a file, directory, device, memory region, or system resource.

# 🗁 Access Control Models

### 🖆 Discretionary Access Control

Discretionary Access Control (DAC) allows resource owners or authorized administrators to determine who can access resources.

The owner can grant or restrict permissions according to the operating system's access-control mechanisms.

Characteristics:

* Resource ownership influences access.
* Owners can grant permissions to other identities.
* Access can be delegated.
* Permissions can be managed for individual users and groups.

Linux traditional file permissions are a common example of DAC.

### 🖆 Mandatory Access Control

Mandatory Access Control (MAC) enforces centrally defined security policies.

Users and resource owners cannot freely override these policies.

Characteristics:

* Access is controlled by system-enforced rules.
* Security labels or policy attributes may determine access.
* Administrators define security policies.
* Users cannot bypass mandatory restrictions merely because they own a resource.

Examples include:

* SELinux.
* AppArmor.
* Security systems using classification labels.

### 🖆 Role-Based Access Control

Role-Based Access Control (RBAC) assigns permissions to roles rather than granting every permission directly to individual users.

Users receive permissions through their assigned roles.

Example:

| Role | Permissions |
|---|---|
| Administrator | Manage system configuration |
| Developer | Access development resources |
| Operator | Manage permitted services |
| Auditor | Inspect logs and security records |
| Viewer | Read permitted information |

RBAC simplifies permission management in environments with many users.

### 🖆 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates access using attributes associated with the subject, object, requested action, and environment.

Example policy:

```text
ALLOW access when:

subject.department = "Engineering"
AND
resource.classification = "Internal"
AND
action = "Read"
AND
environment.network = "Corporate"
```

ABAC supports fine-grained and context-aware authorization.

### 🖆 Rule-Based Access Control

Rule-Based Access Control evaluates access according to predefined system-wide rules.

Rules may consider:

* Network location.
* Time of access.
* Device characteristics.
* Security classification.
* Connection state.
* Requested operation.

For example, a system may allow administrative access only from an approved network.

Rule-based controls are often combined with other access-control models.

# 🗁 Access Control Mechanisms

### 🖆 Access Control Matrix

An access-control matrix represents permissions between subjects and objects.

Rows represent subjects, columns represent objects, and cells contain permitted operations.

Example:

| Subject | File A | File B | Database |
|---|---|---|---|
| Alice | Read, Write | Read | Read |
| Bob | Read | Read, Write | None |
| Administrator | Full | Full | Full |

The matrix provides a conceptual representation of authorization decisions.

Implementations commonly use more compact structures instead of storing a complete matrix.

### 🖆 Access Control Lists

An Access Control List (ACL) associates access permissions with a protected object.

Each entry specifies an identity and its permitted operations.

Example:

```text
File: report.txt

Alice       Read, Write
Bob         Read
Developers  Read
Others      No Access
```

ACLs are useful when different users and groups require different permissions on the same resource.

### 🖆 Capability-Based Access Control

Capability-based access control uses unforgeable references called capabilities to represent authority over resources.

A capability identifies a resource and the operations permitted on it.

For example:

```text
Capability:

Resource: document.txt
Allowed Operations: Read
Subject: Application A
```

An application possessing this capability may perform the authorized operation without receiving unrestricted access to the entire file system.

Capabilities are used in capability-oriented systems and can also appear in application security architectures.

### 🖆 Permission-Based Access Control

Permission-based access control evaluates whether an identity has the permissions required for a requested operation.

For example:

```text
Resource: configuration.json

Required Permission: Write

User Permission: Read

Decision: Deny
```

Traditional Unix permissions and Windows ACL permissions are common examples of permission-based enforcement.

# 🗁 Access Control Enforcement

### 🖆 Reference Monitor

A reference monitor is the security mechanism responsible for enforcing access-control decisions.

A properly designed reference monitor should provide:

* Complete mediation of protected access.
* Tamper resistance.
* A small and verifiable implementation.

Complete mediation means access to protected resources must be checked whenever the applicable security policy requires it.

### 🖆 Access Request Evaluation

An access-control decision typically follows this process:

```mermaid
flowchart TD
    A[Subject Requests Access] --> B[Identify Subject]
    B --> C[Identify Protected Object]
    C --> D[Determine Requested Operation]
    D --> E[Evaluate Security Policy]
    E --> F{Access Allowed?}
    F -->|Yes| G[Grant Access]
    F -->|No| H[Deny Access]
    G --> I[Record Activity When Required]
    H --> I
```

### 🖆 Access Granted

When the applicable policy allows an operation, the operating system permits the requested access, subject to other relevant system restrictions.

Examples:

* Reading a file with read permission.
* Executing an authorized program.
* Accessing a permitted device.
* Connecting to an authorized service.

### 🖆 Access Denied

When the policy does not authorize an operation, the operating system rejects the request.

Common reasons include:

* Missing permissions.
* Incorrect ownership.
* Restrictive ACL entries.
* Mandatory access-control restrictions.
* Invalid security tokens.
* Resource-specific security policies.

# 🗁 Access Control in Operating Systems

### 🖆 Linux Access Control

Linux supports several access-control mechanisms:

* User and group identities.
* Traditional file permission bits.
* Access Control Lists.
* Linux capabilities.
* SELinux.
* AppArmor.
* Namespace and process isolation mechanisms.

Inspect the current identity:

```bash
id
```

Inspect file permissions:

```bash
ls -l document.txt
```

Inspect ACL entries:

```bash
getfacl document.txt
```

Inspect Linux capabilities:

```bash
getcap -r /usr/bin 2>/dev/null
```

### 🖆 Windows Access Control

Windows uses security descriptors, Access Control Lists, and security tokens.

Important components include:

* Security Identifiers (SIDs).
* Access Control Entries (ACEs).
* Discretionary Access Control Lists (DACLs).
* System Access Control Lists (SACLs).
* Access tokens.
* User Account Control (UAC).

Inspect file-system ACLs:

```powershell
Get-Acl C:\Projects
```

Inspect access rules:

```powershell
(Get-Acl C:\Projects).Access
```

### 🖆 macOS Access Control

macOS combines Unix-style permissions with additional access-control and privacy mechanisms.

Important components include:

* POSIX file permissions.
* File-system ACLs.
* User and group identities.
* Application sandboxing.
* Privacy controls.
* System Integrity Protection.

Inspect file permissions:

```bash
ls -le document.txt
```

The extended listing can display ACL information associated with the file.

# 🗁 Access Control Security Principles

### 🖆 Least Privilege

Every user and process should receive only the permissions necessary to perform its responsibilities.

For example, a web application that only needs to read configuration files should not receive unrestricted write access to the entire system.

### 🖆 Default Deny

Access should be denied unless an applicable policy explicitly permits it.

This approach reduces the likelihood of unintended access caused by missing or incomplete permission rules.

### 🖆 Separation of Duties

Sensitive responsibilities should be divided among multiple identities or roles when appropriate.

For example:

* One administrator manages user accounts.
* Another administrator approves financial operations.
* An auditor reviews system activity.

This reduces the risk associated with excessive individual authority.

### 🖆 Complete Mediation

Access-control decisions should be enforced whenever a protected operation requires authorization.

A previous successful authorization should not automatically authorize unrelated or subsequently restricted operations.

### 🖆 Fail-Safe Defaults

When authorization cannot be established reliably, the system should reject the protected operation rather than grant access by default.

# 🗁 Access Control Auditing

### 🖆 Why Audit Access?

Access-control auditing helps administrators understand how protected resources are being accessed.

It supports:

* Security investigations.
* Compliance requirements.
* Detection of unauthorized activity.
* Identification of excessive privileges.
* Verification of security policies.
* Incident response.

### 🖆 Audit Events

Useful access-control events include:

* Successful authentication.
* Failed authentication.
* Permission changes.
* Ownership changes.
* Privilege escalation.
* Access to sensitive resources.
* Administrative configuration changes.
* Denied access attempts.

### 🖆 Linux Audit Inspection

Inspect authentication and system logs:

```bash
sudo journalctl -p warning
```

Inspect SSH authentication activity on systems using the relevant service logs:

```bash
sudo journalctl -u ssh
```

The service unit name and available log records depend on the Linux distribution.

### 🖆 Windows Audit Inspection

Windows Event Viewer provides access to security audit records.

PowerShell can retrieve selected security events:

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

The ability to read particular security events depends on account privileges and system audit configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Access Control Components

Choose a protected file on your operating system.

Identify:

* The subject requesting access.
* The protected object.
* The requested operation.
* The applicable permissions.
* The resulting access decision.

### 🖆 Exercise: Compare Access Control Models

Compare DAC, MAC, RBAC, and ABAC.

For each model, document:

* How permissions are assigned.
* Who controls the policy.
* How access is evaluated.
* A practical operating-system or application example.

### 🖆 Exercise: Inspect Linux Access Control

Run:

```bash
id
ls -l /etc/passwd
getfacl /etc/passwd
```

Explain how the user identity, ownership, permission bits, and ACL information contribute to access decisions.

### 🖆 Exercise: Inspect Windows Access Control

Open PowerShell and run:

```powershell
Get-Acl C:\Windows
```

Inspect the access rules:

```powershell
(Get-Acl C:\Windows).Access
```

Identify the security identities and their assigned permissions.

### 🖆 Exercise: Design an Access Control Matrix

Create a matrix for a development environment with these subjects:

* Administrator.
* Developer.
* Tester.
* Auditor.

Use these objects:

* Source code.
* Application configuration.
* Production database.
* System logs.

Assign suitable permissions and explain the security reasoning behind each decision.

# 🗁 Key Takeaways

* Access control determines which subjects can perform operations on protected objects.
* Authentication verifies identity, while authorization determines permitted actions.
* DAC, MAC, RBAC, and ABAC are important access-control models.
* Access-control matrices represent permissions between subjects and objects.
* ACLs associate permissions with individual resources.
* Capabilities represent specific authority over resources.
* Reference monitors enforce access-control decisions.
* Linux, Windows, and macOS implement access control through different mechanisms.
* Least privilege, default deny, and complete mediation strengthen security.
* Auditing helps administrators investigate and monitor access-related activity.
