# NPM Package JSON

`package.json` is the central manifest file of a Node.js project. It describes the project, identifies its entry points, defines scripts, declares dependencies, specifies runtime requirements, and controls how a package behaves when installed or published.

Almost every Node.js application or reusable NPM package contains a `package.json` file.

# 🗁 What Is package.json?

A `package.json` file is a JSON document that stores project metadata and configuration.

It helps NPM and other JavaScript tools understand:

* The project name and version.
* The project description and license.
* Application entry points.
* Available NPM scripts.
* Runtime and development dependencies.
* Supported Node.js versions.
* Module system configuration.
* Package publishing rules.
* Workspace configuration.

A typical project structure looks like this:

```text
my-project/
├── node_modules/
├── src/
│   └── index.js
├── tests/
├── package.json
├── package-lock.json
└── README.md
```

The responsibilities of the two primary NPM files are different:

| File | Responsibility |
|---|---|
| `package.json` | Project metadata, dependency declarations, scripts, and configuration |
| `package-lock.json` | Exact dependency resolution and installation metadata |

`package.json` describes what the project needs. `package-lock.json` records the resolved dependency tree so installations can be reproduced consistently.

# 🗁 Creating package.json

NPM provides the `npm init` command to create a project manifest.

Create a directory:

```bash
mkdir my-project
cd my-project
```

Start the interactive initialization process:

```bash
npm init
```

NPM asks questions about the project:

```text
package name: (my-project)
version: (1.0.0)
description: A sample Node.js project
entry point: (index.js)
test command:
git repository:
keywords:
author:
license: (ISC)
```

After completing the prompts, NPM generates `package.json`.

# 🗁 Initialize Without Prompts

Use `-y` or `--yes` to accept the default answers:

```bash
npm init -y
```

This is useful when creating projects quickly or generating a basic manifest through automation.

# 🗁 Initialize with Custom Values

You can provide some initialization values directly:

```bash
npm init -y --scope=@mycompany
```

For a scoped package, NPM generates a name using the supplied scope.

You can also initialize a package using a supported initializer:

```bash
npm init <initializer>
```

For example:

```bash
npm init vite
```

This invokes the Vite project initializer rather than simply generating a basic manifest.

# 🗁 JSON Syntax Rules

`package.json` must contain valid JSON.

JSON has stricter syntax rules than JavaScript object literals.

Valid JSON:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node src/index.js"
  }
}
```

Important rules:

* Property names must use double quotes.
* String values must use double quotes.
* Comments are not allowed.
* Trailing commas are not allowed.
* Property values must use valid JSON types.
* The document must contain a valid JSON object.

Invalid JSON:

```javascript
{
  name: 'my-project',
  "version": "1.0.0", // Project version
  "private": true,
}
```

Problems include unquoted property names, single quotes, comments, and a trailing comma.

Validate a manifest using Node.js:

```bash
node -e "JSON.parse(require('node:fs').readFileSync('package.json', 'utf8')); console.log('Valid JSON')"
```

Modern NPM versions also provide:

```bash
npm pkg fix
```

This command can repair certain common package manifest issues. It is not a replacement for understanding JSON syntax, and its availability depends on the installed NPM version.

# 🗁 Package Identity Fields

These fields describe the identity and basic information of a package.

### 🖆 `name`

Defines the package name.

```json
{
  "name": "my-project"
}
```

Naming guidelines:

* Use lowercase letters.
* Avoid spaces.
* Use URL-safe characters.
* Choose a unique name when publishing to NPM.
* Use a scope for organizational packages.

Scoped package example:

```json
{
  "name": "@mycompany/api-client"
}
```

A scoped package belongs to a namespace, making it easier to organize related packages.

### 🖆 `version`

Defines the current package version.

```json
{
  "version": "1.0.0"
}
```

Published packages generally use Semantic Versioning (SemVer).

The version format is:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
1.2.3
```

| Component | Meaning |
|---|---|
| MAJOR | Breaking changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Prerelease versions are also supported:

```text
1.0.0-alpha.1
1.0.0-beta.2
1.0.0-rc.1
```

### 🖆 `description`

Provides a short explanation of the package.

```json
{
  "description": "A REST API client built with Node.js"
}
```

This information helps users understand the package's purpose.

### 🖆 `keywords`

Defines searchable keywords associated with a package.

```json
{
  "keywords": [
    "node",
    "javascript",
    "api",
    "http-client"
  ]
}
```

Keywords improve package discoverability on the NPM registry.

# 🗁 Project Information Fields

These fields provide additional information about the package and its maintainers.

### 🖆 `homepage`

Defines the package homepage.

```json
{
  "homepage": "https://example.com/my-project"
}
```

It usually points to project documentation or an official website.

### 🖆 `bugs`

Defines where users can report problems.

```json
{
  "bugs": {
    "url": "https://github.com/example/my-project/issues",
    "email": "support@example.com"
  }
}
```

The URL and email fields are optional.

### 🖆 `license`

Specifies the package license.

```json
{
  "license": "MIT"
}
```

Common license identifiers include:

| License | Description |
|---|---|
| MIT | Permissive open-source license |
| Apache-2.0 | Permissive license with explicit patent provisions |
| ISC | Simple permissive license |
| GPL-3.0-only | GNU General Public License version 3 |
| UNLICENSED | Indicates that the package is not licensed for general use |

For a proprietary package, `UNLICENSED` is commonly used with:

```json
{
  "private": true,
  "license": "UNLICENSED"
}
```

The `license` field does not itself grant permissions or enforce licensing restrictions.

### 🖆 `author`

Identifies the package author.

```json
{
  "author": {
    "name": "John Doe",
    "email": "john@example.com",
    "url": "https://example.com"
  }
}
```

A string is also supported:

```json
{
  "author": "John Doe <john@example.com> (https://example.com)"
}
```

### 🖆 `contributors`

Lists additional contributors.

```json
{
  "contributors": [
    {
      "name": "Alice",
      "email": "alice@example.com"
    },
    {
      "name": "Bob",
      "email": "bob@example.com"
    }
  ]
}
```

### 🖆 `repository`

Identifies the source code repository.

```json
{
  "repository": {
    "type": "git",
    "url": "https://github.com/example/my-project.git"
  }
}
```

A shorter string form is also supported:

```json
{
  "repository": "github:example/my-project"
}
```

### 🖆 `funding`

Provides information about how users can financially support the project.

```json
{
  "funding": {
    "type": "individual",
    "url": "https://github.com/sponsors/example"
  }
}
```

Multiple funding links are also supported:

```json
{
  "funding": [
    {
      "type": "github",
      "url": "https://github.com/sponsors/example"
    },
    {
      "type": "opencollective",
      "url": "https://opencollective.com/example"
    }
  ]
}
```

# 🗁 Package Privacy and Publication

### 🖆 `private`

Prevents accidental publication of a package to the NPM registry.

```json
{
  "name": "internal-dashboard",
  "version": "1.0.0",
  "private": true
}
```

When `private` is set to `true`, running:

```bash
npm publish
```

will fail for that package.

This is particularly useful for:

* Private applications.
* Internal company projects.
* Monorepo root packages.
* Development repositories that are not intended for publication.

It is a safeguard against publishing, not a security mechanism for hiding source code.

### 🖆 `publishConfig`

Defines configuration specifically for publishing a package.

```json
{
  "publishConfig": {
    "registry": "https://registry.npmjs.org/",
    "access": "public",
    "tag": "latest"
  }
}
```

For a private company registry:

```json
{
  "publishConfig": {
    "registry": "https://npm.example.com/"
  }
}
```

It can help prevent publishing to the wrong registry or using an unintended publication setting.

### 🖆 `files`

Controls which files and directories are included in the published package.

```json
{
  "files": [
    "dist/",
    "bin/",
    "README.md",
    "LICENSE"
  ]
}
```

This is an inclusion allowlist for the package tarball.

It is especially useful for libraries that generate distributable files in a `dist/` directory.

Some files receive special treatment:

* `package.json` is included.
* README files are included.
* LICENSE and LICENCE files are included.
* The file referenced by `main` is included.
* `.git` directories and `node_modules` are excluded.
* Package lockfiles are generally excluded from published package contents.

NPM also recognizes `.npmignore` and `.gitignore`.

The important distinction:

* `.npmignore` controls files excluded from publication.
* If a directory has no `.npmignore`, NPM can use its `.gitignore` as a fallback.
* If a directory has its own `.npmignore`, that file takes precedence over its `.gitignore`.
* `files` provides an inclusion allowlist, subject to NPM's special inclusion and exclusion rules.

Inspect the actual package contents before publishing:

```bash
npm pack --dry-run
```

Create a package archive:

```bash
npm pack
```

# 🗁 Module System Configuration

Node.js supports two major JavaScript module systems:

* CommonJS (CJS)
* ECMAScript Modules (ESM)

The `type` field determines how `.js` files are interpreted within a package scope.

### 🖆 `type`

Configure the package module system.

CommonJS:

```json
{
  "type": "commonjs"
}
```

ECMAScript Modules:

```json
{
  "type": "module"
}
```

When `type` is absent or set to `commonjs`, `.js` files default to CommonJS under the normal package-scope rules.

When `type` is `module`, `.js` files are treated as ECMAScript Modules.

Explicit extensions:

| Extension | Module system |
|---|---|
| `.js` | Determined by package `type` |
| `.mjs` | Always ESM |
| `.cjs` | Always CommonJS |

### 🖆 CommonJS Example

`package.json`:

```json
{
  "name": "cjs-example",
  "version": "1.0.0",
  "type": "commonjs"
}
```

`index.js`:

```javascript
const path = require("node:path");

module.exports = {
  message: "Hello from CommonJS",
  currentDirectory: path.resolve(".")
};
```

### 🖆 ESM Example

`package.json`:

```json
{
  "name": "esm-example",
  "version": "1.0.0",
  "type": "module"
}
```

`index.js`:

```javascript
import path from "node:path";

export const message = "Hello from ESM";

export const currentDirectory = path.resolve(".");
```

### 🖆 Mixing CommonJS and ESM

A package can contain both module formats.

For example:

```text
my-package/
├── package.json
├── index.js
└── legacy.cjs
```

`package.json`:

```json
{
  "name": "mixed-package",
  "version": "1.0.0",
  "type": "module"
}
```

`index.js` uses ESM syntax:

```javascript
export function greet() {
  return "Hello from ESM";
}
```

`legacy.cjs` uses CommonJS syntax:

```javascript
module.exports = {
  greet() {
    return "Hello from CommonJS";
  }
};
```

This approach is useful when migrating an existing CommonJS project to ESM without converting every file immediately.

# 🗁 Package Entry Points

Entry point fields tell tools and consumers where to find the package's code.

The main fields include:

* `main`
* `module`
* `exports`
* `imports`
* `browser`

### 🖆 `main`

Defines the traditional package entry point.

```json
{
  "main": "./dist/index.js"
}
```

When a consumer imports a package by name, Node.js can use this field when no applicable `exports` field is present.

Example:

```javascript
const myPackage = require("my-package");
```

### 🖆 `module`

Commonly used by bundlers to identify an ES module entry point.

```json
{
  "main": "./dist/index.cjs",
  "module": "./dist/index.js"
}
```

Important:

`module` is a widely used ecosystem convention, not a standardized Node.js package resolution field.

Bundlers may interpret it differently. Node.js does not generally use it as a replacement for `main` or `exports`.

### 🖆 `exports`

Defines the public entry points of a package.

```json
{
  "name": "my-library",
  "version": "1.0.0",
  "exports": {
    ".": "./dist/index.js",
    "./utils": "./dist/utils.js"
  }
}
```

The `"."` entry represents the package root.

The `"./utils"` entry exposes a public subpath.

Consumers can import:

```javascript
import myLibrary from "my-library";
import { formatDate } from "my-library/utils";
```

When `exports` is defined, undeclared package subpaths are generally blocked.

For example:

```javascript
import internalModule from "my-library/src/internal.js";
```

This may fail with `ERR_PACKAGE_PATH_NOT_EXPORTED` because the subpath is not part of the public export map.

### 🖆 Conditional Exports

Conditional exports allow a package to provide different entry points depending on how it is loaded.

Example:

```json
{
  "name": "dual-module-library",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.cjs",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  }
}
```

The package provides:

* An ESM entry point for `import`.
* A CommonJS entry point for `require`.

The referenced files must exist and contain the appropriate module syntax.

A possible directory structure:

```text
dual-module-library/
├── dist/
│   ├── index.js
│   └── index.cjs
└── package.json
```

You can also expose additional conditions, such as:

```json
{
  "exports": {
    ".": {
      "node": "./dist/node.js",
      "default": "./dist/index.js"
    }
  }
}
```

Condition order matters. More specific conditions should generally appear before fallback conditions such as `default`.

### 🖆 `imports`

Defines private import mappings within the package.

Unlike `exports`, which controls public package entry points, `imports` provides internal aliases.

Example:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "imports": {
    "#config": "./src/config.js",
    "#utils/*": "./src/utils/*.js"
  }
}
```

Inside the same package, you can use:

```javascript
import config from "#config";
import { formatDate } from "#utils/date";
```

Import-map keys must begin with `#`.

These mappings are intended for package-internal use rather than exposing public package paths.

### 🖆 `browser`

Provides an alternative entry point or file mappings for browser-oriented tools.

Example:

```json
{
  "main": "./dist/index.js",
  "browser": "./dist/browser.js"
}
```

Some bundlers use this field to select browser-compatible code.

It is an ecosystem convention rather than a universal Node.js runtime entry-point mechanism.

# 🗁 Command-Line Executables

### 🖆 `bin`

Defines command-line executables provided by an NPM package.

Example:

```json
{
  "name": "my-cli",
  "version": "1.0.0",
  "bin": {
    "my-tool": "./bin/cli.js"
  }
}
```

The executable file should contain a Node.js shebang:

```javascript
#!/usr/bin/env node

console.log("My CLI is running");
```

On installation, NPM creates executable links so users can run:

```bash
my-tool
```

For a package with a single executable, a string form is also supported:

```json
{
  "bin": "./bin/cli.js"
}
```

The executable name defaults to the package name.

# 🗁 Other Package Structure Fields

### 🖆 `directories`

Provides conventional directory metadata.

```json
{
  "directories": {
    "lib": "lib",
    "bin": "bin",
    "test": "test",
    "doc": "docs"
  }
}
```

This field is primarily descriptive and is not a general mechanism for configuring every build or runtime tool.

### 🖆 `config`

Defines package-specific configuration values.

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "config": {
    "port": "3000",
    "environment": "development"
  }
}
```

NPM exposes package configuration values to scripts using environment variables.

For example:

```bash
npm run
```

A script can access:

```javascript
console.log(process.env.npm_package_config_port);
```

This reads the configured port value.

Use environment variables or dedicated configuration systems for sensitive or deployment-specific settings. Do not store secrets in `package.json`.

# 🗁 Runtime and Platform Requirements

### 🖆 `engines`

Defines supported runtime versions.

```json
{
  "engines": {
    "node": ">=20.0.0",
    "npm": ">=10.0.0"
  }
}
```

This communicates the expected Node.js and NPM versions.

By default, NPM generally treats engine requirements as advisory for ordinary dependency installation.

To enforce engine compatibility, enable:

```bash
npm config set engine-strict true
```

You can inspect the current setting:

```bash
npm config get engine-strict
```

A project can also configure this behavior in `.npmrc`:

```ini
engine-strict=true
```

### 🖆 `os`

Restricts package installation to supported operating systems.

Allowlist example:

```json
{
  "os": [
    "linux",
    "darwin"
  ]
}
```

Denylist example:

```json
{
  "os": [
    "!win32"
  ]
}
```

Common Node.js platform identifiers include:

| Identifier | Platform |
|---|---|
| `linux` | Linux |
| `darwin` | macOS |
| `win32` | Windows |
| `freebsd` | FreeBSD |

### 🖆 `cpu`

Restricts package installation based on CPU architecture.

Example:

```json
{
  "cpu": [
    "x64",
    "arm64"
  ]
}
```

Exclude an architecture:

```json
{
  "cpu": [
    "!arm"
  ]
}
```

These fields are useful for packages that depend on native binaries or platform-specific implementations.

# 🗁 Dependency Declaration Fields

A package manifest defines the dependencies required by a project.

Detailed dependency management is covered in the later NPM dependency guide. The main declaration fields are:

### 🖆 `dependencies`

Lists packages required during normal application or package runtime.

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "dotenv": "^16.0.0"
  }
}
```

Install a runtime dependency:

```bash
npm install express
```

### 🖆 `devDependencies`

Lists packages needed during development, testing, linting, or building.

```json
{
  "devDependencies": {
    "typescript": "^5.0.0",
    "eslint": "^9.0.0",
    "vitest": "^3.0.0"
  }
}
```

Install a development dependency:

```bash
npm install --save-dev typescript
```

### 🖆 `peerDependencies`

Declares compatibility requirements with packages expected to be provided by the consumer.

Example:

```json
{
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  }
}
```

This is common in React component libraries and framework plugins.

### 🖆 `peerDependenciesMeta`

Adds metadata to peer dependencies.

For example, an optional peer dependency:

```json
{
  "peerDependencies": {
    "typescript": "^5.0.0"
  },
  "peerDependenciesMeta": {
    "typescript": {
      "optional": true
    }
  }
}
```

This indicates that the consumer does not necessarily need to install that peer dependency.

### 🖆 `optionalDependencies`

Defines dependencies that are not essential for the package to function.

```json
{
  "optionalDependencies": {
    "fsevents": "^2.3.0"
  }
}
```

NPM can continue installation if an optional dependency fails to install.

Applications should handle the absence of optional dependencies appropriately.

### 🖆 `overrides`

Overrides dependency versions within the dependency tree.

Example:

```json
{
  "overrides": {
    "some-library": "^2.5.0"
  }
}
```

Override a nested dependency:

```json
{
  "overrides": {
    "parent-package": {
      "some-library": "^2.5.0"
    }
  }
}
```

This can help address:

* Vulnerable transitive dependencies.
* Incompatible nested dependency versions.
* Dependency conflicts.
* Temporary compatibility requirements.

NPM supports `overrides` in the root project manifest. Overrides declared inside installed dependency manifests are not used to control the root project's dependency resolution.

### 🖆 `bundledDependencies`

Specifies dependencies that should be bundled into the published package.

The alternative spelling `bundleDependencies` is also recognized.

Example:

```json
{
  "name": "my-package",
  "version": "1.0.0",
  "bundledDependencies": [
    "some-library"
  ]
}
```

This is useful when a package needs to distribute selected dependency contents as part of its own package archive.

# 🗁 NPM Scripts

The `scripts` field defines commands that can be executed through NPM.

Example:

```json
{
  "scripts": {
    "start": "node src/index.js",
    "dev": "node --watch src/index.js",
    "test": "node --test",
    "build": "node scripts/build.js",
    "lint": "eslint ."
  }
}
```

Run scripts with:

```bash
npm run dev
npm run build
npm run lint
```

Some scripts have dedicated commands:

```bash
npm start
npm test
npm stop
npm restart
```

NPM also supports lifecycle scripts such as:

* `preinstall`
* `install`
* `postinstall`
* `prepublishOnly`
* `prepack`
* `prepare`
* `postpack`

Lifecycle scripts have specific execution rules and should be used deliberately.

Detailed script configuration, lifecycle behavior, and automation are covered in `06-scripts.md`.

# 🗁 Workspaces

The `workspaces` field defines multiple packages managed by a single root project.

Example:

```json
{
  "name": "my-monorepo",
  "version": "1.0.0",
  "private": true,
  "workspaces": [
    "packages/*",
    "apps/*"
  ]
}
```

Possible directory structure:

```text
my-monorepo/
├── apps/
│   ├── admin/
│   │   └── package.json
│   └── website/
│       └── package.json
├── packages/
│   ├── shared/
│   │   └── package.json
│   └── ui/
│       └── package.json
├── package.json
└── package-lock.json
```

NPM recognizes the workspace packages and can install their dependencies from the root project.

For example:

```bash
npm install
```

Run a script in a specific workspace:

```bash
npm run build --workspace=packages/shared
```

Run a script across all workspaces that define it:

```bash
npm run test --workspaces
```

Detailed workspace and monorepo management is covered in `07-npm-workspaces.md`.

# 🗁 Complete Application Example

The following manifest represents a typical Node.js application.

`package.json`:

```json
{
  "name": "task-management-api",
  "version": "1.0.0",
  "description": "A task management REST API built with Node.js",
  "keywords": [
    "node",
    "express",
    "api",
    "task-management"
  ],
  "license": "MIT",
  "author": {
    "name": "Development Team",
    "email": "dev@example.com"
  },
  "type": "module",
  "main": "./src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "node --watch src/index.js",
    "test": "node --test",
    "lint": "eslint ."
  },
  "engines": {
    "node": ">=20.0.0"
  },
  "dependencies": {
    "express": "^5.0.0",
    "dotenv": "^16.0.0"
  },
  "devDependencies": {
    "eslint": "^9.0.0"
  },
  "private": true
}
```

This configuration describes:

* An application named `task-management-api`.
* An ESM-based Node.js project.
* A source entry point at `src/index.js`.
* Runtime dependencies for Express and environment configuration.
* ESLint as a development dependency.
* Commands for starting, developing, testing, and linting.
* A minimum supported Node.js version.
* Protection against accidental publication.

# 🗁 Complete Reusable Library Example

A reusable package may expose multiple public entry points and support both CommonJS and ESM consumers.

`package.json`:

```json
{
  "name": "@example/string-utils",
  "version": "1.0.0",
  "description": "Reusable string utility functions",
  "license": "MIT",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    },
    "./format": {
      "import": "./dist/format.js",
      "require": "./dist/format.cjs"
    }
  },
  "files": [
    "dist/",
    "README.md",
    "LICENSE"
  ],
  "scripts": {
    "build": "node scripts/build.js",
    "test": "node --test",
    "prepublishOnly": "npm test && npm run build"
  },
  "engines": {
    "node": ">=20.0.0"
  },
  "publishConfig": {
    "access": "public"
  }
}
```

The expected distribution structure:

```text
string-utils/
├── dist/
│   ├── index.js
│   ├── index.cjs
│   ├── format.js
│   └── format.cjs
├── scripts/
│   └── build.js
├── README.md
├── LICENSE
└── package.json
```

This example demonstrates:

* A scoped package name.
* Separate ESM and CommonJS entry points.
* Conditional exports.
* Public subpath exports.
* Published file selection.
* A prepublication validation workflow.
* A public publishing access configuration.

The build process must generate the referenced distribution files before publication.

# 🗁 Managing package.json with npm pkg

NPM provides the `npm pkg` command for inspecting and modifying manifest fields.

### 🖆 Read All Manifest Data

```bash
npm pkg get
```

Read a specific property:

```bash
npm pkg get name
```

Read nested properties:

```bash
npm pkg get scripts
npm pkg get dependencies.express
npm pkg get engines.node
```

### 🖆 Update Manifest Values

Change the project name:

```bash
npm pkg set name="my-new-project"
```

Change the version:

```bash
npm pkg set version="1.2.0"
```

Add a description:

```bash
npm pkg set description="A Node.js application"
```

Add an NPM script:

```bash
npm pkg set scripts.test="node --test"
```

Add a dependency declaration:

```bash
npm pkg set dependencies.express="^5.0.0"
```

Add an array value:

```bash
npm pkg set 'keywords[0]=node'
npm pkg set 'keywords[1]=javascript'
```

### 🖆 Delete Manifest Properties

Remove a property:

```bash
npm pkg delete description
```

Remove a nested property:

```bash
npm pkg delete scripts.test
```

# 🗁 package.json vs package-lock.json

These files serve different purposes.

| Feature | `package.json` | `package-lock.json` |
|---|---|---|
| Project metadata | Yes | No |
| Dependency declarations | Yes | Records resolved dependencies |
| Exact resolved versions | Not necessarily | Yes |
| Dependency tree metadata | High-level | Detailed |
| NPM scripts | Yes | No |
| Main module configuration | Yes | No |
| Reproducible installation | Helps define requirements | Records exact resolution |

For example, a dependency declaration:

```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

The caret range allows compatible releases within the same major version under SemVer rules.

The lockfile records the specific version selected during dependency resolution.

For consistent installations, use:

```bash
npm ci
```

This installs dependencies from the lockfile and requires the manifest and lockfile to be synchronized.

Commit both `package.json` and `package-lock.json` to the repository for typical NPM application projects.

# 🗁 How NPM Uses package.json

The manifest participates in several stages of a project's lifecycle.

```mermaid
flowchart TD
    A["Create project"] --> B["Generate package.json"]
    B --> C["Declare dependencies"]
    C --> D["Run npm install"]
    D --> E["Resolve dependency tree"]
    E --> F["Generate or update package-lock.json"]
    F --> G["Install node_modules"]
    G --> H["Execute NPM scripts"]
    H --> I["Build and test project"]
    I --> J["Prepare package"]
    J --> K["Publish package"]
```

Different tools read different fields:

| Tool or process | Relevant fields |
|---|---|
| NPM installation | Dependencies, workspaces, overrides |
| Node.js module resolution | type, main, exports, imports |
| Bundlers | module, browser, exports |
| NPM scripts | scripts, config |
| NPM publishing | files, private, publishConfig |
| Runtime compatibility checks | engines, os, cpu |

# 🗁 Practical Workflow

Create a project:

```bash
mkdir node-api
cd node-api
```

Initialize the manifest:

```bash
npm init -y
```

Configure the project:

```bash
npm pkg set name="node-api"
npm pkg set type="module"
npm pkg set scripts.start="node src/index.js"
npm pkg set scripts.dev="node --watch src/index.js"
npm pkg set scripts.test="node --test"
```

Create the source directory:

```bash
mkdir -p src
```

Create the application:

```bash
cat > src/index.js <<'EOF'
console.log("Node API application started");
EOF
```

Install a runtime dependency:

```bash
npm install express
```

Inspect the manifest:

```bash
npm pkg get
```

Start the application:

```bash
npm start
```

Run tests:

```bash
npm test
```

Inspect the package contents:

```bash
npm pack --dry-run
```

# 🗁 Troubleshooting

### 🖆 Invalid JSON Error

**Problem:**

```text
Invalid package.json
```

**Possible causes:**

* Missing quotation marks.
* Trailing commas.
* Invalid property values.
* Incorrect braces or brackets.
* Comments inside the JSON document.

**Solution:**

Validate the JSON:

```bash
node -e "JSON.parse(require('node:fs').readFileSync('package.json', 'utf8')); console.log('Valid JSON')"
```

### 🖆 Cannot Use import Statement Outside a Module

**Problem:**

```text
SyntaxError: Cannot use import statement outside a module
```

**Possible cause:**

The `.js` file is being interpreted as CommonJS.

**Solution:**

Set the module type:

```json
{
  "type": "module"
}
```

Alternatively, rename the file to `.mjs`.

### 🖆 Cannot Find Package Export

**Problem:**

```text
Error [ERR_PACKAGE_PATH_NOT_EXPORTED]
```

**Possible cause:**

The requested package subpath is not exposed through the package's `exports` field.

**Solution:**

Inspect the package's export map:

```bash
npm pkg get exports
```

Import an explicitly exported subpath or update the package's export configuration.

### 🖆 Package Cannot Be Published

**Problem:**

```text
This package has been marked as private
```

**Possible cause:**

The manifest contains:

```json
{
  "private": true
}
```

**Solution:**

If the package is intentionally intended for publication, remove or change the private setting:

```bash
npm pkg delete private
```

Only do this when publication is intended.

### 🖆 Unsupported Node.js Version

**Problem:**

An installation or application fails because the runtime does not meet the project's requirements.

**Solution:**

Inspect the declared engine requirements:

```bash
npm pkg get engines
node --version
npm --version
```

Install a compatible Node.js version if necessary.

### 🖆 Unexpected Files in Published Package

**Problem:**

Unwanted files are included in the package archive.

**Solution:**

Review the `files` field and ignore rules:

```bash
npm pkg get files
```

Preview the archive:

```bash
npm pack --dry-run
```

Adjust the package inclusion rules before publishing.

# 🗁 Best Practices

* Keep the manifest valid JSON.
* Use a meaningful package name and description.
* Follow Semantic Versioning for publishable packages.
* Specify the correct module system with `type`.
* Prefer `exports` to define a clear public API for reusable libraries.
* Keep internal modules out of the public export map.
* Define supported Node.js versions with `engines`.
* Use `private: true` for applications and unpublished monorepo roots.
* Keep runtime and development dependencies in the correct sections.
* Use `files` to control package contents.
* Use `npm pack --dry-run` before publishing.
* Keep the lockfile synchronized with the manifest.
* Avoid committing credentials or secrets in the manifest.
* Use `npm pkg` for controlled manifest updates.
* Document important configuration and supported environments.

# 🗁 Practice Exercises

**Exercise 1: Create a Manifest**

Create a new Node.js project and initialize it using `npm init -y`.

Add:

* A project name.
* A version.
* A description.
* An MIT license.
* A private setting.

**Exercise 2: Configure Module Type**

Set the project to ESM using `type`.

Create an `index.js` file using `import` and `export`.

Run the application.

**Exercise 3: Configure Scripts**

Add these scripts:

* `start`
* `dev`
* `test`
* `lint`

Run each script and verify its behavior.

**Exercise 4: Configure Package Entry Points**

Create a small library with:

* A `main` entry.
* An ESM entry.
* A CommonJS entry.
* An `exports` map.

Test the package using both `import` and `require`.

**Exercise 5: Configure Package Publishing**

Create a `files` allowlist.

Add a README and LICENSE file.

Preview the package archive:

```bash
npm pack --dry-run
```

Identify which files will be published.

**Exercise 6: Manage Manifest Fields**

Use `npm pkg` to:

* Read the package name.
* Change the version.
* Add a test script.
* Add a keyword.
* Remove the description.

Verify the final manifest.

# 🗁 Summary

`package.json` is the foundation of NPM project configuration.

It defines project identity, module behavior, entry points, scripts, dependencies, runtime requirements, workspace structure, and publishing settings.

Understanding its fields makes it easier to manage Node.js applications, build reusable libraries, configure monorepos, and publish reliable packages.
