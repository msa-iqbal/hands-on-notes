# Frontend Production Build Problem

A frontend production build problem occurs when an application cannot generate, complete, deploy, or correctly execute its optimized production assets.

Frontend projects commonly use build tools such as:

* Vite.
* Webpack.
* Next.js.
* Angular CLI.
* Create React App.
* Rollup.
* Parcel.
* esbuild.

These tools transform development source code into production-ready HTML, CSS, JavaScript, and static assets.

Production builds typically perform:

* Code compilation.
* Type checking, depending on configuration.
* Module bundling.
* Tree shaking.
* Code splitting.
* Minification.
* Asset optimization.
* Environment variable substitution.
* CSS processing.
* Static file generation.

A production build may fail during compilation, or it may complete successfully but produce an application that does not work after deployment.

Common symptoms include:

* Build command exits with an error.
* TypeScript compilation fails.
* Module resolution fails.
* Missing dependency errors.
* Invalid environment configuration.
* Build process runs out of memory.
* Production JavaScript contains runtime errors.
* Generated assets return 404.
* Application works in development but fails in production.
* Incorrect API URL is embedded in the build.
* CSS or images are missing after deployment.
* Dynamic imports fail.
* Build output is incomplete.
* Production server returns an incorrect document.
* Application displays a blank page after deployment.

Production build troubleshooting requires separating two major problem categories:

| Category | Description |
|---|---|
| Build-time failure | The build process cannot generate the expected output |
| Runtime or deployment failure | The build succeeds, but the generated application does not work correctly |

The first step is to identify exactly where the failure occurs.

# 🗁 Understand the Production Build Process

A typical frontend production build follows several stages.

```mermaid
flowchart TD
    A["Frontend Source Code"] --> B["Dependency Resolution"]
    B --> C["Type Checking and Compilation"]
    C --> D["Module Bundling"]
    D --> E["Tree Shaking and Optimization"]
    E --> F["Minification and Asset Processing"]
    F --> G["Generate Production Output"]
    G --> H["Production Testing"]
    H --> I["Deploy Static Assets or Application"]
    I --> J["Browser Loads Production Application"]
```

A failure in any stage can prevent successful deployment or application execution.

| Stage | Common problem |
|---|---|
| Dependency resolution | Missing or incompatible packages |
| Type checking | TypeScript errors |
| Compilation | Syntax or compiler errors |
| Bundling | Module resolution or circular dependency problems |
| Tree shaking | Incorrect side-effect configuration |
| Minification | Tooling or configuration incompatibility |
| Asset processing | Missing images, fonts, or styles |
| Output generation | Permission or disk-space problems |
| Deployment | Incorrect output directory or incomplete files |
| Runtime | Environment, routing, or JavaScript errors |

# 🗁 Identify the Build Tool and Project Structure

Before troubleshooting, identify the framework and build tool.

Inspect the project directory:

```bash
ls -lah
```

Inspect the package configuration:

```bash
cat package.json
```

Look for:

* `scripts`.
* `dependencies`.
* `devDependencies`.
* Build tool packages.
* Framework packages.
* Node.js engine requirements.

Example:

```json
{
    "scripts": {
        "dev": "vite",
        "build": "vite build",
        "preview": "vite preview"
    },
    "dependencies": {
        "react": "^19.0.0",
        "react-dom": "^19.0.0"
    },
    "devDependencies": {
        "vite": "^6.0.0",
        "typescript": "~5.7.0"
    }
}
```

Do not assume every frontend project uses the same build command or output directory.

Common defaults include:

| Tool | Typical build command | Typical output |
|---|---|---|
| Vite | `npm run build` | `dist/` |
| Create React App | `npm run build` | `build/` |
| Next.js | `npm run build` | `.next/` |
| Angular CLI | `ng build` | `dist/` |
| Webpack | Project-specific script | Configured output directory |
| Parcel | `npm run build` | Configured output directory |

Always verify the actual project configuration.

# 🗁 Verify Node.js and Package Manager Versions

Incompatible runtime or package manager versions can cause build failures.

Check Node.js:

```bash
node --version
```

Check npm:

```bash
npm --version
```

Check Yarn:

```bash
yarn --version
```

Check pnpm:

```bash
pnpm --version
```

Check the required Node.js version in:

* `package.json`.
* `.nvmrc`.
* `.node-version`.
* `.tool-versions`.
* CI/CD configuration.
* Framework documentation.

Example:

```json
{
    "engines": {
        "node": ">=20.0.0"
    }
}
```

The actual requirement depends on the framework and dependency versions.

If the project uses a Node.js version manager:

```bash
nvm install
nvm use
```

When `.nvmrc` is configured, these commands install and select the specified version.

Verify the selected version:

```bash
node --version
```

Use a supported runtime version consistently across local development, CI/CD, and production build environments.

# 🗁 Check Dependency Installation

Missing or incorrectly installed dependencies can prevent production builds.

Common errors:

```text
Cannot find module 'vite'
```

```text
Module not found: Can't resolve 'react'
```

```text
ERR_MODULE_NOT_FOUND
```

Check installed dependencies:

```bash
npm ls --depth=0
```

Check whether a package is installed:

```bash
npm ls vite
```

Install dependencies:

```bash
npm install
```

For a project with a valid npm lockfile, use:

```bash
npm ci
```

`npm ci` provides a clean, lockfile-based installation suitable for automated builds.

It removes the existing `node_modules` directory and installs the dependency tree defined by the lockfile.

For Yarn:

```bash
yarn install --immutable
```

For pnpm:

```bash
pnpm install --frozen-lockfile
```

Use the command appropriate to the package manager and lockfile used by the project.

# 🗁 Resolve Lockfile Problems

Lockfile inconsistencies can cause different dependency versions to be installed across development and production environments.

Common lockfiles:

```text
package-lock.json
yarn.lock
pnpm-lock.yaml
```

Check whether the repository contains multiple lockfiles.

A project should normally use one package manager and maintain its corresponding lockfile.

For npm:

```bash
npm install
```

Review the resulting lockfile changes.

For a clean installation:

```bash
npm ci
```

If `npm ci` reports that `package.json` and `package-lock.json` are inconsistent, reconcile the dependency definitions and regenerate the lockfile intentionally.

Do not delete the lockfile as a routine troubleshooting step. It is part of reproducible dependency management.

# 🗁 Check Development Dependencies

Some build tools are installed as development dependencies.

Example:

```json
{
    "devDependencies": {
        "vite": "^6.0.0",
        "typescript": "~5.7.0"
    }
}
```

If a build environment installs production dependencies only, required build tools may be missing.

For npm:

```bash
npm ci
npm run build
```

In CI environments, ensure development dependencies are available during the build stage.

For containerized builds, separate build-time dependencies from the final runtime image when appropriate.

Do not move every development dependency into production dependencies merely to hide a build-stage configuration problem.

# 🗁 Fix Module Resolution Errors

A production build may fail when a module cannot be resolved.

Example:

```text
Module not found: Error: Can't resolve './components/Header'
```

Check:

* Import path.
* File existence.
* File extension.
* Directory structure.
* Filename capitalization.
* Package installation.
* Alias configuration.
* Export names.

Example:

```javascript
import Header from "./components/Header";
```

Verify the actual filename:

```bash
find src/components -maxdepth 2 -type f
```

A common problem occurs when development takes place on a case-insensitive filesystem but the production build runs on Linux.

Example:

```javascript
import Header from "./components/header";
```

Actual file:

```text
Header.jsx
```

Correct the import:

```javascript
import Header from "./components/Header";
```

Keep import paths consistent with the exact filename capitalization.

# 🗁 Check TypeScript Compilation Errors

TypeScript errors can prevent production builds when type checking is part of the build process.

Example:

```text
Type 'string | undefined' is not assignable to type 'string'.
```

Problematic code:

```typescript
function greet(name?: string): string {
    return "Hello " + name.toUpperCase();
}
```

The `name` parameter may be undefined.

Correct implementation:

```typescript
function greet(name?: string): string {
    return "Hello " + (name ?? "Guest").toUpperCase();
}
```

Run the TypeScript compiler:

```bash
npx tsc --noEmit
```

Check:

* Missing type definitions.
* Invalid function arguments.
* Incorrect return types.
* Undefined values.
* Missing properties.
* Invalid imports.
* Incompatible library types.
* Strict mode violations.
* Incorrect TypeScript configuration.

Inspect `tsconfig.json` to understand the project's compiler settings.

Do not disable strict type checking simply to make a production build pass. Fix the actual type errors unless a deliberate project-level configuration change is justified.

# 🗁 Check Build Script Configuration

Inspect the build script in `package.json`.

Example:

```json
{
    "scripts": {
        "dev": "vite",
        "build": "tsc -b && vite build",
        "preview": "vite preview"
    }
}
```

The build command performs two operations:

1. TypeScript project compilation checks.
2. Vite production bundling.

If the command fails, identify which operation produced the error.

Run the steps separately when necessary:

```bash
npx tsc -b
```

```bash
npx vite build
```

For other frameworks, use their configured build scripts.

Avoid replacing an existing build script without understanding its purpose.

# 🗁 Resolve Build Configuration Errors

Incorrect build configuration can prevent compilation or generate unusable output.

Potential configuration files include:

```text
vite.config.js
vite.config.ts
webpack.config.js
next.config.js
angular.json
tsconfig.json
postcss.config.js
tailwind.config.js
```

Check:

* Invalid configuration properties.
* Incorrect plugin setup.
* Missing plugins.
* Incorrect aliases.
* Invalid output paths.
* Unsupported options.
* Environment-specific configuration.
* Plugin version compatibility.

Example Vite configuration:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
    plugins: [react()],
    build: {
        outDir: "dist",
        sourcemap: true
    }
});
```

Use only configuration options supported by the installed build tool version.

# 🗁 Fix Vite Production Build Failures

For Vite applications, run:

```bash
npm run build
```

A successful build should generate the configured output directory.

Inspect:

```bash
ls -lah dist/
```

Inspect generated files:

```bash
find dist -maxdepth 3 -type f
```

Test the production output:

```bash
npm run preview
```

Common Vite problems include:

* Missing dependencies.
* Invalid imports.
* Incorrect `base` configuration.
* TypeScript build failures.
* Plugin errors.
* Missing environment variables.
* Asset path problems.
* Memory limitations.
* Incorrect deployment directory.

Check the build configuration:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    base: "/"
});
```

For deployment under a subdirectory:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    base: "/my-app/"
});
```

The base path must match the application's actual public deployment path.

# 🗁 Fix Webpack Production Build Failures

Webpack production builds may fail because of:

* Invalid loader configuration.
* Missing plugins.
* Incorrect entry points.
* Module resolution errors.
* Loader version incompatibility.
* Asset processing failures.
* Incorrect output configuration.
* Minification problems.

A basic configuration:

```javascript
const path = require("path");

module.exports = {
    mode: "production",

    entry: "./src/index.js",

    output: {
        path: path.resolve(__dirname, "dist"),
        filename: "bundle.js",
        clean: true
    }
};
```

Run the configured build command:

```bash
npm run build
```

Check the first meaningful error in the output.

Webpack may report several dependent errors after one initial configuration or compilation failure.

Correct the root cause before addressing secondary messages.

# 🗁 Fix Next.js Production Build Failures

Next.js production builds may fail because of:

* TypeScript errors.
* Invalid page or layout exports.
* Server Component errors.
* Client Component boundary problems.
* Missing environment variables.
* Static generation failures.
* Invalid metadata configuration.
* Unsupported Node.js version.
* Incorrect route configuration.
* Failed data fetching during build.

Run:

```bash
npm run build
```

Inspect the complete build output.

For production testing:

```bash
npm run start
```

The production server requires a successful build first.

Check whether the project uses:

* App Router.
* Pages Router.
* Static generation.
* Server-side rendering.
* Dynamic routes.
* Middleware.
* Server Actions.

Do not assume every Next.js build error is a frontend compilation problem. Some failures originate from server-side code executed during the build.

# 🗁 Fix Angular Production Build Failures

Angular applications commonly use the Angular CLI.

Run:

```bash
ng build
```

Or use the project script:

```bash
npm run build
```

Inspect the build configuration in:

```text
angular.json
```

Check:

* Build configuration name.
* Production optimization settings.
* File replacements.
* Environment configuration.
* Output path.
* Asset configuration.
* Stylesheet references.
* TypeScript errors.
* Budget violations.

A project may define a production configuration separately from its development configuration.

Verify that the expected configuration is being used.

# 🗁 Check Production Environment Variables

Frontend build tools frequently embed environment variables into generated JavaScript during compilation.

A variable available in development may be missing during the production build.

Example Vite configuration:

```env
VITE_API_URL=https://api.example.com
```

Usage:

```javascript
const apiUrl = import.meta.env.VITE_API_URL;
```

Next.js public variable:

```env
NEXT_PUBLIC_API_URL=https://api.example.com
```

Usage:

```javascript
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

Create React App variable:

```env
REACT_APP_API_URL=https://api.example.com
```

Usage:

```javascript
const apiUrl = process.env.REACT_APP_API_URL;
```

Verify:

* Variable prefix.
* Variable name.
* Environment file.
* CI/CD variable configuration.
* Build-time availability.
* Value format.
* Correct API endpoint.

Many client-side environment variables are replaced during the build process.

Changing an environment variable after generating the frontend bundle may not change the value already embedded in the files.

Rebuild the application when build-time configuration changes.

Never expose private API keys, database credentials, signing secrets, or other sensitive values through client-side environment variables.

# 🗁 Check Production Mode Differences

Development and production modes may behave differently.

Development environments often provide:

* Hot module replacement.
* Detailed error messages.
* Development-only checks.
* Unminified code.
* Different caching behavior.
* Development server routing.
* Local environment variables.

Production environments commonly use:

* Minified JavaScript.
* Optimized CSS.
* Tree shaking.
* Code splitting.
* Static asset generation.
* Production API endpoints.
* Browser and CDN caching.

A project that works in development is not automatically production-ready.

Test the actual optimized build locally before deployment.

# 🗁 Diagnose Minification Problems

Minification reduces JavaScript size by removing unnecessary characters and applying code transformations.

Occasionally, a build may fail during minification or generate code that exposes an application assumption.

Potential causes:

* Minifier configuration.
* Unsupported syntax.
* Invalid dependency output.
* Incorrect package side-effect metadata.
* Build plugin incompatibility.
* Code relying on development-only behavior.

Inspect the full build output and identify whether the error occurs during transformation or execution.

Temporarily disabling minification in a local diagnostic build can help isolate the stage:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    build: {
        minify: false
    }
});
```

This is a diagnostic technique, not necessarily a production fix.

If the non-minified build works, investigate the failing dependency, transformation, plugin, or code assumption.

Restore appropriate production optimization after resolving the issue.

# 🗁 Investigate Tree Shaking Problems

Tree shaking removes code that the bundler determines is unused.

Incorrect package metadata or side-effect assumptions can cause required code to be removed.

Example package configuration:

```json
{
    "sideEffects": false
}
```

This declaration tells compatible bundlers that modules in the package do not have side effects.

If a package contains CSS imports or initialization modules that must execute, an overly broad declaration can cause problems.

A more precise declaration may be:

```json
{
    "sideEffects": [
        "*.css",
        "./src/register-components.js"
    ]
}
```

Use package metadata carefully.

Do not disable tree shaking globally unless there is a verified reason.

# 🗁 Resolve Dynamic Import and Chunk Errors

Production builds frequently split applications into multiple JavaScript chunks.

A route or component may load dynamically.

Example:

```javascript
const Reports = () => import("./pages/Reports");
```

Common production errors:

```text
ChunkLoadError
```

```text
Failed to fetch dynamically imported module
```

Possible causes:

* Missing generated chunk.
* Incorrect asset path.
* Stale HTML referencing an old chunk.
* Deployment removed files too early.
* CDN cache inconsistency.
* Network request failure.
* Incorrect base path.

Check the failed request in the Network tab.

Verify:

* Requested URL.
* HTTP status.
* Response content.
* Deployment output.
* Cache behavior.
* Build version.

For deployments that replace assets, consider retaining old hashed assets long enough for clients using older HTML documents to complete navigation.

# 🗁 Check Missing Static Assets

Production builds may fail to include assets referenced incorrectly.

Common assets include:

* Images.
* Fonts.
* SVG files.
* CSS files.
* JSON files.
* WebAssembly modules.

Check:

```bash
find dist -type f
```

Inspect the generated HTML and CSS references:

```bash
grep -R "assets/" dist/
```

Verify that referenced files exist in the output directory.

Use build-tool-supported asset imports rather than relying on paths that only work from the development server.

Example Vite asset import:

```javascript
import logoUrl from "./assets/logo.svg";

function Header() {
    return (
        <img src={logoUrl} alt="Company logo" />
    );
}
```

For files placed in Vite's `public/` directory, reference them using the appropriate public base path.

# 🗁 Fix Incorrect Asset Base Paths

An application deployed at the domain root and one deployed under a subdirectory require different asset paths.

Domain root:

```text
https://example.com/
```

Subdirectory:

```text
https://example.com/my-app/
```

A Vite configuration for the subdirectory:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    base: "/my-app/"
});
```

Rebuild:

```bash
npm run build
```

Inspect generated asset references:

```bash
grep -oE 'src="[^"]+|href="[^"]+' dist/index.html
```

Verify that the browser requests assets from the correct deployment location.

# 🗁 Check Build Output Directory

A build may complete successfully but generate files in a different directory than the deployment process expects.

Common directories:

```text
dist/
build/
.next/
out/
```

Inspect the configured output directory.

For Vite:

```javascript
export default {
    build: {
        outDir: "dist"
    }
};
```

For Webpack:

```javascript
output: {
    path: path.resolve(__dirname, "build")
}
```

For Angular, inspect `angular.json`.

For Next.js, inspect the build and deployment configuration.

Ensure the deployment process publishes the actual generated output rather than the project source directory or an outdated artifact.

# 🗁 Check File Permissions and Disk Space

Build processes need permission to read source files and write generated output.

Check disk space:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Check project directory:

```bash
ls -lah
```

Inspect output directory permissions:

```bash
stat dist
```

Check directory ownership:

```bash
namei -l dist
```

Potential problems:

* Disk full.
* Inodes exhausted.
* Read-only filesystem.
* Incorrect directory ownership.
* Insufficient write permissions.
* CI runner storage limitations.

Correct the underlying storage or permission problem.

Avoid using broad permissions such as `chmod -R 777` to solve build failures.

# 🗁 Resolve JavaScript Heap Memory Errors

Large frontend projects may exceed the default Node.js heap limit during production builds.

Typical error:

```text
FATAL ERROR: Reached heap limit
Allocation failed - JavaScript heap out of memory
```

Check available system memory:

```bash
free -h
```

Inspect Node.js memory settings:

```bash
node -e "console.log(require('v8').getHeapStatistics())"
```

Increase the heap limit when the build genuinely requires more memory:

```bash
NODE_OPTIONS="--max-old-space-size=4096" npm run build
```

The value is expressed in megabytes.

For Windows PowerShell:

```powershell
$env:NODE_OPTIONS="--max-old-space-size=4096"
npm run build
```

Use a value appropriate for available system or CI runner memory.

Increasing the heap limit does not fix memory leaks or inefficient build configuration. Investigate dependency size, build plugins, generated assets, and parallel processing if memory consumption remains excessive.

# 🗁 Resolve OpenSSL and Runtime Compatibility Errors

Older build tooling may fail with newer Node.js or OpenSSL versions.

An example error:

```text
error:0308010C:digital envelope routines::unsupported
```

Possible causes include outdated build dependencies and incompatible cryptographic APIs.

Preferred troubleshooting steps:

1. Identify the Node.js version.
2. Identify the build tool version.
3. Check framework compatibility.
4. Upgrade incompatible dependencies.
5. Use a supported runtime version.
6. Rebuild the application.

A temporary compatibility workaround sometimes used with older tooling is:

```bash
NODE_OPTIONS=--openssl-legacy-provider npm run build
```

Use this only when the compatibility issue is confirmed and a dependency upgrade or supported runtime is not immediately practical.

Do not treat the legacy provider as a permanent substitute for maintaining compatible build tooling.

# 🗁 Fix CSS Processing and PostCSS Errors

CSS processing failures may originate from PostCSS, Sass, Tailwind CSS, or other build plugins.

Common errors:

```text
Unknown word
```

```text
Cannot find module 'postcss'
```

```text
Error: Cannot find module 'sass'
```

Inspect:

* CSS syntax.
* PostCSS configuration.
* Plugin versions.
* Sass dependencies.
* Tailwind configuration.
* CSS import paths.
* Build tool compatibility.

Check installed packages:

```bash
npm ls postcss
```

```bash
npm ls sass
```

Install the required package if it is genuinely missing:

```bash
npm install -D sass
```

Use the version supported by the project's build tool and framework.

# 🗁 Check Dependency Version Conflicts

Incompatible package versions can cause compilation failures or production runtime problems.

Inspect the dependency tree:

```bash
npm ls
```

Check outdated dependencies:

```bash
npm outdated
```

Inspect a specific package:

```bash
npm ls react
```

Look for:

* Peer dependency conflicts.
* Duplicate framework versions.
* Unsupported Node.js versions.
* Incompatible build plugins.
* Deprecated APIs.
* Incorrect package versions.

Avoid blindly updating every dependency.

Upgrade related packages deliberately and test the application after each meaningful change.

# 🗁 Fix Case-Sensitive Filesystem Problems

A frontend project may build successfully on Windows or macOS but fail on Linux CI.

Example import:

```javascript
import Navbar from "./components/Navbar";
```

Actual filename:

```text
navbar.jsx
```

Some filesystems resolve this import despite the capitalization difference, while case-sensitive filesystems do not.

Inspect tracked filenames:

```bash
git ls-files
```

Correct the import or filename so both match exactly.

For Git filename changes where only capitalization differs, use an intermediate name:

```bash
git mv Navbar.jsx Navbar-temp.jsx
git mv Navbar-temp.jsx navbar.jsx
```

Use the filename capitalization consistently across the project.

# 🗁 Check Production API Configuration

A frontend build may embed an incorrect API endpoint.

Example development configuration:

```env
VITE_API_URL=http://localhost:3000
```

If this value is accidentally used in production, the deployed application may attempt to contact the developer's local machine.

Inspect the generated application and browser Network requests.

Verify:

* API hostname.
* Protocol.
* Port.
* Base path.
* CORS configuration.
* Authentication requirements.
* Production environment variable values.

Use the correct production endpoint:

```env
VITE_API_URL=https://api.example.com
```

Rebuild the frontend after changing build-time environment variables.

# 🗁 Check Source Maps and Production Debugging

Minified production code can make runtime errors difficult to diagnose.

Source maps help map generated JavaScript back to original source files.

For Vite:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    build: {
        sourcemap: true
    }
});
```

For Webpack:

```javascript
module.exports = {
    mode: "production",
    devtool: "source-map"
};
```

Source maps can expose source code and internal implementation details.

Choose a deployment strategy that protects sensitive source information, such as uploading source maps to an authorized error-monitoring service without publicly serving them.

# 🗁 Test the Production Build Locally

A successful compilation does not guarantee that the generated application works correctly.

Test the actual production output.

For Vite:

```bash
npm run build
npm run preview
```

For Create React App:

```bash
npm run build
npx serve -s build
```

For Next.js:

```bash
npm run build
npm run start
```

For Angular:

```bash
ng build
```

Serve the generated output using a suitable local web server.

Verify:

* Homepage loads.
* Nested routes work.
* Direct URL navigation works.
* Refresh works.
* JavaScript assets load.
* CSS assets load.
* Images and fonts load.
* API requests use the correct endpoints.
* Authentication works.
* No unexpected Console errors occur.
* Dynamic imports succeed.

For single-page applications, ensure the local server supports the appropriate route fallback behavior.

# 🗁 Check Production Runtime Errors

A build may succeed while the deployed application fails at runtime.

Common causes:

* Missing environment values.
* Invalid API URLs.
* Browser-only APIs accessed during server rendering.
* Incorrect authentication configuration.
* Failed dynamic imports.
* Hydration mismatches.
* Incorrect asset paths.
* Unsupported browser features.
* Incorrect deployment routing.

Inspect the browser Console:

```text
Developer Tools → Console
```

Inspect failed requests:

```text
Developer Tools → Network
```

Check the server logs for server-rendered applications:

```bash
sudo journalctl -u my-frontend-service -n 100
```

For static frontend applications, inspect web server logs and browser requests.

# 🗁 Check Deployment Artifact Integrity

The deployment process may publish an incomplete or incorrect build artifact.

Check the generated files:

```bash
find dist -type f
```

Check total output size:

```bash
du -sh dist
```

Compare the build artifact with the deployed directory.

For example:

```bash
diff -qr dist/ /var/www/my-app/
```

This command reports differences between the local build output and deployed directory.

Verify:

* All expected assets are present.
* The correct build was deployed.
* No stale files remain.
* The HTML references matching asset versions.
* File permissions are correct.
* The deployment process did not omit hidden or nested files.

For CI/CD, retain build logs and artifact identifiers so the deployed version can be traced to a specific source revision.

# 🗁 Fix Nginx Frontend Deployment Problems

For a static single-page application, Nginx must serve the generated output directory.

Example:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/my-app/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /assets/ {
        try_files $uri =404;
    }
}
```

The `try_files` directive supports frontend route fallback.

The assets location ensures missing static assets return 404 rather than silently receiving the application HTML document.

If API requests are served through the same domain, configure the API location separately:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Adjust the upstream and trailing slash behavior to match the backend routing design.

Validate the configuration:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

# 🗁 Check Docker Production Build Problems

Containerized frontend builds may fail because of:

* Incorrect Node.js image.
* Missing build dependencies.
* Incorrect working directory.
* Missing source files.
* Incorrect package installation.
* Missing build environment variables.
* Insufficient memory.
* Incorrect output copying.
* Incorrect runtime web server configuration.

Example multi-stage Dockerfile:

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

This example assumes:

* The project uses npm.
* A valid `package-lock.json` exists.
* The build command generates `dist/`.
* The frontend is a static application suitable for Nginx.

Next.js and other server-rendered frameworks may require a different runtime image and deployment architecture.

Build the image:

```bash
docker build -t frontend-app .
```

Inspect build output:

```bash
docker images
```

Run the container:

```bash
docker run --rm -p 8080:80 frontend-app
```

Open:

```text
http://localhost:8080
```

Inspect logs:

```bash
docker logs <container_name>
```

# 🗁 Check CI/CD Build Failures

A build that works locally may fail in a CI/CD environment.

Common reasons:

* Different Node.js versions.
* Different package manager versions.
* Missing environment variables.
* Incorrect working directory.
* Missing development dependencies.
* Lockfile mismatch.
* Insufficient memory.
* Case-sensitive filesystem.
* Missing build artifacts.
* Incorrect cache restoration.
* Network restrictions.

A reliable CI pipeline should perform deterministic dependency installation and build verification.

Example GitHub Actions workflow:

```yaml
name: Frontend Build

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run build
        run: npm run build

      - name: Verify build output
        run: test -f dist/index.html
```

This example assumes a Vite-style project that produces `dist/index.html`.

Adjust the Node.js version, build command, and output verification for the actual framework.

# 🗁 Check CI/CD Environment Variables

CI/CD systems may not automatically load local environment files.

Check the pipeline configuration and deployment environment.

Verify:

* Required variables exist.
* Variable names match the application.
* Values are available during the build.
* Secrets are not exposed in logs.
* Production values are used for production builds.
* Branch-specific configuration is correct.

For GitHub Actions, configure sensitive values through repository or environment secrets and variables.

Use ordinary variables for public frontend configuration and secrets only for values that must remain private on the server side.

# 🗁 Check Build Cache Problems

Build tools and CI systems may cache dependencies or intermediate outputs.

Stale or corrupted caches can cause inconsistent build behavior.

Potential caches include:

* npm cache.
* Yarn cache.
* pnpm store.
* Vite cache.
* Webpack cache.
* Framework build cache.
* CI dependency cache.

Inspect npm cache:

```bash
npm cache verify
```

If corruption is confirmed:

```bash
npm cache clean --force
```

For Vite:

```bash
rm -rf node_modules/.vite
```

For Next.js:

```bash
rm -rf .next
```

For a clean dependency installation:

```bash
rm -rf node_modules
npm ci
```

Use these operations selectively.

Deleting caches and dependencies increases build time and should not replace investigating the underlying cause.

# 🗁 Compare Local and CI Build Environments

When a build fails only in CI/CD, compare both environments.

| Area | Local | CI/CD |
|---|---|---|
| Node.js | Developer version | Runner version |
| Package manager | Local version | Pipeline version |
| Operating system | Windows, macOS, or Linux | Usually Linux |
| Filesystem | May be case-insensitive | Usually case-sensitive |
| Environment variables | Local files | Pipeline variables |
| Dependencies | Existing installation | Clean installation |
| Memory | Developer machine | Runner allocation |
| Cache | Local cache | CI cache |
| Permissions | User account | Runner account |
| Working directory | Project directory | Pipeline workspace |

Reproduce the CI environment locally where practical, especially when investigating operating-system or runtime compatibility issues.

# 🗁 Production Build Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Production Build Problem"] --> B["Run Build Command"]
    B --> C{"Build Completed Successfully?"}
    C -->|No| D{"Dependency or Version Error?"}
    D -->|Yes| E["Fix Runtime, Package or Lockfile"]
    D -->|No| F{"Compilation or Type Error?"}
    F -->|Yes| G["Fix Source Code and Type Errors"]
    F -->|No| H{"Configuration or Resource Error?"}
    H -->|Yes| I["Fix Build Configuration, Memory or Permissions"]
    H -->|No| J["Inspect Build Logs and Tooling"]
    C -->|Yes| K["Inspect Generated Output"]
    K --> L{"Assets and Files Correct?"}
    L -->|No| M["Fix Output, Imports or Asset Paths"]
    L -->|Yes| N["Run Production Build Locally"]
    N --> O{"Application Works?"}
    O -->|No| P["Fix Runtime, API or Routing Problems"]
    O -->|Yes| Q["Deploy Build Artifact"]
    Q --> R{"Deployment Works?"}
    R -->|No| S["Inspect Server, CDN and Environment"]
    R -->|Yes| T["Monitor Production Application"]
    E --> B
    G --> B
    I --> B
    J --> B
    M --> N
    P --> N
    S --> Q
```

# 🗁 Common Troubleshooting Mistakes

| Mistake | Why it is problematic | Better approach |
|---|---|---|
| Using different Node.js versions | Can cause incompatible build behavior | Standardize the runtime |
| Deleting lockfiles immediately | Breaks reproducible dependency installation | Repair lockfile inconsistencies |
| Installing dependencies without checking package manager | May change dependency resolution | Use the project's package manager |
| Ignoring the first build error | Later errors may be secondary | Fix the earliest root cause |
| Building with production dependencies only | Build tools may be missing | Install build-time dependencies |
| Disabling TypeScript checks | Hides real defects | Correct type errors |
| Increasing heap size without investigation | May hide inefficient build behavior | Profile memory usage |
| Disabling minification permanently | Increases asset size and may reduce performance | Identify the transformation problem |
| Hardcoding local API URLs | Production may call localhost | Use environment-specific configuration |
| Deploying without testing the build | Runtime errors remain undiscovered | Test the production output |
| Copying the wrong output directory | Deployment may contain incomplete files | Verify the configured output path |
| Caching HTML indefinitely | Can reference outdated bundles | Use appropriate cache policies |
| Using broad file permissions | Creates unnecessary security exposure | Correct ownership and permissions |
| Ignoring Linux case sensitivity | CI builds may fail unexpectedly | Match import paths exactly |
| Updating every dependency at once | Makes regressions difficult to isolate | Upgrade deliberately and test |
| Treating successful compilation as deployment success | Server and browser behavior may still fail | Verify the deployed application |

# 🗁 Final Verification Checklist

Before deploying a frontend production build:

* [ ] Node.js version verified.
* [ ] Package manager version verified.
* [ ] Correct lockfile identified.
* [ ] Dependencies installed successfully.
* [ ] Development dependencies available during build.
* [ ] TypeScript checks completed where applicable.
* [ ] Module imports verified.
* [ ] Case-sensitive paths checked.
* [ ] Build configuration reviewed.
* [ ] Environment variables verified.
* [ ] Production API endpoints checked.
* [ ] Build command completed successfully.
* [ ] Build output directory verified.
* [ ] Generated assets inspected.
* [ ] JavaScript bundle sizes reviewed.
* [ ] Dynamic imports tested.
* [ ] Production build tested locally.
* [ ] Browser Console checked.
* [ ] Network requests checked.
* [ ] Direct route navigation tested.
* [ ] Page refresh tested.
* [ ] Authentication tested.
* [ ] API communication verified.
* [ ] Static asset paths verified.
* [ ] Source map exposure reviewed.
* [ ] Deployment artifact integrity verified.
* [ ] Web server configuration validated.
* [ ] CDN and cache behavior checked.
* [ ] CI/CD build environment verified.
* [ ] Production deployment tested.
* [ ] Build logs and artifact version retained.
* [ ] Root cause and corrective action documented.

# 🗁 Summary

Frontend production build problems can originate from dependency installation, runtime compatibility, compilation, TypeScript, module resolution, build configuration, environment variables, memory limitations, asset generation, or deployment.

First determine whether the build process itself fails or whether the generated application fails after deployment.

For build-time failures, inspect the first meaningful error, runtime version, lockfile, dependencies, compiler configuration, and available resources.

For successful builds that fail at runtime, inspect generated assets, API endpoints, routing, environment configuration, browser Console errors, and deployment server behavior.

Test the optimized production output locally before deployment and verify the deployed artifact afterward.

A reliable production build process should be reproducible across development and CI/CD environments, use consistent dependencies, validate generated artifacts, and include production-level runtime testing.
