# Route Protection

Route protection is the practice of controlling access to application routes based on a user's authentication status, permissions, roles, or other access requirements.

In a frontend application, route protection determines which pages a user can navigate to and what interface they can access. However, frontend route protection is primarily a user-experience mechanism. Actual security must be enforced by the backend or trusted server-side code.

This document covers route guards, authentication checks, authorization, role-based access, protected layouts, redirects, and secure access-control patterns.

# 🗁 Authentication vs Authorization

Authentication and authorization are related but different concepts.

### 🖆 Authentication

Authentication answers:

**Who are you?**

It verifies a user's identity.

Examples:

* Signing in with an email and password.
* Authenticating through Google or GitHub.
* Verifying a session cookie.
* Validating an access token.

```text
User
  |
  v
Login Form
  |
  v
Authentication Server
  |
  v
Identity Verified
  |
  v
Authenticated User
```

### 🖆 Authorization

Authorization answers:

**What are you allowed to do?**

It determines which resources and operations an authenticated user can access.

Examples:

* An administrator can manage users.
* An editor can publish articles.
* A regular user can view their own profile.
* A customer cannot access another customer's private orders.

### 🖆 Authentication vs Authorization Comparison

| Authentication | Authorization |
| --- | --- |
| Verifies identity | Determines access rights |
| Happens during login or identity verification | Happens when accessing protected resources |
| Answers who the user is | Answers what the user can do |
| Uses credentials, sessions, or tokens | Uses roles, permissions, policies, and ownership |
| Must be established before identity-based authorization | Depends on an established identity or another access policy |

A user can be authenticated but not authorized to access a particular resource.

# 🗁 Why Route Protection Matters

Without route protection, users may navigate to pages that should not be available to them.

For example:

```text
/public
/login
/register
/dashboard
/profile
/admin
/settings
```

A typical application may have the following access rules:

| Route | Access requirement |
| --- | --- |
| `/` | Public |
| `/login` | Unauthenticated users |
| `/register` | Unauthenticated users |
| `/dashboard` | Authenticated users |
| `/profile` | Authenticated users |
| `/admin` | Administrators |
| `/settings` | Authenticated users with appropriate permissions |

Route protection helps:

* Prevent inappropriate navigation.
* Separate public and private application areas.
* Provide role-specific user experiences.
* Redirect unauthenticated users to login.
* Display appropriate unauthorized-access pages.
* Keep application navigation consistent with access policies.

**Important:** Hiding a page or redirecting a user in the frontend does not secure the underlying API or data.

# 🗁 Frontend Route Guards

A route guard is a component or routing mechanism that checks whether a user satisfies the conditions required to access a route.

Common guard conditions include:

* Authentication status.
* User roles.
* Specific permissions.
* Account status.
* Subscription level.
* Organization membership.

### 🖆 Basic Route Guard

Consider an application that only allows authenticated users to access the dashboard.

```tsx
import { Navigate } from "react-router";

type ProtectedRouteProps = {
  isAuthenticated: boolean;
  children: React.ReactNode;
};

function ProtectedRoute({
  isAuthenticated,
  children,
}: ProtectedRouteProps) {
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return children;
}

export default ProtectedRoute;
```

Usage:

```tsx
import { Routes, Route } from "react-router";

function App() {
  const isAuthenticated = true;

  return (
    <Routes>
      <Route path="/" element={<HomePage />} />

      <Route
        path="/dashboard"
        element={
          <ProtectedRoute isAuthenticated={isAuthenticated}>
            <DashboardPage />
          </ProtectedRoute>
        }
      />
    </Routes>
  );
}
```

The guard checks authentication before rendering the protected component.

If the user is unauthenticated, it redirects to the login page.

This example uses a hardcoded authentication value for demonstration. In a real application, authentication state should come from an authentication provider, session-management layer, or application state.

# 🗁 Authentication State Management

A route guard needs access to the current authentication state.

A useful authentication state model distinguishes between three situations:

* Loading: The application is determining whether a valid session exists.
* Authenticated: A valid user session has been established.
* Unauthenticated: No valid user session exists.

### 🖆 Why Loading State Matters

Authentication state is often restored asynchronously.

For example, the application may need to:

* Request the current user from an API.
* Validate a session cookie.
* Restore authentication state from a provider.
* Refresh an expired access token.

If a guard immediately assumes the user is unauthenticated before initialization finishes, it may redirect an already authenticated user to the login page.

This creates unnecessary redirects and a poor user experience.

### 🖆 Authentication Context Example

```tsx
import {
  createContext,
  useContext,
  useEffect,
  useState,
} from "react";

type User = {
  id: string;
  email: string;
  role: "admin" | "user";
};

type AuthContextValue = {
  user: User | null;
  isLoading: boolean;
};

const AuthContext = createContext<AuthContextValue | null>(null);

export function AuthProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    async function loadUser() {
      try {
        const response = await fetch("/api/auth/me", {
          credentials: "include",
        });

        if (response.ok) {
          const currentUser = await response.json();
          setUser(currentUser);
        } else {
          setUser(null);
        }
      } catch {
        setUser(null);
      } finally {
        setIsLoading(false);
      }
    }

    loadUser();
  }, []);

  return (
    <AuthContext.Provider value={{ user, isLoading }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);

  if (!context) {
    throw new Error("useAuth must be used within AuthProvider");
  }

  return context;
}
```

The `/api/auth/me` endpoint should validate the session on the server and return the current user only when the session is valid.

The example assumes the API returns a user object compatible with the declared type.

### 🖆 Using Authentication State in a Guard

```tsx
import { Navigate, useLocation } from "react-router";
import { useAuth } from "./AuthContext";

function RequireAuth({
  children,
}: {
  children: React.ReactNode;
}) {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <p>Checking authentication...</p>;
  }

  if (!user) {
    return (
      <Navigate
        to="/login"
        replace
        state={{ from: location }}
      />
    );
  }

  return children;
}

export default RequireAuth;
```

The guard now handles all three authentication states.

| State | Behavior |
| --- | --- |
| Loading | Display a loading interface |
| Authenticated | Render the protected page |
| Unauthenticated | Redirect to login |

# 🗁 Protected Layouts with Outlet

When multiple routes require authentication, wrapping each route individually creates unnecessary duplication.

A better approach is to use a protected parent route with nested routes.

React Router provides the `Outlet` component for rendering matched child routes.

### 🖆 Protected Layout Component

```tsx
import { Navigate, Outlet, useLocation } from "react-router";
import { useAuth } from "./AuthContext";

function ProtectedLayout() {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <p>Loading application...</p>;
  }

  if (!user) {
    return (
      <Navigate
        to="/login"
        replace
        state={{ from: location }}
      />
    );
  }

  return (
    <div>
      <header>
        <h1>Private Application</h1>
      </header>

      <main>
        <Outlet />
      </main>
    </div>
  );
}

export default ProtectedLayout;
```

### 🖆 Route Configuration

```tsx
import { Routes, Route } from "react-router";

function AppRoutes() {
  return (
    <Routes>
      <Route path="/" element={<HomePage />} />

      <Route path="/login" element={<LoginPage />} />

      <Route element={<ProtectedLayout />}>
        <Route path="/dashboard" element={<DashboardPage />} />
        <Route path="/profile" element={<ProfilePage />} />
        <Route path="/settings" element={<SettingsPage />} />
      </Route>
    </Routes>
  );
}
```

All child routes inherit the authentication requirement from the parent route.

```text
Application
│
├── Home
│
├── Login
│
└── ProtectedLayout
    │
    ├── Dashboard
    ├── Profile
    └── Settings
```

This approach is particularly useful when an application contains many authenticated pages.

# 🗁 Redirecting Users After Login

When an unauthenticated user tries to access a protected page, redirecting them to login is not enough.

A better experience is to return them to their original destination after successful authentication.

For example:

```text
User visits /dashboard/settings
             |
             v
Authentication check
             |
             v
Not authenticated
             |
             v
Redirect to /login
             |
             v
User signs in
             |
             v
Redirect to /dashboard/settings
```

### 🖆 Preserving the Original Destination

The `RequireAuth` component already stores the attempted location:

```tsx
<Navigate
  to="/login"
  replace
  state={{ from: location }}
/>
```

React Router stores the location in navigation state.

### 🖆 Handling the Redirect in Login

```tsx
import { useLocation, useNavigate } from "react-router";
import { useAuth } from "./AuthContext";

function LoginPage() {
  const navigate = useNavigate();
  const location = useLocation();
  const { login } = useAuth();

  async function handleLogin() {
    const success = await login({
      email: "user@example.com",
      password: "password",
    });

    if (!success) {
      return;
    }

    const destination = location.state?.from;

    const target =
      typeof destination?.pathname === "string" &&
      destination.pathname.startsWith("/") &&
      !destination.pathname.startsWith("//")
        ? destination.pathname +
          (destination.search ?? "") +
          (destination.hash ?? "")
        : "/dashboard";

    navigate(target, { replace: true });
  }

  return (
    <button onClick={handleLogin}>
      Sign In
    </button>
  );
}
```

The `login` function represents an authentication operation provided by the application's authentication layer.

### 🖆 Preventing Open Redirects

Never blindly redirect users to arbitrary URLs received from query parameters, navigation state, or external input.

For example, this is dangerous:

```tsx
navigate(searchParams.get("redirect")!);
```

An attacker could provide an external destination such as:

```text
https://malicious.example
```

This can create an open redirect vulnerability.

Prefer validating redirect destinations and accepting only allowed internal paths.

For more complex applications, maintain an explicit allowlist of acceptable destination routes.

# 🗁 Role-Based Route Protection

Authentication only establishes whether a user is signed in.

Applications often need additional checks based on user roles.

Role-based access control (RBAC) associates users with roles and roles with permissions.

Common roles include:

* Admin
* Manager
* Editor
* Customer
* Viewer

### 🖆 Basic Role Guard

```tsx
import { Navigate, Outlet } from "react-router";
import { useAuth } from "./AuthContext";

type Role = "admin" | "user";

type RequireRoleProps = {
  allowedRoles: Role[];
};

function RequireRole({
  allowedRoles,
}: RequireRoleProps) {
  const { user, isLoading } = useAuth();

  if (isLoading) {
    return <p>Checking permissions...</p>;
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  if (!allowedRoles.includes(user.role)) {
    return <Navigate to="/forbidden" replace />;
  }

  return <Outlet />;
}

export default RequireRole;
```

### 🖆 Applying Role Protection

```tsx
import { Routes, Route } from "react-router";

function AppRoutes() {
  return (
    <Routes>
      <Route path="/login" element={<LoginPage />} />

      <Route element={<ProtectedLayout />}>
        <Route path="/dashboard" element={<DashboardPage />} />

        <Route element={<RequireRole allowedRoles={["admin"]} />}>
          <Route path="/admin" element={<AdminPage />} />
          <Route path="/admin/users" element={<UserManagementPage />} />
        </Route>

        <Route element={<RequireRole allowedRoles={["admin", "user"]} />}>
          <Route path="/profile" element={<ProfilePage />} />
        </Route>
      </Route>

      <Route path="/forbidden" element={<ForbiddenPage />} />
    </Routes>
  );
}
```

The nested route structure expresses access requirements clearly.

```text
ProtectedLayout
│
├── Dashboard
│
├── Admin Role Guard
│   │
│   ├── Admin Dashboard
│   └── User Management
│
└── Admin/User Role Guard
    │
    └── Profile
```

### 🖆 Handling Unauthorized Access

A common application design distinguishes between two situations:

| Situation | Appropriate response |
| --- | --- |
| User is not authenticated | Redirect to login |
| User is authenticated but lacks permission | Display a forbidden page or HTTP 403 |

An HTTP 401 response generally indicates missing or invalid authentication credentials.

An HTTP 403 response indicates that the request was understood but access is forbidden.

The frontend can represent these situations with different pages.

# 🗁 Permission-Based Route Protection

Roles are convenient, but they can become difficult to manage when an application has many fine-grained access requirements.

For example, an editor might be allowed to:

* Read articles.
* Create articles.
* Update their own articles.
* Publish articles.
* Delete only their own drafts.

A permission-based model describes these capabilities more precisely.

### 🖆 Defining Permissions

```tsx
type Permission =
  | "users:read"
  | "users:manage"
  | "articles:read"
  | "articles:create"
  | "articles:update"
  | "articles:publish"
  | "articles:delete";

type User = {
  id: string;
  email: string;
  permissions: Permission[];
};
```

### 🖆 Permission Guard

```tsx
import { Navigate, Outlet } from "react-router";
import { useAuth } from "./AuthContext";

type PermissionGuardProps = {
  requiredPermissions: string[];
};

function PermissionGuard({
  requiredPermissions,
}: PermissionGuardProps) {
  const { user, isLoading } = useAuth();

  if (isLoading) {
    return <p>Checking permissions...</p>;
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  const hasPermission = requiredPermissions.every(
    (permission) => user.permissions.includes(permission)
  );

  if (!hasPermission) {
    return <Navigate to="/forbidden" replace />;
  }

  return <Outlet />;
}
```

This example requires the user to have every listed permission.

If the application should allow access when the user has at least one permission, use `some()` instead of `every()`.

### 🖆 Role-Based vs Permission-Based Access

| Role-based access | Permission-based access |
| --- | --- |
| Groups users by role | Defines individual capabilities |
| Simple to implement | More flexible |
| Suitable for straightforward applications | Suitable for complex access requirements |
| Can become restrictive as roles grow | Supports granular access rules |

Many production applications combine both approaches.

Roles can assign default permissions, while resource ownership and additional policies determine access to specific records.

# 🗁 Resource Ownership and Object-Level Authorization

A user may have permission to access a resource category without having permission to access every individual resource.

For example:

```text
User A
  |
  └── Can view their own orders

User B
  |
  └── Can view their own orders
```

Both users may have permission to view orders, but neither should automatically access the other's orders.

This requires object-level authorization.

### 🖆 Example of an Insecure API

```http
GET /api/orders/1001
```

Suppose the backend simply checks whether the user is authenticated and returns the requested order.

A user could change the identifier:

```http
GET /api/orders/1002
```

If the server returns another user's order without checking ownership, the application has an insecure direct object reference (IDOR) or broken object-level authorization (BOLA) vulnerability.

### 🖆 Correct Backend Authorization

The backend should verify that the requested resource belongs to the authenticated user or that the user has an explicit permission to access it.

Conceptually:

```ts
async function getOrder(
  orderId: string,
  authenticatedUserId: string
) {
  const order = await database.order.findUnique({
    where: {
      id: orderId,
    },
  });

  if (!order) {
    throw new Error("Order not found");
  }

  if (order.userId !== authenticatedUserId) {
    throw new Error("Forbidden");
  }

  return order;
}
```

This is illustrative backend logic. A production implementation should return appropriate HTTP responses and apply authorization consistently.

**Route guards cannot replace object-level authorization.** The backend must validate access to each protected resource.

# 🗁 Protecting Data Fetching

Protecting a route does not automatically protect its data.

A page might be hidden from unauthenticated users while its API endpoint remains publicly accessible.

For example:

```tsx
function DashboardPage() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch("/api/dashboard")
      .then((response) => response.json())
      .then(setData);
  }, []);

  return <Dashboard data={data} />;
}
```

The frontend route guard controls navigation, but the backend must still validate every request to `/api/dashboard`.

### 🖆 Handling API Authorization Errors

```tsx
async function fetchDashboard() {
  const response = await fetch("/api/dashboard", {
    credentials: "include",
  });

  if (response.status === 401) {
    throw new Error("Authentication required");
  }

  if (response.status === 403) {
    throw new Error("You do not have permission");
  }

  if (!response.ok) {
    throw new Error("Unable to load dashboard");
  }

  return response.json();
}
```

The UI should respond appropriately:

* HTTP 401: Reauthenticate or redirect to login.
* HTTP 403: Display an access-denied message.
* HTTP 404: Display a not-found page when appropriate.
* Other failures: Display a suitable error state.

The backend should avoid exposing sensitive information in error messages.

# 🗁 Route Protection with React Router Data Loaders

React Router data routers support route loaders that can perform checks before rendering route data.

This provides another way to organize route-level authentication behavior.

### 🖆 Authentication Loader

```tsx
import {
  redirect,
  type LoaderFunctionArgs,
} from "react-router";

async function protectedLoader({
  request,
}: LoaderFunctionArgs) {
  const response = await fetch("/api/auth/me", {
    credentials: "include",
    signal: request.signal,
  });

  if (response.status === 401) {
    const url = new URL(request.url);

    const returnTo =
      url.pathname + url.search + url.hash;

    throw redirect(
      `/login?returnTo=${encodeURIComponent(returnTo)}`
    );
  }

  if (!response.ok) {
    throw new Response("Unable to verify session", {
      status: response.status,
    });
  }

  return response.json();
}
```

### 🖆 Applying the Loader

```tsx
import { createBrowserRouter } from "react-router";

const router = createBrowserRouter([
  {
    path: "/login",
    Component: LoginPage,
  },
  {
    path: "/dashboard",
    loader: protectedLoader,
    Component: DashboardPage,
  },
]);
```

The loader checks the session before providing route data.

This is useful for coordinating route data loading and navigation.

However, browser-based loaders execute on the client. They are not trusted security boundaries. The API must still perform its own authentication and authorization checks.

# 🗁 Route Protection in Next.js

Next.js applications can enforce access rules through server-side rendering, Server Components, Route Handlers, Server Actions, and other server-side application logic.

The exact implementation depends on the authentication architecture.

### 🖆 Server-Side Authentication Check

A simplified example using a server-side session helper:

```tsx
import { redirect } from "next/navigation";
import { getCurrentUser } from "@/lib/auth";

export default async function DashboardPage() {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome, {user.email}</p>
    </main>
  );
}
```

The `getCurrentUser()` function should validate the session using trusted server-side logic.

### 🖆 Server-Side Authorization

Authentication alone is not sufficient for sensitive operations.

```tsx
import { redirect } from "next/navigation";
import { getCurrentUser } from "@/lib/auth";

export default async function AdminPage() {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  if (user.role !== "admin") {
    redirect("/forbidden");
  }

  return <h1>Administration</h1>;
}
```

For actual data access, authorization should also be checked close to the database or service operation.

A protected page should not be the only place where permission checks occur.

### 🖆 Protecting Route Groups

Next.js route groups can organize authenticated sections without changing URL structure.

Example:

```text
app/
│
├── (public)/
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
│
└── (protected)/
    ├── layout.tsx
    ├── dashboard/
    │   └── page.tsx
    ├── profile/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

The protected layout can perform an authentication check:

```tsx
import { redirect } from "next/navigation";
import { getCurrentUser } from "@/lib/auth";

export default async function ProtectedLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  return <>{children}</>;
}
```

The route group organizes the application, while the layout establishes a shared authentication check.

Sensitive data access and mutations still require authorization at their respective server-side boundaries.

### 🖆 Proxy-Based Redirects

In Next.js 16, the request interception convention is `proxy.ts`. Older Next.js versions commonly use `middleware.ts`.

A Proxy can perform coarse-grained checks and redirect unauthenticated requests before normal route handling.

For example:

```tsx
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const session = request.cookies.get("session");

  if (!session) {
    const loginUrl = new URL("/login", request.url);

    loginUrl.searchParams.set(
      "returnTo",
      request.nextUrl.pathname
    );

    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*", "/admin/:path*"],
};
```

This example checks only whether a session cookie exists. Cookie presence alone does not prove that the session is valid.

The Proxy should not be treated as the only authorization layer. Validate sessions and enforce permissions in trusted server-side code close to the protected data or operation.

# 🗁 Session and Token Considerations

Route protection depends on reliable authentication state.

Common session approaches include:

### 🖆 Cookie-Based Sessions

A server creates a session and stores its identifier in a browser cookie.

Typical cookie attributes include:

* `HttpOnly`: Prevents JavaScript from reading the cookie.
* `Secure`: Sends the cookie only over HTTPS.
* `SameSite`: Controls when the browser sends the cookie in cross-site requests.
* `Path`: Limits the URL paths for which the cookie is sent.
* `Max-Age` or `Expires`: Controls cookie expiration.

For sensitive session cookies, use appropriate security attributes and configure cross-site request protections when needed.

### 🖆 Token-Based Authentication

An application may use access tokens to authenticate API requests.

For example:

```http
Authorization: Bearer ACCESS_TOKEN
```

The backend validates the token and identifies the associated user.

The frontend may maintain a lightweight authentication state for rendering and navigation, but that state is not authoritative.

### 🖆 Logout and Session Expiration

When a user logs out:

* Invalidate the server-side session when applicable.
* Clear the authentication cookie.
* Clear frontend user state.
* Remove sensitive cached data.
* Navigate to an appropriate public page.

When a session expires, protected pages should stop displaying sensitive data and guide the user through reauthentication.

# 🗁 Best Practices

### 🖆 Separate Authentication and Authorization

Keep identity verification separate from permission evaluation.

This makes access-control rules easier to understand, test, and maintain.

### 🖆 Use a Centralized Authentication Provider

Avoid duplicating session checks across individual components.

A shared provider or authentication service provides consistent access to user state.

### 🖆 Handle Authentication Initialization

Always distinguish between loading, authenticated, and unauthenticated states.

Do not redirect users before session restoration has completed.

### 🖆 Prefer Protected Layouts

Use nested layouts or parent routes when many pages share the same access requirements.

### 🖆 Enforce Authorization on the Backend

Never trust frontend checks for protecting APIs, database records, or sensitive operations.

Validate access on every relevant request.

### 🖆 Apply Least Privilege

Give users only the permissions required to perform their responsibilities.

Avoid assigning broad administrative access unnecessarily.

### 🖆 Validate Resource Ownership

Check whether users are allowed to access the specific record they requested.

Do not assume that knowing a resource ID grants access.

### 🖆 Handle Unauthorized and Forbidden States Separately

Use login redirects for unauthenticated users and appropriate access-denied behavior for authenticated users without permission.

### 🖆 Prevent Open Redirects

Validate return destinations after login.

Accept only safe internal destinations or explicitly allowed URLs.

### 🖆 Avoid Trusting Client-Supplied Roles

A user should not be able to grant themselves administrative access by modifying frontend state, local storage, or request payloads.

The backend must derive identity and permissions from trusted session or token data.

# 🗁 Common Mistakes

| Mistake | Why it is problematic | Better approach |
| --- | --- | --- |
| Hiding admin links only | Users can still navigate directly to routes | Add route guards and backend authorization |
| Trusting local storage roles | Users can modify client-side values | Derive permissions from trusted server-side identity |
| Redirecting before authentication loads | Causes unnecessary redirects | Introduce an authentication loading state |
| Checking only authentication | Authenticated users may access unauthorized resources | Enforce role and permission checks |
| Protecting pages but not APIs | APIs remain directly accessible | Authorize every protected API operation |
| Trusting resource IDs | Can expose another user's records | Verify resource ownership |
| Redirecting to arbitrary URLs | Can introduce open redirect vulnerabilities | Validate internal destinations |
| Duplicating guards everywhere | Creates inconsistent logic | Use reusable guards and protected layouts |
| Treating a cookie's presence as validity | Expired or forged cookies may exist | Validate the session on the server |

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Authentication Guard

Build a React application with:

* A public home page.
* A login page.
* A protected dashboard.
* A logout button.

Requirements:

* Unauthenticated users cannot access the dashboard.
* Authenticated users can access the dashboard.
* Authentication loading state is handled.
* Logout returns the user to a public page.

### 🖆 Exercise: Protected Layout

Create a protected application layout containing:

* Dashboard.
* Profile.
* Settings.
* Navigation sidebar.

Requirements:

* All child routes require authentication.
* The layout is shared between child routes.
* Unauthenticated users are redirected to login.

### 🖆 Exercise: Role-Based Access

Create three roles:

* Admin.
* Editor.
* Viewer.

Define the following permissions:

| Feature | Admin | Editor | Viewer |
| --- | --- | --- | --- |
| View dashboard | Yes | Yes | Yes |
| Manage users | Yes | No | No |
| Create articles | Yes | Yes | No |
| Publish articles | Yes | Yes | No |
| Delete articles | Yes | No | No |

Implement route guards based on these permissions.

### 🖆 Exercise: Return to Original Route

Implement a login flow that:

* Preserves the originally requested route.
* Redirects the user to login.
* Restores the original destination after successful authentication.
* Rejects unsafe external redirect destinations.

### 🖆 Exercise: Backend Authorization

Build a simple API with user-owned resources.

Requirements:

* Authenticate every protected request.
* Allow users to access their own records.
* Prevent users from accessing another user's records.
* Return appropriate HTTP 401 and 403 responses.
* Test access attempts using different user identities.

# 🗁 Key Takeaways

* Authentication verifies a user's identity.
* Authorization determines what the user can access.
* Route guards control frontend navigation and rendering.
* Authentication state should distinguish loading, authenticated, and unauthenticated states.
* Protected layouts reduce duplicated route-guard logic.
* React Router supports route protection through components, nested routes, and data loaders.
* Next.js supports server-side access checks and request interception.
* Roles and permissions provide different levels of access control.
* Resource ownership checks prevent unauthorized access to individual records.
* Frontend route protection is not a substitute for backend security.
* Every protected API operation and sensitive resource must enforce authorization on the server.
