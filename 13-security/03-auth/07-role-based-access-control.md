# Role-Based Access Control (RBAC)

Role-Based Access Control (RBAC) is an authorization model that assigns permissions to roles and associates users with those roles.

Instead of assigning individual permissions directly to every user, an application defines roles representing responsibilities or job functions.

Users receive permissions through their assigned roles.

For example, an application might define:

* Administrator
* Manager
* Editor
* Support Agent
* Viewer

Each role has a specific set of permissions.

RBAC simplifies authorization management, improves consistency, and helps organizations enforce the principle of least privilege.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What Role-Based Access Control is.
* How roles and permissions work.
* The RBAC authorization model.
* Users, roles, permissions, and assignments.
* Role hierarchies and constraints.
* Static and dynamic separation of duties.
* Role-based authorization in web applications.
* RBAC database design.
* RBAC implementation in Node.js and Express.
* Common RBAC security mistakes.
* RBAC best practices.

# 🗁 Understanding RBAC

### 🖆 What Is Role-Based Access Control?

RBAC is an authorization model in which access decisions are based on the roles assigned to users.

A role represents a collection of permissions associated with a particular responsibility.

Example:

```text
User: Alice
    |
    v
Assigned Role: Editor
    |
    v
Role Permissions:
    - Read Articles
    - Create Articles
    - Update Articles
    |
    v
Access to Authorized Operations
```

The application checks whether the user's assigned role grants the permission required for an operation.

### 🖆 Why RBAC Is Important

Without RBAC, applications may assign permissions individually to every user.

This becomes difficult to maintain as the number of users and permissions increases.

RBAC provides:

* Centralized permission management.
* Consistent authorization policies.
* Easier user administration.
* Separation of responsibilities.
* Reduced permission duplication.
* Better auditability.
* Support for least-privilege access.

### 🖆 RBAC Example

Consider a content management system.

| Role | Permissions |
|---|---|
| Administrator | Manage users, roles, articles, and settings |
| Editor | Create, read, update, and publish articles |
| Author | Create and update own draft articles |
| Viewer | Read published articles |

When a user receives the Editor role, the application grants the permissions associated with that role.

The user does not need each permission to be assigned individually.

# 🗁 RBAC Core Components

### 🖆 User

A user is an identity that interacts with the application.

Examples:

* Employee.
* Customer.
* Administrator.
* Support agent.

A user may have one or multiple roles depending on the application's authorization requirements.

### 🖆 Role

A role represents a collection of permissions associated with a responsibility.

Examples:

* Admin.
* Manager.
* Editor.
* Moderator.
* Viewer.

Roles should represent meaningful responsibilities rather than arbitrary collections of unrelated permissions.

### 🖆 Permission

A permission defines an allowed operation on a resource.

A common permission structure is:

```text
Resource + Action
```

Examples:

```text
users.read
users.create
users.update
users.delete

articles.read
articles.create
articles.update
articles.publish
articles.delete
```

Permissions should be granular enough to express security requirements without creating unnecessary complexity.

### 🖆 Assignment

An assignment associates a user with a role.

Example:

```text
User: Muhammad
Role: Editor
```

The user receives the permissions associated with the Editor role.

### 🖆 Session

A session represents the authenticated interaction of a user with the application.

The session identifies the authenticated user, while authorization logic determines which roles and permissions apply.

Do not rely exclusively on role information stored in a long-lived client-controlled token when role changes must take effect immediately.

# 🗁 RBAC Authorization Model

### 🖆 Core Relationships

A simplified RBAC model contains these relationships:

```mermaid
flowchart TD
    U["Users"] --> UA["User-Role Assignments"]
    UA --> R["Roles"]
    R --> PA["Role-Permission Assignments"]
    PA --> P["Permissions"]
    P --> O["Application Operations"]
```

The main relationships are:

* A user can have multiple roles.
* A role can be assigned to multiple users.
* A role can contain multiple permissions.
* A permission can belong to multiple roles.

### 🖆 Authorization Decision

When a user requests an operation, the application evaluates whether the user's active roles grant the required permission.

Example:

```text
User: Alice
Assigned Role: Editor

Requested Operation:
articles.publish

Required Permission:
articles.publish

Result:
Allowed
```

If the user's roles do not grant the required permission, the application denies access.

### 🖆 Formal RBAC Concepts

A simplified RBAC model can be represented using:

* \(U\): Users.
* \(R\): Roles.
* \(P\): Permissions.
* \(UA\): User-role assignments.
* \(PA\): Permission-role assignments.

The assignment relationships are:

\[
UA \subseteq U \times R
\]

\[
PA \subseteq R \times P
\]

A user is authorized for a permission when the user has an applicable assigned role that contains that permission.

\[
Authorized(u,p)
\iff
\exists r \in R:
(u,r) \in UA
\land
(r,p) \in PA
\]

This is a simplified model. Real implementations may also evaluate role activation, hierarchy, scope, constraints, and contextual conditions.

# 🗁 Role Hierarchies

### 🖆 What Is a Role Hierarchy?

A role hierarchy allows one role to inherit permissions from another role.

For example:

```mermaid
flowchart TD
    V["Viewer"] --> E["Editor"]
    E --> M["Manager"]
    M --> A["Administrator"]
```

In this illustrative hierarchy:

* Editor inherits Viewer permissions.
* Manager inherits Editor and Viewer permissions.
* Administrator inherits the permissions of lower roles.

The actual inheritance direction must be clearly defined in the implementation.

### 🖆 Role Inheritance

Consider these roles:

| Role | Direct Permissions |
|---|---|
| Viewer | articles.read |
| Editor | articles.create, articles.update |
| Manager | articles.publish |
| Administrator | users.manage, roles.manage |

With inheritance, a Manager may receive all the permissions assigned to Editor and Viewer.

The effective permission set becomes:

```text
Manager
    |
    +-- articles.read
    +-- articles.create
    +-- articles.update
    +-- articles.publish
```

### 🖆 Role Hierarchy Security

Role hierarchies can simplify permission management, but poorly designed inheritance can grant excessive access.

Best practices:

* Keep hierarchies understandable.
* Avoid unnecessary inheritance.
* Prevent circular role relationships.
* Document inherited permissions.
* Review effective permissions.
* Test privilege escalation paths.

# 🗁 RBAC Models

### 🖆 Flat RBAC

Flat RBAC supports users, roles, and permissions without role hierarchy.

Example:

```text
User
 |
 v
Role
 |
 v
Permissions
```

It is relatively simple to implement and maintain.

Suitable for:

* Small applications.
* Simple administrative systems.
* Applications with limited role complexity.

### 🖆 Hierarchical RBAC

Hierarchical RBAC supports role inheritance.

Example:

```text
Viewer
  |
  v
Editor
  |
  v
Manager
```

It is useful when responsibilities have natural levels of authority.

### 🖆 Constrained RBAC

Constrained RBAC introduces restrictions on role assignments or activation.

Examples:

* A user cannot hold two conflicting roles.
* Only approved administrators can assign privileged roles.
* A user may activate only one privileged role at a time.
* Certain role combinations require approval.

Constraints help enforce organizational security requirements.

### 🖆 Symmetric RBAC

Symmetric RBAC provides additional administrative capabilities for managing role hierarchies and permission relationships.

It supports more comprehensive administration of role and permission structures.

The term is associated with the formal NIST RBAC model and is less commonly discussed in everyday application-level implementations.

# 🗁 Separation of Duties

### 🖆 What Is Separation of Duties?

Separation of Duties (SoD) is a security principle that prevents one person from controlling an entire sensitive process.

The objective is to reduce fraud, abuse, and accidental misuse by distributing responsibilities.

Example:

```text
Employee
   |
   v
Creates Payment Request
   |
   v
Manager
   |
   v
Approves Payment
   |
   v
Finance Department
   |
   v
Processes Payment
```

The person creating a payment should not automatically have authority to approve and execute it.

### 🖆 Static Separation of Duties

Static Separation of Duties (SSD) prevents conflicting roles from being assigned to the same user.

Example:

```text
Role A: Payment Creator
Role B: Payment Approver

Restriction:
A user cannot hold both roles.
```

This restriction applies during role assignment.

### 🖆 Dynamic Separation of Duties

Dynamic Separation of Duties (DSD) restricts which roles a user may activate together during a particular session.

A user might be assigned multiple roles but cannot activate conflicting roles simultaneously.

Example:

```text
Assigned Roles:
    - Payment Creator
    - Payment Approver

Session Constraint:
    - Activate only one conflicting role
      during the same workflow context.
```

Static and dynamic restrictions solve different problems and may be used together.

# 🗁 RBAC Database Design

### 🖆 Database Relationships

A relational database can represent RBAC through four primary tables:

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : assigned
    ROLES ||--o{ USER_ROLES : contains
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : assigned

    USERS {
        uuid id PK
        varchar email
        varchar status
    }

    ROLES {
        uuid id PK
        varchar name
        varchar description
    }

    PERMISSIONS {
        uuid id PK
        varchar resource
        varchar action
    }

    USER_ROLES {
        uuid user_id FK
        uuid role_id FK
        timestamptz assigned_at
    }

    ROLE_PERMISSIONS {
        uuid role_id FK
        uuid permission_id FK
    }
```

### 🖆 Users Table

The users table stores application identities.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    status VARCHAR(30) NOT NULL DEFAULT 'active',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### 🖆 Roles Table

The roles table stores available roles.

```sql
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Example records:

| id | name |
|---|---|
| 1 | administrator |
| 2 | editor |
| 3 | viewer |

The displayed IDs are illustrative.

### 🖆 Permissions Table

The permissions table stores individual authorization capabilities.

```sql
CREATE TABLE permissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource VARCHAR(100) NOT NULL,
    action VARCHAR(100) NOT NULL,
    UNIQUE (resource, action)
);
```

Example permissions:

```text
users.read
users.create
users.update
users.delete

articles.read
articles.create
articles.update
articles.publish
```

### 🖆 User Roles Table

The user_roles table creates a many-to-many relationship between users and roles.

```sql
CREATE TABLE user_roles (
    user_id UUID NOT NULL REFERENCES users(id)
        ON DELETE CASCADE,

    role_id UUID NOT NULL REFERENCES roles(id)
        ON DELETE CASCADE,

    assigned_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    PRIMARY KEY (user_id, role_id)
);
```

### 🖆 Role Permissions Table

The role_permissions table associates roles with permissions.

```sql
CREATE TABLE role_permissions (
    role_id UUID NOT NULL REFERENCES roles(id)
        ON DELETE CASCADE,

    permission_id UUID NOT NULL REFERENCES permissions(id)
        ON DELETE CASCADE,

    PRIMARY KEY (role_id, permission_id)
);
```

### 🖆 Assigning a Role to a User

```sql
INSERT INTO user_roles (user_id, role_id)
VALUES ($1, $2);
```

The application should verify that the actor is authorized to assign the requested role.

### 🖆 Assigning a Permission to a Role

```sql
INSERT INTO role_permissions (role_id, permission_id)
VALUES ($1, $2);
```

Permission changes should be restricted to authorized administrators and recorded for auditing.

### 🖆 Retrieving User Permissions

A query can retrieve the permissions associated with a user's assigned roles.

```sql
SELECT DISTINCT
    p.resource,
    p.action
FROM user_roles ur
JOIN role_permissions rp
    ON rp.role_id = ur.role_id
JOIN permissions p
    ON p.id = rp.permission_id
WHERE ur.user_id = $1;
```

For role hierarchies, the query must also include inherited roles.

# 🗁 Implementing RBAC in Node.js and Express

### 🖆 Project Structure

A simple application structure:

```text
src/
├── auth/
│   ├── authentication.middleware.js
│   └── authorization.middleware.js
├── roles/
│   ├── role.service.js
│   └── role.repository.js
├── permissions/
│   └── permission.service.js
├── routes/
│   ├── user.routes.js
│   └── article.routes.js
└── app.js
```

Responsibilities:

* Authentication middleware identifies the user.
* Role service manages role assignments.
* Permission service resolves effective permissions.
* Authorization middleware enforces access policies.
* Routes expose protected operations.

### 🖆 Define Roles and Permissions

A simple permission definition:

```javascript
const permissions = {
  USERS_READ: "users.read",
  USERS_CREATE: "users.create",
  USERS_UPDATE: "users.update",
  USERS_DELETE: "users.delete",

  ARTICLES_READ: "articles.read",
  ARTICLES_CREATE: "articles.create",
  ARTICLES_UPDATE: "articles.update",
  ARTICLES_PUBLISH: "articles.publish"
};
```

Define the application's role-to-permission mapping:

```javascript
const rolePermissions = {
  administrator: [
    "users.read",
    "users.create",
    "users.update",
    "users.delete",
    "articles.read",
    "articles.create",
    "articles.update",
    "articles.publish"
  ],

  editor: [
    "articles.read",
    "articles.create",
    "articles.update",
    "articles.publish"
  ],

  viewer: [
    "articles.read"
  ]
};
```

This in-memory mapping is suitable for illustrating the model. Production applications commonly retrieve roles and permissions from persistent storage.

### 🖆 Authentication Middleware

First, identify the authenticated user.

```javascript
function requireAuthentication(req, res, next) {
  if (!req.user) {
    return res.status(401).json({
      message: "Authentication required"
    });
  }

  next();
}
```

The `req.user` value must be populated by trusted authentication middleware after successful credential or session validation.

### 🖆 Role-Based Authorization Middleware

A role-checking middleware:

```javascript
function requireRole(...allowedRoles) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const userRoles = req.user.roles ?? [];

    const hasRole = userRoles.some((role) =>
      allowedRoles.includes(role)
    );

    if (!hasRole) {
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
app.delete(
  "/users/:id",
  requireAuthentication,
  requireRole("administrator"),
  deleteUser
);
```

This checks whether the user has an allowed role.

For more granular authorization, permission checks are generally preferable to checking broad role names throughout the application.

### 🖆 Permission-Based Authorization Middleware

A permission-checking middleware:

```javascript
function requirePermission(permission) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const userPermissions = req.user.permissions ?? [];

    if (!userPermissions.includes(permission)) {
      return res.status(403).json({
        message: "Permission denied"
      });
    }

    next();
  };
}
```

Usage:

```javascript
app.post(
  "/articles",
  requireAuthentication,
  requirePermission("articles.create"),
  createArticle
);
```

This separates the application's permissions from its role definitions.

### 🖆 Resource-Level Authorization

RBAC alone does not always determine whether a user can access a particular resource instance.

For example, an Author role may allow updating articles but only those created by the current user.

A separate resource-level check is required.

```javascript
async function updateArticle(req, res, next) {
  const article = await articleRepository.findById(
    req.params.id
  );

  if (!article) {
    return res.status(404).json({
      message: "Article not found"
    });
  }

  const isOwner = article.authorId === req.user.id;

  const canManageAll = req.user.permissions.includes(
    "articles.manage_all"
  );

  if (!isOwner && !canManageAll) {
    return res.status(403).json({
      message: "Access denied"
    });
  }

  return articleService.update(
    article.id,
    req.body
  );
}
```

In production, the authorization check and update should be designed to avoid race conditions and unauthorized changes between lookup and execution.

# 🗁 RBAC in Multi-Tenant Applications

### 🖆 What Is Multi-Tenant RBAC?

A multi-tenant application serves multiple organizations or customers within the same application infrastructure.

Each organization may have its own users, roles, and permissions.

Example:

```text
Application
    |
    +-- Organization A
    |      |
    |      +-- Admin
    |      +-- Editor
    |      +-- Viewer
    |
    +-- Organization B
           |
           +-- Admin
           +-- Editor
           +-- Viewer
```

A user's role in one organization should not automatically grant the same role in another organization.

### 🖆 Tenant-Scoped Role Assignments

A tenant-aware assignment table might contain:

```sql
CREATE TABLE tenant_user_roles (
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    user_id UUID NOT NULL REFERENCES users(id),
    role_id UUID NOT NULL REFERENCES roles(id),
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    PRIMARY KEY (tenant_id, user_id, role_id)
);
```

The application must validate:

* The user belongs to the requested tenant.
* The role belongs to the appropriate tenant or permitted global scope.
* The current actor can assign that role.
* Every protected query is scoped to the authorized tenant.

Tenant identifiers supplied by clients must never be trusted without server-side membership and authorization checks.

# 🗁 RBAC Limitations

### 🖆 Role Explosion

Role explosion occurs when an application creates too many roles to represent every combination of responsibilities.

For example:

```text
Editor
Editor-Department-A
Editor-Department-B
Editor-Department-A-ReadOnly
Editor-Department-B-ReadOnly
Editor-Department-A-Approver
```

This increases administrative complexity.

Solutions:

* Use well-defined permissions.
* Avoid creating roles for every user variation.
* Introduce resource ownership checks.
* Consider ABAC or ReBAC for contextual requirements.
* Review and consolidate redundant roles.

### 🖆 Limited Context Awareness

Traditional RBAC primarily considers assigned roles.

It may not naturally express conditions such as:

* Access only during working hours.
* Access only from managed devices.
* Access only within a specific geographic region.
* Access only to resources owned by the user.
* Access only when a transaction is below a certain amount.

These conditions may require additional authorization models or policy evaluation.

### 🖆 Permission Accumulation

Users with multiple roles may receive a larger effective permission set than intended.

For example:

```text
Role A:
    users.read

Role B:
    users.delete

User:
    Assigned Role A and Role B

Effective Permissions:
    users.read
    users.delete
```

Applications must calculate effective permissions and evaluate conflicting assignments.

### 🖆 Stale Role Assignments

Users may retain permissions after changing departments, responsibilities, or employment status.

Prevention:

* Review role assignments periodically.
* Integrate role lifecycle with identity management.
* Remove obsolete assignments.
* Audit privileged role changes.
* Deactivate access promptly when users leave an organization.

# 🗁 RBAC Security Best Practices

### 🖆 Role Design

* Create roles based on meaningful responsibilities.
* Follow least privilege.
* Avoid unnecessary role duplication.
* Separate administrative responsibilities.
* Document role inheritance.
* Avoid granting broad permissions by default.

### 🖆 Permission Management

* Define granular permissions.
* Separate read, create, update, delete, and administrative actions.
* Avoid trusting frontend-only permission checks.
* Review effective permissions.
* Restrict role and permission management.
* Audit permission changes.

### 🖆 Authorization Enforcement

* Enforce authorization on the server.
* Authenticate before evaluating permissions.
* Check every protected endpoint.
* Validate resource ownership.
* Apply tenant boundaries.
* Avoid trusting client-supplied role names.
* Return appropriate HTTP status codes.

### 🖆 Role Lifecycle

* Review role assignments regularly.
* Revoke obsolete privileges.
* Require approval for sensitive role changes.
* Record who assigned or removed roles.
* Review administrator accounts.
* Invalidate cached permissions after role changes.

### 🖆 Testing and Monitoring

* Test each role against every protected operation.
* Test users with multiple roles.
* Test privilege escalation attempts.
* Test tenant isolation.
* Test role inheritance.
* Test conflicting role assignments.
* Audit denied authorization attempts.

# 🗁 Practical Exercises

### 🖆 Exercise: Design an RBAC Model

Design roles and permissions for a content management system.

Requirements:

* Administrator.
* Editor.
* Author.
* Viewer.
* User management permissions.
* Article management permissions.
* Publishing permissions.

Create a role-permission matrix.

### 🖆 Exercise: Build an RBAC Database

Create the following tables:

* users.
* roles.
* permissions.
* user_roles.
* role_permissions.

Requirements:

* Foreign-key constraints.
* Unique role names.
* Unique resource-action permissions.
* Many-to-many relationships.
* Permission retrieval queries.

### 🖆 Exercise: Implement Express Authorization

Build:

* Authentication middleware.
* Role-checking middleware.
* Permission-checking middleware.
* Protected routes.
* Resource-level authorization.

### 🖆 Exercise: Implement Role Hierarchy

Create an authorization model where:

* Editors inherit Viewer permissions.
* Managers inherit Editor permissions.
* Administrators receive explicitly defined administrative permissions.

Prevent circular role relationships.

### 🖆 Exercise: Implement Separation of Duties

Build a payment approval workflow.

Requirements:

* Payment creators cannot approve their own payments.
* Payment approvers must have the correct role.
* Approval events must be audited.
* Conflicting role assignments must be restricted.

### 🖆 Exercise: Implement Tenant-Scoped RBAC

Build a multi-tenant authorization system.

Requirements:

* Organization-specific role assignments.
* Tenant-scoped permissions.
* Tenant membership validation.
* Cross-tenant access prevention.
* Administrative role isolation.

# 🗁 Key Takeaways

* RBAC assigns permissions to roles and roles to users.
* Users receive permissions through their assigned roles.
* Permissions should describe specific resource operations.
* Role hierarchies support permission inheritance.
* Constraints restrict role assignment and activation.
* Separation of Duties reduces conflicts of responsibility.
* RBAC can be implemented using relational many-to-many relationships.
* Authorization must be enforced on the backend.
* Resource ownership and tenant boundaries may require additional checks.
* Role explosion and stale assignments are important RBAC management challenges.
* ABAC and ReBAC can complement RBAC when access depends on context or relationships.

**The central principle:** Assign permissions to well-defined roles, assign roles according to responsibility, and enforce every authorization decision on the server.
