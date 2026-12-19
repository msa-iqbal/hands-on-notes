# Server and Client Component Patterns in Next.js

Server and Client Components work together to create modern Next.js applications.

Server Components handle server-side responsibilities such as data fetching, database access, and rendering content. Client Components handle interactive functionality such as state management, event handling, browser APIs, and user interactions.

The most effective Next.js architectures do not treat these component types as competing alternatives. Instead, they combine them through deliberate composition patterns.

This document covers practical architectural patterns for combining Server Components and Client Components.

# 🗁 Server-First Architecture

Server-first architecture means keeping components on the server by default and introducing Client Components only when browser-side functionality is necessary.

### 🖆 Basic Architecture

```text
Next.js Application
│
├── Server Components
│   ├── Data Fetching
│   ├── Database Access
│   ├── Page Content
│   └── Static UI
│
└── Client Components
    ├── Interactive Forms
    ├── Buttons
    ├── Search
    ├── Modals
    └── Browser Interactions
```

### 🖆 Example

```tsx
// app/products/page.tsx

import { database } from "@/lib/database";
import ProductFilter from "./product-filter";

export default async function ProductsPage() {
  const products = await database.product.findMany({
    select: {
      id: true,
      name: true,
      price: true,
      category: true,
    },
  });

  return (
    <main>
      <h1>Products</h1>

      <ProductFilter products={products} />
    </main>
  );
}
```

Client Component:

```tsx
// app/products/product-filter.tsx

"use client";

import { useState } from "react";

type Product = {
  id: string;
  name: string;
  price: number;
  category: string;
};

export default function ProductFilter({
  products,
}: {
  products: Product[];
}) {
  const [category, setCategory] = useState("All");

  const filteredProducts =
    category === "All"
      ? products
      : products.filter(
          (product) => product.category === category
        );

  return (
    <section>
      <select
        value={category}
        onChange={(event) => setCategory(event.target.value)}
      >
        <option value="All">All</option>
        <option value="Electronics">Electronics</option>
        <option value="Accessories">Accessories</option>
      </select>

      <ul>
        {filteredProducts.map((product) => (
          <li key={product.id}>
            {product.name} - ${product.price}
          </li>
        ))}
      </ul>
    </section>
  );
}
```

The Server Component retrieves product data, while the Client Component manages interactive filtering.

### 🖆 When to Use This Pattern

Use server-first architecture when:

* Most of the page displays content.
* Data comes from databases or private APIs.
* Only a few sections require interaction.
* Initial HTML and search engine visibility matter.
* You want to minimize client-side JavaScript.

# 🗁 Server Data Fetching with Client Interactions

A common pattern is to retrieve initial data on the server and then allow the browser to interact with that data.

This avoids unnecessary browser requests when the initial page already needs the information.

### 🖆 Example: Product Search

Server Component:

```tsx
// app/products/page.tsx

import { database } from "@/lib/database";
import ProductSearch from "./product-search";

export default async function ProductsPage() {
  const products = await database.product.findMany({
    select: {
      id: true,
      name: true,
      price: true,
    },
  });

  return (
    <main>
      <h1>Products</h1>

      <ProductSearch products={products} />
    </main>
  );
}
```

Client Component:

```tsx
// app/products/product-search.tsx

"use client";

import { useState } from "react";

type Product = {
  id: string;
  name: string;
  price: number;
};

export default function ProductSearch({
  products,
}: {
  products: Product[];
}) {
  const [query, setQuery] = useState("");

  const results = products.filter((product) =>
    product.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <section>
      <input
        type="search"
        value={query}
        onChange={(event) => setQuery(event.target.value)}
        placeholder="Search products..."
      />

      <ul>
        {results.map((product) => (
          <li key={product.id}>
            {product.name} - ${product.price}
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### 🖆 Advantages

* Initial data is available in the first server-rendered response.
* No additional request is required for local filtering.
* Database access remains on the server.
* Interactive state stays inside the Client Component.
* The page can retain a small client-side module graph.

### 🖆 When This Pattern Is Not Ideal

Passing an entire large dataset to the browser may be inefficient.

For example, sending 50,000 products just to support search can increase the response size and browser memory usage.

In that situation, use server-side search with URL parameters or a client-triggered request to a Route Handler.

# 🗁 Client Component Islands

A Client Component island is a small interactive section embedded within a larger server-rendered page.

The page remains primarily server-oriented, while individual interactive features run through Client Components.

### 🖆 Example Architecture

```text
Product Page (Server)
│
├── Header (Server)
│
├── Product Information (Server)
│
├── Image Gallery (Client)
│
├── Quantity Selector (Client)
│
├── Add To Cart (Client)
│
├── Product Description (Server)
│
├── Reviews (Server)
│
└── Review Form (Client)
```

### 🖆 Example: Interactive Quantity Selector

```tsx
// app/products/quantity-selector.tsx

"use client";

import { useState } from "react";

export default function QuantitySelector() {
  const [quantity, setQuantity] = useState(1);

  function decrement() {
    setQuantity((current) => Math.max(1, current - 1));
  }

  function increment() {
    setQuantity((current) => current + 1);
  }

  return (
    <div>
      <button onClick={decrement} aria-label="Decrease quantity">
        -
      </button>

      <span>{quantity}</span>

      <button onClick={increment} aria-label="Increase quantity">
        +
      </button>
    </div>
  );
}
```

Server Component:

```tsx
// app/products/[id]/page.tsx

import { database } from "@/lib/database";
import QuantitySelector from "../quantity-selector";

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  const product = await database.product.findUnique({
    where: { id },
    select: {
      id: true,
      name: true,
      price: true,
      description: true,
    },
  });

  if (!product) {
    return <p>Product not found.</p>;
  }

  return (
    <main>
      <h1>{product.name}</h1>

      <p>Price: ${product.price}</p>

      <QuantitySelector />

      <p>{product.description}</p>
    </main>
  );
}
```

The page and product information remain Server Components. Only the quantity selector requires client-side state.

### 🖆 Benefits

* Interactive features remain isolated.
* Static content does not need client-side state.
* Client dependencies can be limited to the required features.
* Components can be developed and maintained independently.

# 🗁 Server Components as Children

A Client Component can receive Server Component output through `children` or another supported React slot.

This pattern is useful when an interactive wrapper needs to control how content is displayed without implementing that content itself.

### 🖆 Example: Interactive Accordion

Client Component:

```tsx
// components/accordion.tsx

"use client";

import { useState, type ReactNode } from "react";

export default function Accordion({
  title,
  children,
}: {
  title: string;
  children: ReactNode;
}) {
  const [open, setOpen] = useState(false);

  return (
    <section>
      <button
        aria-expanded={open}
        onClick={() => setOpen((value) => !value)}
      >
        {title}
      </button>

      {open && <div>{children}</div>}
    </section>
  );
}
```

Server Component:

```tsx
// app/page.tsx

import Accordion from "@/components/accordion";

async function CompanyInformation() {
  const information = {
    name: "Example Company",
    description: "A company providing software solutions.",
  };

  return (
    <article>
      <h2>{information.name}</h2>
      <p>{information.description}</p>
    </article>
  );
}

export default function Page() {
  return (
    <main>
      <h1>About Us</h1>

      <Accordion title="Company Information">
        <CompanyInformation />
      </Accordion>
    </main>
  );
}
```

The accordion controls visibility, while the parent Server Component supplies the content.

### 🖆 Important Consideration

The Server Component output is part of the server-generated component tree.

The Client Component does not gain the ability to import server-only modules or execute the Server Component itself.

It only controls how the supplied output is presented.

# 🗁 Server Components with Client-Side Context

React Context is useful for sharing client-side state between multiple interactive components.

A common pattern is to create a Client Component provider and place it around the application content from a Server Component layout.

### 🖆 Example: Shopping Cart Provider

Provider:

```tsx
// app/providers/cart-provider.tsx

"use client";

import {
  createContext,
  useContext,
  useReducer,
  type ReactNode,
} from "react";

type CartItem = {
  id: string;
  name: string;
  price: number;
  quantity: number;
};

type CartAction =
  | { type: "add"; item: Omit<CartItem, "quantity"> }
  | { type: "remove"; id: string }
  | { type: "clear" };

function cartReducer(
  state: CartItem[],
  action: CartAction
): CartItem[] {
  switch (action.type) {
    case "add": {
      const existing = state.find(
        (item) => item.id === action.item.id
      );

      if (existing) {
        return state.map((item) =>
          item.id === action.item.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        );
      }

      return [
        ...state,
        { ...action.item, quantity: 1 },
      ];
    }

    case "remove":
      return state.filter((item) => item.id !== action.id);

    case "clear":
      return [];

    default:
      return state;
  }
}

const CartContext = createContext<{
  items: CartItem[];
  dispatch: React.Dispatch<CartAction>;
} | null>(null);

export function CartProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [items, dispatch] = useReducer(cartReducer, []);

  return (
    <CartContext.Provider value={{ items, dispatch }}>
      {children}
    </CartContext.Provider>
  );
}

export function useCart() {
  const context = useContext(CartContext);

  if (!context) {
    throw new Error("useCart must be used inside CartProvider");
  }

  return context;
}
```

Root layout:

```tsx
// app/layout.tsx

import { CartProvider } from "./providers/cart-provider";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <CartProvider>
          {children}
        </CartProvider>
      </body>
    </html>
  );
}
```

Client Component using the context:

```tsx
// components/cart-summary.tsx

"use client";

import { useCart } from "@/app/providers/cart-provider";

export default function CartSummary() {
  const { items } = useCart();

  const totalItems = items.reduce(
    (total, item) => total + item.quantity,
    0
  );

  return <p>Cart Items: {totalItems}</p>;
}
```

### 🖆 Architecture Considerations

* Keep providers focused on related state.
* Avoid placing every application state value in one global context.
* Keep server data fetching outside client providers when practical.
* Remember that Server Components cannot consume values from Client Component context.
* Consider a dedicated state-management library when shared state becomes complex.

# 🗁 URL as Shared State

Some application state belongs in the URL rather than exclusively in React component state.

Examples include:

* Search queries.
* Pagination.
* Sorting.
* Filters.
* Selected categories.
* Date ranges.

URL-based state is useful because it can be bookmarked, shared, and restored through browser navigation.

### 🖆 Example: Search Query in the URL

Client Component:

```tsx
// app/products/search.tsx

"use client";

import { useRouter, useSearchParams } from "next/navigation";

export default function ProductSearch() {
  const router = useRouter();
  const searchParams = useSearchParams();

  const query = searchParams.get("q") ?? "";

  function handleChange(value: string) {
    const params = new URLSearchParams(searchParams.toString());

    if (value) {
      params.set("q", value);
    } else {
      params.delete("q");
    }

    const queryString = params.toString();

    router.replace(
      queryString ? `/products?${queryString}` : "/products",
      { scroll: false }
    );
  }

  return (
    <input
      type="search"
      value={query}
      onChange={(event) => handleChange(event.target.value)}
      placeholder="Search products..."
    />
  );
}
```

Server Component:

```tsx
// app/products/page.tsx

import { database } from "@/lib/database";
import ProductSearch from "./search";

type PageProps = {
  searchParams: Promise<{
    q?: string;
  }>;
};

export default async function ProductsPage({
  searchParams,
}: PageProps) {
  const { q = "" } = await searchParams;

  const products = await database.product.findMany({
    where: q
      ? {
          name: {
            contains: q,
            mode: "insensitive",
          },
        }
      : undefined,
  });

  return (
    <main>
      <h1>Products</h1>

      <ProductSearch />

      <ul>
        {products.map((product) => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </main>
  );
}
```

This example demonstrates the architecture, but a production search field should usually debounce updates or submit them explicitly to avoid triggering a navigation for every keystroke.

### 🖆 Benefits

* URLs can be shared.
* Browser history reflects navigation state.
* Search state survives page refreshes.
* Server Components can read query parameters.
* Data can be retrieved according to the current URL.

# 🗁 Server Actions with Client Components

Server Functions, commonly called Server Actions when used for mutations, allow Client Components to trigger server-side operations.

They are useful for operations such as:

* Creating records.
* Updating records.
* Deleting records.
* Submitting forms.
* Triggering server-side workflows.

### 🖆 Example: Form Submission

Server Function:

```tsx
// app/actions.ts

"use server";

import { database } from "@/lib/database";

export async function createUser(formData: FormData) {
  const name = formData.get("name");

  if (typeof name !== "string" || !name.trim()) {
    return {
      success: false,
      message: "Name is required",
    };
  }

  await database.user.create({
    data: {
      name: name.trim(),
    },
  });

  return {
    success: true,
    message: "User created successfully",
  };
}
```

Client Component:

```tsx
// app/create-user-form.tsx

"use client";

import { useState } from "react";
import { createUser } from "./actions";

export default function CreateUserForm() {
  const [message, setMessage] = useState("");

  async function handleSubmit(formData: FormData) {
    const result = await createUser(formData);

    setMessage(result.message);
  }

  return (
    <form action={handleSubmit}>
      <input
        name="name"
        type="text"
        placeholder="Enter name"
        required
      />

      <button type="submit">
        Create User
      </button>

      <p>{message}</p>
    </form>
  );
}
```

### 🖆 Important Considerations

* Server Functions execute on the server.
* Their invocation crosses a network boundary.
* They should be treated as externally reachable operations.
* Always authenticate and authorize sensitive operations.
* Validate all submitted data on the server.
* Handle errors and unexpected responses.
* Do not use Server Functions as a replacement for every ordinary data-fetching request.

For forms that need built-in pending-state handling, React's `useActionState` and `useFormStatus` are useful tools to explore.

# 🗁 Server Rendering with Client-Side Hydration

Client Components can participate in the initial server-generated HTML and become interactive through hydration.

This means a component's client-side functionality does not require abandoning server prerendering.

### 🖆 Initial Rendering Flow

```text
Browser Requests Page
        |
        v
Next.js Server
        |
        v
Render Server Components
        |
        v
Render Initial HTML
        |
        v
Send HTML and RSC Payload
        |
        v
Browser Displays HTML
        |
        v
Client JavaScript Loads
        |
        v
Hydration
        |
        v
Interactive Components
```

### 🖆 Example

```tsx
"use client";

import { useState } from "react";

export default function ToggleButton() {
  const [active, setActive] = useState(false);

  return (
    <button onClick={() => setActive((value) => !value)}>
      {active ? "Active" : "Inactive"}
    </button>
  );
}
```

The initial HTML can contain the button and its initial label.

After hydration, React attaches the required interactive behavior.

### 🖆 Avoid Hydration Mismatches

The initial browser render must produce output consistent with the server-generated HTML.

Avoid rendering values that differ between the server and browser during the initial render.

Problematic examples include:

```tsx
"use client";

export default function Example() {
  return (
    <p>{Math.random()}</p>
  );
}
```

```tsx
"use client";

export default function Example() {
  return (
    <p>{new Date().toLocaleString()}</p>
  );
}
```

These values may differ between server and browser rendering.

Prefer stable initial values and move browser-dependent updates into effects when appropriate.

# 🗁 Loading and Error Boundaries

Server and Client Components can be used together with Next.js loading and error handling conventions.

### 🖆 Loading UI

A route-level `loading.tsx` file provides a loading state while the route segment's content is being prepared.

Example:

```tsx
// app/products/loading.tsx

export default function Loading() {
  return (
    <main>
      <p>Loading products...</p>
    </main>
  );
}
```

You can also use React Suspense to provide a loading fallback around a component that suspends.

```tsx
// app/page.tsx

import { Suspense } from "react";
import ProductList from "./product-list";

export default function Page() {
  return (
    <main>
      <h1>Products</h1>

      <Suspense fallback={<p>Loading products...</p>}>
        <ProductList />
      </Suspense>
    </main>
  );
}
```

### 🖆 Error Boundaries

Next.js supports route-segment error handling through `error.tsx`.

An `error.tsx` file is a Client Component because it uses error boundary functionality and may provide interactive recovery controls.

```tsx
// app/products/error.tsx

"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <main>
      <h2>Something went wrong</h2>

      <p>{error.message}</p>

      <button onClick={() => reset()}>
        Try Again
      </button>
    </main>
  );
}
```

Avoid exposing sensitive server error details to users in production. Log detailed diagnostics securely on the server and display a suitable user-facing message.

# 🗁 Choosing the Right Pattern

| Pattern | Best use case |
| --- | --- |
| Server-first architecture | Applications primarily displaying server-provided content |
| Server fetching with client interactions | Initial data with local interactive behavior |
| Client Component islands | Small interactive sections within large pages |
| Server Components as children | Interactive wrappers around server-rendered content |
| Client-side Context | Shared interactive state |
| URL-based state | Search, filters, sorting, and pagination |
| Server Functions | Client-triggered server mutations |
| Server rendering and hydration | Interactive interfaces with useful initial HTML |
| Loading and error boundaries | Asynchronous UI and failure handling |

# 🗁 Common Architectural Mistakes

### 🖆 Making the Entire Application a Client Component

**Problem:** The root layout or large page receives `"use client"` unnecessarily.

**Why it matters:** More dependencies enter the client module graph.

**Better approach:** Keep layouts and pages server-oriented and isolate interactive features.

### 🖆 Fetching Everything in useEffect

**Problem:** All initial data is fetched after the page loads in the browser.

**Why it matters:** Users may see loading states unnecessarily, and the application may make additional requests that could have been avoided.

**Better approach:** Fetch initial data in Server Components when appropriate.

### 🖆 Passing Entire Database Records to the Browser

**Problem:** Components receive unnecessary fields.

**Why it matters:** This increases payload size and may expose information the UI does not need.

**Better approach:** Select and pass only the required fields.

### 🖆 Putting Server Logic in Client Modules

**Problem:** Database queries or private credentials are imported into Client Components.

**Why it matters:** Server-only functionality does not belong in the browser dependency graph.

**Better approach:** Keep privileged operations in Server Components, Route Handlers, or Server Functions.

### 🖆 Using Context for All Application Data

**Problem:** Every data source is placed into one global provider.

**Why it matters:** State ownership becomes unclear and components become unnecessarily coupled.

**Better approach:** Use local state for local interactions, URL state for navigational state, server fetching for server data, and context for genuinely shared client state.

### 🖆 Ignoring Server-Side Authorization

**Problem:** Sensitive actions rely only on client-side checks.

**Why it matters:** Users can bypass browser interfaces and send requests directly.

**Better approach:** Authenticate and authorize every protected server operation.

# 🗁 Practical Project Architecture

A scalable Next.js project might use the following structure:

```text
app/
├── layout.tsx
├── page.tsx
│
├── products/
│   ├── page.tsx
│   ├── loading.tsx
│   ├── error.tsx
│   ├── actions.ts
│   │
│   └── components/
│       ├── product-filter.tsx
│       ├── product-search.tsx
│       ├── product-card.tsx
│       ├── quantity-selector.tsx
│       └── add-to-cart.tsx
│
├── providers/
│   ├── theme-provider.tsx
│   └── cart-provider.tsx
│
└── api/
    └── products/
        └── route.ts

components/
├── ui/
│   ├── button.tsx
│   ├── modal.tsx
│   └── input.tsx
│
└── layout/
    ├── header.tsx
    └── footer.tsx

lib/
├── database.ts
├── authentication.ts
└── product-service.ts
```

Suggested responsibilities:

| Location | Responsibility |
| --- | --- |
| `app/products/page.tsx` | Server-side page composition and initial data fetching |
| `app/products/actions.ts` | Server Functions for product operations |
| `app/products/components/` | Product-related UI components |
| `app/providers/` | Shared client-side providers |
| `app/api/` | HTTP Route Handlers |
| `components/ui/` | Reusable UI components |
| `components/layout/` | Application layout components |
| `lib/` | Shared utilities and server-side services |

Keep server-only services protected from accidental client imports.

# 🗁 Exercises

### 🖆 Exercise: Build a Server-First Product Page

Create a product page that:

* Retrieves product data from a database on the server.
* Displays product information using Server Components.
* Provides interactive category filtering.
* Implements a client-side search field.
* Uses only the required Client Component boundaries.

### 🖆 Exercise: Implement Client Component Islands

Build a dashboard containing:

* Server-rendered statistics.
* An interactive chart filter.
* A notification toggle.
* A server-rendered activity list.
* An interactive settings modal.

Identify the smallest practical client boundaries.

### 🖆 Exercise: Create a Shared Cart Provider

Build a shopping cart using Context and `useReducer`.

Implement:

* Add item.
* Remove item.
* Update quantity.
* Calculate total items.
* Calculate total price.
* Clear cart.

Keep the provider and cart interactions in Client Components.

### 🖆 Exercise: Implement URL-Based Filtering

Create a product page with:

* Search query parameters.
* Category filters.
* Pagination.
* Sorting.

Make sure the server reads the URL state and retrieves the corresponding data.

### 🖆 Exercise: Implement a Server Mutation

Create a product creation form that invokes a Server Function.

Implement:

* Input validation.
* Authentication.
* Authorization.
* Database insertion.
* Success and error states.

### 🖆 Exercise: Refactor a Client-Heavy Application

Start with an application where every page and component is marked `"use client"`.

Refactor it to:

* Keep data retrieval on the server.
* Separate interactive features.
* Use context only for shared client state.
* Keep private dependencies outside the client module graph.
* Minimize client-side JavaScript.

# 🗁 Key Takeaways

* Server-first architecture should be the default approach in the Next.js App Router.
* Server Components are responsible for server-side data access and content rendering.
* Client Components provide interactive behavior and browser-side state.
* Client Component islands isolate interactivity within larger server-rendered pages.
* Server Component output can be passed into Client Components through `children` and supported slots.
* Server data can be fetched initially and passed to Client Components for interaction.
* Context is useful for shared client-side state, not as a universal data-management solution.
* URL parameters are suitable for shareable navigation state.
* Server Functions and Route Handlers provide ways to execute server-side operations from the browser.
* Hydration makes prerendered Client Components interactive.
* Loading and error boundaries help manage asynchronous rendering and failures.
* Good component boundaries improve performance, security, scalability, and maintainability.

# 🗁 Further Reading

* [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
* [Next.js: Updating Data](https://nextjs.org/docs/app/getting-started/updating-data)
* [Next.js: Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
* [Next.js: Loading UI and Streaming](https://nextjs.org/docs/app/getting-started/loading-ui-and-streaming)
* [Next.js: Error Handling](https://nextjs.org/docs/app/getting-started/error-handling)
* [React: Server Components](https://react.dev/reference/rsc/server-components)
* [React: useContext](https://react.dev/reference/react/useContext)
* [React: useReducer](https://react.dev/reference/react/useReducer)
