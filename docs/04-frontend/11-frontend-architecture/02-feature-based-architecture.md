# Feature-Based Architecture

Feature-based architecture is a frontend architectural approach that organizes application code around business features or capabilities rather than technical file types.

Instead of placing every component in one global `components/` directory, every hook in one global `hooks/` directory, and every service in one global `services/` directory, related code is grouped into feature modules.

For example, an e-commerce application might contain:

* Authentication.
* Products.
* Shopping cart.
* Orders.
* Payments.
* User accounts.

Each feature owns the components, hooks, services, types, and logic required to implement its functionality.

This approach is especially useful for medium-sized and large frontend applications.

# 🗁 Understanding Feature-Based Organization

Consider a frontend application organized by technical type:

```text
src/
├── components/
│   ├── LoginForm.tsx
│   ├── ProductCard.tsx
│   ├── CartItem.tsx
│   └── UserProfile.tsx
│
├── hooks/
│   ├── useAuth.ts
│   ├── useProducts.ts
│   └── useCart.ts
│
├── services/
│   ├── auth-service.ts
│   ├── product-service.ts
│   └── cart-service.ts
│
└── types/
    ├── auth.ts
    ├── product.ts
    └── cart.ts
```

This structure groups files by their technical responsibilities.

However, implementing or modifying the shopping cart may require navigating several unrelated directories.

A feature-based structure groups these files by functionality:

```text
src/
├── features/
│   ├── authentication/
│   │   ├── components/
│   │   │   └── LoginForm.tsx
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── services/
│   │   │   └── auth-service.ts
│   │   └── types/
│   │       └── auth.ts
│   │
│   ├── products/
│   │   ├── components/
│   │   │   └── ProductCard.tsx
│   │   ├── hooks/
│   │   │   └── useProducts.ts
│   │   ├── services/
│   │   │   └── product-service.ts
│   │   └── types/
│   │       └── product.ts
│   │
│   └── cart/
│       ├── components/
│       │   └── CartItem.tsx
│       ├── hooks/
│       │   └── useCart.ts
│       ├── services/
│       │   └── cart-service.ts
│       └── types/
│           └── cart.ts
│
└── shared/
    └── components/
```

Now, most shopping cart implementation details are located inside `features/cart/`.

This improves feature discoverability and makes ownership more explicit.

# 🗁 What Is a Feature Module?

A feature module is a cohesive unit of application functionality.

It contains the code necessary to implement a particular business capability.

For example, a product feature might contain:

```text
features/products/
├── components/
│   ├── ProductCard.tsx
│   ├── ProductList.tsx
│   └── ProductFilters.tsx
│
├── hooks/
│   └── useProducts.ts
│
├── services/
│   └── product-service.ts
│
├── types/
│   └── product.ts
│
├── utils/
│   └── product-filters.ts
│
└── index.ts
```

Its responsibilities may include:

* Displaying products.
* Filtering and sorting products.
* Retrieving product information.
* Managing product-related state.
* Defining product data types.
* Handling product-specific business rules.

A feature module should represent a meaningful application capability, not simply an arbitrary collection of files.

# 🗁 Feature Boundaries

Feature boundaries define which functionality belongs to a particular feature.

For example:

**Authentication**

* Login.
* Logout.
* Registration.
* Password recovery.
* Authentication state.

**Products**

* Product listing.
* Product details.
* Product filtering.
* Product search.

**Cart**

* Add item.
* Remove item.
* Update quantity.
* Calculate subtotal.
* Manage cart contents.

**Orders**

* Place order.
* View order history.
* Track order status.
* Cancel eligible orders.

Clear boundaries help prevent unrelated functionality from becoming tightly coupled.

For example, the cart feature may need product information, but it should not become responsible for implementing the entire product catalog.

# 🗁 Feature Ownership

Each feature should own its implementation details.

Consider:

```text
features/
├── users/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   └── types/
│
└── orders/
    ├── components/
    ├── hooks/
    ├── services/
    └── types/
```

The users feature owns user-related functionality.

The orders feature owns order-related functionality.

This does not mean features must be completely independent. They can communicate through clearly defined interfaces.

For example, the orders feature may use a shared user type or request user information through an established service.

The important principle is that one feature should not freely manipulate another feature's internal implementation.

# 🗁 Shared Modules

A feature-based application still needs shared functionality.

The `shared/` directory contains reusable code that is not owned by one particular feature.

Example:

```text
src/
├── features/
│   ├── users/
│   ├── products/
│   └── orders/
│
└── shared/
    ├── components/
    │   ├── Button.tsx
    │   ├── Modal.tsx
    │   └── Input.tsx
    │
    ├── hooks/
    │   └── useDebounce.ts
    │
    ├── utilities/
    │   ├── format-date.ts
    │   └── format-currency.ts
    │
    ├── types/
    │   └── pagination.ts
    │
    └── services/
        └── api-client.ts
```

Shared modules commonly contain:

* Generic UI components.
* Common hooks.
* General-purpose utilities.
* Common types.
* API infrastructure.
* Application-wide constants.

A useful principle is:

**Keep code inside its feature until multiple independent features genuinely need it.**

Do not prematurely move code into shared modules simply because it might be reused someday.

# 🗁 Feature-to-Feature Communication

Features sometimes depend on one another.

For example:

* Cart depends on product information.
* Orders depend on cart contents.
* User settings depend on authentication.
* Reviews depend on product and user information.

Dependencies should be explicit and controlled.

A simple dependency relationship might look like:

```text
Authentication
      │
      ▼
    Users

Products ──────► Cart
                   │
                   ▼
                 Orders
```

This diagram illustrates possible functional relationships, not a mandatory dependency direction.

A feature should consume another feature's public interface rather than reaching directly into its internal folders.

For example:

```text
features/
├── products/
│   ├── components/
│   ├── services/
│   ├── types/
│   └── index.ts
│
└── cart/
    ├── components/
    ├── services/
    └── hooks/
```

The products feature exposes selected functionality:

```ts
// features/products/index.ts

export type { Product } from "./types/product";
export { getProductById } from "./services/product-service";
```

The cart feature imports through the public interface:

```ts
import type { Product } from "../products";
import { getProductById } from "../products";
```

This makes the intended dependency more visible.

For larger applications, public interfaces can be enforced through package boundaries, lint rules, or dependency constraints.

# 🗁 Public APIs for Features

A feature's public API defines what other parts of the application are allowed to use.

For example:

```text
features/users/
├── components/
│   ├── UserCard.tsx
│   └── UserForm.tsx
│
├── hooks/
│   └── useUsers.ts
│
├── services/
│   └── user-service.ts
│
├── types/
│   └── user.ts
│
└── index.ts
```

The feature entry point:

```ts
// features/users/index.ts

export { UserCard } from "./components/UserCard";
export { useUsers } from "./hooks/useUsers";
export type { User } from "./types/user";
```

Other modules can import the exposed functionality:

```tsx
import {
  UserCard,
  useUsers,
  type User,
} from "@/features/users";
```

Internal implementation details remain private by convention.

This provides several advantages:

* Clear dependency boundaries.
* Easier refactoring.
* Reduced coupling.
* Better control over module exports.
* More understandable imports.

A barrel file alone does not enforce encapsulation. Developers must also avoid importing internal files through arbitrary relative paths.

# 🗁 Feature-Based State Management

State should generally be owned by the feature responsible for it.

For example:

| State | Typical owner |
| --- | --- |
| Product filters | Products feature |
| Cart items | Cart feature |
| Login status | Authentication feature |
| Order history | Orders feature |
| Modal visibility | Component or local UI state |
| Global theme | Application-level state |

Not all state needs a global state manager.

Use the narrowest appropriate scope:

* Component state for isolated UI behavior.
* Feature state for feature-specific behavior.
* Application state for genuinely cross-feature concerns.
* Server-state tools for remote data and caching.

Example feature hook:

```tsx
import { useState } from "react";

export function useCart() {
  const [items, setItems] = useState<string[]>([]);

  function addItem(productId: string) {
    setItems((current) => [
      ...current,
      productId,
    ]);
  }

  function removeItem(productId: string) {
    setItems((current) =>
      current.filter((id) => id !== productId)
    );
  }

  return {
    items,
    addItem,
    removeItem,
  };
}
```

The cart feature owns its cart behavior rather than distributing it across unrelated modules.

# 🗁 Practical Example: E-Commerce Application

Consider building an e-commerce frontend.

The application contains:

* Authentication.
* Product catalog.
* Shopping cart.
* Checkout.
* Orders.
* User profile.

A possible structure:

```text
src/
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   └── providers.tsx
│
├── features/
│   ├── authentication/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   │
│   ├── products/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   │
│   ├── cart/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   │
│   ├── checkout/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   │
│   ├── orders/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   │
│   └── profile/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       ├── types/
│       └── index.ts
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── utilities/
│   ├── services/
│   ├── types/
│   └── constants/
│
├── assets/
└── styles/
```

This structure provides a clear starting point for implementing each business capability.

A product-related change can usually be made within the products feature without searching through unrelated authentication or checkout implementation files.

# 🗁 Feature Modules in React

React components can be organized inside their owning feature.

Example:

```text
features/products/
├── components/
│   ├── ProductCard.tsx
│   └── ProductList.tsx
│
├── hooks/
│   └── useProducts.ts
│
├── types/
│   └── product.ts
│
└── index.ts
```

Product type:

```ts
// types/product.ts

export type Product = {
  id: string;
  name: string;
  price: number;
};
```

Product card:

```tsx
// components/ProductCard.tsx

import type { Product } from "../types/product";

type ProductCardProps = {
  product: Product;
};

export function ProductCard({
  product,
}: ProductCardProps) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>${product.price.toFixed(2)}</p>
    </article>
  );
}
```

Product list:

```tsx
// components/ProductList.tsx

import type { Product } from "../types/product";
import { ProductCard } from "./ProductCard";

type ProductListProps = {
  products: Product[];
};

export function ProductList({
  products,
}: ProductListProps) {
  return (
    <div>
      {products.map((product) => (
        <ProductCard
          key={product.id}
          product={product}
        />
      ))}
    </div>
  );
}
```

Feature entry point:

```ts
// index.ts

export { ProductCard } from "./components/ProductCard";
export { ProductList } from "./components/ProductList";
export type { Product } from "./types/product";
```

This keeps product-related implementation together and exposes selected functionality to the rest of the application.

# 🗁 Feature-Based Architecture in Next.js

Next.js App Router applications can also use feature-based organization.

The `app/` directory defines routes and framework-specific behavior, while `features/` organizes business functionality.

Example:

```text
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   │
│   ├── products/
│   │   ├── page.tsx
│   │   └── [id]/
│   │       └── page.tsx
│   │
│   └── cart/
│       └── page.tsx
│
├── features/
│   ├── products/
│   │   ├── components/
│   │   ├── services/
│   │   ├── types/
│   │   └── index.ts
│   │
│   └── cart/
│       ├── components/
│       ├── services/
│       ├── hooks/
│       └── index.ts
│
└── shared/
    ├── components/
    ├── utilities/
    └── types/
```

A route can compose feature components:

```tsx
// app/products/page.tsx

import { ProductList } from "@/features/products";

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>
      <ProductList />
    </main>
  );
}
```

The route remains responsible for route-level composition, while the feature owns product-specific functionality.

Remember that Server Components and Client Components have different execution environments. A feature's public interface should preserve those boundaries rather than indiscriminately importing client-only modules into server code.

# 🗁 Advantages of Feature-Based Architecture

**Better discoverability**

Related implementation files live together.

**Clearer ownership**

Each feature has a defined responsibility.

**Improved maintainability**

Changes can often remain within one feature.

**Reduced coupling**

Public interfaces help control cross-feature dependencies.

**Team collaboration**

Different developers can work on separate features with fewer conflicts.

**Scalability**

New business capabilities can be added as independent modules.

**Easier refactoring**

Feature internals can be reorganized while preserving their public interfaces.

# 🗁 Disadvantages and Trade-Offs

Feature-based architecture also introduces challenges.

**Initial complexity**

Small applications may not need separate feature modules.

**Code duplication**

Similar implementations can appear in different features before a genuine shared abstraction is identified.

**Cross-feature dependencies**

Some business operations naturally involve multiple features.

**Boundary decisions**

Determining whether functionality belongs to one feature or another can require domain knowledge.

**Over-fragmentation**

Creating too many tiny features can make navigation and coordination unnecessarily complicated.

The goal is not to create as many modules as possible. It is to establish meaningful boundaries.

# 🗁 Common Mistakes

**Creating features around technical file types**

A feature should represent application functionality, not simply another technical category.

**Making every component global**

A component used by one feature does not automatically belong in `shared/`.

**Allowing unrestricted internal imports**

Features should consume public interfaces instead of reaching deeply into one another's implementation.

**Creating circular dependencies**

If two features depend heavily on each other, reconsider their boundaries or introduce a suitable shared abstraction.

**Duplicating shared business rules**

Common domain rules should have a clear owner and be reused through an intentional interface.

**Creating unnecessary feature folders**

Avoid creating a complex structure for a tiny application that does not need it.

**Mixing unrelated responsibilities**

A feature should remain cohesive and focused on its business capability.

# 🗁 Best Practices

* Organize code around meaningful business capabilities.
* Give each feature a clear responsibility.
* Keep feature-specific implementation inside its feature.
* Use shared modules for genuinely reusable functionality.
* Define public APIs for feature modules.
* Avoid unrestricted cross-feature imports.
* Keep dependencies explicit.
* Avoid circular dependencies.
* Place state near the feature that owns it.
* Keep route composition separate from business functionality.
* Start with a simple structure and evolve it as requirements grow.
* Establish conventions that the entire development team follows.

# 🗁 Practical Exercises

**Exercise: Identify Application Features**

Consider an e-commerce application.

Identify its major business capabilities and define appropriate feature boundaries.

**Exercise: Refactor a Type-Based Structure**

Start with:

```text
src/
├── components/
├── hooks/
├── services/
└── types/
```

Reorganize the application into feature modules.

**Exercise: Create a Product Feature**

Implement:

* Product type.
* Product card.
* Product list.
* Product API service.
* Product hook.
* Public feature API.

**Exercise: Establish Feature Boundaries**

Create authentication, products, and cart features.

Determine which modules each feature owns and how they should communicate.

**Exercise: Control Dependencies**

Create public entry points and update imports so that other features consume only exposed functionality.

**Exercise: Review Architecture**

Inspect an existing frontend project and identify:

* Features without clear ownership.
* Unnecessary shared modules.
* Circular dependencies.
* Internal implementation imports.
* Opportunities to improve module boundaries.

# 🗁 Key Takeaways

* Feature-based architecture organizes application code around business capabilities.
* A feature module contains related components, hooks, services, types, and logic.
* Feature boundaries establish ownership and responsibility.
* Shared modules contain functionality genuinely reused across features.
* Public APIs define how other modules consume a feature.
* Cross-feature dependencies should be explicit and controlled.
* Feature state should generally remain near its owner.
* React and Next.js applications can both use feature-based organization.
* Feature-based architecture improves discoverability, maintainability, and scalability.
* The architecture should match the application's actual complexity.

Feature-based architecture makes the application easier to understand by organizing code around what the application does rather than only how the code is implemented.
