# pnpm Lockfile

The pnpm lockfile is a fundamental part of dependency management. It records the exact dependency resolution used by a project, helping developers reproduce installations consistently across development machines, CI environments, and production systems.

pnpm uses `pnpm-lock.yaml` to store resolved package versions, dependency relationships, package integrity information, and installation metadata.

This document covers lockfile structure, generation, updates, reproducible installations, merge conflicts, CI/CD integration, and troubleshooting.

# 🗁 What Is a Lockfile?

A lockfile records the resolved dependency tree of a project.

Your `package.json` might contain:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "dotenv": "^16.4.7"
  }
}
```

These version ranges permit multiple compatible releases.

When pnpm resolves dependencies, it records the selected versions in:

```text
pnpm-lock.yaml
```

A simplified example:

```yaml
lockfileVersion: '9.0'

importers:
  .:
    dependencies:
      dotenv:
        specifier: ^16.4.7
        version: 16.4.7
      express:
        specifier: ^5.1.0
        version: 5.1.0
```

The actual structure depends on the lockfile format and pnpm version.

# 🗁 Why Is the Lockfile Important?

Without a lockfile, separate installations may resolve different versions within the allowed ranges.

Consider:

```text
Developer A installs project
└── express@5.1.0

Developer B installs project later
└── express@5.1.1
```

Both versions may satisfy the same package specification, but their behavior could differ.

A committed lockfile records the selected resolution.

Its benefits include:

* Reproducible dependency installations.
* Consistent development environments.
* Predictable production deployments.
* Easier dependency change reviews.
* Improved CI/CD reliability.
* Better investigation of dependency-related bugs.
* Reduced unexpected changes during installation.

# 🗁 Lockfile Location

A standard pnpm project contains:

```text
my-project/
├── node_modules/
├── package.json
├── pnpm-lock.yaml
└── src/
```

The lockfile normally belongs in the project root.

For a workspace, pnpm normally maintains one shared lockfile at the workspace root.

Example workspace:

```text
company-project/
├── apps/
│   ├── api/
│   │   └── package.json
│   └── web/
│       └── package.json
├── packages/
│   └── shared/
│       └── package.json
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

# 🗁 Generating the Lockfile

When you initialize a project and install dependencies, pnpm creates or updates the lockfile.

Create a project:

```bash
mkdir lockfile-demo
cd lockfile-demo
pnpm init
```

Install a dependency:

```bash
pnpm add express
```

Inspect the generated files:

```bash
ls -la
```

You should see:

```text
package.json
pnpm-lock.yaml
node_modules/
```

You can also generate a lockfile without installing the full dependency tree:

```bash
pnpm install --lockfile-only
```

This updates the lockfile while avoiding the normal package installation and linking process.

# 🗁 Updating the Lockfile

The lockfile is updated when dependency resolution changes.

Examples:

```bash
pnpm add axios
pnpm remove express
pnpm update
```

You can also update the lockfile by running:

```bash
pnpm install
```

pnpm compares the dependency manifests with the existing lockfile and updates the resolution when necessary.

Do not manually edit lockfile entries unless you understand the format and consequences.

# 🗁 Lockfile Structure

A modern pnpm lockfile contains several important sections.

# 🗁 Lockfile Version

The `lockfileVersion` field identifies the lockfile format.

Example:

```yaml
lockfileVersion: '9.0'
```

Different pnpm versions may use different lockfile formats.

Use a compatible pnpm version across development and CI environments to avoid unnecessary lockfile changes.

# 🗁 Settings Section

The `settings` section records relevant installation and resolution settings.

Example:

```yaml
settings:
  autoInstallPeers: true
  excludeLinksFromLockfile: false
```

The actual settings depend on the project configuration and pnpm version.

Some settings influence dependency resolution, peer dependency handling, and how workspace links are represented.

# 🗁 Importers Section

The `importers` section records dependency specifications for project packages.

In a single-package project, the root project is commonly represented by `.`.

Example:

```yaml
importers:
  .:
    dependencies:
      express:
        specifier: ^5.1.0
        version: 5.1.0
```

The `specifier` represents the version requirement from `package.json`.

The `version` represents the resolved version recorded by the lockfile.

In a workspace, individual project directories can have their own importer entries.

Example:

```yaml
importers:
  .:
    devDependencies:
      typescript:
        specifier: ^5.7.0
        version: 5.7.0

  apps/api:
    dependencies:
      express:
        specifier: ^5.1.0
        version: 5.1.0

  apps/web:
    dependencies:
      react:
        specifier: ^19.0.0
        version: 19.0.0
```

This is a simplified illustration of workspace importer entries.

# 🗁 Packages Section

The `packages` section records package resolution information.

Example:

```yaml
packages:
  express@5.1.0:
    resolution:
      integrity: sha512-example-integrity-value
```

The actual integrity value is generated from package content and must not be replaced with an invented value.

Package entries can also include metadata such as:

* Resolution information.
* Package engines.
* Peer dependency requirements.
* Optional dependency information.
* Package platform restrictions.

# 🗁 Snapshots Section

The `snapshots` section records resolved dependency relationships and package instances.

Example:

```yaml
snapshots:
  express@5.1.0:
    dependencies:
      accepts: 2.0.0
```

Actual entries contain the complete resolved dependency information.

A package may have multiple snapshot instances when different peer dependency contexts require separate resolutions.

# 🗁 Lockfile Resolution Workflow

```mermaid
flowchart TD
    A["Read package.json"] --> B["Read pnpm-lock.yaml"]
    B --> C{"Lockfile matches manifests?"}
    C -->|Yes| D["Use recorded resolution"]
    C -->|No| E["Resolve dependency changes"]
    E --> F["Download missing packages"]
    F --> G["Update lockfile"]
    D --> H["Link packages"]
    G --> H
    H --> I["Installation complete"]
```

# 🗁 Lockfile and package.json

These files have different responsibilities.

| File | Responsibility |
|---|---|
| `package.json` | Declares dependency requirements and project metadata |
| `pnpm-lock.yaml` | Records resolved dependency versions and relationships |

Example `package.json`:

```json
{
  "dependencies": {
    "express": "^5.1.0"
  }
}
```

Corresponding simplified lockfile entry:

```yaml
importers:
  .:
    dependencies:
      express:
        specifier: ^5.1.0
        version: 5.1.0
```

The manifest defines the acceptable range. The lockfile records the selected resolution.

# 🗁 Lockfile and node_modules

The lockfile and `node_modules` serve different purposes.

| Item | Responsibility |
|---|---|
| `package.json` | Declares dependency requirements |
| `pnpm-lock.yaml` | Records exact dependency resolution |
| `node_modules/` | Contains links and installed package access paths |
| pnpm store | Stores reusable package content |

The lockfile is committed to version control. The `node_modules` directory is normally excluded.

Example `.gitignore`:

```gitignore
node_modules/
```

# 🗁 Reproducible Installations

A reproducible installation uses the dependency resolution recorded in the lockfile rather than freely resolving newer compatible versions.

pnpm provides the `--frozen-lockfile` option.

Run:

```bash
pnpm install --frozen-lockfile
```

This prevents pnpm from modifying the lockfile.

If the lockfile is missing or does not satisfy the dependency manifests, installation fails instead of silently updating it.

This is particularly useful in CI/CD pipelines.

# 🗁 Frozen Lockfile Installation

Use frozen installation when:

* Building applications in CI.
* Creating production deployment artifacts.
* Running automated tests.
* Verifying that committed dependency metadata is consistent.
* Reproducing a known dependency resolution.

Example:

```bash
pnpm install --frozen-lockfile
pnpm test
pnpm build
```

For a project using a committed lockfile, this makes unexpected dependency resolution changes easier to detect.

# 🗁 Lockfile-Only Installation

The `--lockfile-only` option updates the lockfile without performing the normal package installation and linking process.

Example:

```bash
pnpm install --lockfile-only
```

This is useful when:

* Preparing dependency changes.
* Updating lockfile metadata.
* Reviewing dependency resolution changes.
* Updating a workspace lockfile before a separate installation step.

It does not replace a normal installation when you need packages available in `node_modules`.

# 🗁 Offline Installation

pnpm can install dependencies using packages already available in its local store.

Example:

```bash
pnpm install --offline
```

Offline installation is useful in restricted network environments.

However, it can fail if a required package is not already present in the local store.

For environments where network access is available but offline installation is not mandatory, consider:

```bash
pnpm install --prefer-offline
```

This prefers cached package data while still allowing network access when needed.

# 🗁 Lockfile Maintenance Commands

Several pnpm commands can modify or inspect dependency resolution.

Update dependencies within their allowed version ranges:

```bash
pnpm update
```

Update one dependency:

```bash
pnpm update express
```

Update a dependency to its latest version:

```bash
pnpm update express --latest
```

Regenerate lockfile resolution:

```bash
pnpm install
```

Update only the lockfile:

```bash
pnpm install --lockfile-only
```

Install without changing the lockfile:

```bash
pnpm install --frozen-lockfile
```

# 🗁 Reviewing Lockfile Changes

A lockfile should be reviewed whenever dependencies change.

Use Git to inspect modifications:

```bash
git status
git diff -- pnpm-lock.yaml
```

Inspect the manifest changes:

```bash
git diff -- package.json
```

A lockfile change may include:

* New package versions.
* Removed packages.
* Updated transitive dependencies.
* Changed integrity information.
* Peer dependency resolution changes.
* Updated workspace package relationships.

Do not assume that a large lockfile diff is harmless. Investigate unexpected changes before merging.

# 🗁 Lockfile and Version Control

The lockfile should normally be committed to Git.

Example:

```bash
git add package.json pnpm-lock.yaml
git commit -m "chore: update dependencies"
```

Why commit the lockfile?

* Other developers receive the same dependency resolution.
* CI uses the reviewed package versions.
* Production deployments become more predictable.
* Dependency changes can be tracked historically.
* Rollbacks become easier to investigate.

Do not normally commit `node_modules`.

# 🗁 Lockfile and CI/CD

A CI pipeline should install dependencies using the committed lockfile.

Example GitHub Actions workflow:

```yaml
name: CI

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm

      - name: Set up pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 10

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run tests
        run: pnpm test

      - name: Build application
        run: pnpm build
```

The Node.js and pnpm versions should match the versions supported by the project.

For stronger consistency, pin action versions according to your organization's CI security policy.

# 🗁 Pinning the pnpm Version

Different pnpm versions can produce different lockfile formats or metadata.

You can declare the package manager version in `package.json`.

Example:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "packageManager": "pnpm@10.0.0"
}
```

Use a version that matches your project's actual installed pnpm release.

Check the current version:

```bash
pnpm --version
```

Enable Corepack when it is available in your Node.js installation:

```bash
corepack enable
```

Corepack can use the project's `packageManager` declaration to select the intended package manager version.

# 🗁 Lockfile in a Monorepo

A pnpm workspace generally uses one lockfile at its root.

Example:

```text
monorepo/
├── apps/
│   ├── api/
│   │   └── package.json
│   └── web/
│       └── package.json
├── packages/
│   └── shared/
│       └── package.json
├── package.json
├── pnpm-workspace.yaml
└── pnpm-lock.yaml
```

The root lockfile records dependency information for the workspace projects.

Benefits include:

* Centralized dependency resolution.
* Consistent package versions where compatible.
* Shared package-store reuse.
* Easier dependency updates.
* Coordinated workspace installations.

Detailed workspace configuration and dependency behavior are covered in later documents.

# 🗁 Lockfile Merge Conflicts

A merge conflict can occur when two branches modify the same lockfile.

Example:

```text
<<<<<<< HEAD
express: 5.1.0
=======
express: 5.1.1
>>>>>>> feature-branch
```

This is an illustrative conflict, not valid YAML.

Do not leave Git conflict markers inside `pnpm-lock.yaml`.

# 🗁 Resolving Lockfile Conflicts

A practical approach is to resolve the `package.json` conflicts first and then regenerate the lockfile.

Inspect the conflicted files:

```bash
git status
```

Resolve the manifest changes and ensure that the intended dependencies remain declared.

Then regenerate the lockfile:

```bash
pnpm install
```

Inspect the result:

```bash
git diff -- package.json pnpm-lock.yaml
```

Run the tests:

```bash
pnpm test
pnpm build
```

After verifying the result:

```bash
git add package.json pnpm-lock.yaml
git commit
```

This approach allows pnpm to generate a consistent lockfile from the resolved manifests.

For complex workspaces, inspect the dependency changes from both branches before regenerating the lockfile.

# 🗁 Troubleshooting Lockfile and Manifest Mismatch

You may encounter an error similar to:

```text
ERR_PNPM_OUTDATED_LOCKFILE
```

This means the lockfile does not satisfy the current dependency manifests.

Possible causes:

* A dependency was added without updating the lockfile.
* A dependency version was changed in `package.json`.
* A workspace package manifest was modified.
* A branch contains outdated lockfile data.

Resolve the issue:

```bash
pnpm install
```

Then inspect the changes:

```bash
git diff -- pnpm-lock.yaml
```

Commit the updated lockfile with the corresponding manifest changes.

# 🗁 Troubleshooting Frozen Lockfile Errors

Example:

```text
Cannot install with frozen-lockfile because
pnpm-lock.yaml is not up to date with package.json
```

This occurs because the installation requires a lockfile update.

For local development:

```bash
pnpm install
```

For CI:

1. Update the lockfile locally.
2. Verify the dependency changes.
3. Commit the updated lockfile.
4. Push the changes.
5. Run the CI pipeline again.

Do not routinely remove `--frozen-lockfile` from CI just to bypass this error.

# 🗁 Troubleshooting Lockfile Version Mismatch

A different pnpm version may produce a different lockfile format.

Check the installed version:

```bash
pnpm --version
```

Check the project's package manager declaration:

```bash
pnpm pkg get packageManager
```

Use the intended pnpm version:

```bash
corepack enable
```

Then run:

```bash
pnpm install
```

Avoid switching package manager versions unnecessarily because doing so can create large lockfile changes.

# 🗁 Troubleshooting Missing Packages During Offline Installation

Example:

```text
ERR_PNPM_NO_OFFLINE_META
```

An offline installation may fail because required package information or package content is unavailable locally.

Try an installation with network access:

```bash
pnpm install
```

Alternatively:

```bash
pnpm install --prefer-offline
```

Once the required packages are cached, an offline installation may work.

# 🗁 Troubleshooting Corrupted Installation State

Sometimes the lockfile is correct, but the installed `node_modules` directory is inconsistent.

Reinstall from the lockfile:

```bash
rm -rf node_modules
pnpm install --frozen-lockfile
```

This removes the project's installed dependency links and recreates them.

For a workspace, be careful to run cleanup from the correct directory and preserve the root lockfile.

Do not delete the lockfile as a first troubleshooting step.

# 🗁 Lockfile Best Practices

1. Commit `pnpm-lock.yaml` to version control.
2. Keep `package.json` and the lockfile synchronized.
3. Use `pnpm install --frozen-lockfile` in CI.
4. Pin the pnpm version used by the project.
5. Review lockfile diffs during dependency updates.
6. Avoid manually editing lockfile entries.
7. Resolve merge conflicts using pnpm rather than leaving invalid YAML.
8. Avoid deleting the lockfile to solve ordinary installation problems.
9. Use a shared workspace lockfile for standard monorepo installations.
10. Test applications after dependency changes.
11. Keep the lockfile and package manifests in the same commit.
12. Investigate unexpected dependency version changes.

# 🗁 Lockfile Management Workflow

```mermaid
flowchart TD
    A["Modify dependency requirements"] --> B["Update package.json"]
    B --> C["Run pnpm install"]
    C --> D["Update pnpm-lock.yaml"]
    D --> E["Review Git diff"]
    E --> F["Run tests and build"]
    F --> G{"Validation successful?"}
    G -->|Yes| H["Commit manifests and lockfile"]
    G -->|No| I["Investigate dependency changes"]
    I --> B
    H --> J["CI frozen-lockfile installation"]
    J --> K["Deployment"]
```

# 🗁 Useful Lockfile Commands

| Command | Purpose |
|---|---|
| `pnpm install` | Install dependencies and update resolution when needed |
| `pnpm install --frozen-lockfile` | Install without modifying the lockfile |
| `pnpm install --lockfile-only` | Update only the lockfile |
| `pnpm install --offline` | Install using locally available package data |
| `pnpm install --prefer-offline` | Prefer cached package data |
| `pnpm update` | Update dependencies within allowed ranges |
| `pnpm update --latest` | Update dependencies to latest versions |
| `pnpm outdated` | Display outdated dependencies |
| `pnpm store path` | Display the package-store location |
| `pnpm --version` | Display the pnpm version |
| `git diff -- pnpm-lock.yaml` | Review lockfile changes |

# 🗁 Practical Exercises

**Exercise 1: Generate a Lockfile**

Create a new project:

```bash
mkdir lockfile-practice
cd lockfile-practice
pnpm init
pnpm add express dotenv
```

Inspect the generated `pnpm-lock.yaml`.

Identify the `importers`, `packages`, and `snapshots` sections.

**Exercise 2: Compare Manifest and Lockfile**

Inspect:

```bash
cat package.json
cat pnpm-lock.yaml
```

Identify the difference between the declared version specification and resolved package version.

**Exercise 3: Frozen Installation**

Run:

```bash
pnpm install --frozen-lockfile
```

Verify that the installation succeeds without changing the lockfile.

**Exercise 4: Update a Dependency**

Run:

```bash
pnpm update express
```

Inspect the changes:

```bash
git diff -- pnpm-lock.yaml
```

Explain which dependency versions changed.

**Exercise 5: Lockfile-Only Update**

Run:

```bash
pnpm install --lockfile-only
```

Inspect the lockfile and compare it with the previous version.

**Exercise 6: Simulate a Lockfile Conflict**

Create two Git branches and modify dependencies differently in each branch.

Merge the branches and practice resolving the conflict.

Regenerate the lockfile:

```bash
pnpm install
```

Run tests and verify the resulting dependency resolution.

**Exercise 7: CI Installation**

Create a CI workflow that runs:

```bash
pnpm install --frozen-lockfile
pnpm test
pnpm build
```

Verify that the pipeline uses the committed lockfile.

# 🗁 Knowledge Check

1. What is the purpose of `pnpm-lock.yaml`?
2. How does a lockfile differ from `package.json`?
3. What information is stored in the `importers` section?
4. What are the purposes of the `packages` and `snapshots` sections?
5. Why should a lockfile be committed to Git?
6. What does `--frozen-lockfile` do?
7. When should `--lockfile-only` be used?
8. Why is pinning the pnpm version useful?
9. How should you resolve a lockfile merge conflict?
10. Why should CI use frozen lockfile installations?
11. What is the difference between offline and prefer-offline installation?
12. Why should you avoid deleting the lockfile when troubleshooting ordinary installation problems?

# 🗁 Summary

The pnpm lockfile records the resolved dependency tree of a project and helps maintain consistent installations across development environments, CI pipelines, and production deployments.

Understanding its structure, update behavior, frozen installations, and version-control workflow is essential for reliable dependency management.

Keep `package.json` and `pnpm-lock.yaml` synchronized, review dependency changes carefully, and use frozen installations in CI to maintain reproducible builds.
