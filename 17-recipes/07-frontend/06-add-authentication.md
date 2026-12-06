# Add Authentication

Authentication is the process of verifying the identity of a user before granting access to an application.

In a frontend application, authentication typically involves:

* User registration.
* User login.
* Credential submission to an authentication API.
* Access token or session management.
* Authentication state management.
* Protected routes.
* Logout functionality.
* Handling expired sessions.
* Communicating authentication status to the backend.

Authentication and authorization are different concepts:

| Concept | Purpose |
|---|---|
| Authentication | Determines who the user is |
| Authorization | Determines what the user is allowed to access |

This recipe demonstrates how to implement frontend authentication in a React application using a backend REST API.

# 🗁 Prerequisites

Before starting, ensure you have:

* A working React frontend project.
* A backend authentication API.
* Basic knowledge of React hooks and React Router.
* Understanding of HTTP requests and JSON responses.
* Familiarity with frontend environment configuration.

Example authentication API endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Retrieve the current user |
| POST | `/api/auth/logout` | End the authenticated session |
| POST | `/api/auth/refresh` | Refresh an access token |

The exact endpoints and response formats depend on the backend implementation.

# 🗁 Authentication Architecture

A typical authentication workflow involves the frontend, backend, and user database.

```mermaid
flowchart TD
    A["User"] --> B["React Frontend"]
    B --> C["Authentication API"]
    C --> D["Validate Credentials"]
    D --> E["User Database"]
    E --> D
    D --> F{"Credentials Valid?"}
    F -->|Yes| G["Create Session or Tokens"]
    F -->|No| H["Return Authentication Error"]
    G --> I["Return Authentication Result"]
    I --> B
    B --> J["Update Authentication State"]
    J --> K["Access Application"]
    H --> B
```

The backend is responsible for verifying credentials and enforcing authorization. The frontend manages the user interface and communicates authentication state.

# 🗁 Install Dependencies

Install React Router for route management:

```bash
npm install react-router-dom
```

If the project does not already have an API client, install Axios:

```bash
npm install axios
```

# 🗁 Configure the Authentication API

Create or update `.env.development`:

```env
VITE_API_BASE_URL=http://localhost:3000/api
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

For a cookie-based session, configure credential handling:

```javascript
const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  withCredentials: true,
  timeout: 10000,
  headers: {
    Accept: "application/json",
    "Content-Type": "application/json",
  },
});
```

The backend must also configure credentialed CORS requests for the frontend's trusted origin.

# 🗁 Create the Authentication Service

Create `src/services/authService.js`:

```javascript
import api from "./api";

const authService = {
  async register(userData) {
    const response = await api.post("/auth/register", userData);
    return response.data;
  },

  async login(credentials) {
    const response = await api.post("/auth/login", credentials);
    return response.data;
  },

  async getCurrentUser() {
    const response = await api.get("/auth/me");
    return response.data;
  },

  async logout() {
    const response = await api.post("/auth/logout");
    return response.data;
  },

  async refreshToken() {
    const response = await api.post("/auth/refresh");
    return response.data;
  },
};

export default authService;
```

The service separates authentication-related API operations from React components.

# 🗁 Understand Authentication Storage Strategies

Authentication credentials must be handled according to the application's security architecture.

Common approaches include:

| Storage strategy | Characteristics |
|---|---|
| HttpOnly cookie | JavaScript cannot directly read the cookie |
| Memory storage | Token exists only in application memory |
| Session storage | Data remains for the current browser tab session |
| Local storage | Data persists across browser sessions |

**HttpOnly cookies**

An HttpOnly cookie is configured by the backend and cannot be accessed through JavaScript.

Example backend response:

```http
Set-Cookie: session=opaque-session-id; HttpOnly; Secure; SameSite=Lax; Path=/
```

The browser manages the cookie automatically.

Advantages:

* JavaScript cannot directly read the cookie.
* Reduces exposure of session credentials through token theft via JavaScript.
* Supports server-managed session lifecycles.

Considerations:

* Requires appropriate CORS and credential configuration for cross-origin requests.
* Cookie-based authentication requires CSRF protection appropriate to the application architecture.
* `SameSite` settings must match the deployment requirements.

**Memory storage**

An access token can be stored in application memory.

```javascript
let accessToken = null;

export function setAccessToken(token) {
  accessToken = token;
}

export function getAccessToken() {
  return accessToken;
}

export function clearAccessToken() {
  accessToken = null;
}
```

Advantages:

* Token is not persisted in browser storage.
* Token disappears when the application context is destroyed.

Considerations:

* A page reload clears the token.
* Session restoration requires a refresh mechanism or another authentication strategy.

**Browser storage**

Local storage and session storage are accessible to JavaScript running on the same origin.

An injected script can potentially read stored tokens. For this reason, storing long-lived or highly privileged credentials in browser storage increases the impact of cross-site scripting vulnerabilities.

For applications using a backend-for-frontend architecture, HttpOnly session cookies are often a suitable approach.

# 🗁 Create the Authentication Context

React Context provides a shared authentication state across the component tree.

Create `src/context/AuthContext.jsx`:

```jsx
import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useMemo,
  useState,
} from "react";

import authService from "../services/authService";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  const checkAuth = useCallback(async () => {
    try {
      const currentUser = await authService.getCurrentUser();
      setUser(currentUser);
    } catch {
      setUser(null);
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    checkAuth();
  }, [checkAuth]);

  const login = useCallback(async (credentials) => {
    const result = await authService.login(credentials);

    if (result.user) {
      setUser(result.user);
    } else {
      await checkAuth();
    }

    return result;
  }, [checkAuth]);

  const register = useCallback(async (userData) => {
    return authService.register(userData);
  }, []);

  const logout = useCallback(async () => {
    try {
      await authService.logout();
    } finally {
      setUser(null);
    }
  }, []);

  const value = useMemo(
    () => ({
      user,
      loading,
      isAuthenticated: Boolean(user),
      login,
      register,
      logout,
      checkAuth,
    }),
    [user, loading, login, register, logout, checkAuth]
  );

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);

  if (!context) {
    throw new Error("useAuth must be used inside AuthProvider");
  }

  return context;
}
```

This implementation assumes that the backend manages an authenticated session or otherwise makes the current authentication available through `/auth/me`.

The `loading` state prevents protected routes from being evaluated before the initial authentication check completes.

# 🗁 Configure the Application Provider

Update `src/main.jsx`:

```jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";

import App from "./App";
import { AuthProvider } from "./context/AuthContext";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <BrowserRouter>
      <AuthProvider>
        <App />
      </AuthProvider>
    </BrowserRouter>
  </React.StrictMode>
);
```

The `AuthProvider` makes authentication state available to every component inside the application.

# 🗁 Create the Login Page

Create `src/pages/LoginPage.jsx`:

```jsx
import { useState } from "react";
import { Link, useLocation, useNavigate } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

function LoginPage() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();

  const [form, setForm] = useState({
    email: "",
    password: "",
  });

  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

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
      setError("");

      await login(form);

      const destination = location.state?.from || "/dashboard";

      navigate(destination, { replace: true });
    } catch (error) {
      setError(
        error.response?.data?.message ||
        "Invalid email or password."
      );
    } finally {
      setLoading(false);
    }
  }

  return (
    <main>
      <h1>Login</h1>

      <form onSubmit={handleSubmit}>
        <div>
          <label htmlFor="email">Email</label>

          <input
            id="email"
            name="email"
            type="email"
            value={form.email}
            onChange={handleChange}
            autoComplete="email"
            required
          />
        </div>

        <div>
          <label htmlFor="password">Password</label>

          <input
            id="password"
            name="password"
            type="password"
            value={form.password}
            onChange={handleChange}
            autoComplete="current-password"
            required
          />
        </div>

        {error && <p role="alert">{error}</p>}

        <button type="submit" disabled={loading}>
          {loading ? "Signing in..." : "Login"}
        </button>
      </form>

      <p>
        Don't have an account? <Link to="/register">Register</Link>
      </p>
    </main>
  );
}

export default LoginPage;
```

The page collects user credentials, sends them to the authentication service, and redirects the user after successful login.

# 🗁 Create the Registration Page

Create `src/pages/RegisterPage.jsx`:

```jsx
import { useState } from "react";
import { Link, useNavigate } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

function RegisterPage() {
  const { register } = useAuth();
  const navigate = useNavigate();

  const [form, setForm] = useState({
    name: "",
    email: "",
    password: "",
    confirmPassword: "",
  });

  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  function handleChange(event) {
    const { name, value } = event.target;

    setForm((previous) => ({
      ...previous,
      [name]: value,
    }));
  }

  async function handleSubmit(event) {
    event.preventDefault();

    if (form.password !== form.confirmPassword) {
      setError("Passwords do not match.");
      return;
    }

    try {
      setLoading(true);
      setError("");

      await register({
        name: form.name,
        email: form.email,
        password: form.password,
      });

      navigate("/login", { replace: true });
    } catch (error) {
      setError(
        error.response?.data?.message ||
        "Registration failed."
      );
    } finally {
      setLoading(false);
    }
  }

  return (
    <main>
      <h1>Create Account</h1>

      <form onSubmit={handleSubmit}>
        <input
          name="name"
          value={form.name}
          onChange={handleChange}
          placeholder="Full name"
          autoComplete="name"
          required
        />

        <input
          name="email"
          type="email"
          value={form.email}
          onChange={handleChange}
          placeholder="Email"
          autoComplete="email"
          required
        />

        <input
          name="password"
          type="password"
          value={form.password}
          onChange={handleChange}
          placeholder="Password"
          autoComplete="new-password"
          required
        />

        <input
          name="confirmPassword"
          type="password"
          value={form.confirmPassword}
          onChange={handleChange}
          placeholder="Confirm password"
          autoComplete="new-password"
          required
        />

        {error && <p role="alert">{error}</p>}

        <button type="submit" disabled={loading}>
          {loading ? "Creating account..." : "Register"}
        </button>
      </form>

      <p>
        Already have an account? <Link to="/login">Login</Link>
      </p>
    </main>
  );
}

export default RegisterPage;
```

The frontend performs a basic password confirmation check. The backend must enforce password policy, validate submitted information, and securely hash passwords.

# 🗁 Create a Protected Route

Protected routes restrict access to authenticated users.

Create `src/components/ProtectedRoute.jsx`:

```jsx
import { Navigate, Outlet, useLocation } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

function ProtectedRoute() {
  const { isAuthenticated, loading } = useAuth();
  const location = useLocation();

  if (loading) {
    return <p>Checking authentication...</p>;
  }

  if (!isAuthenticated) {
    return (
      <Navigate
        to="/login"
        state={{ from: location.pathname }}
        replace
      />
    );
  }

  return <Outlet />;
}

export default ProtectedRoute;
```

The `Outlet` renders the child route when the user is authenticated.

The frontend route guard improves navigation and user experience. The backend must independently enforce authorization on every protected API endpoint.

# 🗁 Create a Public Route

Some pages should be accessible only to unauthenticated users, such as login and registration.

Create `src/components/GuestRoute.jsx`:

```jsx
import { Navigate, Outlet } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

function GuestRoute() {
  const { isAuthenticated, loading } = useAuth();

  if (loading) {
    return <p>Loading...</p>;
  }

  if (isAuthenticated) {
    return <Navigate to="/dashboard" replace />;
  }

  return <Outlet />;
}

export default GuestRoute;
```

This prevents authenticated users from unnecessarily accessing guest-only pages.

# 🗁 Configure Application Routes

Create or update `src/App.jsx`:

```jsx
import { Route, Routes } from "react-router-dom";

import LoginPage from "./pages/LoginPage";
import RegisterPage from "./pages/RegisterPage";
import DashboardPage from "./pages/DashboardPage";

import ProtectedRoute from "./components/ProtectedRoute";
import GuestRoute from "./components/GuestRoute";

function NotFoundPage() {
  return <h1>404 - Page Not Found</h1>;
}

function App() {
  return (
    <Routes>
      <Route element={<GuestRoute />}>
        <Route path="/login" element={<LoginPage />} />
        <Route path="/register" element={<RegisterPage />} />
      </Route>

      <Route element={<ProtectedRoute />}>
        <Route path="/dashboard" element={<DashboardPage />} />
      </Route>

      <Route path="*" element={<NotFoundPage />} />
    </Routes>
  );
}

export default App;
```

Create a simple dashboard:

`src/pages/DashboardPage.jsx`

```jsx
import { useAuth } from "../context/AuthContext";

function DashboardPage() {
  const { user, logout } = useAuth();

  return (
    <main>
      <h1>Dashboard</h1>

      <p>Welcome, {user?.name || user?.email}!</p>

      <button onClick={logout}>
        Logout
      </button>
    </main>
  );
}

export default DashboardPage;
```

# 🗁 Implement Logout

Logout should terminate the backend session or invalidate the relevant refresh-token session.

The `logout` function in `AuthContext` already performs this operation:

```javascript
const logout = useCallback(async () => {
  try {
    await authService.logout();
  } finally {
    setUser(null);
  }
}, []);
```

The dashboard can redirect users after logout:

```jsx
import { useNavigate } from "react-router-dom";
import { useAuth } from "../context/AuthContext";

function LogoutButton() {
  const { logout } = useAuth();
  const navigate = useNavigate();

  async function handleLogout() {
    await logout();
    navigate("/login", { replace: true });
  }

  return (
    <button onClick={handleLogout}>
      Logout
    </button>
  );
}
```

In a production application, also handle logout API failures and session invalidation according to the backend's authentication design.

# 🗁 Handle Authentication State on Page Reload

React state is reset when a page is refreshed.

The authentication provider should restore the current session when the application starts.

The `AuthProvider` created earlier performs this operation:

```javascript
useEffect(() => {
  checkAuth();
}, [checkAuth]);
```

The backend endpoint:

```http
GET /api/auth/me
```

should return the current user when the session is valid.

For cookie-based authentication, the browser sends the applicable session cookie automatically when credentials are configured correctly.

For token-based authentication, use an appropriate refresh mechanism to obtain a new short-lived access token.

Do not treat the presence of a client-side user object as proof that the session is still valid. The backend remains the authority.

# 🗁 Handle Session Expiration

An authenticated session can expire while a user is using the application.

For an Axios-based API client, a response interceptor can detect unauthorized responses:

```javascript
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      console.error("Authentication session expired.");
    }

    return Promise.reject(error);
  }
);
```

A complete token-refresh implementation should:

* Refresh an expired access token using a valid refresh mechanism.
* Avoid sending multiple simultaneous refresh requests.
* Retry the original request only when appropriate.
* Prevent infinite refresh loops.
* Clear authentication state when refresh fails.
* Redirect the user to login when the session cannot be restored.

For cookie-based sessions, the backend may manage refresh behavior through the session cookie and refresh endpoint.

# 🗁 Authentication Flow

The following diagram describes a typical login and protected-route workflow.

```mermaid
sequenceDiagram
    actor User
    participant UI as React Frontend
    participant Auth as Auth Provider
    participant API as Backend API
    participant DB as User Database

    User->>UI: Submit login form
    UI->>Auth: login(credentials)
    Auth->>API: POST /auth/login
    API->>DB: Verify user credentials
    DB-->>API: User record
    API-->>Auth: Session or authentication result
    Auth-->>UI: Update authentication state
    UI-->>User: Navigate to dashboard
    User->>UI: Open protected page
    UI->>Auth: Check authentication state
    Auth-->>UI: Authenticated
    UI-->>User: Render protected page
```

# 🗁 Recommended Project Structure

A maintainable authentication implementation can use this structure:

```text
src/
├── components/
│   ├── GuestRoute.jsx
│   └── ProtectedRoute.jsx
├── context/
│   └── AuthContext.jsx
├── pages/
│   ├── DashboardPage.jsx
│   ├── LoginPage.jsx
│   └── RegisterPage.jsx
├── services/
│   ├── api.js
│   └── authService.js
├── App.jsx
└── main.jsx
```

| File | Responsibility |
|---|---|
| `AuthContext.jsx` | Maintains authentication state |
| `authService.js` | Handles authentication API requests |
| `api.js` | Configures the HTTP client |
| `LoginPage.jsx` | Handles user login |
| `RegisterPage.jsx` | Handles user registration |
| `ProtectedRoute.jsx` | Restricts authenticated application routes |
| `GuestRoute.jsx` | Restricts guest-only routes |
| `DashboardPage.jsx` | Displays authenticated user content |

# 🗁 Authentication Security Best Practices

* Always use HTTPS in production.
* Perform credential verification on the backend.
* Hash passwords securely on the server using a modern password-hashing algorithm.
* Never store plaintext passwords.
* Prefer secure HttpOnly cookies for session credentials when appropriate.
* Protect cookie-based authentication against CSRF.
* Configure cookie attributes such as `Secure`, `HttpOnly`, and `SameSite` appropriately.
* Keep access tokens short-lived when using token-based authentication.
* Implement refresh-token rotation and revocation where appropriate.
* Avoid storing long-lived sensitive credentials in local storage.
* Validate user input on both frontend and backend.
* Enforce authorization on backend endpoints.
* Do not rely on protected frontend routes as a security boundary.
* Avoid exposing authentication tokens in logs or error messages.
* Apply rate limiting to login and registration endpoints.
* Provide generic login failure messages where appropriate to reduce account enumeration.
* Implement account recovery and email verification where required.
* Use a suitable Content Security Policy to reduce the impact of cross-site scripting.

# 🗁 Troubleshooting

**Login succeeds but the dashboard redirects to login**

Check whether:

* The backend actually creates a valid session.
* The browser sends the session cookie.
* Axios uses `withCredentials: true` when required.
* The backend CORS configuration allows credentials.
* The `/auth/me` endpoint returns the current user.

**Authentication disappears after refreshing**

Check whether the session restoration request is implemented and whether the backend session remains valid.

**CORS error during login**

Verify the backend's allowed origin, credentials configuration, and cookie settings.

**401 Unauthorized**

Check whether the credentials are correct, the session has expired, or the backend rejected the authentication request.

**Protected route displays before authentication finishes**

Ensure the protected route checks the provider's `loading` state before evaluating authentication status.

**Logout does not terminate the session**

Verify that the backend invalidates the session or refresh token. Clearing frontend state alone does not terminate a server-managed session.

# 🗁 Verify the Authentication Implementation

Use this checklist to verify the frontend authentication workflow:

* [ ] Registration page is available.
* [ ] Login page is available.
* [ ] Login credentials are submitted to the backend.
* [ ] Authentication errors are displayed appropriately.
* [ ] Authentication state is shared through React Context.
* [ ] Initial session restoration is implemented.
* [ ] Protected routes restrict unauthenticated navigation.
* [ ] Guest routes redirect authenticated users.
* [ ] Dashboard displays the authenticated user.
* [ ] Logout terminates the backend session.
* [ ] Session expiration is handled.
* [ ] Authentication requests use HTTPS in production.
* [ ] Sensitive credentials are not exposed in frontend code.
* [ ] Backend authorization is enforced independently of frontend routes.

# 🗁 Useful References

* [React Documentation](https://react.dev/)
* [React Context](https://react.dev/reference/react/createContext)
* [React Router Documentation](https://reactrouter.com/)
* [Axios Documentation](https://axios-http.com/docs/intro)
* [MDN HTTP Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication)
* [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
* [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
