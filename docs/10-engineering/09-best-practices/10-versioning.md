# Software Versioning

Software versioning is the practice of assigning identifiers to software releases, packages, APIs, applications, and other software artifacts.

Version numbers help developers, users, administrators, and deployment systems identify a particular state of software and understand how it changes over time.

Versioning is important for:

* Tracking software releases.
* Managing updates and upgrades.
* Communicating compatibility.
* Supporting rollback and recovery.
* Maintaining release history.
* Coordinating development teams.
* Managing APIs and external integrations.
* Reproducing software environments.

Without a consistent versioning strategy, it becomes difficult to determine which software is installed, what changed between releases, and whether an update is compatible with existing systems.

# 🗁 What Is Software Versioning?

Software versioning is the process of assigning a unique or meaningful identifier to a software release or development state.

Example:

```text
1.0.0
1.1.0
1.1.1
2.0.0
```

These identifiers represent different software versions.

A version number can communicate:

* Release sequence.
* Feature additions.
* Bug fixes.
* Breaking changes.
* Development status.
* Compatibility expectations.

### 🖆 Versioning Lifecycle

```mermaid
flowchart TD
    A["Software Development"] --> B["Initial Release"]
    B --> C["Version 1.0.0"]
    C --> D["Feature Updates"]
    D --> E["Bug Fixes"]
    E --> F["New Release"]
    F --> G["Version 1.1.0"]
    G --> H["Breaking Changes"]
    H --> I["Version 2.0.0"]
```

# 🗁 Why Versioning Matters

Versioning provides a structured way to manage software evolution.

### 🖆 Release Identification

A version number identifies a particular release.

For example:

```text
Application: Inventory System
Version: 2.4.1
Release Date: 2026-11-20
```

This makes it easier to identify which release is running in a production environment.

### 🖆 Change Tracking

Versioning helps teams understand the difference between releases.

For example:

| Version | Change |
|---|---|
| 1.0.0 | Initial release |
| 1.1.0 | Added reporting |
| 1.1.1 | Fixed authentication bug |
| 1.2.0 | Added export functionality |
| 2.0.0 | Introduced incompatible API changes |

### 🖆 Compatibility Management

Versioning communicates whether a new release is expected to work with existing integrations, configurations, or dependencies.

### 🖆 Rollback Support

If a new release introduces a production problem, a previous version can be redeployed when the deployment and data migration strategy permits it.

### 🖆 Environment Consistency

Version identifiers help ensure that development, testing, staging, and production environments use known software releases.

# 🗁 Semantic Versioning

Semantic Versioning, commonly called SemVer, is a versioning specification that defines how version numbers communicate changes.

The standard format is:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
3.7.2
```

### 🖆 MAJOR Version

The major version increases when incompatible public API changes are introduced.

Example:

```text
1.0.0 → 2.0.0
```

Possible changes:

* Removing a public function.
* Renaming an API field incompatibly.
* Changing a function's required parameters.
* Changing response formats in an incompatible way.
* Removing previously supported behavior.

### 🖆 MINOR Version

The minor version increases when backward-compatible functionality is added.

Example:

```text
2.1.0 → 2.2.0
```

Possible changes:

* Adding a new API endpoint.
* Adding an optional configuration field.
* Introducing a new public function.
* Adding a new feature without breaking existing behavior.

When the minor version increases, the patch version resets to zero.

### 🖆 PATCH Version

The patch version increases when backward-compatible bug fixes are released.

Example:

```text
2.2.0 → 2.2.1
```

Possible changes:

* Fixing incorrect calculations.
* Correcting an internal implementation defect.
* Improving error handling without changing public behavior.
* Fixing a security vulnerability without introducing incompatibility.

### 🖆 SemVer Comparison

| Version Change | Meaning | Example |
|---|---|---|
| MAJOR | Breaking changes | 1.9.4 → 2.0.0 |
| MINOR | New compatible functionality | 1.4.2 → 1.5.0 |
| PATCH | Compatible bug fixes | 1.4.2 → 1.4.3 |

SemVer assumes that a project has a clearly defined public API. Teams must document what constitutes that API and what compatibility means for their users.

# 🗁 Versioning Rules

For software using Semantic Versioning, the following rules are important:

* A released version must use the `MAJOR.MINOR.PATCH` format.
* Once a version is released, its contents must not be modified.
* A normal release version must not contain leading zeroes in its numeric components.
* A major version of `0` indicates initial development, where the public API is not considered stable.
* A public API change that breaks compatibility requires a major version increase.
* A compatible feature addition requires a minor version increase.
* A compatible bug fix requires a patch version increase.

### 🖆 Version Progression

```text
0.1.0
0.2.0
0.3.0
1.0.0
1.0.1
1.1.0
1.1.1
2.0.0
```

The exact release sequence depends on the changes made between releases.

# 🗁 Pre-release Versions

A pre-release version identifies a release that is not yet considered a final stable release.

Pre-release identifiers are appended using a hyphen.

Examples:

```text
2.0.0-alpha.1
2.0.0-beta.1
2.0.0-rc.1
```

### 🖆 Alpha

Alpha releases are early development versions.

Characteristics:

* Incomplete functionality may exist.
* APIs may change frequently.
* Testing may be limited.
* The release is usually intended for internal or early evaluation.

### 🖆 Beta

Beta releases are more complete than alpha releases.

Characteristics:

* Major planned features are generally implemented.
* Wider testing is expected.
* Bugs may still exist.
* Compatibility may still change before the final release.

### 🖆 Release Candidate

A release candidate is a version that may become the final release if no significant problems are discovered.

Example:

```text
2.0.0-rc.1
```

If the candidate is approved without changes, the final release can be published as:

```text
2.0.0
```

### 🖆 Pre-release Progression

```mermaid
flowchart TD
    A["Development"] --> B["Alpha"]
    B --> C["Beta"]
    C --> D["Release Candidate"]
    D --> E{"Release Approved?"}
    E -->|Yes| F["Stable Release"]
    E -->|No| G["Fix and Prepare New Candidate"]
    G --> D
```

# 🗁 Build Metadata

Semantic Versioning supports build metadata using a plus sign.

Example:

```text
1.4.0+build.25
1.4.0+linux.x64
2.1.0+20261201
```

Build metadata can describe:

* Build identifiers.
* CI pipeline numbers.
* Platform information.
* Build environment details.

Build metadata does not affect SemVer precedence.

For example:

```text
1.4.0+build.25
1.4.0+build.26
```

These versions have equal precedence under SemVer, even though their metadata differs.

# 🗁 Version Precedence

Version precedence determines which version is considered newer according to SemVer rules.

### 🖆 Basic Comparison

```text
1.0.0 < 1.1.0 < 2.0.0
```

### 🖆 Pre-release Comparison

A pre-release version has lower precedence than the corresponding normal release.

```text
1.0.0-alpha
<
1.0.0-beta
<
1.0.0-rc.1
<
1.0.0
```

Numeric identifiers in pre-release sequences are compared numerically.

For example:

```text
1.0.0-alpha.2
<
1.0.0-alpha.10
```

Build metadata is ignored when determining version precedence.

# 🗁 CalVer

Calendar Versioning, commonly called CalVer, uses dates as part of the version identifier.

Unlike SemVer, CalVer does not inherently communicate API compatibility through major, minor, and patch components.

Examples:

```text
2026.01
2026.06
2026.12
```

Another format:

```text
26.12.1
```

### 🖆 Common CalVer Formats

| Format | Example | Meaning |
|---|---|---|
| YYYY.MM | 2026.12 | Year and month |
| YY.MM | 26.12 | Short year and month |
| YYYY.MM.PATCH | 2026.12.1 | Year, month, and release sequence |
| YY.0M.MICRO | 26.012.1 | Project-specific calendar format |

### 🖆 When to Use CalVer

CalVer is useful for:

* Products released on a predictable schedule.
* Operating system distributions.
* Infrastructure tools.
* Continuously updated services.
* Projects where release date is more meaningful than compatibility classification.

### 🖆 SemVer vs CalVer

| Feature | SemVer | CalVer |
|---|---|---|
| Main purpose | Communicate compatibility | Communicate release timing |
| Version structure | MAJOR.MINOR.PATCH | Date-based |
| Breaking changes | Represented through major version | Requires separate documentation or policy |
| Release schedule | Flexible | Often time-oriented |
| Common use | Libraries and APIs | Scheduled software releases |

# 🗁 Zero-Based Versioning

Zero-based versioning uses major version `0` during initial development.

Examples:

```text
0.1.0
0.5.0
0.9.0
0.10.0
1.0.0
```

Under SemVer, `0.y.z` versions indicate initial development, where anything may change and the public API should not be considered stable.

The transition to `1.0.0` communicates that the project is declaring a stable public API.

# 🗁 Versioning Strategies

Different software projects may require different versioning strategies.

### 🖆 Library Versioning

Libraries should communicate public API compatibility clearly.

SemVer is commonly used because consumers need to understand whether upgrades may require code changes.

Example:

```text
3.2.1
```

### 🖆 Application Versioning

Applications may use SemVer, CalVer, or a project-specific strategy.

An application release may include:

* Application version.
* Release date.
* Build number.
* Commit identifier.

Example:

```text
Version: 4.2.0
Build: 184
Commit: a83f2d1
```

### 🖆 API Versioning

APIs may use explicit version identifiers to manage changes in externally consumed interfaces.

Examples:

```text
/api/v1/users
/api/v2/users
```

API versioning helps maintain compatibility when clients cannot upgrade simultaneously.

### 🖆 Database Schema Versioning

Database schema changes should be versioned through migration files or an equivalent migration system.

Example:

```text
migrations/
├── 001_create_users.sql
├── 002_add_email_index.sql
├── 003_add_account_status.sql
└── 004_create_orders.sql
```

Migration identifiers should be unique and applied in a controlled sequence.

### 🖆 Infrastructure Versioning

Infrastructure definitions, deployment templates, and configuration artifacts should also be version-controlled.

Examples:

* Terraform module versions.
* Container image tags.
* Helm chart versions.
* Kubernetes manifests.
* Infrastructure module releases.

# 🗁 API Versioning

API versioning is the practice of identifying different versions of an API contract.

It is especially important when multiple clients depend on the same backend.

### 🖆 URL Path Versioning

The version appears in the URL path.

```text
GET /api/v1/users
GET /api/v2/users
```

Advantages:

* Easy to understand.
* Visible in routing configuration.
* Straightforward to test.
* Easy to document.

### 🖆 Query Parameter Versioning

The version is passed as a query parameter.

```text
GET /api/users?version=1
```

This is less common for public APIs because it can complicate caching and endpoint organization.

### 🖆 Header Versioning

The version is communicated through a request header.

```http
Accept: application/vnd.example.v2+json
```

Advantages:

* Keeps resource URLs stable.
* Allows content negotiation.
* Can support multiple representations.

### 🖆 Versioning Comparison

| Strategy | Example | Main Consideration |
|---|---|---|
| URL path | `/api/v1/users` | Simple and visible |
| Query parameter | `?version=1` | Can complicate caching |
| Header | `Accept: application/vnd.example.v2+json` | Requires header-aware clients |

### 🖆 API Versioning Workflow

```mermaid
flowchart TD
    A["Existing API v1"] --> B["New Requirements"]
    B --> C["Assess Compatibility"]
    C --> D{"Breaking Change?"}
    D -->|No| E["Extend Existing API"]
    D -->|Yes| F["Design API v2"]
    F --> G["Maintain v1 During Transition"]
    G --> H["Migrate Clients"]
    H --> I["Deprecate v1"]
    I --> J["Retire v1 According to Policy"]
```

# 🗁 Versioning in Git

Git provides version control for source code, while Git tags can identify important release points.

A Git tag is commonly used to mark a software release.

### 🖆 Create a Lightweight Tag

```bash
git tag v1.0.0
```

### 🖆 Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

Annotated tags store additional metadata such as the tagger, date, and message.

### 🖆 List Tags

```bash
git tag
```

### 🖆 Show Tag Information

```bash
git show v1.0.0
```

### 🖆 Push a Tag

```bash
git push origin v1.0.0
```

### 🖆 Push All Tags

```bash
git push origin --tags
```

### 🖆 Delete a Local Tag

```bash
git tag -d v1.0.0
```

### 🖆 Delete a Remote Tag

```bash
git push origin --delete v1.0.0
```

Be careful when deleting published release tags. Other developers and automation systems may already depend on them.

### 🖆 Git Release Workflow

```mermaid
flowchart TD
    A["Develop Features"] --> B["Review and Test"]
    B --> C["Prepare Release"]
    C --> D["Update Version"]
    D --> E["Create Git Tag"]
    E --> F["Build Release Artifact"]
    F --> G["Publish Release"]
    G --> H["Deploy"]
```

# 🗁 Versioning in Node.js Projects

Node.js projects commonly declare their application or package version in `package.json`.

Example:

```json
{
  "name": "inventory-api",
  "version": "1.2.0",
  "private": true
}
```

### 🖆 Read the Current Version

```bash
npm pkg get version
```

### 🖆 Update the Version

```bash
npm version patch
```

For a minor update:

```bash
npm version minor
```

For a major update:

```bash
npm version major
```

The npm version command can update the package version and create a Git commit and tag according to its configuration and repository state.

### 🖆 Version Prereleases

```bash
npm version prerelease --preid=beta
```

The resulting version depends on the current package version.

Always review the resulting manifest, lockfile, Git commit, and tag.

# 🗁 Release Management

Release management is the process of planning, preparing, publishing, and maintaining software releases.

Versioning is one part of release management.

### 🖆 Release Activities

* Define release scope.
* Review completed changes.
* Validate compatibility.
* Update version identifiers.
* Prepare release notes.
* Build release artifacts.
* Create release tags.
* Publish packages or deployment artifacts.
* Deploy to target environments.
* Monitor the release.
* Maintain previous release information.

### 🖆 Release Lifecycle

```mermaid
flowchart TD
    A["Planning"] --> B["Development"]
    B --> C["Testing"]
    C --> D["Release Preparation"]
    D --> E["Version Assignment"]
    E --> F["Artifact Creation"]
    F --> G["Release Publication"]
    G --> H["Deployment"]
    H --> I["Monitoring and Maintenance"]
```

# 🗁 Release Notes

Release notes describe the changes included in a software release.

They help users understand new functionality, fixes, security improvements, and compatibility requirements.

### 🖆 Common Release Note Sections

* Added
* Changed
* Fixed
* Deprecated
* Removed
* Security

### 🖆 Example Release Notes

```markdown
# Release 2.1.0

## Added
- Added user export functionality.
- Added API filtering.

## Changed
- Improved database query performance.

## Fixed
- Fixed an authentication token validation issue.

## Security
- Updated vulnerable dependencies.
```

Release notes should be accurate, understandable, and focused on changes that matter to users.

# 🗁 Automated Versioning

Automated versioning reduces manual work and improves release consistency.

Tools can determine release versions from commit messages, labels, or release configuration.

Common tools include:

* semantic-release
* Changesets
* release-please
* standard-version

### 🖆 Conventional Commits

Conventional Commits is a commit-message convention that can support automated release decisions.

Example:

```text
feat: add user registration
fix: correct password validation
docs: update API documentation
refactor: simplify database access
test: add authentication tests
```

Common release-related interpretations include:

| Commit Type | Typical Release Impact |
|---|---|
| `fix:` | Patch |
| `feat:` | Minor |
| Breaking change indicator | Major |
| `docs:` | Usually no release |
| `test:` | Usually no release |
| `refactor:` | Depends on public behavior and project policy |

A breaking change can be indicated using a footer:

```text
feat!: remove deprecated authentication endpoint

BREAKING CHANGE: The old authentication endpoint is no longer supported.
```

The exact automation behavior depends on the release tool and project configuration.

### 🖆 Automated Release Workflow

```mermaid
flowchart TD
    A["Commit Changes"] --> B["Analyze Commit Messages"]
    B --> C["Determine Release Type"]
    C --> D["Calculate Next Version"]
    D --> E["Generate Changelog"]
    E --> F["Create Release Commit and Tag"]
    F --> G["Build and Publish"]
```

# 🗁 Container Image Versioning

Container images should use meaningful and traceable tags.

Example:

```text
inventory-api:1.2.0
inventory-api:1.2.1
inventory-api:2.0.0
```

### 🖆 Avoid Using Only Latest

The `latest` tag is mutable and does not identify a specific immutable release.

A deployment using only `latest` may retrieve a different image later without changing its configuration.

Prefer explicit release tags and, where appropriate, image digests.

Example:

```text
inventory-api:1.2.1
inventory-api@sha256:...
```

### 🖆 Container Versioning Best Practices

* Use meaningful release tags.
* Avoid relying exclusively on `latest`.
* Record the source commit.
* Preserve release artifacts.
* Use immutable references where possible.
* Track the base image version.
* Rebuild and publish patched images when required.

# 🗁 Versioning and Backward Compatibility

Versioning helps communicate compatibility, but a version number alone does not guarantee that software behaves compatibly.

Backward compatibility means that a newer release continues to support previously valid integrations or behavior within its declared compatibility contract.

Examples:

* Preserving existing API endpoints.
* Maintaining database migration compatibility.
* Keeping documented configuration options.
* Avoiding unexpected response structure changes.

A release should be evaluated against the compatibility promises made to its consumers.

# 🗁 Versioning Best Practices

### 🖆 Consistency

* Adopt a documented versioning strategy.
* Use the same conventions across related projects.
* Avoid mixing version formats without a clear reason.
* Keep version identifiers predictable.

### 🖆 Compatibility

* Define the public API.
* Document breaking changes.
* Review compatibility before release.
* Use major version changes for incompatible public API changes when following SemVer.

### 🖆 Release Management

* Tag important releases in Git.
* Maintain release notes.
* Preserve published artifacts.
* Automate repeatable release tasks.
* Verify releases before deployment.

### 🖆 Security and Traceability

* Track dependency versions.
* Record build identifiers.
* Link releases to source commits.
* Use immutable artifact references where appropriate.
* Maintain supported release branches when required.

# 🗁 Common Versioning Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Changing released artifacts | Breaks reproducibility | Treat releases as immutable |
| Ignoring compatibility | Unexpected client failures | Define and test compatibility |
| Reusing version numbers | Ambiguous release identity | Assign unique release versions |
| Using `latest` as the only image identifier | Unpredictable deployments | Use explicit tags or digests |
| Omitting release notes | Users cannot understand changes | Document important changes |
| Misclassifying breaking changes | Incorrect upgrade expectations | Follow a documented policy |
| Mixing versioning strategies | Confusing release history | Standardize versioning |
| Publishing without testing | Production defects | Validate release artifacts |
| Not tagging Git releases | Difficult source traceability | Create release tags |
| Removing old API versions without notice | Client integrations break | Use a deprecation lifecycle |

# 🗁 Practical Exercises

### 🖆 Exercise: Apply Semantic Versioning

Given the following changes, determine the appropriate version increment:

* Fix a calculation bug.
* Add an optional API field.
* Remove an existing public endpoint.
* Improve internal logging.
* Add a new public function.
* Change a required function parameter.

Explain the reasoning for each decision.

### 🖆 Exercise: Create Git Release Tags

Create a Git repository and:

* Commit an initial application version.
* Create an annotated tag `v1.0.0`.
* Add a new feature.
* Create `v1.1.0`.
* Fix a bug.
* Create `v1.1.1`.
* Inspect the release history.

### 🖆 Exercise: Version a Node.js Application

Create a Node.js application with a `package.json` version.

Tasks:

* Set the initial version to `1.0.0`.
* Add a feature.
* Increase the minor version.
* Fix a bug.
* Increase the patch version.
* Create Git release tags.

### 🖆 Exercise: Design an API Versioning Strategy

Create a REST API with:

```text
/api/v1/products
/api/v2/products
```

Tasks:

* Define the response format for each version.
* Introduce a breaking change in version 2.
* Keep version 1 working.
* Document the migration path.
* Define a deprecation policy.

### 🖆 Exercise: Automate Release Versioning

Configure a release automation tool.

Tasks:

* Adopt Conventional Commits.
* Configure release rules.
* Generate release notes.
* Create Git tags automatically.
* Verify the published artifact version.

# 🗁 Knowledge Check

1. What is software versioning?
2. Why is versioning important?
3. What are the three components of Semantic Versioning?
4. When should the major version increase?
5. What changes normally require a minor version increase?
6. What is a patch release?
7. What is a pre-release version?
8. What is build metadata?
9. How does CalVer differ from SemVer?
10. What is API versioning?
11. What are the advantages of URL path versioning?
12. How can Git tags identify software releases?
13. What is the purpose of release notes?
14. What is Conventional Commits?
15. How can release automation reduce manual errors?
16. Why should container images use explicit version tags?
17. What is the relationship between versioning and backward compatibility?
18. Why should published release artifacts remain immutable?

# 🗁 Key Takeaways

* Software versioning identifies releases and communicates software changes.
* Semantic Versioning uses MAJOR.MINOR.PATCH.
* Major releases communicate incompatible public API changes.
* Minor releases introduce backward-compatible functionality.
* Patch releases contain backward-compatible fixes.
* Pre-release identifiers describe development and release-candidate versions.
* CalVer uses calendar-based identifiers.
* Git tags provide traceability for important software releases.
* API versioning helps manage compatibility between clients and services.
* Release notes communicate important changes.
* Automated versioning can connect commit conventions to release workflows.
* Consistent versioning improves maintainability, reproducibility, and release management.
