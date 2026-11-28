# Next.js Performance Fundamentals

Performance is an essential part of building production-ready Next.js applications.

A fast application improves user experience, reduces unnecessary resource consumption, and helps users interact with content efficiently.

Next.js provides several built-in performance features, including:

* Server Components.
* Automatic code splitting.
* Streaming and Suspense.
* Image optimization.
* Font optimization.
* Caching and revalidation.
* Prefetching and client-side navigation.
* Production build optimizations.

Understanding these features helps you identify performance problems and choose the right optimization techniques.

# 🗁 What Is Web Performance?

Web performance describes how quickly and efficiently a website loads, responds to user interactions, and displays useful content.

Performance involves several dimensions:

| Dimension | Description |
| --- | --- |
| Loading performance | How quickly content appears |
| Interactivity | How quickly users can interact with the application |
| Responsiveness | How quickly the interface responds to user actions |
| Rendering performance | How efficiently the browser updates the interface |
| Network performance | How efficiently resources are transferred |
| Runtime performance | How efficiently JavaScript executes |
| Resource efficiency | How effectively CPU, memory, and bandwidth are used |

A website can load quickly but still feel slow if its interactions are delayed.

Therefore, performance optimization must consider the complete user experience.

# 🗁 Core Web Vitals

Core Web Vitals are Google's user-experience metrics for evaluating important aspects of web performance.

The current Core Web Vitals include:

* Largest Contentful Paint (LCP).
* Interaction to Next Paint (INP).
* Cumulative Layout Shift (CLS).

**Largest Contentful Paint (LCP)**

LCP measures when the largest visible content element in the viewport finishes rendering.

It commonly measures a large image, video poster, or text block.

<text></text>

| LCP | Assessment |
| --- | --- |
| 2.5 seconds or less | Good |
| More than 2.5 and up to 4 seconds | Needs improvement |
| More than 4 seconds | Poor |

Common causes of poor LCP:

* Slow server response.
* Large unoptimized images.
* Render-blocking resources.
* Slow font loading.
* Delayed loading of important content.

Optimization techniques:

* Improve server response time.
* Optimize the LCP image.
* Avoid lazy-loading the primary above-the-fold image.
* Use appropriate image dimensions and formats.
* Reduce unnecessary render-blocking resources.
* Stream content when appropriate.

**Interaction to Next Paint (INP)**

INP measures the responsiveness of a page by evaluating interaction latency throughout a user's visit.

It considers interactions such as:

* Clicking buttons.
* Selecting menu items.
* Typing into inputs.
* Opening dialogs.
* Changing interface controls.

| INP | Assessment |
| --- | --- |
| 200 milliseconds or less | Good |
| More than 200 and up to 500 milliseconds | Needs improvement |
| More than 500 milliseconds | Poor |

Common causes of poor INP:

* Long-running JavaScript tasks.
* Expensive event handlers.
* Excessive React rendering.
* Large client-side dependencies.
* Blocking synchronous operations.

Optimization techniques:

* Reduce unnecessary JavaScript.
* Split expensive work into smaller tasks.
* Avoid unnecessary state updates.
* Optimize event handlers.
* Keep Client Components focused.
* Move suitable computation to the server.

**Cumulative Layout Shift (CLS)**

CLS measures unexpected visual layout movement during a page's lifetime.

For example, an image loading without reserved space may push surrounding content downward.

| CLS | Assessment |
| --- | --- |
| 0.1 or less | Good |
| More than 0.1 and up to 0.25 | Needs improvement |
| More than 0.25 | Poor |

Common causes:

* Images without dimensions.
* Dynamically inserted content.
* Late-loading advertisements.
* Font swapping that changes layout.
* Components that change size unexpectedly.

Optimization techniques:

* Define image dimensions.
* Reserve space for dynamic content.
* Use appropriate font loading strategies.
* Avoid inserting content above existing content unexpectedly.
* Use stable component layouts.

# 🗁 Core Web Vitals Summary

| Metric | Measures | Good target |
| --- | --- | --- |
| LCP | Loading | ≤ 2.5 seconds |
| INP | Responsiveness | ≤ 200 ms |
| CLS | Visual stability | ≤ 0.1 |

These targets are evaluated at the 75th percentile of page visits, separately for mobile and desktop.

A good performance strategy should optimize all three metrics rather than focusing exclusively on page loading time.

# 🗁 Next.js Performance Architecture

Next.js combines server-side and client-side capabilities to reduce unnecessary browser work.

A typical architecture looks like this:

```text
              Next.js Application
                      |
          +-----------+-----------+
          |                       |
          v                       v
    Server Components       Client Components
          |                       |
          v                       v
    Server Rendering        Browser JavaScript
          |                       |
          v                       v
    Data Access             User Interactions
          |                       |
          v                       v
    HTML and RSC Payload    Interactive UI
          |                       |
          +-----------+-----------+
                      |
                      v
                  Browser
```

Important performance advantages include:

* Server Components can access data without shipping their implementation to the browser.
* Client Components provide interactivity where needed.
* Route-based code splitting reduces the amount of JavaScript loaded initially.
* Streaming allows parts of a page to become available independently.
* Image and font optimization improve resource delivery.
* Caching can reduce repeated work when configured appropriately.

The goal is not to eliminate Client Components but to use them where browser-side interaction is necessary.

# 🗁 Server Components and Performance

Server Components execute on the server and do not send their component implementation as client-side JavaScript.

They are useful for:

* Fetching data.
* Rendering static content.
* Accessing server-side resources.
* Processing information before sending it to the browser.
* Keeping server-only dependencies out of the client bundle.

Example:

```tsx
import { db } from "@/lib/db";

export default async function ProductsPage() {
  const products = await db.product.findMany({
    select: {
      id: true,
      name: true,
      price: true,
    },
  });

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

The database query executes on the server.

The browser receives the rendered output and the necessary React Server Component payload.

Server Components do not automatically make every page fast. Expensive queries, slow APIs, and excessive server computation can still cause poor performance.

# 🗁 Client Components and Performance

Client Components are required for browser-side interactivity.

Examples include:

* Interactive forms.
* Dropdown menus.
* Modals.
* Tabs.
* Drag-and-drop interfaces.
* Browser APIs.
* Local interactive state.

Example:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button
      onClick={() => setCount((value) => value + 1)}
    >
      Count: {count}
    </button>
  );
}
```

Client Components introduce JavaScript that must be downloaded, parsed, and executed by the browser.

To improve performance:

* Keep Client Components small.
* Avoid unnecessarily placing `"use client"` in root layouts.
* Keep static content in Server Components.
* Pass server-rendered content into Client Components when appropriate.
* Avoid importing large libraries unnecessarily.
* Use lazy loading for expensive interactive features.

Remember that Client Components can still be prerendered into HTML during initial rendering. They are not exclusively browser-rendered components.

# 🗁 JavaScript Bundle Size

A JavaScript bundle is the collection of JavaScript files delivered to the browser.

Large bundles can increase:

* Download time.
* JavaScript parsing time.
* Compilation time.
* Execution time.
* Memory consumption.
* Interaction latency.

Example of importing an entire utility library:

```tsx
"use client";

import _ from "lodash";

export default function Search() {
  const items = _.uniq([
    "React",
    "Next.js",
    "React",
  ]);

  return <p>{items.join(", ")}</p>;
}
```

If the application only needs one utility, importing a narrowly scoped function may reduce the amount of code included.

For example:

```tsx
"use client";

import uniq from "lodash/uniq";

export default function Search() {
  const items = uniq([
    "React",
    "Next.js",
    "React",
  ]);

  return <p>{items.join(", ")}</p>;
}
```

The actual bundle impact depends on the library's module format, tree-shaking support, and build configuration.

Use bundle analysis to identify what is actually being shipped instead of assuming an import is expensive.

# 🗁 Code Splitting

Code splitting divides application JavaScript into smaller chunks.

Instead of downloading every feature immediately, the application can load code when it becomes necessary.

Next.js automatically performs route-based code splitting.

For example:

```text
Application
    |
    +-- Home Route Chunk
    |
    +-- Dashboard Route Chunk
    |
    +-- Settings Route Chunk
    |
    +-- Reports Route Chunk
```

A user visiting the home page does not necessarily need the JavaScript required by every other route.

Code splitting can also be applied to individual components and libraries.

# 🗁 Dynamic Imports

Dynamic imports allow components or modules to be loaded on demand.

Next.js provides `next/dynamic` for dynamically importing components.

Example:

```tsx
"use client";

import dynamic from "next/dynamic";

const Chart = dynamic(
  () => import("./Chart"),
  {
    loading: () => <p>Loading chart...</p>,
  }
);

export default function Dashboard() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Chart />
    </main>
  );
}
```

This is useful for expensive components that do not need to be included in the initial JavaScript bundle.

Examples:

* Analytics charts.
* Rich text editors.
* Interactive maps.
* Code editors.
* Complex visualization libraries.

For components that depend on browser-only APIs and cannot render on the server, use `ssr: false` from a Client Component context.

```tsx
"use client";

import dynamic from "next/dynamic";

const BrowserOnlyMap = dynamic(
  () => import("./BrowserOnlyMap"),
  {
    ssr: false,
    loading: () => <p>Loading map...</p>,
  }
);
```

The `ssr: false` option must be used in a Client Component context, not directly in a Server Component.

# 🗁 Image Optimization

Images often account for a significant portion of a page's transferred data.

Large images can increase loading time and negatively affect LCP.

Next.js provides the `Image` component from `next/image`.

Example:

```tsx
import Image from "next/image";

export default function ProductCard() {
  return (
    <article>
      <Image
        src="/products/laptop.webp"
        alt="Laptop computer"
        width={600}
        height={400}
      />

      <h2>Laptop</h2>
    </article>
  );
}
```

Benefits include:

* Appropriate image sizing.
* Modern image formats when supported by the configured optimizer.
* Responsive image delivery.
* Lazy loading by default for eligible images.
* Better layout stability when dimensions are supplied.

For a prominent above-the-fold image, configure priority loading appropriately using the API supported by your Next.js version. In newer versions, the `preload` prop is available for images that should be preloaded.

Do not lazy-load the primary LCP image.

# 🗁 Font Optimization

External font requests can affect rendering and visual stability.

Next.js provides `next/font` to optimize font loading.

Example:

```tsx
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
});

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body className={inter.className}>
        {children}
      </body>
    </html>
  );
}
```

Benefits include:

* Font optimization during the build.
* Self-hosting of Google Fonts in the generated application.
* Reduced dependence on external font requests at runtime.
* Better control over font loading behavior.

For local fonts, use `next/font/local`.

# 🗁 Caching and Performance

Caching stores reusable data or resources so that they do not need to be regenerated or retrieved every time.

Next.js applications can use multiple caching layers.

| Cache | Purpose |
| --- | --- |
| Request memoization | Reuse matching requests within a render |
| Data Cache | Reuse cached server-side data when configured |
| Full Route Cache | Reuse prerendered route output when eligible |
| Router Cache | Reuse route segments on the client |
| CDN cache | Serve eligible resources from edge infrastructure |
| Browser cache | Reuse static resources in the browser |

Caching behavior depends on the Next.js version, rendering mode, and configuration.

For example, in Next.js 15 and later, `fetch` requests are not cached by default unless caching is configured.

An explicitly cached request can look like this:

```tsx
const products = await fetch(
  "https://api.example.com/products",
  {
    cache: "force-cache",
  }
);
```

For data that changes frequently:

```tsx
const latestOrders = await fetch(
  "https://api.example.com/orders",
  {
    cache: "no-store",
  }
);
```

Choose caching behavior according to the freshness requirements of the data.

Incorrect caching can cause stale content or expose one user's data to another user if personalized data is cached without proper isolation.

# 🗁 Streaming and Suspense

Streaming allows the application to send parts of a page as they become ready.

Instead of waiting for every component to finish rendering, the application can display completed sections while slower sections are still loading.

Example:

```tsx
import { Suspense } from "react";

async function LatestPosts() {
  const response = await fetch(
    "https://api.example.com/posts",
    {
      cache: "no-store",
    }
  );

  const posts = await response.json();

  return (
    <ul>
      {posts.map((post: { id: string; title: string }) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}

export default function BlogPage() {
  return (
    <main>
      <h1>Latest Posts</h1>

      <Suspense fallback={<p>Loading posts...</p>}>
        <LatestPosts />
      </Suspense>
    </main>
  );
}
```

Streaming can improve perceived loading performance by allowing users to see useful content earlier.

It does not necessarily reduce the total time required to complete all server operations.

# 🗁 Rendering Performance

Rendering performance describes how efficiently React and the browser update the interface.

Common performance problems include:

* Unnecessary component rendering.
* Expensive calculations.
* Large component trees.
* Excessive state updates.
* Expensive DOM operations.
* Poorly structured list rendering.

React provides optimization tools such as:

* `memo`.
* `useMemo`.
* `useCallback`.
* `useTransition`.
* `useDeferredValue`.

Example using `memo`:

```tsx
import { memo } from "react";

type ProductProps = {
  name: string;
  price: number;
};

const ProductCard = memo(function ProductCard({
  name,
  price,
}: ProductProps) {
  return (
    <article>
      <h2>{name}</h2>
      <p>${price}</p>
    </article>
  );
});

export default ProductCard;
```

`memo` can skip rendering when props have not changed, subject to React's comparison behavior and other rendering conditions.

Avoid adding memoization everywhere. Measure performance first and optimize components that actually cause problems.

# 🗁 Database and API Performance

Frontend performance depends heavily on backend response times.

Slow database queries or external APIs can delay page rendering.

Common problems include:

* N+1 queries.
* Missing database indexes.
* Fetching unnecessary columns.
* Large API responses.
* Sequential requests that could run in parallel.
* Repeated requests for the same information.

Example of sequential data fetching:

```tsx
const user = await getUser();
const orders = await getOrders(user.id);
const notifications = await getNotifications(user.id);
```

If the three operations are independent, they can run concurrently:

```tsx
const [user, orders, notifications] =
  await Promise.all([
    getUser(),
    getOrders(),
    getNotifications(),
  ]);
```

Use parallel requests only when their dependencies allow it.

For example, if fetching orders requires the user ID, that dependency must be resolved first.

Database optimization should include query analysis, appropriate indexing, pagination, and selecting only the required fields.

# 🗁 Performance Monitoring

Performance optimization should be based on measurement rather than assumptions.

Useful tools include:

| Tool | Purpose |
| --- | --- |
| Chrome DevTools | Inspect network, rendering, and JavaScript execution |
| Lighthouse | Audit performance and other quality metrics |
| PageSpeed Insights | Evaluate field and laboratory performance |
| Web Vitals | Measure real-user performance metrics |
| React Developer Tools | Inspect React component behavior |
| Next.js Bundle Analyzer | Inspect JavaScript bundle composition |
| Application monitoring | Track production performance and errors |

Important areas to monitor:

* LCP.
* INP.
* CLS.
* Time to First Byte (TTFB).
* JavaScript bundle size.
* API response time.
* Database query duration.
* Client-side runtime errors.

Laboratory measurements help reproduce problems in controlled environments.

Field measurements show how actual users experience the application under different devices, networks, and conditions.

Both are useful for performance engineering.

# 🗁 Production Performance Checklist

Before deploying a Next.js application:

* Use Server Components where appropriate.
* Keep Client Components focused.
* Review JavaScript bundle size.
* Remove unused dependencies.
* Optimize images.
* Use optimized fonts.
* Configure caching according to data requirements.
* Avoid unnecessary network requests.
* Optimize database queries.
* Use pagination for large datasets.
* Add loading states for asynchronous content.
* Measure Core Web Vitals.
* Test on mobile devices.
* Test under slower network conditions.
* Run a production build.
* Monitor performance after deployment.

# 🗁 Practical Exercises

**Exercise: Measure application performance**

* Create a simple Next.js application.
* Run it in development mode.
* Run a Lighthouse audit.
* Record LCP, INP, and CLS where available.
* Build and run the production version.
* Compare the results.

**Exercise: Optimize a page**

* Create a page with multiple images.
* Replace standard image elements with `next/image` where appropriate.
* Optimize image dimensions.
* Configure font optimization.
* Compare loading behavior.

**Exercise: Reduce JavaScript**

* Create a page with a large interactive component.
* Move static content into Server Components.
* Dynamically import the interactive component.
* Inspect the generated JavaScript chunks.
* Compare bundle sizes.

**Exercise: Improve data fetching**

* Create multiple independent data requests.
* Compare sequential and parallel fetching.
* Add caching where appropriate.
* Implement pagination.
* Measure response times.

**Exercise: Monitor Core Web Vitals**

* Run Lighthouse.
* Inspect LCP and CLS issues.
* Profile JavaScript interactions.
* Identify a slow interaction affecting INP.
* Apply an optimization.
* Measure again.

# 🗁 Key Takeaways

* Performance includes loading, responsiveness, rendering, and visual stability.
* Core Web Vitals measure important real-world user experiences.
* Server Components can reduce client-side JavaScript requirements.
* Client Components should be used where browser interactivity is necessary.
* Code splitting reduces unnecessary JavaScript loading.
* Dynamic imports help defer expensive components.
* Image and font optimization improve resource delivery.
* Caching reduces repeated work when configured correctly.
* Streaming can improve perceived loading performance.
* Database and API performance directly affect frontend responsiveness.
* Performance optimization should be guided by measurement.
* Production performance must be monitored continuously.
