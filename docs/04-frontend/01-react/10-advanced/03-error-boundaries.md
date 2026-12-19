# Error Boundaries in React

Error Boundaries are React components that catch JavaScript errors occurring during the rendering process of their child component tree and display a fallback interface instead of allowing the entire affected part of the application to crash.

They help applications recover gracefully from unexpected rendering errors.

Common use cases include:

* Handling component rendering failures.
* Displaying fallback interfaces.
* Isolating errors between application sections.
* Preventing an entire page from becoming unusable.
* Providing retry mechanisms.
* Reporting errors to monitoring services.

Error Boundaries are an important part of building reliable and maintainable React applications.

# 🗁 Understanding the Problem

Consider an application containing several components:

```jsx
function App() {
  return (
    <div>
      <Header />
      <Dashboard />
      <Sidebar />
      <Footer />
    </div>
  );
}
```

Suppose the `Dashboard` component throws an error during rendering.

Without an Error Boundary, the error can cause the affected React component tree to be removed from the screen.

This can make the application unusable.

An Error Boundary can isolate the failure:

```text
Application
    |
    v
Error Boundary
    |
    +----------------+
    |                |
    v                v
  Header          Dashboard
                     |
                     v
                  Error
                     |
                     v
               Fallback UI
```

Instead of losing the entire application interface, React can display a fallback interface for the component tree managed by the boundary.

# 🗁 What Is an Error Boundary?

An Error Boundary is a React component that catches errors in its descendant components during rendering and certain lifecycle operations.

When an eligible error occurs, React activates the boundary's fallback UI.

An Error Boundary can:

* Catch rendering errors in descendant components.
* Catch errors thrown by descendant constructors.
* Catch errors in descendant lifecycle methods.
* Catch errors thrown while processing descendant components' constructors and rendering.

An Error Boundary cannot catch every type of JavaScript error.

For example, ordinary event-handler errors, asynchronous callback errors, and server-side rendering errors require other error-handling strategies.

# 🗁 Creating an Error Boundary

React provides Error Boundary functionality through class component lifecycle methods.

The two important methods are:

* `static getDerivedStateFromError()`
* `componentDidCatch()`

Example:

```jsx
import React from "react";

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);

    this.state = {
      hasError: false,
    };
  }

  static getDerivedStateFromError(error) {
    return {
      hasError: true,
    };
  }

  componentDidCatch(error, errorInfo) {
    console.error("Error caught:", error);

    console.error("Component stack:", errorInfo.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong.</h2>;
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

This component catches eligible errors from its descendants.

When an error occurs:

* React calls `getDerivedStateFromError()`.
* The boundary updates its state.
* React renders the fallback interface.
* React calls `componentDidCatch()` for error reporting.

# 🗁 Understanding getDerivedStateFromError

`getDerivedStateFromError()` is a static lifecycle method.

It allows an Error Boundary to update its state when a descendant throws an error.

Syntax:

```jsx
static getDerivedStateFromError(error) {
  return {
    hasError: true,
  };
}
```

The method receives the thrown error and returns an object containing the state updates.

It should remain free of side effects.

Use it to determine what fallback UI should be rendered.

Do not perform logging or network requests inside this method.

# 🗁 Understanding componentDidCatch

`componentDidCatch()` is a lifecycle method called after React catches an error in a descendant component.

Syntax:

```jsx
componentDidCatch(error, errorInfo) {
  console.error(error);

  console.error(errorInfo.componentStack);
}
```

It receives:

* `error`: The thrown JavaScript error.
* `errorInfo`: Additional information, including the React component stack.

This method is useful for:

* Logging errors.
* Sending reports to monitoring services.
* Recording component stack information.
* Collecting diagnostic information.

Example:

```jsx
componentDidCatch(error, errorInfo) {
  reportErrorToService({
    message: error.message,
    componentStack: errorInfo.componentStack,
  });
}
```

The reporting function represents an application-specific monitoring integration.

# 🗁 Using an Error Boundary

Create a component that intentionally throws an error.

```jsx
function UserProfile() {
  throw new Error("Unable to load user profile");

  return <h1>User Profile</h1>;
}
```

Wrap it with an Error Boundary:

```jsx
import ErrorBoundary from "./ErrorBoundary";
import UserProfile from "./UserProfile";

function App() {
  return (
    <div>
      <h1>Application</h1>

      <ErrorBoundary>
        <UserProfile />
      </ErrorBoundary>
    </div>
  );
}

export default App;
```

The boundary catches the rendering error and displays its fallback interface.

The component tree outside the boundary can continue rendering.

# 🗁 Customizing Fallback UI

A fallback interface should explain that something went wrong and provide a useful next step.

Example:

```jsx
class ErrorBoundary extends React.Component {
  state = {
    hasError: false,
  };

  static getDerivedStateFromError() {
    return {
      hasError: true,
    };
  }

  render() {
    if (this.state.hasError) {
      return (
        <div role="alert">
          <h2>Something went wrong.</h2>

          <p>
            We could not display this section.
          </p>

          <button
            onClick={() => window.location.reload()}
          >
            Reload Page
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

A full-page reload is one possible recovery mechanism, but it is not always the best choice.

For example, a dashboard widget may be recoverable without refreshing the entire application.

# 🗁 Adding a Retry Mechanism

An Error Boundary can reset its state to allow the affected component tree to render again.

Example:

```jsx
import React from "react";

class ErrorBoundary extends React.Component {
  state = {
    hasError: false,
  };

  static getDerivedStateFromError() {
    return {
      hasError: true,
    };
  }

  handleRetry = () => {
    this.setState({
      hasError: false,
    });
  };

  render() {
    if (this.state.hasError) {
      return (
        <div role="alert">
          <h2>Something went wrong.</h2>

          <button onClick={this.handleRetry}>
            Try Again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

Resetting the boundary allows React to attempt rendering its children again.

However, retrying does not automatically resolve the original problem.

If the same error condition still exists, the component may throw again.

A useful retry mechanism should also reset or update the underlying state that caused the failure.

# 🗁 Resetting an Error Boundary When Props Change

Sometimes an error should be cleared when the application switches to a different resource.

For example, a product details component may fail for one product but work correctly for another.

A common strategy is to give the boundary a changing React `key`.

```jsx
function ProductPage({ productId }) {
  return (
    <ErrorBoundary key={productId}>
      <ProductDetails productId={productId} />
    </ErrorBoundary>
  );
}
```

When `productId` changes, React creates a new boundary instance.

Its error state starts from the initial value.

This is a simple and effective way to reset an Error Boundary when its identity changes.

# 🗁 Placing Error Boundaries in an Application

Error Boundaries should be placed according to application architecture.

One boundary around the entire application can provide a global fallback.

However, smaller boundaries can isolate failures more effectively.

Example:

```jsx
function App() {
  return (
    <ErrorBoundary>
      <ApplicationLayout>
        <Header />

        <ErrorBoundary>
          <Dashboard />
        </ErrorBoundary>

        <ErrorBoundary>
          <Notifications />
        </ErrorBoundary>

        <Footer />
      </ApplicationLayout>
    </ErrorBoundary>
  );
}
```

If the dashboard fails, the notifications and other sections can remain available.

A useful strategy is to create boundaries around independent application features.

# 🗁 Global and Feature-Level Error Boundaries

**Global Error Boundary**

Provides a fallback for unexpected errors affecting the main application tree.

Common responsibilities:

* Display a general error page.
* Prevent an unhandled rendering failure from removing the entire interface.
* Report critical application errors.

**Feature-Level Error Boundary**

Protects a particular application section.

Common responsibilities:

* Isolate dashboard failures.
* Protect complex forms.
* Handle widget failures.
* Allow independent sections to recover.

Example architecture:

```text
Application
    |
    v
Global Error Boundary
    |
    v
Application Layout
    |
    +------------------+
    |                  |
    v                  v
Dashboard Boundary  Profile Boundary
    |                  |
    v                  v
Dashboard           Profile
    |
    v
Widget Boundary
    |
    v
Widget
```

Using boundaries at meaningful architectural boundaries improves fault isolation.

# 🗁 What Error Boundaries Cannot Catch

Error Boundaries do not catch every JavaScript error.

Important exceptions include:

**Event handler errors**

Errors thrown inside event handlers are not caught by Error Boundaries.

```jsx
function Button() {
  function handleClick() {
    throw new Error("Click failed");
  }

  return (
    <button onClick={handleClick}>
      Click
    </button>
  );
}
```

Handle these errors using ordinary `try...catch` logic or an appropriate asynchronous error-handling strategy.

**Asynchronous errors**

Errors thrown later inside timers, promises, or other asynchronous callbacks are not automatically caught.

```jsx
function Example() {
  function handleClick() {
    setTimeout(() => {
      throw new Error("Asynchronous error");
    }, 1000);
  }

  return <button onClick={handleClick}>Run</button>;
}
```

Use `try...catch` inside the asynchronous operation where appropriate.

**Server-side rendering errors**

Error Boundaries do not provide the same protection for errors occurring during server-side rendering.

Server frameworks and rendering infrastructure need their own error-handling mechanisms.

**Errors thrown by the boundary itself**

A boundary cannot reliably catch errors thrown by its own rendering or error-handling implementation.

An ancestor boundary may catch an eligible error thrown by a descendant boundary.

**Errors outside the React component tree**

Errors in unrelated browser scripts or external code are not automatically caught by React Error Boundaries.

# 🗁 Handling Asynchronous Errors

For asynchronous operations, handle failures where the operation executes.

Example:

```jsx
function SaveButton() {
  async function handleSave() {
    try {
      const response = await fetch("/api/save", {
        method: "POST",
      });

      if (!response.ok) {
        throw new Error("Unable to save data");
      }

      console.log("Saved successfully");
    } catch (error) {
      console.error("Save failed:", error);
    }
  }

  return (
    <button onClick={handleSave}>
      Save
    </button>
  );
}
```

If an application needs an asynchronous failure to reach an Error Boundary, it can store the error in state and throw it during a subsequent render.

Example:

```jsx
import { useState } from "react";

function AsyncComponent() {
  const [error, setError] = useState(null);

  async function loadData() {
    try {
      const response = await fetch("/api/data");

      if (!response.ok) {
        throw new Error("Unable to load data");
      }
    } catch (err) {
      setError(err);
    }
  }

  if (error) {
    throw error;
  }

  return (
    <button onClick={loadData}>
      Load Data
    </button>
  );
}
```

When `error` is set, the next render throws it.

An ancestor Error Boundary can then catch the rendering error.

This technique should be used deliberately. For ordinary request failures, displaying an inline error state is often more appropriate than triggering a rendering failure.

# 🗁 Error Boundaries and React Router

Routing applications also need error-handling strategies.

React Router provides route-level error handling through route error elements and related APIs.

Example:

```jsx
import {
  createBrowserRouter,
  RouterProvider,
} from "react-router-dom";

function RootLayout() {
  return <h1>Application</h1>;
}

function RouteError() {
  return (
    <div role="alert">
      <h2>Page could not be loaded.</h2>
    </div>
  );
}

const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    errorElement: <RouteError />,
  },
]);

function App() {
  return <RouterProvider router={router} />;
}
```

Route error boundaries handle errors associated with route rendering and supported data-router operations.

They complement general React Error Boundaries rather than making all other error-handling strategies unnecessary.

# 🗁 Error Boundaries and Next.js

Next.js provides file-based error-handling conventions.

In the App Router, an `error.js` or `error.tsx` file defines an error boundary for a route segment.

Example:

```jsx
"use client";

export default function Error({
  error,
  reset,
}) {
  return (
    <div role="alert">
      <h2>Something went wrong.</h2>

      <button onClick={() => reset()}>
        Try Again
      </button>
    </div>
  );
}
```

The `reset` function attempts to recover by rendering the affected route segment again.

Next.js also provides `global-error.js` for handling errors at the root layout level.

These framework conventions are especially useful because they integrate error handling with routing and rendering architecture.

# 🗁 Error Logging and Monitoring

Error Boundaries can report rendering failures to monitoring services.

Useful information includes:

* Error message.
* Error stack.
* Component stack.
* Application version.
* Current route.
* Relevant diagnostic context.

Example:

```jsx
componentDidCatch(error, errorInfo) {
  console.error(error);

  reportErrorToService({
    message: error.message,
    stack: error.stack,
    componentStack: errorInfo.componentStack,
    route: window.location.pathname,
  });
}
```

Popular error monitoring services include:

* Sentry.
* Datadog.
* New Relic.
* Bugsnag.

Monitoring helps developers identify production failures that may not be reproducible in local development.

Avoid sending passwords, access tokens, or other sensitive user information in error reports.

# 🗁 Testing Error Boundaries

Error Boundaries should be tested to ensure they display fallback interfaces correctly.

Example component:

```jsx
function BrokenComponent() {
  throw new Error("Rendering failed");
}
```

Example test using React Testing Library:

```jsx
import {
  render,
  screen,
} from "@testing-library/react";

import ErrorBoundary from "./ErrorBoundary";
import BrokenComponent from "./BrokenComponent";

test("displays fallback when a child throws", () => {
  const consoleError = jest
    .spyOn(console, "error")
    .mockImplementation(() => {});

  render(
    <ErrorBoundary>
      <BrokenComponent />
    </ErrorBoundary>
  );

  expect(
    screen.getByText("Something went wrong.")
  ).toBeInTheDocument();

  consoleError.mockRestore();
});
```

The example uses Jest and React Testing Library.

In a Vitest project, the test setup and mocking API can be adapted accordingly.

Useful test scenarios include:

* Normal rendering.
* Rendering failures.
* Fallback UI.
* Retry behavior.
* Boundary reset.
* Nested boundaries.
* Error reporting.

# 🗁 Using react-error-boundary

The `react-error-boundary` library provides a convenient API for working with Error Boundaries.

Install it:

```bash
npm install react-error-boundary
```

Example:

```jsx
import {
  ErrorBoundary,
} from "react-error-boundary";

function Fallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <h2>Something went wrong.</h2>

      <p>{error.message}</p>

      <button onClick={resetErrorBoundary}>
        Try Again
      </button>
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary
      FallbackComponent={Fallback}
      onError={(error, info) => {
        console.error(error, info);
      }}
    >
      <Dashboard />
    </ErrorBoundary>
  );
}
```

The library provides features such as:

* Reusable fallback components.
* Reset behavior.
* Error callbacks.
* Reset keys.
* Hooks for triggering boundary recovery.

It can reduce the amount of boilerplate required when managing boundaries in a larger application.

# 🗁 Common Error Boundary Mistakes

**Expecting Error Boundaries to catch every error**

They do not automatically catch event-handler and asynchronous callback failures.

**Using only one global boundary**

A single boundary may provide insufficient isolation for complex applications.

**Showing technical errors directly to users**

Stack traces and internal implementation details should generally remain in logs.

**Providing no recovery mechanism**

Users should have an appropriate next step when a feature fails.

**Ignoring error monitoring**

Without production reporting, important failures may remain undiscovered.

**Resetting without addressing the cause**

A boundary reset simply attempts rendering again. It does not automatically repair the underlying problem.

**Using Error Boundaries instead of normal error states**

Expected API failures, validation errors, and other routine application conditions should usually be handled through ordinary state management.

# 🗁 Error Boundary Best Practices

* Create a reusable Error Boundary component.
* Use `getDerivedStateFromError` to control fallback rendering.
* Use `componentDidCatch` for error reporting.
* Place boundaries around meaningful application sections.
* Provide useful fallback interfaces.
* Implement recovery or retry behavior where appropriate.
* Reset boundaries when the relevant resource or component identity changes.
* Handle event-handler and asynchronous failures separately.
* Use route-level error handling when supported by the routing framework.
* Integrate production error monitoring.
* Avoid exposing sensitive implementation details.
* Test both error and recovery scenarios.

# 🗁 Practical Exercises

**Exercise: Create a Basic Error Boundary**

Build a reusable class-based Error Boundary.

* Implement `getDerivedStateFromError`.
* Implement `componentDidCatch`.
* Create a fallback interface.
* Test it with a component that intentionally throws.

**Exercise: Build Feature-Level Boundaries**

Create a dashboard containing multiple widgets.

* Add separate boundaries around each widget.
* Make one widget throw an error.
* Verify that other widgets remain available.
* Provide independent fallback interfaces.

**Exercise: Implement Retry Behavior**

Create a component that sometimes throws an error.

* Add a retry button.
* Reset the boundary.
* Resolve the underlying error condition.
* Verify that the component renders successfully after recovery.

**Exercise: Integrate Error Monitoring**

Create an error-reporting function.

* Capture the error message.
* Capture the component stack.
* Include the current route.
* Simulate an error.
* Verify that the report contains the expected diagnostic information.

**Exercise: Build a Route-Level Error Interface**

Create a React Router application.

* Add multiple routes.
* Configure route-level error handling.
* Create a fallback interface.
* Test missing routes and route rendering failures.

**Exercise: Test Error Recovery**

Use React Testing Library.

* Test normal component rendering.
* Test rendering errors.
* Verify fallback content.
* Test reset behavior.
* Verify that unaffected components remain visible.

# 🗁 Key Takeaways

* Error Boundaries catch eligible rendering errors in descendant components.
* They prevent many rendering failures from removing an entire application interface.
* `getDerivedStateFromError` updates the boundary state for fallback rendering.
* `componentDidCatch` provides an opportunity to log and report errors.
* Error Boundaries do not automatically catch event-handler or asynchronous callback errors.
* Multiple boundaries provide better fault isolation.
* Fallback interfaces should offer useful recovery options.
* React Router and Next.js provide additional route-level error-handling mechanisms.
* Error monitoring helps identify failures in production.
* Libraries such as `react-error-boundary` simplify reusable error handling.

Error Boundaries are a fundamental reliability mechanism in React. They allow applications to isolate rendering failures, preserve unaffected functionality, and provide users with a more resilient experience.
