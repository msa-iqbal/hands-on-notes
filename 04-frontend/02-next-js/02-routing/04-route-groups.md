# Next.js Route Groups

Route Groups are a feature of the Next.js App Router that allow developers to organize routes into logical groups without affecting their URL paths.

They are particularly useful when building large applications with multiple sections, layouts, and development teams.

For example, an application may contain:

* Marketing pages.
* Authentication pages.
* Dashboard pages.
* Administration pages.
* Documentation pages.

Instead of placing every route directly inside `app/`, you can organize them into route groups.

# 🗁 Understanding Route Groups

A route group is a directory whose name is wrapped in parentheses.

Example:

```text
app/
├── (marketing)/
├── (dashboard)/
└── (authentication)/
```

The parentheses indicate that these directories are organizational groups rather than URL segments.

### 🖆 Basic Example

Consider this structure:

```text
app/
├── (marketing)/
│   ├── page.tsx
│   ├── about/
│   │   └── page.tsx
│   └── pricing/
│       └── page.tsx
│
└── (dashboard)/
    └── dashboard/
        └── page.tsx
```

The resulting URLs are:

| File | URL |
| --- | --- |
| `(marketing)/page.tsx` | `/` |
| `(marketing)/about/page.tsx` | `/about` |
| `(marketing)/pricing/page.tsx` | `/pricing` |
| `(dashboard)/dashboard/page.tsx` | `/dashboard` |

Notice that the group names do not appear in the URLs.

For example:

```text
app/(marketing)/about/page.tsx
```

Creates:

```text
/about
```

Not:

```text
/marketing/about
```

# 🗁 Why Use Route Groups?

Route groups solve several application organization problems.

### 🖆 Organize Routes by Application Domain

Large applications often contain multiple functional areas.

For example:

```text
app/
├── (marketing)/
├── (authentication)/
├── (dashboard)/
└── (admin)/
```

Each group represents a different application domain.

This makes the project structure easier to understand and maintain.

### 🖆 Apply Different Layouts

Different application sections often require different layouts.

For example:

* Marketing pages need a public navigation bar and footer.
* Authentication pages need a minimal authentication interface.
* Dashboard pages need a sidebar and dashboard navigation.
* Administration pages need administrative navigation and controls.

Route groups allow you to organize these sections independently.

### 🖆 Separate Application Responsibilities

Route groups can help teams work on different application areas without mixing unrelated routes.

For example:

```text
app/
├── (marketing)/
│   ├── about/
│   └── pricing/
│
├── (dashboard)/
│   ├── dashboard/
│   └── settings/
│
└── (authentication)/
    ├── login/
    └── register/
```

This improves code organization and makes large applications easier to navigate.

# 🗁 Creating Multiple Layouts With Route Groups

One of the most important uses of route groups is applying different layouts to different application sections.

### 🖆 Create the Project Structure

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
├── (authentication)/
│   ├── layout.tsx
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
│
└── (dashboard)/
    ├── layout.tsx
    ├── dashboard/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

Each group can define its own layout.

### 🖆 Create the Marketing Layout

```tsx
// app/(marketing)/layout.tsx

import type { ReactNode } from "react";
import Link from "next/link";

export default function MarketingLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <div>
      <header>
        <nav>
          <Link href="/">Home</Link>
          <Link href="/about">About</Link>
          <Link href="/pricing">Pricing</Link>
        </nav>
      </header>

      <main>{children}</main>

      <footer>
        <p>Marketing Website</p>
      </footer>
    </div>
  );
}
```

### 🖆 Create the Authentication Layout

```tsx
// app/(authentication)/layout.tsx

import type { ReactNode } from "react";

export default function AuthenticationLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <main className="auth-container">
      <div className="auth-card">
        {children}
      </div>
    </main>
  );
}
```

### 🖆 Create the Dashboard Layout

```tsx
// app/(dashboard)/layout.tsx

import type { ReactNode } from "react";
import Link from "next/link";

export default function DashboardLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <div className="dashboard-layout">
      <aside>
        <h2>Dashboard</h2>

        <nav>
          <Link href="/dashboard">Overview</Link>
          <Link href="/settings">Settings</Link>
        </nav>
      </aside>

      <main>{children}</main>
    </div>
  );
}
```

Each layout provides a different visual structure.

# 🗁 Understanding Layout Composition

Route groups can have their own layouts while still inheriting the root layout.

With the previous project structure, the composition is:

```text
RootLayout
│
├── MarketingLayout
│   ├── HomePage
│   ├── AboutPage
│   └── PricingPage
│
├── AuthenticationLayout
│   ├── LoginPage
│   └── RegisterPage
│
└── DashboardLayout
    ├── DashboardPage
    └── SettingsPage
```

The root layout surrounds the route-group layouts.

For example, visiting `/dashboard` produces this hierarchy:

```text
RootLayout
└── DashboardLayout
    └── DashboardPage
```

This means you can maintain global application structure while allowing individual sections to have their own layouts.

# 🗁 Route Groups Without Additional Layouts

Route groups are not limited to layout organization.

You can use them simply to organize related pages.

### 🖆 Example

```text
app/
├── (public)/
│   ├── about/
│   │   └── page.tsx
│   └── contact/
│       └── page.tsx
│
└── (account)/
    ├── profile/
    │   └── page.tsx
    └── preferences/
        └── page.tsx
```

Resulting URLs:

```text
/about
/contact
/profile
/preferences
```

No additional layout files are required.

The groups only improve directory organization.

# 🗁 Route Groups and Nested Routes

Route groups can be combined with normal nested directories.

### 🖆 Example

```text
app/
└── (dashboard)/
    └── dashboard/
        ├── page.tsx
        ├── analytics/
        │   └── page.tsx
        ├── users/
        │   ├── page.tsx
        │   └── [id]/
        │       └── page.tsx
        └── settings/
            └── page.tsx
```

Resulting URLs:

| File | URL |
| --- | --- |
| `dashboard/page.tsx` | `/dashboard` |
| `dashboard/analytics/page.tsx` | `/dashboard/analytics` |
| `dashboard/users/page.tsx` | `/dashboard/users` |
| `dashboard/users/[id]/page.tsx` | `/dashboard/users/123` |
| `dashboard/settings/page.tsx` | `/dashboard/settings` |

The route group does not change the resulting URL structure.

# 🗁 Route Groups and Authentication

Route groups can help organize authenticated and public sections of an application.

However, a route group does not automatically protect routes.

Authentication and authorization must be implemented separately.

### 🖆 Example Structure

```text
app/
├── (public)/
│   ├── page.tsx
│   └── login/
│       └── page.tsx
│
└── (protected)/
    ├── layout.tsx
    ├── dashboard/
    │   └── page.tsx
    └── profile/
        └── page.tsx
```

You can create a protected layout that checks the user's authentication state.

```tsx
// app/(protected)/layout.tsx

import type { ReactNode } from "react";
import { redirect } from "next/navigation";
import { getCurrentUser } from "@/lib/auth";

export default async function ProtectedLayout({
  children,
}: {
  children: ReactNode;
}) {
  const user = await getCurrentUser();

  if (!user) {
    redirect("/login");
  }

  return <>{children}</>;
}
```

The `getCurrentUser()` function represents your application's server-side authentication logic.

A production application should also enforce authorization inside sensitive data-access operations and server actions. Hiding a route behind a layout is not a substitute for protecting the underlying resources.

# 🗁 Multiple Root Layouts

Next.js also supports multiple root layouts.

This is useful when completely separate application sections need independent document structures.

For example, a marketing website and an administration application may require entirely different HTML shells.

### 🖆 Create Multiple Root Layouts

Remove the top-level `app/layout.tsx` and define separate root layouts inside route groups.

```text
app/
├── (marketing)/
│   ├── layout.tsx
│   ├── page.tsx
│   └── about/
│       └── page.tsx
│
└── (dashboard)/
    ├── layout.tsx
    ├── dashboard/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```

Marketing root layout:

```tsx
// app/(marketing)/layout.tsx

import type { ReactNode } from "react";

export default function MarketingRootLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <header>Marketing Website</header>
        {children}
      </body>
    </html>
  );
}
```

Dashboard root layout:

```tsx
// app/(dashboard)/layout.tsx

import type { ReactNode } from "react";

export default function DashboardRootLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <aside>Dashboard Navigation</aside>
        {children}
      </body>
    </html>
  );
}
```

Each root layout defines its own HTML and body elements.

### 🖆 Important Multiple Root Layout Behavior

Navigating between routes belonging to different root layouts causes a full page navigation.

For example:

```text
/          → Marketing root layout
/dashboard → Dashboard root layout
```

This differs from normal client-side navigation between routes that share the same root layout.

Use multiple root layouts only when separate document structures are genuinely required.

# 🗁 Route Group Naming Conventions

Choose names that communicate the purpose of each group.

Examples:

```text
(marketing)
(authentication)
(dashboard)
(admin)
(public)
(protected)
(customer)
(vendor)
```

Avoid unnecessarily complicated or deeply nested group structures.

A good naming convention makes the project easier to understand.

# 🗁 Route Group Best Practices

### 🖆 Group by Application Domain

Organize routes according to their functional responsibilities.

For example:

```text
app/
├── (marketing)/
├── (authentication)/
├── (dashboard)/
└── (admin)/
```

### 🖆 Use Layouts for Shared UI

Use group-level layouts when multiple routes share the same visual structure.

Avoid repeating the same navigation and page wrappers across multiple routes.

### 🖆 Keep URL Structure Independent

Remember that route group names are not included in URLs.

Design your URL structure around the actual resources and user experience, not the internal folder organization.

### 🖆 Avoid Route Conflicts

Two different route groups cannot define conflicting pages that resolve to the same URL.

For example:

```text
app/
├── (marketing)/
│   └── about/
│       └── page.tsx
│
└── (dashboard)/
    └── about/
        └── page.tsx
```

Both files attempt to create:

```text
/about
```

This creates a route conflict.

Choose distinct URL paths or reorganize the routes.

### 🖆 Do Not Confuse Organization With Security

A group named `(protected)` does not automatically provide authentication or authorization.

Implement server-side access control independently.

### 🖆 Avoid Excessive Grouping

Route groups should improve clarity, not create unnecessary directory complexity.

Use them when they provide meaningful organizational or layout benefits.

# 🗁 Common Mistakes

### 🖆 Expecting the Group Name in the URL

**Incorrect expectation:**

```text
app/(marketing)/about/page.tsx
```

Expected URL:

```text
/marketing/about
```

Actual URL:

```text
/about
```

The group name is omitted.

### 🖆 Defining Duplicate Routes

**Problem:** Multiple route groups create the same URL.

**Solution:** Ensure each page resolves to a unique route.

### 🖆 Forgetting the Root Layout

**Problem:** A project uses multiple root layouts but one of them does not define the HTML document structure.

**Solution:** Every independent root layout must include the required `html` and `body` elements.

### 🖆 Assuming Route Groups Provide Authentication

**Problem:** Developers assume that putting pages inside `(protected)` automatically secures them.

**Solution:** Implement authentication and authorization checks in trusted server-side code.

### 🖆 Using Multiple Root Layouts Without Considering Navigation

**Problem:** Navigation between separate root layouts unexpectedly performs a full page load.

**Solution:** Understand the navigation behavior before separating the application into independent root layouts.

# 🗁 Practical Exercises

### 🖆 Exercise: Organize a Marketing Website

Create:

```text
app/
└── (marketing)/
    ├── layout.tsx
    ├── page.tsx
    ├── about/
    │   └── page.tsx
    ├── pricing/
    │   └── page.tsx
    └── contact/
        └── page.tsx
```

Requirements:

* Create a shared marketing layout.
* Add navigation.
* Add a footer.
* Verify all URLs.
* Confirm that `(marketing)` does not appear in the URLs.

### 🖆 Exercise: Build a Multi-Section Application

Create three route groups:

* `(marketing)`
* `(authentication)`
* `(dashboard)`

Give each group a separate layout.

Verify that each route displays the correct interface.

### 🖆 Exercise: Implement a Protected Section

Create a `(protected)` route group.

Implement a server-side authentication check in its layout.

Verify that unauthenticated users are redirected to the login page.

Also protect sensitive server-side data operations independently.

### 🖆 Exercise: Implement Multiple Root Layouts

Create separate marketing and dashboard root layouts.

Test navigation between their routes and observe the full page navigation behavior.

### 🖆 Exercise: Identify Route Conflicts

Create two route groups that define the same URL.

Observe the build or development error, then resolve the conflict by changing the route structure.

# 🗁 Key Takeaways

* Route groups use parentheses in directory names.
* Group names do not appear in URL paths.
* Route groups improve application organization.
* They allow different sections to have different layouts.
* They can be combined with nested and dynamic routes.
* Route groups do not automatically provide authentication or authorization.
* Conflicting routes across groups must be avoided.
* Multiple root layouts allow independent HTML document structures.
* Navigation between different root layouts causes a full page navigation.

Route groups provide a flexible way to organize large Next.js applications while keeping internal project structure separate from the public URL structure.
