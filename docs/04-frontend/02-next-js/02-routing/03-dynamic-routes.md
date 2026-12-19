# Next.js Dynamic Routes

Dynamic routes allow Next.js applications to generate pages based on variable URL segments.

Instead of creating a separate page for every product, user, article, or category, you can create one dynamic route that handles multiple values.

For example, an e-commerce application may have thousands of products:

```text
/products/iphone-17
/products/macbook-pro
/products/samsung-galaxy
/products/ipad-pro
```

Creating a separate page for every product would be inefficient. Dynamic routing solves this problem by allowing a single page to handle different product identifiers.

# 🗁 Understanding Dynamic Routes

In the App Router, dynamic routes are created using square brackets in directory names.

Example:

```text
app/
└── products/
    └── [id]/
        └── page.tsx
```

The `[id]` directory represents a dynamic URL segment.

It can match URLs such as:

```text
/products/1
/products/2
/products/100
```

The value inside the URL becomes available through the page's `params` prop.

### 🖆 Create a Dynamic Route

```tsx
// app/products/[id]/page.tsx

type ProductPageProps = {
  params: Promise<{
    id: string;
  }>;
};

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  return (
    <main>
      <h1>Product Details</h1>
      <p>Product ID: {id}</p>
    </main>
  );
}
```

Visit:

```text
http://localhost:3000/products/101
```

Output:

```text
Product Details
Product ID: 101
```

Visit another URL:

```text
http://localhost:3000/products/205
```

Output:

```text
Product Details
Product ID: 205
```

The same page handles both URLs.

**Important:** In modern Next.js App Router versions, `params` is asynchronous and should be awaited. Older versions used synchronous `params`.

# 🗁 Understanding Route Parameters

Route parameters are values extracted from dynamic URL segments.

Consider this structure:

```text
app/
└── users/
    └── [userId]/
        └── page.tsx
```

The URL:

```text
/users/42
```

Produces:

```tsx
{
  userId: "42"
}
```

### 🖆 Access Parameters in a Page

```tsx
// app/users/[userId]/page.tsx

type UserPageProps = {
  params: Promise<{
    userId: string;
  }>;
};

export default async function UserPage({
  params,
}: UserPageProps) {
  const { userId } = await params;

  return (
    <main>
      <h1>User Profile</h1>
      <p>User ID: {userId}</p>
    </main>
  );
}
```

### 🖆 Multiple Dynamic Parameters

You can use multiple dynamic segments in the same route.

Structure:

```text
app/
└── categories/
    └── [categoryId]/
        └── products/
            └── [productId]/
                └── page.tsx
```

URL:

```text
/categories/electronics/products/101
```

Parameters:

```tsx
{
  categoryId: "electronics",
  productId: "101"
}
```

Implementation:

```tsx
// app/categories/[categoryId]/products/[productId]/page.tsx

type ProductPageProps = {
  params: Promise<{
    categoryId: string;
    productId: string;
  }>;
};

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { categoryId, productId } = await params;

  return (
    <main>
      <h1>Product Details</h1>
      <p>Category: {categoryId}</p>
      <p>Product: {productId}</p>
    </main>
  );
}
```

Multiple dynamic segments are useful for hierarchical resources.

# 🗁 Dynamic Route Types

The App Router supports three important dynamic segment patterns.

* Single dynamic segments.
* Catch-all segments.
* Optional catch-all segments.

### 🖆 Single Dynamic Segments

A single dynamic segment uses one pair of square brackets.

Syntax:

```text
[slug]
```

Example:

```text
app/
└── blog/
    └── [slug]/
        └── page.tsx
```

Matching URLs:

```text
/blog/nextjs-introduction
/blog/react-hooks
/blog/typescript-basics
```

Implementation:

```tsx
// app/blog/[slug]/page.tsx

type BlogPageProps = {
  params: Promise<{
    slug: string;
  }>;
};

export default async function BlogPage({
  params,
}: BlogPageProps) {
  const { slug } = await params;

  return (
    <article>
      <h1>Blog Article</h1>
      <p>Article slug: {slug}</p>
    </article>
  );
}
```

The dynamic segment captures exactly one URL segment.

### 🖆 Catch-All Segments

Catch-all segments use three dots inside square brackets.

Syntax:

```text
[...slug]
```

Example:

```text
app/
└── docs/
    └── [...slug]/
        └── page.tsx
```

This route can match:

```text
/docs/react
/docs/react/hooks
/docs/react/hooks/use-state
```

The parameter becomes an array of strings.

For example:

```text
/docs/react/hooks/use-state
```

Produces:

```tsx
{
  slug: ["react", "hooks", "use-state"]
}
```

Implementation:

```tsx
// app/docs/[...slug]/page.tsx

type DocsPageProps = {
  params: Promise<{
    slug: string[];
  }>;
};

export default async function DocsPage({
  params,
}: DocsPageProps) {
  const { slug } = await params;

  return (
    <main>
      <h1>Documentation</h1>

      <p>Path: {slug.join(" / ")}</p>

      <p>Segments: {slug.length}</p>
    </main>
  );
}
```

Catch-all segments are useful for:

* Documentation systems.
* Nested categories.
* File explorers.
* Hierarchical content.
* Nested navigation structures.

A catch-all segment requires at least one matching segment. It does not match `/docs` by itself.

### 🖆 Optional Catch-All Segments

Optional catch-all segments use double brackets and three dots.

Syntax:

```text
[[...slug]]
```

Example:

```text
app/
└── docs/
    └── [[...slug]]/
        └── page.tsx
```

This route can match:

```text
/docs
/docs/react
/docs/react/hooks
/docs/react/hooks/use-state
```

Implementation:

```tsx
// app/docs/[[...slug]]/page.tsx

type DocsPageProps = {
  params: Promise<{
    slug?: string[];
  }>;
};

export default async function DocsPage({
  params,
}: DocsPageProps) {
  const { slug } = await params;

  const path = slug?.join(" / ") || "Documentation Home";

  return (
    <main>
      <h1>Documentation</h1>
      <p>{path}</p>
    </main>
  );
}
```

When the URL is `/docs`, the `slug` parameter is `undefined`.

Optional catch-all segments are useful when a route must support both a root page and nested paths.

# 🗁 Dynamic Route Comparison

| Route pattern | Parameter type | Example URL | Matches base route? |
| --- | --- | --- | --- |
| `[slug]` | `string` | `/blog/react` | No |
| `[...slug]` | `string[]` | `/docs/react/hooks` | No |
| `[[...slug]]` | `string[] \| undefined` | `/docs` | Yes |

Use the simplest route pattern that satisfies the URL structure.

# 🗁 Using Dynamic Routes With Data Fetching

Dynamic routes are particularly useful when loading data based on URL parameters.

For example, a product details page can fetch a product using its ID.

### 🖆 Create a Product Route

```text
app/
└── products/
    └── [id]/
        └── page.tsx
```

### 🖆 Fetch Product Data

```tsx
// app/products/[id]/page.tsx

type Product = {
  id: number;
  title: string;
  price: number;
};

type ProductPageProps = {
  params: Promise<{
    id: string;
  }>;
};

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  const response = await fetch(
    `https://dummyjson.com/products/${id}`
  );

  if (!response.ok) {
    throw new Error("Failed to fetch product");
  }

  const product: Product = await response.json();

  return (
    <main>
      <h1>{product.title}</h1>
      <p>Product ID: {product.id}</p>
      <p>Price: ${product.price}</p>
    </main>
  );
}
```

Now each URL loads a different product:

```text
/products/1
/products/2
/products/3
```

The route remains the same, but the data changes according to the URL parameter.

# 🗁 Validate Dynamic Parameters

URL parameters are strings, even when they contain numeric values.

You should validate parameters before using them in database queries or application logic.

### 🖆 Validate Numeric IDs

```tsx
// app/products/[id]/page.tsx

import { notFound } from "next/navigation";

type ProductPageProps = {
  params: Promise<{
    id: string;
  }>;
};

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params;

  const productId = Number(id);

  if (!Number.isInteger(productId) || productId <= 0) {
    notFound();
  }

  return (
    <main>
      <h1>Product ID: {productId}</h1>
    </main>
  );
}
```

This prevents invalid values such as:

```text
/products/abc
/products/-5
/products/1.5
```

from being treated as valid product identifiers.

### 🖆 Validate Slugs

For content-driven applications, validate whether a slug exists in your data source.

```tsx
import { notFound } from "next/navigation";

const posts = [
  { slug: "nextjs-introduction", title: "Introduction to Next.js" },
  { slug: "react-basics", title: "React Basics" },
];

type BlogPageProps = {
  params: Promise<{
    slug: string;
  }>;
};

export default async function BlogPage({
  params,
}: BlogPageProps) {
  const { slug } = await params;

  const post = posts.find((item) => item.slug === slug);

  if (!post) {
    notFound();
  }

  return <h1>{post.title}</h1>;
}
```

The `notFound()` function displays the nearest applicable `not-found.tsx` interface and terminates rendering of that route segment.

# 🗁 Generate Static Params

Next.js provides `generateStaticParams()` to generate dynamic route parameters during the build process.

This is useful for content that is known ahead of time, such as blog articles, documentation pages, and product pages.

### 🖆 Understand generateStaticParams

Suppose you have these blog articles:

```tsx
const posts = [
  { slug: "nextjs-introduction", title: "Introduction to Next.js" },
  { slug: "react-basics", title: "React Basics" },
  { slug: "typescript-guide", title: "TypeScript Guide" },
];
```

You can generate their route parameters:

```tsx
// app/blog/[slug]/page.tsx

const posts = [
  { slug: "nextjs-introduction", title: "Introduction to Next.js" },
  { slug: "react-basics", title: "React Basics" },
  { slug: "typescript-guide", title: "TypeScript Guide" },
];

export function generateStaticParams() {
  return posts.map((post) => ({
    slug: post.slug,
  }));
}

type BlogPageProps = {
  params: Promise<{
    slug: string;
  }>;
};

export default async function BlogPage({
  params,
}: BlogPageProps) {
  const { slug } = await params;

  const post = posts.find((item) => item.slug === slug);

  if (!post) {
    return <h1>Article not found</h1>;
  }

  return <h1>{post.title}</h1>;
}
```

Next.js can generate these known routes during the build.

### 🖆 Control Unknown Dynamic Paths

By default, dynamic routes may also be generated or rendered for parameters that were not returned by `generateStaticParams()`.

You can restrict this behavior using:

```tsx
export const dynamicParams = false;
```

When this setting is disabled, parameters not generated by `generateStaticParams()` return a 404 response.

This is useful when only predefined routes should exist.

# 🗁 Generate Metadata for Dynamic Routes

Dynamic routes can also generate page metadata based on their parameters.

For example, every blog article can have a different title and description.

### 🖆 Use generateMetadata

```tsx
// app/blog/[slug]/page.tsx

import type { Metadata } from "next";
import { notFound } from "next/navigation";

const posts = [
  {
    slug: "nextjs-introduction",
    title: "Introduction to Next.js",
    description: "Learn the fundamentals of Next.js.",
  },
  {
    slug: "react-basics",
    title: "React Basics",
    description: "Understand the fundamentals of React.",
  },
];

type BlogPageProps = {
  params: Promise<{
    slug: string;
  }>;
};

export async function generateMetadata({
  params,
}: BlogPageProps): Promise<Metadata> {
  const { slug } = await params;

  const post = posts.find((item) => item.slug === slug);

  if (!post) {
    return {
      title: "Article Not Found",
    };
  }

  return {
    title: post.title,
    description: post.description,
  };
}

export default async function BlogPage({
  params,
}: BlogPageProps) {
  const { slug } = await params;

  const post = posts.find((item) => item.slug === slug);

  if (!post) {
    notFound();
  }

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.description}</p>
    </article>
  );
}
```

This allows search engines and browsers to receive metadata relevant to the requested article.

# 🗁 Dynamic Routes and Navigation

Next.js provides the `Link` component for navigating between routes.

Dynamic route values can be included in the `href` property.

### 🖆 Navigate to a Dynamic Route

```tsx
import Link from "next/link";

const products = [
  { id: 1, name: "Laptop" },
  { id: 2, name: "Smartphone" },
  { id: 3, name: "Tablet" },
];

export default function ProductsPage() {
  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <div key={product.id}>
          <h2>{product.name}</h2>

          <Link href={`/products/${product.id}`}>
            View Product
          </Link>
        </div>
      ))}
    </main>
  );
}
```

Each link navigates to its corresponding dynamic route.

# 🗁 Reading Route Parameters in Client Components

Sometimes a Client Component needs access to the current dynamic route parameter.

Next.js provides `useParams()` from `next/navigation`.

### 🖆 Use useParams

```tsx
"use client";

import { useParams } from "next/navigation";

export default function ProductInfo() {
  const params = useParams<{ id: string }>();

  return (
    <div>
      <p>Current Product ID: {params.id}</p>
    </div>
  );
}
```

You can use this component inside the relevant route:

```tsx
// app/products/[id]/page.tsx

import ProductInfo from "@/components/product-info";

export default function ProductPage() {
  return (
    <main>
      <h1>Product Details</h1>
      <ProductInfo />
    </main>
  );
}
```

Use the page's `params` prop when handling route parameters in a Server Component. Use `useParams()` when a Client Component needs the current dynamic parameters.

# 🗁 Common Dynamic Routing Mistakes

### 🖆 Forgetting to Await Params

**Incorrect in modern Next.js:**

```tsx
export default function ProductPage({ params }: any) {
  return <h1>{params.id}</h1>;
}
```

**Correct:**

```tsx
export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  return <h1>{id}</h1>;
}
```

### 🖆 Treating Parameters as Numbers

**Incorrect assumption:**

```tsx
const productId: number = id;
```

Route parameters are strings.

Convert and validate them:

```tsx
const productId = Number(id);
```

### 🖆 Using the Wrong Catch-All Syntax

These patterns behave differently:

```text
[slug]
[...slug]
[[...slug]]
```

Remember:

* `[slug]` captures one segment.
* `[...slug]` captures one or more segments.
* `[[...slug]]` captures zero or more segments.

### 🖆 Forgetting to Handle Missing Data

A valid URL parameter does not guarantee that the corresponding database record exists.

Check the result and use `notFound()` when appropriate.

### 🖆 Creating Conflicting Routes

Avoid defining conflicting static and dynamic route patterns.

For example, a static `/products/new` route should be deliberately considered alongside `/products/[id]`, especially if the application uses identifiers that could equal `"new"`.

# 🗁 Practical Exercises

### 🖆 Exercise: Product Details Application

Create this structure:

```text
app/
└── products/
    ├── page.tsx
    └── [id]/
        └── page.tsx
```

Requirements:

* Display a list of products.
* Add a link for each product.
* Create a dynamic product details page.
* Fetch product data using the route ID.
* Handle invalid IDs.
* Display a not-found interface when a product does not exist.

### 🖆 Exercise: Blog Application

Create:

```text
app/
└── blog/
    ├── page.tsx
    └── [slug]/
        └── page.tsx
```

Requirements:

* Display a list of blog posts.
* Navigate to individual articles.
* Fetch articles using their slugs.
* Generate metadata for each article.
* Handle unknown slugs.

### 🖆 Exercise: Documentation System

Create:

```text
app/
└── docs/
    └── [...slug]/
        └── page.tsx
```

Requirements:

* Support nested documentation URLs.
* Display the complete documentation path.
* Convert route segments into navigation breadcrumbs.
* Handle unknown documentation pages.

### 🖆 Exercise: Optional Catch-All Routing

Create:

```text
app/
└── categories/
    └── [[...slug]]/
        └── page.tsx
```

Verify that the application supports:

```text
/categories
/categories/electronics
/categories/electronics/laptops
/categories/electronics/laptops/gaming
```

Explain when optional catch-all routing is useful.

# 🗁 Key Takeaways

* Dynamic routes use square-bracket directory names.
* `[slug]` captures one URL segment.
* `[...slug]` captures multiple required URL segments.
* `[[...slug]]` captures optional URL segments.
* Route parameters are strings or arrays of strings.
* Modern Next.js App Router pages should await asynchronous `params`.
* Dynamic routes work naturally with server-side data fetching.
* `generateStaticParams()` generates known routes during builds.
* `generateMetadata()` creates metadata based on route parameters.
* `useParams()` reads dynamic parameters inside Client Components.
* Validate parameters and handle missing resources with `notFound()`.

Dynamic routing allows a single route implementation to serve many resources, making it an essential technique for building scalable blogs, e-commerce applications, dashboards, and documentation systems.
