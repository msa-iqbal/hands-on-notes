# TypeScript Browser Builds

TypeScript is not executed directly by browsers in the usual development workflow. Browsers execute JavaScript, so TypeScript source files must be transformed into JavaScript before they can run.

A browser build is the process of preparing application source code and its dependencies for execution in a web browser.

This process may include:

* TypeScript transformation.
* JavaScript bundling.
* Module resolution.
* Code splitting.
* Minification.
* Asset processing.
* Dependency optimization.
* Environment-specific configuration.

Tools such as Vite, esbuild, webpack, Rollup, and Parcel can help perform these tasks.

# 🗁 TypeScript and JavaScript Transformation

Consider a TypeScript file:

```typescript
interface User {
  id: number;
  name: string;
}

const user: User = {
  id: 1,
  name: "Alice"
};

console.log(user.name);
```

A TypeScript transformation removes TypeScript-specific syntax and produces JavaScript:

```javascript
const user = {
  id: 1,
  name: "Alice"
};

console.log(user.name);
```

The browser executes the generated JavaScript.

Important distinction:

* TypeScript transformation removes type annotations and TypeScript-only constructs.
* Type checking verifies whether the code follows the declared types.
* Bundling combines modules and dependencies when required.
* Minification reduces output size.

These are separate responsibilities, even when a single tool performs several of them.

# 🗁 Browser Build Workflow

A typical TypeScript browser application follows this workflow:

```text
TypeScript Source Files
        |
        v
   Type Checking
        |
        v
 TypeScript Transformation
        |
        v
 Module Resolution
        |
        v
 JavaScript Bundling
        |
        v
 Asset Optimization
        |
        v
 Production Output
        |
        v
      Browser
```

The exact sequence depends on the build tool. Some tools perform transformation and bundling together, while type checking may run separately.

# 🗁 Building with Vite

Vite provides a development server and production build system for modern frontend applications.

Create a new project:

```bash
npm create vite@latest my-app -- --template vanilla-ts
```

Navigate into the project:

```bash
cd my-app
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

Vite uses fast TypeScript transformation during development and production builds. Its transformation pipeline does not replace full TypeScript type checking.

Run type checking separately when needed:

```bash
npx tsc --noEmit
```

# 🗁 Building with TypeScript Compiler

The TypeScript compiler can also generate browser-compatible JavaScript without a bundler.

Example project:

```text
my-app/
├── src/
│   ├── main.ts
│   └── utils.ts
├── public/
├── index.html
└── tsconfig.json
```

Configuration:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true
  },
  "include": [
    "src"
  ]
}
```

Compile the project:

```bash
npx tsc
```

The compiler generates JavaScript files inside `dist/`.

For example:

```text
dist/
├── main.js
└── utils.js
```

An HTML file can load the generated JavaScript as a module:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TypeScript Browser App</title>
</head>
<body>
  <h1>TypeScript Application</h1>

  <script type="module" src="./dist/main.js"></script>
</body>
</html>
```

The emitted import paths must resolve correctly in the browser. Also, the output directory must be served through an HTTP server rather than relying on arbitrary local filesystem paths.

# 🗁 Bundling and Module Handling

A browser application can contain many JavaScript modules.

Example:

```text
src/
├── main.ts
├── app.ts
├── components/
│   ├── header.ts
│   └── footer.ts
└── utils/
    └── format.ts
```

Without bundling, the browser may load multiple JavaScript modules through separate requests.

A bundler can analyze the dependency graph and produce optimized output.

Example output:

```text
dist/
├── index.html
└── assets/
    ├── index-a82f.js
    └── index-f21c.css
```

Bundlers can provide:

* Dependency graph analysis.
* Module transformation.
* Dead-code elimination.
* Code splitting.
* Asset handling.
* Production optimization.

Bundling is not mandatory for every browser application. Native ES modules can also load separate JavaScript modules directly.

# 🗁 Development and Production Builds

Development and production builds serve different purposes.

| Development Build | Production Build |
| --- | --- |
| Optimized for development speed | Optimized for delivery |
| Usually includes detailed debugging information | Usually includes optimized output |
| Often includes hot module replacement | Usually excludes development-only tooling |
| Easier source inspection | Often minified |
| Frequently uses a development server | Served as deployable static assets |

Development example:

```bash
npm run dev
```

Production example:

```bash
npm run build
```

A production build should be tested before deployment to verify that the generated assets and application behavior are correct.

# 🗁 Environment Configuration

Applications often need different configuration values for development, testing, and production.

Examples include:

* API base URLs.
* Feature flags.
* Public application settings.
* Environment-specific service endpoints.

Vite supports environment variables through `.env` files.

Example:

```text
.env.development
.env.production
```

Development configuration:

```env
VITE_API_URL=http://localhost:3000/api
```

Production configuration:

```env
VITE_API_URL=https://api.example.com
```

Access the variable in TypeScript:

```typescript
const apiUrl = import.meta.env.VITE_API_URL;

console.log(apiUrl);
```

For TypeScript projects using Vite, the environment variable types can be declared in a declaration file:

```typescript
interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

Important considerations:

* Vite exposes variables prefixed with `VITE_` to client-side code by default.
* Client-exposed environment variables are included in browser-delivered assets.
* Never place passwords, private API keys, or server secrets in client-side environment variables.
* Environment variables are generally resolved during the build process, not dynamically from the server after deployment.

# 🗁 Build Output and Deployment

A production build generates files that can be deployed to a static hosting service or web server.

Example:

```text
dist/
├── index.html
├── assets/
│   ├── index-a82f.js
│   ├── index-f21c.css
│   └── logo-9ab3.svg
└── favicon.ico
```

The deployment process typically involves:

* Building the application.
* Testing the production output.
* Uploading the generated files.
* Configuring the web server or hosting platform.
* Verifying asset paths and routing behavior.

For applications deployed under a subdirectory, configure the build tool's public base path correctly. For Vite, this is controlled through the `base` configuration option.

Example:

```typescript
import { defineConfig } from "vite";

export default defineConfig({
  base: "/my-app/"
});
```

Single-page applications may also require server-side fallback configuration so that application routes resolve to `index.html`.

# 🗁 Common Build Problems

* **Type errors are not detected:** Some build tools transform TypeScript without performing complete type checking.
* **Module not found:** Import paths or module-resolution configuration may be incorrect.
* **Incorrect asset paths:** The configured public base path may not match the deployment location.
* **Missing environment variables:** Variables may have incorrect names, prefixes, or environment-specific values.
* **Browser compatibility issues:** The generated JavaScript syntax may exceed the target browsers' capabilities.
* **Broken production routes:** The hosting server may not be configured for client-side routing.
* **Unexpected output:** The compiler's `rootDir`, `outDir`, or `include` settings may not match the project structure.

# 🗁 Best Practices

* Use a build tool such as Vite for modern browser applications.
* Keep type checking separate from syntax transformation when the build tool does not provide full type checking.
* Use strict TypeScript settings.
* Keep development and production environment configuration separate.
* Never expose private credentials in browser-delivered code.
* Test production builds before deployment.
* Configure asset paths and client-side routing for the deployment environment.
* Inspect generated output when troubleshooting build problems.
* Use source maps when debugging production issues, with appropriate access controls.

# 🗁 Key Takeaways

* Browsers execute JavaScript rather than TypeScript source code.
* TypeScript must be transformed into JavaScript before browser execution.
* Type checking, transformation, and bundling are separate responsibilities.
* Vite provides a convenient development and production build workflow.
* Bundlers resolve dependencies and optimize application assets.
* Environment variables can configure builds, but client-exposed values are not secrets.
* Production output must be tested and configured for its deployment environment.
