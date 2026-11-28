# Data Fetching in Next.js

Data fetching is the process of retrieving information from external APIs, databases, internal services, or other data sources and making it available to application components.

In the Next.js App Router, data fetching is primarily performed in **Server Components**. This allows applications to retrieve data close to the source, keep sensitive operations on the server, and send only the necessary results to the browser.

# 🗁 Understanding Data Fetching in Next.js

Next.js supports several approaches to retrieving data:

* **Server-side fetching:** Retrieve data inside Server Components.
* **Database queries:** Access databases directly from server-side code.
* **Client-side fetching:** Retrieve data in Client Components when browser interaction or frequent updates are required.
* **Route Handlers:** Expose HTTP endpoints for external clients or browser requests.
* **Third-party data libraries:** Use libraries such as SWR or TanStack Query for client-side server-state management.

The appropriate approach depends on where the data is needed, how frequently it changes, and whether the operation requires browser capabilities.

# 🗁 Server-Side Data Fetching

Server Components are the recommended starting point for data fetching in the App Router.

Because Server Components execute on the server, they can:

* Fetch data without exposing API credentials.
* Access databases and server-side services directly.
* Avoid sending unnecessary data-fetching JavaScript to the browser.
* Retrieve data before rendering the component.
* Keep sensitive business logic outside the client bundle.

Server Components can be asynchronous, allowing them to use `await` directly.

**Example: Fetching data from an API**

```tsx
// app/users/page.tsx

type User = {
  id: number;
  name: string;
  email: string;
};

async function getUsers(): Promise<User[]> {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users",
    {
      cache: "no-store",
    }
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

      <ul>
        {users.map((user) => (
          <li key={user.id}>
            <h2>{user.name}</h2>
            <p>{user.email}</p>
          </li>
        ))}
      </ul>
    </main>
  );
}
```

**Important details:**

* An asynchronous Server Component can use `await` directly.
* `fetch()` retrieves data from the specified endpoint.
* `response.ok` checks whether the HTTP response indicates success.
* `response.json()` parses the response body.
* `cache: "no-store"` requests fresh data instead of using the Next.js Data Cache.

In Next.js 15 and later, `fetch` requests are not cached by default. Configure caching explicitly when your application requires it.

# 🗁 Fetching Data Directly from a Database

When a Next.js application uses a database, Server Components can access it through a database client or ORM.

You generally do not need to create an internal HTTP request to your own Route Handler just to retrieve database records.

Instead, call a server-side service or query function directly.

**Example: Database access with Prisma**

```tsx
// lib/users.ts

import { prisma } from "@/lib/prisma";

export async function getUsers() {
  return prisma.user.findMany({
    select: {
      id: true,
      name: true,
      email: true,
    },
  });
}
```

Use the function in a Server Component:

```tsx
// app/users/page.tsx

import { getUsers } from "@/lib/users";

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

This approach avoids unnecessary HTTP overhead and keeps database credentials on the server.

# 🗁 The Service Layer Pattern

As applications grow, placing database queries directly inside page components can make the code difficult to maintain.

A service layer separates data access and business logic from the presentation layer.

Example project structure:

```text
src/
├── app/
│   └── users/
│       └── page.tsx
├── lib/
│   ├── prisma.ts
│   └── services/
│       └── user.service.ts
└── types/
    └── user.ts
```

**Service function:**

```tsx
// lib/services/user.service.ts

import "server-only";

import { prisma } from "@/lib/prisma";

export async function getUsers() {
  return prisma.user.findMany({
    orderBy: {
      createdAt: "desc",
    },
    select: {
      id: true,
      name: true,
      email: true,
    },
  });
}
```

**Page component:**

```tsx
// app/users/page.tsx

import { getUsers } from "@/lib/services/user.service";

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <main>
      <h1>Users</h1>

      {users.map((user) => (
        <p key={user.id}>{user.name}</p>
      ))}
    </main>
  );
}
```

The `server-only` package helps prevent this module from being imported into a Client Component module graph.

**Benefits of the service layer:**

* Separates business logic from UI components.
* Encourages reusable data-access functions.
* Makes testing easier.
* Centralizes database queries.
* Helps enforce server-side boundaries.
* Improves maintainability as the application grows.

# 🗁 Parallel Data Fetching

When multiple independent data requests are required, execute them in parallel rather than waiting for each request to finish before starting the next.

Sequential execution creates unnecessary delays when requests do not depend on one another.

**Sequential fetching:**

```tsx
export default async function DashboardPage() {
  const users = await getUsers();
  const products = await getProducts();
  const orders = await getOrders();

  return (
    <main>
      <h1>Dashboard</h1>
    </main>
  );
}
```

Each request starts after the previous request completes.

**Parallel fetching with Promise.all:**

```tsx
export default async function DashboardPage() {
  const [users, products, orders] = await Promise.all([
    getUsers(),
    getProducts(),
    getOrders(),
  ]);

  return (
    <main>
      <h1>Dashboard</h1>

      <p>Users: {users.length}</p>
      <p>Products: {products.length}</p>
      <p>Orders: {orders.length}</p>
    </main>
  );
}
```

`Promise.all()` starts all three operations without waiting for one to finish before starting another.

**Advantages:**

* Reduces total waiting time.
* Improves page responsiveness.
* Avoids unnecessary request waterfalls.
* Makes independent data loading more efficient.

**Important:** `Promise.all()` rejects if any of its promises rejects. Use it when all results are required for the operation to succeed.

# 🗁 Sequential Fetching When Dependencies Exist

Not every request can run in parallel.

Sometimes one request requires information returned by another request.

For example:

* Retrieve a user.
* Obtain the user's ID.
* Retrieve orders belonging to that user.

In this situation, sequential fetching is necessary.

```tsx
async function getUserDashboard(username: string) {
  const user = await getUserByUsername(username);

  const orders = await getOrdersByUserId(user.id);

  return {
    user,
    orders,
  };
}
```

The second request cannot start until the first request provides the required user ID.

Use sequential fetching only when a real dependency exists.

# 🗁 Handling Partial Failures with Promise.allSettled

Sometimes a page can still be useful when one of several independent requests fails.

For example, a dashboard might display users and products even if its statistics service is temporarily unavailable.

`Promise.allSettled()` waits for every promise to settle, whether fulfilled or rejected.

```tsx
export default async function DashboardPage() {
  const results = await Promise.allSettled([
    getUsers(),
    getProducts(),
    getStatistics(),
  ]);

  const users =
    results[0].status === "fulfilled"
      ? results[0].value
      : [];

  const products =
    results[1].status === "fulfilled"
      ? results[1].value
      : [];

  const statistics =
    results[2].status === "fulfilled"
      ? results[2].value
      : null;

  return (
    <main>
      <h1>Dashboard</h1>

      <p>Users: {users.length}</p>
      <p>Products: {products.length}</p>

      {statistics ? (
        <p>Total revenue: {statistics.revenue}</p>
      ) : (
        <p>Statistics are temporarily unavailable.</p>
      )}
    </main>
  );
}
```

Use `Promise.allSettled()` when individual failures should not prevent the application from displaying other successfully retrieved data.

For larger applications, consider wrapping this behavior in reusable functions and defining appropriate error-handling policies.

# 🗁 Avoiding Data Fetching Waterfalls

A data-fetching waterfall occurs when independent requests execute sequentially, increasing the total time required to render a page.

Consider this example:

```tsx
export default async function DashboardPage() {
  const users = await getUsers();

  const products = await getProducts();

  const statistics = await getStatistics();

  return (
    <main>
      <h1>Dashboard</h1>
    </main>
  );
}
```

If each request takes approximately 500 milliseconds, the three requests could require approximately 1.5 seconds.

A better approach is to start independent requests together:

```tsx
export default async function DashboardPage() {
  const usersPromise = getUsers();
  const productsPromise = getProducts();
  const statisticsPromise = getStatistics();

  const [users, products, statistics] = await Promise.all([
    usersPromise,
    productsPromise,
    statisticsPromise,
  ]);

  return (
    <main>
      <h1>Dashboard</h1>
    </main>
  );
}
```

The independent operations begin before the component waits for their results.

The actual performance improvement depends on network latency, database performance, and the dependencies between requests.

# 🗁 Data Fetching in Client Components

Although Server Components are the preferred approach for initial data retrieval, some situations require fetching data in the browser.

Client-side fetching is useful when:

* Data depends on browser interactions.
* Users frequently refresh or update information.
* The application needs polling or real-time-like updates.
* Data depends on browser-only APIs.
* The UI requires client-side filtering or searching through remote data.
* A component must fetch additional information after user interaction.

To use React hooks and browser-side data fetching, mark the component with `"use client"`.

**Example: Fetching data with useEffect**

```tsx
// app/components/user-list.tsx

"use client";

import { useEffect, useState } from "react";

type User = {
  id: number;
  name: string;
  email: string;
};

export default function UserList() {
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
          throw new Error("Failed to fetch users");
        }

        const data: User[] = await response.json();

        setUsers(data);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name === "AbortError"
        ) {
          return;
        }

        setError("Unable to load users");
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
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

**Important considerations:**

* `useEffect` runs after the component commits on the client.
* `useState` stores the retrieved data and request status.
* `AbortController` cancels an unfinished request when the component is cleaned up.
* Client-side fetching requires explicit handling for loading, errors, and request cancellation.
* A TypeScript type annotation does not validate the actual response at runtime.

For more complex applications, dedicated data-fetching libraries can reduce the amount of manual state management.

# 🗁 Using SWR and TanStack Query

Two popular libraries for client-side server-state management are:

* **SWR:** A lightweight React data-fetching library with caching, revalidation, and request deduplication.
* **TanStack Query:** A powerful library offering caching, background updates, mutations, pagination, query invalidation, and more.

These libraries are useful when the client needs to manage remote data over time.

**Example using SWR:**

```tsx
"use client";

import useSWR from "swr";

type User = {
  id: number;
  name: string;
};

const fetcher = async (url: string): Promise<User[]> => {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
};

export default function Users() {
  const { data, error, isLoading } = useSWR(
    "/api/users",
    fetcher
  );

  if (isLoading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>Failed to load users.</p>;
  }

  return (
    <ul>
      {data?.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

**Choosing an approach:**

| Requirement | Recommended approach |
| --- | --- |
| Initial page data | Server Components |
| Direct database access | Server-side service layer |
| Browser interaction | Client Components |
| Automatic client revalidation | SWR or TanStack Query |
| Complex client mutations | TanStack Query |
| External HTTP integration | `fetch()` or a suitable HTTP client |

These approaches can coexist in the same application.

# 🗁 Route Handlers and Data Fetching

Route Handlers allow Next.js applications to expose HTTP endpoints using the Web Request and Response APIs.

They are useful when data needs to be accessed through an HTTP interface.

For example:

```tsx
// app/api/users/route.ts

import { NextResponse } from "next/server";
import { getUsers } from "@/lib/services/user.service";

export async function GET() {
  const users = await getUsers();

  return NextResponse.json(users);
}
```

A Client Component can request this endpoint:

```tsx
const response = await fetch("/api/users");

if (!response.ok) {
  throw new Error("Failed to fetch users");
}

const users = await response.json();
```

However, avoid unnecessarily calling your own Route Handler from a Server Component.

**Avoid this pattern:**

```tsx
export default async function UsersPage() {
  const response = await fetch(
    "https://example.com/api/users"
  );

  const users = await response.json();

  return <div>{users.length} users</div>;
}
```

If the page and Route Handler belong to the same application, this introduces an unnecessary HTTP request.

**Prefer direct service access:**

```tsx
import { getUsers } from "@/lib/services/user.service";

export default async function UsersPage() {
  const users = await getUsers();

  return <div>{users.length} users</div>;
}
```

Use Route Handlers when an HTTP boundary is actually required, such as browser requests, third-party integrations, webhooks, or external API consumers.

# 🗁 Fetch Cache Configuration

Next.js extends the standard `fetch()` API with caching and revalidation capabilities.

In Next.js 15 and later, `fetch()` requests are not cached by default. When caching behavior matters, configure it explicitly.

**Cache a request:**

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    cache: "force-cache",
  }
);
```

`cache: "force-cache"` opts into using the Next.js Data Cache for the request.

**Request fresh data:**

```tsx
const response = await fetch(
  "https://api.example.com/orders",
  {
    cache: "no-store",
  }
);
```

`cache: "no-store"` opts out of the Data Cache for that request.

**Use time-based revalidation:**

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    next: {
      revalidate: 3600,
    },
  }
);
```

This configures the cached data to be revalidated after the specified interval, in seconds.

**Use cache tags:**

```tsx
const response = await fetch(
  "https://api.example.com/products",
  {
    next: {
      tags: ["products"],
    },
  }
);
```

Tags allow cached data to be invalidated using Next.js revalidation APIs.

These features are part of the broader caching and revalidation system. They will be explored in detail in the following documents.

# 🗁 Handling Errors During Data Fetching

Data fetching can fail for several reasons:

* The remote server is unavailable.
* The network connection fails.
* The API returns an unsuccessful HTTP status.
* The database connection fails.
* The requested record does not exist.
* The response contains unexpected data.

Handle these situations intentionally instead of assuming every request succeeds.

**Example: Handling API errors**

```tsx
type Product = {
  id: number;
  name: string;
};

async function getProducts(): Promise<Product[]> {
  try {
    const response = await fetch(
      "https://api.example.com/products",
      {
        cache: "no-store",
      }
    );

    if (!response.ok) {
      throw new Error(
        `API request failed: ${response.status}`
      );
    }

    return response.json();
  } catch (error) {
    console.error("Product fetching failed:", error);

    throw new Error("Unable to load products");
  }
}
```

The function logs the underlying error on the server and throws a controlled error for the calling component to handle.

Do not silently convert every failure into an empty array unless an empty result is genuinely an acceptable fallback.

# 🗁 Handling Missing Resources with notFound

When retrieving a specific record, the resource may not exist.

Next.js provides `notFound()` to display the nearest applicable not-found UI.

```tsx
// app/products/[id]/page.tsx

import { notFound } from "next/navigation";
import { getProductById } from "@/lib/services/product.service";

type PageProps = {
  params: Promise<{
    id: string;
  }>;
};

export default async function ProductPage({
  params,
}: PageProps) {
  const { id } = await params;

  const product = await getProductById(id);

  if (!product) {
    notFound();
  }

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </main>
  );
}
```

`notFound()` terminates the current route segment's rendering and displays the appropriate not-found UI.

# 🗁 Loading States and Suspense

Some data requests take longer than others. Users should receive meaningful feedback instead of waiting without any indication that something is happening.

Next.js supports loading interfaces through:

* `loading.tsx` files.
* React Suspense boundaries.
* Component-level loading states.

Example file structure:

```text
app/
└── products/
    ├── loading.tsx
    └── page.tsx
```

**Example loading UI:**

```tsx
// app/products/loading.tsx

export default function Loading() {
  return <p>Loading products...</p>;
}
```

Next.js can use this file to display a loading interface while the route segment's content is loading.

Detailed loading and streaming strategies are covered in the rendering section and subsequent data-fetching documents.

# 🗁 Type Safety and Runtime Validation

TypeScript helps describe the expected structure of API responses.

However, TypeScript types are removed during compilation. They do not verify that external data actually matches the declared type.

Consider this example:

```tsx
type User = {
  id: number;
  name: string;
};

const user: User = await response.json();
```

The annotation does not guarantee that the server returned a valid `User`.

For untrusted external data, use runtime validation with a schema library such as Zod.

**Example using Zod:**

```tsx
import { z } from "zod";

const UserSchema = z.object({
  id: z.number(),
  name: z.string(),
  email: z.string().email(),
});

type User = z.infer<typeof UserSchema>;

async function getUser(): Promise<User> {
  const response = await fetch(
    "https://api.example.com/user"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch user");
  }

  const data: unknown = await response.json();

  return UserSchema.parse(data);
}
```

Runtime validation helps detect malformed or unexpected API responses before the application uses them.

# 🗁 Passing Server-Fetched Data to Client Components

Sometimes data should be retrieved on the server but displayed inside an interactive Client Component.

In this situation, fetch the data in the Server Component and pass the necessary values as props.

**Server Component:**

```tsx
// app/users/page.tsx

import { getUsers } from "@/lib/services/user.service";
import UserList from "./user-list";

export default async function UsersPage() {
  const users = await getUsers();

  return (
    <main>
      <h1>Users</h1>

      <UserList users={users} />
    </main>
  );
}
```

**Client Component:**

```tsx
// app/users/user-list.tsx

"use client";

import { useState } from "react";

type User = {
  id: number;
  name: string;
};

type UserListProps = {
  users: User[];
};

export default function UserList({
  users,
}: UserListProps) {
  const [search, setSearch] = useState("");

  const filteredUsers = users.filter((user) =>
    user.name.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <section>
      <input
        type="search"
        placeholder="Search users..."
        value={search}
        onChange={(event) => setSearch(event.target.value)}
      />

      <ul>
        {filteredUsers.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

The Server Component retrieves the data, while the Client Component handles browser interaction.

**Important considerations:**

* Props passed across the Server-to-Client Component boundary must be serializable by React.
* Avoid passing database clients, functions, or other server-only objects as ordinary props.
* Pass only the fields required by the client.
* Do not expose passwords, private tokens, or sensitive database fields.
* Keep authorization checks on the server.

# 🗁 Security Considerations

Data fetching often involves private information and privileged operations. Security should be part of the data-access design.

**Keep sensitive operations on the server:**

```tsx
import "server-only";

const API_SECRET = process.env.API_SECRET;

export async function getPrivateData() {
  const response = await fetch(
    "https://api.example.com/private",
    {
      headers: {
        Authorization: `Bearer ${API_SECRET}`,
      },
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to retrieve private data");
  }

  return response.json();
}
```

Do not prefix private environment variables with `NEXT_PUBLIC_`, because those variables are intended to be exposed to browser code.

**Check authorization before returning protected data:**

```tsx
import "server-only";

import { auth } from "@/lib/auth";
import { prisma } from "@/lib/prisma";

export async function getCurrentUserOrders() {
  const session = await auth();

  if (!session?.user?.id) {
    throw new Error("Unauthorized");
  }

  return prisma.order.findMany({
    where: {
      userId: session.user.id,
    },
    select: {
      id: true,
      total: true,
      status: true,
    },
  });
}
```

Important security practices:

* Authenticate users before accessing protected resources.
* Authorize every sensitive operation.
* Restrict database queries to records the current user can access.
* Never expose private environment variables.
* Avoid returning unnecessary database fields.
* Validate untrusted input and external API responses.
* Keep database clients and privileged service modules server-only.

Authentication and authorization will be covered in greater detail in the dedicated security and authentication sections.

# 🗁 Best Practices

* Prefer Server Components for initial data fetching.
* Access databases through server-side service functions.
* Use direct service calls instead of unnecessary internal HTTP requests.
* Fetch independent resources in parallel.
* Use sequential fetching only when requests depend on previous results.
* Use `Promise.allSettled()` when partial results are acceptable.
* Configure caching explicitly when the application's requirements demand it.
* Handle unsuccessful HTTP responses with `response.ok`.
* Validate untrusted API responses at runtime.
* Pass only the data required by Client Components.
* Use client-side fetching for interactive or frequently updated data.
* Keep secrets and privileged operations on the server.
* Apply authentication and authorization before returning protected information.
* Provide appropriate loading, empty, and error states.
* Avoid unnecessary requests and over-fetching.

# 🗁 Practical Exercises

**Exercise: Basic API Fetching**

* Create a `/users` route.
* Retrieve users from a public API using `fetch()`.
* Render their names and email addresses.
* Handle unsuccessful HTTP responses.

**Exercise: Parallel Data Fetching**

* Create a dashboard page.
* Retrieve users, products, and posts independently.
* Use `Promise.all()` to fetch them in parallel.
* Display the total number of records from each resource.

**Exercise: Database Service Layer**

* Connect a database using Prisma.
* Create a reusable `getUsers()` service function.
* Retrieve users directly from a Server Component.
* Keep database access outside the presentation component.

**Exercise: Client-Side Fetching**

* Create a Client Component.
* Fetch users using `useEffect`.
* Implement loading, error, and success states.
* Add an input field to filter the retrieved users.

**Exercise: Runtime Validation**

* Install Zod.
* Define a schema for an API response.
* Validate the response before using it.
* Handle invalid response data appropriately.

**Exercise: Server-to-Client Data Flow**

* Fetch products inside a Server Component.
* Pass the products to a Client Component.
* Implement client-side search and filtering.
* Ensure that only necessary product fields are exposed.

# 🗁 Key Takeaways

* Server Components are the default choice for initial data fetching in the App Router.
* Server-side code can access databases and private services directly.
* A service layer improves separation of concerns and maintainability.
* `Promise.all()` improves performance for independent requests.
* Sequential fetching is appropriate when dependencies exist.
* `Promise.allSettled()` supports partial-result workflows.
* Client Components are useful for interactive and frequently updated data.
* SWR and TanStack Query simplify client-side server-state management.
* Route Handlers provide HTTP interfaces but are not necessary for every internal data operation.
* Modern Next.js versions require deliberate cache configuration when caching is desired.
* Runtime validation, authorization, and careful data exposure are essential for secure applications.
