# Frontend Troubleshooting

Frontend troubleshooting is the systematic process of identifying, diagnosing, and resolving problems that affect the development, execution, rendering, performance, and deployment of frontend applications.

Frontend applications commonly use technologies such as:

* HTML
* CSS
* JavaScript
* TypeScript
* React
* Vue
* Angular
* Next.js
* Nuxt
* Vite
* Webpack
* Node.js-based build tools
* Package managers such as npm, pnpm, and Yarn

Frontend issues can occur during development, dependency installation, compilation, runtime execution, browser rendering, API communication, or production deployment.

A problem that appears as a blank page or broken interface may originate from several different layers, including application code, build configuration, browser compatibility, network communication, authentication, or server-side rendering.

A structured troubleshooting process helps identify the actual failure instead of applying random fixes.

# 🗁 Common Frontend Problems

| Problem | Description | Common causes |
|---|---|---|
| Build failure | Application cannot compile or generate production assets | Syntax errors, dependency conflicts, configuration errors |
| Dependency installation failure | Packages cannot be installed | Network problems, incompatible versions, lockfile conflicts |
| Module not found | Application cannot resolve an imported module | Incorrect paths, missing packages, filename case mismatch |
| Runtime error | Application fails while executing | Undefined values, invalid operations, unhandled exceptions |
| Hydration error | Server-rendered HTML does not match client rendering | Nondeterministic rendering, browser-only APIs, invalid HTML |
| API request failure | Frontend cannot communicate with an API | Incorrect URL, server failure, network problems |
| CORS error | Browser blocks a cross-origin request | Incorrect server CORS configuration |
| Authentication problem | User cannot authenticate or maintain a session | Expired tokens, cookie configuration, incorrect credentials |
| Blank page | Application loads without visible content | JavaScript errors, routing problems, rendering failures |
| Slow page load | Application takes too long to become usable | Large assets, inefficient code, network latency |
| Production build problem | Application works locally but fails after deployment | Environment differences, missing variables, deployment configuration |

# 🗁 Frontend Application Architecture

A typical frontend application contains several interconnected components.

```mermaid
flowchart TD
    A["User"] --> B["Browser"]
    B --> C["Frontend Application"]
    C --> D["HTML and CSS"]
    C --> E["JavaScript Runtime"]
    C --> F["Application State"]
    E --> G["Routing"]
    E --> H["API Client"]
    H --> I["Backend API"]
    I --> J["Database"]
    C --> K["Build and Deployment Assets"]
    K --> L["Web Server or CDN"]
```

A failure in any layer can affect the user interface.

For example:

* Incorrect CSS can make elements invisible.
* JavaScript exceptions can stop rendering.
* Routing errors can prevent pages from loading.
* API failures can leave components without data.
* Incorrect deployment paths can prevent assets from loading.
* Authentication failures can redirect users unexpectedly.

# 🗁 Frontend Troubleshooting Workflow

Follow a consistent process when investigating frontend issues.

```mermaid
flowchart TD
    A["Frontend Problem Reported"] --> B["Reproduce the Problem"]
    B --> C["Identify Affected Environment"]
    C --> D["Inspect Browser Console"]
    D --> E["Inspect Network Requests"]
    E --> F["Check Application Logs"]
    F --> G["Inspect Recent Code and Configuration Changes"]
    G --> H["Identify Root Cause"]
    H --> I["Apply a Controlled Fix"]
    I --> J["Run Tests and Build"]
    J --> K["Verify in Browser"]
    K --> L{"Problem Resolved?"}
    L -->|No| D
    L -->|Yes| M["Document the Resolution"]
```

# 🗁 Initial Troubleshooting Checklist

Before changing application code, collect the basic diagnostic information.

* [ ] Identify the affected application and version.
* [ ] Identify the affected page or route.
* [ ] Determine whether the issue occurs locally, in staging, or in production.
* [ ] Identify the affected browser and version.
* [ ] Reproduce the problem consistently.
* [ ] Record the exact error message.
* [ ] Open browser developer tools.
* [ ] Inspect the Console tab.
* [ ] Inspect the Network tab.
* [ ] Check HTTP response status codes.
* [ ] Verify API endpoint URLs.
* [ ] Check environment variables.
* [ ] Review recent code changes.
* [ ] Review dependency and lockfile changes.
* [ ] Check build output.
* [ ] Check deployment logs.
* [ ] Determine whether the issue affects all users or only specific users.

# 🗁 Browser Developer Tools

Browser developer tools are essential for diagnosing frontend problems.

Commonly used browsers provide developer tools through:

| Browser | Developer tools shortcut |
|---|---|
| Google Chrome | `F12` or `Ctrl + Shift + I` |
| Microsoft Edge | `F12` or `Ctrl + Shift + I` |
| Mozilla Firefox | `F12` or `Ctrl + Shift + I` |
| Safari | Enable Develop menu, then use Web Inspector |

Important developer tools panels:

| Panel | Purpose |
|---|---|
| Elements | Inspect HTML elements and CSS styles |
| Console | Identify JavaScript errors and warnings |
| Network | Inspect HTTP requests, responses, and timing |
| Sources | Debug JavaScript and inspect loaded source files |
| Application/Storage | Inspect cookies, local storage, and service workers |
| Performance | Analyze runtime performance |
| Memory | Investigate memory usage and leaks |
| Security | Inspect certificate and security-related information |

# 🗁 Inspect Browser Console Errors

Open the Console panel and look for:

* JavaScript exceptions.
* Unhandled promise rejections.
* Missing resource errors.
* Failed module imports.
* Framework warnings.
* Hydration errors.
* Content Security Policy violations.
* Deprecated API usage.

Example:

```javascript
Uncaught TypeError: Cannot read properties of undefined
```

This indicates that the application attempted to access a property on an undefined value.

Another example:

```javascript
Uncaught ReferenceError: process is not defined
```

This may indicate that code expects a Node.js environment but is executing in a browser.

Do not ignore the first meaningful error. Later errors may be consequences of the original failure.

# 🗁 Inspect Network Requests

Use the Network panel to inspect requests made by the application.

Check:

* Request URL.
* HTTP method.
* Request headers.
* Response headers.
* HTTP status code.
* Response body.
* Request timing.
* Redirects.
* Failed resources.
* CORS-related errors.

Common HTTP status codes:

| Status code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful request without response body |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 400 | Bad request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 405 | Method not allowed |
| 408 | Request timeout |
| 429 | Too many requests |
| 500 | Internal server error |
| 502 | Bad gateway |
| 503 | Service unavailable |
| 504 | Gateway timeout |

A failed frontend request does not always indicate a frontend defect. The backend, network, proxy, or authentication layer may be responsible.

# 🗁 Inspect Application Storage

Frontend applications may store information in browser storage.

Common storage mechanisms:

| Storage | Purpose |
|---|---|
| Cookies | Session identifiers and authentication-related data |
| Local Storage | Persistent browser-side key-value data |
| Session Storage | Data retained for the current tab session |
| IndexedDB | Structured client-side database |
| Cache Storage | Cached resources used by service workers |

Use the Application or Storage panel to inspect these resources.

Example JavaScript:

```javascript
localStorage.getItem("theme");
sessionStorage.getItem("user");
document.cookie;
```

Do not expose authentication tokens, session identifiers, or sensitive user data when collecting diagnostic evidence.

# 🗁 Check Frontend Project Configuration

Inspect important project files.

Common configuration files include:

| File | Purpose |
|---|---|
| `package.json` | Dependencies, scripts, and package metadata |
| `package-lock.json` | npm dependency lockfile |
| `pnpm-lock.yaml` | pnpm dependency lockfile |
| `yarn.lock` | Yarn dependency lockfile |
| `tsconfig.json` | TypeScript compiler configuration |
| `vite.config.js` | Vite configuration |
| `webpack.config.js` | Webpack configuration |
| `next.config.js` | Next.js configuration |
| `.env` | Environment-specific configuration |
| `.gitignore` | Files excluded from Git |
| `eslint.config.js` | ESLint configuration |

Check for:

* Incorrect dependency versions.
* Missing scripts.
* Invalid build configuration.
* Incorrect import aliases.
* Missing environment variables.
* Incorrect asset paths.
* Inconsistent package manager usage.
* Unsupported runtime versions.

# 🗁 Check Runtime and Package Manager Versions

Check Node.js:

```bash
node --version
```

Check npm:

```bash
npm --version
```

Check pnpm:

```bash
pnpm --version
```

Check Yarn:

```bash
yarn --version
```

Check the project's required runtime version in:

* `package.json`
* `.nvmrc`
* `.node-version`
* `.tool-versions`
* Project documentation
* CI/CD configuration

A mismatch between local, CI, and production runtime versions can cause installation, build, or execution problems.

# 🗁 Identify Development and Production Differences

An application may work locally but fail after deployment.

Compare the environments:

| Area | Development | Production |
|---|---|---|
| Build mode | Development server | Optimized production build |
| Environment variables | Local development values | Deployment-specific values |
| API endpoint | Local or development API | Production API |
| Source maps | Often enabled | May be restricted |
| Error handling | Detailed diagnostics | Controlled error reporting |
| Asset paths | Development paths | Deployment base path |
| Caching | Usually limited | CDN and browser caching |
| Security | Relaxed development settings | Production security policies |

Investigate differences rather than assuming that a successful local run guarantees a successful production deployment.

# 🗁 Common Diagnostic Commands

Install dependencies using npm:

```bash
npm install
```

Perform a clean installation from the lockfile:

```bash
npm ci
```

Run the development server:

```bash
npm run dev
```

Run the production build:

```bash
npm run build
```

Run project tests:

```bash
npm test
```

Run linting when configured:

```bash
npm run lint
```

Inspect installed dependencies:

```bash
npm list --depth=0
```

Check for outdated packages:

```bash
npm outdated
```

Use the package manager and scripts defined by the project. Do not switch package managers or regenerate lockfiles casually during troubleshooting.

# 🗁 Frontend Troubleshooting Best Practices

* Reproduce the problem before changing code.
* Identify the exact failing layer.
* Read the first meaningful browser console error.
* Inspect network requests and responses.
* Compare development and production configuration.
* Check dependency and runtime compatibility.
* Review recent commits and deployments.
* Use source maps when available and appropriate.
* Avoid changing multiple unrelated variables simultaneously.
* Prefer minimal, reversible fixes.
* Add regression tests for resolved defects.
* Verify the fix across relevant browsers and devices.
* Monitor production after deployment.
* Document the root cause and corrective action.

# 🗁 Frontend Troubleshooting File Structure

This section contains individual guides for common frontend failures.

| File | Topic |
|---|---|
| `01-build-failure.md` | Diagnose and resolve frontend compilation and build failures |
| `02-dependency-installation-failure.md` | Troubleshoot package installation and dependency resolution |
| `03-module-not-found.md` | Resolve missing module and import errors |
| `04-runtime-error.md` | Investigate JavaScript and application runtime failures |
| `05-hydration-error.md` | Diagnose server-side rendering and client hydration mismatches |
| `06-api-request-failure.md` | Troubleshoot failed frontend API requests |
| `07-cors-error.md` | Diagnose and resolve Cross-Origin Resource Sharing problems |
| `08-authentication-problem.md` | Investigate frontend authentication and session failures |
| `09-blank-page.md` | Diagnose frontend applications that render a blank page |
| `10-slow-page-load.md` | Identify and resolve frontend loading performance problems |
| `11-production-build-problem.md` | Troubleshoot issues that occur during production builds and deployment |

# 🗁 Final Verification Checklist

After resolving a frontend issue:

* [ ] The original problem can no longer be reproduced.
* [ ] Browser console contains no related errors.
* [ ] Required network requests succeed.
* [ ] API responses contain expected data.
* [ ] Application routes work correctly.
* [ ] Authentication and session handling work correctly.
* [ ] UI rendering is correct.
* [ ] Responsive layouts work on relevant screen sizes.
* [ ] Production build completes successfully.
* [ ] Automated tests pass.
* [ ] No unrelated functionality has regressed.
* [ ] Relevant browsers have been tested.
* [ ] Deployment configuration is correct.
* [ ] Production behavior has been verified.
* [ ] Root cause and corrective action are documented.
