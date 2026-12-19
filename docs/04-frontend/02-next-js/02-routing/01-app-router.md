# Next.js App Router

The App Router is Next.js's modern routing system, built around React Server Components and filesystem-based routing.

It allows developers to organize application pages, layouts, loading interfaces, error boundaries, and API endpoints directly through the project directory structure.

The App Router uses the `app/` directory and introduces conventions that define how routes are created and how their UI is rendered.

# 🗁 Understanding the App Router

The App Router maps directories and special files to application routes.

A basic project structure:

```text
my-next-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── about/
│   │   └── page.tsx
│   └── contact/
│       └── page.tsx
├── components/
├── public/
├── package.json
└── next.config.ts
```

The important concepts are:

* `app/`: Contains route definitions and route-related UI.
* `page.tsx`: Defines the UI for a route.
* `layout.tsx`: Defines shared UI around routes.
* `loading.tsx`: Defines a loading interface.
* `error.tsx`: Defines an error boundary.
* `not-found.tsx`: Defines a not-found interface.
* `route.ts`: Defines an API endpoint.
* `template.tsx`: Defines a layout-like wrapper that creates a new instance when its segment is navigated.

# 🗁 How Filesystem Routing Works

Next.js uses directory names to construct URL paths.

A directory does not automatically become a publicly accessible page. A route becomes accessible when the appropriate special file, usually `page.tsx`, is added.

### 🖆 Create the Home Route

The root `page.tsx` defines the application's home page.

```tsx
// app/page.tsx

export default function HomePage() {
  return (
    <main>
      <h1>Home Page</h1>
      <p>Welcome to my Next.js application.</p>
    </main>
  );
}
```

URL:

```text
/
```

### 🖆 Create an About Route

Create an `about` directory and add `page.tsx`.

```text
app/
└── about/
    └── page.tsx
```

```tsx
// app/about/page.tsx

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Learn more about our application.</p>
    </main>
  );
}
```

URL:

```text
/about
```

### 🖆 Create a Contact Route

```text
app/
└── contact/
    └── page.tsx
```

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

URL:

```text
/contact
```

### 🖆 Route Mapping

| File | URL |
| --- | --- |
| `app/page.tsx` | `/` |
| `app/about/page.tsx` | `/about` |
| `app/contact/page.tsx` | `/contact` |
| `app/blog/page.tsx` | `/blog` |
| `app/dashboard/page.tsx` | `/dashboard` |

# 🗁 Nested Routing

Nested routing allows you to organize routes hierarchically.

Each nested directory represents another URL segment.

### 🖆 Create Nested Routes

Consider this structure:

```text
app/
└── dashboard/
    ├── page.tsx
    ├── settings/
    │   └── page.tsx
    └── profile/
        └── page.tsx
```

The resulting routes are:

| File | URL |
| --- | --- |
| `dashboard/page.tsx` | `/dashboard` |
| `dashboard/settings/page.tsx` | `/dashboard/settings` |
| `dashboard/profile/page.tsx` | `/dashboard/profile` |

### 🖆 Implement a Nested Route

```tsx
// app/dashboard/settings/page.tsx

export default function SettingsPage() {
  return (
    <main>
      <h1>Dashboard Settings</h1>
      <p>Manage your account settings.</p>
    </main>
  );
}
```

Visit:

```text
http://localhost:3000/dashboard/settings
```

Nested routes make it easier to organize large applications.

# 🗁 The Root Layout

The root layout is the top-level layout of an App Router application.

It is required and must define the HTML document structure using `html` and `body` elements.

### 🖆 Create the Root Layout

```tsx
// app/layout.tsx

import type { ReactNode } from "react";
import "./globals.css";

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

The `children` prop represents the active route's rendered content.

### 🖆 Add Shared UI

You can place navigation, headers, and footers inside the root layout.

```tsx
// app/layout.tsx

import type { ReactNode } from "react";
import "./globals.css";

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
            <a href="/">Home</a>
            <a href="/about">About</a>
            <a href="/contact">Contact</a>
          </nav>
        </header>

        <main>{children}</main>

        <footer>
          <p>My Application</p>
        </footer>
      </body>
    </html>
  );
}
```

The shared UI remains around the active page during navigation.

For internal navigation, Next.js's `Link` component is generally preferable to ordinary anchor elements.

# 🗁 Route Layouts

Besides the root layout, you can define layouts inside individual route directories.

These layouts apply to their child routes.

### 🖆 Create a Dashboard Layout

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── settings/
    │   └── page.tsx
    └── profile/
        └── page.tsx
```

```tsx
// app/dashboard/layout.tsx

import type { ReactNode } from "react";

export default function DashboardLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <section>
      <aside>
        <nav>
          <a href="/dashboard">Overview</a>
          <a href="/dashboard/profile">Profile</a>
          <a href="/dashboard/settings">Settings</a>
        </nav>
      </aside>

      <div>
        {children}
      </div>
    </section>
  );
}
```

Both `/dashboard/profile` and `/dashboard/settings` use the dashboard layout.

### 🖆 Understand Layout Nesting

The effective component hierarchy is:

```text
RootLayout
└── DashboardLayout
    └── Active Dashboard Page
```

Nested layouts are composed automatically by Next.js.

This is useful for:

* Admin dashboards.
* Account settings.
* User portals.
* E-commerce sections.
* Applications with multiple navigation systems.

# 🗁 Special Route Files

The App Router provides special filenames that define different behaviors for a route segment.

### 🖆 page.tsx

Defines the publicly accessible UI for a route.

```tsx
// app/products/page.tsx

export default function ProductsPage() {
  return <h1>Products</h1>;
}
```

URL:

```text
/products
```

### 🖆 layout.tsx

Defines shared UI that persists across navigation within its route segment.

```tsx
// app/products/layout.tsx

import type { ReactNode } from "react";

export default function ProductsLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <section>
      <h2>Product Section</h2>
      {children}
    </section>
  );
}
```

### 🖆 loading.tsx

Defines a loading interface for a route segment.

```tsx
// app/products/loading.tsx

export default function Loading() {
  return <p>Loading products...</p>;
}
```

Next.js uses this file to provide a loading UI while the route's content is loading.

### 🖆 error.tsx

Defines an error boundary for a route segment.

```tsx
// app/products/error.tsx

"use client";

export default function ProductsError({
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <section>
      <h2>Something went wrong.</h2>

      <button onClick={() => reset()}>
        Try Again
      </button>
    </section>
  );
}
```

The error component must be a Client Component.

### 🖆 not-found.tsx

Defines the not-found interface for a route segment.

```tsx
// app/not-found.tsx

export default function NotFound() {
  return (
    <main>
      <h1>404 - Page Not Found</h1>
      <p>The requested page could not be found.</p>
    </main>
  );
}
```

You can also trigger the not-found interface programmatically using `notFound()` from `next/navigation`.

### 🖆 template.tsx

A template is similar to a layout, but it creates a new component instance when its segment is navigated.

Unlike layouts, templates do not preserve their state in the same way across navigation.

```tsx
// app/dashboard/template.tsx

import type { ReactNode } from "react";

export default function DashboardTemplate({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <section>
      <h2>Dashboard</h2>
      {children}
    </section>
  );
}
```

Templates are useful when you need navigation to reset local state or re-run certain mounting behaviors.

# 🗁 Route Groups

Route groups allow you to organize routes without adding their directory names to the URL.

A directory wrapped in parentheses is treated as a route group.

Example:

```text
app/
├── (marketing)/
│   ├── page.tsx
│   ├── about/
│   │   └── page.tsx
│   └── pricing/
│       └── page.tsx
│
├── (dashboard)/
│   ├── dashboard/
│   │   └── page.tsx
│   └── settings/
│       └── page.tsx
│
└── layout.tsx
```

The resulting URLs are:

| File | URL |
| --- | --- |
| `(marketing)/page.tsx` | `/` |
| `(marketing)/about/page.tsx` | `/about` |
| `(marketing)/pricing/page.tsx` | `/pricing` |
| `(dashboard)/dashboard/page.tsx` | `/dashboard` |
| `(dashboard)/settings/page.tsx` | `/settings` |

Route groups help organize applications by business domain, layout, or responsibility.

# 🗁 API Routes in the App Router

The App Router supports API endpoints through `route.ts` files.

A route handler can respond to HTTP requests without creating a React page.

Example:

```text
app/
└── api/
    └── users/
        └── route.ts
```

```ts
// app/api/users/route.ts

import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json([
    { id: 1, name: "Alice" },
    { id: 2, name: "Bob" },
  ]);
}
```

Request:

```http
GET /api/users
```

Response:

```json
[
  { "id": 1, "name": "Alice" },
  { "id": 2, "name": "Bob" }
]
```

Route handlers support HTTP methods such as:

* `GET`
* `POST`
* `PUT`
* `PATCH`
* `DELETE`
* `HEAD`
* `OPTIONS`

A route handler and a `page.tsx` cannot occupy the same route segment at the same route level.

# 🗁 Public Assets

The `public/` directory stores static files that can be accessed directly through their URL paths.

Example:

```text
public/
├── images/
│   └── logo.png
├── icons/
│   └── favicon.ico
└── documents/
    └── guide.pdf
```

Access the image using:

```tsx
<img src="/images/logo.png" alt="Company logo" />
```

For optimized images, use Next.js's `Image` component where appropriate.

```tsx
import Image from "next/image";

export default function Logo() {
  return (
    <Image
      src="/images/logo.png"
      alt="Company logo"
      width={200}
      height={80}
    />
  );
}
```

# 🗁 App Router Best Practices

### 🖆 Organize Routes by Responsibility

Group related pages together.

```text
app/
├── (auth)/
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
│
├── dashboard/
│   ├── layout.tsx
│   ├── page.tsx
│   └── settings/
│       └── page.tsx
│
└── layout.tsx
```

### 🖆 Use Layouts for Shared UI

Avoid repeating navigation, sidebars, and other shared structures in every page.

Use nested layouts to keep related sections consistent.

### 🖆 Keep Components Reusable

Move reusable UI outside route-specific files when appropriate.

```text
components/
├── ui/
│   ├── button.tsx
│   └── input.tsx
└── layout/
    ├── header.tsx
    └── footer.tsx
```

### 🖆 Avoid Unnecessary Client Components

Use Server Components by default.

Introduce Client Components when browser interaction or client-side React features are required.

### 🖆 Keep Route Handlers Focused

Use route handlers for HTTP endpoints and keep business logic in reusable server-side modules when practical.

### 🖆 Use Meaningful Directory Names

Prefer names that clearly communicate the route's purpose.

A predictable structure makes navigation and maintenance easier.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Multi-Page Application

Create these routes:

```text
app/
├── page.tsx
├── about/
│   └── page.tsx
├── contact/
│   └── page.tsx
└── services/
    ├── page.tsx
    ├── web-development/
    │   └── page.tsx
    └── ui-design/
        └── page.tsx
```

Verify that each URL works correctly.

### 🖆 Exercise: Build a Dashboard Layout

Create a dashboard with:

* Sidebar navigation.
* Dashboard overview.
* Profile page.
* Settings page.
* Shared dashboard layout.

Ensure the sidebar remains visible when navigating between dashboard routes.

### 🖆 Exercise: Use Special Files

Create and test:

* `loading.tsx`
* `error.tsx`
* `not-found.tsx`
* `template.tsx`

Observe how each file changes the route's behavior.

### 🖆 Exercise: Create an API Endpoint

Create:

```text
app/api/products/route.ts
```

Implement a `GET` handler that returns a list of products.

Test it using the browser or an HTTP client.

### 🖆 Exercise: Organize Routes With Groups

Create separate `(marketing)` and `(dashboard)` route groups.

Give each group its own layout while keeping the route-group names out of the URLs.

# 🗁 Key Takeaways

* The App Router uses the `app/` directory.
* Directories define URL segments.
* `page.tsx` creates the UI for a route.
* `layout.tsx` provides persistent shared UI.
* Nested directories create nested routes.
* Route groups organize routes without changing their URLs.
* Special files define loading, error, not-found, and template behavior.
* `route.ts` defines HTTP API endpoints.
* `public/` stores static assets.
* Server Components are the default in the App Router.

Understanding these conventions provides the foundation for building scalable Next.js applications with organized routing and shared layouts.
