# Next.js Environment Variables

Environment variables are configuration values provided to an application through its execution environment rather than hardcoded directly into its source code.

They allow applications to use different configurations across development, testing, staging, and production environments.

In Next.js, environment variables are commonly used for:

* Database connection strings.
* API keys.
* Authentication secrets.
* External service credentials.
* Application URLs.
* Feature flags.
* Runtime configuration.

For example, a database connection string should not be hardcoded into a source file.

Instead of:

```tsx
const databaseUrl =
  "postgresql://user:password@localhost:5432/mydb";
```

Use an environment variable:

```tsx
const databaseUrl = process.env.DATABASE_URL;
```

This separates application code from environment-specific configuration.

# 🗁 Understanding Environment Variables

An environment variable is a key-value pair available to a running process.

Example:

```env
DATABASE_URL=postgresql://localhost:5432/mydb
API_SECRET=my-secret-value
NODE_ENV=production
```

Access environment variables in Next.js using:

```tsx
const databaseUrl = process.env.DATABASE_URL;
```

The `process.env` object provides access to environment variables available to the Node.js process.

Environment variables can be supplied by:

* Local `.env` files.
* Operating system configuration.
* Shell commands.
* CI/CD pipelines.
* Hosting platforms.
* Container environments.
* Deployment infrastructure.

# 🗁 Environment Variable Files

Next.js supports several environment variable files.

Common filenames include:

```text
.env
.env.local
.env.development
.env.development.local
.env.production
.env.production.local
.env.test
.env.test.local
```

Each file serves a different purpose.

| File | Purpose |
| --- | --- |
| `.env` | Default environment variables |
| `.env.local` | Local overrides and private development values |
| `.env.development` | Development-specific variables |
| `.env.development.local` | Local development overrides |
| `.env.production` | Production-specific variables |
| `.env.production.local` | Local production overrides |
| `.env.test` | Test-specific variables |
| `.env.test.local` | Local test overrides |

Next.js loads environment files according to the current environment and its documented precedence rules.

For example, `.env.local` takes precedence over `.env` in a development environment.

The `.env.local` file is commonly excluded from Git because it may contain secrets.

# 🗁 Creating a `.env.local` File

Create a `.env.local` file in the root directory of your Next.js project.

Example:

```env
DATABASE_URL=postgresql://localhost:5432/mydb

API_SECRET=your-secret-key

NEXT_PUBLIC_API_URL=https://api.example.com
```

Project structure:

```text
my-next-app/
├── app/
├── components/
├── lib/
├── public/
├── .env.local
├── .gitignore
├── next.config.ts
├── package.json
└── tsconfig.json
```

Access the variables in server-side code:

```tsx
const databaseUrl = process.env.DATABASE_URL;
const apiSecret = process.env.API_SECRET;
```

Access the public variable in client-side code:

```tsx
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

# 🗁 Server-only Environment Variables

Server-only environment variables contain values that must not be exposed to the browser.

Examples:

* Database passwords.
* Private API keys.
* Authentication secrets.
* Payment provider secret keys.
* Private service credentials.

Example:

```env
DATABASE_URL=postgresql://localhost:5432/mydb

JWT_SECRET=your-private-jwt-secret

PAYMENT_SECRET_KEY=your-private-payment-secret
```

Use these variables in server-side modules:

```tsx
// lib/database.ts

import "server-only";

const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is not configured");
}

export function getDatabaseUrl() {
  return databaseUrl;
}
```

The `server-only` package helps prevent accidental imports of server-only modules into Client Components.

Keep secret-dependent logic on the server.

# 🗁 Public Environment Variables

Next.js uses the `NEXT_PUBLIC_` prefix to identify environment variables that can be exposed to browser-side JavaScript.

Example:

```env
NEXT_PUBLIC_API_URL=https://api.example.com

NEXT_PUBLIC_APP_NAME=My Application
```

Access them in a Client Component:

```tsx
"use client";

export default function ApiInformation() {
  const apiUrl = process.env.NEXT_PUBLIC_API_URL;

  return <p>API URL: {apiUrl}</p>;
}
```

Important characteristics:

* The `NEXT_PUBLIC_` prefix makes the value eligible for exposure in client-side bundles.
* These variables are generally inlined into browser JavaScript during the production build.
* Changing the environment variable on the server after building does not automatically update an already-built client bundle.
* Never place private credentials in `NEXT_PUBLIC_` variables.

A public API URL is generally acceptable.

A private API secret is not.

# 🗁 Environment Variable Security

Environment variables help separate configuration from source code, but they are not automatically secure.

A secret can still be exposed if it is:

* Committed to Git.
* Printed in application logs.
* Returned through an API response.
* Included in browser JavaScript.
* Passed into Client Components.
* Embedded in generated static output.
* Exposed through error messages.

Follow these principles:

* Never commit real secrets.
* Keep private variables server-side.
* Avoid logging sensitive values.
* Use deployment platform secret management.
* Rotate credentials when necessary.
* Give credentials only the permissions they need.
* Use different credentials for development and production.
* Avoid sharing production secrets across unrelated environments.

# 🗁 Git Ignore Configuration

The `.gitignore` file should prevent local secret files from being committed.

A typical Next.js `.gitignore` includes:

```gitignore
# Dependencies
/node_modules

# Next.js build output
/.next/
/out/

# Environment variables
.env*
!.env.example

# Build output
/build

# Local files
.DS_Store
*.pem

# Debug logs
npm-debug.log*
yarn-debug.log*
pnpm-debug.log*
```

The exact `.gitignore` configuration depends on your project.

The important rule is that real environment files should not be committed.

# 🗁 Creating an `.env.example` File

An `.env.example` file documents the variables required to run the application.

Example:

```env
DATABASE_URL=

API_SECRET=

NEXT_PUBLIC_API_URL=

JWT_SECRET=
```

This file should contain variable names and safe placeholder values, never real credentials.

A useful project structure:

```text
my-next-app/
├── .env.example
├── .env.local
├── .gitignore
└── ...
```

Developers can copy the example file:

```bash
cp .env.example .env.local
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Then configure the required values locally.

# 🗁 Environment Variable Precedence

When the same variable is defined in multiple supported locations, Next.js follows a documented loading order.

For example, in development mode, the general precedence is:

```text
process.env
    |
.env.development.local
    |
.env.local
    |
.env.development
    |
.env
```

The first available definition wins.

`process.env` refers to variables already provided by the running process.

This means an operating-system or shell-provided variable can override a value in an environment file.

The `.env.local` file is not loaded in test mode. Test environments use `.env.test` and `.env.test.local` where applicable.

# 🗁 Accessing Variables in Server Components

Server Components can access server-side environment variables.

Example:

```tsx
// app/dashboard/page.tsx

import "server-only";

export default async function DashboardPage() {
  const apiSecret = process.env.API_SECRET;

  if (!apiSecret) {
    throw new Error("API_SECRET is not configured");
  }

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Server configuration loaded.</p>
    </main>
  );
}
```

The secret remains on the server as long as it is not explicitly exposed through rendered output or another client-accessible mechanism.

# 🗁 Accessing Variables in Route Handlers

Route Handlers can access environment variables on the server.

Example:

```tsx
// app/api/config/route.ts

import { NextResponse } from "next/server";

export async function GET() {
  const apiSecret = process.env.API_SECRET;

  if (!apiSecret) {
    return NextResponse.json(
      { error: "Server configuration missing" },
      { status: 500 }
    );
  }

  return NextResponse.json({
    configured: true,
  });
}
```

Notice that the secret itself is not returned to the client.

An API response should expose only the information the caller actually needs.

# 🗁 Environment Variables in Client Components

Client Components can access variables prefixed with `NEXT_PUBLIC_`.

Example:

```tsx
"use client";

export default function AppInfo() {
  return (
    <section>
      <h1>{process.env.NEXT_PUBLIC_APP_NAME}</h1>
      <p>{process.env.NEXT_PUBLIC_API_URL}</p>
    </section>
  );
}
```

Private environment variables are not automatically available in browser code.

Avoid trying to access `process.env.API_SECRET` from a Client Component.

Instead, perform secret-dependent operations through a Server Component, Server Action, or Route Handler.

# 🗁 Environment Variables During Build and Runtime

Environment variables can be needed at different stages of an application's lifecycle.

**Build-time variables**

These are needed while Next.js generates the production build.

Examples:

* Public configuration embedded in browser bundles.
* Values needed by statically generated pages.
* Configuration required by build-time scripts.

**Runtime variables**

These are needed when the deployed server executes requests.

Examples:

* Database connection strings.
* Private API credentials.
* Authentication secrets.
* Server-side service configuration.

This distinction is especially important when using static generation.

A statically generated page cannot automatically read a new server environment variable for every request because its output has already been generated.

Similarly, `NEXT_PUBLIC_` variables are generally embedded during the build and are not dynamically updated merely by changing server environment variables afterward.

# 🗁 Using Environment Variables in Docker

Docker deployments commonly provide environment variables through the container runtime.

Example Dockerfile:

```dockerfile
FROM node:22-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

COPY .next/standalone ./
COPY .next/static ./.next/static
COPY public ./public

EXPOSE 3000

CMD ["node", "server.js"]
```

Provide runtime configuration when starting the container:

```bash
docker run \
  -p 3000:3000 \
  -e DATABASE_URL="your-database-url" \
  -e API_SECRET="your-api-secret" \
  my-next-app
```

For local Docker development, a Compose file can define environment variables:

```yaml
services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: ${DATABASE_URL}
      API_SECRET: ${API_SECRET}
```

Keep sensitive values outside the committed Compose file.

Docker deployment configuration is covered in the deployment section.

# 🗁 Validating Required Environment Variables

Applications should validate required environment variables early.

For example:

```tsx
// lib/env.ts

import "server-only";

function requireEnv(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(
      `Missing required environment variable: ${name}`
    );
  }

  return value;
}

export const env = {
  databaseUrl: requireEnv("DATABASE_URL"),
  apiSecret: requireEnv("API_SECRET"),
};
```

Use the validated configuration:

```tsx
// lib/database.ts

import { env } from "@/lib/env";

export function connectToDatabase() {
  const connectionString = env.databaseUrl;

  // Initialize the database client here.
}
```

This approach provides:

* Centralized configuration.
* Early detection of missing values.
* Clear error messages.
* Consistent environment access.
* Reduced repetition.

For larger applications, a schema validation library such as Zod can validate variable formats and required values.

# 🗁 Using Zod for Environment Validation

Install Zod:

```bash
npm install zod
```

Create a server-side environment schema:

```tsx
// lib/env.ts

import "server-only";

import { z } from "zod";

const envSchema = z.object({
  DATABASE_URL: z.string().url(),
  API_SECRET: z.string().min(1),
  NODE_ENV: z.enum([
    "development",
    "production",
    "test",
  ]),
});

export const env = envSchema.parse({
  DATABASE_URL: process.env.DATABASE_URL,
  API_SECRET: process.env.API_SECRET,
  NODE_ENV: process.env.NODE_ENV,
});
```

The application fails early when required configuration is missing or invalid.

For public variables, use a separate schema and expose only the values intended for browser access.

# 🗁 Common Environment Variable Mistakes

**Using secrets with `NEXT_PUBLIC_`**

This can expose private credentials in browser JavaScript.

**Committing `.env.local`**

Real credentials should not be stored in source control.

**Assuming runtime changes update public variables**

Public variables are generally embedded during the build.

**Using the wrong environment file**

A variable may be defined in a file that is not loaded in the current environment.

**Not validating required variables**

Missing configuration can cause failures much later in application execution.

**Returning secrets from API endpoints**

Never expose private configuration through client-accessible responses.

**Using production credentials locally**

Development and production environments should use appropriately separated credentials.

**Confusing build-time and runtime configuration**

Some variables must be available during compilation, while others are read when the server handles requests.

# 🗁 Best Practices

* Store environment-specific configuration outside application source code.
* Use `.env.local` for local development secrets.
* Keep real `.env` files out of Git.
* Maintain a safe `.env.example`.
* Use `NEXT_PUBLIC_` only for intentionally public values.
* Keep private credentials in server-only modules.
* Validate required environment variables at application startup or first use.
* Use separate credentials for development, staging, and production.
* Configure deployment secrets through the hosting environment.
* Avoid printing sensitive values in logs.
* Understand build-time versus runtime behavior.
* Rotate compromised credentials immediately.

# 🗁 Practical Exercises

**Exercise: Configure Environment Variables**

* Create a Next.js application.
* Add a `.env.local` file.
* Define a database URL and an application name.
* Access them from a Server Component.
* Verify that the values are loaded correctly.

**Exercise: Public and Private Variables**

* Create one private variable.
* Create one `NEXT_PUBLIC_` variable.
* Access the public variable in a Client Component.
* Access the private variable in server-side code.
* Verify that the private value is not included in browser JavaScript.

**Exercise: Environment Validation**

* Install Zod.
* Define an environment schema.
* Validate required variables.
* Remove one required variable.
* Observe the validation error.

**Exercise: Git Security**

* Configure `.gitignore`.
* Create `.env.local`.
* Create `.env.example`.
* Verify that `.env.local` is not tracked by Git.
* Commit the example file.

**Exercise: Production Configuration**

* Build the application.
* Configure runtime environment variables.
* Start the production server.
* Verify server-side configuration.
* Change a public variable and rebuild to understand build-time behavior.

# 🗁 Key Takeaways

* Environment variables separate application code from environment-specific configuration.
* Next.js supports `.env` files for different environments.
* `process.env` provides access to environment variables.
* `NEXT_PUBLIC_` variables can be exposed to browser-side JavaScript.
* Private credentials must remain on the server.
* `.env.local` is commonly used for local development secrets.
* `.env.example` documents the required configuration.
* Environment variable precedence determines which value is loaded.
* Build-time and runtime variables have different lifecycles.
* Required variables should be validated.
* Deployment platforms and containers can provide runtime configuration.
* Environment variable management is an essential part of secure application deployment.
