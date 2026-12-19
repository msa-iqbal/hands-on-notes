# Next.js Rendering Overview

Rendering is the process of transforming application components into a user interface that users can see and interact with.

In Next.js, rendering determines where and when React components are executed, how HTML is generated, and how application data reaches the browser.

Understanding rendering is essential for building performant, scalable, and SEO-friendly applications.

Next.js supports multiple rendering strategies, including:

* Static Rendering.
* Dynamic Rendering.
* Server-Side Rendering.
* Client-Side Rendering.
* Streaming.
* Incremental Static Regeneration.

Each strategy has different characteristics, advantages, and use cases.

# 🗁 What Is Rendering?

Rendering is the process of converting application code into a visual interface.

Consider a simple React component:

```tsx
export default function HomePage() {
  return (
    <main>
      <h1>Hello World</h1>
      <p>Welcome to Next.js.</p>
    </main>
  );
}
```

React describes the interface using JSX.

The rendering process transforms this component into browser-renderable output.

Conceptually:

```text
React Components
       |
       v
Rendering Process
       |
       v
HTML Output
       |
       v
Browser
       |
       v
User Interface
```

In Next.js, rendering can happen on the server, in the browser, or through a combination of both.

# 🗁 Understanding Server Rendering

Server Rendering means that React components are rendered on the server to produce HTML.

The browser receives HTML that can be displayed without waiting for the JavaScript application to execute completely.

Example:

```tsx
export default function HomePage() {
  return (
    <main>
      <h1>Server Rendered Page</h1>
    </main>
  );
}
```

In the App Router, pages and layouts are Server Components by default.

This means they can execute on the server and produce rendered output as part of the React Server Components architecture.

**Advantages:**

* HTML can be available before client-side JavaScript finishes loading.
* Server-side data access is possible.
* Private server-side credentials can remain outside the browser.
* Initial page rendering can be optimized.
* Search engines can receive meaningful rendered content.

**Limitations:**

* Server execution consumes server resources.
* Server-side operations can increase response latency.
* Interactive browser features require Client Components.

# 🗁 Understanding Client Rendering

Client Rendering means that React executes components in the browser to produce or update the user interface.

Client Components are particularly useful for interactive functionality.

Examples include:

* Dropdown menus.
* Interactive forms.
* Shopping carts.
* Theme switches.
* Browser event handlers.
* Local component state.

Example:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <main>
      <h1>Counter: {count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </main>
  );
}
```

The `"use client"` directive declares a Client Component boundary.

Next.js still supports server-side prerendering of Client Components in common initial-load scenarios. The directive does not simply mean that the component is rendered exclusively in the browser.

# 🗁 Server Components vs Client Components

The Next.js App Router uses React Server Components.

There are two important component types:

**Server Components**

Server Components execute on the server.

They are useful for:

* Fetching data.
* Accessing databases through server-side code.
* Reading server-only resources.
* Keeping private credentials out of browser bundles.
* Rendering content that does not require browser interactivity.

Example:

```tsx
async function getProducts() {
  const response = await fetch("https://api.example.com/products");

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

      {products.map((product: { id: string; name: string }) => (
        <p key={product.id}>
          {product.name}
        </p>
      ))}
    </main>
  );
}
```

**Client Components**

Client Components support browser-side interactivity.

They are useful for:

* React state.
* Effects.
* Event handlers.
* Browser APIs.
* Client-side hooks.
* Interactive user interfaces.

Example:

```tsx
"use client";

import { useState } from "react";

export default function ThemeSwitch() {
  const [dark, setDark] = useState(false);

  return (
    <button onClick={() => setDark(!dark)}>
      {dark ? "Dark Mode" : "Light Mode"}
    </button>
  );
}
```

**Comparison:**

| Feature | Server Component | Client Component |
| --- | --- | --- |
| Executes on server | Yes | Yes, during initial prerendering when applicable |
| Executes in browser | No | Yes |
| React state | No | Yes |
| Event handlers | No | Yes |
| Effects | No | Yes |
| Direct server-only access | Yes | No |
| Browser APIs | No | Yes |
| Interactive UI | Through composed Client Components | Yes |

# 🗁 Understanding the Rendering Lifecycle

A typical initial page load in the Next.js App Router involves several stages.

```text
User Requests a Page
        |
        v
Next.js Receives Request
        |
        v
Server Components Execute
        |
        v
HTML and RSC Payload Generated
        |
        v
Browser Receives Response
        |
        v
HTML Displayed
        |
        v
Client JavaScript Loads
        |
        v
Hydration
        |
        v
Interactive Application
```

The exact processing details depend on the rendering strategy and application configuration.

**Server execution**

Next.js executes the necessary Server Components and prepares the React Server Components payload.

**HTML generation**

Next.js can generate HTML so the browser can display the initial interface.

**Browser rendering**

The browser parses and displays the received HTML.

**Hydration**

React hydrates the relevant Client Components, attaching event handlers and making their interfaces interactive.

Hydration does not mean that the entire page must be rendered again from scratch.

# 🗁 Understanding Hydration

Hydration is the process through which React attaches client-side functionality to server-generated HTML.

Consider:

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

During initial rendering, Next.js can prerender HTML for this component.

The browser displays the HTML.

When the required JavaScript loads, React hydrates the component so the button can respond to user interactions.

Before hydration, the HTML may be visible, but the interactive behavior is not yet fully available.

**Common hydration problems:**

* Server and browser produce different initial markup.
* Components depend on browser-only values during rendering.
* Date and time output differs between environments.
* Random values are generated independently.
* Invalid HTML nesting produces different browser-parsed structures.

Example of a problematic component:

```tsx
"use client";

export default function CurrentTime() {
  return (
    <p>
      {new Date().toLocaleTimeString()}
    </p>
  );
}
```

The server and browser may generate different times, resulting in a hydration mismatch.

A better approach is to render a consistent initial value and update browser-dependent content after hydration when necessary.

# 🗁 Static Rendering

Static Rendering means that a route is rendered ahead of time rather than generating a completely new server-rendered response for every request.

Depending on the route and caching configuration, Next.js can reuse the generated output.

This is particularly useful for content that changes infrequently.

Examples include:

* Documentation pages.
* Marketing pages.
* Blog articles.
* Product categories.
* Public landing pages.

Example:

```tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Learn more about our organization.</p>
    </main>
  );
}
```

When a route can be statically rendered, Next.js can generate its output ahead of time.

**Advantages:**

* Fast response delivery.
* Reduced repeated server computation.
* Good scalability for public content.
* Effective caching opportunities.

**Limitations:**

* Frequently changing data requires an appropriate revalidation strategy.
* User-specific content should not be shared through public static output.

# 🗁 Dynamic Rendering

Dynamic Rendering means that a route is rendered in response to an incoming request rather than relying only on a pre-generated static representation.

It is useful when rendering depends on request-specific information.

Examples include:

* Authenticated dashboards.
* User-specific settings.
* Personalized content.
* Request-specific cookies.
* Authorization-dependent pages.

Example:

```tsx
import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  return (
    <main>
      <h1>Dashboard</h1>

      <p>
        Session available: {session ? "Yes" : "No"}
      </p>
    </main>
  );
}
```

Reading request-specific data such as cookies can make a route request-dependent.

The precise caching and rendering behavior depends on the Next.js version and configuration.

# 🗁 Server-Side Rendering (SSR)

Server-Side Rendering generally refers to generating HTML on the server for a request.

The server processes the required rendering work and sends HTML to the browser.

Example:

```tsx
import { connection } from "next/server";

export default async function Page() {
  await connection();

  const generatedAt = new Date().toISOString();

  return (
    <main>
      <h1>Request-Time Rendering</h1>
      <p>Generated at: {generatedAt}</p>
    </main>
  );
}
```

The `connection()` API can be used when rendering must wait for an incoming request rather than being performed during prerendering.

SSR is useful when content needs to reflect request-specific information.

# 🗁 Client-Side Rendering (CSR)

Client-Side Rendering means that the browser executes JavaScript to render or update application content.

It is commonly used for highly interactive sections of an application.

Example:

```tsx
"use client";

import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
}

export default function UsersPage() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function loadUsers() {
      try {
        const response = await fetch("/api/users");

        if (!response.ok) {
          throw new Error("Failed to load users");
        }

        const result = await response.json();

        setUsers(result.data);
      } finally {
        setLoading(false);
      }
    }

    loadUsers();
  }, []);

  if (loading) {
    return <p>Loading users...</p>;
  }

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <p key={user.id}>
          {user.name}
        </p>
      ))}
    </main>
  );
}
```

The example fetches data after the component mounts in the browser.

**Advantages:**

* Useful for browser-dependent interactions.
* Supports highly interactive interfaces.
* Can update individual UI sections without a full document navigation.

**Limitations:**

* Data may not appear in the initial HTML.
* Additional JavaScript execution is required.
* Loading states must be handled.
* Poorly designed client-side data fetching can delay content visibility.

# 🗁 Incremental Static Regeneration (ISR)

Incremental Static Regeneration allows statically generated content to be updated after deployment.

It combines static rendering with controlled revalidation.

For example, a blog page might be generated and reused while periodically refreshing its data.

```tsx
interface Post {
  id: number;
  title: string;
}

export default async function BlogPage() {
  const response = await fetch(
    "https://api.example.com/posts",
    {
      next: {
        revalidate: 60,
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch posts");
  }

  const posts: Post[] = await response.json();

  return (
    <main>
      <h1>Blog Posts</h1>

      {posts.map((post) => (
        <article key={post.id}>
          <h2>{post.title}</h2>
        </article>
      ))}
    </main>
  );
}
```

The `revalidate: 60` option configures the fetch cache to revalidate the data after the specified interval.

The exact regeneration behavior depends on the route's rendering and caching configuration.

**Advantages:**

* Efficient delivery of reusable content.
* Supports content updates without rebuilding the entire application.
* Useful for large content-driven applications.

**Common use cases:**

* Blogs.
* Product catalogs.
* Documentation websites.
* News websites.
* Public content platforms.

# 🗁 Streaming Rendering

Streaming allows the server to send rendered UI progressively instead of waiting for the entire page to finish rendering.

This is useful when different sections have different data-loading times.

For example:

* The page header is immediately available.
* Product information loads quickly.
* Recommendations take longer.
* Reviews load independently.

Next.js supports streaming through React Suspense and route-level loading UI.

Example:

```tsx
import { Suspense } from "react";

async function ProductDetails() {
  const response = await fetch(
    "https://api.example.com/products/101"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch product");
  }

  const product = await response.json();

  return <h2>{product.name}</h2>;
}

export default function ProductPage() {
  return (
    <main>
      <h1>Product Details</h1>

      <Suspense fallback={<p>Loading product...</p>}>
        <ProductDetails />
      </Suspense>
    </main>
  );
}
```

The surrounding page can render while the suspended section is still waiting for its data.

# 🗁 Understanding the Different Rendering Strategies

The following comparison summarizes the major approaches.

| Rendering strategy | Execution focus | Typical use case |
| --- | --- | --- |
| Static Rendering | Reusable pre-generated output | Blogs and documentation |
| Dynamic Rendering | Request-dependent server rendering | Personalized dashboards |
| SSR | Server-generated HTML for requests | Request-specific content |
| CSR | Browser-side rendering and updates | Interactive interfaces |
| ISR | Static output with revalidation | Product catalogs |
| Streaming | Progressive delivery of UI | Complex data-driven pages |

These approaches are not always mutually exclusive.

For example, a Next.js page can contain:

* Static server-rendered content.
* Dynamic server-rendered sections.
* Client Components.
* Suspense boundaries.
* Independently loaded data.

The App Router makes it possible to combine different rendering techniques within one application.

# 🗁 Rendering and the App Router

The Next.js App Router uses React Server Components as its default component architecture.

Consider this structure:

```text
app/
├── layout.tsx
├── page.tsx
│
├── products/
│   ├── page.tsx
│   └── [id]/
│       └── page.tsx
│
└── dashboard/
    ├── page.tsx
    └── settings/
        └── page.tsx
```

Each route can use an appropriate rendering strategy based on its data requirements and interactions.

Example:

```tsx
// app/products/page.tsx

export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const products = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {/* Render products */}
    </main>
  );
}
```

This page is a Server Component by default.

You do not need to add `"use server"` to make an ordinary component a Server Component.

# 🗁 Choosing the Right Rendering Strategy

The correct rendering strategy depends on the application's requirements.

| Application requirement | Suitable approach |
| --- | --- |
| Static documentation | Static Rendering |
| Public blog articles | Static Rendering or ISR |
| Frequently updated public catalog | ISR or appropriate dynamic rendering |
| Personalized dashboard | Dynamic Rendering |
| Interactive shopping cart | Client Components with suitable server-side data operations |
| Search filters | URL state with server or client rendering |
| Large data-heavy page | Streaming |
| Browser-dependent functionality | Client Components |

A useful architectural principle is to render as much as practical on the server while introducing Client Components only where browser interactivity is required.

This can reduce unnecessary client-side JavaScript while keeping the interface interactive.

# 🗁 Common Rendering Mistakes

**Assuming every Server Component is statically rendered**

Server Components execute on the server, but that does not automatically mean their routes are statically rendered.

Rendering behavior depends on request-time data, caching, and route configuration.

**Assuming every Client Component renders only in the browser**

Client Components can be prerendered into HTML during the initial request.

They also require client-side JavaScript for hydration and interactive behavior.

**Using useEffect for every data-fetching operation**

Data that can be fetched directly in Server Components does not always need browser-side fetching.

**Ignoring hydration mismatches**

Server and browser output should be consistent during the initial rendering process.

**Using static output for personalized data**

User-specific information must not accidentally become part of shared public cached output.

**Ignoring loading states**

Slow operations should have appropriate loading UI.

**Treating ISR as a full rebuild**

ISR revalidates generated output or cached data according to its configured behavior. It does not require rebuilding the entire application for every update.

# 🗁 Practical Exercises

**Exercise: Static page**

Create an About page using static rendering.

**Exercise: Dynamic dashboard**

Build a dashboard that reads request-specific information using the `cookies()` API.

**Exercise: Client interaction**

Create a counter using `useState()` and test its hydration behavior.

**Exercise: Server data fetching**

Fetch product information from an API inside a Server Component.

**Exercise: Client-side fetching**

Fetch user data using `useEffect()` and compare the loading experience with server-side fetching.

**Exercise: ISR**

Configure a product listing to revalidate its cached data at a defined interval.

**Exercise: Streaming**

Use Suspense to progressively render different sections of a page.

# 🗁 Key Takeaways

* Rendering transforms React components into a user interface.
* Next.js supports server-side and client-side rendering.
* Server Components are the default in the App Router.
* Client Components support browser interactivity.
* Hydration attaches client-side functionality to prerendered HTML.
* Static Rendering generates reusable output ahead of requests.
* Dynamic Rendering handles request-dependent content.
* SSR generates HTML on the server.
* CSR performs browser-side rendering and updates.
* ISR combines reusable static output with revalidation.
* Streaming progressively delivers rendered UI.
* Multiple rendering strategies can coexist within one page.
* Choosing the right rendering strategy improves performance, scalability, and user experience.
