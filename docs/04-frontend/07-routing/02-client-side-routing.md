# Client-Side Routing

Client-side routing is a navigation technique that allows a frontend application to display different pages or views without requesting an entirely new HTML document for every navigation.

Instead of asking the server to return a new document whenever the user clicks an internal link, the browser uses JavaScript to update the URL, match the requested route, and render the corresponding component.

Client-side routing is commonly used in Single Page Applications (SPAs) built with React, Vue, Angular, and other frontend frameworks.

# 🗁 What Is Client-Side Routing?

Client-side routing manages navigation inside the browser.

Consider an application with these routes:

```text
/
 /about
 /products
 /contact
```

When a user navigates from `/about` to `/products`, the application:

* Updates the browser URL.
* Identifies the matching route.
* Renders the corresponding page component.
* Preserves the existing application runtime.
* Avoids a full document reload.

The browser typically loads the main HTML document and JavaScript application once. Subsequent internal navigation is handled by the client-side router.

# 🗁 How Client-Side Routing Works

A typical client-side navigation flow:

```text
User clicks an internal navigation link
                 |
                 v
Router intercepts the navigation
                 |
                 v
Browser URL is updated
                 |
                 v
Router identifies the matching route
                 |
                 v
Required route component is rendered
                 |
                 v
Application displays the new view
```

For example:

```text
Current URL:
https://example.com/about

User clicks Products

New URL:
https://example.com/products

Displayed component:
<Products />
```

The application remains loaded throughout the navigation.

# 🗁 Client-Side Routing vs Traditional Navigation

Both approaches allow users to navigate between pages, but their execution differs.

| Feature | Client-side routing | Traditional navigation |
| --- | --- | --- |
| Navigation handling | Browser JavaScript | Server request |
| Full document reload | Usually no | Usually yes |
| URL updates | Router and History API | Browser navigation |
| Component state | Can persist | Usually reset with document reload |
| Initial application load | Often includes JavaScript application | Depends on server-rendered page |
| Server involvement | Still needed for data and resources | Needed for each document request |

### 🖆 Traditional Navigation Example

Using a normal anchor:

```html
<a href="/products">
  Products
</a>
```

The browser performs a document navigation to `/products`.

The server must return an appropriate document or response.

### 🖆 Client-Side Navigation Example

Using React Router:

```jsx
import { Link } from "react-router";

function Navigation() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/products">Products</Link>
      <Link to="/about">About</Link>
    </nav>
  );
}
```

React Router handles internal navigation without requiring a full document reload.

**Important:** A client-side router does not eliminate HTTP requests. It may still request APIs, route data, JavaScript chunks, images, and other resources.

# 🗁 The Browser History API

The browser History API allows JavaScript applications to interact with the browser's session history.

Client-side routers commonly use it to manage navigation.

### 🖆 history.pushState()

`pushState()` creates a new history entry and changes the current URL.

Syntax:

```javascript
history.pushState(
  state,
  unused,
  url
);
```

Example:

```javascript
history.pushState(
  {},
  "",
  "/products"
);
```

The browser URL changes to `/products`, and the previous entry remains available through the Back button.

### 🖆 history.replaceState()

`replaceState()` modifies the current history entry instead of creating a new one.

Example:

```javascript
history.replaceState(
  {},
  "",
  "/login"
);
```

This is useful when the current URL should be replaced without adding another Back-button destination.

### 🖆 history.back()

Navigates to the previous history entry.

```javascript
history.back();
```

### 🖆 history.forward()

Navigates to the next history entry.

```javascript
history.forward();
```

### 🖆 history.go()

Moves through session history by a specified number of entries.

```javascript
history.go(-2);
```

This moves backward two entries.

```javascript
history.go(1);
```

This moves forward one entry.

### 🖆 Important History API Behavior

Calling `pushState()` or `replaceState()` does not automatically:

* Reload the document.
* Dispatch a `popstate` event.
* Trigger a React component render.

The router must manage application state and rendering when these methods are used.

# 🗁 The Popstate Event

The `popstate` event is dispatched when the active session history entry changes through browser history traversal.

Common triggers include:

* Clicking the browser Back button.
* Clicking the browser Forward button.
* Calling `history.back()`.
* Calling `history.forward()`.
* Calling `history.go()` to traverse history.

Example:

```javascript
window.addEventListener(
  "popstate",
  () => {
    console.log(
      "Current path:",
      window.location.pathname
    );
  }
);
```

A simplified custom navigation system can listen for this event and update its current route.

However, `popstate` does not fire when calling `pushState()` or `replaceState()`.

# 🗁 Building a Simple Custom Router

Understanding a custom router helps explain how routing libraries work internally.

A basic router needs to:

* Track the current URL.
* Navigate without reloading the document.
* Listen for browser history changes.
* Render the appropriate content.

The following example demonstrates a simplified implementation.

### 🖆 Create a Navigation Function

```javascript
function navigate(path) {
  history.pushState(
    {},
    "",
    path
  );

  window.dispatchEvent(
    new PopStateEvent("popstate")
  );
}
```

This function:

* Adds a history entry.
* Changes the URL.
* Dispatches a custom event so the application can update.

The manually dispatched event is an implementation detail of this simple example, not normal browser behavior for `pushState()`.

### 🖆 Create a Route Component

```jsx
import {
  useEffect,
  useState
} from "react";

function Router() {
  const [path, setPath] = useState(
    window.location.pathname
  );

  useEffect(() => {
    function handleNavigation() {
      setPath(window.location.pathname);
    }

    window.addEventListener(
      "popstate",
      handleNavigation
    );

    return () => {
      window.removeEventListener(
        "popstate",
        handleNavigation
      );
    };
  }, []);

  if (path === "/") {
    return <h1>Home Page</h1>;
  }

  if (path === "/about") {
    return <h1>About Page</h1>;
  }

  if (path === "/products") {
    return <h1>Products Page</h1>;
  }

  return <h1>404 - Page Not Found</h1>;
}
```

### 🖆 Create Navigation Links

```jsx
function Navigation() {
  function handleClick(event, path) {
    event.preventDefault();

    navigate(path);
  }

  return (
    <nav>
      <a
        href="/"
        onClick={(event) =>
          handleClick(event, "/")
        }
      >
        Home
      </a>

      <a
        href="/about"
        onClick={(event) =>
          handleClick(event, "/about")
        }
      >
        About
      </a>

      <a
        href="/products"
        onClick={(event) =>
          handleClick(event, "/products")
        }
      >
        Products
      </a>
    </nav>
  );
}
```

This example demonstrates the basic idea, but a production router needs considerably more functionality, including route matching, nested layouts, query handling, navigation cancellation, scroll restoration, and error handling.

For real applications, use an established routing library.

# 🗁 React Router Client-Side Navigation

React Router provides navigation components and hooks that simplify client-side navigation.

For current React Router v7 declarative usage, install:

```bash
npm install react-router
```

### 🖆 BrowserRouter

`BrowserRouter` provides routing functionality using the browser History API.

```jsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route
          path="/"
          element={<Home />}
        />

        <Route
          path="/about"
          element={<About />}
        />

        <Route
          path="/products"
          element={<Products />}
        />
      </Routes>
    </BrowserRouter>
  );
}
```

The router tracks the current location and renders the matching route.

### 🖆 Link Component

`Link` provides client-side navigation between routes.

```jsx
import { Link } from "react-router";

function Navigation() {
  return (
    <nav>
      <Link to="/">Home</Link>

      <Link to="/about">About</Link>

      <Link to="/products">Products</Link>
    </nav>
  );
}
```

Unlike ordinary internal anchor navigation, `Link` allows React Router to handle the navigation without a full document reload.

It also renders an accessible HTML anchor element, preserving browser link behavior such as opening a destination in a new tab.

### 🖆 NavLink Component

`NavLink` is similar to `Link`, but it also exposes whether the link matches the current route.

This is useful for active navigation styling.

```jsx
import { NavLink } from "react-router";

function Navigation() {
  return (
    <nav>
      <NavLink
        to="/"
        end
        className={({ isActive }) =>
          isActive ? "active" : ""
        }
      >
        Home
      </NavLink>

      <NavLink
        to="/products"
        className={({ isActive }) =>
          isActive ? "active" : ""
        }
      >
        Products
      </NavLink>
    </nav>
  );
}
```

The `isActive` value indicates whether the link matches the current location.

The `end` prop requires the Home link to match the complete root path rather than also matching descendant paths.

### 🖆 useNavigate Hook

`useNavigate()` provides programmatic navigation.

It is useful when navigation should happen after an action.

Example:

```jsx
import { useNavigate } from "react-router";

function Login() {
  const navigate = useNavigate();

  function handleLogin() {
    // Perform authentication logic

    navigate("/dashboard");
  }

  return (
    <button onClick={handleLogin}>
      Login
    </button>
  );
}
```

You can also navigate backward or forward:

```jsx
navigate(-1);
```

```jsx
navigate(1);
```

Replace the current history entry:

```jsx
navigate("/login", {
  replace: true
});
```

Use `Link` or `NavLink` for ordinary navigation links. Use `useNavigate()` when navigation is triggered by application logic.

# 🗁 Client-Side Navigation and React Rendering

Client-side routing changes which route content is displayed.

React then renders the component tree associated with the matching route.

Example:

```jsx
function Home() {
  return <h1>Home Page</h1>;
}

function About() {
  return <h1>About Page</h1>;
}

function App() {
  return (
    <Routes>
      <Route
        path="/"
        element={<Home />}
      />

      <Route
        path="/about"
        element={<About />}
      />
    </Routes>
  );
}
```

When the location changes from `/` to `/about`, the router renders the `About` route.

### 🖆 Component State During Navigation

React component state can persist when the relevant component remains mounted.

However, when navigation causes a component to unmount, its local state is discarded.

Example:

```jsx
function ProductPage() {
  const [quantity, setQuantity] = useState(1);

  return (
    <div>
      <p>Quantity: {quantity}</p>

      <button
        onClick={() =>
          setQuantity(quantity + 1)
        }
      >
        Increase
      </button>
    </div>
  );
}
```

If navigation unmounts `ProductPage`, its local quantity state is lost.

To preserve state across route changes, consider:

* Shared parent components.
* React Context.
* A global state management solution.
* URL search parameters.
* Persistent storage when appropriate.

Do not store everything globally. Keep state as close as possible to the components that need it.

### 🖆 Layout Persistence

Shared layouts can remain mounted while nested route content changes.

For example:

```text
Application
└── DashboardLayout
    ├── Sidebar
    ├── Header
    └── Route Content
```

When the dashboard route changes, the sidebar and header can remain visible while the route content is replaced.

React Router supports this through nested routes and layout routes, which are covered in later routing topics.

# 🗁 Handling Query Parameters

Client-side applications frequently use query parameters to represent filters, sorting, pagination, and search state.

Example:

```text
/products?category=books&page=2
```

React Router provides `useSearchParams()`.

```jsx
import {
  useSearchParams
} from "react-router";

function Products() {
  const [
    searchParams,
    setSearchParams
  ] = useSearchParams();

  const category =
    searchParams.get("category");

  const page =
    searchParams.get("page") || "1";

  function changePage(nextPage) {
    setSearchParams({
      category: category || "",
      page: nextPage
    });
  }

  return (
    <div>
      <p>Category: {category}</p>
      <p>Page: {page}</p>

      <button
        onClick={() => changePage("2")}
      >
        Go to page 2
      </button>
    </div>
  );
}
```

Updating search parameters also updates the URL and participates in router navigation.

This makes filters and pagination shareable and compatible with browser history.

# 🗁 Handling Loading During Navigation

Some routes require data before the page can display meaningful content.

For example, opening a product page may require an API request.

A route can display loading feedback while the request is in progress.

```jsx
import { useEffect, useState } from "react";
import { useParams } from "react-router";

function ProductDetails() {
  const { productId } = useParams();

  const [product, setProduct] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadProduct() {
      try {
        setLoading(true);
        setError(null);

        const response = await fetch(
          `/api/products/${productId}`,
          {
            signal: controller.signal
          }
        );

        if (!response.ok) {
          throw new Error("Unable to load product");
        }

        const data = await response.json();

        setProduct(data);
      } catch (error) {
        if (error.name !== "AbortError") {
          setError(error.message);
        }
      } finally {
        if (!controller.signal.aborted) {
          setLoading(false);
        }
      }
    }

    loadProduct();

    return () => controller.abort();
  }, [productId]);

  if (loading) {
    return <p>Loading product...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  return (
    <h1>{product.name}</h1>
  );
}
```

This example demonstrates component-based data fetching.

For more advanced applications, React Router data routers provide route loaders, navigation states, and other data-management capabilities.

# 🗁 Direct Navigation and Server Configuration

Client-side routing introduces an important deployment requirement.

Consider this application:

```text
https://example.com/
https://example.com/about
https://example.com/products
```

When a user clicks an internal `Link`, the router handles navigation in the browser.

However, when someone directly opens:

```text
https://example.com/products
```

the browser sends an HTTP request to the server for `/products`.

The server must know how to handle that request.

For a typical SPA deployment, the server should serve the application's entry document for routes that belong to the frontend application.

### 🖆 SPA Fallback

A fallback configuration typically works like this:

```text
Incoming request: /products
           |
           v
Is this a real static file or API route?
           |
       +---+---+
       |       |
      Yes      No
       |       |
       v       v
Serve file   Serve index.html
                   |
                   v
             Client router starts
                   |
                   v
             Match /products
                   |
                   v
             Render Products
```

The exact configuration depends on the hosting platform or web server.

For example, an Nginx SPA configuration might contain:

```nginx
server {
    listen 80;

    server_name example.com;

    root /var/www/app;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

This is a basic SPA fallback example. Production configurations must also account for API endpoints, static assets, caching, and appropriate error handling.

**Important:** Do not blindly rewrite API requests or missing static assets to `index.html`. An API endpoint should return an appropriate API response, and missing files should normally return a real 404 response.

# 🗁 Scroll Restoration

When navigating between pages, applications need to decide what happens to the browser's scroll position.

Common behaviors include:

* Scroll to the top after navigation.
* Preserve the previous scroll position when returning to a page.
* Scroll to a specific section.
* Restore the position when using browser Back and Forward.

React Router provides `ScrollRestoration` for data-router applications.

Example:

```jsx
import {
  createBrowserRouter,
  RouterProvider,
  ScrollRestoration
} from "react-router";

function RootLayout() {
  return (
    <>
      <header>Application Header</header>

      <main>
        <Outlet />
      </main>

      <ScrollRestoration />
    </>
  );
}
```

`ScrollRestoration` should be used in the appropriate data-router layout context.

For simpler applications, scroll behavior can also be implemented using route-change effects and browser scrolling APIs.

# 🗁 Client-Side Routing Performance

Client-side navigation can make an application feel faster, but it does not automatically guarantee good performance.

### 🖆 Code Splitting

Code splitting divides application JavaScript into smaller chunks.

Instead of loading every route's code immediately, the application can load some components only when needed.

Example:

```jsx
import {
  lazy,
  Suspense
} from "react";

const Dashboard = lazy(
  () => import("./pages/Dashboard")
);

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Routes>
        <Route
          path="/dashboard"
          element={<Dashboard />}
        />
      </Routes>
    </Suspense>
  );
}
```

The dashboard module can be loaded when its lazy component is rendered.

### 🖆 Route Prefetching

Prefetching loads route-related resources before the user explicitly navigates to them.

Potential benefits include:

* Faster navigation.
* Reduced perceived loading time.
* Better user experience.

However, unnecessary prefetching can increase bandwidth usage and compete with more important requests.

Use prefetching selectively based on likely navigation behavior and the capabilities of the chosen router.

### 🖆 Avoid Unnecessary Re-Renders

Keep route components focused and avoid unnecessary global state updates.

Useful techniques include:

* Component composition.
* Local state where possible.
* Stable callback references when needed.
* Memoization when profiling demonstrates a benefit.
* Efficient data fetching and caching.

Do not introduce memoization everywhere without measuring its impact.

# 🗁 Client-Side Routing Security

Client-side routing controls what users see, but it does not establish security boundaries.

For example, hiding an administrative page from unauthorized users is not sufficient protection.

```jsx
if (!user.isAdmin) {
  return <Navigate to="/login" replace />;
}
```

This improves the user experience, but a user can still send requests directly to backend endpoints.

The backend must independently enforce:

* Authentication.
* Authorization.
* Resource ownership.
* Role and permission checks.
* Input validation.

Never rely exclusively on frontend route protection to secure sensitive data or operations.

# 🗁 Common Mistakes

* Using `window.location.href` for every internal navigation, causing unnecessary document reloads.
* Calling `history.pushState()` without updating application rendering.
* Expecting `pushState()` to dispatch `popstate`.
* Forgetting to clean up event listeners in custom routing implementations.
* Ignoring browser Back and Forward behavior.
* Failing to configure SPA fallback on the production server.
* Replacing every anchor with a custom clickable element and losing native link accessibility.
* Storing shareable filters only in component state.
* Fetching route data without handling loading and error states.
* Assuming frontend navigation restrictions provide backend security.
* Prefetching every route without considering bandwidth and performance.

# 🗁 Best Practices

* Use an established routing library for production applications.
* Use `Link` and `NavLink` for ordinary internal navigation.
* Use `useNavigate()` for navigation triggered by application logic.
* Keep URLs synchronized with shareable application state.
* Support browser Back and Forward navigation.
* Configure server fallback behavior for SPA routes.
* Handle loading, error, and not-found states.
* Use code splitting for large route components where beneficial.
* Preserve shared layouts where appropriate.
* Clean up subscriptions and event listeners.
* Enforce security on the backend.
* Test navigation in both development and production environments.

# 🗁 Practical Exercises

**Exercise: Build a multi-page SPA**

Create a React application with:

* Home page.
* About page.
* Products page.
* Contact page.
* Not-found page.

Use `BrowserRouter`, `Routes`, and `Route`.

**Exercise: Implement navigation**

Create a navigation bar using:

* `Link`.
* `NavLink`.
* Active route styling.

Verify that internal navigation does not reload the entire document.

**Exercise: Practice the History API**

Create a small JavaScript application that:

* Uses `pushState()` to add a route.
* Uses `replaceState()` to replace a route.
* Listens for `popstate`.
* Supports browser Back and Forward navigation.

Observe which operations trigger `popstate`.

**Exercise: Implement URL-based filters**

Build a product listing with:

* Category filtering.
* Search.
* Sorting.
* Pagination.

Store these values in query parameters so users can share the current listing URL.

**Exercise: Configure SPA deployment**

Deploy a basic React SPA and verify:

* Internal navigation works.
* Direct navigation to `/products` works.
* Refreshing `/products` works.
* Unknown application routes display a not-found page.
* API requests are not incorrectly rewritten to the SPA entry document.

# 🗁 Key Takeaways

* Client-side routing manages navigation inside the browser.
* It changes application views without requiring a full document reload.
* The History API provides browser history manipulation.
* `pushState()` adds a history entry, while `replaceState()` modifies the current entry.
* `popstate` handles browser history traversal.
* React Router provides `BrowserRouter`, `Link`, `NavLink`, and `useNavigate()`.
* Route components can load data and manage navigation-related UI states.
* Direct navigation requires appropriate server configuration for SPAs.
* Code splitting and selective prefetching can improve navigation performance.
* Frontend route protection is not a replacement for backend authorization.

Client-side routing is a fundamental part of modern frontend architecture. Understanding its interaction with browser history, React rendering, server configuration, and application state makes it possible to build reliable navigation systems.
