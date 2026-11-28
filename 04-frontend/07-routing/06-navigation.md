# Frontend Navigation

Navigation is the mechanism that allows users to move between pages, views, and sections of an application.

In frontend development, navigation involves more than displaying links. It includes route transitions, browser history, active navigation states, programmatic navigation, nested navigation, query parameters, redirects, and navigation accessibility.

A well-designed navigation system helps users understand where they are, where they can go, and how to reach the information they need.

This document covers navigation concepts, navigation components, React Router navigation, programmatic navigation, browser history, active links, and practical navigation patterns.

# 🗁 Navigation Fundamentals

Navigation connects different parts of an application.

Consider an application with these routes:

```text
/
├── /about
├── /products
│   ├── /products/phones
│   └── /products/laptops
├── /blog
│   └── /blog/:slug
├── /login
└── /dashboard
```

Users should be able to move between these routes through links, buttons, menus, and other navigation controls.

### 🖆 Types of Navigation

**Primary navigation**

Provides access to the application's main sections.

Examples:

* Home
* Products
* Services
* About
* Contact

**Secondary navigation**

Provides access to subsections within a primary section.

Examples:

* Product categories.
* Dashboard sections.
* Documentation chapters.

**Breadcrumb navigation**

Shows the current page's position within a hierarchy.

Example:

```text
Home / Products / Laptops / Product Details
```

**Tab navigation**

Allows users to switch between related views or sections.

Examples:

* Overview.
* Activity.
* Settings.

**Pagination navigation**

Allows users to move between pages of a larger dataset.

**Programmatic navigation**

Changes the current route through application logic rather than a directly clicked link.

Examples:

* Redirecting after login.
* Navigating after submitting a form.
* Returning to a previous page.

# 🗁 Links vs Buttons

Links and buttons may look similar, but they represent different interactions.

### 🖆 Links

Use links when the purpose is to navigate to another location.

In React Router:

```tsx
import { Link } from "react-router";

function Navigation() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
      <Link to="/products">Products</Link>
    </nav>
  );
}
```

A `Link` renders an anchor element and performs client-side navigation through React Router.

Use links for:

* Navigation menus.
* Breadcrumbs.
* Article links.
* Product links.
* Pagination destinations.
* Links to external websites.

### 🖆 Buttons

Use buttons when the purpose is to perform an action.

```tsx
function LogoutButton() {
  function handleLogout() {
    console.log("Logging out...");
  }

  return (
    <button onClick={handleLogout}>
      Logout
    </button>
  );
}
```

Use buttons for:

* Submitting forms.
* Opening dialogs.
* Saving data.
* Deleting records.
* Expanding menus.
* Performing actions.

### 🖆 Navigating with a Button

Sometimes an action should trigger navigation.

For example:

```tsx
import { useNavigate } from "react-router";

function CreateProductButton() {
  const navigate = useNavigate();

  function handleClick() {
    navigate("/products/new");
  }

  return (
    <button onClick={handleClick}>
      Create Product
    </button>
  );
}
```

This is appropriate when navigation is part of an application action.

For ordinary navigation destinations, prefer links because they provide native browser behavior, keyboard accessibility, and link semantics.

# 🗁 React Router Navigation

React Router provides several APIs for application navigation.

Common navigation tools include:

| API | Purpose |
| --- | --- |
| `Link` | Navigate through links |
| `NavLink` | Navigate with active-state support |
| `useNavigate` | Navigate programmatically |
| `useLocation` | Read the current location |
| `useSearchParams` | Read and update query parameters |
| `Navigate` | Navigate declaratively |
| `useNavigation` | Inspect navigation state in data routers |

The examples in this section use React Router v7 imports from `react-router`. React Router v6 projects commonly import these APIs from `react-router-dom`.

### 🖆 Link Component

The `Link` component provides client-side navigation without performing a full document reload.

```tsx
import { Link } from "react-router";

function MainNavigation() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/products">Products</Link>
      <Link to="/about">About</Link>
    </nav>
  );
}
```

The `to` prop accepts a destination.

It can be a string or a location object.

```tsx
<Link to="/products">Products</Link>

<Link
  to={{
    pathname: "/products",
    search: "?category=electronics",
  }}
>
  Electronics
</Link>
```

### 🖆 Link vs Anchor Element

An ordinary anchor:

```tsx
<a href="/about">About</a>
```

Typically causes the browser to request a new document.

A React Router link:

```tsx
<Link to="/about">About</Link>
```

Uses the router to update the URL and render the matched route without a full page reload.

Use a normal anchor for external websites or destinations that should perform a regular document navigation.

```tsx
<a
  href="https://developer.mozilla.org"
  target="_blank"
  rel="noopener noreferrer"
>
  MDN Documentation
</a>
```

# 🗁 Active Navigation

Users should be able to identify their current location in an application.

React Router provides `NavLink` for navigation links that automatically receive active-state information.

### 🖆 Basic NavLink

```tsx
import { NavLink } from "react-router";

function Navigation() {
  return (
    <nav>
      <NavLink to="/">
        Home
      </NavLink>

      <NavLink to="/products">
        Products
      </NavLink>

      <NavLink to="/about">
        About
      </NavLink>
    </nav>
  );
}
```

By default, `NavLink` determines whether the link matches the current location.

The active link receives an `active` class.

### 🖆 Styling Active Links

```tsx
import { NavLink } from "react-router";

function Navigation() {
  return (
    <nav className="navigation">
      <NavLink
        to="/"
        end
        className={({ isActive }) =>
          isActive ? "nav-link active" : "nav-link"
        }
      >
        Home
      </NavLink>

      <NavLink
        to="/products"
        className={({ isActive }) =>
          isActive ? "nav-link active" : "nav-link"
        }
      >
        Products
      </NavLink>
    </nav>
  );
}
```

CSS:

```css
.navigation {
  display: flex;
  gap: 1.5rem;
}

.nav-link {
  color: #555;
  text-decoration: none;
}

.nav-link.active {
  color: #2563eb;
  font-weight: 700;
}
```

The `end` prop ensures that the root link matches only the root URL.

Without it, `/` can also match descendant paths.

### 🖆 Using the Style Callback

The `className` prop can also accept a callback.

```tsx
<NavLink
  to="/dashboard"
  className={({ isActive, isPending }) => {
    if (isPending) return "nav-link pending";
    if (isActive) return "nav-link active";

    return "nav-link";
  }}
>
  Dashboard
</NavLink>
```

In data-router navigation, `isPending` can indicate that navigation to the link is in progress.

### 🖆 Active State with aria-current

`NavLink` automatically applies `aria-current="page"` to an active link by default.

This communicates the current page to assistive technologies.

It is an important accessibility advantage of using `NavLink` for navigation menus.

# 🗁 Programmatic Navigation

Programmatic navigation changes the current route through application logic.

React Router provides the `useNavigate` hook for this purpose.

### 🖆 Basic useNavigate

```tsx
import { useNavigate } from "react-router";

function DashboardPage() {
  const navigate = useNavigate();

  function openProfile() {
    navigate("/profile");
  }

  return (
    <button onClick={openProfile}>
      View Profile
    </button>
  );
}
```

The `navigate()` function accepts a destination.

### 🖆 Navigating with Parameters

```tsx
function ProductList() {
  const navigate = useNavigate();

  function openProduct(productId: string) {
    navigate(`/products/${productId}`);
  }

  return (
    <button onClick={() => openProduct("101")}>
      View Product
    </button>
  );
}
```

For a route such as:

```text
/products/:productId
```

The destination becomes:

```text
/products/101
```

When route values come from external or user-controlled data, encode individual path segments appropriately.

### 🖆 Navigating with Query Parameters

```tsx
function SearchButton() {
  const navigate = useNavigate();

  function searchProducts() {
    navigate("/products?category=electronics&page=1");
  }

  return (
    <button onClick={searchProducts}>
      Search Electronics
    </button>
  );
}
```

The resulting URL is:

```text
/products?category=electronics&page=1
```

### 🖆 Replacing the Current History Entry

By default, navigation adds a new browser history entry.

```tsx
navigate("/dashboard");
```

To replace the current history entry:

```tsx
navigate("/dashboard", {
  replace: true,
});
```

This is useful for:

* Redirecting after login.
* Redirecting after logout.
* Removing temporary routes from browser history.
* Preventing users from returning to an intermediate redirect page.

Use replacement only when the previous location should not remain as a separate history entry.

### 🖆 Passing Navigation State

Navigation can carry temporary state without putting it in the URL.

```tsx
navigate("/checkout", {
  state: {
    source: "shopping-cart",
  },
});
```

The destination can read it through `useLocation`.

```tsx
import { useLocation } from "react-router";

function CheckoutPage() {
  const location = useLocation();

  const source = location.state?.source;

  return (
    <p>Navigation source: {source ?? "unknown"}</p>
  );
}
```

Navigation state is useful for temporary UI context.

It should not be used for information that needs to be shareable, bookmarkable, or reliably restored from a copied URL.

It is also not a security mechanism. Never trust navigation state as proof of authorization.

# 🗁 Browser History Navigation

React Router integrates with the browser's History API.

Users expect the Back and Forward buttons to work correctly.

### 🖆 Going Back

```tsx
const navigate = useNavigate();

function goBack() {
  navigate(-1);
}
```

### 🖆 Going Forward

```tsx
navigate(1);
```

### 🖆 Going Back Multiple Entries

```tsx
navigate(-2);
```

This moves back two history entries when available.

### 🖆 Browser History Considerations

A negative navigation value can take users to a page outside the application.

For example, a user may open a dashboard directly from an external link. Calling `navigate(-1)` might take them back to the external website.

If a specific fallback is required, validate the navigation context or provide a known destination.

```tsx
function BackButton() {
  const navigate = useNavigate();

  return (
    <button onClick={() => navigate("/dashboard")}>
      Back to Dashboard
    </button>
  );
}
```

# 🗁 Navigation with useLocation

The `useLocation` hook provides information about the current URL and navigation state.

### 🖆 Location Object

```tsx
import { useLocation } from "react-router";

function CurrentLocation() {
  const location = useLocation();

  return (
    <div>
      <p>Path: {location.pathname}</p>
      <p>Search: {location.search}</p>
      <p>Hash: {location.hash}</p>
    </div>
  );
}
```

For the URL:

```text
/products?category=phones#featured
```

The location contains:

| Property | Value |
| --- | --- |
| `pathname` | `/products` |
| `search` | `?category=phones` |
| `hash` | `#featured` |
| `state` | Navigation state, if provided |
| `key` | Location identifier |

### 🖆 Detecting Route Changes

The current location can be used to respond to navigation changes.

```tsx
import { useEffect } from "react";
import { useLocation } from "react-router";

function RouteTracker() {
  const location = useLocation();

  useEffect(() => {
    console.log("Current route:", location.pathname);
  }, [location.pathname]);

  return null;
}
```

This pattern can be used for:

* Analytics.
* Route-based side effects.
* Closing mobile navigation menus.
* Updating document titles.
* Scroll restoration logic.

Avoid performing unnecessary operations on every render. Use effects with appropriate dependencies.

# 🗁 Query Parameter Navigation

Query parameters represent optional URL state.

For example:

```text
/products?category=phones&page=2&sort=price
```

They are useful for:

* Search terms.
* Filters.
* Sorting.
* Pagination.
* Selected tabs.
* View preferences.

React Router provides `useSearchParams` to read and update query parameters.

### 🖆 Reading Query Parameters

```tsx
import { useSearchParams } from "react-router";

function ProductPage() {
  const [searchParams] = useSearchParams();

  const category = searchParams.get("category");
  const page = searchParams.get("page");

  return (
    <div>
      <p>Category: {category}</p>
      <p>Page: {page}</p>
    </div>
  );
}
```

### 🖆 Updating Query Parameters

```tsx
import { useSearchParams } from "react-router";

function ProductFilters() {
  const [searchParams, setSearchParams] = useSearchParams();

  function selectCategory(category: string) {
    const nextParams = new URLSearchParams(searchParams);

    nextParams.set("category", category);
    nextParams.set("page", "1");

    setSearchParams(nextParams);
  }

  return (
    <button onClick={() => selectCategory("phones")}>
      Phones
    </button>
  );
}
```

The URL updates to reflect the selected category.

Resetting the page parameter is useful when a filter changes the available result set.

### 🖆 Removing Query Parameters

```tsx
const [searchParams, setSearchParams] = useSearchParams();

function clearCategory() {
  const nextParams = new URLSearchParams(searchParams);

  nextParams.delete("category");

  setSearchParams(nextParams);
}
```

### 🖆 Replacing History During Query Updates

Repeated filter changes can create many browser history entries.

If the interaction should not create a new entry every time, use replacement:

```tsx
setSearchParams(
  {
    category: "phones",
    page: "1",
  },
  {
    replace: true,
  }
);
```

Choose between pushing and replacing based on the desired Back-button behavior.

# 🗁 Nested Navigation

Large applications often have navigation structures that reflect nested routes.

For example:

```text
/dashboard
├── /dashboard/overview
├── /dashboard/analytics
├── /dashboard/users
└── /dashboard/settings
```

A dashboard may have a shared sidebar for these routes.

### 🖆 Dashboard Navigation

```tsx
import { NavLink, Outlet } from "react-router";

function DashboardLayout() {
  return (
    <div className="dashboard">
      <aside>
        <nav>
          <NavLink to="/dashboard/overview">
            Overview
          </NavLink>

          <NavLink to="/dashboard/analytics">
            Analytics
          </NavLink>

          <NavLink to="/dashboard/users">
            Users
          </NavLink>

          <NavLink to="/dashboard/settings">
            Settings
          </NavLink>
        </nav>
      </aside>

      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

The layout remains mounted while the matched child route changes.

### 🖆 Relative Navigation

Inside nested routes, React Router supports relative navigation.

For example:

```tsx
<Link to="settings">
  Settings
</Link>
```

The destination is resolved relative to the current route context.

To navigate relative to the current URL path rather than the route hierarchy, React Router also supports the `relative` option in applicable navigation APIs.

Use absolute paths when the destination should always be rooted at a known application path.

# 🗁 Breadcrumb Navigation

Breadcrumbs show users their current position in a nested application.

Example:

```text
Home / Products / Phones / Product Details
```

They improve orientation, especially in applications with deeply nested routes.

### 🖆 Basic Breadcrumbs

```tsx
import { Link } from "react-router";

function Breadcrumbs() {
  return (
    <nav aria-label="Breadcrumb">
      <ol>
        <li>
          <Link to="/">Home</Link>
        </li>

        <li>
          <Link to="/products">Products</Link>
        </li>

        <li>
          <Link to="/products/phones">Phones</Link>
        </li>

        <li aria-current="page">
          Product Details
        </li>
      </ol>
    </nav>
  );
}
```

The current page is represented as text rather than a link.

### 🖆 Breadcrumb Best Practices

* Use a navigation landmark with an accessible label.
* Use an ordered list to represent hierarchy.
* Make previous locations clickable.
* Identify the current page with `aria-current="page"`.
* Keep breadcrumb labels understandable.
* Avoid displaying excessively long hierarchies.

For larger applications, breadcrumbs can be generated from route metadata rather than manually maintained in every page.

# 🗁 Navigation Menus

Navigation menus provide access to application sections.

They can appear in:

* Headers.
* Sidebars.
* Mobile drawers.
* Dropdown menus.
* Dashboard layouts.

### 🖆 Basic Header Navigation

```tsx
import { NavLink } from "react-router";

function Header() {
  return (
    <header>
      <Link to="/" className="logo">
        My Application
      </Link>

      <nav aria-label="Main navigation">
        <NavLink to="/" end>
          Home
        </NavLink>

        <NavLink to="/products">
          Products
        </NavLink>

        <NavLink to="/about">
          About
        </NavLink>
      </nav>
    </header>
  );
}
```

### 🖆 Mobile Navigation

Mobile navigation commonly uses a collapsible menu.

```tsx
import { useState } from "react";
import { NavLink } from "react-router";

function MobileNavigation() {
  const [isOpen, setIsOpen] = useState(false);

  function closeMenu() {
    setIsOpen(false);
  }

  return (
    <div>
      <button
        type="button"
        aria-expanded={isOpen}
        aria-controls="mobile-menu"
        onClick={() => setIsOpen((previous) => !previous)}
      >
        {isOpen ? "Close Menu" : "Open Menu"}
      </button>

      {isOpen && (
        <nav id="mobile-menu" aria-label="Mobile navigation">
          <NavLink to="/" onClick={closeMenu}>
            Home
          </NavLink>

          <NavLink to="/products" onClick={closeMenu}>
            Products
          </NavLink>

          <NavLink to="/about" onClick={closeMenu}>
            About
          </NavLink>
        </nav>
      )}
    </div>
  );
}
```

A production mobile menu should also account for keyboard interaction, focus management, and appropriate behavior when the user navigates to another route.

# 🗁 Navigation with Forms

Forms often trigger navigation after successful submission.

For example, after creating a product, the application may redirect the user to its details page.

### 🖆 Navigation After Form Submission

```tsx
import { useNavigate } from "react-router";

function CreateProductPage() {
  const navigate = useNavigate();

  async function handleSubmit(
    event: React.FormEvent<HTMLFormElement>
  ) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    const response = await fetch("/api/products", {
      method: "POST",
      body: formData,
    });

    if (!response.ok) {
      return;
    }

    const product = await response.json();

    navigate(`/products/${product.id}`);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        placeholder="Product name"
        required
      />

      <button type="submit">
        Create Product
      </button>
    </form>
  );
}
```

This example navigates after the server confirms successful creation.

In production, also handle validation errors, network failures, and duplicate submissions.

# 🗁 Navigation State in Data Routers

React Router data routers provide additional navigation information.

The `useNavigation` hook exposes the current navigation state.

### 🖆 Understanding Navigation States

Common states include:

| State | Meaning |
| --- | --- |
| `idle` | No navigation is in progress |
| `loading` | A navigation is loading route data |
| `submitting` | A form or route action is being submitted |

These states help build responsive navigation interfaces.

### 🖆 Global Navigation Indicator

```tsx
import { Outlet, useNavigation } from "react-router";

function RootLayout() {
  const navigation = useNavigation();

  const isNavigating = navigation.state !== "idle";

  return (
    <div>
      <header>
        <h1>Application</h1>
      </header>

      {isNavigating && (
        <div role="status" aria-live="polite">
          Loading page...
        </div>
      )}

      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

This can provide immediate feedback when route transitions require data loading.

For navigation that does not load data, the state may return to idle quickly.

# 🗁 Scroll Restoration

Navigation often changes the expected scroll position.

For example:

* Opening a new page should generally start at the top.
* Returning to a previous page may restore its previous scroll position.
* Changing a tab may preserve the current position.

React Router provides `ScrollRestoration` for data-router applications.

### 🖆 Using ScrollRestoration

```tsx
import {
  Outlet,
  ScrollRestoration,
} from "react-router";

function RootLayout() {
  return (
    <>
      <main>
        <Outlet />
      </main>

      <ScrollRestoration />
    </>
  );
}
```

Place it in the root layout of a data-router application.

React Router uses location information to manage scroll restoration.

For applications using ordinary declarative routing without a data router, custom scroll management may be necessary.

# 🗁 Navigation Accessibility

Navigation should work for users who rely on keyboards, screen readers, or other assistive technologies.

### 🖆 Use Semantic Navigation Elements

Use the `nav` element to identify navigation sections.

```tsx
<nav aria-label="Primary navigation">
  <Link to="/">Home</Link>
  <Link to="/about">About</Link>
</nav>
```

If a page contains multiple navigation landmarks, give each one a meaningful accessible name.

### 🖆 Provide Meaningful Link Text

Avoid vague labels:

```tsx
<Link to="/products">Click here</Link>
```

Prefer descriptive labels:

```tsx
<Link to="/products">Browse Products</Link>
```

### 🖆 Preserve Keyboard Navigation

Users should be able to:

* Reach links using Tab.
* Activate links using Enter.
* Reach buttons using Tab.
* Activate buttons using Enter or Space.
* Understand which element currently has focus.

Do not remove visible focus indicators without providing an equally clear replacement.

### 🖆 Use aria-current

For the active page:

```tsx
<NavLink to="/dashboard">
  Dashboard
</NavLink>
```

React Router's `NavLink` provides the appropriate `aria-current` attribute when active.

### 🖆 Avoid Incorrect Link and Button Usage

Use links for navigation and buttons for actions.

This helps screen readers and other assistive technologies communicate the correct interaction type.

# 🗁 Navigation Architecture Best Practices

### 🖆 Centralize Route Definitions

For larger applications, centralizing route paths can reduce duplicated strings.

```tsx
export const routes = {
  home: "/",
  login: "/login",
  dashboard: "/dashboard",
  profile: "/profile",
  products: "/products",
} as const;
```

Usage:

```tsx
<Link to={routes.dashboard}>
  Dashboard
</Link>
```

### 🖆 Separate Navigation Data

For applications with reusable menus, define navigation items as data.

```tsx
type NavigationItem = {
  label: string;
  path: string;
};

export const navigationItems: NavigationItem[] = [
  {
    label: "Home",
    path: "/",
  },
  {
    label: "Products",
    path: "/products",
  },
  {
    label: "About",
    path: "/about",
  },
];
```

Render them dynamically:

```tsx
import { NavLink } from "react-router";
import { navigationItems } from "./navigation-data";

function MainNavigation() {
  return (
    <nav aria-label="Main navigation">
      {navigationItems.map((item) => (
        <NavLink
          key={item.path}
          to={item.path}
          end={item.path === "/"}
        >
          {item.label}
        </NavLink>
      ))}
    </nav>
  );
}
```

For larger applications, navigation metadata can also include:

* Required permissions.
* Icons.
* Parent sections.
* Visibility conditions.
* External-link indicators.

Remember that hiding a navigation item based on permissions does not replace route and backend authorization.

### 🖆 Keep Navigation Predictable

* Use consistent navigation labels.
* Keep the primary navigation structure stable.
* Avoid unnecessary redirects.
* Preserve meaningful browser history.
* Use active states consistently.
* Provide clear loading feedback.
* Keep URLs meaningful and shareable.
* Avoid unnecessary full-page reloads.
* Handle invalid and unavailable destinations gracefully.

# 🗁 Common Navigation Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Using buttons for ordinary links | Loses native link semantics | Use `Link` or `NavLink` |
| Using anchors for every internal route | Can trigger full document reloads | Use React Router links |
| Forgetting active states | Users may lose orientation | Use `NavLink` |
| Using `navigate(-1)` without considering history | May leave the application | Provide a reliable fallback |
| Putting all state in navigation state | URLs become difficult to share | Use query parameters for shareable state |
| Adding every filter change to history | Back navigation becomes frustrating | Consider `replace: true` |
| Ignoring loading states | Navigation feels unresponsive | Use `useNavigation` where appropriate |
| Removing focus indicators | Makes keyboard navigation difficult | Preserve visible focus styles |
| Building menus without semantic markup | Reduces accessibility | Use appropriate navigation landmarks |
| Trusting hidden menu items as security | Routes may still be accessible | Enforce authorization separately |

# 🗁 Practical Exercises

### 🖆 Exercise: Main Navigation

Build a navigation header with:

* Home.
* About.
* Products.
* Blog.
* Contact.

Requirements:

* Use React Router `NavLink`.
* Highlight the active route.
* Keep the header visible across route changes.
* Ensure the navigation works with a keyboard.

### 🖆 Exercise: Dashboard Sidebar

Create a dashboard with:

* Overview.
* Analytics.
* Users.
* Settings.

Requirements:

* Use nested routes.
* Keep the sidebar mounted.
* Display the active navigation item.
* Navigate between sections without a full-page reload.

### 🖆 Exercise: Breadcrumb Navigation

Create breadcrumbs for:

```text
Home / Products / Phones / Product Details
```

Requirements:

* Use React Router links.
* Display the current page.
* Use semantic navigation markup.
* Identify the current page accessibly.

### 🖆 Exercise: Search Navigation

Build a product search interface.

Requirements:

* Read search terms from query parameters.
* Update the URL when users search.
* Preserve filter values.
* Support browser Back and Forward navigation.
* Make search URLs shareable.

### 🖆 Exercise: Mobile Navigation

Build a responsive navigation menu.

Requirements:

* Provide an open/close button.
* Update `aria-expanded`.
* Close the menu after navigation.
* Support keyboard navigation.
* Keep active route styling.

### 🖆 Exercise: Navigation After Submission

Create a product form.

Requirements:

* Submit product data to an API.
* Display loading and error states.
* Navigate to the product details page after successful submission.
* Prevent duplicate submissions.

# 🗁 Key Takeaways

* Navigation allows users to move between application routes and sections.
* Use `Link` for navigation and buttons for actions.
* Use `NavLink` when active-state styling is required.
* Use `useNavigate` for programmatic navigation.
* Use `useLocation` to inspect the current route.
* Use `useSearchParams` for URL-based application state.
* Use `useNavigation` to track navigation states in data-router applications.
* Use `Outlet` to build nested navigation layouts.
* Use breadcrumbs to communicate page hierarchy.
* Manage browser history intentionally.
* Use `ScrollRestoration` in React Router data-router applications.
* Build accessible navigation using semantic elements and keyboard-friendly interactions.
* Keep route definitions and reusable navigation data organized.
