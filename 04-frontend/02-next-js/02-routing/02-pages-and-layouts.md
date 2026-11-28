# Next.js Pages and Layouts

Pages and layouts are fundamental building blocks of the Next.js App Router.

A page represents the unique UI of a route, while a layout provides shared UI around multiple pages. Together, they help organize application interfaces, preserve shared state, and create consistent navigation experiences.

Understanding how pages and layouts work is essential for building scalable applications.

# 🗁 Understanding Pages

A page is the primary UI for a specific route.

In the App Router, a page is created using a `page.tsx` file inside the `app/` directory.

### 🖆 Create a Page

Project structure:

```text
app/
├── page.tsx
├── about/
│   └── page.tsx
└── contact/
    └── page.tsx
```

Home page:

```tsx
// app/page.tsx

export default function HomePage() {
  return (
    <main>
      <h1>Home Page</h1>
      <p>Welcome to our application.</p>
    </main>
  );
}
```

About page:

```tsx
// app/about/page.tsx

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Learn more about our company.</p>
    </main>
  );
}
```

Contact page:

```tsx
// app/contact/page.tsx

export default function ContactPage() {
  return (
    <main>
      <h1>Contact Us</h1>
      <p>Get in touch with our team.</p>
    </main>
  );
}
```

Each `page.tsx` creates a separate route.

| Page file | URL |
| --- | --- |
| `app/page.tsx` | `/` |
| `app/about/page.tsx` | `/about` |
| `app/contact/page.tsx` | `/contact` |

### 🖆 Page Component Requirements

A page must export a React component as its default export.

```tsx
export default function ProductsPage() {
  return <h1>Products</h1>;
}
```

Pages can also be asynchronous Server Components.

```tsx
export default async function ProductsPage() {
  const response = await fetch("https://example.com/api/products");
  const products = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product: { id: number; name: string }) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </main>
  );
}
```

This allows data fetching directly inside server-rendered pages.

### 🖆 Pages Are Server Components by Default

In the App Router, pages are Server Components by default.

They can:

* Fetch data on the server.
* Access server-side resources.
* Use server-only modules.
* Render content without sending unnecessary JavaScript to the browser.

When a page needs React state, event handlers, or browser APIs, use a Client Component.

```tsx
"use client";

import { useState } from "react";

export default function CounterPage() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

You do not need to make every page a Client Component just because one section of the page is interactive. Extract the interactive section into a separate Client Component when practical.

# 🗁 Understanding Layouts

A layout is a shared UI wrapper that surrounds pages and nested layouts.

Layouts are created using `layout.tsx`.

They are useful for:

* Navigation bars.
* Sidebars.
* Headers.
* Footers.
* Shared application shells.
* Persistent UI structures.

### 🖆 Create the Root Layout

The root layout is required in an App Router application.

```tsx
// app/layout.tsx

import type { ReactNode } from "react";

export default function RootLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
      </body>
    </html>
  );
}
```

The root layout must define the document's `html` and `body` elements.

The `children` prop represents the active page or nested layout.

### 🖆 Add Shared Navigation

You can place navigation inside the root layout so it appears across all routes.

```tsx
// app/layout.tsx

import type { ReactNode } from "react";
import Link from "next/link";

export default function RootLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
            <Link href="/contact">Contact</Link>
          </nav>
        </header>

        {children}

        <footer>
          <p>My Application</p>
        </footer>
      </body>
    </html>
  );
}
```

Now the header and footer are shared across the application's routes.

# 🗁 Nested Layouts

Nested layouts allow different sections of an application to have their own shared UI.

For example, an application may have:

* A public website layout.
* An authentication layout.
* A dashboard layout.
* An administration layout.

Each layout can provide a different interface.

### 🖆 Create a Nested Layout

Consider this structure:

```text
app/
├── layout.tsx
├── page.tsx
├── dashboard/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── profile/
│   │   └── page.tsx
│   └── settings/
│       └── page.tsx
└── about/
    └── page.tsx
```

Create the dashboard layout:

```tsx
// app/dashboard/layout.tsx

import type { ReactNode } from "react";
import Link from "next/link";

export default function DashboardLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <div className="dashboard">
      <aside>
        <h2>Dashboard</h2>

        <nav>
          <Link href="/dashboard">Overview</Link>
          <Link href="/dashboard/profile">Profile</Link>
          <Link href="/dashboard/settings">Settings</Link>
        </nav>
      </aside>

      <main>
        {children}
      </main>
    </div>
  );
}
```

The dashboard layout surrounds:

* `/dashboard`
* `/dashboard/profile`
* `/dashboard/settings`

The root layout also surrounds these routes.

### 🖆 Understand Layout Nesting

The component hierarchy looks like this:

```text
RootLayout
│
├── HomePage
│
├── AboutPage
│
└── DashboardLayout
    │
    ├── DashboardPage
    ├── ProfilePage
    └── SettingsPage
```

When rendering a dashboard page, the effective hierarchy is:

```text
RootLayout
└── DashboardLayout
    └── DashboardPage
```

Next.js automatically composes these layouts according to the route structure.

# 🗁 Layout Persistence

One important characteristic of layouts is that they preserve their state across navigation within their segment.

This means a layout does not need to be recreated every time a user navigates between its child routes.

### 🖆 Example of Persistent Layout State

Consider a dashboard sidebar that maintains its expanded or collapsed state.

```tsx
// app/dashboard/layout.tsx

"use client";

import { useState } from "react";
import type { ReactNode } from "react";

export default function DashboardLayout({
  children,
}: {
  children: ReactNode;
}) {
  const [expanded, setExpanded] = useState(true);

  return (
    <div>
      <button onClick={() => setExpanded(!expanded)}>
        Toggle Sidebar
      </button>

      {expanded && <aside>Dashboard Navigation</aside>}

      <main>{children}</main>
    </div>
  );
}
```

When navigating between dashboard child routes, the layout can preserve its state.

This makes layouts useful for persistent application shells.

**Important:** A layout does not automatically receive fresh search parameters or pathname values as props. If a layout needs to respond to the current URL, use the appropriate navigation hooks in a Client Component or pass relevant information through another suitable architecture.

# 🗁 Layouts vs Pages

Although layouts and pages are both React components, they have different responsibilities.

| Feature | Page | Layout |
| --- | --- | --- |
| File | `page.tsx` | `layout.tsx` |
| Main purpose | Route-specific UI | Shared UI |
| Default component type | Server Component | Server Component |
| Default export | Required | Required |
| Receives `children` | Not normally | Yes |
| Shared across child routes | No | Yes |
| Preserves layout state | Not its responsibility | Yes, across navigation within its segment |
| Can fetch data | Yes | Yes |

### 🖆 When to Use a Page

Use a page when you need to create:

* Home page.
* Product listing.
* Product details.
* User profile.
* Dashboard overview.
* Settings screen.

### 🖆 When to Use a Layout

Use a layout when you need:

* Shared navigation.
* Persistent sidebar.
* Common header and footer.
* Dashboard shell.
* Shared section-level UI.

A useful design principle is to keep route-specific content inside pages and shared structural UI inside layouts.

# 🗁 Multiple Layouts With Route Groups

Route groups allow you to organize pages into separate sections without adding the group name to the URL.

This is useful when different application sections require different layouts.

### 🖆 Create Separate Layout Groups

```text
app/
├── layout.tsx
│
├── (marketing)/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── about/
│   │   └── page.tsx
│   └── pricing/
│       └── page.tsx
│
└── (dashboard)/
    ├── layout.tsx
    ├── dashboard/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

The marketing layout:

```tsx
// app/(marketing)/layout.tsx

import type { ReactNode } from "react";

export default function MarketingLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <div>
      <header>Marketing Header</header>
      {children}
      <footer>Marketing Footer</footer>
    </div>
  );
}
```

The dashboard layout:

```tsx
// app/(dashboard)/layout.tsx

import type { ReactNode } from "react";

export default function DashboardLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <div>
      <aside>Dashboard Sidebar</aside>
      <main>{children}</main>
    </div>
  );
}
```

Resulting URLs:

| File | URL |
| --- | --- |
| `(marketing)/page.tsx` | `/` |
| `(marketing)/about/page.tsx` | `/about` |
| `(marketing)/pricing/page.tsx` | `/pricing` |
| `(dashboard)/dashboard/page.tsx` | `/dashboard` |
| `(dashboard)/settings/page.tsx` | `/settings` |

Route group names are omitted from the URL.

**Important:** Route groups can introduce URL conflicts. For example, two different groups cannot both define pages that resolve to the same URL. Also, applications using multiple root layouts need to account for full-page navigation when moving between different root layouts.

# 🗁 Pages and Layouts With TypeScript

Next.js provides types that help define component props and route parameters.

### 🖆 Type Children

Use React's `ReactNode` type for layout children.

```tsx
import type { ReactNode } from "react";

type LayoutProps = {
  children: ReactNode;
};

export default function DashboardLayout({
  children,
}: LayoutProps) {
  return <div>{children}</div>;
}
```

### 🖆 Type Page Props

A page can define its own props.

```tsx
type Product = {
  id: number;
  name: string;
  price: number;
};

type ProductsPageProps = {
  products: Product[];
};

export default function ProductsPage({
  products,
}: ProductsPageProps) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name}: ${product.price}
        </li>
      ))}
    </ul>
  );
}
```

In a real App Router application, Next.js pages usually receive route-related props rather than arbitrary parent-supplied props. The example demonstrates typing a component that accepts product data.

### 🖆 Use Generated Route Types

Modern Next.js projects can use generated route types to validate page and layout props.

Depending on the project setup and version, these types are generated during development or builds.

For example:

```tsx
export default async function ProductPage({
  params,
}: PageProps<"/products/[id]">) {
  const { id } = await params;

  return <h1>Product: {id}</h1>;
}
```

The `PageProps` helper is available in supported modern Next.js setups after route types have been generated.

# 🗁 Layout and Template Differences

Layouts and templates both wrap child content, but their lifecycle behavior differs.

### 🖆 Layout Behavior

Layouts:

* Preserve state across navigation within their segment.
* Preserve mounted UI where possible.
* Are suitable for shared application structure.
* Can contain nested layouts.

### 🖆 Template Behavior

Templates:

* Create a new component instance when their segment is navigated.
* Reset their local state when remounted.
* Can trigger mounting-related effects again.
* Are useful when a fresh component lifecycle is required.

### 🖆 Comparison

| Feature | Layout | Template |
| --- | --- | --- |
| Shared wrapper | Yes | Yes |
| Preserves state across child navigation | Yes | No, when remounted |
| Recreates component instance on segment navigation | No, normally | Yes |
| Suitable for persistent navigation | Yes | Less suitable |
| Suitable for resetting local state | No, not by default | Yes |

Use layouts as the default choice for shared UI. Use templates only when their remounting behavior is necessary.

# 🗁 Common Mistakes

### 🖆 Missing Root Layout

**Problem:** The application does not have a valid root layout.

**Solution:** Create `app/layout.tsx` and include `html` and `body` elements.

### 🖆 Incorrect File Names

**Problem:** A route is not accessible because the file uses an incorrect name.

For example:

```text
app/about/about.tsx
```

This does not create an App Router page.

**Solution:**

```text
app/about/page.tsx
```

Use the special filename `page.tsx`.

### 🖆 Duplicating Shared UI

**Problem:** The same navigation and footer are repeated across multiple pages.

**Solution:** Move shared structures into an appropriate layout.

### 🖆 Making the Entire Layout a Client Component

**Problem:** A root layout is marked with `"use client"` only because one child needs interactivity.

**Solution:** Keep the layout as a Server Component and extract interactive behavior into smaller Client Components.

### 🖆 Expecting Layouts to Receive Updated Route Data Automatically

**Problem:** A layout relies on route parameters or query parameters changing automatically through its props.

**Solution:** Use the appropriate navigation hooks in a Client Component or handle the relevant route-specific data inside the page.

### 🖆 Using Templates Without Understanding Remounting

**Problem:** Component state unexpectedly resets during navigation.

**Solution:** Use a layout when state should persist. Use a template only when a fresh component lifecycle is intended.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Multi-Page Website

Create an application with:

* Home page.
* About page.
* Services page.
* Contact page.
* Shared root layout.
* Navigation bar.
* Footer.

Use `Link` from `next/link` for internal navigation.

### 🖆 Exercise: Build a Dashboard

Create a dashboard with:

* Dashboard overview.
* Profile page.
* Settings page.
* Persistent sidebar.
* Nested dashboard layout.

Verify that the sidebar remains available when navigating between dashboard pages.

### 🖆 Exercise: Create Multiple Layouts

Use route groups to build:

* Marketing layout.
* Authentication layout.
* Dashboard layout.

Ensure each section has the correct shared UI.

### 🖆 Exercise: Compare Layout and Template

Create a component that maintains a counter using `useState`.

Place it inside a layout, navigate between child routes, and observe whether the state persists.

Then test the same behavior using a template.

Explain the difference.

# 🗁 Key Takeaways

* `page.tsx` defines route-specific UI.
* `layout.tsx` defines shared UI around routes.
* The root layout is required in the App Router.
* Nested layouts provide shared UI for specific application sections.
* Layouts preserve their state across navigation within their segment.
* Route groups organize pages without changing URL paths.
* Templates remount when their segment is navigated.
* Pages and layouts are Server Components by default.
* Use Client Components only when browser-side functionality is necessary.
* Use TypeScript to define component props and improve maintainability.

Pages define what users see at a particular route, while layouts define the shared structure surrounding those routes. Combining them correctly creates consistent, maintainable Next.js applications.
