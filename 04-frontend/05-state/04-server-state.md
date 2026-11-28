# Server State

Server state is application data that is owned, stored, and managed by a remote server or backend system.

Frontend applications retrieve server state through network requests and use it to display information, perform operations, and synchronize user interactions with backend services.

Examples include:

* User profiles.
* Product catalogs.
* Shopping cart data stored on a backend.
* Orders and transactions.
* Comments and reviews.
* Notifications.
* Dashboard analytics.
* Inventory information.
* Account settings.

Server state is different from ordinary local or global client state because the frontend does not have complete ownership of the underlying data.

The backend remains the authoritative source of truth.

# 🗁 What Is Server State?

Consider an e-commerce application.

The backend stores product information:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85,
  "stock": 24
}
```

The frontend requests this information through an API.

```text
        React Application
               |
               | HTTP Request
               v
          Backend API
               |
               v
           Database
               |
               v
          Backend API
               |
               | HTTP Response
               v
        React Application
               |
               v
           Render UI
```

The frontend receives a representation of the server data and displays it.

The frontend may cache this information, but the backend remains responsible for its authoritative state.

# 🗁 Characteristics of Server State

Server state has several important characteristics.

**Remote ownership**

The backend controls the original data.

**Asynchronous access**

The frontend retrieves information through network operations that may take time.

**Potentially stale data**

The server data can change independently of the current frontend application.

**Shared access**

Multiple users or application instances may access and modify the same records.

**Caching requirements**

Repeated requests can be expensive, so applications often cache responses.

**Synchronization requirements**

The frontend may need to refresh its cached data after mutations or external changes.

**Failure possibilities**

Requests can fail because of network problems, authorization errors, server errors, or invalid responses.

These characteristics make server state more complicated than ordinary component state.

# 🗁 Server State vs Client State

| Server state | Client state |
| --- | --- |
| Owned by the backend | Owned by the frontend |
| Retrieved through network requests | Managed within the browser application |
| May become stale independently | Changes through client-side application logic |
| Requires synchronization | Usually does not require server synchronization |
| Often cached | Usually held directly in memory or browser storage |
| Can be shared across users | Usually belongs to a particular application instance |
| Examples: products and orders | Examples: modal visibility and theme |

A shopping cart can involve both categories.

For example:

* A temporary cart interface may be client state.
* A persisted cart associated with an authenticated account is server state.
* The currently expanded cart panel is local UI state.

The same feature can involve multiple state categories.

# 🗁 The Server State Lifecycle

A typical server-state lifecycle looks like this:

```text
       Component Requests Data
                 |
                 v
          Check Query Cache
                 |
          +------+------+
          |             |
        Cached        Missing
          |             |
          v             v
      Use Cache      Send Request
          |             |
          |             v
          |        Backend API
          |             |
          |             v
          |        Receive Response
          |             |
          |             v
          |        Update Cache
          |             |
          +------+------+
                 |
                 v
             Render UI
                 |
                 v
           Data Becomes Stale
                 |
                 v
          Refetch When Needed
```

A server-state solution manages many of these operations.

# 🗁 Fetching Server Data with fetch

The browser provides the `fetch()` API for making HTTP requests.

Example:

```tsx
type User = {
  id: number;
  name: string;
  email: string;
};

async function getUsers(): Promise<User[]> {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}
```

The function:

* Sends a request to the API.
* Checks the HTTP response status.
* Throws an error when the response is unsuccessful.
* Converts the response body into JavaScript data.

`fetch()` does not automatically reject its promise for HTTP error statuses such as `404` or `500`.

Checking `response.ok` is therefore important.

# 🗁 Managing Server State with useEffect

You can fetch server data inside a component using `useEffect` and local state.

Example:

```tsx
import { useEffect, useState } from "react";

type User = {
  id: number;
  name: string;
  email: string;
};

function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        setLoading(true);
        setError(null);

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
          error.name !== "AbortError"
        ) {
          setError(error.message);
        }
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
          {user.name}
        </li>
      ))}
    </ul>
  );
}
```

This approach is useful for understanding the basic server-state lifecycle.

However, managing server data manually becomes difficult when an application requires:

* Caching.
* Request deduplication.
* Background refetching.
* Pagination.
* Mutations.
* Cache invalidation.
* Retry policies.
* Synchronization across components.

Dedicated server-state libraries solve many of these problems.

# 🗁 Server State Libraries

Popular tools include:

| Library | Main purpose |
| --- | --- |
| TanStack Query | Server-state fetching, caching, and synchronization |
| SWR | Data fetching with caching and revalidation |
| RTK Query | API fetching and caching within Redux Toolkit |
| Apollo Client | GraphQL data fetching and caching |
| urql | GraphQL client and data management |

Choose a tool according to the application's API architecture and requirements.

# 🗁 TanStack Query

TanStack Query is a server-state management library for fetching, caching, synchronizing, and updating asynchronous data.

It provides:

* Query management.
* Automatic caching.
* Request deduplication.
* Background refetching.
* Loading and error states.
* Mutation management.
* Cache invalidation.
* Pagination.
* Infinite queries.
* Optimistic updates.

Install:

```bash
npm install @tanstack/react-query
```

# 🗁 Configuring QueryClient

TanStack Query requires a `QueryClient` instance.

Create a reusable client:

```tsx
// queryClient.ts

import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,
      retry: 1,
    },
  },
});
```

Wrap the application:

```tsx
// App.tsx

import {
  QueryClientProvider,
} from "@tanstack/react-query";

import { queryClient } from "./queryClient";

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Dashboard />
    </QueryClientProvider>
  );
}
```

The `QueryClientProvider` makes the query client available to descendant components.

# 🗁 Understanding Query Keys

A query key uniquely identifies a query in the cache.

Example:

```tsx
["users"]
```

Another query:

```tsx
["users", 10]
```

A filtered query:

```tsx
["users", { role: "admin" }]
```

Query keys are used for:

* Identifying cached data.
* Distinguishing different queries.
* Triggering refetches when query inputs change.
* Invalidating related cached information.

Query keys should be serializable and stable in meaning.

Example:

```tsx
const { data } = useQuery({
  queryKey: ["users", userId],
  queryFn: () => fetchUser(userId),
});
```

When `userId` changes, TanStack Query treats it as a different query.

# 🗁 Fetching Data with useQuery

`useQuery` manages a server-data query.

Example:

```tsx
import { useQuery } from "@tanstack/react-query";

type Product = {
  id: number;
  name: string;
  price: number;
};

async function fetchProducts(): Promise<Product[]> {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}

function Products() {
  const {
    data,
    isPending,
    isError,
    error,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <ul>
      {data.map((product) => (
        <li key={product.id}>
          {product.name} - ${product.price}
        </li>
      ))}
    </ul>
  );
}
```

The query manages the request lifecycle and caches successful results.

# 🗁 Query Status and Fetching Status

TanStack Query exposes different status properties.

Important query properties include:

| Property | Meaning |
| --- | --- |
| `isPending` | No successful data is currently available |
| `isSuccess` | The query has successfully obtained data |
| `isError` | The query is in an error state |
| `isLoading` | The query is pending and fetching for the first time |
| `isFetching` | A fetch operation is currently running |
| `isRefetching` | A background refetch is running |
| `data` | The available query data |
| `error` | The query error, when present |

A query can have existing data while a background refetch is running.

For example:

```tsx
function Products() {
  const {
    data,
    isPending,
    isFetching,
    isError,
    error,
  } = useQuery({
    queryKey: ["products"],
    queryFn: fetchProducts,
  });

  if (isPending) {
    return <p>Loading products...</p>;
  }

  if (isError) {
    return <p>{error.message}</p>;
  }

  return (
    <div>
      {isFetching && <p>Refreshing products...</p>}

      {data.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </div>
  );
}
```

This provides a better experience than replacing the entire interface whenever cached data is refreshed.

# 🗁 Understanding Query Caching

Caching stores previously retrieved server data so it can be reused.

Without caching:

```text
Component A → API Request
Component B → API Request
Component C → API Request
```

With a shared query cache:

```text
Component A ─┐
Component B ─┼── Query Cache ── API Request
Component C ─┘
```

Components using the same query key can share the cached result.

Caching can reduce:

* Repeated network requests.
* Backend workload.
* Loading delays.
* Unnecessary data transfers.

However, cached information may become outdated.

That is why caching must be combined with a freshness and synchronization strategy.

# 🗁 staleTime

`staleTime` determines how long query data is considered fresh.

Example:

```tsx
useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,
  staleTime: 60 * 1000,
});
```

The data is considered fresh for 60 seconds after it is updated successfully.

During this period, the query does not need to refetch merely because a component mounts or the window regains focus under the normal stale-query refetch behavior.

After the freshness period expires, the data becomes stale.

Stale data can still be displayed while a background refetch occurs.

# 🗁 gcTime

`gcTime` determines how long inactive query data remains in the cache before garbage collection.

Example:

```tsx
useQuery({
  queryKey: ["products"],
  queryFn: fetchProducts,
  gcTime: 5 * 60 * 1000,
});
```

This keeps inactive query data in memory for five minutes before it becomes eligible for removal.

Important distinction:

| Option | Responsibility |
| --- | --- |
| `staleTime` | Determines data freshness |
| `gcTime` | Determines inactive cache retention |

Freshness and cache retention are separate concerns.

# 🗁 Query Refetching

TanStack Query can refetch stale queries under several conditions.

Common triggers include:

* A component mounts.
* The browser window regains focus.
* The network reconnects.
* A configured polling interval is reached.
* A query is manually refetched.
* Related data is invalidated.

Example:

```tsx
useQuery({
  queryKey: ["notifications"],
  queryFn: fetchNotifications,
  refetchInterval: 30 * 1000,
});
```

This checks for updated notifications every 30 seconds while the query is active.

Refetch behavior can be configured based on application requirements.

# 🗁 Query Invalidation

Query invalidation marks matching cached queries as stale.

It is commonly used after modifying server data.

Example:

```tsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

function AddProduct() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (product: {
      name: string;
      price: number;
    }) => {
      const response = await fetch("/api/products", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify(product),
      });

      if (!response.ok) {
        throw new Error("Failed to create product");
      }

      return response.json();
    },

    onSuccess: async () => {
      await queryClient.invalidateQueries({
        queryKey: ["products"],
      });
    },
  });

  return (
    <button
      type="button"
      onClick={() =>
        mutation.mutate({
          name: "Mouse",
          price: 25,
        })
      }
      disabled={mutation.isPending}
    >
      Add Product
    </button>
  );
}
```

Invalidating the product query tells TanStack Query that the cached product list may no longer represent the current server state.

Active matching queries are normally refetched in the background.

# 🗁 Mutations

A mutation represents an operation that changes server data.

Common mutation operations include:

* Creating records.
* Updating records.
* Deleting records.
* Submitting forms.
* Changing user preferences.
* Adding items to a shopping cart.

TanStack Query provides `useMutation` for these operations.

Example:

```tsx
import { useMutation } from "@tanstack/react-query";

type UserInput = {
  name: string;
  email: string;
};

async function createUser(
  user: UserInput
) {
  const response = await fetch("/api/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(user),
  });

  if (!response.ok) {
    throw new Error("Failed to create user");
  }

  return response.json();
}

function CreateUser() {
  const mutation = useMutation({
    mutationFn: createUser,
  });

  function handleSubmit() {
    mutation.mutate({
      name: "Alex",
      email: "alex@example.com",
    });
  }

  return (
    <div>
      <button
        type="button"
        onClick={handleSubmit}
        disabled={mutation.isPending}
      >
        Create User
      </button>

      {mutation.isPending && <p>Creating...</p>}

      {mutation.isSuccess && <p>User created.</p>}

      {mutation.isError && (
        <p>{mutation.error.message}</p>
      )}
    </div>
  );
}
```

Unlike queries, mutations are not automatically executed simply because a component mounts.

They are usually triggered through explicit actions.

# 🗁 Mutation Status

Important mutation properties include:

| Property | Meaning |
| --- | --- |
| `isIdle` | Mutation has not started |
| `isPending` | Mutation is running |
| `isSuccess` | Mutation completed successfully |
| `isError` | Mutation failed |
| `data` | Successful mutation result |
| `error` | Mutation error |

These properties help components display appropriate feedback.

# 🗁 Optimistic Updates

An optimistic update changes the displayed UI before the server confirms the operation.

This creates a more responsive user experience.

Example scenario:

A user marks a notification as read.

Instead of waiting for the server response, the interface immediately displays the notification as read.

If the request fails, the application can restore the previous cached data.

A simplified TanStack Query example:

```tsx
const queryClient = useQueryClient();

const mutation = useMutation({
  mutationFn: updateNotification,

  onMutate: async (updatedNotification) => {
    await queryClient.cancelQueries({
      queryKey: ["notifications"],
    });

    const previousNotifications =
      queryClient.getQueryData<Notification[]>([
        "notifications",
      ]);

    queryClient.setQueryData<Notification[]>(
      ["notifications"],
      (current = []) =>
        current.map((notification) =>
          notification.id === updatedNotification.id
            ? { ...notification, read: true }
            : notification
        )
    );

    return { previousNotifications };
  },

  onError: (_error, _variables, context) => {
    queryClient.setQueryData(
      ["notifications"],
      context?.previousNotifications
    );
  },

  onSettled: async () => {
    await queryClient.invalidateQueries({
      queryKey: ["notifications"],
    });
  },
});
```

The process is:

```text
       User Action
           |
           v
    Save Previous Cache
           |
           v
    Update UI Immediately
           |
           v
      Send API Request
           |
      +----+----+
      |         |
    Success    Failure
      |         |
      v         v
    Keep UI   Restore Cache
      |         |
      +----+----+
           |
           v
       Refetch Data
```

Optimistic updates are useful for operations that are likely to succeed and can be safely rolled back.

# 🗁 Handling Network Errors

Server requests can fail for many reasons.

Examples include:

* Network disconnection.
* Request timeout.
* Unauthorized access.
* Forbidden operations.
* Missing resources.
* Validation errors.
* Internal server errors.

Handle errors explicitly.

```tsx
async function fetchProfile() {
  const response = await fetch("/api/profile");

  if (response.status === 401) {
    throw new Error("Authentication required");
  }

  if (response.status === 403) {
    throw new Error("Access denied");
  }

  if (!response.ok) {
    throw new Error("Unable to load profile");
  }

  return response.json();
}
```

Avoid displaying raw internal server errors directly to users.

Provide useful messages while preserving technical error details for debugging and logging.

# 🗁 Request Cancellation

Some requests should be canceled when they are no longer needed.

For example, a search field may trigger requests as the user types.

```text
User types "R"
     |
     v
Request A
     |
User types "Re"
     |
     v
Request B
     |
User types "React"
     |
     v
Request C
```

Older requests may finish after newer ones.

This can result in outdated search results replacing the latest results.

Use `AbortController` with native `fetch()`:

```tsx
useEffect(() => {
  const controller = new AbortController();

  async function search() {
    try {
      const response = await fetch(
        `/api/search?q=${encodeURIComponent(query)}`,
        {
          signal: controller.signal,
        }
      );

      if (!response.ok) {
        throw new Error("Search failed");
      }

      const data = await response.json();

      setResults(data);
    } catch (error) {
      if (
        error instanceof Error &&
        error.name !== "AbortError"
      ) {
        setError(error.message);
      }
    }
  }

  if (query.trim()) {
    search();
  }

  return () => {
    controller.abort();
  };
}, [query]);
```

When using TanStack Query, its query function receives an `AbortSignal` that can be passed to `fetch()`:

```tsx
useQuery({
  queryKey: ["users", search],
  queryFn: async ({ signal }) => {
    const response = await fetch(
      `/api/users?q=${encodeURIComponent(search)}`,
      { signal }
    );

    if (!response.ok) {
      throw new Error("Failed to search users");
    }

    return response.json();
  },
});
```

# 🗁 Pagination

Pagination divides a large dataset into smaller pages.

For example:

```text
/api/products?page=1&limit=10
/api/products?page=2&limit=10
/api/products?page=3&limit=10
```

With TanStack Query:

```tsx
function Products() {
  const [page, setPage] = useState(1);

  const query = useQuery({
    queryKey: ["products", page],

    queryFn: () =>
      fetchProducts(page),

    placeholderData: (previousData) => previousData,
  });

  return (
    <div>
      {query.isPending ? (
        <p>Loading...</p>
      ) : (
        query.data.items.map((product) => (
          <p key={product.id}>{product.name}</p>
        ))
      )}

      <button
        type="button"
        disabled={page === 1}
        onClick={() => setPage((current) => current - 1)}
      >
        Previous
      </button>

      <button
        type="button"
        disabled={!query.data?.hasNextPage}
        onClick={() => setPage((current) => current + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

Here, `placeholderData` keeps previous results available while the next page loads.

The query key includes the page number so each page has its own cache entry.

# 🗁 Infinite Queries

Infinite queries are useful when data loads progressively as the user scrolls.

Examples include:

* Social media feeds.
* Product catalogs.
* Activity timelines.
* Comment sections.

TanStack Query provides `useInfiniteQuery` for this behavior.

```tsx
import { useInfiniteQuery } from "@tanstack/react-query";

function Posts() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    status,
  } = useInfiniteQuery({
    queryKey: ["posts"],

    queryFn: async ({ pageParam, signal }) => {
      const response = await fetch(
        `/api/posts?cursor=${pageParam}`,
        { signal }
      );

      if (!response.ok) {
        throw new Error("Failed to fetch posts");
      }

      return response.json();
    },

    initialPageParam: null as string | null,

    getNextPageParam: (lastPage) =>
      lastPage.nextCursor ?? undefined,
  });

  if (status === "pending") {
    return <p>Loading posts...</p>;
  }

  if (status === "error") {
    return <p>Unable to load posts.</p>;
  }

  return (
    <div>
      {data.pages.flatMap((page) =>
        page.items.map((post: { id: number; title: string }) => (
          <p key={post.id}>{post.title}</p>
        ))
      )}

      <button
        type="button"
        disabled={!hasNextPage || isFetchingNextPage}
        onClick={() => fetchNextPage()}
      >
        {isFetchingNextPage ? "Loading..." : "Load More"}
      </button>
    </div>
  );
}
```

Infinite queries maintain multiple pages under a single query.

# 🗁 Data Normalization

Data normalization organizes related records so they can be accessed and updated efficiently.

Consider an API response containing repeated user information:

```json
[
  {
    "id": 1,
    "title": "First Post",
    "user": {
      "id": 10,
      "name": "Alex"
    }
  },
  {
    "id": 2,
    "title": "Second Post",
    "user": {
      "id": 10,
      "name": "Alex"
    }
  }
]
```

The same user appears in multiple records.

A normalized structure could look like:

```json
{
  "users": {
    "10": {
      "id": 10,
      "name": "Alex"
    }
  },
  "posts": {
    "1": {
      "id": 1,
      "title": "First Post",
      "userId": 10
    },
    "2": {
      "id": 2,
      "title": "Second Post",
      "userId": 10
    }
  }
}
```

Benefits include:

* Reduced duplication.
* Easier updates.
* Consistent references.
* Efficient record lookup.

Normalization is particularly useful for complex relational client-side data structures.

Do not assume every API response needs manual normalization. Query caches can also store data in the shape returned by the backend.

# 🗁 SWR

SWR is a React data-fetching library developed by Vercel.

Its name refers to stale-while-revalidate.

The basic idea is:

* Return cached data immediately when available.
* Fetch updated data in the background.
* Update the UI when fresh data arrives.

Install:

```bash
npm install swr
```

Example:

```tsx
import useSWR from "swr";

const fetcher = async (url: string) => {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error("Failed to fetch data");
  }

  return response.json();
};

function Users() {
  const {
    data,
    error,
    isLoading,
  } = useSWR("/api/users", fetcher);

  if (isLoading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>Unable to load users.</p>;
  }

  return (
    <ul>
      {data.map((user: { id: number; name: string }) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

SWR is a useful alternative for applications that need straightforward remote data fetching and revalidation.

# 🗁 RTK Query

RTK Query is the data-fetching and caching solution included in Redux Toolkit.

It provides:

* API endpoint definitions.
* Request lifecycle management.
* Automatic caching.
* Cache invalidation.
* Generated React hooks.
* Mutation handling.

Example API definition:

```tsx
import {
  createApi,
  fetchBaseQuery,
} from "@reduxjs/toolkit/query/react";

type Product = {
  id: number;
  name: string;
};

export const productsApi = createApi({
  reducerPath: "productsApi",

  baseQuery: fetchBaseQuery({
    baseUrl: "/api",
  }),

  tagTypes: ["Products"],

  endpoints: (builder) => ({
    getProducts: builder.query<Product[], void>({
      query: () => "/products",
      providesTags: ["Products"],
    }),

    addProduct: builder.mutation<
      Product,
      { name: string }
    >({
      query: (body) => ({
        url: "/products",
        method: "POST",
        body,
      }),

      invalidatesTags: ["Products"],
    }),
  }),
});

export const {
  useGetProductsQuery,
  useAddProductMutation,
} = productsApi;
```

Consume the generated query hook:

```tsx
function Products() {
  const {
    data = [],
    isLoading,
    error,
  } = useGetProductsQuery();

  if (isLoading) {
    return <p>Loading products...</p>;
  }

  if (error) {
    return <p>Unable to load products.</p>;
  }

  return (
    <ul>
      {data.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

RTK Query is particularly useful when an application already uses Redux Toolkit and wants API state integrated into the Redux architecture.

# 🗁 Server State in Next.js

Next.js provides server-side data-fetching capabilities through Server Components, route handlers, and other server-side mechanisms.

In the App Router, a Server Component can fetch data directly.

Example:

```tsx
type Product = {
  id: number;
  name: string;
};

export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  const products: Product[] = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </main>
  );
}
```

This allows the server to retrieve data before producing the rendered page.

Client-side libraries such as TanStack Query can still be useful when the interface requires:

* Interactive refetching.
* Client-side mutations.
* Optimistic updates.
* Background synchronization.
* Client-managed query caching.

Choose server-side or client-side data fetching according to the data's lifecycle and interaction requirements.

# 🗁 Server State and Security

Server state often contains information that must be protected.

Examples include:

* Personal information.
* Account details.
* Financial records.
* Orders.
* Private documents.

Important principles:

* Validate data on the server.
* Authenticate protected requests.
* Authorize every protected operation.
* Avoid trusting client-submitted identifiers or permissions.
* Do not expose secrets in frontend code.
* Use HTTPS for network communication.
* Return only the data the client needs.
* Apply appropriate access controls to cached and persisted information.

Frontend state management is not a replacement for backend security.

# 🗁 Common Server State Mistakes

| Mistake | Problem | Better approach |
| --- | --- | --- |
| Fetching everything in `useEffect` | Repeated manual lifecycle logic | Use a suitable data-fetching solution |
| Ignoring HTTP error statuses | Failed responses may be treated as successful data | Check `response.ok` |
| No caching strategy | Excessive network requests | Configure caching and freshness |
| Never invalidating stale data | UI may display outdated information | Invalidate or update affected queries |
| Mixing API data with unrelated UI state | Difficult state ownership | Separate server and client state |
| Ignoring request cancellation | Outdated requests may update the UI | Use cancellation signals |
| Refetching too frequently | Unnecessary backend load | Configure appropriate refetch behavior |
| Storing duplicate server data | Synchronization problems | Maintain a clear source of truth |
| No loading or error UI | Poor user experience | Handle the request lifecycle |
| Assuming optimistic updates always succeed | UI can become inconsistent | Implement rollback behavior |

# 🗁 Server State Best Practices

* Treat the backend as the authoritative source of server data.
* Separate server state from local and global client state.
* Use stable query keys.
* Configure `staleTime` and `gcTime` intentionally.
* Handle loading, success, and error states.
* Use query invalidation after relevant mutations.
* Cancel obsolete requests where appropriate.
* Implement optimistic updates only when rollback is manageable.
* Avoid unnecessary network requests.
* Use pagination for large datasets.
* Keep API request logic reusable.
* Validate and authorize operations on the backend.
* Choose a server-state library based on application requirements.

# 🗁 Practical Exercise: Build a Product Explorer

Create a React product explorer using TanStack Query.

Requirements:

* Fetch products from an API.
* Display loading and error states.
* Cache product data.
* Add a product search feature.
* Implement pagination.
* Refresh data when appropriate.
* Display a background fetching indicator.

# 🗁 Practical Exercise: Build a Product Management Interface

Create a product management interface using TanStack Query.

Requirements:

* Fetch all products.
* Create a new product.
* Update an existing product.
* Delete a product.
* Display mutation loading states.
* Display success and error feedback.
* Invalidate the product query after mutations.
* Implement an optimistic update for one suitable operation.

# 🗁 Practical Exercise: Compare Server State Libraries

Implement a basic user list using:

* TanStack Query.
* SWR.
* RTK Query.

Compare:

* Setup complexity.
* Caching behavior.
* Request lifecycle management.
* Mutation handling.
* Cache invalidation.
* Integration with React architecture.

# 🗁 Key Takeaways

* Server state is data owned and managed by a backend system.
* The frontend retrieves server data through asynchronous network requests.
* Server state can become stale because the backend may change independently.
* Caching improves performance but requires a freshness strategy.
* TanStack Query provides caching, refetching, mutations, and synchronization.
* `useQuery` manages data retrieval.
* `useMutation` manages server-changing operations.
* Query keys identify cached queries.
* `staleTime` controls data freshness.
* `gcTime` controls inactive cache retention.
* Query invalidation helps synchronize cached data after mutations.
* Optimistic updates improve responsiveness but require rollback handling.
* SWR and RTK Query are useful alternatives for server-state management.
* Next.js Server Components can retrieve data directly on the server.
* Backend validation, authentication, and authorization remain essential.
