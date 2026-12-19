# Dynamic Routes

Dynamic routing allows an application to handle URLs containing variable path segments.

Instead of creating a separate route for every resource, developers define a route pattern that matches multiple URLs and extracts the changing values as parameters.

For example, an e-commerce application may have thousands of products:

```text
/products/101
/products/102
/products/103
/products/104
```

Creating a separate route for every product would be impractical.

A dynamic route solves this problem:

```text
/products/:productId
```

The `productId` parameter identifies which product the application should display.

Dynamic routing is essential for applications that work with users, products, articles, categories, orders, and other resources.

# 🗁 What Are Dynamic Routes?

A dynamic route is a route whose path contains one or more variable segments.

Static route:

```text
/about
/contact
/products
```

Dynamic route:

```text
/products/:productId
/users/:userId
/articles/:slug
/orders/:orderId
```

The variable segments are populated from the URL when the route matches.

For example:

| URL | Route pattern | Parameter |
| --- | --- | --- |
| `/products/101` | `/products/:productId` | `productId = 101` |
| `/products/205` | `/products/:productId` | `productId = 205` |
| `/users/42` | `/users/:userId` | `userId = 42` |
| `/articles/react-routing` | `/articles/:slug` | `slug = react-routing` |

The same route component can render different content depending on the extracted parameter.

# 🗁 Why Dynamic Routes Are Important

Dynamic routes make applications scalable and maintainable.

Without dynamic routing, developers might create routes like:

```jsx
<Route
  path="/products/101"
  element={<Product101 />}
/>

<Route
  path="/products/102"
  element={<Product102 />}
/>

<Route
  path="/products/103"
  element={<Product103 />}
/>
```

This approach becomes difficult to maintain as the number of resources increases.

With dynamic routing:

```jsx
<Route
  path="/products/:productId"
  element={<ProductDetails />}
/>
```

One route handles every matching product URL.

Benefits include:

* Reusable page components.
* Scalable route configuration.
* Cleaner URL structures.
* Easier resource identification.
* Better separation between routing and data.
* Support for large collections of resources.

# 🗁 Dynamic Routes in React Router

React Router supports dynamic segments through route parameters.

For current React Router v7 declarative usage:

```bash
npm install react-router
```

### 🖆 Defining a Dynamic Route

Use a colon (`:`) before a parameter name.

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
          path="/products/:productId"
          element={<ProductDetails />}
        />
      </Routes>
    </BrowserRouter>
  );
}
```

The route:

```text
/products/:productId
```

matches URLs such as:

```text
/products/101
/products/205
/products/laptop
```

The parameter value is available to the route component.

### 🖆 Reading Parameters with useParams()

React Router provides the `useParams()` hook to access dynamic route parameters.

```jsx
import { useParams } from "react-router";

function ProductDetails() {
  const { productId } = useParams();

  return (
    <main>
      <h1>Product Details</h1>
      <p>Product ID: {productId}</p>
    </main>
  );
}
```

For the URL:

```text
/products/101
```

The result is:

```text
Product ID: 101
```

`useParams()` returns an object containing the matched route parameters.

Example:

```jsx
const params = useParams();

console.log(params);
```

Possible output:

```javascript
{
  productId: "101"
}
```

Route parameter values are strings. Convert them when your application requires another data type.

For example:

```javascript
const numericProductId = Number(productId);
```

Validate the conversion before using the value.

### 🖆 Multiple Dynamic Parameters

A route can contain multiple dynamic segments.

Example:

```jsx
<Route
  path="/users/:userId/orders/:orderId"
  element={<OrderDetails />}
/>
```

URL:

```text
/users/42/orders/9001
```

Component:

```jsx
import { useParams } from "react-router";

function OrderDetails() {
  const {
    userId,
    orderId
  } = useParams();

  return (
    <main>
      <h1>Order Details</h1>

      <p>User ID: {userId}</p>

      <p>Order ID: {orderId}</p>
    </main>
  );
}
```

Result:

```text
User ID: 42
Order ID: 9001
```

Multiple parameters are useful when a resource belongs to another resource.

Examples:

```text
/organizations/:organizationId/members/:memberId
/projects/:projectId/tasks/:taskId
/users/:userId/posts/:postId
```

# 🗁 Dynamic Route Parameters and Data Fetching

Dynamic parameters are commonly used to retrieve resource data from an API.

For example:

```text
/products/101
```

The application extracts `101` and requests:

```text
GET /api/products/101
```

The API returns the corresponding product.

### 🖆 Fetching Data with useEffect()

Example:

```jsx
import {
  useEffect,
  useState
} from "react";

import {
  useParams
} from "react-router";

function ProductDetails() {
  const { productId } = useParams();

  const [product, setProduct] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function fetchProduct() {
      try {
        setLoading(true);
        setError(null);
        setProduct(null);

        const response = await fetch(
          `/api/products/${encodeURIComponent(productId)}`,
          {
            signal: controller.signal
          }
        );

        if (!response.ok) {
          throw new Error("Failed to fetch product");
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

    fetchProduct();

    return () => {
      controller.abort();
    };
  }, [productId]);

  if (loading) {
    return <p>Loading product...</p>;
  }

  if (error) {
    return <p>{error}</p>;
  }

  if (!product) {
    return <p>Product not found.</p>;
  }

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <p>Price: {product.price}</p>
    </main>
  );
}
```

This component:

* Reads the product ID from the URL.
* Requests the corresponding product.
* Displays loading feedback.
* Handles request failures.
* Cancels outdated requests when the parameter changes or the component unmounts.
* Renders the retrieved product.

The API must still validate the identifier and determine whether the requested resource exists.

### 🖆 Handling Invalid Parameters

Dynamic route parameters are not automatically valid.

For example:

```text
/products/abc
```

If the application expects a numeric product ID, `abc` should be rejected or handled appropriately.

Example:

```jsx
import { useParams } from "react-router";

function ProductDetails() {
  const { productId } = useParams();

  const id = Number(productId);

  if (!Number.isInteger(id) || id <= 0) {
    return <h1>Invalid product ID</h1>;
  }

  return <h1>Product ID: {id}</h1>;
}
```

Parameter validation should be performed at the appropriate application boundary, and the backend must independently validate incoming identifiers.

# 🗁 Dynamic Routes vs Query Parameters

Path parameters and query parameters both provide dynamic URL values, but they serve different purposes.

| Feature | Path parameters | Query parameters |
| --- | --- | --- |
| Location | URL path | URL query string |
| Typical purpose | Identify a resource | Configure or filter a view |
| Example | `/products/101` | `/products?category=books` |
| Required or optional | Usually part of route matching | Usually optional |
| Common use | Product ID, user ID, slug | Search, filters, sorting |

Consider:

```text
/products/101?color=black&size=large
```

Here:

* `101` identifies the product.
* `color=black` specifies a selected color.
* `size=large` specifies a selected size.

React Router can read both:

```jsx
import {
  useParams,
  useSearchParams
} from "react-router";

function ProductDetails() {
  const { productId } = useParams();

  const [searchParams] = useSearchParams();

  const color = searchParams.get("color");
  const size = searchParams.get("size");

  return (
    <main>
      <h1>Product: {productId}</h1>
      <p>Color: {color}</p>
      <p>Size: {size}</p>
    </main>
  );
}
```

# 🗁 Dynamic Route Matching Patterns

Dynamic routing supports several useful URL patterns.

### 🖆 Single Dynamic Segment

A single dynamic segment represents one variable value.

```jsx
<Route
  path="/users/:userId"
  element={<UserProfile />}
/>
```

Matches:

```text
/users/10
/users/25
/users/john
```

### 🖆 Multiple Dynamic Segments

Multiple segments identify related resources.

```jsx
<Route
  path="/users/:userId/posts/:postId"
  element={<UserPost />}
/>
```

Matches:

```text
/users/10/posts/50
/users/25/posts/80
```

### 🖆 Optional Route Segments

React Router v7 supports optional segments using `?`.

Example:

```jsx
<Route
  path="/:lang?/products"
  element={<Products />}
/>
```

It can match:

```text
/products
/en/products
/bn/products
```

The language parameter may be absent.

Optional segments should be used carefully because overlapping route patterns can introduce ambiguity.

### 🖆 Splat or Catch-All Parameters

React Router supports splat routes using `*`.

Example:

```jsx
<Route
  path="/files/*"
  element={<FileBrowser />}
/>
```

This route can match:

```text
/files/documents/report.pdf
/files/images/profile/avatar.png
```

The `*` captures the remaining path segments.

Access it through `useParams()`:

```jsx
import { useParams } from "react-router";

function FileBrowser() {
  const { "*": filePath } = useParams();

  return (
    <p>Requested file: {filePath}</p>
  );
}
```

A splat route is useful for file browsers, nested resource paths, and catch-all route handling.

# 🗁 Dynamic Routes with Navigation

Dynamic routes are commonly combined with links generated from application data.

Consider a product list:

```jsx
const products = [
  {
    id: 101,
    name: "Laptop"
  },
  {
    id: 102,
    name: "Keyboard"
  },
  {
    id: 103,
    name: "Mouse"
  }
];
```

### 🖆 Generate Dynamic Links

```jsx
import { Link } from "react-router";

function ProductList() {
  return (
    <div>
      <h1>Products</h1>

      {products.map((product) => (
        <div key={product.id}>
          <h2>{product.name}</h2>

          <Link
            to={`/products/${product.id}`}
          >
            View Details
          </Link>
        </div>
      ))}
    </div>
  );
}
```

Each product generates a different destination:

```text
/products/101
/products/102
/products/103
```

All destinations use the same dynamic route:

```jsx
<Route
  path="/products/:productId"
  element={<ProductDetails />}
/>
```

This pattern is widely used in product catalogs, user directories, article lists, and dashboards.

# 🗁 Dynamic Routes with Slugs

A slug is a human-readable identifier used in a URL.

Instead of:

```text
/articles/101
```

An application might use:

```text
/articles/understanding-react-hooks
```

A dynamic route can match the slug:

```jsx
<Route
  path="/articles/:slug"
  element={<ArticleDetails />}
/>
```

Component:

```jsx
import { useParams } from "react-router";

function ArticleDetails() {
  const { slug } = useParams();

  return (
    <main>
      <h1>Article</h1>
      <p>Slug: {slug}</p>
    </main>
  );
}
```

The slug can then be used to retrieve the corresponding article:

```javascript
fetch(`/api/articles/${encodeURIComponent(slug)}`);
```

**Why use slugs?**

* More readable URLs.
* Easier identification of content.
* Better user experience.
* Useful for content-oriented applications.
* Can support descriptive URLs for search engines.

A slug is not a security mechanism. The backend should resolve it safely and verify that the requested content is accessible.

# 🗁 Dynamic Routes with Loaders

React Router data routers support loaders that retrieve data before rendering the corresponding route component.

This provides a centralized approach to route-level data fetching.

### 🖆 Define a Loader

```jsx
async function productLoader({ params }) {
  const response = await fetch(
    `/api/products/${encodeURIComponent(params.productId)}`
  );

  if (!response.ok) {
    throw new Response(
      "Product not found",
      { status: response.status }
    );
  }

  return response.json();
}
```

The loader receives route parameters through its `params` object.

### 🖆 Configure the Route

```jsx
import {
  createBrowserRouter,
  RouterProvider
} from "react-router";

const router = createBrowserRouter([
  {
    path: "/products/:productId",
    loader: productLoader,
    Component: ProductDetails
  }
]);

function App() {
  return <RouterProvider router={router} />;
}
```

### 🖆 Read Loader Data

```jsx
import {
  useLoaderData
} from "react-router";

function ProductDetails() {
  const product = useLoaderData();

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </main>
  );
}
```

With this approach:

* The router matches the dynamic route.
* The loader receives the route parameters.
* The loader retrieves the required data.
* The component receives the loader result through `useLoaderData()`.

Loaders are especially useful when multiple routes require predictable data-loading behavior.

# 🗁 Dynamic Routes in Next.js

Next.js uses folders with square-bracket names to define dynamic route segments.

Unlike React Router, routes are derived from the filesystem.

### 🖆 Single Dynamic Segment

Project structure:

```text
app/
└── products/
    └── [productId]/
        └── page.tsx
```

The route matches:

```text
/products/101
/products/102
/products/103
```

In modern Next.js App Router versions, `params` is asynchronous.

Example:

```tsx
type ProductPageProps = {
  params: Promise<{
    productId: string;
  }>;
};

export default async function ProductPage({
  params
}: ProductPageProps) {
  const { productId } = await params;

  return (
    <main>
      <h1>Product Details</h1>
      <p>Product ID: {productId}</p>
    </main>
  );
}
```

### 🖆 Multiple Dynamic Segments

Project structure:

```text
app/
└── users/
    └── [userId]/
        └── posts/
            └── [postId]/
                └── page.tsx
```

URL:

```text
/users/42/posts/100
```

Component:

```tsx
type PostPageProps = {
  params: Promise<{
    userId: string;
    postId: string;
  }>;
};

export default async function PostPage({
  params
}: PostPageProps) {
  const {
    userId,
    postId
  } = await params;

  return (
    <main>
      <h1>Post Details</h1>

      <p>User ID: {userId}</p>

      <p>Post ID: {postId}</p>
    </main>
  );
}
```

### 🖆 Catch-All Segments

Next.js supports catch-all dynamic segments using three dots.

Project structure:

```text
app/
└── documentation/
    └── [...slug]/
        └── page.tsx
```

Matches:

```text
/documentation/getting-started
/documentation/react/hooks
/documentation/react/hooks/use-state
```

The `slug` parameter is an array of path segments.

Example:

```tsx
type DocumentationPageProps = {
  params: Promise<{
    slug: string[];
  }>;
};

export default async function DocumentationPage({
  params
}: DocumentationPageProps) {
  const { slug } = await params;

  return (
    <main>
      <h1>Documentation</h1>

      <p>{slug.join(" / ")}</p>
    </main>
  );
}
```

### 🖆 Optional Catch-All Segments

Next.js supports optional catch-all segments using double brackets.

Project structure:

```text
app/
└── documentation/
    └── [[...slug]]/
        └── page.tsx
```

This can match:

```text
/documentation
/documentation/getting-started
/documentation/react/hooks
```

The `slug` parameter can be undefined when no additional segments are present.

Example:

```tsx
type DocumentationPageProps = {
  params: Promise<{
    slug?: string[];
  }>;
};

export default async function DocumentationPage({
  params
}: DocumentationPageProps) {
  const { slug } = await params;

  const currentPath = slug?.join("/") ?? "overview";

  return (
    <main>
      <h1>Documentation</h1>
      <p>{currentPath}</p>
    </main>
  );
}
```

# 🗁 Dynamic Routes and Resource Validation

A dynamic route parameter identifies a requested resource, but it does not guarantee that the resource exists or that the user is allowed to access it.

Consider:

```text
/products/999999
```

The route may match successfully even if the product does not exist.

A complete resource retrieval process should consider:

* Parameter format validation.
* Resource existence.
* Authentication requirements.
* Authorization rules.
* Resource ownership.
* Appropriate error responses.

For example, a product API might return:

```json
{
  "id": 101,
  "name": "Laptop",
  "price": 1200
}
```

For an unknown product, it should return an appropriate `404 Not Found` response.

For an authenticated resource that the user cannot access, the backend should enforce the appropriate authorization policy.

# 🗁 Common Mistakes

* Creating separate routes for individual resources instead of using dynamic parameters.
* Forgetting that route parameters are strings.
* Assuming a matching route guarantees that the requested resource exists.
* Failing to validate parameter formats.
* Confusing path parameters with query parameters.
* Using inconsistent parameter names.
* Building URLs with unescaped user-controlled values.
* Ignoring loading and error states during data fetching.
* Failing to cancel outdated requests when route parameters change.
* Assuming frontend parameter validation protects backend endpoints.
* Using catch-all routes without understanding their matching behavior.
* Forgetting to handle missing resources with appropriate not-found behavior.

# 🗁 Best Practices

* Use descriptive parameter names such as `productId`, `userId`, and `slug`.
* Use dynamic routes for reusable resource pages.
* Use path parameters for resource identity.
* Use query parameters for optional filters and presentation state.
* Validate parameters before using them.
* Encode dynamic URL values when constructing URLs.
* Handle missing resources explicitly.
* Provide loading and error states.
* Use route loaders when route-level data fetching benefits from centralized management.
* Keep backend validation and authorization independent of frontend routing.
* Use human-readable slugs where they improve the URL structure.
* Keep dynamic route patterns predictable and consistent.

# 🗁 Practical Exercises

**Exercise: Create a product details route**

Create a React application with:

* Product listing.
* Dynamic product details route.
* `useParams()` for reading product IDs.
* Product data retrieval.
* Loading and error states.
* A not-found state for missing products.

Example URLs:

```text
/products/101
/products/102
/products/103
```

**Exercise: Implement multiple parameters**

Create a route:

```text
/users/:userId/orders/:orderId
```

Display both parameters in the component.

Test:

```text
/users/10/orders/500
/users/20/orders/700
```

**Exercise: Build a slug-based article system**

Create an article listing with URLs such as:

```text
/articles/understanding-react
/articles/react-component-patterns
/articles/client-side-routing
```

Implement a dynamic route that retrieves the correct article using its slug.

**Exercise: Implement query and path parameters together**

Create a product details page that supports:

```text
/products/101?color=black&size=large
```

Display:

* Product ID.
* Selected color.
* Selected size.

**Exercise: Practice Next.js dynamic routes**

Create this structure:

```text
app/
└── users/
    └── [userId]/
        └── posts/
            └── [postId]/
                └── page.tsx
```

Extract and display both route parameters using asynchronous `params`.

# 🗁 Key Takeaways

* Dynamic routes handle URLs containing variable path segments.
* A colon-prefixed segment defines a dynamic parameter in React Router.
* `useParams()` retrieves matched route parameters.
* Route parameters are strings and may require validation or conversion.
* Multiple parameters can identify related resources.
* Optional and catch-all patterns support more flexible URL structures.
* Dynamic routes commonly drive API requests and resource retrieval.
* Slugs provide human-readable resource URLs.
* React Router loaders support centralized route-level data fetching.
* Next.js uses `[param]`, `[...param]`, and `[[...param]]` filesystem conventions.
* A matching route does not guarantee that a resource exists or is accessible.
* Backend validation and authorization remain essential.

Dynamic routes make frontend applications scalable by allowing a small number of reusable route definitions to handle large collections of resources.
