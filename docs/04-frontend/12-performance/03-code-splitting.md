# Code Splitting

Code splitting is a frontend performance optimization technique that divides application code into smaller JavaScript bundles, allowing the browser to download only the code needed for a particular page, route, or feature.

Instead of delivering an entire application's JavaScript in one large bundle, code splitting separates the application into independently loadable chunks.

This reduces the amount of JavaScript users need to download and process during initial page loading.

Code splitting is especially useful for large applications containing multiple routes, dashboards, administrative panels, complex forms, charts, and feature-specific functionality.

# 🗁 What Is Code Splitting?

Consider an application containing:

* Home page.
* Dashboard.
* Analytics page.
* User management.
* Settings page.
* Reporting system.

Without code splitting, the application might deliver all these features in one initial JavaScript bundle.

```text
Application
    |
    v
Single JavaScript Bundle
    |
    +-- Home
    +-- Dashboard
    +-- Analytics
    +-- User Management
    +-- Settings
    +-- Reports
```

A user visiting the home page may download code for the reporting system even though it is not needed.

With code splitting:

```text
Application
    |
    +-- Shared Bundle
    |
    +-- Home Chunk
    |
    +-- Dashboard Chunk
    |
    +-- Analytics Chunk
    |
    +-- User Management Chunk
    |
    +-- Settings Chunk
    |
    +-- Reports Chunk
```

The application can load the required chunks as users navigate to different pages or access specific features.

**Important:** Code splitting does not necessarily reduce the total amount of application code. It changes when and how that code is delivered.

# 🗁 Why Code Splitting Matters

Code splitting provides several performance benefits.

**Smaller initial JavaScript**

Users do not need to download every application feature before interacting with the initial page.

**Faster initial loading**

Reducing initial JavaScript can decrease network transfer, parsing, compilation, and execution costs.

**Improved resource utilization**

The browser loads feature-specific code when it becomes necessary.

**Better application scalability**

Large applications can organize code around routes, features, and independent entry points.

**More efficient navigation**

Shared chunks can be reused across multiple routes instead of repeatedly downloading the same functionality.

# 🗁 Types of Code Splitting

Code splitting can be implemented at different architectural levels.

**Entry-point splitting**

Separates application code based on independent entry points.

For example:

```text
src/
├── admin.js
├── customer.js
└── public.js
```

Each entry point can generate its own output bundle.

This approach is useful for applications with separate experiences or independent application entry points.

**Route-based splitting**

Separates code according to application routes.

For example:

```text
src/
├── pages/
│   ├── Home.jsx
│   ├── Dashboard.jsx
│   ├── Analytics.jsx
│   └── Settings.jsx
└── App.jsx
```

Each route can load its own JavaScript chunk.

Route-based splitting is one of the most common approaches in modern frontend applications.

**Component-based splitting**

Loads individual components independently when needed.

Examples include:

* Rich text editors.
* Charting components.
* Interactive maps.
* Code editors.
* Complex data tables.

**Feature-based splitting**

Separates functionality according to application features.

For example, an administrative dashboard might load its reporting module only when the user opens the reports section.

# 🗁 Dynamic Imports

Dynamic imports are the primary JavaScript mechanism for loading modules asynchronously.

Unlike static imports, dynamic imports return a Promise.

Syntax:

```javascript
import("./module.js")
  .then((module) => {
    module.initialize();
  })
  .catch((error) => {
    console.error("Module loading failed:", error);
  });
```

The imported module can be downloaded and evaluated when the dynamic import executes.

A dynamic import can also be used with `async` and `await`:

```javascript
async function loadModule() {
  try {
    const module = await import("./module.js");

    module.initialize();
  } catch (error) {
    console.error("Module loading failed:", error);
  }
}

loadModule();
```

Modern bundlers recognize dynamic imports and generally generate separate chunks for them.

The generated chunk is requested when the corresponding import is executed.

**Static import:**

```javascript
import { initialize } from "./module.js";

initialize();
```

**Dynamic import:**

```javascript
const module = await import("./module.js");

module.initialize();
```

Static imports are resolved as part of the module dependency graph, while dynamic imports provide an asynchronous loading boundary.

# 🗁 Code Splitting in React

React provides `lazy()` and `Suspense` for loading components dynamically.

**React.lazy()**

`lazy()` allows a component to be loaded through a dynamic import instead of being included in the initial component module.

Example:

```jsx
import { lazy, Suspense } from "react";

const Dashboard = lazy(() => import("./Dashboard"));

export default function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <Dashboard />
    </Suspense>
  );
}
```

When React first attempts to render `Dashboard`, the dynamic import is initiated.

While the component module is loading, React displays the Suspense fallback.

After loading completes, React renders the component.

**Default export requirement**

`React.lazy()` expects the imported module to provide a default component export.

For example:

```jsx
export default function Dashboard() {
  return <h1>Dashboard</h1>;
}
```

If the component uses a named export, adapt the import:

```jsx
import { lazy } from "react";

const Dashboard = lazy(() =>
  import("./Dashboard").then((module) => ({
    default: module.Dashboard,
  }))
);
```

The corresponding component:

```jsx
export function Dashboard() {
  return <h1>Dashboard</h1>;
}
```

# 🗁 Understanding Suspense

`Suspense` defines a boundary where React can display fallback content while a supported operation is waiting.

For lazy-loaded components:

```jsx
import { lazy, Suspense } from "react";

const Reports = lazy(() => import("./Reports"));

export default function App() {
  return (
    <main>
      <h1>Administration</h1>

      <Suspense fallback={<p>Loading reports...</p>}>
        <Reports />
      </Suspense>
    </main>
  );
}
```

The fallback is displayed while the lazy component is loading.

Suspense boundaries can also be used with other Suspense-enabled features, depending on the framework and data-fetching integration.

A Suspense boundary does not automatically handle every asynchronous operation in an application.

For example, ordinary data fetching inside an arbitrary `useEffect()` does not automatically activate Suspense.

# 🗁 Route-Based Code Splitting in React

React applications commonly use routing libraries to divide code by route.

Example using React Router:

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
} from "react-router-dom";

import { lazy, Suspense } from "react";

const Home = lazy(() => import("./pages/Home"));
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Settings = lazy(() => import("./pages/Settings"));

export default function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<p>Loading page...</p>}>
        <Routes>
          <Route path="/" element={<Home />} />

          <Route
            path="/dashboard"
            element={<Dashboard />}
          />

          <Route
            path="/settings"
            element={<Settings />}
          />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

The route components are imported dynamically.

When a route needs a component that has not been loaded yet, its corresponding chunk can be requested.

This prevents every route component from necessarily being included in the initial application bundle.

For larger applications, Suspense boundaries can also be placed closer to individual route sections to provide more precise loading behavior.

# 🗁 Component-Based Code Splitting

Some components are expensive or unnecessary during initial loading.

A charting library, for example, may add substantial JavaScript to an application's bundle.

Instead of loading it immediately, the application can load the chart when the user requests it.

```jsx
import { lazy, Suspense, useState } from "react";

const AnalyticsChart = lazy(() => import("./AnalyticsChart"));

export default function Analytics() {
  const [showChart, setShowChart] = useState(false);

  return (
    <section>
      <h1>Analytics</h1>

      <button onClick={() => setShowChart(true)}>
        View analytics chart
      </button>

      {showChart && (
        <Suspense fallback={<p>Loading chart...</p>}>
          <AnalyticsChart />
        </Suspense>
      )}
    </section>
  );
}
```

The chart component is not requested until the user clicks the button and the application attempts to render it.

This approach is useful for:

* Advanced analytics.
* Rich text editors.
* Maps.
* Code editors.
* Large visualization libraries.
* Optional administrative tools.

# 🗁 Code Splitting with Vite

Vite uses Rollup for production builds and supports code splitting through dynamic imports.

Example project:

```text
src/
├── main.jsx
├── App.jsx
└── pages/
    ├── Home.jsx
    └── Dashboard.jsx
```

Application entry:

```jsx
import { lazy, Suspense } from "react";

const Home = lazy(() => import("./pages/Home"));
const Dashboard = lazy(() => import("./pages/Dashboard"));

export default function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Home />
      <Dashboard />
    </Suspense>
  );
}
```

In this simplified example, both components are rendered, so both dynamic imports may be requested.

For a real route-based application, render only the component required by the active route.

Example build:

```bash
npm run build
```

Illustrative output:

```text
dist/
└── assets/
    ├── index-a82f.js
    ├── Home-b91c.js
    ├── Dashboard-c82e.js
    └── index-d72f.css
```

The actual chunk names and number of files depend on the build configuration and dependency graph.

# 🗁 Code Splitting in Next.js

Next.js provides automatic route-level code splitting.

In the App Router, route segments are built and delivered using framework-managed loading and rendering behavior.

For example:

```text
app/
├── layout.jsx
├── page.jsx
├── dashboard/
│   └── page.jsx
└── settings/
    └── page.jsx
```

Each route has its own application code and can benefit from framework-managed code splitting.

Next.js also supports dynamic imports through `next/dynamic`.

Example:

```jsx
"use client";

import dynamic from "next/dynamic";

const AnalyticsChart = dynamic(
  () => import("./AnalyticsChart"),
  {
    loading: () => <p>Loading chart...</p>,
  }
);

export default function AnalyticsPage() {
  return (
    <main>
      <h1>Analytics</h1>

      <AnalyticsChart />
    </main>
  );
}
```

The dynamically imported component can be loaded separately from the initial client-side JavaScript.

**Disabling server-side rendering**

For browser-dependent components that cannot run during server rendering:

```jsx
"use client";

import dynamic from "next/dynamic";

const BrowserOnlyMap = dynamic(
  () => import("./BrowserOnlyMap"),
  {
    ssr: false,
    loading: () => <p>Loading map...</p>,
  }
);

export default function MapPage() {
  return <BrowserOnlyMap />;
}
```

The `ssr: false` option must be used from a Client Component context.

It should not be added automatically to every dynamic import. Server rendering can provide important benefits for initial content delivery.

# 🗁 Shared Chunks

When multiple application modules depend on the same dependency, bundlers may extract shared code into reusable chunks.

Consider:

```text
Dashboard
   |
   +---- React
   |
   +---- Chart Library

Reports
   |
   +---- React
   |
   +---- Chart Library

Settings
   |
   +---- React
```

Instead of duplicating the same dependency in every route bundle, the bundler can create shared chunks.

A simplified output might look like:

```text
assets/
├── shared.js
├── dashboard.js
├── reports.js
└── settings.js
```

The application can reuse shared chunks across routes.

Actual chunk generation depends on bundler optimization settings and dependency relationships.

**Benefits:**

* Reduced duplicated code.
* Better caching opportunities.
* Smaller route-specific bundles.
* More efficient resource reuse.

However, overly aggressive shared chunk extraction can introduce unnecessary downloads for routes that do not need particular shared dependencies.

Chunk boundaries should be evaluated using build output and actual application behavior.

# 🗁 Code Splitting vs Lazy Loading

Code splitting and lazy loading are related but different concepts.

| Code splitting | Lazy loading |
| --- | --- |
| Divides application code into separate chunks | Delays loading until a resource is needed |
| Primarily concerns bundle organization | Primarily concerns loading timing |
| Can generate independently loadable chunks | Determines when loading is initiated |
| Can be used without user-triggered loading | Often works with dynamically imported chunks |

For example:

```jsx
const Reports = lazy(() => import("./Reports"));
```

This establishes a dynamic loading boundary.

However, the component may still be requested immediately if it is rendered immediately.

If the application conditionally renders the component only after a user action, loading is delayed until that action.

**Key distinction:** Creating a separate chunk does not guarantee that the chunk will be loaded later. Loading behavior depends on when the dynamic import is executed or when the framework requests the chunk.

# 🗁 Prefetching and Preloading

Code splitting introduces a tradeoff: users download less initial JavaScript, but may wait when they access a feature for the first time.

Prefetching and preloading can help manage that tradeoff.

**Prefetching**

Prefetching downloads resources that may be needed in the future.

For example, an application might prefetch a dashboard chunk when a user is likely to navigate there.

**Preloading**

Preloading requests an important resource earlier because it is expected to be needed soon.

Example:

```html
<link
  rel="preload"
  href="/assets/critical-font.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

This example preloads a font rather than a JavaScript chunk.

Modern bundlers and frameworks may provide mechanisms for managing JavaScript chunk preloading and prefetching.

Use these mechanisms carefully.

Downloading too many resources early can compete with critical page resources and increase bandwidth consumption.

# 🗁 Code Splitting Tradeoffs

Code splitting improves delivery efficiency, but it also introduces additional complexity.

**Additional network requests**

More chunks may require more network requests.

HTTP/2 and HTTP/3 improve the efficiency of multiple requests, but request scheduling and transfer overhead still matter.

**Navigation delays**

Users may experience a delay when opening a route whose code has not yet been downloaded.

**Chunk management**

Incorrect chunk configuration can produce duplicated dependencies or inefficient shared chunks.

**Caching complexity**

A change to shared code may invalidate chunks that depend on it.

**Runtime dependencies**

A dynamically loaded module may require additional shared runtime or dependency chunks.

Good code splitting balances initial loading efficiency with the responsiveness of subsequent navigation.

# 🗁 Common Code Splitting Mistakes

**Splitting every component**

Creating a separate chunk for every small component can introduce unnecessary complexity and network overhead.

Split meaningful application boundaries rather than every individual component.

**Loading everything immediately**

A dynamically imported component that is rendered immediately may still load during initial application startup.

Use conditional rendering when the functionality is genuinely optional.

**Too many Suspense boundaries**

Excessive boundaries can create inconsistent loading behavior and complicate the user experience.

Place boundaries around meaningful loading regions.

**Ignoring loading states**

Users should receive useful feedback when an important chunk is being downloaded.

Provide appropriate fallback content.

**Ignoring loading failures**

Dynamic imports can fail because of network problems or stale cached application references.

Use error boundaries or framework-appropriate error handling to provide recovery options.

**Disabling server rendering unnecessarily**

Client-only loading can delay initial content and negatively affect user experience.

Use it only when the component genuinely requires browser-only execution or has another justified reason.

**Over-prefetching**

Prefetching every possible feature can eliminate much of the network benefit gained from code splitting.

Prioritize likely and valuable navigation paths.

# 🗁 Best Practices

* Split large applications around meaningful route and feature boundaries.
* Use dynamic imports for optional or expensive functionality.
* Use React `lazy()` with appropriate Suspense boundaries.
* Take advantage of framework-managed route splitting.
* Keep the initial JavaScript bundle focused on essential functionality.
* Reuse shared dependencies where appropriate.
* Avoid creating excessive tiny chunks.
* Provide meaningful loading states.
* Handle dynamic import failures.
* Measure actual chunk sizes and loading behavior.
* Prefetch strategically rather than indiscriminately.
* Validate improvements on realistic network conditions and devices.

# 🗁 Practical Exercises

**Exercise: Inspect an application without code splitting**

Create a React application containing:

* Home page.
* Dashboard.
* Settings page.
* Analytics page.

Import every page statically.

Generate a production build and record the generated JavaScript files.

**Exercise: Implement route-based splitting**

Replace static page imports with `React.lazy()` and dynamic imports.

Add Suspense boundaries.

Generate another production build.

Compare:

* Initial JavaScript size.
* Number of generated chunks.
* Route-specific chunk sizes.
* Network requests during navigation.

**Exercise: Implement component-based splitting**

Create a large chart component.

Load it only when a user clicks a button.

Verify that its JavaScript chunk is not requested before the component is needed.

**Exercise: Analyze shared chunks**

Import a common dependency into multiple routes.

Inspect the production output.

Determine whether the bundler extracts shared code or duplicates it.

**Exercise: Test loading behavior**

Simulate a slower network using Chrome DevTools.

Navigate between routes that have not been loaded yet.

Observe:

* Loading indicators.
* Chunk download duration.
* Navigation responsiveness.
* Errors when a chunk request fails.

Document the results and identify opportunities for improvement.

# 🗁 Key Takeaways

* Code splitting divides application code into independently loadable chunks.
* It reduces unnecessary initial JavaScript downloads.
* Dynamic imports are the foundation of modern JavaScript code splitting.
* React provides `lazy()` and `Suspense` for dynamically loading components.
* Next.js provides automatic route-level splitting and supports `next/dynamic`.
* Shared chunks help prevent duplicated dependencies.
* Code splitting and lazy loading are related but not identical.
* Prefetching can improve navigation responsiveness when used strategically.
* Excessive splitting can introduce additional requests and complexity.
* Effective code splitting balances initial loading performance with subsequent navigation experience.
