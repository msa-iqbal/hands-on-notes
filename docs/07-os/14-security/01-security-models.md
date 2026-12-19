# Security Models

Security models are formal frameworks used to define, implement, and evaluate security policies within operating systems and information systems.

They describe how subjects interact with objects, how permissions are assigned, and how information is protected against unauthorized access or modification.

Security models provide a foundation for access control, information flow control, confidentiality, integrity, and system assurance.

# 🗁 Security Model Fundamentals

### 🖆 What Is a Security Model?

A security model is an abstract representation of security rules and mechanisms.

It defines:

* Which subjects can access resources.
* Which operations subjects can perform.
* How permissions are assigned.
* How information can flow between security levels.
* Which actions are prohibited.
* How security policies are enforced.

### 🖆 Subjects, Objects, and Operations

Security models commonly use three fundamental concepts.

| Concept | Description | Example |
|---|---|---|
| Subject | An active entity requesting access | User or process |
| Object | A resource being accessed | File or directory |
| Operation | An action performed on an object | Read, write, execute |

Example:

A process running as a user attempts to read a protected file.

* Subject: The process.
* Object: The file.
* Operation: Read.
* Decision: Allow or deny according to the security policy.

### 🖆 Security Policy and Security Mechanism

A security policy defines what is permitted or prohibited.

A security mechanism implements and enforces that policy.

| Element | Responsibility |
|---|---|
| Security policy | Defines security requirements |
| Security model | Describes formal security rules |
| Security mechanism | Enforces security rules |
| Security evaluation | Determines whether requirements are satisfied |

# 🗁 Access Control Models

### 🖆 Discretionary Access Control (DAC)

Discretionary Access Control allows resource owners to determine who can access their resources.

Permissions are commonly assigned through users, groups, and access control lists.

Example:

A Linux file owner grants read access to a specific group.

```bash
chmod 640 report.txt
```

In this example:

* Owner: Read and write.
* Group: Read.
* Others: No permissions.

Characteristics:

* Resource owners can manage permissions.
* Access is based on identity and assigned permissions.
* Permission delegation is possible.
* Incorrect permission management can expose resources.

### 🖆 Mandatory Access Control (MAC)

Mandatory Access Control enforces centrally defined security policies.

Users and resource owners cannot freely override the policy.

Access decisions may depend on security labels, classifications, and clearances.

Examples include:

* SELinux.
* Security-enhanced operating system environments.
* Military information classification systems.

Characteristics:

* Centralized policy enforcement.
* Security labels determine access.
* Resource owners cannot freely change mandatory restrictions.
* Useful for systems requiring strict information control.

### 🖆 Role-Based Access Control (RBAC)

Role-Based Access Control assigns permissions to roles rather than directly assigning every permission to individual users.

Users receive roles based on their responsibilities.

Example:

| Role | Permissions |
|---|---|
| Administrator | Manage system configuration |
| Developer | Access development resources |
| Auditor | Read security logs |
| Guest | Limited application access |

A simplified relationship:

```mermaid
flowchart TD
    A["Users"] --> B["Roles"]
    B --> C["Permissions"]
    C --> D["Resources"]
```

Characteristics:

* Centralized permission management.
* Easier administration of large user populations.
* Supports separation of responsibilities.
* Reduces repetitive permission assignments.

### 🖆 Attribute-Based Access Control (ABAC)

Attribute-Based Access Control evaluates access requests using attributes associated with users, resources, actions, and environments.

Example attributes:

* User department.
* User clearance level.
* Resource classification.
* Requested operation.
* Time of access.
* Network location.

Example policy:

A user may access a confidential document if:

* The user's department is authorized.
* The user has the required clearance.
* The requested operation is permitted.
* The access request satisfies environmental conditions.

Characteristics:

* Fine-grained authorization.
* Context-aware access decisions.
* Flexible policy definitions.
* More complex policy administration.

### 🖆 DAC, MAC, RBAC, and ABAC Comparison

| Model | Main Decision Basis | Typical Use |
|---|---|---|
| DAC | Resource ownership and identity | General file permissions |
| MAC | Security labels and mandatory policy | High-security environments |
| RBAC | Assigned roles | Enterprise access management |
| ABAC | Attributes and context | Fine-grained authorization |

# 🗁 Confidentiality Models

### 🖆 Bell-LaPadula Model

The Bell-LaPadula model focuses on confidentiality.

It is designed to prevent unauthorized disclosure of sensitive information.

It uses security classifications and subject clearances.

Common classification levels include:

* Top Secret.
* Secret.
* Confidential.
* Unclassified.

Two important principles are:

**Simple Security Property — No Read Up**

A subject cannot read information at a higher security level.

**Star Property — No Write Down**

A subject cannot write information to a lower security level.

These rules help prevent sensitive information from flowing to less protected levels.

### 🖆 Bell-LaPadula Example

Consider the following security levels:

| Level | Classification |
|---|---|
| Level 4 | Top Secret |
| Level 3 | Secret |
| Level 2 | Confidential |
| Level 1 | Unclassified |

A subject with Secret clearance:

* Can read Secret information.
* Can read Confidential information.
* Cannot read Top Secret information.
* Cannot write information to Confidential or Unclassified levels under the basic *-property.

### 🖆 Biba Integrity Model

The Biba model focuses on integrity rather than confidentiality.

Its objective is to prevent lower-integrity information from improperly influencing higher-integrity information.

Two important principles are:

**Simple Integrity Property — No Read Down**

A subject cannot read information at a lower integrity level.

**Integrity *-Property — No Write Up**

A subject cannot write information to a higher integrity level.

These rules help protect trusted information from contamination by less trustworthy sources.

### 🖆 Bell-LaPadula and Biba Comparison

| Property | Bell-LaPadula | Biba |
|---|---|---|
| Primary objective | Confidentiality | Integrity |
| Simple property | No Read Up | No Read Down |
| Star property | No Write Down | No Write Up |
| Main concern | Information disclosure | Information contamination |

# 🗁 Integrity Models

### 🖆 Clark-Wilson Model

The Clark-Wilson model focuses on maintaining data integrity through controlled transactions.

It emphasizes well-formed transactions and separation of duties.

Important concepts include:

* Constrained Data Items (CDIs).
* Unconstrained Data Items (UDIs).
* Transformation Procedures (TPs).
* Integrity Verification Procedures (IVPs).
* Separation of duties.

A simplified example is a financial system where money transfers must pass through approved procedures rather than allowing direct modification of account balances.

### 🖆 Clark-Wilson Example

A banking application may enforce the following sequence:

```mermaid
flowchart TD
    A["Transfer Request"] --> B["Validate User"]
    B --> C["Check Account Permissions"]
    C --> D["Execute Approved Transaction"]
    D --> E["Verify Account Balances"]
    E --> F["Record Audit Event"]
```

The application controls how critical data is modified.

### 🖆 Brewer-Nash Model

The Brewer-Nash model is also known as the Chinese Wall security model.

It focuses on preventing conflicts of interest.

It dynamically restricts access based on previously accessed information.

Example:

A financial consultant working with one investment bank may be prevented from accessing confidential information belonging to a competing bank.

Characteristics:

* Dynamic access restrictions.
* Conflict-of-interest prevention.
* Access history influences authorization.
* Useful in consulting, finance, and legal environments.

# 🗁 Information Flow Models

### 🖆 What Is Information Flow Control?

Information flow control determines how information moves between security domains or classification levels.

It focuses on preventing unauthorized data movement.

Examples include:

* Preventing confidential information from reaching public systems.
* Restricting sensitive data exports.
* Controlling communication between isolated processes.
* Enforcing security classification rules.

### 🖆 Information Flow Direction

A security policy may permit information to flow in one direction while preventing the reverse direction.

Example:

```mermaid
flowchart TD
    A["Public Domain"] --> B["Controlled Processing"]
    B --> C["Confidential Domain"]
    C -. "Restricted Flow" .-> A
```

The permitted and restricted directions depend on the security policy.

### 🖆 Noninterference

Noninterference is a security property that ensures actions or information in one security domain do not improperly influence what another domain can observe.

For example, a low-privilege user should not be able to infer confidential information through the behavior of a protected process.

# 🗁 Zero Trust Security Model

### 🖆 What Is Zero Trust?

Zero Trust is a security approach based on the principle that access should not be automatically trusted because of network location or previous authentication.

Every access request should be evaluated using identity, device condition, resource sensitivity, and contextual policies.

### 🖆 Zero Trust Principles

Important principles include:

* Verify explicitly.
* Apply least-privilege access.
* Assume potential compromise.
* Continuously evaluate access.
* Monitor and record activity.
* Segment critical resources.

### 🖆 Zero Trust Architecture

```mermaid
flowchart TD
    A["User or Device"] --> B["Identity Verification"]
    B --> C["Device Assessment"]
    C --> D["Policy Evaluation"]
    D --> E{"Access Approved?"}
    E -->|Yes| F["Controlled Resource Access"]
    E -->|No| G["Access Denied"]
    F --> H["Continuous Monitoring"]
```

Zero Trust is an architectural security strategy rather than a single operating system access-control mechanism.

# 🗁 Security Model Implementation

### 🖆 Linux DAC Implementation

Linux implements discretionary access control through ownership and permission bits.

Inspect file permissions:

```bash
ls -l report.txt
```

Change permissions:

```bash
chmod 640 report.txt
```

Change ownership:

```bash
sudo chown alice:developers report.txt
```

### 🖆 Linux ACL Implementation

Access Control Lists provide more detailed permission assignments.

Grant a user read access:

```bash
setfacl -m u:alice:r report.txt
```

Inspect ACL entries:

```bash
getfacl report.txt
```

Remove a specific user ACL:

```bash
setfacl -x u:alice report.txt
```

### 🖆 SELinux Implementation

SELinux provides mandatory access control through security policies and labels.

Inspect SELinux status:

```bash
sestatus
```

Inspect file security contexts:

```bash
ls -Z
```

Display the current process security context:

```bash
id -Z
```

### 🖆 AppArmor Implementation

AppArmor provides application-focused mandatory access control using security profiles.

Inspect AppArmor status:

```bash
sudo aa-status
```

AppArmor profiles can restrict application access to files, capabilities, and other system resources.

# 🗁 Security Model Selection

### 🖆 Choosing an Appropriate Model

The appropriate security model depends on system requirements.

| Requirement | Suitable Model |
|---|---|
| Owner-controlled file permissions | DAC |
| Strict security classifications | MAC |
| Organization-wide role management | RBAC |
| Context-sensitive authorization | ABAC |
| Confidentiality enforcement | Bell-LaPadula |
| Integrity enforcement | Biba |
| Transaction integrity | Clark-Wilson |
| Conflict-of-interest prevention | Brewer-Nash |
| Network and identity-centric security | Zero Trust |

Real-world operating systems and applications often combine multiple security models.

For example, Linux systems can use traditional DAC permissions together with SELinux or AppArmor policies.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Access Control Behavior

Create a test file:

```bash
touch security-test.txt
```

Set its permissions:

```bash
chmod 640 security-test.txt
```

Inspect its permissions:

```bash
ls -l security-test.txt
```

Identify which identities can read or modify the file.

### 🖆 Exercise: Inspect ACL Permissions

Grant a user read permission:

```bash
setfacl -m u:alice:r security-test.txt
```

Inspect the resulting ACL:

```bash
getfacl security-test.txt
```

Compare the ACL with the traditional permission bits.

### 🖆 Exercise: Inspect Mandatory Access Control

Check whether SELinux or AppArmor is available:

```bash
sestatus
```

```bash
sudo aa-status
```

Identify the active security mechanism and inspect its policies.

### 🖆 Exercise: Compare Security Policies

Design a simple policy for a company containing:

* Administrators.
* Developers.
* Auditors.
* General employees.

Determine which resources each role can access and which security model would best enforce the requirements.

# 🗁 Summary

Security models provide formal frameworks for controlling access, protecting information, and maintaining system integrity.

Important models and concepts include:

* DAC.
* MAC.
* RBAC.
* ABAC.
* Bell-LaPadula.
* Biba.
* Clark-Wilson.
* Brewer-Nash.
* Information flow control.
* Noninterference.
* Zero Trust.

Understanding these models helps administrators and developers design secure operating systems, applications, and infrastructure.

# 🗁 Further Learning

* [NIST Computer Security Resource Center](https://csrc.nist.gov/)
* [NIST Access Control Publications](https://csrc.nist.gov/projects/role-based-access-control)
* [SELinux Project](https://selinuxproject.org/)
* [AppArmor Documentation](https://apparmor.net/)
* [NIST Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
* [MITRE ATT&CK](https://attack.mitre.org/)
