# Authorization

Authorization is the security process of determining whether an authenticated identity is permitted to access a resource or perform a particular action.

While authentication establishes who an entity is, authorization determines what that entity is allowed to do.

For example, a user may successfully authenticate to an application but still be prohibited from deleting another user's account or accessing administrative settings.

Authorization is essential for protecting application resources, enforcing business rules, isolating user data, and preventing unauthorized operations.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What authorization is and how it works.
* The relationship between authentication and authorization.
* Subjects, resources, actions, and policies.
* Authorization models and enforcement mechanisms.
* Access control decisions.
* Common authorization vulnerabilities.
* Authorization in web applications and APIs.
* Practical authorization implementation strategies.

# 🗁 Understanding Authorization

### 🖆 What Is Authorization?

Authorization determines whether a subject has permission to perform an operation on a resource.

A subject may be a user, application, service, or device.

A resource may be a document, database record, API endpoint, file, or administrative function.

An action may include:

* Read.
* Create.
* Update.
* Delete.
* Execute.
* Approve.
* Publish.
* Manage.

Example:

A user may have permission to view their own profile but not another user's private information.

```text
Authenticated User
       |
       v
Requests an Operation
       |
       v
Authorization Policy Evaluation
       |
       v
Is the Operation Allowed?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Allow    Deny
Access   Access
```

### 🖆 Why Authorization Is Important

Authorization protects systems from unauthorized access and operations.

It helps applications:

* Protect sensitive information.
* Enforce user and organizational permissions.
* Restrict administrative operations.
* Isolate tenant data.
* Prevent unauthorized modifications.
* Enforce business rules.
* Control access to APIs and services.
* Support compliance and auditing.

Authentication without authorization is insufficient for applications containing protected resources.

# 🗁 Authentication vs Authorization

### 🖆 Authentication

Authentication verifies an identity.

Example:

A user provides a password and successfully completes MFA.

The application establishes that the request belongs to that authenticated user.

### 🖆 Authorization

Authorization determines what the authenticated identity can access.

Example:

The authenticated user attempts to delete an employee record.

The application checks whether the user has the required permission.

### 🖆 Comparison

| Feature | Authentication | Authorization |
|---|---|---|
| Purpose | Verify identity | Determine access rights |
| Main question | Who are you? | What can you do? |
| Input | Credentials or authentication evidence | Identity, resource, action, policy context |
| Result | Authenticated identity or failure | Allow or deny |
| Typical mechanisms | Passwords, MFA, passkeys | RBAC, ABAC, access policies |
| Execution | Usually establishes identity before protected access | Evaluated for each protected operation |

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Authentication"]
    B --> C{"Identity Verified?"}
    C -->|No| D["401 Unauthorized"]
    C -->|Yes| E["Authorization"]
    E --> F{"Permission Granted?"}
    F -->|No| G["403 Forbidden"]
    F -->|Yes| H["Perform Requested Operation"]
```

### 🖆 HTTP Status Codes

Authorization and authentication failures are commonly represented using HTTP status codes.

| Status | Meaning | Typical use |
|---|---|---|
| 401 | Unauthorized | Authentication is missing or invalid |
| 403 | Forbidden | Request is understood, but access is denied |
| 404 | Not Found | Resource does not exist or is intentionally concealed |

A `401 Unauthorized` response indicates that valid authentication credentials are required or were not accepted.

A `403 Forbidden` response indicates that the server refuses the requested operation despite understanding the request.

An application may deliberately return `404` instead of `403` when revealing resource existence would expose sensitive information.

# 🗁 Authorization Components

### 🖆 Subject

A subject is the entity requesting access to a resource.

Examples:

* Regular user.
* Administrator.
* Employee.
* Backend service.
* Automated process.

Example:

```json
{
  "subjectId": "user-1042",
  "subjectType": "user"
}
```

The subject identity should come from a trusted authentication context, not from an unverified request parameter.

### 🖆 Resource

A resource is the object or functionality that the subject wants to access.

Examples:

* User profile.
* Employee record.
* Financial report.
* Database record.
* Uploaded file.
* Administrative dashboard.

Example:

```json
{
  "resourceId": "document-501",
  "resourceType": "document"
}
```

### 🖆 Action

An action describes the operation requested against a resource.

Examples:

```text
document:read
document:create
document:update
document:delete

user:view
user:update
user:delete

report:export
system:configure
```

A useful authorization design defines actions explicitly rather than relying on vague permissions such as `access`.

### 🖆 Policy

A policy describes the conditions under which access should be granted or denied.

Example:

```text
Allow document:read when:

- The user owns the document, OR
- The user has the document:read:any permission.
```

Policies can include conditions based on identity, resource attributes, relationships, environment, or organizational rules.

### 🖆 Authorization Decision

An authorization decision is the result of evaluating a request against applicable policies.

Common results include:

* Permit.
* Deny.
* Not applicable.
* Indeterminate.

A secure system should generally deny access when authorization cannot be established reliably.

# 🗁 Authorization Architecture

### 🖆 Policy Enforcement Point

A Policy Enforcement Point (PEP) intercepts an access request and enforces the authorization decision.

Examples:

* Express middleware.
* API gateway.
* Service-level authorization middleware.
* Database row-level security.

The PEP ensures that protected operations cannot bypass access control.

### 🖆 Policy Decision Point

A Policy Decision Point (PDP) evaluates authorization policies and determines whether access should be permitted.

It may consider:

* Subject identity.
* Requested action.
* Resource attributes.
* User roles.
* Ownership relationships.
* Environmental context.

### 🖆 Policy Information Point

A Policy Information Point (PIP) provides information needed for policy evaluation.

Examples:

* User department.
* Resource owner.
* Organization membership.
* Resource classification.
* Device trust status.
* Current access context.

### 🖆 Policy Administration Point

A Policy Administration Point (PAP) manages authorization policies.

Responsibilities may include:

* Creating policies.
* Updating rules.
* Managing access requirements.
* Reviewing policy changes.
* Publishing policy configurations.

### 🖆 Authorization Architecture Diagram

```mermaid
flowchart TD
    A["User Request"] --> B["Policy Enforcement Point"]
    B --> C["Policy Decision Point"]
    C --> D["Policy Administration Point"]
    C --> E["Policy Information Point"]
    D --> C
    E --> C
    C --> F{"Decision"}
    F -->|Permit| G["Execute Operation"]
    F -->|Deny| H["Reject Operation"]
```

This architecture is useful for understanding centralized policy evaluation and enforcement. Small applications may implement these responsibilities within a single service.

# 🗁 Authorization Models

### 🖆 Discretionary Access Control

Discretionary Access Control (DAC) allows resource owners or authorized administrators to determine who can access a resource.

Example:

A document owner shares a private document with another user and grants read permission.

Characteristics:

* Resource ownership influences access.
* Permissions can be delegated.
* Access rules may vary by resource.

DAC is common in file-sharing systems and collaborative applications.

### 🖆 Mandatory Access Control

Mandatory Access Control (MAC) enforces centrally defined access policies based on security classifications and clearance levels.

Example:

```text
Security Classifications:

Public
Internal
Confidential
Secret
Top Secret
```

A subject's clearance and the resource's classification determine whether access is allowed.

Characteristics:

* Centralized policy enforcement.
* Classification-based restrictions.
* Limited user discretion.
* Common in highly regulated or classified environments.

### 🖆 Role-Based Access Control

Role-Based Access Control (RBAC) grants permissions through assigned roles.

Example:

```text
Administrator
    |
    +--> Manage Users
    +--> Manage Settings
    +--> View Reports

Editor
    |
    +--> Create Content
    +--> Update Content

Viewer
    |
    +--> Read Content
```

RBAC is useful when permissions naturally correspond to organizational responsibilities.

Detailed RBAC implementation is covered in the dedicated RBAC document.

### 🖆 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates access using attributes associated with subjects, resources, actions, and environmental context.

Example:

```text
Allow access when:

subject.department == resource.department

AND

subject.status == "active"

AND

action == "read"
```

ABAC supports dynamic policies that depend on multiple conditions.

### 🖆 Relationship-Based Access Control

Relationship-Based Access Control (ReBAC) determines access using relationships between subjects and resources.

Example:

```text
User
 |
 +--> Owns Project
 |
 +--> Member Of Team
 |
 +--> Collaborates On Document
```

A user may access a document because they belong to the project team associated with that document.

ReBAC is useful for collaborative platforms, social applications, and complex resource-sharing systems.

# 🗁 Authorization Scope

### 🖆 Global Authorization

Global authorization determines whether a subject can access application-wide functionality.

Examples:

* System administration.
* Application configuration.
* User management.
* Global reporting.

### 🖆 Resource-Level Authorization

Resource-level authorization determines whether a subject can access a specific resource.

Examples:

* Reading a particular document.
* Updating an employee record.
* Deleting a project.
* Viewing a specific invoice.

Resource-level authorization is especially important for APIs that receive resource identifiers from clients.

### 🖆 Field-Level Authorization

Field-level authorization controls access to individual fields within a resource.

Example:

A user may view an employee profile but cannot access:

* Salary.
* National identification information.
* Internal disciplinary records.

Field-level restrictions should be enforced during data retrieval or response serialization, not merely hidden in the frontend.

### 🖆 Function-Level Authorization

Function-level authorization protects application operations.

Examples:

* Creating an administrator.
* Exporting financial records.
* Approving payments.
* Changing organization settings.

A user should not gain access to a privileged operation simply by discovering its API endpoint.

### 🖆 Tenant-Level Authorization

Tenant-level authorization isolates data belonging to different organizations or customers.

Example:

```text
Tenant A
  |
  +--> Users
  +--> Projects
  +--> Documents

Tenant B
  |
  +--> Users
  +--> Projects
  +--> Documents
```

A user belonging to Tenant A must not access Tenant B's resources unless an explicitly authorized cross-tenant relationship exists.

Tenant isolation should be enforced server-side and, where appropriate, at the database level.

# 🗁 Authorization in Web Applications

### 🖆 Frontend Authorization

Frontend authorization controls which interface elements are displayed to users.

Examples:

* Hiding administrative navigation.
* Disabling restricted buttons.
* Displaying actions based on user permissions.
* Showing only accessible menu items.

Frontend authorization improves usability but is not a security boundary.

Users can modify browser state, inspect network requests, and call APIs directly.

Every protected operation must be authorized on the server.

### 🖆 Backend Authorization

Backend authorization enforces access policies before protected operations execute.

Example Express middleware:

```javascript
function requirePermission(permission) {
  return (req, res, next) => {
    const permissions = req.auth?.permissions ?? [];

    if (!permissions.includes(permission)) {
      return res.status(403).json({
        error: "Forbidden"
      });
    }

    next();
  };
}
```

Usage:

```javascript
app.delete(
  "/api/users/:id",
  authenticate,
  requirePermission("users:delete"),
  deleteUser
);
```

This is an illustrative permission check. The application must ensure that `req.auth` is populated by trusted authentication middleware and that the permission data is current and trustworthy.

### 🖆 Resource Ownership Authorization

Permission checks alone may not be sufficient.

Consider an API endpoint:

```http
GET /api/documents/501
```

The application must verify that the authenticated user is allowed to access document `501`.

Example:

```javascript
async function getDocument(req, res) {
  const document = await Document.findById(req.params.id);

  if (!document) {
    return res.status(404).json({
      error: "Document not found"
    });
  }

  const isOwner =
    document.ownerId.toString() === req.auth.userId;

  const canReadAny =
    req.auth.permissions.includes("documents:read:any");

  if (!isOwner && !canReadAny) {
    return res.status(403).json({
      error: "Forbidden"
    });
  }

  return res.json(document);
}
```

The example demonstrates a server-side ownership check. Production implementations should centralize policy evaluation, handle database errors, and avoid exposing sensitive resource information.

### 🖆 Authorization Middleware vs Business Logic

Middleware is useful for enforcing common access requirements.

However, complex resource-specific decisions often depend on business data.

A practical architecture separates:

* Authentication middleware.
* Coarse-grained permission middleware.
* Resource loading.
* Resource-specific authorization.
* Business operation execution.

This separation improves consistency and reduces duplicated access-control logic.

# 🗁 Authorization Vulnerabilities

### 🖆 Broken Access Control

Broken Access Control occurs when an application fails to enforce intended access restrictions.

Examples:

* Users accessing administrative functions.
* Unauthorized resource modifications.
* Missing permission checks.
* Insecure tenant isolation.
* Accessing another user's private data.

Prevention:

* Enforce authorization on every protected server-side operation.
* Centralize policy logic.
* Test access boundaries.
* Apply least privilege.
* Audit privileged actions.

### 🖆 Insecure Direct Object Reference

Insecure Direct Object Reference (IDOR) occurs when an application exposes a direct reference to a resource without correctly checking whether the requesting user may access it.

Example:

```http
GET /api/invoices/1001
```

Changing the identifier to another invoice must not provide unauthorized access.

Prevention:

* Verify resource ownership.
* Evaluate resource-level permissions.
* Enforce tenant boundaries.
* Avoid trusting identifiers supplied by clients.
* Test with different user accounts.

Using UUIDs instead of sequential identifiers may make enumeration harder, but it does not replace authorization.

### 🖆 Privilege Escalation

Privilege escalation occurs when a subject gains permissions beyond those intended.

Two common categories:

**Vertical privilege escalation**

A user gains access to a higher privilege level.

Example: A regular user gains administrative capabilities.

**Horizontal privilege escalation**

A user accesses another user's resources or capabilities at a similar privilege level.

Example: One customer accesses another customer's invoice.

Prevention:

* Enforce server-side permissions.
* Validate ownership and relationships.
* Protect role and permission updates.
* Restrict privileged operations.
* Test horizontal and vertical access boundaries.

### 🖆 Mass Assignment

Mass assignment occurs when an application accepts user-controlled fields and automatically maps them to sensitive model properties.

Potentially sensitive properties include:

* `role`
* `isAdmin`
* `permissions`
* `tenantId`
* `accountStatus`

Prevention:

* Use explicit input allowlists.
* Separate writable fields from protected fields.
* Enforce authorization for sensitive changes.
* Validate data at the service boundary.

### 🖆 Missing Function-Level Access Control

This vulnerability occurs when privileged API operations are exposed without appropriate authorization checks.

Example:

An application protects its administrative dashboard but fails to protect the corresponding administrative API endpoint.

Prevention:

* Enforce permissions at every protected endpoint.
* Do not rely on frontend visibility.
* Review all HTTP methods.
* Test direct API access.

# 🗁 Authorization Design Principles

### 🖆 Least Privilege

Grant only the permissions required to perform a specific responsibility.

For example, a reporting user may need permission to read reports but not modify financial records.

### 🖆 Deny by Default

Access should be denied unless an applicable policy explicitly permits it.

This prevents unintended access when a permission or policy is missing.

### 🖆 Complete Mediation

Every access to a protected resource should pass through an authorization check.

Do not assume that a previous authorization decision remains valid indefinitely.

### 🖆 Separation of Duties

Sensitive responsibilities should be distributed among multiple authorized individuals or systems when appropriate.

Example:

* One employee creates a payment.
* Another employee approves it.

This reduces the risk of unauthorized or fraudulent operations.

### 🖆 Fail Securely

When authorization evaluation fails because of unavailable policy data, invalid context, or unexpected errors, the application should not grant access.

Failing securely generally means denying the protected operation and recording the failure appropriately.

### 🖆 Consistent Enforcement

Authorization rules should be applied consistently across:

* Web interfaces.
* REST APIs.
* GraphQL resolvers.
* Background workers.
* Internal services.
* Administrative interfaces.
* Database access paths.

# 🗁 Authorization Testing

### 🖆 Functional Authorization Testing

Verify that users with the correct permissions can perform intended operations.

Examples:

* Administrators can manage users.
* Editors can update permitted content.
* Viewers can read permitted content.

### 🖆 Negative Authorization Testing

Verify that users without the required permissions cannot perform restricted operations.

Examples:

* Viewers cannot delete content.
* Regular users cannot access administrative endpoints.
* Users cannot modify another user's profile.

### 🖆 Cross-Tenant Testing

Create multiple test tenants and verify that tenant boundaries are enforced.

Test:

* Read operations.
* Update operations.
* Delete operations.
* Search and filtering.
* File access.
* Export functionality.
* Background processing.

### 🖆 Authorization Test Matrix

| Subject | Action | Resource | Expected result |
|---|---|---|---|
| Administrator | Delete | User | Permit |
| Editor | Update | Content | Permit |
| Viewer | Read | Content | Permit |
| Viewer | Delete | Content | Deny |
| User A | Read | User B's private document | Deny |
| Tenant A user | Read | Tenant B invoice | Deny |

The expected result must reflect the application's actual policy.

### 🖆 Automated Authorization Tests

Example using Jest and Supertest:

```javascript
describe("Document authorization", () => {
  it("allows an owner to read their document", async () => {
    const response = await request(app)
      .get(`/api/documents/${ownedDocument.id}`)
      .set("Authorization", ownerToken);

    expect(response.status).toBe(200);
  });

  it("denies another user access to a private document", async () => {
    const response = await request(app)
      .get(`/api/documents/${ownedDocument.id}`)
      .set("Authorization", anotherUserToken);

    expect(response.status).toBe(403);
  });
});
```

The test assumes that the application has configured authentication, test users, and an appropriate ownership policy.

# 🗁 Practical Exercises

### 🖆 Exercise: Design an Authorization Policy

Design an authorization system for a project management application.

Define:

* Subjects.
* Resources.
* Actions.
* Roles.
* Ownership rules.
* Organization boundaries.
* Administrative permissions.

Document the policy using a table and Mermaid diagram.

### 🖆 Exercise: Implement Resource-Level Authorization

Create an Express API that allows users to:

* Read their own documents.
* Update documents they own.
* Delete documents they own.
* Allow administrators to manage all documents.

Ensure that resource ownership is verified on the server.

### 🖆 Exercise: Implement Tenant Isolation

Create two organizations with separate users and projects.

Verify that:

* Users can access their own organization's projects.
* Users cannot retrieve another organization's records.
* Search endpoints enforce tenant restrictions.
* Update and delete endpoints enforce tenant restrictions.

### 🖆 Exercise: Test Privilege Escalation

Test whether a regular user can:

* Change their role.
* Modify another user's permissions.
* Access administrative APIs.
* Change their organization identifier.
* Access restricted resources by changing resource IDs.

Document the vulnerabilities found and implement appropriate controls.

# 🗁 Key Takeaways

* Authorization determines whether an identity can perform a requested operation.
* Authentication and authorization are separate security responsibilities.
* Authorization decisions depend on subjects, resources, actions, and policies.
* RBAC, ABAC, DAC, MAC, and ReBAC are different access-control models.
* Resource-level and tenant-level authorization are essential for modern applications.
* Frontend restrictions never replace backend authorization.
* IDOR, broken access control, and privilege escalation result from insufficient access enforcement.
* Least privilege and deny-by-default reduce unnecessary access.
* Authorization must be consistently enforced across every entry point.
* Automated positive and negative tests help verify access boundaries.

**The central principle:** Never assume that an authenticated identity is automatically authorized to access a resource. Evaluate every protected operation against an explicit, trusted access-control policy.
