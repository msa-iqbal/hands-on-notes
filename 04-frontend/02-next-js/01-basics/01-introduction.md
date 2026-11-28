# Introduction to Next.js

**Next.js** is an open-source React framework for building modern web applications. It extends React with an application architecture and built-in capabilities for routing, rendering, data fetching, backend functionality, and performance optimization.

React provides the core tools for building user interfaces. Next.js provides the surrounding framework needed to build complete web applications.

With Next.js, developers can build:

* Static websites and landing pages.
* Dynamic web applications.
* E-commerce platforms.
* Content management systems.
* Dashboards and admin panels.
* SaaS applications.
* Full-stack applications.
* API-driven applications.

Next.js is built on React and maintained by Vercel alongside its open-source community.

# 🗁 React vs Next.js

React and Next.js are closely related, but they serve different roles.

**React** is a JavaScript library for building user interfaces. It provides components, JSX, hooks, state management primitives, and rendering capabilities.

**Next.js** is a framework built on React. It provides additional conventions and infrastructure for building complete applications.

| Capability | React alone | Next.js |
| --- | --- | --- |
| UI components | Yes | Yes, through React |
| JSX | Yes | Yes |
| Component state | Yes | Yes |
| File-system routing | Not built in | Built in |
| Layout conventions | Application-defined | Built in |
| Server Components | Depends on the React environment | Integrated |
| Server-side rendering | Requires additional setup or a framework | Built in |
| Static rendering | Requires additional setup or tooling | Built in |
| Route Handlers | Requires a backend or additional tooling | Built in |
| Image optimization | External tooling or libraries | Built-in Image component |
| Font optimization | External tooling or configuration | Built in |
| Deployment conventions | Depends on tooling | Framework-aware deployment support |

React can be used independently with tools such as Vite. Next.js provides a more integrated application framework.

### 🖆 Example: React Without Next.js

A typical React application created with Vite might have this structure:

```text
my-react-app/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── App.jsx
│   └── main.jsx
├── index.html
└── package.json
```

You choose how routing, server-side rendering, API communication, and other application concerns are implemented.

### 🖆 Example: Next.js Application

A Next.js application using the App Router might look like this:

```text
my-next-app/
├── app/
│   ├── layout.js
│   ├── page.js
│   ├── about/
│   │   └── page.js
│   └── dashboard/
│       └── page.js
├── components/
├── public/
├── next.config.js
└── package.json
```

Next.js provides conventions for routing, layouts, rendering, and server-side functionality.

# 🗁 Why Use Next.js?

As an application grows, developers need to solve more than UI development.

They must consider:

* How users navigate between pages.
* How data is loaded.
* Where application code executes.
* How search engines access content.
* How performance is optimized.
* How backend operations are handled.
* How applications are deployed.

Next.js provides integrated solutions for many of these requirements.

### 🖆 File-System Routing

Next.js automatically creates routes based on files and folders inside the `app/` directory.

For example:

```text
app/
├── page.js
├── about/
│   └── page.js
└── products/
    └── page.js
```

The corresponding URLs are:

```text
/           → Home page
/about      → About page
/products   → Products page
```

You do not need to manually configure every route.

### 🖆 Multiple Rendering Strategies

Next.js supports different rendering strategies depending on the needs of a page.

* Static rendering: generate content ahead of time or reuse a static result.
* Dynamic rendering: render content when a request requires request-specific information.
* Server-side rendering: generate HTML on the server for a request.
* Client-side rendering: render or update UI in the browser.
* Streaming: progressively send rendered UI to the browser.

The appropriate strategy depends on data requirements, personalization, freshness, and performance goals.

### 🖆 Server Components and Client Components

Next.js App Router uses React Server Components by default.

Server Components execute on the server and are useful for:

* Accessing databases through server-side code.
* Reading private environment variables.
* Fetching data from backend services.
* Reducing JavaScript sent to the browser.
* Rendering content without requiring browser-side interactivity.

Client Components are used when browser capabilities or interactivity are required.

Examples include:

* React state and event handlers.
* Browser APIs.
* Interactive forms.
* Dropdown menus.
* Client-side animations.

You mark a Client Component with the `"use client"` directive.

```jsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

The distinction between server and client execution is one of the most important concepts in modern Next.js development.

### 🖆 Built-in Backend Capabilities

Next.js supports backend functionality within the same application.

Examples include:

* API endpoints through Route Handlers.
* Form submissions through Server Actions.
* Authentication and authorization integrations.
* Database access from server-side code.
* Server-side data processing.
* Webhook handling.

These capabilities allow developers to build full-stack applications without necessarily maintaining a separate backend application.

However, Next.js does not automatically provide a database, authentication system, or complete business logic. Those responsibilities still require deliberate architectural decisions.

### 🖆 Performance Optimizations

Next.js includes features that help optimize application performance.

Some examples are:

* Automatic code splitting.
* Route-based JavaScript loading.
* Image optimization.
* Font optimization.
* Streaming and Suspense integration.
* Caching and revalidation.
* Prefetching and navigation optimizations.

These features provide useful defaults, but application architecture and implementation quality still determine actual performance.

### 🖆 SEO and Metadata

Next.js provides metadata APIs for configuring information used by search engines and social platforms.

Examples include:

* Page titles.
* Meta descriptions.
* Open Graph metadata.
* Social sharing images.
* Canonical URLs.
* Robots directives.

Server-rendered HTML and appropriate metadata can improve how search engines discover and understand pages. They do not guarantee search rankings.

### 🖆 Deployment Support

Next.js supports different deployment environments, including:

* Vercel.
* Node.js servers.
* Docker containers.
* Compatible hosting platforms.
* Static hosting for applications that support static export.

The correct deployment strategy depends on the application's rendering features and infrastructure requirements.

# 🗁 History and Ecosystem

Next.js was introduced by Vercel (formerly ZEIT) in 2016.

Its original goal was to make server-rendered React applications easier to develop and deploy.

Over time, Next.js evolved into a full-stack React framework with support for:

* File-system routing.
* Static generation.
* Server-side rendering.
* API routes.
* Incremental static regeneration.
* React Server Components.
* App Router.
* Streaming.
* Server Actions.

Vercel is a major platform for deploying Next.js applications, but Next.js is open source and is not restricted to Vercel hosting.

The framework is part of the broader React ecosystem.

# 🗁 Important Next.js Features

### 🖆 App Router

The App Router is the modern routing system based on the `app/` directory.

It supports:

* Nested layouts.
* Server Components.
* Client Components.
* Loading UI.
* Error boundaries.
* Dynamic routes.
* Route Handlers.
* Streaming.
* Parallel routes.
* Intercepting routes.

This curriculum focuses primarily on the App Router.

### 🖆 Pages Router

The Pages Router is the older routing system based on the `pages/` directory.

It uses conventions such as:

```text
pages/
├── index.js
├── about.js
└── products/
    └── index.js
```

It remains supported and is still used in many existing applications.

However, the App Router is the recommended starting point for new Next.js learning projects.

### 🖆 Layouts

Layouts allow developers to share UI across multiple pages.

For example, a website might have:

* A shared header.
* A navigation menu.
* A footer.
* A dashboard sidebar.

Instead of repeating these elements on every page, you can define them in a layout.

```jsx
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <header>
          <h1>My Application</h1>
        </header>

        <main>{children}</main>
      </body>
    </html>
  );
}
```

### 🖆 Data Fetching

Next.js supports data fetching in Server Components and other server-side application contexts.

For example:

```jsx
export default async function ProductsPage() {
  const response = await fetch(
    "https://api.example.com/products"
  );

  const products = await response.json();

  return (
    <main>
      <h1>Products</h1>

      {products.map((product) => (
        <p key={product.id}>{product.name}</p>
      ))}
    </main>
  );
}
```

This example uses an asynchronous Server Component to retrieve and render product data.

Caching behavior depends on the Next.js version, configuration, and the particular data-fetching mechanism. Do not assume that every request is automatically cached or uncached.

### 🖆 Caching and Revalidation

Caching helps avoid unnecessary repeated work.

Next.js provides caching mechanisms for different parts of the application, and revalidation allows cached content to be refreshed.

Common concepts include:

* Data caching.
* Full route output caching.
* Request memoization.
* Time-based revalidation.
* On-demand revalidation.

These mechanisms have different purposes and should not be treated as interchangeable.

### 🖆 Route Handlers

Route Handlers allow you to create HTTP endpoints inside the App Router.

Example:

```text
app/
└── api/
    └── users/
        └── route.js
```

```js
export async function GET() {
  return Response.json({
    users: [
      { id: 1, name: "John" },
      { id: 2, name: "Sarah" },
    ],
  });
}
```

The endpoint is available at:

```text
/api/users
```

Route Handlers support HTTP methods such as `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.

### 🖆 Server Actions

Server Actions allow Client Components and Server Components to invoke server-side functions through supported React and Next.js mechanisms.

They are useful for operations such as:

* Creating records.
* Updating user profiles.
* Submitting forms.
* Deleting resources.
* Performing database mutations.

Server Actions must be designed with proper authentication, authorization, input validation, and security controls.

### 🖆 Image Optimization

Next.js provides the `next/image` component for image optimization.

Example:

```jsx
import Image from "next/image";

export default function Profile() {
  return (
    <Image
      src="/profile.jpg"
      alt="User profile"
      width={400}
      height={400}
    />
  );
}
```

It provides features such as responsive image delivery and image optimization through the configured image infrastructure.

### 🖆 Font Optimization

Next.js provides `next/font` for integrating fonts with application builds.

Example:

```jsx
import { Geist } from "next/font/google";

const geist = Geist({
  subsets: ["latin"],
});

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body className={geist.className}>
        {children}
      </body>
    </html>
  );
}
```

This helps manage font loading and reduce layout shifts associated with font delivery.

# 🗁 App Router vs Pages Router

Both routing systems can be used to build Next.js applications, but they have different architectural conventions.

| Feature | App Router | Pages Router |
| --- | --- | --- |
| Main directory | `app/` | `pages/` |
| Routing | File-system based | File-system based |
| Layouts | Nested layout conventions | Usually implemented through custom patterns |
| Server Components | Integrated | Not supported as an App Router feature |
| Data fetching | Server Components and other APIs | Methods such as `getServerSideProps` |
| API endpoints | Route Handlers | API Routes |
| Streaming | Integrated support | More limited conventions |
| Status | Modern recommended approach | Supported legacy approach |

For new projects, learn the App Router first.

Understanding the Pages Router is still useful when maintaining older applications.

# 🗁 Server-Side and Client-Side Execution

A modern Next.js application can execute code in more than one environment.

### 🖆 Server Environment

The server environment is responsible for operations that should not run in the browser.

Examples:

* Database queries.
* Accessing private API keys.
* Reading server-only environment variables.
* Authentication checks.
* Server-side data processing.
* Rendering Server Components.

Server-side code can access resources that should never be exposed to the browser.

### 🖆 Client Environment

The client environment runs in the user's browser.

Examples:

* Responding to button clicks.
* Managing interactive state.
* Updating UI after user input.
* Accessing browser APIs.
* Running client-side effects.
* Managing interactive components.

### 🖆 Understanding the Boundary

Consider this architecture:

```text
Next.js Application
│
├── Server Environment
│   ├── Server Components
│   ├── Database Access
│   ├── Private API Calls
│   └── Server Actions
│
└── Browser Environment
    ├── Client Components
    ├── React State
    ├── Event Handlers
    └── Browser APIs
```

The `"use client"` directive establishes a Client Component entry point. Components imported beneath that boundary become part of the client module graph.

This does not mean that a Client Component is never prerendered on the server. On an initial page load, Next.js can generate HTML for Client Components and then hydrate them in the browser.

A useful architectural principle is:

**Keep server-only operations on the server and introduce client-side JavaScript only where interactivity requires it.**

# 🗁 High-Level Request Lifecycle

A simplified Next.js request lifecycle looks like this:

```text
User opens a URL
       │
       ▼
Browser sends HTTP request
       │
       ▼
Next.js receives the request
       │
       ▼
Routing identifies the matching route
       │
       ▼
Server-side rendering and data operations
       │
       ▼
HTML and React Server Component payload
       │
       ▼
Response is delivered to the browser
       │
       ▼
Browser displays the page
       │
       ▼
Client Components hydrate when required
       │
       ▼
User interacts with the application
```

The actual lifecycle varies according to rendering strategy, caching, navigation type, streaming, and application configuration.

For example, a static route may be served from previously generated output instead of performing fresh server-side data fetching for every request.

# 🗁 Common Next.js Use Cases

### 🖆 Content-Driven Websites

Next.js works well for:

* Blogs.
* Documentation websites.
* News platforms.
* Portfolio websites.
* Marketing websites.

Static rendering and metadata support can be especially useful for these applications.

### 🖆 E-commerce Applications

Next.js can provide:

* Product pages.
* Product categories.
* Search interfaces.
* Shopping carts.
* Checkout interfaces.
* Server-side integration with payment services.

### 🖆 SaaS Applications

Next.js is suitable for:

* Admin dashboards.
* Project management tools.
* Customer portals.
* Subscription platforms.
* Analytics applications.

### 🖆 Full-Stack Applications

You can combine Next.js with databases, authentication providers, external APIs, and other backend services.

For example:

```text
Next.js Frontend
       │
       ▼
Server Components / Server Actions
       │
       ▼
Application Services
       │
       ▼
Database / External APIs
```

This architecture allows a single application to contain both frontend and server-side functionality.

# 🗁 When to Use Next.js

Next.js is a strong choice when your application needs several of these capabilities:

* Server-side rendering.
* Static generation.
* SEO-friendly pages.
* File-system routing.
* Shared layouts.
* Server-side data access.
* Full-stack application features.
* Built-in performance optimizations.
* A React-based architecture.

It may be unnecessary for a small interactive application that only needs client-side rendering.

For example, a simple browser-based calculator or a small internal UI might be easier to build with React and Vite.

Choose a framework based on application requirements rather than assuming that every React application needs Next.js.

# 🗁 What Next.js Does Not Replace

Next.js provides application infrastructure, but it does not eliminate the need to understand fundamental web development concepts.

You still need to understand:

* JavaScript and TypeScript.
* React component architecture.
* HTTP requests and responses.
* REST APIs and other API patterns.
* Databases and SQL.
* Authentication and authorization.
* Input validation.
* Application security.
* Deployment and infrastructure.
* Error handling and logging.

Next.js can connect to PostgreSQL, MySQL, MongoDB, and other data stores through suitable drivers, ORMs, or external services.

For example:

```text
Browser
   │
   ▼
Next.js Application
   │
   ▼
Server-side Application Logic
   │
   ▼
Database Driver / ORM
   │
   ▼
PostgreSQL Database
```

The database should not be accessed directly from browser code using private database credentials.

# 🗁 Prerequisites

Before learning Next.js, you should understand the following technologies.

| Technology | Required knowledge |
| --- | --- |
| HTML | Semantic elements and document structure |
| CSS | Layout, Flexbox, Grid, responsive design |
| JavaScript | Variables, functions, modules, arrays, objects |
| Modern JavaScript | Destructuring, promises, async/await, ES modules |
| React | Components, props, state, hooks, JSX |
| HTTP | Requests, responses, status codes, headers |
| npm | Installing packages and running scripts |
| Git | Basic version control |

TypeScript is strongly recommended for professional development, although it is not required to start learning Next.js.

# 🗁 Example: A Basic Next.js Page

In the App Router, a `page.js` file defines the UI for a route.

Example structure:

```text
app/
└── page.js
```

Example implementation:

```jsx
export default function HomePage() {
  return (
    <main>
      <h1>Welcome to Next.js</h1>

      <p>
        Build modern web applications with React
        and Next.js.
      </p>
    </main>
  );
}
```

The `app/page.js` file represents the root route:

```text
/
```

Notice that this component does not need `"use client"`.

It is a Server Component by default.

# 🗁 Conceptual Project Structure

A typical Next.js App Router project might use the following organization:

```text
my-next-app/
│
├── app/
│   ├── layout.js
│   ├── page.js
│   ├── globals.css
│   │
│   ├── about/
│   │   └── page.js
│   │
│   ├── dashboard/
│   │   ├── layout.js
│   │   └── page.js
│   │
│   └── api/
│       └── users/
│           └── route.js
│
├── components/
│   ├── ui/
│   └── shared/
│
├── lib/
│   ├── db.js
│   └── utils.js
│
├── public/
│   └── images/
│
├── next.config.js
├── package.json
└── tsconfig.json
```

This is an illustrative organization, not a mandatory structure.

Common directory responsibilities:

* `app/`: Routes, layouts, pages, loading states, error boundaries, and route handlers.
* `components/`: Reusable UI components.
* `lib/`: Shared utilities, application services, and integrations.
* `public/`: Static files served directly.
* `next.config.js`: Next.js configuration.
* `package.json`: Dependencies and scripts.
* `tsconfig.json`: TypeScript configuration.

As an application grows, you can introduce feature-based organization and additional architectural layers.

# 🗁 Learning Path

A practical order for learning Next.js is:

* Next.js introduction and project setup.
* App Router and file-system routing.
* Pages, layouts, and nested routes.
* Dynamic routes and navigation.
* Server Components and Client Components.
* Rendering strategies.
* Data fetching and caching.
* Loading and error handling.
* Route Handlers and HTTP APIs.
* Server Actions and form submissions.
* Authentication and authorization.
* Middleware and Proxy concepts.
* Images, fonts, and metadata.
* Performance optimization.
* Production builds and deployment.

This progression builds from the framework's fundamentals toward full-stack application architecture.

# 🗁 Common Misconceptions

### 🖆 Next.js Is a Replacement for React

Incorrect.

Next.js is built on React. React remains the UI library underneath the framework.

### 🖆 Every Component Needs "use Client"

Incorrect.

App Router components are Server Components by default. Use `"use client"` when browser-side interactivity or client-only APIs are required.

### 🖆 Next.js Automatically Makes Every Website Fast

Incorrect.

Next.js provides optimization mechanisms, but poor data access, oversized client bundles, unnecessary rendering, and inefficient application architecture can still cause performance problems.

### 🖆 Next.js Automatically Provides a Database

Incorrect.

You must connect a database or external data service separately.

### 🖆 Server Components Cannot Use React

Incorrect.

Server Components are React components. They can use supported React features, but they cannot use client-only hooks such as `useState` or `useEffect`.

### 🖆 Client Components Only Render in the Browser

Incorrect.

Client Components can participate in initial server prerendering and are then hydrated in the browser.

### 🖆 Next.js Can Only Be Deployed on Vercel

Incorrect.

Next.js supports multiple deployment environments. The chosen environment must support the application's required framework features.

# 🗁 Best Practices

* Learn React fundamentals before going deeply into Next.js.
* Start new projects with the App Router unless you have a specific reason to use the Pages Router.
* Prefer Server Components when client-side interactivity is unnecessary.
* Use Client Components only where browser behavior is required.
* Keep database access and private credentials on the server.
* Separate UI components from application services and data-access logic.
* Understand caching before implementing data-heavy features.
* Use appropriate loading and error states.
* Validate and authorize every sensitive server-side operation.
* Use semantic HTML and accessible components.
* Measure performance rather than relying on assumptions.
* Read the official documentation when working with version-specific behavior.

# 🗁 Practical Exercises

* Explain the difference between React and Next.js in your own words.
* Identify three situations where Next.js is more useful than a basic React application.
* Create a diagram showing the relationship between a browser, Next.js server, and database.
* Explain the difference between Server Components and Client Components.
* Create a simple `app/page.js` component.
* Identify which application features require server-side execution.
* Compare the App Router and Pages Router.
* Describe how a request moves through a Next.js application.

# 🗁 Key Takeaways

* Next.js is a React framework for building modern web applications.
* It provides routing, rendering, data fetching, and backend capabilities.
* The App Router is the modern routing system and the primary focus of this curriculum.
* Server Components are the default in the App Router.
* Client Components provide browser-side interactivity.
* Next.js supports multiple rendering and caching strategies.
* It can be used for frontend and full-stack applications.
* It does not replace databases, backend fundamentals, or application security.
* Good architecture and implementation decisions remain essential for performance and maintainability.

# 🗁 Official Resources

* Next.js Documentation: <https://nextjs.org/docs>
* Next.js Learn: <https://nextjs.org/learn>
* Next.js GitHub Repository: <https://github.com/vercel/next.js>
* React Documentation: <https://react.dev/>
* Vercel Documentation: <https://vercel.com/docs>
