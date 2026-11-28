# Fetching Data in React

Data fetching is the process of retrieving information from external sources such as REST APIs, GraphQL APIs, databases exposed through backend services, and third-party platforms.

Most modern React applications depend on external data to display information such as:

* User profiles.
* Product catalogs.
* Orders and transactions.
* Dashboard statistics.
* Notifications.
* Search results.
* Application settings.

React provides the tools to build user interfaces, but it does not prescribe one universal data-fetching solution.

Developers commonly use the browser's `fetch()` API, React Hooks, and dedicated data-fetching libraries such as TanStack Query, SWR, and Apollo Client.

Understanding native data fetching is an important foundation for choosing and implementing more advanced solutions.

# 🗁 Understanding Data Fetching

Consider an application that displays a list of products.

The frontend needs to:

* Send a request to a backend API.
* Receive the response.
* Convert the response into usable JavaScript data.
* Store the data in component state.
* Render the products.

A typical data-fetching flow looks like this:

```text
React Component
      |
      v
Fetch API Request
      |
      v
Backend Server
      |
      v
Database
      |
      v
API Response
      |
      v
React State
      |
      v
UI Rendering
```

The browser communicates with the backend through HTTP requests. React manages the resulting interface updates.

# 🗁 The Fetch API

The Fetch API is a built-in browser API for making HTTP requests.

Basic syntax:

```javascript
fetch(url);
```

It returns a Promise that resolves to a `Response` object.

Example:

```javascript
fetch("https://api.example.com/users")
  .then((response) => response.json())
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.error("Request failed:", error);
  });
```

The first Promise resolves when the response becomes available. Calling `response.json()` reads and parses the response body asynchronously.

An important detail: `fetch()` does not automatically reject its Promise for HTTP error statuses such as `404` or `500`.

You must check `response.ok` or the response status yourself.

# 🗁 Using Async and Await

Modern JavaScript commonly uses `async` and `await` to make asynchronous code easier to read.

Example:

```javascript
async function getUsers() {
  try {
    const response = await fetch(
      "https://api.example.com/users"
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.error("Unable to fetch users:", error);
  }
}

getUsers();
```

Explanation:

* `async` declares an asynchronous function.
* `await` pauses execution of that function until a Promise settles.
* `fetch()` sends the HTTP request.
* `response.ok` checks whether the HTTP status is in the successful range.
* `response.json()` parses the response body.
* `try...catch` handles request and parsing failures.

# 🗁 Fetching Data with useEffect

React components can use `useEffect` to synchronize with external systems, including network requests.

Example:

```jsx
import { useEffect, useState } from "react";

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function fetchUsers() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();

        setUsers(data);
      } catch (error) {
        console.error(error);
      }
    }

    fetchUsers();
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export default UserList;
```

Here:

* `useState` stores the retrieved users.
* `useEffect` starts the request after the component commits.
* The empty dependency array means the Effect does not re-run because of ordinary component re-renders.
* `setUsers()` updates state when the response arrives.
* React renders the updated user list.

An asynchronous function should not be passed directly as the Effect callback because an Effect callback may return only a cleanup function or nothing, not a Promise.

Define the asynchronous function inside the Effect or call an asynchronous helper from it.

# 🗁 A Reusable Data-Fetching Function

When multiple components need similar API operations, separate request logic from component presentation.

Example:

```javascript
// services/userService.js

const API_URL = "https://jsonplaceholder.typicode.com";

export async function getUsers() {
  const response = await fetch(`${API_URL}/users`);

  if (!response.ok) {
    throw new Error(`Failed to fetch users: ${response.status}`);
  }

  return response.json();
}

export async function getUserById(id) {
  const response = await fetch(`${API_URL}/users/${id}`);

  if (!response.ok) {
    throw new Error(`Failed to fetch user: ${response.status}`);
  }

  return response.json();
}
```

Now a component can import the required function:

```jsx
import { useEffect, useState } from "react";
import { getUsers } from "../services/userService";

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    async function loadUsers() {
      try {
        const data = await getUsers();
        setUsers(data);
      } catch (error) {
        console.error(error);
      }
    }

    loadUsers();
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

This separation provides several benefits:

* Components focus on presentation and interaction.
* API request logic can be reused.
* Endpoint changes are easier to manage.
* Testing becomes easier.
* The application has a clearer architecture.

# 🗁 Handling Request Parameters

APIs frequently accept query parameters to filter, sort, paginate, or search records.

Example URL:

```text
https://api.example.com/products?category=electronics&limit=10
```

You can construct query parameters using `URLSearchParams`.

```javascript
async function getProducts(category, limit) {
  const params = new URLSearchParams({
    category,
    limit: String(limit),
  });

  const response = await fetch(
    `https://api.example.com/products?${params}`
  );

  if (!response.ok) {
    throw new Error("Unable to retrieve products");
  }

  return response.json();
}
```

Using `URLSearchParams` avoids manually encoding individual query parameter values.

# 🗁 Fetching Data Based on User Interaction

Not every request should happen automatically when a component mounts.

Some requests should occur after a user performs an action, such as clicking a button.

Example:

```jsx
import { useState } from "react";

function UserDetails() {
  const [user, setUser] = useState(null);

  async function handleFetchUser() {
    try {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users/1"
      );

      if (!response.ok) {
        throw new Error("Unable to fetch user");
      }

      const data = await response.json();

      setUser(data);
    } catch (error) {
      console.error(error);
    }
  }

  return (
    <section>
      <button onClick={handleFetchUser}>
        Load User
      </button>

      {user && <h2>{user.name}</h2>}
    </section>
  );
}
```

This approach is useful for:

* Search buttons.
* Load-more actions.
* Manual refresh.
* User-triggered reports.
* Fetching additional details.

The request is initiated by the event handler rather than an Effect because it is caused by a specific user interaction.

# 🗁 Fetching Data When Dependencies Change

Sometimes the requested data depends on a component prop or state value.

For example, an application may display a user profile based on a selected user ID.

```jsx
import { useEffect, useState } from "react";

function UserDetails({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    async function fetchUser() {
      try {
        const response = await fetch(
          `https://jsonplaceholder.typicode.com/users/${userId}`
        );

        if (!response.ok) {
          throw new Error("Unable to fetch user");
        }

        const data = await response.json();

        setUser(data);
      } catch (error) {
        console.error(error);
      }
    }

    fetchUser();
  }, [userId]);

  if (!user) {
    return <p>Loading user...</p>;
  }

  return <h2>{user.name}</h2>;
}
```

The Effect runs when `userId` changes.

This keeps the displayed user synchronized with the selected ID, but the example still needs stronger handling for loading, errors, and overlapping requests.

Those concerns are covered in the next data-fetching topics.

# 🗁 Preventing Race Conditions

A race condition can occur when multiple requests are running simultaneously and their responses arrive in an unexpected order.

For example:

* The application requests user `1`.
* The user quickly selects user `2`.
* The application requests user `2`.
* The response for user `2` arrives first.
* The older response for user `1` arrives afterward.

Without protection, the older response may overwrite the newer data.

Use `AbortController` to cancel an obsolete request when an Effect cleans up.

```jsx
import { useEffect, useState } from "react";

function UserDetails({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUser() {
      try {
        const response = await fetch(
          `https://jsonplaceholder.typicode.com/users/${userId}`,
          {
            signal: controller.signal,
          }
        );

        if (!response.ok) {
          throw new Error("Unable to fetch user");
        }

        const data = await response.json();

        setUser(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    fetchUser();

    return () => {
      controller.abort();
    };
  }, [userId]);

  if (!user) {
    return <p>Loading...</p>;
  }

  return <h2>{user.name}</h2>;
}
```

When `userId` changes or the component unmounts, React runs the cleanup function and aborts the previous request.

This helps prevent outdated requests from updating the component.

# 🗁 POST Requests

Fetching data is not limited to retrieving information.

Applications also send data to APIs to create resources, update records, and perform operations.

A `POST` request commonly sends data in the request body.

Example:

```javascript
async function createUser(userData) {
  const response = await fetch(
    "https://api.example.com/users",
    {
      method: "POST",

      headers: {
        "Content-Type": "application/json",
      },

      body: JSON.stringify(userData),
    }
  );

  if (!response.ok) {
    throw new Error("Unable to create user");
  }

  return response.json();
}
```

Usage:

```javascript
const newUser = await createUser({
  name: "Alex",
  email: "alex@example.com",
});

console.log(newUser);
```

Important HTTP methods:

| Method | Common purpose |
| --- | --- |
| GET | Retrieve resources |
| POST | Create resources or submit operations |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

The backend determines the exact behavior of each endpoint.

# 🗁 Handling JSON Headers and Responses

When sending JSON data, use the appropriate content type:

```javascript
headers: {
  "Content-Type": "application/json",
}
```

When an API returns JSON, parse the response:

```javascript
const data = await response.json();
```

For text responses:

```javascript
const text = await response.text();
```

For binary responses:

```javascript
const blob = await response.blob();
```

The response-reading method should match the response format.

# 🗁 CORS and Cross-Origin Requests

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a webpage can access resources from a different origin.

An origin consists of:

* Protocol.
* Hostname.
* Port.

For example:

```text
Frontend:
http://localhost:5173

Backend:
http://localhost:3000
```

These are different origins because their ports differ.

If the backend allows the frontend origin, the browser can expose the response to JavaScript.

The backend must return appropriate CORS headers, such as:

```http
Access-Control-Allow-Origin: http://localhost:5173
```

Some requests also trigger a preflight request using the HTTP `OPTIONS` method.

CORS is enforced by browsers. It is not a mechanism for authenticating users or protecting backend endpoints from direct requests.

# 🗁 Data Fetching Architecture

As applications grow, keeping all request logic inside components becomes difficult.

A better structure separates responsibilities.

Example:

```text
src/
├── components/
│   └── UserList.jsx
│
├── services/
│   └── userService.js
│
├── hooks/
│   └── useUsers.js
│
├── pages/
│   └── UsersPage.jsx
│
└── App.jsx
```

Each folder has a specific responsibility:

| Folder | Responsibility |
| --- | --- |
| `components/` | Reusable UI components |
| `services/` | API communication |
| `hooks/` | Reusable React logic |
| `pages/` | Page-level composition |
| `App.jsx` | Application entry composition |

This structure helps separate UI, business logic, and data access.

# 🗁 Data Fetching with Custom Hooks

A custom Hook can encapsulate reusable data-fetching behavior.

Example:

```jsx
// hooks/useUsers.js

import { useEffect, useState } from "react";
import { getUsers } from "../services/userService";

export function useUsers() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    let active = true;

    async function loadUsers() {
      try {
        const data = await getUsers();

        if (active) {
          setUsers(data);
        }
      } catch (error) {
        if (active) {
          console.error(error);
        }
      }
    }

    loadUsers();

    return () => {
      active = false;
    };
  }, []);

  return users;
}
```

Use the Hook in a component:

```jsx
import { useUsers } from "../hooks/useUsers";

function UserList() {
  const users = useUsers();

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

The custom Hook separates data-fetching logic from the component.

The `active` flag prevents this particular Effect from updating state after cleanup. It does not cancel the underlying network request; `AbortController` is preferable when the request itself should be cancelled.

# 🗁 Native Fetching vs Data-Fetching Libraries

Native `fetch()` is sufficient for many simple use cases.

However, larger applications often need additional capabilities.

| Capability | Native Fetch | TanStack Query / SWR |
| --- | --- | --- |
| HTTP requests | Yes | Uses a request function |
| Loading state | Manual | Built-in |
| Error state | Manual | Built-in |
| Caching | Manual | Built-in |
| Request deduplication | Manual | Supported |
| Background refetching | Manual | Supported |
| Cache invalidation | Manual | Supported |
| Pagination patterns | Manual | Supported |
| Optimistic updates | Manual | Supported |

Popular libraries include:

* **TanStack Query:** Server-state management, caching, synchronization, and mutations.
* **SWR:** Data fetching with caching, revalidation, and request deduplication.
* **Apollo Client:** GraphQL data fetching and client-side caching.

These libraries do not replace the need to understand HTTP requests, JavaScript Promises, and React state.

# 🗁 Important Considerations

**Avoid unnecessary requests**

Do not fetch data repeatedly when existing data can be reused.

**Handle stale responses**

Ensure outdated requests cannot overwrite newer results.

**Separate API logic**

Keep reusable HTTP operations outside presentation components.

**Validate API responses**

Do not assume that a successful HTTP response always contains the data structure your component expects.

**Keep credentials secure**

Never place private API secrets in frontend environment variables. Frontend code and bundled environment values are accessible to users.

**Understand authentication**

Depending on the application, requests may require authorization headers, cookies, or other authentication mechanisms.

**Consider caching**

Repeated requests for the same information can be reduced through caching and request deduplication.

**Avoid unnecessary Effects**

Use event handlers for requests triggered by specific user interactions. Use Effects when synchronization with external data depends on reactive values.

# 🗁 Best Practices

* Use `async` and `await` for readable asynchronous code.
* Check `response.ok` before processing successful response data.
* Handle network errors and response parsing errors.
* Keep API operations in reusable service modules.
* Use custom Hooks for reusable React data-fetching behavior.
* Add Effect cleanup for requests that may become obsolete.
* Use `AbortController` when cancellation is appropriate.
* Keep request dependencies accurate.
* Avoid fetching the same data unnecessarily.
* Use appropriate HTTP methods and headers.
* Consider a dedicated server-state library as application complexity increases.
* Keep private credentials on the server.
* Separate server state from local UI state.

# 🗁 Practical Exercises

**Exercise: Fetch Users**

Create a React application that retrieves users from:

`https://jsonplaceholder.typicode.com/users`

Display:

* User name.
* Email address.
* Phone number.
* Company name.

**Exercise: Fetch a Single User**

Create a component that accepts a `userId` prop and retrieves the corresponding user.

Change the ID and observe how the request updates.

**Exercise: Create a Product Service**

Create a `productService.js` file with functions for:

* Retrieving all products.
* Retrieving one product.
* Creating a product.
* Updating a product.
* Deleting a product.

**Exercise: Search Products**

Build a search interface that retrieves products based on a search query.

Use query parameters and handle changes to the search value.

**Exercise: Build a Custom Hook**

Create a reusable `useProducts()` Hook that retrieves products and exposes the resulting data.

**Exercise: Handle Request Cancellation**

Create a component that fetches data based on a changing ID.

Use `AbortController` to cancel previous requests and test rapid ID changes.

**Exercise: Compare Data-Fetching Approaches**

Implement the same product list using:

* Native Fetch API.
* A custom React Hook.
* TanStack Query.

Compare the amount of code, caching behavior, request management, and maintainability.

# 🗁 Key Takeaways

* Data fetching allows React applications to communicate with backend services.
* The browser Fetch API provides native HTTP request functionality.
* `async` and `await` simplify asynchronous JavaScript.
* `useEffect` can synchronize components with external data sources.
* State updates allow fetched data to appear in the UI.
* Request parameters support filtering, searching, and pagination.
* `AbortController` helps cancel obsolete requests.
* POST, PUT, PATCH, and DELETE support data mutations.
* CORS controls browser access to cross-origin responses.
* Service modules and custom Hooks improve code organization.
* TanStack Query and SWR provide advanced server-state management.

Understanding data fetching is essential for building React applications that communicate reliably with backend services.
