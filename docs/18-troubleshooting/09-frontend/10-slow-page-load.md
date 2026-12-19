# Frontend Slow Page Load

Frontend slow page load occurs when a web application takes longer than expected to display its content, become interactive, or complete important user interactions.

A page may eventually load successfully but still provide a poor user experience because users must wait for:

* HTML document delivery.
* JavaScript and CSS downloads.
* Application initialization.
* API responses.
* Image and font loading.
* Component rendering.
* Hydration.
* Third-party scripts.
* Client-side navigation.
* User interaction readiness.

Slow page loading can affect the entire application or specific routes, components, devices, browsers, or network conditions.

Common symptoms include:

* White screen or loading spinner for an extended period.
* Main content appears several seconds after navigation.
* Images load slowly or appear progressively.
* Navigation becomes unresponsive.
* Buttons respond slowly.
* Page scrolling becomes sluggish.
* Large JavaScript bundles delay rendering.
* API requests remain pending.
* Application works quickly in development but slowly in production.
* Initial page load is slow, but subsequent navigation is fast.
* Mobile devices experience significantly worse performance.
* Browser CPU or memory usage becomes unusually high.

Frontend performance is influenced by several layers:

| Layer | Potential problem |
|---|---|
| Network | High latency, packet loss, slow connection |
| Server | Slow HTML response or backend processing |
| Assets | Large JavaScript, CSS, images, and fonts |
| JavaScript | Expensive execution and excessive initialization |
| Rendering | Large DOM, layout recalculation, repainting |
| API | Slow requests, excessive requests, large responses |
| Caching | Missing or ineffective browser/CDN caching |
| Third-party services | Slow analytics, advertisements, external scripts |
| Framework | Excessive hydration or unnecessary component rendering |
| Infrastructure | CPU, memory, disk, or network limitations |

The objective is to identify which part of the page-loading process consumes the most time and optimize that specific bottleneck.

# 🗁 Understand the Page Loading Lifecycle

A browser performs several operations before a frontend application becomes usable.

```mermaid
flowchart TD
    A["User Opens a Page"] --> B["DNS Resolution"]
    B --> C["Connection Establishment"]
    C --> D["TLS Negotiation"]
    D --> E["HTML Request"]
    E --> F["HTML Response"]
    F --> G["Parse HTML"]
    G --> H["Discover CSS and JavaScript"]
    H --> I["Download Assets"]
    I --> J["Parse and Execute JavaScript"]
    J --> K["Render Application"]
    K --> L["Load Images and Additional Resources"]
    L --> M["Application Becomes Interactive"]
```

Not every resource loads sequentially. Browsers perform many operations concurrently and may prioritize resources differently.

A delay at any stage can affect perceived loading speed.

For example:

* Slow DNS resolution delays connection establishment.
* High server response time delays HTML delivery.
* Large CSS files can delay rendering.
* Large JavaScript files can delay application initialization.
* Expensive JavaScript execution can block the main thread.
* Slow API responses can delay data-dependent components.
* Large images can delay visual completion.
* Excessive hydration can delay interactivity.

# 🗁 Start with Browser Developer Tools

Browser Developer Tools provide the primary diagnostics for frontend performance problems.

Open Developer Tools:

```text
F12
```

Or:

```text
Ctrl + Shift + I
```

Use these tabs:

**Network**

Inspect:

* Request duration.
* Time to first byte.
* DNS lookup time.
* Connection time.
* TLS negotiation.
* Download time.
* Resource size.
* Request count.
* Failed requests.
* Waterfall dependencies.
* Cache status.

**Performance**

Inspect:

* Main-thread activity.
* Long tasks.
* JavaScript execution.
* Layout recalculation.
* Painting.
* Rendering.
* Event handling.
* Frame rate.

**Lighthouse**

Inspect:

* Performance score.
* Core Web Vitals.
* Opportunities.
* Diagnostics.
* Accessibility and best-practice issues that may affect implementation quality.

**Elements**

Inspect:

* DOM size.
* Deeply nested elements.
* Expensive layout structures.
* Large component trees.

**Application**

Inspect:

* Browser cache.
* Service workers.
* Cache Storage.
* Local storage.
* Session storage.

Start with a repeatable test:

1. Open a fresh browser tab.
2. Open Developer Tools.
3. Select Network.
4. Enable Disable cache while Developer Tools is open.
5. Select an appropriate network throttling profile.
6. Reload the page.
7. Inspect the request waterfall.
8. Record the slowest requests and largest resources.

Use a separate test without cache disabling to understand real repeat-visit behavior.

# 🗁 Measure Frontend Performance

Do not optimize based only on subjective impressions.

Collect measurable performance data before making changes.

Important measurements include:

| Metric | Meaning |
|---|---|
| TTFB | Time to First Byte |
| FCP | First Contentful Paint |
| LCP | Largest Contentful Paint |
| CLS | Cumulative Layout Shift |
| INP | Interaction to Next Paint |
| TBT | Total Blocking Time |
| Speed Index | How quickly visible content is populated |
| Load Event | Time until the browser fires the load event |

Core Web Vitals use the following field-data thresholds:

| Metric | Good | Needs improvement | Poor |
|---|---:|---:|---:|
| LCP | 2.5 seconds or less | 2.5–4 seconds | More than 4 seconds |
| INP | 200 ms or less | 200–500 ms | More than 500 ms |
| CLS | 0.1 or less | 0.1–0.25 | More than 0.25 |

These thresholds are evaluated at the 75th percentile of real-user measurements, typically segmented by mobile and desktop.

# 🗁 Understand Time to First Byte

Time to First Byte measures how long it takes for the browser to receive the first byte of the main document response after navigation begins.

High TTFB may indicate:

* Slow DNS resolution.
* Slow connection establishment.
* Slow TLS negotiation.
* Backend processing delays.
* Database query delays.
* Server overload.
* CDN cache misses.
* Geographic distance from the server.

Inspect TTFB in the Network tab:

```text
Network → Select Document Request → Timing
```

Compare:

* DNS Lookup.
* Initial connection.
* SSL.
* Waiting for server response.
* Content download.

If most of the delay occurs while waiting for the server response, investigate backend and infrastructure performance rather than immediately changing frontend components.

# 🗁 Understand Largest Contentful Paint

Largest Contentful Paint measures when the largest visible content element in the viewport is rendered.

Typical LCP elements include:

* Hero images.
* Large headings.
* Main content images.
* Large text blocks.
* Promotional banners.

Common causes of poor LCP:

* Slow document response.
* Large hero images.
* Render-blocking CSS.
* Excessive JavaScript.
* Client-side rendering delays.
* Lazy-loading the main hero image.
* Slow font loading.

Use the Performance panel or a Lighthouse report to identify the LCP element.

Optimize the actual LCP resource rather than applying unrelated performance changes.

# 🗁 Understand Interaction to Next Paint

Interaction to Next Paint measures the responsiveness of a page to user interactions.

It considers the delay from an interaction until the next visual update is presented.

Common causes of poor INP:

* Long-running JavaScript.
* Expensive event handlers.
* Excessive React rendering.
* Large DOM updates.
* Synchronous calculations.
* Heavy third-party scripts.
* Main-thread congestion.

A page may display quickly but remain unresponsive because JavaScript blocks the main thread.

# 🗁 Understand Cumulative Layout Shift

Cumulative Layout Shift measures unexpected visual movement during a page's lifetime.

Common causes include:

* Images without dimensions.
* Dynamically inserted advertisements.
* Late-loading fonts.
* Content inserted above existing content.
* Elements changing dimensions after rendering.
* Asynchronous UI updates.

Reserve space for images and other content that loads asynchronously.

Example:

```html
<img
    src="/images/product.webp"
    alt="Product"
    width="800"
    height="600"
/>
```

For responsive layouts:

```css
.product-image {
    width: 100%;
    height: auto;
    aspect-ratio: 4 / 3;
    object-fit: cover;
}
```

# 🗁 Identify Slow Network Requests

A page may load slowly because one or more resources take too long to download.

Open:

```text
Developer Tools → Network
```

Sort requests by:

* Duration.
* Size.
* Time.
* Type.

Look for:

* Large JavaScript bundles.
* Large CSS files.
* High-resolution images.
* Slow API requests.
* Repeated requests.
* Third-party scripts.
* Failed requests.
* Resources without caching.

The Network waterfall helps identify dependencies and bottlenecks.

For example, a large API request may delay rendering even when JavaScript and CSS have loaded successfully.

# 🗁 Diagnose Slow API Responses

Frontend applications often depend on backend APIs for page content.

Slow API requests can delay:

* Dashboard rendering.
* Product lists.
* User profiles.
* Search results.
* Navigation menus.
* Reports.
* Authentication state.

Inspect API requests in the Network tab.

Check:

* Request URL.
* HTTP method.
* Response status.
* Waiting time.
* Download time.
* Response size.
* Request payload.
* Response payload.
* Repeated requests.

Example request:

```javascript
const response = await fetch("/api/products");

const products = await response.json();
```

If the request is slow, test the API independently.

```bash
curl -o /dev/null \
    -s \
    -w 'DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTTFB: %{time_starttransfer}s\nTotal: %{time_total}s\n' \
    https://example.com/api/products
```

Interpretation:

* High DNS time suggests DNS resolution problems.
* High connection time suggests connection establishment problems.
* High TTFB suggests server-side processing or upstream delay.
* High total time relative to TTFB suggests a slow or large response download.

If the API is slow independently of the browser, investigate backend processing, database queries, caching, and infrastructure.

# 🗁 Reduce Excessive API Requests

An application may send too many requests during initial loading.

Example:

```javascript
await fetch("/api/user");
await fetch("/api/settings");
await fetch("/api/notifications");
await fetch("/api/preferences");
```

If the requests are independent, execute them concurrently:

```javascript
const [
    user,
    settings,
    notifications,
    preferences
] = await Promise.all([
    fetch("/api/user").then(response => response.json()),
    fetch("/api/settings").then(response => response.json()),
    fetch("/api/notifications").then(response => response.json()),
    fetch("/api/preferences").then(response => response.json())
]);
```

`Promise.all()` rejects when any input promise rejects. If independent requests should succeed or fail separately, use `Promise.allSettled()`.

```javascript
const results = await Promise.allSettled([
    fetch("/api/user"),
    fetch("/api/settings"),
    fetch("/api/notifications")
]);
```

Other optimization techniques:

* Combine related API endpoints where appropriate.
* Avoid duplicate requests.
* Cache reusable responses.
* Debounce search requests.
* Cancel obsolete requests.
* Paginate large datasets.
* Fetch data only when required.
* Use background loading for noncritical content.

Do not combine unrelated endpoints merely to reduce request count if doing so creates a larger, slower, or less maintainable API.

# 🗁 Fix Sequential Data Fetching

Sequential API requests can increase total loading time when the requests do not depend on each other.

Problematic approach:

```javascript
const user = await fetch("/api/user")
    .then(response => response.json());

const settings = await fetch("/api/settings")
    .then(response => response.json());

const notifications = await fetch("/api/notifications")
    .then(response => response.json());
```

If each request takes 500 milliseconds, the total waiting time may approach 1.5 seconds.

Parallel approach:

```javascript
const [
    user,
    settings,
    notifications
] = await Promise.all([
    fetch("/api/user").then(response => response.json()),
    fetch("/api/settings").then(response => response.json()),
    fetch("/api/notifications").then(response => response.json())
]);
```

Independent requests can now execute concurrently.

Keep sequential requests when later requests genuinely depend on earlier results.

# 🗁 Optimize JavaScript Bundle Size

Large JavaScript bundles increase download, parsing, compilation, and execution time.

Inspect bundle size using the Network tab or a build analyzer.

Common causes:

* Importing entire libraries.
* Unused dependencies.
* Duplicate packages.
* Large charting libraries.
* Large date and utility libraries.
* Unnecessary polyfills.
* Heavy UI component libraries.
* Large application entry points.

Use selective imports where supported.

Avoid:

```javascript
import _ from "lodash";
```

Prefer:

```javascript
import debounce from "lodash/debounce";
```

The exact benefit depends on the library's module format and build configuration.

Other improvements:

* Remove unused dependencies.
* Use tree-shakable packages.
* Split large bundles.
* Avoid duplicate libraries.
* Analyze generated chunks.
* Keep dependencies updated where appropriate.
* Load noncritical functionality on demand.

# 🗁 Implement Code Splitting

Code splitting divides application JavaScript into smaller chunks that can be loaded when needed.

React example:

```jsx
import React, { Suspense } from "react";

const Dashboard = React.lazy(
    () => import("./pages/Dashboard")
);

function App() {
    return (
        <Suspense fallback={<p>Loading...</p>}>
            <Dashboard />
        </Suspense>
    );
}

export default App;
```

Instead of loading every page's code initially, the application can load the Dashboard chunk when required.

Potential benefits:

* Smaller initial JavaScript bundle.
* Faster initial loading.
* Reduced unused code.
* Better route-level loading.

Use code splitting for:

* Large pages.
* Admin panels.
* Reports.
* Charts.
* Editors.
* Rarely used features.
* Large third-party integrations.

Avoid excessive splitting that produces many tiny requests and unnecessary loading overhead.

# 🗁 Implement Route-Based Lazy Loading

Applications with many routes can load route components on demand.

Example:

```jsx
import React, { Suspense } from "react";
import {
    BrowserRouter,
    Routes,
    Route
} from "react-router-dom";

const Home = React.lazy(
    () => import("./pages/Home")
);

const Dashboard = React.lazy(
    () => import("./pages/Dashboard")
);

const Reports = React.lazy(
    () => import("./pages/Reports")
);

function App() {
    return (
        <BrowserRouter>
            <Suspense fallback={<p>Loading page...</p>}>
                <Routes>
                    <Route
                        path="/"
                        element={<Home />}
                    />

                    <Route
                        path="/dashboard"
                        element={<Dashboard />}
                    />

                    <Route
                        path="/reports"
                        element={<Reports />}
                    />
                </Routes>
            </Suspense>
        </BrowserRouter>
    );
}

export default App;
```

Verify that route chunks load successfully and that the fallback interface is visible while loading.

# 🗁 Optimize Image Loading

Images can consume a significant portion of frontend bandwidth.

Common problems:

* Oversized image files.
* Uncompressed images.
* Incorrect dimensions.
* High-resolution images on small screens.
* Loading below-the-fold images immediately.
* Missing image caching.
* Large background images.

Optimization techniques:

* Use WebP or AVIF where appropriate.
* Compress images.
* Generate responsive image sizes.
* Use `srcset` and `sizes`.
* Specify image dimensions.
* Lazy-load below-the-fold images.
* Preload the important LCP image when justified.

Example:

```html
<img
    src="/images/product-800.webp"
    srcset="
        /images/product-400.webp 400w,
        /images/product-800.webp 800w,
        /images/product-1200.webp 1200w
    "
    sizes="(max-width: 600px) 100vw, 50vw"
    width="800"
    height="600"
    loading="lazy"
    alt="Product"
/>
```

Do not lazy-load the primary above-the-fold LCP image.

For a critical hero image, consider:

```html
<img
    src="/images/hero.webp"
    width="1600"
    height="900"
    fetchpriority="high"
    alt="Hero"
/>
```

Use high fetch priority only for genuinely important resources.

# 🗁 Optimize Image Formats and Dimensions

Choose image dimensions according to actual display requirements.

For example, do not serve a 4000-pixel-wide original image to a card displayed at 300 pixels.

A responsive image pipeline should generate appropriate variants.

| Format | Typical use |
|---|---|
| AVIF | High-compression modern image delivery |
| WebP | Efficient web image delivery |
| JPEG | Photographs and broad compatibility |
| PNG | Transparency and lossless graphics |
| SVG | Logos, icons, and scalable vector graphics |

Use an image optimization service or build-time image processing where appropriate.

Measure actual file sizes and visual quality after conversion.

# 🗁 Optimize CSS Delivery

CSS can delay rendering when large or unnecessary stylesheets must be downloaded and processed.

Potential problems:

* Large global stylesheets.
* Unused CSS.
* Excessive CSS imports.
* Render-blocking stylesheets.
* Duplicate styles.
* Large UI framework styles.
* Expensive selectors.

Optimization techniques:

* Remove unused CSS.
* Split styles by route or feature where practical.
* Minify production CSS.
* Avoid unnecessary framework imports.
* Use critical CSS carefully.
* Reduce duplicated rules.
* Avoid excessive complex layout dependencies.

Example stylesheet:

```html
<link
    rel="stylesheet"
    href="/assets/app.css"
/>
```

Do not defer essential styles in a way that causes unstyled content or visual instability.

# 🗁 Reduce Render-Blocking Resources

Render-blocking resources can delay the browser from displaying meaningful content.

Common examples include:

* Blocking stylesheets.
* Synchronous JavaScript.
* Large scripts in the document head.

Use `defer` for scripts that should execute after HTML parsing:

```html
<script
    src="/assets/app.js"
    defer
></script>
```

Use `async` only when a script can execute independently of document order:

```html
<script
    src="https://example.com/analytics.js"
    async
></script>
```

For module scripts:

```html
<script
    type="module"
    src="/src/main.js"
></script>
```

Module scripts are deferred by default.

Choose loading behavior according to script dependencies and execution requirements.

# 🗁 Optimize Font Loading

Web fonts can delay text rendering or cause visual layout changes.

Common problems:

* Large font files.
* Too many font weights.
* Too many font families.
* External font requests.
* Missing font caching.
* Incorrect font display behavior.

Use only the required weights and subsets.

Example:

```css
@font-face {
    font-family: "Inter";
    src: url("/fonts/inter-regular.woff2")
        format("woff2");
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}
```

`font-display: swap` allows fallback text to appear while the custom font loads.

For critical fonts, preload only the necessary resource:

```html
<link
    rel="preload"
    href="/fonts/inter-regular.woff2"
    as="font"
    type="font/woff2"
    crossorigin
/>
```

Avoid preloading every font weight and variant.

# 🗁 Optimize React Component Rendering

Unnecessary component rendering can increase CPU usage and delay interaction.

Common causes:

* State updates at high levels of the component tree.
* Unstable object and function references.
* Expensive calculations during rendering.
* Large lists.
* Repeated context updates.
* Effects causing unnecessary state changes.
* Incorrect component dependencies.

Use React Developer Tools Profiler to identify expensive components.

Example:

```jsx
import React from "react";

const UserCard = React.memo(function UserCard({ user }) {
    return (
        <div>
            <h2>{user.name}</h2>
            <p>{user.email}</p>
        </div>
    );
});
```

`React.memo()` can reduce unnecessary rendering when props remain unchanged.

Use it selectively. It adds comparison overhead and does not solve expensive rendering caused by the component's own state or context updates.

# 🗁 Optimize Expensive Calculations

Expensive calculations inside component rendering can block the main thread.

Example:

```jsx
function ProductList({ products }) {
    const filteredProducts = products
        .filter(product => product.active)
        .sort((a, b) => a.price - b.price);

    return (
        <ul>
            {filteredProducts.map(product => (
                <li key={product.id}>
                    {product.name}
                </li>
            ))}
        </ul>
    );
}
```

If the calculation is expensive and the input changes infrequently, memoize the result:

```jsx
import { useMemo } from "react";

function ProductList({ products }) {
    const filteredProducts = useMemo(() => {
        return products
            .filter(product => product.active)
            .sort((a, b) => a.price - b.price);
    }, [products]);

    return (
        <ul>
            {filteredProducts.map(product => (
                <li key={product.id}>
                    {product.name}
                </li>
            ))}
        </ul>
    );
}
```

Memoization is not automatically beneficial for every calculation. Profile first and use it when it reduces meaningful work.

For very expensive CPU-bound operations, consider Web Workers so the browser main thread remains responsive.

# 🗁 Optimize Large Lists and Tables

Rendering thousands of elements can make a page slow.

Problematic approach:

```jsx
function UserList({ users }) {
    return (
        <div>
            {users.map(user => (
                <div key={user.id}>
                    {user.name}
                </div>
            ))}
        </div>
    );
}
```

If the list contains thousands of records, the browser must create and manage a large DOM tree.

Optimization techniques:

* Pagination.
* Infinite scrolling.
* Virtualization.
* Server-side filtering.
* Server-side sorting.
* Reduced initial dataset.
* Efficient row components.

Virtualization renders only the visible portion of a large list.

Common libraries include:

* `react-window`.
* `@tanstack/react-virtual`.

Choose an approach based on accessibility, row sizing, interaction requirements, and data volume.

# 🗁 Reduce DOM Size and Complexity

Large DOM trees increase the cost of style calculation, layout, and rendering.

Potential problems:

* Excessively nested components.
* Thousands of DOM nodes.
* Repeated hidden elements.
* Large tables.
* Complex selectors.
* Unnecessary wrapper elements.

Inspect the Elements tab and Lighthouse diagnostics.

Improve DOM efficiency by:

* Removing unused elements.
* Rendering only visible content.
* Virtualizing large collections.
* Simplifying component structure.
* Avoiding unnecessary nested wrappers.
* Reducing repeated layout changes.

Do not remove meaningful semantic elements simply to reduce DOM size.

# 🗁 Avoid Long Main-Thread Tasks

JavaScript execution can block the browser main thread.

A task lasting more than 50 milliseconds is considered a long task in browser performance diagnostics.

Common causes:

* Large JSON processing.
* Complex sorting and filtering.
* Heavy synchronous calculations.
* Large DOM updates.
* Third-party scripts.
* Excessive initialization.

Inspect the Performance panel for long tasks.

Possible improvements:

* Split work into smaller tasks.
* Use Web Workers for CPU-intensive operations.
* Defer noncritical processing.
* Reduce initial data volume.
* Avoid synchronous operations.
* Schedule nonurgent updates appropriately.

Example using a Web Worker:

```javascript
// main.js

const worker = new Worker(
    new URL("./worker.js", import.meta.url),
    { type: "module" }
);

worker.postMessage({
    numbers: [10, 20, 30, 40]
});

worker.onmessage = event => {
    console.log("Worker result:", event.data);
};
```

Worker implementation:

```javascript
// worker.js

self.onmessage = event => {
    const { numbers } = event.data;

    const result = numbers.reduce(
        (total, number) => total + number,
        0
    );

    self.postMessage(result);
};
```

Web Workers run separately from the main browser thread and cannot directly manipulate the DOM.

# 🗁 Optimize Third-Party Scripts

Third-party scripts can delay page rendering and interaction.

Examples:

* Analytics.
* Advertising.
* Live chat.
* Customer support widgets.
* Social media embeds.
* Tracking pixels.
* External payment libraries.

Inspect their Network requests and Performance activity.

Optimization options:

* Load noncritical scripts asynchronously.
* Delay optional integrations until needed.
* Remove unused integrations.
* Load widgets on demand.
* Avoid duplicate tracking scripts.
* Use a consent-aware loading strategy where applicable.
* Monitor third-party service performance.

Do not delay scripts that are essential for security, consent enforcement, or required application functionality.

# 🗁 Implement Resource Preloading and Preconnection

Resource hints can help browsers prepare for important resources.

Preconnect:

```html
<link
    rel="preconnect"
    href="https://api.example.com"
/>
```

DNS prefetch:

```html
<link
    rel="dns-prefetch"
    href="//cdn.example.com"
/>
```

Preload a critical resource:

```html
<link
    rel="preload"
    href="/fonts/inter-regular.woff2"
    as="font"
    type="font/woff2"
    crossorigin
/>
```

Use these hints selectively.

Preloading too many resources can compete with more important requests and make performance worse.

# 🗁 Configure Browser Caching

Caching reduces repeated downloads for resources that do not change frequently.

For versioned static assets, a typical policy is:

```http
Cache-Control: public, max-age=31536000, immutable
```

For the HTML entry document, use a shorter policy that allows updates to be discovered:

```http
Cache-Control: no-cache
```

`no-cache` permits storage but requires revalidation before reuse.

A typical Nginx configuration:

```nginx
location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}

location = /index.html {
    add_header Cache-Control "no-cache";
}
```

Adapt the configuration to the application's actual output directories and deployment strategy.

Hashed asset filenames help ensure that new content receives a new URL after a build.

# 🗁 Use a Content Delivery Network

A Content Delivery Network (CDN) can reduce resource delivery latency by serving cached content from geographically distributed locations.

A CDN is particularly useful for:

* Images.
* JavaScript bundles.
* CSS files.
* Fonts.
* Other static resources.

Check:

* CDN cache hit ratio.
* Origin response time.
* Cache expiration.
* Compression.
* TLS configuration.
* Geographic coverage.
* Cache invalidation behavior.

A CDN does not automatically solve slow backend processing or inefficient JavaScript execution.

# 🗁 Enable HTTP Compression

Compression reduces the amount of data transferred over the network.

Common compression formats:

* Brotli.
* Gzip.

Nginx example:

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;
gzip_comp_level 5;

gzip_types
    text/plain
    text/css
    application/javascript
    application/json
    application/xml
    image/svg+xml;
```

For Brotli, use a compatible Nginx build or module and configure it according to the installed version.

Verify compression in the Network tab:

```http
Content-Encoding: gzip
```

Or:

```http
Content-Encoding: br
```

Do not recompress formats that are already efficiently compressed without a clear reason.

# 🗁 Implement Lazy Loading

Lazy loading delays noncritical resource loading until the resource is needed.

For images:

```html
<img
    src="/images/gallery-01.webp"
    loading="lazy"
    width="800"
    height="600"
    alt="Gallery image"
/>
```

For an iframe:

```html
<iframe
    src="https://example.com/embed"
    loading="lazy"
    title="Embedded content"
></iframe>
```

For JavaScript features, use dynamic imports.

Good candidates include:

* Below-the-fold images.
* Long article content.
* Large galleries.
* Optional dashboards.
* Secondary route components.
* Noncritical widgets.

Avoid lazy-loading resources required for the initial viewport when doing so delays LCP.

# 🗁 Optimize Initial Application Rendering

A frontend should display useful content as early as possible.

Useful techniques:

* Server-side rendering where appropriate.
* Static site generation.
* Streaming server rendering.
* Critical CSS.
* Smaller initial JavaScript bundles.
* Progressive rendering.
* Skeleton loading states.
* Prioritized critical resources.

For content-driven pages, server-rendered or statically generated HTML can display meaningful content before all client-side JavaScript finishes loading.

Choose rendering architecture according to application requirements, deployment complexity, data freshness, and interactivity.

# 🗁 Optimize Next.js Applications

Next.js provides several built-in performance features.

Useful techniques include:

* Static generation for suitable pages.
* Server-side rendering where required.
* Route-based code splitting.
* Dynamic imports.
* Image optimization.
* Font optimization.
* Streaming and Suspense.
* Server Components.
* Appropriate caching.

Example dynamic import:

```jsx
import dynamic from "next/dynamic";

const AnalyticsDashboard = dynamic(
    () => import("./AnalyticsDashboard"),
    {
        loading: () => <p>Loading dashboard...</p>
    }
);

export default function Page() {
    return (
        <main>
            <h1>Reports</h1>
            <AnalyticsDashboard />
        </main>
    );
}
```

For image optimization:

```jsx
import Image from "next/image";

export default function Hero() {
    return (
        <Image
            src="/images/hero.webp"
            alt="Application overview"
            width={1600}
            height={900}
            priority
        />
    );
}
```

Use priority loading only for critical above-the-fold images.

Review the production build and real-user measurements to determine which Next.js optimizations provide meaningful improvements.

# 🗁 Optimize Vite Applications

Vite provides a fast development environment, but production performance still depends on application architecture and generated assets.

Build:

```bash
npm run build
```

Preview:

```bash
npm run preview
```

Inspect the output:

```bash
du -sh dist
```

Inspect individual files:

```bash
find dist -type f -exec du -h {} \; | sort -h
```

Optimization areas:

* Dynamic imports.
* Route-level code splitting.
* Dependency optimization.
* Selective imports.
* Image compression.
* CSS reduction.
* Asset base path.
* Production caching.

Use a bundle analyzer when the generated JavaScript is unexpectedly large.

# 🗁 Test Mobile Performance

A frontend may perform well on a desktop but load slowly on mobile devices.

Reasons include:

* Lower CPU performance.
* Limited memory.
* Slower network connections.
* High-resolution assets.
* Excessive JavaScript.
* Large DOM trees.
* Unoptimized responsive layouts.

Test with browser throttling and actual mobile devices where possible.

Inspect:

* Initial loading.
* LCP.
* INP.
* CLS.
* Scroll performance.
* Memory usage.
* Network transfer size.
* Touch interaction responsiveness.

Use responsive image sizes and avoid downloading desktop-sized resources unnecessarily.

# 🗁 Check Server and Infrastructure Performance

Not every slow frontend is caused by frontend code.

A slow document response or API may originate from:

* Backend application processing.
* Database queries.
* Connection pool exhaustion.
* CPU saturation.
* Memory pressure.
* Disk I/O.
* Network congestion.
* Reverse proxy configuration.
* CDN origin delays.

Useful Linux commands:

Check CPU and memory:

```bash
top
```

Or:

```bash
htop
```

Check memory:

```bash
free -h
```

Check disk:

```bash
df -h
```

Check network connections:

```bash
ss -tulpen
```

Check service logs:

```bash
sudo journalctl -u nginx -n 100
```

These checks help determine whether infrastructure is contributing to the observed delay.

# 🗁 Use Lighthouse for Performance Auditing

Lighthouse provides an automated performance audit.

Run it through:

```text
Chrome Developer Tools → Lighthouse
```

Choose:

* Performance.
* Device category.
* Appropriate throttling settings.

Review:

* Performance score.
* LCP.
* CLS.
* Speed Index.
* Total Blocking Time.
* Largest Contentful Paint element.
* Render-blocking resources.
* Unused JavaScript.
* Image optimization opportunities.
* Main-thread work.

Lighthouse is useful for identifying potential problems, but a single laboratory score does not represent every user's actual experience.

Combine Lighthouse with field data and real-user measurements.

# 🗁 Monitor Real User Performance

Real User Monitoring (RUM) collects performance measurements from actual browser sessions.

The Performance API can collect navigation timing:

```javascript
const navigationEntry =
    performance.getEntriesByType("navigation")[0];

if (navigationEntry) {
    console.log({
        dns: navigationEntry.domainLookupEnd -
            navigationEntry.domainLookupStart,

        connection: navigationEntry.connectEnd -
            navigationEntry.connectStart,

        response: navigationEntry.responseEnd -
            navigationEntry.responseStart,

        domContentLoaded:
            navigationEntry.domContentLoadedEventEnd,

        loadEvent:
            navigationEntry.loadEventEnd
    });
}
```

Collect paint timing:

```javascript
const paintEntries =
    performance.getEntriesByType("paint");

for (const entry of paintEntries) {
    console.log(entry.name, entry.startTime);
}
```

Collect LCP:

```javascript
const lcpObserver = new PerformanceObserver(list => {
    const entries = list.getEntries();

    const lastEntry = entries[entries.length - 1];

    console.log("LCP:", lastEntry.startTime);
});

lcpObserver.observe({
    type: "largest-contentful-paint",
    buffered: true
});
```

For production monitoring, use a suitable RUM implementation that handles page visibility, navigation changes, browser support, and reporting.

Do not rely on a single measurement from one browser session.

# 🗁 Establish a Performance Budget

A performance budget defines acceptable limits for resources and loading behavior.

Example budget:

| Category | Example target |
|---|---|
| Initial JavaScript | Under 200 KB compressed |
| Initial CSS | Under 100 KB compressed |
| Hero image | Optimized for viewport |
| Initial API requests | Only essential requests |
| Third-party scripts | Minimum necessary |
| LCP | 2.5 seconds or less |
| INP | 200 ms or less |
| CLS | 0.1 or less |

These are example project targets, not universal requirements.

Set budgets according to the application's complexity, audience, device capabilities, and network conditions.

Enforce bundle budgets in the build pipeline where possible.

# 🗁 Compare Before and After Optimization

Performance optimization should be measurable.

Record baseline metrics before changing the application.

Example:

| Measurement | Before | After |
|---|---:|---:|
| Document TTFB | 900 ms | 250 ms |
| Initial JavaScript | 1.2 MB | 350 KB |
| LCP | 4.8 s | 2.2 s |
| INP | 420 ms | 160 ms |
| CLS | 0.18 | 0.05 |
| Initial API requests | 12 | 6 |

The values above are illustrative only.

For reliable comparisons:

* Use the same device class.
* Use the same network conditions.
* Test the same route.
* Keep browser settings consistent.
* Compare cold-cache and warm-cache behavior separately.
* Run multiple tests.
* Evaluate real-user data after deployment.

# 🗁 Frontend Slow Page Load Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Frontend Loads Slowly"] --> B["Measure Performance"]
    B --> C{"High TTFB?"}
    C -->|Yes| D["Investigate Server, API, DNS or CDN"]
    C -->|No| E{"Large or Slow Assets?"}
    E -->|Yes| F["Optimize JavaScript, CSS, Images and Fonts"]
    E -->|No| G{"High JavaScript Execution Time?"}
    G -->|Yes| H["Profile Main Thread and Component Rendering"]
    G -->|No| I{"Slow API Requests?"}
    I -->|Yes| J["Optimize API, Payload and Request Strategy"]
    I -->|No| K{"Poor LCP, INP or CLS?"}
    K -->|Yes| L["Optimize Rendering, Interaction and Layout"]
    K -->|No| M["Inspect Third-Party Scripts and Browser Behavior"]
    D --> N["Apply Targeted Optimization"]
    F --> N
    H --> N
    J --> N
    L --> N
    M --> N
    N --> O["Retest and Compare Metrics"]
    O --> P["Monitor Real User Performance"]
```

# 🗁 Common Troubleshooting Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Optimizing without measuring | May improve the wrong area | Establish a baseline |
| Treating every slow page as a frontend problem | Backend and network delays may dominate | Inspect TTFB and API timing |
| Lazy-loading the hero image | Can delay LCP | Prioritize the LCP resource |
| Preloading every asset | Creates network contention | Preload only critical resources |
| Applying memoization everywhere | Adds complexity and comparison overhead | Profile expensive components |
| Removing all third-party scripts immediately | May break required functionality | Identify and prioritize scripts |
| Using only Lighthouse scores | Laboratory data does not represent all users | Combine lab and field measurements |
| Serving oversized images | Wastes bandwidth and delays rendering | Use responsive optimized images |
| Rendering thousands of list items | Increases DOM and layout cost | Paginate or virtualize |
| Ignoring mobile devices | Desktop results may be misleading | Test representative mobile devices |
| Caching HTML indefinitely | Can serve stale application references | Use an appropriate HTML cache policy |
| Increasing server resources without profiling | May not solve the actual bottleneck | Identify CPU, I/O, network, and application constraints |

# 🗁 Final Verification Checklist

After optimizing frontend page loading:

* [ ] Baseline performance measurements recorded.
* [ ] Network waterfall inspected.
* [ ] Document TTFB evaluated.
* [ ] Largest network requests identified.
* [ ] JavaScript bundle sizes reviewed.
* [ ] Unused dependencies removed where appropriate.
* [ ] Code splitting implemented where beneficial.
* [ ] API request count reviewed.
* [ ] Independent API requests parallelized where appropriate.
* [ ] Slow API responses investigated.
* [ ] Images compressed and resized.
* [ ] Responsive image delivery configured.
* [ ] Critical images prioritized.
* [ ] Noncritical images lazy-loaded.
* [ ] CSS delivery optimized.
* [ ] Font loading optimized.
* [ ] Browser caching configured.
* [ ] Compression verified.
* [ ] CDN behavior reviewed where applicable.
* [ ] Main-thread long tasks investigated.
* [ ] Large lists optimized.
* [ ] Expensive component rendering profiled.
* [ ] Third-party scripts reviewed.
* [ ] Mobile performance tested.
* [ ] Production build tested.
* [ ] Core Web Vitals evaluated.
* [ ] Performance budget reviewed.
* [ ] Before-and-after measurements compared.
* [ ] Real-user performance monitored.
* [ ] Optimization changes documented.

# 🗁 Summary

Frontend slow page loading is usually caused by one or more bottlenecks involving network latency, server response time, asset delivery, JavaScript execution, API requests, rendering, or third-party resources.

Start by measuring performance through Browser Developer Tools, Network waterfalls, Performance profiling, and Lighthouse.

Identify the slowest stage before making changes.

Optimize JavaScript bundles, images, CSS, fonts, API requests, component rendering, caching, and resource delivery according to the measured bottleneck.

Finally, validate improvements using consistent tests and real-user performance measurements. The goal is not merely to make a page load faster in one test, but to provide a consistently responsive experience across devices, browsers, and network conditions.
