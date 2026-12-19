# Connect Frontend to API

A frontend application typically communicates with backend services through APIs to retrieve data, submit information, authenticate users, and perform business operations.

Connecting a frontend to an API involves:

* Configuring the backend API base URL.
* Sending HTTP requests.
* Handling responses and errors.
* Managing loading and request states.
* Configuring cross-origin resource sharing (CORS).
* Organizing API communication into reusable services.
* Handling authentication and request headers.
* Managing environment-specific API endpoints.

This recipe demonstrates how to connect a React frontend to a REST API using the native Fetch API and Axios.

# 🗁 Prerequisites

Before starting, ensure you have:

* A working React frontend project.
* A running backend API.
* Basic knowledge of JavaScript, React, and HTTP.
* An API endpoint that returns JSON data.

Example API endpoint:

```text
http://localhost:3000/api/users
```

Example response:

```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  },
  {
    "id": 2,
    "name": "Jane Smith",
    "email": "jane@example.com"
  }
]
```

# 🗁 Configure the API Base URL

Use environment variables to configure the API endpoint.

For a Vite project, create or update `.env.development`:

```env
VITE_API_BASE_URL=http://localhost:3000/api
```

For production, configure `.env.production`:

```env
VITE_API_BASE_URL=https://api.example.com
```

Access the configured URL through `import.meta.env`:

```javascript
const apiBaseUrl = import.meta.env.VITE_API_BASE_URL;

console.log(apiBaseUrl);
```

Keep environment-specific API endpoints outside application components.

# 🗁 Create a Centralized API Configuration

Create `src/config/api.js`:

```javascript
const apiConfig = {
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
};

if (!apiConfig.baseURL) {
  throw new Error("VITE_API_BASE_URL is not configured");
}

export default apiConfig;
```

This configuration provides a single location for managing API settings.

# 🗁 Connect Using the Fetch API

The Fetch API is built into modern browsers and does not require an additional dependency.

Create a basic GET request:

```javascript
async function getUsers() {
  const response = await fetch(
    "http://localhost:3000/api/users"
  );

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const users = await response.json();

  return users;
}
```

Use the centralized API configuration:

```javascript
import apiConfig from "../config/api";

async function getUsers() {
  const response = await fetch(
    `${apiConfig.baseURL}/users`
  );

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}

export default getUsers;
```

The `fetch()` function resolves to a response object even when the server returns HTTP error statuses such as 404 or 500. Check `response.ok` before processing the response.

# 🗁 Create a Reusable API Service

Instead of writing Fetch requests throughout the application, create a reusable API client.

Create `src/services/api.js`:

```javascript
import apiConfig from "../config/api";

async function request(endpoint, options = {}) {
  const url = `${apiConfig.baseURL}${endpoint}`;

  const response = await fetch(url, {
    ...options,
    headers: {
      Accept: "application/json",
      ...options.headers,
    },
  });

  if (!response.ok) {
    throw new Error(`API request failed: ${response.status}`);
  }

  if (response.status === 204) {
    return null;
  }

  return response.json();
}

const api = {
  get(endpoint, options = {}) {
    return request(endpoint, {
      ...options,
      method: "GET",
    });
  },

  post(endpoint, data, options = {}) {
    return request(endpoint, {
      ...options,
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        ...options.headers,
      },
      body: JSON.stringify(data),
    });
  },

  put(endpoint, data, options = {}) {
    return request(endpoint, {
      ...options,
      method: "PUT",
      headers: {
        "Content-Type": "application/json",
        ...options.headers,
      },
      body: JSON.stringify(data),
    });
  },

  patch(endpoint, data, options = {}) {
    return request(endpoint, {
      ...options,
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
        ...options.headers,
      },
      body: JSON.stringify(data),
    });
  },

  delete(endpoint, options = {}) {
    return request(endpoint, {
      ...options,
      method: "DELETE",
    });
  },
};

export default api;
```

This service provides reusable methods for common HTTP operations.

# 🗁 Create API Endpoint Services

Organize API functions by resource or domain.

Create `src/services/userService.js`:

```javascript
import api from "./api";

const userService = {
  getAll() {
    return api.get("/users");
  },

  getById(id) {
    return api.get(`/users/${id}`);
  },

  create(userData) {
    return api.post("/users", userData);
  },

  update(id, userData) {
    return api.put(`/users/${id}`, userData);
  },

  updatePartial(id, userData) {
    return api.patch(`/users/${id}`, userData);
  },

  remove(id) {
    return api.delete(`/users/${id}`);
  },
};

export default userService;
```

The service separates API endpoint definitions from React components.

# 🗁 Fetch Data in a React Component

Use React state and `useEffect` to retrieve data when a component loads.

Create `src/components/UserList.jsx`:

```jsx
import { useEffect, useState } from "react";
import userService from "../services/userService";

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    let ignore = false;

    async function loadUsers() {
      try {
        setLoading(true);
        setError("");

        const data = await userService.getAll();

        if (!ignore) {
          setUsers(data);
        }
      } catch (err) {
        if (!ignore) {
          setError(err.message || "Failed to load users");
        }
      } finally {
        if (!ignore) {
          setLoading(false);
        }
      }
    }

    loadUsers();

    return () => {
      ignore = true;
    };
  }, []);

  if (loading) {
    return <p>Loading users...</p>;
  }

  if (error) {
    return <p role="alert">Error: {error}</p>;
  }

  return (
    <div>
      <h2>Users</h2>

      {users.length === 0 ? (
        <p>No users found.</p>
      ) : (
        <ul>
          {users.map((user) => (
            <li key={user.id}>
              {user.name} - {user.email}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default UserList;
```

The cleanup flag prevents an outdated asynchronous request from updating component state after the component has been unmounted.

# 🗁 Submit Data to the API

Use a POST request to create a new resource.

Create `src/components/CreateUser.jsx`:

```jsx
import { useState } from "react";
import userService from "../services/userService";

function CreateUser() {
  const [form, setForm] = useState({
    name: "",
    email: "",
  });

  const [loading, setLoading] = useState(false);
  const [message, setMessage] = useState("");

  function handleChange(event) {
    const { name, value } = event.target;

    setForm((previous) => ({
      ...previous,
      [name]: value,
    }));
  }

  async function handleSubmit(event) {
    event.preventDefault();

    try {
      setLoading(true);
      setMessage("");

      await userService.create(form);

      setMessage("User created successfully.");

      setForm({
        name: "",
        email: "",
      });
    } catch (error) {
      setMessage(error.message || "Failed to create user.");
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        name="name"
        value={form.name}
        onChange={handleChange}
        placeholder="Name"
        required
      />

      <input
        name="email"
        type="email"
        value={form.email}
        onChange={handleChange}
        placeholder="Email"
        required
      />

      <button type="submit" disabled={loading}>
        {loading ? "Saving..." : "Create User"}
      </button>

      {message && <p role="status">{message}</p>}
    </form>
  );
}

export default CreateUser;
```

The browser performs basic required-field and email-format validation. The backend must independently validate submitted data.

# 🗁 Handle API Errors

API requests can fail for several reasons:

* Network connectivity problems.
* Server errors.
* Invalid request data.
* Authentication failures.
* Authorization failures.
* Resource not found.
* Request timeout.

A reusable API client should distinguish HTTP errors from network errors.

Example:

```javascript
async function request(endpoint, options = {}) {
  const url = `${apiConfig.baseURL}${endpoint}`;

  try {
    const response = await fetch(url, {
      ...options,
      headers: {
        Accept: "application/json",
        ...options.headers,
      },
    });

    const contentType = response.headers.get("content-type");

    const data = contentType?.includes("application/json")
      ? await response.json()
      : await response.text();

    if (!response.ok) {
      const message =
        typeof data === "object" && data?.message
          ? data.message
          : `Request failed with status ${response.status}`;

      const error = new Error(message);
      error.status = response.status;
      error.data = data;

      throw error;
    }

    return data;
  } catch (error) {
    if (error instanceof TypeError) {
      throw new Error("Unable to connect to the API server.");
    }

    throw error;
  }
}
```

This implementation handles JSON and text responses and preserves HTTP status information.

In a production application, also account for empty response bodies, malformed JSON, and backend-specific error formats.

# 🗁 Configure Request Timeouts

Fetch does not provide a direct timeout option. Use `AbortController` to cancel requests.

```javascript
async function fetchWithTimeout(url, options = {}, timeout = 10000) {
  const controller = new AbortController();

  const timeoutId = setTimeout(() => {
    controller.abort();
  }, timeout);

  try {
    return await fetch(url, {
      ...options,
      signal: controller.signal,
    });
  } catch (error) {
    if (error.name === "AbortError") {
      throw new Error("The API request timed out.");
    }

    throw error;
  } finally {
    clearTimeout(timeoutId);
  }
}
```

Use it in the API service:

```javascript
const response = await fetchWithTimeout(
  `${apiConfig.baseURL}/users`,
  {
    method: "GET",
  },
  apiConfig.timeout
);
```

An `AbortController` can also cancel requests when a component unmounts or when a newer request replaces an older one.

# 🗁 Configure CORS on the Backend

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a frontend from one origin can access resources from another origin.

For example:

```text
Frontend: http://localhost:5173
Backend:  http://localhost:3000
```

These URLs have different origins because their ports differ.

The backend must explicitly allow the frontend origin.

For an Express backend, install the CORS package:

```bash
npm install cors
```

Configure CORS in the backend:

```javascript
import express from "express";
import cors from "cors";

const app = express();

app.use(
  cors({
    origin: "http://localhost:5173",
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"],
  })
);

app.use(express.json());
```

For production, specify the trusted frontend origins rather than allowing every origin unnecessarily.

When using cookie-based authentication, configure credentials explicitly on both sides. Do not combine credentialed requests with a wildcard `Access-Control-Allow-Origin` response.

CORS is enforced by browsers. It is not a replacement for API authentication or authorization.

# 🗁 Send Authentication Headers

Some API endpoints require an access token.

A request can include a bearer token:

```javascript
const response = await fetch(
  `${apiConfig.baseURL}/profile`,
  {
    headers: {
      Authorization: `Bearer ${accessToken}`,
      Accept: "application/json",
    },
  }
);
```

A centralized API client can attach authentication headers:

```javascript
async function request(endpoint, options = {}) {
  const accessToken = localStorage.getItem("access_token");

  const response = await fetch(
    `${apiConfig.baseURL}${endpoint}`,
    {
      ...options,
      headers: {
        Accept: "application/json",
        ...(accessToken
          ? { Authorization: `Bearer ${accessToken}` }
          : {}),
        ...options.headers,
      },
    }
  );

  if (!response.ok) {
    throw new Error(`API request failed: ${response.status}`);
  }

  if (response.status === 204) {
    return null;
  }

  return response.json();
}
```

This is a basic integration example. Production authentication should use an appropriate token lifecycle and storage strategy. Cookie-based sessions with `HttpOnly`, `Secure`, and appropriate `SameSite` settings are often preferable when the application architecture supports them.

# 🗁 Connect Using Axios

Axios is a popular HTTP client that provides features such as:

* Request and response interceptors.
* Automatic JSON transformation.
* Configurable request timeouts.
* Request cancellation.
* Centralized defaults.
* Convenient error handling.

Install Axios:

```bash
npm install axios
```

Create `src/services/api.js`:

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
  headers: {
    Accept: "application/json",
    "Content-Type": "application/json",
  },
});

export default api;
```

Create `src/services/userService.js`:

```javascript
import api from "./api";

const userService = {
  async getAll() {
    const response = await api.get("/users");
    return response.data;
  },

  async getById(id) {
    const response = await api.get(`/users/${id}`);
    return response.data;
  },

  async create(userData) {
    const response = await api.post("/users", userData);
    return response.data;
  },

  async update(id, userData) {
    const response = await api.put(`/users/${id}`, userData);
    return response.data;
  },

  async remove(id) {
    const response = await api.delete(`/users/${id}`);
    return response.data;
  },
};

export default userService;
```

Axios returns the response body through `response.data`.

# 🗁 Configure Axios Interceptors

Interceptors allow common request and response behavior to be configured centrally.

Request interceptor:

```javascript
api.interceptors.request.use(
  (config) => {
    const accessToken = localStorage.getItem("access_token");

    if (accessToken) {
      config.headers.Authorization = `Bearer ${accessToken}`;
    }

    return config;
  },
  (error) => Promise.reject(error)
);
```

Response interceptor:

```javascript
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      console.error("Authentication required.");
    }

    return Promise.reject(error);
  }
);
```

Register these interceptors once when initializing the API client rather than repeatedly inside React components.

# 🗁 Handle Loading and Error States

A frontend should communicate the current API request state to users.

Common states include:

| State | Description |
|---|---|
| Idle | No request has started |
| Loading | Request is in progress |
| Success | Request completed successfully |
| Error | Request failed |
| Empty | Request succeeded but returned no records |

A simple React implementation:

```jsx
import { useEffect, useState } from "react";
import userService from "../services/userService";

function UserList() {
  const [state, setState] = useState({
    users: [],
    status: "loading",
    error: null,
  });

  useEffect(() => {
    let ignore = false;

    async function loadUsers() {
      try {
        const users = await userService.getAll();

        if (!ignore) {
          setState({
            users,
            status: "success",
            error: null,
          });
        }
      } catch (error) {
        if (!ignore) {
          setState({
            users: [],
            status: "error",
            error: error.message,
          });
        }
      }
    }

    loadUsers();

    return () => {
      ignore = true;
    };
  }, []);

  if (state.status === "loading") {
    return <p>Loading...</p>;
  }

  if (state.status === "error") {
    return <p role="alert">{state.error}</p>;
  }

  if (state.users.length === 0) {
    return <p>No users found.</p>;
  }

  return (
    <ul>
      {state.users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export default UserList;
```

For larger applications, consider a dedicated server-state library such as TanStack Query to manage caching, refetching, synchronization, and request lifecycle behavior.

# 🗁 Cancel Requests with AbortController

Cancel requests when they are no longer needed.

For example, cancel an API request when a React component unmounts:

```jsx
import { useEffect, useState } from "react";

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const response = await fetch(
          `${import.meta.env.VITE_API_BASE_URL}/users`,
          {
            signal: controller.signal,
          }
        );

        if (!response.ok) {
          throw new Error("Failed to fetch users");
        }

        const data = await response.json();
        setUsers(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          console.error(error);
        }
      }
    }

    loadUsers();

    return () => {
      controller.abort();
    };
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

This prevents unnecessary network work and avoids processing responses after the component has been removed.

# 🗁 API Communication Architecture

A clean frontend architecture separates components, API services, and backend communication.

```mermaid
flowchart TD
    A["React Component"] --> B["Custom Hook or State Layer"]
    B --> C["API Service"]
    C --> D["HTTP Client"]
    D --> E["Backend API"]
    E --> F["Database or External Service"]
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

Each layer has a specific responsibility:

| Layer | Responsibility |
|---|---|
| React component | Displays data and handles user interactions |
| Custom hook or state layer | Manages request state and application data |
| API service | Defines resource-specific API operations |
| HTTP client | Handles requests, headers, and responses |
| Backend API | Performs business logic and authorization |
| Database or external service | Stores or retrieves application data |

# 🗁 Recommended Project Structure

A maintainable React project can organize API communication as follows:

```text
src/
├── assets/
├── components/
│   └── UserList.jsx
├── config/
│   └── api.js
├── hooks/
│   └── useUsers.js
├── services/
│   ├── api.js
│   └── userService.js
├── pages/
│   └── UsersPage.jsx
├── App.jsx
└── main.jsx
```

Responsibilities:

* `config/api.js`: API base URL and shared configuration.
* `services/api.js`: Shared HTTP client.
* `services/userService.js`: User-related API operations.
* `hooks/useUsers.js`: React data-fetching logic.
* `components/UserList.jsx`: User interface.
* `pages/UsersPage.jsx`: Page-level composition.

# 🗁 Common HTTP Status Codes

Understanding HTTP status codes helps the frontend handle API responses correctly.

| Status | Meaning | Typical frontend behavior |
|---|---|---|
| 200 | OK | Process successful response |
| 201 | Created | Confirm resource creation |
| 202 | Accepted | Indicate asynchronous processing |
| 204 | No Content | Handle success without a response body |
| 400 | Bad Request | Display validation or request errors |
| 401 | Unauthorized | Request authentication |
| 403 | Forbidden | Display access-denied information |
| 404 | Not Found | Display missing-resource information |
| 409 | Conflict | Handle duplicate or conflicting data |
| 422 | Unprocessable Content | Display validation errors |
| 429 | Too Many Requests | Handle rate limiting |
| 500 | Internal Server Error | Display a generic server error |
| 503 | Service Unavailable | Indicate temporary service unavailability |

The frontend should use the response status and backend error structure rather than assuming every failure has the same meaning.

# 🗁 Troubleshooting

**Failed to fetch**

Possible causes:

* Backend API is not running.
* Incorrect API base URL.
* Network connectivity problems.
* Browser blocked the request due to CORS.
* HTTPS frontend attempting to access an insecure HTTP endpoint.

Check the backend service and inspect the browser Network panel.

**CORS error**

Configure the backend to allow the frontend's exact origin.

Do not attempt to solve a server-side CORS configuration problem by disabling browser security.

**404 Not Found**

Check:

* API base URL.
* Endpoint path.
* Backend route registration.
* API version prefix.

**401 Unauthorized**

Check whether the endpoint requires authentication and whether the request includes valid credentials.

**Unexpected response format**

Inspect the response headers and body in the browser Network panel. Confirm whether the backend returns JSON, text, or an empty response.

**Environment variable is undefined**

Verify:

* The variable uses the `VITE_` prefix.
* The `.env` file is in the project root.
* The variable name is spelled correctly.
* The development server was restarted after changing the file.

**Request timeout**

Check backend performance and network connectivity. Configure a suitable timeout and provide a useful error state.

# 🗁 Best Practices

* Keep API base URLs in environment configuration.
* Centralize HTTP communication in a reusable API client.
* Organize API methods by resource or business domain.
* Handle loading, success, empty, and error states.
* Validate user input on both frontend and backend.
* Use HTTPS for production API communication.
* Configure CORS on the backend.
* Use request cancellation when appropriate.
* Avoid duplicating API request logic across components.
* Do not expose private credentials in frontend code.
* Handle HTTP status codes explicitly.
* Use a server-state library when caching and synchronization become complex.
* Avoid logging access tokens or sensitive response data.
* Test API services independently from UI components.

# 🗁 Useful References

* [MDN Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [MDN Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
* [MDN AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)
* [Axios Documentation](https://axios-http.com/docs/intro)
* [React Documentation](https://react.dev/)
* [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
* [TanStack Query Documentation](https://tanstack.com/query/latest/docs/framework/react/overview)
