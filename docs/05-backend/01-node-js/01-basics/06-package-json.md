# package.json

`package.json` is a fundamental configuration file in Node.js projects. It stores project metadata, dependency information, scripts, package configuration, and other settings required to manage a JavaScript application.

Node.js projects commonly use `package.json` to define how an application is installed, configured, executed, tested, and distributed.

# 🗁 What Is package.json?

`package.json` is a JSON-formatted manifest file located in the root directory of a Node.js project.

It describes the project and its dependencies.

Example:

```text
backend/
├── node_modules/
├── package.json
├── package-lock.json
└── src/
    └── app.js
```

A basic `package.json`:

```json
{
  "name": "backend",
  "version": "1.0.0",
  "description": "A Node.js backend application",
  "main": "src/app.js",
  "type": "module",
  "scripts": {
    "start": "node src/app.js"
  }
}
```

Node.js and package managers use this file to understand the project's configuration.

# 🗁 Creating package.json

There are several ways to create a `package.json` file.

**Using npm init**

Run:

```bash
npm init
```

npm asks questions about the project, including:

* Package name.
* Version.
* Description.
* Entry point.
* Test command.
* Git repository.
* Keywords.
* Author.
* License.

After answering, npm generates `package.json`.

**Using npm init -y**

To generate a default configuration without answering questions:

```bash
npm init -y
```

This creates a `package.json` using default values.

**Creating It Manually**

You can also create the file yourself.

```json
{
  "name": "my-backend",
  "version": "1.0.0",
  "type": "module"
}
```

This is useful when you want complete control over the initial configuration.

# 🗁 package.json Structure

A package manifest contains several standard fields.

Example:

```json
{
  "name": "my-backend",
  "version": "1.0.0",
  "description": "Backend application built with Node.js",
  "main": "src/app.js",
  "type": "module",
  "scripts": {
    "start": "node src/app.js",
    "dev": "node --watch src/app.js"
  },
  "keywords": [
    "nodejs",
    "backend",
    "api"
  ],
  "author": "Developer",
  "license": "MIT"
}
```

Each property serves a different purpose.

# 🗁 Package Name

The `name` field defines the package name.

```json
{
  "name": "my-backend"
}
```

Naming rules include:

* Use lowercase characters.
* Avoid spaces.
* Use hyphens when separating words.
* Avoid names that conflict with existing packages when publishing.
* Scoped packages use names such as `@organization/package-name`.

Example:

```json
{
  "name": "@my-company/api-server"
}
```

# 🗁 Package Version

The `version` field identifies the current package version.

```json
{
  "version": "1.0.0"
}
```

Node.js packages commonly follow Semantic Versioning (SemVer).

The format is:

```text
MAJOR.MINOR.PATCH
```

| Version Part | Meaning |
| --- | --- |
| MAJOR | Breaking changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Examples:

* `1.0.0` — Initial stable release.
* `1.1.0` — New backward-compatible feature.
* `1.1.1` — Bug fix.
* `2.0.0` — Breaking changes.

Versioning helps developers communicate compatibility between package releases.

# 🗁 Description

The `description` field briefly explains the package.

```json
{
  "description": "REST API built with Node.js and Express"
}
```

It is useful when publishing packages to npm because it helps users understand the package's purpose.

# 🗁 Main Entry Point

The `main` field specifies the traditional package entry point.

```json
{
  "main": "src/app.js"
}
```

It is primarily used by CommonJS-oriented package resolution and tools.

For ESM packages, the `exports` field is generally the preferred way to define public package entry points.

The `main` field remains useful for compatibility with older tools and consumers.

# 🗁 Module Type

The `type` field determines how Node.js interprets `.js` files within a package scope.

**ESM Configuration**

```json
{
  "type": "module"
}
```

`.js` files are interpreted as ECMAScript Modules.

Example:

```javascript
import fs from "node:fs";
```

**CommonJS Configuration**

```json
{
  "type": "commonjs"
}
```

`.js` files are interpreted as CommonJS modules.

Example:

```javascript
const fs = require("node:fs");
```

The explicit extensions `.mjs` and `.cjs` override the package-level interpretation.

# 🗁 Scripts

The `scripts` field defines reusable commands for project development and execution.

Example:

```json
{
  "scripts": {
    "start": "node src/app.js",
    "dev": "node --watch src/app.js",
    "test": "node --test",
    "check": "node --check src/app.js"
  }
}
```

Execute scripts using npm:

```bash
npm run dev
```

For scripts with special npm shortcuts:

```bash
npm start
npm test
```

**Common Script Names**

| Script | Purpose |
| --- | --- |
| `start` | Start the application |
| `dev` | Run the development environment |
| `build` | Build the application |
| `test` | Execute tests |
| `lint` | Check code quality |
| `format` | Format source code |
| `check` | Perform validation checks |

These names are conventions rather than automatically implemented behaviors. The actual commands are defined by the project.

# 🗁 Dependencies

The `dependencies` field contains packages required by the application during runtime.

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "dotenv": "^16.4.0"
  }
}
```

Install a runtime dependency:

```bash
npm install express
```

npm adds the package to `dependencies` and installs it in `node_modules`.

Runtime dependencies are needed when the application executes.

Examples:

* Express for HTTP servers.
* Mongoose for MongoDB integration.
* Prisma Client for database access.
* Redis clients for caching.
* JSON Web Token libraries for token operations.

# 🗁 DevDependencies

The `devDependencies` field contains packages used during development, testing, building, or code quality checks.

Example:

```json
{
  "devDependencies": {
    "typescript": "^5.0.0",
    "eslint": "^9.0.0",
    "prettier": "^3.0.0"
  }
}
```

Install a development dependency:

```bash
npm install --save-dev eslint
```

Or use the shorter syntax:

```bash
npm i -D eslint
```

Typical development dependencies include:

* TypeScript.
* ESLint.
* Prettier.
* Testing frameworks.
* Build tools.
* Development servers.

**Dependencies vs DevDependencies**

| Feature | dependencies | devDependencies |
| --- | --- | --- |
| Runtime requirement | Yes | Usually no |
| Development usage | Yes | Yes |
| Production installation | Included | Can be omitted |
| Installation command | `npm install package` | `npm install -D package` |

For production deployments, development dependencies can be omitted:

```bash
npm install --omit=dev
```

The distinction matters because production installations should avoid unnecessary development tooling.

# 🗁 Optional Dependencies

The `optionalDependencies` field defines packages that are useful but not essential for successful installation.

Example:

```json
{
  "optionalDependencies": {
    "some-optional-package": "^1.0.0"
  }
}
```

If an optional dependency cannot be installed, npm can continue installing the other dependencies.

Applications should handle the absence of optional packages gracefully.

# 🗁 Peer Dependencies

The `peerDependencies` field specifies packages that a package expects its consuming project to provide.

It is especially common in libraries and plugins.

Example:

```json
{
  "peerDependencies": {
    "react": "^18.0.0 || ^19.0.0"
  }
}
```

This tells consumers that the package expects a compatible React installation.

Peer dependencies help prevent incompatible or duplicated framework installations in plugin ecosystems.

# 🗁 Dependency Version Ranges

Dependency declarations can use version ranges to control which package releases are acceptable.

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0",
    "lodash": "~4.17.21",
    "uuid": "9.0.0"
  }
}
```

Common version operators:

| Operator | Meaning |
| --- | --- |
| `^1.2.3` | Allows compatible updates below `2.0.0` |
| `~1.2.3` | Allows patch updates below `1.3.0` |
| `1.2.3` | Exact version |
| `>=1.2.3` | Version greater than or equal to `1.2.3` |
| `*` | Any version |

**Caret Range**

```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

For a non-zero major version, this allows compatible releases below the next major version.

**Tilde Range**

```json
{
  "dependencies": {
    "express": "~5.0.0"
  }
}
```

This allows patch updates within the `5.0` minor version.

**Exact Version**

```json
{
  "dependencies": {
    "express": "5.0.0"
  }
}
```

This requests exactly version `5.0.0`.

The lockfile records the resolved dependency tree and provides more reproducible installations.

# 🗁 package-lock.json

`package-lock.json` is automatically generated by npm when it installs or modifies dependencies.

It records the resolved dependency tree, including package versions and integrity information.

Example project structure:

```text
backend/
├── node_modules/
├── package.json
└── package-lock.json
```

The responsibilities differ:

| File | Responsibility |
| --- | --- |
| package.json | Declares project configuration and dependency requirements |
| package-lock.json | Records the resolved dependency tree |
| node_modules/ | Contains installed package files |

**Why package-lock.json Matters**

* Helps reproduce installations.
* Records exact resolved package versions.
* Reduces unexpected dependency changes.
* Improves consistency across development and deployment environments.
* Supports dependency integrity verification.

Install dependencies using the lockfile:

```bash
npm ci
```

`npm ci` is designed for clean, reproducible installations.

It requires a compatible lockfile, removes an existing `node_modules` directory, and does not modify the manifest or lockfile.

For applications, commit both `package.json` and `package-lock.json` to version control.

# 🗁 The exports Field

The `exports` field defines which entry points consumers can access when importing a package.

It provides a controlled public API for a package.

Example:

```json
{
  "name": "my-library",
  "type": "module",
  "exports": {
    ".": "./src/index.js",
    "./utils": "./src/utils.js"
  }
}
```

Consumers can import:

```javascript
import library from "my-library";

import { formatDate } from "my-library/utils";
```

They cannot necessarily import arbitrary internal files.

For example, the following may be blocked by the package's export restrictions:

```javascript
import internal from "my-library/src/internal.js";
```

The `exports` field can also define conditional entry points for ESM and CommonJS consumers.

Example:

```json
{
  "name": "my-library",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  }
}
```

This allows Node.js to select an entry point based on the module system used by the consumer.

# 🗁 The files Field

The `files` field controls which files and directories are included when publishing a package to npm.

Example:

```json
{
  "files": [
    "dist",
    "README.md",
    "LICENSE"
  ]
}
```

This helps avoid publishing unnecessary development files.

npm also applies default inclusion and exclusion rules, so the `files` field is not an exhaustive description of every file that will appear in the published package.

# 🗁 The engines Field

The `engines` field declares the Node.js and npm versions supported by a package.

Example:

```json
{
  "engines": {
    "node": ">=20.0.0",
    "npm": ">=10.0.0"
  }
}
```

This communicates runtime compatibility requirements.

It does not universally enforce the specified versions. Enforcement depends on the package manager configuration and environment.

# 🗁 The private Field

The `private` field prevents accidental publication of a package to npm.

Example:

```json
{
  "name": "my-backend",
  "private": true
}
```

This is especially useful for private applications and monorepo packages that should not be published.

Attempting to publish a package with `"private": true` results in an npm error.

# 🗁 The bin Field

The `bin` field exposes executable commands when a package is installed.

Example:

```json
{
  "name": "my-cli",
  "version": "1.0.0",
  "bin": {
    "my-cli": "./bin/cli.js"
  }
}
```

The executable file should have a valid Node.js shebang:

```javascript
#!/usr/bin/env node

console.log("My CLI is running");
```

When installed globally or used through package execution tools, the package manager can expose the command as `my-cli`.

# 🗁 Environment-Specific Configuration

`package.json` can contain configuration for tools used by the project.

For example, an ESLint configuration can be defined in its own configuration file, while npm scripts in `package.json` invoke it.

```json
{
  "scripts": {
    "lint": "eslint .",
    "format": "prettier --write .",
    "test": "node --test"
  }
}
```

Keeping configuration in appropriate files makes large projects easier to maintain.

# 🗁 Installing Dependencies

After cloning a Node.js project, install its dependencies using:

```bash
npm install
```

npm reads `package.json` and installs the required packages.

To install a specific package:

```bash
npm install express
```

To install a development dependency:

```bash
npm install --save-dev eslint
```

To install an exact package version:

```bash
npm install express@5.0.0
```

To install dependencies from the lockfile in a clean environment:

```bash
npm ci
```

# 🗁 Removing Dependencies

Remove a runtime dependency:

```bash
npm uninstall express
```

Remove a development dependency:

```bash
npm uninstall --save-dev eslint
```

npm updates the relevant package manifest and lockfile entries.

# 🗁 Updating Dependencies

Check outdated dependencies:

```bash
npm outdated
```

Update dependencies within their declared version ranges:

```bash
npm update
```

Install a specific newer version:

```bash
npm install express@latest
```

Inspect the dependency tree:

```bash
npm ls
```

Inspect a particular dependency:

```bash
npm ls express
```

Updating dependencies should be accompanied by testing because newer releases may introduce behavioral changes or breaking changes.

# 🗁 npm Configuration and package.json

Some npm-related configuration can be defined in `package.json`.

For example, npm scripts can use environment variables, command-line arguments, and other package scripts.

```json
{
  "scripts": {
    "start": "node src/app.js",
    "start:debug": "node --inspect src/app.js",
    "test:watch": "node --test --watch"
  }
}
```

Run a script:

```bash
npm run start:debug
```

npm also supports script lifecycle events such as `prestart`, `start`, and `poststart`.

Example:

```json
{
  "scripts": {
    "prestart": "node scripts/check.js",
    "start": "node src/app.js",
    "poststart": "node scripts/after-start.js"
  }
}
```

These lifecycle scripts execute around the corresponding npm script when invoked through npm.

# 🗁 Practical Backend package.json

A typical backend application might use the following configuration:

```json
{
  "name": "hands-on-backend",
  "version": "1.0.0",
  "private": true,
  "description": "Backend learning project using Node.js",
  "type": "module",
  "engines": {
    "node": ">=20.0.0"
  },
  "scripts": {
    "start": "node src/app.js",
    "dev": "node --watch src/app.js",
    "test": "node --test",
    "check": "node --check src/app.js"
  },
  "dependencies": {
    "express": "^5.0.0",
    "dotenv": "^16.4.0"
  },
  "devDependencies": {
    "eslint": "^9.0.0",
    "prettier": "^3.0.0"
  }
}
```

The exact dependency versions should be selected based on the project's compatibility requirements.

# 🗁 Best Practices

* Keep `package.json` valid JSON.
* Use meaningful package names and descriptions.
* Use Semantic Versioning for published packages.
* Declare runtime packages under `dependencies`.
* Declare development tools under `devDependencies`.
* Commit `package-lock.json` for npm-managed applications.
* Use `npm ci` in reproducible CI and deployment workflows.
* Define useful scripts for development, testing, and production.
* Set `"type": "module"` when using ESM consistently.
* Use the `exports` field to control a library's public API.
* Use `"private": true` for applications that should not be published.
* Declare supported Node.js versions using `engines`.
* Review dependency updates before deploying them.
* Avoid manually editing lockfile internals.
* Keep package configuration focused and understandable.

# 🗁 Practical Exercises

* Create a Node.js project using `npm init`.
* Generate a default manifest using `npm init -y`.
* Configure the package name, version, and description.
* Set `"type": "module"` and create an ESM application.
* Add `start` and `dev` scripts.
* Install Express as a runtime dependency.
* Install ESLint as a development dependency.
* Install and remove a package.
* Inspect the dependency tree using `npm ls`.
* Check outdated dependencies using `npm outdated`.
* Generate and inspect `package-lock.json`.
* Install dependencies using `npm ci`.
* Configure the `engines` field.
* Configure the `exports` field in a small reusable package.
* Create a CLI package using the `bin` field.
* Configure a package as private.

# 🗁 Key Takeaways

* `package.json` is the manifest file for a Node.js project.
* It contains metadata, dependencies, scripts, and package configuration.
* `npm init` creates a new package manifest.
* `dependencies` contains runtime packages.
* `devDependencies` contains development and testing tools.
* `peerDependencies` describes dependencies expected from consumers.
* Version ranges define acceptable dependency versions.
* `package-lock.json` records the resolved dependency tree.
* `npm ci` provides clean, lockfile-based installations.
* The `type` field controls how Node.js interprets `.js` files.
* The `exports` field defines public package entry points.
* The `private` field prevents accidental npm publication.
* The `scripts` field provides reusable project commands.
