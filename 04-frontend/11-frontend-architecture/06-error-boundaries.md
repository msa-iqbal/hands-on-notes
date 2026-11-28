# Error Boundaries

Error boundaries are architectural mechanisms that prevent failures in one part of an application from crashing the entire user interface.

In frontend applications, errors can occur during:

* Component rendering.
* Data fetching.
* User interactions.
* Asynchronous operations.
* API communication.
* Third-party library execution.
* State updates.

A well-designed application anticipates failures and provides appropriate error handling.

In React, Error Boundaries are components that catch errors during rendering in their descendant component trees and display fallback UI instead of allowing the affected part of the interface to disappear unexpectedly.

# 🗁 What Is an Error Boundary?

An Error Boundary is a React component that catches certain errors in its child component tree.

When a descendant component throws an error during rendering, React activates the nearest Error Boundary and renders its fallback interface.

Without an Error Boundary, an uncaught rendering error can cause React to remove the affected UI tree.

With an Error Boundary, the application can isolate the failure.

**Without an Error Boundary:**

```text
Application
    │
    ├── Header
    ├── Sidebar
    ├── Dashboard
    │     │
    │     └── Chart
    │           │
    │           └── Rendering Error
    │
    └── Footer
```

An uncaught rendering error may cause the entire React root to be removed.

**With an Error Boundary:**

```text
Application
    │
    ├── Header
    ├── Sidebar
    │
    ├── Error Boundary
    │     │
    │     └── Dashboard
    │           │
    │           └── Chart
    │                 │
    │                 └── Rendering Error
    │
    │     └── Fallback UI
    │
    └── Footer
```

The dashboard section can display fallback UI while the rest of the application remains available.

# 🗁 Why Error Boundaries Matter

Frontend applications often contain independent interface sections.

For example, an e-commerce application may contain:

* Navigation.
* Product listings.
* Shopping cart.
* Recommendations.
* User profile.
* Reviews.

If a third-party recommendation widget fails, the shopping cart should not necessarily disappear.

Error boundaries provide fault isolation by containing rendering failures within defined UI regions.

Benefits include:

* Improved application resilience.
* Better user experience.
* Isolation of component failures.
* More controlled recovery.
* Easier error diagnosis.
* Protection against entire UI sections disappearing.

# 🗁 How React Error Boundaries Work

React Error Boundaries use two lifecycle methods:

* `static getDerivedStateFromError()`
* `componentDidCatch()`

`getDerivedStateFromError()` updates component state so the boundary can render fallback UI.

`componentDidCatch()` receives information about the error and its component stack. It is commonly used for logging.

A basic Error Boundary:

```tsx
import { Component, type ErrorInfo, type ReactNode } from "react";

interface ErrorBoundaryProps {
  children: ReactNode;
  fallback?: ReactNode;
}

interface ErrorBoundaryState {
  hasError: boolean;
}

export class ErrorBoundary extends Component<
  ErrorBoundaryProps,
  ErrorBoundaryState
> {
  state: ErrorBoundaryState = {
    hasError: false,
  };

  static getDerivedStateFromError(): ErrorBoundaryState {
    return {
      hasError: true,
    };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error("Component rendering failed:", error);
    console.error("Component stack:", info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback ?? (
          <div role="alert">
            Something went wrong.
          </div>
        )
      );
    }

    return this.props.children;
  }
}
```

Usage:

```tsx
import { ErrorBoundary } from "./ErrorBoundary";
import { Dashboard } from "./Dashboard";

export function App() {
  return (
    <ErrorBoundary fallback={<p>Dashboard is unavailable.</p>}>
      <Dashboard />
    </ErrorBoundary>
  );
}
```

If a descendant of `ErrorBoundary` throws during rendering, the boundary displays its fallback.

# 🗁 Error Boundary State

An Error Boundary needs to track whether an error has occurred.

The example uses:

```tsx
interface ErrorBoundaryState {
  hasError: boolean;
}
```

Initially:

```tsx
{
  hasError: false
}
```

After a descendant rendering error:

```tsx
{
  hasError: true
}
```

The render method checks this state:

```tsx
render() {
  if (this.state.hasError) {
    return <p>Something went wrong.</p>;
  }

  return this.props.children;
}
```

The boundary switches from rendering its children to rendering fallback UI.

# 🗁 Error Logging

Displaying fallback UI is only one part of error handling.

Developers also need to understand what failed.

The `componentDidCatch()` lifecycle method provides access to:

* The thrown error.
* The component stack.

Example:

```tsx
componentDidCatch(error: Error, info: ErrorInfo) {
  console.error(error);
  console.error(info.componentStack);
}
```

In production, errors can be sent to an error monitoring service.

Example abstraction:

```tsx
componentDidCatch(error: Error, info: ErrorInfo) {
  errorMonitoringService.captureException(error, {
    componentStack: info.componentStack,
  });
}
```

The monitoring service is illustrative. Its actual API depends on the provider.

Avoid exposing sensitive information, internal stack traces, or implementation details to end users.

# 🗁 Fallback UI

Fallback UI is the interface displayed when an Error Boundary catches an error.

A useful fallback should:

* Explain that something went wrong.
* Avoid exposing technical details.
* Provide a recovery action when appropriate.
* Preserve the rest of the application.
* Be accessible.

Example:

```tsx
export function ErrorFallback({
  reset,
}: {
  reset: () => void;
}) {
  return (
    <section role="alert">
      <h2>Unable to display this section</h2>

      <p>
        Something went wrong while loading this content.
      </p>

      <button onClick={reset}>
        Try again
      </button>
    </section>
  );
}
```

A fallback should be simple and reliable. It should not depend on the same component or functionality that caused the original failure.

# 🗁 Resetting an Error Boundary

After an error occurs, an Error Boundary remains in its error state until its state is reset.

A basic reset implementation:

```tsx
import { Component, type ErrorInfo, type ReactNode } from "react";

interface ErrorBoundaryProps {
  children: ReactNode;
}

interface ErrorBoundaryState {
  hasError: boolean;
}

export class ErrorBoundary extends Component<
  ErrorBoundaryProps,
  ErrorBoundaryState
> {
  state: ErrorBoundaryState = {
    hasError: false,
  };

  static getDerivedStateFromError(): ErrorBoundaryState {
    return {
      hasError: true,
    };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error(error, info.componentStack);
  }

  reset = () => {
    this.setState({
      hasError: false,
    });
  };

  render() {
    if (this.state.hasError) {
      return (
        <div role="alert">
          <p>Something went wrong.</p>

          <button onClick={this.reset}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

Resetting the boundary allows React to attempt rendering its children again.

However, resetting the boundary does not automatically fix the underlying problem.

If the component continues throwing the same error, the fallback will appear again.

# 🗁 Error Boundary Placement

Where an Error Boundary is placed determines which parts of the application are protected.

A single application-level boundary provides broad protection.

```tsx
function App() {
  return (
    <ErrorBoundary>
      <MainApplication />
    </ErrorBoundary>
  );
}
```

However, one boundary around the entire application may produce a large fallback screen when only a small section fails.

More granular boundaries provide better isolation.

```tsx
function Dashboard() {
  return (
    <main>
      <Header />

      <ErrorBoundary>
        <RevenueChart />
      </ErrorBoundary>

      <ErrorBoundary>
        <RecentOrders />
      </ErrorBoundary>

      <ErrorBoundary>
        <Recommendations />
      </ErrorBoundary>
    </main>
  );
}
```

Now each section can fail independently.

**Common placement strategies:**

| Placement | Purpose |
| --- | --- |
| Application root | Protects the main application tree |
| Route level | Isolates failures within individual routes |
| Feature level | Protects independent business features |
| Component level | Contains failures in complex or unreliable widgets |
| Third-party integration | Isolates external component failures |

Avoid adding boundaries around every small component without a meaningful isolation requirement.

# 🗁 What Error Boundaries Do Not Catch

React Error Boundaries do not catch every type of JavaScript error.

They primarily catch errors thrown during rendering and certain React-managed lifecycle processing in descendant components.

They do not automatically catch:

* Event handler errors.
* Arbitrary asynchronous callback errors.
* Errors from `setTimeout` callbacks.
* Errors from promise rejections outside React's supported error-handling mechanisms.
* Errors thrown inside the Error Boundary itself.

Example of an event handler error:

```tsx
function SaveButton() {
  function handleClick() {
    throw new Error("Save failed");
  }

  return (
    <button onClick={handleClick}>
      Save
    </button>
  );
}
```

An Error Boundary surrounding `SaveButton` does not catch this event handler error.

Handle it directly:

```tsx
function SaveButton() {
  const handleClick = async () => {
    try {
      await saveData();
    } catch (error) {
      console.error("Unable to save:", error);
    }
  };

  return (
    <button onClick={handleClick}>
      Save
    </button>
  );
}
```

The distinction is important:

* Error Boundaries handle certain rendering failures.
* `try...catch` handles synchronous errors within its execution scope.
* Promise rejection handling manages asynchronous failures.
* API error states should be handled through the data-fetching layer.

React also provides mechanisms for integrating certain asynchronous errors with Error Boundaries, but ordinary promises and event handlers do not automatically become boundary-caught errors.

# 🗁 Error Boundaries and Data Fetching

Data-fetching failures should generally be represented as explicit application states.

For example:

```tsx
interface User {
  id: string;
  name: string;
}

async function getUser(): Promise<User> {
  const response = await fetch("/api/user");

  if (!response.ok) {
    throw new Error("Failed to fetch user");
  }

  return response.json();
}
```

A component can handle the failure:

```tsx
import { useEffect, useState } from "react";

export function UserProfile() {
  const [user, setUser] = useState<User | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    let active = true;

    getUser()
      .then((result) => {
        if (active) {
          setUser(result);
        }
      })
      .catch(() => {
        if (active) {
          setError("Unable to load the user.");
        }
      })
      .finally(() => {
        if (active) {
          setLoading(false);
        }
      });

    return () => {
      active = false;
    };
  }, []);

  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p role="alert">{error}</p>;
  }

  if (!user) {
    return <p>User not found.</p>;
  }

  return <h2>{user.name}</h2>;
}
```

This example handles the rejected promise within the component instead of expecting an Error Boundary to catch it.

Some data-fetching libraries provide integration that can throw errors during rendering so an Error Boundary can handle them. This behavior depends on the library and its configuration.

# 🗁 Error Boundaries and Suspense

React Suspense and Error Boundaries solve different problems.

**Suspense** handles pending work by displaying fallback UI while a supported dependency is loading.

**Error Boundaries** handle certain failures by displaying fallback UI when descendant rendering throws an error.

Example:

```tsx
import { Suspense, lazy } from "react";

const Reports = lazy(() => import("./Reports"));

export function ReportsPage() {
  return (
    <ErrorBoundary>
      <Suspense fallback={<p>Loading reports...</p>}>
        <Reports />
      </Suspense>
    </ErrorBoundary>
  );
}
```

The two mechanisms complement each other:

| Mechanism | Handles |
| --- | --- |
| Suspense | Supported pending rendering work |
| Error Boundary | Caught rendering errors |

A lazy component's loading failure can be handled by an Error Boundary.

# 🗁 Error Boundaries and React Architecture

Error Boundaries are not merely UI components. They are part of frontend fault-isolation architecture.

A large application should define error boundaries around meaningful system boundaries.

For example:

```text
Application
│
├── Global Error Boundary
│
├── Navigation
│
├── Dashboard Route
│   │
│   ├── Dashboard Error Boundary
│   │   └── Dashboard Content
│   │
│   └── Chart Error Boundary
│       └── Analytics Chart
│
├── Products Route
│   │
│   └── Products Error Boundary
│       └── Product List
│
└── Footer
```

This architecture provides multiple levels of protection.

The global boundary acts as a final fallback, while smaller boundaries isolate individual application areas.

Error boundaries should follow feature ownership and recovery requirements rather than arbitrary component nesting.

# 🗁 Error Boundaries in Next.js

Next.js provides route-segment error handling through special error files.

In the App Router, an `error.tsx` file creates an error boundary for its route segment and descendant segments.

Example:

```text
app/
├── layout.tsx
├── page.tsx
│
├── dashboard/
│   ├── page.tsx
│   └── error.tsx
│
└── products/
    ├── page.tsx
    └── error.tsx
```

A dashboard error boundary:

```tsx
"use client";

export default function DashboardError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <section role="alert">
      <h2>Dashboard unavailable</h2>

      <p>
        Something went wrong while rendering this page.
      </p>

      <button onClick={() => reset()}>
        Try again
      </button>
    </section>
  );
}
```

Important details:

* `error.tsx` must be a Client Component.
* `reset()` retries rendering the affected segment.
* The error boundary does not catch errors thrown by its own layout at the same segment level.
* Errors from a segment's layout and template can be caught by a parent segment's error boundary.
* Root layout failures require special handling.

For failures involving the root layout, Next.js provides `global-error.tsx`.

Example:

```tsx
"use client";

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <html lang="en">
      <body>
        <main>
          <h1>Application error</h1>

          <button onClick={reset}>
            Try again
          </button>
        </main>
      </body>
    </html>
  );
}
```

`global-error.tsx` replaces the root layout when active, so it must provide its own `<html>` and `<body>` elements.

Next.js error handling also distinguishes rendering errors from errors that occur in Server Actions, Route Handlers, and other server-side operations. Those require appropriate handling at their respective execution boundaries.

# 🗁 Error Boundaries and Testing

Error boundaries should be tested to verify that they isolate rendering failures correctly.

Example component that throws:

```tsx
export function BrokenComponent() {
  throw new Error("Rendering failed");
}
```

Example test using React Testing Library and Vitest:

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { ErrorBoundary } from "./ErrorBoundary";
import { BrokenComponent } from "./BrokenComponent";

describe("ErrorBoundary", () => {
  it("renders fallback UI when a child throws", () => {
    vi.spyOn(console, "error").mockImplementation(() => {});

    render(
      <ErrorBoundary fallback={<p>Something went wrong</p>}>
        <BrokenComponent />
      </ErrorBoundary>
    );

    expect(
      screen.getByText("Something went wrong")
    ).toBeInTheDocument();

    vi.restoreAllMocks();
  });
});
```

Depending on the testing environment, React may log caught errors to the console. Suppressing expected error output keeps test results readable.

Useful testing scenarios:

* A descendant throws during rendering.
* Fallback UI appears.
* Unrelated application sections remain visible.
* Resetting the boundary retries rendering.
* Error logging receives the expected error.
* A failure in one feature does not break another feature.

# 🗁 Common Mistakes

**Using Error Boundaries for every error**

Error Boundaries do not replace ordinary error handling for API requests, event handlers, or arbitrary asynchronous operations.

**Creating only one application-level boundary**

A single boundary may isolate the entire application but cannot provide granular recovery for independent features.

**Displaying technical error details**

Showing raw stack traces to users can expose implementation details and create a confusing experience.

**Ignoring error logging**

A fallback screen without monitoring may hide important production failures from developers.

**Assuming reset fixes the problem**

Resetting a boundary only retries rendering. It does not automatically repair the underlying failure.

**Putting unreliable fallback logic inside the failing component**

Fallback UI should remain independent of the component that failed.

**Using boundaries as a replacement for validation**

Invalid user input, missing records, and expected business errors should usually be handled through normal application logic.

# 🗁 Best Practices

* Add a global Error Boundary as a final safety net.
* Place feature-level boundaries around independent UI sections.
* Use route-level boundaries where appropriate.
* Keep fallback interfaces simple and accessible.
* Log production errors with useful diagnostic context.
* Avoid exposing sensitive technical details.
* Provide recovery actions when retrying makes sense.
* Handle API failures explicitly.
* Use Suspense for supported loading states.
* Test error isolation and recovery behavior.
* Avoid unnecessary boundary nesting.
* Treat error handling as part of application architecture.

# 🗁 Practical Exercises

**Exercise: Create an Error Boundary**

Build a class-based Error Boundary using `getDerivedStateFromError()` and `componentDidCatch()`.

**Exercise: Isolate Dashboard Widgets**

Create a dashboard containing three widgets.

Wrap each widget in a separate Error Boundary and intentionally break one widget.

Verify that the other widgets remain visible.

**Exercise: Implement Recovery**

Add a reset button that clears the boundary's error state and retries rendering.

**Exercise: Handle an API Failure**

Create a component that fetches data from an API.

Implement loading, success, and error states without relying on an Error Boundary to catch promise rejections.

**Exercise: Integrate Suspense**

Use `React.lazy()` and `Suspense` with an Error Boundary.

Observe how loading failures and rendering failures are handled differently.

**Exercise: Implement Next.js Route Error Handling**

Create an `error.tsx` file inside a route segment and test its fallback and reset behavior.

**Exercise: Test Error Isolation**

Write tests that verify a rendering failure in one feature does not remove unrelated application sections.

# 🗁 Key Takeaways

* Error Boundaries isolate certain rendering failures in React component trees.
* React Error Boundaries use `getDerivedStateFromError()` and `componentDidCatch()`.
* Fallback UI provides a controlled response to component failures.
* Boundaries can be placed at application, route, feature, or component levels.
* Error Boundaries do not automatically catch event handler errors or arbitrary asynchronous failures.
* API errors should usually be handled explicitly through application state.
* Suspense handles supported pending work, while Error Boundaries handle caught failures.
* Next.js provides `error.tsx` and `global-error.tsx` for route-level and root-level error handling.
* Error monitoring helps developers diagnose production failures.
* Good error-boundary placement improves fault isolation and application resilience.

Error boundaries are an essential part of resilient frontend architecture. They allow applications to contain failures, preserve unaffected functionality, and provide users with a predictable recovery experience.
