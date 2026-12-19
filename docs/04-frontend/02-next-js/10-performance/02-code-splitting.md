# Code Splitting in Next.js

Code splitting is a performance optimization technique that divides application JavaScript into smaller files called chunks.

Instead of delivering all application JavaScript to the browser at once, the application loads only the code required for the current route or feature.

This reduces unnecessary JavaScript downloads and can improve initial loading performance.

Next.js provides automatic code splitting, dynamic imports, and route-based chunking to help manage JavaScript delivery efficiently.

# 🗁 What Is Code Splitting?

Without code splitting, an application may deliver a large JavaScript bundle containing code for many unrelated features.

For example:

```text
Application
    |
    v
Large JavaScript Bundle
    |
    +-- Home Page
    +-- Dashboard
    +-- Analytics
    +-- Settings
    +-- Admin Panel
    +-- Rich Text Editor
```

A user visiting the home page may not need the dashboard, analytics, or rich text editor code.

Code splitting divides this code into smaller chunks:

```text
Application
    |
    +-- Home Chunk
    |
    +-- Dashboard Chunk
    |
    +-- Analytics Chunk
    |
    +-- Settings Chunk
    |
    +-- Admin Chunk
    |
    +-- Editor Chunk
```

The browser can download the chunks required by the current route or feature instead of loading every feature immediately.

# 🗁 Why Code Splitting Matters

Large JavaScript bundles can negatively affect application performance.

Common problems include:

* Longer download times.
* More JavaScript parsing.
* More compilation work.
* Increased memory consumption.
* Longer execution time.
* Delayed interactivity.
* Poor performance on low-powered devices.

Code splitting helps by reducing the amount of JavaScript required at a particular stage of the user journey.

**Example:**

Imagine an application containing:

| Feature | JavaScript size |
| --- | ---: |
| Home page | 40 KB |
| Dashboard | 90 KB |
| Analytics chart | 150 KB |
| Rich text editor | 250 KB |
| Admin panel | 120 KB |
| Total | 650 KB |

Without effective splitting, a user might need to download a large portion of this code even when they only visit the home page.

With code splitting, the initial route can load a smaller set of chunks, while other features load when required.

Actual transferred size depends on shared dependencies, compression, bundling, and the application's build output.

# 🗁 Automatic Route-Based Code Splitting

Next.js automatically splits application code by route.

Each route can have its own JavaScript chunks and shared dependencies.

Example project structure:

```text
app/
├── page.tsx
├── dashboard/
│   └── page.tsx
├── settings/
│   └── page.tsx
└── reports/
    └── page.tsx
```

Conceptually, Next.js organizes the application into route-related chunks:

```text
Application
    |
    +-- /
    |    |
    |    +-- Home Page Code
    |
    +-- /dashboard
    |    |
    |    +-- Dashboard Code
    |
    +-- /settings
    |    |
    |    +-- Settings Code
    |
    +-- /reports
         |
         +-- Reports Code
```

Shared dependencies may be extracted into common chunks instead of being duplicated across every route.

You generally do not need to manually configure route-based code splitting.

# 🗁 Automatic Component-Level Splitting

Next.js can also split code around components and dynamically imported modules.

This is useful when a component is large or needed only under specific conditions.

Examples:

* Rich text editors.
* Data visualization libraries.
* Interactive maps.
* Code editors.
* Complex charts.
* Advanced configuration panels.

Instead of loading these components immediately, you can defer their JavaScript until the feature is needed.

# 🗁 Dynamic Imports

Dynamic imports load JavaScript modules asynchronously.

JavaScript provides the standard `import()` function.

Example:

```tsx
"use client";

import { useState } from "react";

export default function Dashboard() {
  const [showReport, setShowReport] = useState(false);

  async function loadReport() {
    const module = await import("./report-utils");

    const report = module.generateReport();

    console.log(report);
  }

  return (
    <main>
      <button onClick={loadReport}>
        Generate Report
      </button>

      <button onClick={() => setShowReport(!showReport)}>
        Toggle Report
      </button>

      {showReport && <p>Report section</p>}
    </main>
  );
}
```

The module is requested when `loadReport()` executes rather than being imported through a static top-level import.

**report-utils.ts:**

```ts
export function generateReport() {
  return {
    title: "Monthly Report",
    total: 15000,
  };
}
```

Dynamic imports are useful for deferring expensive JavaScript modules until a user actually needs them.

# 🗁 Dynamic Component Imports with next/dynamic

Next.js provides `next/dynamic` for dynamically importing React components.

Example:

```tsx
"use client";

import dynamic from "next/dynamic";

const AnalyticsChart = dynamic(
  () => import("./AnalyticsChart")
);

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <AnalyticsChart />
    </main>
  );
}
```

Next.js can load the chart component as a separate chunk instead of including it in the initial component bundle.

The component is still rendered as part of the page when required.

# 🗁 Loading Fallbacks

A dynamically imported component may take time to load.

You can provide a loading fallback to display while the component's JavaScript is being loaded.

Example:

```tsx
"use client";

import dynamic from "next/dynamic";

const AnalyticsChart = dynamic(
  () => import("./AnalyticsChart"),
  {
    loading: () => (
      <div>
        Loading analytics...
      </div>
    ),
  }
);

export default function DashboardPage() {
  return (
    <main>
      <h1>Analytics Dashboard</h1>

      <AnalyticsChart />
    </main>
  );
}
```

A good loading fallback should:

* Communicate that content is loading.
* Preserve the expected layout dimensions.
* Avoid unnecessary visual movement.
* Provide useful context to users.

For complex interfaces, a skeleton placeholder can provide a better experience than a simple loading message.

# 🗁 Conditional Component Loading

Some components should only load when a user opens a particular interface.

For example, a rich text editor may only be required when editing an article.

```tsx
"use client";

import { useState } from "react";
import dynamic from "next/dynamic";

const RichTextEditor = dynamic(
  () => import("./RichTextEditor"),
  {
    loading: () => <p>Loading editor...</p>,
  }
);

export default function ArticleEditor() {
  const [isEditing, setIsEditing] = useState(false);

  return (
    <main>
      <h1>Article Management</h1>

      <button onClick={() => setIsEditing(true)}>
        Edit Article
      </button>

      {isEditing && <RichTextEditor />}
    </main>
  );
}
```

The editor component is rendered only when the editing interface is opened.

The dynamic import allows its JavaScript to be loaded separately.

This is especially useful for features that are rarely used.

# 🗁 Disabling Server-Side Rendering for Browser-Only Components

Some third-party components depend on browser APIs such as:

* `window`.
* `document`.
* `navigator`.
* Browser storage.
* DOM measurements.

These components may fail when their code assumes a browser environment during server rendering.

Next.js supports disabling server-side rendering for dynamically imported Client Components.

Example:

```tsx
"use client";

import dynamic from "next/dynamic";

const BrowserOnlyEditor = dynamic(
  () => import("./BrowserOnlyEditor"),
  {
    ssr: false,
    loading: () => <p>Loading editor...</p>,
  }
);

export default function EditorPage() {
  return (
    <main>
      <h1>Editor</h1>

      <BrowserOnlyEditor />
    </main>
  );
}
```

Important points:

* `ssr: false` must be configured from a Client Component context.
* It cannot be used directly in a Server Component.
* The dynamically imported component is rendered in the browser.
* This option should be used only when server rendering is unsuitable.

Disabling server rendering unnecessarily can delay visible content and reduce the benefits of server-side rendering.

# 🗁 Splitting Third-Party Libraries

Large third-party libraries can significantly increase client-side JavaScript.

Examples include:

* Charting libraries.
* Rich text editors.
* PDF viewers.
* Mapping libraries.
* Syntax highlighting libraries.
* Animation libraries.

Instead of importing a large dependency at the top level, you can load it when the related feature is opened.

Example:

```tsx
"use client";

import { useState } from "react";

export default function ReportPage() {
  const [chartData, setChartData] = useState<number[]>([]);

  async function loadChart() {
    const { Chart } = await import("chart.js");

    console.log(Chart);

    setChartData([10, 20, 30]);
  }

  return (
    <main>
      <button onClick={loadChart}>
        Load Chart Data
      </button>

      <p>{chartData.join(", ")}</p>
    </main>
  );
}
```

This demonstrates conditional library loading.

A real chart integration would also initialize the library with the appropriate chart configuration and render it using a compatible React integration or chart component.

# 🗁 Prefetching and Code Splitting

Code splitting reduces unnecessary JavaScript downloads, but loading a chunk only after a user requests it can introduce a delay.

Prefetching can reduce this delay by downloading resources before they are needed.

Next.js supports route prefetching through the `Link` component.

Example:

```tsx
import Link from "next/link";

export default function Navigation() {
  return (
    <nav>
      <Link href="/dashboard">
        Dashboard
      </Link>

      <Link href="/settings">
        Settings
      </Link>
    </nav>
  );
}
```

Next.js can automatically prefetch eligible route resources when links enter the viewport, depending on the route and prefetch configuration.

Prefetching helps navigation feel faster, but downloading too many unnecessary resources can waste bandwidth.

For links that should not be automatically prefetched:

```tsx
<Link
  href="/reports"
  prefetch={false}
>
  Reports
</Link>
```

Use prefetching strategically for likely navigation paths.

# 🗁 Server Components and Code Splitting

Server Components do not send their component implementation to the browser as client-side JavaScript.

This can reduce the amount of JavaScript required by an application.

For example:

```tsx
import ProductList from "./ProductList";
import InteractiveFilters from "./InteractiveFilters";

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      <InteractiveFilters />

      <ProductList />
    </main>
  );
}
```

In this example:

* `ProductsPage` is a Server Component by default.
* `ProductList` can remain a Server Component.
* `InteractiveFilters` can be a Client Component if it needs browser-side interaction.

This approach keeps the interactive JavaScript limited to the components that require it.

A Client Component can also receive Server Component content through props such as `children`.

# 🗁 Code Splitting Best Practices

Follow these practices when optimizing application JavaScript:

* Keep Client Components as small as practical.
* Prefer Server Components for server-rendered content.
* Use dynamic imports for expensive optional features.
* Avoid loading large libraries on initial page load without a reason.
* Provide meaningful loading fallbacks.
* Avoid disabling server rendering unless required.
* Use route-based splitting provided by Next.js.
* Use prefetching strategically.
* Analyze production bundles before making assumptions.
* Avoid splitting every small component unnecessarily.
* Measure the actual performance impact of changes.

Too many small chunks can introduce additional network requests and loading overhead.

The objective is to find a useful balance between chunk size, loading behavior, and application complexity.

# 🗁 Analyzing JavaScript Bundles

Bundle analysis helps identify which dependencies and modules contribute most to client-side JavaScript.

For a Next.js application, you can use a bundle analyzer compatible with your Next.js version and bundler.

A typical workflow is:

```text
Build Application
       |
       v
Generate Bundle Statistics
       |
       v
Analyze JavaScript Chunks
       |
       v
Identify Large Dependencies
       |
       v
Apply Code Splitting
       |
       v
Build Again
       |
       v
Compare Results
```

Inspect:

* Large dependencies.
* Duplicate packages.
* Unexpected client-side imports.
* Shared chunks.
* Unnecessary libraries.
* Components that could be loaded dynamically.

Analyze production output because development builds do not accurately represent production bundling and optimization.

# 🗁 Practical Exercises

**Exercise: Understand route-based splitting**

* Create a Next.js application.
* Add home, dashboard, settings, and reports routes.
* Build the application.
* Inspect generated JavaScript files.
* Identify route-specific and shared chunks.

**Exercise: Implement dynamic imports**

* Create a dashboard component.
* Add a chart component.
* Dynamically import the chart.
* Add a loading fallback.
* Compare the initial JavaScript bundle.

**Exercise: Load components conditionally**

* Create an article editor.
* Add a rich text editor component.
* Load it only when the user clicks an edit button.
* Verify that it is not required on the initial page.

**Exercise: Optimize third-party dependencies**

* Add a large third-party library.
* Measure its impact on the bundle.
* Replace static imports with dynamic imports where appropriate.
* Compare the production build.

**Exercise: Evaluate prefetching**

* Create several navigation links.
* Inspect network requests during navigation.
* Compare default prefetching with `prefetch={false}`.
* Evaluate navigation speed and unnecessary downloads.

# 🗁 Key Takeaways

* Code splitting divides JavaScript into smaller chunks.
* Next.js automatically performs route-based code splitting.
* Dynamic imports allow modules and components to load on demand.
* `next/dynamic` provides a convenient way to dynamically import React components.
* Loading fallbacks improve the experience while chunks load.
* Browser-only components can use `ssr: false` from Client Component contexts.
* Large third-party libraries are good candidates for conditional loading.
* Server Components help reduce client-side JavaScript.
* Route prefetching can make navigation faster.
* Bundle analysis helps identify optimization opportunities.
* Effective code splitting balances initial bundle size, loading behavior, and application complexity.
