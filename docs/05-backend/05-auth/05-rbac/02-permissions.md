# Permissions

Permissions are the fundamental building blocks of an application's authorization system.

A permission defines whether an authenticated user can perform a particular operation on a resource.

In a role-based access control (RBAC) system, permissions are assigned to roles, and roles are assigned to users.

For example, an e-commerce application may define:

```text
users:read
users:create
users:update
users:delete

products:read
products:create
products:update
products:delete

orders:read
orders:create
orders:update
orders:cancel
```

A user assigned the `manager` role may receive permission to manage products and orders without having access to administrative user-management operations.

A well-designed permission system provides fine-grained authorization, consistent access policies, and easier security auditing.

# 🗁 Permission Fundamentals

A permission typically consists of three conceptual elements:

* **Subject:** The user or identity requesting access.
* **Action:** The operation the subject wants to perform.
* **Resource:** The application object or feature being accessed.

Example:

```text
Subject: Alice
Action: update
Resource: product

Permission: products:update
```

The authorization system evaluates whether Alice is allowed to update the product.

A permission can also include additional conditions, such as ownership, tenant membership, resource status, or organizational boundaries.

# 🗁 Permission Naming Conventions

A consistent naming convention makes permissions easier to understand and maintain.

A common convention is:

```text
resource:action
```

Examples:

```text
users:read
users:create
users:update
users:delete

products:read
products:create
products:update
products:delete

orders:read
orders:create
orders:update
orders:cancel

reports:read
reports:export

settings:read
settings:update
```

Another convention uses dot notation:

```text
users.read
users.create
users.update
users.delete

products.read
products.create
products.update
products.delete
```

Both conventions are valid design choices.

Choose one convention and apply it consistently throughout the application.

For larger systems, permissions can also represent domain-specific actions:

```text
payments:refund
orders:approve
invoices:issue
users:impersonate
```

Avoid vague permissions such as:

```text
admin
manage
access
full
```

A permission should describe a specific capability.

# 🗁 CRUD Permissions

CRUD stands for Create, Read, Update, and Delete.

These are common operations performed on application resources.

| Operation | Meaning | Example Permission |
| --- | --- | --- |
| Create | Add a new resource | `products:create` |
| Read | View an existing resource | `products:read` |
| Update | Modify an existing resource | `products:update` |
| Delete | Remove a resource | `products:delete` |

Example permission definitions:

```javascript
export const permissions = {
  USERS_READ: "users:read",
  USERS_CREATE: "users:create",
  USERS_UPDATE: "users:update",
  USERS_DELETE: "users:delete",

  PRODUCTS_READ: "products:read",
  PRODUCTS_CREATE: "products:create",
  PRODUCTS_UPDATE: "products:update",
  PRODUCTS_DELETE: "products:delete"
};
```

Keeping permission names in a centralized definition reduces spelling mistakes and inconsistent naming.

Not every resource needs all four CRUD permissions.

For example, an audit log may be read-only, while a payment operation may require specialized actions such as `payments:refund`.

# 🗁 Role-Permission Relationships

Roles group related permissions into meaningful access levels.

Example:

```text
Admin
 |
 +-- users:read
 +-- users:create
 +-- users:update
 +-- users:delete
 +-- products:read
 +-- products:create
 +-- products:update
 +-- products:delete

Manager
 |
 +-- products:read
 +-- products:create
 +-- products:update
 +-- orders:read
 +-- orders:update

Support
 |
 +-- users:read
 +-- orders:read
 +-- orders:update

Customer
 |
 +-- products:read
 +-- orders:read
```

The relationship is many-to-many:

* A role can contain multiple permissions.
* A permission can belong to multiple roles.

A relational database commonly represents this through a `role_permissions` table.

# 🗁 Database Schema for Permissions

A simple permission-management schema can use the following tables.

**Permissions Table**

```sql
CREATE TABLE permissions (
    id UUID PRIMARY KEY,
    name VARCHAR(150) NOT NULL UNIQUE,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Roles Table**

```sql
CREATE TABLE roles (
    id UUID PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT
);
```

**Role Permissions Table**

```sql
CREATE TABLE role_permissions (
    role_id UUID NOT NULL
        REFERENCES roles(id) ON DELETE CASCADE,

    permission_id UUID NOT NULL
        REFERENCES permissions(id) ON DELETE CASCADE,

    PRIMARY KEY (role_id, permission_id)
);
```

The `role_permissions` table connects roles with permissions.

Example permission records:

```sql
INSERT INTO permissions (id, name, description)
VALUES
(
    '11111111-1111-1111-1111-111111111111',
    'products:read',
    'View products'
),
(
    '22222222-2222-2222-2222-222222222222',
    'products:create',
    'Create products'
),
(
    '33333333-3333-3333-3333-333333333333',
    'products:update',
    'Update products'
);
```

Assign permissions to a role:

```sql
INSERT INTO role_permissions (role_id, permission_id)
VALUES
(
    'aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa',
    '11111111-1111-1111-1111-111111111111'
),
(
    'aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa',
    '22222222-2222-2222-2222-222222222222'
),
(
    'aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa',
    '33333333-3333-3333-3333-333333333333'
);
```

The role now receives all three product permissions.

# 🗁 Retrieving Permissions from the Database

The application can retrieve a user's effective permissions through SQL joins.

```sql
SELECT DISTINCT
    p.name AS permission
FROM permissions p
JOIN role_permissions rp
    ON rp.permission_id = p.id
JOIN user_roles ur
    ON ur.role_id = rp.role_id
WHERE ur.user_id = $1;
```

The `$1` parameter represents the user ID supplied through a parameterized database query.

Example result:

```text
products:read
products:create
products:update
orders:read
orders:update
```

The application can use these permissions to evaluate access requests.

# 🗁 Permission Checking

Permission checking determines whether an authenticated user has a required capability.

A simple implementation uses a collection of permissions.

```javascript
function hasPermission(user, requiredPermission) {
  return user.permissions?.includes(requiredPermission) ?? false;
}
```

Usage:

```javascript
const user = {
  id: "user-123",
  permissions: [
    "products:read",
    "products:update"
  ]
};

console.log(
  hasPermission(user, "products:read")
);
// true

console.log(
  hasPermission(user, "products:delete")
);
// false
```

This implementation assumes that `user.permissions` was constructed from trusted server-side authorization data.

A client must never be allowed to decide its own permissions by submitting an arbitrary permission array.

# 🗁 Permission Middleware in Express

Express middleware can protect routes using permission checks.

```javascript
function requirePermission(requiredPermission) {
  return (req, res, next) => {
    const permissions = req.user?.permissions ?? [];

    if (!permissions.includes(requiredPermission)) {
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
app.post(
  "/api/products",
  authenticate,
  requirePermission("products:create"),
  createProduct
);

app.patch(
  "/api/products/:id",
  authenticate,
  requirePermission("products:update"),
  updateProduct
);

app.delete(
  "/api/products/:id",
  authenticate,
  requirePermission("products:delete"),
  deleteProduct
);
```

The `authenticate` middleware must execute before permission middleware.

This ensures that the request contains a verified identity and trusted authorization context.

# 🗁 Multiple Permission Requirements

Some operations require multiple permissions.

For example, exporting customer information might require:

```text
users:read
reports:export
```

An all-permissions middleware requires every specified permission.

```javascript
function requireAllPermissions(...requiredPermissions) {
  return (req, res, next) => {
    const userPermissions = req.user?.permissions ?? [];

    const allowed = requiredPermissions.every(permission =>
      userPermissions.includes(permission)
    );

    if (!allowed) {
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
  "/api/users/export",
  authenticate,
  requireAllPermissions(
    "users:read",
    "reports:export"
  ),
  exportUsers
);
```

The request succeeds only when both permissions are present.

# 🗁 Any-Permission Requirements

Sometimes a user needs at least one of several permissions.

For example, an application may allow access to a reporting page when the user has either general report access or administrative report access.

```javascript
function requireAnyPermission(...requiredPermissions) {
  return (req, res, next) => {
    const userPermissions = req.user?.permissions ?? [];

    const allowed = requiredPermissions.some(permission =>
      userPermissions.includes(permission)
    );

    if (!allowed) {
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
  "/api/reports",
  authenticate,
  requireAnyPermission(
    "reports:read",
    "reports:admin"
  ),
  getReports
);
```

The `some()` method returns `true` when at least one required permission exists.

# 🗁 Permission Wildcards

Some authorization systems support wildcard permissions.

For example:

```text
products:*
```

could represent all product-related permissions.

A broader wildcard might be:

```text
*:read
```

This could represent read access across multiple resource types.

Wildcards can reduce repetitive permission definitions, but they introduce additional complexity.

A basic matcher:

```javascript
function matchesPermission(granted, required) {
  if (granted === "*:*") {
    return true;
  }

  const [grantedResource, grantedAction] = granted.split(":");
  const [requiredResource, requiredAction] = required.split(":");

  return (
    (grantedResource === "*" ||
      grantedResource === requiredResource) &&
    (grantedAction === "*" ||
      grantedAction === requiredAction)
  );
}
```

Usage:

```javascript
console.log(
  matchesPermission("products:*", "products:update")
);
// true

console.log(
  matchesPermission("*:read", "orders:read")
);
// true

console.log(
  matchesPermission("products:read", "orders:read")
);
// false
```

A permission checker can use the matcher:

```javascript
function hasPermission(user, requiredPermission) {
  const permissions = user.permissions ?? [];

  return permissions.some(granted =>
    matchesPermission(granted, requiredPermission)
  );
}
```

This is a simplified wildcard implementation.

A production permission system should define wildcard semantics explicitly, validate permission syntax, and prevent unexpected privilege expansion.

# 🗁 Resource-Level Permissions

A permission may grant access to a resource category without granting access to every individual resource.

For example:

```text
orders:read
```

may allow a customer to read orders that belong to them.

However, it should not automatically allow access to another customer's orders.

Resource-level authorization evaluates both the permission and the requested resource.

Example:

```javascript
async function canReadOrder(user, order) {
  if (!user.permissions?.includes("orders:read")) {
    return false;
  }

  return (
    order.userId === user.id ||
    user.permissions.includes("orders:read:any")
  );
}
```

Usage:

```javascript
const order = await findOrderById(req.params.id);

if (!order) {
  return res.status(404).json({
    message: "Order not found"
  });
}

if (!(await canReadOrder(req.user, order))) {
  return res.status(403).json({
    message: "Access denied"
  });
}
```

This separates general capability checks from access to a particular record.

For complex applications, resource-level policies should be centralized rather than duplicated across controllers.

# 🗁 Permission Scopes

Permission scopes restrict the area in which a permission applies.

Examples:

```text
orders:read:own
orders:read:team
orders:read:organization
orders:read:any
```

These permissions express different access boundaries.

| Permission | Access Scope |
| --- | --- |
| `orders:read:own` | Orders belonging to the current user |
| `orders:read:team` | Orders associated with the user's team |
| `orders:read:organization` | Orders within the user's organization |
| `orders:read:any` | All orders, subject to application policy |

Scopes should be enforced using trusted resource attributes.

For example, a team-scoped permission requires comparing the order's team identifier with the authenticated user's authorized team membership.

Do not rely on a URL parameter alone to establish resource ownership.

# 🗁 Permissions in JWT

An application may include permissions in a JWT access token.

Example payload:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "permissions": [
    "products:read",
    "products:update",
    "orders:read"
  ],
  "iat": 1795363200,
  "exp": 1795364100
}
```

After verifying the token's signature and claims, the API can use its permission claims during authorization.

Example:

```javascript
function hasPermission(user, requiredPermission) {
  return user.permissions?.includes(requiredPermission) ?? false;
}
```

Important considerations:

* JWT claims must be issued by a trusted authorization system.
* Never trust an unsigned or improperly validated token.
* Keep access tokens reasonably short-lived.
* Avoid including unnecessary permissions.
* Consider token size when users have many permissions.
* Define how permission changes take effect.
* Use revocation or session-version strategies when immediate invalidation is required.

A signed JWT is generally self-contained. Changing a user's permissions in the database does not automatically change an already-issued token.

# 🗁 Permission Caching

Applications with database-backed authorization may retrieve permissions frequently.

Loading permissions from the database for every request can create unnecessary overhead.

Caching can improve performance.

Possible strategies:

* In-memory caching for small, single-instance applications.
* Redis for distributed application instances.
* Short-lived authorization context caching.
* Caching permissions within a validated application session.

Example:

```javascript
const permissionCache = new Map();

async function getUserPermissions(userId) {
  const cached = permissionCache.get(userId);

  if (cached && cached.expiresAt > Date.now()) {
    return cached.permissions;
  }

  const permissions = await loadPermissionsFromDatabase(userId);

  permissionCache.set(userId, {
    permissions,
    expiresAt: Date.now() + 60_000
  });

  return permissions;
}
```

This example uses an in-memory cache with a one-minute expiration.

In a distributed application, each instance would have its own memory cache.

A production implementation must define invalidation behavior when:

* A user's role changes.
* A role receives a new permission.
* A permission is removed.
* A user is disabled.
* A security incident requires immediate access revocation.

Cache expiration alone may not provide sufficiently fast revocation for sensitive operations.

# 🗁 Permission Management APIs

An administrative application may expose endpoints for managing permissions and role assignments.

Example API structure:

```text
GET    /api/permissions
GET    /api/permissions/:id
POST   /api/permissions

GET    /api/roles/:id/permissions
POST   /api/roles/:id/permissions
DELETE /api/roles/:id/permissions/:permissionId

GET    /api/users/:id/permissions
```

These endpoints should be restricted to authorized administrative identities.

Not every application needs permission creation APIs.

In many systems, permissions are defined through application migrations or controlled configuration, while administrators can only assign existing permissions to roles.

This prevents arbitrary permission creation from becoming an authorization vulnerability.

# 🗁 Permission Auditing

Permission changes are security-sensitive operations.

Applications should record important authorization changes.

An audit record may include:

```json
{
  "actorId": "admin-123",
  "targetRoleId": "manager-role",
  "permission": "users:delete",
  "action": "permission_removed",
  "timestamp": "2026-11-22T09:00:00Z"
}
```

Useful audit events include:

* Permission created.
* Permission deleted.
* Permission assigned to a role.
* Permission removed from a role.
* Role assigned to a user.
* Role removed from a user.
* Administrative access changed.

Audit logs should be protected against unauthorized modification and should not expose secrets or sensitive credentials.

# 🗁 Permissions in NestJS

NestJS can implement permission-based authorization through metadata and guards.

Create a permission decorator:

```typescript
import { SetMetadata } from "@nestjs/common";

export const PERMISSIONS_KEY = "permissions";

export const RequirePermissions = (...permissions: string[]) =>
  SetMetadata(PERMISSIONS_KEY, permissions);
```

Create a guard:

```typescript
import {
  CanActivate,
  ExecutionContext,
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

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    const userPermissions: string[] =
      user?.permissions ?? [];

    return requiredPermissions.every(permission =>
      userPermissions.includes(permission)
    );
  }
}
```

Apply it to a controller:

```typescript
import {
  Controller,
  Get,
  UseGuards
} from "@nestjs/common";

@Controller("products")
@UseGuards(PermissionsGuard)
export class ProductsController {
  @Get()
  @RequirePermissions("products:read")
  findAll() {
    return [];
  }
}
```

The example uses an all-permissions policy: every required permission must be present.

Authentication must execute before this guard so that `request.user` contains verified identity and authorization information.

For production applications, register guards through the appropriate module providers and centralize permission resolution.

# 🗁 Permission Testing

Permission systems should be tested using both positive and negative test cases.

Example test matrix:

| User | Requested Permission | Expected |
| --- | --- | --- |
| Admin | `users:delete` | Allowed |
| Manager | `products:update` | Allowed |
| Manager | `users:delete` | Denied |
| Support | `orders:read` | Allowed, subject to scope |
| Customer | `orders:read:own` | Allowed for own orders |
| Customer | `orders:read:any` | Denied |
| Unauthenticated | `products:read` | Authentication required |

Example unit test:

```javascript
describe("Permission checking", () => {
  const user = {
    permissions: [
      "products:read",
      "products:update"
    ]
  };

  it("allows an assigned permission", () => {
    expect(
      hasPermission(user, "products:read")
    ).toBe(true);
  });

  it("denies an unassigned permission", () => {
    expect(
      hasPermission(user, "products:delete")
    ).toBe(false);
  });
});
```

Also test:

* Users with multiple roles.
* Missing permission collections.
* Invalid permission names.
* Wildcard behavior.
* Resource ownership.
* Cross-tenant access.
* Permission cache invalidation.
* Permission changes during active sessions.
* Administrative permission escalation attempts.

# 🗁 Permission Security Best Practices

* Define permissions using consistent naming conventions.
* Grant only the permissions required for each responsibility.
* Enforce permissions on the backend.
* Keep permission definitions centralized.
* Validate JWTs before trusting permission claims.
* Separate broad resource permissions from record-level access.
* Apply tenant and ownership restrictions.
* Protect administrative permission-management endpoints.
* Audit permission assignments and changes.
* Define caching and invalidation strategies.
* Test unauthorized access explicitly.
* Fail closed when authorization information is missing.
* Avoid unnecessary wildcard permissions.
* Keep authorization policies understandable and reviewable.

# 🗁 Common Permission Design Mistakes

| Mistake | Problem | Better Approach |
| --- | --- | --- |
| Using vague permission names | Difficult to understand access rules | Use resource-action naming |
| Defining one permission for every application operation | Excessive complexity | Group capabilities appropriately |
| Using broad wildcard permissions everywhere | Accidental privilege expansion | Apply narrowly defined permissions |
| Trusting permissions sent by clients | Privilege escalation | Resolve permissions from trusted server-side data |
| Ignoring resource ownership | Unauthorized record access | Add resource-level checks |
| Embedding too many permissions in JWTs | Large tokens and stale authorization | Use appropriately scoped claims or server-side lookup |
| Caching permissions indefinitely | Revoked access may remain active | Define expiration and invalidation |
| Allowing unrestricted permission creation | Dangerous authorization changes | Restrict permission definitions and assignments |
| Not auditing permission changes | Weak accountability | Record security-sensitive events |

# 🗁 Key Takeaways

* A permission defines an operation an authenticated identity may perform on a resource.
* Permissions are commonly named using a `resource:action` convention.
* CRUD permissions cover create, read, update, and delete operations.
* Roles group permissions into meaningful responsibilities.
* Many-to-many relationships connect roles and permissions.
* Permission middleware and guards enforce access at application boundaries.
* All-permission and any-permission checks support different authorization requirements.
* Wildcards can simplify policies but require carefully defined semantics.
* Resource-level permissions enforce ownership and organizational boundaries.
* JWTs can carry permission claims, but permission changes require an explicit freshness and revocation strategy.
* Permission caching improves performance but requires invalidation policies.
* Administrative permission changes should be audited.
* Effective permission management combines least privilege, server-side enforcement, resource-level authorization, and comprehensive testing.
