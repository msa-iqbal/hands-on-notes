# Authentication and Authorization

Authentication and authorization are two fundamental security mechanisms used to protect applications, APIs, databases, and digital resources.

Although they are closely related, they solve different security problems:

* **Authentication (AuthN):** Verifies the identity of a user, application, or service.
* **Authorization (AuthZ):** Determines what an authenticated identity is allowed to access or perform.

For example, when a user logs into an application, authentication verifies their identity. When that user attempts to access an administrative dashboard, authorization determines whether they have the required permissions.

A secure application must implement both mechanisms correctly. Successful authentication must never automatically imply unrestricted access.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* The difference between authentication and authorization.
* How authentication and authorization work together.
* Common authentication factors and methods.
* Identity, roles, permissions, and policies.
* Authentication and authorization workflows.
* Common security vulnerabilities.
* How to implement centralized access control.
* How to secure authentication and authorization in web applications and APIs.

# 🗁 Authentication Fundamentals

### 🖆 What Is Authentication?

Authentication is the process of verifying that an entity is who or what it claims to be.

An entity may be:

* A human user.
* An application.
* A backend service.
* A device.
* An automated process.

Authentication establishes an identity that can subsequently be used for access-control decisions.

For example:

```text
User enters credentials
        |
        v
Application receives credentials
        |
        v
Authentication system verifies them
        |
        v
Identity is established
        |
        v
Application creates an authenticated session
```

### 🖆 Authentication Factors

Authentication factors are commonly divided into three categories.

| Factor | Description | Examples |
|---|---|---|
| Knowledge | Something the user knows | Password, PIN |
| Possession | Something the user has | Security key, authenticator device |
| Inherence | Something the user is | Fingerprint, facial recognition |

Using two or more independent factor categories is called Multi-Factor Authentication (MFA).

Using two passwords does not constitute MFA because both are knowledge factors.

### 🖆 Authentication vs Identification

Identification is the process of claiming an identity.

Authentication verifies that claim.

Example:

```text
Identification:
"I am user@example.com."

Authentication:
"Prove that you control the account."
```

A username or email address identifies an account, but does not prove ownership of that account.

### 🖆 Authentication vs Authorization

| Aspect | Authentication | Authorization |
|---|---|---|
| Main question | Who are you? | What can you do? |
| Purpose | Verify identity | Control access |
| Input | Credentials or identity proof | Identity, permissions, policies |
| Result | Authenticated identity | Allow or deny decision |
| Typical mechanisms | Passwords, MFA, passkeys | RBAC, ABAC, ACL |
| Failure response | Usually 401 | Usually 403 |

Authentication generally occurs before authorization, although systems may perform preliminary access checks before a complete authentication workflow.

# 🗁 Authentication Architecture

### 🖆 Authentication Components

A typical authentication system contains several components.

| Component | Responsibility |
|---|---|
| User | Initiates authentication |
| Client | Collects and submits authentication information |
| Authentication endpoint | Receives authentication requests |
| Identity provider | Verifies identity |
| Credential store | Stores credential verifiers or references |
| Session manager | Creates and manages authenticated sessions |
| Token issuer | Issues authentication or access tokens |
| Resource server | Protects application resources |

### 🖆 Authentication Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant A as Authentication Server
    participant D as Credential Store
    participant S as Session Manager

    U->>C: Enter credentials
    C->>A: Submit authentication request
    A->>D: Retrieve credential verifier
    D-->>A: Return stored verifier
    A->>A: Verify credentials
    alt Authentication successful
        A->>S: Create authenticated session
        S-->>A: Session identifier
        A-->>C: Set session cookie
        C-->>U: Authentication successful
    else Authentication failed
        A-->>C: Authentication failure
        C-->>U: Show generic error
    end
```

### 🖆 Identity Provider

An Identity Provider (IdP) is a system responsible for authenticating identities and providing identity-related information to other applications.

Examples include:

* An organization's centralized identity service.
* A dedicated authentication platform.
* An OpenID Connect provider.
* An enterprise identity management system.

An application can delegate authentication to an IdP instead of implementing every authentication capability independently.

### 🖆 Authentication Context

An authenticated identity may contain information such as:

```json
{
  "id": "user_104",
  "email": "user@example.com",
  "authenticated": true,
  "authenticationMethod": "password+mfa",
  "authenticatedAt": "2026-12-03T06:00:00Z"
}
```

This is illustrative application data, not a universal authentication-token format.

Authentication context can help applications enforce additional requirements, such as recent authentication for sensitive operations.

# 🗁 Authentication Methods

### 🖆 Password-Based Authentication

Password-based authentication verifies an identity using a secret known to the user.

Typical workflow:

1. The user submits an identifier and password.
2. The application retrieves the stored password verifier.
3. The password-hashing algorithm verifies the submitted password.
4. The application establishes an authenticated session if verification succeeds.

Passwords must never be stored in plaintext.

Use an established password-hashing algorithm such as Argon2id, bcrypt, or scrypt.

### 🖆 Multi-Factor Authentication

MFA requires two or more independent authentication factors.

Example:

```text
Password
   +
Authenticator-generated code
   |
   v
Authentication successful
```

Common MFA methods include:

* Time-based one-time passwords (TOTP).
* Hardware security keys.
* WebAuthn authentication.
* Passkeys.
* Push-based authentication.

Prefer phishing-resistant authentication methods where practical.

### 🖆 Passwordless Authentication

Passwordless authentication allows users to authenticate without entering a traditional password.

Examples include:

* Passkeys.
* WebAuthn security keys.
* Device-based cryptographic authentication.
* Certain email-based magic-link workflows.

Passwordless authentication is not automatically phishing-resistant. Its security depends on the protocol and implementation.

### 🖆 Certificate-Based Authentication

Certificate-based authentication uses cryptographic certificates to establish the identity of a client or service.

It is commonly used in:

* Enterprise environments.
* Mutual TLS.
* Service-to-service communication.
* Managed device authentication.

### 🖆 Federated Authentication

Federated authentication allows a user to authenticate through an external identity provider and use that identity with another application.

For example:

```text
User
 |
 v
Application
 |
 v
External Identity Provider
 |
 v
User Authentication
 |
 v
Application Receives Trusted Identity Assertion
```

Common protocols include OpenID Connect and SAML.

OAuth 2.0 is primarily an authorization framework. OpenID Connect adds an authentication layer on top of OAuth 2.0.

# 🗁 Authorization Fundamentals

### 🖆 What Is Authorization?

Authorization determines whether an authenticated identity is permitted to perform a particular action on a resource.

Examples:

* A customer can view their own profile.
* A manager can approve department requests.
* An administrator can manage application users.
* A reporting service can read selected database records.
* A document owner can download a private document.

Authorization decisions should consider the requested action and the resource being accessed, not just the user's general identity.

### 🖆 Authorization Elements

An access-control decision commonly involves:

| Element | Description |
|---|---|
| Subject | Entity requesting access |
| Resource | Object being accessed |
| Action | Operation being requested |
| Policy | Rules that determine access |
| Context | Additional environmental information |
| Decision | Permit or deny |

Example:

```text
Subject: user_104
Resource: document_501
Action: download
Policy: Owner or authorized administrator
Context: Active account
Decision: Permit
```

### 🖆 Authorization Workflow

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Authenticate Identity"]
    B --> C{"Identity Verified?"}
    C -->|No| D["401 Unauthorized"]
    C -->|Yes| E["Identify Resource"]
    E --> F["Determine Requested Action"]
    F --> G["Evaluate Access Policy"]
    G --> H{"Access Allowed?"}
    H -->|No| I["403 Forbidden"]
    H -->|Yes| J["Execute Operation"]
    J --> K["Return Response"]
```

### 🖆 Authentication Is Not Authorization

Consider a document-management system.

A user successfully logs in and receives a valid session.

The user then requests:

```http
GET /api/documents/501
```

The application must verify whether that user can access document `501`.

A valid session only establishes identity. It does not prove ownership or permission to access the requested document.

# 🗁 Access Control Models

### 🖆 Discretionary Access Control (DAC)

DAC allows resource owners or designated users to determine who can access their resources.

Examples:

* Sharing a document with another user.
* Assigning access to a shared folder.
* Granting read or write permissions to selected collaborators.

DAC is flexible but requires careful permission management.

### 🖆 Mandatory Access Control (MAC)

MAC enforces centrally defined security policies, often using classification levels and security clearances.

Example:

| Classification | Description |
|---|---|
| Public | Publicly accessible information |
| Internal | Organization-only information |
| Confidential | Restricted sensitive information |
| Secret | Highly restricted information |

Users and resources are assigned classifications, and access is determined by centrally enforced rules.

### 🖆 Role-Based Access Control (RBAC)

RBAC grants permissions through roles.

For example:

```text
Administrator
 ├── users:read
 ├── users:create
 ├── users:update
 └── users:delete

Editor
 ├── articles:read
 ├── articles:create
 └── articles:update

Viewer
 └── articles:read
```

Users receive roles, and roles receive permissions.

RBAC is suitable for applications with relatively stable organizational responsibilities.

### 🖆 Attribute-Based Access Control (ABAC)

ABAC evaluates attributes associated with the subject, resource, action, and environment.

Example policy:

```text
Allow document access when:

subject.department == resource.department
AND
subject.accountStatus == "active"
AND
action == "read"
```

ABAC is useful when access depends on dynamic context rather than only predefined roles.

### 🖆 Relationship-Based Access Control (ReBAC)

ReBAC determines access using relationships between identities and resources.

Examples:

* A user can access a document they own.
* A team member can access team resources.
* A project manager can approve project tasks.
* A family member can access a shared account.

ReBAC is useful for collaboration platforms and applications with complex ownership relationships.

# 🗁 Permissions and Roles

### 🖆 Understanding Permissions

A permission represents an allowed operation on a resource.

Examples:

```text
users:read
users:create
users:update
users:delete

documents:read
documents:create
documents:update
documents:delete
```

A permission should describe a specific capability rather than relying on broad assumptions about a user's job title.

### 🖆 Understanding Roles

A role is a named collection of permissions.

Example:

```json
{
  "name": "editor",
  "permissions": [
    "articles:read",
    "articles:create",
    "articles:update"
  ]
}
```

### 🖆 User-Role-Permission Relationship

```mermaid
flowchart TD
    U["Users"] --> UR["User Roles"]
    UR --> R["Roles"]
    R --> RP["Role Permissions"]
    RP --> P["Permissions"]
    P --> A["Application Actions"]
```

### 🖆 Role Hierarchies

Some systems use role hierarchies.

For example:

```text
Administrator
     |
     v
Manager
     |
     v
Editor
     |
     v
Viewer
```

A higher-level role may inherit permissions from lower-level roles.

Role inheritance should be explicitly defined and tested to prevent accidental privilege escalation.

# 🗁 HTTP Authentication and Authorization Responses

### 🖆 HTTP 401 Unauthorized

HTTP `401 Unauthorized` indicates that the request lacks valid authentication credentials for the requested resource.

Typical situations:

* No authentication credentials were supplied.
* A session has expired.
* A bearer token is invalid.
* Authentication failed.

A `401` response generally includes an appropriate `WWW-Authenticate` challenge when required by the authentication scheme.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
Content-Type: application/json
```

### 🖆 HTTP 403 Forbidden

HTTP `403 Forbidden` indicates that the server understood the request but refuses to authorize it.

The user may be authenticated but lack the required permission.

Example:

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json
```

### 🖆 HTTP 404 Not Found

An application may return `404 Not Found` instead of `403` when revealing the existence of a protected resource would expose sensitive information.

For example, a private document API may intentionally avoid distinguishing between nonexistent documents and documents belonging to another user.

### 🖆 Response Comparison

| Status | Meaning | Example |
|---|---|---|
| 200 | Request successful | Authorized document returned |
| 401 | Authentication required or invalid | Missing or invalid credentials |
| 403 | Access denied | Authenticated user lacks permission |
| 404 | Resource not found or intentionally concealed | Unknown or hidden private resource |

# 🗁 Authentication and Authorization in Express.js

### 🖆 Authentication Middleware

Authentication middleware verifies the request's credentials and establishes the authenticated identity.

Illustrative session-based example:

```javascript
function authenticate(req, res, next) {
  const user = req.session?.user;

  if (!user) {
    return res.status(401).json({
      message: "Authentication required"
    });
  }

  req.user = user;

  next();
}
```

This assumes a correctly configured server-side session system and trusted session data.

Do not accept `req.user` identity information directly from an untrusted request body or query parameter.

### 🖆 Role-Based Authorization Middleware

```javascript
function requireRole(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        message: "Forbidden"
      });
    }

    next();
  };
}
```

Usage:

```javascript
app.get(
  "/admin/dashboard",
  authenticate,
  requireRole("admin"),
  (req, res) => {
    res.json({
      message: "Welcome to the admin dashboard"
    });
  }
);
```

### 🖆 Permission-Based Authorization Middleware

```javascript
function requirePermission(permission) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const permissions = req.user.permissions || [];

    if (!permissions.includes(permission)) {
      return res.status(403).json({
        message: "Insufficient permissions"
      });
    }

    next();
  };
}
```

Usage:

```javascript
app.get(
  "/api/users",
  authenticate,
  requirePermission("users:read"),
  getUsers
);
```

In production, permissions should come from a trusted server-side source or a securely validated identity context.

### 🖆 Resource-Level Authorization

Role checks are not sufficient for resources that have individual ownership.

Example:

```javascript
async function authorizeDocumentRead(req, res, next) {
  try {
    const document = await Document.findById(
      req.params.id
    );

    if (!document) {
      return res.status(404).json({
        message: "Document not found"
      });
    }

    const isOwner =
      document.ownerId.toString() === req.user.id;

    const isAdministrator =
      req.user.permissions.includes("documents:read:any");

    if (!isOwner && !isAdministrator) {
      return res.status(403).json({
        message: "Forbidden"
      });
    }

    req.document = document;

    next();
  } catch (error) {
    next(error);
  }
}
```

This example demonstrates resource-level access control. Production code should also handle database errors, tenant boundaries, and consistent authorization policies.

### 🖆 Centralized Access-Control Design

Avoid repeating authorization conditions throughout every route.

A centralized policy service can provide a consistent interface:

```javascript
const permissions = {
  canReadUser(user) {
    return user.permissions.includes("users:read");
  },

  canDeleteUser(user) {
    return user.permissions.includes("users:delete");
  },

  canReadDocument(user, document) {
    return (
      user.id === document.ownerId ||
      user.permissions.includes("documents:read:any")
    );
  }
};
```

Usage:

```javascript
if (!permissions.canReadDocument(req.user, document)) {
  return res.status(403).json({
    message: "Forbidden"
  });
}
```

For large systems, consider a dedicated authorization service or policy engine.

# 🗁 Authentication and Authorization in Distributed Systems

### 🖆 Service-to-Service Authentication

Backend services should authenticate one another rather than assuming that internal network traffic is automatically trustworthy.

Common mechanisms include:

* Mutual TLS.
* OAuth 2.0 client credentials.
* Workload identity.
* Short-lived service credentials.

### 🖆 Service-to-Service Authorization

Authentication identifies the calling service.

Authorization determines what that service can do.

For example:

```text
Order Service
     |
     | Authenticated request
     v
Inventory Service
     |
     | Authorization check
     v
Allow stock:read
Deny stock:admin
```

A service should not receive unrestricted access simply because it runs inside a private network.

### 🖆 Centralized Identity Management

Organizations may use a centralized identity provider for:

* User authentication.
* Single Sign-On.
* MFA.
* Account lifecycle management.
* Identity federation.
* Enterprise access policies.

Applications still need to enforce their own resource-level authorization.

### 🖆 Zero Trust Principles

Zero Trust security assumes that network location alone does not establish trust.

Important principles include:

* Verify explicitly.
* Use least-privilege access.
* Assume breach.
* Authenticate service identities.
* Evaluate authorization continuously where appropriate.
* Monitor access to sensitive resources.

# 🗁 Common Authentication Vulnerabilities

### 🖆 Weak Password Policies

Weak passwords are vulnerable to guessing and credential attacks.

Mitigation:

* Support long passwords.
* Check passwords against known compromised-password lists.
* Use secure password hashing.
* Apply appropriate rate limits.
* Support MFA or passkeys.
* Avoid unnecessary password-composition rules that reduce usability.

### 🖆 Brute-Force Attacks

Attackers may repeatedly attempt authentication using different credentials.

Mitigation:

* Rate-limit login attempts.
* Monitor repeated failures.
* Use MFA.
* Apply risk-based controls.
* Avoid permanent account lockouts that can be abused for denial of service.

### 🖆 Credential Stuffing

Credential stuffing uses username and password combinations exposed through unrelated data breaches.

Mitigation:

* MFA.
* Compromised-password screening.
* Login anomaly detection.
* Rate limiting.
* Password reuse awareness.

### 🖆 Session Hijacking

Session hijacking occurs when an attacker obtains or takes control of a valid authenticated session.

Mitigation:

* HTTPS.
* Secure and HttpOnly cookies.
* Session rotation.
* Short-lived sessions where appropriate.
* Session revocation.
* Protection against XSS and malware.
* Secure session storage.

### 🖆 Account Enumeration

Account enumeration occurs when an attacker can determine whether an account exists through differences in application responses.

Mitigation:

* Use generic authentication failure messages.
* Normalize response behavior where practical.
* Apply rate limits.
* Avoid exposing unnecessary account information.

### 🖆 Weak Account Recovery

An insecure password reset workflow may allow attackers to take over accounts.

Mitigation:

* Cryptographically random tokens.
* Short token expiration.
* Single-use tokens.
* Rate limiting.
* Secure delivery channels.
* Appropriate session invalidation.

# 🗁 Common Authorization Vulnerabilities

### 🖆 Broken Access Control

Broken access control occurs when application permission checks are missing, incomplete, or incorrectly implemented.

Examples:

* Users can access administrative endpoints.
* Users can modify another user's records.
* Private resources are accessible without authorization.
* Privileged operations do not verify permissions.

Mitigation:

* Centralize authorization.
* Apply deny-by-default rules.
* Test every sensitive operation.
* Enforce server-side checks.
* Review access policies regularly.

### 🖆 Insecure Direct Object References

IDOR occurs when a user manipulates a resource identifier and accesses an object they are not authorized to access.

Mitigation:

* Check ownership.
* Verify object-level permissions.
* Scope database queries to the authenticated user or tenant.
* Do not rely on unpredictable IDs as an authorization mechanism.

### 🖆 Privilege Escalation

Privilege escalation occurs when a user obtains permissions beyond those intended.

Examples:

* A regular user modifies their own role.
* An employee accesses administrator functionality.
* A service account gains unrestricted database privileges.

Mitigation:

* Protect role and permission changes.
* Restrict administrative operations.
* Enforce least privilege.
* Audit privileged activity.
* Require stronger authentication for sensitive actions.

### 🖆 Broken Function-Level Authorization

A user may access a function intended for another role.

For example, an ordinary user may attempt to invoke an administrative API directly.

Mitigation:

* Protect backend routes.
* Verify required permissions for every operation.
* Do not rely on frontend navigation or hidden buttons.
* Test APIs independently of the frontend.

### 🖆 Tenant Isolation Failure

In multi-tenant systems, users may access data belonging to another organization.

Mitigation:

* Derive tenant identity from a trusted authenticated context.
* Apply tenant restrictions to database queries.
* Enforce tenant-level authorization.
* Test cross-tenant access explicitly.
* Avoid trusting client-supplied tenant identifiers without verification.

# 🗁 Authentication and Authorization Best Practices

### 🖆 Authentication Checklist

* Use established authentication libraries and protocols.
* Never store plaintext passwords.
* Prefer phishing-resistant authentication where practical.
* Support MFA for sensitive accounts.
* Secure password recovery.
* Use unpredictable session identifiers.
* Rotate sessions after authentication and privilege changes.
* Protect cookies with appropriate attributes.
* Apply rate limits and abuse detection.
* Revoke compromised or expired sessions.
* Use generic authentication failure messages.

### 🖆 Authorization Checklist

* Deny access by default.
* Enforce authorization on every sensitive server-side operation.
* Verify object-level permissions.
* Apply least privilege.
* Use explicit permission definitions.
* Protect administrative endpoints.
* Prevent mass assignment of privileged fields.
* Enforce tenant isolation.
* Audit sensitive permission changes.
* Test both permitted and denied access scenarios.

### 🖆 Architecture Checklist

* Separate authentication from authorization.
* Use a trusted identity provider where appropriate.
* Centralize access-control policies.
* Define clear trust boundaries.
* Protect service-to-service communication.
* Avoid implicit trust based on network location.
* Monitor access to sensitive resources.
* Review permissions periodically.

# 🗁 Practical Exercises

### 🖆 Exercise: Build an Authentication System

Create an Express application that supports:

* User registration.
* Secure password hashing.
* Login.
* Logout.
* Session management.
* Password reset.
* MFA-ready architecture.

### 🖆 Exercise: Implement RBAC

Create the following roles:

```text
Admin
Manager
Editor
Viewer
```

Define permissions for:

* User management.
* Article management.
* Document management.
* Reporting.
* Administrative configuration.

Implement middleware that verifies role and permission requirements.

### 🖆 Exercise: Implement Resource-Level Authorization

Build a document API with:

* Document ownership.
* Read permissions.
* Update permissions.
* Delete permissions.
* Administrator overrides.

Verify that one user cannot access another user's private documents.

### 🖆 Exercise: Test Authorization Boundaries

Write tests covering:

* Unauthenticated requests.
* Authenticated requests without permissions.
* Authorized requests.
* Unauthorized resource ownership.
* Privilege escalation attempts.
* Cross-tenant access.
* Direct API calls that bypass frontend controls.

# 🗁 Key Takeaways

* Authentication verifies identity; authorization determines permitted actions.
* Authentication does not automatically grant access to every application resource.
* Authentication factors include knowledge, possession, and inherence.
* MFA requires independent authentication factor categories.
* RBAC, ABAC, DAC, MAC, and ReBAC provide different access-control models.
* Authorization should consider the subject, resource, action, and applicable context.
* HTTP 401 generally indicates missing or invalid authentication; HTTP 403 indicates denied access.
* Every sensitive operation requires server-side authorization.
* Object ownership and tenant boundaries must be verified.
* Centralized policies, least privilege, and deny-by-default improve security.
* Distributed services require both service authentication and service authorization.

**The central security principle:** Authentication establishes who is making a request. Authorization establishes what that identity is allowed to do. A secure application must verify both independently.
