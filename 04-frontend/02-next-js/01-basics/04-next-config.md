# Next.js Configuration

Next.js provides a configuration system that allows developers to customize how an application behaves during development, building, and production deployment.

The primary configuration file is:

```text
next.config.ts
```

Depending on the project setup, Next.js also supports:

* `next.config.js`
* `next.config.mjs`
* `next.config.ts`

The configuration file is located in the project root, alongside `package.json`.

Example:

```text
my-next-app/
├── src/
│   └── app/
├── public/
├── next.config.ts
├── package.json
└── tsconfig.json
```

You use this file to configure framework-level behavior, such as:

* Image optimization.
* Redirects and rewrites.
* HTTP headers.
* Environment-related settings.
* Build behavior.
* Output configuration.
* TypeScript and linting behavior.
* Experimental features.

Understanding Next.js configuration helps you customize applications without introducing unnecessary dependencies or workarounds.

# 🗁 Understanding `next.config.ts`

A typical TypeScript configuration file looks like this:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  // Next.js configuration options
};

export default nextConfig;
```

Explanation:

* `NextConfig`: Provides TypeScript definitions for supported configuration options.
* `nextConfig`: Stores your configuration.
* `export default`: Exposes the configuration to Next.js.

Next.js automatically reads the configuration file from the project root.

You generally need to restart the development server after changing configuration options.

# 🗁 Configuration File Formats

Next.js supports different JavaScript module formats for configuration.

### 🖆 JavaScript Configuration

File:

```text
next.config.js
```

Example:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
};

module.exports = nextConfig;
```

This uses CommonJS syntax.

### 🖆 ECMAScript Module Configuration

File:

```text
next.config.mjs
```

Example:

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
};

export default nextConfig;
```

This uses ECMAScript module syntax.

### 🖆 TypeScript Configuration

File:

```text
next.config.ts
```

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default nextConfig;
```

TypeScript configuration provides type checking and editor assistance.

**Important:** Use only one Next.js configuration file. Avoid maintaining multiple competing configuration files in the same project.

# 🗁 React Strict Mode

React Strict Mode helps identify potential problems in React applications during development.

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default nextConfig;
```

Strict Mode can help identify:

* Unsafe lifecycle patterns.
* Unexpected side effects.
* Deprecated React APIs.
* Components that are not resilient to repeated rendering.

In modern Next.js versions, Strict Mode is enabled by default, so explicitly setting this option is often unnecessary.

Strict Mode is a development-only behavior and does not mean React performs the same extra development checks in production.

# 🗁 Image Configuration

Next.js provides the `next/image` component for optimized image delivery.

The `images` configuration allows you to define which external image sources are permitted.

### 🖆 Configuring Remote Image Domains

Suppose your application loads images from:

```text
https://images.example.com
```

Configure the allowed source:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.example.com",
        pathname: "/**",
      },
    ],
  },
};

export default nextConfig;
```

Now images from the configured source can be used with `next/image`.

Example:

```tsx
import Image from "next/image";

export default function ProductImage() {
  return (
    <Image
      src="https://images.example.com/products/phone.jpg"
      alt="Smartphone"
      width={600}
      height={400}
    />
  );
}
```

### 🖆 Restricting Image Paths

You can restrict external images to a specific path.

```ts
images: {
  remotePatterns: [
    {
      protocol: "https",
      hostname: "cdn.example.com",
      pathname: "/products/**",
    },
  ],
},
```

This permits matching product image paths rather than allowing every path on the host.

### 🖆 Configuring Image Formats

You can configure preferred image formats:

```ts
images: {
  formats: ["image/avif", "image/webp"],
},
```

The image optimizer can negotiate supported formats based on the request and available configuration.

### 🖆 Disabling Image Optimization

For a specific image, you can disable optimization:

```tsx
import Image from "next/image";

export default function Banner() {
  return (
    <Image
      src="/banner.jpg"
      alt="Website banner"
      width={1200}
      height={400}
      unoptimized
    />
  );
}
```

Use this when the image is already optimized or when your image source requires a different delivery strategy.

# 🗁 Redirect Configuration

Redirects send users from one URL to another.

For example:

```text
/old-about → /about
```

Next.js supports redirects through the `redirects` configuration function.

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      {
        source: "/old-about",
        destination: "/about",
        permanent: true,
      },
    ];
  },
};

export default nextConfig;
```

Explanation:

* `source`: The original URL.
* `destination`: The target URL.
* `permanent`: Determines whether the redirect is permanent.

A permanent redirect generally uses HTTP status code `308`.

A temporary redirect generally uses HTTP status code `307`.

### 🖆 Multiple Redirects

```ts
async redirects() {
  return [
    {
      source: "/old-about",
      destination: "/about",
      permanent: true,
    },
    {
      source: "/old-contact",
      destination: "/contact",
      permanent: false,
    },
  ];
},
```

### 🖆 Dynamic Redirects

You can use route parameters:

```ts
async redirects() {
  return [
    {
      source: "/old-products/:id",
      destination: "/products/:id",
      permanent: true,
    },
  ];
},
```

This preserves the dynamic product identifier.

# 🗁 Rewrite Configuration

A rewrite allows a URL to serve content from another destination without changing the browser's visible URL.

Example:

```text
/api/users → https://backend.example.com/users
```

The browser continues displaying:

```text
/api/users
```

Configure a rewrite:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async rewrites() {
    return [
      {
        source: "/api/:path*",
        destination: "https://backend.example.com/:path*",
      },
    ];
  },
};

export default nextConfig;
```

### 🖆 Redirect vs Rewrite

| Feature | Redirect | Rewrite |
| --- | --- | --- |
| Browser URL changes | Yes | No |
| Main purpose | Move users to another URL | Serve another destination |
| HTTP behavior | Redirect response | Internal destination mapping |
| Common use case | URL migration | Proxying or URL mapping |

Use redirects when users should navigate to a new URL.

Use rewrites when you want to preserve the original URL while serving content from another destination.

# 🗁 HTTP Headers Configuration

HTTP headers provide additional information and instructions during communication between clients and servers.

Next.js allows you to configure response headers using the `headers` function.

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: "/:path*",
        headers: [
          {
            key: "X-Content-Type-Options",
            value: "nosniff",
          },
          {
            key: "X-Frame-Options",
            value: "DENY",
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

This example applies headers to matching application routes.

### 🖆 Common Security Headers

| Header | Purpose |
| --- | --- |
| `X-Content-Type-Options` | Helps prevent MIME-type sniffing |
| `X-Frame-Options` | Controls framing behavior |
| `Referrer-Policy` | Controls referrer information |
| `Strict-Transport-Security` | Enforces HTTPS for supported browsers |
| `Content-Security-Policy` | Controls permitted content sources |

A Content Security Policy requires careful design because an overly restrictive policy can break application functionality.

Security headers should be selected according to the application's architecture and deployment environment.

# 🗁 Environment Variables

Environment variables allow configuration values to be supplied outside application source code.

Example `.env.local`:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/app"
API_SECRET="private-secret"
NEXT_PUBLIC_API_URL="https://api.example.com"
```

Access variables in server-side code:

```ts
const databaseUrl = process.env.DATABASE_URL;
```

Access public variables:

```ts
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

Variables prefixed with `NEXT_PUBLIC_` are exposed to browser-side JavaScript.

Do not put private credentials in public environment variables.

### 🖆 Setting Environment Variables Through Configuration

Next.js also supports an `env` configuration property:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  env: {
    APP_VERSION: "1.0.0",
  },
};

export default nextConfig;
```

Values defined through this configuration are substituted into application bundles at build time.

Do not use this option for secrets. Prefer environment files or deployment environment configuration for private values.

# 🗁 Base Path Configuration

A base path allows you to host an application under a subpath.

For example:

```text
https://example.com/dashboard
```

Configure:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  basePath: "/dashboard",
};

export default nextConfig;
```

The application routes are then served under the configured base path.

For example:

```text
/       → /dashboard
/about  → /dashboard/about
```

This is useful when hosting an application under a specific URL prefix.

**Important:** `basePath` is generally a build-time configuration. Changing it requires rebuilding the application.

# 🗁 Trailing Slash Configuration

A trailing slash determines whether application URLs should end with `/`.

Example without trailing slash:

```text
/about
```

Example with trailing slash:

```text
/about/
```

Configure:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  trailingSlash: true,
};

export default nextConfig;
```

With this setting, Next.js uses trailing-slash URLs and redirects non-trailing-slash requests as appropriate.

The default behavior is generally to omit trailing slashes.

Choose one URL convention and use it consistently.

# 🗁 Output Configuration

Next.js supports different deployment output strategies.

The `output` option controls how the application is prepared for deployment.

### 🖆 Default Output

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {};

export default nextConfig;
```

The default output is designed for normal Next.js deployments.

### 🖆 Standalone Output

Standalone output generates a smaller deployment bundle containing the server and required dependencies.

Configure:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
};

export default nextConfig;
```

After building:

```bash
npm run build
```

Next.js generates a standalone server output under:

```text
.next/standalone/
```

This is useful for containerized deployments.

The standalone output does not automatically include every static asset. Depending on your deployment strategy, you may need to copy the `public/` and `.next/static/` directories into the standalone output.

### 🖆 Static Export

Static export generates HTML, CSS, JavaScript, and other static assets that can be hosted on a static web server.

Configure:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
};

export default nextConfig;
```

Build:

```bash
npm run build
```

The static output is generated in:

```text
out/
```

Static export is suitable for applications that can operate without Next.js server functionality at runtime.

Some features that require a server are unavailable with static export, including:

* Server Actions.
* Request-dependent rendering.
* Next.js Route Handlers.
* The default server-based image optimization service.

Static export has specific feature limitations, so check compatibility before choosing it.

# 🗁 TypeScript Configuration

Next.js integrates with TypeScript.

The main TypeScript configuration file is:

```text
tsconfig.json
```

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

### 🖆 Strict Mode

The `strict` option enables a collection of TypeScript checks.

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

This helps identify potential type errors and encourages more predictable application code.

### 🖆 Path Aliases

Path aliases simplify imports.

Example:

```tsx
import Header from "@/components/Header";
import { getUsers } from "@/lib/users";
```

Instead of:

```tsx
import Header from "../../../components/Header";
```

Configure aliases in `tsconfig.json`:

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

The correct target depends on whether your project uses `src/`.

# 🗁 ESLint Configuration

ESLint analyzes JavaScript and TypeScript code for potential problems.

Modern Next.js projects commonly use:

```text
eslint.config.mjs
```

A configuration may look like:

```js
import { defineConfig } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";
import nextTs from "eslint-config-next/typescript";

const eslintConfig = defineConfig([
  ...nextVitals,
  ...nextTs,
]);

export default eslintConfig;
```

The exact configuration depends on the installed ESLint and Next.js versions.

Run the configured lint command:

```bash
npx eslint .
```

Or use a project script if one is defined.

Note that linting is not automatically part of every Next.js production build in modern releases. Configure and run it as a separate quality-checking step.

# 🗁 Webpack and Turbopack Configuration

Next.js supports different development and build tooling.

### 🖆 Turbopack

Turbopack is an incremental bundler designed for JavaScript and TypeScript applications.

It is integrated into modern Next.js development workflows.

You can configure it through supported Next.js configuration options when needed.

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  turbopack: {
    // Turbopack configuration
  },
};

export default nextConfig;
```

The supported configuration properties depend on the Next.js version.

### 🖆 Webpack

Webpack remains relevant for existing applications and projects that depend on specific Webpack customizations.

Next.js supports a `webpack` configuration callback:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  webpack(config) {
    return config;
  },
};

export default nextConfig;
```

Use custom bundler configuration only when there is a clear requirement.

Avoid unnecessary customization because it can complicate upgrades and compatibility.

# 🗁 Experimental Features

Next.js sometimes provides experimental features through configuration.

Example:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    // Experimental options
  },
};

export default nextConfig;
```

Experimental options may change, be removed, or become stable in future releases.

Use them only when you understand their purpose and limitations.

Do not copy experimental settings from old tutorials without checking whether they still exist in your installed version.

# 🗁 Complete Configuration Example

The following example combines several commonly used settings.

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,

  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.example.com",
        pathname: "/**",
      },
    ],
  },

  trailingSlash: false,

  output: "standalone",

  async redirects() {
    return [
      {
        source: "/old-about",
        destination: "/about",
        permanent: true,
      },
    ];
  },

  async rewrites() {
    return [
      {
        source: "/api/external/:path*",
        destination: "https://backend.example.com/:path*",
      },
    ];
  },

  async headers() {
    return [
      {
        source: "/:path*",
        headers: [
          {
            key: "X-Content-Type-Options",
            value: "nosniff",
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

This configuration is an example, not a universal production configuration.

Only include settings that your application actually needs.

# 🗁 Configuration Best Practices

* Keep `next.config.ts` organized and readable.
* Use TypeScript configuration when practical.
* Avoid unnecessary custom configuration.
* Use `remotePatterns` to restrict external image sources.
* Use redirects for URL migrations.
* Use rewrites when the browser URL should remain unchanged.
* Configure security headers deliberately.
* Keep secrets in environment variables, not framework configuration committed to Git.
* Understand the limitations of static export.
* Use standalone output when it fits your deployment architecture.
* Avoid relying on experimental features without a clear reason.
* Check the documentation for the installed Next.js version before copying configuration from older tutorials.

# 🗁 Common Mistakes

### 🖆 Using Multiple Configuration Files

Maintaining multiple `next.config.*` files creates confusion about which configuration is active.

Keep one configuration file.

### 🖆 Exposing Secrets

Never place private credentials in `NEXT_PUBLIC_` variables or client-accessible configuration.

### 🖆 Incorrect Remote Image Configuration

External images may fail if their host or path does not match the configured `remotePatterns`.

Check the image URL and allowed pattern.

### 🖆 Confusing Redirects and Rewrites

Redirects change the browser's URL.

Rewrites preserve the visible URL while serving content from another destination.

Choose according to the intended behavior.

### 🖆 Using Static Export Without Checking Feature Compatibility

Static export does not support every server-dependent Next.js feature.

Review application requirements before enabling it.

### 🖆 Copying Outdated Configuration

Next.js configuration options evolve.

An option from an older tutorial may be deprecated, renamed, or removed.

Always verify version-specific configuration against the official documentation.

# 🗁 Practical Exercises

* Create a `next.config.ts` file.
* Enable or inspect React Strict Mode.
* Configure an external image host using `remotePatterns`.
* Create a permanent redirect from `/old-about` to `/about`.
* Create a rewrite for an external API.
* Configure an HTTP security header.
* Configure a custom `basePath`.
* Enable standalone output and inspect the generated files.
* Experiment with static export in a separate project.
* Configure an import alias in `tsconfig.json`.
* Inspect the ESLint configuration.
* Document the configuration options used by your application.

# 🗁 Key Takeaways

* `next.config.ts` is the primary framework configuration file.
* Next.js supports JavaScript, ECMAScript module, and TypeScript configuration formats.
* Image configuration controls permitted remote image sources.
* Redirects move users to another URL.
* Rewrites serve another destination without changing the visible URL.
* HTTP headers can provide important security and caching instructions.
* Environment variables separate configuration from application source.
* `basePath` and `trailingSlash` customize URL behavior.
* Standalone output supports server deployment packaging.
* Static export produces files for static hosting but has feature limitations.
* Configuration should remain minimal, deliberate, and compatible with the installed Next.js version.

# 🗁 Official Resources

* Next.js Configuration: <https://nextjs.org/docs/app/api-reference/config/next-config-js>
* Image Configuration: <https://nextjs.org/docs/app/api-reference/components/image>
* Redirects: <https://nextjs.org/docs/app/api-reference/config/next-config-js/redirects>
* Rewrites: <https://nextjs.org/docs/app/api-reference/config/next-config-js/rewrites>
* Headers: <https://nextjs.org/docs/app/api-reference/config/next-config-js/headers>
* Environment Variables: <https://nextjs.org/docs/app/guides/environment-variables>
* Static Exports: <https://nextjs.org/docs/app/guides/static-exports>
