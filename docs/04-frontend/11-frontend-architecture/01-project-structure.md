# Frontend Project Structure

Frontend project structure is the organization of an application's files, directories, modules, and resources.

A well-organized project structure helps developers understand where code belongs, how different parts of the application relate to one another, and how the application can grow without becoming difficult to maintain.

A frontend project commonly contains:

* Application entry points.
* Pages and routes.
* UI components.
* Feature modules.
* Hooks.
* State management.
* API services.
* Utilities.
* Types.
* Styles.
* Static assets.
* Tests.
* Configuration files.

There is no universally correct folder structure. The best structure depends on application complexity, team size, framework conventions, and development requirements.

# 🗁 Why Project Structure Matters

A project structure directly affects how developers navigate and maintain an application.

A poorly organized project can lead to:

* Difficult code discovery.
* Large and confusing directories.
* Duplicated functionality.
* Unclear module responsibilities.
* Tight coupling.
* Difficult testing.
* Unnecessary dependencies between features.

A good project structure provides:

**Organization**

Related files are grouped logically.

**Maintainability**

Developers can locate and modify functionality easily.

**Scalability**

New features can be added without reorganizing the entire application.

**Reusability**

Shared functionality can be identified and reused.

**Collaboration**

Team members can work on different modules with clearer boundaries.

**Consistency**

Developers follow predictable conventions when adding new files.

# 🗁 Basic Frontend Project Structure

A small React application might use the following structure:

```text
my-frontend-app/
│
├── public/
│   └── favicon.ico
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   ├── services/
│   ├── styles/
│   ├── utils/
│   ├── App.tsx
│   └── main.tsx
│
├── index.html
├── package.json
├── tsconfig.json
└── vite.config.ts
```

This structure separates application source code from public assets and project configuration.

It is suitable for small applications, but larger projects may need more explicit feature boundaries.

# 🗁 Understanding Common Directories

Each directory should have a clear responsibility.

| Directory | Responsibility |
| --- | --- |
| `public/` | Static files served directly |
| `src/` | Application source code |
| `assets/` | Imported images, fonts, and other resources |
| `components/` | Reusable UI components |
| `hooks/` | Custom React hooks |
| `pages/` | Page-level components |
| `services/` | API and external service communication |
| `styles/` | Global styles and shared styling resources |
| `utils/` | General-purpose helper functions |
| `types/` | Shared TypeScript types |
| `tests/` | Shared testing utilities or test organization |

These are conventions, not mandatory framework rules.

A directory should exist because it has a meaningful responsibility, not simply because every project structure example includes it.

# 🗁 Public vs Assets

Frontend applications commonly distinguish between public files and imported assets.

**Public directory**

Files in `public/` are served directly without being processed as ordinary imported application modules.

Example:

```text
public/
├── favicon.ico
├── robots.txt
├── manifest.json
└── images/
    └── logo.svg
```

A public file can be referenced using its root-relative URL:

```tsx
<img src="/images/logo.svg" alt="Logo" />
```

**Assets directory**

Assets inside the application source are imported into the module graph.

Example:

```text
src/
└── assets/
    ├── logo.svg
    ├── banner.png
    └── fonts/
        └── inter.woff2
```

Importing an asset:

```tsx
import logo from "./assets/logo.svg";

export function Logo() {
  return <img src={logo} alt="Logo" />;
}
```

The build tool can process imported assets, generate optimized output, and manage their production URLs.

Use public files when a stable URL or direct file access is required. Use imported assets when they should participate in the application's build process.

# 🗁 Components Directory

The `components/` directory commonly contains reusable UI components.

Example:

```text
components/
├── ui/
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Card.tsx
│   └── Modal.tsx
│
├── layout/
│   ├── Header.tsx
│   ├── Sidebar.tsx
│   └── Footer.tsx
│
└── feedback/
    ├── Alert.tsx
    ├── Spinner.tsx
    └── EmptyState.tsx
```

This structure groups components by their general UI responsibilities.

Example reusable component:

```tsx
type ButtonProps = {
  children: React.ReactNode;
  onClick?: () => void;
};

export function Button({
  children,
  onClick,
}: ButtonProps) {
  return (
    <button
      type="button"
      onClick={onClick}
      className="rounded-md bg-blue-600 px-4 py-2 text-white"
    >
      {children}
    </button>
  );
}
```

Avoid putting every component into one enormous directory without considering its purpose or ownership.

# 🗁 Pages Directory

In applications with client-side routing, a `pages/` directory may contain page-level components.

Example:

```text
pages/
├── HomePage.tsx
├── LoginPage.tsx
├── DashboardPage.tsx
├── UsersPage.tsx
└── SettingsPage.tsx
```

A page usually composes several smaller components.

Example:

```tsx
import { Header } from "../components/layout/Header";
import { Sidebar } from "../components/layout/Sidebar";
import { UserList } from "../features/users/components/UserList";

export function UsersPage() {
  return (
    <>
      <Header />

      <div className="flex">
        <Sidebar />

        <main>
          <h1>Users</h1>
          <UserList />
        </main>
      </div>
    </>
  );
}
```

The page coordinates the interface rather than implementing every detail itself.

Some frameworks use file-system routing conventions instead of a manually maintained `pages/` directory.

# 🗁 Hooks Directory

The `hooks/` directory commonly contains reusable custom React hooks.

Example:

```text
hooks/
├── useDebounce.ts
├── useLocalStorage.ts
├── useMediaQuery.ts
└── useClickOutside.ts
```

Example custom hook:

```tsx
import { useEffect, useState } from "react";

export function useMediaQuery(query: string) {
  const [matches, setMatches] = useState(false);

  useEffect(() => {
    const mediaQuery = window.matchMedia(query);

    const updateMatches = () => {
      setMatches(mediaQuery.matches);
    };

    updateMatches();

    mediaQuery.addEventListener("change", updateMatches);

    return () => {
      mediaQuery.removeEventListener("change", updateMatches);
    };
  }, [query]);

  return matches;
}
```

A custom hook should encapsulate reusable React behavior.

Avoid placing feature-specific hooks in a global hooks directory when they are only used by one feature. Keeping them near their owning feature can improve discoverability.

# 🗁 Services Directory

The `services/` directory commonly contains modules responsible for communicating with external systems.

Examples include:

* REST APIs.
* GraphQL APIs.
* Authentication providers.
* Payment services.
* Analytics platforms.
* File storage services.

Example:

```text
services/
├── api-client.ts
├── auth-service.ts
├── user-service.ts
└── product-service.ts
```

A reusable API client:

```ts
const API_BASE_URL = import.meta.env.VITE_API_URL;

export async function apiRequest<T>(
  path: string,
  options: RequestInit = {}
): Promise<T> {
  const response = await fetch(
    `${API_BASE_URL}${path}`,
    {
      ...options,
      headers: {
        "Content-Type": "application/json",
        ...options.headers,
      },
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

A user service can build on this shared client:

```ts
import { apiRequest } from "./api-client";

export type User = {
  id: string;
  name: string;
  email: string;
};

export function getUsers() {
  return apiRequest<User[]>("/users");
}
```

This separates network communication from UI components.

The API client should also account for authentication, error handling, timeouts, and other application requirements as needed.

# 🗁 Utils Directory

The `utils/` directory contains general-purpose functions that are not tied to a particular React component or feature.

Example:

```text
utils/
├── format-date.ts
├── format-currency.ts
├── validation.ts
└── string.ts
```

Example utility:

```ts
export function formatCurrency(
  amount: number,
  currency = "USD"
) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency,
  }).format(amount);
}
```

Usage:

```ts
formatCurrency(1200);
```

Utilities should have clear inputs and outputs whenever possible.

Avoid turning the utilities directory into a general dumping ground for unrelated code.

# 🗁 Types Directory

A TypeScript application may contain shared types and interfaces.

Example:

```text
types/
├── api.ts
├── user.ts
├── product.ts
└── common.ts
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

Shared types can be imported wherever the corresponding domain model is required.

However, types that belong exclusively to one feature should generally remain within that feature.

# 🗁 Styles Directory

A global `styles/` directory may contain shared stylesheets.

Example:

```text
styles/
├── globals.css
├── variables.css
├── typography.css
└── animations.css
```

It can contain:

* CSS resets.
* Global typography.
* CSS custom properties.
* Shared animations.
* Global layout rules.

Component-specific styles should usually remain close to the component that owns them.

For example:

```text
components/
└── Button/
    ├── Button.tsx
    └── Button.module.css
```

This keeps component implementation and its styling together.

# 🗁 Feature-Based Project Structure

As applications grow, organizing files by technical type can become difficult.

Consider a large `components/` directory containing dozens or hundreds of components.

Finding everything related to user management may require searching across several directories.

Feature-based organization solves this by grouping files according to application functionality.

Example:

```text
src/
├── app/
│   ├── providers/
│   ├── router/
│   └── App.tsx
│
├── features/
│   ├── authentication/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   │
│   ├── users/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   │
│   └── products/
│       ├── components/
│       ├── hooks/
│       ├── services/
│       └── types/
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   ├── utilities/
│   └── types/
│
└── main.tsx
```

Each feature owns its specific functionality.

For example:

```text
features/users/
├── components/
│   ├── UserList.tsx
│   ├── UserCard.tsx
│   └── UserForm.tsx
│
├── hooks/
│   └── useUsers.ts
│
├── services/
│   └── user-service.ts
│
└── types/
    └── user.ts
```

This makes it easier to understand and maintain the user management feature independently.

# 🗁 Shared vs Feature-Specific Code

One important architectural decision is determining whether code belongs in a shared directory or inside a feature.

**Shared code**

Code used by multiple independent features.

Examples:

* Generic Button.
* Generic Modal.
* Date formatting utility.
* API client.
* Common form controls.

**Feature-specific code**

Code that implements one particular business capability.

Examples:

* UserProfileCard.
* ProductInventoryForm.
* AuthenticationService.
* OrderHistory.
* useUserPermissions.

A useful rule is to keep code near its owner until there is a genuine need to share it.

Do not move every component into `shared/` simply because it might be reused in the future.

# 🗁 Colocation

Colocation means keeping related files close together.

For example:

```text
features/products/
└── components/
    └── ProductCard/
        ├── ProductCard.tsx
        ├── ProductCard.module.css
        ├── ProductCard.test.tsx
        └── index.ts
```

These files belong to the same component.

Colocation provides several benefits:

* Easier navigation.
* Clearer ownership.
* Simpler refactoring.
* Better maintainability.
* Less unnecessary directory searching.

Colocation does not mean placing every file in one directory. It means organizing related implementation details together.

# 🗁 Barrel Files

A barrel file re-exports functionality from multiple modules through a single entry point.

Example:

```text
components/
└── ui/
    ├── Button.tsx
    ├── Card.tsx
    ├── Input.tsx
    └── index.ts
```

The barrel file:

```ts
export { Button } from "./Button";
export { Card } from "./Card";
export { Input } from "./Input";
```

Consumers can import from one location:

```tsx
import {
  Button,
  Card,
  Input,
} from "./components/ui";
```

Barrel files can improve import organization.

However, large or deeply nested barrels can introduce circular dependencies, make dependency relationships less obvious, or interfere with tree-shaking depending on module structure and tooling.

Use them deliberately rather than creating one automatically in every directory.

# 🗁 Naming Conventions

Consistent naming makes project navigation easier.

Common conventions include:

| File type | Example |
| --- | --- |
| React component | `UserCard.tsx` |
| Custom hook | `useUsers.ts` |
| Utility | `format-date.ts` |
| API service | `user-service.ts` |
| Type definitions | `user.ts` |
| Test | `UserCard.test.tsx` |
| CSS Module | `UserCard.module.css` |
| Configuration | `vite.config.ts` |

The exact convention is less important than consistency across the project.

Use descriptive names that communicate a file's responsibility.

Avoid vague names such as:

```text
helper.ts
common.ts
misc.ts
data.ts
```

unless their contents genuinely have a clearly defined shared purpose.

# 🗁 Project Structure for Next.js

Next.js has its own file-system conventions.

A project using the App Router might look like this:

```text
my-next-app/
├── public/
│   ├── images/
│   └── favicon.ico
│
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── globals.css
│   │   │
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   │
│   │   └── users/
│   │       └── page.tsx
│   │
│   ├── components/
│   ├── features/
│   ├── hooks/
│   ├── services/
│   ├── lib/
│   └── types/
│
├── next.config.ts
├── package.json
└── tsconfig.json
```

The `app/` directory owns route definitions, layouts, loading states, error boundaries, and related framework conventions.

Other directories can organize shared application functionality.

Next.js does not require every project to use `src/`, `features/`, or `components/`. These are organizational choices.

# 🗁 Next.js Route Colocation

The App Router supports placing related files within route directories.

Example:

```text
app/
└── dashboard/
    ├── page.tsx
    ├── loading.tsx
    ├── error.tsx
    ├── layout.tsx
    └── components/
        └── DashboardChart.tsx
```

The special Next.js files have framework-defined meanings.

For example:

* `page.tsx` defines the route UI.
* `layout.tsx` defines a shared layout.
* `loading.tsx` provides a loading boundary.
* `error.tsx` defines an error boundary.

Ordinary files and directories can be colocated with routes without automatically becoming public routes.

This makes route-specific organization possible.

# 🗁 Organizing a Large Frontend Application

For larger applications, a feature-oriented structure can be combined with shared infrastructure.

Example:

```text
src/
├── app/
│   ├── providers/
│   ├── router/
│   └── configuration/
│
├── features/
│   ├── authentication/
│   ├── dashboard/
│   ├── users/
│   ├── products/
│   ├── orders/
│   └── settings/
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── services/
│   ├── utilities/
│   ├── types/
│   └── constants/
│
├── infrastructure/
│   ├── api/
│   ├── analytics/
│   └── monitoring/
│
├── assets/
└── styles/
```

This organization distinguishes:

* Application configuration.
* Business features.
* Shared UI and utilities.
* Infrastructure integrations.
* Static resources.

The goal is to make ownership and dependencies understandable.

# 🗁 Common Project Structure Mistakes

**Creating too many directories**

A project does not need every possible directory from the beginning.

Create directories when their responsibilities become meaningful.

**Using only technical-type organization**

A large global `components/` directory can make feature ownership difficult to understand.

Consider feature-based organization as the application grows.

**Putting everything in shared**

Feature-specific code should remain with its feature.

Shared modules should represent genuine reuse.

**Duplicating functionality**

Before implementing a new utility or component, check whether an existing shared implementation already serves the same purpose.

**Creating deeply nested directories**

Excessive nesting makes file navigation slower.

Keep the structure as flat as practical while preserving meaningful boundaries.

**Using vague filenames**

Descriptive names make the project easier to understand.

**Ignoring framework conventions**

Framework-specific files should follow the expected naming and directory rules.

**Treating folder structure as architecture**

A clean directory tree does not automatically create good module boundaries or dependency management.

# 🗁 Best Practices

* Organize files according to clear responsibilities.
* Prefer feature-based organization as application complexity grows.
* Keep feature-specific code near its owning feature.
* Separate genuinely shared functionality from business-specific modules.
* Use colocation for related component files.
* Follow framework conventions.
* Use consistent naming conventions.
* Avoid unnecessary abstraction and excessive directory nesting.
* Keep module dependencies explicit.
* Avoid circular dependencies.
* Create directories according to actual project needs.
* Refactor structure when it improves maintainability.
* Document important architectural conventions for the team.

# 🗁 Practical Exercises

**Exercise: Organize a Small React Application**

Create a project with:

* Home page.
* Dashboard.
* Authentication.
* User management.
* Product management.

Organize its components, hooks, services, and types.

**Exercise: Convert to Feature-Based Structure**

Start with a technical-type structure:

```text
src/
├── components/
├── hooks/
├── services/
└── types/
```

Refactor it into feature-based modules.

Compare discoverability and maintainability.

**Exercise: Implement Colocation**

Create a ProductCard component with:

* Component implementation.
* CSS Module.
* Unit test.
* Component-specific types.

Keep related files together.

**Exercise: Organize a Next.js Application**

Create an App Router project with:

* Home route.
* Dashboard route.
* User route.
* Shared layout.
* Route-specific components.
* Shared services.

Identify which files belong to Next.js conventions and which are application-level organizational choices.

**Exercise: Review an Existing Project**

Inspect an existing frontend repository and identify:

* Unnecessary directories.
* Duplicated components.
* Misplaced feature-specific code.
* Unclear naming.
* Circular dependencies.
* Opportunities for colocation.

Propose a cleaner structure.

# 🗁 Key Takeaways

* Project structure organizes frontend files, directories, and modules.
* A good structure improves discoverability and maintainability.
* Components, hooks, services, utilities, and types should have clear responsibilities.
* Public assets and imported assets serve different purposes.
* Feature-based organization groups code around application functionality.
* Colocation keeps related implementation files together.
* Shared code should represent genuine reuse.
* Barrel files can simplify imports but should be used carefully.
* Next.js provides framework-specific file-system conventions.
* Project structure should evolve with application complexity.
* A clean folder structure supports architecture but does not replace architectural design.

A good frontend project structure makes it clear where code belongs and who owns each responsibility. The objective is not to follow a universal folder template, but to establish an organization that remains understandable as the application grows.
