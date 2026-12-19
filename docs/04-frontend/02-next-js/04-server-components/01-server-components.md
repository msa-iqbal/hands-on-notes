# Next.js Server Components

Server Components are React components that execute on the server and allow developers to build user interfaces using server-side resources without sending their component implementation to the browser as ordinary Client Component JavaScript.

In the Next.js App Router, **Server Components are the default component type**.

They are particularly useful for:

* Fetching data from databases and APIs.
* Accessing private server-side resources.
* Keeping sensitive credentials away from the browser.
* Rendering content-heavy pages.
* Reducing client-side JavaScript.
* Building scalable application architectures.
* Separating server-side logic from interactive browser functionality.

# 🗁 What Are Server Components?

Server Components are React components that execute in a server environment.

Unlike Client Components, they cannot directly use browser event handlers or client-side React hooks such as `useState` and `useEffect`.

They can, however:

* Execute asynchronous functions.
* Fetch data from APIs.
* Query databases through server-side libraries.
* Access server-side resources.
* Render HTML and React Server Components output.
* Pass supported props to Client Components.

Example:

```tsx
// app/page.tsx

export default function HomePage() {
  return (
    <main>
      <h1>Welcome to Next.js</h1>
      <p>This is a Server Component.</p>
    </main>
  );
}
```

No `"use client"` directive is required.

The component executes on the server and participates in the server-rendered response.

# 🗁 Why Server Components?

Traditional frontend applications often perform substantial data fetching and rendering work in the browser.

This can introduce additional JavaScript, API requests, and client-side processing.

Server Components allow developers to move appropriate work to the server.

For example, consider an application that displays products.

Without Server Components, the browser might need to:

* Download application JavaScript.
* Execute a component.
* Request product data from an API.
* Wait for the response.
* Update the interface.

With Server Components, the server can retrieve the product data and render the product interface before sending the response.

This can reduce unnecessary browser-side work.

# 🗁 How Server Components Work

Server Components participate in the React Server Components architecture.

During rendering, React produces a representation of the component tree called the **React Server Components payload**, commonly called the RSC payload.

The payload contains information needed by React to represent the rendered Server Component tree and integrate Client Components.

During an initial page load, Next.js uses the server-rendered output and RSC payload to prepare the page response.

A simplified workflow:

```text
        Browser Request
              |
              v
         Next.js Server
              |
              v
       Execute Server Components
              |
              v
        Fetch Required Data
              |
              v
       Render Component Tree
              |
       +------+------+
       |             |
       v             v
   HTML Output    RSC Payload
       |             |
       +------+------+
              |
              v
        Browser Response
              |
              v
        Display Page
              |
              v
       Hydrate Client Components
```

The exact delivery process varies between initial page loads, client-side navigations, prerendered routes, and streamed responses.

# 🗁 Server Components Are the Default

In the Next.js App Router, components are Server Components unless they belong to a client module boundary.

Example:

```text
app/
├── page.tsx
├── about/
│   └── page.tsx
└── products/
    └── page.tsx
```

All three page components are Server Components by default.

Example:

```tsx
// app/products/page.tsx

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>
      <p>Browse our products.</p>
    </main>
  );
}
```

You do not need to write:

```tsx
"use server";
```

`"use server"` is a separate directive used for Server Functions, including Server Actions. It does not define a Server Component.

# 🗁 Server Components and Asynchronous Data Fetching

One of the most useful features of Server Components is support for asynchronous rendering.

You can define an asynchronous component and fetch data directly inside it.

Example:

```tsx
// app/users/page.tsx

interface User {
  id: number;
  name: string;
  email: string;
}

async function getUsers(): Promise<User[]> {
  const response = await fetch(
    "https://api.example.com/users"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <article key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </article>
      ))}
    </main>
  );
}
```

Notice that:

* The component is asynchronous.
* Data fetching happens on the server.
* No `useEffect` is required.
* No client-side loading state is required for this initial server fetch.
* The component can render the fetched information directly.

The route's rendering and caching behavior still depends on its data dependencies and configuration.

# 🗁 Accessing Databases from Server Components

Server Components can communicate directly with databases through server-side libraries.

Example:

```tsx
// app/users/page.tsx

import { db } from "@/lib/db";

export default async function UsersPage() {
  const users = await db.user.findMany({
    select: {
      id: true,
      name: true,
      email: true,
    },
  });

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <article key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </article>
      ))}
    </main>
  );
}
```

The database query executes on the server.

The browser does not need access to the database connection or database credentials.

A good architecture separates database operations into reusable server-side modules.

Example project structure:

```text
src/
├── app/
│   └── users/
│       └── page.tsx
├── lib/
│   └── db.ts
└── services/
    └── user-service.ts
```

This keeps database access separate from presentation logic.

# 🗁 Using Server-Only Modules

Next.js provides the `server-only` package to prevent modules containing sensitive server-side logic from being imported into Client Components.

Example:

```tsx
// lib/db.ts

import "server-only";

import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma?: PrismaClient;
};

export const db =
  globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") {
  globalForPrisma.prisma = db;
}
```

The `server-only` import helps enforce the server boundary.

If a Client Component attempts to import this module, Next.js reports an error.

This is useful for protecting:

* Database clients.
* Private API credentials.
* Authentication utilities.
* Filesystem operations.
* Internal service integrations.

Keep sensitive operations in server-only modules rather than placing them in shared client-accessible code.

# 🗁 Server Components and Environment Variables

Server Components can access environment variables that are not exposed to the browser.

Example:

```tsx
// lib/api.ts

import "server-only";

const API_URL = process.env.INTERNAL_API_URL;

export async function getUsers() {
  if (!API_URL) {
    throw new Error("INTERNAL_API_URL is not configured");
  }

  const response = await fetch(`${API_URL}/users`);

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}
```

Use the module inside a Server Component:

```tsx
// app/users/page.tsx

import { getUsers } from "@/lib/api";

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <main>
      <h1>Users</h1>

      {users.map((user: {
        id: number;
        name: string;
      }) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </main>
  );
}
```

Environment variables prefixed with `NEXT_PUBLIC_` are intended for client-side exposure and should never contain secrets.

# 🗁 Server Components and Client Components

Server Components and Client Components have different responsibilities.

| Feature | Server Components | Client Components |
| --- | --- | --- |
| Execution environment | Server | Browser and server prerendering |
| React state hooks | Not supported | Supported |
| Event handlers | Not supported | Supported |
| Browser APIs | Not available | Available in browser-safe contexts |
| Database access | Supported through server libraries | Not directly |
| Private environment variables | Accessible on server | Not accessible as private secrets |
| Asynchronous components | Supported | Ordinary Client Components cannot be async components |
| Initial HTML prerendering | Supported | Supported |

A good Next.js application uses both component types according to their responsibilities.

# 🗁 Combining Server and Client Components

You can build a Server Component that renders one or more Client Components.

Example:

```text
app/
└── products/
    ├── page.tsx
    └── components/
        └── favorite-button.tsx
```

**Server Component:**

```tsx
// app/products/page.tsx

import FavoriteButton from "./components/favorite-button";

export default async function ProductsPage() {
  const product = {
    id: 101,
    name: "Mechanical Keyboard",
    price: 120,
  };

  return (
    <main>
      <h1>{product.name}</h1>
      <p>Price: ${product.price}</p>

      <FavoriteButton productId={product.id} />
    </main>
  );
}
```

**Client Component:**

```tsx
// app/products/components/favorite-button.tsx

"use client";

import { useState } from "react";

export default function FavoriteButton({
  productId,
}: {
  productId: number;
}) {
  const [favorite, setFavorite] = useState(false);

  return (
    <button onClick={() => setFavorite(!favorite)}>
      {favorite
        ? "Remove Favorite"
        : `Add Product ${productId} to Favorites`}
    </button>
  );
}
```

The Server Component handles the product information, while the Client Component handles browser interaction.

This is a common and effective composition pattern.

# 🗁 Passing Props from Server Components to Client Components

Server Components can pass data to Client Components through props.

Example:

```tsx
// app/users/page.tsx

import UserProfile from "./components/user-profile";

export default async function UsersPage() {
  const user = {
    id: 1,
    name: "John",
    email: "john@example.com",
  };

  return (
    <main>
      <h1>User Account</h1>

      <UserProfile user={user} />
    </main>
  );
}
```

Client Component:

```tsx
// app/users/components/user-profile.tsx

"use client";

interface User {
  id: number;
  name: string;
  email: string;
}

export default function UserProfile({
  user,
}: {
  user: User;
}) {
  return (
    <section>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </section>
  );
}
```

The object contains serializable data that can be passed across the Server/Client boundary.

Supported values include ordinary serializable data such as strings, numbers, booleans, arrays, and plain objects. React also supports certain additional types, including `Date`, `Map`, `Set`, and promises, under its Server Component serialization rules.

Do not assume that arbitrary class instances, database clients, or functions can be passed as ordinary props.

# 🗁 Server Components and Composition

Composition allows Server Components and Client Components to work together without making the entire application client-side.

Consider:

```text
app/
├── layout.tsx
└── components/
    ├── sidebar.tsx
    └── theme-provider.tsx
```

Server Component:

```tsx
// app/layout.tsx

import ThemeProvider from "./components/theme-provider";
import Sidebar from "./components/sidebar";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <ThemeProvider>
          <Sidebar />
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```

Client Component:

```tsx
// app/components/theme-provider.tsx

"use client";

import {
  createContext,
  useContext,
  useState,
  type ReactNode,
} from "react";

const ThemeContext = createContext("light");

export default function ThemeProvider({
  children,
}: {
  children: ReactNode;
}) {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={theme}>
      <div data-theme={theme}>
        <button
          onClick={() =>
            setTheme((current) =>
              current === "light" ? "dark" : "light"
            )
          }
        >
          Toggle Theme
        </button>

        {children}
      </div>
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  return useContext(ThemeContext);
}
```

The layout remains a Server Component.

The provider is a Client Component, but it can receive Server Component output through its `children` prop.

**Important:** Passing Server Component output as a prop or `children` does not convert the original component into a Client Component. The component that created the server-rendered content remains on the server.

# 🗁 Server Components and React Context

React Context is designed for React component trees that execute with client-side React state.

Server Components cannot consume context created by a Client Component through `useContext()`.

However, a Client Component provider can wrap Server Component output.

Example:

```tsx
// app/layout.tsx

import ThemeProvider from "@/components/theme-provider";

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

The provider manages client-side theme state.

Server Components should retrieve the server-side information they need through props, request APIs, or other server-side mechanisms rather than trying to consume client context.

# 🗁 Server Components and Data Security

Server Components provide a useful security boundary, but they do not automatically make every operation secure.

Consider an application that retrieves user information.

Incorrect approach:

```tsx
// Avoid passing sensitive database records directly.

const user = await db.user.findUnique({
  where: {
    id: userId,
  },
});

return <UserProfile user={user} />;
```

A database record might contain sensitive fields such as password hashes, internal identifiers, or security metadata.

Instead, select only the fields needed by the UI.

```tsx
// app/profile/page.tsx

import { db } from "@/lib/db";
import UserProfile from "./user-profile";

export default async function ProfilePage() {
  const user = await db.user.findUnique({
    where: {
      id: 1,
    },
    select: {
      name: true,
      email: true,
    },
  });

  if (!user) {
    return <p>User not found.</p>;
  }

  return <UserProfile user={user} />;
}
```

Client Component:

```tsx
// app/profile/user-profile.tsx

"use client";

export default function UserProfile({
  user,
}: {
  user: {
    name: string;
    email: string;
  };
}) {
  return (
    <section>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </section>
  );
}
```

Only the required user information crosses the Server/Client boundary.

Always apply authorization before returning protected data.

# 🗁 Server Components and Caching

Server Components can use different data-fetching and caching strategies.

For example:

```tsx
// app/products/page.tsx

export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "force-cache",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const products = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product: {
        id: number;
        name: string;
      }) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </main>
  );
}
```

The `force-cache` option requests reuse of cached fetch data.

For request-time data:

```tsx
const response = await fetch(
  "https://api.example.com/live-products",
  {
    cache: "no-store",
  }
);
```

The `no-store` option avoids using the persistent Next.js Data Cache for that request.

**Important:** Server Components do not automatically imply Static Rendering or Dynamic Rendering. The route's rendering strategy depends on its dependencies, caching behavior, and configuration.

# 🗁 Server Components and Error Handling

Server Components can throw errors during data fetching or rendering.

Next.js provides route-level error boundaries through `error.tsx`.

Example:

```tsx
// app/products/error.tsx

"use client";

export default function ProductsError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <main>
      <h1>Unable to Load Products</h1>

      <p>{error.message}</p>

      <button onClick={() => reset()}>
        Try Again
      </button>
    </main>
  );
}
```

Page:

```tsx
// app/products/page.tsx

export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products",
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const products = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product: {
        id: number;
        name: string;
      }) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </main>
  );
}
```

When the page throws an error, the appropriate error boundary can display a fallback interface.

In production, avoid exposing sensitive internal error details to users.

# 🗁 Server Components and Performance Optimization

Server Components can reduce the amount of JavaScript that must be sent to the browser.

Useful optimization practices include:

* Keep components as Server Components unless client-side behavior is required.
* Move browser interactions into small Client Components.
* Fetch data close to where it is needed.
* Reuse server-side data-fetching functions.
* Choose appropriate caching strategies.
* Avoid passing unnecessary data to Client Components.
* Use `server-only` for sensitive server-side modules.
* Use Suspense for independently loading sections.
* Avoid unnecessarily large client-side dependency graphs.

A smaller client-side module graph can improve loading performance and reduce browser execution work.

# 🗁 Common Mistakes

**Adding `"use client"` unnecessarily**

Do not mark an entire application as client-side simply because one component needs interactivity.

**Using `useState` inside Server Components**

React state hooks belong in Client Components.

**Accessing browser APIs on the server**

APIs such as `window`, `document`, and `localStorage` are not available in the server environment.

**Importing database clients into Client Components**

Database access should remain in server-side modules.

**Passing sensitive data to Client Components**

Only send the information required by the browser.

**Assuming `"use server"` creates Server Components**

`"use server"` is used for Server Functions, not for declaring Server Components.

**Assuming Server Components are always statically rendered**

Server Components can participate in both static and dynamic rendering.

**Trying to consume Client Context in Server Components**

Server Components cannot use client context through `useContext()`.

**Making Client Components asynchronous**

Ordinary Client Components should not be declared as `async` components. Perform server-side asynchronous work in Server Components or use appropriate client-side data-fetching mechanisms.

# 🗁 Practical Exercises

**Exercise: Server-rendered product list**

Create a Server Component that fetches products from an API.

**Exercise: Database integration**

Connect a database and retrieve user records from a Server Component.

**Exercise: Server-only module**

Create a server-only database utility and import it into a Server Component.

**Exercise: Environment variables**

Access a private environment variable through a server-side utility module.

**Exercise: Server and Client composition**

Build a product page with server-rendered information and an interactive favorite button.

**Exercise: Data serialization**

Pass a typed product object from a Server Component to a Client Component.

**Exercise: Context provider**

Create a Client Component theme provider and wrap Server Component content with it.

**Exercise: Data security**

Retrieve a database record while ensuring sensitive fields never reach the browser.

**Exercise: Caching**

Compare `force-cache` and `no-store` data-fetching behavior.

# 🗁 Key Takeaways

* Server Components execute on the server.
* They are the default component type in the Next.js App Router.
* They support asynchronous data fetching and server-side resource access.
* They can query databases through server-side libraries.
* The `server-only` package helps protect server-side modules from client imports.
* Server Components can render Client Components.
* Supported serializable data can be passed from Server Components to Client Components.
* Client Components can receive Server Component output through props such as `children`.
* Server Components cannot consume Client Component context through `useContext()`.
* Server Components can participate in both static and dynamic rendering.
* Keep sensitive data and private credentials on the server.
* Prefer Server Components by default and introduce Client Components only when browser-side functionality is necessary.
