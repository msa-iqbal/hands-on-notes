# Next.js Parallel Routes

Parallel Routes are an advanced feature of the Next.js App Router that allow multiple pages or route segments to be rendered simultaneously within the same layout.

They are particularly useful for dashboards, analytics interfaces, admin panels, and applications where different sections of a page need to maintain their own navigation state.

# 🗁 What Are Parallel Routes?

Normally, a Next.js layout renders one active page through its `children` prop.

Parallel Routes extend this behavior by allowing a layout to receive multiple named slots and render them independently.

For example, a dashboard might display:

* Analytics information.
* Team activity.
* Notifications.

Each section can have its own route structure and navigation state while sharing the same parent layout.

Without Parallel Routes, you might need to build all these sections into one large page component or manage their navigation manually.

With Parallel Routes, Next.js provides a routing convention for organizing them separately.

# 🗁 Understanding Named Slots

Parallel Routes use folders prefixed with `@` to define named slots.

For example:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── @analytics/
    │   └── page.tsx
    ├── @team/
    │   └── page.tsx
    └── @notifications/
        └── page.tsx
```

Here:

* `@analytics` defines an analytics slot.
* `@team` defines a team slot.
* `@notifications` defines a notifications slot.

These folders are not URL segments.

For example, `@analytics` does not create a URL such as `/dashboard/@analytics`.

Instead, the slots are passed as props to the shared parent layout.

# 🗁 How Parallel Routes Work

Consider this layout:

```tsx
import type { ReactNode } from "react";

interface DashboardLayoutProps {
  children: ReactNode;
  analytics: ReactNode;
  team: ReactNode;
  notifications: ReactNode;
}

export default function DashboardLayout({
  children,
  analytics,
  team,
  notifications,
}: DashboardLayoutProps) {
  return (
    <main>
      <h1>Dashboard</h1>

      <section>
        {children}
      </section>

      <div className="dashboard-grid">
        <section>
          {analytics}
        </section>

        <section>
          {team}
        </section>

        <section>
          {notifications}
        </section>
      </div>
    </main>
  );
}
```

The important relationship is:

| Folder | Layout prop |
| --- | --- |
| `@analytics` | `analytics` |
| `@team` | `team` |
| `@notifications` | `notifications` |
| Implicit child route | `children` |

Next.js automatically passes named slots to the corresponding layout props.

The `children` prop is also an implicit slot. It represents the ordinary route content inside the layout.

# 🗁 Complete Dashboard Example

Let's build a practical dashboard using Parallel Routes.

**Project structure:**

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    │
    ├── @analytics/
    │   └── page.tsx
    │
    ├── @team/
    │   └── page.tsx
    │
    └── @notifications/
        └── page.tsx
```

**Dashboard layout:**

```tsx
// app/dashboard/layout.tsx

import type { ReactNode } from "react";

interface DashboardLayoutProps {
  children: ReactNode;
  analytics: ReactNode;
  team: ReactNode;
  notifications: ReactNode;
}

export default function DashboardLayout({
  children,
  analytics,
  team,
  notifications,
}: DashboardLayoutProps) {
  return (
    <main className="p-6">
      <h1>Dashboard</h1>

      <div className="mb-6">
        {children}
      </div>

      <div className="grid grid-cols-2 gap-6">
        <section>
          <h2>Analytics</h2>
          {analytics}
        </section>

        <section>
          <h2>Team</h2>
          {team}
        </section>

        <section>
          <h2>Notifications</h2>
          {notifications}
        </section>
      </div>
    </main>
  );
}
```

**Main dashboard page:**

```tsx
// app/dashboard/page.tsx

export default function DashboardPage() {
  return (
    <div>
      <h2>Welcome to your dashboard</h2>
      <p>Here is your application overview.</p>
    </div>
  );
}
```

**Analytics slot:**

```tsx
// app/dashboard/@analytics/page.tsx

export default function AnalyticsPage() {
  return (
    <div>
      <h3>Analytics Overview</h3>
      <p>Total visitors: 12,500</p>
      <p>Conversion rate: 4.8%</p>
    </div>
  );
}
```

**Team slot:**

```tsx
// app/dashboard/@team/page.tsx

export default function TeamPage() {
  return (
    <div>
      <h3>Team Members</h3>
      <p>Active members: 15</p>
      <p>Pending invitations: 3</p>
    </div>
  );
}
```

**Notifications slot:**

```tsx
// app/dashboard/@notifications/page.tsx

export default function NotificationsPage() {
  return (
    <div>
      <h3>Recent Notifications</h3>
      <p>You have 5 unread notifications.</p>
    </div>
  );
}
```

When you visit `/dashboard`, Next.js renders the dashboard page and the three named slot pages within the shared layout.

# 🗁 Parallel Routes and URL Structure

Named slots do not appear in URLs.

For example:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── @analytics/
    │   └── page.tsx
    └── @team/
        └── page.tsx
```

The URL is:

```text
/dashboard
```

It is not:

```text
/dashboard/@analytics
/dashboard/@team
```

A named slot is a layout-level routing mechanism, not an additional URL segment.

Slots can also contain nested routes and dynamic segments.

For example:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── @analytics/
    │   ├── page.tsx
    │   └── reports/
    │       └── page.tsx
    └── @team/
        └── page.tsx
```

The analytics slot can have its own nested route at `/dashboard/reports`, while the team slot continues to participate in the shared layout.

The actual URL does not contain the slot name.

# 🗁 Soft Navigation vs Hard Navigation

Understanding navigation behavior is essential when working with Parallel Routes.

Next.js handles Parallel Routes differently depending on how navigation occurs.

**Soft navigation**

Soft navigation happens when users navigate through Next.js client-side navigation, such as using the `Link` component.

During soft navigation:

* Next.js preserves the active state of slots.
* A slot that does not match the destination URL can retain its previously active content.
* Slots that match the navigation destination can update.
* Navigation feels more seamless because the application does not need to reconstruct every slot from scratch.

**Hard navigation**

Hard navigation happens when users:

* Refresh the browser.
* Open a URL directly.
* Navigate to a page from an external link.
* Open a route in a new browser tab.

During hard navigation, Next.js reconstructs the active route state from the URL.

If a slot cannot be matched to the requested URL, Next.js uses its `default.tsx` fallback when available.

If no matching route or fallback exists, the unmatched slot can result in a 404 response.

This distinction matters because a dashboard might work perfectly during client-side navigation but fail when refreshed directly.

# 🗁 Understanding default.tsx

The `default.tsx` file provides a fallback UI for a Parallel Route slot when Next.js cannot recover its active state during a hard navigation.

Consider:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    │
    ├── @analytics/
    │   ├── page.tsx
    │   └── default.tsx
    │
    └── @team/
        ├── page.tsx
        └── default.tsx
```

**Analytics fallback:**

```tsx
// app/dashboard/@analytics/default.tsx

export default function AnalyticsDefault() {
  return (
    <div>
      <p>Analytics content is unavailable.</p>
    </div>
  );
}
```

**Team fallback:**

```tsx
// app/dashboard/@team/default.tsx

export default function TeamDefault() {
  return (
    <div>
      <p>Team information is unavailable.</p>
    </div>
  );
}
```

You can also provide a fallback for the implicit `children` slot:

```tsx
// app/dashboard/default.tsx

export default function DashboardDefault() {
  return (
    <div>
      <p>Dashboard content is unavailable.</p>
    </div>
  );
}
```

**Important:** `default.tsx` is not the same as `page.tsx`.

* `page.tsx` defines the actual route content.
* `default.tsx` provides fallback content when the active slot cannot be recovered.

# 🗁 Conditional Rendering of Slots

Parallel Routes can be conditionally rendered inside their shared layout.

This is useful when different users should see different dashboard sections.

For example:

```tsx
import type { ReactNode } from "react";

interface DashboardLayoutProps {
  children: ReactNode;
  analytics: ReactNode;
  team: ReactNode;
}

interface User {
  role: "admin" | "user";
}

async function getCurrentUser(): Promise<User> {
  // Replace with your actual authentication logic.
  return {
    role: "admin",
  };
}

export default async function DashboardLayout({
  children,
  analytics,
  team,
}: DashboardLayoutProps) {
  const user = await getCurrentUser();

  return (
    <main>
      {children}

      {user.role === "admin" && (
        <section>
          {analytics}
          {team}
        </section>
      )}
    </main>
  );
}
```

In this example, only administrators receive the analytics and team sections.

For real applications, enforce authorization at the data-access and server-side operation boundaries as well. Hiding a slot is a UI decision, not an authorization mechanism.

# 🗁 Accessing Active Route Segments

Next.js provides navigation hooks that help determine the currently active route segment.

Two useful hooks are:

* `useSelectedLayoutSegment()`
* `useSelectedLayoutSegments()`

They are available from `next/navigation` and must be used in Client Components.

**useSelectedLayoutSegment**

Returns the active route segment one level below the layout where the hook is used.

```tsx
"use client";

import { useSelectedLayoutSegment } from "next/navigation";

export default function DashboardNavigation() {
  const segment = useSelectedLayoutSegment();

  return (
    <nav>
      <p>Active segment: {segment ?? "dashboard"}</p>
    </nav>
  );
}
```

**useSelectedLayoutSegments**

Returns an array of active route segments below the layout.

```tsx
"use client";

import { useSelectedLayoutSegments } from "next/navigation";

export default function DashboardNavigation() {
  const segments = useSelectedLayoutSegments();

  return (
    <nav>
      <p>Active route:</p>

      {segments.map((segment, index) => (
        <span key={`${segment}-${index}`}>
          {segment}
        </span>
      ))}
    </nav>
  );
}
```

**Reading segments from a specific slot**

When using Parallel Routes, these hooks support an optional `parallelRoutesKey` argument.

```tsx
"use client";

import { useSelectedLayoutSegment } from "next/navigation";

export default function AnalyticsNavigation() {
  const segment = useSelectedLayoutSegment("analytics");

  return (
    <p>
      Analytics segment: {segment ?? "overview"}
    </p>
  );
}
```

Here, `"analytics"` corresponds to the `@analytics` slot.

This allows a component to inspect route state associated with a particular named slot.

# 🗁 Parallel Routes with Nested Layouts

Parallel Routes can be combined with nested layouts to organize complex interfaces.

Example:

```text
app/
└── dashboard/
    ├── layout.tsx
    │
    ├── @analytics/
    │   ├── page.tsx
    │   └── reports/
    │       ├── layout.tsx
    │       └── page.tsx
    │
    └── @team/
        ├── page.tsx
        └── members/
            └── page.tsx
```

Each slot can have its own nested layouts and route hierarchy.

This makes it possible to maintain independent sections of a dashboard without placing all routing logic inside one large component.

# 🗁 Parallel Routes vs Route Groups vs Intercepting Routes

These three Next.js features solve different routing problems.

| Feature | Main purpose | Convention |
| --- | --- | --- |
| Parallel Routes | Render multiple route slots in one layout | `@folder` |
| Route Groups | Organize routes without changing URLs | `(folder)` |
| Intercepting Routes | Display another route within the current layout context | `(.)`, `(..)`, etc. |

**Parallel Routes**

Useful when multiple sections must appear simultaneously.

Example: analytics and team panels in a dashboard.

**Route Groups**

Useful when organizing routes or applying different layouts without adding URL segments.

Example: separating authentication pages from application pages.

**Intercepting Routes**

Useful when displaying a route in a different context, such as opening an image or product detail as a modal while preserving the underlying page.

Parallel Routes can also be combined with Intercepting Routes to build sophisticated modal experiences.

# 🗁 Common Use Cases

**Dashboard interfaces**

Display analytics, notifications, user activity, and team information simultaneously.

**Admin panels**

Separate users, reports, settings, and system monitoring into independently organized sections.

**Split-view applications**

Display a list and selected content side by side.

**Multi-panel interfaces**

Maintain different sections of an application within one shared layout.

**Modal experiences**

Combine Parallel Routes with Intercepting Routes when an application needs independently managed modal slots and URL-driven navigation.

# 🗁 Common Mistakes

**Assuming slot names become URL segments**

A folder such as `@analytics` does not create `/dashboard/@analytics`.

**Forgetting default.tsx**

An application may work during client-side navigation but return a 404 after a refresh because an unmatched slot has no fallback.

**Using incorrect layout prop names**

A folder named `@analytics` maps to the `analytics` prop, not `@analytics`.

**Placing slots in the wrong directory**

A named slot must be located alongside the layout that receives it.

**Confusing Parallel Routes with ordinary nested routes**

A named slot is passed to a layout as a separate prop. It is not simply another child page.

**Treating hidden UI as authorization**

Conditional rendering does not protect sensitive data or server operations.

**Ignoring hard navigation**

Always test direct URL access and browser refreshes, not just client-side navigation.

# 🗁 Testing Parallel Routes

Use this checklist when implementing Parallel Routes:

* [ ] Confirm that every named slot has a corresponding layout prop.
* [ ] Verify that `children` renders the ordinary page content.
* [ ] Confirm that slot names do not appear in URLs.
* [ ] Test navigation between nested slot routes.
* [ ] Test client-side navigation using `Link`.
* [ ] Refresh the browser on nested routes.
* [ ] Open nested routes directly in a new tab.
* [ ] Add and test `default.tsx` fallbacks.
* [ ] Test browser back and forward navigation.
* [ ] Verify that conditional rendering does not expose protected information.

# 🗁 Practical Exercises

**Exercise: Build a dashboard**

Create a dashboard with three named slots:

* `@analytics`
* `@users`
* `@notifications`

Render all three sections inside a shared dashboard layout.

**Exercise: Add nested routes**

Add a reports page inside the analytics slot and a members page inside the users slot.

**Exercise: Implement fallback pages**

Create a `default.tsx` file for each named slot and test hard navigation.

**Exercise: Add role-based rendering**

Display analytics only for administrators while keeping authorization checks in the appropriate server-side operations.

**Exercise: Inspect active segments**

Use `useSelectedLayoutSegment("analytics")` to display the active analytics route.

# 🗁 Key Takeaways

* Parallel Routes allow multiple route sections to render simultaneously within one layout.
* Named slots use the `@folder` naming convention.
* Slot names become layout props without the `@` prefix.
* `children` is the implicit default slot.
* Named slots do not create URL segments.
* Soft navigation can preserve unmatched active slot state.
* Hard navigation reconstructs route state from the URL.
* `default.tsx` provides fallback content for unmatched slots.
* Parallel Routes can be combined with nested layouts, Route Groups, and Intercepting Routes.
* They are especially useful for dashboards and complex multi-panel interfaces.
