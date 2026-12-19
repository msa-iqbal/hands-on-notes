# NestJS Authorization Guards

Authorization is the process of determining whether an authenticated user has permission to perform a particular action or access a particular resource.

Authentication answers:

* Who is making the request?

Authorization answers:

* What is this user allowed to do?

For example, consider an application with three types of users:

| User | Role | Permissions |
| --- | --- | --- |
| Alice | Admin | Manage users, manage products, view reports |
| Bob | Editor | Create and update products |
| Charlie | Viewer | Read products |

All three users may successfully authenticate.

However, they should not have identical access to application resources.

An authorization guard evaluates the authenticated user's roles, permissions, or policies before allowing a protected operation.

# 🗁 Authentication vs Authorization Guards

NestJS uses guards for both authentication and authorization, but their responsibilities are different.

| Authentication Guard | Authorization Guard |
| --- | --- |
| Verifies identity | Verifies access permissions |
| Checks credentials | Checks roles or permissions |
| Establishes authenticated user | Evaluates authenticated user's privileges |
| Commonly uses JWT or sessions | Commonly uses RBAC or policies |
| Rejects unauthenticated requests | Rejects unauthorized requests |

A typical request lifecycle:

```text
Incoming Request
       |
       v
Authentication Guard
       |
       +----> Unauthenticated
       |            |
       |            v
       |       401 Unauthorized
       |
       v
Authenticated User
       |
       v
Authorization Guard
       |
       +----> Insufficient Permission
       |            |
       |            v
       |       403 Forbidden
       |
       v
Controller Handler
       |
       v
Application Logic
```

An authentication guard establishes who the user is.

An authorization guard determines whether that user can perform the requested operation.

# 🗁 Understanding Role-Based Access Control

Role-Based Access Control (RBAC) is an authorization model in which permissions are assigned to roles, and roles are assigned to users.

For example:

```text
Permissions
    |
    +---- users:read
    |
    +---- users:create
    |
    +---- users:update
    |
    +---- users:delete
    |
    +---- products:read
    |
    +---- products:create
    |
    +---- products:update
    |
    +---- products:delete
          |
          v
        Roles
          |
          +---- Admin
          |
          +---- Editor
          |
          +---- Viewer
                  |
                  v
                 Users
```

A possible role configuration:

| Permission | Admin | Editor | Viewer |
| --- | --- | --- | --- |
| Read users | Yes | No | No |
| Create users | Yes | No | No |
| Delete users | Yes | No | No |
| Read products | Yes | Yes | Yes |
| Create products | Yes | Yes | No |
| Update products | Yes | Yes | No |
| Delete products | Yes | No | No |

This model makes it easier to manage access across a growing application.

# 🗁 Defining User Roles

Start by defining the roles available in the application.

Create:

`auth/enums/role.enum.ts`

```typescript
export enum Role {
  ADMIN = 'admin',
  EDITOR = 'editor',
  VIEWER = 'viewer',
}
```

Enums provide consistent role identifiers throughout the application.

Instead of comparing arbitrary strings, use the defined values.

Example:

```typescript
const user = {
  id: 1,
  email: 'alice@example.com',
  roles: [Role.ADMIN],
};
```

A user may have one role or multiple roles depending on the authorization model.

For a simple application, a single role property may be sufficient:

```typescript
const user = {
  id: 1,
  email: 'alice@example.com',
  role: Role.ADMIN,
};
```

The examples in this document use a `roles` array to support multiple roles.

# 🗁 Creating a Roles Decorator

NestJS provides `SetMetadata()` for attaching metadata to controllers and route handlers.

Create:

`auth/decorators/roles.decorator.ts`

```typescript
import {
  SetMetadata,
} from '@nestjs/common';

import { Role } from '../enums/role.enum';

export const ROLES_KEY = 'roles';

export const Roles = (...roles: Role[]) =>
  SetMetadata(ROLES_KEY, roles);
```

The `Roles()` decorator stores the required roles as metadata.

Example:

```typescript
@Roles(Role.ADMIN)
@Get('users')
findAllUsers() {
  return this.usersService.findAll();
}
```

This endpoint requires the administrator role.

You can specify multiple acceptable roles:

```typescript
@Roles(Role.ADMIN, Role.EDITOR)
@Post('products')
createProduct() {
  return this.productsService.create();
}
```

In this example, either an administrator or an editor can access the endpoint.

# 🗁 Understanding Reflector

NestJS provides the `Reflector` class for reading metadata.

It is particularly useful when building reusable authorization guards.

Import it from:

```typescript
import {
  Reflector,
} from '@nestjs/core';
```

The `getAllAndOverride()` method reads metadata from multiple targets and returns the first defined value according to their order.

Example:

```typescript
const roles = this.reflector.getAllAndOverride<Role[]>(
  ROLES_KEY,
  [
    context.getHandler(),
    context.getClass(),
  ],
);
```

The targets are:

* `context.getHandler()` — the current route handler.
* `context.getClass()` — the controller class.

This allows route-level metadata to override controller-level metadata.

# 🗁 Creating a Roles Authorization Guard

Create:

`auth/guards/roles.guard.ts`

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  ForbiddenException,
} from '@nestjs/common';

import {
  Reflector,
} from '@nestjs/core';

import { ROLES_KEY } from '../decorators/roles.decorator';
import { Role } from '../enums/role.enum';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector,
  ) {}

  canActivate(
    context: ExecutionContext,
  ): boolean {
    const requiredRoles =
      this.reflector.getAllAndOverride<Role[]>(
        ROLES_KEY,
        [
          context.getHandler(),
          context.getClass(),
        ],
      );

    if (!requiredRoles || requiredRoles.length === 0) {
      return true;
    }

    const request = context
      .switchToHttp()
      .getRequest();

    const user = request.user;

    if (!user) {
      throw new ForbiddenException(
        'Authenticated user not found',
      );
    }

    const hasRequiredRole = requiredRoles.some(
      (role) => user.roles?.includes(role),
    );

    if (!hasRequiredRole) {
      throw new ForbiddenException(
        'Insufficient permissions',
      );
    }

    return true;
  }
}
```

The guard performs these operations:

* Retrieves required roles from metadata.
* Allows the request if no role requirements exist.
* Retrieves the authenticated user from the request.
* Checks whether the user has at least one required role.
* Rejects the request when the user does not have an acceptable role.

The guard assumes that an authentication mechanism has already populated `request.user`.

# 🗁 Understanding Some and Every

JavaScript provides useful array methods for authorization checks.

**Using `some()`**

Returns `true` if at least one element satisfies the condition.

```typescript
const requiredRoles = [
  Role.ADMIN,
  Role.EDITOR,
];

const userRoles = [
  Role.EDITOR,
];

const allowed = requiredRoles.some(
  (role) => userRoles.includes(role),
);

console.log(allowed); // true
```

This implements an OR condition.

The user needs at least one of the required roles.

**Using `every()`**

Returns `true` only if every element satisfies the condition.

```typescript
const requiredPermissions = [
  'products:read',
  'products:update',
];

const userPermissions = [
  'products:read',
  'products:update',
];

const allowed = requiredPermissions.every(
  (permission) => userPermissions.includes(permission),
);

console.log(allowed); // true
```

This implements an AND condition.

The user must possess every required permission.

Choose the correct behavior based on the authorization requirements.

# 🗁 Applying Authorization Guards to Routes

Use `@UseGuards()` to activate the authorization guard.

Example:

```typescript
import {
  Controller,
  Get,
  UseGuards,
} from '@nestjs/common';

import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';
import { RolesGuard } from '../auth/guards/roles.guard';

import { Roles } from '../auth/decorators/roles.decorator';
import { Role } from '../auth/enums/role.enum';

@Controller('admin')
@UseGuards(
  JwtAuthGuard,
  RolesGuard,
)
export class AdminController {
  @Roles(Role.ADMIN)
  @Get('dashboard')
  getDashboard() {
    return {
      message: 'Administrator dashboard',
    };
  }
}
```

The request must pass both guards:

* `JwtAuthGuard` verifies authentication.
* `RolesGuard` checks the required role.

The controller handler executes only after both guards allow the request.

# 🗁 Applying Guards at Different Levels

NestJS allows guards to be applied at different levels.

**Method-level guards**

Protect a specific route.

```typescript
@Controller('users')
export class UsersController {
  @UseGuards(
    JwtAuthGuard,
    RolesGuard,
  )
  @Roles(Role.ADMIN)
  @Delete(':id')
  deleteUser() {
    return {
      message: 'User deleted',
    };
  }
}
```

**Controller-level guards**

Protect every route in a controller.

```typescript
@Controller('admin')
@UseGuards(
  JwtAuthGuard,
  RolesGuard,
)
export class AdminController {
  @Roles(Role.ADMIN)
  @Get('dashboard')
  dashboard() {
    return {
      message: 'Admin dashboard',
    };
  }

  @Roles(Role.ADMIN, Role.EDITOR)
  @Get('reports')
  reports() {
    return {
      message: 'Reports',
    };
  }
}
```

**Global guards**

Protect routes across the application.

```typescript
import {
  APP_GUARD,
} from '@nestjs/core';

@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
    {
      provide: APP_GUARD,
      useClass: RolesGuard,
    },
  ],
})
export class AppModule {}
```

When guards are registered globally, the authentication guard should execute before the authorization guard so that `request.user` is available.

Using `APP_GUARD` also allows NestJS dependency injection to resolve guard dependencies.

# 🗁 Controller-Level and Method-Level Role Metadata

You can define default roles for an entire controller and override them for individual methods.

Example:

```typescript
@Controller('admin')
@Roles(Role.ADMIN)
export class AdminController {
  @Get('dashboard')
  dashboard() {
    return 'Admin dashboard';
  }

  @Roles(Role.ADMIN, Role.EDITOR)
  @Get('reports')
  reports() {
    return 'Reports';
  }
}
```

The dashboard requires an administrator.

The reports endpoint allows either an administrator or an editor.

Because the guard uses `getAllAndOverride()`, method-level metadata takes precedence over controller-level metadata.

If no method-level role metadata exists, the controller-level metadata applies.

# 🗁 Implementing Permission-Based Authorization

Roles are useful for broad access control, but large applications often need more granular permissions.

For example, an editor might have permission to update products but not delete them.

Instead of assigning permissions directly through hardcoded role checks, define explicit permissions.

Create:

`auth/enums/permission.enum.ts`

```typescript
export enum Permission {
  USERS_READ = 'users:read',
  USERS_CREATE = 'users:create',
  USERS_UPDATE = 'users:update',
  USERS_DELETE = 'users:delete',

  PRODUCTS_READ = 'products:read',
  PRODUCTS_CREATE = 'products:create',
  PRODUCTS_UPDATE = 'products:update',
  PRODUCTS_DELETE = 'products:delete',
}
```

A user's permissions may be determined from database records or from the user's roles.

Example:

```typescript
const user = {
  id: 10,
  email: 'bob@example.com',

  roles: [
    Role.EDITOR,
  ],

  permissions: [
    Permission.PRODUCTS_READ,
    Permission.PRODUCTS_CREATE,
    Permission.PRODUCTS_UPDATE,
  ],
};
```

The authorization system can now check permissions independently of role names.

# 🗁 Creating a Permissions Decorator

Create:

`auth/decorators/permissions.decorator.ts`

```typescript
import {
  SetMetadata,
} from '@nestjs/common';

import {
  Permission,
} from '../enums/permission.enum';

export const PERMISSIONS_KEY = 'permissions';

export const Permissions = (
  ...permissions: Permission[]
) =>
  SetMetadata(
    PERMISSIONS_KEY,
    permissions,
  );
```

Use it on an endpoint:

```typescript
@Permissions(Permission.PRODUCTS_UPDATE)
@Patch(':id')
updateProduct() {
  return {
    message: 'Product updated',
  };
}
```

This endpoint requires the `products:update` permission.

# 🗁 Creating a Permissions Guard

Create:

`auth/guards/permissions.guard.ts`

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  ForbiddenException,
} from '@nestjs/common';

import {
  Reflector,
} from '@nestjs/core';

import {
  PERMISSIONS_KEY,
} from '../decorators/permissions.decorator';

import {
  Permission,
} from '../enums/permission.enum';

@Injectable()
export class PermissionsGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector,
  ) {}

  canActivate(
    context: ExecutionContext,
  ): boolean {
    const requiredPermissions =
      this.reflector.getAllAndOverride<Permission[]>(
        PERMISSIONS_KEY,
        [
          context.getHandler(),
          context.getClass(),
        ],
      );

    if (
      !requiredPermissions ||
      requiredPermissions.length === 0
    ) {
      return true;
    }

    const request = context
      .switchToHttp()
      .getRequest();

    const user = request.user;

    if (!user) {
      throw new ForbiddenException(
        'Authenticated user not found',
      );
    }

    const userPermissions: Permission[] =
      user.permissions ?? [];

    const hasPermissions =
      requiredPermissions.every(
        (permission) =>
          userPermissions.includes(permission),
      );

    if (!hasPermissions) {
      throw new ForbiddenException(
        'Insufficient permissions',
      );
    }

    return true;
  }
}
```

This guard requires the user to have every permission declared by the endpoint.

For example:

```typescript
@Permissions(
  Permission.PRODUCTS_READ,
  Permission.PRODUCTS_UPDATE,
)
@Patch(':id')
updateProduct() {
  return {
    message: 'Product updated',
  };
}
```

The user must have both permissions.

# 🗁 Combining Roles and Permissions

Roles and permissions can work together.

Roles provide a convenient way to group permissions.

For example:

```typescript
const rolePermissions = {
  [Role.ADMIN]: [
    Permission.USERS_READ,
    Permission.USERS_CREATE,
    Permission.USERS_UPDATE,
    Permission.USERS_DELETE,
    Permission.PRODUCTS_READ,
    Permission.PRODUCTS_CREATE,
    Permission.PRODUCTS_UPDATE,
    Permission.PRODUCTS_DELETE,
  ],

  [Role.EDITOR]: [
    Permission.PRODUCTS_READ,
    Permission.PRODUCTS_CREATE,
    Permission.PRODUCTS_UPDATE,
  ],

  [Role.VIEWER]: [
    Permission.PRODUCTS_READ,
  ],
};
```

The application can resolve permissions from the user's assigned roles.

Example:

```typescript
function resolvePermissions(
  roles: Role[],
): Permission[] {
  return [
    ...new Set(
      roles.flatMap(
        (role) => rolePermissions[role] ?? [],
      ),
    ),
  ];
}
```

A user with multiple roles receives the combined set of permissions.

In a production application, role-permission relationships are often stored in a database rather than maintained in a hardcoded object.

# 🗁 Resource-Level Authorization

Role-based and permission-based checks do not solve every authorization problem.

Consider this endpoint:

```http
GET /users/42
```

A user may have permission to read their own profile but not other users' profiles.

This requires resource-level authorization.

Example:

```typescript
@Get(':id')
async getUser(
  @Param('id', ParseIntPipe) id: number,
  @CurrentUser() currentUser: AuthenticatedUser,
) {
  if (
    currentUser.id !== id &&
    !currentUser.roles.includes(Role.ADMIN)
  ) {
    throw new ForbiddenException(
      'You cannot access this user',
    );
  }

  return this.usersService.findById(id);
}
```

This example demonstrates the concept, but resource authorization should generally be encapsulated in a policy or service rather than repeated throughout controllers.

Resource-level checks should be performed using trusted user identity and the actual resource ownership information retrieved by the backend.

# 🗁 Understanding Authorization Policies

An authorization policy describes the conditions under which an action is allowed.

For example:

* Administrators can update any product.
* Editors can update products they own.
* Viewers can only read published products.
* Users can update their own profile.
* Only administrators can delete accounts.

Policies are useful when access decisions depend on more than a role or permission string.

A policy can evaluate:

* User identity.
* Roles.
* Permissions.
* Resource ownership.
* Resource state.
* Organization membership.
* Request context.
* Business rules.

Example:

```typescript
interface User {
  id: number;
  roles: Role[];
}

interface Product {
  id: number;
  ownerId: number;
  published: boolean;
}

function canUpdateProduct(
  user: User,
  product: Product,
): boolean {
  if (user.roles.includes(Role.ADMIN)) {
    return true;
  }

  return product.ownerId === user.id;
}
```

This policy allows administrators to update any product and other users to update only their own products.

# 🗁 Understanding RBAC, ABAC, and ReBAC

Authorization systems can use different access-control models.

**RBAC — Role-Based Access Control**

Access is based on assigned roles.

Example:

```text
User -> Editor -> products:update
```

**ABAC — Attribute-Based Access Control**

Access is determined by evaluating attributes of the user, resource, action, and environment.

Example:

```text
User.department === Resource.department
```

**ReBAC — Relationship-Based Access Control**

Access is determined by relationships between users and resources.

Example:

```text
User is a member of the resource's organization
```

Comparison:

| Model | Main concept | Example |
| --- | --- | --- |
| RBAC | Roles | Admin can delete users |
| ABAC | Attributes | Employees access records in their department |
| ReBAC | Relationships | Organization members access organization projects |

A small application may work well with RBAC.

Applications with complex business relationships may require ABAC, ReBAC, or a combination of authorization models.

# 🗁 Authorization Guard Execution Order

When multiple guards are applied to a route, their execution order matters.

For example:

```typescript
@UseGuards(
  JwtAuthGuard,
  RolesGuard,
  PermissionsGuard,
)
@Get('admin/reports')
getReports() {
  return this.reportsService.findAll();
}
```

The expected order is:

```text
JwtAuthGuard
      |
      v
RolesGuard
      |
      v
PermissionsGuard
      |
      v
Controller Handler
```

If any guard returns `false` or throws an exception, later guards and the route handler do not execute.

A useful design principle is to establish identity before evaluating access permissions.

# 🗁 Handling Unauthorized Access

HTTP provides two important status codes for access control.

**401 Unauthorized**

Despite its name, this status generally means the request has not been successfully authenticated.

Examples:

* Missing access token.
* Invalid credentials.
* Expired access token.
* Invalid session.

**403 Forbidden**

The user has been authenticated but does not have permission to access the requested resource.

Examples:

* Viewer attempting to delete a product.
* Editor attempting to access an administrator-only endpoint.
* User attempting to modify another user's private resource.

Comparison:

| Status | Meaning |
| --- | --- |
| `401` | Authentication is missing or invalid |
| `403` | Authentication succeeded, but access is denied |

Use the correct status code to communicate the access-control result.

# 🗁 Testing Authorization Guards

Authorization guards should be tested against different roles and permission combinations.

For example:

| User | Required role | Expected result |
| --- | --- | --- |
| Admin | Admin | Allow |
| Editor | Admin | Deny |
| Viewer | Viewer | Allow |
| Unauthenticated | Admin | Authentication failure |

Permission testing:

| User permissions | Required permissions | Expected result |
| --- | --- | --- |
| `products:read` | `products:read` | Allow |
| `products:update` | `products:update` | Allow |
| `products:read` | `products:update` | Deny |
| `products:read`, `products:update` | Both | Allow |

Important test scenarios:

* User has the required role.
* User has a different role.
* User has multiple roles.
* User has every required permission.
* User is missing one required permission.
* No role or permission metadata exists.
* Controller-level metadata is applied.
* Method-level metadata overrides controller metadata.
* Unauthenticated requests are rejected by the authentication guard.
* Resource ownership is checked correctly.

Use unit tests for isolated policy and guard behavior, and end-to-end tests for the complete authentication and authorization flow.

# 🗁 Common Authorization Mistakes

**Checking roles without authenticating the user**

Authorization depends on a trusted identity. Always establish authentication first.

**Relying on frontend authorization**

Hiding buttons or restricting frontend routes does not protect backend endpoints.

All security-sensitive access decisions must be enforced by the backend.

**Using role checks for every business rule**

Role checks alone cannot express resource ownership, organization membership, and complex business policies.

**Trusting client-provided roles**

Never accept authorization roles from an untrusted request body or query parameter.

Load trusted role and permission information from an authoritative source.

**Forgetting resource ownership checks**

A user with permission to update products may still be restricted to products they own.

**Allowing routes by default unintentionally**

Define a clear policy for routes without authorization metadata. Review public and protected endpoints carefully.

**Using inconsistent role names**

Centralize role and permission identifiers.

**Confusing `401` and `403`**

Use `401` for authentication failures and `403` for authorization failures.

**Failing to account for permission changes**

If permissions are embedded in long-lived tokens, changes to database permissions may not take effect until token expiration or another invalidation mechanism is used.

# 🗁 Best Practices

* Separate authentication from authorization.
* Use authentication guards before authorization guards.
* Centralize role and permission definitions.
* Use decorators to declare route requirements.
* Use `Reflector` to read authorization metadata.
* Prefer explicit permissions for granular access control.
* Use policies for resource-level and business-rule authorization.
* Retrieve roles and permissions from trusted backend sources.
* Never rely on frontend-only authorization.
* Apply least-privilege access.
* Use deny-by-default behavior where appropriate.
* Keep authorization logic reusable and testable.
* Validate resource ownership and organization boundaries.
* Review authorization behavior whenever new endpoints are introduced.
* Log security-relevant authorization failures without exposing sensitive data.

# 🗁 Key Takeaways

* Authorization determines what an authenticated user can access.
* NestJS uses guards to enforce access-control decisions.
* `SetMetadata()` attaches roles and permissions to routes.
* `Reflector` reads authorization metadata.
* `Roles()` provides declarative role requirements.
* `RolesGuard` checks whether the user has an accepted role.
* `Permissions()` declares granular access requirements.
* `PermissionsGuard` evaluates required permissions.
* RBAC assigns permissions through roles.
* ABAC evaluates attributes.
* ReBAC evaluates relationships.
* Resource-level authorization handles ownership and business rules.
* Authentication failures generally return `401`.
* Authorization failures generally return `403`.

# 🗁 Practice Exercises

* Create an application with Admin, Editor, and Viewer roles.
* Define a centralized role enum.
* Create a `Roles()` decorator.
* Implement a `RolesGuard` using `Reflector`.
* Protect an administrator dashboard.
* Allow both administrators and editors to create products.
* Define product-related permissions.
* Create a `Permissions()` decorator.
* Implement a `PermissionsGuard`.
* Combine authentication, role, and permission guards.
* Implement resource ownership checks.
* Create a reusable authorization policy for product updates.
* Test RBAC behavior with different user roles.
* Test permission checks with multiple required permissions.
* Compare RBAC, ABAC, and ReBAC.
* Design an authorization model for a multi-tenant application.

The objective is to build a reusable authorization architecture in NestJS that supports roles, permissions, and resource-level access control.
