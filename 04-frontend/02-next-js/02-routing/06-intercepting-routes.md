# Next.js Intercepting Routes

Intercepting Routes are an advanced routing feature of the Next.js App Router that allow an application to display a route within the context of another route.

They are particularly useful for building modal-based navigation experiences.

For example, imagine an application displaying a list of products:

* A user visits `/products`.
* They click a product.
* Instead of navigating to a completely separate page, the product details appear in a modal.
* The URL changes to `/products/123`.
* If the user refreshes the page or opens `/products/123` directly, the full product details page appears.

This provides two different visual experiences for the same URL, depending on how the user navigates.

# 🗁 What Are Intercepting Routes?

Normally, when a user navigates to another route, Next.js renders the destination page.

Intercepting Routes allow Next.js to intercept certain navigation requests and render the destination route within the current layout context.

This is useful when the destination should appear as an overlay rather than replacing the entire page.

Common examples include:

* Product detail modals.
* Image preview dialogs.
* Photo galleries.
* Login dialogs.
* Profile previews.
* Quick-view interfaces.

The important concept is that the destination still has its own URL and can also be rendered as a complete page.

# 🗁 Understanding Intercepting Route Conventions

Next.js uses special folder names to define Intercepting Routes.

| Convention | Meaning |
| --- | --- |
| `(.)` | Intercept a route at the same level |
| `(..)` | Intercept a route one level above |
| `(..)(..)` | Intercept a route two levels above |
| `(...)` | Intercept a route from the root of the `app` directory |

These conventions describe route hierarchy, not ordinary filesystem navigation.

**Important:** The number of `..` segments refers to route segments, not simply the number of physical folders.

For example, Parallel Route slots such as `@modal` do not count as route segments when calculating the interception level.

# 🗁 Understanding the (.) Convention

The `(.)` convention intercepts a route at the same route-segment level.

Consider this structure:

```text
app/
└── feed/
    ├── page.tsx
    └── (.)photo/
        └── [id]/
            └── page.tsx
```

Here:

* `/feed` is the current route.
* `photo/[id]` is intercepted at the same route level.
* The intercepted page can appear as a modal over the feed.

The destination URL is:

```text
/feed/photo/123
```

The `(.)photo` folder is a routing convention. It does not appear in the URL.

# 🗁 Understanding the (..) Convention

The `(..)` convention intercepts a route one level above the current route.

Consider:

```text
app/
└── products/
    ├── page.tsx
    ├── [id]/
    │   └── page.tsx
    └── @modal/
        └── (..)products/
            └── [id]/
                └── page.tsx
```

The `@modal` slot belongs to the `products` layout.

The intercepted route targets the product detail route at the appropriate route level.

However, this particular example is unnecessarily complex because the target route is already within the `products` hierarchy.

A more useful example of `(..)` is when a route nested under one section intercepts a sibling route:

```text
app/
└── feed/
    ├── page.tsx
    └── @modal/
        └── (..)photo/
            └── [id]/
                └── page.tsx
```

Here:

* The `@modal` slot is attached to the `feed` layout.
* `(..)photo` targets the `photo` route one level above the slot's current route context.
* The modal can display a photo while the feed remains visible.

The destination URL is:

```text
/photo/123
```

# 🗁 Understanding the (..)(..) Convention

The `(..)(..)` convention intercepts a route two route segments above the current location.

Example:

```text
app/
└── section/
    ├── category/
    │   ├── products/
    │   │   └── page.tsx
    │   └── @modal/
    │       └── (..)(..)photo/
    │           └── [id]/
    │               └── page.tsx
    └── photo/
        └── [id]/
            └── page.tsx
```

This convention is useful when the destination route is two route segments above the current route context.

# 🗁 Understanding the (...) Convention

The `(...)` convention intercepts a route from the root of the `app` directory.

Example:

```text
app/
├── photo/
│   └── [id]/
│       └── page.tsx
│
└── feed/
    ├── page.tsx
    └── @modal/
        └── (... )photo/
            └── [id]/
                └── page.tsx
```

The intended intercepted destination is `/photo/[id]`.

The root convention is useful when intercepting routes located elsewhere in the application.

Use the exact folder name without the space:

```text
(...)photo/
```

# 🗁 How Intercepting Routes Work

Intercepting Routes work together with Next.js client-side navigation.

There are two important navigation scenarios.

**Soft navigation**

Soft navigation happens when users navigate through Next.js client-side navigation.

For example:

```tsx
import Link from "next/link";

export default function ProductCard() {
  return (
    <Link href="/products/123">
      View Product
    </Link>
  );
}
```

When the route is configured for interception:

* Next.js recognizes the matching Intercepting Route.
* The current page remains visible.
* The intercepted destination renders within the configured layout or modal slot.
* The browser URL changes to the destination URL.

**Hard navigation**

Hard navigation happens when users:

* Refresh the browser.
* Open a URL directly.
* Visit a link from an external website.
* Open the destination in a new browser tab.

During hard navigation, Next.js renders the actual destination route instead of relying on the intercepted modal experience.

This is important because the same URL must work independently.

# 🗁 Building a Product Modal

Let's build a practical product browsing experience.

Our requirements:

* Display a list of products.
* Open product details in a modal when a user clicks a product.
* Change the browser URL to the selected product URL.
* Render a full product page when the URL is opened directly.

**Project structure:**

```text
app/
└── products/
    ├── layout.tsx
    ├── page.tsx
    │
    ├── [id]/
    │   └── page.tsx
    │
    └── @modal/
        ├── default.tsx
        └── (.)[id]/
            └── page.tsx
```

The important parts are:

* `products/page.tsx` displays the product list.
* `products/[id]/page.tsx` displays the complete product page.
* `products/@modal/(.)[id]/page.tsx` intercepts product navigation.
* `products/@modal/default.tsx` provides a fallback for the modal slot.

**Step 1: Create the products layout**

```tsx
// app/products/layout.tsx

import type { ReactNode } from "react";

interface ProductsLayoutProps {
  children: ReactNode;
  modal: ReactNode;
}

export default function ProductsLayout({
  children,
  modal,
}: ProductsLayoutProps) {
  return (
    <>
      {children}
      {modal}
    </>
  );
}
```

The `@modal` folder creates a named slot.

Next.js passes its content to the layout through the `modal` prop.

**Step 2: Create the product listing**

```tsx
// app/products/page.tsx

import Link from "next/link";

const products = [
  {
    id: "101",
    name: "Mechanical Keyboard",
  },
  {
    id: "102",
    name: "Wireless Mouse",
  },
  {
    id: "103",
    name: "Monitor",
  },
];

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      <div>
        {products.map((product) => (
          <article key={product.id}>
            <h2>{product.name}</h2>

            <Link href={`/products/${product.id}`}>
              View Details
            </Link>
          </article>
        ))}
      </div>
    </main>
  );
}
```

**Step 3: Create the complete product page**

```tsx
// app/products/[id]/page.tsx

interface ProductPageProps {
  params: Promise<{
    id: string;
  }>;
}

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  return (
    <main>
      <h1>Product Details</h1>

      <p>Product ID: {id}</p>

      <p>
        This is the complete product details page.
      </p>
    </main>
  );
}
```

This page handles direct navigation and hard navigation.

**Step 4: Create the intercepted modal page**

```tsx
// app/products/@modal/(.)[id]/page.tsx

import ProductModal from "@/components/product-modal";

interface ProductModalPageProps {
  params: Promise<{
    id: string;
  }>;
}

export default async function ProductModalPage({
  params,
}: ProductModalPageProps) {
  const { id } = await params;

  return <ProductModal productId={id} />;
}
```

This page renders when navigation to a matching product route is intercepted.

**Step 5: Create the modal component**

```tsx
// components/product-modal.tsx

"use client";

import { useRouter } from "next/navigation";

interface ProductModalProps {
  productId: string;
}

export default function ProductModal({
  productId,
}: ProductModalProps) {
  const router = useRouter();

  return (
    <div
      className="fixed inset-0 z-50 flex items-center justify-center bg-black/50"
      onClick={() => router.back()}
    >
      <div
        className="w-full max-w-lg rounded-lg bg-white p-6"
        onClick={(event) => event.stopPropagation()}
      >
        <button
          type="button"
          onClick={() => router.back()}
          className="float-right"
        >
          Close
        </button>

        <h2>Product Details</h2>

        <p>Product ID: {productId}</p>

        <p>
          Product information appears inside this modal.
        </p>
      </div>
    </div>
  );
}
```

The modal uses `useRouter()` to return to the previous route when closed.

**Step 6: Create the modal fallback**

```tsx
// app/products/@modal/default.tsx

export default function ModalDefault() {
  return null;
}
```

This prevents an unmatched modal slot from requiring an unavailable active state during hard navigation.

# 🗁 Understanding the Navigation Flow

The product modal example behaves differently depending on navigation.

**Scenario: User clicks a product**

```text
/products
    |
    | Click product 101
    v
/products/101
    |
    | Intercepting Route matches
    v
Product modal appears
```

The product list remains visible behind the modal.

**Scenario: User opens the product URL directly**

```text
Browser opens /products/101
    |
    v
Hard navigation
    |
    v
/products/[id]/page.tsx
    |
    v
Full product details page
```

The complete product page appears instead of the modal.

# 🗁 Intercepting Routes with Parallel Routes

Intercepting Routes commonly use Parallel Routes to provide a dedicated modal slot.

The two features have different responsibilities:

* Parallel Routes provide the named slot.
* Intercepting Routes determine when another route should render inside that slot.

For example:

```text
app/
└── feed/
    ├── layout.tsx
    ├── page.tsx
    │
    ├── photo/
    │   └── [id]/
    │       └── page.tsx
    │
    └── @modal/
        ├── default.tsx
        └── (..)photo/
            └── [id]/
                └── page.tsx
```

The feed layout can render both the main feed and modal slot:

```tsx
// app/feed/layout.tsx

import type { ReactNode } from "react";

interface FeedLayoutProps {
  children: ReactNode;
  modal: ReactNode;
}

export default function FeedLayout({
  children,
  modal,
}: FeedLayoutProps) {
  return (
    <>
      {children}
      {modal}
    </>
  );
}
```

When users navigate from the feed to a photo, the photo can appear in the modal slot.

When users open the photo URL directly, the complete photo page is rendered.

# 🗁 Intercepting Routes vs Conditional Modal Rendering

You can build a modal using ordinary React state:

```tsx
"use client";

import { useState } from "react";

export default function ProductPage() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <main>
      <button onClick={() => setIsOpen(true)}>
        Open Product
      </button>

      {isOpen && (
        <div>
          Product modal content
        </div>
      )}
    </main>
  );
}
```

This is perfectly valid for simple interfaces.

However, a state-based modal does not automatically provide route-based behavior.

| Feature | React state modal | Intercepting Routes |
| --- | --- | --- |
| Modal visibility | Component state | Route navigation |
| URL changes | Not automatically | Yes |
| Browser history | Requires manual integration | Integrated with navigation |
| Direct URL access | Requires additional implementation | Supported through the actual route |
| Back/forward navigation | Requires manual integration | Works with route history |
| Full-page fallback | Requires additional implementation | Supported through the destination route |

Use ordinary state for simple local interactions.

Use Intercepting Routes when modal visibility should be connected to application navigation and browser history.

# 🗁 Closing a Modal Correctly

The `useRouter()` hook provides navigation methods.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function ModalActions() {
  const router = useRouter();

  return (
    <div>
      <button onClick={() => router.back()}>
        Go Back
      </button>

      <button onClick={() => router.push("/products")}>
        Products
      </button>
    </div>
  );
}
```

The methods have different purposes:

* `router.back()` navigates to the previous history entry.
* `router.push()` adds a new navigation entry.
* `router.replace()` replaces the current history entry.

For a modal opened from a product listing, `router.back()` usually provides the expected behavior.

If the user might enter the modal URL directly, consider providing a clear navigation fallback rather than assuming a meaningful previous history entry always exists.

# 🗁 Common Mistakes

**Using the wrong interception convention**

The interception level must match the route hierarchy.

**Confusing filesystem folders with route segments**

Route groups and Parallel Route slots do not count as ordinary URL segments when calculating interception levels.

**Forgetting the actual destination page**

The intercepted route is not a replacement for the real destination route.

Always implement the full-page route as well.

**Forgetting default.tsx**

An unmatched modal slot can cause hard-navigation problems without a fallback.

**Assuming every navigation opens a modal**

Intercepting Routes are primarily useful during matching client-side navigation. Direct navigation and refresh render the actual destination route.

**Using router.back() without considering entry history**

A modal opened directly may not have a useful previous application route.

**Ignoring accessibility**

A production modal should support:

* Appropriate dialog semantics.
* Keyboard navigation.
* Escape-key handling.
* Focus management.
* Focus restoration.
* Screen-reader announcements.

# 🗁 Practical Exercises

**Exercise: Product quick view**

Build a product listing where clicking a product opens its details in a modal.

**Exercise: Image gallery**

Create a photo gallery where clicking an image opens an intercepted image preview.

**Exercise: User profile preview**

Display user profile details in a modal while preserving the users listing.

**Exercise: Direct navigation**

Open each modal URL directly in a browser and verify that the full-page destination renders.

**Exercise: Browser history**

Test the browser back and forward buttons while opening and closing intercepted routes.

**Exercise: Combine routing features**

Build a dashboard or feed using Parallel Routes and Intercepting Routes together.

# 🗁 Key Takeaways

* Intercepting Routes allow one route to render within another route's layout context.
* They are commonly used for URL-driven modal experiences.
* Special conventions include `(.)`, `(..)`, `(..)(..)`, and `(...)`.
* Interception conventions are based on route-segment hierarchy.
* Parallel Routes commonly provide the modal slot.
* Soft navigation can render the intercepted version of a route.
* Hard navigation renders the actual destination page.
* The full destination route must still exist.
* `default.tsx` provides fallback content for unmatched slots.
* Intercepting Routes integrate modal navigation with browser history.
