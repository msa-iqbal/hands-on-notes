# Publishing NPM Packages

Publishing npm packages allows developers to distribute reusable JavaScript and TypeScript libraries through the npm registry.

Once published, other developers can install packages using npm and integrate them into their applications.

This guide covers package preparation, configuration, versioning, authentication, publishing, updating, deprecating, and maintaining npm packages.

# 🗁 What Is an NPM Package?

An npm package is a collection of files distributed through a package registry.

A package can contain:

* JavaScript modules.
* TypeScript declarations.
* Reusable functions and utilities.
* Framework components.
* CLI applications.
* Configuration files.
* Documentation and examples.

Packages can be public or private.

Examples of popular npm packages include:

* <Entity value="Express" category="software" disambig="Node.js web application framework"/>.
* <Entity value="React" category="software" disambig="JavaScript UI library"/>.
* <Entity value="Lodash" category="software" disambig="JavaScript utility library"/>.
* <Entity value="Axios" category="software" disambig="JavaScript HTTP client"/>.

# 🗁 Understanding the NPM Registry

The npm registry is a package distribution service that stores package metadata and downloadable package archives.

<text color="secondary" size="sm">Official registry: https://registry.npmjs.org/</text>

The publishing workflow:

```mermaid
flowchart TD
    A["Develop package"] --> B["Configure package.json"]
    B --> C["Build and test"]
    C --> D["Prepare package contents"]
    D --> E["Authenticate with npm"]
    E --> F["Publish package"]
    F --> G["Package available in registry"]
    G --> H["Users install package"]
```

# 🗁 Preparing a Package

Create a project directory:

```bash
mkdir my-package
cd my-package
```

Initialize npm:

```bash
npm init
```

Or generate a default `package.json`:

```bash
npm init -y
```

Example project structure:

```text
my-package/
├── package.json
├── README.md
├── LICENSE
├── .gitignore
├── src/
│   └── index.js
└── test/
    └── index.test.js
```

Each file has a specific purpose:

| File | Purpose |
|---|---|
| `package.json` | Package metadata and configuration |
| `README.md` | Installation and usage documentation |
| `LICENSE` | Defines usage and distribution rights |
| `.gitignore` | Excludes files from Git |
| `src/` | Package source code |
| `test/` | Automated tests |

# 🗁 Configuring package.json

A package's `package.json` contains metadata required for publishing and consumption.

Example:

```json
{
  "name": "my-awesome-utils",
  "version": "1.0.0",
  "description": "A collection of useful JavaScript utilities",
  "main": "./src/index.js",
  "exports": {
    ".": "./src/index.js"
  },
  "type": "module",
  "files": [
    "src",
    "README.md",
    "LICENSE"
  ],
  "keywords": [
    "javascript",
    "utilities",
    "helpers"
  ],
  "author": "Developer Name",
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/example/my-awesome-utils.git"
  },
  "bugs": {
    "url": "https://github.com/example/my-awesome-utils/issues"
  },
  "homepage": "https://github.com/example/my-awesome-utils#readme"
}
```

Important properties:

| Property | Description |
|---|---|
| `name` | Unique package identifier |
| `version` | Current package version |
| `description` | Short package description |
| `main` | Traditional package entry point |
| `exports` | Defines public package entry points |
| `type` | Determines JavaScript module interpretation |
| `files` | Controls which files are included |
| `keywords` | Helps users discover the package |
| `author` | Package author information |
| `license` | Package license |
| `repository` | Source repository location |
| `bugs` | Issue tracker location |
| `homepage` | Project documentation or homepage |

The package name must be available in the registry and follow npm's naming rules.

# 🗁 Choosing a Package Name

Package names should be:

* Unique.
* Descriptive.
* Easy to remember.
* Appropriate for the package's purpose.
* Free of misleading brand references.

Check whether a package name is already registered:

```bash
npm view my-awesome-utils
```

If the package does not exist, npm may report that it cannot find the package.

This check is useful but does not reserve the name. Another publisher may claim it before your publication.

# 🗁 Scoped Packages

Scoped packages belong to a named npm account or organization.

Example:

```text
@mycompany/utils
@mycompany/ui
@mycompany/config
```

Create a scoped package:

```bash
npm init --scope=@mycompany
```

Or configure the name manually:

```json
{
  "name": "@mycompany/utils",
  "version": "1.0.0"
}
```

Scoped packages are useful for:

* Organization-owned packages.
* Private internal libraries.
* Grouping related packages.
* Avoiding collisions with existing package names.

Public scoped packages must be published with public access:

```bash
npm publish --access public
```

Scoped packages are private by default unless their access is configured otherwise.

# 🗁 Creating Package Source Code

Create `src/index.js`:

```javascript
export function sum(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export function multiply(a, b) {
  return a * b;
}
```

The package exposes three reusable functions.

Create `test/index.test.js`:

```javascript
import test from "node:test";
import assert from "node:assert/strict";

import {
  sum,
  subtract,
  multiply
} from "../src/index.js";

test("sum adds two numbers", () => {
  assert.equal(sum(5, 3), 8);
});

test("subtract subtracts two numbers", () => {
  assert.equal(subtract(5, 3), 2);
});

test("multiply multiplies two numbers", () => {
  assert.equal(multiply(5, 3), 15);
});
```

Configure scripts:

```json
{
  "scripts": {
    "test": "node --test"
  }
}
```

Run:

```bash
npm test
```

Test the package before publishing it.

# 🗁 Configuring Package Entry Points

Package entry points determine which files consumers can import.

**Using main**

```json
{
  "main": "./src/index.js"
}
```

The `main` property provides the traditional package entry point.

**Using exports**

```json
{
  "exports": {
    ".": "./src/index.js"
  }
}
```

The `exports` field defines the public import interface.

Example:

```javascript
import { sum } from "my-awesome-utils";
```

You can expose multiple subpaths:

```json
{
  "exports": {
    ".": "./src/index.js",
    "./math": "./src/math.js",
    "./string": "./src/string.js"
  }
}
```

Consumers can then import:

```javascript
import { sum } from "my-awesome-utils";
import { formatNumber } from "my-awesome-utils/math";
```

When `exports` is present, undeclared package subpaths are generally inaccessible through normal package resolution.

# 🗁 Supporting CommonJS and ESM

JavaScript packages may support CommonJS, ECMAScript Modules, or both.

**ESM package**

```json
{
  "type": "module",
  "main": "./index.js",
  "exports": {
    ".": "./index.js"
  }
}
```

Source:

```javascript
export function greet(name) {
  return `Hello, ${name}`;
}
```

Import:

```javascript
import { greet } from "my-package";
```

**CommonJS package**

```json
{
  "main": "./index.cjs",
  "exports": {
    ".": "./index.cjs"
  }
}
```

Source:

```javascript
function greet(name) {
  return `Hello, ${name}`;
}

module.exports = { greet };
```

Import:

```javascript
const { greet } = require("my-package");
```

**Supporting both formats**

A package can expose separate entry points:

```json
{
  "name": "my-package",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  }
}
```

The corresponding files must exist in the published package.

# 🗁 Configuring TypeScript Packages

TypeScript libraries should distribute declaration files when consumers need static type information.

Example structure:

```text
my-typescript-package/
├── package.json
├── tsconfig.json
├── src/
│   └── index.ts
└── dist/
    ├── index.js
    └── index.d.ts
```

Example source:

```typescript
export function sum(a: number, b: number): number {
  return a + b;
}
```

Example configuration:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "declaration": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true
  },
  "include": ["src"]
}
```

Package configuration:

```json
{
  "name": "my-typescript-package",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "files": [
    "dist"
  ],
  "scripts": {
    "build": "tsc",
    "prepare": "npm run build"
  }
}
```

The `prepare` script builds the package in supported local and publishing contexts.

# 🗁 Controlling Published Files

Not every project file should be distributed.

The `files` property controls which files are included in the published package.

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

This includes the distribution directory and selected documentation files.

Npm also applies default inclusion and exclusion rules. Some files, such as `package.json`, README files, and license files, are handled specially.

A `.npmignore` file can exclude files from the package archive.

Example:

```text
tests/
coverage/
.env
*.log
```

Important:

* `.npmignore` controls package contents, not Git tracking.
* `.gitignore` is used as the fallback exclusion list when `.npmignore` is absent.
* A `files` allowlist is often easier to maintain for libraries.
* Always inspect the final package before publishing.

# 🗁 Inspecting Package Contents

Use `npm pack --dry-run` to inspect what would be included without creating a tarball.

```bash
npm pack --dry-run
```

The output lists the package contents and reports package size information.

Create a package archive:

```bash
npm pack
```

This produces a `.tgz` file in the current directory.

Example:

```text
my-awesome-utils-1.0.0.tgz
```

Inspect the archive:

```bash
tar -tzf my-awesome-utils-1.0.0.tgz
```

Test the package archive locally:

```bash
mkdir package-test
cd package-test
npm init -y
npm install ../my-awesome-utils/my-awesome-utils-1.0.0.tgz
```

This helps identify missing files, incorrect entry points, and packaging problems before publication.

# 🗁 Creating a README

A useful package README should explain:

* What the package does.
* Installation instructions.
* Requirements.
* Basic usage.
* Available APIs.
* Configuration options.
* Examples.
* Error handling.
* License information.

Example:

```markdown
# My Awesome Utils

A small collection of JavaScript utilities.

## Installation

npm install my-awesome-utils

## Usage

import { sum } from "my-awesome-utils";

console.log(sum(5, 3));

## API

### sum(a, b)

Returns the sum of two numbers.

## License

MIT
```

Good documentation makes a package easier to evaluate and adopt.

# 🗁 Creating a LICENSE File

A license defines the legal conditions under which others may use and distribute your package.

Common choices include:

| License | General characteristics |
|---|---|
| MIT | Permissive license with attribution and warranty disclaimer requirements |
| Apache-2.0 | Permissive license with explicit patent provisions |
| BSD-3-Clause | Permissive license with attribution and non-endorsement conditions |
| GPL-3.0 | Copyleft license with source-sharing requirements for covered distribution |
| ISC | Short permissive license |

For example, a package using the MIT license should include a corresponding `LICENSE` file and:

```json
{
  "license": "MIT"
}
```

Choose a license based on the project's intended distribution and legal requirements.

# 🗁 Configuring .npmignore

A `.npmignore` file excludes unwanted files from the package archive.

Example:

```text
.env
.env.*
coverage/
tests/
*.log
.vscode/
```

Never publish private configuration files or credentials.

When using a `files` allowlist, review the resulting archive rather than assuming every exclusion behaves as expected.

# 🗁 Authenticating with NPM

Before publishing, authenticate with an npm account.

Create an account:

<text color="secondary" size="sm">https://www.npmjs.com/signup</text>

Log in from the terminal:

```bash
npm login
```

Npm may open a browser-based authentication flow.

Verify the authenticated account:

```bash
npm whoami
```

If authentication is successful, npm displays the account username.

Modern npm accounts may require two-factor authentication or other account security verification when publishing.

For automated publishing, use an appropriately scoped trusted publishing configuration or a protected access token.

Never commit authentication tokens to source control.

# 🗁 Configuring Two-Factor Authentication

Two-factor authentication adds an additional verification step to account-sensitive operations.

Npm supports account and publishing security settings.

Review account security settings:

<text color="secondary" size="sm">https://www.npmjs.com/settings</text>

Depending on account configuration, publishing may require:

* A one-time password.
* An authenticator application.
* A security key.
* An approved publishing workflow.

When publishing from automation, use trusted publishing where supported or a securely stored token with the minimum required permissions.

# 🗁 Publishing a Public Package

Before publishing, verify:

* Package name availability.
* Package version.
* README documentation.
* License information.
* Package entry points.
* Build output.
* Tests.
* Published file contents.
* Registry authentication.

Inspect the package:

```bash
npm pack --dry-run
```

Publish an unscoped public package:

```bash
npm publish
```

Publish a scoped public package:

```bash
npm publish --access public
```

After successful publication, the package becomes available through the npm registry, subject to registry propagation and access conditions.

# 🗁 Publishing a Private Package

Private packages are useful for internal libraries and organization-specific applications.

Scoped packages can be published privately when the account or organization has the appropriate private package access.

Example:

```json
{
  "name": "@mycompany/internal-utils",
  "version": "1.0.0"
}
```

Publish:

```bash
npm publish
```

Private package availability depends on the package scope, account permissions, and registry configuration.

Consumers with appropriate access can install it:

```bash
npm install @mycompany/internal-utils
```

# 🗁 Publishing a Scoped Public Package

Scoped packages require explicit public access when publishing publicly.

Example:

```json
{
  "name": "@mycompany/public-utils",
  "version": "1.0.0",
  "publishConfig": {
    "access": "public"
  }
}
```

Publish:

```bash
npm publish
```

The `publishConfig` property helps prevent accidentally publishing a scoped package with the wrong access setting.

You can also specify access directly:

```bash
npm publish --access public
```

# 🗁 Versioning NPM Packages

Npm uses Semantic Versioning (SemVer).

Version format:

```text
MAJOR.MINOR.PATCH
```

| Component | Meaning |
|---|---|
| MAJOR | Incompatible API changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible bug fixes |

Examples:

```text
1.0.0
1.0.1
1.1.0
2.0.0
```

**Patch release**

```bash
npm version patch
```

**Minor release**

```bash
npm version minor
```

**Major release**

```bash
npm version major
```

These commands update the package version and can create Git commits and tags, depending on configuration.

Check the current version:

```bash
npm version
```

Or:

```bash
npm pkg get version
```

# 🗁 Publishing a New Package Version

Npm does not allow publishing the same package name and version combination again after publication.

Suppose the published version is:

```text
1.0.0
```

For a bug fix:

```bash
npm version patch
npm publish
```

For new backward-compatible functionality:

```bash
npm version minor
npm publish
```

For breaking changes:

```bash
npm version major
npm publish
```

Version numbers should accurately reflect API compatibility.

# 🗁 NPM Dist Tags

Dist tags provide human-readable labels for published package versions.

Common tags:

| Tag | Typical purpose |
|---|---|
| `latest` | Stable release |
| `next` | Upcoming release |
| `beta` | Beta release |
| `alpha` | Early experimental release |
| `canary` | Frequently updated preview release |

Publish a version using a specific tag:

```bash
npm publish --tag beta
```

Install a tagged version:

```bash
npm install my-awesome-utils@beta
```

Set a dist tag:

```bash
npm dist-tag add my-awesome-utils@1.2.0 next
```

List package tags:

```bash
npm dist-tag ls my-awesome-utils
```

Remove a tag:

```bash
npm dist-tag rm my-awesome-utils beta
```

The `latest` tag is the default installation target when a consumer installs a package without specifying a version or tag.

# 🗁 Managing Published Package Versions

View package information:

```bash
npm view my-awesome-utils
```

View available versions:

```bash
npm view my-awesome-utils versions
```

View the latest version:

```bash
npm view my-awesome-utils version
```

View a specific version:

```bash
npm view my-awesome-utils@1.0.0
```

View package dependencies:

```bash
npm view my-awesome-utils dependencies
```

View package distribution tags:

```bash
npm dist-tag ls my-awesome-utils
```

# 🗁 Deprecating a Package Version

Deprecation communicates that a package version should no longer be used.

Deprecate a specific version:

```bash
npm deprecate my-awesome-utils@1.0.0 "This version contains a known issue. Upgrade to 1.0.1."
```

Deprecate a version range:

```bash
npm deprecate "my-awesome-utils@<1.0.1" "Please upgrade to a newer release."
```

Remove the deprecation message:

```bash
npm deprecate my-awesome-utils@1.0.0 ""
```

Deprecation does not remove the package version. It displays a warning to consumers when they install or inspect the affected version.

# 🗁 Unpublishing Packages

Unpublishing removes a package or version from the registry, subject to npm's policies and restrictions.

Unpublish a specific version:

```bash
npm unpublish my-awesome-utils@1.0.0
```

Unpublish an entire package:

```bash
npm unpublish my-awesome-utils --force
```

Unpublishing is restricted and can have significant consequences for dependent projects.

For many situations, deprecation is preferable because it communicates problems without immediately removing the package from the registry.

Do not use unpublishing as a routine release-management strategy.

# 🗁 Publishing Lifecycle Scripts

Npm supports lifecycle scripts that automate package preparation and validation.

Example:

```json
{
  "scripts": {
    "build": "tsc",
    "test": "node --test",
    "prepublishOnly": "npm test",
    "prepack": "npm run build",
    "prepare": "npm run build"
  }
}
```

Important lifecycle events:

| Event | When it runs |
|---|---|
| `prepare` | In supported local installation, Git dependency, and package preparation contexts |
| `prepublishOnly` | Immediately before `npm publish` |
| `prepack` | Before creating a package tarball |
| `postpack` | After package tarball creation |
| `publish` | During the publishing lifecycle |
| `postpublish` | After publishing |

Use lifecycle scripts carefully. A build should produce the files that the package actually exposes.

Avoid putting unnecessary network operations or destructive commands into automatic lifecycle hooks.

# 🗁 Testing a Package Before Publishing

Testing locally reduces the risk of distributing a broken package.

**Run automated tests**

```bash
npm test
```

**Build the package**

```bash
npm run build
```

**Inspect package contents**

```bash
npm pack --dry-run
```

**Create the package archive**

```bash
npm pack
```

**Install the archive in a test project**

```bash
mkdir package-test
cd package-test
npm init -y
npm install ../my-package/my-package-1.0.0.tgz
```

Test the public API:

```javascript
import { sum } from "my-awesome-utils";

console.log(sum(10, 20));
```

This verifies the package archive rather than relying only on source files in the development directory.

# 🗁 Publishing from a Monorepo

A repository using npm workspaces can contain multiple independently publishable packages.

Example:

```text
monorepo/
├── package.json
├── package-lock.json
├── apps/
│   └── web/
│       └── package.json
└── packages/
    ├── utils/
    │   └── package.json
    └── ui/
        └── package.json
```

Publish a specific workspace:

```bash
npm publish --workspace=@company/utils
```

Publish a scoped workspace publicly:

```bash
npm publish --workspace=@company/utils --access public
```

Before publishing, ensure that:

* The workspace has a valid package name.
* Its version has been updated.
* Its distributable files are available.
* Internal dependencies are published or otherwise resolvable.
* Its package configuration is correct.

Publishing a workspace does not automatically publish all of its dependencies.

# 🗁 Automated Publishing with CI/CD

Continuous Integration and Continuous Deployment workflows can automate package validation and publication.

A typical pipeline:

```mermaid
flowchart TD
    A["Push code to Git"] --> B["Install dependencies"]
    B --> C["Run lint"]
    C --> D["Run tests"]
    D --> E["Build package"]
    E --> F["Inspect package"]
    F --> G["Authenticate"]
    G --> H["Publish to npm"]
    H --> I["Create release"]
```

Example GitHub Actions workflow:

```yaml
name: Publish NPM Package

on:
  release:
    types: [published]

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          registry-url: https://registry.npmjs.org/

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build package
        run: npm run build

      - name: Publish package
        run: npm publish --provenance
```

This example assumes a package configured for npm trusted publishing and a compatible GitHub Actions environment.

For trusted publishing, configure the repository and workflow in npm's package settings. Do not assume that `id-token: write` alone establishes the required trust relationship.

If using a token-based workflow instead, store the token in the CI platform's protected secret store and configure npm authentication securely.

# 🗁 Package Provenance

Package provenance provides verifiable information about where and how a package was built and published.

It helps consumers establish a relationship between a published package and its source repository or build workflow.

Publish with provenance when the publishing environment supports it:

```bash
npm publish --provenance
```

Typical requirements include:

* A supported CI/CD environment.
* Appropriate identity permissions.
* A supported npm publishing configuration.
* A verifiable source repository and build workflow.

Provenance improves supply-chain transparency but does not replace code review, testing, or dependency security checks.

# 🗁 Troubleshooting Publishing Problems

**Package name already exists**

Example:

```text
npm error 403 Forbidden
```

Possible causes:

* Another publisher owns the name.
* The package is outside your publishing permissions.
* The package is private or restricted.

Solutions:

```bash
npm view my-awesome-utils
```

Choose an available name or use an organization scope.

**Authentication error**

Example:

```text
npm error code E401
```

Check authentication:

```bash
npm whoami
```

Log in again:

```bash
npm login
```

Check the configured registry:

```bash
npm config get registry
```

**Version already published**

Example:

```text
You cannot publish over the previously published versions.
```

Update the version:

```bash
npm version patch
npm publish
```

**Scoped package access error**

A scoped package may default to restricted access.

For a public scoped package:

```bash
npm publish --access public
```

Verify that your account has permission to publish under the scope.

**Missing files after installation**

Inspect the package contents:

```bash
npm pack --dry-run
```

Check:

* The `files` property.
* `.npmignore`.
* Build output.
* Entry point paths.
* Declaration file paths.

**Package imports fail**

Inspect the package metadata:

```bash
npm view my-awesome-utils main
npm view my-awesome-utils exports
npm view my-awesome-utils type
```

Confirm that every exported file exists in the published archive.

**Build files are missing**

Ensure the build runs before packing:

```json
{
  "scripts": {
    "build": "tsc",
    "prepack": "npm run build"
  }
}
```

Then inspect:

```bash
npm pack --dry-run
```

**Publishing permission error**

Verify:

* The authenticated account.
* Package ownership.
* Organization membership.
* Package access settings.
* Required two-factor authentication.
* Publishing token permissions, if applicable.

# 🗁 Best Practices

1. Choose a clear and unique package name.
2. Use Semantic Versioning consistently.
3. Include a useful README.
4. Include an appropriate license.
5. Define stable public entry points using `exports`.
6. Include TypeScript declaration files when needed.
7. Exclude secrets, temporary files, and unnecessary development assets.
8. Test the actual package archive before publishing.
9. Use `prepublishOnly` for publication-specific validation.
10. Use `prepack` for tasks required before packaging.
11. Keep authentication credentials out of source control.
12. Prefer trusted publishing for supported CI/CD workflows.
13. Use provenance when supported by the publishing environment.
14. Deprecate problematic releases rather than unpublishing unnecessarily.
15. Maintain changelogs and release notes.
16. Test compatibility with supported Node.js versions.
17. Keep dependencies and package metadata up to date.

# 🗁 Exercises

1. Create a JavaScript utility package.
2. Configure its `package.json` with a name, version, description, and license.
3. Implement at least three reusable functions.
4. Write automated tests using `node:test`.
5. Configure the package's `exports` property.
6. Create a README with installation and usage instructions.
7. Add a `files` allowlist.
8. Run `npm pack --dry-run` and inspect the package contents.
9. Create a `.tgz` archive with `npm pack`.
10. Install the archive into a separate test project.
11. Create an npm account and authenticate using `npm login`.
12. Publish a public package.
13. Publish a patch version after fixing a bug.
14. Publish a beta release using a dist tag.
15. Deprecate an older package version.
16. Configure a CI workflow to test and build the package before publishing.

# 🗁 Quick Reference

| Command | Description |
|---|---|
| `npm init` | Initialize a package |
| `npm whoami` | Show authenticated npm account |
| `npm login` | Authenticate with npm |
| `npm view package-name` | Inspect package metadata |
| `npm pack --dry-run` | Preview package contents |
| `npm pack` | Create a package archive |
| `npm publish` | Publish a package |
| `npm publish --access public` | Publish a scoped public package |
| `npm publish --tag beta` | Publish with a beta dist tag |
| `npm version patch` | Increment patch version |
| `npm version minor` | Increment minor version |
| `npm version major` | Increment major version |
| `npm dist-tag ls package-name` | List distribution tags |
| `npm dist-tag add package@1.0.0 next` | Add a distribution tag |
| `npm deprecate package@1.0.0 "Message"` | Deprecate a version |
| `npm unpublish package@1.0.0` | Attempt to unpublish a version |
| `npm install package-name` | Install a published package |

Publishing an npm package is more than uploading source code. A reliable release requires correct package metadata, stable entry points, verified distribution contents, appropriate versioning, secure authentication, and a repeatable publishing workflow.
