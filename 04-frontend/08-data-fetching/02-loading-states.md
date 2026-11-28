# Loading States

Loading states represent the different stages of an asynchronous operation while an application retrieves or processes data.

Frontend applications frequently depend on external APIs, databases, authentication services, file uploads, and other asynchronous operations. These operations do not complete instantly.

Without proper loading states, users may see empty screens, outdated information, unresponsive buttons, or interfaces that appear broken.

A well-designed loading strategy communicates what the application is doing, prevents accidental repeated actions, and maintains a consistent user experience.

# 🗁 Understanding Loading States

A typical data-fetching operation has several possible states:

* **Idle:** No request has started.
* **Loading:** A request is currently running.
* **Success:** The request completed successfully.
* **Error:** The request failed.
* **Refreshing:** Existing data is being updated.
* **Submitting:** A form or mutation is being processed.

These states describe the lifecycle of asynchronous operations.

For example:

```text
          IDLE
            |
            | Start request
            v
         LOADING
         /     \
        /       \
   Success     Error
      |           |
      v           v
   SUCCESS      ERROR
      |           |
      |           | Retry
      |           |
      |           v
      |        LOADING
      |
      | Refresh
      v
   REFRESHING
      |
      +------> SUCCESS
```

The interface should respond appropriately to each state.

# 🗁 Why Loading States Matter

Loading states improve frontend applications in several ways.

**User feedback**

Users know that an operation has started and that the application is responding.

**Perceived performance**

An informative loading indicator makes waiting feel more predictable, even when the actual network duration remains unchanged.

**Preventing duplicate actions**

Disabling a submit button while a request is running helps prevent accidental repeated submissions.

**Maintaining layout stability**

Skeleton screens and reserved content areas reduce sudden layout changes.

**Better error recovery**

A properly managed lifecycle makes it easier to offer retry actions when requests fail.

# 🗁 Managing Loading State with React

React's `useState` can represent the loading lifecycle.

```tsx
import { useEffect, useState } from "react";

interface User {
  id: number;
  name: string;
  email: string;
}

function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(false);

  useEffect(() => {
    async function fetchUsers() {
      setIsLoading(true);

      try {
        const response = await fetch("/api/users");

        if (!response.ok) {
          throw new Error("Unable to fetch users");
        }

        const data: User[] = await response.json();

        setUsers(data);
      } catch (error) {
        console.error(error);
      } finally {
        setIsLoading(false);
      }
    }

    fetchUsers();
  }, []);

  if (isLoading) {
    return <p>Loading users...</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

The important part is the `finally` block.

It executes after the operation succeeds or fails, ensuring that the loading state is reset.

Without it, a failed request could leave the interface stuck in a loading state.

# 🗁 Managing Multiple Request States

A boolean loading variable is sufficient for simple operations, but more complex applications benefit from explicit request states.

```tsx
type RequestStatus =
  | "idle"
  | "loading"
  | "success"
  | "error";

function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [status, setStatus] =
    useState<RequestStatus>("idle");

  async function fetchUsers() {
    setStatus("loading");

    try {
      const response = await fetch("/api/users");

      if (!response.ok) {
        throw new Error("Unable to fetch users");
      }

      const data: User[] = await response.json();

      setUsers(data);
      setStatus("success");
    } catch {
      setStatus("error");
    }
  }

  if (status === "idle") {
    return <button onClick={fetchUsers}>Load users</button>;
  }

  if (status === "loading") {
    return <p>Loading users...</p>;
  }

  if (status === "error") {
    return (
      <div>
        <p>Unable to load users.</p>
        <button onClick={fetchUsers}>Retry</button>
      </div>
    );
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

An explicit state model makes it easier to distinguish between different request outcomes.

However, this example intentionally focuses on the state lifecycle. Production components should also consider cancellation and whether previously loaded data should remain visible after an error.

# 🗁 Avoiding Inconsistent Loading States

Consider the following implementation:

```tsx
async function fetchUsers() {
  setIsLoading(true);

  const response = await fetch("/api/users");

  const data = await response.json();

  setUsers(data);

  setIsLoading(false);
}
```

If the request fails, execution stops before `setIsLoading(false)`.

The interface may remain stuck.

A safer implementation:

```tsx
async function fetchUsers() {
  setIsLoading(true);

  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Request failed");
    }

    const data = await response.json();

    setUsers(data);
  } catch (error) {
    console.error(error);
  } finally {
    setIsLoading(false);
  }
}
```

The `finally` block ensures cleanup regardless of the outcome.

# 🗁 Full-Page Loading Indicators

A full-page loading indicator is useful when the application cannot display meaningful content until a critical operation finishes.

Example:

```tsx
function FullPageLoader() {
  return (
    <main className="flex min-h-screen items-center justify-center">
      <div className="text-center">
        <div
          className="mx-auto h-10 w-10 animate-spin rounded-full border-4 border-gray-300 border-t-blue-600"
          role="status"
          aria-label="Loading"
        />

        <p className="mt-4 text-gray-600">
          Loading application...
        </p>
      </div>
    </main>
  );
}
```

Use full-page loading indicators selectively.

They are appropriate for:

* Initial application bootstrapping.
* Critical authentication checks.
* Essential route-level data.
* Operations that prevent the primary interface from rendering.

Avoid replacing an entire page when only a small section needs updating.

# 🗁 Inline Loading Indicators

Inline loading indicators appear within a specific component or content area.

Example:

```tsx
function ProductList() {
  const [isLoading, setIsLoading] = useState(true);

  if (isLoading) {
    return (
      <div className="py-8 text-center">
        <p>Loading products...</p>
      </div>
    );
  }

  return <div>{/* Product list */}</div>;
}
```

Inline loading is appropriate for:

* Product lists.
* Search results.
* Dashboard widgets.
* Comments.
* Notifications.
* Individual cards.

It allows the rest of the application to remain usable.

# 🗁 Skeleton Loading

Skeleton loading displays placeholder shapes that approximate the layout of content before the actual data arrives.

Unlike a traditional spinner, a skeleton provides an indication of the structure that will appear.

Example:

```tsx
function UserCardSkeleton() {
  return (
    <div className="animate-pulse rounded-lg border p-4">
      <div className="mb-4 h-12 w-12 rounded-full bg-gray-200" />

      <div className="mb-2 h-4 w-32 rounded bg-gray-200" />

      <div className="h-3 w-48 rounded bg-gray-200" />
    </div>
  );
}
```

Render multiple skeletons:

```tsx
function UserListSkeleton() {
  return (
    <div className="grid gap-4">
      {Array.from({ length: 4 }).map((_, index) => (
        <UserCardSkeleton key={index} />
      ))}
    </div>
  );
}
```

Use skeletons when the approximate content layout is known.

Advantages:

* Communicates the expected content structure.
* Reduces perceived waiting time.
* Helps maintain layout consistency.
* Provides a more contextual loading experience.

Avoid creating skeletons that are significantly different from the final content layout.

# 🗁 Spinner Loading Indicators

A spinner is a compact indicator that communicates ongoing activity.

```tsx
function Spinner() {
  return (
    <div
      className="h-6 w-6 animate-spin rounded-full border-2 border-gray-300 border-t-blue-600"
      role="status"
      aria-label="Loading"
    />
  );
}
```

Spinners are useful for short operations where the content structure is not important.

Examples:

* Loading a small dropdown.
* Refreshing a button's data.
* Submitting a simple action.
* Performing a background operation.

A spinner should communicate progress without unnecessarily dominating the interface.

# 🗁 Button Loading States

Buttons should communicate when an operation is being processed.

For example, a login button should prevent repeated submissions while authentication is running.

```tsx
import { useState } from "react";

function LoginButton() {
  const [isSubmitting, setIsSubmitting] = useState(false);

  async function handleLogin() {
    if (isSubmitting) {
      return;
    }

    setIsSubmitting(true);

    try {
      const response = await fetch("/api/login", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          email: "user@example.com",
          password: "password",
        }),
      });

      if (!response.ok) {
        throw new Error("Login failed");
      }

      console.log("Login successful");
    } catch (error) {
      console.error(error);
    } finally {
      setIsSubmitting(false);
    }
  }

  return (
    <button
      type="button"
      onClick={handleLogin}
      disabled={isSubmitting}
      className="rounded bg-blue-600 px-4 py-2 text-white disabled:opacity-50"
    >
      {isSubmitting ? "Signing in..." : "Sign in"}
    </button>
  );
}
```

A production login form should use controlled input fields and appropriate authentication handling. The important loading-state pattern is disabling the action while the request is active.

# 🗁 Form Submission Loading States

Forms often need more detailed feedback than a simple loading indicator.

A form submission lifecycle may include:

```text
IDLE
  |
  v
SUBMITTING
  |
  +------> SUCCESS
  |
  +------> ERROR
```

Example:

```tsx
import { useState } from "react";

function ContactForm() {
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [message, setMessage] = useState("");

  async function handleSubmit(
    event: React.FormEvent<HTMLFormElement>,
  ) {
    event.preventDefault();

    if (isSubmitting) {
      return;
    }

    const formData = new FormData(event.currentTarget);

    setIsSubmitting(true);
    setMessage("");

    try {
      const response = await fetch("/api/contact", {
        method: "POST",
        body: formData,
      });

      if (!response.ok) {
        throw new Error("Submission failed");
      }

      setMessage("Message sent successfully.");
      event.currentTarget.reset();
    } catch {
      setMessage("Unable to send your message.");
    } finally {
      setIsSubmitting(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="email"
        type="email"
        required
        placeholder="Email address"
      />

      <textarea
        name="message"
        required
        placeholder="Your message"
      />

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Sending..." : "Send message"}
      </button>

      <p aria-live="polite">{message}</p>
    </form>
  );
}
```

Notice that `FormData` is sent directly. The browser generates the appropriate multipart content type and boundary.

Do not manually set `Content-Type: multipart/form-data` when sending browser-generated `FormData`.

# 🗁 Refreshing Existing Data

Not every request requires hiding the existing content.

For example, a dashboard may already contain useful information while a background refresh is running.

Instead of replacing the entire interface with a spinner, keep the previous data visible and indicate that it is being refreshed.

```tsx
function Dashboard() {
  const [data, setData] = useState<DashboardData | null>(null);
  const [isRefreshing, setIsRefreshing] = useState(false);

  async function refreshDashboard() {
    setIsRefreshing(true);

    try {
      const response = await fetch("/api/dashboard");

      if (!response.ok) {
        throw new Error("Refresh failed");
      }

      const result: DashboardData = await response.json();

      setData(result);
    } catch (error) {
      console.error(error);
    } finally {
      setIsRefreshing(false);
    }
  }

  return (
    <section>
      <button
        onClick={refreshDashboard}
        disabled={isRefreshing}
      >
        {isRefreshing ? "Refreshing..." : "Refresh"}
      </button>

      {data && <DashboardContent data={data} />}
    </section>
  );
}
```

This pattern is especially useful for dashboards, analytics, notification panels, and live information interfaces.

# 🗁 Loading States with TanStack Query

TanStack Query provides request-state information through its query result.

```tsx
import { useQuery } from "@tanstack/react-query";

function Users() {
  const {
    data,
    error,
    isPending,
    isFetching,
    isError,
  } = useQuery({
    queryKey: ["users"],
    queryFn: async () => {
      const response = await fetch("/api/users");

      if (!response.ok) {
        throw new Error("Unable to fetch users");
      }

      return response.json() as Promise<User[]>;
    },
  });

  if (isPending) {
    return <p>Loading users...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <section>
      {isFetching && <small>Updating data...</small>}

      <ul>
        {data.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

Important query properties:

| Property | Meaning |
| --- | --- |
| `isPending` | The query has no successful data yet and is pending |
| `isFetching` | The query function is currently executing |
| `isError` | The query encountered an error |
| `isSuccess` | The query has successfully completed |
| `data` | The returned data, when available |
| `error` | The associated error, when present |

The distinction between `isPending` and `isFetching` matters.

A query may already have data while a background refetch is running. In that situation, `isFetching` can be true while the previous data remains available.

# 🗁 Loading States with React Router

React Router provides navigation and data-fetching state through its router APIs.

For example, `useNavigation` exposes the current navigation state.

```tsx
import { Outlet, useNavigation } from "react-router";

function RootLayout() {
  const navigation = useNavigation();

  const isNavigating = navigation.state === "loading";

  return (
    <>
      {isNavigating && (
        <div role="status">
          Loading page...
        </div>
      )}

      <Outlet />
    </>
  );
}
```

The navigation state can have these values:

| State | Meaning |
| --- | --- |
| `idle` | No navigation or submission is active |
| `loading` | Route data is being loaded during navigation |
| `submitting` | A route action is being submitted |

This is particularly useful when using route loaders and actions.

For individual submissions, `useFetcher` provides a separate state for operations that do not require normal navigation.

# 🗁 Loading States in Next.js

Next.js App Router provides built-in loading UI through `loading.tsx`.

Example project structure:

```text
app/
├── dashboard/
│   ├── loading.tsx
│   ├── page.tsx
│   └── layout.tsx
└── layout.tsx
```

Create a loading component:

```tsx
export default function Loading() {
  return (
    <main className="p-6">
      <p>Loading dashboard...</p>
    </main>
  );
}
```

Next.js automatically uses this component as a Suspense fallback for the corresponding route segment.

This allows the application to display loading UI while the segment's content is being prepared.

A more detailed skeleton can also be used:

```tsx
export default function Loading() {
  return (
    <div className="space-y-4 p-6 animate-pulse">
      <div className="h-8 w-48 rounded bg-gray-200" />

      <div className="grid grid-cols-3 gap-4">
        <div className="h-24 rounded bg-gray-200" />
        <div className="h-24 rounded bg-gray-200" />
        <div className="h-24 rounded bg-gray-200" />
      </div>

      <div className="h-64 rounded bg-gray-200" />
    </div>
  );
}
```

The loading component should resemble the final page structure.

# 🗁 Accessible Loading Indicators

Loading feedback should also be understandable to users who rely on assistive technologies.

Use semantic status information:

```tsx
function LoadingMessage() {
  return (
    <div role="status" aria-live="polite">
      <span className="animate-spin" aria-hidden="true">
        Loading...
      </span>
    </div>
  );
}
```

Important accessibility considerations:

* Use `role="status"` for non-urgent status messages.
* Use `aria-live="polite"` when updates should be announced without interrupting the current activity.
* Provide meaningful text instead of relying only on animation.
* Use `aria-busy="true"` on a region while it is being updated when appropriate.
* Ensure disabled buttons remain visually distinguishable.
* Do not communicate loading state using color alone.
* Respect reduced-motion preferences when using animations.

Example:

```tsx
<section aria-busy={isLoading}>
  {isLoading ? (
    <p role="status">Loading products...</p>
  ) : (
    <ProductList products={products} />
  )}
</section>
```

# 🗁 Delayed Loading Indicators

Displaying a spinner for every short request can create unnecessary visual noise.

A request that finishes in 50 milliseconds does not always need a visible loading indicator.

One approach is to display the indicator only when loading lasts longer than a specified duration.

```tsx
import { useEffect, useState } from "react";

function useDelayedLoading(
  isLoading: boolean,
  delay = 300,
) {
  const [showLoading, setShowLoading] = useState(false);

  useEffect(() => {
    if (!isLoading) {
      setShowLoading(false);
      return;
    }

    const timer = setTimeout(() => {
      setShowLoading(true);
    }, delay);

    return () => {
      clearTimeout(timer);
    };
  }, [isLoading, delay]);

  return showLoading;
}
```

Usage:

```tsx
const showLoading = useDelayedLoading(isLoading, 300);

return (
  <div>
    {showLoading && <Spinner />}
    <ProductList products={products} />
  </div>
);
```

This helps avoid flashing loading indicators for very fast requests.

# 🗁 Global Loading Indicators

Some applications use a global loading indicator to communicate navigation or application-wide activity.

A global loading system should not automatically replace local loading states.

For example:

```text
Application
├── Global Navigation Progress
├── Dashboard
│   ├── Revenue Widget Loading
│   ├── Users Widget Loading
│   └── Activity Widget Loading
└── Notification Panel Loading
```

Different operations can run independently.

A dashboard may finish loading its revenue widget while the activity widget is still fetching data.

A single global boolean cannot accurately represent all these independent operations.

Use a global indicator for genuinely global activity and local indicators for individual features.

# 🗁 Common Loading State Mistakes

**Using a full-page spinner for every request**

This hides useful content unnecessarily.

**Forgetting to reset loading state**

Always handle cleanup in a `finally` block or an equivalent lifecycle mechanism.

**Using only a boolean for complex asynchronous workflows**

Explicit states can make complicated operations easier to reason about.

**Showing a spinner for extremely short operations**

Unnecessary indicators create visual noise.

**Allowing repeated form submissions**

Disable or otherwise protect actions while important mutations are running.

**Replacing existing data during background refreshes**

Keep useful data visible when appropriate.

**Ignoring accessibility**

Loading animations should have meaningful status information.

**Using one global loading variable for independent requests**

Separate request lifecycles should be managed independently.

# 🗁 Best Practices

* Represent asynchronous operations with clear states.
* Use `finally` for reliable loading-state cleanup.
* Choose indicators according to the context and duration of an operation.
* Prefer skeletons when the final content structure is predictable.
* Use inline loading for independent sections.
* Disable duplicate submission actions while mutations are running.
* Keep existing content visible during background refreshes when appropriate.
* Use delayed indicators to prevent unnecessary flashing.
* Separate global navigation activity from component-level activity.
* Use accessible status messages.
* Respect reduced-motion preferences.
* Use React Router and Next.js loading mechanisms when appropriate.
* Prefer server-state libraries when they simplify complex asynchronous workflows.

# 🗁 Practical Exercises

**Exercise: Build a loading button**

Create a reusable button component that:

* Accepts an `isLoading` prop.
* Displays a spinner while loading.
* Changes its label during submission.
* Prevents repeated clicks.
* Supports disabled states.

**Exercise: Build a skeleton layout**

Create skeleton components for:

* User cards.
* Product cards.
* Dashboard statistics.
* Table rows.

Make each skeleton resemble its final content layout.

**Exercise: Implement independent loading states**

Build a dashboard with three separate widgets. Each widget should fetch its data independently and display its own loading indicator.

**Exercise: Implement background refreshing**

Create a data list that keeps previously loaded information visible while fetching updated information.

**Exercise: Add accessible loading feedback**

Use `role="status"`, `aria-live`, and `aria-busy` appropriately.

**Exercise: Integrate TanStack Query**

Use `isPending` for initial loading and `isFetching` for background fetching. Compare the two states.

# 🗁 Key Takeaways

* Loading states communicate the lifecycle of asynchronous operations.
* Idle, loading, success, and error are common request states.
* `finally` helps ensure loading indicators are reset.
* Full-page, inline, skeleton, and spinner indicators serve different purposes.
* Button loading states help prevent duplicate submissions.
* Background refreshing should preserve useful existing content when appropriate.
* TanStack Query and React Router provide built-in request and navigation state.
* Next.js App Router supports route-level loading UI through `loading.tsx`.
* Accessible loading feedback should communicate status to assistive technologies.
* Independent operations should have independent loading states.
