# Dependency Management

Dependency management is the process of organizing, controlling, installing, updating, and maintaining the external libraries and internal modules that an application relies on.

Frontend applications rarely operate independently. They depend on libraries, frameworks, tools, services, and other modules to provide functionality.

For example, a React application may depend on:

* React for UI rendering.
* React Router for navigation.
* TanStack Query for server-state management.
* Zod for schema validation.
* Tailwind CSS for styling.
* Vite for development and production builds.
* TypeScript for static type checking.

Good dependency management keeps these relationships predictable, secure, maintainable, and understandable.

# 🗁 What Is a Dependency?

A dependency is something that another part of a software system requires to perform its work.

In frontend development, dependencies commonly fall into two categories.

**External dependencies**

Libraries and packages installed from package registries.

Examples:

```json
{
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-router": "^7.0.0"
  }
}
```

**Internal dependencies**

Modules within the same application that depend on one another.

Example:

```text
src/
├── components/
│   └── UserCard.tsx
│
├── features/
│   └── users/
│       └── user-service.ts
│
└── pages/
    └── UsersPage.tsx
```

`UsersPage` may depend on `UserCard` and `user-service`.

Both external and internal dependencies influence application architecture.

# 🗁 Understanding package.json

In JavaScript and TypeScript projects, `package.json` describes project metadata, scripts, and package dependencies.

Example:

```json
{
  "name": "frontend-app",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "vite": "^6.0.0"
  }
}
```

Important fields:

| Field | Purpose |
| --- | --- |
| `name` | Project package name |
| `version` | Project version |
| `private` | Prevents accidental publication to a package registry |
| `type` | Controls Node.js module interpretation for `.js` files |
| `scripts` | Defines executable project commands |
| `dependencies` | Packages required by the application at runtime |
| `devDependencies` | Packages primarily required during development and building |

Version numbers in this example are illustrative, not recommendations for a new project.

# 🗁 Dependencies vs DevDependencies

JavaScript packages are commonly classified into runtime dependencies and development dependencies.

**dependencies**

Packages required by the application at runtime.

Examples:

* React.
* React DOM.
* Router libraries.
* Runtime validation libraries.
* State management libraries.

**devDependencies**

Packages primarily required during development, testing, or building.

Examples:

* TypeScript.
* Vite.
* ESLint.
* Prettier.
* Vitest.
* TypeScript type definitions for development tooling.

Example:

```bash
# Runtime dependency
npm install react

# Development dependency
npm install -D typescript
```

The distinction matters because deployment environments and build pipelines may install production dependencies differently.

However, some packages classified as development dependencies are essential during the build process. A project that needs them to compile must make them available in its build environment.

# 🗁 Package Managers

A package manager installs and manages project dependencies.

Common JavaScript package managers include:

<text></text>

**npm**

The default package manager commonly included with Node.js.

```bash
npm install
npm install react
npm install -D typescript
npm uninstall react
npm update
```

**Yarn**

An alternative package manager with its own dependency management and workspace features.

```bash
yarn install
yarn add react
yarn add -D typescript
yarn remove react
```

**pnpm**

A package manager that uses a content-addressable store and links packages into project installations.

```bash
pnpm install
pnpm add react
pnpm add -D typescript
pnpm remove react
```

Choose one package manager for a project and use it consistently.

Avoid mixing package managers because they may generate different lockfiles and dependency resolutions.

# 🗁 Lockfiles

A lockfile records the resolved dependency tree for a project.

Common lockfiles include:

| Package manager | Lockfile |
| --- | --- |
| npm | `package-lock.json` |
| Yarn | `yarn.lock` |
| pnpm | `pnpm-lock.yaml` |

For example:

```text
my-app/
├── package.json
├── package-lock.json
├── node_modules/
└── src/
```

`package.json` describes the requested dependency ranges.

The lockfile records the specific resolved package versions and dependency relationships.

This helps ensure consistent installations across:

* Developer machines.
* CI pipelines.
* Build servers.
* Production build environments.

For npm projects, use:

```bash
npm install
```

to install or update dependencies and maintain the lockfile.

For reproducible CI installations, use:

```bash
npm ci
```

`npm ci` installs according to the lockfile and fails when the lockfile and `package.json` are inconsistent. It also replaces an existing `node_modules` directory.

Commit the lockfile for applications so that team members and CI environments use consistent dependency resolutions.

# 🗁 Semantic Versioning

Many JavaScript packages follow Semantic Versioning (SemVer).

A version has three numeric components:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
4.7.2
```

| Component | Meaning |
| --- | --- |
| MAJOR | Incompatible API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

For example:

* `4.7.2` → `4.7.3`: patch update.
* `4.7.2` → `4.8.0`: minor update.
* `4.7.2` → `5.0.0`: major update.

Semantic Versioning communicates compatibility expectations, but package maintainers do not always follow it perfectly.

# 🗁 Version Range Operators

Package managers support version range operators.

Common npm range examples:

| Range | Meaning |
| --- | --- |
| `1.2.3` | Exact version |
| `^1.2.3` | Compatible versions below `2.0.0` |
| `~1.2.3` | Compatible patch updates below `1.3.0` |
| `>=1.2.3` | Version `1.2.3` or newer |
| `*` | Any version |

For example:

```json
{
  "dependencies": {
    "react": "^19.0.0",
    "some-library": "~2.4.0",
    "another-library": "3.1.2"
  }
}
```

The caret operator allows updates that do not change the leftmost nonzero version component under standard SemVer rules.

For versions beginning with zero, caret behavior is more restrictive.

The lockfile determines the exact resolved versions used by a reproducible installation.

# 🗁 Direct and Transitive Dependencies

Dependencies can be direct or transitive.

**Direct dependency**

A package explicitly declared in your project's `package.json`.

Example:

```json
{
  "dependencies": {
    "react-router": "^7.0.0"
  }
}
```

Your project directly depends on `react-router`.

**Transitive dependency**

A package required by another dependency.

For example:

```text
Your Application
       │
       ▼
  react-router
       │
       ▼
  Another Package
```

Your application may not directly import the transitive package, but it is still part of the dependency tree.

This distinction matters when investigating:

* Dependency conflicts.
* Security vulnerabilities.
* Package size.
* Version compatibility.
* Installation problems.

# 🗁 Inspecting Dependencies

Package managers provide commands to inspect installed packages.

**npm**

```bash
# List installed packages
npm ls

# Show top-level dependencies
npm ls --depth=0

# Explain why a package is installed
npm explain some-package

# Show outdated packages
npm outdated
```

**pnpm**

```bash
pnpm list
pnpm list --depth 0
pnpm why some-package
pnpm outdated
```

**Yarn**

```bash
yarn list
yarn why some-package
yarn outdated
```

These commands help developers understand what is installed and why.

# 🗁 Dependency Updates

Dependencies should be updated regularly to receive:

* Bug fixes.
* Security patches.
* Performance improvements.
* New functionality.
* Compatibility updates.

However, blindly updating every package can introduce breaking changes.

A practical update workflow:

```bash
# Inspect outdated packages
npm outdated

# Update compatible versions
npm update

# Review the dependency changes
npm ls --depth=0

# Run tests
npm test

# Create a production build
npm run build
```

For major upgrades, review the package's migration documentation and changelog.

Update one major dependency at a time when possible, especially when several packages depend on the same framework or ecosystem.

# 🗁 Installing a Specific Version

Sometimes an application needs a particular package version.

Install a specific version:

```bash
npm install react@19.0.0
```

Install a specific development dependency:

```bash
npm install -D typescript@5.0.0
```

Install the latest published version:

```bash
npm install some-package@latest
```

Using `latest` is convenient, but it should not replace compatibility checks and testing.

# 🗁 Removing Unused Dependencies

Unused dependencies increase maintenance overhead and may increase the installed or bundled package footprint.

Remove a package:

```bash
npm uninstall some-package
```

Before removing a dependency:

* Search for its imports.
* Check project scripts and configuration.
* Check whether another tool uses it.
* Run tests.
* Build the application.

A package may be required by tooling even when it is not imported directly by application code.

# 🗁 Dependency Conflicts

Dependency conflicts occur when packages require incompatible versions of the same dependency or when their peer dependency requirements cannot be satisfied.

For example:

```text
Application
    │
    ├── Package A
    │      └── Library X v2
    │
    └── Package B
           └── Library X v3
```

The package manager may install multiple compatible versions, but some combinations can create runtime or build problems.

Common causes include:

* Incompatible framework versions.
* Peer dependency mismatches.
* Outdated packages.
* Conflicting plugin requirements.
* Incorrect package resolutions.

Useful commands:

```bash
npm ls
npm explain some-package
npm install
```

Read the package error carefully before changing versions.

Avoid using `--force` or `--legacy-peer-deps` as automatic solutions. These options can bypass compatibility checks and leave an unstable dependency tree.

# 🗁 Peer Dependencies

Peer dependencies declare that a package expects its consumer to provide a compatible version of another package.

For example, a React component library may declare React as a peer dependency.

```json
{
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  }
}
```

This communicates that the library expects its consuming application to provide a compatible React installation.

Peer dependencies are common in:

* React component libraries.
* Framework plugins.
* Build tool plugins.
* Testing integrations.

They help prevent libraries from unnecessarily bundling or installing separate copies of important shared frameworks.

# 🗁 Dependency Security

External packages introduce security risks.

A dependency may contain:

* Known vulnerabilities.
* Malicious code.
* Compromised maintainers' accounts.
* Unsafe installation scripts.
* Vulnerable transitive dependencies.
* Abandoned or unmaintained code.

Security practices include:

* Reviewing package maintainers and reputation.
* Using trusted registries.
* Keeping dependencies updated.
* Auditing vulnerabilities.
* Reviewing dependency changes.
* Avoiding unnecessary packages.
* Monitoring abandoned dependencies.
* Reviewing package installation scripts.

Useful npm commands:

```bash
# Audit installed dependencies
npm audit

# Attempt compatible vulnerability fixes
npm audit fix

# Show detailed vulnerability information
npm audit --json
```

`npm audit fix` may change dependency resolutions. Review the resulting changes and run tests before merging them.

Do not automatically apply breaking upgrades merely to eliminate an audit report.

# 🗁 Dependency Footprint and Bundle Size

Every dependency can affect application performance.

A library may contribute to:

* JavaScript bundle size.
* Download time.
* Parsing and execution time.
* Memory usage.
* Build time.

For example, importing an entire utility library for one small operation may introduce unnecessary code.

Prefer focused imports when supported:

```ts
import debounce from "lodash/debounce";
```

Instead of:

```ts
import _ from "lodash";
```

Actual bundle impact depends on the package's module format, tree-shaking support, build configuration, and how the package is imported.

Inspect production bundles instead of assuming that every import includes an entire package.

Possible strategies:

* Use native browser APIs when appropriate.
* Prefer smaller dependencies when functionality is comparable.
* Remove unused packages.
* Use tree-shakeable modules.
* Split code at appropriate boundaries.
* Avoid unnecessary duplicate libraries.
* Analyze production bundle output.

# 🗁 Dynamic Imports and Code Splitting

Dynamic imports allow modules to be loaded when needed.

Example:

```tsx
import { lazy, Suspense } from "react";

const AdminDashboard = lazy(
  () => import("./AdminDashboard")
);

export function App() {
  return (
    <Suspense fallback={<p>Loading dashboard...</p>}>
      <AdminDashboard />
    </Suspense>
  );
}
```

This allows compatible bundlers to create a separate chunk for the dynamically imported module.

The module is loaded when the lazy component is rendered.

Code splitting is useful for:

* Large dashboards.
* Admin panels.
* Rich text editors.
* Charts.
* Less frequently visited routes.

Do not split every small component into its own chunk. Excessive fragmentation can introduce unnecessary network requests and loading overhead.

# 🗁 Internal Module Dependencies

Dependency management also applies to code within the application.

Consider:

```text
src/
├── features/
│   ├── users/
│   ├── products/
│   └── orders/
│
└── shared/
    ├── components/
    ├── utilities/
    └── services/
```

Modules should depend on one another through clear interfaces.

For example:

```tsx
import { Button } from "@/shared/components/Button";
import { getProducts } from "@/features/products";
```

Avoid importing deeply into another feature's internal implementation:

```tsx
import { ProductRepository } from
  "@/features/products/internal/repositories/product-repository";
```

A feature's public API makes its supported functionality easier to identify.

# 🗁 Circular Dependencies

A circular dependency occurs when two or more modules depend on one another directly or indirectly.

Example:

```text
Module A ─────► Module B
    ▲              │
    └──────────────┘
```

Example code:

```ts
// user.ts
import { getOrderCount } from "./order";

export function getUserSummary() {
  return {
    orderCount: getOrderCount(),
  };
}
```

```ts
// order.ts
import { getUserSummary } from "./user";

export function getOrderCount() {
  return getUserSummary().orderCount;
}
```

This creates a circular dependency and, in this example, also creates infinite recursion.

Circular imports can cause:

* Initialization problems.
* Unexpected undefined values.
* Difficult debugging.
* Tight coupling.
* Unpredictable module behavior.

Possible solutions:

* Reconsider module responsibilities.
* Extract shared functionality into a separate module.
* Reverse unnecessary dependencies.
* Introduce clear interfaces.
* Use dependency analysis tools.

For example:

```text
User Module ──────┐
                  ▼
             Shared Module
                  ▲
                  │
Order Module ─────┘
```

Both modules can depend on a shared abstraction instead of depending on each other.

# 🗁 Dependency Inversion

Dependency Inversion is a design principle that encourages high-level modules to depend on abstractions rather than low-level implementations.

For example, an application use case should not need to know whether data comes from:

* REST API.
* GraphQL API.
* Browser storage.
* IndexedDB.
* An in-memory test repository.

It can depend on a contract:

```ts
export interface ProductRepository {
  getProducts(): Promise<Product[]>;
}
```

Different implementations can satisfy that contract.

```ts
export class HttpProductRepository
  implements ProductRepository {
  async getProducts() {
    // HTTP implementation
    return [];
  }
}
```

```ts
export class MockProductRepository
  implements ProductRepository {
  async getProducts() {
    return [
      {
        id: "1",
        name: "Example Product",
        price: 100,
      },
    ];
  }
}
```

This makes application logic more flexible and testable.

# 🗁 Monorepo Dependency Management

A monorepo stores multiple related projects or packages within one repository.

Example:

```text
my-monorepo/
├── apps/
│   ├── web/
│   └── admin/
│
├── packages/
│   ├── ui/
│   ├── config/
│   ├── utilities/
│   └── types/
│
├── package.json
└── pnpm-workspace.yaml
```

The web application and admin application can share internal packages.

For example:

* `packages/ui` provides reusable components.
* `packages/utilities` provides shared helper functions.
* `packages/types` provides shared TypeScript definitions.
* `packages/config` provides common configuration.

A pnpm workspace configuration might look like:

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

A workspace package can be referenced from an application using workspace-aware dependency declarations.

```json
{
  "dependencies": {
    "@my-app/ui": "workspace:*"
  }
}
```

Monorepos are useful when several applications share code and require coordinated development.

However, they introduce additional tooling and dependency-management complexity. A single frontend application does not automatically need a monorepo.

# 🗁 Dependency Management Best Practices

* Choose one package manager for each project.
* Commit the application's lockfile.
* Use reproducible installation commands in CI.
* Keep runtime and development dependencies correctly classified.
* Review package compatibility before major upgrades.
* Remove unused dependencies.
* Audit packages for known vulnerabilities.
* Prefer maintained and trusted packages.
* Monitor transitive dependencies.
* Avoid unnecessary duplicate libraries.
* Keep internal module dependencies explicit.
* Prevent circular dependencies.
* Define public APIs for reusable modules.
* Analyze production bundle size.
* Document important dependency decisions.

# 🗁 Practical Exercises

**Exercise: Inspect Project Dependencies**

Create or open a React application.

Inspect:

```bash
npm ls --depth=0
npm outdated
```

Identify:

* Runtime dependencies.
* Development dependencies.
* Outdated packages.
* Packages you do not recognize.

**Exercise: Work with Lockfiles**

Install a package and inspect the changes to:

* `package.json`.
* `package-lock.json`.

Then install the project using:

```bash
npm ci
```

Observe how the lockfile controls installation.

**Exercise: Resolve a Dependency Conflict**

Create a small project with packages that have incompatible peer dependency requirements.

Inspect the error and investigate compatible versions rather than immediately bypassing it.

**Exercise: Remove Unused Dependencies**

Identify an unnecessary package, remove it, and verify that the application still builds.

**Exercise: Detect Circular Dependencies**

Create two modules that import each other.

Use a dependency analysis tool or inspect the import graph to identify the cycle. Refactor the modules to remove it.

**Exercise: Analyze Bundle Size**

Build a production React application.

Inspect its generated JavaScript chunks and identify opportunities for code splitting or dependency reduction.

**Exercise: Create a Shared Package**

Create a small shared package in a monorepo and consume it from two applications.

# 🗁 Key Takeaways

* Dependencies are external packages and internal modules required by an application.
* `package.json` describes project dependencies and scripts.
* Lockfiles preserve resolved dependency versions.
* Package managers install and maintain dependency trees.
* Semantic Versioning communicates compatibility expectations.
* Direct and transitive dependencies both affect applications.
* Peer dependencies express compatibility requirements.
* Dependency updates should be reviewed and tested.
* Security auditing helps identify vulnerable packages.
* Unnecessary dependencies can increase maintenance and bundle costs.
* Internal dependencies should have clear boundaries.
* Circular dependencies make systems harder to maintain.
* Dependency inversion reduces coupling between business logic and infrastructure.
* Monorepos support shared packages across multiple applications.

Effective dependency management is not simply about installing libraries. It is about controlling how software components rely on one another so that the application remains secure, predictable, efficient, and maintainable.
