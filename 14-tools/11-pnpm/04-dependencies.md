# pnpm Dependencies

Dependency management is a fundamental part of JavaScript and TypeScript development. pnpm provides efficient dependency installation, strict dependency isolation, workspace-aware resolution, and tools for controlling package versions.

This document covers dependency categories, semantic versioning, peer dependencies, aliases, overrides, package extensions, dependency resolution, and practical dependency-management workflows.

# 🗁 What Are Dependencies?

A dependency is an external package that a project requires to perform specific tasks.

For example, an Express application might use:

* `express` for HTTP server functionality.
* `dotenv` for environment-variable loading.
* `zod` for data validation.
* `typescript` for TypeScript compilation.
* `vitest` for automated testing.

Dependencies are classified into two fundamental groups.

**Direct dependencies**

Packages explicitly declared in a project's `package.json`.

**Transitive dependencies**

Packages required by direct dependencies or other transitive dependencies.

Example:

```text
my-app/
└── express
    ├── accepts
    ├── body-parser
    ├── cookie
    └── path-to-regexp
```

Here, `express` is a direct dependency, while its required packages are transitive dependencies.

# 🗁 Direct and Transitive Dependency Graph

```mermaid
flowchart TD
    A["My Application"] --> B["Express"]
    A --> C["Zod"]
    B --> D["Accepts"]
    B --> E["Body Parser"]
    E --> F["Transitive Package"]
```

Your application should explicitly declare every package it imports directly, even if that package is already installed transitively.

# 🗁 Dependency Categories

The `package.json` manifest supports several dependency categories.

# 🗁 Production Dependencies

The `dependencies` field contains packages required when the application runs in production.

Example:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "dotenv": "^16.4.7",
    "zod": "^3.24.0"
  }
}
```

Install a production dependency:

```bash
pnpm add express
```

Install multiple production dependencies:

```bash
pnpm add express dotenv zod
```

Typical production dependencies include:

* Web frameworks.
* Database clients.
* Authentication libraries.
* Validation libraries.
* Logging utilities.
* Runtime application libraries.

# 🗁 Development Dependencies

The `devDependencies` field contains packages required during development, testing, building, or code quality checks.

Example:

```json
{
  "devDependencies": {
    "typescript": "^5.7.0",
    "vitest": "^3.0.0",
    "eslint": "^9.0.0"
  }
}
```

Install a development dependency:

```bash
pnpm add -D typescript
```

Install multiple development dependencies:

```bash
pnpm add -D typescript vitest eslint prettier
```

Typical development dependencies include:

* TypeScript.
* Testing frameworks.
* Linters and formatters.
* Build tools.
* Development servers.
* Type declaration packages.

# 🗁 Optional Dependencies

The `optionalDependencies` field contains packages that improve functionality but are not essential for the application to operate.

Example:

```json
{
  "optionalDependencies": {
    "fsevents": "^2.3.3"
  }
}
```

Install an optional dependency:

```bash
pnpm add -O fsevents
```

Optional dependencies may fail to install without causing the entire installation to fail.

Applications should handle the possibility that an optional package is unavailable.

Example:

```javascript
let watcher;

try {
  watcher = await import("fsevents");
} catch {
  console.log("Optional file watcher is unavailable.");
}
```

Use optional dependencies when:

* A package supports only specific operating systems.
* An optional feature requires an additional package.
* A faster implementation is available but not essential.
* A package provides an optional integration.

# 🗁 Peer Dependencies

The `peerDependencies` field declares packages that a library expects its consuming project to provide.

This is particularly important when developing reusable libraries and plugins.

Example:

```json
{
  "name": "my-react-component",
  "version": "1.0.0",
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  }
}
```

The component library expects the consuming application to provide a compatible React version.

A consuming application might declare:

```json
{
  "dependencies": {
    "react": "^19.0.0",
    "my-react-component": "^1.0.0"
  }
}
```

Use peer dependencies for:

* React component libraries.
* Vue plugins.
* ESLint plugins.
* Framework integrations.
* Packages that must share a host application's dependency instance.

A peer dependency expresses a compatibility relationship. It is not simply another production dependency.

# 🗁 Optional Peer Dependencies

The `peerDependenciesMeta` field provides additional metadata about peer dependencies.

One important use is declaring an optional peer dependency.

Example:

```json
{
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0",
    "react-dom": "^18.0.0 || ^19.0.0"
  },
  "peerDependenciesMeta": {
    "react-dom": {
      "optional": true
    }
  }
}
```

Here, `react-dom` is optional. A consuming project does not need to install it if the library can operate without it.

# 🗁 Bundled Dependencies

`bundledDependencies`, also accepted as `bundleDependencies`, specifies dependencies that should be included inside a package archive when publishing.

Example:

```json
{
  "name": "my-package",
  "version": "1.0.0",
  "dependencies": {
    "some-library": "^2.0.0"
  },
  "bundledDependencies": [
    "some-library"
  ]
}
```

This is primarily a package-publishing feature rather than a normal application dependency-management technique.

Use it when a package has a specific distribution requirement.

# 🗁 Dependency Category Comparison

| Category | Purpose | Typical example |
|---|---|---|
| `dependencies` | Production runtime | Express |
| `devDependencies` | Development and build | TypeScript |
| `optionalDependencies` | Nonessential functionality | Platform-specific package |
| `peerDependencies` | Host package compatibility | React |
| `peerDependenciesMeta` | Peer dependency metadata | Optional React DOM |
| `bundledDependencies` | Include packages in published archive | Embedded package |

# 🗁 Dependency Version Specifications

A dependency version specification determines which package versions are acceptable.

Example:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "axios": "~1.7.0",
    "zod": "3.24.0"
  }
}
```

The version specification is not necessarily the exact version installed. The lockfile records the resolved version.

# 🗁 Exact Version

An exact version specifies one particular release.

Example:

```json
{
  "dependencies": {
    "express": "5.1.0"
  }
}
```

This specifies version `5.1.0` rather than a range of compatible versions.

Use exact versions when strict version selection is important.

# 🗁 Caret Version Range

The caret (`^`) allows compatible updates that do not change the leftmost nonzero version component under semantic versioning rules.

Example:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "library": "^0.2.3"
  }
}
```

Typical ranges:

```text
^5.1.0  >=5.1.0 <6.0.0
^0.2.3  >=0.2.3 <0.3.0
^0.0.3  >=0.0.3 <0.0.4
```

Caret behavior is more restrictive for versions beginning with zero because those versions are commonly used before the first stable major release.

# 🗁 Tilde Version Range

The tilde (`~`) generally permits patch-level updates within the specified minor version.

Example:

```json
{
  "dependencies": {
    "axios": "~1.7.0"
  }
}
```

Typical range:

```text
>=1.7.0 <1.8.0
```

This allows compatible patch releases without automatically moving to another minor version.

# 🗁 Comparison Operators

Comparison operators define version ranges.

Example:

```json
{
  "dependencies": {
    "package-a": ">=2.0.0",
    "package-b": ">1.5.0",
    "package-c": "<4.0.0",
    "package-d": ">=2.0.0 <3.0.0"
  }
}
```

Common operators:

| Operator | Meaning |
|---|---|
| `>` | Greater than |
| `>=` | Greater than or equal to |
| `<` | Less than |
| `<=` | Less than or equal to |
| `=` | Equal to |
| `||` | Logical OR |

# 🗁 Wildcard Versions

Wildcards allow multiple versions to match.

Example:

```json
{
  "dependencies": {
    "package-a": "*",
    "package-b": "1.x",
    "package-c": "1.2.x"
  }
}
```

Examples:

* `*` matches any version accepted by the registry's version resolution.
* `1.x` matches versions in the 1.x line.
* `1.2.x` matches patch versions in the 1.2 line.

Avoid unrestricted wildcards in production projects because they provide little control over version selection.

# 🗁 Distribution Tags

Package registries support distribution tags such as:

* `latest`
* `next`
* `beta`
* `canary`

Install packages using tags:

```bash
pnpm add package-name@latest
pnpm add package-name@next
pnpm add package-name@beta
```

A distribution tag points to a package release selected by its publisher. It is not a semantic version range.

# 🗁 Prerelease Versions

Prerelease versions identify releases that are not yet considered stable.

Examples:

```text
2.0.0-alpha.1
2.0.0-beta.1
2.0.0-rc.1
```

Install a prerelease:

```bash
pnpm add package-name@2.0.0-beta.1
```

Prereleases are useful for testing upcoming releases and validating compatibility before a stable release.

# 🗁 Git Dependencies

A package can be installed directly from a Git repository.

Install from GitHub:

```bash
pnpm add github:user/repository
```

Specify a branch:

```bash
pnpm add github:user/repository#main
```

Specify a commit:

```bash
pnpm add github:user/repository#commit-hash
```

Git dependencies are useful when:

* Testing unreleased changes.
* Consuming a package that is not published to a registry.
* Using a maintained fork.
* Testing a particular commit.

For reproducible builds, prefer immutable commit references over moving branches.

# 🗁 Local Path Dependencies

A project can depend on a package stored in another local directory.

Example:

```bash
pnpm add ../shared-library
```

Local path dependencies are useful for:

* Local package development.
* Sharing code between related projects.
* Testing unpublished packages.
* Developing packages outside a workspace.

For coordinated monorepo packages, prefer the workspace protocol.

# 🗁 Workspace Dependencies

The `workspace:` protocol explicitly requires pnpm to resolve a dependency from the current workspace.

Example:

```json
{
  "dependencies": {
    "@company/shared": "workspace:*"
  }
}
```

Other supported forms include:

```json
{
  "dependencies": {
    "@company/ui": "workspace:^",
    "@company/utils": "workspace:~",
    "@company/core": "workspace:1.2.0"
  }
}
```

The workspace protocol prevents pnpm from silently substituting a registry package when the required local workspace package is unavailable or incompatible.

When publishing, pnpm converts workspace references into appropriate version specifications.

Detailed workspace and monorepo configuration is covered in later documents.

# 🗁 Semantic Versioning

Semantic Versioning (SemVer) uses three numeric components:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
5.4.2
```

| Component | Meaning | Example change |
|---|---|---|
| MAJOR | Breaking changes | 5.4.2 → 6.0.0 |
| MINOR | Backward-compatible features | 5.4.2 → 5.5.0 |
| PATCH | Backward-compatible fixes | 5.4.2 → 5.4.3 |

A package publisher should follow semantic versioning consistently. Consumers should still review release notes and compatibility information before updating.

# 🗁 Peer Dependency Resolution

Peer dependencies establish compatibility requirements between a package and its host environment.

Consider:

```text
application/
├── react@19
└── component-library/
    └── peer requirement: react@^18 || ^19
```

The component library expects a compatible React version to be available in the consuming environment.

pnpm checks peer dependency compatibility during installation.

Depending on the dependency graph and peer dependency context, pnpm may create different package instances for the same package.

# 🗁 Automatic Peer Installation

pnpm supports automatic installation of missing non-optional peer dependencies.

The `auto-install-peers` setting controls this behavior.

Enable automatic peer installation in `.npmrc`:

```ini
auto-install-peers=true
```

Disable automatic peer installation:

```ini
auto-install-peers=false
```

When automatic installation is disabled, you may need to explicitly install required peer dependencies.

Example:

```bash
pnpm add react react-dom
```

Automatic installation does not make incompatible peer versions compatible.

# 🗁 Strict Peer Dependency Validation

The `strict-peer-dependencies` setting controls whether invalid peer dependency relationships cause installation to fail.

Example `.npmrc`:

```ini
strict-peer-dependencies=true
```

When enabled, peer dependency problems are treated strictly instead of being accepted as warnings.

This setting is useful in CI environments where dependency compatibility issues should be detected early.

# 🗁 Workspace Root Peer Resolution

The `resolve-peers-from-workspace-root` setting affects peer dependency resolution in a workspace.

Example `.npmrc`:

```ini
resolve-peers-from-workspace-root=true
```

When enabled, peer dependencies available at the workspace root can be used when resolving peer requirements for workspace projects.

This is useful in monorepos where shared framework dependencies are managed at the root.

Review the configuration documentation for your installed pnpm version before changing workspace peer-resolution behavior.

# 🗁 Dependency Aliases

Aliases allow a package to be installed under a different dependency name.

This is useful when:

* Two packages provide similar functionality.
* Different versions of the same package must coexist under separate names.
* A fork must replace an original package without changing import names.

Install an alias:

```bash
pnpm add old-parser@npm:new-parser
```

Example `package.json`:

```json
{
  "dependencies": {
    "old-parser": "npm:new-parser@^2.0.0"
  }
}
```

Import using the alias:

```javascript
import parser from "old-parser";
```

The installed package is `new-parser`, but the project references it through the dependency name `old-parser`.

# 🗁 Dependency Overrides

Overrides allow a project to replace dependency versions throughout its dependency graph.

They are useful when:

* A transitive dependency needs a security update.
* A dependency contains a compatibility bug.
* Multiple dependency paths should use a verified compatible release.

Configure overrides inside the `pnpm` field of `package.json`.

Example:

```json
{
  "pnpm": {
    "overrides": {
      "some-library": "2.5.0"
    }
  }
}
```

This forces matching dependency resolutions to use the specified version, subject to compatibility and resolution constraints.

# 🗁 Overriding a Transitive Dependency

Suppose the dependency tree contains:

```text
application/
└── framework
    └── vulnerable-library@1.2.0
```

You can override the transitive package:

```json
{
  "pnpm": {
    "overrides": {
      "vulnerable-library": "1.2.5"
    }
  }
}
```

Apply the change:

```bash
pnpm install
```

Inspect the resulting dependency tree:

```bash
pnpm why vulnerable-library
pnpm list vulnerable-library -r
```

Overrides should be tested carefully because a forced version may not be compatible with every package that depends on it.

# 🗁 Scoped Overrides

Overrides can target a package in a particular dependency context.

Example:

```json
{
  "pnpm": {
    "overrides": {
      "framework>some-library": "2.5.0"
    }
  }
}
```

Selectors can be used to narrow override rules to particular dependency contexts or package versions where supported by the installed pnpm version.

Keep override rules as narrow as practical to avoid unintended changes elsewhere in the dependency graph.

# 🗁 Overrides Using Direct Dependency References

An override can reference a direct dependency using `$`.

Example:

```json
{
  "dependencies": {
    "shared-library": "^2.0.0"
  },
  "pnpm": {
    "overrides": {
      "nested-library": "$shared-library"
    }
  }
}
```

This tells pnpm to use the version specification associated with the direct dependency named `shared-library`.

It is useful when multiple dependency paths should converge on the same package version.

# 🗁 Package Extensions

Sometimes a third-party package has incomplete or incorrect dependency metadata.

For example, a package may import another package without declaring it correctly.

pnpm provides `packageExtensions` to supplement package metadata.

Example:

```json
{
  "pnpm": {
    "packageExtensions": {
      "legacy-package@1": {
        "dependencies": {
          "missing-package": "^2.0.0"
        }
      }
    }
  }
}
```

This adds the missing dependency to the package's metadata during resolution.

You can also add peer dependency information:

```json
{
  "pnpm": {
    "packageExtensions": {
      "legacy-react-plugin@1": {
        "peerDependencies": {
          "react": "^18.0.0 || ^19.0.0"
        }
      }
    }
  }
}
```

Use package extensions as a compatibility workaround. If possible, report incorrect metadata to the package maintainer.

# 🗁 dependenciesMeta

The `dependenciesMeta` field provides additional metadata for individual dependencies.

One useful option is `injected`, which changes how a workspace dependency is linked into a consuming project's dependency tree.

Example:

```json
{
  "dependencies": {
    "@company/shared": "workspace:*"
  },
  "dependenciesMeta": {
    "@company/shared": {
      "injected": true
    }
  }
}
```

Injected workspace dependencies can be useful when different workspace projects need separate dependency contexts for the same local package.

This is an advanced workspace feature. Use it when the default workspace linking behavior does not meet project requirements.

# 🗁 How pnpm Resolves Dependencies

pnpm uses a content-addressable store and a symlink-based `node_modules` structure.

Packages are stored in a shared store and linked into project installations.

The exact store location depends on the operating system and pnpm configuration.

```mermaid
flowchart TD
    A["package.json"] --> B["pnpm install"]
    B --> C["Read pnpm-lock.yaml"]
    C --> D["Resolve package versions"]
    D --> E["Check content-addressable store"]
    E --> F{"Package available?"}
    F -->|Yes| G["Reuse stored package"]
    F -->|No| H["Download package"]
    H --> I["Store package content"]
    G --> J["Create node_modules links"]
    I --> J
    J --> K["Dependencies ready"]
```

# 🗁 Content-Addressable Store

pnpm stores package files in a content-addressable store.

This allows multiple projects to reuse package content instead of independently storing identical copies.

Advantages include:

* Reduced disk usage.
* Faster installations when content is already available.
* Efficient package reuse across projects.
* Integrity-based package storage.

Find the current store location:

```bash
pnpm store path
```

# 🗁 node_modules Layout

Unlike a traditional flat installation strategy, pnpm uses a layout that helps prevent packages from accessing undeclared dependencies.

Simplified structure:

```text
project/
├── node_modules/
│   ├── .pnpm/
│   │   ├── express@5.1.0/
│   │   ├── dotenv@16.4.7/
│   │   └── ...
│   ├── express -> .pnpm/express@5.1.0/node_modules/express
│   └── dotenv -> .pnpm/dotenv@16.4.7/node_modules/dotenv
├── package.json
└── pnpm-lock.yaml
```

The actual layout may contain additional directories and peer-dependency-specific package instances.

# 🗁 Strict Dependency Isolation

pnpm's default dependency layout helps enforce dependency boundaries.

Suppose a project declares:

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

If Express depends on another package named `accepts`, the application should not assume that it can import `accepts` directly.

Incorrect:

```javascript
import accepts from "accepts";
```

Correct:

```javascript
import express from "express";
```

If the application directly needs `accepts`, declare it as a direct dependency:

```bash
pnpm add accepts
```

This prevents phantom dependencies: packages that appear available accidentally but are not declared by the project.

# 🗁 Inspecting Dependencies

Use `pnpm list` to inspect installed packages.

Show direct dependencies:

```bash
pnpm list --depth 0
```

Show the dependency tree:

```bash
pnpm list
```

Show a specific package:

```bash
pnpm list express
```

Inspect why a package is installed:

```bash
pnpm why express
```

Inspect a package across workspace projects:

```bash
pnpm why express -r
```

Check outdated dependencies:

```bash
pnpm outdated
```

Update dependencies within their permitted version ranges:

```bash
pnpm update
```

# 🗁 Installing Production Dependencies Only

To install only production dependencies:

```bash
pnpm install --prod
```

This excludes development dependencies from the installed project environment.

It is useful for production deployment environments where development tools are unnecessary.

# 🗁 Filtering Dependencies in Workspaces

pnpm supports filtering commands to operate on selected workspace projects.

Examples:

```bash
pnpm --filter api add express
pnpm --filter web add react
pnpm --filter api add -D vitest
```

Install dependencies for a selected project:

```bash
pnpm --filter api install
```

Inspect dependencies in a selected project:

```bash
pnpm --filter api list --depth 0
```

Filtering can select projects by package name, directory, and dependency relationships.

Detailed workspace and monorepo behavior is covered in later documents.

# 🗁 Practical Project Example

Create a project:

```bash
mkdir dependency-demo
cd dependency-demo
pnpm init
```

Install runtime dependencies:

```bash
pnpm add express dotenv zod
```

Install development dependencies:

```bash
pnpm add -D typescript tsx vitest
```

Install an optional dependency:

```bash
pnpm add -O fsevents
```

A simplified `package.json` might look like this:

```json
{
  "name": "dependency-demo",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "test": "vitest"
  },
  "dependencies": {
    "dotenv": "^16.4.7",
    "express": "^5.1.0",
    "zod": "^3.24.0"
  },
  "devDependencies": {
    "tsx": "^4.19.0",
    "typescript": "^5.7.0",
    "vitest": "^3.0.0"
  },
  "optionalDependencies": {
    "fsevents": "^2.3.3"
  }
}
```

Create a basic application:

```typescript
import express from "express";
import "dotenv/config";
import { z } from "zod";

const app = express();

app.use(express.json());

const userSchema = z.object({
  name: z.string().min(1),
  email: z.email()
});

app.post("/users", (req, res) => {
  const result = userSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({
      errors: result.error.issues
    });
  }

  return res.status(201).json({
    message: "User created",
    user: result.data
  });
});

const port = Number(process.env.PORT ?? 3000);

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

The example uses Express, dotenv, and Zod as runtime dependencies. TypeScript, tsx, and Vitest are development dependencies.

# 🗁 Troubleshooting

### 🖆 Troubleshooting Peer Dependency Conflicts

A peer dependency conflict occurs when a package expects a different version of a host package.

Example warning:

```text
Unmet peer dependency:
react@^18.0.0

Found:
react@19.0.0
```

Check the package requirements:

```bash
pnpm why react
pnpm list react --depth 10
```

Possible solutions:

1. Install a compatible host dependency.
2. Upgrade the package requiring the peer dependency.
3. Use a compatible package release.
4. Check whether the peer requirement is outdated.
5. Use a narrowly scoped override only when compatibility has been verified.

Do not suppress peer dependency errors without understanding the compatibility issue.

### 🖆 Troubleshooting Missing Modules

Example:

```text
Error: Cannot find module 'some-package'
```

Check whether the package is declared:

```bash
pnpm list some-package --depth 0
```

If the application imports the package directly, install it:

```bash
pnpm add some-package
```

Then verify the dependency:

```bash
pnpm why some-package
```

Do not rely on a transitive dependency being accessible as if it were a direct dependency.

### 🖆 Troubleshooting Optional Dependencies

Some optional dependencies support only specific operating systems or CPU architectures.

A package may be skipped on an unsupported platform.

Inspect the dependency:

```bash
pnpm list package-name
```

Check the package's documented platform requirements and installation behavior.

Avoid manually installing platform-specific packages without verifying their compatibility.

### 🖆 Troubleshooting Overrides

If an override does not produce the expected version:

1. Check the override's location in `package.json`.
2. Verify the package selector.
3. Run `pnpm install`.
4. Inspect the lockfile.
5. Run `pnpm why package-name`.
6. Verify that the overridden release is compatible with its parent package.

Example:

```json
{
  "pnpm": {
    "overrides": {
      "some-library": "2.5.0"
    }
  }
}
```

### 🖆 Troubleshooting Duplicate Package Versions

Multiple versions of the same package can exist when different dependencies require incompatible ranges.

Example:

```text
application/
├── package-a/
│   └── shared-library@1.5.0
└── package-b/
    └── shared-library@2.0.0
```

Inspect the dependency tree:

```bash
pnpm why shared-library
pnpm list shared-library
```

Possible solutions:

* Update packages to compatible releases.
* Align direct dependency version ranges.
* Use an override when compatibility is confirmed.
* Accept multiple versions when they are genuinely required.

Multiple versions are not automatically a problem. Forcing all packages to one version can introduce runtime errors.

# 🗁 Dependency Security and Maintenance

Dependencies expand the project's software supply chain. Each external package introduces code, maintenance requirements, and potential security exposure.

Recommended practices:

* Install packages from trusted registries and publishers.
* Review package documentation and maintenance activity.
* Minimize unnecessary dependencies.
* Keep the lockfile committed to version control.
* Review major and minor updates before deployment.
* Monitor security advisories.
* Review package lifecycle scripts before installing unfamiliar packages.
* Check package licenses and distribution requirements.
* Remove unused dependencies.
* Test the application after dependency updates.

Check known vulnerabilities:

```bash
pnpm audit
```

Attempt compatible automatic fixes where supported:

```bash
pnpm audit --fix
```

Review proposed changes and test them before merging.

# 🗁 Dependency Management Best Practices

1. Use `dependencies` only for packages required at runtime.
2. Keep development tools in `devDependencies`.
3. Use `peerDependencies` when building reusable plugins and libraries.
4. Declare every package imported directly by application code.
5. Avoid unrestricted version specifications in production projects.
6. Commit `pnpm-lock.yaml`.
7. Use `pnpm install --frozen-lockfile` in CI.
8. Use overrides only when necessary and verify compatibility.
9. Prefer workspace dependencies for local monorepo packages.
10. Review security, licensing, and maintenance before adding packages.
11. Remove unused dependencies regularly.
12. Test the complete application after dependency changes.

# 🗁 Dependency Management Workflow

```mermaid
flowchart TD
    A["Identify package requirement"] --> B["Choose dependency category"]
    B --> C["Select version specification"]
    C --> D["Install using pnpm"]
    D --> E["Review package.json"]
    E --> F["Inspect dependency graph"]
    F --> G["Run tests"]
    G --> H{"Tests pass?"}
    H -->|Yes| I["Commit package.json and lockfile"]
    H -->|No| J["Investigate compatibility"]
    J --> K["Fix version or dependency configuration"]
    K --> D
```

# 🗁 Useful Dependency Commands

| Command | Purpose |
|---|---|
| `pnpm add package` | Add production dependency |
| `pnpm add -D package` | Add development dependency |
| `pnpm add -O package` | Add optional dependency |
| `pnpm remove package` | Remove dependency |
| `pnpm update` | Update dependencies within allowed ranges |
| `pnpm outdated` | Show outdated packages |
| `pnpm list --depth 0` | List direct dependencies |
| `pnpm list` | Inspect dependency tree |
| `pnpm why package` | Explain why a package exists |
| `pnpm install --prod` | Install production dependencies |
| `pnpm install --frozen-lockfile` | Install without modifying the lockfile |
| `pnpm audit` | Check known security vulnerabilities |
| `pnpm store path` | Show the package store location |

# 🗁 Practical Exercises

**Exercise 1: Dependency Categories**

Create a project and install:

* Express as a production dependency.
* TypeScript as a development dependency.
* An optional platform-specific package.

Inspect the resulting `package.json`.

**Exercise 2: Version Specifications**

Install packages using:

* An exact version.
* A caret range.
* A tilde range.
* A prerelease version.

Compare their entries in `package.json`.

**Exercise 3: Peer Dependencies**

Create a small reusable React component package.

Declare React as a peer dependency and test it from a consuming application.

**Exercise 4: Dependency Inspection**

Run:

```bash
pnpm list --depth 0
pnpm why express
pnpm outdated
```

Explain the output and identify direct and transitive dependencies.

**Exercise 5: Dependency Overrides**

Add an override for a transitive dependency.

Run installation and verify the resolved version using:

```bash
pnpm why package-name
```

**Exercise 6: Phantom Dependency Prevention**

Try importing a transitive dependency without declaring it directly.

Then add it as a direct dependency and verify that the application works correctly.

# 🗁 Knowledge Check

1. What is the difference between a direct and transitive dependency?
2. When should a package be placed in `dependencies` rather than `devDependencies`?
3. What problem do peer dependencies solve?
4. What is the purpose of `peerDependenciesMeta`?
5. How do caret and tilde version ranges differ?
6. What is a dependency alias?
7. When should `pnpm.overrides` be used?
8. How does `packageExtensions` help with third-party packages?
9. What is a phantom dependency?
10. Why does pnpm use a content-addressable store?
11. How can you identify which package introduced a transitive dependency?
12. Why should a project commit its lockfile?

# 🗁 Summary

pnpm provides a structured dependency-management system built around package metadata, semantic versioning, peer dependency resolution, overrides, and a content-addressable store.

Understanding dependency categories and version specifications helps maintain predictable installations. Peer dependency management improves compatibility between reusable packages and host applications, while overrides and package extensions provide controlled solutions for dependency-resolution problems.

A well-managed dependency graph improves application reliability, maintainability, security, and reproducibility.
