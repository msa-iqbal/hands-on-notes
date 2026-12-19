# Next.js Static Rendering

Static Rendering is a rendering strategy in which Next.js generates a route's HTML and associated rendering output ahead of an incoming request.

Instead of generating the entire page separately for every visitor, Next.js can reuse previously generated output.

This makes Static Rendering particularly useful for applications containing content that does not need to be regenerated for every request.

Common examples include:

* Documentation websites.
* Blog articles.
* Marketing websites.
* Landing pages.
* Public product catalogs.
* Company information pages.
* Frequently accessed public content.

# 🗁 What Is Static Rendering?

Static Rendering means that a route is rendered ahead of time rather than being dynamically rendered for every incoming request.

The generated output can be served repeatedly through the Next.js server, hosting platform, or CDN.

Consider a simple page:

```tsx
// app/about/page.tsx

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Welcome to our website.</p>
    </main>
  );
}
```

This page does not depend on request-specific information or dynamic data.

Next.js can prerender it and reuse the resulting output.

**Conceptual workflow:**

```text
Application Build / Prerendering
            |
            v
     Page Rendering
            |
            v
      HTML Output
            |
            v
      Generated Output
            |
            v
       CDN / Server
            |
            v
       User Request
            |
            v
    Reused Page Output
```

The exact prerendering and deployment process depends on the route configuration and hosting environment.

# 🗁 Why Use Static Rendering?

Static Rendering offers several important advantages.

**Fast content delivery**

Previously generated output can be served without repeating the full rendering process for every request.

**Reduced server computation**

The server does not need to regenerate identical content for every visitor.

**Improved scalability**

Static content can be distributed through a CDN and served to many users efficiently.

**SEO-friendly output**

The generated HTML can contain meaningful page content that search engines can discover.

**Predictable performance**

Because the rendering work is completed ahead of requests, page delivery can be more consistent.

# 🗁 How Static Rendering Works in Next.js

The App Router can prerender eligible routes during the build process.

Consider:

```text
app/
├── page.tsx
├── about/
│   └── page.tsx
└── contact/
    └── page.tsx
```

If these routes do not require request-specific rendering, Next.js can generate their output ahead of time.

For example:

```tsx
// app/page.tsx

export default function HomePage() {
  return (
    <main>
      <h1>Welcome</h1>
      <p>This is the home page.</p>
    </main>
  );
}
```

When the application is built:

```bash
npm run build
```

Next.js analyzes the application and prerenders routes that are eligible for static rendering.

The build output provides information about how routes are rendered.

# 🗁 Static Rendering with Server Components

Server Components are particularly useful for Static Rendering.

Consider a documentation page:

```tsx
// app/docs/page.tsx

const documentation = [
  {
    id: 1,
    title: "Getting Started",
  },
  {
    id: 2,
    title: "Installation",
  },
  {
    id: 3,
    title: "Configuration",
  },
];

export default function DocsPage() {
  return (
    <main>
      <h1>Documentation</h1>

      {documentation.map((item) => (
        <article key={item.id}>
          <h2>{item.title}</h2>
        </article>
      ))}
    </main>
  );
}
```

This page uses a Server Component by default.

It does not require browser interactivity or request-specific information, so it is a suitable candidate for static prerendering.

**Important:** Being a Server Component does not automatically guarantee Static Rendering. Route eligibility also depends on data fetching, dynamic APIs, caching, and rendering configuration.

# 🗁 Static Rendering with Data Fetching

Static pages can fetch data from external APIs or databases during prerendering.

Example:

```tsx
// app/blog/page.tsx

interface Post {
  id: number;
  title: string;
  body: string;
}

async function getPosts(): Promise<Post[]> {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch posts");
  }

  return response.json();
}

export default async function BlogPage() {
  const posts = await getPosts();

  return (
    <main>
      <h1>Blog Posts</h1>

      {posts.slice(0, 10).map((post) => (
        <article key={post.id}>
          <h2>{post.title}</h2>
          <p>{post.body}</p>
        </article>
      ))}
    </main>
  );
}
```

Next.js can fetch the data during prerendering when the route is eligible for static rendering.

The resulting page can be reused instead of requesting the external API for every visitor.

# 🗁 Understanding Data Caching

Static Rendering and Data Caching are related concepts, but they are not identical.

**Static Rendering**

Controls whether a route can reuse prerendered output.

**Data Caching**

Controls whether fetched data can be stored and reused.

Consider:

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    cache: "force-cache",
  }
);
```

The `force-cache` option requests reuse of cached fetch data when supported by the Next.js caching system.

A cached fetch does not independently guarantee that the entire route will be statically rendered.

Similarly, route rendering and caching behavior can be configured separately.

Understanding this distinction is important when designing data-heavy applications.

# 🗁 Static Rendering with Dynamic Data

Static Rendering works well when content changes infrequently.

However, many applications need to update content without rebuilding the entire application.

For example:

* Product prices change.
* Blog articles are published.
* Documentation is updated.
* Product availability changes.

Next.js provides revalidation mechanisms for refreshing cached data and generated output.

Consider:

```tsx
// app/products/page.tsx

interface Product {
  id: number;
  name: string;
  price: number;
}

export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      next: {
        revalidate: 60,
      },
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const products: Product[] = await response.json();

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

The `revalidate: 60` option configures the fetch cache to revalidate after the specified interval.

This allows the application to reuse data while periodically checking for updates.

The behavior of the complete route depends on its rendering and caching configuration.

# 🗁 Static Rendering with generateStaticParams

Dynamic routes can also be prerendered when their parameter values are known ahead of time.

Next.js provides `generateStaticParams()` for this purpose.

Consider:

```text
app/
└── products/
    └── [id]/
        └── page.tsx
```

The route supports URLs such as:

```text
/products/101
/products/102
/products/103
```

You can define the parameters that should be generated during the build.

```tsx
// app/products/[id]/page.tsx

interface ProductPageProps {
  params: Promise<{
    id: string;
  }>;
}

export async function generateStaticParams() {
  return [
    { id: "101" },
    { id: "102" },
    { id: "103" },
  ];
}

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  return (
    <main>
      <h1>Product Details</h1>
      <p>Product ID: {id}</p>
    </main>
  );
}
```

During prerendering, Next.js can generate the listed product routes.

The resulting paths are:

```text
/products/101
/products/102
/products/103
```

**Important:** `generateStaticParams()` defines which dynamic route parameters are generated during the build. It does not automatically make every possible future parameter available.

The handling of parameters not returned by `generateStaticParams()` depends on the route's configuration, including `dynamicParams`.

# 🗁 Static Rendering with generateStaticParams and Data Fetching

You can combine static parameter generation with data fetching.

Example:

```tsx
// app/blog/[slug]/page.tsx

interface Post {
  id: number;
  title: string;
  body: string;
}

interface BlogPageProps {
  params: Promise<{
    slug: string;
  }>;
}

async function getPosts(): Promise<Post[]> {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch posts");
  }

  return response.json();
}

export async function generateStaticParams() {
  const posts = await getPosts();

  return posts.slice(0, 10).map((post) => ({
    slug: String(post.id),
  }));
}

export default async function BlogPage({
  params,
}: BlogPageProps) {
  const { slug } = await params;

  const posts = await getPosts();

  const post = posts.find(
    (item) => String(item.id) === slug
  );

  if (!post) {
    return <h1>Post not found</h1>;
  }

  return (
    <main>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </main>
  );
}
```

This example demonstrates the overall pattern.

For a production application, consider sharing data-fetching logic and using an appropriate cache strategy so the same data is not fetched unnecessarily.

# 🗁 Static Rendering and Client Components

Static Rendering does not mean that an entire page must be non-interactive.

A statically prerendered page can contain Client Components.

Example:

```text
app/
└── products/
    ├── page.tsx
    └── components/
        └── favorite-button.tsx
```

**Server Component:**

```tsx
// app/products/page.tsx

import FavoriteButton from "./components/favorite-button";

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      <article>
        <h2>Mechanical Keyboard</h2>

        <FavoriteButton />
      </article>
    </main>
  );
}
```

**Client Component:**

```tsx
// app/products/components/favorite-button.tsx

"use client";

import { useState } from "react";

export default function FavoriteButton() {
  const [favorite, setFavorite] = useState(false);

  return (
    <button onClick={() => setFavorite(!favorite)}>
      {favorite ? "Remove Favorite" : "Add Favorite"}
    </button>
  );
}
```

The page can be prerendered while the favorite button is hydrated in the browser.

This allows developers to combine static content with interactive functionality.

# 🗁 Static Rendering vs Dynamic Rendering

These strategies solve different requirements.

| Feature | Static Rendering | Dynamic Rendering |
| --- | --- | --- |
| Rendering time | Ahead of requests | During requests |
| Request-specific information | Not suitable for shared static output | Supported |
| Reusable generated output | Yes | Depends on caching |
| Server computation per request | Usually lower | Usually higher |
| Typical content | Public and relatively stable | Personalized or request-dependent |
| CDN distribution | Particularly effective | Depends on configuration |

**Choose Static Rendering when:**

* Content is public.
* Content changes infrequently.
* The same page can be served to many users.
* Fast content delivery is important.

**Choose Dynamic Rendering when:**

* Content depends on the current user.
* Request cookies or headers determine the response.
* Authorization affects rendered content.
* The page must reflect request-specific information.

# 🗁 Static Rendering and SEO

Static Rendering can provide SEO advantages because meaningful HTML is available before browser-side hydration completes.

For example:

```tsx
// app/blog/[slug]/page.tsx

import type { Metadata } from "next";

interface BlogPageProps {
  params: Promise<{
    slug: string;
  }>;
}

export async function generateMetadata({
  params,
}: BlogPageProps): Promise<Metadata> {
  const { slug } = await params;

  return {
    title: `Article: ${slug}`,
    description: "Read our latest article.",
  };
}

export default async function BlogPage({
  params,
}: BlogPageProps) {
  const { slug } = await params;

  return (
    <main>
      <h1>Article: {slug}</h1>
      <p>Article content goes here.</p>
    </main>
  );
}
```

This demonstrates how route metadata can be generated alongside a statically rendered page when the route is eligible for prerendering.

Static Rendering is helpful for SEO, but good search visibility also depends on:

* Meaningful page content.
* Proper metadata.
* Semantic HTML.
* Internal linking.
* Canonical URLs.
* Structured data where appropriate.
* Page performance.

# 🗁 Static Export vs Static Rendering

These concepts are related but different.

**Static Rendering**

Next.js prerenders eligible routes and can serve the generated output through a Next.js server or supported deployment platform.

**Static Export**

Static Export generates deployable HTML, CSS, JavaScript, and other static assets that can be hosted without a Next.js server.

Example configuration:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
};

export default nextConfig;
```

Then run:

```bash
npm run build
```

Next.js generates static deployment output in the `out/` directory.

Static Export has limitations because features requiring a running Next.js server are not available in the exported application.

For example, server-dependent functionality such as request-time Route Handlers and server-side authentication processing cannot operate as they would in a normal Next.js server deployment.

| Feature | Static Rendering | Static Export |
| --- | --- | --- |
| Prerendered HTML | Yes | Yes |
| Requires Next.js server | Deployment-dependent; commonly yes | No |
| Request-time Server Components | Supported in normal server deployment | Not supported |
| Server-side Route Handlers | Supported | Not supported as runtime endpoints |
| Client-side interactivity | Supported | Supported |

Static Export is useful when the application can operate entirely from static assets and client-side functionality.

# 🗁 Forcing Static Rendering

Next.js provides route segment configuration options that can influence rendering behavior.

For example:

```tsx
// app/about/page.tsx

export const dynamic = "force-static";

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
    </main>
  );
}
```

`force-static` opts the route into static behavior.

However, forcing static behavior should be done carefully.

Do not use it when the page genuinely depends on request-specific information or must display personalized data.

Prefer understanding the route's data dependencies and configuring caching intentionally.

# 🗁 Common Mistakes

**Assuming every Server Component is static**

Server Components execute on the server, but routes can still be dynamically rendered.

**Assuming cached data guarantees a static route**

Data caching and route rendering are separate concepts.

**Using Static Rendering for personalized dashboards**

Shared static output must not expose one user's private information to another user.

**Forgetting revalidation**

Static content that changes frequently needs an appropriate update strategy.

**Misunderstanding generateStaticParams**

This function defines parameter values to generate during prerendering. It does not automatically generate every possible dynamic route.

**Confusing Static Rendering with Static Export**

Static Rendering can run within a normal Next.js server deployment. Static Export removes the need for a Next.js server at runtime.

**Ignoring Client Component hydration**

A statically rendered page can still require browser JavaScript to activate interactive components.

# 🗁 Practical Exercises

**Exercise: Static landing page**

Create a landing page containing a hero section, features, and footer.

Inspect the generated build output.

**Exercise: Documentation website**

Build several documentation pages using Server Components.

**Exercise: Static API data**

Fetch public content during prerendering and display it on a page.

**Exercise: Dynamic product routes**

Create `/products/[id]` and use `generateStaticParams()` to prerender selected product pages.

**Exercise: Revalidation**

Configure product data to revalidate after a specified interval.

**Exercise: Interactive static page**

Add a Client Component to a statically rendered page and test its hydration behavior.

**Exercise: Static export**

Configure `output: "export"` and build a simple static website.

Inspect the generated `out/` directory and test the exported application.

# 🗁 Key Takeaways

* Static Rendering generates route output ahead of incoming requests.
* Next.js can prerender eligible routes during the build process.
* Static output can be reused and distributed efficiently.
* Server Components are commonly used to build statically rendered pages.
* Static pages can fetch public data during prerendering.
* `generateStaticParams()` allows dynamic route parameters to be generated ahead of time.
* Revalidation allows cached content to be refreshed.
* Client Components can provide interactivity within statically rendered pages.
* Static Rendering and data caching are related but separate concepts.
* Static Rendering and Static Export are not the same.
* Static Rendering is particularly effective for documentation, blogs, marketing websites, and public content.
