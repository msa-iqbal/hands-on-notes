# Frontend Module Not Found

A frontend module-not-found error occurs when a JavaScript runtime, compiler, bundler, or framework cannot locate a module referenced by an import statement.

Frontend applications use modules to organize components, utilities, services, stylesheets, assets, and third-party libraries.

A module can be loaded from:

* Local JavaScript or TypeScript files.
* React, Vue, Angular, or other framework components.
* Installed npm packages.
* Workspace packages in a monorepo.
* CSS and stylesheet files.
* Images, fonts, and other static assets.
* Framework-specific aliases.
* Dynamically imported modules.

Module resolution is responsible for determining the actual file or package associated with an import.

Common error messages include:

```text
Module not found: Error: Can't resolve './components/Header'
```

```text
Cannot find module '@/components/Button'
```

```text
Failed to resolve import "./utils/helpers" from "src/App.jsx"
```

```text
ERR_MODULE_NOT_FOUND
```

```text
TS2307: Cannot find module './services/api'
```

These errors can prevent a development server from starting, interrupt compilation, cause runtime failures, or stop production builds.

# 🗁 Common Causes

| Cause | Description |
|---|---|
| Incorrect import path | The import references the wrong directory or file |
| Missing file | The referenced module does not exist |
| Filename casing mismatch | Import capitalization differs from the actual filename |
| Missing dependency | The required npm package is not installed |
| Incorrect package name | The imported package name is invalid |
| Incorrect file extension | The resolver cannot identify the requested module |
| Alias misconfiguration | A custom import alias is not configured correctly |
| TypeScript path mismatch | TypeScript and the bundler use inconsistent path mappings |
| Workspace configuration | A monorepo package is not correctly declared or linked |
| Package export restrictions | The requested package subpath is not exported |
| Missing index file | A directory import cannot resolve to an entry point |
| Incorrect working directory | Commands execute from the wrong project directory |
| Circular dependency | Modules depend on each other in problematic ways |
| Dynamic import problem | A dynamically constructed module path cannot be resolved |
| Build configuration issue | The bundler lacks the required resolution settings |
| Case-sensitive filesystem | An import works on one operating system but fails on another |

# 🗁 Understand JavaScript Module Resolution

When an application imports a module, the resolver determines where that module is located and how it should be loaded.

Example:

```javascript
import Header from "./components/Header";
```

A simplified resolution process:

```mermaid
flowchart TD
    A["Import Statement"] --> B["Identify Import Specifier"]
    B --> C{"Import Type"}
    C -->|Relative or Absolute| D["Resolve File Path"]
    C -->|Package| E["Search Package Locations"]
    D --> F["Check File and Extension"]
    E --> G["Read Package Metadata"]
    G --> H["Resolve Package Entry or Export"]
    F --> I{"Module Found?"}
    H --> I
    I -->|Yes| J["Load Module"]
    I -->|No| K["Module Not Found Error"]
```

Actual resolution behavior depends on the JavaScript runtime, bundler, framework, package configuration, and module system.

# 🗁 Initial Diagnosis

Start by locating the exact import statement reported in the error.

Run the development or production command again:

```bash
npm run dev
```

Or:

```bash
npm run build
```

For other package managers:

```bash
pnpm dev
```

```bash
yarn dev
```

```bash
bun run dev
```

Record:

* Complete error message.
* Importing file.
* Missing module specifier.
* Referenced file or package.
* Build tool or framework.
* Operating system.
* Whether the problem occurs locally or in CI/CD.
* Recent file moves, renames, or dependency changes.

The importing file and exact module specifier are usually the most useful starting points.

# 🗁 Check Whether the File Exists

A relative import must point to an existing file.

Example project structure:

```text
src/
├── App.jsx
├── components/
│   └── Header.jsx
└── utils/
    └── helpers.js
```

Correct import from `src/App.jsx`:

```javascript
import Header from "./components/Header";
```

If the file is missing, inspect the expected directory:

```bash
ls -la src/components/
```

Search for the file:

```bash
find src -type f -iname "Header.*"
```

If the file exists in another location, correct the import path.

If the file was accidentally deleted, restore it from version control when appropriate.

Inspect Git changes:

```bash
git status
```

Check recent file history:

```bash
git log --oneline -- src/components/Header.jsx
```

Do not create an empty replacement module simply to silence the error. Restore or implement the required functionality.

# 🗁 Correct Relative Import Paths

Relative paths are calculated from the directory of the importing file, not necessarily from the project root.

Consider:

```text
src/
├── App.jsx
├── components/
│   └── Header.jsx
└── pages/
    └── Dashboard.jsx
```

Inside `src/pages/Dashboard.jsx`, importing `Header.jsx` requires:

```javascript
import Header from "../components/Header";
```

This is incorrect:

```javascript
import Header from "./components/Header";
```

The incorrect path searches inside `src/pages/components/`.

Understand the common relative path prefixes:

| Prefix | Meaning |
|---|---|
| `./` | Current directory |
| `../` | Parent directory |
| `../../` | Two directories above |
| `/` | Root-relative path, interpreted according to the relevant resolver |

Example:

```text
src/
├── components/
│   └── Button.jsx
└── pages/
    └── admin/
        └── Users.jsx
```

Inside `Users.jsx`:

```javascript
import Button from "../../components/Button";
```

Verify every directory level carefully.

# 🗁 Check Filename Case Sensitivity

Filename capitalization is a frequent source of frontend module errors.

Consider this file:

```text
src/components/Header.jsx
```

The following import may work on a case-insensitive filesystem:

```javascript
import Header from "./components/header";
```

But it can fail on Linux because `Header.jsx` and `header.jsx` are different filenames.

Correct import:

```javascript
import Header from "./components/Header";
```

Inspect the exact filename:

```bash
ls -la src/components/
```

Find similarly named files:

```bash
find src -type f | sort
```

Check Git-tracked filenames:

```bash
git ls-files
```

If a case-only rename does not register correctly on a case-insensitive filesystem, use an intermediate filename:

```bash
git mv src/components/Header.jsx src/components/HeaderTemp.jsx
git mv src/components/HeaderTemp.jsx src/components/header.jsx
```

Then update imports to match the final filename.

Verify the changes:

```bash
git status
```

Always test case-sensitive import behavior before deploying to Linux-based CI/CD environments.

# 🗁 Check File Extensions

Different build tools support different extension-resolution rules.

Example files:

```text
src/
├── components/
│   ├── Button.jsx
│   ├── Button.tsx
│   └── Button.js
```

An import may require an explicit extension depending on the project configuration.

Example:

```javascript
import Button from "./components/Button.jsx";
```

Check whether the project uses:

* `.js`
* `.jsx`
* `.ts`
* `.tsx`
* `.mjs`
* `.cjs`
* `.vue`
* `.svelte`

Do not assume every bundler resolves every extension automatically.

For Vite, inspect the `resolve.extensions` setting if extensionless imports are not resolving as expected.

Example configuration:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    resolve: {
        extensions: [
            ".mjs",
            ".js",
            ".mts",
            ".ts",
            ".jsx",
            ".tsx",
            ".json"
        ]
    }
});
```

The default configuration may already support the required extensions. Add custom extensions only when necessary.

# 🗁 Check Missing npm Dependencies

A module-not-found error may refer to a third-party package rather than a local file.

Example:

```javascript
import axios from "axios";
```

Check whether the package is installed:

```bash
npm ls axios
```

Check its declaration:

```bash
npm pkg get dependencies
```

Install the missing runtime dependency:

```bash
npm install axios
```

For a development-only dependency:

```bash
npm install -D some-package
```

Use the appropriate package manager:

```bash
pnpm add axios
```

```bash
yarn add axios
```

```bash
bun add axios
```

After installation, verify:

```bash
npm ls axios
```

Then restart the development server or rerun the production build.

# 🗁 Check Incorrect Package Names

An import can fail because the package name is misspelled or incorrect.

Example:

```javascript
import React from "react";
```

Incorrect example:

```javascript
import React from "reactjs";
```

Verify package availability:

```bash
npm view react
```

Inspect installed packages:

```bash
npm ls --depth=0
```

For scoped packages:

```javascript
import Button from "@company/ui";
```

Check:

* Scope name.
* Package name.
* Package registry.
* Package visibility.
* Installed version.
* Authentication requirements.

For private packages, verify access to the correct registry before changing the import.

# 🗁 Check node_modules

The `node_modules` directory contains installed dependencies for a Node.js frontend project.

Check whether it exists:

```bash
ls -ld node_modules
```

Check a specific package:

```bash
ls -la node_modules/axios
```

If dependencies are missing or incomplete, reinstall them using the project's lockfile.

For npm:

```bash
npm ci
```

For pnpm:

```bash
pnpm install --frozen-lockfile
```

For Yarn:

```bash
yarn install --immutable
```

For Bun:

```bash
bun install --frozen-lockfile
```

Use the appropriate command for the package manager and version configured by the project.

Do not delete the lockfile as a routine response to a missing module.

# 🗁 Configure Import Aliases

Import aliases provide shorter paths to commonly used directories.

Example:

```javascript
import Header from "@/components/Header";
```

The `@` symbol is not a built-in JavaScript module alias. It must be configured in the relevant tooling.

For Vite:

```javascript
import { defineConfig } from "vite";
import path from "node:path";

export default defineConfig({
    resolve: {
        alias: {
            "@": path.resolve(__dirname, "src")
        }
    }
});
```

For TypeScript:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

Verify that both TypeScript and the bundler understand the alias.

Some frameworks provide built-in aliases. Avoid duplicating or overriding framework defaults unnecessarily.

# 🗁 Configure Webpack Aliases

Webpack supports aliases through its `resolve.alias` configuration.

Example:

```javascript
const path = require("node:path");

module.exports = {
    resolve: {
        alias: {
            "@": path.resolve(__dirname, "src")
        },
        extensions: [
            ".js",
            ".jsx",
            ".ts",
            ".tsx"
        ]
    }
};
```

An application can then use:

```javascript
import Header from "@/components/Header";
```

If the alias is not working:

1. Verify the Webpack configuration file.
2. Confirm that the configuration is actually loaded.
3. Check the alias target directory.
4. Verify the file exists.
5. Check the extension configuration.
6. Inspect whether another configuration overrides the alias.

If TypeScript is used, configure its path mapping separately.

# 🗁 Configure TypeScript Module Resolution

TypeScript uses compiler configuration to resolve modules and validate imports.

Inspect:

```bash
cat tsconfig.json
```

Example:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    },
    "strict": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

The correct `moduleResolution` setting depends on the project.

Common options include:

* `Bundler`
* `Node`
* `Node16`
* `NodeNext`
* `Classic` (legacy)

Check:

* `baseUrl`
* `paths`
* `module`
* `moduleResolution`
* `rootDirs`
* `include`
* `exclude`
* `types`

Run the TypeScript compiler:

```bash
npx tsc --noEmit
```

A successful TypeScript check does not always guarantee that the bundler uses identical resolution rules. Verify both systems.

# 🗁 Check Package Exports

Modern npm packages may define an `exports` field in `package.json`.

Example:

```json
{
  "name": "example-library",
  "exports": {
    ".": "./dist/index.js",
    "./utils": "./dist/utils/index.js"
  }
}
```

These imports are supported:

```javascript
import library from "example-library";
import { helper } from "example-library/utils";
```

An import to an unexported internal path may fail:

```javascript
import helper from "example-library/dist/internal/helper.js";
```

Even if the file physically exists inside `node_modules`, the package's export map may prevent consumers from importing it.

Inspect package metadata:

```bash
cat node_modules/example-library/package.json
```

Check:

* `exports`
* `main`
* `module`
* `types`
* `typesVersions`

Use the package's documented public entry points instead of relying on private internal files.

# 🗁 Check Missing index Files

Some module resolvers support directory imports by resolving an entry file such as `index.js`.

Example:

```text
src/
└── components/
    └── Button/
        └── index.jsx
```

Import:

```javascript
import Button from "./components/Button";
```

If the directory does not contain a recognized entry point, the import may fail.

Check the directory:

```bash
find src/components/Button -maxdepth 2 -type f
```

If the project uses explicit entry points, import the actual file:

```javascript
import Button from "./components/Button/index.jsx";
```

Do not assume directory resolution behaves identically across all bundlers and runtime environments.

# 🗁 Check Default and Named Exports

A module can exist but still produce an import error when its export structure does not match the import statement.

Example module:

```javascript
// user.js

export function getUser() {
    return {
        name: "Example User"
    };
}
```

Incorrect import:

```javascript
import getUser from "./user.js";
```

Correct named import:

```javascript
import { getUser } from "./user.js";
```

Alternatively, define a default export:

```javascript
export default function getUser() {
    return {
        name: "Example User"
    };
}
```

Then import it:

```javascript
import getUser from "./user.js";
```

Distinguish between:

* Module-not-found errors.
* Missing named export errors.
* Missing default export errors.

They represent different problems and require different fixes.

# 🗁 Troubleshoot CSS Module Imports

Frontend applications often import CSS and CSS Modules directly.

Example:

```javascript
import "./styles.css";
```

For CSS Modules:

```javascript
import styles from "./Button.module.css";
```

Verify that the stylesheet exists:

```bash
find src -type f \( -name "*.css" -o -name "*.scss" \)
```

Check:

* Exact filename.
* Extension.
* Relative path.
* Case sensitivity.
* CSS loader configuration.
* Sass or Less installation.
* Framework support for CSS imports.

For CSS Modules, verify the expected naming convention and bundler support.

A stylesheet import can fail during compilation even though ordinary JavaScript modules resolve correctly.

# 🗁 Troubleshoot Asset Imports

Images, fonts, SVG files, and other assets may also produce module-resolution errors.

Example:

```javascript
import logo from "./assets/logo.svg";
```

Verify the asset:

```bash
ls -la src/assets/
```

Check the actual filename and extension.

For Vite, a source asset can be imported:

```javascript
import logo from "./assets/logo.svg";
```

It can then be used in a component:

```jsx
function Logo() {
    return <img src={logo} alt="Application logo" />;
}
```

For assets in Vite's `public` directory, use their public URL instead of importing them as ordinary source modules.

Example:

```text
public/
└── images/
    └── logo.svg
```

Reference:

```jsx
function Logo() {
    return <img src="/images/logo.svg" alt="Application logo" />;
}
```

For applications deployed under a subdirectory, account for the configured base path.

# 🗁 Troubleshoot Dynamic Imports

Dynamic imports load modules at runtime or during asynchronous application execution.

Example:

```javascript
const module = await import("./modules/report.js");
```

A common failure occurs when the path is constructed dynamically:

```javascript
const moduleName = getModuleName();

const module = await import(`./modules/${moduleName}.js`);
```

Some bundlers cannot determine all possible modules from arbitrary runtime-generated paths.

Use an explicit mapping when the possible modules are known:

```javascript
const modules = {
    report: () => import("./modules/report.js"),
    settings: () => import("./modules/settings.js")
};

async function loadModule(name) {
    const loader = modules[name];

    if (!loader) {
        throw new Error(`Unknown module: ${name}`);
    }

    return loader();
}
```

This makes the possible imports explicit and easier for bundlers to analyze.

For Vite, `import.meta.glob()` can load a known group of modules:

```javascript
const modules = import.meta.glob("./modules/*.js");

async function loadModule(path) {
    const loader = modules[path];

    if (!loader) {
        throw new Error(`Module not found: ${path}`);
    }

    return loader();
}
```

The path supplied to `loadModule()` must match one of the generated keys.

# 🗁 Troubleshoot React Module Errors

React projects commonly encounter module errors involving components, hooks, utilities, and third-party libraries.

Example:

```javascript
import React from "react";
import { useState } from "react";
import Header from "./components/Header";
```

Check:

* React is installed.
* React DOM is installed when required.
* Component files exist.
* Component import paths are correct.
* Filename capitalization matches.
* Named and default exports are used correctly.
* Third-party libraries are installed.
* Build tool aliases are configured.

Verify React packages:

```bash
npm ls react react-dom
```

If a component was moved, update all imports referencing its previous location.

# 🗁 Troubleshoot Vue Module Errors

Vue applications can encounter resolution failures involving components, composables, plugins, and Vue-specific files.

Example:

```javascript
import UserCard from "./components/UserCard.vue";
```

Verify:

* The `.vue` file exists.
* The filename case matches.
* Vue dependencies are installed.
* The build tool supports Vue files.
* The Vue plugin is configured.
* Alias mappings are correct.

For Vite, Vue applications commonly require `@vitejs/plugin-vue`.

Example configuration:

```javascript
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";

export default defineConfig({
    plugins: [vue()]
});
```

Install the plugin if it is required and missing:

```bash
npm install -D @vitejs/plugin-vue
```

Check plugin compatibility with the installed Vite and Vue versions.

# 🗁 Troubleshoot Angular Module Errors

Angular applications use TypeScript imports, Angular metadata, and framework-specific compilation.

Check:

* Component import paths.
* Standalone component imports.
* NgModule declarations and imports.
* Angular package versions.
* TypeScript configuration.
* Path aliases.
* Package installation.
* Build configuration.

Inspect Angular dependencies:

```bash
npm ls @angular/core @angular/compiler-cli
```

For standalone components, verify imported components and directives are included in the component's `imports` metadata.

For NgModule-based applications, verify that required modules are imported and declared in the appropriate locations.

Run the Angular build:

```bash
npx ng build
```

Follow the specific compiler diagnostic rather than assuming every Angular import error is a missing npm package.

# 🗁 Troubleshoot Next.js Module Errors

Next.js supports several module-resolution features, including aliases and framework-specific import conventions.

Example alias:

```javascript
import Header from "@/components/Header";
```

Inspect `tsconfig.json` or `jsconfig.json`:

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

Check:

* Whether the project uses a `src` directory.
* Whether the target file exists.
* Whether the alias matches the actual directory layout.
* Whether package dependencies are installed.
* Whether imports use supported package entry points.
* Whether the import is compatible with the server or client execution context.

Restart the Next.js development server after changing configuration.

# 🗁 Troubleshoot Monorepo Workspace Imports

A monorepo may contain several applications and shared packages.

Example structure:

```text
project/
├── apps/
│   ├── web/
│   └── admin/
├── packages/
│   ├── ui/
│   └── utils/
├── package.json
└── pnpm-workspace.yaml
```

An application may import a shared package:

```javascript
import { Button } from "@company/ui";
```

Verify:

* Workspace configuration includes the package directory.
* Package name matches the import.
* Package is declared as a dependency.
* Package entry points exist.
* Build output is generated when required.
* Package exports are valid.
* Workspace installation completed successfully.

Example package manifest:

```json
{
  "name": "@company/ui",
  "version": "1.0.0",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts"
}
```

If the application imports from `dist`, ensure the package build generates that directory.

A workspace dependency may be linked correctly while its expected compiled output is missing.

# 🗁 Check the Working Directory

Running commands from an unexpected directory can cause package and module resolution problems.

Check the current directory:

```bash
pwd
```

Inspect project files:

```bash
ls -la
```

Check the package root:

```bash
npm prefix
```

Run commands from the correct project directory.

For monorepos, distinguish between:

* Repository root.
* Workspace root.
* Application directory.
* Individual package directory.

The appropriate installation and build command may differ depending on the working directory.

# 🗁 Clear Relevant Build Caches

Some module-resolution problems can persist because of stale development or build caches.

For Vite, restart the development server with forced dependency optimization:

```bash
npm run dev -- --force
```

For Next.js, the generated build cache can be removed:

```bash
rm -rf .next
```

For a generic frontend build:

```bash
rm -rf dist
```

Then rebuild:

```bash
npm run build
```

Only remove generated directories after confirming they contain reproducible output.

Do not delete source files, configuration, or lockfiles as a cache-cleaning measure.

# 🗁 Check Build Tool Resolution Configuration

Different build tools implement module resolution differently.

Inspect the relevant configuration:

| Tool | Configuration |
|---|---|
| Vite | `vite.config.js` or `vite.config.ts` |
| Webpack | `webpack.config.js` |
| Rollup | `rollup.config.js` |
| Next.js | `next.config.js` or `next.config.ts` |
| Angular | `angular.json` and TypeScript configuration |
| Parcel | Package manifest and Parcel configuration |

Check:

* Resolve aliases.
* Supported extensions.
* Module search directories.
* Package export handling.
* Loader and plugin configuration.
* TypeScript path mappings.
* Framework-specific resolution rules.

Avoid copying configuration from another framework or major version without checking compatibility.

# 🗁 Troubleshoot CI/CD Module Resolution Failures

A module may resolve locally but fail in CI/CD.

Common causes include:

* Case-sensitive filesystem differences.
* Missing committed files.
* Uncommitted dependency changes.
* Different Node.js versions.
* Different package manager versions.
* Missing workspace packages.
* Incorrect build working directory.
* Different environment configuration.
* Missing generated package output.

Example:

```text
Local:
src/components/Header.jsx

Import:
./components/header

Result:
May work on a case-insensitive filesystem

Linux CI/CD:
Module not found
```

Correct the import to match the actual filename.

Also verify that the required files are tracked:

```bash
git ls-files
```

Check uncommitted changes:

```bash
git status
```

Run the same reproducible installation and build commands used in CI/CD locally whenever possible.

# 🗁 Common Module Resolution Errors

| Error | Likely cause | Recommended investigation |
|---|---|---|
| `Module not found` | Missing file or package | Verify import target |
| `Can't resolve` | Resolver cannot locate the requested module | Inspect paths and configuration |
| `Failed to resolve import` | Bundler cannot resolve an import | Check file existence and aliases |
| `ERR_MODULE_NOT_FOUND` | Runtime cannot locate an ES module | Inspect package and file resolution |
| `Cannot find module` | Missing dependency or incorrect path | Verify installation and import |
| `TS2307` | TypeScript cannot find a module | Inspect TypeScript resolution |
| `Package subpath is not defined by exports` | Import targets an unexported package path | Use a supported public export |
| `Package path not exported` | Package export restrictions | Inspect package `exports` |
| `Module has no default export` | Incorrect export/import combination | Check module exports |
| `Attempted import error` | Requested export does not exist | Verify named exports |
| `Cannot find package` | Package resolution failure | Check dependency and registry |
| `ENOENT` | Required file or directory is missing | Verify exact filesystem path |

# 🗁 Module Resolution Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Module Not Found"] --> B["Identify Import Statement"]
    B --> C{"Local File or Package?"}
    C -->|Local File| D["Check File Existence"]
    D --> E{"File Exists?"}
    E -->|No| F["Restore File or Correct Import Path"]
    E -->|Yes| G["Check Filename Case and Extension"]
    G --> H["Check Relative Path and Alias"]
    C -->|Package| I["Check Package Installation"]
    I --> J{"Package Installed?"}
    J -->|No| K["Install Correct Dependency"]
    J -->|Yes| L["Check Package Name and Exports"]
    L --> M["Inspect Build and TypeScript Resolution"]
    H --> N["Run Build or Type Check"]
    K --> N
    M --> N
    N --> O{"Error Resolved?"}
    O -->|No| P["Inspect Framework and Environment Configuration"]
    O -->|Yes| Q["Verify Application and Production Build"]
```

# 🗁 Common Troubleshooting Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Guessing import paths | Introduces more resolution errors | Verify actual directory structure |
| Ignoring filename casing | CI/CD may fail on Linux | Match exact filename capitalization |
| Installing every missing-looking package | Adds unnecessary dependencies | Determine whether the import is local or external |
| Deleting lockfiles | Changes dependency resolution | Preserve and validate lockfiles |
| Adding aliases without configuring the bundler | TypeScript and build behavior diverge | Configure all relevant resolution systems |
| Importing private package files | Breaks package export rules | Use documented public exports |
| Clearing all caches immediately | Hides the underlying issue temporarily | Inspect the actual resolution failure |
| Using `--force` | Can introduce incompatible dependencies | Correct the root cause |
| Ignoring workspace configuration | Shared packages remain unresolved | Validate workspace declarations |
| Creating empty placeholder modules | Hides missing application functionality | Restore or implement the intended module |

# 🗁 Prevention Best Practices

* Use consistent directory and filename conventions.
* Match import capitalization exactly.
* Prefer clear relative imports.
* Configure aliases consistently across tools.
* Keep TypeScript and bundler path mappings aligned.
* Install dependencies through the project's package manager.
* Commit lockfiles.
* Use documented package entry points.
* Avoid importing private package internals.
* Keep workspace declarations accurate.
* Validate package exports.
* Use automated linting and type checking.
* Test builds on Linux-based CI/CD runners.
* Review imports after moving or renaming files.
* Avoid unnecessary custom module-resolution rules.
* Document framework-specific import conventions.

# 🗁 Final Verification Checklist

After resolving a module-not-found error:

* [ ] Exact failing import identified.
* [ ] Importing file identified.
* [ ] Target module exists.
* [ ] Relative path is correct.
* [ ] Filename capitalization matches.
* [ ] File extension is supported.
* [ ] Required package is installed.
* [ ] Package name is correct.
* [ ] Package version is compatible.
* [ ] Package exports permit the requested import.
* [ ] Alias configuration is correct.
* [ ] TypeScript path mappings are valid.
* [ ] Bundler configuration is correct.
* [ ] Workspace configuration is valid.
* [ ] Required generated package output exists.
* [ ] Development server starts successfully.
* [ ] Type checking succeeds.
* [ ] Production build succeeds.
* [ ] CI/CD build succeeds.
* [ ] Root cause and corrective action are documented.

# 🗁 Summary

Frontend module-not-found errors occur when a runtime, compiler, framework, or bundler cannot resolve an imported file or package.

The most common causes are incorrect import paths, missing files, filename case mismatches, missing dependencies, invalid aliases, package export restrictions, and inconsistent build configuration.

Start with the exact failing import, verify its target, and follow the resolution rules of the project's framework and build tool.

After correcting the issue, verify development execution, type checking, production compilation, and CI/CD behavior.
