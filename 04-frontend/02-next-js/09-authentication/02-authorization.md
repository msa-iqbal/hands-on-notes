# Authorization in Next.js

Authorization is the process of determining what an authenticated user is allowed to access or perform within an application.

While authentication verifies a user's identity, authorization evaluates their permissions.

For example, an application may allow different users to access different resources:

* Regular users can view their own profiles.
* Editors can create and update articles.
* Administrators can manage users and application settings.
* Super administrators can manage the entire system.

Next.js provides server-side capabilities that allow you to implement authorization across Server Components, Server Actions, Route Handlers, and data-access layers.

# 🗁 Authentication vs Authorization

These concepts serve different security purposes.

| Authentication | Authorization |
| --- | --- |
| Verifies identity | Verifies permissions |
| Determines who the user is | Determines what the user can do |
| Usually happens during sign-in | Happens when accessing protected resources |
| Uses credentials, identity providers, or sessions | Uses roles, permissions, policies, and ownership rules |

Example:

```text
User submits credentials
        |
        v
Authentication
        |
        v
Identity verified
        |
        v
Authorization
        |
        v
Check user permissions
        |
        +------+
        |      |
        v      v
      Allow   Deny
```

A user can be authenticated but still be unauthorized to access a particular resource.

# 🗁 Role-Based Access Control (RBAC)

Role-Based Access Control is an authorization model where permissions are assigned to roles, and users are assigned one or more roles.

For example:

| Role | Permissions |
| --- | --- |
| User | Read own profile |
| Editor | Create and edit articles |
| Admin | Manage users and content |
| Super Admin | Manage all application resources |

Instead of assigning permissions individually to every user, you assign users to roles.

**Example user structure:**

```ts
type Role = "USER" | "EDITOR" | "ADMIN";

type User = {
  id: string;
  name: string;
  email: string;
  role: Role;
};
```

**Checking a role:**

```ts
function isAdmin(user: User) {
  return user.role === "ADMIN";
}
```

Usage:

```ts
if (isAdmin(user)) {
  console.log("Access granted");
} else {
  console.log("Access denied");
}
```

This is a simple example of role-based authorization.

In production, authorization checks should be performed on the server using trusted user information.

# 🗁 Permission-Based Access Control

Role-based access control is useful for many applications, but larger systems often need more granular permissions.

Permission-based access control assigns specific actions to users or roles.

For example:

```ts
type Permission =
  | "users:read"
  | "users:create"
  | "users:update"
  | "users:delete"
  | "posts:read"
  | "posts:create"
  | "posts:update"
  | "posts:delete";
```

Define role permissions:

```ts
const rolePermissions: Record<string, Permission[]> = {
  USER: [
    "posts:read",
  ],

  EDITOR: [
    "posts:read",
    "posts:create",
    "posts:update",
  ],

  ADMIN: [
    "users:read",
    "users:create",
    "users:update",
    "users:delete",
    "posts:read",
    "posts:create",
    "posts:update",
    "posts:delete",
  ],
};
```

Create a permission-checking function:

```ts
function hasPermission(
  role: string,
  permission: Permission
) {
  return (
    rolePermissions[role]?.includes(permission) ?? false
  );
}
```

Usage:

```ts
if (hasPermission("EDITOR", "posts:create")) {
  console.log("Editor can create posts");
}
```

This approach separates application permissions from individual components and makes access rules easier to maintain.

For larger systems, roles and permissions are often stored in a database instead of hardcoded configuration.

# 🗁 Access Control in Next.js

Authorization can be enforced at multiple layers of a Next.js application.

Common locations include:

* Server Components.
* Server Actions.
* Route Handlers.
* Data-access functions.
* Proxy logic for early request filtering.

A recommended architecture is:

```text
Browser Request
      |
      v
Next.js Application
      |
      v
Authentication
      |
      v
Identify Current User
      |
      v
Authorization
      |
      v
Check Role / Permission / Ownership
      |
      v
Data Access Layer
      |
      v
Database
```

The most important principle is to enforce authorization close to the protected data or operation.

UI restrictions and route-level checks should complement server-side authorization, not replace it.

# 🗁 Creating a Centralized Authorization Utility

A centralized authorization utility helps prevent duplicated access-control logic.

**src/lib/permissions.ts:**

```ts
export type Role = "USER" | "EDITOR" | "ADMIN";

export type Permission =
  | "users:read"
  | "users:manage"
  | "posts:read"
  | "posts:create"
  | "posts:update"
  | "posts:delete";

const rolePermissions: Record<Role, Permission[]> = {
  USER: [
    "posts:read",
  ],

  EDITOR: [
    "posts:read",
    "posts:create",
    "posts:update",
  ],

  ADMIN: [
    "users:read",
    "users:manage",
    "posts:read",
    "posts:create",
    "posts:update",
    "posts:delete",
  ],
};

export function hasPermission(
  role: Role,
  permission: Permission
): boolean {
  return rolePermissions[role].includes(permission);
}
```

You can reuse this function throughout your server-side application.

# 🗁 Protecting Pages with Authorization

A protected page should verify both authentication and authorization.

For example, only administrators should access an admin dashboard.

**app/admin/page.tsx:**

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function AdminPage() {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  if (session.user.role !== "ADMIN") {
    redirect("/unauthorized");
  }

  return (
    <main>
      <h1>Admin Dashboard</h1>
      <p>Welcome, Administrator.</p>
    </main>
  );
}
```

This example assumes that `role` has been added to the authenticated session through the authentication library's supported session customization.

The role must come from a trusted server-side source, not from a value submitted by the browser.

# 🗁 Protecting Server Actions

Server Actions can perform sensitive operations such as:

* Creating records.
* Updating user information.
* Deleting resources.
* Changing application settings.
* Managing permissions.

Every Server Action that accesses protected resources must independently verify authorization.

**Example:**

```ts
"use server";

import { auth } from "@/auth";
import { hasPermission } from "@/lib/permissions";
import { db } from "@/lib/db";
import { redirect } from "next/navigation";

export async function deletePost(postId: string) {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  if (
    !hasPermission(
      session.user.role,
      "posts:delete"
    )
  ) {
    throw new Error("Forbidden");
  }

  await db.post.delete({
    where: {
      id: postId,
    },
  });
}
```

The example assumes that the session contains a trusted role and that the database client is configured.

Do not rely on hiding a delete button in the UI as authorization. A user can invoke a Server Action through other means.

# 🗁 Protecting Route Handlers

Route Handlers expose HTTP endpoints that can be accessed independently of the application's UI.

They must enforce their own authorization checks.

**app/api/admin/users/route.ts:**

```ts
import { auth } from "@/auth";
import { NextResponse } from "next/server";
import { hasPermission } from "@/lib/permissions";

export async function GET() {
  const session = await auth();

  if (!session?.user) {
    return NextResponse.json(
      { message: "Unauthenticated" },
      { status: 401 }
    );
  }

  if (
    !hasPermission(
      session.user.role,
      "users:read"
    )
  ) {
    return NextResponse.json(
      { message: "Forbidden" },
      { status: 403 }
    );
  }

  // Retrieve authorized user data here.

  return NextResponse.json({
    message: "Access granted",
  });
}
```

HTTP status codes:

| Status | Meaning |
| --- | --- |
| `200` | Request successful |
| `401` | Authentication required or invalid |
| `403` | Authenticated but not permitted |
| `404` | Resource not found |

Use `401` when the request lacks valid authentication and `403` when the authenticated user lacks permission.

In some applications, returning `404` for inaccessible resources is intentional to avoid revealing whether a resource exists.

# 🗁 Resource Ownership Authorization

Role-based permissions are not always sufficient.

Sometimes users should only access resources they own.

For example:

* Users can edit their own profiles.
* Authors can edit their own articles.
* Customers can view their own orders.
* Project members can access only their assigned projects.

This is commonly called resource ownership or object-level authorization.

**Example database model:**

```ts
type Post = {
  id: string;
  title: string;
  content: string;
  authorId: string;
};
```

A user should only be able to update a post when they own it or have an elevated permission.

**Example:**

```ts
"use server";

import { auth } from "@/auth";
import { db } from "@/lib/db";

export async function updatePost(
  postId: string,
  title: string
) {
  const session = await auth();

  if (!session?.user?.id) {
    throw new Error("Unauthenticated");
  }

  const post = await db.post.findUnique({
    where: {
      id: postId,
    },
  });

  if (!post) {
    throw new Error("Post not found");
  }

  const isOwner = post.authorId === session.user.id;
  const isAdmin = session.user.role === "ADMIN";

  if (!isOwner && !isAdmin) {
    throw new Error("Forbidden");
  }

  return db.post.update({
    where: {
      id: postId,
    },
    data: {
      title,
    },
  });
}
```

For better efficiency and protection against race conditions, authorization conditions can often be included directly in database queries or updates.

For example, update a record using both its identifier and the current user's ownership condition.

# 🗁 Data Access Layer Authorization

A Data Access Layer (DAL) centralizes database operations and security checks.

Instead of scattering authorization logic across pages and components, you can create reusable server-only functions.

**Example structure:**

```text
src/
├── app/
│   └── dashboard/
│       └── page.tsx
├── lib/
│   ├── auth.ts
│   └── permissions.ts
└── data/
    ├── users.ts
    └── posts.ts
```

**src/data/users.ts:**

```ts
import "server-only";

import { auth } from "@/auth";
import { db } from "@/lib/db";
import { hasPermission } from "@/lib/permissions";

export async function getUsers() {
  const session = await auth();

  if (!session?.user) {
    throw new Error("Unauthenticated");
  }

  if (
    !hasPermission(
      session.user.role,
      "users:read"
    )
  ) {
    throw new Error("Forbidden");
  }

  return db.user.findMany({
    select: {
      id: true,
      name: true,
      email: true,
    },
  });
}
```

The `server-only` package prevents this module from being imported into a Client Component module graph.

This is particularly useful for protecting database access and keeping authorization close to sensitive operations.

# 🗁 Proxy-Based Authorization Checks

Next.js provides the `proxy.ts` convention in modern versions for running request interception logic before a request reaches its destination.

Proxy can perform early checks such as:

* Checking whether a session cookie exists.
* Redirecting unauthenticated visitors.
* Filtering requests to protected route areas.
* Applying request-level access rules.

Example:

```ts
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const sessionToken = request.cookies.get(
    "session-token"
  )?.value;

  if (
    !sessionToken &&
    request.nextUrl.pathname.startsWith("/dashboard")
  ) {
    return NextResponse.redirect(
      new URL("/login", request.url)
    );
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

This example only checks whether a cookie exists. It does not validate the session's authenticity or prove that the user has a particular role.

A cookie's presence alone must never be treated as sufficient authorization.

Proxy is useful for early request filtering, but final authorization must still be enforced in the protected data-access functions, Server Actions, and Route Handlers.

# 🗁 Role-Based UI Rendering

You can render different interface elements depending on the user's role.

For example:

```tsx
type DashboardProps = {
  role: "USER" | "EDITOR" | "ADMIN";
};

export default function Dashboard({
  role,
}: DashboardProps) {
  return (
    <main>
      <h1>Dashboard</h1>

      {role === "ADMIN" && (
        <a href="/admin">
          Admin Panel
        </a>
      )}

      {role === "EDITOR" && (
        <a href="/editor">
          Editor Panel
        </a>
      )}
    </main>
  );
}
```

This improves the user experience by showing only relevant navigation and actions.

However, UI rendering is not a security boundary. Every protected operation must still enforce authorization on the server.

# 🗁 Common Authorization Models

Beyond RBAC, other authorization models are useful in different application architectures.

**Attribute-Based Access Control (ABAC)**

ABAC makes authorization decisions based on attributes associated with users, resources, actions, and the environment.

Example:

```text
Allow access when:

user.department == resource.department

AND

user.clearanceLevel >= resource.requiredLevel
```

ABAC is useful when authorization depends on multiple contextual attributes.

**Relationship-Based Access Control (ReBAC)**

ReBAC evaluates relationships between users and resources.

Example:

```text
User
  |
  | member of
  v
Project
  |
  | contains
  v
Documents
```

A user may access a document because they are a member of the project that owns it.

ReBAC is useful for collaboration platforms, organizations, and complex multi-tenant applications.

**Comparing authorization models:**

| Model | Decision based on | Example |
| --- | --- | --- |
| RBAC | Roles | Admin can manage users |
| ABAC | Attributes and policies | Employees access resources in their department |
| ReBAC | Relationships | Project members access project documents |

Many production systems combine these approaches.

# 🗁 Multi-Tenant Authorization

Multi-tenant applications serve multiple organizations or customers within the same application.

For example:

```text
Application
   |
   +----------------+
   |                |
   v                v
Organization A   Organization B
   |                |
   v                v
Users            Users
Projects         Projects
Documents        Documents
```

A user from one organization must not access another organization's private resources unless explicitly permitted.

A typical resource model includes a tenant or organization identifier.

```ts
type Project = {
  id: string;
  organizationId: string;
  name: string;
};
```

When querying resources, always enforce tenant boundaries:

```ts
const project = await db.project.findFirst({
  where: {
    id: projectId,
    organizationId: currentOrganizationId,
  },
});
```

The `currentOrganizationId` must come from a trusted and validated membership or session context.

Never trust a tenant identifier supplied directly by the browser without checking that the authenticated user belongs to that tenant.

# 🗁 Authorization Best Practices

Follow these principles when designing authorization:

* Enforce access rules on the server.
* Apply authorization checks to every protected operation.
* Use a centralized permission model.
* Validate resource ownership.
* Enforce tenant boundaries in database queries.
* Follow the principle of least privilege.
* Deny access by default.
* Avoid trusting client-provided roles or permissions.
* Do not rely on hidden buttons or protected navigation for security.
* Keep authorization close to sensitive data operations.
* Use consistent error handling for unauthorized requests.
* Audit sensitive administrative actions.
* Test both allowed and denied access scenarios.

# 🗁 Practical Exercises

**Exercise: Implement role-based authorization**

Create three roles:

* USER
* EDITOR
* ADMIN

Define permissions for each role and create a reusable permission-checking utility.

**Exercise: Protect an admin dashboard**

* Create an admin route.
* Require an authenticated session.
* Verify the user's role.
* Redirect unauthorized users.
* Display the admin dashboard only to authorized users.

**Exercise: Implement resource ownership**

* Create a posts table.
* Associate each post with an author.
* Allow authors to edit their own posts.
* Prevent users from editing other users' posts.
* Allow administrators to manage all posts.

**Exercise: Protect a Route Handler**

* Create a protected API endpoint.
* Validate the user's session.
* Check the required permission.
* Return appropriate HTTP status codes.

**Exercise: Build multi-tenant access control**

* Create organizations.
* Associate users with organizations.
* Associate projects with organizations.
* Restrict project queries by organization.
* Test attempts to access another organization's resources.

# 🗁 Key Takeaways

* Authorization determines what an authenticated user can access.
* RBAC assigns permissions through roles.
* Permission-based access control supports granular actions.
* Resource ownership controls access to individual records.
* ABAC and ReBAC support more complex authorization requirements.
* Server Components, Server Actions, and Route Handlers must enforce their own access rules.
* Proxy can provide early request filtering but cannot replace authoritative authorization.
* A Data Access Layer helps centralize security checks.
* Multi-tenant applications must enforce organization boundaries.
* Authorization should follow least privilege and deny access by default.
