# Role-Based Access Control (RBAC)

Role-Based Access Control (RBAC) is an authorization model that manages access to application resources through roles assigned to users.

Instead of assigning permissions individually to every user, an application defines roles that represent responsibilities or access levels.

Users receive one or more roles, and each role contains a set of permissions.

For example, an e-commerce application might define:

* **Admin:** Manage users, products, orders, and application settings.
* **Manager:** Manage products and process orders.
* **Support:** View customer information and assist with orders.
* **Customer:** View and manage their own orders.

RBAC simplifies authorization management, improves consistency, and makes access policies easier to maintain.

# 🗁 Authentication vs Authorization

Authentication and authorization are different security concepts.

**Authentication** determines who the user is.

**Authorization** determines what an authenticated user is allowed to do.

Example:

```text
User
 |
 | Login
 v
Authentication
 |
 | Identity Verified
 v
Authenticated User
 |
 | Check Roles and Permissions
 v
Authorization
 |
 +------ Allowed ------> Access Resource
 |
 +------ Denied -------> 403 Forbidden
```

A successful login does not automatically grant access to every application resource.

The application must evaluate the user's permissions before allowing protected operations.

# 🗁 RBAC Core Concepts

RBAC consists of several fundamental components.

**User**

An identity that interacts with the application.

Examples:

* Administrator.
* Manager.
* Customer.
* Support agent.

**Role**

A named collection of permissions representing a responsibility or access level.

Examples:

* `admin`
* `manager`
* `support`
* `customer`

**Permission**

An authorization rule describing an allowed operation on a resource.

Examples:

* `users:read`
* `users:create`
* `users:update`
* `users:delete`
* `orders:read`
* `orders:update`

**Resource**

An application object or feature that needs access control.

Examples:

* Users.
* Products.
* Orders.
* Reports.
* Application settings.

**Action**

An operation that can be performed on a resource.

Examples:

* Create.
* Read.
* Update.
* Delete.
* Approve.
* Export.

# 🗁 How RBAC Works

RBAC connects users, roles, and permissions.

The basic relationship is:

```text
User
 |
 | Assigned To
 v
Role
 |
 | Contains
 v
Permissions
 |
 | Control Access To
 v
Resources
```

Example:

```text
User: Alice
 |
 | Role: admin
 v
Admin Role
 |
 +-- users:read
 +-- users:create
 +-- users:update
 +-- users:delete
 +-- products:read
 +-- products:create
 +-- products:update
 +-- products:delete
 +-- orders:read
 +-- orders:update
```

Alice inherits the permissions assigned to the `admin` role.

If Alice receives another role, the effective permissions can include permissions from both roles, depending on the application's authorization policy.

# 🗁 RBAC Permission Design

Permissions should represent specific operations on application resources.

A common naming convention is:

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
```

This naming structure makes permissions understandable and consistent.

A permission should describe a specific capability rather than an entire user category.

For example:

```text
orders:read
```

is more precise than:

```text
can-do-everything
```

Avoid creating unnecessarily broad permissions because they make authorization policies difficult to audit.

# 🗁 Example Role and Permission Matrix

An application can define a permission matrix to document which roles can perform particular operations.

| Permission | Admin | Manager | Support | Customer |
| --- | --- | --- | --- | --- |
| `users:read` | Yes | No | Yes | No |
| `users:create` | Yes | No | No | No |
| `users:delete` | Yes | No | No | No |
| `products:read` | Yes | Yes | Yes | Yes |
| `products:create` | Yes | Yes | No | No |
| `products:update` | Yes | Yes | No | No |
| `orders:read` | Yes | Yes | Yes | Own orders |
| `orders:update` | Yes | Yes | Limited | No |
| `reports:read` | Yes | Yes | No | No |
| `settings:update` | Yes | No | No | No |

The matrix is a useful design and review tool.

However, some permissions require additional conditions.

For example, a customer may read an order only if the order belongs to that customer.

This requires resource-level authorization in addition to role-based permissions.

# 🗁 Database Design for RBAC

A relational database commonly represents RBAC using four tables:

* `users`
* `roles`
* `permissions`
* `user_roles`
* `role_permissions`

The last two are many-to-many relationship tables.

**Users Table**

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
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

**Permissions Table**

```sql
CREATE TABLE permissions (
    id UUID PRIMARY KEY,
    name VARCHAR(150) NOT NULL UNIQUE,
    description TEXT
);
```

**User Roles Table**

```sql
CREATE TABLE user_roles (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,

    PRIMARY KEY (user_id, role_id)
);
```

**Role Permissions Table**

```sql
CREATE TABLE role_permissions (
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,

    PRIMARY KEY (role_id, permission_id)
);
```

The relationships are:

```text
users
  |
  | Many-to-Many
  v
user_roles
  |
  v
roles
  |
  | Many-to-Many
  v
role_permissions
  |
  v
permissions
```

This design allows:

* One user to have multiple roles.
* One role to be assigned to multiple users.
* One role to contain multiple permissions.
* One permission to belong to multiple roles.

For production systems, add indexes, timestamps, audit information, and appropriate constraints based on application requirements.

# 🗁 Assigning Roles to Users

A user can receive one or more roles through the `user_roles` relationship.

Example:

```sql
INSERT INTO user_roles (user_id, role_id)
VALUES (
    '11111111-1111-1111-1111-111111111111',
    '22222222-2222-2222-2222-222222222222'
);
```

This assigns the referenced role to the user.

To retrieve a user's roles:

```sql
SELECT
    r.id,
    r.name,
    r.description
FROM roles r
JOIN user_roles ur ON ur.role_id = r.id
WHERE ur.user_id = '11111111-1111-1111-1111-111111111111';
```

A user may have several roles simultaneously.

The effective permission set is generally the union of permissions granted by those roles, subject to any additional application policies.

# 🗁 Retrieving User Permissions

Permissions can be retrieved by joining the relationship tables.

```sql
SELECT DISTINCT
    p.name
FROM permissions p
JOIN role_permissions rp
    ON rp.permission_id = p.id
JOIN user_roles ur
    ON ur.role_id = rp.role_id
WHERE ur.user_id = '11111111-1111-1111-1111-111111111111';
```

Example result:

```text
users:read
users:create
users:update
products:read
products:update
orders:read
orders:update
```

The application can use these permissions when evaluating protected operations.

# 🗁 Implementing RBAC in Node.js

A simple RBAC implementation can represent roles and permissions as JavaScript objects.

Example:

```javascript
const roles = {
  admin: [
    "users:read",
    "users:create",
    "users:update",
    "users:delete",
    "products:read",
    "products:create",
    "products:update",
    "products:delete",
    "orders:read",
    "orders:update"
  ],

  manager: [
    "products:read",
    "products:create",
    "products:update",
    "orders:read",
    "orders:update"
  ],

  support: [
    "users:read",
    "products:read",
    "orders:read"
  ],

  customer: [
    "products:read",
    "orders:read"
  ]
};
```

This representation is useful for understanding the authorization model.

For production applications, roles and permissions are usually loaded from a database or a centralized authorization service.

# 🗁 Checking User Roles

A role-checking function determines whether a user has a particular role.

```javascript
function hasRole(user, requiredRole) {
  return user.roles?.includes(requiredRole) ?? false;
}
```

Usage:

```javascript
const user = {
  id: "user-123",
  roles: ["manager"]
};

console.log(hasRole(user, "manager"));
// true

console.log(hasRole(user, "admin"));
// false
```

Role checks are useful when access is explicitly tied to a business role.

However, permission checks are generally more flexible for application features.

# 🗁 Checking User Permissions

A permission-checking function evaluates whether a user's assigned roles grant a required permission.

```javascript
function hasPermission(user, requiredPermission) {
  const userRoles = user.roles ?? [];

  return userRoles.some(role =>
    roles[role]?.includes(requiredPermission)
  );
}
```

Usage:

```javascript
const user = {
  id: "user-123",
  roles: ["manager"]
};

console.log(hasPermission(user, "products:update"));
// true

console.log(hasPermission(user, "users:delete"));
// false
```

The function returns `true` when at least one assigned role grants the requested permission.

In a database-backed implementation, the effective permissions should be retrieved from trusted server-side data rather than accepted from an arbitrary client request.

# 🗁 RBAC Middleware in Express

Express middleware can enforce permission requirements before a route handler executes.

First, authentication middleware identifies the user and attaches trusted identity information to the request.

Example authentication middleware:

```javascript
function authenticate(req, res, next) {
  const user = req.authenticatedUser;

  if (!user) {
    return res.status(401).json({
      message: "Authentication required"
    });
  }

  req.user = user;

  next();
}
```

This example assumes an earlier authentication layer has already validated the user's credentials or token and populated `authenticatedUser`.

Now create permission middleware:

```javascript
function requirePermission(permission) {
  return (req, res, next) => {
    if (!hasPermission(req.user, permission)) {
      return res.status(403).json({
        message: "Insufficient permissions"
      });
    }

    next();
  };
}
```

Use it in a route:

```javascript
app.delete(
  "/api/users/:id",
  authenticate,
  requirePermission("users:delete"),
  deleteUser
);
```

Request execution:

```text
Incoming Request
       |
       v
Authentication Middleware
       |
       v
Permission Middleware
       |
       +---- Permission Granted ----> Route Handler
       |
       +---- Permission Denied -----> 403 Forbidden
```

A `401 Unauthorized` response indicates that valid authentication is missing or has failed.

A `403 Forbidden` response indicates that the authenticated identity is not permitted to perform the operation.

# 🗁 Multiple Permission Requirements

Some operations require more than one permission.

For example, exporting user information might require both:

```text
users:read
reports:export
```

An all-permissions middleware can enforce this:

```javascript
function requireAllPermissions(...requiredPermissions) {
  return (req, res, next) => {
    const allowed = requiredPermissions.every(permission =>
      hasPermission(req.user, permission)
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

Every required permission must be granted.

# 🗁 Any-Permission Authorization

Some operations can be performed when a user has at least one of several permissions.

Example:

```javascript
function requireAnyPermission(...requiredPermissions) {
  return (req, res, next) => {
    const allowed = requiredPermissions.some(permission =>
      hasPermission(req.user, permission)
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

This middleware allows access when at least one permission is granted.

# 🗁 RBAC with NestJS

NestJS supports metadata-based authorization using decorators and guards.

A custom decorator can attach required roles to a route.

Example:

```typescript
import { SetMetadata } from "@nestjs/common";

export const ROLES_KEY = "roles";

export const Roles = (...roles: string[]) =>
  SetMetadata(ROLES_KEY, roles);
```

A guard reads the metadata and checks the authenticated user's roles.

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

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    return requiredRoles.some(role =>
      user?.roles?.includes(role)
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

@Controller("users")
@UseGuards(RolesGuard)
export class UsersController {
  @Get()
  @Roles("admin", "manager")
  findAll() {
    return [];
  }
}
```

The example assumes authentication middleware or an authentication guard has already populated `request.user`.

The roles must come from trusted application data.

# 🗁 RBAC vs Permission-Based Authorization

Role checks and permission checks are related but not identical.

A role represents a responsibility.

A permission represents a specific capability.

For example:

```text
Role: manager

Permissions:
- products:read
- products:create
- products:update
- orders:read
- orders:update
```

A route that checks for the `manager` role is directly coupled to that role.

A route that checks for `products:update` depends only on the required capability.

Permission-based checks often make application authorization more flexible because role definitions can change without requiring route changes.

A common design is to use RBAC internally while enforcing permissions at application boundaries.

# 🗁 Role Hierarchies

Some RBAC systems support role hierarchies.

A higher-level role inherits permissions from lower-level roles.

Example:

```text
                 Admin
                   |
             Inherits From
                   |
                Manager
                   |
             Inherits From
                   |
                Support
```

If the hierarchy is defined so that:

* Support can read customer information.
* Manager inherits Support permissions and can manage orders.
* Admin inherits Manager permissions and can manage application settings.

Then an administrator receives all inherited permissions.

Role hierarchies can reduce duplication, but they must be designed carefully.

Avoid creating complicated inheritance structures that make effective permissions difficult to understand.

If hierarchies are supported, prevent cycles and define how inheritance is evaluated.

# 🗁 Resource Ownership and RBAC

RBAC determines which capabilities a role has, but it does not automatically determine which specific records a user may access.

Consider:

```text
Permission: orders:read
```

A customer may have this permission but should only read orders belonging to that customer.

A manager may have the same permission but can read orders across the organization.

This requires additional resource-level authorization.

Example:

```javascript
async function canReadOrder(user, order) {
  if (hasPermission(user, "orders:read")) {
    if (user.roles?.includes("admin")) {
      return true;
    }

    if (user.roles?.includes("manager")) {
      return order.organizationId === user.organizationId;
    }

    return order.userId === user.id;
  }

  return false;
}
```

A route can enforce the policy:

```javascript
app.get(
  "/api/orders/:id",
  authenticate,
  async (req, res, next) => {
    try {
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

      res.json(order);
    } catch (error) {
      next(error);
    }
  }
);
```

This example demonstrates the authorization concept. Production policies should be centralized and should consider tenant boundaries, record visibility, and business rules.

# 🗁 RBAC Security Best Practices

* Follow the principle of least privilege.
* Give users only the roles required for their responsibilities.
* Define permissions explicitly.
* Avoid overly broad roles.
* Validate permissions on the server.
* Never trust roles or permissions supplied by the browser.
* Separate authentication from authorization.
* Protect role-management endpoints.
* Audit role assignments and permission changes.
* Review permissions periodically.
* Remove unnecessary roles when responsibilities change.
* Consider resource ownership and tenant isolation.
* Avoid hardcoding complex authorization policies throughout the application.
* Test both allowed and denied operations.
* Fail closed when authorization information is missing or invalid.

# 🗁 Common RBAC Mistakes

| Mistake | Problem | Better Approach |
| --- | --- | --- |
| Assigning permissions directly to every user | Difficult to maintain at scale | Group permissions into roles |
| Creating too many roles | Increases administrative complexity | Design roles around meaningful responsibilities |
| Using only role checks everywhere | Couples routes to specific role names | Prefer capability-based permission checks where appropriate |
| Trusting frontend role checks | Users can manipulate client-side state | Enforce authorization on the server |
| Giving every user administrator privileges | Violates least privilege | Assign minimal required access |
| Ignoring resource ownership | Users may access other users' records | Add resource-level authorization |
| Hardcoding permissions throughout the application | Creates inconsistent policies | Centralize permission definitions |
| Not auditing role changes | Makes privilege escalation difficult to investigate | Record security-sensitive changes |
| Caching permissions indefinitely | Revoked privileges may remain effective | Define cache invalidation and token/session policies |

# 🗁 Testing RBAC

Authorization should be tested independently from authentication.

For every protected operation, verify both permitted and denied access.

Example test cases:

| Scenario | Expected Result |
| --- | --- |
| Admin reads users | Allowed |
| Admin deletes users | Allowed |
| Manager updates products | Allowed |
| Manager deletes users | Denied |
| Support reads orders | Allowed, subject to applicable scope |
| Customer reads own order | Allowed |
| Customer reads another customer's order | Denied |
| Unauthenticated user accesses protected route | Authentication required |

Example Jest-style unit test:

```javascript
describe("hasPermission", () => {
  it("allows a manager to update products", () => {
    const user = {
      roles: ["manager"]
    };

    expect(
      hasPermission(user, "products:update")
    ).toBe(true);
  });

  it("denies a manager permission to delete users", () => {
    const user = {
      roles: ["manager"]
    };

    expect(
      hasPermission(user, "users:delete")
    ).toBe(false);
  });
});
```

Also test:

* Users with multiple roles.
* Users without assigned roles.
* Unknown roles.
* Missing permission data.
* Role changes during an active session.
* Cross-tenant resource access.
* Unauthorized role assignment attempts.

# 🗁 Key Takeaways

* RBAC is an authorization model based on users, roles, and permissions.
* Users receive roles, and roles contain permissions.
* Permissions describe specific operations on application resources.
* A user can have multiple roles.
* A relational RBAC design commonly uses users, roles, permissions, user-role relationships, and role-permission relationships.
* Permission-based checks are often more flexible than checking role names directly.
* Express middleware and NestJS guards can enforce authorization.
* RBAC alone does not automatically enforce resource ownership or tenant isolation.
* Server-side authorization is mandatory even when the frontend hides unavailable features.
* Least privilege, auditing, testing, and consistent policy management are essential for secure RBAC implementations.
