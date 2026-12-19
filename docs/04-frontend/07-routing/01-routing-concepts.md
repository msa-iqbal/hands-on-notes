# Routing Concepts

Routing is the mechanism that determines which page or view an application should display for a given URL.

In frontend applications, routing connects URLs to components, layouts, and application behavior. It allows users to navigate between different sections of an application while maintaining a consistent user experience.

A well-designed routing system makes an application easier to navigate, maintain, scale, and share.

# 🗁 What Is Routing?

Routing is the process of matching a URL to a particular view or page.

For example, consider an e-commerce application:

| URL | Page |
|---|---|
| `/` | Home |
| `/products` | Product listing |
| `/products/42` | Product details |
| `/cart` | Shopping cart |
| `/account/profile` | User profile |
| `/account/orders` | Order history |

When a user visits `/products/42`, the routing system identifies the matching route and displays the product details page.

A route generally consists of:

* **Path:** The URL pattern used to identify a page.
* **Component:** The UI displayed when the route matches.
* **Parameters:** Dynamic values extracted from the URL.
* **Nested routes:** Routes rendered inside parent layouts.
* **Guards or authorization checks:** Rules that control access to certain views.
* **Data requirements:** Information needed to render the page.

# 🗁 How Routing Works

A typical client-side routing process looks like this:

```text
User navigates to a URL
          |
          v
Browser updates the URL
          |
          v
Routing system receives location
          |
          v
Router matches the URL
          |
          v
Route configuration is evaluated
          |
          v
Matching component is rendered
          |
          v
User sees the requested page
```

For example, navigating to:

```text
https://example.com/products/42
```

The router may match this route:

```jsx
{
  path: "/products/:productId",
  element: <ProductDetails />
}
```

The router extracts `42` as the `productId` parameter and renders the `ProductDetails` component.

# 🗁 Types of Routing

Frontend applications commonly use several routing approaches.

### 🖆 Traditional Server-Side Routing

In traditional server-side routing, the browser requests a new document whenever the user navigates to another page.

Example:

```text
User clicks a link
        |
        v
Browser sends HTTP request
        |
        v
Server processes the request
        |
        v
Server returns a new HTML document
        |
        v
Browser loads the new page
```

Example URLs:

```text
/products
/products/42
/account
```

Each navigation generally involves a full document request.

**Characteristics:**

* The server determines which document to return.
* Navigation typically reloads the page.
* Each request can receive server-generated HTML.
* Common in traditional multi-page applications.
* Search engines can receive fully rendered HTML directly.

### 🖆 Client-Side Routing

Client-side routing allows a frontend application to change views without requesting an entirely new HTML document for every navigation.

A JavaScript router listens for navigation changes, matches the URL, and renders the appropriate component.

Example:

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
          path="/products"
          element={<Products />}
        />

        <Route
          path="/about"
          element={<About />}
        />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

**Characteristics:**

* Navigation does not normally reload the entire document.
* The router updates the browser URL.
* React renders the component associated with the matching route.
* Application state can remain available between navigations.
* The initial JavaScript application must be loaded before client-side routing can operate.

### 🖆 Hybrid Routing

Hybrid routing combines server-side and client-side rendering or navigation.

For example, a Next.js application can:

* Render a page on the server.
* Generate static HTML during the build.
* Hydrate interactive Client Components in the browser.
* Navigate between routes using client-side navigation.
* Fetch additional data when required.

Hybrid routing is common in modern React frameworks.

# 🗁 URL Structure

Understanding URL structure is essential for designing predictable routes.

Consider:

```text
https://example.com/products/42?color=black&size=large#reviews
```

Its components are:

| Part | Value | Purpose |
|---|---|---|
| Protocol | `https` | Communication protocol |
| Host | `example.com` | Domain name |
| Path | `/products/42` | Identifies the resource |
| Query string | `?color=black&size=large` | Additional parameters |
| Fragment | `#reviews` | Identifies a location within the document |

### 🖆 Route Path

A route path identifies a page or resource.

Examples:

```text
/
/about
/products
/products/42
/account/settings
```

Paths should be descriptive and consistent.

Recommended:

```text
/products
/products/42
/account/profile
```

Less desirable:

```text
/page1
/p
/product-details-page
/userprofiledata
```

### 🖆 Path Parameters

Path parameters represent dynamic values embedded in the URL.

Example:

```text
/products/42
/products/85
/products/120
```

A router can define a dynamic route:

```jsx
<Route
  path="/products/:productId"
  element={<ProductDetails />}
/>
```

The `:productId` segment is a dynamic parameter.

In React Router:

```jsx
import { useParams } from "react-router";

function ProductDetails() {
  const { productId } = useParams();

  return (
    <h1>
      Product ID: {productId}
    </h1>
  );
}
```

When the URL is `/products/42`, the result is:

```text
Product ID: 42
```

Path parameters are useful for identifying individual resources.

### 🖆 Query Parameters

Query parameters provide additional information through the URL.

Example:

```text
/products?category=electronics&sort=price
```

They are commonly used for:

* Search queries.
* Filtering.
* Sorting.
* Pagination.
* View preferences.
* Optional page configuration.

Use the browser's `URLSearchParams` API to read query parameters:

```javascript
const params = new URLSearchParams(
  window.location.search
);

const category = params.get("category");
const sort = params.get("sort");

console.log(category);
console.log(sort);
```

Output:

```text
electronics
price
```

Query parameters are particularly useful when application state should be shareable through a URL.

### 🖆 URL Fragments

A URL fragment identifies a location within a document.

Example:

```text
/documentation#installation
```

The fragment is:

```text
installation
```

You can access it using:

```javascript
const fragment = window.location.hash;

console.log(fragment);
```

Output:

```text
#installation
```

Fragments are useful for:

* Table-of-contents navigation.
* Section links.
* In-page navigation.
* Certain hash-based routing strategies.

The fragment is not sent to the server as part of the HTTP request.

# 🗁 Routing and Browser Navigation

The browser provides built-in APIs that frontend routers use to manage navigation.

### 🖆 History API

The History API allows JavaScript applications to manipulate the browser's session history.

Important methods:

| Method | Purpose |
|---|---|
| `history.pushState()` | Adds a new history entry |
| `history.replaceState()` | Replaces the current history entry |
| `history.back()` | Navigates to the previous entry |
| `history.forward()` | Navigates to the next entry |
| `history.go()` | Moves through session history |

Adding a new history entry:

```javascript
history.pushState(
  {},
  "",
  "/products"
);
```

Replacing the current entry:

```javascript
history.replaceState(
  {},
  "",
  "/login"
);
```

Moving backward:

```javascript
history.back();
```

**Important:** `pushState()` and `replaceState()` do not automatically trigger a React render or dispatch a `popstate` event. A routing library must coordinate URL changes with application state and rendering.

### 🖆 Popstate Event

The `popstate` event is dispatched when the active history entry changes through browser history traversal, such as clicking Back or Forward.

Example:

```javascript
window.addEventListener(
  "popstate",
  () => {
    console.log(window.location.pathname);
  }
);
```

This event is useful when implementing a custom router.

However, calling `history.pushState()` directly does not trigger this event.

A routing library handles these details so components stay synchronized with browser navigation.

### 🖆 BrowserRouter

`BrowserRouter` is a React Router component that uses the browser History API.

Example:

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
      </Routes>
    </BrowserRouter>
  );
}
```

It produces clean URLs:

```text
/
 /about
 /products
```

A production server must be configured to serve the SPA entry document for application routes when those routes are requested directly. Otherwise, refreshing `/about` may produce a server-side 404 even though client-side navigation works.

### 🖆 HashRouter

`HashRouter` uses the URL fragment to represent application routes.

Example:

```jsx
import {
  HashRouter,
  Routes,
  Route
} from "react-router";

function App() {
  return (
    <HashRouter>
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
    </HashRouter>
  );
}
```

The URLs look like:

```text
https://example.com/#/
/https://example.com/#/about
```

The actual URL for the second route is:

```text
https://example.com/#/about
```

**Advantages:**

* Routes are stored in the fragment.
* Server fallback configuration for individual application routes is generally unnecessary.
* Useful when hosting environments cannot be configured to support SPA fallback.

**Disadvantages:**

* URLs contain a hash.
* Route information is not part of the HTTP request path.
* It is generally less desirable for conventional SEO-oriented URLs.

# 🗁 Routing Libraries

A routing library provides reusable routing functionality without requiring developers to implement URL matching, browser history synchronization, and navigation manually.

### 🖆 React Router

React Router is a widely used routing library for React applications.

Installation for current React Router v7 declarative usage:

```bash
npm install react-router
```

Example:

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
          path="/products"
          element={<Products />}
        />

        <Route
          path="/contact"
          element={<Contact />}
        />
      </Routes>
    </BrowserRouter>
  );
}
```

For older React Router v6 projects, examples commonly use `react-router-dom` imports. Follow the installation and import conventions for the version used by your project.

### 🖆 Next.js Routing

Next.js provides a file-system-based routing system.

In the App Router, folders define URL segments and special files define route behavior.

Example:

```text
app/
├── page.tsx
├── about/
│   └── page.tsx
└── products/
    ├── page.tsx
    └── [productId]/
        └── page.tsx
```

This structure represents:

| File | URL |
|---|---|
| `app/page.tsx` | `/` |
| `app/about/page.tsx` | `/about` |
| `app/products/page.tsx` | `/products` |
| `app/products/[productId]/page.tsx` | `/products/:productId` |

Unlike React Router, Next.js does not require manually declaring every route in a central route configuration.

# 🗁 Route Matching

Route matching determines which route configuration corresponds to the current URL.

Consider:

```jsx
<Routes>
  <Route
    path="/"
    element={<Home />}
  />

  <Route
    path="/products"
    element={<Products />}
  />

  <Route
    path="/products/:productId"
    element={<ProductDetails />}
  />

  <Route
    path="*"
    element={<NotFound />}
  />
</Routes>
```

The router evaluates the current location and selects the appropriate route.

Examples:

| URL | Matching route |
|---|---|
| `/` | `/` |
| `/products` | `/products` |
| `/products/42` | `/products/:productId` |
| `/unknown` | `*` |

### 🖆 Static Routes

Static routes use fixed paths.

```jsx
<Route
  path="/about"
  element={<About />}
/>
```

The route matches:

```text
/about
```

Static routes are useful for pages with predictable URLs.

### 🖆 Dynamic Routes

Dynamic routes contain variable path segments.

```jsx
<Route
  path="/users/:userId"
  element={<UserProfile />}
/>
```

The route can match:

```text
/users/10
/users/25
/users/100
```

The parameter value identifies the requested user.

### 🖆 Wildcard Routes

Wildcard routes can match otherwise unmatched paths.

```jsx
<Route
  path="*"
  element={<NotFound />}
/>
```

They are commonly used to display a custom 404 page.

# 🗁 Route Design Principles

A good routing structure should be predictable, consistent, and easy to maintain.

### 🖆 Use Descriptive Paths

Prefer resource-oriented paths:

```text
/products
/products/42
/categories/electronics
/users/10/orders
```

Avoid unclear paths:

```text
/p1
/data
/x
```

### 🖆 Use Consistent Naming

Choose a consistent convention for route names.

For example:

```text
/products
/products/:productId
/orders
/orders/:orderId
```

Avoid mixing unrelated conventions:

```text
/product-list
/getOrder
/user_profile
```

### 🖆 Keep URLs Shareable

Use query parameters for state that should survive refreshes or be shared.

Example:

```text
/products?category=books&page=2&sort=price
```

This makes the current product listing state reproducible.

### 🖆 Separate Routing from Business Logic

Avoid putting complex business rules directly inside route definitions.

Prefer dedicated components, loaders, services, and authorization logic.

Example:

```jsx
function ProductRoute() {
  return <ProductDetails />;
}
```

The component can retrieve product data and manage its own presentation.

### 🖆 Support Not-Found Pages

Applications should handle invalid URLs gracefully.

Example:

```jsx
function NotFound() {
  return (
    <main>
      <h1>404 - Page Not Found</h1>
      <p>The requested page does not exist.</p>
    </main>
  );
}
```

# 🗁 Routing vs Server HTTP Routing

Frontend routing and server routing are related but serve different purposes.

| Feature | Frontend routing | Server routing |
|---|---|---|
| Runs in | Browser | Server |
| Main responsibility | Select UI views | Process HTTP requests |
| Typical output | React components | HTML, JSON, files, or other responses |
| Navigation | Often without full reload | Usually a new HTTP request |
| Example | `/products/42` displays a component | `GET /api/products/42` returns JSON |

Consider:

```text
/products/42
```

This may represent a frontend page.

Meanwhile:

```text
/api/products/42
```

may represent a backend API endpoint.

The frontend route displays the page, while the API route supplies its data.

# 🗁 Routing and SEO

Routing decisions influence how search engines discover and understand application pages.

Important considerations:

* Use meaningful, descriptive URLs.
* Provide unique page titles and metadata.
* Ensure important pages are discoverable through links.
* Avoid unnecessary duplicate URLs for the same content.
* Use appropriate canonical URLs when duplicate or alternate URLs exist.
* Ensure server-rendered or statically generated content is available where search indexing matters.
* Return appropriate HTTP status codes for missing resources.

Client-side routing alone does not guarantee that a page is search-engine friendly. Rendering strategy, metadata, server responses, and discoverability also matter.

# 🗁 Common Routing Mistakes

* Using ordinary anchor links for every internal SPA navigation when router links are appropriate.
* Forgetting server fallback configuration for `BrowserRouter`.
* Using query parameters for resource identity when a path parameter is more appropriate.
* Manually parsing query strings with fragile string operations.
* Building overly complex route configurations.
* Ignoring invalid or unknown URLs.
* Mixing frontend routes and backend API endpoints.
* Treating frontend route guards as security boundaries.
* Storing important shareable state only in component memory.
* Creating inconsistent URL naming conventions.

# 🗁 Best Practices

* Design URL structures before implementing routes.
* Use descriptive and predictable route paths.
* Use path parameters for resource identifiers.
* Use query parameters for filters, sorting, search, and pagination.
* Use router-provided navigation components and APIs.
* Keep route configuration readable and organized.
* Implement custom not-found pages.
* Handle browser Back and Forward navigation correctly.
* Configure production hosting for direct SPA route requests.
* Keep authentication and authorization enforcement on the server.
* Avoid unnecessary route complexity.
* Test direct navigation, refresh, and browser history behavior.

# 🗁 Practical Exercises

**Exercise: Design an e-commerce routing structure**

Design routes for an e-commerce application containing:

* Home page.
* Product listing.
* Product details.
* Category listing.
* Shopping cart.
* Checkout.
* User login.
* User profile.
* Order history.
* Not-found page.

Example route structure:

```text
/
 /products
 /products/:productId
 /categories/:categoryId
 /cart
 /checkout
 /login
 /account/profile
 /account/orders
 /404
```

**Exercise: Identify URL components**

Analyze this URL:

```text
https://shop.example.com/products/42?color=black&size=large#reviews
```

Identify:

* Protocol.
* Host.
* Path.
* Path parameter.
* Query parameters.
* Fragment.

**Exercise: Implement basic routing**

Create a React application with:

* `BrowserRouter`.
* Home route.
* About route.
* Products route.
* Dynamic product details route.
* Not-found route.
* Navigation links between pages.

**Exercise: Test browser navigation**

Verify that:

* Navigation updates the URL.
* Internal navigation does not trigger a full document reload.
* Browser Back works.
* Browser Forward works.
* Refreshing a nested route works in the production environment.
* Invalid routes display the not-found page.

# 🗁 Key Takeaways

* Routing maps URLs to application views.
* Traditional routing generally requests a new document for navigation.
* Client-side routing changes views without a full document reload.
* Hybrid routing combines server-side and client-side capabilities.
* Path parameters identify dynamic resources.
* Query parameters represent optional or shareable URL state.
* The History API enables browser history manipulation.
* `BrowserRouter` uses the browser History API.
* `HashRouter` stores route information in the URL fragment.
* React Router and Next.js provide different routing architectures.
* Frontend routing and backend HTTP routing have separate responsibilities.
* Frontend route protection does not replace server-side authorization.

Understanding these concepts provides the foundation for implementing client-side navigation, dynamic routes, nested layouts, protected routes, and scalable routing architectures.
