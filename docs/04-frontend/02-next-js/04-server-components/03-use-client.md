# The use client Directive in Next.js

The `"use client"` directive is a special React directive used by Next.js to identify a Client Component module.

In the Next.js App Router, components are Server Components by default. When a component needs client-side React functionality, such as state, effects, event handlers, or browser APIs, its module must enter the client module graph.

The `"use client"` directive establishes this boundary.

Understanding this directive is important because it affects component architecture, JavaScript bundle size, module dependencies, rendering behavior, and application security.

# 🗁 Understanding the use client Directive

### 🖆 What Is use client?

`"use client"` is a directive that marks a JavaScript or TypeScript module as a Client Component entry point.

It must appear at the top of the module, before imports and other executable statements.

Example:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}
```

This module can use:

* React state hooks.
* React effect hooks.
* React context hooks.
* Event handlers.
* Browser APIs in appropriate browser execution contexts.
* Client-side navigation hooks.
* Interactive third-party libraries.

Without the directive, a component in the App Router is treated as a Server Component by default unless it enters the client module graph through another Client Component.

### 🖆 Why Is It Necessary?

Server Components and Client Components have different capabilities.

| Capability | Server Component | Client Component |
| --- | --- | --- |
| Access database directly | Yes | No |
| Access private server credentials | Yes | No |
| Use `useState` | No | Yes |
| Use `useEffect` | No | Yes |
| Handle browser events | No | Yes |
| Access browser APIs | No | Yes, in browser execution contexts |
| Use client-side navigation hooks | No | Yes |
| Fetch data on the server | Yes | Not directly |
| Use React Context consumers | No | Yes |
| Be prerendered into HTML | Yes | Yes, in the standard Next.js initial-load flow |

The directive tells Next.js where client-side functionality begins.

# 🗁 Where to Place use client

The directive should be placed at the smallest practical component boundary.

### 🖆 Component-Level Boundary

Consider this project structure:

```text
app/
└── dashboard/
    ├── page.tsx
    └── components/
        ├── dashboard-header.tsx
        └── notification-button.tsx
```

The dashboard page does not need to be a Client Component if it only displays server-rendered content.

`page.tsx`:

```tsx
import DashboardHeader from "./components/dashboard-header";
import NotificationButton from "./components/notification-button";

export default function DashboardPage() {
  return (
    <main>
      <DashboardHeader />

      <h1>Dashboard</h1>

      <NotificationButton />
    </main>
  );
}
```

`dashboard-header.tsx`:

```tsx
export default function DashboardHeader() {
  return (
    <header>
      <h2>My Dashboard</h2>
    </header>
  );
}
```

`notification-button.tsx`:

```tsx
"use client";

import { useState } from "react";

export default function NotificationButton() {
  const [enabled, setEnabled] = useState(false);

  return (
    <button onClick={() => setEnabled((value) => !value)}>
      Notifications: {enabled ? "Enabled" : "Disabled"}
    </button>
  );
}
```

Only the notification button needs client-side functionality.

### 🖆 Why Not Put It in Every File?

You do not need to add `"use client"` to every component that is displayed by a Client Component.

Once a module is inside the client module graph, its imported dependencies are treated as client-side dependencies.

For example:

```tsx
"use client";

import Button from "./button";
import Icon from "./icon";

export default function Toolbar() {
  return (
    <div>
      <Button />
      <Icon />
    </div>
  );
}
```

If `button.tsx` and `icon.tsx` are imported by this Client Component, they are part of the client module graph.

They do not need their own `"use client"` directives merely because they are being used by a Client Component.

However, if another Server Component needs to import one of those modules as a Client Component entry point, that module may need an explicit boundary.

# 🗁 Module Graph and Dependency Boundaries

One of the most important effects of `"use client"` is how it changes the module dependency graph.

### 🖆 Understanding the Client Module Graph

Consider:

```tsx
"use client";

import ProductCard from "./product-card";
import SearchInput from "./search-input";
import { formatPrice } from "@/lib/format-price";

export default function ProductExplorer() {
  return (
    <section>
      <SearchInput />
      <ProductCard />
    </section>
  );
}
```

The dependency graph looks like this:

```text
ProductExplorer
      |
      +----------------+
      |                |
      v                v
 ProductCard      SearchInput
      |
      v
 formatPrice
```

The imported modules become part of the client module graph.

This means their dependencies must be suitable for client-side execution and bundling.

### 🖆 Server-Only Modules Must Stay on the Server

Consider a database module:

```ts
// lib/database.ts

import { PrismaClient } from "@prisma/client";

export const database = new PrismaClient();
```

This module belongs on the server.

Incorrect:

```tsx
"use client";

import { database } from "@/lib/database";

export default function Users() {
  return <div>Users</div>;
}
```

The client module graph must not include server-only database functionality.

A better architecture is to fetch data in a Server Component and pass the result to a Client Component.

```tsx
// app/users/page.tsx

import UserList from "./user-list";
import { database } from "@/lib/database";

export default async function UsersPage() {
  const users = await database.user.findMany({
    select: {
      id: true,
      name: true,
    },
  });

  return <UserList users={users} />;
}
```

Client Component:

```tsx
// app/users/user-list.tsx

"use client";

type User = {
  id: string;
  name: string;
};

export default function UserList({
  users,
}: {
  users: User[];
}) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

For stronger protection against accidental imports, use the `server-only` package in server-only modules.

```ts
// lib/database.ts

import "server-only";

import { PrismaClient } from "@prisma/client";

export const database = new PrismaClient();
```

This helps Next.js detect inappropriate imports of the module into the client module graph.

# 🗁 Directive Placement Rules

### 🖆 Correct Placement

The directive must be at the beginning of the module, before imports.

```tsx
"use client";

import { useState } from "react";

export default function Example() {
  const [value, setValue] = useState("");

  return (
    <input
      value={value}
      onChange={(event) => setValue(event.target.value)}
    />
  );
}
```

A comment may appear before the directive:

```tsx
// Interactive search component

"use client";

import { useState } from "react";
```

### 🖆 Incorrect Placement

Incorrect:

```tsx
import { useState } from "react";

"use client";

export default function Example() {
  const [value, setValue] = useState("");

  return <p>{value}</p>;
}
```

The directive must precede imports and executable statements.

### 🖆 Do Not Use It as a Function-Level Annotation

Incorrect:

```tsx
function Counter() {
  "use client";

  return <button>Click</button>;
}
```

This does not establish the module boundary.

The directive belongs at module scope, not inside a component function.

# 🗁 Server and Client Component Composition

The `"use client"` directive does not mean that all content displayed inside a Client Component must itself be implemented as client-side code.

You can compose Server Components and Client Components through a Server Component parent.

### 🖆 Server Component Passing Client Component

`app/page.tsx`:

```tsx
import Counter from "./counter";

export default function Page() {
  return (
    <main>
      <h1>Welcome</h1>
      <Counter />
    </main>
  );
}
```

`app/counter.tsx`:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}
```

The page remains a Server Component, while the counter is a Client Component.

### 🖆 Passing Server Component Output Through Children

A Server Component can also pass its rendered output into a Client Component.

`app/page.tsx`:

```tsx
import Modal from "./modal";

function ServerContent() {
  return (
    <div>
      <h2>Server-rendered content</h2>
      <p>This content does not need client-side logic.</p>
    </div>
  );
}

export default function Page() {
  return (
    <Modal>
      <ServerContent />
    </Modal>
  );
}
```

`app/modal.tsx`:

```tsx
"use client";

import { useState, type ReactNode } from "react";

export default function Modal({
  children,
}: {
  children: ReactNode;
}) {
  const [open, setOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setOpen(true)}>
        Open
      </button>

      {open && (
        <div role="dialog" aria-modal="true">
          {children}

          <button onClick={() => setOpen(false)}>
            Close
          </button>
        </div>
      )}
    </div>
  );
}
```

The Server Component is rendered as part of the server component tree. Its output is passed to the Client Component through the supported composition boundary.

The Client Component controls whether that output is displayed.

# 🗁 Props and Serialization

When a Server Component passes props to a Client Component, the values must be supported by React's serialization mechanism.

### 🖆 Supported Data Examples

```tsx
const product = {
  id: "101",
  name: "Laptop",
  price: 1200,
  available: true,
  tags: ["electronics", "computer"],
};
```

This type of structured data is suitable for passing across the boundary.

Other React-supported serializable values include certain built-in types such as `Date`, `Map`, and `Set`.

### 🖆 Ordinary Functions Cannot Be Passed

Incorrect:

```tsx
// Server Component

import Button from "./button";

export default function Page() {
  function handleClick() {
    console.log("Clicked");
  }

  return <Button onClick={handleClick} />;
}
```

A normal function defined in a Server Component cannot generally be serialized as a Client Component event handler.

Instead, define the event handler inside the Client Component:

```tsx
"use client";

export default function Button() {
  function handleClick() {
    console.log("Clicked");
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

Server Functions are a supported special case and can be passed through the appropriate Server Function mechanism.

# 🗁 Using use client with Browser APIs

A Client Component may be prerendered on the server during the initial page load.

Therefore, `"use client"` does not make browser APIs available during server rendering.

### 🖆 Incorrect Example

```tsx
"use client";

export default function CurrentLocation() {
  const location = window.location.pathname;

  return <p>{location}</p>;
}
```

This can fail because `window` is not available in the server environment.

### 🖆 Correct Example with useEffect

```tsx
"use client";

import { useEffect, useState } from "react";

export default function CurrentLocation() {
  const [pathname, setPathname] = useState("");

  useEffect(() => {
    setPathname(window.location.pathname);
  }, []);

  return <p>Current path: {pathname || "Loading..."}</p>;
}
```

The effect executes in the browser after the component commits.

### 🖆 Dynamic Import for Browser-Dependent Libraries

Some third-party libraries access browser APIs during module initialization.

You can load such libraries dynamically from a Client Component.

```tsx
"use client";

import dynamic from "next/dynamic";

const BrowserWidget = dynamic(
  () => import("./browser-widget"),
  {
    ssr: false,
    loading: () => <p>Loading widget...</p>,
  }
);

export default function WidgetContainer() {
  return <BrowserWidget />;
}
```

The `ssr: false` option must be declared from a Client Component context.

# 🗁 use client and Performance

Every Client Component boundary has architectural implications.

### 🖆 JavaScript Bundle Size

Client Component dependencies may be included in the browser's JavaScript bundles.

Large dependencies can increase:

* Download time.
* JavaScript parsing time.
* Execution time.
* Hydration work.
* Browser memory consumption.

Keep the client module graph as small as practical.

### 🖆 Recommended Architecture

Prefer this:

```text
Server Page
│
├── Server Header
│
├── Server Product Details
│
├── Client Search Filter
│
├── Server Product Description
│
├── Client Add To Cart
│
└── Server Footer
```

Avoid unnecessarily marking the entire page as a Client Component.

### 🖆 Practical Guidelines

* Use Server Components for static and data-driven content.
* Use Client Components for interactive functionality.
* Place `"use client"` as close as possible to the interactive feature.
* Avoid importing server-only modules into client code.
* Pass only the required data to Client Components.
* Avoid unnecessarily large context providers.
* Use dynamic imports for large optional browser features.
* Keep third-party client dependencies under control.

# 🗁 Security Considerations

The `"use client"` directive establishes a rendering and module boundary, not a security boundary.

### 🖆 Client Code Is Public

Client Component JavaScript is delivered to the browser.

Never include private credentials or sensitive server configuration in client modules.

Incorrect:

```tsx
"use client";

const API_SECRET = "private-secret-key";

export default function Example() {
  return <p>Example</p>;
}
```

Even if the value is not rendered, it can become exposed through the client bundle.

### 🖆 Authorization Must Happen on the Server

Hiding an administrative button does not protect an administrative operation.

For example:

```tsx
"use client";

export default function AdminButton() {
  return (
    <button>
      Delete User
    </button>
  );
}
```

The actual deletion operation must verify the user's permissions on the server.

Client-side checks can improve the interface, but server-side authorization must enforce access control.

# 🗁 Common Mistakes and Solutions

### 🖆 Adding the Directive Inside a Component

**Problem:** The directive is placed inside a function.

**Solution:** Put `"use client"` at the top level of the module.

### 🖆 Adding the Directive to Every Component

**Problem:** Unnecessary client boundaries increase architectural complexity.

**Solution:** Mark only the appropriate entry-point modules and keep the client module graph focused.

### 🖆 Importing Database Code into Client Modules

**Problem:** Server-only dependencies enter the client module graph.

**Solution:** Fetch data on the server and pass supported results through props.

### 🖆 Assuming Browser APIs Are Always Available

**Problem:** Client Components may execute during server prerendering.

**Solution:** Access browser APIs inside effects, event handlers, or browser-only dynamically loaded modules.

### 🖆 Passing Ordinary Functions as Props

**Problem:** Normal functions cannot generally cross the Server Component serialization boundary.

**Solution:** Define event handlers in Client Components or use supported Server Functions.

### 🖆 Treating use client as a Security Mechanism

**Problem:** The directive does not protect server resources or enforce authorization.

**Solution:** Keep secrets on the server and enforce permissions in server-side operations.

# 🗁 Practical Checklist

Use this checklist when deciding whether a component needs `"use client"`.

* [ ] Does the component use `useState` or `useReducer`?
* [ ] Does it use `useEffect` or browser lifecycle synchronization?
* [ ] Does it handle user events?
* [ ] Does it use React Context?
* [ ] Does it require browser APIs?
* [ ] Does it use Next.js client navigation hooks?
* [ ] Are its imported dependencies safe for client-side execution?
* [ ] Are all props crossing the server-client boundary supported by React serialization?
* [ ] Can the client boundary be moved deeper into the component tree?
* [ ] Are secrets and authorization checks kept on the server?

If the component only displays content and does not need client-side functionality, keep it as a Server Component.

# 🗁 Exercises

### 🖆 Exercise: Create a Client Component

Create a component that uses `"use client"` and implements:

* A counter.
* Increment and decrement buttons.
* A reset button.
* A message when the counter reaches ten.

### 🖆 Exercise: Identify Client Boundaries

Given a dashboard containing a header, navigation menu, statistics, search field, and theme toggle:

* Identify which components need client-side functionality.
* Keep the remaining components as Server Components.
* Draw the resulting module dependency graph.

### 🖆 Exercise: Fix an Incorrect Module Boundary

Given a Client Component that imports a database module:

* Identify the architectural problem.
* Move database access into a Server Component.
* Pass the required data through props.
* Keep the interactive behavior in the Client Component.

### 🖆 Exercise: Browser API Integration

Create a component that displays:

* The current browser pathname.
* The current viewport width.
* The current online status.

Use appropriate effects and event listeners. Include cleanup for registered listeners.

### 🖆 Exercise: Server and Client Composition

Build a modal that receives Server Component output through `children`.

The modal should:

* Open and close through client-side state.
* Display server-rendered content.
* Support a close button.
* Keep the server content outside the Client Component's module graph.

# 🗁 Key Takeaways

* `"use client"` marks a module as a Client Component entry point.
* The directive must appear at the top of the module.
* It establishes a client module boundary, not merely a function-level annotation.
* Imported dependencies become part of the client module graph.
* Not every component needs its own `"use client"` directive.
* Client Components can be prerendered on the server.
* Browser APIs should only be accessed in appropriate browser execution contexts.
* Server-only dependencies must remain outside the client module graph.
* Props crossing the server-client boundary must satisfy React serialization requirements.
* Server Components can be composed into Client Components through supported slots such as `children`.
* Narrow client boundaries help reduce JavaScript bundle size.
* `"use client"` does not provide security or authorization.

# 🗁 Further Reading

* [Next.js: use client Directive](https://nextjs.org/docs/app/api-reference/directives/use-client)
* [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
* [React: use client Directive](https://react.dev/reference/rsc/use-client)
* [React: Server Components](https://react.dev/reference/rsc/server-components)
* [React: Serializable Types](https://react.dev/reference/rsc/use-client#serializable-types-returned-by-server-components)
