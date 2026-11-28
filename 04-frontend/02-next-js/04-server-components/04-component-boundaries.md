# Component Boundaries in Next.js

Component boundaries define how an application separates responsibilities between Server Components and Client Components.

In the Next.js App Router, understanding these boundaries is essential for building applications that are interactive, performant, maintainable, and secure.

A well-designed component architecture keeps server-side operations on the server while introducing client-side JavaScript only where interaction requires it.

# 🗁 Understanding Component Boundaries

### 🖆 What Is a Component Boundary?

A component boundary is the architectural separation between components with different responsibilities or execution environments.

In Next.js, the most important boundary is the separation between:

* Server Component modules.
* Client Component modules.

Server Components are the default in the App Router. Client Components are introduced through the `"use client"` directive.

Example:

```text
Application
│
├── Server Component
│   ├── Header
│   ├── Product Details
│   └── Footer
│
└── Client Component
    ├── Search Input
    ├── Add To Cart
    └── Theme Toggle
```

The goal is not to make every component a Server Component or every component a Client Component.

The goal is to assign each component the execution capabilities it actually needs.

### 🖆 Why Component Boundaries Matter

Well-designed boundaries provide several benefits:

* Reduce unnecessary client-side JavaScript.
* Keep database access and private credentials on the server.
* Improve initial rendering performance.
* Separate data fetching from UI interaction.
* Make components easier to maintain and test.
* Encourage reusable component architecture.
* Reduce accidental dependency between server and browser environments.

# 🗁 Server Component Boundaries

Server Components execute in the server environment and are suitable for operations that should not be included in the browser bundle.

### 🖆 Typical Server Component Responsibilities

Use Server Components for:

* Database queries.
* Accessing private environment variables.
* Reading protected server-side data.
* Fetching data needed for initial page rendering.
* Rendering static content.
* Processing data before passing it to interactive components.
* Composing page layouts.

Example:

```tsx
// app/products/page.tsx

import { database } from "@/lib/database";
import ProductList from "./product-list";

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

      <ProductList products={products} />
    </main>
  );
}
```

The page retrieves data on the server and passes the required information to the Client Component.

### 🖆 Server Component Characteristics

* Can be asynchronous in the App Router.
* Can access server-only resources.
* Cannot use client-side state hooks.
* Cannot register browser event handlers.
* Cannot directly access browser APIs.
* Can compose Client Components.
* Can pass supported serializable data to Client Components.

# 🗁 Client Component Boundaries

Client Components are appropriate for features that need browser-side interaction.

### 🖆 Typical Client Component Responsibilities

Use Client Components for:

* Interactive forms.
* Search interfaces.
* Dropdown menus.
* Modal dialogs.
* Tabs and accordions.
* Shopping cart controls.
* Theme toggles.
* Browser event listeners.
* Client-side navigation interactions.
* Components that consume React Context.

Example:

```tsx
// app/products/product-list.tsx

"use client";

import { useState } from "react";

type Product = {
  id: string;
  name: string;
  price: number;
};

export default function ProductList({
  products,
}: {
  products: Product[];
}) {
  const [query, setQuery] = useState("");

  const filteredProducts = products.filter((product) =>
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

The component manages interactive filtering while receiving its initial product data from the server.

### 🖆 Client Component Characteristics

* Supports React state and effects.
* Supports event handlers.
* Can use browser APIs in appropriate browser execution contexts.
* Can consume client-side context.
* Can use Next.js client navigation hooks.
* Can be prerendered into HTML during an initial page load.
* Contributes its client-side dependencies to the browser JavaScript bundle.

# 🗁 The Server-to-Client Boundary

The Server-to-Client boundary is where server-rendered component output and data are integrated with Client Components.

### 🖆 Passing Data Through Props

Server Components can pass supported serializable values to Client Components.

Server Component:

```tsx
// app/products/page.tsx

import ProductFilter from "./product-filter";

export default async function ProductsPage() {
  const products = [
    { id: "1", name: "Laptop", category: "Electronics" },
    { id: "2", name: "Keyboard", category: "Accessories" },
    { id: "3", name: "Monitor", category: "Electronics" },
  ];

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
      : products.filter((product) => product.category === category);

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
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

The server retrieves the initial data, while the browser handles interactive filtering.

### 🖆 Serialization Requirements

Values passed across the Server Component to Client Component boundary must satisfy React's serialization requirements.

Common supported values include:

* Strings.
* Numbers.
* Booleans.
* `null`.
* Arrays of supported values.
* Plain objects containing supported values.
* React-supported built-in serializable values such as `Date`, `Map`, and `Set`.

Ordinary function references and arbitrary class instances cannot generally be passed as props across this boundary.

Server Functions are a special supported case.

### 🖆 Avoid Passing Unnecessary Data

Do not send complete database records when the Client Component only needs a few fields.

Instead of:

```tsx
<ProductCard product={completeDatabaseRecord} />
```

Prefer selecting and passing only the required information:

```tsx
<ProductCard
  product={{
    id: product.id,
    name: product.name,
    price: product.price,
  }}
/>
```

This reduces data transfer and limits the information exposed to the browser.

# 🗁 The Client-to-Server Boundary

Client Components sometimes need to request server-side operations.

Examples include:

* Creating a database record.
* Updating a user profile.
* Processing a payment.
* Deleting a resource.
* Uploading a file.
* Performing privileged operations.

These operations must execute on the server.

### 🖆 Using Route Handlers

A Client Component can communicate with a Route Handler through HTTP requests.

Route Handler:

```tsx
// app/api/products/route.ts

import { database } from "@/lib/database";

export async function POST(request: Request) {
  const body = await request.json();

  if (
    typeof body.name !== "string" ||
    body.name.trim().length === 0
  ) {
    return Response.json(
      { message: "Product name is required" },
      { status: 400 }
    );
  }

  const product = await database.product.create({
    data: {
      name: body.name.trim(),
    },
  });

  return Response.json(product, { status: 201 });
}
```

Client Component:

```tsx
"use client";

import { useState } from "react";

export default function CreateProduct() {
  const [name, setName] = useState("");
  const [message, setMessage] = useState("");

  async function handleSubmit() {
    const response = await fetch("/api/products", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ name }),
    });

    const result = await response.json();

    if (!response.ok) {
      setMessage(result.message ?? "Unable to create product");
      return;
    }

    setMessage("Product created successfully");
    setName("");
  }

  return (
    <div>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
        placeholder="Product name"
      />

      <button onClick={handleSubmit}>
        Create Product
      </button>

      <p>{message}</p>
    </div>
  );
}
```

The Route Handler owns the database operation, while the Client Component owns the interaction.

In a real application, the Route Handler must also authenticate the user, authorize the operation, and validate all relevant input on the server.

### 🖆 Using Server Functions

Next.js also supports Server Functions, commonly used through Server Actions.

A Server Function can be invoked from a Client Component through supported React and Next.js mechanisms.

For example:

```tsx
// app/actions.ts

"use server";

import { database } from "@/lib/database";

export async function createProduct(name: string) {
  const normalizedName = name.trim();

  if (!normalizedName) {
    throw new Error("Product name is required");
  }

  return database.product.create({
    data: {
      name: normalizedName,
    },
  });
}
```

Client Component:

```tsx
"use client";

import { useState } from "react";
import { createProduct } from "./actions";

export default function CreateProduct() {
  const [name, setName] = useState("");

  async function handleSubmit() {
    await createProduct(name);
    setName("");
  }

  return (
    <div>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
      />

      <button onClick={handleSubmit}>
        Create Product
      </button>
    </div>
  );
}
```

The `"use server"` directive marks the exported function as a Server Function. It does not turn the module into a Server Component.

Server Functions are remotely callable operations. Treat them as externally reachable entry points: authenticate, authorize, validate inputs, and handle failures.

# 🗁 Composition Boundaries

Composition allows Server Components and Client Components to work together without unnecessarily expanding the client module graph.

### 🖆 Importing a Client Component into a Server Component

This is a normal and recommended pattern.

```tsx
// app/page.tsx

import SearchBox from "./search-box";

export default function Page() {
  return (
    <main>
      <h1>Search</h1>
      <SearchBox />
    </main>
  );
}
```

```tsx
// app/search-box.tsx

"use client";

import { useState } from "react";

export default function SearchBox() {
  const [query, setQuery] = useState("");

  return (
    <input
      value={query}
      onChange={(event) => setQuery(event.target.value)}
      placeholder="Search..."
    />
  );
}
```

The page remains a Server Component, while the search box is interactive.

### 🖆 Passing Server Components as Children

A Server Component can pass its output into a Client Component through `children`.

```tsx
// app/page.tsx

import InteractivePanel from "./interactive-panel";
import ServerContent from "./server-content";

export default function Page() {
  return (
    <InteractivePanel>
      <ServerContent />
    </InteractivePanel>
  );
}
```

```tsx
// app/interactive-panel.tsx

"use client";

import { useState, type ReactNode } from "react";

export default function InteractivePanel({
  children,
}: {
  children: ReactNode;
}) {
  const [visible, setVisible] = useState(true);

  return (
    <section>
      <button onClick={() => setVisible((value) => !value)}>
        Toggle Content
      </button>

      {visible && children}
    </section>
  );
}
```

```tsx
// app/server-content.tsx

export default async function ServerContent() {
  return (
    <article>
      <h2>Server Content</h2>
      <p>This component is rendered on the server.</p>
    </article>
  );
}
```

The Server Component is not imported into the Client Component module graph. Its rendered output is passed through the composition boundary.

### 🖆 Avoid Importing Server Components Directly into Client Components

Avoid this architecture:

```tsx
"use client";

import ServerContent from "./server-content";

export default function InteractivePanel() {
  return (
    <div>
      <ServerContent />
    </div>
  );
}
```

When a Client Component imports another component, that dependency enters the client module graph. The imported component is no longer being used as a Server Component in this composition.

Instead, compose the Server Component from a Server Component parent and pass it through a slot such as `children`.

# 🗁 Context Provider Boundaries

React Context providers require Client Components, but they can wrap Server Component output.

### 🖆 Provider Architecture

```text
Root Layout (Server Component)
        |
        v
Theme Provider (Client Component)
        |
        v
Page Output
        |
        +----------------------+
        |                      |
        v                      v
Server Component        Client Component
                              |
                              v
                       useTheme()
```

Example provider:

```tsx
// app/providers.tsx

"use client";

import { createContext, useContext, useState } from "react";

type Theme = "light" | "dark";

const ThemeContext = createContext<{
  theme: Theme;
  toggleTheme: () => void;
} | null>(null);

export function ThemeProvider({
  children,
}: {
  children: React.ReactNode;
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

Root layout:

```tsx
// app/layout.tsx

import { ThemeProvider } from "./providers";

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

The provider can wrap Server Component output, but Server Components cannot consume the client context value themselves.

# 🗁 Nested Client Component Boundaries

Client Components can contain other Client Components.

A client boundary is not required for every nested component.

### 🖆 Example

```text
Product Explorer (Client)
│
├── Search Input
│
├── Category Filter
│
└── Product List
    │
    ├── Product Card
    │   └── Add To Cart Button
    │
    └── Product Card
        └── Add To Cart Button
```

If these components are imported into the `ProductExplorer` client module graph, they are client-side dependencies.

A separate `"use client"` directive is not needed in each nested module unless a module also needs to serve as a separate Client Component entry point when imported elsewhere.

### 🖆 Avoid Unnecessary Nested Boundaries

Avoid adding `"use client"` to every nested component without a reason.

Prefer clear module ownership:

```text
components/
├── product-explorer.tsx
├── search-input.tsx
├── category-filter.tsx
├── product-list.tsx
└── product-card.tsx
```

The parent can establish the client boundary, and its imported children participate in that client module graph.

# 🗁 Layout and Page Boundaries

Next.js layouts and pages are Server Components by default.

You can keep them as Server Components while including smaller interactive sections.

### 🖆 Recommended Layout Architecture

```text
app/
├── layout.tsx                 # Server Component
├── page.tsx                   # Server Component
│
├── components/
│   ├── header.tsx             # Server Component
│   ├── navigation.tsx         # Server Component
│   ├── mobile-menu.tsx        # Client Component
│   ├── theme-toggle.tsx       # Client Component
│   ├── product-grid.tsx       # Server Component
│   └── add-to-cart.tsx        # Client Component
│
└── providers/
    └── theme-provider.tsx     # Client Component
```

A layout can remain server-rendered even when it includes a client-side provider or interactive navigation component.

### 🖆 When Should a Page Become a Client Component?

A route page rarely needs to become a Client Component in its entirety.

Consider keeping the page as a Server Component and extracting interactive sections.

If a page is fundamentally a browser-driven application, it may contain a larger client-side subtree. Even then, keep server data access and privileged operations on the server.

# 🗁 Common Boundary Design Problems

### 🖆 Problem: Entire Application Marked as Client

**Cause:** `"use client"` is placed in the root layout unnecessarily.

**Impact:**

* Larger client module graph.
* More JavaScript delivered to the browser.
* More client-side dependencies.
* Reduced separation between server and client responsibilities.

**Solution:** Keep the root layout as a Server Component and introduce smaller Client Component providers or interactive components.

### 🖆 Problem: Database Module Imported into Client Code

**Cause:** A Client Component directly imports a database utility.

**Impact:**

* Server-only dependencies enter the client module graph.
* Build errors or accidental exposure of server functionality.

**Solution:** Fetch data on the server and pass the required results through props.

### 🖆 Problem: Too Much Data Passed to Client Components

**Cause:** Complete database records are passed when only a few fields are needed.

**Impact:**

* Unnecessary data transfer.
* Increased serialization overhead.
* More information exposed to the browser.

**Solution:** Select and pass only the required fields.

### 🖆 Problem: Server Components Imported into Client Modules

**Cause:** A Client Component directly imports a component intended to execute on the server.

**Impact:** The imported module becomes part of the client dependency graph rather than being composed as a Server Component.

**Solution:** Pass the Server Component output through `children` or another supported slot from a Server Component parent.

### 🖆 Problem: Confusing Rendering with Component Type

**Cause:** Assuming that a Client Component only renders in the browser.

**Impact:** Browser API access during prerendering can cause errors or hydration mismatches.

**Solution:** Remember that Client Components can be prerendered on the server during initial page loads.

# 🗁 Practical Architecture Example

Consider an e-commerce product page.

The page needs:

* Product information from a database.
* A product image gallery.
* A quantity selector.
* An add-to-cart button.
* Product reviews.
* A review submission form.

A reasonable architecture is:

```text
Product Page (Server Component)
│
├── Product Information (Server Component)
│
├── Product Gallery (Client Component)
│
├── Quantity Selector (Client Component)
│
├── Add To Cart (Client Component)
│
├── Product Reviews (Server Component)
│
└── Review Form (Client Component)
```

The page fetches product information and reviews on the server.

Interactive components receive only the data they need.

The add-to-cart operation communicates with a protected server endpoint or Server Function.

This design keeps the initial page content server-oriented while allowing the required interactive features to operate in the browser.

# 🗁 Component Boundary Design Checklist

Use this checklist when designing a Next.js component architecture.

* [ ] Is the component's responsibility clearly defined?
* [ ] Does it actually require client-side functionality?
* [ ] Can it remain a Server Component?
* [ ] Is `"use client"` placed at the smallest practical boundary?
* [ ] Are server-only dependencies excluded from the client module graph?
* [ ] Are props compatible with React serialization?
* [ ] Is unnecessary data kept out of client props?
* [ ] Can Server Component output be passed through `children` or another slot?
* [ ] Are context providers limited to the components that need them?
* [ ] Are database operations performed on the server?
* [ ] Are authentication and authorization enforced on the server?
* [ ] Is the client-side dependency graph reasonably small?

# 🗁 Exercises

### 🖆 Exercise: Design a Dashboard

Design a dashboard with:

* A server-rendered header.
* A server-rendered statistics section.
* An interactive date filter.
* A client-side notification toggle.
* A server-rendered activity list.

Identify the Server Component and Client Component boundaries.

### 🖆 Exercise: Refactor a Client-Heavy Page

Start with a page marked `"use client"` that contains both static content and interactive controls.

Refactor it into:

* A Server Component page.
* A Client Component search field.
* A Client Component filter.
* A Client Component action button.
* Server-rendered product information.

### 🖆 Exercise: Build a Shopping Cart Architecture

Design an application with:

* Server-side product retrieval.
* Client-side quantity controls.
* Client-side cart state.
* A server-side checkout operation.

Identify where data crosses the boundaries and which operations require server-side authorization.

### 🖆 Exercise: Composition and Children

Create a Client Component modal that receives a Server Component through `children`.

Verify that the Server Component is composed by a Server Component parent rather than directly imported into the modal module.

### 🖆 Exercise: Analyze a Module Graph

Create a component tree with at least three Server Components and three Client Components.

Draw the module dependency graph and identify:

* Client entry points.
* Client-side dependencies.
* Server-only dependencies.
* Data passed across boundaries.
* Interactive features.

# 🗁 Key Takeaways

* Component boundaries separate server-side and client-side responsibilities.
* Server Components are the default in the Next.js App Router.
* Client Components are introduced through `"use client"`.
* Client module dependencies become part of the client module graph.
* Server Components can import and render Client Components.
* Server Component output can be composed into Client Components through `children` and other supported slots.
* Ordinary functions cannot generally cross the Server Component serialization boundary.
* Client Components can communicate with server operations through Route Handlers and Server Functions.
* Context providers can wrap Server Component output, but Server Components cannot consume client context.
* Narrow component boundaries improve performance, security, and maintainability.
* Authentication, authorization, and data validation must be enforced on the server.

# 🗁 Further Reading

* [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
* [Next.js: use client Directive](https://nextjs.org/docs/app/api-reference/directives/use-client)
* [Next.js: Server Functions](https://nextjs.org/docs/app/getting-started/updating-data)
* [Next.js: Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
* [React: Server Components](https://react.dev/reference/rsc/server-components)
* [React: use client](https://react.dev/reference/rsc/use-client)
