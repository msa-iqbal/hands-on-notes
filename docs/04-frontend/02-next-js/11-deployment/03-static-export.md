# Next.js Static Export

Static export is a deployment approach that generates a Next.js application as static HTML, CSS, JavaScript, and other assets that can be hosted by a static web server or hosting platform.

Instead of requiring a running Next.js server to process every request, the application generates its output during the build process.

Static export is useful for applications that can operate without request-time server execution.

Common use cases include:

* Documentation websites.
* Personal portfolios.
* Company websites.
* Marketing websites.
* Blogs with pre-generated content.
* Product landing pages.
* Static educational resources.

Next.js supports static export through the `output: "export"` configuration option.

# 🗁 Understanding Static Export

In a traditional Next.js deployment, the application can use a Node.js server to process requests, execute Server Components, and handle dynamic operations.

With static export, eligible routes are generated during the build.

**Traditional server deployment:**

```text
User Request
     |
     v
Next.js Server
     |
     v
Route Processing
     |
     v
Data Retrieval
     |
     v
HTML Response
     |
     v
Browser
```

**Static export deployment:**

```text
Next.js Application
       |
       v
npm run build
       |
       v
Static Generation
       |
       v
out/ Directory
       |
       v
Static Hosting
       |
       v
Browser
```

The generated files can be served by platforms such as static hosting providers, object storage services, or a web server such as Nginx.

# 🗁 Configuring Static Export

Open `next.config.ts` and configure the output mode.

```tsx
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
};

export default nextConfig;
```

This tells Next.js to generate a static export during the production build.

Run:

```bash
npm run build
```

After a successful build, Next.js generates an `out/` directory.

Example structure:

```text
my-next-app/
├── app/
├── components/
├── public/
├── out/
│   ├── index.html
│   ├── 404.html
│   ├── about.html
│   ├── _next/
│   └── ...
├── next.config.ts
└── package.json
```

The exact generated files depend on the routes and configuration of the application.

The `out/` directory contains the deployable static output.

# 🗁 Creating a Static Page

A basic Server Component can be statically generated.

```tsx
// app/page.tsx

export default function HomePage() {
  return (
    <main>
      <h1>Welcome to My Website</h1>
      <p>This page is generated during the build.</p>
    </main>
  );
}
```

Build the application:

```bash
npm run build
```

Next.js generates the page as static output.

The resulting HTML can be served without running a Next.js application server.

# 🗁 Static Generation with Data Fetching

Static export supports fetching data during the build process.

For example:

```tsx
// app/blog/page.tsx

interface Article {
  id: number;
  title: string;
}

async function getArticles(): Promise<Article[]> {
  const response = await fetch(
    "https://api.example.com/articles"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch articles");
  }

  return response.json();
}

export default async function BlogPage() {
  const articles = await getArticles();

  return (
    <main>
      <h1>Blog Articles</h1>

      <ul>
        {articles.map((article) => (
          <li key={article.id}>
            {article.title}
          </li>
        ))}
      </ul>
    </main>
  );
}
```

During the build, Next.js can execute this Server Component and generate its HTML using the retrieved data.

Important considerations:

* The required data must be available during the build.
* The generated page contains the output produced at build time.
* Updating the external API does not automatically regenerate the exported page.
* A new build and deployment are needed to publish updated generated content.

# 🗁 Dynamic Routes in Static Export

Dynamic routes can be exported when their paths are known during the build.

For example:

```text
app/
└── products/
    └── [id]/
        └── page.tsx
```

The application needs to provide the paths that should be generated.

Use `generateStaticParams()`:

```tsx
// app/products/[id]/page.tsx

interface Product {
  id: string;
  name: string;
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

export async function generateStaticParams() {
  const products = await getProducts();

  return products.map((product) => ({
    id: product.id,
  }));
}

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  const response = await fetch(
    `https://api.example.com/products/${id}`
  );

  if (!response.ok) {
    throw new Error("Failed to fetch product");
  }

  const product: Product = await response.json();

  return (
    <main>
      <h1>{product.name}</h1>
      <p>Product ID: {product.id}</p>
    </main>
  );
}
```

During the build:

* `generateStaticParams()` retrieves the available product identifiers.
* Next.js generates a page for each returned identifier.
* Each page is included in the static export.

For example:

```text
/products/101
/products/102
/products/103
```

Only the paths generated during the build are available as exported pages.

In static export, dynamic parameters cannot be generated on demand by a Next.js server.

# 🗁 Client-side Interactivity

Static export does not mean that an application must be completely non-interactive.

Client Components can still use React state, event handlers, and browser APIs.

For example:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <section>
      <h2>Counter</h2>

      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </section>
  );
}
```

Next.js can generate the initial HTML for this component during the build.

The browser then downloads the required JavaScript and hydrates the Client Component to enable interaction.

Static export supports client-side application behavior, provided that required operations do not depend on a Next.js server at request time.

# 🗁 Client-side Data Fetching

An exported application can retrieve data from external APIs directly in the browser.

For example:

```tsx
"use client";

import { useEffect, useState } from "react";

interface Product {
  id: number;
  name: string;
}

export default function Products() {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function loadProducts() {
      try {
        const response = await fetch(
          "https://api.example.com/products"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch products");
        }

        const data: Product[] = await response.json();

        setProducts(data);
      } catch (error) {
        console.error(error);
      } finally {
        setLoading(false);
      }
    }

    loadProducts();
  }, []);

  if (loading) {
    return <p>Loading products...</p>;
  }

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

This approach allows an exported frontend to communicate with an independently deployed backend.

The external API must allow requests from the deployed website's origin through its CORS configuration when browser requests are used.

Private API credentials must never be embedded in the exported JavaScript.

# 🗁 Features Not Supported by Static Export

Static export does not provide the full Next.js server runtime.

Features requiring request-time Next.js server execution cannot be used in the exported application.

Common limitations include:

| Feature | Static Export |
| --- | --- |
| Static pages | Supported |
| `generateStaticParams()` | Supported |
| Client Components | Supported |
| React state and event handlers | Supported |
| Client-side API requests | Supported |
| Server Components | Supported during build generation |
| Request-time Server Components | Not supported |
| Route Handlers | Not supported as runtime API endpoints |
| Server Actions | Not supported |
| Middleware / Proxy | Not supported |
| Request-time redirects | Not supported |
| Request-time rewrites | Not supported |
| Dynamic request headers | Not supported |
| Request-specific cookies | Not supported |
| ISR through a Next.js server | Not supported |
| On-demand revalidation | Not supported |
| Default dynamic image optimization | Not supported |

Some capabilities can be implemented using external services or hosting-platform features, but they are not provided by the static Next.js runtime itself.

# 🗁 Image Optimization in Static Export

The default Next.js Image Optimization API requires a running Next.js server.

Static export does not provide that runtime image optimization endpoint.

A common solution is to use unoptimized images:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
  images: {
    unoptimized: true,
  },
};

export default nextConfig;
```

You can then use the Next.js Image component:

```tsx
import Image from "next/image";

export default function ProductImage() {
  return (
    <Image
      src="/images/product.jpg"
      alt="Product"
      width={600}
      height={400}
    />
  );
}
```

The image is included as a static asset without using the built-in server-side optimization endpoint.

Alternatively, use an external image optimization service or a custom image loader.

# 🗁 Trailing Slash Configuration

Static hosting platforms often serve directories and files according to their own URL resolution rules.

Next.js provides the `trailingSlash` option.

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
  trailingSlash: true,
};

export default nextConfig;
```

With this configuration, a route such as:

```text
/about
```

is exported in a directory-style form:

```text
out/
└── about/
    └── index.html
```

Without this configuration, exported routes commonly use HTML files such as:

```text
out/
└── about.html
```

Choose the URL format supported by your hosting platform.

# 🗁 Exporting and Testing Locally

After running:

```bash
npm run build
```

Next.js generates the `out/` directory.

You can test the exported files using a static server.

One option is the `serve` package:

```bash
npx serve out
```

The terminal displays the local address where the static website is available.

Open it in a browser and verify:

* The homepage loads.
* Internal navigation works.
* Dynamic routes generated during the build load correctly.
* Images and fonts are available.
* Client-side interactions work.
* External API requests succeed.
* Browser console errors are resolved.
* Refreshing nested routes works correctly.

A static server is important for testing because opening an HTML file directly through the `file://` protocol does not accurately represent a deployed website.

# 🗁 Deploying Static Export

The generated `out/` directory can be deployed to a static hosting provider.

Typical deployment workflow:

```text
Source Code
    |
    v
Install Dependencies
    |
    v
npm run build
    |
    v
Generate out/
    |
    v
Upload Static Files
    |
    v
Static Hosting Provider
    |
    v
Website Available
```

The deployment platform needs to serve the contents of `out/` as the website root.

Examples of hosting options include:

* Cloudflare Pages.
* GitHub Pages.
* Netlify.
* Vercel static deployments.
* Amazon S3 with CloudFront.
* Nginx.
* Apache HTTP Server.

The platform must be configured to handle the exported URL structure and missing-page behavior correctly.

# 🗁 Deployment with Nginx

A basic Nginx configuration can serve the exported files.

Example:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/my-next-app;
    index index.html;

    location / {
        try_files $uri $uri.html $uri/ =404;
    }
}
```

Copy the exported files into the configured document root:

```bash
cp -r out/* /var/www/my-next-app/
```

The exact Nginx configuration may need adjustments for trailing slashes, asset paths, redirects, and custom error pages.

# 🗁 Handling 404 Pages

You can create a custom not-found page:

```tsx
// app/not-found.tsx

export default function NotFound() {
  return (
    <main>
      <h1>404 - Page Not Found</h1>
      <p>The requested page does not exist.</p>
    </main>
  );
}
```

Next.js can generate a static `404.html` page as part of the export.

The hosting provider must be configured to serve that file for missing routes.

Static hosting providers may have different rules for custom error pages and fallback routing.

# 🗁 Static Export vs Server Deployment

| Feature | Static Export | Server Deployment |
| --- | --- | --- |
| Hosting | Static file server | Next.js-compatible runtime |
| Request-time rendering | No | Yes |
| Server Components | Build-time generation | Build-time and request-time where applicable |
| Server Actions | No | Supported |
| Route Handlers | No runtime handlers | Supported |
| Middleware / Proxy | No | Supported |
| On-demand revalidation | No | Supported with appropriate cache support |
| Client interactivity | Supported | Supported |
| Hosting complexity | Often simpler | Requires server runtime or platform support |
| Dynamic user-specific pages | Usually through external APIs | Can be handled server-side |

Static export is ideal for content that can be generated ahead of time.

Server deployment is more appropriate when the application depends on request-specific server functionality.

# 🗁 Common Static Export Mistakes

**Forgetting `output: "export"`**

Without the configuration, Next.js does not generate the intended static export.

**Using unsupported server features**

Server Actions, runtime Route Handlers, and request-time rendering require server execution.

**Assuming dynamic routes are generated automatically**

Dynamic routes must have their paths provided through `generateStaticParams()`.

**Expecting automatic data updates**

Generated pages do not automatically refresh when external data changes.

**Using default image optimization**

The default image optimization endpoint requires a Next.js server.

**Ignoring CORS**

Browser requests to external APIs may fail if the API does not allow the deployed website's origin.

**Exposing API secrets**

Private credentials must not be included in client-side JavaScript.

**Incorrect hosting configuration**

Nested routes, asset paths, and 404 handling must match the exported output.

# 🗁 Best Practices

* Use static export for applications that do not require request-time Next.js server features.
* Keep build-time data sources reliable.
* Use `generateStaticParams()` for dynamic routes.
* Move request-time API operations to an external backend when necessary.
* Use client-side fetching for appropriate dynamic data.
* Keep private credentials on the server or in secure backend infrastructure.
* Configure image optimization appropriately.
* Test the generated `out/` directory locally.
* Configure hosting for the exported URL structure.
* Automate static builds and deployments through CI/CD.
* Regenerate and redeploy pages when build-time content changes.

# 🗁 Practical Exercises

**Exercise: Create a Static Website**

* Create a new Next.js application.
* Configure `output: "export"`.
* Create a homepage and an about page.
* Run `npm run build`.
* Inspect the generated `out/` directory.

**Exercise: Export Dynamic Routes**

* Create a `products/[id]` route.
* Implement `generateStaticParams()`.
* Generate several product pages.
* Verify that each page exists in the export.

**Exercise: Add Client-side Interactivity**

* Create a Client Component with `useState`.
* Add a counter and interactive buttons.
* Build the application.
* Test the exported website.

**Exercise: Implement External API Fetching**

* Connect the frontend to a public API.
* Fetch data inside a Client Component.
* Implement loading and error states.
* Verify CORS behavior.

**Exercise: Deploy with Nginx**

* Generate a static export.
* Install Nginx on a test server.
* Copy the `out/` contents into the document root.
* Configure route resolution.
* Test nested routes and 404 behavior.

# 🗁 Key Takeaways

* Static export generates HTML, CSS, JavaScript, and assets during the build.
* Configure it using `output: "export"`.
* The generated website is stored in the `out/` directory.
* Static output can be deployed to a static hosting provider.
* Server Components can participate in build-time generation.
* Dynamic routes require `generateStaticParams()`.
* Client Components and browser-side interactivity remain supported.
* Request-time Next.js server features are unavailable.
* Default Next.js image optimization requires a server and must be replaced or disabled.
* External APIs can provide dynamic data to exported applications.
* Hosting configuration must correctly handle routes, assets, and 404 pages.
* Static export is a good choice when the application can be generated ahead of time.
