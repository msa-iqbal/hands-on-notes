# Attribute-Based Access Control (ABAC)

Attribute-Based Access Control (ABAC) is an authorization model that determines whether an operation is permitted by evaluating attributes associated with the user, resource, requested action, and operating environment.

Unlike traditional Role-Based Access Control (RBAC), which primarily grants permissions through assigned roles, ABAC evaluates contextual information when making authorization decisions.

For example, an application may allow an employee to access a confidential document only when:

* The employee belongs to the Finance department.
* The document belongs to the Finance department.
* The employee has the required clearance level.
* The request originates from an approved device.
* The access request occurs within an allowed time window.

ABAC provides flexible, fine-grained authorization for applications with complex access requirements.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Attribute-Based Access Control is.
* How ABAC differs from RBAC.
* The four primary attribute categories.
* ABAC policy evaluation.
* Policy Decision Points and Policy Enforcement Points.
* Attribute sources and trust.
* Policy languages and rule structures.
* ABAC database design.
* ABAC implementation in Node.js and Express.
* ABAC security challenges and best practices.

# 🗁 Understanding ABAC

### 🖆 What Is Attribute-Based Access Control?

ABAC is an authorization model that evaluates attributes and policies to determine whether a subject can perform an action on a resource under specific conditions.

A simplified authorization decision can be represented as:

```text id="s2n9ar"
Subject Attributes
       |
       |
Resource Attributes
       |
       |
Action Attributes
       |
       |
Environment Attributes
       |
       v
   Policy Evaluation
       |
       v
 Permit / Deny
```

Example:

```text id="9mk5dx"
Subject:
    Department = Finance
    Clearance = Confidential

Resource:
    Department = Finance
    Classification = Confidential

Action:
    Read

Environment:
    Device = Managed
    Network = Corporate

Decision:
    Permit
```

If one or more required conditions are not satisfied, the policy may deny access.

### 🖆 Why ABAC Is Important

Modern applications often require more than static role assignments.

Consider a healthcare application:

* Doctors can access records of patients under their care.
* Nurses can access records associated with their assigned units.
* Administrators can manage application configuration.
* Emergency access may require additional justification.
* Sensitive records may require stronger authentication.

Representing every combination through roles can produce an unnecessarily large role structure.

ABAC provides contextual authorization through reusable policies.

Benefits include:

* Fine-grained access control.
* Context-aware authorization.
* Flexible policy definitions.
* Reduced role proliferation.
* Support for complex business rules.
* Better resource-level access decisions.
* Integration with identity and device information.

# 🗁 ABAC Core Components

### 🖆 Subject Attributes

A subject is the entity requesting access.

Usually, the subject is an authenticated user or service identity.

Subject attributes describe the requesting entity.

Examples:

| Attribute | Example |
|---|---|
| User ID | `user-123` |
| Department | `finance` |
| Job title | `accountant` |
| Clearance level | `confidential` |
| Employment status | `active` |
| Organization | `company-a` |
| Authentication level | `strong` |

Subject attributes should come from trusted identity or application sources.

### 🖆 Resource Attributes

A resource is the object or information that the subject wants to access.

Examples:

* Document.
* Database record.
* API endpoint.
* Financial transaction.
* Customer account.
* Project.
* Healthcare record.

Resource attributes describe the resource.

| Attribute | Example |
|---|---|
| Resource ID | `document-456` |
| Owner ID | `user-123` |
| Department | `finance` |
| Classification | `confidential` |
| Tenant ID | `tenant-001` |
| Status | `approved` |

Resource attributes are often retrieved from the database or resource metadata service.

### 🖆 Action Attributes

An action describes the operation requested by the subject.

Examples:

* Read.
* Create.
* Update.
* Delete.
* Approve.
* Publish.
* Download.
* Export.

An action should represent the actual operation being performed, not merely the URL or HTTP method.

For example, two endpoints using `POST` may represent completely different operations:

```text id="p83lkv"
POST /documents
    Action: document.create

POST /payments/123/approve
    Action: payment.approve
```

### 🖆 Environment Attributes

Environment attributes describe the context in which the access request occurs.

Examples:

| Attribute | Example |
|---|---|
| Current time | `10:30 AM` |
| Network | `corporate` |
| Device status | `managed` |
| Risk level | `low` |
| Request location | `approved-region` |
| Authentication freshness | `recent` |
| Connection security | `HTTPS` |

Environment attributes are useful for evaluating conditions that change over time.

They must be obtained from reliable sources rather than blindly trusting client-supplied values.

# 🗁 ABAC Authorization Model

### 🖆 Four Attribute Categories

ABAC evaluates four primary attribute categories:

```mermaid id="p3wqcu"
flowchart TD
    S["Subject Attributes"] --> P["ABAC Policy Engine"]
    R["Resource Attributes"] --> P
    A["Action Attributes"] --> P
    E["Environment Attributes"] --> P
    P --> D{"Authorization Decision"}
    D -->|Permit| X["Allow Operation"]
    D -->|Deny| Y["Reject Operation"]
```

Each category contributes information to the authorization decision.

### 🖆 Policy-Based Decision

An ABAC policy defines the conditions under which access is permitted or denied.

Example:

```text id="xm4k5y"
PERMIT access when:

Subject.department == Resource.department

AND

Subject.clearance >= Resource.classification

AND

Subject.status == "active"

AND

Environment.deviceManaged == true
```

This policy allows access only when the subject, resource, and environment satisfy all required conditions.

### 🖆 Formal ABAC Representation

A simplified authorization function can be represented as:

\[
Decision = Policy(S, R, A, E)
\]

Where:

* \(S\) represents subject attributes.
* \(R\) represents resource attributes.
* \(A\) represents action attributes.
* \(E\) represents environment attributes.

The result may be:

\[
Decision \in \{Permit, Deny\}
\]

Real policy engines may also return additional outcomes, such as NotApplicable or Indeterminate.

### 🖆 ABAC vs RBAC

| Feature | RBAC | ABAC |
|---|---|---|
| Primary basis | Assigned roles | Attributes and policies |
| Authorization | Role permissions | Policy evaluation |
| Context awareness | Usually limited | Built into the model |
| Resource ownership | Requires additional logic | Can be expressed in policies |
| Environmental conditions | Requires additional logic | Can be expressed in policies |
| Complexity | Often simpler | Can become complex |
| Role explosion | Possible | Can reduce reliance on numerous roles |
| Typical use | Standard organizational permissions | Fine-grained contextual access |

### 🖆 Combining RBAC and ABAC

RBAC and ABAC do not need to be mutually exclusive.

An application can use RBAC to establish general permissions and ABAC to evaluate contextual restrictions.

Example:

```text id="z0ue9m"
User Role:
    Manager

RBAC Permission:
    reports.read

ABAC Conditions:
    - Report belongs to user's department.
    - User has active employment status.
    - Device is managed.

Final Decision:
    Permit only when all required conditions pass.
```

This hybrid approach is useful for enterprise applications.

# 🗁 ABAC Policy Architecture

### 🖆 Policy Administration Point

The Policy Administration Point (PAP) is responsible for creating, managing, and maintaining authorization policies.

Typical responsibilities:

* Create policies.
* Update policies.
* Publish approved policies.
* Manage policy versions.
* Control policy administration access.

### 🖆 Policy Decision Point

The Policy Decision Point (PDP) evaluates authorization requests against applicable policies.

It determines whether an operation should be permitted or denied.

The PDP may retrieve additional attributes and evaluate multiple policies before returning a decision.

### 🖆 Policy Enforcement Point

The Policy Enforcement Point (PEP) intercepts access requests and enforces the decision returned by the PDP.

Examples:

* Express middleware.
* API gateway.
* Application service layer.
* Database access gateway.

The PEP must ensure that a denied request cannot continue to the protected operation.

### 🖆 Policy Information Point

The Policy Information Point (PIP) provides attributes required by the policy engine.

Examples:

* User directory.
* Database.
* Device management service.
* Organization service.
* Risk assessment service.
* Resource metadata service.

### 🖆 ABAC Architecture Diagram

```mermaid id="n1w8pr"
flowchart TD
    U["User or Service"] --> PEP["Policy Enforcement Point"]
    PEP --> PDP["Policy Decision Point"]
    PDP --> PAP["Policy Administration Point"]
    PDP --> PIP["Policy Information Point"]
    PIP --> ID["Identity Provider"]
    PIP --> DB["Resource Database"]
    PIP --> ENV["Environment Information"]
    PDP --> D{"Policy Decision"}
    D -->|Permit| PEP
    D -->|Deny| PEP
    PEP -->|Allowed| APP["Protected Application Operation"]
    PEP -->|Denied| REJ["Reject Request"]
```

The PAP and PIP are logical components. They may be implemented as separate services or combined within a larger authorization platform.

# 🗁 ABAC Policy Design

### 🖆 Policy Structure

A policy typically defines:

* Policy identifier.
* Description.
* Applicable subjects.
* Target resources.
* Allowed actions.
* Environmental conditions.
* Effect.
* Priority or combining behavior.
* Version.
* Lifecycle status.

Example:

```json id="d8bq7p"
{
  "id": "finance-document-read",
  "description": "Allow finance employees to read finance documents",
  "effect": "permit",
  "conditions": {
    "subject.department": "finance",
    "resource.department": "finance",
    "action": "read",
    "subject.status": "active"
  }
}
```

This is an illustrative policy representation, not a standardized ABAC policy language.

### 🖆 Attribute Comparison

A policy can compare subject and resource attributes.

Example:

```javascript id="1ycr22"
const isSameDepartment =
  subject.department === resource.department;
```

This allows a policy to express department-based access without creating a separate role for every department.

### 🖆 Numeric Attribute Comparison

Policies may compare numeric attributes.

Example:

```javascript id="2g7wex"
const hasRequiredClearance =
  subject.clearanceLevel >= resource.classificationLevel;
```

Both attributes must use a consistent, well-defined ordering.

Do not compare arbitrary strings as security levels without defining their semantics.

### 🖆 Time-Based Conditions

A policy may restrict access according to the current time.

Example:

```javascript id="n6qkz4"
function isWithinWorkingHours(date) {
  const hour = date.getHours();

  return hour >= 9 && hour < 17;
}
```

The application must define the correct timezone and business calendar.

For distributed applications, avoid relying on inconsistent server-local time settings.

### 🖆 Environment-Based Conditions

An environment condition may require a managed device.

Example:

```javascript id="0p2qxr"
const deviceIsTrusted =
  environment.deviceManaged === true;
```

The device-management assertion must come from a trusted device-management or identity system.

A client-provided field such as:

```json id="h4u3qt"
{
  "deviceManaged": true
}
```

must not be accepted as authoritative merely because the browser submitted it.

# 🗁 ABAC Policy Evaluation

### 🖆 Authorization Request

An authorization request contains the information needed to evaluate a policy.

Example:

```json id="n4b4yf"
{
  "subject": {
    "id": "user-123",
    "department": "finance",
    "clearanceLevel": 3,
    "status": "active"
  },
  "resource": {
    "id": "document-456",
    "department": "finance",
    "classificationLevel": 2
  },
  "action": "read",
  "environment": {
    "deviceManaged": true,
    "riskLevel": "low"
  }
}
```

The subject and resource attributes should be loaded or verified through trusted application services.

### 🖆 Policy Evaluation Process

```mermaid id="u2ax7c"
sequenceDiagram
    participant U as User
    participant PEP as Enforcement Point
    participant PDP as Decision Point
    participant PIP as Information Point
    participant DB as Data Sources

    U->>PEP: Request resource operation
    PEP->>PDP: Authorization request
    PDP->>PIP: Request required attributes
    PIP->>DB: Retrieve trusted attributes
    DB-->>PIP: Attribute values
    PIP-->>PDP: Subject, resource and environment attributes
    PDP->>PDP: Evaluate applicable policies
    PDP-->>PEP: Permit or Deny
    alt Permit
        PEP-->>U: Execute authorized operation
    else Deny
        PEP-->>U: Reject request
    end
```

### 🖆 Policy Combining Algorithms

An application may have multiple applicable policies.

A combining algorithm defines how their results are interpreted.

Common strategies include:

**Deny-overrides**

A denial takes precedence over applicable permits.

**Permit-overrides**

A permit takes precedence over applicable denials.

**First-applicable**

The first applicable policy determines the result.

**Only-one-applicable**

The evaluation expects exactly one applicable policy.

The selected algorithm must match the application's security requirements.

For sensitive operations, a conservative default-deny design is generally appropriate.

### 🖆 Default Deny

Default deny means access is rejected unless an applicable policy explicitly permits the requested operation.

Example:

```javascript id="c2s0bb"
function authorize(decision) {
  if (decision === "Permit") {
    return true;
  }

  return false;
}
```

Unknown, missing, or invalid policy outcomes should not accidentally grant access.

# 🗁 ABAC Policy Languages and Standards

### 🖆 XACML

eXtensible Access Control Markup Language (XACML) is a standardized policy language and authorization architecture.

It supports:

* Policy definitions.
* Attribute-based conditions.
* Policy evaluation.
* Policy combining algorithms.
* Authorization requests and responses.

XACML is useful for complex enterprise authorization environments.

### 🖆 Rego and Open Policy Agent

Open Policy Agent (OPA) is a general-purpose policy engine.

It uses Rego as its policy language.

OPA can evaluate authorization policies independently of application business logic.

Example Rego policy:

```rego
package application.authz

default allow := false

allow if {
    input.subject.department == input.resource.department
    input.subject.status == "active"
    input.action == "read"
}
```

This policy permits access only when the department, account status, and requested action satisfy the conditions.

An application can send structured input to OPA and enforce the returned decision.

### 🖆 Example Policy Input

```json id="3m4x1a"
{
  "subject": {
    "department": "finance",
    "status": "active"
  },
  "resource": {
    "department": "finance"
  },
  "action": "read"
}
```

The policy evaluates the supplied attributes and returns an authorization result.

The application remains responsible for ensuring that the input attributes are trustworthy.

# 🗁 Implementing ABAC in Node.js and Express

### 🖆 Project Structure

A simple ABAC implementation might use:

```text id="z6r3vt"
src/
├── auth/
│   └── authentication.middleware.js
├── authorization/
│   ├── policy.engine.js
│   ├── policy.repository.js
│   ├── attribute.service.js
│   └── authorization.middleware.js
├── resources/
│   ├── document.repository.js
│   └── document.service.js
├── routes/
│   └── document.routes.js
└── app.js
```

Responsibilities:

* Authentication middleware establishes the subject identity.
* Attribute service retrieves trusted attributes.
* Policy engine evaluates access rules.
* Authorization middleware enforces decisions.
* Resource service performs the protected operation.

### 🖆 Define an Authorization Request

A policy evaluation request can be represented as:

```javascript id="i3mtj6"
const request = {
  subject: {
    id: user.id,
    department: user.department,
    clearanceLevel: user.clearanceLevel,
    status: user.status
  },

  resource: {
    id: document.id,
    department: document.department,
    classificationLevel: document.classificationLevel
  },

  action: "read",

  environment: {
    deviceManaged: trustedDevice.isManaged,
    riskLevel: riskAssessment.level
  }
};
```

All security-sensitive attributes should come from trusted sources.

### 🖆 Create a Simple Policy Engine

A basic policy evaluator:

```javascript id="5d1l7w"
function evaluateDocumentReadPolicy(input) {
  const {
    subject,
    resource,
    action,
    environment
  } = input;

  if (subject.status !== "active") {
    return "Deny";
  }

  if (action !== "read") {
    return "Deny";
  }

  if (subject.department !== resource.department) {
    return "Deny";
  }

  if (
    subject.clearanceLevel <
    resource.classificationLevel
  ) {
    return "Deny";
  }

  if (!environment.deviceManaged) {
    return "Deny";
  }

  return "Permit";
}
```

This is a teaching example for a small, fixed policy.

Complex or externally managed policies should use a maintained policy engine rather than accumulating custom conditional logic.

### 🖆 Authorization Middleware

A simplified Express middleware:

```javascript id="r2nyjm"
function requireDocumentAccess(action) {
  return async (req, res, next) => {
    try {
      const subject = req.user;

      if (!subject) {
        return res.status(401).json({
          message: "Authentication required"
        });
      }

      const resource =
        await documentRepository.findById(
          req.params.id
        );

      if (!resource) {
        return res.status(404).json({
          message: "Document not found"
        });
      }

      const environment =
        await attributeService.getEnvironment(req);

      const decision = evaluateDocumentReadPolicy({
        subject,
        resource,
        action,
        environment
      });

      if (decision !== "Permit") {
        return res.status(403).json({
          message: "Access denied"
        });
      }

      req.authorizedResource = resource;

      next();
    } catch (error) {
      next(error);
    }
  };
}
```

Usage:

```javascript id="r8r4s1"
app.get(
  "/documents/:id",
  requireAuthentication,
  requireDocumentAccess("read"),
  getDocument
);
```

This example illustrates the enforcement flow. A production implementation should define policies per action, use trusted attribute sources, handle policy-engine failures safely, and ensure the resource cannot change between authorization and execution in a way that invalidates the decision.

### 🖆 Avoid Trusting Client Attributes

Never accept sensitive authorization attributes directly from request bodies without verification.

Unsafe example:

```javascript id="v2j0mx"
const subject = {
  department: req.body.department,
  clearanceLevel: req.body.clearanceLevel
};
```

A client could manipulate these values.

Instead, retrieve the subject's authoritative attributes from a trusted identity or application data source.

```javascript id="u5v1kt"
const subject = await userRepository.findById(
  req.user.id
);
```

Likewise, resource attributes should be retrieved from the authoritative resource record.

# 🗁 ABAC Database Design

### 🖆 Attribute Storage

ABAC attributes may be stored in:

* User tables.
* Resource tables.
* Organization directories.
* Device-management systems.
* External identity providers.
* Dedicated attribute repositories.

Example user table:

```sql id="7d1z7v"
ALTER TABLE users
ADD COLUMN department VARCHAR(100),
ADD COLUMN clearance_level INTEGER,
ADD COLUMN employment_status VARCHAR(30);
```

Example document table:

```sql id="3z5dka"
ALTER TABLE documents
ADD COLUMN department VARCHAR(100),
ADD COLUMN classification_level INTEGER;
```

### 🖆 Policy Storage

Policies may be stored as version-controlled files or managed in a database.

A simplified policy table:

```sql id="w4d4mb"
CREATE TABLE authorization_policies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(150) NOT NULL UNIQUE,
    description TEXT,
    policy_document JSONB NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

This is an illustrative schema. Policy documents should be validated against an approved schema and restricted to authorized administrators.

### 🖆 Attribute Freshness

Authorization decisions are only as reliable as their input attributes.

For example, an employee's department may change.

If the authorization system continues using an outdated department value, it may grant access that should have been removed.

Best practices:

* Define authoritative sources.
* Track attribute update times.
* Invalidate stale caches.
* Define maximum acceptable attribute age.
* Revalidate high-risk attributes.
* Fail closed when required attributes cannot be verified.

# 🗁 ABAC Security Challenges

### 🖆 Attribute Spoofing

Attribute spoofing occurs when an attacker manipulates an attribute to satisfy a policy.

Example:

```text id="a5w6vg"
Expected:
    department = finance

Attacker-controlled:
    department = finance

Result:
    Incorrect Permit
```

Prevention:

* Use trusted identity sources.
* Validate resource metadata.
* Never trust arbitrary client attributes.
* Protect attribute update endpoints.
* Audit changes to sensitive attributes.

### 🖆 Stale Attributes

Stale attributes are outdated values used during policy evaluation.

Examples:

* A former employee remains marked active.
* A user retains an old department.
* A device is no longer managed.
* A document's classification changes.

Prevention:

* Synchronize authoritative data.
* Set cache expiration.
* Revalidate critical attributes.
* Define attribute freshness requirements.

### 🖆 Policy Misconfiguration

Incorrect policy conditions can grant excessive permissions.

Examples:

* Using OR where AND is required.
* Comparing the wrong attributes.
* Forgetting account-status checks.
* Applying an overly broad permit rule.
* Misconfiguring policy combining behavior.

Prevention:

* Review policies.
* Use automated tests.
* Require approval for high-risk policy changes.
* Maintain version history.
* Use default deny.

### 🖆 Policy Evaluation Failure

An authorization engine may become unavailable or return an invalid result.

For sensitive operations, the application should not interpret an error as permission.

Recommended behavior:

```text id="u6u5ap"
Policy Evaluation
       |
       v
Is Result Valid?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Apply    Deny or
Decision  Fail Safely
```

The application should log the failure without exposing sensitive internal details to clients.

### 🖆 Time-of-Check to Time-of-Use

A Time-of-Check to Time-of-Use (TOCTOU) problem occurs when a resource or relevant attribute changes between authorization and execution.

Example:

1. The application checks whether a document belongs to Finance.
2. Another operation changes its department.
3. The original request continues using outdated authorization information.

Prevention:

* Use transactions where appropriate.
* Revalidate critical conditions.
* Perform authorization close to the protected operation.
* Use consistent resource versions.
* Design atomic authorization and update workflows.

# 🗁 ABAC Best Practices

### 🖆 Attribute Management

* Identify authoritative attribute sources.
* Define attribute types and semantics.
* Validate attribute values.
* Protect sensitive attributes.
* Track attribute freshness.
* Avoid trusting client-controlled values.
* Apply tenant boundaries consistently.

### 🖆 Policy Design

* Keep policies understandable.
* Use default deny.
* Separate policy definitions from business logic.
* Define clear policy-combining behavior.
* Avoid conflicting policies.
* Version and review policy changes.
* Use a maintained policy engine for complex requirements.

### 🖆 Enforcement

* Enforce policies on the server.
* Evaluate every protected operation.
* Use trusted subject and resource attributes.
* Handle policy failures securely.
* Avoid authorization decisions based solely on frontend state.
* Revalidate critical attributes before sensitive operations.

### 🖆 Performance

* Cache carefully.
* Define cache expiration.
* Invalidate decisions when relevant attributes change.
* Avoid unnecessary attribute lookups.
* Monitor policy evaluation latency.
* Use efficient policy structures.
* Avoid unbounded policy complexity.

### 🖆 Testing and Auditing

* Test permit and deny cases.
* Test missing attributes.
* Test stale attributes.
* Test conflicting policies.
* Test tenant isolation.
* Test policy-engine failures.
* Record policy decisions.
* Audit sensitive policy changes.

# 🗁 Practical Exercises

### 🖆 Exercise: Design an ABAC Policy

Design an authorization policy for an enterprise document management system.

Requirements:

* Department matching.
* Clearance-level validation.
* Active employment status.
* Resource classification.
* Managed-device requirement.

Create policies for reading, updating, and deleting documents.

### 🖆 Exercise: Implement a Policy Engine

Build a simple policy evaluator in Node.js.

Requirements:

* Subject attributes.
* Resource attributes.
* Action attributes.
* Environment attributes.
* Permit and deny decisions.
* Default-deny behavior.

### 🖆 Exercise: Integrate Open Policy Agent

Create an OPA policy using Rego.

Requirements:

* Define authorization input.
* Write a department-based policy.
* Add clearance-level validation.
* Add an environment condition.
* Test permit and deny cases.
* Integrate policy evaluation with an Express application.

### 🖆 Exercise: Implement Attribute Validation

Build an attribute service.

Requirements:

* Load user attributes from a trusted database.
* Load resource attributes from authoritative records.
* Retrieve environment information.
* Validate required attributes.
* Reject missing or invalid security attributes.

### 🖆 Exercise: Implement Policy Auditing

Create an authorization audit system.

Record:

* Subject identifier.
* Resource identifier.
* Requested action.
* Policy identifier and version.
* Decision.
* Timestamp.
* Correlation identifier.
* Reason code.

Avoid logging unnecessary sensitive attribute values or secrets.

# 🗁 Key Takeaways

* ABAC makes authorization decisions using attributes and policies.
* The four primary attribute categories are subject, resource, action, and environment.
* Policies define the conditions under which access is allowed or denied.
* The PDP evaluates policies, while the PEP enforces the decision.
* The PIP supplies trusted attributes, and the PAP manages policies.
* ABAC supports fine-grained, context-aware authorization.
* RBAC and ABAC can work together.
* Attribute integrity and freshness are essential.
* Policy failures and missing security attributes should not accidentally grant access.
* Policy testing, versioning, auditing, and monitoring are essential for reliable ABAC.

**The central principle:** Make authorization decisions using trusted attributes and explicit policies. Evaluate the actual subject, resource, action, and environment rather than relying on a role name alone.
