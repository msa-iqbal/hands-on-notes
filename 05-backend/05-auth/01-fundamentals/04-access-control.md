# Access Control

Access control is the security mechanism that determines and enforces which users, services, or other principals can access specific resources and perform particular operations.

It connects authentication and authorization with the actual enforcement of application security policies.

For example, an application may authenticate a user successfully, but that user should only be able to:

* View their own profile.
* Edit resources they own.
* Access projects they belong to.
* Perform administrative operations if explicitly permitted.

Access control ensures that these restrictions are consistently enforced throughout the application.

# 🗁 What Is Access Control?

Access control is the process of regulating access to protected resources based on defined security policies.

It determines:

* Who can access a resource.
* Which resources can be accessed.
* What operations can be performed.
* Under which conditions access is permitted.
* When access should be denied or revoked.

Example:

```text
User
  |
  v
Authentication
  |
  v
Authenticated Principal
  |
  v
Access Control System
  |
  +---- Identify Resource
  |
  +---- Identify Requested Action
  |
  +---- Evaluate Access Policy
  |
  v
Access Decision
  |
  +---- Allow
  |
  +---- Deny
```

Access control is not limited to human users. Backend services, background workers, API clients, and automated processes also require controlled access to resources.

# 🗁 Access Control vs Authentication vs Authorization

These concepts work together but have different responsibilities.

| Concept | Responsibility |
| --- | --- |
| Authentication | Establishes the identity of the requester |
| Authorization | Determines whether the requester has permission |
| Access Control | Enforces restrictions on resource access and operations |

Example:

A user requests:

```http
DELETE /api/users/123
```

The application performs the following checks:

* Authentication: Is the requester authenticated?
* Authorization: Does the requester have permission to delete users?
* Access control: Is this operation permitted on this particular user resource under the applicable security policies?

Access control is the broader enforcement mechanism that applies authorization decisions to application resources.

# 🗁 Access Control Components

An access control system typically contains several components.

**Subject**

The entity requesting access.

Examples:

* User.
* Application.
* Service account.
* Background worker.

**Object**

The resource being accessed.

Examples:

* User account.
* Database record.
* File.
* API endpoint.
* Project.
* Document.

**Action**

The operation requested against an object.

Examples:

* Read.
* Create.
* Update.
* Delete.
* Execute.
* Approve.

**Policy**

The rules that determine whether access should be allowed.

Example:

```text
Allow update when:

subject.id == object.ownerId

OR

subject has permission "articles:update:any"
```

**Decision**

The result of evaluating the policy.

Common decisions include:

* Permit.
* Deny.
* Not applicable.
* Indeterminate.

**Enforcement Point**

The component responsible for applying the decision and allowing or rejecting the operation.

# 🗁 Access Control Models

Access control can be implemented using different models depending on the application's security requirements.

**Discretionary Access Control (DAC)**

The owner of a resource can determine who is allowed to access it.

Example:

A user owns a document and shares it with selected users.

**Mandatory Access Control (MAC)**

Access is determined by centrally enforced security classifications and clearance levels.

Example:

A system classifies documents as public, confidential, or restricted.

**Role-Based Access Control (RBAC)**

Access is granted through roles assigned to users.

Example:

An administrator can manage users, while a viewer can only read information.

**Attribute-Based Access Control (ABAC)**

Access decisions depend on attributes associated with users, resources, actions, and the environment.

Example:

A user can access a document when they belong to the same department and have the required clearance.

**Relationship-Based Access Control (ReBAC)**

Access decisions depend on relationships between users and resources.

Example:

A project member can access documents belonging to that project.

The appropriate model depends on application complexity, resource ownership, organizational requirements, and security policies.

# 🗁 Access Control Matrix

An access control matrix represents the permissions different subjects have over different objects.

Example:

| Subject | Users | Articles | Settings |
| --- | --- | --- | --- |
| Admin | Read, Write, Delete | Read, Write, Delete | Read, Write |
| Editor | Read | Read, Write | None |
| Viewer | Read | Read | None |

This matrix makes access policies easier to understand.

It can also help identify excessive permissions and missing restrictions.

A real application may represent the same information through roles, permissions, resource policies, or ACLs rather than maintaining a literal matrix.

# 🗁 Access Control Lists

An Access Control List (ACL) associates access permissions with a particular resource.

Example:

```javascript
const document = {
  id: "document-123",

  ownerId: "user-001",

  permissions: [
    {
      userId: "user-002",
      actions: ["read"]
    },
    {
      userId: "user-003",
      actions: ["read", "update"]
    }
  ]
};
```

The backend checks whether the requester appears in the document's access list and whether the requested action is permitted.

ACLs are useful for:

* Document-sharing platforms.
* File-management systems.
* Collaborative applications.
* Project-management systems.
* Resource-specific sharing.

# 🗁 Permission-Based Access Control

Permission-based access control evaluates explicit permissions rather than relying exclusively on role names.

Example permissions:

```text
users:read
users:create
users:update
users:delete

articles:read
articles:create
articles:update
articles:delete

settings:read
settings:update
```

A user may receive permissions directly or through assigned roles.

Example:

```javascript
const user = {
  id: "user-123",

  permissions: [
    "articles:read",
    "articles:create",
    "articles:update"
  ]
};
```

A reusable permission checker:

```javascript
function hasPermission(user, permission) {
  return user.permissions?.includes(permission) ?? false;
}
```

Usage:

```javascript
if (!hasPermission(user, "articles:delete")) {
  throw new Error("Forbidden");
}
```

This approach makes application access policies more granular and easier to maintain.

# 🗁 Role and Permission Hierarchies

Larger applications often organize permissions into roles.

Example:

```text
Admin
  |
  +---- users:read
  +---- users:create
  +---- users:update
  +---- users:delete
  +---- articles:read
  +---- articles:create
  +---- articles:update
  +---- articles:delete

Editor
  |
  +---- articles:read
  +---- articles:create
  +---- articles:update

Viewer
  |
  +---- articles:read
```

The backend resolves a user's effective permissions from their assigned roles.

This avoids repeatedly defining individual permissions for every user.

Role hierarchies should be designed carefully. Inheriting permissions from another role can unintentionally grant excessive access.

# 🗁 Resource-Level Access Control

Resource-level access control evaluates permissions for a specific resource rather than relying only on general roles.

Consider:

```http
GET /api/documents/123
```

The application must determine whether the requester can access document `123`.

Possible rules:

* The requester owns the document.
* The requester has been explicitly granted access.
* The requester belongs to the document's project.
* The requester has an administrative permission.

Example:

```javascript
async function canReadDocument(user, documentId) {
  const document = await documentRepository.findById(
    documentId
  );

  if (!document) {
    return false;
  }

  const isOwner = document.ownerId === user.id;

  const hasPermission = document.permissions.some(
    permission =>
      permission.userId === user.id &&
      permission.actions.includes("read")
  );

  const isAdmin = user.permissions.includes(
    "documents:read:any"
  );

  return isOwner || hasPermission || isAdmin;
}
```

This example demonstrates the policy decision. In production, retrieve and evaluate the resource efficiently and consistently, preferably through a dedicated policy service.

# 🗁 Ownership-Based Access Control

Ownership-based access control grants access based on the relationship between a user and a resource.

Example:

```javascript
function canUpdateArticle(user, article) {
  return article.ownerId === user.id;
}
```

This policy allows users to update their own articles.

Administrative access can be added explicitly:

```javascript
function canUpdateArticle(user, article) {
  const isOwner = article.ownerId === user.id;

  const isAdmin = user.permissions.includes(
    "articles:update:any"
  );

  return isOwner || isAdmin;
}
```

Ownership checks are especially important in applications containing user-specific resources.

# 🗁 Multi-Tenant Access Control

Multi-tenant applications serve multiple organizations or customers using shared infrastructure.

Each tenant must have an appropriate data and access boundary.

Example:

```text
Application
   |
   +---- Tenant A
   |       |
   |       +---- Users
   |       +---- Projects
   |       +---- Documents
   |
   +---- Tenant B
           |
           +---- Users
           +---- Projects
           +---- Documents
```

A user from Tenant A should not access Tenant B's private resources.

Example:

```javascript
async function getProject(user, projectId) {
  const project = await projectRepository.findById(
    projectId
  );

  if (!project) {
    return null;
  }

  if (project.tenantId !== user.tenantId) {
    return null;
  }

  return project;
}
```

The tenant identity must be derived from a trusted authentication context or verified membership, not blindly accepted from a client request.

For stronger isolation, include tenant restrictions in database queries and enforce them through additional database-level controls where appropriate.

# 🗁 Policy-Based Access Control

Policy-Based Access Control (PBAC) evaluates access using centralized policies.

A policy defines the conditions under which a particular action is permitted.

Example:

```javascript
function canDeleteArticle(user, article) {
  if (user.status !== "active") {
    return false;
  }

  if (user.permissions.includes("articles:delete:any")) {
    return true;
  }

  return article.ownerId === user.id;
}
```

A policy service can centralize these decisions:

```javascript
const articlePolicy = {
  canRead(user, article) {
    return (
      article.ownerId === user.id ||
      user.permissions.includes("articles:read:any")
    );
  },

  canUpdate(user, article) {
    return (
      article.ownerId === user.id ||
      user.permissions.includes("articles:update:any")
    );
  },

  canDelete(user, article) {
    return user.permissions.includes(
      "articles:delete:any"
    );
  }
};
```

Usage:

```javascript
if (!articlePolicy.canUpdate(user, article)) {
  throw new Error("Forbidden");
}
```

Centralized policies make complex access rules easier to test, review, and maintain.

# 🗁 Access Control Enforcement Points

An access control system can enforce decisions at different architectural layers.

**API Gateway**

Controls access to incoming API requests.

Useful for:

* API key validation.
* Authentication integration.
* Request-level restrictions.
* Rate limiting.

An API gateway cannot replace application-level resource authorization.

**Middleware**

Checks authentication and broad access requirements before a route handler executes.

Useful for:

* Authentication checks.
* Permission checks.
* Request context initialization.

**Guards**

In frameworks such as NestJS, guards determine whether a request can continue to a protected handler.

Useful for:

* Role checks.
* Permission checks.
* Authentication enforcement.

**Service Layer**

Enforces business-specific access policies.

Useful for:

* Ownership checks.
* Resource-level permissions.
* Tenant isolation.
* Complex business rules.

**Database Layer**

Enforces data access boundaries through database permissions, restricted queries, row-level security, and other database controls.

Defense in depth means using appropriate enforcement at multiple layers rather than trusting a single access-control check.

# 🗁 Access Control in Express

Express applications can use middleware to enforce access policies.

Example permission middleware:

```javascript
function requirePermission(permission) {
  return (req, res, next) => {
    const user = req.user;

    if (!user) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const allowed = user.permissions?.includes(
      permission
    );

    if (!allowed) {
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
  "/articles/:id",
  authenticate,
  requirePermission("articles:delete"),
  deleteArticle
);
```

For resource-level policies, perform the resource lookup and authorization in the service layer:

```javascript
async function updateArticle(user, articleId, data) {
  const article = await articleRepository.findById(
    articleId
  );

  if (!article) {
    throw new Error("Article not found");
  }

  if (!articlePolicy.canUpdate(user, article)) {
    throw new Error("Forbidden");
  }

  return articleRepository.update(articleId, data);
}
```

This ensures that the authorization decision is based on the actual resource being modified.

# 🗁 Access Control in NestJS

NestJS supports access control through guards, decorators, providers, and custom policy services.

A permission decorator:

```typescript
import { SetMetadata } from "@nestjs/common";

export const PERMISSIONS_KEY = "permissions";

export const RequirePermissions = (
  ...permissions: string[]
) => SetMetadata(PERMISSIONS_KEY, permissions);
```

A permission guard:

```typescript
import {
  CanActivate,
  ExecutionContext,
  ForbiddenException,
  Injectable
} from "@nestjs/common";

import { Reflector } from "@nestjs/core";

@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector
  ) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredPermissions =
      this.reflector.getAllAndOverride<string[]>(
        PERMISSIONS_KEY,
        [
          context.getHandler(),
          context.getClass()
        ]
      );

    if (!requiredPermissions?.length) {
      return true;
    }

    const request = context
      .switchToHttp()
      .getRequest();

    const user = request.user;

    if (!user) {
      throw new ForbiddenException();
    }

    const hasPermissions = requiredPermissions.every(
      permission =>
        user.permissions?.includes(permission)
    );

    if (!hasPermissions) {
      throw new ForbiddenException();
    }

    return true;
  }
}
```

Apply the guard:

```typescript
import {
  Controller,
  Delete,
  UseGuards
} from "@nestjs/common";

@Controller("articles")
@UseGuards(AuthGuard, PermissionsGuard)
export class ArticlesController {
  @Delete(":id")
  @RequirePermissions("articles:delete")
  deleteArticle() {
    return {
      message: "Article deleted"
    };
  }
}
```

This example requires `AuthGuard` to establish the trusted `request.user` before the permissions guard executes.

For resource ownership and more complex business policies, use a dedicated authorization service rather than relying only on static route metadata.

# 🗁 Database-Level Access Control

Application-level authorization is important, but database-level controls can provide another security boundary.

Common techniques include:

* Database users with restricted privileges.
* Separate read-only and read-write connections.
* Tenant-aware queries.
* Row-Level Security (RLS).
* Schema-level permissions.
* Stored procedure permissions.

Example SQL using PostgreSQL Row-Level Security:

```sql
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

CREATE POLICY document_tenant_policy
ON documents
USING (
  tenant_id = current_setting('app.tenant_id')::uuid
)
WITH CHECK (
  tenant_id = current_setting('app.tenant_id')::uuid
);
```

The application must establish the tenant context securely within the appropriate database transaction.

For connection-pooled applications, ensure that tenant context cannot leak between requests. Transaction-scoped settings and correct connection management are important.

Database policies should complement application authorization, not replace it.

# 🗁 Default Deny and Least Privilege

Two foundational principles guide secure access control.

**Default Deny**

Deny access unless an explicit policy permits the operation.

```javascript
function canAccess(user, resource, action) {
  const policy = findApplicablePolicy(
    user,
    resource,
    action
  );

  return policy?.effect === "allow";
}
```

If no applicable policy exists, access is denied.

**Least Privilege**

Give users and services only the minimum permissions required for their responsibilities.

Examples:

* A reporting service receives read-only database access.
* A viewer cannot modify documents.
* A background worker can process only its assigned jobs.
* A regular user cannot manage application roles.

These principles reduce the impact of compromised accounts, incorrect configurations, and software vulnerabilities.

# 🗁 Separation of Duties

Separation of Duties (SoD) divides sensitive responsibilities among multiple users or roles.

This prevents one person or account from controlling an entire critical workflow.

Example:

```text
Employee
   |
   | Creates Payment
   v
Payment Review
   |
   | Approved by Different User
   v
Payment Execution
```

A user who creates a payment may not be allowed to approve that same payment.

Separation of duties is useful in:

* Financial systems.
* Enterprise applications.
* Administrative platforms.
* Compliance-sensitive environments.
* Deployment and release workflows.

# 🗁 Access Control Auditing

Access control auditing records important access decisions and permission changes.

Useful audit events include:

* Successful privileged operations.
* Denied access attempts.
* Role assignments.
* Permission changes.
* Tenant membership changes.
* Administrative account modifications.
* Sensitive resource deletion.

Example audit event:

```json
{
  "event": "authorization.denied",
  "principalId": "user-123",
  "resource": "article-456",
  "action": "delete",
  "timestamp": "2026-11-22T10:30:00.000Z"
}
```

Audit logs should avoid exposing passwords, session IDs, access tokens, API keys, or other authentication secrets.

They should also be protected against unauthorized modification and retention policies should reflect operational and compliance requirements.

# 🗁 Access Control Security Best Practices

* Enforce access decisions on the backend.
* Use default deny.
* Apply least privilege.
* Verify resource ownership.
* Enforce tenant isolation.
* Validate every sensitive operation.
* Never trust client-supplied roles or permissions.
* Centralize complex authorization policies.
* Use database-level restrictions where appropriate.
* Prevent mass assignment of privileged fields.
* Review permission assignments regularly.
* Revoke permissions when responsibilities change.
* Audit sensitive operations.
* Test both permitted and denied access paths.
* Avoid exposing resource existence when the application requires concealment.
* Ensure background workers and internal services follow access policies.

# 🗁 Common Access Control Vulnerabilities

| Vulnerability | Description | Protection |
| --- | --- | --- |
| Broken Access Control | Access restrictions are missing or incorrectly enforced | Centralized server-side enforcement |
| IDOR | Changing resource identifiers exposes unauthorized data | Resource ownership checks |
| Privilege Escalation | A user gains excessive privileges | Strict role and permission management |
| Horizontal Privilege Escalation | One user accesses another user's resources | Ownership and relationship checks |
| Vertical Privilege Escalation | A lower-privilege user accesses administrative functions | Role and permission enforcement |
| Tenant Isolation Failure | One tenant accesses another tenant's data | Tenant-aware access policies |
| Mass Assignment | Users modify protected fields | Explicit writable-field allowlists |
| Insecure Direct Object Reference | Resource identifiers are treated as authorization | Verify access independently of identifiers |
| Confused Deputy | A privileged component performs an operation without correctly checking the requester's authority | Preserve and validate the original principal and permissions |

# 🗁 Access Control Testing

Access control tests should verify the application's complete permission model.

**Identity tests**

* Unauthenticated users cannot access protected resources.
* Authenticated identities are established correctly.
* Untrusted client-supplied roles are ignored.

**Permission tests**

* Users with required permissions can perform permitted operations.
* Users without required permissions are rejected.
* Permission changes take effect according to the application's policy.

**Resource tests**

* Users can access their own resources.
* Users cannot access unrelated private resources.
* Ownership changes are handled correctly.
* Deleted resources cannot be accessed.

**Tenant isolation tests**

* Tenant A cannot read Tenant B's resources.
* Tenant A cannot modify Tenant B's records.
* Tenant context cannot be changed through untrusted request parameters.
* Background workers respect tenant boundaries.

**Administrative tests**

* Only authorized administrators can modify roles.
* Users cannot grant themselves privileges.
* Sensitive operations respect separation-of-duties rules.
* Revoked permissions no longer grant access.

**Database tests**

* Restricted database users cannot perform unauthorized operations.
* Row-level policies enforce tenant boundaries.
* Connection pooling does not leak authorization context.

# 🗁 Key Takeaways

* Access control regulates access to application resources and operations.
* Authentication establishes identity, while authorization evaluates permissions.
* Subjects request actions against protected objects.
* RBAC, ABAC, ACL, ReBAC, and PBAC provide different access-control models.
* Resource-level and ownership checks protect individual records.
* Multi-tenant applications require strict tenant isolation.
* Express middleware and NestJS guards provide reusable enforcement mechanisms.
* Service-layer policies handle complex business authorization.
* Database-level security adds another layer of protection.
* Default deny and least privilege are foundational access-control principles.
* Audit logs help monitor sensitive operations and permission changes.
* Access control must be tested against unauthorized access, privilege escalation, and tenant isolation failures.
