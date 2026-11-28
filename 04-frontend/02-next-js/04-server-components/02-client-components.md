# Client Components in Next.js

Client Components enable interactive, stateful, browser-oriented functionality in the Next.js App Router. They allow developers to use React hooks, handle user events, access browser APIs, and manage client-side interactions while still benefiting from Next.js server-side rendering.

Understanding Client Components is essential for designing efficient Server Component and Client Component boundaries.

# 🗁 What Are Client Components?

A Client Component is a React component that belongs to the client-side module graph and can use client-side React features.

Client Components support:

* React state and lifecycle hooks.
* Event handlers such as `onClick`, `onChange`, and `onSubmit`.
* Browser APIs such as `localStorage`, `navigator`, and `window`.
* Client-side navigation and routing hooks.
* Context providers and consumers.
* Interactive UI elements such as dropdowns, modals, tabs, and forms.

A component becomes a Client Component when its module is marked with the `"use client"` directive or is imported into an existing Client Component module graph.

### 🖆 Client Component vs Client-Side Rendering

These concepts are related but not identical.

| Concept | Meaning |
| --- | --- |
| Client Component | A component that uses client-side React capabilities |
| Client-side rendering | Rendering UI in the browser using JavaScript |
| Server-side rendering | Generating HTML on the server |
| Hydration | Attaching React behavior to server-generated HTML |

A Client Component does not necessarily render exclusively in the browser.

In the standard Next.js App Router flow, Client Components can also be prerendered on the server when generating the initial HTML.

# 🗁 The `use client` Directive

The `"use client"` directive establishes a boundary between the Server Component module graph and the Client Component module graph.

It must appear at the beginning of a module, before imports.

### 🖆 Basic Example

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

Without the directive, a component in the App Router is treated as a Server Component by default unless it enters the client module graph through an import.

### 🖆 Where Should You Place It?

Place `"use client"` at the smallest practical component boundary.

For example:

```text
app/
├── dashboard/
│   ├── page.tsx
│   ├── components/
│   │   ├── dashboard-header.tsx
│   │   └── theme-toggle.tsx
```

The dashboard page can remain a Server Component while only the theme toggle becomes a Client Component.

`theme-toggle.tsx`:

```tsx
"use client";

import { useState } from "react";

export default function ThemeToggle() {
  const [dark, setDark] = useState(false);

  return (
    <button onClick={() => setDark(!dark)}>
      {dark ? "Dark mode" : "Light mode"}
    </button>
  );
}
```

`page.tsx`:

```tsx
import ThemeToggle from "./components/theme-toggle";

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>

      <ThemeToggle />
    </main>
  );
}
```

Only the interactive component needs to enter the client module graph.

### 🖆 Module Graph Implications

The `"use client"` directive does more than identify one component.

Modules imported by a Client Component become part of its client-side dependency graph, unless handled through supported framework boundaries.

Consider:

```tsx
"use client";

import { useState } from "react";
import { formatCurrency } from "@/lib/format-currency";
import { calculateDiscount } from "@/lib/discount";

export default function ProductPrice() {
  const [quantity, setQuantity] = useState(1);

  const price = calculateDiscount(quantity);

  return (
    <div>
      <p>{formatCurrency(price)}</p>

      <button onClick={() => setQuantity(quantity + 1)}>
        Add one
      </button>
    </div>
  );
}
```

The imported utility modules become dependencies of the client module graph.

This means you should avoid importing modules that depend on:

* Database connections.
* Private environment variables.
* Server-only packages.
* Filesystem operations.
* Server-side authentication credentials.

Keep server-only functionality outside the client dependency graph.

# 🗁 How Client Components Render

Client Components participate in different rendering stages depending on how a page is loaded or navigated to.

### 🖆 Initial Page Load

During an initial page load, Next.js generally:

* Renders Server Components on the server.
* Uses the React Server Component payload to describe the component tree and its relationships.
* Uses that payload together with Client Component instructions to generate HTML on the server.
* Sends HTML and the required JavaScript to the browser.
* Hydrates Client Components in the browser.

Hydration makes the prerendered interactive components respond to React events and state updates.

For example:

```tsx
"use client";

import { useState } from "react";

export default function LikeButton() {
  const [liked, setLiked] = useState(false);

  return (
    <button onClick={() => setLiked(!liked)}>
      {liked ? "Liked" : "Like"}
    </button>
  );
}
```

The browser can initially receive HTML containing the button. Once the component is hydrated, clicking it updates the React state.

### 🖆 Client-Side Navigation

When users navigate between routes using Next.js client-side navigation:

* Next.js can request the required React Server Component payload.
* Server Components are rendered on the server as needed.
* Client Components are rendered and updated through React in the browser.
* Existing client state may be preserved when component identity and position remain stable.

Client-side navigation does not mean that all route content is rendered entirely in the browser.

### 🖆 Rendering Lifecycle Overview

```text
Initial Page Request
        |
        v
Next.js Server
        |
        +----------------------+
        |                      |
        v                      v
Server Components       Client Component Output
        |                      |
        +----------+-----------+
                   |
                   v
             Initial HTML
                   |
                   v
              Browser
                   |
                   v
          Download JavaScript
                   |
                   v
              Hydration
                   |
                   v
          Interactive Application
```

# 🗁 React Hooks in Client Components

Client Components can use React hooks that require client-side component behavior.

Common hooks include:

| Hook | Purpose |
| --- | --- |
| `useState` | Manage component state |
| `useEffect` | Synchronize with external systems |
| `useRef` | Store mutable values or reference DOM elements |
| `useContext` | Read context values |
| `useReducer` | Manage complex state transitions |
| `useMemo` | Cache calculated values |
| `useCallback` | Cache function references |

### 🖆 useState

`useState` manages local component state.

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((previous) => previous + 1);
  }

  return (
    <div>
      <h2>Counter: {count}</h2>

      <button onClick={increment}>
        Increment
      </button>
    </div>
  );
}
```

Use functional state updates when the next value depends on the previous value.

### 🖆 useEffect

`useEffect` synchronizes a component with external systems after rendering.

Common use cases include:

* Browser event listeners.
* Timers.
* Subscriptions.
* Third-party browser libraries.
* Reading browser-only state after mounting.

```tsx
"use client";

import { useEffect, useState } from "react";

export default function WindowWidth() {
  const [width, setWidth] = useState<number | null>(null);

  useEffect(() => {
    function updateWidth() {
      setWidth(window.innerWidth);
    }

    updateWidth();

    window.addEventListener("resize", updateWidth);

    return () => {
      window.removeEventListener("resize", updateWidth);
    };
  }, []);

  return (
    <p>
      Window width: {width ?? "Loading..."}
    </p>
  );
}
```

The effect runs in the browser after the component commits. The initial state also keeps the server-generated HTML and initial browser render consistent.

### 🖆 useRef

`useRef` stores a mutable value that does not trigger a re-render when changed. It can also reference DOM elements.

```tsx
"use client";

import { useRef } from "react";

export default function SearchInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  function focusInput() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input
        ref={inputRef}
        type="search"
        placeholder="Search..."
      />

      <button onClick={focusInput}>
        Focus input
      </button>
    </div>
  );
}
```

### 🖆 useContext

`useContext` reads a context value from the nearest matching provider.

```tsx
"use client";

import { createContext, useContext } from "react";

const ThemeContext = createContext("light");

export default function ThemeLabel() {
  const theme = useContext(ThemeContext);

  return <p>Current theme: {theme}</p>;
}
```

The component must be inside a matching provider to receive a custom provided value.

### 🖆 useReducer

`useReducer` is useful when state transitions involve multiple related actions.

```tsx
"use client";

import { useReducer } from "react";

type State = {
  count: number;
};

type Action =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "reset" };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };

    case "decrement":
      return { count: state.count - 1 };

    case "reset":
      return { count: 0 };

    default:
      return state;
  }
}

export default function Counter() {
  const [state, dispatch] = useReducer(reducer, {
    count: 0,
  });

  return (
    <div>
      <p>Count: {state.count}</p>

      <button onClick={() => dispatch({ type: "increment" })}>
        Increment
      </button>

      <button onClick={() => dispatch({ type: "decrement" })}>
        Decrement
      </button>

      <button onClick={() => dispatch({ type: "reset" })}>
        Reset
      </button>
    </div>
  );
}
```

# 🗁 Browser APIs in Client Components

Client Components can access browser APIs, but there is an important rendering detail:

**Client Components may execute during server prerendering.**

Therefore, accessing `window`, `document`, or `localStorage` directly during module evaluation or rendering can cause errors.

### 🖆 Incorrect Browser API Access

```tsx
"use client";

export default function Theme() {
  const theme = localStorage.getItem("theme");

  return <p>Theme: {theme}</p>;
}
```

This can fail during server prerendering because `localStorage` does not exist on the server.

### 🖆 Access Browser APIs Inside useEffect

```tsx
"use client";

import { useEffect, useState } from "react";

export default function Theme() {
  const [theme, setTheme] = useState("light");

  useEffect(() => {
    const savedTheme = localStorage.getItem("theme");

    if (savedTheme) {
      setTheme(savedTheme);
    }
  }, []);

  return <p>Theme: {theme}</p>;
}
```

### 🖆 Access Browser APIs Inside Event Handlers

Browser APIs can also be accessed in event handlers because these handlers execute in the browser.

```tsx
"use client";

export default function ShareButton() {
  async function sharePage() {
    if (navigator.share) {
      await navigator.share({
        title: document.title,
        url: window.location.href,
      });
    }
  }

  return (
    <button onClick={sharePage}>
      Share Page
    </button>
  );
}
```

### 🖆 Browser-Only Third-Party Libraries

Some libraries require browser APIs during module initialization.

For these libraries, you may need to load the module dynamically after the component mounts or use a client-side dynamic import with server-side rendering disabled.

Example:

```tsx
"use client";

import dynamic from "next/dynamic";

const BrowserMap = dynamic(
  () => import("./browser-map"),
  {
    ssr: false,
    loading: () => <p>Loading map...</p>,
  }
);

export default function MapContainer() {
  return <BrowserMap />;
}
```

The `ssr: false` option must be used from a Client Component context. It is not supported when declaring this dynamic import directly inside a Server Component.

# 🗁 Client-Side Data Fetching

Client Components can fetch data from the browser when the application needs client-side data synchronization or interaction.

Typical use cases include:

* Search suggestions.
* Live filtering.
* Browser-dependent requests.
* Real-time updates.
* Data that refreshes periodically.
* User interactions that trigger requests.

### 🖆 Fetching Data with useEffect

```tsx
"use client";

import { useEffect, useState } from "react";

type User = {
  id: number;
  name: string;
  email: string;
};

export default function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const response = await fetch("/api/users", {
          signal: controller.signal,
        });

        if (!response.ok) {
          throw new Error("Failed to load users");
        }

        const data: User[] = await response.json();

        setUsers(data);
      } catch (error) {
        if (error instanceof Error && error.name === "AbortError") {
          return;
        }

        setError("Unable to load users.");
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    loadUsers();

    return () => {
      controller.abort();
    };
  }, []);

  if (loading) {
    return <p>Loading users...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} - {user.email}
        </li>
      ))}
    </ul>
  );
}
```

The example uses `AbortController` to cancel an unfinished request when the component is cleaned up.

For larger applications, libraries such as SWR and TanStack Query provide additional capabilities:

* Request caching.
* Automatic revalidation.
* Background refetching.
* Request deduplication.
* Mutation management.
* Loading and error state management.

### 🖆 When Should Data Be Fetched on the Server?

Prefer Server Component data fetching when:

* Data is needed to generate the initial page.
* The request requires database access.
* Private API credentials are involved.
* Search engine visibility matters.
* You want to avoid an additional browser request after page load.

Prefer Client Component data fetching when:

* Data depends on browser interaction.
* The interface needs frequent updates.
* The request is triggered by user actions.
* The data is specific to a mounted interactive widget.

A common architecture is to fetch initial data in a Server Component and pass it to a Client Component for interaction.

# 🗁 Passing Props to Client Components

Server Components can pass data to Client Components through props.

```tsx
// app/products/page.tsx

import ProductList from "./product-list";

export default async function ProductsPage() {
  const products = [
    { id: 1, name: "Laptop", price: 1200 },
    { id: 2, name: "Keyboard", price: 80 },
  ];

  return (
    <main>
      <h1>Products</h1>

      <ProductList products={products} />
    </main>
  );
}
```

Client Component:

```tsx
"use client";

type Product = {
  id: number;
  name: string;
  price: number;
};

export default function ProductList({
  products,
}: {
  products: Product[];
}) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name}: ${product.price}
        </li>
      ))}
    </ul>
  );
}
```

### 🖆 Serializable Props

Props passed from Server Components to Client Components must be compatible with React's serialization requirements.

Common supported values include:

* Strings.
* Numbers.
* Booleans.
* `null`.
* Arrays of supported values.
* Plain objects containing supported values.
* Certain built-in types supported by React serialization, such as `Date`, `Map`, and `Set`.
* Other React-supported serializable values.

Ordinary function references, class instances, and arbitrary non-serializable objects cannot generally be passed as props across this boundary.

Server Functions are a supported special case when passed through the appropriate Server Function mechanism.

### 🖆 Incorrect Function Prop

```tsx
// Server Component

import Button from "./button";

export default function Page() {
  function handleClick() {
    console.log("Clicked");
  }

  return <Button onClick={handleClick} />;
}
```

A normal function defined inside a Server Component cannot be serialized and passed as a Client Component event handler.

Define the interaction inside the Client Component instead, or use an appropriate Server Function when the operation genuinely needs server execution.

# 🗁 Composition Between Server and Client Components

A Client Component does not need to contain every component it displays.

Server Components can be composed around Client Components or passed into them through supported React composition patterns.

### 🖆 Passing Server Components as Children

Consider a Client Component that manages a modal:

```tsx
// components/modal.tsx

"use client";

import { useState, type ReactNode } from "react";

export default function Modal({
  children,
}: {
  children: ReactNode;
}) {
  const [open, setOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setOpen(true)}>
        Open modal
      </button>

      {open && (
        <div role="dialog" aria-modal="true">
          {children}

          <button onClick={() => setOpen(false)}>
            Close
          </button>
        </div>
      )}
    </div>
  );
}
```

Server Component:

```tsx
// app/page.tsx

import Modal from "@/components/modal";

async function ProductDetails() {
  return (
    <div>
      <h2>Product Details</h2>
      <p>Loaded from server-side data.</p>
    </div>
  );
}

export default function Page() {
  return (
    <main>
      <h1>Products</h1>

      <Modal>
        <ProductDetails />
      </Modal>
    </main>
  );
}
```

The page composes the Server Component into the Client Component's `children` slot.

The Server Component is rendered as part of the server component tree. The Client Component controls when its already-provided output is displayed.

### 🖆 Why This Pattern Matters

It allows you to keep server functionality on the server while adding client-side interactions around it.

Benefits include:

* Smaller client-side JavaScript bundles.
* Access to server-side data and resources.
* Better separation of responsibilities.
* Flexible component composition.
* Reduced duplication of server logic.

Avoid importing a Server Component directly into a Client Component module. Instead, compose it from a Server Component parent and pass it through props such as `children`.

# 🗁 Context Providers in Client Components

React Context is useful for sharing state across multiple components without passing props through every intermediate component.

In Next.js, context providers must be Client Components because they use client-side React context functionality.

### 🖆 Creating a Theme Provider

```tsx
// app/providers/theme-provider.tsx

"use client";

import {
  createContext,
  useContext,
  useState,
  type ReactNode,
} from "react";

type Theme = "light" | "dark";

type ThemeContextType = {
  theme: Theme;
  toggleTheme: () => void;
};

const ThemeContext = createContext<ThemeContextType | null>(null);

export function ThemeProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [theme, setTheme] = useState<Theme>("light");

  function toggleTheme() {
    setTheme((current) =>
      current === "light" ? "dark" : "light"
    );
  }

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);

  if (!context) {
    throw new Error("useTheme must be used inside ThemeProvider");
  }

  return context;
}
```

### 🖆 Wrapping the Application

```tsx
// app/layout.tsx

import { ThemeProvider } from "./providers/theme-provider";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <ThemeProvider>
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```

The root layout remains a Server Component.

The Client Component provider wraps the page output, allowing Client Components inside the provider to consume its context.

### 🖆 Important Context Boundary

A Server Component cannot directly consume a context value created by a Client Component provider.

The provider can wrap Server Component output, but the Server Component itself still executes in the server environment and cannot use the client context.

Use context for client-side state such as:

* Theme preferences.
* Client-side authentication UI state.
* Shopping cart interactions.
* Modal visibility.
* UI preferences.

Avoid turning the entire application into a large client-side state container unnecessarily.

# 🗁 Client-Side Navigation Hooks

Next.js provides navigation hooks through `next/navigation`.

These hooks are designed for Client Components.

### 🖆 useRouter

`useRouter` provides programmatic navigation.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function NavigationButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.push("/dashboard")}>
      Go to Dashboard
    </button>
  );
}
```

Common methods include:

| Method | Purpose |
| --- | --- |
| `router.push()` | Navigate to a route and add a history entry |
| `router.replace()` | Navigate without adding a new history entry |
| `router.back()` | Navigate to the previous history entry |
| `router.forward()` | Navigate to the next history entry |
| `router.refresh()` | Request a new server-rendered payload for the current route |
| `router.prefetch()` | Prefetch a route for faster navigation |

### 🖆 usePathname

`usePathname` returns the current URL pathname.

```tsx
"use client";

import { usePathname } from "next/navigation";

export default function CurrentRoute() {
  const pathname = usePathname();

  return <p>Current route: {pathname}</p>;
}
```

### 🖆 useSearchParams

`useSearchParams` reads the current URL query parameters.

```tsx
"use client";

import { useSearchParams } from "next/navigation";

export default function SearchInfo() {
  const searchParams = useSearchParams();

  const query = searchParams.get("q");

  return <p>Search query: {query}</p>;
}
```

For example, given:

```text
/products?category=books&q=react
```

The component can read:

```tsx
const category = searchParams.get("category");
const query = searchParams.get("q");
```

`useSearchParams` can cause client rendering up to the nearest Suspense boundary during prerendering of statically rendered routes. In production builds, wrap affected components in an appropriate Suspense boundary when required.

### 🖆 useParams

`useParams` reads dynamic route parameters.

```tsx
"use client";

import { useParams } from "next/navigation";

export default function ProductInfo() {
  const params = useParams<{ id: string }>();

  return <p>Product ID: {params.id}</p>;
}
```

For a route such as:

```text
app/products/[id]/page.tsx
```

A URL such as `/products/42` provides:

```text
id = "42"
```

### 🖆 useRouter vs Link

For ordinary navigation, prefer the `Link` component.

```tsx
import Link from "next/link";

export default function Navigation() {
  return (
    <nav>
      <Link href="/dashboard">
        Dashboard
      </Link>

      <Link href="/products">
        Products
      </Link>
    </nav>
  );
}
```

Use `useRouter` when navigation needs to happen programmatically in response to an interaction or application event.

# 🗁 Client Component Limitations

Client Components provide interactivity, but they have architectural boundaries.

### 🖆 No Direct Database Access

Client Components should not connect directly to server databases.

Incorrect:

```tsx
"use client";

import { database } from "@/lib/database";

export default function Users() {
  // Database access from the browser is not appropriate.
  return <div>Users</div>;
}
```

Instead, retrieve data through a Server Component or a protected server endpoint.

### 🖆 No Private Secrets

Client-side JavaScript is delivered to the browser.

Never expose:

* Database passwords.
* Private API keys.
* Secret tokens.
* Server authentication credentials.
* Internal infrastructure configuration.

Environment variables prefixed with `NEXT_PUBLIC_` are intended for values that may be exposed to the browser.

Do not use that prefix for secrets.

### 🖆 Avoid Async Client Component Functions

Ordinary Client Components cannot be declared as async functions.

Incorrect:

```tsx
"use client";

export default async function Users() {
  const response = await fetch("/api/users");

  return <div>Users</div>;
}
```

For initial server-side data fetching, use an async Server Component and pass the resulting data to a Client Component.

For client-side fetching, use effects or a client-side data-fetching library.

### 🖆 Do Not Trust Client-Side Validation

Client-side validation improves user experience, but it does not enforce security.

Users can modify browser requests, bypass UI restrictions, or call endpoints directly.

Always validate sensitive operations and enforce authorization on the server.

# 🗁 Client Component Performance

Client Components contribute JavaScript to the browser bundle.

A large client module graph can increase:

* JavaScript download size.
* Parsing and execution time.
* Hydration work.
* Memory usage.
* Time before interactions become responsive.

### 🖆 Keep Client Boundaries Narrow

Avoid marking an entire layout or page as a Client Component when only one small section needs interactivity.

Prefer:

```text
Server Page
├── Server Header
├── Server Product Details
├── Client Add To Cart Button
├── Server Reviews
└── Server Footer
```

Instead of:

```text
Client Page
├── Header
├── Product Details
├── Add To Cart Button
├── Reviews
└── Footer
```

The first architecture keeps static and server-oriented content outside the client module graph.

### 🖆 Avoid Unnecessary Dependencies

Every dependency imported into a Client Component can contribute to the client bundle.

Consider:

* Using native browser APIs when appropriate.
* Loading large libraries only when needed.
* Using dynamic imports for optional interactive features.
* Keeping utility modules small.
* Avoiding unnecessary global providers.
* Splitting complex interfaces into smaller components.

### 🖆 Use Dynamic Imports for Large Components

```tsx
"use client";

import dynamic from "next/dynamic";

const RichTextEditor = dynamic(
  () => import("./rich-text-editor"),
  {
    loading: () => <p>Loading editor...</p>,
  }
);

export default function EditorPage() {
  return (
    <section>
      <h1>Write Article</h1>

      <RichTextEditor />
    </section>
  );
}
```

This allows the editor to be loaded separately rather than placing all of its JavaScript in the initial client bundle.

Use `ssr: false` only when the component genuinely cannot be prerendered and the dynamic import is declared in a Client Component.

# 🗁 Common Mistakes

### 🖆 Using useState in a Server Component

Incorrect:

```tsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return <button>{count}</button>;
}
```

Why it fails:

Server Components cannot use client-side state hooks.

Solution:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
```

### 🖆 Adding use client Everywhere

Incorrect architectural approach:

```tsx
"use client";

export default function Page() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Our company information.</p>
    </main>
  );
}
```

There is no need for a Client Component when the page only displays static content.

Keep it as a Server Component.

### 🖆 Accessing window During Rendering

Incorrect:

```tsx
"use client";

export default function ScreenSize() {
  return <p>{window.innerWidth}</p>;
}
```

Why it fails:

The component may be rendered on the server, where `window` is unavailable.

Solution:

Access the browser API inside an effect or event handler.

### 🖆 Passing Ordinary Functions Across the Boundary

Incorrect:

```tsx
// Server Component

<ClientButton
  onClick={() => console.log("Clicked")}
/>
```

A regular function cannot be serialized across the Server Component to Client Component boundary.

Solution:

Define the event handler inside the Client Component or use an appropriate Server Function.

### 🖆 Importing Server-Only Modules

Incorrect:

```tsx
"use client";

import { getUsers } from "@/lib/database";
```

Why it fails:

Database modules belong on the server and should not enter the client module graph.

Solution:

Fetch the data in a Server Component and pass serializable results to the Client Component.

### 🖆 Treating Client Components as Browser-Only Components

A Client Component may be prerendered on the server.

Do not assume that adding `"use client"` makes every browser API immediately available during rendering.

Use browser APIs only in browser execution contexts.

# 🗁 Practical Project Structure

A maintainable Next.js application separates server-oriented components from interactive client components.

```text
app/
├── products/
│   ├── page.tsx
│   ├── loading.tsx
│   └── components/
│       ├── product-list.tsx
│       ├── product-filter.tsx
│       ├── add-to-cart.tsx
│       └── quantity-selector.tsx
│
├── providers/
│   └── app-provider.tsx
│
components/
├── ui/
│   ├── button.tsx
│   ├── modal.tsx
│   └── dropdown.tsx
│
lib/
├── database.ts
├── products.ts
└── format-currency.ts
```

Suggested responsibilities:

| Module | Responsibility |
| --- | --- |
| `page.tsx` | Server-side route composition and data fetching |
| `product-list.tsx` | Product presentation |
| `product-filter.tsx` | Interactive filtering |
| `add-to-cart.tsx` | Cart interaction |
| `quantity-selector.tsx` | Local quantity state |
| `app-provider.tsx` | Shared client-side context |
| `database.ts` | Server-only database operations |
| `products.ts` | Server-side product queries |

Keep database operations in server-only modules. If appropriate, use the `server-only` package to catch accidental imports into the client module graph.

# 🗁 Exercises

### 🖆 Exercise: Interactive Counter

Build a Client Component that:

* Displays a counter.
* Increments and decrements its value.
* Prevents the counter from becoming negative.
* Provides a reset button.

### 🖆 Exercise: Theme Toggle

Create a theme toggle that:

* Supports light and dark modes.
* Uses React state.
* Persists the selected theme in `localStorage`.
* Restores the saved theme after mounting.
* Avoids accessing browser APIs during server rendering.

### 🖆 Exercise: Product Filter

Create a Server Component that fetches a list of products and passes them to a Client Component.

The Client Component should:

* Display all products.
* Filter products by category.
* Search by product name.
* Update results without reloading the page.

### 🖆 Exercise: Shopping Cart

Build a shopping cart interface with:

* Add-to-cart functionality.
* Quantity controls.
* Remove-item functionality.
* Total price calculation.
* Shared cart state using Context or `useReducer`.

### 🖆 Exercise: Server and Client Composition

Create a page containing:

* A Server Component that retrieves product details.
* A Client Component that controls a modal.
* Server-rendered product content passed into the modal through `children`.
* A button that opens and closes the modal.

# 🗁 Key Takeaways

* Client Components provide state, event handling, hooks, and browser-oriented functionality.
* `"use client"` establishes a client module boundary.
* Imported dependencies become part of the client module graph.
* Client Components can be prerendered on the server during initial page loads.
* Hydration makes prerendered Client Components interactive.
* Browser APIs should not be accessed during server rendering or module initialization.
* Props crossing the Server Component boundary must satisfy React serialization requirements.
* Server Components can be composed into Client Components through `children` and other supported slots.
* Context providers belong in Client Components.
* Client Components should not access databases or private server credentials directly.
* Keep client boundaries narrow to reduce JavaScript bundle size.
* Always enforce security-sensitive validation and authorization on the server.

# 🗁 Further Reading

* [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
* [Next.js: Client Components](https://nextjs.org/docs/app/api-reference/directives/use-client)
* [Next.js: useRouter](https://nextjs.org/docs/app/api-reference/functions/use-router)
* [Next.js: usePathname](https://nextjs.org/docs/app/api-reference/functions/use-pathname)
* [Next.js: useSearchParams](https://nextjs.org/docs/app/api-reference/functions/use-search-params)
* [React: useState](https://react.dev/reference/react/useState)
* [React: useEffect](https://react.dev/reference/react/useEffect)
* [React: useContext](https://react.dev/reference/react/useContext)
