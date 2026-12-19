# Next.js Streaming

Streaming is a rendering technique that allows Next.js to send a page's content to the browser progressively instead of waiting for the entire page to finish rendering.

It improves the perceived loading experience by allowing users to see available content while slower components continue processing.

Streaming is particularly useful for:

* Data-heavy dashboards.
* E-commerce websites.
* Search result pages.
* Analytics applications.
* Content management systems.
* Pages containing multiple independent API requests.
* Applications with slow database queries.

# 🗁 What Is Streaming?

Traditional rendering can require the server to wait for multiple operations before delivering the complete page.

Streaming changes this behavior by allowing the server to send parts of the response as they become available.

Consider a dashboard containing:

* Navigation.
* User information.
* Recent orders.
* Analytics.
* Notifications.

Some sections may load quickly, while others require expensive database queries.

Without Streaming, users might have to wait for the entire page.

With Streaming, available content can appear while slower sections continue loading.

# 🗁 Traditional Rendering vs Streaming

**Traditional rendering:**

```text
User Request
     |
     v
Render Entire Page
     |
     v
Wait for All Data
     |
     v
Generate Complete HTML
     |
     v
Send Response
     |
     v
Display Page
```

**Streaming:**

```text
User Request
     |
     v
Begin Rendering
     |
     +------------------+
     |                  |
     v                  v
Fast Components    Slow Components
     |                  |
     v                  v
Send Available      Continue Processing
Content                 |
     |                  |
     v                  v
Display Content     Send Remaining Content
     |                  |
     +--------+---------+
              |
              v
       Complete Page
```

Streaming does not necessarily make backend operations faster. It allows users to receive useful content without waiting for every operation to finish.

# 🗁 How Streaming Works in Next.js

Next.js uses React Streaming capabilities to progressively deliver rendered content.

The App Router supports Streaming through:

* `loading.tsx`.
* React Suspense.
* Asynchronous Server Components.
* Nested layouts and route segments.

The server can send completed parts of the UI while suspended parts wait for their data.

The browser progressively displays the available content.

# 🗁 Streaming with loading.tsx

Next.js provides a special file named `loading.tsx` for route-level loading interfaces.

Example project structure:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── loading.tsx
    └── page.tsx
```

Create a loading component:

```tsx
// app/dashboard/loading.tsx

export default function Loading() {
  return (
    <main>
      <h1>Dashboard</h1>
      <p>Loading dashboard...</p>
    </main>
  );
}
```

Create the dashboard page:

```tsx
// app/dashboard/page.tsx

async function getDashboardData() {
  const response = await fetch(
    "https://api.example.com/dashboard",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load dashboard");
  }

  return response.json();
}

export default async function DashboardPage() {
  const data = await getDashboardData();

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome, {data.name}</p>
    </main>
  );
}
```

When the route is loading, Next.js can display the UI from `loading.tsx` while the page's asynchronous work continues.

**Important:** `loading.tsx` automatically creates a Suspense boundary around the relevant route segment's page and descendants. It does not replace every loading state inside the application.

# 🗁 Understanding the loading.tsx Boundary

A simplified route structure:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── loading.tsx
    ├── error.tsx
    └── page.tsx
```

The route-level loading UI applies to the page and relevant nested content beneath the layout.

Conceptually:

```text
Dashboard Layout
       |
       v
   Suspense Boundary
       |
       +----------------+
       |                |
       v                v
 Loading UI       Dashboard Page
                       |
                       v
                 Async Operations
                       |
                       v
                 Rendered Content
```

The layout can remain visible while the page content is loading.

# 🗁 Streaming with React Suspense

React Suspense allows you to define loading boundaries around specific components.

This provides more control than using only `loading.tsx`.

Example:

```tsx
// app/dashboard/page.tsx

import { Suspense } from "react";

async function UserInformation() {
  const response = await fetch(
    "https://api.example.com/user",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load user");
  }

  const user = await response.json();

  return (
    <section>
      <h2>User Information</h2>
      <p>{user.name}</p>
    </section>
  );
}

function UserInformationSkeleton() {
  return (
    <section>
      <p>Loading user information...</p>
    </section>
  );
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<UserInformationSkeleton />}>
        <UserInformation />
      </Suspense>
    </main>
  );
}
```

Here:

* The dashboard heading can render immediately.
* The user information component performs asynchronous work.
* Suspense displays the fallback while that component is suspended.
* React reveals the completed component when it becomes available.

This allows different parts of the page to load independently.

# 🗁 Streaming Multiple Components

A dashboard may contain multiple asynchronous sections.

Each section can have its own Suspense boundary.

Example:

```tsx
// app/dashboard/page.tsx

import { Suspense } from "react";

async function RecentOrders() {
  const response = await fetch(
    "https://api.example.com/orders",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load orders");
  }

  const orders = await response.json();

  return (
    <section>
      <h2>Recent Orders</h2>

      {orders.map((order: { id: number }) => (
        <p key={order.id}>
          Order #{order.id}
        </p>
      ))}
    </section>
  );
}

async function Analytics() {
  const response = await fetch(
    "https://api.example.com/analytics",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load analytics");
  }

  const analytics = await response.json();

  return (
    <section>
      <h2>Analytics</h2>
      <p>Total Sales: {analytics.totalSales}</p>
    </section>
  );
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<p>Loading orders...</p>}>
        <RecentOrders />
      </Suspense>

      <Suspense fallback={<p>Loading analytics...</p>}>
        <Analytics />
      </Suspense>
    </main>
  );
}
```

The two sections can resolve independently.

For example:

```text
Dashboard
    |
    +----------------------+
    |                      |
    v                      v
Recent Orders           Analytics
    |                      |
    v                      v
Loading...              Loading...
    |                      |
    v                      |
Orders Loaded              |
    |                      |
    |                      v
    |                 Analytics Loaded
    |                      |
    +----------+-----------+
               |
               v
         Complete Dashboard
```

The order in which sections become visible depends on when their asynchronous work completes.

# 🗁 Streaming with Nested Suspense

Suspense boundaries can be nested to provide more detailed loading experiences.

Example:

```tsx
// app/dashboard/page.tsx

import { Suspense } from "react";

async function UserProfile() {
  const response = await fetch(
    "https://api.example.com/profile",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load profile");
  }

  const profile = await response.json();

  return (
    <section>
      <h2>{profile.name}</h2>

      <Suspense fallback={<p>Loading activity...</p>}>
        <UserActivity />
      </Suspense>
    </section>
  );
}

async function UserActivity() {
  const response = await fetch(
    "https://api.example.com/activity",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load activity");
  }

  const activities = await response.json();

  return (
    <ul>
      {activities.map((activity: {
        id: number;
        title: string;
      }) => (
        <li key={activity.id}>
          {activity.title}
        </li>
      ))}
    </ul>
  );
}

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<p>Loading profile...</p>}>
        <UserProfile />
      </Suspense>
    </main>
  );
}
```

The outer boundary controls the loading state for the profile.

The nested boundary controls the loading state for user activity.

This is useful when a component contains smaller asynchronous sections.

# 🗁 Streaming with Server Components

Asynchronous Server Components work naturally with Suspense.

Example:

```tsx
// app/products/page.tsx

import { Suspense } from "react";

async function ProductList() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load products");
  }

  const products = await response.json();

  return (
    <div>
      {products.map((product: {
        id: number;
        name: string;
      }) => (
        <article key={product.id}>
          <h2>{product.name}</h2>
        </article>
      ))}
    </div>
  );
}

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      <Suspense fallback={<p>Loading products...</p>}>
        <ProductList />
      </Suspense>
    </main>
  );
}
```

The component performing the data fetching does not need `"use client"`.

It executes on the server, and Suspense handles the loading boundary.

# 🗁 Streaming and Layouts

Layouts are useful for preserving shared UI while route content loads.

Example:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── loading.tsx
    └── page.tsx
```

**Layout:**

```tsx
// app/dashboard/layout.tsx

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <header>
        <h1>My Application</h1>
      </header>

      <aside>
        Dashboard Navigation
      </aside>

      <main>{children}</main>
    </div>
  );
}
```

**Loading UI:**

```tsx
// app/dashboard/loading.tsx

export default function Loading() {
  return <p>Loading dashboard content...</p>;
}
```

**Page:**

```tsx
// app/dashboard/page.tsx

export default async function DashboardPage() {
  const response = await fetch(
    "https://api.example.com/dashboard",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to load dashboard");
  }

  const dashboard = await response.json();

  return (
    <section>
      <h2>{dashboard.title}</h2>
    </section>
  );
}
```

The shared layout can remain available while the page's loading boundary displays its fallback.

# 🗁 Streaming and Error Handling

Suspense handles loading states, but it does not replace error handling.

Next.js provides `error.tsx` for route-level error boundaries.

Example:

```tsx
// app/dashboard/error.tsx

"use client";

import { useEffect } from "react";

export default function DashboardError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    console.error(error);
  }, [error]);

  return (
    <main>
      <h2>Something went wrong.</h2>

      <button onClick={() => reset()}>
        Try Again
      </button>
    </main>
  );
}
```

A route can use both loading and error boundaries:

```text
app/
└── dashboard/
    ├── loading.tsx
    ├── error.tsx
    └── page.tsx
```

* `loading.tsx` handles loading UI.
* `error.tsx` handles errors in the relevant route segment.
* `page.tsx` contains the actual page.

Remember that `error.tsx` is a Client Component and does not catch errors thrown by the same segment's layout. Root layout errors require the appropriate higher-level error handling strategy.

# 🗁 Streaming and Performance

Streaming improves perceived performance by delivering useful content earlier.

However, it does not automatically reduce:

* Database query execution time.
* External API latency.
* Total server computation.
* Total data transferred.
* JavaScript bundle size.

Its primary benefit is reducing the amount of time users spend waiting for the entire page before seeing any useful content.

Useful practices include:

* Place Suspense boundaries around genuinely independent asynchronous sections.
* Design meaningful loading skeletons.
* Avoid unnecessary sequential data fetching.
* Keep shared layouts lightweight.
* Avoid creating too many tiny Suspense boundaries.
* Monitor server response and streaming behavior.
* Test with realistic network conditions.

# 🗁 Streaming and Sequential Data Fetching

One common performance issue occurs when independent operations are executed sequentially.

Consider:

```tsx
async function DashboardPage() {
  const user = await getUser();
  const orders = await getOrders();

  return (
    <main>
      <h1>{user.name}</h1>
      <p>Orders: {orders.length}</p>
    </main>
  );
}
```

The second request cannot begin until the first one completes.

If both operations are independent, use `Promise.all()`:

```tsx
async function DashboardPage() {
  const [user, orders] = await Promise.all([
    getUser(),
    getOrders(),
  ]);

  return (
    <main>
      <h1>{user.name}</h1>
      <p>Orders: {orders.length}</p>
    </main>
  );
}
```

This allows both operations to execute concurrently.

Streaming and parallel fetching solve different problems:

* Parallel fetching reduces unnecessary waiting between independent operations.
* Streaming allows completed UI sections to reach the browser progressively.

They can be combined for better results.

# 🗁 When Should You Use Streaming?

Use Streaming when:

**A page contains slow data sources**

Show the rest of the page while slower data loads.

**A dashboard has independent sections**

Allow analytics, orders, and notifications to appear independently.

**A product page contains expensive recommendations**

Render the main product information while recommendations load.

**A content page contains secondary information**

Display the primary article while comments or related content load.

**A route has expensive server operations**

Provide meaningful loading feedback rather than leaving users with an empty screen.

Avoid Streaming when a page is already very small and completes quickly. Additional boundaries should provide a meaningful user-experience benefit.

# 🗁 Common Mistakes

**Assuming Suspense automatically handles every asynchronous operation**

The asynchronous work must be placed within an appropriate Suspense boundary, and the framework must support that suspension.

**Using Suspense without a useful fallback**

A meaningful loading interface provides a better user experience than an empty area.

**Confusing Streaming with Dynamic Rendering**

Streaming controls how content is delivered progressively. Dynamic Rendering controls when route output is generated.

**Assuming Streaming makes APIs faster**

Streaming improves delivery timing, not the execution speed of backend operations.

**Fetching independent data sequentially**

Use `Promise.all()` when operations do not depend on one another.

**Using too many Suspense boundaries**

Excessive boundaries can make the interface unnecessarily complicated.

**Expecting loading.tsx to handle every component**

Use nested Suspense boundaries for more granular loading states.

**Ignoring error handling**

Loading fallbacks do not handle failed requests. Use appropriate error boundaries and error states.

# 🗁 Practical Exercises

**Exercise: Route loading UI**

Create a dashboard with `loading.tsx`.

**Exercise: Component-level Streaming**

Build a page with a Suspense boundary around an asynchronous Server Component.

**Exercise: Multiple Suspense boundaries**

Create a dashboard with independent orders, analytics, and notification sections.

**Exercise: Nested Suspense**

Build a profile section with separately streamed activity information.

**Exercise: Parallel fetching**

Compare sequential fetching with `Promise.all()`.

**Exercise: Error boundaries**

Create an `error.tsx` file and test how failed server requests are handled.

**Exercise: Loading skeletons**

Replace simple loading text with reusable skeleton components.

**Exercise: Performance testing**

Simulate slow API responses and observe when each section becomes visible.

# 🗁 Key Takeaways

* Streaming progressively delivers rendered content to the browser.
* It improves perceived performance by avoiding unnecessary waits for the entire page.
* Next.js supports Streaming through `loading.tsx` and React Suspense.
* `loading.tsx` provides route-segment loading UI.
* Suspense allows component-level loading boundaries.
* Multiple Suspense boundaries can resolve independently.
* Asynchronous Server Components work naturally with Streaming.
* Layouts can preserve shared UI while page content loads.
* Error boundaries handle failures separately from loading states.
* `Promise.all()` can reduce unnecessary sequential data-fetching delays.
* Streaming improves content delivery but does not automatically make backend operations faster.
