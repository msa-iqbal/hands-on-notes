# Next.js Server Rendering

Server Rendering is the process of generating HTML on the server and sending that HTML to the browser.

Next.js uses React Server Components and server-side rendering capabilities to generate page output before it reaches the client.

This allows applications to deliver meaningful HTML without requiring the browser to execute all application JavaScript first.

Server Rendering is particularly useful for:

* SEO-friendly websites.
* Content-heavy applications.
* E-commerce platforms.
* Dashboards.
* Authentication-dependent pages.
* Applications that need server-side data access.
* Applications that combine server-generated content with client-side interactivity.

# 🗁 What Is Server Rendering?

In a traditional client-rendered application, the browser downloads JavaScript and uses it to construct much of the page.

With Server Rendering, the server generates HTML and sends it to the browser.

Consider a simple Next.js page:

```tsx
// app/page.tsx

export default function HomePage() {
  return (
    <main>
      <h1>Welcome to Next.js</h1>
      <p>This page is rendered on the server.</p>
    </main>
  );
}
```

Next.js can render this component on the server and return HTML to the browser.

The browser receives the generated HTML and displays the content.

# 🗁 How Server Rendering Works

A simplified Server Rendering workflow looks like this:

```text
        User Request
             |
             v
       Next.js Server
             |
             v
      Execute React Code
             |
             v
       Generate HTML
             |
             v
      Send HTML Response
             |
             v
          Browser
             |
             v
       Display Content
```

For interactive applications, the browser may also download JavaScript and hydrate Client Components.

The exact workflow depends on the component architecture and rendering strategy.

# 🗁 Server Rendering vs Client Rendering

These approaches differ primarily in where the initial UI is generated.

**Server Rendering**

The server generates HTML and sends it to the browser.

**Client Rendering**

The browser executes JavaScript to generate or update the UI.

| Feature | Server Rendering | Client Rendering |
| --- | --- | --- |
| Initial HTML generation | Server | Browser |
| JavaScript required for initial content | Not necessarily | Usually |
| Server-side data access | Directly available in Server Components | Requires an API or another client-accessible data source |
| Initial content visibility | Can be available in HTML | May depend on JavaScript execution |
| Interactivity | Requires client-side JavaScript | Naturally handled in the browser |
| SEO | Supports meaningful initial HTML | Depends on rendering and indexing capabilities |

Modern Next.js applications commonly combine both approaches.

# 🗁 Server Components and Server Rendering

React Server Components are a central part of the Next.js App Router architecture.

By default, components inside the App Router are Server Components unless they are explicitly marked with `"use client"`.

Example:

```tsx
// app/products/page.tsx

interface Product {
  id: number;
  name: string;
  price: number;
}

async function getProducts(): Promise<Product[]> {
  const response = await fetch(
    "https://api.example.com/products"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <article key={product.id}>
          <h2>{product.name}</h2>
          <p>${product.price}</p>
        </article>
      ))}
    </main>
  );
}
```

The component:

* Executes on the server.
* Can access server-side resources.
* Can perform asynchronous data fetching.
* Produces UI that participates in the server-rendered response.

The Server Component itself is not shipped to the browser as a normal Client Component module.

# 🗁 Server Rendering with Client Components

Server Rendering does not mean that every component must be a Server Component.

A Next.js page can combine Server Components and Client Components.

Example:

```text
app/
└── products/
    ├── page.tsx
    └── components/
        └── add-to-cart.tsx
```

**Server Component:**

```tsx
// app/products/page.tsx

import AddToCart from "./components/add-to-cart";

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      <article>
        <h2>Mechanical Keyboard</h2>
        <p>Price: $120</p>

        <AddToCart />
      </article>
    </main>
  );
}
```

**Client Component:**

```tsx
// app/products/components/add-to-cart.tsx

"use client";

import { useState } from "react";

export default function AddToCart() {
  const [added, setAdded] = useState(false);

  return (
    <button onClick={() => setAdded(true)}>
      {added ? "Added to Cart" : "Add to Cart"}
    </button>
  );
}
```

The page can be rendered on the server, while the interactive button is hydrated in the browser.

This architecture provides a useful balance between server-side rendering and client-side interactivity.

# 🗁 Understanding the Server Rendering Lifecycle

A typical initial page load involves several stages.

**Request**

The browser requests a route.

**Server execution**

Next.js executes the relevant Server Components and prepares the page output.

**HTML generation**

Next.js produces HTML that can be displayed by the browser.

**RSC payload generation**

Next.js also produces a React Server Components payload describing the rendered Server Component tree and references to Client Components.

**Response delivery**

The browser receives the HTML and the associated resources.

**Hydration**

React hydrates Client Components so their event handlers and interactive behavior become available.

A simplified lifecycle:

```text
Browser Request
      |
      v
Next.js Server
      |
      v
Execute Server Components
      |
      v
Generate HTML + RSC Payload
      |
      v
Send Response
      |
      v
Browser Displays HTML
      |
      v
Load Client JavaScript
      |
      v
Hydrate Client Components
      |
      v
Interactive Application
```

Not every route follows the same timing. Static prerendering, streaming, caching, and client navigation can change the details.

# 🗁 Server Rendering and Hydration

Hydration is the process of attaching React's client-side behavior to HTML that has already been rendered.

For example:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

When this Client Component is included in an initially server-rendered page:

* The server can generate its initial HTML.
* The browser displays the button.
* React loads the Client Component JavaScript.
* React hydrates the component.
* The click handler becomes functional.

Before hydration, the HTML may be visible, but the button's React interaction is not yet active.

# 🗁 Server Rendering and Data Fetching

Server Components can retrieve data directly from databases, APIs, and other server-side resources.

Example:

```tsx
// app/users/page.tsx

interface User {
  id: number;
  name: string;
  email: string;
}

async function getUsers(): Promise<User[]> {
  const response = await fetch(
    "https://api.example.com/users",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <article key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </article>
      ))}
    </main>
  );
}
```

Here, the server fetches user information and renders it into the page.

The `cache: "no-store"` option requests fresh data through the Next.js fetch mechanism rather than reusing the persistent Data Cache.

This is useful when the application needs request-time data.

# 🗁 Server Rendering with Database Access

Server Components can also access databases through server-side libraries.

Example:

```tsx
// app/users/page.tsx

import { db } from "@/lib/db";

export default async function UsersPage() {
  const users = await db.user.findMany({
    select: {
      id: true,
      name: true,
      email: true,
    },
  });

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <article key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </article>
      ))}
    </main>
  );
}
```

The database query executes on the server.

The browser receives the rendered UI rather than the database connection or server-side query implementation.

This is useful because:

* Database credentials remain on the server.
* Sensitive server-side libraries do not need to be included in browser bundles.
* Data can be retrieved without exposing an internal API endpoint solely for the Server Component.
* The server can control which fields are included in the response.

Never pass database credentials, private session data, or unrestricted database records into Client Components.

# 🗁 Server Rendering and Request Data

Server Components can access request-specific information through Next.js APIs.

For example:

```tsx
// app/account/page.tsx

import { cookies } from "next/headers";

export default async function AccountPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  return (
    <main>
      <h1>Account</h1>

      <p>
        Session: {session ? "Available" : "Missing"}
      </p>
    </main>
  );
}
```

The `cookies()` API is asynchronous in modern Next.js versions.

Reading request-specific information can make the route dynamically rendered.

Server Rendering describes where rendering happens; Dynamic Rendering describes when a route is rendered. These concepts should not be confused.

# 🗁 Server Rendering and Streaming

Traditional rendering can make users wait for an entire response before receiving useful content.

Streaming allows the server to send the response progressively.

Next.js supports Streaming through React Suspense and route-level loading UI.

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
    throw new Error("Failed to fetch orders");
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

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<p>Loading orders...</p>}>
        <RecentOrders />
      </Suspense>
    </main>
  );
}
```

The Suspense boundary allows the surrounding content to be delivered independently of the asynchronous component.

Streaming is especially useful when a page contains multiple independent data sources with different response times.

# 🗁 Benefits of Server Rendering

**Faster initial content availability**

The browser can display meaningful HTML without waiting for all application JavaScript to execute.

**Better SEO foundations**

Search engines can discover meaningful content in the initial HTML.

**Server-side data access**

Components can access databases and private services directly from the server.

**Reduced client-side JavaScript**

Server Components do not require shipping their implementation as ordinary Client Component JavaScript.

**Improved security boundaries**

Private credentials and server-only libraries can remain on the server.

**Flexible rendering strategies**

Server Rendering can work with static prerendering, dynamic rendering, and streaming.

# 🗁 Limitations of Server Rendering

**Server infrastructure**

The application may require server resources to process requests, depending on its deployment and rendering strategy.

**Hydration requirements**

Interactive Client Components still require browser JavaScript.

**Server response time**

Slow database queries or external API requests can delay the server response.

**Serialization constraints**

Values passed from Server Components to Client Components must satisfy React's supported serialization requirements.

**Architectural complexity**

Mixing server and client execution requires a clear understanding of component boundaries.

# 🗁 Common Server Rendering Mistakes

**Assuming Server Components are always dynamically rendered**

Server Components can participate in static prerendering.

**Assuming Client Components are never server-rendered**

Client Components can have their initial HTML prerendered during an initial page load.

**Putting database access in Client Components**

Database access should remain on the server.

**Exposing private data through component props**

Only send the data that a Client Component actually needs.

**Using browser APIs in Server Components**

APIs such as `window`, `document`, and `localStorage` are browser-specific.

**Ignoring hydration mismatches**

The initial browser render should match the server-generated HTML.

**Fetching the same data unnecessarily**

Reuse data-fetching functions and choose appropriate caching strategies.

**Treating Server Rendering as a replacement for API design**

Server Components can access backend services directly, but APIs remain important for external clients, integrations, mobile applications, and client-side workflows.

# 🗁 Practical Exercises

**Exercise: Server-rendered blog**

Build a blog page that retrieves articles from a database and displays them through Server Components.

**Exercise: Server-side database access**

Create a users page that queries a database without exposing database credentials to the browser.

**Exercise: Server and Client Components**

Build a product page containing server-rendered product information and an interactive favorite button.

**Exercise: Hydration**

Inspect the initial HTML and verify that Client Components become interactive after hydration.

**Exercise: Request information**

Read cookies and headers inside a Server Component.

**Exercise: Streaming**

Create a dashboard with multiple asynchronous sections and use Suspense to display loading fallbacks.

**Exercise: Performance comparison**

Compare a page that retrieves data in the browser with a page that retrieves the same data through a Server Component.

# 🗁 Key Takeaways

* Server Rendering generates HTML on the server.
* Next.js App Router uses React Server Components by default.
* Server Components can access databases and server-side resources.
* Client Components can be included in server-rendered pages.
* Hydration activates Client Component interactivity in the browser.
* Server Rendering and Dynamic Rendering describe different aspects of rendering.
* Server-rendered pages can be statically prerendered or dynamically generated.
* Streaming allows content to be delivered progressively.
* Sensitive data and database credentials should remain on the server.
* A well-designed Next.js application combines Server Components and Client Components according to their responsibilities.
