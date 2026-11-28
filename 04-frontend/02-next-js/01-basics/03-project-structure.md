# Next.js Project Structure

A well-organized project structure is essential for building maintainable, scalable, and understandable Next.js applications.

Next.js provides a conventional project structure based on directories, special filenames, and configuration files.

Understanding this structure helps you:

* Organize application code.
* Define routes and layouts.
* Separate UI components from business logic.
* Manage static assets.
* Configure application behavior.
* Maintain server-side and client-side boundaries.
* Build scalable application architectures.

This documentation focuses on the **Next.js App Router** and its project organization.

# 🗁 Default Project Structure

A typical Next.js application using TypeScript and the `src/` directory might look like this:

```text
my-next-app/
│
├── public/
│   ├── images/
│   ├── icons/
│   └── favicon.ico
│
├── src/
│   │
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── globals.css
│   │   ├── loading.tsx
│   │   ├── error.tsx
│   │   ├── not-found.tsx
│   │   │
│   │   ├── about/
│   │   │   └── page.tsx
│   │   │
│   │   ├── dashboard/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   └── settings/
│   │   │       └── page.tsx
│   │   │
│   │   └── api/
│   │       └── users/
│   │           └── route.ts
│   │
│   ├── components/
│   │   ├── ui/
│   │   └── shared/
│   │
│   ├── features/
│   │   ├── auth/
│   │   └── users/
│   │
│   ├── lib/
│   │   ├── db.ts
│   │   └── utils.ts
│   │
│   ├── hooks/
│   │
│   ├── types/
│   │
│   └── services/
│
├── .env.local
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
```

This is an example of a scalable organization, not a structure that Next.js automatically generates in its entirety.

Some directories are Next.js conventions, while others are application-level architectural choices.

# 🗁 Root Directory

The root directory is the main directory of your Next.js project.

Example:

```text
my-next-app/
```

It contains:

* Application source code.
* Static assets.
* Configuration files.
* Dependency definitions.
* Environment configuration.
* Documentation.
* Build-related settings.

You can place application code directly in the root or organize it inside a `src/` directory.

# 🗁 The `src/` Directory

The `src/` directory is an optional directory for organizing application source code.

Example:

```text
my-next-app/
│
├── src/
│   ├── app/
│   ├── components/
│   ├── features/
│   └── lib/
│
├── public/
├── package.json
└── next.config.ts
```

Its purpose is to separate application source code from project configuration and other root-level files.

Without `src/`:

```text
my-next-app/
├── app/
├── components/
├── lib/
└── package.json
```

With `src/`:

```text
my-next-app/
├── src/
│   ├── app/
│   ├── components/
│   └── lib/
│
└── package.json
```

Both structures are supported.

**Important:** The `public/` directory and root-level configuration files remain outside `src/`.

# 🗁 The `app/` Directory

The `app/` directory is the foundation of the App Router.

It contains route segments and special files that define the application's UI and behavior.

Example:

```text
app/
├── layout.tsx
├── page.tsx
├── globals.css
│
├── about/
│   └── page.tsx
│
├── products/
│   ├── page.tsx
│   └── [id]/
│       └── page.tsx
│
└── dashboard/
    ├── layout.tsx
    └── page.tsx
```

Each folder represents a route segment, while special files define what happens at that segment.

### 🖆 `page.tsx`

The `page.tsx` file defines the UI for a publicly accessible route.

Example:

```tsx
export default function HomePage() {
  return (
    <main>
      <h1>Home Page</h1>
    </main>
  );
}
```

Route:

```text
/
```

Another example:

```text
app/
└── about/
    └── page.tsx
```

Route:

```text
/about
```

A folder alone does not automatically create a publicly accessible page. A route generally becomes accessible through the appropriate special file, such as `page.tsx` or `route.ts`.

### 🖆 `layout.tsx`

A layout provides shared UI for a route segment and its nested routes.

Example:

```tsx
import type { ReactNode } from "react";

export default function RootLayout({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <header>
          <h1>My Application</h1>
        </header>

        {children}

        <footer>
          <p>Copyright 2026</p>
        </footer>
      </body>
    </html>
  );
}
```

The root layout is required and must define the document's `html` and `body` elements.

Nested layouts can provide additional shared UI for specific sections.

Example:

```text
app/
├── layout.tsx
└── dashboard/
    ├── layout.tsx
    └── page.tsx
```

The dashboard page renders inside both the root layout and dashboard layout.

### 🖆 `template.tsx`

A template is similar to a layout, but it creates a new component instance when its segment is navigated.

Example:

```tsx
import type { ReactNode } from "react";

export default function DashboardTemplate({
  children,
}: {
  children: ReactNode;
}) {
  return (
    <section>
      {children}
    </section>
  );
}
```

Templates are useful when a section needs remounting behavior or fresh component state during navigation.

Use layouts for persistent shared UI and templates when their remounting behavior is specifically required.

### 🖆 `loading.tsx`

The `loading.tsx` file defines loading UI for a route segment.

Example:

```tsx
export default function Loading() {
  return (
    <div>
      <p>Loading...</p>
    </div>
  );
}
```

Next.js integrates this convention with React Suspense.

It allows users to see a loading interface while the relevant route content is being prepared.

### 🖆 `error.tsx`

The `error.tsx` file defines an error boundary UI for a route segment.

Example:

```tsx
"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>

      <button onClick={() => reset()}>
        Try Again
      </button>
    </div>
  );
}
```

Important characteristics:

* It must be a Client Component.
* It catches errors within its corresponding route segment.
* It provides a recovery interface.
* It does not catch errors thrown by the layout in the same segment because that layout is outside the boundary.

The root layout requires special consideration because the root `error.tsx` cannot catch errors originating in that root layout. Next.js provides `global-error.tsx` for that purpose.

### 🖆 `global-error.tsx`

The `global-error.tsx` file defines a global error UI for errors that occur in the root layout.

Example:

```tsx
"use client";

export default function GlobalError({
  reset,
}: {
  reset: () => void;
}) {
  return (
    <html lang="en">
      <body>
        <h1>Application Error</h1>

        <button onClick={() => reset()}>
          Try Again
        </button>
      </body>
    </html>
  );
}
```

It must provide its own `html` and `body` elements because it replaces the root layout when displayed.

### 🖆 `not-found.tsx`

The `not-found.tsx` file defines a not-found interface for a route segment.

Example:

```tsx
export default function NotFound() {
  return (
    <main>
      <h1>404 - Page Not Found</h1>

      <p>The requested page does not exist.</p>
    </main>
  );
}
```

You can also explicitly trigger a not-found response using:

```tsx
import { notFound } from "next/navigation";

export default async function ProductPage() {
  const product = null;

  if (!product) {
    notFound();
  }

  return <h1>Product Details</h1>;
}
```

### 🖆 `global-not-found.tsx`

For applications using the relevant experimental configuration, `global-not-found.tsx` can define a global not-found page that bypasses normal layouts.

This is a specialized convention. Its availability and configuration requirements are version-dependent.

For ordinary applications, start with `not-found.tsx`.

### 🖆 `route.ts`

The `route.ts` file defines an HTTP endpoint using a Route Handler.

Example:

```text
app/
└── api/
    └── users/
        └── route.ts
```

Implementation:

```ts
export async function GET() {
  return Response.json({
    message: "Users API",
  });
}
```

Endpoint:

```text
/api/users
```

Route Handlers support HTTP methods such as:

* `GET`
* `POST`
* `PUT`
* `PATCH`
* `DELETE`
* `OPTIONS`
* `HEAD`

A `route.ts` file and a `page.tsx` file cannot define the same route segment at the same URL.

# 🗁 Special Files Reference

The following table summarizes important App Router filenames.

| File | Purpose |
| --- | --- |
| `page.tsx` | Defines route UI |
| `layout.tsx` | Defines persistent shared layout |
| `template.tsx` | Defines a remounting layout-like wrapper |
| `loading.tsx` | Defines loading UI |
| `error.tsx` | Defines a segment error boundary |
| `global-error.tsx` | Handles errors from the root layout |
| `not-found.tsx` | Defines not-found UI |
| `global-not-found.tsx` | Defines a global not-found page with supported configuration |
| `route.ts` | Defines an HTTP endpoint |
| `default.tsx` | Provides fallback UI for certain parallel route slots |
| `middleware.ts` | Defines Middleware using the supported project convention |
| `proxy.ts` | Defines the newer Proxy convention in supported Next.js versions |

Some filenames are only meaningful in specific routing contexts. Middleware and Proxy are separate conventions associated with different Next.js versions; follow the documentation for the installed release.

# 🗁 Route Organization

Next.js uses folders to organize URL segments.

Consider:

```text
app/
├── page.tsx
├── about/
│   └── page.tsx
├── contact/
│   └── page.tsx
└── products/
    ├── page.tsx
    └── [id]/
        └── page.tsx
```

The resulting routes are:

| File | URL |
| --- | --- |
| `app/page.tsx` | `/` |
| `app/about/page.tsx` | `/about` |
| `app/contact/page.tsx` | `/contact` |
| `app/products/page.tsx` | `/products` |
| `app/products/[id]/page.tsx` | `/products/:id` |

This organization is called file-system routing.

# 🗁 Dynamic Route Folders

Dynamic routes allow a route segment to represent a variable value.

Example:

```text
app/
└── products/
    └── [id]/
        └── page.tsx
```

The `[id]` folder represents a dynamic segment.

It can match:

```text
/products/1
/products/25
/products/abc
```

Example page:

```tsx
type Props = {
  params: Promise<{
    id: string;
  }>;
};

export default async function ProductPage({
  params,
}: Props) {
  const { id } = await params;

  return <h1>Product ID: {id}</h1>;
}
```

In modern App Router conventions, `params` is asynchronous in relevant page and layout APIs. Check the documentation for the Next.js version being used.

# 🗁 Route Groups

Route groups allow you to organize routes without adding the folder name to the URL.

They use parentheses.

Example:

```text
app/
├── (marketing)/
│   ├── about/
│   │   └── page.tsx
│   └── contact/
│       └── page.tsx
│
└── (dashboard)/
    └── dashboard/
        └── page.tsx
```

Routes:

```text
/about
/contact
/dashboard
```

The group names `(marketing)` and `(dashboard)` are not included in the URL.

Route groups are useful for organizing different areas of an application.

# 🗁 Private Folders

Private folders begin with an underscore.

Example:

```text
app/
├── _components/
│   └── Header.tsx
│
├── dashboard/
│   └── page.tsx
│
└── page.tsx
```

The `_components/` folder is excluded from routing conventions.

It is useful for colocating internal implementation files that should not be interpreted as route segments.

However, files and folders that do not use special route filenames are also generally not exposed as routes by themselves.

# 🗁 Parallel Routes

Parallel routes allow multiple route sections to render simultaneously within the same layout.

They use named slots beginning with `@`.

Example:

```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── @analytics/
    │   └── page.tsx
    └── @activity/
        └── page.tsx
```

Layout:

```tsx
import type { ReactNode } from "react";

export default function DashboardLayout({
  children,
  analytics,
  activity,
}: {
  children: ReactNode;
  analytics: ReactNode;
  activity: ReactNode;
}) {
  return (
    <main>
      {children}

      <section>
        {analytics}
      </section>

      <section>
        {activity}
      </section>
    </main>
  );
}
```

Parallel routes are useful for dashboards, analytics interfaces, and complex layouts that display independently managed sections.

# 🗁 Intercepting Routes

Intercepting routes allow a route to be displayed within the current layout while preserving the ability to access the same resource through its normal URL.

They use special folder conventions such as:

* `(.)`
* `(..)`
* `(..)(..)`
* `(...)`

A common example is displaying a photo or product in a modal when navigating from a listing page, while allowing direct navigation to its full page.

This is an advanced routing feature and is covered in the routing section.

# 🗁 Components Directory

The `components/` directory is an application-level convention for reusable UI components.

Example:

```text
components/
├── ui/
│   ├── Button.tsx
│   ├── Input.tsx
│   └── Modal.tsx
│
├── layout/
│   ├── Header.tsx
│   ├── Footer.tsx
│   └── Sidebar.tsx
│
└── shared/
    ├── Logo.tsx
    └── LoadingSpinner.tsx
```

Possible responsibilities:

* `ui/`: Basic reusable interface elements.
* `layout/`: Application layout components.
* `shared/`: Components shared across different features.

The directory name is not required by Next.js. You can organize components according to your application's needs.

# 🗁 Features Directory

The `features/` directory is a useful approach for organizing applications by business functionality.

Example:

```text
features/
├── auth/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   └── types/
│
├── users/
│   ├── components/
│   ├── services/
│   └── types/
│
└── products/
    ├── components/
    ├── services/
    └── types/
```

Each feature contains code related to a particular business capability.

Benefits:

* Better separation of concerns.
* Easier feature ownership.
* Improved maintainability.
* Reduced unrelated dependencies.
* Better scalability for larger projects.

For a small project, this structure may be unnecessary. Introduce it when the application benefits from feature-level organization.

# 🗁 Lib Directory

The `lib/` directory commonly stores shared libraries, utilities, and infrastructure integrations.

Example:

```text
lib/
├── db.ts
├── auth.ts
├── utils.ts
├── constants.ts
└── validations.ts
```

Typical responsibilities:

* Database client initialization.
* Authentication helpers.
* Shared utility functions.
* Validation schemas.
* Common application constants.
* External service integrations.

Example utility:

```ts
export function formatCurrency(amount: number) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
  }).format(amount);
}
```

You can import it elsewhere:

```tsx
import { formatCurrency } from "@/lib/utils";
```

Keep server-only modules separate from browser-accessible modules when they contain private credentials or privileged operations.

# 🗁 Services Directory

The `services/` directory can contain application operations that interact with external systems or databases.

Example:

```text
services/
├── user.service.ts
├── product.service.ts
└── payment.service.ts
```

Example:

```ts
export async function getUsers() {
  const response = await fetch(
    "https://api.example.com/users"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  return response.json();
}
```

A service layer helps separate data-access operations from UI components.

For larger applications, you may organize services inside individual feature directories instead.

# 🗁 Hooks Directory

The `hooks/` directory commonly contains reusable React hooks.

Example:

```text
hooks/
├── use-debounce.ts
├── use-local-storage.ts
└── use-mobile.ts
```

Example:

```tsx
"use client";

import { useState } from "react";

export function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  function toggle() {
    setValue((current) => !current);
  }

  return {
    value,
    toggle,
    setValue,
  };
}
```

Custom hooks that use client-only React APIs must execute within the appropriate Client Component boundary.

# 🗁 Types Directory

The `types/` directory stores reusable TypeScript definitions.

Example:

```text
types/
├── user.ts
├── product.ts
└── api.ts
```

Example:

```ts
export type User = {
  id: string;
  name: string;
  email: string;
  role: "admin" | "user";
};
```

Import it:

```ts
import type { User } from "@/types/user";
```

For feature-oriented applications, you may prefer keeping types close to their respective features.

# 🗁 Public Directory

The `public/` directory stores static files that can be served directly.

Example:

```text
public/
├── images/
│   ├── logo.png
│   └── banner.jpg
│
├── icons/
│   └── menu.svg
│
└── favicon.ico
```

A file stored at:

```text
public/images/logo.png
```

can be referenced through:

```text
/images/logo.png
```

Example:

```tsx
export default function Logo() {
  return (
    <img
      src="/images/logo.png"
      alt="Company logo"
    />
  );
}
```

For optimized image rendering, you can use the `next/image` component.

Important characteristics:

* Public files are directly accessible through URLs.
* Do not store secrets or private files here.
* Files are referenced from the root URL path.
* The `public/` directory is not imported using normal JavaScript module imports.

# 🗁 Configuration Files

Next.js projects contain several configuration files.

### 🖆 `next.config.ts`

Defines Next.js framework configuration.

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default nextConfig;
```

Configuration options vary by Next.js version.

### 🖆 `tsconfig.json`

Defines TypeScript compiler configuration.

Example:

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "strict": true,
    "noEmit": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "jsx": "preserve",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

This is an illustrative configuration. Generated projects may include additional settings.

### 🖆 `eslint.config.mjs`

Defines ESLint configuration.

It determines which code-quality rules are applied when analyzing project files.

### 🖆 `postcss.config.mjs`

Configures PostCSS plugins.

It is commonly used when integrating Tailwind CSS or other CSS processing tools.

### 🖆 `package.json`

Defines:

* Project metadata.
* Dependencies.
* Development dependencies.
* Scripts.
* Package configuration.

### 🖆 Lockfile

Examples include:

* `package-lock.json`
* `pnpm-lock.yaml`
* `yarn.lock`
* `bun.lock`

A lockfile records resolved dependency versions.

Commit the lockfile to version control so team members and deployment environments can reproduce dependency installation more consistently.

# 🗁 Environment Files

Next.js supports environment variables through files such as:

```text
.env
.env.local
.env.development
.env.production
```

A common project structure:

```text
my-next-app/
├── .env.local
├── .env.example
└── package.json
```

Example `.env.local`:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/app"
AUTH_SECRET="your-secret"
```

Example `.env.example`:

```env
DATABASE_URL=
AUTH_SECRET=
```

The `.env.example` file documents the expected configuration variables without containing actual secrets.

Keep `.env.local` out of version control.

Remember that variables prefixed with `NEXT_PUBLIC_` are exposed to browser-side code.

# 🗁 Recommended Folder Organization

There is no single perfect folder structure for every Next.js application.

Choose an organization that matches the application's size and complexity.

### 🖆 Small Application

For a small project:

```text
src/
├── app/
├── components/
├── lib/
└── types/
```

This keeps the structure simple and easy to understand.

### 🖆 Medium Application

For a medium-sized application:

```text
src/
├── app/
├── components/
│   ├── ui/
│   └── shared/
├── features/
│   ├── auth/
│   ├── users/
│   └── products/
├── hooks/
├── lib/
├── services/
└── types/
```

This introduces feature-based organization while keeping shared resources separate.

### 🖆 Large Application

For a large application:

```text
src/
├── app/
│   ├── (marketing)/
│   ├── (dashboard)/
│   └── api/
│
├── components/
│   ├── ui/
│   └── shared/
│
├── features/
│   ├── auth/
│   ├── users/
│   ├── products/
│   ├── orders/
│   └── payments/
│
├── infrastructure/
│   ├── database/
│   ├── cache/
│   └── external-services/
│
├── lib/
├── hooks/
├── types/
└── config/
```

Large projects may also introduce domain layers, repositories, application services, and dependency boundaries.

Avoid introducing architectural complexity before the application requires it.

# 🗁 Colocation in Next.js

Colocation means keeping related files close to the code that uses them.

For example:

```text
app/
└── products/
    ├── page.tsx
    ├── loading.tsx
    ├── error.tsx
    ├── _components/
    │   └── ProductList.tsx
    └── _lib/
        └── product-utils.ts
```

This keeps product-specific implementation near the product route.

Benefits:

* Easier navigation.
* Clearer ownership.
* Better feature organization.
* Less unnecessary directory complexity.

Use shared directories for code that genuinely needs to be reused across multiple parts of the application.

# 🗁 Best Practices

* Keep the `app/` directory focused on routing and route-level UI.
* Use layouts for persistent shared UI.
* Use components for reusable interface elements.
* Organize larger applications by business features.
* Keep database and external service logic separate from presentation.
* Place public assets inside `public/`.
* Never store secrets inside `public/`.
* Keep environment configuration outside application source where appropriate.
* Use TypeScript types to define clear contracts.
* Use colocation for feature-specific files.
* Keep server-only modules away from client-side imports.
* Avoid unnecessary abstraction and excessive folder nesting.
* Follow the official special-file conventions.
* Maintain a consistent naming convention across the project.

# 🗁 Common Mistakes

### 🖆 Putting Everything Inside `app/`

The `app/` directory should primarily organize routes and route-specific functionality.

Putting every shared component, utility, and unrelated service inside it can make the project difficult to maintain.

### 🖆 Treating Every Folder as a Route

A normal folder does not automatically create a public page.

A route requires the appropriate special file, such as `page.tsx` or `route.ts`.

### 🖆 Mixing Server and Client Code

Importing server-only modules into Client Components can expose implementation details or cause build errors.

Keep database access, private credentials, and privileged operations on the server.

### 🖆 Storing Private Files in `public/`

Everything in `public/` is intended to be publicly accessible.

Never place private documents, database credentials, or confidential configuration there.

### 🖆 Overengineering the Structure

Creating too many directories and abstraction layers in a small project makes development slower.

Start simple and introduce architectural boundaries as complexity increases.

# 🗁 Practical Exercises

* Create a Next.js project using the `src/` directory.
* Identify the purpose of every generated file.
* Create Home, About, and Contact routes.
* Create a shared root layout.
* Add a nested dashboard layout.
* Add a `loading.tsx` file.
* Add an `error.tsx` file.
* Create a Route Handler under `app/api/`.
* Create a `components/` directory.
* Create a `features/users/` directory.
* Move shared utility functions into `lib/`.
* Create an `.env.example` file.
* Design a project structure for an e-commerce application.

# 🗁 Key Takeaways

* The `app/` directory defines the App Router application structure.
* `page.tsx` defines route UI.
* `layout.tsx` defines shared layouts.
* Special files such as `loading.tsx` and `error.tsx` provide route-level behavior.
* Dynamic folders define variable route segments.
* Route groups organize routes without affecting URLs.
* `components/`, `features/`, `lib/`, `hooks/`, and `services/` are optional application-level organizational conventions.
* `public/` stores publicly accessible static assets.
* Configuration files control framework, TypeScript, and tooling behavior.
* Good project organization improves maintainability and scalability.

# 🗁 Official Resources

* Next.js Project Structure: <https://nextjs.org/docs/app/getting-started/project-structure>
* Next.js Routing: <https://nextjs.org/docs/app/getting-started/layouts-and-pages>
* Next.js File Conventions: <https://nextjs.org/docs/app/api-reference/file-conventions>
* Next.js Configuration: <https://nextjs.org/docs/app/api-reference/config/next-config-js>
* Next.js Environment Variables: <https://nextjs.org/docs/app/guides/environment-variables>
