# NPM Packages

NPM packages are reusable units of JavaScript or Node.js code that can be installed, shared, and managed through the NPM ecosystem.

A package can provide a single utility function, a complete framework, a command-line application, or a collection of tools.

Understanding package installation, usage, organization, and distribution is essential for developing maintainable Node.js applications.

# 🗁 What Is an NPM Package?

An NPM package is a directory or archive containing code and metadata that can be consumed by other projects.

A typical package contains:

```text
my-package/
├── src/
│   └── index.js
├── dist/
│   └── index.js
├── README.md
├── LICENSE
└── package.json
```

The `package.json` file describes the package, including its name, version, dependencies, entry points, and other configuration.

Packages can be:

* Installed from the public NPM registry.
* Installed from private registries.
* Installed from local directories.
* Installed from Git repositories.
* Developed and linked locally.
* Published for other developers to use.

# 🗁 Package vs Module vs Library

These terms are related but have different meanings.

| Term | Meaning |
|---|---|
| Package | A distributable unit containing code and metadata |
| Module | A unit of code that can be imported or required |
| Library | Reusable functionality intended for use by other software |
| Framework | A structured platform that provides conventions and application architecture |
| Dependency | A package required by another project |

For example:

* Express is an NPM package.
* `express` can be imported as a module.
* Express provides a web application framework.
* A Node.js application can declare Express as a dependency.

# 🗁 The NPM Registry

The NPM registry is an online repository where developers publish and discover JavaScript packages.

<text>Official website:</text> <https://www.npmjs.com/>

The default registry is:

```text
https://registry.npmjs.org/
```

Inspect the configured registry:

```bash
npm config get registry
```

Set the public NPM registry:

```bash
npm config set registry https://registry.npmjs.org/
```

Search for packages:

```bash
npm search express
```

Search with a more specific term:

```bash
npm search date formatting
```

View package information:

```bash
npm view express
```

Inspect a specific package version:

```bash
npm view express@5.1.0
```

# 🗁 Package Naming

Every published package must have a unique name within its namespace.

A package name should be:

* Descriptive.
* Easy to remember.
* Lowercase.
* Free of spaces.
* Suitable for use in URLs and command-line tools.

Valid examples:

```text
express
lodash
date-fns
my-api-client
@nestjs/core
@types/node
```

Invalid or problematic examples:

```text
My Package
my package
MyPackage
```

# 🗁 Scoped Packages

A scoped package belongs to a namespace.

The general format is:

```text
@scope/package-name
```

Examples:

```text
@nestjs/core
@types/express
@angular/cli
```

Scopes are useful for:

* Organizing related packages.
* Identifying package ownership.
* Avoiding name collisions.
* Publishing organization-specific packages.
* Managing access to private packages.

A company might organize packages like this:

```text
@company/auth
@company/database
@company/logger
@company/ui
@company/api-client
```

Install a scoped package:

```bash
npm install @nestjs/core
```

# 🗁 Finding Package Information

NPM provides several commands for discovering packages and inspecting their metadata.

### 🖆 Search Packages

```bash
npm search react
```

Limit the displayed results:

```bash
npm search react --searchlimit=10
```

### 🖆 View Package Metadata

```bash
npm view express
```

Display selected fields:

```bash
npm view express version
npm view express description
npm view express license
npm view express repository
```

Inspect dependencies:

```bash
npm view express dependencies
```

Inspect supported Node.js versions:

```bash
npm view express engines
```

### 🖆 View Available Versions

```bash
npm view express versions
```

Inspect the latest version:

```bash
npm view express version
```

Inspect a particular release:

```bash
npm view express@5.1.0
```

### 🖆 View Package Dist-Tags

Dist-tags are labels that point to particular package versions.

```bash
npm view express dist-tags
```

Common tags include:

| Tag | Typical purpose |
|---|---|
| `latest` | Default stable release |
| `next` | Upcoming or prerelease release |
| `beta` | Beta release |
| `canary` | Frequently updated experimental release |

Tags are maintained by package publishers and their meanings are not universally enforced.

# 🗁 Installing Packages

NPM provides multiple ways to install packages.

### 🖆 Install a Package

```bash
npm install express
```

The shorter form is:

```bash
npm i express
```

This normally:

* Downloads the package.
* Resolves its dependencies.
* Installs the package into `node_modules`.
* Updates `package.json`.
* Updates `package-lock.json`.

### 🖆 Install a Specific Version

```bash
npm install express@5.1.0
```

This requests a specific release.

The exact version declaration saved in `package.json` depends on the command options and NPM configuration.

To request an exact version declaration:

```bash
npm install --save-exact express@5.1.0
```

### 🖆 Install Multiple Packages

```bash
npm install express cors dotenv
```

Install multiple development dependencies:

```bash
npm install --save-dev eslint prettier vitest
```

### 🖆 Install a Package Globally

```bash
npm install --global typescript
```

The global installation is useful for command-line tools that should be available outside a particular project.

Check globally installed packages:

```bash
npm list --global --depth=0
```

Global installation is generally unnecessary for application runtime dependencies and project-specific build tools.

# 🗁 Package Installation Locations

NPM installs packages in different locations depending on the installation scope.

### 🖆 Local Installation

```bash
npm install express
```

Directory structure:

```text
my-project/
├── node_modules/
│   └── express/
├── package.json
└── package-lock.json
```

Local dependencies are available to the current project.

### 🖆 Global Installation

```bash
npm install --global typescript
```

Inspect the global installation directory:

```bash
npm root --global
```

Find the global executable directory:

```bash
npm bin --global
```

The `npm bin` command is not available in every modern NPM version. If it is unavailable, inspect the configured prefix:

```bash
npm prefix --global
```

On many systems, global executables are placed in a `bin` directory beneath the global prefix. Windows uses a different executable layout.

# 🗁 Understanding node_modules

`node_modules` is the directory where NPM installs project dependencies.

It can contain:

* Direct dependencies.
* Transitive dependencies.
* Nested dependency copies.
* Executable links.
* Package metadata.

Example:

```text
node_modules/
├── express/
├── cors/
├── dotenv/
├── body-parser/
├── cookie/
└── ...
```

The actual directory structure depends on dependency versions, compatibility, and NPM's dependency deduplication.

### 🖆 Direct Dependencies

A direct dependency is explicitly declared by the project.

Example:

```json
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

### 🖆 Transitive Dependencies

A transitive dependency is installed because another dependency requires it.

For example:

```text
my-project
└── express
    ├── body-parser
    ├── cookie
    └── send
```

Your application may directly depend only on Express, but NPM also installs the packages required by Express.

### 🖆 Inspect Installed Packages

List top-level dependencies:

```bash
npm list --depth=0
```

List the full dependency tree:

```bash
npm list
```

Inspect a particular package:

```bash
npm list express
```

Find why a package is installed:

```bash
npm explain body-parser
```

Display the dependency tree in JSON:

```bash
npm list --json
```

# 🗁 Using Installed Packages

After installation, packages can be imported into application code.

### 🖆 CommonJS

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
  res.send("Hello from Express");
});

app.listen(3000);
```

### 🖆 ECMAScript Modules

```javascript
import express from "express";

const app = express();

app.get("/", (req, res) => {
  res.send("Hello from Express");
});

app.listen(3000);
```

The module syntax must match the package and runtime configuration.

# 🗁 Package Version Selection

NPM uses Semantic Versioning to describe package releases.

A version has three main components:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
5.1.0
```

Version ranges determine which package releases can satisfy a dependency declaration.

| Declaration | Meaning |
|---|---|
| `5.1.0` | Exact version |
| `^5.1.0` | Compatible updates below version 6.0.0 |
| `~5.1.0` | Compatible patch updates below version 5.2.0 |
| `>=5.1.0` | Version 5.1.0 or newer |
| `5.x` | Compatible releases in major version 5 |
| `*` | Any version |

For versions greater than or equal to `1.0.0`, the caret range generally permits compatible minor and patch updates without changing the major version.

Caret behavior has special rules for `0.x` versions.

For example:

```text
^0.2.3
```

does not permit an update to `0.3.0`.

A tilde range generally permits patch updates within the same minor version.

# 🗁 Installing Different Package Versions

Install the latest version satisfying the default tag:

```bash
npm install express
```

Install an exact version:

```bash
npm install express@5.1.0
```

Install a prerelease version:

```bash
npm install express@next
```

Install a package version using a tag:

```bash
npm install some-package@beta
```

Install a package without saving it to `package.json`:

```bash
npm install some-package --no-save
```

Use `--no-save` when a dependency is needed temporarily and should not be added to the manifest.

# 🗁 Updating Packages

NPM can update installed dependencies according to the version ranges declared in `package.json`.

Check outdated packages:

```bash
npm outdated
```

Update packages within their declared ranges:

```bash
npm update
```

Update a specific package:

```bash
npm update express
```

Install a newer package version and update its manifest declaration:

```bash
npm install express@latest
```

Update a package to a particular version:

```bash
npm install express@5.1.0
```

Inspect the installed version:

```bash
npm list express
```

Updating dependencies should be followed by application testing because even compatible updates can expose bugs or behavioral differences.

# 🗁 Removing Packages

Remove a local package:

```bash
npm uninstall express
```

Remove a development dependency:

```bash
npm uninstall eslint
```

Remove a globally installed package:

```bash
npm uninstall --global typescript
```

NPM updates the manifest and lockfile when removing declared dependencies.

# 🗁 Installing Packages from Different Sources

NPM can install packages from sources other than the public registry.

### 🖆 Install from a Git Repository

```bash
npm install github:user/repository
```

Install from a specific Git branch:

```bash
npm install github:user/repository#main
```

Install from a Git commit:

```bash
npm install github:user/repository#COMMIT_HASH
```

A Git dependency may require NPM to prepare or build the package during installation, depending on its configuration.

### 🖆 Install from a Local Directory

```bash
npm install ../shared-library
```

This installs the package from the specified local directory.

For active local development, workspaces or `npm link` may be more appropriate.

### 🖆 Install from a Tarball

```bash
npm install ./my-package-1.0.0.tgz
```

A package archive can be created using:

```bash
npm pack
```

### 🖆 Install from a Custom Registry

```bash
npm install my-package --registry=https://npm.example.com/
```

This is useful for private package registries and company-managed repositories.

# 🗁 NPM Package Cache

NPM maintains a local cache to reduce repeated downloads and improve installation performance.

Inspect cache information:

```bash
npm cache
```

Verify cache integrity:

```bash
npm cache verify
```

Display the cache directory:

```bash
npm config get cache
```

NPM's cache is designed to be self-healing. Manual cache deletion should not be the first troubleshooting step.

If necessary, remove the cache:

```bash
npm cache clean --force
```

Use this only when verification and normal troubleshooting do not resolve a specific cache problem.

# 🗁 Package Linking with npm link

`npm link` creates symbolic links that allow a package to be developed locally and consumed by another project without publishing it.

Suppose you have:

```text
workspace/
├── my-library/
│   └── package.json
└── my-app/
    └── package.json
```

In the library directory:

```bash
cd workspace/my-library
npm link
```

This registers the local package as a globally linked package.

In the application directory:

```bash
cd ../my-app
npm link my-library
```

The application can now resolve the linked package.

Check the linked package:

```bash
npm list my-library
```

Remove the link from the application:

```bash
npm unlink my-library
```

Remove the global link:

```bash
cd ../my-library
npm unlink
```

`npm link` is useful for local package development, but NPM workspaces often provide a more maintainable solution for repositories containing multiple related packages.

# 🗁 Installing Packages with npm ci

`npm ci` is designed for clean and reproducible installations, particularly in CI/CD environments.

Run:

```bash
npm ci
```

Important characteristics:

* Requires a `package-lock.json` or supported shrinkwrap file.
* Removes the existing `node_modules` directory before installation.
* Installs the dependency tree from the lockfile.
* Does not update the package manifest or lockfile.
* Fails if the manifest and lockfile are inconsistent.

Use `npm install` when changing dependencies and updating the lockfile.

Use `npm ci` when installing an already-defined dependency tree.

# 🗁 Dependency Resolution Workflow

The following diagram shows how NPM handles a typical package installation.

```mermaid
flowchart TD
    A["Run npm install package-name"] --> B["Read package.json"]
    B --> C["Check configured registry"]
    C --> D["Resolve package version"]
    D --> E["Resolve transitive dependencies"]
    E --> F["Check local package cache"]
    F --> G["Download missing package data"]
    G --> H["Install packages in node_modules"]
    H --> I["Update package.json"]
    I --> J["Update package-lock.json"]
    J --> K["Package ready for use"]
```

# 🗁 Practical Example: Build a Small Express Application

Create a project:

```bash
mkdir package-demo
cd package-demo
npm init -y
```

Configure ESM:

```bash
npm pkg set type="module"
```

Install Express:

```bash
npm install express
```

Create the application directory:

```bash
mkdir src
```

Create `src/index.js`:

```javascript
import express from "express";

const app = express();

app.get("/", (req, res) => {
  res.json({
    message: "Hello from NPM package demo",
    status: "success"
  });
});

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

Add the start script:

```bash
npm pkg set scripts.start="node src/index.js"
```

Start the application:

```bash
npm start
```

Test the endpoint:

```bash
curl http://localhost:3000
```

Expected response:

```json
{
  "message": "Hello from NPM package demo",
  "status": "success"
}
```

Inspect installed dependencies:

```bash
npm list --depth=0
```

# 🗁 Troubleshooting

### 🖆 Package Not Found

**Problem:**

```text
npm error code E404
npm error 404 Not Found
```

**Possible causes:**

* Incorrect package name.
* Package does not exist in the configured registry.
* Private package access is unavailable.
* Incorrect registry configuration.

**Solution:**

Inspect the package name and registry:

```bash
npm config get registry
npm view package-name
```

For a private package, verify registry authentication and access permissions.

### 🖆 Dependency Conflict

**Problem:**

```text
npm error ERESOLVE unable to resolve dependency tree
```

**Possible causes:**

* Incompatible peer dependency requirements.
* Conflicting package versions.
* An outdated package with restrictive dependency metadata.

**Solution:**

Inspect the dependency requirements:

```bash
npm view package-name peerDependencies
npm explain package-name
```

Choose compatible package versions and review the dependency tree.

Avoid immediately using:

```bash
npm install --legacy-peer-deps
```

This bypasses normal peer dependency resolution and can hide compatibility problems.

### 🖆 Module Not Found

**Problem:**

```text
Error [ERR_MODULE_NOT_FOUND]
```

**Possible causes:**

* Package is not installed.
* Incorrect import name.
* Missing package entry point.
* Incorrect package export configuration.

**Solution:**

Verify installation:

```bash
npm list package-name
```

Inspect package metadata:

```bash
npm view package-name exports
```

Check the import statement and the package's documented public API.

### 🖆 Permission Errors

**Problem:**

```text
EACCES: permission denied
```

**Possible causes:**

* Incorrect ownership of NPM directories.
* Restricted global installation directory.
* System-level permission conflicts.

**Solution:**

Inspect the global prefix:

```bash
npm config get prefix
```

For development environments, consider using a Node.js version manager rather than repeatedly running global NPM commands with elevated privileges.

### 🖆 Slow Package Installation

**Possible causes:**

* Slow network connection.
* Registry connectivity problems.
* Large dependency trees.
* Packages requiring native compilation.
* Cache or proxy configuration issues.

**Useful commands:**

```bash
npm ping
npm config get registry
npm cache verify
npm install --verbose
```

# 🗁 Best Practices

* Prefer local installation for project dependencies.
* Install global packages mainly for standalone command-line tools.
* Use exact versions when strict dependency pinning is required.
* Commit `package-lock.json` for reproducible application installations.
* Use `npm ci` in automated build environments.
* Inspect package metadata before introducing dependencies.
* Avoid unnecessary dependencies.
* Check package maintenance and compatibility.
* Use `npm explain` to understand transitive dependencies.
* Avoid installing packages from untrusted sources.
* Prefer workspaces for related packages in a monorepo.
* Test applications after dependency updates.
* Keep private registry credentials outside source-controlled files.

# 🗁 Practice Exercises

**Exercise 1: Discover Packages**

Use NPM to:

* Search for Express.
* Inspect its description.
* Display its latest version.
* Inspect its dependencies.
* Display its supported Node.js versions.

**Exercise 2: Install Packages**

Create a new project and install:

* Express as a runtime dependency.
* Nodemon as a development dependency.

Inspect the resulting manifest and dependency tree.

**Exercise 3: Explore Package Versions**

Install a package using:

* The latest tag.
* An exact version.
* A compatible caret range.
* A prerelease tag.

Compare the resulting dependency declarations.

**Exercise 4: Inspect Dependencies**

Run:

```bash
npm list --depth=0
npm list
npm outdated
npm explain express
```

Understand the difference between direct and transitive dependencies.

**Exercise 5: Local Package Linking**

Create a simple local library and connect it to another project using `npm link`.

Import the library and test its functionality.

**Exercise 6: Reproducible Installation**

Delete `node_modules` and run:

```bash
npm ci
```

Compare its behavior with:

```bash
npm install
```

**Exercise 7: Package Sources**

Install a package from:

* The NPM registry.
* A local directory.
* A Git repository.
* A local `.tgz` archive.

Compare the resulting dependency configuration.

# 🗁 Summary

NPM packages provide reusable functionality for JavaScript and Node.js applications.

You should now understand:

* What NPM packages are.
* How the NPM registry works.
* Package names and scopes.
* Package discovery and metadata inspection.
* Local and global installation.
* Direct and transitive dependencies.
* Version ranges and package updates.
* Installing packages from different sources.
* Package linking and caching.
* Reproducible installation with `npm ci`.

These concepts form the foundation for managing project dependencies and building applications with the NPM ecosystem.
