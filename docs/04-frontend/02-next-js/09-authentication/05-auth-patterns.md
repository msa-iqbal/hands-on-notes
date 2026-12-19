# Authentication Patterns in Next.js

Authentication patterns describe common architectural approaches for implementing identity verification, session management, and access control in web applications.

Next.js supports several authentication architectures through Server Components, Client Components, Server Actions, Route Handlers, cookies, and external authentication providers.

Choosing the right pattern helps you build applications that are secure, maintainable, scalable, and easy to extend.

This document explores practical authentication patterns and how to apply them in Next.js applications.

# 🗁 Centralized Authentication Architecture

A centralized authentication architecture separates authentication logic from application pages and components.

Instead of implementing authentication independently in every route, you create reusable authentication utilities.

**Example project structure:**

```text
src/
├── app/
│   ├── login/
│   │   └── page.tsx
│   ├── register/
│   │   └── page.tsx
│   ├── dashboard/
│   │   └── page.tsx
│   └── api/
│       └── auth/
│           └── [...nextauth]/
│               └── route.ts
├── components/
│   └── auth/
│       ├── LoginForm.tsx
│       └── LogoutButton.tsx
├── lib/
│   ├── auth.ts
│   └── permissions.ts
├── data/
│   └── users.ts
└── services/
    └── auth-service.ts
```

Responsibilities:

| Location | Responsibility |
| --- | --- |
| `app/` | Authentication pages and endpoints |
| `components/auth/` | Authentication interface |
| `lib/auth.ts` | Authentication configuration and utilities |
| `lib/permissions.ts` | Authorization rules |
| `data/` | Protected data-access functions |
| `services/` | Authentication-related business operations |

This structure reduces duplication and provides a consistent place to maintain authentication logic.

# 🗁 Authentication with an External Provider

An external identity provider handles identity verification and authentication workflows.

Examples include:

* GitHub.
* Google.
* Microsoft.
* Auth0.
* Keycloak.
* Other OAuth and OpenID Connect providers.

The application delegates the authentication process to the provider.

**Authentication flow:**

```text
User
 |
 v
Next.js Login Page
 |
 v
Identity Provider
 |
 v
User Authentication
 |
 v
Authorization Code
 |
 v
Next.js Authentication Handler
 |
 v
Token Exchange and Validation
 |
 v
Application Session
 |
 v
Protected Application
```

For example, a GitHub login can be configured using Auth.js.

**auth.ts:**

```ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";

export const {
  handlers,
  auth,
  signIn,
  signOut,
} = NextAuth({
  providers: [GitHub],
});
```

**app/api/auth/[...nextauth]/route.ts:**

```ts
import { handlers } from "@/auth";

export const { GET, POST } = handlers;
```

**Login page:**

```tsx
import { signIn } from "@/auth";

export default function LoginPage() {
  return (
    <form
      action={async () => {
        "use server";

        await signIn("github", {
          redirectTo: "/dashboard",
        });
      }}
    >
      <button type="submit">
        Continue with GitHub
      </button>
    </form>
  );
}
```

The authentication library manages the provider interaction and session lifecycle according to its configuration.

# 🗁 Server-Side Authentication Pattern

Server-side authentication verifies a user's session on the server before returning protected content or performing sensitive operations.

This is a preferred approach for protecting private resources in Next.js.

Example:

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>
      <p>
        Welcome, {session.user.name ?? "User"}
      </p>
    </main>
  );
}
```

Advantages:

* Authentication logic stays on the server.
* Private session information does not need to be exposed to browser JavaScript.
* Protected data can be fetched after authentication.
* Redirects can happen before protected content is rendered.

Use server-side authentication for pages and operations that require trusted identity information.

# 🗁 Client-Side Authentication Pattern

Client-side authentication patterns are useful for interactive authentication interfaces.

Examples include:

* Login dialogs.
* Authentication status indicators.
* User menus.
* Login and logout controls.
* Conditional navigation.

A Client Component can receive safe user information from a Server Component.

**UserMenu.tsx:**

```tsx
"use client";

type UserMenuProps = {
  user: {
    name: string | null;
    email: string | null;
  };
};

export default function UserMenu({
  user,
}: UserMenuProps) {
  return (
    <div>
      <p>{user.name ?? "User"}</p>
      <p>{user.email}</p>
    </div>
  );
}
```

**Server Component:**

```tsx
import { auth } from "@/auth";
import UserMenu from "./UserMenu";

export default async function Header() {
  const session = await auth();

  if (!session?.user) {
    return <p>Guest</p>;
  }

  return (
    <header>
      <UserMenu
        user={{
          name: session.user.name ?? null,
          email: session.user.email ?? null,
        }}
      />
    </header>
  );
}
```

The Server Component retrieves trusted session information and passes only the required user fields to the Client Component.

Client-side authentication state is useful for presentation, but it must never replace server-side authorization.

# 🗁 Protected Route Pattern

A protected route requires authentication before the user can access its content.

For example:

```text
app/
├── login/
│   └── page.tsx
├── dashboard/
│   └── page.tsx
└── admin/
    └── page.tsx
```

**Protected dashboard:**

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  return <h1>Dashboard</h1>;
}
```

For an application with many protected routes, you can centralize authentication checks in reusable server-side functions.

However, every sensitive data operation must still enforce the required access rules.

# 🗁 Route Group Pattern for Authentication

Route groups allow you to organize routes without changing their public URLs.

They are useful for separating authentication pages from authenticated application pages.

**Project structure:**

```text
app/
├── (auth)/
│   ├── layout.tsx
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
│
├── (protected)/
│   ├── layout.tsx
│   ├── dashboard/
│   │   └── page.tsx
│   └── settings/
│       └── page.tsx
│
└── layout.tsx
```

The route group names `(auth)` and `(protected)` do not appear in the URL.

For example:

```text
app/(auth)/login/page.tsx
```

Produces:

```text
/login
```

A protected layout can perform a shared authentication check.

**app/(protected)/layout.tsx:**

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function ProtectedLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  return (
    <div>
      <header>Authenticated Application</header>
      {children}
    </div>
  );
}
```

This provides a convenient shared boundary for protected UI.

However, layouts are not sufficient as the only security boundary. Server Actions, Route Handlers, and data-access functions must independently verify access.

# 🗁 Role-Based Authentication Pattern

Applications often need different experiences for different user roles.

For example:

```text
USER
 |
 +-- View Profile
 +-- View Content

EDITOR
 |
 +-- View Content
 +-- Create Content
 +-- Update Content

ADMIN
 |
 +-- Manage Users
 +-- Manage Content
 +-- Manage Settings
```

Define roles:

```ts
export type Role = "USER" | "EDITOR" | "ADMIN";
```

Create an authorization utility:

```ts
import type { Role } from "./types";

export function hasRole(
  userRole: Role,
  allowedRoles: Role[]
) {
  return allowedRoles.includes(userRole);
}
```

Use it inside a protected page:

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

  return <h1>Administration</h1>;
}
```

The role must be retrieved from a trusted server-side session or database record.

Do not trust roles supplied by the browser.

# 🗁 Permission-Based Authorization Pattern

For applications with many operations, permissions provide more flexibility than simple role checks.

Example permissions:

```ts
export type Permission =
  | "users:read"
  | "users:delete"
  | "posts:create"
  | "posts:update"
  | "posts:delete";
```

A permission-checking function:

```ts
const permissions: Record<string, Permission[]> = {
  USER: [],

  EDITOR: [
    "posts:create",
    "posts:update",
  ],

  ADMIN: [
    "users:read",
    "users:delete",
    "posts:create",
    "posts:update",
    "posts:delete",
  ],
};

export function can(
  role: string,
  permission: Permission
) {
  return permissions[role]?.includes(permission) ?? false;
}
```

Usage:

```ts
if (!can(user.role, "posts:delete")) {
  throw new Error("Forbidden");
}
```

This pattern allows authorization rules to be expressed in terms of business operations rather than interface elements.

# 🗁 Data Access Layer Pattern

A Data Access Layer (DAL) centralizes database queries and security checks.

This is especially valuable in larger Next.js applications.

Instead of allowing pages and components to access protected database records directly, use server-only functions.

**Project structure:**

```text
src/
├── app/
│   └── dashboard/
│       └── page.tsx
├── data/
│   ├── users.ts
│   └── posts.ts
├── lib/
│   ├── auth.ts
│   └── db.ts
└── services/
    └── user-service.ts
```

**data/users.ts:**

```ts
import "server-only";

import { auth } from "@/auth";
import { db } from "@/lib/db";

export async function getCurrentUser() {
  const session = await auth();

  if (!session?.user?.id) {
    return null;
  }

  return db.user.findUnique({
    where: {
      id: session.user.id,
    },
    select: {
      id: true,
      name: true,
      email: true,
      role: true,
    },
  });
}
```

**Using the DAL:**

```tsx
import { getCurrentUser } from "@/data/users";
import { redirect } from "next/navigation";

export default async function ProfilePage() {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Profile</h1>
      <p>{user.name}</p>
    </main>
  );
}
```

The `server-only` import helps prevent accidental inclusion of sensitive server-side modules in the Client Component module graph.

A DAL can centralize authentication and authorization, but each function must enforce the specific permissions required for its operation.

# 🗁 Server Action Authentication Pattern

Server Actions can handle authentication-related operations such as:

* Login.
* Logout.
* Account updates.
* Password changes.
* Session management.

Every action must verify the identity and permissions required for its operation.

Example:

```ts
"use server";

import { auth } from "@/auth";
import { db } from "@/lib/db";

export async function updateProfile(
  name: string
) {
  const session = await auth();

  if (!session?.user?.id) {
    throw new Error("Unauthenticated");
  }

  const validatedName = name.trim();

  if (!validatedName) {
    throw new Error("Name is required");
  }

  return db.user.update({
    where: {
      id: session.user.id,
    },
    data: {
      name: validatedName,
    },
  });
}
```

The example validates basic input and derives the user identifier from the authenticated session.

For production applications, use a schema-validation library and enforce any additional business rules.

Never accept a user ID from the browser as proof that the caller owns that account.

# 🗁 Route Handler Authentication Pattern

Route Handlers provide HTTP endpoints for external clients, mobile applications, and browser requests.

They must enforce authentication and authorization independently.

Example:

```ts
import { auth } from "@/auth";
import { NextResponse } from "next/server";

export async function GET() {
  const session = await auth();

  if (!session?.user) {
    return NextResponse.json(
      { message: "Unauthenticated" },
      { status: 401 }
    );
  }

  return NextResponse.json({
    user: {
      id: session.user.id,
      name: session.user.name,
    },
  });
}
```

This endpoint returns only selected user fields.

Avoid returning the entire session object when it contains information that the client does not need.

# 🗁 Proxy Authentication Pattern

Next.js uses the `proxy.ts` convention in modern versions for intercepting requests before they reach their destination.

Proxy can perform early authentication-related checks.

Example:

```ts
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const sessionCookie = request.cookies.get(
    "session_id"
  )?.value;

  if (
    !sessionCookie &&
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

This example checks only for cookie presence.

It does not establish that the session is valid or that the user has permission to access the requested resource.

Use Proxy for inexpensive early filtering. Perform authoritative authentication and authorization in the data-access layer and protected operations.

# 🗁 Multi-Tenant Authentication Pattern

Multi-tenant applications serve multiple organizations within a shared application.

For example, a project-management application may allow multiple companies to manage their own projects.

```text
Application
    |
    +------------------+
    |                  |
    v                  v
Company A           Company B
    |                  |
    v                  v
Users               Users
    |                  |
    v                  v
Projects            Projects
```

The application must identify both the authenticated user and the organization context.

Example:

```ts
type Membership = {
  userId: string;
  organizationId: string;
  role: "MEMBER" | "ADMIN";
};
```

When retrieving organization-specific data, validate membership:

```ts
const project = await db.project.findFirst({
  where: {
    id: projectId,
    organizationId: currentOrganizationId,
    organization: {
      memberships: {
        some: {
          userId: currentUserId,
        },
      },
    },
  },
});
```

The exact query depends on your database schema and ORM relationships.

The important principle is to enforce organization membership in the server-side data query rather than trusting a client-provided organization identifier.

# 🗁 Authentication State Management Pattern

Authentication state often needs to be reflected throughout the application.

Common approaches include:

**Server-derived authentication state**

Retrieve the current session on the server and pass safe user information to components.

This is generally suitable for Server Component-based applications.

**Client-side authentication context**

Use React Context or a library-provided session provider when many Client Components need access to session information.

For example, with an authentication library that provides a React session provider:

```tsx
"use client";

import { SessionProvider } from "next-auth/react";

export function AuthProvider({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <SessionProvider>
      {children}
    </SessionProvider>
  );
}
```

The provider must be used according to the selected library's configuration.

Client-side session state helps synchronize the interface, but it does not replace server-side session validation.

# 🗁 Password Authentication Pattern

Applications that implement email and password authentication must manage credentials securely.

A typical registration flow:

```text
User submits registration form
        |
        v
Validate input
        |
        v
Check whether account exists
        |
        v
Hash password
        |
        v
Store user record
        |
        v
Create session
        |
        v
Set session cookie
```

Passwords must never be stored in plain text.

Use a dedicated password-hashing algorithm such as Argon2id or an appropriately configured alternative.

Example with a password-hashing library:

```ts
import argon2 from "argon2";

const passwordHash = await argon2.hash(password);
```

During login:

```ts
const isValid = await argon2.verify(
  user.passwordHash,
  submittedPassword
);

if (!isValid) {
  throw new Error("Invalid credentials");
}
```

These examples assume the inputs have already been validated and the user record has been retrieved securely.

Additional protections should include login rate limiting, secure account recovery, and appropriate error handling.

# 🗁 Authentication Error Handling Pattern

Authentication failures should be handled consistently.

Common scenarios include:

| Scenario | Typical behavior |
| --- | --- |
| Missing credentials | Return validation errors |
| Invalid credentials | Display a generic login error |
| Expired session | Require authentication again |
| Invalid session | Reject the request |
| Insufficient permissions | Return or display an access-denied response |
| Account disabled | Deny authentication |

Avoid revealing whether an email address exists during login or account recovery.

For example, use a generic message:

```text
Invalid email or password.
```

This reduces opportunities for account enumeration.

For protected pages, you may redirect users to a login or unauthorized page. For APIs, return appropriate HTTP status codes.

# 🗁 Choosing an Authentication Pattern

Different applications have different authentication requirements.

| Application type | Suitable approach |
| --- | --- |
| Personal dashboard | Session-based authentication |
| SaaS application | External identity provider or established auth library |
| Enterprise application | OIDC with centralized identity management |
| Collaboration platform | Authentication with relationship-based authorization |
| Multi-tenant application | Session authentication with tenant-aware authorization |
| Public API | OAuth 2.0 or another appropriate token-based scheme |
| Simple internal application | Established authentication library with server-side sessions |

Choose based on the application's security requirements, infrastructure, user experience, and maintenance needs.

Avoid implementing custom authentication protocols unless there is a compelling technical requirement.

# 🗁 Authentication Architecture Best Practices

For maintainable and secure authentication:

* Use established authentication libraries.
* Centralize authentication configuration.
* Separate authentication from authorization.
* Keep session validation on the server.
* Protect every sensitive Server Action and Route Handler.
* Use a Data Access Layer for protected database operations.
* Use secure cookies for session identifiers.
* Apply least-privilege authorization.
* Validate user input.
* Hash passwords using a modern password-hashing algorithm.
* Implement session expiration and revocation.
* Use MFA where appropriate.
* Avoid exposing secrets to Client Components.
* Audit security-sensitive operations.
* Test authentication and authorization independently.

# 🗁 Practical Exercises

**Exercise: Build centralized authentication**

* Create an authentication utility.
* Configure an authentication provider.
* Add login and logout pages.
* Retrieve session information on the server.

**Exercise: Build a protected application layout**

* Create an `(auth)` route group.
* Create a `(protected)` route group.
* Implement a shared protected layout.
* Redirect unauthenticated users.
* Verify that nested pages remain protected.

**Exercise: Implement role-based authorization**

* Define USER, EDITOR, and ADMIN roles.
* Create a permission utility.
* Protect administrative pages.
* Protect Server Actions.
* Protect Route Handlers.

**Exercise: Build a Data Access Layer**

* Create server-only data-access functions.
* Retrieve the current authenticated user.
* Validate ownership before updating records.
* Restrict sensitive database queries.

**Exercise: Build a multi-tenant application**

* Create organizations.
* Add user memberships.
* Assign organization-level roles.
* Associate resources with organizations.
* Enforce tenant boundaries in database queries.

**Exercise: Evaluate authentication providers**

Compare Auth.js, Better Auth, Clerk, Supabase Auth, and Auth0.

Evaluate their:

* Authentication methods.
* Session strategies.
* Database integration.
* Security features.
* Next.js compatibility.
* Operational requirements.

# 🗁 Key Takeaways

* Authentication patterns define how identity verification and session management are organized.
* Centralized authentication utilities reduce duplicated logic.
* External identity providers simplify OAuth and OpenID Connect integrations.
* Server-side authentication is appropriate for protecting private resources.
* Client Components can manage interactive authentication interfaces but are not security boundaries.
* Route groups help organize authentication and protected application areas.
* RBAC and permission-based authorization control access to application features.
* A Data Access Layer centralizes protected data operations.
* Server Actions and Route Handlers must independently enforce access rules.
* Proxy can perform early request filtering but cannot replace authoritative security checks.
* Multi-tenant applications must validate organization membership and resource ownership.
* A maintainable authentication architecture separates identity verification, session management, authorization, and business logic.
