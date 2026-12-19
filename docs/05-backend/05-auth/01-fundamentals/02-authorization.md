# Authorization

Authorization is the process of determining whether an authenticated identity has permission to access a resource or perform a particular operation.

Authentication answers:

**Who are you?**

Authorization answers:

**What are you allowed to do?**

In backend development, authorization protects application resources by ensuring that users, services, and other authenticated principals can only perform operations permitted by the application's security policies.

For example, an authenticated user may be allowed to view their own profile but not delete another user's account.

# 🗁 What Is Authorization?

Authorization is the process of evaluating access permissions for an authenticated principal.

A principal is an entity that requests access to a protected resource. It may represent:

* A user.
* A service account.
* An application.
* A machine identity.
* An automated process.

Authorization evaluates information such as:

* Identity.
* Roles.
* Permissions.
* Resource ownership.
* Resource attributes.
* Request context.
* Application policies.

Example:

```text
User
  |
  | Authenticated Request
  v
Backend
  |
  | Identify Principal
  v
Authorization System
  |
  | Evaluate Permissions
  v
Access Decision
  |
  +---- Allowed ----> Execute Operation
  |
  +---- Denied -----> Reject Request
```

Authorization should be enforced on the server. Hiding a button or restricting a frontend route does not protect the underlying backend resource.

# 🗁 Authentication vs Authorization

Authentication and authorization are separate security processes that work together.

| Authentication | Authorization |
| --- | --- |
| Verifies identity | Evaluates access permissions |
| Establishes who is making a request | Determines what the requester can do |
| Uses passwords, passkeys, sessions, or tokens | Uses roles, permissions, policies, and attributes |
| Usually happens before protected access | Happens when a resource or operation is requested |
| Failure means identity cannot be established | Failure means requested access is not permitted |

Example:

A user successfully logs into an administration application.

* Authentication confirms the user's identity.
* Authorization checks whether the user has the `users:delete` permission.
* If the permission is missing, the backend rejects the deletion request.

A successfully authenticated user is not automatically authorized to perform every operation.

# 🗁 Authorization Lifecycle

A typical authorization lifecycle includes:

**Identity establishment**

The authentication system establishes the identity of the requester.

**Principal construction**

The backend creates a trusted principal containing relevant identity information.

Example:

```javascript
const principal = {
  id: "user-123",
  roles: ["editor"],
  permissions: ["articles:read", "articles:update"]
};
```

This information must come from a trusted authentication process or trusted server-side data.

**Resource identification**

The application determines which resource the requester wants to access.

Example:

```http
GET /api/articles/456
```

**Policy evaluation**

The authorization system evaluates the principal, requested operation, resource, and relevant conditions.

**Access decision**

The system allows or denies the operation.

**Enforcement**

The backend executes the operation only when authorization succeeds.

**Audit and monitoring**

Important access decisions and administrative actions can be recorded for security monitoring.

# 🗁 Authorization Terminology

Understanding the following terms makes authorization architectures easier to design.

| Term | Meaning |
| --- | --- |
| Principal | Entity requesting access |
| Resource | Protected object or service |
| Action | Operation requested on a resource |
| Permission | Granted capability to perform an action |
| Role | Collection of permissions |
| Policy | Rule used to evaluate access |
| Scope | Defined boundary of permitted access |
| Context | Additional information affecting an access decision |
| Access decision | Authorization result, typically allow or deny |

Example:

```text
Principal: user-123
Resource: article-456
Action: update
Permission: articles:update
Context: article owner = user-123

Decision: ALLOW
```

# 🗁 Authorization Models

Authorization systems commonly use different access-control models.

The most common models include:

* Role-Based Access Control (RBAC).
* Attribute-Based Access Control (ABAC).
* Access Control Lists (ACL).
* Relationship-Based Access Control (ReBAC).
* Permission-Based Access Control.

These models can be used independently or combined depending on application requirements.

# 🗁 Role-Based Access Control

Role-Based Access Control (RBAC) grants permissions through roles.

Instead of assigning every permission individually to every user, administrators assign users to roles and roles to permissions.

Example:

```text
User
  |
  v
Role
  |
  v
Permissions
  |
  v
Resources
```

Consider an application with these roles:

| Role | Permissions |
| --- | --- |
| Admin | Read, create, update, delete users |
| Editor | Read, create, update articles |
| Viewer | Read articles |

A user assigned the `editor` role receives the permissions associated with that role.

Example:

```javascript
const roles = {
  admin: [
    "users:read",
    "users:create",
    "users:update",
    "users:delete",
    "articles:read",
    "articles:create",
    "articles:update",
    "articles:delete"
  ],

  editor: [
    "articles:read",
    "articles:create",
    "articles:update"
  ],

  viewer: [
    "articles:read"
  ]
};
```

RBAC is useful when an application has clearly defined user responsibilities.

Detailed RBAC implementation is covered in the dedicated RBAC section.

# 🗁 Attribute-Based Access Control

Attribute-Based Access Control (ABAC) evaluates access using attributes associated with the principal, resource, action, and environment.

Example attributes:

**Principal attributes**

* User ID.
* Department.
* Employment status.
* Security clearance.

**Resource attributes**

* Owner ID.
* Classification.
* Department.
* Publication status.

**Action attributes**

* Read.
* Update.
* Delete.
* Approve.

**Environment attributes**

* Current time.
* Request location.
* Device security status.
* Network context.

Example policy:

```text
Allow access when:

user.department == resource.department

AND

user.status == "active"

AND

action == "read"
```

ABAC is useful when authorization depends on multiple conditions rather than only user roles.

# 🗁 Access Control Lists

An Access Control List (ACL) defines which principals can perform specific operations on a resource.

For example:

```javascript
const article = {
  id: "article-456",

  access: [
    {
      userId: "user-123",
      permissions: ["read", "update"]
    },
    {
      userId: "user-789",
      permissions: ["read"]
    }
  ]
};
```

The first user can read and update the article, while the second user can only read it.

ACLs are useful when permissions are associated directly with individual resources.

# 🗁 Relationship-Based Access Control

Relationship-Based Access Control (ReBAC) evaluates access using relationships between users and resources.

For example:

```text
User
  |
  | Owns
  v
Project
  |
  | Contains
  v
Document
```

A user may access a document because:

* They own the project.
* They are a project member.
* They created the document.
* They have an explicitly granted relationship.

Example policy:

```text
Allow document access when:

user owns document

OR

user is a member of the document's project
```

ReBAC is useful for collaborative applications, project management systems, organizational platforms, and document-sharing systems.

# 🗁 Permission-Based Authorization

Permission-based authorization evaluates whether a principal has a specific permission to perform an operation.

Examples:

```text
users:read
users:create
users:update
users:delete

articles:read
articles:create
articles:update
articles:delete
```

A backend can check permissions directly:

```javascript
function hasPermission(user, permission) {
  return user.permissions.includes(permission);
}
```

Usage:

```javascript
if (!hasPermission(user, "articles:update")) {
  throw new Error("Forbidden");
}
```

Permission-based authorization provides more granular control than checking role names throughout the application.

Roles can still be used to organize and assign permissions.

# 🗁 Authorization Strategies

Different authorization strategies determine how the application evaluates access.

**Role-based checks**

Check whether the principal has a required role.

```javascript
if (!user.roles.includes("admin")) {
  throw new Error("Forbidden");
}
```

**Permission-based checks**

Check whether the principal has a specific capability.

```javascript
if (!user.permissions.includes("users:delete")) {
  throw new Error("Forbidden");
}
```

**Ownership checks**

Verify whether the principal owns the requested resource.

```javascript
if (article.ownerId !== user.id) {
  throw new Error("Forbidden");
}
```

**Policy-based checks**

Evaluate a set of conditions.

```javascript
function canUpdateArticle(user, article) {
  return (
    user.status === "active" &&
    (
      user.roles.includes("admin") ||
      article.ownerId === user.id
    )
  );
}
```

**Context-based checks**

Consider additional conditions such as time, location, device, or network trust.

A production authorization system may combine several of these strategies.

# 🗁 Resource-Level Authorization

Authorization should be evaluated at the resource level whenever access depends on ownership or resource-specific permissions.

Consider:

```http
GET /api/users/123
```

An authenticated user should not automatically be allowed to retrieve any user account simply because they are logged in.

The backend should verify whether the requester:

* Owns the requested account.
* Has an administrative permission.
* Has another explicitly granted access relationship.

Example:

```javascript
async function getUserProfile(requester, targetUserId) {
  const targetUser = await userRepository.findById(
    targetUserId
  );

  if (!targetUser) {
    throw new Error("User not found");
  }

  const isOwner = requester.id === targetUser.id;

  const isAdmin = requester.permissions.includes(
    "users:read:any"
  );

  if (!isOwner && !isAdmin) {
    throw new Error("Forbidden");
  }

  return targetUser;
}
```

This prevents users from accessing other users' resources merely by changing an identifier.

# 🗁 Ownership and Multi-Tenant Authorization

Multi-tenant applications require additional authorization boundaries.

A tenant represents an organization, customer, or isolated group using the same application infrastructure.

Example:

```text
Application
   |
   +---- Tenant A
   |       |
   |       +---- Users
   |       +---- Projects
   |
   +---- Tenant B
           |
           +---- Users
           +---- Projects
```

A user belonging to Tenant A should not automatically access Tenant B's resources.

Authorization must verify both identity and tenant boundaries.

Example:

```javascript
async function getProject(user, projectId) {
  const project = await projectRepository.findById(
    projectId
  );

  if (!project) {
    throw new Error("Project not found");
  }

  if (project.tenantId !== user.tenantId) {
    throw new Error("Forbidden");
  }

  return project;
}
```

The tenant identifier must come from a trusted server-side identity context, not blindly from a client-supplied request parameter.

For high-isolation systems, tenant boundaries should also be enforced through database queries, database policies, or other defense-in-depth controls.

# 🗁 Authorization in Express

Express applications commonly enforce authorization through middleware.

Example role-based middleware:

```javascript
function authorizeRole(...allowedRoles) {
  return (req, res, next) => {
    const user = req.user;

    if (!user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const hasRole = allowedRoles.some(role =>
      user.roles.includes(role)
    );

    if (!hasRole) {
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
import express from "express";

const router = express.Router();

router.delete(
  "/users/:id",
  authenticate,
  authorizeRole("admin"),
  deleteUser
);
```

The `authenticate` middleware establishes `req.user` before the authorization middleware executes.

For more granular access control, use permission-based middleware:

```javascript
function authorizePermission(permission) {
  return (req, res, next) => {
    if (!req.user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    if (!req.user.permissions.includes(permission)) {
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
router.post(
  "/articles",
  authenticate,
  authorizePermission("articles:create"),
  createArticle
);
```

Resource ownership checks should usually happen in a service or policy layer where the application can access the resource and evaluate its attributes.

# 🗁 Authorization in NestJS

NestJS commonly implements authorization through guards, decorators, and providers.

A simple role decorator:

```typescript
import { SetMetadata } from "@nestjs/common";

export const ROLES_KEY = "roles";

export const Roles = (...roles: string[]) =>
  SetMetadata(ROLES_KEY, roles);
```

A role-based guard:

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable
} from "@nestjs/common";

import { Reflector } from "@nestjs/core";

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector
  ) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles =
      this.reflector.getAllAndOverride<string[]>(
        ROLES_KEY,
        [
          context.getHandler(),
          context.getClass()
        ]
      );

    if (!requiredRoles?.length) {
      return true;
    }

    const request = context
      .switchToHttp()
      .getRequest();

    const user = request.user;

    if (!user) {
      return false;
    }

    return requiredRoles.some(role =>
      user.roles?.includes(role)
    );
  }
}
```

Apply the guard to a controller:

```typescript
import {
  Controller,
  Get,
  UseGuards
} from "@nestjs/common";

@Controller("admin")
@UseGuards(AuthGuard, RolesGuard)
export class AdminController {
  @Get("dashboard")
  @Roles("admin")
  getDashboard() {
    return {
      message: "Admin dashboard"
    };
  }
}
```

The `AuthGuard` must establish the authenticated user before the `RolesGuard` evaluates permissions.

In a production implementation, account for missing user data and return appropriate HTTP exceptions. Also ensure that the guard is registered and applied consistently.

# 🗁 HTTP Status Codes for Authorization

Authorization decisions commonly use these HTTP status codes:

| Status | Meaning | Example |
| --- | --- | --- |
| 200 | OK | Authorized request completed |
| 401 | Unauthorized | Authentication is missing or invalid |
| 403 | Forbidden | Authenticated principal lacks permission |
| 404 | Not Found | Requested resource does not exist or is intentionally concealed |

The term `Unauthorized` in HTTP 401 is historically named. It generally indicates that valid authentication credentials are missing or cannot be accepted.

Use 403 when the requester is authenticated but lacks permission.

In some applications, returning 404 instead of 403 for inaccessible resources helps prevent resource enumeration. This should be a deliberate and consistent policy.

# 🗁 Default Deny and Least Privilege

Two important authorization principles are default deny and least privilege.

**Default deny**

Access should be denied unless an explicit rule allows the requested operation.

For example:

```javascript
function canAccessResource(user, resource) {
  return (
    user.permissions.includes("resources:read") &&
    resource.isPublished
  );
}
```

If the conditions are not satisfied, access is rejected.

**Least privilege**

Users and services should receive only the permissions necessary to perform their responsibilities.

For example:

* A viewer should not have editing permissions.
* An editor should not automatically have administrative permissions.
* A background worker should not receive unrestricted database access.
* A reporting service should not receive unnecessary write privileges.

Least privilege reduces the damage that can occur when an account or service is compromised.

# 🗁 Authorization Security Best Practices

**Enforce authorization on the backend**

Never depend on frontend visibility controls to protect resources.

**Check every protected operation**

Verify access on every relevant request, not only during login.

**Use default deny**

Reject access when no applicable policy explicitly permits it.

**Apply least privilege**

Grant only the permissions required for a particular responsibility.

**Protect resource ownership**

Verify ownership and tenant boundaries using trusted server-side data.

**Avoid trusting client-supplied roles**

Never allow clients to grant themselves administrative privileges by modifying request data.

**Centralize authorization logic**

Use reusable middleware, guards, policy services, or dedicated authorization libraries.

**Avoid scattered role checks**

Complex applications should prefer well-defined permissions and policies over repeated hardcoded role comparisons.

**Prevent insecure direct object references**

Never assume that changing a resource ID should grant access to that resource.

**Audit sensitive operations**

Record important administrative actions, permission changes, and denied access attempts.

**Reevaluate authorization when data changes**

Authorization decisions should use current, trusted permissions and resource attributes. Avoid relying indefinitely on stale role or permission information embedded in long-lived credentials.

# 🗁 Common Authorization Vulnerabilities

| Vulnerability | Description | Protection |
| --- | --- | --- |
| Broken Access Control | Users can access unauthorized functionality | Enforce server-side policies |
| IDOR | Changing an identifier exposes another user's resource | Verify resource-level access |
| Privilege Escalation | A user gains higher privileges | Validate permissions and role changes |
| Horizontal Privilege Escalation | A user accesses another user's resources | Enforce ownership checks |
| Vertical Privilege Escalation | A user accesses higher-privilege functionality | Enforce role and permission checks |
| Tenant Isolation Failure | One tenant accesses another tenant's data | Enforce tenant boundaries |
| Mass Assignment | Users modify protected fields such as roles | Allowlist writable fields |
| Missing Authorization | An endpoint lacks required access checks | Audit all protected routes |

# 🗁 Authorization Testing

Authorization testing verifies that access policies are correctly enforced.

**Authentication boundary tests**

* Unauthenticated requests are rejected.
* Invalid credentials do not establish an authenticated principal.
* Authenticated users reach authorization checks.

**Role and permission tests**

* Administrators can perform permitted operations.
* Editors cannot perform administrative operations.
* Viewers cannot modify protected resources.
* Users without required permissions are rejected.

**Resource-level tests**

* Users can access their own resources.
* Users cannot access another user's private resources.
* Resource ownership changes are respected.
* Deleted or inaccessible resources cannot be manipulated.

**Multi-tenant tests**

* Tenant A cannot read Tenant B's data.
* Tenant A cannot modify Tenant B's resources.
* Client-supplied tenant identifiers cannot bypass isolation.
* Background jobs respect tenant boundaries.

**Privilege escalation tests**

* Users cannot modify their own roles.
* Users cannot grant themselves permissions.
* Protected administrative endpoints reject ordinary users.
* Sensitive operations require the intended authorization checks.

Test both successful and unsuccessful access decisions. A system that only verifies authorized access is incomplete.

# 🗁 Common Authorization Mistakes

| Mistake | Better Approach |
| --- | --- |
| Assuming authentication grants full access | Evaluate authorization separately |
| Protecting routes only in the frontend | Enforce policies on the backend |
| Checking roles but ignoring resource ownership | Add resource-level authorization |
| Trusting roles supplied by the client | Use trusted server-side identity data |
| Granting excessive permissions | Apply least privilege |
| Allowing access when no rule matches | Use default deny |
| Repeating authorization logic across routes | Centralize policy enforcement |
| Ignoring tenant boundaries | Enforce tenant isolation |
| Checking permissions only during login | Validate access on protected operations |
| Returning sensitive resource data before checking access | Authorize before exposing protected data |

# 🗁 Key Takeaways

* Authorization determines what an authenticated principal is allowed to access or perform.
* Authentication verifies identity; authorization evaluates permissions.
* A principal requests access to a resource through an action.
* RBAC organizes permissions around roles.
* ABAC evaluates attributes and conditions.
* ACLs associate permissions directly with resources.
* ReBAC evaluates relationships between principals and resources.
* Permission-based authorization provides granular capability checks.
* Resource ownership and tenant isolation are essential in multi-user applications.
* Default deny and least privilege are fundamental security principles.
* Authorization must be enforced on the backend for every protected operation.
* Express middleware and NestJS guards provide reusable enforcement mechanisms.
* Authorization testing should cover both allowed and denied access scenarios.
