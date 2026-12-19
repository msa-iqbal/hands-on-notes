# Set Up a Next.js Project

Next.js is a React framework for building full-stack web applications. It provides file-system routing, server-side rendering, static generation, React Server Components, API endpoints, image optimization, and production build tooling.

This recipe explains how to create a Next.js application using TypeScript and the App Router, organize its architecture, configure layouts and pages, work with Server and Client Components, manage environment variables, implement API routes, and prepare the application for production.

# 🗁 Prerequisites

Before starting, ensure that the following tools are installed:

* Node.js version supported by the current Next.js release.
* npm, pnpm, yarn, or Bun.
* Git.
* Visual Studio Code or another code editor.
* Basic knowledge of React, JavaScript, TypeScript, HTML, and CSS.

Verify the installed versions:

```bash
node --version
npm --version
git --version
```

Familiarity with React components, hooks, props, and state is particularly useful.

# 🗁 Create a Next.js Application

### 🖆 Create the Project with create-next-app

Use the official Next.js project generator:

```bash
npx create-next-app@latest my-next-app
```

The setup wizard asks about project configuration. A practical selection for a new TypeScript application is:

| Option | Recommended Selection |
|---|---|
| TypeScript | Yes |
| ESLint | Yes |
| React Compiler | Optional |
| Tailwind CSS | Based on project requirements |
| `src/` directory | Yes |
| App Router | Yes |
| Import alias | `@/*` |

The available prompts may change between Next.js versions.

Navigate into the project:

```bash
cd my-next-app
```

Install dependencies if the generator did not install them automatically:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

The Next.js starter page should appear in the browser.

### 🖆 Create a Project Without Interactive Prompts

You can provide common configuration options directly:

```bash
npx create-next-app@latest my-next-app \
  --typescript \
  --eslint \
  --tailwind \
  --src-dir \
  --app \
  --import-alias "@/*"
```

Review the generated project and configuration before starting development.

# 🗁 Understand the Next.js Project Structure

A typical project created with the App Router and `src/` directory looks like this:

```text
my-next-app/
├── public/
│   ├── images/
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── globals.css
│   │   ├── loading.tsx
│   │   ├── error.tsx
│   │   └── not-found.tsx
│   ├── components/
│   ├── features/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── types/
│   └── utils/
├── .gitignore
├── eslint.config.mjs
├── next.config.ts
├── package.json
├── package-lock.json
├── postcss.config.mjs
└── tsconfig.json
```

### 🖆 Important Directories and Files

| Path | Responsibility |
|---|---|
| `public/` | Static assets served directly |
| `src/app/` | App Router routes, layouts, pages, and route-level files |
| `src/components/` | Reusable UI components |
| `src/features/` | Feature-specific application modules |
| `src/hooks/` | Shared custom React hooks |
| `src/lib/` | Configured libraries and integrations |
| `src/services/` | API and external service integrations |
| `src/types/` | Shared TypeScript types |
| `src/utils/` | General-purpose helper functions |
| `next.config.ts` | Next.js configuration |
| `tsconfig.json` | TypeScript configuration |
| `package.json` | Dependencies and scripts |

Next.js does not require every suggested directory. Introduce additional folders as the application grows.

# 🗁 Understand the App Router

The App Router uses the filesystem to define routes.

Each folder inside `app/` represents a route segment. A special `page.tsx` file makes that segment publicly accessible as a page.

### 🖆 Basic Route Structure

```text
src/app/
├── page.tsx
├── about/
│   └── page.tsx
├── contact/
│   └── page.tsx
└── dashboard/
    ├── page.tsx
    └── settings/
        └── page.tsx
```

This structure creates the following routes:

| File | URL |
|---|---|
| `app/page.tsx` | `/` |
| `app/about/page.tsx` | `/about` |
| `app/contact/page.tsx` | `/contact` |
| `app/dashboard/page.tsx` | `/dashboard` |
| `app/dashboard/settings/page.tsx` | `/dashboard/settings` |

### 🖆 Create the Home Page

Open `src/app/page.tsx`:

```tsx
export default function HomePage() {
  return (
    <main>
      <h1>Welcome to Next.js</h1>
      <p>My first Next.js application.</p>
    </main>
  )
}
```

A page component is the UI rendered for its corresponding route.

### 🖆 Create an About Page

Create `src/app/about/page.tsx`:

```tsx
export default function AboutPage() {
  return (
    <main>
      <h1>About Us</h1>
      <p>This is the about page.</p>
    </main>
  )
}
```

Visit:

```text
http://localhost:3000/about
```

# 🗁 Configure Root Layouts

The root layout defines the shared HTML structure and UI surrounding application pages.

Open `src/app/layout.tsx`:

```tsx
import type { Metadata } from 'next'
import './globals.css'

export const metadata: Metadata = {
  title: {
    default: 'My Next.js Application',
    template: '%s | My Next.js Application',
  },
  description: 'A modern application built with Next.js.',
}

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode
}>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

Important concepts:

* The root layout is required for the App Router.
* `children` represents the active route content.
* Metadata configures page title and description.
* Global CSS can be imported from the root layout.
* The root layout must define the document's `html` and `body` elements.

### 🖆 Create a Shared Navigation Component

Create `src/components/Navigation.tsx`:

```tsx
import Link from 'next/link'

export default function Navigation() {
  return (
    <nav aria-label="Main navigation">
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/contact">Contact</Link>
    </nav>
  )
}
```

Import it into the root layout:

```tsx
import type { Metadata } from 'next'
import Navigation from '@/components/Navigation'
import './globals.css'

export const metadata: Metadata = {
  title: 'My Next.js Application',
  description: 'A Next.js application.',
}

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode
}>) {
  return (
    <html lang="en">
      <body>
        <Navigation />
        {children}
      </body>
    </html>
  )
}
```

Use `next/link` for internal navigation. It enables client-side navigation and integrates with Next.js routing.

# 🗁 Understand Server and Client Components

The App Router uses React Server Components by default.

A component without a `"use client"` directive is a Server Component when used in the App Router component tree.

### 🖆 Server Components

Server Components execute on the server and can:

* Fetch data from databases or external services.
* Access server-side resources.
* Keep server-only dependencies out of the browser bundle.
* Render UI without shipping the component implementation as client-side JavaScript.

Example:

```tsx
interface User {
  id: number
  name: string
  email: string
}

async function getUsers(): Promise<User[]> {
  const response = await fetch('https://jsonplaceholder.typicode.com/users', {
    cache: 'no-store',
  })

  if (!response.ok) {
    throw new Error('Failed to fetch users')
  }

  return response.json()
}

export default async function UsersPage() {
  const users = await getUsers()

  return (
    <main>
      <h1>Users</h1>

      <ul>
        {users.map((user) => (
          <li key={user.id}>
            <strong>{user.name}</strong>
            <p>{user.email}</p>
          </li>
        ))}
      </ul>
    </main>
  )
}
```

This page fetches data on the server. The example uses `cache: 'no-store'` to request fresh data rather than reuse a cached response.

### 🖆 Client Components

Client Components are required when a component needs browser-side interactivity, such as:

* React state.
* Event handlers.
* Effects.
* Browser APIs.
* Client-side hooks.
* Interactive form controls.

Add the `"use client"` directive at the top of the module.

Create `src/components/Counter.tsx`:

```tsx
'use client'

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)

  return (
    <section>
      <h2>Counter</h2>

      <p>Current value: {count}</p>

      <button onClick={() => setCount((value) => value + 1)}>
        Increase
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </section>
  )
}
```

Use it inside a Server Component:

```tsx
import Counter from '@/components/Counter'

export default function HomePage() {
  return (
    <main>
      <h1>Next.js Application</h1>
      <Counter />
    </main>
  )
}
```

### 🖆 Server and Client Component Comparison

| Feature | Server Component | Client Component |
|---|---|---|
| Default in App Router | Yes | No |
| Server-side data access | Yes | Through APIs or passed data |
| React state and effects | No | Yes |
| Browser event handlers | No | Yes |
| Browser APIs | No | Yes |
| Client JavaScript for component logic | Not shipped as client component code | Required |
| Access to server-only secrets | Yes, when handled securely | No |

A Client Component can still be pre-rendered on the server during an initial request. The distinction concerns the component's execution and capabilities, not simply whether HTML is generated on the server.

### 🖆 Component Rendering Architecture

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Next.js App Router"]
    B --> C["Root Layout"]
    C --> D["Server Component Tree"]
    D --> E["Fetch Server Data"]
    E --> F["Render Initial UI"]
    F --> G["Client Component Boundaries"]
    G --> H["Browser Hydration"]
    H --> I["Interactive Application"]
```

Prefer Server Components for static presentation and server-side data access. Introduce Client Components only where interactivity or browser capabilities are required.

# 🗁 Organize Server and Client Code

Keep server-only logic separate from browser-facing code.

A possible structure:

```text
src/
├── app/
│   ├── users/
│   │   └── page.tsx
│   └── api/
│       └── users/
│           └── route.ts
├── components/
│   ├── UserList.tsx
│   └── UserSearch.tsx
├── lib/
│   ├── db.ts
│   └── server/
│       └── users.ts
├── services/
│   └── user-api.ts
└── types/
    └── user.ts
```

Use the `server-only` package to prevent accidental imports of sensitive server modules into client-side code:

```bash
npm install server-only
```

Example `src/lib/server/users.ts`:

```ts
import 'server-only'

export async function getPrivateUserData() {
  // Access a database or another protected resource here.
}
```

This is useful for database access, private API clients, and server-side configuration.

# 🗁 Create Dynamic Routes

Dynamic route segments allow a page to handle variable URL parameters.

### 🖆 Create a Dynamic Route

Create:

```text
src/app/products/[id]/page.tsx
```

Example:

```tsx
interface ProductPageProps {
  params: Promise<{
    id: string
  }>
}

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params

  return (
    <main>
      <h1>Product Details</h1>
      <p>Product ID: {id}</p>
    </main>
  )
}
```

Visit:

```text
http://localhost:3000/products/123
```

The page receives `123` as its `id` parameter.

The asynchronous `params` type is used by current Next.js versions. Older versions may expose route parameters synchronously, so follow the API for the installed release.

### 🖆 Dynamic Route Patterns

| Pattern | Example URL | Description |
|---|---|---|
| `[id]` | `/products/123` | One dynamic segment |
| `[...slug]` | `/docs/a/b` | One or more segments |
| `[[...slug]]` | `/docs` or `/docs/a` | Optional catch-all segments |

# 🗁 Add Loading and Error States

The App Router provides special files for route-level loading and error handling.

### 🖆 Loading UI

Create `src/app/loading.tsx`:

```tsx
export default function Loading() {
  return (
    <main aria-live="polite">
      <p>Loading...</p>
    </main>
  )
}
```

Next.js can display this loading UI while the route segment's content is loading.

### 🖆 Error Boundary

Create `src/app/error.tsx`:

```tsx
'use client'

interface ErrorPageProps {
  error: Error & {
    digest?: string
  }
  reset: () => void
}

export default function ErrorPage({
  error,
  reset,
}: ErrorPageProps) {
  return (
    <main>
      <h1>Something went wrong</h1>
      <p>{error.message}</p>

      <button onClick={() => reset()}>
        Try again
      </button>
    </main>
  )
}
```

The `error.tsx` file defines a route-segment error boundary. It must be a Client Component.

Avoid exposing sensitive internal exception details to end users in production. Log appropriate diagnostic information on the server and display a safe message.

### 🖆 Not Found Page

Create `src/app/not-found.tsx`:

```tsx
import Link from 'next/link'

export default function NotFound() {
  return (
    <main>
      <h1>404 - Page Not Found</h1>
      <p>The requested page could not be found.</p>
      <Link href="/">Return Home</Link>
    </main>
  )
}
```

For a resource that does not exist, use `notFound()` from `next/navigation`:

```tsx
import { notFound } from 'next/navigation'

export default async function ProductPage() {
  const product = null

  if (!product) {
    notFound()
  }

  return <h1>Product Details</h1>
}
```

# 🗁 Configure Metadata and SEO

Next.js provides a metadata API for page titles, descriptions, social sharing information, and other SEO-related metadata.

### 🖆 Static Metadata

In a page or layout:

```tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'About Us',
  description: 'Learn more about our organization.',
  keywords: ['company', 'about', 'organization'],
}
```

### 🖆 Dynamic Metadata

Use `generateMetadata` when metadata depends on route data.

Example:

```tsx
import type { Metadata } from 'next'

interface ProductPageProps {
  params: Promise<{
    id: string
  }>
}

export async function generateMetadata({
  params,
}: ProductPageProps): Promise<Metadata> {
  const { id } = await params

  return {
    title: `Product ${id}`,
    description: `Details for product ${id}.`,
  }
}

export default async function ProductPage({
  params,
}: ProductPageProps) {
  const { id } = await params

  return <h1>Product {id}</h1>
}
```

Metadata exports and `generateMetadata` belong in Server Components, not Client Components.

# 🗁 Use Next.js Image Optimization

Next.js provides the `Image` component for optimized image delivery.

Example:

```tsx
import Image from 'next/image'

export default function HomePage() {
  return (
    <main>
      <h1>Welcome</h1>

      <Image
        src="/images/banner.jpg"
        alt="Application banner"
        width={1200}
        height={600}
      />
    </main>
  )
}
```

Place the image in:

```text
public/images/banner.jpg
```

The `Image` component supports responsive sizing, optimization, lazy loading, and layout stability.

For remote images, configure allowed remote sources in `next.config.ts`.

Example:

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.example.com',
        pathname: '/products/**',
      },
    ],
  },
}

export default nextConfig
```

Use narrowly scoped remote patterns. Avoid allowing arbitrary external image hosts unless the application requires them.

# 🗁 Configure Environment Variables

Next.js supports environment variables through `.env` files.

Create `.env.local`:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/app
API_SECRET=replace-with-a-private-value
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/api
```

Access server-side variables:

```ts
const databaseUrl = process.env.DATABASE_URL
```

Access public variables:

```ts
const apiBaseUrl = process.env.NEXT_PUBLIC_API_BASE_URL
```

### 🖆 Public and Private Variables

| Variable | Availability |
|---|---|
| `DATABASE_URL` | Server only |
| `API_SECRET` | Server only |
| `NEXT_PUBLIC_API_BASE_URL` | Browser and server |

Variables prefixed with `NEXT_PUBLIC_` are inlined into browser-side JavaScript during the build. They must never contain secrets.

Add `.env.local` to `.gitignore` if it is not already excluded.

Do not commit production credentials or private environment files to Git.

# 🗁 Create API Route Handlers

The App Router supports HTTP endpoints through `route.ts` files.

Create:

```text
src/app/api/health/route.ts
```

Example:

```ts
import { NextResponse } from 'next/server'

export async function GET() {
  return NextResponse.json({
    status: 'ok',
    service: 'next-api',
  })
}
```

Start the development server and visit:

```text
http://localhost:3000/api/health
```

Expected response:

```json
{
  "status": "ok",
  "service": "next-api"
}
```

### 🖆 Handle POST Requests

Update `src/app/api/health/route.ts`:

```ts
import { NextResponse } from 'next/server'

export async function GET() {
  return NextResponse.json({
    status: 'ok',
  })
}

export async function POST(request: Request) {
  const body = await request.json()

  return NextResponse.json(
    {
      message: 'Data received',
      data: body,
    },
    {
      status: 201,
    },
  )
}
```

Test the endpoint:

```bash
curl -X POST http://localhost:3000/api/health \
  -H "Content-Type: application/json" \
  -d '{"name":"John"}'
```

In a real application, validate request bodies, authenticate protected operations, authorize access, and handle malformed input before processing data.

# 🗁 Configure TypeScript Path Aliases

The Next.js generator commonly configures the `@/*` alias automatically.

Review `tsconfig.json`:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

Now import application modules using:

```tsx
import Navigation from '@/components/Navigation'
import type { User } from '@/types/user'
```

Merge alias configuration into the existing file rather than replacing the generated TypeScript settings.

# 🗁 Configure Next.js

The `next.config.ts` file controls framework configuration.

Example:

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  poweredByHeader: false,
}

export default nextConfig
```

The `poweredByHeader` option disables the default `X-Powered-By` response header.

Other configuration options include:

* Image optimization.
* Redirects and rewrites.
* Headers.
* Build behavior.
* Internationalization-related routing configuration.
* Experimental features.

Use only options supported by the installed Next.js release. Restart the development server after modifying the configuration.

# 🗁 Configure Application Scripts

A typical `package.json` contains:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "typecheck": "tsc --noEmit"
  }
}
```

### 🖆 Script Responsibilities

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Generates the production build |
| `npm run start` | Starts the production server |
| `npm run lint` | Runs ESLint |
| `npm run typecheck` | Checks TypeScript types |

Depending on the generated template and Next.js version, linting may be configured through a separate ESLint command rather than a built-in Next.js command.

# 🗁 Build and Run the Production Application

### 🖆 Create a Production Build

Run:

```bash
npm run build
```

Next.js compiles and optimizes the application.

### 🖆 Start the Production Server

Run:

```bash
npm run start
```

The production server normally listens on:

```text
http://localhost:3000
```

### 🖆 Understand the Production Workflow

```mermaid
flowchart TD
    A["Application Source"] --> B["TypeScript and ESLint Checks"]
    B --> C["Next.js Build"]
    C --> D["Compile Server Components"]
    D --> E["Generate Client Assets"]
    E --> F["Optimize Routes and Assets"]
    F --> G["Production Output"]
    G --> H["Deploy to Hosting Environment"]
    H --> I["Start Next.js Server"]
```

Test the production build before deployment. Development behavior and production rendering can differ.

# 🗁 Understand Rendering and Data Fetching

Next.js supports several rendering and caching strategies.

### 🖆 Server-Side Rendering

Server-side rendering produces HTML on the server for a request.

Use request-time rendering when the page depends on fresh or request-specific data.

Example:

```tsx
async function getDashboardData() {
  const response = await fetch('https://api.example.com/dashboard', {
    cache: 'no-store',
  })

  if (!response.ok) {
    throw new Error('Failed to load dashboard')
  }

  return response.json()
}

export default async function DashboardPage() {
  const dashboard = await getDashboardData()

  return (
    <main>
      <h1>Dashboard</h1>
      <pre>{JSON.stringify(dashboard, null, 2)}</pre>
    </main>
  )
}
```

### 🖆 Static Rendering

Static rendering is suitable for pages whose output can be generated ahead of time and reused.

Examples include:

* Documentation pages.
* Marketing pages.
* Public informational pages.
* Static product descriptions.

### 🖆 Revalidation

Revalidation allows cached data or generated content to be refreshed according to a configured policy.

Example:

```tsx
async function getPosts() {
  const response = await fetch('https://api.example.com/posts', {
    next: {
      revalidate: 60,
    },
  })

  if (!response.ok) {
    throw new Error('Failed to fetch posts')
  }

  return response.json()
}
```

This requests a revalidation interval of 60 seconds.

Caching and rendering defaults have changed across Next.js releases. Specify caching behavior explicitly when correctness depends on freshness, and consult the documentation for the installed version.

# 🗁 Add Navigation Between Pages

Use the Next.js `Link` component for internal navigation.

Example:

```tsx
import Link from 'next/link'

export default function HomePage() {
  return (
    <main>
      <h1>Home</h1>

      <nav>
        <Link href="/about">About</Link>
        <Link href="/dashboard">Dashboard</Link>
      </nav>
    </main>
  )
}
```

For programmatic navigation inside a Client Component, use `useRouter` from `next/navigation`.

Example:

```tsx
'use client'

import { useRouter } from 'next/navigation'

export default function LoginButton() {
  const router = useRouter()

  function handleLogin() {
    router.push('/dashboard')
  }

  return <button onClick={handleLogin}>Continue</button>
}
```

Use `router.replace()` when navigation should replace the current history entry. Avoid using router methods with untrusted URLs.

# 🗁 Add a Nested Layout

Layouts allow route groups to share a common interface.

Create:

```text
src/app/dashboard/
├── layout.tsx
├── page.tsx
└── settings/
    └── page.tsx
```

Example `src/app/dashboard/layout.tsx`:

```tsx
import Link from 'next/link'

export default function DashboardLayout({
  children,
}: Readonly<{
  children: React.ReactNode
}>) {
  return (
    <section>
      <aside>
        <nav aria-label="Dashboard navigation">
          <Link href="/dashboard">Overview</Link>
          <Link href="/dashboard/settings">Settings</Link>
        </nav>
      </aside>

      <div>{children}</div>
    </section>
  )
}
```

Both dashboard pages share the dashboard layout.

# 🗁 Test the Application

Next.js applications can be tested at different levels.

Recommended tools include:

| Tool | Purpose |
|---|---|
| Vitest | Unit and component tests |
| Jest | Unit and component tests |
| React Testing Library | Component behavior testing |
| Playwright | Browser-based end-to-end testing |
| Cypress | Browser-based end-to-end testing |

For a practical project:

* Test reusable components independently.
* Test form validation and user interactions.
* Test route behavior.
* Test API handlers.
* Verify authentication and authorization.
* Run production builds in CI.

A simple component test can use React Testing Library and a compatible test environment. Follow the Next.js testing documentation for framework-specific configuration.

# 🗁 Deployment Considerations

Next.js applications can be deployed to several hosting environments.

| Platform | Deployment Model |
|---|---|
| Vercel | Managed Next.js hosting |
| Node.js server | Self-hosted Next.js server |
| Docker | Containerized application |
| Cloud platform | Managed or self-managed infrastructure |
| Static hosting | Exported static output when supported by application features |

A standard Node.js deployment uses:

```bash
npm ci
npm run build
npm run start
```

The production environment must provide the required runtime environment variables.

Not every Next.js feature works with static export. Features that require a Next.js server, such as certain dynamic rendering or server-side request handling capabilities, need an appropriate server deployment model.

# 🗁 Troubleshooting

### 🖆 Port Already in Use

**Problem:** Next.js cannot start because port 3000 is occupied.

**Solution:**

Start on another port:

```bash
npm run dev -- --port 3001
```

Open:

```text
http://localhost:3001
```

### 🖆 Module Not Found

**Problem:** Next.js cannot resolve an imported module.

**Solution:**

* Verify the import path.
* Check filename capitalization.
* Confirm the dependency is installed.
* Verify TypeScript path aliases.
* Restart the development server.

### 🖆 Client Component Hook Error

**Problem:** React reports that a hook is being used in a Server Component.

**Solution:**

Add the directive at the top of the component module:

```tsx
'use client'
```

Use it only when the component actually needs client-side capabilities.

### 🖆 Environment Variable Is Undefined

**Problem:** An environment variable returns `undefined`.

**Solution:**

* Check the variable name.
* Confirm the correct `.env` file is present.
* Restart the development server.
* Confirm public variables use the `NEXT_PUBLIC_` prefix.
* Verify that the production environment has the required variables configured.

### 🖆 Hydration Mismatch

**Problem:** The browser reports that server-rendered HTML does not match the client-rendered output.

**Common causes:**

* Rendering different content based on browser-only values.
* Using timestamps or random values during rendering.
* Invalid HTML nesting.
* Reading browser storage during the initial render.
* Using locale-dependent formatting with inconsistent environments.

**Solution:**

* Keep the initial server and client output consistent.
* Access browser-only APIs inside effects or event handlers.
* Avoid non-deterministic rendering.
* Correct invalid HTML.
* Use a Client Component when browser interaction is required.

Do not suppress hydration warnings as a general fix. Identify and correct the source of the mismatch.

### 🖆 Production Build Fails

**Problem:** `npm run build` reports compilation or type errors.

**Solution:**

Run the checks separately:

```bash
npx tsc --noEmit
npm run lint
```

Inspect the error output and resolve missing dependencies, incorrect imports, invalid types, and configuration issues.

### 🖆 Stale Data Appears

**Problem:** A page displays older data than expected.

**Solution:**

* Review the `fetch` caching options.
* Check route rendering behavior.
* Verify revalidation configuration.
* Inspect any upstream API or CDN cache.
* Use an explicit freshness strategy for data that must be current.

# 🗁 Best Practices

* Use the App Router for new Next.js applications unless a project has a specific reason to use the Pages Router.
* Prefer Server Components by default.
* Use Client Components only for browser-side interaction.
* Keep server-only code and secrets outside client component modules.
* Use `next/link` for internal navigation.
* Use `next/image` for appropriate image optimization.
* Define metadata for important pages.
* Validate all incoming API data.
* Implement authentication and authorization on the server.
* Specify caching and revalidation behavior deliberately.
* Use loading and error boundaries for resilient user experiences.
* Keep route-specific logic close to its route.
* Use environment variables for deployment configuration.
* Never expose secrets through `NEXT_PUBLIC_` variables.
* Run tests, linting, type checks, and production builds in CI.
* Monitor server-side errors and application performance.

# 🗁 Setup Checklist

Use this checklist to verify that the Next.js project is ready for development.

* [ ] Node.js and package manager are installed.
* [ ] Next.js project is created.
* [ ] TypeScript is configured.
* [ ] ESLint is configured.
* [ ] App Router is enabled.
* [ ] Project structure is organized.
* [ ] Root layout is configured.
* [ ] Home and additional routes work.
* [ ] Shared navigation is implemented.
* [ ] Server and Client Components are used appropriately.
* [ ] Dynamic routes are configured where needed.
* [ ] Loading and error states are implemented.
* [ ] Metadata is configured.
* [ ] Environment variables are configured securely.
* [ ] API route handlers work where required.
* [ ] Production build completes successfully.
* [ ] Production server starts successfully.
* [ ] Deployment configuration is reviewed.

# 🗁 Official Documentation

* [Next.js Documentation](https://nextjs.org/docs)
* [Next.js App Router](https://nextjs.org/docs/app)
* [Next.js Installation](https://nextjs.org/docs/app/getting-started/installation)
* [Next.js Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
* [Next.js Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
* [Next.js Data Fetching](https://nextjs.org/docs/app/getting-started/fetching-data)
* [Next.js Routing](https://nextjs.org/docs/app/building-your-application/routing)
* [Next.js Metadata](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
* [Next.js Image Component](https://nextjs.org/docs/app/api-reference/components/image)
* [Next.js Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
* [Next.js Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
* [React Documentation](https://react.dev/)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)

# 🗁 Expected Outcome

After completing this recipe, you should be able to:

* Create a Next.js application using TypeScript.
* Understand the App Router and file-system routing.
* Build pages and shared layouts.
* Distinguish Server Components from Client Components.
* Implement dynamic routes and navigation.
* Configure loading, error, and not-found states.
* Manage metadata and image assets.
* Configure environment variables securely.
* Create API route handlers.
* Understand rendering, data fetching, and caching strategies.
* Build and run a production Next.js application.

The resulting project provides a foundation for developing scalable, SEO-friendly, and production-ready applications with Next.js.
