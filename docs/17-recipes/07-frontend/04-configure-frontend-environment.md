# Configure Frontend Environment

Frontend applications often need different configuration values depending on the environment in which they run.

For example:

* API base URLs
* Authentication service URLs
* Application names and versions
* Feature flags
* Analytics identifiers
* Public service configuration

Environment variables allow developers to manage these values without hardcoding them throughout the application.

This recipe demonstrates how to configure environment variables in a Vite-based frontend project, organize environment-specific configuration, and access variables safely from application code.

# 🗁 Environment Configuration in Vite

Vite provides built-in support for environment variables through `.env` files.

By default, Vite exposes only variables prefixed with `VITE_` to client-side application code.

Example:

```env
VITE_APP_NAME=My Frontend Application
VITE_API_BASE_URL=http://localhost:3000/api
VITE_APP_VERSION=1.0.0
```

Access these variables through `import.meta.env`:

```javascript
const appName = import.meta.env.VITE_APP_NAME;
const apiBaseUrl = import.meta.env.VITE_API_BASE_URL;
const appVersion = import.meta.env.VITE_APP_VERSION;

console.log({
  appName,
  apiBaseUrl,
  appVersion,
});
```

The `import.meta.env` object is provided by Vite during development and build processing.

# 🗁 Environment File Types

Vite supports several environment file naming conventions.

| File | Purpose |
|---|---|
| `.env` | Loaded in all environments |
| `.env.local` | Local overrides for all environments |
| `.env.development` | Development-specific configuration |
| `.env.production` | Production-specific configuration |
| `.env.test` | Test-specific configuration |
| `.env.development.local` | Local development overrides |
| `.env.production.local` | Local production overrides |

Example project structure:

```text
my-frontend-app/
├── .env
├── .env.development
├── .env.production
├── .env.example
├── .gitignore
├── package.json
├── vite.config.js
└── src/
    ├── components/
    ├── config/
    ├── services/
    ├── App.jsx
    └── main.jsx
```

Environment-specific files allow the same application code to work with different backend services and configurations.

# 🗁 Configure Development Environment

Create `.env.development` in the project root:

```env
VITE_APP_NAME=My Application Development
VITE_API_BASE_URL=http://localhost:3000/api
VITE_APP_ENV=development
```

Start the development server:

```bash
npm run dev
```

Vite automatically loads the development environment configuration.

# 🗁 Configure Production Environment

Create `.env.production`:

```env
VITE_APP_NAME=My Application
VITE_API_BASE_URL=https://api.example.com
VITE_APP_ENV=production
```

Generate a production build:

```bash
npm run build
```

Vite loads the production environment configuration when running the build command by default.

# 🗁 Configure a Custom Environment

Vite supports custom modes through the `--mode` option.

Create a staging configuration:

`.env.staging`

```env
VITE_APP_NAME=My Application Staging
VITE_API_BASE_URL=https://staging-api.example.com
VITE_APP_ENV=staging
```

Add a script to `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "build:staging": "vite build --mode staging",
    "build:production": "vite build --mode production",
    "preview": "vite preview"
  }
}
```

Build the staging application:

```bash
npm run build:staging
```

Vite loads `.env`, `.env.local`, `.env.staging`, and `.env.staging.local` when using the staging mode, subject to its environment variable precedence rules.

# 🗁 Environment Variable Precedence

Vite loads environment variables from multiple sources.

In general, higher-priority sources override lower-priority sources:

* Existing process environment variables have the highest priority.
* Mode-specific local files override other environment files.
* Mode-specific environment files override generic local and generic environment files.
* `.env` provides shared defaults.

For example:

```env
# .env
VITE_API_BASE_URL=http://localhost:3000/api
```

```env
# .env.production
VITE_API_BASE_URL=https://api.example.com
```

When building in production mode, the production value takes precedence over the generic value unless a higher-priority process environment variable overrides it.

# 🗁 Create a Centralized Configuration Module

Avoid accessing environment variables directly throughout the application.

Create `src/config/env.js`:

```javascript
const env = {
  appName: import.meta.env.VITE_APP_NAME,
  appVersion: import.meta.env.VITE_APP_VERSION,
  environment: import.meta.env.VITE_APP_ENV,
  apiBaseUrl: import.meta.env.VITE_API_BASE_URL,
};

export default env;
```

Use the configuration module:

```javascript
import env from "./config/env";

console.log(env.appName);
console.log(env.apiBaseUrl);
```

Centralizing environment access makes configuration easier to maintain and test.

# 🗁 Validate Required Environment Variables

Environment variables may be missing or incorrectly configured.

Create `src/config/env.js` with validation:

```javascript
function getRequiredEnv(name) {
  const value = import.meta.env[name];

  if (!value) {
    throw new Error(`Missing required environment variable: ${name}`);
  }

  return value;
}

const env = {
  appName: getRequiredEnv("VITE_APP_NAME"),
  apiBaseUrl: getRequiredEnv("VITE_API_BASE_URL"),
  environment: import.meta.env.VITE_APP_ENV ?? "development",
};

export default env;
```

This approach fails early when required configuration is unavailable.

For more advanced applications, a schema validation library can validate URL formats, enumerated environment names, and other constraints.

# 🗁 Configure Environment Variable Types

For TypeScript projects, define environment variable types in `src/vite-env.d.ts`:

```typescript
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_APP_NAME: string;
  readonly VITE_APP_VERSION: string;
  readonly VITE_APP_ENV: string;
  readonly VITE_API_BASE_URL: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

This provides type information and editor autocomplete when accessing environment variables.

If a variable is optional, use an optional property:

```typescript
interface ImportMetaEnv {
  readonly VITE_APP_NAME: string;
  readonly VITE_ANALYTICS_ID?: string;
}
```

# 🗁 Configure Boolean and Numeric Values

Environment variables are loaded as strings.

Convert values explicitly when the application requires another data type.

Boolean example:

```env
VITE_ENABLE_ANALYTICS=true
```

```javascript
const analyticsEnabled =
  import.meta.env.VITE_ENABLE_ANALYTICS === "true";
```

Numeric example:

```env
VITE_REQUEST_TIMEOUT=10000
```

```javascript
const requestTimeout = Number(
  import.meta.env.VITE_REQUEST_TIMEOUT
);

if (!Number.isFinite(requestTimeout) || requestTimeout <= 0) {
  throw new Error("Invalid VITE_REQUEST_TIMEOUT value");
}
```

Do not assume environment variables are automatically converted into booleans, numbers, arrays, or objects.

# 🗁 Configure Git Ignore Rules

Local environment files may contain machine-specific configuration.

Add the following entries to `.gitignore`:

```gitignore
# Environment files
.env
.env.*
!.env.example
```

This ignores environment files while allowing the example template to remain tracked.

If the project intentionally tracks a shared non-secret environment file, explicitly adjust the ignore rules.

Never commit credentials or private configuration values.

# 🗁 Create an Environment Example File

Create `.env.example`:

```env
VITE_APP_NAME=
VITE_APP_VERSION=
VITE_APP_ENV=
VITE_API_BASE_URL=
VITE_ENABLE_ANALYTICS=
VITE_ANALYTICS_ID=
VITE_REQUEST_TIMEOUT=
```

This file documents the required configuration variables without exposing actual deployment values.

A new developer can create a local environment file from the template:

```bash
cp .env.example .env
```

Then configure the appropriate values.

# 🗁 Restart the Development Server

Vite loads environment files when the development server starts.

After modifying `.env` files, restart the server:

```bash
# Stop the running server with Ctrl+C
npm run dev
```

Changes to environment files are not guaranteed to take effect through ordinary hot module replacement.

# 🗁 Understand Client-Side Environment Security

Frontend environment variables are not secret.

Vite statically replaces references to exposed environment variables during development and production builds.

For example:

```env
VITE_API_BASE_URL=https://api.example.com
VITE_PUBLIC_CLIENT_ID=public-client-id
```

These values can be inspected by users through browser developer tools or generated JavaScript assets.

Never expose:

* Database passwords
* Private API keys
* JWT signing secrets
* OAuth client secrets
* Cloud provider secret keys
* Private access tokens
* Server-side credentials

Use backend services to handle sensitive credentials and privileged operations.

# 🗁 Environment Configuration Workflow

The following diagram illustrates how environment configuration is loaded and used.

```mermaid
flowchart TD
    A["Environment Files"] --> B["Vite Environment Loader"]
    C["Process Environment Variables"] --> B
    B --> D["Resolve Environment and Mode"]
    D --> E["Apply Variable Precedence"]
    E --> F["Expose VITE_ Variables"]
    F --> G["Frontend Configuration Module"]
    G --> H["Application Components"]
    G --> I["API Services"]
    I --> J["Backend API"]
```

# 🗁 Complete Configuration Example

A practical project configuration may look like this:

`.env.development`

```env
VITE_APP_NAME=My Application
VITE_APP_ENV=development
VITE_API_BASE_URL=http://localhost:3000/api
VITE_REQUEST_TIMEOUT=10000
```

`.env.production`

```env
VITE_APP_NAME=My Application
VITE_APP_ENV=production
VITE_API_BASE_URL=https://api.example.com
VITE_REQUEST_TIMEOUT=15000
```

`src/config/env.js`

```javascript
function getRequiredEnv(name) {
  const value = import.meta.env[name];

  if (!value) {
    throw new Error(`Missing required environment variable: ${name}`);
  }

  return value;
}

const requestTimeout = Number(
  getRequiredEnv("VITE_REQUEST_TIMEOUT")
);

if (!Number.isFinite(requestTimeout) || requestTimeout <= 0) {
  throw new Error("VITE_REQUEST_TIMEOUT must be a positive number");
}

const env = Object.freeze({
  appName: getRequiredEnv("VITE_APP_NAME"),
  environment: getRequiredEnv("VITE_APP_ENV"),
  apiBaseUrl: getRequiredEnv("VITE_API_BASE_URL"),
  requestTimeout,
});

export default env;
```

`src/App.jsx`

```jsx
import env from "./config/env";

function App() {
  return (
    <main className="p-8">
      <h1 className="text-2xl font-bold">
        {env.appName}
      </h1>

      <p className="mt-2">
        Environment: {env.environment}
      </p>
    </main>
  );
}

export default App;
```

# 🗁 Verify the Configuration

Use the following checklist:

* [ ] Environment files are created in the project root.
* [ ] Public variables use the `VITE_` prefix.
* [ ] Development configuration is correct.
* [ ] Production configuration is correct.
* [ ] Custom modes are configured when required.
* [ ] Environment variables are accessed through `import.meta.env`.
* [ ] Required variables are validated.
* [ ] TypeScript environment types are configured when applicable.
* [ ] Sensitive files are excluded from version control.
* [ ] `.env.example` documents required variables.
* [ ] The development server is restarted after environment changes.
* [ ] Production builds use the intended environment values.

# 🗁 Best Practices

* Keep environment-specific configuration outside application components.
* Use descriptive and consistent environment variable names.
* Prefix only intentionally public frontend variables with `VITE_`.
* Centralize configuration access in a dedicated module.
* Validate required values during application initialization.
* Maintain `.env.example` as the configuration reference.
* Keep production and development API endpoints separate.
* Avoid committing local environment files.
* Never store secrets in frontend environment variables.
* Remember that frontend environment values are embedded in publicly accessible application assets.
* Use deployment-platform environment configuration when appropriate.
* Rebuild the frontend whenever build-time environment values change.

# 🗁 Useful References

* [Vite Environment Variables and Modes](https://vite.dev/guide/env-and-mode)
* [Vite Configuration](https://vite.dev/config/)
* [Vite Static Asset Handling](https://vite.dev/guide/assets)
* [Node.js Environment Variables](https://nodejs.org/api/environment_variables.html)
