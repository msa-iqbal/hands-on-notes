# React Native Networking

Networking enables React Native applications to communicate with remote servers, web services, APIs, and other network-connected systems.

Most mobile applications depend on networking to retrieve information, authenticate users, synchronize data, upload files, and communicate with backend services.

React Native provides networking capabilities through JavaScript APIs and native platform integrations.

Common networking use cases include:

* REST API communication.
* GraphQL queries and mutations.
* HTTP requests and responses.
* Authentication and authorization.
* File uploads and downloads.
* Real-time communication.
* WebSocket connections.
* Network connectivity monitoring.
* Request caching and retry mechanisms.
* API error handling.

Understanding networking is essential for building reliable, secure, and scalable React Native applications.

# 🗁 Networking Architecture

A typical React Native application communicates with a backend server through HTTP or HTTPS.

```mermaid
flowchart TD
    A["React Native Application"] --> B["Networking Layer"]
    B --> C["HTTP Client"]
    C --> D["Internet"]
    D --> E["Backend API"]
    E --> F["Application Server"]
    F --> G["Database"]
    G --> F
    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

The networking layer generally handles:

* Request construction.
* Authentication headers.
* Data serialization.
* Response parsing.
* Error handling.
* Request cancellation.
* Retry policies.
* Response caching.

A well-designed networking layer separates API communication from UI components and business logic.

# 🗁 HTTP Fundamentals

HTTP (Hypertext Transfer Protocol) is the standard protocol used for communication between clients and servers.

React Native applications commonly use HTTP APIs to exchange information with backend services.

Important HTTP methods:

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or trigger operations |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |
| HEAD | Retrieve response headers |
| OPTIONS | Discover supported communication options |

Example API endpoints:

```text
GET     https://api.example.com/users
GET     https://api.example.com/users/10
POST    https://api.example.com/users
PUT     https://api.example.com/users/10
PATCH   https://api.example.com/users/10
DELETE  https://api.example.com/users/10
```

# 🗁 HTTP Request Structure

An HTTP request typically contains:

* Request method.
* URL.
* Headers.
* Query parameters.
* Request body.

Example:

```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer ACCESS_TOKEN

{
  "name": "Muhammad",
  "email": "user@example.com"
}
```

# 🗁 HTTP Response Structure

An HTTP response contains:

* Status code.
* Response headers.
* Response body.

Example:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 10,
  "name": "Muhammad",
  "email": "user@example.com"
}
```

Common HTTP status codes:

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 301 | Moved Permanently |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

# 🗁 Fetch API

React Native supports the standard JavaScript Fetch API for making network requests.

Fetch provides a Promise-based interface for HTTP communication.

Basic syntax:

```tsx
fetch(url, options)
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error(error);
  });
```

The Fetch API is suitable for basic API communication without installing an additional HTTP client library.

# 🗁 GET Requests

GET requests retrieve information from a server.

Example:

```tsx
async function getUsers() {
  try {
    const response = await fetch(
      'https://jsonplaceholder.typicode.com/users'
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.error('Failed to fetch users:', error);
  }
}
```

Important considerations:

* Check `response.ok`.
* Handle network failures.
* Parse the response correctly.
* Handle unexpected response formats.
* Avoid assuming that every successful HTTP response contains JSON.

# 🗁 POST Requests

POST requests send information to a server.

Example:

```tsx
async function createUser() {
  try {
    const response = await fetch(
      'https://jsonplaceholder.typicode.com/users',
      {
        method: 'POST',

        headers: {
          'Content-Type': 'application/json'
        },

        body: JSON.stringify({
          name: 'Muhammad',
          email: 'user@example.com'
        })
      }
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    const result = await response.json();

    console.log(result);
  } catch (error) {
    console.error('Failed to create user:', error);
  }
}
```

`JSON.stringify()` converts a JavaScript object into a JSON string.

# 🗁 PUT Requests

PUT requests generally replace an existing resource.

```tsx
async function updateUser(userId: number) {
  try {
    const response = await fetch(
      `https://api.example.com/users/${userId}`,
      {
        method: 'PUT',

        headers: {
          'Content-Type': 'application/json'
        },

        body: JSON.stringify({
          name: 'Updated User',
          email: 'updated@example.com'
        })
      }
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    return await response.json();
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

# 🗁 PATCH Requests

PATCH requests update selected fields of an existing resource.

```tsx
async function updateUserEmail(
  userId: number,
  email: string
) {
  const response = await fetch(
    `https://api.example.com/users/${userId}`,
    {
      method: 'PATCH',

      headers: {
        'Content-Type': 'application/json'
      },

      body: JSON.stringify({
        email
      })
    }
  );

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}
```

# 🗁 DELETE Requests

DELETE requests remove resources.

```tsx
async function deleteUser(userId: number) {
  try {
    const response = await fetch(
      `https://api.example.com/users/${userId}`,
      {
        method: 'DELETE'
      }
    );

    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }

    console.log('User deleted successfully');
  } catch (error) {
    console.error('Deletion failed:', error);
  }
}
```

A successful DELETE operation may return `204 No Content`, so the application should not automatically attempt to parse every response as JSON.

# 🗁 Request Headers

HTTP headers provide additional information about requests and responses.

Common headers:

| Header | Purpose |
|---|---|
| Content-Type | Describes the request body format |
| Accept | Specifies acceptable response formats |
| Authorization | Provides authentication credentials |
| Cache-Control | Controls caching behavior |
| User-Agent | Identifies the client |
| If-None-Match | Supports conditional requests using ETags |

Example:

```tsx
const response = await fetch(
  'https://api.example.com/profile',
  {
    headers: {
      Accept: 'application/json',
      Authorization: 'Bearer ACCESS_TOKEN'
    }
  }
);
```

Do not hardcode real production credentials into source code.

# 🗁 Query Parameters

Query parameters pass additional information through a URL.

Example endpoint:

```text
https://api.example.com/products?page=1&limit=20
```

Use `URLSearchParams` to construct query strings.

```tsx
async function getProducts(
  page: number,
  limit: number
) {
  const params = new URLSearchParams({
    page: String(page),
    limit: String(limit)
  });

  const response = await fetch(
    `https://api.example.com/products?${params}`
  );

  if (!response.ok) {
    throw new Error('Failed to load products');
  }

  return response.json();
}
```

Query parameters are commonly used for:

* Pagination.
* Filtering.
* Sorting.
* Searching.
* Date ranges.
* Resource selection.

# 🗁 Response Parsing

The Fetch API supports several response parsing methods.

| Method | Purpose |
|---|---|
| `response.json()` | Parse JSON |
| `response.text()` | Read text |
| `response.blob()` | Read binary data as a Blob |
| `response.arrayBuffer()` | Read binary data as an ArrayBuffer |
| `response.formData()` | Parse FormData |

Example:

```tsx
const response = await fetch(
  'https://api.example.com/status'
);

const text = await response.text();

console.log(text);
```

Choose the parsing method based on the actual response content type.

# 🗁 Handling Network Errors

Network errors can occur for several reasons:

* No internet connection.
* DNS resolution failure.
* Server unavailable.
* Connection timeout.
* TLS certificate problems.
* Connection interrupted.
* Invalid request configuration.

A reusable request function can centralize error handling.

```tsx
async function request<T>(
  url: string,
  options?: RequestInit
): Promise<T> {
  const response = await fetch(url, options);

  if (!response.ok) {
    throw new Error(
      `Request failed with status ${response.status}`
    );
  }

  return response.json() as Promise<T>;
}
```

Usage:

```tsx
interface User {
  id: number;
  name: string;
  email: string;
}

async function loadUsers() {
  try {
    const users = await request<User[]>(
      'https://api.example.com/users'
    );

    console.log(users);
  } catch (error) {
    console.error(error);
  }
}
```

This abstraction assumes successful responses contain JSON. Applications with empty responses, binary content, or different response formats should use specialized parsing functions.

# 🗁 API Client Architecture

A dedicated API client separates network operations from application components.

Recommended structure:

```text
src/
├── api/
│   ├── client.ts
│   ├── endpoints.ts
│   └── users.api.ts
├── components/
├── hooks/
├── screens/
├── types/
└── utils/
```

Responsibilities:

| File | Responsibility |
|---|---|
| `client.ts` | Shared HTTP client configuration |
| `endpoints.ts` | API endpoint definitions |
| `users.api.ts` | User-related API operations |
| `hooks/` | Reusable data-fetching logic |
| `types/` | API data interfaces |

# 🗁 Creating a Reusable API Client

Example:

`src/api/client.ts`

```tsx
const BASE_URL = 'https://api.example.com';

export async function apiRequest<T>(
  endpoint: string,
  options: RequestInit = {}
): Promise<T> {
  const response = await fetch(
    `${BASE_URL}${endpoint}`,
    {
      ...options,

      headers: {
        Accept: 'application/json',
        'Content-Type': 'application/json',
        ...options.headers
      }
    }
  );

  if (!response.ok) {
    throw new Error(
      `API request failed: ${response.status}`
    );
  }

  return response.json() as Promise<T>;
}
```

This example is a starting point. A production client should also handle authentication, response parsing, timeouts, structured errors, and token refresh where applicable.

# 🗁 Defining API Endpoints

`src/api/endpoints.ts`

```tsx
export const API_ENDPOINTS = {
  USERS: '/users',
  PRODUCTS: '/products',
  AUTH_LOGIN: '/auth/login',
  AUTH_REGISTER: '/auth/register'
} as const;
```

Centralized endpoint definitions make API maintenance easier.

# 🗁 Creating API Service Functions

`src/api/users.api.ts`

```tsx
import { apiRequest } from './client';

export interface User {
  id: number;
  name: string;
  email: string;
}

export async function getUsers(): Promise<User[]> {
  return apiRequest<User[]>('/users');
}

export async function getUser(
  id: number
): Promise<User> {
  return apiRequest<User>(`/users/${id}`);
}

export async function createUser(
  user: Omit<User, 'id'>
): Promise<User> {
  return apiRequest<User>('/users', {
    method: 'POST',
    body: JSON.stringify(user)
  });
}
```

Components can now call service functions without knowing the details of HTTP communication.

# 🗁 Using Axios

Axios is a popular Promise-based HTTP client.

It provides features such as:

* Request and response interceptors.
* Automatic JSON transformation.
* Request cancellation.
* Timeout configuration.
* Centralized error handling.
* Instance-based configuration.
* Upload and download progress support.

Install Axios:

```bash
npm install axios
```

Or:

```bash
yarn add axios
```

# 🗁 Creating an Axios Instance

`src/api/client.ts`

```tsx
import axios from 'axios';

const apiClient = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10000,

  headers: {
    'Content-Type': 'application/json',
    Accept: 'application/json'
  }
});

export default apiClient;
```

Using an Axios instance avoids repeating common configuration across requests.

# 🗁 Axios GET Request

```tsx
import apiClient from './client';

async function getUsers() {
  try {
    const response = await apiClient.get('/users');

    return response.data;
  } catch (error) {
    console.error('Failed to load users:', error);
    throw error;
  }
}
```

Axios automatically exposes the response payload through `response.data`.

# 🗁 Axios POST Request

```tsx
async function createUser() {
  try {
    const response = await apiClient.post('/users', {
      name: 'Muhammad',
      email: 'user@example.com'
    });

    return response.data;
  } catch (error) {
    console.error(error);
    throw error;
  }
}
```

# 🗁 Axios PUT, PATCH, and DELETE

```tsx
async function updateUser(id: number, data: object) {
  const response = await apiClient.put(
    `/users/${id}`,
    data
  );

  return response.data;
}

async function updateUserPartial(
  id: number,
  data: object
) {
  const response = await apiClient.patch(
    `/users/${id}`,
    data
  );

  return response.data;
}

async function deleteUser(id: number) {
  const response = await apiClient.delete(
    `/users/${id}`
  );

  return response.data;
}
```

# 🗁 Axios Interceptors

Interceptors allow developers to modify requests or responses globally.

They are useful for:

* Adding authentication tokens.
* Logging requests.
* Handling common API errors.
* Processing authentication failures.
* Normalizing response data.

Request interceptor:

```tsx
apiClient.interceptors.request.use(
  async config => {
    const token = await getAccessToken();

    if (token) {
      config.headers.Authorization =
        `Bearer ${token}`;
    }

    return config;
  },

  error => Promise.reject(error)
);
```

Response interceptor:

```tsx
apiClient.interceptors.response.use(
  response => response,

  error => {
    if (error.response?.status === 401) {
      console.log('Authentication required');
    }

    return Promise.reject(error);
  }
);
```

`getAccessToken()` represents an application-specific secure token retrieval function.

Interceptors should not independently implement complicated token refresh flows without safeguards against repeated refresh requests and concurrent failures.

# 🗁 Fetch API vs Axios

| Feature | Fetch | Axios |
|---|---|---|
| Built into React Native | Yes | No |
| Installation | Not required | Required |
| Promise-based | Yes | Yes |
| Automatic JSON transformation | No | Yes |
| Request interceptors | No built-in support | Yes |
| Response interceptors | No built-in support | Yes |
| Timeout configuration | Requires additional handling | Supported |
| Request cancellation | AbortController | AbortController support |
| Upload progress | Limited platform support | Platform-dependent support |
| Configuration | Native options | Configurable instances |

Choose Fetch for lightweight networking or Axios when its additional features improve application architecture.

# 🗁 API Authentication

Authentication verifies the identity of a user or client.

Common authentication approaches include:

* Session-based authentication.
* Bearer token authentication.
* JWT-based authentication.
* OAuth 2.0.
* OpenID Connect.
* API keys for appropriate client-to-service scenarios.

Mobile applications commonly use access tokens to authenticate API requests.

Example:

```tsx
const response = await fetch(
  'https://api.example.com/profile',
  {
    headers: {
      Authorization: `Bearer ${accessToken}`
    }
  }
);
```

Access tokens should be handled through a secure authentication and storage strategy.

# 🗁 JWT Authentication

JSON Web Tokens (JWT) are commonly used to represent claims about an authenticated user.

A JWT contains three Base64URL-encoded sections:

```text
HEADER.PAYLOAD.SIGNATURE
```

Typical structure:

```mermaid
flowchart TD
    A["JWT"] --> B["Header"]
    A --> C["Payload"]
    A --> D["Signature"]
    B --> E["Algorithm and Token Type"]
    C --> F["Claims and Expiration"]
    D --> G["Integrity Verification"]
```

JWT payloads are generally encoded, not encrypted. Sensitive information should not be placed in a JWT unless an appropriate encryption mechanism is used.

# 🗁 Access Tokens and Refresh Tokens

An access token is used to access protected API resources.

A refresh token can be used to obtain a new access token when the existing one expires.

Typical workflow:

```mermaid
sequenceDiagram
    participant App as React Native App
    participant API as Backend API
    participant Auth as Authentication Server

    App->>Auth: Login Credentials
    Auth-->>App: Access Token and Refresh Token
    App->>API: Request with Access Token
    API-->>App: Protected Resource
    App->>API: Request with Expired Token
    API-->>App: Unauthorized
    App->>Auth: Refresh Token
    Auth-->>App: New Access Token
    App->>API: Retry Request
    API-->>App: Protected Resource
```

Important practices:

* Keep access tokens short-lived where appropriate.
* Store refresh tokens securely.
* Handle refresh token rotation.
* Prevent concurrent refresh races.
* Handle revoked refresh tokens.
* Clear authentication state after logout.
* Never expose tokens in logs.

# 🗁 Secure Token Storage

React Native applications should not treat ordinary JavaScript storage as a secure credential vault.

Storage options include:

| Storage | Typical Purpose |
|---|---|
| AsyncStorage | Non-sensitive persistent application data |
| Expo SecureStore | Secure key-value storage |
| iOS Keychain | Protected credential storage |
| Android Keystore | Cryptographic key protection |
| Encrypted storage libraries | Protected application data |

For Expo applications, install SecureStore:

```bash
npx expo install expo-secure-store
```

Example:

```tsx
import * as SecureStore from 'expo-secure-store';

async function saveToken(token: string) {
  await SecureStore.setItemAsync(
    'accessToken',
    token
  );
}

async function getToken() {
  return SecureStore.getItemAsync('accessToken');
}

async function removeToken() {
  await SecureStore.deleteItemAsync(
    'accessToken'
  );
}
```

For bare React Native applications, choose a maintained library that uses the platform's secure storage facilities.

# 🗁 Request Timeouts

A request timeout defines how long an application waits for a network operation before cancelling it.

Fetch supports cancellation through `AbortController`.

```tsx
async function fetchWithTimeout(url: string) {
  const controller = new AbortController();

  const timeoutId = setTimeout(() => {
    controller.abort();
  }, 10000);

  try {
    const response = await fetch(url, {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    return await response.json();
  } finally {
    clearTimeout(timeoutId);
  }
}
```

A timeout is different from an HTTP error. The request may fail before receiving any HTTP response.

# 🗁 Request Cancellation

Cancellation is useful when a user navigates away from a screen or starts a new search before the previous request finishes.

Example:

```tsx
import React, {
  useEffect,
  useState
} from 'react';

function UserScreen() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        const response = await fetch(
          'https://api.example.com/users',
          {
            signal: controller.signal
          }
        );

        if (!response.ok) {
          throw new Error('Request failed');
        }

        const data = await response.json();

        setUsers(data);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name !== 'AbortError'
        ) {
          console.error(error);
        }
      }
    }

    loadUsers();

    return () => {
      controller.abort();
    };
  }, []);

  return null;
}
```

Cancellation prevents unnecessary work and reduces the chance of updating a component after its request is no longer relevant.

# 🗁 Loading and Error States

Network-dependent screens should clearly represent their different states.

Common states:

* Idle.
* Loading.
* Success.
* Empty.
* Error.
* Refreshing.

Example:

```tsx
import React, {
  useEffect,
  useState
} from 'react';

import {
  View,
  Text,
  ActivityIndicator
} from 'react-native';

interface User {
  id: number;
  name: string;
}

function UsersScreen() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    async function loadUsers() {
      try {
        const response = await fetch(
          'https://api.example.com/users'
        );

        if (!response.ok) {
          throw new Error('Unable to load users');
        }

        const data = await response.json();

        setUsers(data);
      } catch {
        setError('Something went wrong');
      } finally {
        setLoading(false);
      }
    }

    loadUsers();
  }, []);

  if (loading) {
    return <ActivityIndicator />;
  }

  if (error) {
    return <Text>{error}</Text>;
  }

  if (users.length === 0) {
    return <Text>No users found</Text>;
  }

  return (
    <View>
      {users.map(user => (
        <Text key={user.id}>
          {user.name}
        </Text>
      ))}
    </View>
  );
}

export default UsersScreen;
```

Production applications should also provide retry and refresh functionality.

# 🗁 React Hooks for Data Fetching

Custom hooks can encapsulate reusable networking logic.

Example:

```tsx
import {
  useEffect,
  useState
} from 'react';

interface User {
  id: number;
  name: string;
}

export function useUsers() {
  const [data, setData] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          'https://api.example.com/users',
          {
            signal: controller.signal
          }
        );

        if (!response.ok) {
          throw new Error('Failed to load users');
        }

        const result = await response.json();

        setData(result);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name !== 'AbortError'
        ) {
          setError(error.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    fetchUsers();

    return () => controller.abort();
  }, []);

  return {
    data,
    loading,
    error
  };
}
```

Custom hooks make networking behavior reusable across screens and components.

# 🗁 TanStack Query

TanStack Query is a library for managing asynchronous server state.

It provides:

* Query caching.
* Automatic background refetching.
* Request deduplication.
* Mutation management.
* Retry configuration.
* Cache invalidation.
* Pagination and infinite queries.
* Loading and error state management.

Install:

```bash
npm install @tanstack/react-query
```

Create a query client:

```tsx
import {
  QueryClient,
  QueryClientProvider
} from '@tanstack/react-query';

const queryClient = new QueryClient();

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <MainApp />
    </QueryClientProvider>
  );
}
```

Create a query:

```tsx
import {
  useQuery
} from '@tanstack/react-query';

async function getUsers() {
  const response = await fetch(
    'https://api.example.com/users'
  );

  if (!response.ok) {
    throw new Error('Failed to fetch users');
  }

  return response.json();
}

function UsersScreen() {
  const {
    data,
    isLoading,
    error
  } = useQuery({
    queryKey: ['users'],
    queryFn: getUsers
  });

  if (isLoading) {
    return null;
  }

  if (error) {
    return null;
  }

  console.log(data);

  return null;
}
```

TanStack Query is particularly useful when multiple screens share server data or require sophisticated caching and synchronization.

# 🗁 API Mutations

Mutations represent operations that change server-side data.

Examples:

* Creating records.
* Updating profiles.
* Deleting resources.
* Submitting forms.
* Processing transactions.

With TanStack Query:

```tsx
import {
  useMutation,
  useQueryClient
} from '@tanstack/react-query';

async function createUser(user: {
  name: string;
  email: string;
}) {
  const response = await fetch(
    'https://api.example.com/users',
    {
      method: 'POST',

      headers: {
        'Content-Type': 'application/json'
      },

      body: JSON.stringify(user)
    }
  );

  if (!response.ok) {
    throw new Error('Unable to create user');
  }

  return response.json();
}

function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createUser,

    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ['users']
      });
    }
  });
}
```

Invalidating the relevant query causes the application to refresh server data when appropriate.

# 🗁 Pagination

Pagination divides large datasets into smaller groups.

Common approaches:

* Offset-based pagination.
* Page-based pagination.
* Cursor-based pagination.

Page-based example:

```tsx
async function getProducts(page: number) {
  const response = await fetch(
    `https://api.example.com/products?page=${page}&limit=20`
  );

  if (!response.ok) {
    throw new Error('Unable to load products');
  }

  return response.json();
}
```

Typical pagination response:

```json
{
  "data": [],
  "currentPage": 1,
  "totalPages": 10,
  "totalItems": 200
}
```

Cursor-based pagination is often preferable for large datasets that change frequently.

# 🗁 Infinite Scrolling

Infinite scrolling loads additional content when the user approaches the end of a list.

React Native commonly implements this behavior with `FlatList`.

```tsx
import React, {
  useEffect,
  useState
} from 'react';

import {
  FlatList,
  Text
} from 'react-native';

function ProductList() {
  const [products, setProducts] = useState<any[]>([]);
  const [page, setPage] = useState(1);
  const [loading, setLoading] = useState(false);
  const [hasMore, setHasMore] = useState(true);

  async function loadProducts() {
    if (loading || !hasMore) {
      return;
    }

    setLoading(true);

    try {
      const response = await fetch(
        `https://api.example.com/products?page=${page}`
      );

      if (!response.ok) {
        throw new Error('Request failed');
      }

      const result = await response.json();

      setProducts(previous => [
        ...previous,
        ...result.data
      ]);

      setHasMore(page < result.totalPages);
      setPage(previous => previous + 1);
    } finally {
      setLoading(false);
    }
  }

  useEffect(() => {
    loadProducts();
  }, []);

  return (
    <FlatList
      data={products}
      keyExtractor={item => String(item.id)}
      renderItem={({ item }) => (
        <Text>{item.name}</Text>
      )}
      onEndReached={loadProducts}
      onEndReachedThreshold={0.5}
    />
  );
}
```

A production implementation should also handle errors, duplicate requests, list refresh, and stale responses.

# 🗁 File Uploads

React Native applications often need to upload:

* Profile pictures.
* Documents.
* Images.
* Videos.
* Attachments.

`FormData` is commonly used for multipart uploads.

Example:

```tsx
async function uploadFile(uri: string) {
  const formData = new FormData();

  formData.append('file', {
    uri,
    name: 'upload.jpg',
    type: 'image/jpeg'
  } as any);

  const response = await fetch(
    'https://api.example.com/upload',
    {
      method: 'POST',
      body: formData
    }
  );

  if (!response.ok) {
    throw new Error('Upload failed');
  }

  return response.json();
}
```

The example uses a React Native file descriptor. The file URI and MIME type must match the actual selected file.

For multipart requests, avoid manually setting the `Content-Type` header unless the networking implementation explicitly requires it. The runtime must generate the multipart boundary.

# 🗁 File Downloads

React Native's Fetch API can retrieve response data, but saving files to device storage generally requires a filesystem integration.

Common options include:

* Expo FileSystem.
* Native filesystem libraries.
* Platform-specific download services.

Install Expo FileSystem:

```bash
npx expo install expo-file-system
```

A basic download example using the modern Expo FileSystem API:

```tsx
import {
  File,
  Paths
} from 'expo-file-system';

async function downloadFile(url: string) {
  const file = new File(
    Paths.document,
    'document.pdf'
  );

  const downloadedFile = await File.downloadFileAsync(
    url,
    file
  );

  return downloadedFile.uri;
}
```

File permissions, download accessibility, and background download behavior depend on the platform and application requirements.

# 🗁 Multipart Form Data

Multipart requests allow multiple data types to be sent in a single HTTP request.

Example:

```tsx
const formData = new FormData();

formData.append('name', 'Muhammad');
formData.append('email', 'user@example.com');

formData.append('avatar', {
  uri: imageUri,
  name: 'avatar.jpg',
  type: 'image/jpeg'
} as any);

const response = await fetch(
  'https://api.example.com/profile',
  {
    method: 'POST',
    body: formData
  }
);
```

Multipart requests are commonly used for profile forms containing both text fields and uploaded files.

# 🗁 GraphQL Networking

GraphQL is an API query language that allows clients to request specific data fields.

Unlike REST, GraphQL commonly uses a single endpoint for queries and mutations.

Example query:

```graphql
query GetUser {
  user(id: 10) {
    id
    name
    email
  }
}
```

A simple GraphQL request:

```tsx
async function getUser() {
  const response = await fetch(
    'https://api.example.com/graphql',
    {
      method: 'POST',

      headers: {
        'Content-Type': 'application/json'
      },

      body: JSON.stringify({
        query: `
          query GetUser {
            user(id: 10) {
              id
              name
              email
            }
          }
        `
      })
    }
  );

  if (!response.ok) {
    throw new Error('GraphQL request failed');
  }

  return response.json();
}
```

GraphQL can return HTTP 200 responses containing application-level errors in the `errors` field. Always inspect the GraphQL response structure.

# 🗁 WebSocket Communication

WebSockets provide persistent, bidirectional communication between clients and servers.

Unlike traditional HTTP request-response communication, WebSockets allow either side to send messages after the connection is established.

Common use cases:

* Chat applications.
* Live notifications.
* Real-time dashboards.
* Multiplayer games.
* Live collaboration.
* Streaming status updates.

Communication flow:

```mermaid
sequenceDiagram
    participant App as React Native App
    participant Server as WebSocket Server

    App->>Server: Connection Request
    Server-->>App: Connection Established
    App->>Server: Send Message
    Server-->>App: Receive Message
    Server-->>App: Push Update
    App->>Server: Send Another Message
    App->>Server: Close Connection
```

# 🗁 WebSocket API

React Native supports the JavaScript WebSocket API.

Example:

```tsx
const socket = new WebSocket(
  'wss://example.com/socket'
);

socket.onopen = () => {
  console.log('Connected');
};

socket.onmessage = event => {
  console.log('Message:', event.data);
};

socket.onerror = error => {
  console.error('WebSocket error:', error);
};

socket.onclose = event => {
  console.log('Disconnected:', event.code);
};
```

Send a message:

```tsx
socket.send(
  JSON.stringify({
    type: 'message',
    content: 'Hello Server'
  })
);
```

Close the connection:

```tsx
socket.close();
```

# 🗁 WebSocket Connection Management

Production WebSocket applications should implement:

* Connection state management.
* Reconnection strategies.
* Heartbeat or ping/pong handling.
* Authentication.
* Message validation.
* Duplicate message protection.
* Subscription cleanup.
* Offline behavior.
* Connection timeout handling.

Avoid unlimited reconnection loops. Use controlled exponential backoff and stop reconnecting when the connection is no longer needed.

# 🗁 Server-Sent Events

Server-Sent Events (SSE) provide a mechanism for servers to send event updates to clients over an HTTP connection.

Unlike WebSockets, SSE is primarily one-directional:

* Server to client.

Common use cases include:

* Live notifications.
* Progress updates.
* Streaming server responses.
* Monitoring dashboards.

SSE support and compatibility should be evaluated for the React Native runtime and networking library being used. Native EventSource support should not be assumed to be identical across all React Native versions and platforms.

# 🗁 Network Connectivity Monitoring

Applications should understand whether a device currently has network connectivity.

React Native core does not provide a complete cross-platform network connectivity monitoring API.

A commonly used library is NetInfo.

Install:

```bash
npm install @react-native-community/netinfo
```

For iOS projects, install CocoaPods dependencies after adding the package.

Example:

```tsx
import NetInfo from '@react-native-community/netinfo';

async function checkNetwork() {
  const state = await NetInfo.fetch();

  console.log('Connected:', state.isConnected);
  console.log('Internet reachable:', state.isInternetReachable);
  console.log('Connection type:', state.type);
}
```

Subscribe to connectivity changes:

```tsx
const unsubscribe = NetInfo.addEventListener(state => {
  console.log('Connection type:', state.type);
  console.log('Connected:', state.isConnected);
});

unsubscribe();
```

Connectivity status does not guarantee that a particular backend API is reachable.

# 🗁 Offline Support

Offline support allows applications to remain useful when internet access is unavailable.

Common strategies:

* Local data persistence.
* Request queues.
* Cached API responses.
* Background synchronization.
* Retry mechanisms.
* Conflict resolution.
* Offline indicators.

A typical offline-first architecture:

```mermaid
flowchart TD
    A["React Native Application"] --> B["Repository Layer"]
    B --> C["Local Database"]
    B --> D["Remote API"]
    D --> E["Backend Server"]
    C --> F["Cached Data"]
    G["Network Connectivity"] --> H["Synchronization Manager"]
    H --> C
    H --> D
```

A repository layer can decide whether to retrieve information from local storage or a remote server.

# 🗁 Request Retry Strategies

Temporary network failures may be recoverable.

A retry strategy attempts a failed operation again.

Common approaches:

* Fixed delay.
* Exponential backoff.
* Exponential backoff with jitter.
* Retry based on selected status codes.

Example exponential backoff:

```tsx
function delay(ms: number) {
  return new Promise(resolve => {
    setTimeout(resolve, ms);
  });
}

async function retryRequest<T>(
  operation: () => Promise<T>,
  maxRetries = 3
): Promise<T> {
  let lastError: unknown;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;

      if (attempt === maxRetries) {
        break;
      }

      const backoff = Math.min(
        1000 * 2 ** attempt,
        10000
      );

      const jitter = Math.random() * 300;

      await delay(backoff + jitter);
    }
  }

  throw lastError;
}
```

Do not blindly retry non-idempotent operations such as payments or order creation. Use server-supported idempotency keys and appropriate request semantics.

# 🗁 API Caching

Caching reduces unnecessary network requests and improves application responsiveness.

Common caching strategies:

* In-memory caching.
* Persistent local caching.
* HTTP caching.
* Query-library caching.
* Time-based expiration.
* Conditional requests.

Important HTTP caching headers:

| Header | Purpose |
|---|---|
| Cache-Control | Defines caching behavior |
| ETag | Identifies a resource version |
| Last-Modified | Indicates modification time |
| If-None-Match | Sends a conditional request using an ETag |
| If-Modified-Since | Sends a conditional request based on modification time |

An API response can use an ETag to avoid retransmitting unchanged content.

# 🗁 Request Deduplication

Request deduplication prevents multiple identical requests from running unnecessarily.

For example, multiple components may request the same user profile simultaneously.

A server-state library such as TanStack Query can deduplicate matching queries through shared query keys.

This reduces:

* Duplicate network traffic.
* Server workload.
* Unnecessary UI updates.
* Repeated data processing.

# 🗁 Debouncing API Requests

Debouncing delays an operation until the user stops triggering it for a specified period.

It is especially useful for search fields.

Example:

```tsx
import React, {
  useEffect,
  useState
} from 'react';

function SearchScreen() {
  const [search, setSearch] = useState('');
  const [results, setResults] = useState([]);

  useEffect(() => {
    if (!search.trim()) {
      setResults([]);
      return;
    }

    const timeout = setTimeout(async () => {
      try {
        const response = await fetch(
          `https://api.example.com/search?q=${encodeURIComponent(search)}`
        );

        if (!response.ok) {
          throw new Error('Search failed');
        }

        const data = await response.json();

        setResults(data);
      } catch (error) {
        console.error(error);
      }
    }, 400);

    return () => clearTimeout(timeout);
  }, [search]);

  return null;
}
```

For production search screens, combine debouncing with request cancellation to prevent older responses from replacing newer results.

# 🗁 Throttling API Requests

Throttling limits how frequently an operation can execute.

For example, an application may send a request at most once every 500 milliseconds while the user scrolls or changes a control.

Difference:

| Technique | Behavior |
|---|---|
| Debouncing | Runs after activity stops |
| Throttling | Limits execution frequency |

Use debouncing for search input and throttling for frequent events where periodic updates are required.

# 🗁 Network Security

Network communication must protect application data and user credentials.

Important practices:

* Use HTTPS for API communication.
* Validate server responses.
* Protect authentication tokens.
* Avoid transmitting sensitive data through URLs.
* Validate TLS certificates through the platform networking stack.
* Avoid trusting unverified network responses.
* Do not disable certificate validation.
* Apply appropriate server-side authorization.
* Protect against replay and request tampering where relevant.
* Avoid logging sensitive request or response data.

TLS certificate pinning may be appropriate for selected high-security applications, but it requires a certificate rotation and recovery strategy.

# 🗁 Android Network Configuration

Android applications require appropriate network permissions.

Typical manifest permission:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

For applications that need to inspect network connectivity:

```xml
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

Android blocks cleartext HTTP traffic by default for applications targeting modern Android versions unless explicitly configured otherwise.

Prefer HTTPS instead of enabling cleartext communication.

# 🗁 iOS Network Configuration

iOS uses App Transport Security (ATS) to enforce secure network communication policies.

By default, ATS requires secure connections for standard URL loading operations.

Application configuration can be customized through `Info.plist`, but exceptions should be limited to justified cases.

Prefer HTTPS endpoints with valid TLS configurations.

# 🗁 CORS and React Native

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls how browser-based JavaScript accesses resources from different origins.

React Native networking does not operate under the same browser-origin restrictions as a conventional web browser.

However:

* Backend authentication still applies.
* Server authorization remains necessary.
* API endpoint restrictions still apply.
* Native networking security requirements remain relevant.
* A web application using the same API may still encounter CORS restrictions.

Do not assume that changing React Native code can resolve a server-side CORS configuration problem in a browser application.

# 🗁 Environment Configuration

Different application environments should use different API base URLs.

Typical environments:

| Environment | Example |
|---|---|
| Development | `https://dev-api.example.com` |
| Staging | `https://staging-api.example.com` |
| Production | `https://api.example.com` |

Example configuration:

```tsx
export const API_CONFIG = {
  BASE_URL: 'https://dev-api.example.com',
  TIMEOUT: 10000
};
```

For larger projects, use environment-specific build configuration or an appropriate environment-variable library.

Environment variables bundled into a mobile application are not secret. Never place private API keys, database credentials, or server secrets in client-side configuration.

# 🗁 Local Development and API Access

A common problem occurs when the API server runs on a developer's computer while the React Native application runs on a separate device or emulator.

The address `localhost` refers to the device or runtime making the request, not automatically to the developer's computer.

Common configurations:

| Environment | Development API Host |
|---|---|
| Android Emulator | `10.0.2.2` for the standard Android Emulator |
| iOS Simulator | `localhost` can access the host Mac |
| Physical Android Device | Host machine's reachable LAN IP |
| Physical iOS Device | Host machine's reachable LAN IP |
| Production | Public API domain |

Example Android Emulator URL:

```text
http://10.0.2.2:8000/api
```

Physical devices must be able to reach the development server through the network.

# 🗁 Common Networking Problems

**Network request failed**

Possible causes:

* No connectivity.
* Incorrect API URL.
* DNS failure.
* TLS certificate problems.
* Server unavailable.
* Development server inaccessible.

**401 Unauthorized**

Possible causes:

* Missing access token.
* Expired token.
* Invalid credentials.
* Incorrect authentication header.

**403 Forbidden**

Possible causes:

* Insufficient permissions.
* Missing role authorization.
* Server-side access restrictions.

**404 Not Found**

Possible causes:

* Incorrect endpoint.
* Incorrect resource identifier.
* Wrong API version.
* Missing server route.

**500 Internal Server Error**

Possible causes:

* Backend application exception.
* Database failure.
* Invalid server configuration.
* Unexpected server-side input.

**Android works but iOS fails**

Possible causes:

* ATS restrictions.
* Different native dependencies.
* Platform-specific network configuration.
* Certificate compatibility issues.

**iOS works but Android fails**

Possible causes:

* Android manifest configuration.
* Cleartext traffic restrictions.
* Android-specific networking dependency problems.
* Emulator or device network configuration.

# 🗁 Networking Best Practices

* Centralize API communication.
* Use TypeScript interfaces for request and response data.
* Prefer HTTPS.
* Implement consistent error handling.
* Configure reasonable timeouts.
* Cancel unnecessary requests.
* Use appropriate retry policies.
* Avoid retrying unsafe operations without idempotency support.
* Cache frequently accessed data.
* Use pagination for large datasets.
* Debounce search requests.
* Monitor network connectivity.
* Protect authentication credentials.
* Avoid logging sensitive data.
* Handle offline scenarios.
* Separate API services from UI components.
* Test networking behavior on physical devices.
* Use request and response validation where appropriate.
* Monitor API performance and failures.

# 🗁 Practical Exercises

**Exercise 1: REST API Integration**

Create an application that retrieves users from a REST API.

Requirements:

* Fetch user data.
* Display a loading indicator.
* Handle errors.
* Display an empty state.
* Refresh the user list.

**Exercise 2: CRUD Application**

Create a simple product management application.

Requirements:

* Retrieve products.
* Create a product.
* Update product details.
* Delete a product.
* Handle API responses.

**Exercise 3: Authentication**

Build a login and registration workflow.

Requirements:

* Login form.
* Registration form.
* Access token handling.
* Secure refresh token storage.
* Protected API requests.
* Logout functionality.

**Exercise 4: Search with Debouncing**

Build a searchable product list.

Requirements:

* Search input.
* Debounced API requests.
* Request cancellation.
* Loading state.
* Empty results.
* Error handling.

**Exercise 5: File Upload**

Build a profile image upload feature.

Requirements:

* Select an image.
* Preview the image.
* Upload using multipart FormData.
* Display upload status.
* Handle upload errors.

**Exercise 6: Pagination**

Build a paginated data list.

Requirements:

* Page-based API requests.
* Load more functionality.
* Duplicate request prevention.
* Loading indicators.
* End-of-list detection.

**Exercise 7: Real-Time Chat**

Build a simple WebSocket-based chat application.

Requirements:

* Establish a WebSocket connection.
* Send messages.
* Receive messages.
* Display connection status.
* Reconnect after temporary disconnection.
* Clean up the connection.

**Exercise 8: Offline-First Application**

Build an application that can display previously retrieved data without an internet connection.

Requirements:

* Local persistence.
* Connectivity monitoring.
* Cached data.
* Synchronization after reconnection.
* Conflict handling.

# 🗁 Official Documentation and Resources

* [React Native Networking](https://reactnative.dev/docs/network)
* [React Native Fetch API](https://reactnative.dev/docs/network#using-fetch)
* [React Native WebSocket](https://reactnative.dev/docs/network#websocket-support)
* [MDN Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
* [Axios Documentation](https://axios-http.com/docs/intro)
* [TanStack Query Documentation](https://tanstack.com/query/latest/docs/framework/react/overview)
* [React Native NetInfo](https://github.com/react-native-netinfo/react-native-netinfo)
* [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
* [Expo FileSystem](https://docs.expo.dev/versions/latest/sdk/filesystem/)
* [GraphQL Documentation](https://graphql.org/learn/)
* [WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
* [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config)
* [Apple App Transport Security](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity)

# 🗁 Key Takeaways

* React Native supports HTTP communication through the Fetch API.
* Axios provides additional networking features and centralized configuration.
* REST and GraphQL are common API communication approaches.
* API clients separate networking logic from application components.
* Authentication commonly uses access tokens and refresh tokens.
* Secure storage is essential for protecting credentials.
* TanStack Query simplifies server-state management and caching.
* WebSockets enable bidirectional real-time communication.
* NetInfo provides network connectivity information.
* Offline-first architecture improves application resilience.
* Request cancellation, retries, pagination, and caching improve networking efficiency.
* HTTPS and appropriate authentication protect communication.
* Android and iOS have platform-specific networking requirements.
