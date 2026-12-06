# Permission Models

Permission models define how applications, operating systems, databases, and other information systems control access to resources.

An authorization model determines which subjects can perform specific operations on particular resources and under what conditions.

Different permission models solve different access-control problems.

For example:

* Discretionary Access Control (DAC) allows resource owners to manage access.
* Mandatory Access Control (MAC) enforces centrally defined security classifications.
* Role-Based Access Control (RBAC) assigns permissions through roles.
* Attribute-Based Access Control (ABAC) evaluates contextual attributes.
* Relationship-Based Access Control (ReBAC) evaluates relationships between subjects and resources.
* Access Control Lists (ACLs) define permissions for individual subjects or groups.
* Capability-Based Access Control grants access through possession of specific capabilities.

Understanding these models helps architects select an authorization strategy that matches an application's security requirements.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What permission models are.
* The difference between authentication and authorization.
* DAC, MAC, RBAC, ABAC, and ReBAC.
* Access Control Lists and capability-based authorization.
* Permission matrices and access-control policies.
* How permission models differ.
* How to combine authorization models.
* How to design permission systems for web applications.
* Common authorization design mistakes.
* Permission-model security best practices.

# 🗁 Understanding Permission Models

### 🖆 What Is a Permission Model?

A permission model defines how access rights are assigned, evaluated, and enforced.

It answers questions such as:

* Who can access a resource?
* What operations can they perform?
* Who controls permission assignments?
* What conditions restrict access?
* How are permissions inherited?
* How can access be revoked?

A permission model usually involves three fundamental concepts:

| Concept | Meaning |
|---|---|
| Subject | Entity requesting access |
| Resource | Object or service being accessed |
| Action | Operation requested on the resource |

Example:

```text id="ypw9x8"
Subject:
    Alice

Resource:
    Financial Report

Action:
    Read

Authorization Decision:
    Permit or Deny
```

### 🖆 Authentication vs Authorization

Authentication and authorization are separate security processes.

**Authentication** establishes the identity of a user or service.

**Authorization** determines whether that identity can perform a requested operation.

```mermaid id="x5j9v1"
flowchart TD
    A["Incoming Request"] --> B["Authentication"]
    B --> C{"Identity Verified?"}
    C -->|No| D["401 Unauthorized"]
    C -->|Yes| E["Authorization"]
    E --> F{"Permission Granted?"}
    F -->|No| G["403 Forbidden"]
    F -->|Yes| H["Execute Operation"]
```

An authenticated user does not automatically have permission to access every resource.

# 🗁 Discretionary Access Control (DAC)

### 🖆 What Is DAC?

Discretionary Access Control is an authorization model in which resource owners or authorized delegates control access to their resources.

The owner can grant or revoke permissions for other users or groups.

For example, a document owner may grant another employee permission to:

* Read a document.
* Edit a document.
* Share a document.
* Delete a document.

### 🖆 DAC Example

```text id="qv8kps"
Document Owner
      |
      v
Owns Document
      |
      v
Assigns Permissions
      |
      +------> Alice: Read
      |
      +------> Bob: Read + Write
      |
      +------> Charlie: No Access
```

The resource owner has discretion over access assignments, subject to system-level restrictions.

### 🖆 DAC in Operating Systems

Traditional file permissions and Access Control Lists can implement discretionary access patterns.

For example, a file owner may grant read or write access to another user.

On Unix-like systems, permissions commonly distinguish:

* Owner.
* Group.
* Others.

Example:

```bash
chmod 640 report.txt
```

This grants:

* Owner: read and write.
* Group: read.
* Others: no permissions.

The exact permission semantics depend on the operating system and filesystem.

### 🖆 DAC Advantages

* Flexible access management.
* Resource owners can manage sharing.
* Easy to understand.
* Suitable for collaborative systems.
* Supports individual resource permissions.

### 🖆 DAC Limitations

* Owners may grant excessive permissions.
* Permission management can become decentralized.
* Users may unintentionally expose sensitive resources.
* Access reviews can become difficult.
* Information may spread through uncontrolled sharing.

### 🖆 DAC Use Cases

* File-sharing systems.
* Collaborative document platforms.
* Personal cloud storage.
* Team collaboration applications.
* User-owned resources.

# 🗁 Mandatory Access Control (MAC)

### 🖆 What Is MAC?

Mandatory Access Control is an authorization model in which access is controlled through centrally defined security policies and classifications.

Individual resource owners cannot freely override mandatory restrictions.

MAC is commonly associated with systems that enforce strict information classification and security clearances.

### 🖆 Security Classifications

A MAC system may classify information into levels such as:

```text id="z29bvx"
Top Secret
    |
    v
Secret
    |
    v
Confidential
    |
    v
Public
```

Subjects may also receive security clearance levels.

The system evaluates whether the subject's clearance and other attributes satisfy the applicable security policy.

### 🖆 MAC Example

Consider an organization with classified documents.

| User Clearance | Document Classification |
|---|---|
| Public | Public |
| Confidential | Public, Confidential |
| Secret | Public, Confidential, Secret |
| Top Secret | All listed levels |

This table is a simplified illustration. Real MAC systems may also enforce compartments, categories, and other restrictions.

### 🖆 Bell-LaPadula Model

The Bell-LaPadula model is a formal security model designed to protect confidentiality.

Its well-known principles include:

**Simple Security Property — No Read Up**

A subject cannot read information above its security clearance.

**Star Property — No Write Down**

A subject cannot write information to a lower security classification under the model's standard confidentiality rules.

These principles help prevent unauthorized disclosure of classified information.

They are not a complete authorization design for every application.

### 🖆 MAC Advantages

* Centralized security enforcement.
* Strong information classification.
* Restricts unauthorized information disclosure.
* Suitable for highly regulated environments.
* Resource owners cannot freely bypass mandatory policies.

### 🖆 MAC Limitations

* Complex administration.
* Less flexible resource sharing.
* Requires consistent classification.
* Policy changes can affect many users.
* May be difficult to integrate into ordinary business workflows.

### 🖆 MAC Use Cases

* Military systems.
* Government information systems.
* Classified information environments.
* High-security research environments.
* Systems requiring centrally enforced information classification.

# 🗁 Role-Based Access Control (RBAC)

### 🖆 What Is RBAC?

Role-Based Access Control assigns permissions to roles and associates users with those roles.

Users receive permissions through their assigned roles.

Example:

```mermaid id="4b8kzr"
flowchart TD
    U["Users"] --> A["Role Assignments"]
    A --> R["Roles"]
    R --> P["Permissions"]
    P --> X["Protected Operations"]
```

### 🖆 RBAC Example

Consider an employee management system.

| Role | Permissions |
|---|---|
| Administrator | Manage users and system settings |
| HR Manager | Manage employee records |
| Employee | Read permitted personal information |
| Auditor | Read audit records |

A user assigned the HR Manager role receives the corresponding permissions.

### 🖆 RBAC Advantages

* Centralized permission management.
* Easy role assignment.
* Supports least privilege.
* Simplifies organizational administration.
* Improves auditability.
* Reduces repetitive permission assignments.

### 🖆 RBAC Limitations

* Role explosion.
* Limited contextual awareness without additional policy logic.
* Complex resource ownership requirements.
* Stale role assignments.
* Difficulties representing highly dynamic access rules.

### 🖆 RBAC Use Cases

* Enterprise applications.
* Content management systems.
* Administrative dashboards.
* Employee management systems.
* SaaS applications.
* Internal business platforms.

# 🗁 Attribute-Based Access Control (ABAC)

### 🖆 What Is ABAC?

Attribute-Based Access Control makes authorization decisions by evaluating attributes associated with the subject, resource, action, and environment.

Instead of depending exclusively on assigned roles, ABAC evaluates contextual policies.

### 🖆 ABAC Example

An application may permit a user to read a document only when:

```text id="8k1l2z"
Subject.department == Resource.department

AND

Subject.clearance >= Resource.classification

AND

Subject.status == "active"

AND

Environment.deviceManaged == true
```

### 🖆 ABAC Advantages

* Fine-grained authorization.
* Context-aware access control.
* Flexible policy definitions.
* Reduced reliance on numerous roles.
* Supports dynamic access requirements.
* Suitable for complex business rules.

### 🖆 ABAC Limitations

* Complex policy design.
* Requires reliable attribute sources.
* Attribute freshness must be maintained.
* Policy evaluation can add overhead.
* Troubleshooting decisions can be difficult.

### 🖆 ABAC Use Cases

* Enterprise data platforms.
* Healthcare systems.
* Financial applications.
* Multi-tenant SaaS platforms.
* Device-aware access control.
* Context-sensitive applications.

# 🗁 Relationship-Based Access Control (ReBAC)

### 🖆 What Is ReBAC?

Relationship-Based Access Control determines access using relationships between subjects and resources.

A relationship may describe:

* Ownership.
* Membership.
* Management.
* Collaboration.
* Parent-child association.
* Organizational hierarchy.
* Resource sharing.

ReBAC is useful when access depends on how entities are connected.

### 🖆 ReBAC Example

Consider a project collaboration platform.

A user may access a project document because:

* They own the project.
* They are a member of the project.
* They manage a team assigned to the project.
* The document was explicitly shared with them.

```mermaid id="z4p2kf"
flowchart TD
    U["User: Alice"] --> M["Member Of"]
    M --> P["Project: Alpha"]
    P --> D["Contains Document"]
    D --> R["Access Granted Through Relationship"]
```

### 🖆 Relationship Types

| Relationship | Meaning |
|---|---|
| owner | User owns the resource |
| member | User belongs to a group or project |
| manager | User manages another user or team |
| viewer | User has read access |
| editor | User can modify the resource |
| parent | Resource belongs to a parent resource |
| shared_with | Resource was shared with a subject |

The actual relationship vocabulary depends on the application's domain model.

### 🖆 ReBAC Advantages

* Natural representation of organizational relationships.
* Supports collaborative applications.
* Effective for resource-level authorization.
* Supports nested groups and hierarchies.
* Avoids creating roles for every resource relationship.

### 🖆 ReBAC Limitations

* Relationship graphs can become complex.
* Permission evaluation may require graph traversal.
* Relationship changes must be synchronized.
* Recursive relationships require careful handling.
* Cycles and inherited access can complicate analysis.

### 🖆 ReBAC Use Cases

* Social networks.
* Project management platforms.
* Collaborative document systems.
* Enterprise organizational platforms.
* Multi-tenant applications.
* Resource-sharing services.

# 🗁 Access Control Lists (ACL)

### 🖆 What Is an ACL?

An Access Control List is a list of access-control entries associated with a resource.

Each entry specifies a subject or group and the permissions it receives.

For example:

```text id="e2j3gv"
Resource: financial-report.pdf

Access Control List:

Alice:
    Read

Bob:
    Read, Write

Finance Group:
    Read

Charlie:
    No Entry
```

The application evaluates the ACL when a subject requests access.

### 🖆 ACL Structure

A simplified ACL entry contains:

| Field | Description |
|---|---|
| Resource ID | Resource associated with the ACL |
| Subject ID | User or group receiving permissions |
| Permission | Allowed operation |
| Effect | Allow or deny, if supported |
| Inheritance | Whether permissions propagate |
| Created At | Assignment timestamp |

### 🖆 ACL Database Design

A simple relational implementation:

```sql
CREATE TABLE access_control_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_type VARCHAR(100) NOT NULL,
    resource_id UUID NOT NULL,
    subject_type VARCHAR(30) NOT NULL,
    subject_id UUID NOT NULL,
    permission VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

This schema is illustrative.

A production design should define:

* Valid subject types.
* Valid permission values.
* Resource ownership.
* Tenant boundaries.
* Inheritance rules.
* Conflict resolution.
* Referential integrity where possible.

### 🖆 ACL Advantages

* Fine-grained resource permissions.
* Direct control over sharing.
* Easy to understand for individual resources.
* Supports users and groups.
* Useful for collaborative systems.

### 🖆 ACL Limitations

* Large ACLs can become difficult to manage.
* Permission duplication.
* Complex inheritance.
* Difficult global permission auditing.
* Revocation may require updating many resource entries.

### 🖆 ACL Use Cases

* File systems.
* Cloud storage.
* Document-sharing platforms.
* Database objects.
* Collaborative applications.
* Resource-specific access management.

# 🗁 Capability-Based Access Control

### 🖆 What Is Capability-Based Access Control?

Capability-Based Access Control grants authority through possession of an unforgeable reference or token that represents specific access rights to a resource.

A capability typically combines:

* A reference to a resource.
* A set of permitted operations.
* Authority to perform those operations.

For example, an application may issue a capability that allows a user to upload a file to a particular storage location without granting access to the entire storage system.

### 🖆 Capability Example

```text id="0p9v5a"
Application
    |
    v
Issues Capability
    |
    v
Capability Grants:
    Resource: Project File
    Action: Read
    Scope: Specific File
    |
    v
Holder Presents Capability
    |
    v
System Validates Capability
    |
    v
Access Decision
```

A capability is not automatically secure merely because it is difficult to guess. Its scope, expiration, integrity, and revocation behavior must be carefully designed.

### 🖆 Capability Security Properties

A secure capability design should consider:

* Unforgeability.
* Least privilege.
* Narrow resource scope.
* Limited operation scope.
* Expiration.
* Revocation.
* Secure transmission.
* Protection against unintended disclosure.

### 🖆 Capability-Based Access Advantages

* Fine-grained delegation.
* Limited resource access.
* Useful for temporary permissions.
* Supports decentralized authorization.
* Can reduce repeated identity lookups for some workflows.

### 🖆 Capability-Based Access Limitations

* Capability leakage grants unauthorized access.
* Revocation can be difficult without additional infrastructure.
* Delegation chains can become complex.
* Expiration and scope must be carefully enforced.
* Bearer capabilities may be transferable unless constrained.

### 🖆 Capability-Based Access Use Cases

* Pre-signed cloud storage URLs.
* Temporary download links.
* Delegated API access.
* Restricted file-sharing links.
* Object-capability systems.
* Temporary upload authorization.

# 🗁 Comparing Permission Models

### 🖆 Model Comparison

| Model | Access Decision Basis | Main Strength |
|---|---|---|
| DAC | Resource owner decisions | Flexible sharing |
| MAC | Security classification and policy | Centralized enforcement |
| RBAC | Assigned roles | Manageable organizational permissions |
| ABAC | Attributes and policies | Context-aware authorization |
| ReBAC | Relationships | Resource and collaboration access |
| ACL | Resource-specific access entries | Fine-grained sharing |
| Capability | Possession of an access capability | Delegated access |

### 🖆 Choosing the Right Model

The appropriate permission model depends on the application's requirements.

| Requirement | Suitable Model |
|---|---|
| Simple organizational permissions | RBAC |
| Context-dependent access | ABAC |
| Classified information | MAC |
| User-managed resource sharing | DAC or ACL |
| Collaborative project access | ReBAC |
| Temporary delegated access | Capability-based |
| Enterprise role administration | RBAC |
| Complex organizational relationships | ReBAC |
| Fine-grained resource permissions | ACL or ABAC |

These are common starting points rather than exclusive choices.

A real application may combine several models.

# 🗁 Permission Matrices

### 🖆 What Is a Permission Matrix?

A permission matrix represents authorization relationships between subjects and resources.

Rows represent subjects, columns represent resources or operations, and cells represent allowed permissions.

Example:

| User | Read | Create | Update | Delete | Publish |
|---|---|---|---|---|---|
| Administrator | Yes | Yes | Yes | Yes | Yes |
| Editor | Yes | Yes | Yes | No | Yes |
| Author | Yes | Yes | Own only | No | No |
| Viewer | Yes | No | No | No | No |

Permission matrices help architects visualize access requirements before implementing authorization logic.

### 🖆 Resource-Action Matrix

For larger applications, permissions should be defined as resource-action combinations.

Example:

```text
users.read
users.create
users.update
users.delete

documents.read
documents.create
documents.update
documents.delete

payments.read
payments.create
payments.approve
payments.cancel
```

This provides a consistent permission vocabulary.

### 🖆 Deny by Default

A secure authorization system should reject operations unless an applicable policy explicitly permits them.

```javascript
function hasPermission(userPermissions, requiredPermission) {
  return userPermissions.includes(requiredPermission);
}
```

Unknown or missing permissions must not result in implicit access.

# 🗁 Combining Permission Models

### 🖆 Hybrid Authorization Architecture

Modern applications frequently combine multiple authorization models.

For example:

* RBAC determines general capabilities.
* ABAC evaluates contextual conditions.
* ReBAC checks resource relationships.
* ACLs support explicit resource sharing.
* Capabilities provide temporary delegated access.

```mermaid id="n9z3bf"
flowchart TD
    A["Authenticated Subject"] --> B["Authorization Request"]
    B --> C["RBAC Evaluation"]
    B --> D["ABAC Evaluation"]
    B --> E["ReBAC Evaluation"]
    B --> F["ACL Evaluation"]
    B --> G["Capability Validation"]
    C --> H["Policy Decision"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I{"Final Decision"}
    I -->|Permit| J["Execute Operation"]
    I -->|Deny| K["Reject Operation"]
```

Not every application needs all these models.

The authorization architecture should use only the models necessary to express the application's actual access requirements.

### 🖆 Example: Enterprise Document Platform

A document platform may use:

**RBAC**

Determines whether a user can generally read, create, or manage documents.

**ABAC**

Ensures the user's department and clearance satisfy document classification requirements.

**ReBAC**

Checks whether the user belongs to the project associated with the document.

**ACL**

Allows a document owner to share a specific document with another employee.

**Capability**

Provides a temporary restricted download link.

The combined design supports organizational permissions, contextual rules, collaboration, and controlled delegation.

# 🗁 Permission Model Implementation Architecture

### 🖆 Authorization Service

A dedicated authorization service centralizes policy evaluation.

Example architecture:

```mermaid id="l8d2vk"
flowchart TD
    A["Browser or API Client"] --> B["API Gateway"]
    B --> C["Authentication Service"]
    C --> D["Application Service"]
    D --> E["Authorization Service"]
    E --> F["RBAC Repository"]
    E --> G["ABAC Policy Engine"]
    E --> H["Relationship Store"]
    E --> I["ACL Repository"]
    E --> J["Capability Validator"]
    E --> K{"Authorization Result"}
    K -->|Permit| L["Protected Operation"]
    K -->|Deny| M["Access Rejected"]
```

### 🖆 Centralized vs Distributed Authorization

**Centralized authorization**

A shared authorization service evaluates access decisions for multiple applications.

Advantages:

* Consistent policy enforcement.
* Centralized auditing.
* Reusable policies.
* Easier policy administration.

Limitations:

* Additional network dependency.
* Potential latency.
* Availability requirements.
* Service integration complexity.

**Distributed authorization**

Applications evaluate policies locally.

Advantages:

* Lower network dependency.
* Potentially faster decisions.
* Easier local integration.

Limitations:

* Policy duplication.
* Inconsistent implementations.
* More difficult centralized auditing.
* Policy synchronization challenges.

A hybrid approach can distribute policy enforcement while maintaining centrally managed policies.

# 🗁 Authorization Security Challenges

### 🖆 Broken Access Control

Broken Access Control occurs when an application fails to enforce the intended authorization rules.

Examples:

* Users access another user's records.
* Ordinary users invoke administrative endpoints.
* Unauthorized users modify sensitive resources.
* Tenant boundaries are bypassed.
* Hidden frontend controls are mistaken for security controls.

Prevention:

* Enforce authorization on every protected server-side operation.
* Validate resource ownership.
* Apply tenant isolation.
* Test direct API access.
* Review authorization policies regularly.

### 🖆 Insecure Direct Object Reference

An Insecure Direct Object Reference (IDOR) occurs when an application exposes a resource identifier but fails to verify whether the requesting user is authorized to access that resource.

Example:

```text id="5r5y7q"
GET /api/invoices/1001
GET /api/invoices/1002
```

Changing an identifier must not automatically grant access to another user's invoice.

Prevention:

* Check resource ownership.
* Evaluate applicable permissions.
* Scope database queries to the authorized user or tenant.
* Avoid relying on unguessable IDs as the only protection.

### 🖆 Privilege Escalation

Privilege escalation occurs when a user obtains permissions beyond those intended.

Common causes:

* Incorrect role assignments.
* Excessive permissions.
* Weak administrative checks.
* Insecure permission updates.
* Incorrect policy inheritance.
* Trusting client-supplied roles.

Prevention:

* Enforce least privilege.
* Restrict role administration.
* Audit permission changes.
* Validate effective permissions.
* Test privilege boundaries.

### 🖆 Authorization Caching Problems

Caching authorization decisions can improve performance but may preserve outdated permissions.

For example, a user may retain cached administrator access after an administrator revokes the role.

Prevention:

* Define cache expiration.
* Invalidate cached decisions after permission changes.
* Include relevant subject and resource versions in cache keys.
* Avoid caching highly sensitive decisions without a clear revocation strategy.

# 🗁 Permission Model Best Practices

### 🖆 Design Principles

* Follow the principle of least privilege.
* Use default-deny authorization.
* Separate authentication from authorization.
* Choose models based on actual access requirements.
* Keep permission definitions understandable.
* Avoid unnecessary authorization complexity.
* Document policy behavior.

### 🖆 Implementation Principles

* Enforce permissions on the backend.
* Validate subject and resource attributes.
* Protect tenant boundaries.
* Check resource ownership.
* Validate delegated capabilities.
* Centralize shared authorization logic where appropriate.
* Avoid relying on frontend visibility controls.

### 🖆 Operational Security

* Audit role and permission changes.
* Review access assignments regularly.
* Revoke obsolete permissions.
* Monitor denied authorization attempts.
* Test policy changes before deployment.
* Maintain policy version history.
* Monitor authorization service failures.

### 🖆 Testing

Test authorization across:

* Different user identities.
* Different roles.
* Different resource owners.
* Different tenants.
* Different security classifications.
* Different environments.
* Missing attributes.
* Expired capabilities.
* Revoked permissions.
* Conflicting policies.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a Permission Matrix

Create a permission matrix for an employee management application.

Roles:

* Administrator.
* HR Manager.
* Department Manager.
* Employee.
* Auditor.

Resources:

* User accounts.
* Employee profiles.
* Salary records.
* Attendance records.
* Audit logs.

Define which operations each role can perform.

### 🖆 Exercise: Implement RBAC and ABAC

Build an Express application using:

* RBAC for general permissions.
* ABAC for department-based restrictions.
* Resource ownership checks.
* Default-deny authorization.

Test both permitted and denied requests.

### 🖆 Exercise: Implement Resource ACLs

Create a document-sharing system.

Requirements:

* Document owner.
* Read permission.
* Write permission.
* Explicit sharing.
* Permission revocation.
* Access auditing.

### 🖆 Exercise: Implement ReBAC

Create a project collaboration application.

Requirements:

* Organization membership.
* Project membership.
* Project ownership.
* Team management.
* Document access through project relationships.

### 🖆 Exercise: Implement Temporary Capabilities

Build a temporary file-sharing mechanism.

Requirements:

* Generate unpredictable capabilities.
* Restrict access to one resource.
* Restrict allowed operations.
* Apply expiration.
* Support revocation.
* Avoid exposing internal storage paths.

### 🖆 Exercise: Build a Hybrid Authorization Service

Create a centralized authorization module.

Requirements:

* Evaluate roles.
* Evaluate attributes.
* Check resource relationships.
* Validate ACL entries.
* Validate capabilities.
* Return explicit authorization decisions.
* Record security audit events.

# 🗁 Key Takeaways

* Permission models define how access rights are assigned and enforced.
* DAC allows resource owners to manage access.
* MAC enforces centrally defined security classifications.
* RBAC grants permissions through assigned roles.
* ABAC evaluates subject, resource, action, and environment attributes.
* ReBAC evaluates relationships between subjects and resources.
* ACLs define resource-specific access entries.
* Capability-based authorization grants limited authority through possession of a capability.
* Permission matrices help document and review access requirements.
* Hybrid authorization systems combine models to support complex applications.
* Every protected operation requires server-side authorization.
* Least privilege and default deny are fundamental authorization principles.

**The central principle:** Select an authorization model that accurately represents how access should work in your application. Combine models when necessary, but keep every permission decision explicit, enforceable, testable, and auditable.
