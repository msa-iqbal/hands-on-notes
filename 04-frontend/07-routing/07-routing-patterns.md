# Frontend Routing Patterns

Routing patterns are reusable architectural approaches for organizing navigation and route behavior in frontend applications.

As applications grow, routing becomes more complex. A simple collection of URL-to-component mappings may no longer be sufficient.

Applications may require:

* Nested layouts.
* Protected routes.
* Dynamic route parameters.
* Shared data loading.
* Role-based access.
* Route-level error handling.
* Modal navigation.
* Lazy-loaded pages.
* Multi-step workflows.
* URL-driven application state.

Understanding common routing patterns helps developers build applications that are maintainable, scalable, and predictable.

This document explores practical routing architectures using React Router and Next.js, along with their trade-offs and implementation strategies.

# 🗁 Centralized Route Configuration

Centralized routing keeps route definitions in one location rather than scattering them throughout the application.

This is particularly useful when an application contains many routes.

### 🖆 Basic Route Configuration

```tsx
import {
  createBrowserRouter,
  RouterProvider,
} from "react-router";

import HomePage from "./pages/HomePage";
import AboutPage from "./pages/AboutPage";
import ProductsPage from "./pages/ProductsPage";
import NotFoundPage from "./pages/NotFoundPage";

const router = createBrowserRouter([
  {
    path: "/",
    Component: HomePage,
  },
  {
    path: "/about",
    Component: AboutPage,
  },
  {
    path: "/products",
    Component: ProductsPage,
  },
  {
    path: "*",
    Component: NotFoundPage,
  },
]);

function App() {
  return <RouterProvider router={router} />;
}

export default App;
```

Route definitions are separated from the page components.

### 🖆 Benefits

* Provides a single source of route definitions.
* Makes route structures easier to inspect.
* Simplifies route-level configuration.
* Supports loaders, actions, and error boundaries.
* Makes large applications easier to organize.

### 🖆 When to Use

Centralized route configuration is useful for:

* Medium and large applications.
* Applications with nested routes.
* Applications using React Router data APIs.
* Applications with route-level authorization.
* Applications requiring consistent route metadata.

# 🗁 Nested Layout Routing

Nested layout routing allows multiple pages to share a common layout.

For example, a dashboard may contain a sidebar, header, and footer that remain visible while users navigate between dashboard pages.

### 🖆 Route Structure

```text
Application
│
├── PublicLayout
│   ├── Home
│   ├── About
│   └── Contact
│
└── DashboardLayout
    ├── Overview
    ├── Analytics
    ├── Users
    └── Settings
```

### 🖆 Layout Components

```tsx
import { Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div className="dashboard-layout">
      <header>
        <h1>Dashboard</h1>
      </header>

      <aside>
        Dashboard Navigation
      </aside>

      <main>
        <Outlet />
      </main>

      <footer>
        Dashboard Footer
      </footer>
    </div>
  );
}

export default DashboardLayout;
```

The `Outlet` component renders the matched child route.

### 🖆 Nested Route Configuration

```tsx
import { createBrowserRouter } from "react-router";

const router = createBrowserRouter([
  {
    path: "/",
    Component: PublicLayout,
    children: [
      {
        index: true,
        Component: HomePage,
      },
      {
        path: "about",
        Component: AboutPage,
      },
      {
        path: "contact",
        Component: ContactPage,
      },
    ],
  },
  {
    path: "/dashboard",
    Component: DashboardLayout,
    children: [
      {
        index: true,
        Component: DashboardOverview,
      },
      {
        path: "analytics",
        Component: AnalyticsPage,
      },
      {
        path: "users",
        Component: UsersPage,
      },
      {
        path: "settings",
        Component: SettingsPage,
      },
    ],
  },
]);
```

The dashboard layout remains shared across its child routes.

### 🖆 Benefits

* Reduces duplicated layout markup.
* Creates consistent application sections.
* Simplifies nested navigation.
* Supports shared route-level data and error handling.

# 🗁 Pathless Layout Routes

Sometimes several routes need to share a layout without adding an extra URL segment.

A pathless layout route provides this behavior.

### 🖆 Example

```tsx
import { createBrowserRouter } from "react-router";

const router = createBrowserRouter([
  {
    Component: MainLayout,
    children: [
      {
        path: "/",
        Component: HomePage,
      },
      {
        path: "/products",
        Component: ProductsPage,
      },
      {
        path: "/about",
        Component: AboutPage,
      },
    ],
  },
]);
```

The `MainLayout` does not introduce a new URL segment.

The resulting routes remain:

```text
/
/products
/about
```

### 🖆 When to Use

Pathless layout routes are useful for:

* Shared navigation.
* Authentication boundaries.
* Common application shells.
* Shared error boundaries.
* Grouping routes with common behavior.

# 🗁 Protected Route Pattern

Protected routing restricts access to pages based on authentication or authorization requirements.

A common pattern is to place protected routes under a shared authentication layout.

### 🖆 Protected Route Structure

```text
Application
│
├── Public Routes
│   ├── Login
│   └── Register
│
└── Protected Layout
    │
    ├── Dashboard
    ├── Profile
    ├── Settings
    │
    └── Admin Guard
        ├── User Management
        └── System Settings
```

### 🖆 Authentication Layout

```tsx
import {
  Navigate,
  Outlet,
  useLocation,
} from "react-router";

function RequireAuth() {
  const { user, isLoading } = useAuth();
  const location = useLocation();

  if (isLoading) {
    return <p>Loading...</p>;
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

  return <Outlet />;
}
```

### 🖆 Route Configuration

```tsx
const router = createBrowserRouter([
  {
    path: "/login",
    Component: LoginPage,
  },
  {
    path: "/register",
    Component: RegisterPage,
  },
  {
    Component: RequireAuth,
    children: [
      {
        path: "/dashboard",
        Component: DashboardPage,
      },
      {
        path: "/profile",
        Component: ProfilePage,
      },
      {
        path: "/settings",
        Component: SettingsPage,
      },
    ],
  },
]);
```

### 🖆 Important Security Principle

Frontend route protection controls the user interface, not the security of backend resources.

The server must independently validate authentication, permissions, and resource ownership for every protected operation.

# 🗁 Role-Based Routing Pattern

Role-based routing organizes routes according to user roles.

For example:

```text
Application
│
├── User Routes
│   ├── Dashboard
│   └── Profile
│
├── Editor Routes
│   ├── Article Management
│   └── Content Editor
│
└── Admin Routes
    ├── User Management
    ├── System Settings
    └── Reports
```

### 🖆 Role Guard

```tsx
import { Navigate, Outlet } from "react-router";

type Role = "admin" | "editor" | "user";

function RequireRole({
  allowedRoles,
}: {
  allowedRoles: Role[];
}) {
  const { user, isLoading } = useAuth();

  if (isLoading) {
    return <p>Checking access...</p>;
  }

  if (!user) {
    return <Navigate to="/login" replace />;
  }

  if (!allowedRoles.includes(user.role)) {
    return <Navigate to="/forbidden" replace />;
  }

  return <Outlet />;
}
```

### 🖆 Applying Role-Based Routing

```tsx
const router = createBrowserRouter([
  {
    path: "/",
    Component: PublicLayout,
    children: [
      {
        path: "login",
        Component: LoginPage,
      },
    ],
  },
  {
    Component: RequireAuth,
    children: [
      {
        path: "dashboard",
        Component: DashboardPage,
      },
      {
        Component: RequireRole,
        loader: undefined,
        children: [
          {
            path: "admin",
            Component: AdminPage,
          },
        ],
      },
    ],
  },
]);
```

In this example, the role guard would need to receive its allowed roles through a wrapper or route-specific metadata. A reusable wrapper can make this explicit:

```tsx
function AdminRoute() {
  return (
    <RequireRole allowedRoles={["admin"]}>
      <Outlet />
    </RequireRole>
  );
}
```

Then use it as a parent route:

```tsx
{
  Component: AdminRoute,
  children: [
    {
      path: "admin",
      Component: AdminPage,
    },
    {
      path: "admin/users",
      Component: UserManagementPage,
    },
  ],
}
```

This keeps role requirements explicit and reusable.

# 🗁 Route Configuration with Metadata

Route metadata allows developers to associate additional information with routes.

Examples include:

* Page titles.
* Required permissions.
* Breadcrumb labels.
* Navigation labels.
* Analytics identifiers.
* Layout preferences.

React Router supports custom route metadata through the `handle` property in route objects.

### 🖆 Defining Route Metadata

```tsx
const router = createBrowserRouter([
  {
    path: "/dashboard",
    Component: DashboardLayout,
    handle: {
      title: "Dashboard",
      breadcrumb: "Dashboard",
    },
    children: [
      {
        path: "users",
        Component: UsersPage,
        handle: {
          title: "Users",
          breadcrumb: "User Management",
        },
      },
      {
        path: "settings",
        Component: SettingsPage,
        handle: {
          title: "Settings",
          breadcrumb: "Settings",
        },
      },
    ],
  },
]);
```

### 🖆 Reading Route Metadata

React Router provides `useMatches` for inspecting the active route matches in a data-router application.

```tsx
import { useMatches } from "react-router";

function Breadcrumbs() {
  const matches = useMatches();

  const breadcrumbs = matches
    .filter((match) => match.handle?.breadcrumb)
    .map((match) => match.handle.breadcrumb);

  return (
    <nav aria-label="Breadcrumb">
      {breadcrumbs.map((label, index) => (
        <span key={`${label}-${index}`}>
          {index > 0 && " / "}
          {label}
        </span>
      ))}
    </nav>
  );
}
```

For a strongly typed application, define a shared metadata type and extend React Router's route handle types.

### 🖆 Benefits

* Keeps route-related information near route definitions.
* Supports dynamic breadcrumbs.
* Enables centralized page-title handling.
* Helps generate navigation menus.
* Reduces duplicated route metadata.

# 🗁 Lazy-Loaded Route Pattern

Large applications can contain many pages that users do not visit during every session.

Loading every page in the initial JavaScript bundle can increase startup time.

Lazy-loaded routing splits page code into separate chunks and loads them when needed.

### 🖆 Using React lazy and Suspense

```tsx
import {
  lazy,
  Suspense,
} from "react";

import {
  Routes,
  Route,
} from "react-router";

const DashboardPage = lazy(
  () => import("./pages/DashboardPage")
);

const ReportsPage = lazy(
  () => import("./pages/ReportsPage")
);

function AppRoutes() {
  return (
    <Suspense fallback={<p>Loading page...</p>}>
      <Routes>
        <Route
          path="/dashboard"
          element={<DashboardPage />}
        />

        <Route
          path="/reports"
          element={<ReportsPage />}
        />
      </Routes>
    </Suspense>
  );
}
```

The page modules are loaded when their components are rendered.

### 🖆 Route-Level Lazy Loading with Data Routers

React Router also supports lazy route modules.

```tsx
import { createBrowserRouter } from "react-router";

const router = createBrowserRouter([
  {
    path: "/dashboard",
    lazy: () => import("./routes/dashboard"),
  },
  {
    path: "/reports",
    lazy: () => import("./routes/reports"),
  },
]);
```

A route module can export route properties such as:

```tsx
export function Component() {
  return <h1>Dashboard</h1>;
}

export function ErrorBoundary() {
  return <h1>Unable to load dashboard</h1>;
}
```

Route-level lazy loading is particularly useful when route-specific components and logic are large.

# 🗁 Data-Driven Routing Pattern

In a data-driven routing architecture, route definitions and their associated data requirements are organized together.

React Router data routers support:

* Loaders for reading data.
* Actions for handling mutations.
* Error boundaries for route-level failures.
* Navigation states for pending transitions.

### 🖆 Route Loader

```tsx
async function productsLoader() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Response("Failed to load products", {
      status: response.status,
    });
  }

  return response.json();
}
```

### 🖆 Consuming Loader Data

```tsx
import { useLoaderData } from "react-router";

type Product = {
  id: string;
  name: string;
};

function ProductsPage() {
  const products = useLoaderData() as Product[];

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name}
        </li>
      ))}
    </ul>
  );
}
```

### 🖆 Connecting the Loader to a Route

```tsx
const router = createBrowserRouter([
  {
    path: "/products",
    loader: productsLoader,
    Component: ProductsPage,
  },
]);
```

The route loader provides the data before the route component renders with its loader data.

For production applications, also consider cancellation through `request.signal`, authentication, error handling, caching, and data freshness.

# 🗁 Route-Level Error Boundaries

An application should handle route errors without necessarily replacing the entire application interface.

React Router supports route-level error boundaries through `ErrorBoundary` or `errorElement`.

### 🖆 Basic Error Boundary

```tsx
import {
  isRouteErrorResponse,
  useRouteError,
} from "react-router";

function ProductsErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <div>
        <h1>{error.status}</h1>
        <p>{error.statusText}</p>
      </div>
    );
  }

  return (
    <div>
      <h1>Something went wrong</h1>
      <p>Unable to display products.</p>
    </div>
  );
}
```

### 🖆 Applying an Error Boundary

```tsx
const router = createBrowserRouter([
  {
    path: "/products",
    loader: productsLoader,
    Component: ProductsPage,
    ErrorBoundary: ProductsErrorBoundary,
  },
]);
```

This creates a localized error-handling boundary for the products route.

A parent route can also provide a shared error boundary for its descendants.

# 🗁 Modal Routing Pattern

Modal routing displays a modal while preserving the context of the page underneath it.

For example:

```text
/products
```

A user opens a product:

```text
/products/101
```

Instead of replacing the entire products page, the application displays the product details in a modal.

This is useful for:

* Image galleries.
* Product previews.
* Quick-view dialogs.
* Profile previews.
* Contextual details.

### 🖆 Navigation State for Background Location

A common React Router pattern uses navigation state to preserve the previous location.

```tsx
import {
  Link,
  useLocation,
} from "react-router";

function ProductCard({
  product,
}: {
  product: { id: string; name: string };
}) {
  const location = useLocation();

  return (
    <Link
      to={`/products/${product.id}`}
      state={{ backgroundLocation: location }}
    >
      {product.name}
    </Link>
  );
}
```

### 🖆 Rendering the Background and Modal Routes

```tsx
import {
  Routes,
  Route,
  useLocation,
} from "react-router";

function AppRoutes() {
  const location = useLocation();

  const backgroundLocation =
    location.state?.backgroundLocation;

  return (
    <>
      <Routes location={backgroundLocation || location}>
        <Route
          path="/products"
          element={<ProductsPage />}
        />

        <Route
          path="/products/:productId"
          element={<ProductDetailsPage />}
        />
      </Routes>

      {backgroundLocation && (
        <Routes>
          <Route
            path="/products/:productId"
            element={<ProductModal />}
          />
        </Routes>
      )}
    </>
  );
}
```

The first route tree renders the background page using the previous location.

The second route tree renders the modal using the current location.

### 🖆 Important Modal Routing Considerations

* Directly opening a product URL should still display a full product page.
* Browser Back should close the modal when navigation state is available.
* The modal should support keyboard interaction.
* Focus should move into the modal and return appropriately when it closes.
* The URL should represent the displayed resource.
* Navigation state should be treated as presentation context, not as authorization data.

# 🗁 Multi-Step Form Routing Pattern

Multi-step forms often represent each step as a separate route.

For example:

```text
/register
├── /register/account
├── /register/profile
├── /register/address
└── /register/confirmation
```

This approach provides several advantages:

* Each step has a shareable URL.
* Browser Back and Forward can navigate between steps.
* Each step can have its own validation.
* The application can display progress indicators.
* Step-specific components remain isolated.

### 🖆 Multi-Step Route Configuration

```tsx
const router = createBrowserRouter([
  {
    path: "/register",
    Component: RegistrationLayout,
    children: [
      {
        index: true,
        Component: AccountStep,
      },
      {
        path: "profile",
        Component: ProfileStep,
      },
      {
        path: "address",
        Component: AddressStep,
      },
      {
        path: "confirmation",
        Component: ConfirmationStep,
      },
    ],
  },
]);
```

### 🖆 Navigating Between Steps

```tsx
import { useNavigate } from "react-router";

function AccountStep() {
  const navigate = useNavigate();

  function continueToProfile() {
    navigate("/register/profile");
  }

  return (
    <button onClick={continueToProfile}>
      Continue
    </button>
  );
}
```

### 🖆 Managing Form Data

Form data can be maintained in:

* Shared application state.
* Context.
* A form-management library.
* Server-side temporary registration state.
* Carefully designed URL parameters for non-sensitive values.

Avoid placing passwords, personal secrets, or sensitive form data in URLs.

The application should also prevent users from submitting later steps before satisfying the required earlier steps.

# 🗁 URL-Driven State Pattern

A well-designed frontend application uses the URL to represent state that users may want to share, bookmark, or restore.

For example:

```text
/products?category=phones&sort=price&page=2
```

This URL represents:

* Selected category.
* Sorting preference.
* Current pagination page.

### 🖆 Why URL State Matters

Without URL-based state, a user may select filters and then lose them after refreshing the page.

URL-based state provides:

* Shareable views.
* Browser history support.
* Bookmarkable filters.
* Refresh persistence.
* Better navigation behavior.

### 🖆 Example

```tsx
import { useSearchParams } from "react-router";

function ProductFilters() {
  const [searchParams, setSearchParams] = useSearchParams();

  const category = searchParams.get("category") ?? "all";
  const sort = searchParams.get("sort") ?? "newest";

  function updateFilter(
    key: string,
    value: string
  ) {
    const nextParams = new URLSearchParams(searchParams);

    nextParams.set(key, value);

    setSearchParams(nextParams);
  }

  return (
    <div>
      <select
        value={category}
        onChange={(event) =>
          updateFilter("category", event.target.value)
        }
      >
        <option value="all">All Products</option>
        <option value="phones">Phones</option>
        <option value="laptops">Laptops</option>
      </select>

      <select
        value={sort}
        onChange={(event) =>
          updateFilter("sort", event.target.value)
        }
      >
        <option value="newest">Newest</option>
        <option value="price">Price</option>
      </select>
    </div>
  );
}
```

The selected values remain represented in the URL.

# 🗁 Feature-Based Routing Pattern

Feature-based routing organizes routes around application features rather than keeping every route in one large folder.

This is particularly useful in large applications.

### 🖆 Example Structure

```text
src/
│
├── app/
│   ├── router.tsx
│   └── providers.tsx
│
├── features/
│   ├── authentication/
│   │   ├── pages/
│   │   ├── components/
│   │   └── routes.tsx
│   │
│   ├── products/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── loaders/
│   │   └── routes.tsx
│   │
│   ├── users/
│   │   ├── pages/
│   │   ├── components/
│   │   └── routes.tsx
│   │
│   └── dashboard/
│       ├── pages/
│       ├── components/
│       └── routes.tsx
│
└── shared/
    ├── components/
    └── layouts/
```

### 🖆 Feature Route Definitions

A product feature can export its route definitions:

```tsx
import type { RouteObject } from "react-router";

export const productRoutes: RouteObject[] = [
  {
    path: "/products",
    Component: ProductsPage,
  },
  {
    path: "/products/:productId",
    Component: ProductDetailsPage,
  },
];
```

The main router combines feature routes:

```tsx
import {
  createBrowserRouter,
} from "react-router";

const router = createBrowserRouter([
  ...authenticationRoutes,
  ...productRoutes,
  ...userRoutes,
  ...dashboardRoutes,
]);
```

This example illustrates route composition. Shared layouts, access boundaries, and route conflicts still need to be designed deliberately.

### 🖆 Benefits

* Keeps feature-specific routes close to their implementation.
* Reduces the size of central route configuration.
* Supports team ownership.
* Encourages modular architecture.
* Makes large applications easier to maintain.

# 🗁 Next.js File-System Routing Pattern

Next.js uses file-system routing.

Routes are generated from files and folders inside the application's routing directory.

With the App Router, the `app` directory defines the route structure.

### 🖆 Example Structure

```text
app/
│
├── layout.tsx
├── page.tsx
│
├── about/
│   └── page.tsx
│
├── products/
│   ├── page.tsx
│   └── [productId]/
│       └── page.tsx
│
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── analytics/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

This creates routes such as:

```text
/
/about
/products
/products/:productId
/dashboard
/dashboard/analytics
/dashboard/settings
```

### 🖆 Shared Layouts

A layout can provide shared UI for nested pages.

```tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <aside>Dashboard Navigation</aside>

      <main>{children}</main>
    </div>
  );
}
```

### 🖆 Route Groups

Route groups organize related routes without changing their public URL paths.

```text
app/
│
├── (marketing)/
│   ├── about/
│   │   └── page.tsx
│   └── pricing/
│       └── page.tsx
│
└── (dashboard)/
    └── dashboard/
        └── page.tsx
```

The parentheses are not included in the URL.

Route groups are useful for organizing application sections with different layouts or conventions.

# 🗁 Routing Pattern Selection

Different patterns solve different architectural problems.

| Pattern | Best suited for |
| --- | --- |
| Centralized route configuration | Managing route definitions |
| Nested layout routing | Shared layouts and navigation |
| Pathless layout routes | Shared behavior without URL segments |
| Protected routing | Authentication requirements |
| Role-based routing | Role-specific access |
| Route metadata | Breadcrumbs and page information |
| Lazy-loaded routing | Reducing initial JavaScript loading |
| Data-driven routing | Coordinating route data and mutations |
| Route-level error boundaries | Isolating route failures |
| Modal routing | Contextual modal navigation |
| Multi-step routing | Wizard-style workflows |
| URL-driven state | Shareable filters and application views |
| Feature-based routing | Large modular applications |
| File-system routing | Framework-managed route organization |

A single application can combine several of these patterns.

For example, a dashboard application might use:

* Feature-based routing for modular organization.
* Nested layouts for shared dashboard UI.
* Protected routing for authentication.
* Role-based routing for administration.
* Route loaders for data requirements.
* Lazy loading for large sections.
* Route error boundaries for failure isolation.

# 🗁 Common Routing Architecture Mistakes

| Mistake | Consequence | Better approach |
| --- | --- | --- |
| Keeping every route in one component | Difficult to maintain | Use modular route configuration |
| Duplicating layouts | Inconsistent UI and repeated code | Use nested layouts |
| Mixing authorization with presentation | Difficult to reason about security | Separate access policies |
| Trusting frontend guards | APIs may remain exposed | Enforce authorization on the server |
| Loading every page immediately | Larger initial bundle | Apply route-level code splitting |
| Putting sensitive information in URLs | Data exposure | Use secure state or server-side storage |
| Ignoring direct URL access | Broken refresh and deep links | Configure proper server fallback or framework routing |
| Overengineering simple applications | Unnecessary complexity | Start with the simplest suitable pattern |
| Creating conflicting route definitions | Unexpected matching behavior | Design route hierarchy deliberately |
| Duplicating route metadata | Inconsistent breadcrumbs and titles | Use route metadata |

# 🗁 Practical Exercises

### 🖆 Exercise: Centralized Route Architecture

Build a React application with:

* Home.
* About.
* Products.
* Product details.
* Dashboard.
* Not found.

Requirements:

* Use `createBrowserRouter`.
* Keep route definitions centralized.
* Use meaningful route names.
* Handle unknown URLs.

### 🖆 Exercise: Nested Dashboard

Create a dashboard with:

* Overview.
* Analytics.
* Users.
* Settings.

Requirements:

* Use a shared dashboard layout.
* Use nested routes and `Outlet`.
* Add active navigation states.
* Preserve the layout during navigation.

### 🖆 Exercise: Route Metadata

Add metadata to each route.

Requirements:

* Define page titles.
* Define breadcrumb labels.
* Generate breadcrumbs using `useMatches`.
* Avoid duplicating breadcrumb configuration inside individual pages.

### 🖆 Exercise: Protected Admin Routes

Build an application with:

* Public pages.
* Authenticated pages.
* Admin-only pages.
* A forbidden page.

Requirements:

* Use a shared authentication guard.
* Use a role guard.
* Handle authentication loading.
* Enforce actual authorization through the backend.

### 🖆 Exercise: Lazy-Loaded Pages

Split a large application into route-level chunks.

Requirements:

* Lazy-load reports and analytics pages.
* Display loading feedback.
* Handle loading failures appropriately.
* Inspect the production build output.

### 🖆 Exercise: Modal Routing

Create a product listing with modal product previews.

Requirements:

* Open product details in a modal.
* Preserve the product listing behind the modal.
* Support direct navigation to the product URL.
* Support browser Back navigation.
* Implement keyboard-accessible modal behavior.

### 🖆 Exercise: Complete Routing Architecture

Design a production-style application with:

* Public and private layouts.
* Feature-based route modules.
* Nested dashboard routes.
* Role-based administration.
* Route metadata.
* Lazy-loaded pages.
* Route-level data loaders.
* Error boundaries.
* URL-driven filters.
* A not-found page.

Document the routing decisions and explain why each pattern was selected.

# 🗁 Key Takeaways

* Routing patterns provide reusable approaches for organizing frontend navigation.
* Centralized configuration makes route definitions easier to manage.
* Nested layouts reduce duplicated UI.
* Pathless routes share behavior without introducing URL segments.
* Protected and role-based routes organize access requirements.
* Route metadata supports breadcrumbs, titles, and navigation generation.
* Lazy-loaded routes improve initial loading performance.
* Data routers coordinate route data loading, mutations, and error handling.
* Modal routing preserves background-page context.
* Multi-step routing represents workflows through URL paths.
* URL-driven state makes application views shareable and restorable.
* Feature-based routing improves modularity in large applications.
* Next.js provides file-system routing through the App Router.
* Real authorization must always be enforced by trusted server-side code.
