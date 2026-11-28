# Nested Routes

Nested routing allows routes to exist inside other routes, creating hierarchical page structures.

It is especially useful when an application contains shared layouts, parent sections, and child pages.

For example, an admin dashboard may contain:

```text
/dashboard
/dashboard/overview
/dashboard/users
/dashboard/settings
```

All dashboard pages may share:

* A sidebar.
* A navigation header.
* A dashboard layout.
* Common authentication requirements.

Instead of repeating these elements in every page, nested routing allows them to be defined once in a parent route.

The child routes render inside the parent layout.

# 🗁 What Are Nested Routes?

A nested route is a route defined within another route.

Consider this structure:

```text
Application
└── Dashboard
    ├── Overview
    ├── Users
    └── Settings
```

The corresponding URL structure is:

```text
/dashboard
/dashboard/overview
/dashboard/users
/dashboard/settings
```

The `/dashboard` route acts as the parent route, while the remaining routes are its children.

When a child route matches, the application renders the child content inside the parent layout.

# 🗁 Why Nested Routing Is Important

Without nested routing, developers may repeat the same layout across multiple pages.

For example:

```jsx
function DashboardOverview() {
  return (
    <DashboardLayout>
      <Overview />
    </DashboardLayout>
  );
}

function DashboardUsers() {
  return (
    <DashboardLayout>
      <Users />
    </DashboardLayout>
  );
}

function DashboardSettings() {
  return (
    <DashboardLayout>
      <Settings />
    </DashboardLayout>
  );
}
```

This works, but the layout is repeatedly composed.

Nested routing provides a more centralized structure.

Benefits include:

* Reusable layouts.
* Cleaner route configuration.
* Less duplicated UI.
* Better separation of page responsibilities.
* Easier navigation organization.
* Shared loading and error boundaries.
* Scalable application architecture.

# 🗁 Nested Routes in React Router

React Router supports nested routing through nested `Route` elements.

For current React Router v7 declarative usage:

```bash
npm install react-router
```

### 🖆 Defining Parent and Child Routes

Example:

```jsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route
          path="/dashboard"
          element={<DashboardLayout />}
        >
          <Route
            path="overview"
            element={<DashboardOverview />}
          />

          <Route
            path="users"
            element={<DashboardUsers />}
          />

          <Route
            path="settings"
            element={<DashboardSettings />}
          />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

Notice that child paths do not begin with `/`.

For example:

```jsx
<Route
  path="users"
  element={<DashboardUsers />}
/>
```

The resulting URL is:

```text
/dashboard/users
```

React Router combines the parent and child paths.

### 🖆 Understanding the Parent Layout

The parent route defines the shared dashboard structure.

However, defining child routes is not enough. The parent must provide a location where matching child content can render.

React Router provides the `Outlet` component for this purpose.

```jsx
import {
  Outlet,
  Link
} from "react-router";

function DashboardLayout() {
  return (
    <div className="dashboard">
      <aside>
        <h2>Dashboard</h2>

        <nav>
          <Link to="overview">
            Overview
          </Link>

          <Link to="users">
            Users
          </Link>

          <Link to="settings">
            Settings
          </Link>
        </nav>
      </aside>

      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

`Outlet` renders the matching child route.

For example, when the current URL is:

```text
/dashboard/users
```

React Router renders:

```text
DashboardLayout
├── Sidebar
└── Main
    └── DashboardUsers
```

The sidebar remains part of the parent layout while the child content changes.

# 🗁 Understanding Outlet

`Outlet` is a React Router component used inside a parent route to render its matching child route.

Without `Outlet`, the parent component can render while its child route content has no location to appear.

Example:

```jsx
import { Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div>
      <header>Dashboard Header</header>

      <aside>Sidebar</aside>

      <main>
        <Outlet />
      </main>

      <footer>Dashboard Footer</footer>
    </div>
  );
}
```

The resulting structure changes depending on the active child route.

### 🖆 Outlet with Different Child Routes

Suppose the application contains:

```jsx
<Route
  path="/dashboard"
  element={<DashboardLayout />}
>
  <Route
    path="overview"
    element={<DashboardOverview />}
  />

  <Route
    path="users"
    element={<DashboardUsers />}
  />

  <Route
    path="settings"
    element={<DashboardSettings />}
  />
</Route>
```

The following URLs render different content inside the same layout:

| URL | Outlet content |
| --- | --- |
| `/dashboard/overview` | `DashboardOverview` |
| `/dashboard/users` | `DashboardUsers` |
| `/dashboard/settings` | `DashboardSettings` |

### 🖆 Outlet Context

A parent route can provide data to its child route components through `Outlet` context.

Example:

```jsx
import {
  Outlet,
  useOutletContext
} from "react-router";

function DashboardLayout() {
  const user = {
    name: "Muhammad",
    role: "Admin"
  };

  return (
    <div>
      <h1>Dashboard</h1>

      <Outlet context={{ user }} />
    </div>
  );
}

function DashboardOverview() {
  const { user } = useOutletContext();

  return (
    <div>
      <h2>Welcome, {user.name}</h2>
      <p>Role: {user.role}</p>
    </div>
  );
}
```

Outlet context is useful for sharing values between a parent route and its immediate nested route hierarchy.

For application-wide state, React Context or another suitable state-management solution may be more appropriate.

# 🗁 Index Routes

Sometimes a parent route should display a default page when the user visits its URL directly.

For example:

```text
/dashboard
```

Instead of displaying an empty layout, the application can render the dashboard overview.

React Router supports this through index routes.

### 🖆 Defining an Index Route

```jsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route
          path="/dashboard"
          element={<DashboardLayout />}
        >
          <Route
            index
            element={<DashboardOverview />}
          />

          <Route
            path="users"
            element={<DashboardUsers />}
          />

          <Route
            path="settings"
            element={<DashboardSettings />}
          />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

The route behavior becomes:

| URL | Rendered page |
| --- | --- |
| `/dashboard` | Dashboard overview |
| `/dashboard/users` | Dashboard users |
| `/dashboard/settings` | Dashboard settings |

An index route is a default child route rendered at the parent's exact URL.

It does not have its own path.

# 🗁 Multi-Level Nested Routes

Nested routing can contain multiple levels.

Consider an application with user profiles and their posts:

```text
/users
/users/42
/users/42/profile
/users/42/posts
/users/42/posts/100
```

The route hierarchy may look like:

```text
Application
└── Users
    └── User Details
        ├── Profile
        └── Posts
            └── Post Details
```

### 🖆 Defining Multiple Nesting Levels

```jsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route
          path="/users"
          element={<UsersLayout />}
        >
          <Route
            path=":userId"
            element={<UserLayout />}
          >
            <Route
              path="profile"
              element={<UserProfile />}
            />

            <Route
              path="posts"
              element={<UserPosts />}
            >
              <Route
                path=":postId"
                element={<PostDetails />}
              />
            </Route>
          </Route>
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

Each parent component must render an `Outlet` for its children.

For example:

```jsx
import { Outlet } from "react-router";

function UsersLayout() {
  return (
    <main>
      <h1>Users</h1>
      <Outlet />
    </main>
  );
}

function UserLayout() {
  return (
    <section>
      <h2>User Information</h2>
      <Outlet />
    </section>
  );
}

function UserPosts() {
  return (
    <section>
      <h3>User Posts</h3>
      <Outlet />
    </section>
  );
}
```

This allows multiple layouts and page components to be composed through the route hierarchy.

# 🗁 Nested Navigation

Navigation inside nested routes should use relative or absolute paths appropriately.

### 🖆 Relative Navigation

Relative paths are resolved against the current route context.

Example:

```jsx
import { Link } from "react-router";

function DashboardLayout() {
  return (
    <nav>
      <Link to="overview">
        Overview
      </Link>

      <Link to="users">
        Users
      </Link>

      <Link to="settings">
        Settings
      </Link>
    </nav>
  );
}
```

When rendered within the `/dashboard` route context, these links navigate to:

```text
/dashboard/overview
/dashboard/users
/dashboard/settings
```

### 🖆 Absolute Navigation

Absolute paths begin with `/` and resolve from the application root.

```jsx
<Link to="/dashboard/users">
  Users
</Link>
```

This explicitly navigates to:

```text
/dashboard/users
```

### 🖆 Programmatic Navigation

`useNavigate()` can also navigate between nested routes.

```jsx
import { useNavigate } from "react-router";

function DashboardButton() {
  const navigate = useNavigate();

  function openUsers() {
    navigate("/dashboard/users");
  }

  return (
    <button onClick={openUsers}>
      View Users
    </button>
  );
}
```

Use relative navigation when the destination should be based on the current route context. Use absolute paths when you want an explicit application-level destination.

# 🗁 Layout Routes

A layout route provides shared UI for multiple child routes.

Examples include:

* Main application layout.
* Dashboard layout.
* Admin layout.
* Authentication layout.
* Documentation layout.

A layout route usually contains shared components and an `Outlet`.

### 🖆 Main Application Layout

```jsx
import {
  Outlet,
  Link
} from "react-router";

function MainLayout() {
  return (
    <>
      <header>
        <nav>
          <Link to="/">Home</Link>
          <Link to="/about">About</Link>
          <Link to="/dashboard">Dashboard</Link>
        </nav>
      </header>

      <main>
        <Outlet />
      </main>

      <footer>
        Application Footer
      </footer>
    </>
  );
}
```

### 🖆 Authentication Layout

Login and registration pages may share a common layout.

```jsx
import { Outlet } from "react-router";

function AuthLayout() {
  return (
    <main className="auth-layout">
      <div className="auth-card">
        <h1>Welcome</h1>

        <Outlet />
      </div>
    </main>
  );
}
```

Route configuration:

```jsx
<Route element={<AuthLayout />}>
  <Route
    path="/login"
    element={<Login />}
  />

  <Route
    path="/register"
    element={<Register />}
  />

  <Route
    path="/forgot-password"
    element={<ForgotPassword />}
  />
</Route>
```

This is a pathless layout route because it has no `path` property.

It contributes a shared layout without adding a URL segment.

# 🗁 Nested Routes with Data Routers

React Router data routers support nested route definitions using `createBrowserRouter()`.

This approach is useful when routes require loaders, actions, error boundaries, and route-level data management.

### 🖆 Define a Nested Data Router

```jsx
import {
  createBrowserRouter,
  RouterProvider
} from "react-router";

const router = createBrowserRouter([
  {
    path: "/dashboard",
    Component: DashboardLayout,
    children: [
      {
        index: true,
        Component: DashboardOverview
      },
      {
        path: "users",
        Component: DashboardUsers
      },
      {
        path: "settings",
        Component: DashboardSettings
      }
    ]
  }
]);

function App() {
  return (
    <RouterProvider router={router} />
  );
}
```

The route hierarchy is defined using the `children` property.

The parent component must still render `Outlet`:

```jsx
import { Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Outlet />
    </div>
  );
}
```

### 🖆 Nested Loaders

A parent and child route can define separate loaders.

```jsx
const router = createBrowserRouter([
  {
    path: "/dashboard",
    loader: dashboardLoader,
    Component: DashboardLayout,
    children: [
      {
        path: "users",
        loader: usersLoader,
        Component: DashboardUsers
      }
    ]
  }
]);
```

The parent loader retrieves dashboard-level data, while the child loader retrieves user-specific data.

Route loaders are managed by the router. Do not assume that parent and child loader execution always follows a simple sequential dependency; design loaders to retrieve their own required data and coordinate explicitly when one depends on another.

# 🗁 Error Handling in Nested Routes

Nested routes can define error boundaries to handle errors within specific route sections.

For example, a dashboard may have its own error UI without replacing the entire application layout.

### 🖆 Error Element

```jsx
function DashboardError() {
  return (
    <div>
      <h2>Dashboard Error</h2>
      <p>Unable to load this section.</p>
    </div>
  );
}
```

Route configuration:

```jsx
const router = createBrowserRouter([
  {
    path: "/dashboard",
    Component: DashboardLayout,
    errorElement: <DashboardError />,
    children: [
      {
        path: "users",
        loader: usersLoader,
        Component: DashboardUsers
      }
    ]
  }
]);
```

When a route error is handled by this boundary, the dashboard's error UI can be rendered in place of the affected route branch.

More specific child error boundaries can provide more localized error handling.

# 🗁 Nested Routes in Next.js

Next.js App Router uses folders to represent nested URL segments.

Each folder can contain special files that define the layout and page for that segment.

### 🖆 Folder-Based Route Structure

Example:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── users/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

This creates:

| File | URL |
| --- | --- |
| `dashboard/page.tsx` | `/dashboard` |
| `dashboard/users/page.tsx` | `/dashboard/users` |
| `dashboard/settings/page.tsx` | `/dashboard/settings` |

### 🖆 Creating a Shared Layout

In Next.js, a layout can wrap its nested pages through the `children` prop.

```tsx
import Link from "next/link";

export default function DashboardLayout({
  children
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <header>
        <h1>Dashboard</h1>
      </header>

      <aside>
        <nav>
          <Link href="/dashboard">
            Overview
          </Link>

          <Link href="/dashboard/users">
            Users
          </Link>

          <Link href="/dashboard/settings">
            Settings
          </Link>
        </nav>
      </aside>

      <main>
        {children}
      </main>
    </div>
  );
}
```

The layout is shared by the nested dashboard pages.

Unlike React Router's `Outlet`, Next.js layouts receive their nested content through the `children` prop.

### 🖆 Nested Layouts

Next.js supports layouts at different folder levels.

Example:

```text
app/
├── layout.tsx
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    └── settings/
        ├── layout.tsx
        └── page.tsx
```

The root layout wraps the dashboard layout, and the dashboard layout wraps the settings layout.

The rendered hierarchy is:

```text
RootLayout
└── DashboardLayout
    └── SettingsLayout
        └── SettingsPage
```

This allows different sections of an application to maintain independent shared layouts.

# 🗁 Nested Routes vs Nested Components

Nested routes and nested components are related but have different responsibilities.

| Feature | Nested routes | Nested components |
| --- | --- | --- |
| Main responsibility | Organize URL-based navigation | Organize UI composition |
| URL awareness | Yes | Not necessarily |
| Route matching | Yes | No |
| Navigation support | Yes | No built-in routing |
| Typical example | `/dashboard/users` | `DashboardLayout` containing `Sidebar` |

Example of nested components:

```jsx
function Dashboard() {
  return (
    <div>
      <Sidebar />
      <MainContent />
    </div>
  );
}
```

This is component composition, not necessarily nested routing.

Example of nested routes:

```jsx
<Route
  path="/dashboard"
  element={<DashboardLayout />}
>
  <Route
    path="users"
    element={<Users />}
  />
</Route>
```

This defines a URL hierarchy and a relationship between route components.

# 🗁 Common Mistakes

* Forgetting to render `Outlet` inside a parent route component.
* Defining child paths incorrectly.
* Repeating shared layouts unnecessarily.
* Using absolute paths when relative navigation would be more appropriate.
* Forgetting index routes for parent URLs that need default content.
* Creating deeply nested routes without a clear resource or layout hierarchy.
* Assuming a child route can render without the necessary parent route structure.
* Confusing nested component composition with nested routing.
* Placing route-specific data fetching in the wrong component.
* Defining error boundaries without considering which route section they should protect.
* Forgetting that Next.js uses `children` rather than React Router's `Outlet`.

# 🗁 Best Practices

* Organize routes around meaningful application sections.
* Use parent routes for shared layouts.
* Use `Outlet` to render nested React Router content.
* Use index routes for default parent content.
* Keep route nesting aligned with the URL and UI hierarchy.
* Use relative navigation within nested route sections when appropriate.
* Avoid unnecessarily deep route hierarchies.
* Use pathless layout routes for shared UI that should not add a URL segment.
* Place loaders and error boundaries at appropriate route levels.
* Use Next.js layouts for persistent shared UI.
* Keep routing responsibilities separate from unrelated business logic.

# 🗁 Practical Exercises

**Exercise: Build a dashboard layout**

Create a dashboard with:

* Shared header.
* Sidebar.
* Main content area.
* Overview page.
* Users page.
* Settings page.

Use nested routes and `Outlet`.

Expected URLs:

```text
/dashboard
/dashboard/users
/dashboard/settings
```

**Exercise: Implement an index route**

Configure `/dashboard` to display the overview page automatically.

Make sure `/dashboard/users` and `/dashboard/settings` render their respective pages.

**Exercise: Build a multi-level route hierarchy**

Create this route structure:

```text
/users
/users/:userId
/users/:userId/profile
/users/:userId/posts
/users/:userId/posts/:postId
```

Implement the corresponding parent layouts and child pages.

**Exercise: Create an authentication layout**

Build a shared authentication layout for:

```text
/login
/register
/forgot-password
```

Make sure all three pages share the same visual structure.

**Exercise: Practice Next.js nested layouts**

Create:

```text
app/
├── layout.tsx
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── users/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

Implement a root layout and a dashboard-specific layout.

# 🗁 Key Takeaways

* Nested routing organizes routes into parent-child relationships.
* Parent routes can provide shared layouts.
* React Router uses `Outlet` to render matching child routes.
* Index routes provide default content for parent URLs.
* Multiple nesting levels support complex application structures.
* Relative and absolute navigation serve different routing needs.
* Pathless layout routes provide shared UI without adding URL segments.
* Data routers support nested loaders and error boundaries.
* Next.js uses nested folders and layouts to create hierarchical routes.
* Next.js layouts render nested content through the `children` prop.
* Good route hierarchies improve maintainability and reduce duplicated UI.

Nested routing is a core architectural technique for building dashboards, administration panels, documentation platforms, and other applications with shared layouts and hierarchical navigation.
