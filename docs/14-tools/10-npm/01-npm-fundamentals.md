# NPM Fundamentals

NPM (Node Package Manager) is the standard package management tool used in the Node.js ecosystem. It allows developers to install, update, remove, configure, and publish JavaScript packages.

NPM also provides project management capabilities through `package.json`, dependency locking through `package-lock.json`, and automation through package scripts.

Understanding NPM fundamentals is essential for working with modern JavaScript applications, including frontend frameworks, backend services, command-line tools, and reusable libraries.

# 🗁 What Is NPM?

NPM refers to three related concepts:

1. **NPM CLI:** The command-line tool used to manage packages and projects.
2. **NPM Registry:** An online repository containing JavaScript packages.
3. **NPM Ecosystem:** The broader collection of packages, tools, workflows, and conventions built around NPM.

Check the installed versions:

```bash
node --version
npm --version
```

Example output:

```text
v22.14.0
10.9.2
```

Actual versions depend on the installed Node.js distribution.

# 🗁 How NPM Works

NPM connects a local project with the package registry and manages the dependencies required by that project.

When you install a package, NPM generally performs these operations:

1. Reads the project's `package.json`.
2. Determines the requested package and version.
3. Resolves the package's dependencies.
4. Downloads package data from the configured registry or cache.
5. Installs packages into `node_modules`.
6. Updates dependency metadata and the lockfile when appropriate.

```mermaid
flowchart TD
    A["Developer Runs npm install"] --> B["NPM CLI"]
    B --> C["Read package.json"]
    C --> D["Resolve Dependencies"]
    D --> E["Check Cache"]
    E -->|Available| G["Install Packages"]
    E -->|Not Available| F["Download from Registry"]
    F --> G
    G --> H["Update package-lock.json"]
    H --> I["Project Ready"]
```

# 🗁 NPM Registry

The NPM Registry hosts packages that developers can install and publish.

Official website:

<https://www.npmjs.com/>

The default public registry endpoint is:

```text
https://registry.npmjs.org/
```

Search for packages:

```bash
npm search express
```

View package metadata:

```bash
npm view express
```

Display a package's latest version:

```bash
npm view express version
```

Display available versions:

```bash
npm view express versions
```

Display package dependencies:

```bash
npm view express dependencies
```

Display package description:

```bash
npm view express description
```

Display the package repository:

```bash
npm view express repository
```

# 🗁 NPM Package Structure

A package is a directory containing application code and a `package.json` manifest.

A simple package structure:

```text
my-package/
├── index.js
├── package.json
└── README.md
```

A more complete package may contain:

```text
my-package/
├── src/
│   └── index.js
├── dist/
│   └── index.js
├── test/
│   └── index.test.js
├── types/
│   └── index.d.ts
├── package.json
├── package-lock.json
├── README.md
└── LICENSE
```

Not every package requires all these files. The package's entry points, exports, scripts, and included files are determined by its metadata and build process.

# 🗁 Project Initialization

Create a new project directory:

```bash
mkdir npm-demo
cd npm-demo
```

Initialize an NPM project:

```bash
npm init
```

NPM asks questions about the project, including:

* Package name.
* Version.
* Description.
* Entry point.
* Test command.
* Git repository.
* Keywords.
* Author.
* License.

After completing the prompts, NPM creates `package.json`.

**Initialize without interactive prompts:**

```bash
npm init -y
```

This generates a default `package.json` using the directory name and default metadata.

# 🗁 Understanding package.json

The `package.json` file is the primary manifest for an NPM project.

Example:

```json
{
  "name": "npm-demo",
  "version": "1.0.0",
  "description": "An example NPM project",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "keywords": [
    "node",
    "npm",
    "javascript"
  ],
  "author": "Developer",
  "license": "MIT"
}
```

Important properties:

| Property | Purpose |
|---|---|
| `name` | Package name |
| `version` | Package version |
| `description` | Short package description |
| `main` | Traditional package entry point |
| `type` | Determines JavaScript module interpretation |
| `scripts` | Defines executable project commands |
| `dependencies` | Runtime dependencies |
| `devDependencies` | Development dependencies |
| `peerDependencies` | Dependencies expected from consumers |
| `optionalDependencies` | Optional dependencies |
| `engines` | Declares supported runtime versions |
| `license` | Package license |
| `repository` | Source repository information |
| `exports` | Defines package entry points and accessible subpaths |

The `main` property is not the only way to define package entry points. Modern packages commonly use `exports` and may use `module` or other ecosystem-specific metadata.

# 🗁 Installing Packages

Install a package:

```bash
npm install express
```

Short form:

```bash
npm i express
```

NPM normally adds the package to `dependencies` and installs it in `node_modules`.

Install multiple packages:

```bash
npm install express cors dotenv
```

Install a development dependency:

```bash
npm install --save-dev nodemon
```

Short form:

```bash
npm i -D nodemon
```

Install a package globally:

```bash
npm install --global typescript
```

Short form:

```bash
npm i -g typescript
```

Global installation is generally intended for command-line tools. Application libraries should normally be installed locally.

# 🗁 Understanding node_modules

The `node_modules` directory stores the packages installed for a project.

Example:

```text
npm-demo/
├── node_modules/
│   ├── express/
│   ├── accepts/
│   ├── body-parser/
│   └── ...
├── package.json
└── package-lock.json
```

NPM automatically installs the transitive dependencies required by packages.

For example:

```text
npm-demo
└── express
    ├── accepts
    ├── body-parser
    ├── content-disposition
    └── other dependencies
```

The actual dependency layout depends on the package versions and NPM's dependency deduplication and installation strategy.

Inspect installed packages:

```bash
npm ls
```

Inspect only top-level dependencies:

```bash
npm ls --depth=0
```

# 🗁 Understanding package-lock.json

The `package-lock.json` file records the resolved dependency tree for an NPM project.

It helps different environments install consistent package versions.

Example:

```json
{
  "name": "npm-demo",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "npm-demo",
      "version": "1.0.0",
      "dependencies": {
        "express": "^5.1.0"
      }
    },
    "node_modules/express": {
      "version": "5.1.0",
      "resolved": "https://registry.npmjs.org/express/-/express-5.1.0.tgz"
    }
  }
}
```

This is an illustrative excerpt, not a complete lockfile.

Important characteristics:

* Records exact resolved package versions.
* Stores package integrity information.
* Records dependency relationships.
* Supports reproducible installations.
* Should normally be committed to version control for applications.

Do not manually edit the lockfile unless you have a specific reason and understand its structure.

# 🗁 Semantic Versioning

NPM packages commonly use Semantic Versioning (SemVer).

The standard format is:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.5.3
```

| Component | Meaning |
|---|---|
| MAJOR | Incompatible API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Examples:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

A major version change may introduce breaking changes, while minor and patch releases are intended to preserve compatibility under SemVer.

# 🗁 Version Range Operators

NPM supports version ranges to control which package versions are acceptable.

| Operator | Example | Meaning |
|---|---|---|
| Exact | `1.2.3` | Only version 1.2.3 |
| Caret | `^1.2.3` | Compatible versions below 2.0.0 |
| Tilde | `~1.2.3` | Versions from 1.2.3 up to, but not including, 1.3.0 |
| Greater than | `>1.2.3` | Versions greater than 1.2.3 |
| Greater than or equal | `>=1.2.3` | Versions at least 1.2.3 |
| Less than | `<2.0.0` | Versions below 2.0.0 |
| Range | `>=1.0.0 <2.0.0` | Versions within the specified range |

Caret behavior depends on the major version and SemVer's special handling of zero-major releases.

Examples:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "axios": "~1.7.0",
    "lodash": "4.17.21"
  }
}
```

# 🗁 NPM Installation Commands

Install dependencies declared in `package.json`:

```bash
npm install
```

Install dependencies using the existing lockfile in a clean, reproducible environment:

```bash
npm ci
```

Important differences:

| Command | Behavior |
|---|---|
| `npm install` | Installs dependencies and may update the lockfile |
| `npm ci` | Performs a clean installation based on the lockfile |
| `npm update` | Updates dependencies within their allowed version ranges |
| `npm outdated` | Reports dependencies with newer versions available |

`npm ci` removes the existing `node_modules` directory before installing. It requires a compatible lockfile and does not rewrite the lockfile.

# 🗁 NPM Package Information

Inspect a locally installed package:

```bash
npm ls express
```

View package metadata from the registry:

```bash
npm view express
```

View package version:

```bash
npm view express version
```

View package dependencies:

```bash
npm view express dependencies
```

View package maintainers:

```bash
npm view express maintainers
```

View package publication history:

```bash
npm view express time
```

# 🗁 NPM Scripts

NPM scripts automate common project tasks.

Example `package.json`:

```json
{
  "name": "npm-demo",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js",
    "test": "node --test"
  }
}
```

Execute a script:

```bash
npm run dev
```

Run the start script:

```bash
npm start
```

Run the test script:

```bash
npm test
```

The `start`, `test`, and other specially recognized script names can be executed without explicitly writing `run`.

List available scripts:

```bash
npm run
```

# 🗁 NPM Environment and Configuration

NPM supports configuration through command-line arguments, environment variables, and configuration files.

View the registry:

```bash
npm config get registry
```

View the cache directory:

```bash
npm config get cache
```

Set the registry:

```bash
npm config set registry https://registry.npmjs.org/
```

View configuration:

```bash
npm config list
```

NPM configuration files may exist at project, user, and global levels.

A project-level `.npmrc` file can define settings specific to a project.

Example:

```ini
registry=https://registry.npmjs.org/
save-exact=false
```

Do not commit authentication tokens or other secrets in a project `.npmrc` file.

# 🗁 NPM Cache Fundamentals

NPM uses a cache to store downloaded package data and metadata.

Check the cache location:

```bash
npm config get cache
```

Verify cache integrity:

```bash
npm cache verify
```

NPM's cache is designed to be self-healing. Removing it should not be the first response to every installation problem.

# 🗁 NPM Global and Local Paths

Display the global installation prefix:

```bash
npm prefix -g
```

Display the global package directory:

```bash
npm root -g
```

Display the local package directory:

```bash
npm root
```

Display the NPM executable location:

```bash
command -v npm
```

Display the Node.js executable location:

```bash
command -v node
```

The actual paths depend on how Node.js and NPM were installed.

# 🗁 NPM Package Lifecycle

NPM supports lifecycle scripts that run during package operations.

Common lifecycle events include:

* `preinstall`
* `install`
* `postinstall`
* `prepare`
* `prepublishOnly`
* `prepack`
* `postpack`
* `prepublish`
* `publish`
* `postpublish`

For example, a package can define:

```json
{
  "scripts": {
    "prepack": "npm run build",
    "prepare": "npm run build",
    "prepublishOnly": "npm test"
  }
}
```

Lifecycle behavior depends on the command and event. Avoid assuming that every lifecycle script runs during every installation or publishing operation.

Be cautious when installing third-party packages because lifecycle scripts can execute code on your machine.

# 🗁 NPM and Git

NPM projects are usually managed with Git.

A typical `.gitignore` file:

```gitignore
node_modules/
dist/
coverage/
.env
```

Track these files for most applications:

```text
package.json
package-lock.json
.gitignore
README.md
src/
```

The `node_modules` directory is normally generated during installation and should not be committed.

# 🗁 NPM Troubleshooting Fundamentals

**Check Node.js and NPM versions:**

```bash
node --version
npm --version
```

**Check the registry:**

```bash
npm config get registry
```

**Verify the cache:**

```bash
npm cache verify
```

**Inspect installed dependencies:**

```bash
npm ls
```

**Check outdated packages:**

```bash
npm outdated
```

**Inspect dependency problems:**

```bash
npm explain express
```

**Check NPM command help:**

```bash
npm help
```

# 🗁 Practical Exercise

Create a small NPM project and complete the following tasks.

**Initialize a project:**

```bash
mkdir npm-fundamentals
cd npm-fundamentals
npm init -y
```

**Install Express:**

```bash
npm install express
```

**Install Nodemon as a development dependency:**

```bash
npm install --save-dev nodemon
```

**Inspect installed packages:**

```bash
npm ls --depth=0
```

**Inspect the project structure:**

```bash
ls -la
```

**Inspect the package metadata:**

```bash
cat package.json
```

**Inspect the lockfile:**

```bash
head -n 30 package-lock.json
```

**Verify the NPM cache:**

```bash
npm cache verify
```

**Check for outdated dependencies:**

```bash
npm outdated
```

# 🗁 Summary

NPM fundamentals provide the foundation for managing JavaScript projects.

| Concept | Purpose |
|---|---|
| NPM CLI | Executes package-management commands |
| NPM Registry | Stores and distributes packages |
| `package.json` | Defines project metadata and dependencies |
| `package-lock.json` | Records resolved dependency versions |
| `node_modules` | Stores installed packages |
| Semantic Versioning | Defines package version conventions |
| NPM Scripts | Automates development workflows |
| NPM Configuration | Controls package-manager behavior |
| NPM Cache | Stores reusable package data |
| Lifecycle Scripts | Automates package-related operations |

Understanding these concepts makes it easier to manage dependencies, maintain consistent development environments, and build reliable Node.js applications.
