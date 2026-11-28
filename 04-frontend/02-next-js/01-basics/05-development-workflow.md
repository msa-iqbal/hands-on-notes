# Next.js Development Workflow

A consistent development workflow helps you build, test, debug, and maintain Next.js applications efficiently. It provides a repeatable process for moving from a development task to a verified production-ready change.

This guide covers the everyday development cycle, useful commands, debugging techniques, environment configuration, Git practices, and production verification.

# 🗁 Understanding the Development Workflow

A typical Next.js development workflow follows this sequence:

* Start the development server.
* Understand the task and identify the affected files.
* Implement components, routes, layouts, and application logic.
* Test changes in the browser.
* Inspect terminal output and browser errors.
* Run linting, type checking, and automated tests.
* Review changes and commit them to Git.
* Build the application to verify production compatibility.
* Deploy the verified application.

The development process is iterative. You may move between implementation, testing, and debugging several times before completing a feature.

# 🗁 Starting the Development Server

The development server provides a local environment for building and testing your application.

### 🖆 Start the Server

Run the following command from your Next.js project directory:

```bash
npm run dev
```

The command executes the `dev` script defined in `package.json`.

Example:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  }
}
```

After starting the server, Next.js displays information about the local development environment.

Example:

```text
▲ Next.js
- Local: http://localhost:3000

✓ Ready
```

Open the local URL in your browser.

### 🖆 Development Server Features

The development server provides several features that improve the development experience.

**Fast Refresh**

Fast Refresh updates the application when you modify React components. It attempts to preserve component state when possible.

**Hot Module Replacement**

The development environment can update changed modules without requiring a complete browser reload in many situations.

**Error Reporting**

Compilation errors and runtime errors are reported in the terminal and browser.

**Development Diagnostics**

Next.js provides additional development information to help identify configuration, routing, and rendering problems.

### 🖆 Stop the Development Server

Use the following keyboard shortcut in the terminal running the server:

```text
Ctrl + C
```

# 🗁 Daily Development Cycle

A reliable daily workflow makes development predictable and reduces unnecessary debugging.

### 🖆 Start With the Project

Before implementing a feature, inspect the project structure and understand where the relevant code belongs.

```bash
pwd
ls
```

Review important project files:

```text
app/
components/
lib/
public/
styles/
package.json
tsconfig.json
next.config.ts
```

The exact structure depends on the project.

### 🖆 Identify the Application Area

For an App Router project, routes and layouts are generally organized inside the `app/` directory.

Example:

```text
app/
├── layout.tsx
├── page.tsx
├── about/
│   └── page.tsx
└── dashboard/
    ├── layout.tsx
    └── page.tsx
```

Before editing, identify whether the task involves:

* A route or page.
* A shared layout.
* A reusable component.
* A Server Component.
* A Client Component.
* Data fetching.
* API integration.
* Styling or static assets.

Keeping responsibilities clear makes the application easier to maintain.

### 🖆 Implement the Feature

Create or update the relevant files.

For example, a reusable button:

```tsx
// components/ui/button.tsx

type ButtonProps = {
  children: React.ReactNode;
  onClick?: () => void;
};

export function Button({ children, onClick }: ButtonProps) {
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

Use the component inside a page:

```tsx
// app/page.tsx

import { Button } from "@/components/ui/button";

export default function HomePage() {
  return (
    <main>
      <h1>Welcome to Next.js</h1>

      <Button>
        Get Started
      </Button>
    </main>
  );
}
```

### 🖆 Verify the Changes

After implementing the feature:

* Open the relevant route in the browser.
* Verify the expected UI.
* Test interactive behavior.
* Check responsive layouts.
* Inspect terminal output.
* Check the browser console.
* Test error and loading states where applicable.

Do not assume that successful compilation means the feature works correctly.

# 🗁 Working With the App Router

The App Router uses filesystem conventions to define routes, layouts, loading interfaces, and error boundaries.

### 🖆 Create a Route

Create a directory inside `app/` and add a `page.tsx` file.

```text
app/
├── page.tsx
└── about/
    └── page.tsx
```

The following file creates the `/about` route:

```tsx
// app/about/page.tsx

export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>Learn more about our application.</p>
    </main>
  );
}
```

### 🖆 Create a Shared Layout

Layouts provide shared UI around multiple routes.

```tsx
// app/layout.tsx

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
          <nav>My Application</nav>
        </header>

        {children}

        <footer>Copyright 2026</footer>
      </body>
    </html>
  );
}
```

### 🖆 Organize Shared Components

Keep reusable components separate from route-specific components.

```text
components/
├── ui/
│   ├── button.tsx
│   ├── input.tsx
│   └── modal.tsx
├── layout/
│   ├── header.tsx
│   └── footer.tsx
└── features/
    └── dashboard/
        └── dashboard-card.tsx
```

This structure is an organizational convention, not a mandatory Next.js requirement.

# 🗁 Server Components and Client Components During Development

The App Router uses Server Components by default. Client Components are introduced when browser-side capabilities or client-side interactivity are required.

### 🖆 Start With Server Components

Use Server Components for:

* Fetching data on the server.
* Accessing server-only resources.
* Rendering content that does not require browser interactivity.
* Keeping sensitive operations away from the browser.
* Reducing unnecessary client-side JavaScript.

Example:

```tsx
// app/users/page.tsx

type User = {
  id: number;
  name: string;
};

export default async function UsersPage() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  if (!response.ok) {
    throw new Error("Failed to fetch users");
  }

  const users: User[] = await response.json();

  return (
    <main>
      <h1>Users</h1>

      <ul>
        {users.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </main>
  );
}
```

### 🖆 Introduce Client Components When Necessary

Use Client Components for:

* Event handlers.
* React state.
* Effects.
* Browser APIs.
* Interactive UI.
* Client-side subscriptions.

Example:

```tsx
// components/counter.tsx

"use client";

import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((value) => value + 1)}>
      Count: {count}
    </button>
  );
}
```

Import the component into a Server Component:

```tsx
// app/page.tsx

import { Counter } from "@/components/counter";

export default function HomePage() {
  return (
    <main>
      <h1>Home Page</h1>
      <Counter />
    </main>
  );
}
```

### 🖆 Keep Client Boundaries Small

Avoid adding `"use client"` to the root layout or every page without a clear reason.

Instead, isolate interactive functionality into smaller Client Components.

This approach helps reduce client-side JavaScript and preserves the advantages of Server Components.

# 🗁 Data Fetching During Development

Data fetching should be tested independently from the visual interface whenever practical.

### 🖆 Use a Development API

You can use a test API or mock data while developing a feature.

Example:

```tsx
const response = await fetch(
  "https://jsonplaceholder.typicode.com/posts"
);

if (!response.ok) {
  throw new Error("Unable to load posts");
}

const posts = await response.json();
```

For larger applications, consider:

* Mock Service Worker (MSW).
* Local fixture files.
* Development database records.
* Dedicated test API endpoints.

Mocking allows you to test loading, success, empty, and failure states without depending on real production data.

### 🖆 Handle Loading and Error States

Next.js supports special files for route-level loading and error interfaces.

Example structure:

```text
app/
└── dashboard/
    ├── page.tsx
    ├── loading.tsx
    └── error.tsx
```

Loading interface:

```tsx
// app/dashboard/loading.tsx

export default function Loading() {
  return <p>Loading dashboard...</p>;
}
```

Error interface:

```tsx
// app/dashboard/error.tsx

"use client";

export default function Error({
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <p>Something went wrong.</p>
      <button onClick={() => reset()}>
        Try Again
      </button>
    </div>
  );
}
```

The error boundary component must be a Client Component.

# 🗁 Environment Variables

Environment variables allow configuration to differ between development, testing, and production.

### 🖆 Create a Local Environment File

Create `.env.local` in the project root:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/myapp"
API_SECRET="your-development-secret"
NEXT_PUBLIC_API_URL="http://localhost:3000/api"
```

Next.js automatically loads supported `.env*` files.

### 🖆 Access Environment Variables on the Server

```tsx
// lib/database.ts

const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is not configured");
}
```

Server-only environment variables should remain on the server.

### 🖆 Expose Public Environment Variables

Variables prefixed with `NEXT_PUBLIC_` can be included in browser-side JavaScript.

Example:

```tsx
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

Never put database credentials, private API keys, or authentication secrets in public environment variables.

### 🖆 Restart After Environment Changes

When changing environment variables, restart the development server if the new values are not reflected.

```bash
Ctrl + C
npm run dev
```

Also ensure `.env.local` is excluded from Git.

# 🗁 Debugging and Error Handling

Debugging is an essential part of the development workflow.

### 🖆 Inspect Terminal Output

The terminal displays:

* Compilation errors.
* Missing module errors.
* TypeScript diagnostics.
* Server-side exceptions.
* Development server messages.

Example:

```text
Module not found: Can't resolve '@/components/header'
```

Check the import path, filename, directory structure, and TypeScript path aliases.

### 🖆 Use Browser Developer Tools

Open browser Developer Tools to inspect application behavior.

Common panels:

| Panel | Purpose |
| --- | --- |
| Console | JavaScript errors and logs |
| Network | HTTP requests and responses |
| Elements | DOM structure and styles |
| Sources | Debugging JavaScript |
| Application | Cookies, storage, and browser data |

### 🖆 Use Console Logging

For temporary debugging:

```tsx
console.log("Current user:", user);
console.error("Request failed:", error);
console.table(users);
```

Remove unnecessary debugging statements before committing production code.

### 🖆 Use Breakpoints

Browser Developer Tools allow you to pause JavaScript execution and inspect:

* Variable values.
* Call stacks.
* Function execution.
* Conditional branches.
* Runtime state.

For server-side debugging, use your IDE's Node.js debugging support or temporary server-side logs.

# 🗁 TypeScript, Linting, and Code Quality

Static analysis catches many problems before the application reaches production.

### 🖆 Run TypeScript Checks

Run:

```bash
npx tsc --noEmit
```

This checks TypeScript types without generating JavaScript output.

It is particularly useful for catching:

* Incorrect function arguments.
* Invalid component props.
* Missing properties.
* Incorrect return types.
* Potentially undefined values.

### 🖆 Run ESLint

For projects configured with ESLint:

```bash
npx eslint .
```

ESLint identifies code-quality issues and potential programming mistakes.

You can also define scripts in `package.json`:

```json
{
  "scripts": {
    "lint": "eslint .",
    "typecheck": "tsc --noEmit"
  }
}
```

Then execute:

```bash
npm run lint
npm run typecheck
```

The exact lint configuration depends on your project's Next.js version and tooling.

### 🖆 Format Code

Use a consistent formatting tool such as Prettier.

Install it:

```bash
npm install -D prettier
```

Format the project:

```bash
npx prettier --write .
```

You can also configure editor format-on-save to keep formatting consistent.

# 🗁 Testing During Development

Testing verifies that application behavior matches expectations.

### 🖆 Manual Testing

Manually verify:

* Routes load correctly.
* Navigation works.
* Forms accept valid input.
* Invalid input produces useful feedback.
* Buttons trigger the expected actions.
* Responsive layouts work.
* Loading and error states appear correctly.
* Authentication and authorization behave correctly.

### 🖆 Automated Testing

Depending on the project, use:

* Vitest or Jest for unit tests.
* React Testing Library for component tests.
* Playwright or Cypress for end-to-end tests.

Example command:

```bash
npm run test
```

The actual command depends on the scripts configured in `package.json`.

### 🖆 Test Different Application States

For a data-driven component, test more than the successful response.

Consider:

* Loading state.
* Successful response.
* Empty response.
* Invalid response.
* Network failure.
* Unauthorized response.
* Unexpected server error.

This helps prevent applications that work only under ideal conditions.

# 🗁 Git Workflow

Git should be part of the regular development process, not something used only at the end of a project.

### 🖆 Check the Current State

```bash
git status
```

Review modified and untracked files before making a commit.

### 🖆 Create a Feature Branch

```bash
git switch -c feature/user-dashboard
```

Keep feature work isolated from the main branch.

### 🖆 Review Changes

```bash
git diff
git status
```

Check for:

* Unnecessary files.
* Debugging statements.
* Accidentally included secrets.
* Generated build artifacts.
* Unrelated changes.

### 🖆 Commit Changes

```bash
git add .
git commit -m "feat: add user dashboard"
```

Use meaningful commit messages that describe the actual change.

### 🖆 Integrate the Feature

Push the branch:

```bash
git push -u origin feature/user-dashboard
```

Then create a pull request and review the changes before merging.

# 🗁 Production Build Verification

Development mode and production mode behave differently.

Development mode prioritizes fast feedback and diagnostics. Production mode uses optimized output and production rendering behavior.

A successful development session does not guarantee that the production build will succeed.

### 🖆 Create a Production Build

Run:

```bash
npm run build
```

Next.js compiles and optimizes the application for production.

This process can reveal:

* Build-time errors.
* Type errors.
* Invalid route configuration.
* Server and Client Component boundary problems.
* Missing environment variables.
* Rendering-related problems.

### 🖆 Start the Production Server

After a successful build:

```bash
npm run start
```

This runs the production server using the generated build output.

By default, the production server uses port `3000`, unless configured otherwise.

### 🖆 Understand the `.next/` Directory

Next.js generates its build artifacts inside `.next/`.

It can contain:

* Compiled application output.
* Build manifests.
* Route information.
* Cached build data.
* Server and client assets.

Do not manually edit files inside `.next/`. They are generated and may be replaced during subsequent builds.

The `.next/` directory is normally excluded from Git.

# 🗁 Common Development Commands

| Command | Purpose |
| --- | --- |
| `npm install` | Install project dependencies |
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run start` | Start production server |
| `npm run lint` | Run configured ESLint script |
| `npx tsc --noEmit` | Check TypeScript types |
| `npm run test` | Run configured tests |
| `git status` | Inspect Git working tree |
| `git diff` | Review uncommitted changes |

These commands assume the corresponding scripts or tools are configured in the project.

# 🗁 Troubleshooting Common Problems

### 🖆 Port Already in Use

**Problem:**

```text
Error: Port 3000 is already in use
```

Another process is using the default port.

**Solution:**

Start Next.js on another port:

```bash
npm run dev -- --port 3001
```

Then visit:

```text
http://localhost:3001
```

Alternatively, stop the process occupying port `3000`.

### 🖆 Module Not Found

**Problem:**

```text
Module not found: Can't resolve '@/components/button'
```

**Possible causes:**

* Incorrect import path.
* Incorrect filename capitalization.
* Missing dependency.
* Incorrect TypeScript path alias.
* File does not exist.

**Solution:**

Verify the file location and import statement.

For example:

```tsx
import { Button } from "@/components/ui/button";
```

### 🖆 Hydration Mismatch

**Problem:**

The server-rendered HTML does not match the initial browser-rendered HTML.

**Common causes:**

* Using `Date.now()` during rendering.
* Using `Math.random()` during rendering.
* Rendering different content based on browser-only values.
* Invalid HTML nesting.
* Browser extensions modifying the DOM.

**Solution:**

Ensure the initial server and client output is consistent.

Move browser-dependent operations into appropriate Client Component effects when necessary.

### 🖆 Server and Client Component Boundary Error

**Problem:**

A component uses browser APIs, state, or event handlers without being declared as a Client Component.

**Solution:**

Add the directive at the top of the relevant component file:

```tsx
"use client";
```

Keep the directive limited to components that actually require client-side functionality.

### 🖆 Environment Variable Not Available

**Problem:**

An environment variable returns `undefined`.

**Possible causes:**

* Incorrect variable name.
* Incorrect `.env.local` location.
* Missing value.
* Development server was not restarted.
* Variable is accessed in the wrong runtime context.

**Solution:**

Verify the variable name and file location, then restart the server.

### 🖆 Stale Development Cache

**Problem:**

Unexpected behavior continues after changes to generated or cached development output.

**Solution:**

Stop the development server and, when appropriate, remove the generated `.next/` directory:

```bash
rm -rf .next
npm run dev
```

On Windows PowerShell:

```powershell
Remove-Item -Recurse -Force .next
npm run dev
```

This removes generated output, not source files. Next.js will regenerate it.

### 🖆 Production Build Failure

**Problem:**

The application works in development but fails during `npm run build`.

**Possible causes:**

* Missing environment variables.
* Type errors.
* Invalid imports.
* Server-side rendering incompatibilities.
* Incorrect route configuration.
* Build-time data fetching failures.

**Solution:**

Read the complete build output, locate the first meaningful error, fix it, and run the build again.

Do not treat the final error message as necessarily the root cause.

# 🗁 Recommended Development Practices

### 🖆 Keep the Project Organized

Use clear separation between:

* Route-specific code.
* Shared UI components.
* Feature modules.
* Data access logic.
* Validation schemas.
* Application configuration.
* Utility functions.

Avoid placing all application logic inside a single page component.

### 🖆 Keep Secrets Private

Never commit:

* Database credentials.
* Private API keys.
* Authentication secrets.
* Private certificates.
* Production access tokens.

Use environment variables and secure deployment configuration.

### 🖆 Separate Development and Production Data

Use separate development and production databases whenever possible.

Avoid destructive development tests against production data.

Use test records, isolated databases, and controlled migrations.

### 🖆 Avoid Editing Generated Files

Do not manually modify:

* `.next/` output.
* Generated build manifests.
* Dependency files inside `node_modules/`.

Modify source files and configuration instead.

### 🖆 Keep Dependencies Under Control

Review dependencies before installing them.

Use the package manager's lockfile to maintain reproducible dependency versions.

For example:

```bash
npm install
```

Commit `package-lock.json` so other developers can install a consistent dependency tree.

### 🖆 Verify Before Committing

A useful verification sequence is:

```bash
npm run lint
npx tsc --noEmit
npm run test
npm run build
```

Run the commands that are configured and relevant to the project.

# 🗁 Example: Complete Feature Development Workflow

Suppose you need to implement a user dashboard.

### 🖆 Start the Project

```bash
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

### 🖆 Create a Feature Branch

```bash
git switch -c feature/user-dashboard
```

### 🖆 Create the Route Structure

```text
app/
└── dashboard/
    ├── page.tsx
    ├── loading.tsx
    └── error.tsx

components/
└── dashboard/
    ├── dashboard-header.tsx
    └── dashboard-card.tsx
```

### 🖆 Implement the Feature

Build the dashboard page, reusable cards, and required data-fetching logic.

Use Server Components for server-side data access and Client Components only for interactive features.

### 🖆 Test the Application

Verify:

* Dashboard route loads.
* Dashboard data appears correctly.
* Loading state works.
* Error state works.
* Interactive components behave correctly.
* Responsive layout works.

### 🖆 Run Quality Checks

```bash
npm run lint
npx tsc --noEmit
npm run test
```

### 🖆 Verify Production Build

```bash
npm run build
npm run start
```

Open the production server and test the dashboard again.

### 🖆 Commit and Push

```bash
git add .
git commit -m "feat: implement user dashboard"
git push -u origin feature/user-dashboard
```

Create a pull request for review.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Small Application

Create a Next.js application containing:

* Home page.
* About page.
* Dashboard page.
* Shared navigation.
* Reusable button component.
* Interactive counter.
* Server-side data-fetching component.
* Loading interface.
* Error interface.

### 🖆 Exercise: Configure Environments

Create `.env.local` with:

```env
DATABASE_URL="postgresql://localhost:5432/dev_db"
NEXT_PUBLIC_APP_NAME="Development App"
```

Read the variables in the appropriate server and client contexts.

Verify that private environment variables are not exposed to browser code.

### 🖆 Exercise: Debug Common Errors

Intentionally introduce and fix these problems:

* Incorrect component import.
* Missing environment variable.
* Incorrect Client Component boundary.
* Port conflict.
* TypeScript error.
* Hydration mismatch.

Observe how each problem appears in the terminal, browser, or build output.

### 🖆 Exercise: Complete the Production Workflow

Complete the following process:

* Create a feature branch.
* Implement a new route.
* Add reusable components.
* Test the route.
* Run linting and type checking.
* Create a production build.
* Run the production server.
* Commit and push your changes.

# 🗁 Key Takeaways

* Use `npm run dev` for everyday development.
* Fast Refresh makes component development faster.
* Organize routes and layouts using App Router conventions.
* Prefer Server Components and introduce Client Components only when needed.
* Keep environment variables and secrets properly separated.
* Use browser DevTools and terminal output to debug problems.
* Run linting, type checking, and tests regularly.
* Use Git branches and meaningful commits.
* Verify the application with `npm run build`.
* Test production behavior using `npm run start`.
* Never manually modify generated `.next/` files.

A disciplined development workflow improves code quality, debugging efficiency, collaboration, and production reliability.
