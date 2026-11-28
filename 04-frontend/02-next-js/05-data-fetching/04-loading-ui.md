# Loading UI in Next.js

Loading UI is the visual feedback displayed while an application retrieves data, renders components, or waits for an asynchronous operation to complete.

A good loading experience helps users understand that the application is working instead of appearing frozen or unresponsive.

In the Next.js App Router, loading interfaces can be implemented using:

* `loading.tsx` files.
* React Suspense boundaries.
* Component-level loading states.
* Skeleton screens.
* Loading indicators and progress feedback.

Next.js integrates these approaches with React Server Components and streaming to provide responsive user experiences.

# 🗁 Understanding Loading UI

Consider a products page that retrieves information from an external API.

```tsx
// app/products/page.tsx

export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "no-store",
    }
  );

  const products = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product: { id: number; name: string }) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </main>
  );
}
```

If the API takes several seconds to respond, users may have to wait before seeing the page content.

A loading interface provides immediate feedback during that period.

**Example loading experience:**

```text
User visits /products
        |
        v
Next.js starts rendering
        |
        v
Data fetching begins
        |
        v
Display loading UI
        |
        v
Data fetching completes
        |
        v
Display products
```

# 🗁 The loading.tsx Convention

Next.js provides a special file named `loading.tsx`.

When placed inside a route segment, it automatically creates a loading UI for that segment.

Example project structure:

```text
app/
├── layout.tsx
├── page.tsx
└── products/
    ├── page.tsx
    ├── loading.tsx
    └── error.tsx
```

**Create a loading component:**

```tsx
// app/products/loading.tsx

export default function Loading() {
  return (
    <main>
      <h1>Products</h1>
      <p>Loading products...</p>
    </main>
  );
}
```

Now, when the products route is loading, Next.js can display this interface.

You do not need to manually import `loading.tsx` into `page.tsx`.

Next.js automatically uses the convention.

# 🗁 How loading.tsx Works

Conceptually, Next.js places the route's loading UI inside a React Suspense boundary.

The structure behaves approximately like this:

```tsx
<Layout>
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</Layout>
```

This is a conceptual representation of the route behavior, not the literal source code generated for every application.

When the page suspends while waiting for asynchronous work, the fallback can be displayed.

**Important characteristics:**

* Loading UI is associated with a route segment.
* It is automatically integrated with the App Router.
* It can improve navigation responsiveness.
* It works with asynchronous Server Components.
* It allows users to see immediate feedback while content loads.

# 🗁 Nested Route Loading UI

Next.js supports nested routes, and each route segment can have its own loading interface.

Example structure:

```text
app/
├── dashboard/
│   ├── layout.tsx
│   ├── loading.tsx
│   ├── page.tsx
│   └── analytics/
│       ├── loading.tsx
│       └── page.tsx
```

The dashboard segment and analytics segment can provide different loading experiences.

**Dashboard loading UI:**

```tsx
// app/dashboard/loading.tsx

export default function DashboardLoading() {
  return (
    <main>
      <h1>Dashboard</h1>
      <p>Loading dashboard...</p>
    </main>
  );
}
```

**Analytics loading UI:**

```tsx
// app/dashboard/analytics/loading.tsx

export default function AnalyticsLoading() {
  return (
    <section>
      <h2>Analytics</h2>
      <p>Loading analytics data...</p>
    </section>
  );
}
```

This allows different sections of an application to communicate their loading states independently.

# 🗁 Loading UI with React Suspense

React Suspense allows developers to define loading boundaries around parts of the component tree.

Instead of waiting for an entire page to finish loading, individual sections can display their own fallback UI.

Import Suspense from React:

```tsx
import { Suspense } from "react";
```

**Example:**

```tsx
// app/dashboard/page.tsx

import { Suspense } from "react";
import UserStatistics from "./user-statistics";
import RecentOrders from "./recent-orders";

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<p>Loading statistics...</p>}>
        <UserStatistics />
      </Suspense>

      <Suspense fallback={<p>Loading recent orders...</p>}>
        <RecentOrders />
      </Suspense>
    </main>
  );
}
```

Each section has its own loading boundary.

**Statistics component:**

```tsx
// app/dashboard/user-statistics.tsx

import { getStatistics } from "@/lib/services/statistics.service";

export default async function UserStatistics() {
  const statistics = await getStatistics();

  return (
    <section>
      <h2>User Statistics</h2>
      <p>Total users: {statistics.totalUsers}</p>
    </section>
  );
}
```

**Recent orders component:**

```tsx
// app/dashboard/recent-orders.tsx

import { getRecentOrders } from "@/lib/services/order.service";

export default async function RecentOrders() {
  const orders = await getRecentOrders();

  return (
    <section>
      <h2>Recent Orders</h2>

      {orders.map((order) => (
        <p key={order.id}>{order.name}</p>
      ))}
    </section>
  );
}
```

The two components can load independently.

If statistics load before recent orders, the statistics section can appear while the orders section continues displaying its fallback.

# 🗁 Streaming with Suspense

Streaming allows the server to send a page progressively instead of waiting for every part to finish rendering.

React and Next.js use Suspense boundaries to determine which parts of the UI can be streamed independently.

Consider this example:

```tsx
import { Suspense } from "react";

async function ProductDetails() {
  const products = await getProducts();

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      <p>Explore our available products.</p>

      <Suspense fallback={<p>Loading products...</p>}>
        <ProductDetails />
      </Suspense>
    </main>
  );
}
```

The page can display its heading and description while the product section is still loading.

**Benefits of streaming:**

* Faster initial feedback.
* Independent loading of page sections.
* Better perceived performance.
* Reduced need to block an entire page on one slow request.
* More flexible loading experiences.

# 🗁 Skeleton Screens

A skeleton screen represents the structure of content before the actual data becomes available.

Instead of showing only a spinner or text, it displays placeholders that resemble the final interface.

Skeleton screens are particularly useful for:

* Product cards.
* Dashboard widgets.
* User profile sections.
* Article lists.
* Tables.
* Image galleries.

**Example: Product skeleton**

```tsx
// app/products/loading.tsx

export default function ProductsLoading() {
  return (
    <main>
      <h1>Products</h1>

      <div className="grid grid-cols-1 gap-4 md:grid-cols-3">
        {Array.from({ length: 6 }).map((_, index) => (
          <div
            key={index}
            className="animate-pulse rounded-lg border p-4"
          >
            <div className="h-40 rounded bg-gray-200" />

            <div className="mt-4 h-5 w-3/4 rounded bg-gray-200" />

            <div className="mt-2 h-4 w-1/2 rounded bg-gray-200" />
          </div>
        ))}
      </div>
    </main>
  );
}
```

This example uses Tailwind CSS utility classes.

**Skeleton screen advantages:**

* Communicates the expected content structure.
* Reduces the perception of waiting time.
* Maintains layout consistency.
* Provides a smoother transition to loaded content.

Avoid creating skeleton screens that are significantly different from the final layout.

# 🗁 Loading Indicators

A loading indicator communicates that an operation is currently in progress.

Common indicators include:

* Spinners.
* Progress bars.
* Animated dots.
* Text-based loading messages.
* Skeleton placeholders.

**Example: Spinner**

```tsx
export default function Spinner() {
  return (
    <div
      role="status"
      aria-label="Loading"
      className="flex items-center gap-2"
    >
      <span className="h-5 w-5 animate-spin rounded-full border-2 border-gray-300 border-t-blue-600" />

      <span>Loading...</span>
    </div>
  );
}
```

**Choosing an indicator:**

| Indicator | Suitable situation |
| --- | --- |
| Spinner | Short operations |
| Skeleton | Content-heavy sections |
| Progress bar | Operations with measurable progress |
| Loading text | Simple background operations |
| Animated dots | Small inline interactions |

A progress indicator should represent actual progress when possible. Do not display a misleading percentage for operations whose progress cannot be measured.

# 🗁 Component-Level Loading States

Not every loading state needs to be handled through `loading.tsx` or Suspense.

Client Components can manage their own loading states for browser-side operations.

For example, a button that submits a form can display a loading state while the operation is running.

```tsx
"use client";

import { useState } from "react";

export default function SubmitButton() {
  const [loading, setLoading] = useState(false);

  async function handleSubmit() {
    setLoading(true);

    try {
      await new Promise((resolve) =>
        setTimeout(resolve, 1500)
      );

      console.log("Operation completed");
    } finally {
      setLoading(false);
    }
  }

  return (
    <button
      type="button"
      onClick={handleSubmit}
      disabled={loading}
    >
      {loading ? "Submitting..." : "Submit"}
    </button>
  );
}
```

In a real application, replace the simulated operation with an actual API request or Server Action.

**Benefits:**

* Gives immediate feedback for individual interactions.
* Prevents repeated submissions while an operation is running.
* Keeps loading logic close to the relevant component.
* Allows different components to manage independent operations.

# 🗁 Form Submission Loading with useFormStatus

React provides `useFormStatus()` for tracking the submission state of a parent form.

It is useful when working with Server Actions and React form actions.

**Example: Submit button**

```tsx
"use client";

import { useFormStatus } from "react-dom";

export default function SubmitButton() {
  const { pending } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? "Saving..." : "Save"}
    </button>
  );
}
```

**Use it inside a form:**

```tsx
// app/users/create-user-form.tsx

import { createUser } from "@/app/actions/user";
import SubmitButton from "./submit-button";

export default function CreateUserForm() {
  return (
    <form action={createUser}>
      <input
        type="text"
        name="name"
        placeholder="User name"
        required
      />

      <input
        type="email"
        name="email"
        placeholder="Email address"
        required
      />

      <SubmitButton />
    </form>
  );
}
```

`useFormStatus()` must be called inside a component that is rendered within the form it tracks.

The submit button is therefore placed in a separate component.

# 🗁 Loading States with useActionState

React's `useActionState()` can manage the state returned by a form action.

It also provides a pending value that can be used to display submission feedback.

**Example:**

```tsx
"use client";

import { useActionState } from "react";
import { createUser } from "@/app/actions/user";

const initialState = {
  message: "",
};

export default function CreateUserForm() {
  const [state, formAction, pending] = useActionState(
    createUser,
    initialState
  );

  return (
    <form action={formAction}>
      <input
        type="text"
        name="name"
        placeholder="User name"
        required
      />

      <input
        type="email"
        name="email"
        placeholder="Email address"
        required
      />

      <button type="submit" disabled={pending}>
        {pending ? "Creating..." : "Create User"}
      </button>

      {state.message && <p>{state.message}</p>}
    </form>
  );
}
```

The corresponding Server Action must accept the previous state and form data:

```tsx
"use server";

export async function createUser(
  previousState: { message: string },
  formData: FormData
) {
  const name = formData.get("name");

  if (typeof name !== "string" || !name.trim()) {
    return {
      message: "Name is required",
    };
  }

  // Perform the actual database operation.

  return {
    message: "User created successfully",
  };
}
```

This pattern is useful for forms that need submission feedback and returned validation messages.

# 🗁 Loading UI and Accessibility

Loading interfaces should communicate their status to assistive technologies.

A visually animated indicator alone may not provide enough information to screen readers.

Useful accessibility techniques include:

* `role="status"` for non-urgent status messages.
* `aria-live="polite"` for content that should be announced when updated.
* `aria-busy="true"` on a region that is currently being updated.
* Descriptive loading text.
* Avoiding unnecessary focus changes during loading.

**Example: Accessible loading region**

```tsx
export default function LoadingSection() {
  return (
    <section
      aria-busy="true"
      aria-live="polite"
    >
      <p role="status">Loading account information...</p>
    </section>
  );
}
```

When the content becomes available, update the region to reflect the completed state.

# 🗁 Handling Loading and Error States Together

A reliable data-driven component should consider multiple states:

* Loading.
* Success.
* Empty.
* Error.

For example, a Client Component can manage all four states:

```tsx
"use client";

import { useEffect, useState } from "react";

type Product = {
  id: number;
  name: string;
};

export default function ProductList() {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadProducts() {
      try {
        const response = await fetch("/api/products", {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Failed to fetch products");
        }

        const data: Product[] = await response.json();

        setProducts(data);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name === "AbortError"
        ) {
          return;
        }

        setError("Unable to load products");
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    loadProducts();

    return () => {
      controller.abort();
    };
  }, []);

  if (loading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  if (products.length === 0) {
    return <p>No products found.</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

Separating these states makes the component easier to understand and maintain.

For Server Components, use Suspense and the route's error-handling conventions where appropriate.

# 🗁 Common Loading UI Mistakes

**Displaying a blank page while data loads**

Users may assume the application is broken.

Provide meaningful loading feedback.

**Using one global spinner for everything**

A single spinner can block the entire interface even when only one section is loading.

Use granular loading boundaries when independent sections can render separately.

**Using skeletons that do not match the final layout**

Large layout differences can cause visual shifts when the actual content appears.

Keep skeleton dimensions close to the final content.

**Ignoring form submission states**

Users may submit the same form repeatedly if the interface does not communicate that a request is already running.

Disable relevant controls while submission is pending.

**Forgetting accessibility**

Loading indicators should provide meaningful status information to assistive technologies.

**Showing loading indicators for unnecessarily long periods**

Avoid artificial delays and unnecessary requests.

Optimize the underlying operation rather than merely improving its loading animation.

# 🗁 Best Practices

* Use `loading.tsx` for route-level loading interfaces.
* Use Suspense for independently loading sections.
* Prefer skeleton screens for structured content.
* Use spinners for short operations.
* Keep loading feedback close to the relevant interaction.
* Use `useFormStatus()` for form submission feedback.
* Use `useActionState()` when form actions return state.
* Handle loading, success, empty, and error states explicitly.
* Make loading indicators accessible.
* Prevent duplicate submissions when appropriate.
* Keep skeleton layouts consistent with final content.
* Use streaming to avoid blocking an entire page unnecessarily.

# 🗁 Practical Exercises

**Exercise: Route-Level Loading**

* Create a products route.
* Add a `loading.tsx` file.
* Fetch products using an asynchronous Server Component.
* Observe the loading interface during navigation.

**Exercise: Skeleton UI**

* Create a product card skeleton.
* Display multiple placeholder cards.
* Match their dimensions to the final product cards.
* Add an animation using Tailwind CSS.

**Exercise: Suspense Boundaries**

* Create a dashboard page.
* Add separate statistics and orders components.
* Wrap each component in its own Suspense boundary.
* Give each section a different fallback UI.

**Exercise: Form Submission Feedback**

* Create a form using a Server Action.
* Add a submit button using `useFormStatus()`.
* Disable the button while the action is pending.
* Display appropriate submission feedback.

**Exercise: Complete Loading States**

* Create a client-side product list.
* Implement loading, success, empty, and error states.
* Add request cancellation using `AbortController`.
* Make the loading interface accessible.

# 🗁 Key Takeaways

* Loading UI provides feedback while asynchronous operations are running.
* `loading.tsx` creates route-level loading interfaces.
* React Suspense provides independent loading boundaries.
* Streaming allows page sections to appear progressively.
* Skeleton screens communicate the structure of upcoming content.
* Client Components can manage interaction-specific loading states.
* `useFormStatus()` tracks the pending state of a parent form.
* `useActionState()` manages form action state and pending status.
* Accessible loading feedback improves usability.
* A complete loading strategy should handle loading, success, empty, and error states.
