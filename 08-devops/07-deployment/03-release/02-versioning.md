# Software Versioning

Software versioning is the practice of assigning unique identifiers to software releases, builds, APIs, libraries, and other deliverable components.

Version numbers help developers, users, and operations teams identify which software version is installed, what has changed, and whether an upgrade is compatible with existing systems.

Versioning is an essential part of release management because it provides consistency, traceability, and predictable upgrade paths.

# 🗁 Why Versioning Matters

Versioning helps software teams manage changes throughout the development and deployment lifecycle.

### 🖆 Identify Software Releases

Each release receives a recognizable version identifier.

Example:

```text
Application: E-Commerce API

Version: 2.5.0
Previous: 2.4.3
Next: 2.6.0
```

### 🖆 Track Changes

Version numbers help identify whether a release contains:

* New features.
* Bug fixes.
* Security patches.
* Breaking changes.
* Performance improvements.
* Dependency updates.

### 🖆 Manage Compatibility

Versioning communicates whether a new release is compatible with existing applications, APIs, libraries, and integrations.

### 🖆 Support Rollbacks

Versioned artifacts allow deployment systems to identify and restore previously released versions.

### 🖆 Improve Traceability

A version can connect:

* Source code commits.
* Git tags.
* Build pipelines.
* Container images.
* Release records.
* Deployment environments.
* Production incidents.

# 🗁 Semantic Versioning

Semantic Versioning, commonly called SemVer, is a widely used versioning convention.

It defines a version number using three numeric components:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.5.3
```

Each component communicates a different type of change.

### 🖆 Major Version

The major version increases when incompatible API changes are introduced.

Example:

```text
1.0.0
2.0.0
3.0.0
```

Possible major changes include:

* Removing existing API endpoints.
* Changing function signatures incompatibly.
* Removing deprecated functionality.
* Changing database interfaces in a breaking way.
* Requiring incompatible configuration changes.

Example:

Version 1:

```javascript
function createUser(name) {
    // ...
}
```

Version 2:

```javascript
function createUser(name, email, password) {
    // ...
}
```

If existing consumers can no longer use the old interface, this may justify a major version increase.

### 🖆 Minor Version

The minor version increases when new functionality is added in a backward-compatible manner.

Example:

```text
2.3.0
2.4.0
2.5.0
```

Possible minor changes include:

* Adding new API endpoints.
* Adding optional function parameters.
* Introducing new features.
* Adding backward-compatible configuration options.

Example:

```javascript
function createUser(name, email, role = "user") {
    // ...
}
```

If existing calls continue working, adding the optional parameter can be a backward-compatible change.

When the minor version increases, the patch version resets to zero.

### 🖆 Patch Version

The patch version increases when backward-compatible bug fixes are released.

Example:

```text
2.5.0
2.5.1
2.5.2
```

Possible patch changes include:

* Fixing incorrect calculations.
* Fixing validation defects.
* Correcting error handling.
* Fixing security vulnerabilities without breaking compatibility.

Patch releases should not introduce unrelated breaking changes or new public functionality.

### 🖆 Semantic Versioning Diagram

```mermaid
flowchart TD
    A[Software Change] --> B{Breaking Change?}
    B -->|Yes| C[Increment MAJOR]
    B -->|No| D{New Backward-Compatible Feature?}
    D -->|Yes| E[Increment MINOR]
    D -->|No| F[Increment PATCH]
    C --> G[New Release Version]
    E --> G
    F --> G
```

### 🖆 Version Number Examples

| Previous Version | Change | New Version |
|---|---|---|
| 1.0.0 | Breaking API change | 2.0.0 |
| 1.0.0 | Add backward-compatible feature | 1.1.0 |
| 1.0.0 | Fix a bug | 1.0.1 |
| 2.4.3 | Breaking change | 3.0.0 |
| 2.4.3 | New feature | 2.5.0 |
| 2.4.3 | Bug fix | 2.4.4 |

# 🗁 Semantic Versioning Rules

Semantic Versioning defines specific rules for version identifiers.

### 🖆 Initial Development

A version beginning with `0` indicates initial development.

Example:

```text
0.1.0
0.2.0
0.9.0
```

The public API should not be considered stable during this stage.

Breaking changes may occur frequently.

### 🖆 Stable Public API

Once a project reaches `1.0.0`, its public API is considered stable.

The project should follow compatibility rules when releasing future versions.

### 🖆 Incrementing Version Components

Given version:

```text
2.5.3
```

A major release becomes:

```text
3.0.0
```

A minor release becomes:

```text
2.6.0
```

A patch release becomes:

```text
2.5.4
```

### 🖆 Version Precedence

Versions are compared numerically by their major, minor, and patch components.

For example:

```text
2.10.0 > 2.9.0
2.5.0 > 2.4.9
3.0.0 > 2.99.99
```

Version components are not decimal fractions.

Therefore, `2.10.0` is newer than `2.9.0`.

# 🗁 Pre-release Versions

A pre-release version identifies a release that is not yet considered stable.

It is useful for testing upcoming releases before final publication.

Common identifiers include:

* `alpha`
* `beta`
* `rc`

Example:

```text
2.5.0-alpha.1
2.5.0-alpha.2
2.5.0-beta.1
2.5.0-beta.2
2.5.0-rc.1
2.5.0
```

### 🖆 Alpha

Alpha versions are generally early development releases.

They may contain incomplete functionality, unstable APIs, and known defects.

Example:

```text
2.5.0-alpha.1
```

### 🖆 Beta

Beta versions are more complete and are commonly used for broader testing.

Example:

```text
2.5.0-beta.1
```

### 🖆 Release Candidate

A release candidate is a build that may become the final release if no blocking defects are discovered.

Example:

```text
2.5.0-rc.1
```

### 🖆 Pre-release Precedence

For the same base version, SemVer orders pre-release versions before the stable version.

Example:

```text
2.5.0-alpha.1
2.5.0-alpha.2
2.5.0-beta.1
2.5.0-rc.1
2.5.0
```

# 🗁 Build Metadata

Semantic Versioning supports build metadata using the `+` character.

Build metadata provides additional information about a particular build.

Example:

```text
2.5.0+build.125
2.5.0+linux
2.5.0-rc.1+build.125
```

Build metadata does not affect semantic version precedence.

For example:

```text
2.5.0+build.125
2.5.0+build.126
```

These versions have equal SemVer precedence.

Build identifiers are useful for connecting artifacts to CI/CD execution records.

# 🗁 Versioning Strategies

Different software projects may use different versioning approaches depending on their release requirements.

### 🖆 Semantic Versioning

Uses major, minor, and patch components.

Example:

```text
3.2.1
```

Commonly used for:

* Libraries.
* APIs.
* Developer tools.
* Application packages.
* Frameworks.

### 🖆 Calendar Versioning

Calendar Versioning, commonly called CalVer, uses a date-based version identifier.

Example:

```text
2026.11
2026.11.1
2026.11.29
```

The exact format depends on the project's policy.

Commonly used for:

* Operating system distributions.
* Continuously released applications.
* Products with scheduled releases.

### 🖆 Sequential Versioning

Uses a simple incrementing identifier.

Example:

```text
Release 101
Release 102
Release 103
```

This is useful when release order matters more than communicating the type of change.

### 🖆 Hybrid Versioning

Combines semantic versions with additional build or release identifiers.

Example:

```text
2.5.0+build.125
```

This provides compatibility information while preserving build traceability.

### 🖆 Versioning Strategy Comparison

| Strategy | Example | Main Purpose |
|---|---|---|
| Semantic | 2.5.3 | Compatibility and change significance |
| Calendar | 2026.11 | Release date identification |
| Sequential | 103 | Release ordering |
| Hybrid | 2.5.3+build.125 | Release and build traceability |

# 🗁 Application Versioning

Applications should expose their current version in a consistent and discoverable way.

### 🖆 Node.js Application

Define the version in `package.json`:

```json
{
  "name": "my-application",
  "version": "2.5.0",
  "private": true
}
```

Read the version programmatically:

```javascript
const packageInfo = require("./package.json");

console.log(packageInfo.version);
```

For applications using ES modules:

```javascript
import packageInfo from "./package.json" with {
    type: "json"
};

console.log(packageInfo.version);
```

### 🖆 Python Application

Define a version in a package:

```python
__version__ = "2.5.0"
```

Access it:

```python
from my_application import __version__

print(__version__)
```

For installed distributions, Python also provides package metadata:

```python
from importlib.metadata import version

print(version("my-application"))
```

### 🖆 Java Application

A Maven project can define its version in `pom.xml`:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>my-application</artifactId>
    <version>2.5.0</version>
</project>
```

### 🖆 Application Version Endpoint

An application can expose its version through a health or metadata endpoint.

Example:

```json
{
  "application": "my-api",
  "version": "2.5.0",
  "environment": "production"
}
```

Avoid exposing sensitive infrastructure information through public endpoints.

# 🗁 API Versioning

API versioning manages changes to application interfaces while maintaining compatibility for existing consumers.

For example, an API may have multiple supported versions:

```text
/api/v1/users
/api/v2/users
```

### 🖆 URL Path Versioning

The version appears in the URL path.

Example:

```http
GET /api/v1/users
GET /api/v2/users
```

Advantages:

* Easy to understand.
* Easy to test.
* Simple to route.
* Clearly visible in logs.

Disadvantages:

* Creates multiple URL paths.
* Requires version-specific routing and maintenance.

### 🖆 Query Parameter Versioning

The version is supplied through a query parameter.

Example:

```http
GET /api/users?version=1
GET /api/users?version=2
```

Advantages:

* Simple to implement.
* Keeps the main resource path unchanged.

Disadvantages:

* Version handling may be less visible.
* Caching behavior requires careful configuration.

### 🖆 Header Versioning

The version is provided through a custom HTTP header.

Example:

```http
GET /api/users
API-Version: 2
```

Advantages:

* Keeps URLs clean.
* Supports version-specific request handling.

Disadvantages:

* Less visible when manually inspecting URLs.
* Requires correct header handling in clients and caches.

### 🖆 Media Type Versioning

The version is communicated through the `Accept` header.

Example:

```http
GET /api/users
Accept: application/vnd.example.v2+json
```

This approach uses content negotiation to select an API representation.

### 🖆 API Versioning Comparison

| Strategy | Example | Main Characteristic |
|---|---|---|
| URL path | `/api/v2/users` | Explicit and easy to route |
| Query parameter | `?version=2` | Version included in query |
| Header | `API-Version: 2` | Version separated from URL |
| Media type | `application/vnd.example.v2+json` | Content negotiation |

# 🗁 Docker Image Versioning

Docker images should use meaningful, traceable tags.

### 🖆 Semantic Image Tags

Example:

```bash
docker build -t my-app:2.5.0 .
docker build -t my-app:2.5 .
docker build -t my-app:2 .
```

These tags may represent different levels of version specificity.

However, tags are mutable references and can be reassigned to different image content.

### 🖆 Latest Tag

The `latest` tag is a conventional tag name, not an automatic guarantee that an image contains the newest release.

Example:

```bash
docker build -t my-app:2.5.0 .

docker tag my-app:2.5.0 my-app:latest
```

Production deployments should generally use explicit version tags or image digests instead of relying only on `latest`.

### 🖆 Git Commit-Based Tags

A container image can include a Git commit identifier.

Example:

```bash
docker build \
  -t my-app:2.5.0-a1b2c3d \
  .
```

This helps connect a deployed artifact to its source revision.

### 🖆 Image Digest

A digest identifies image content.

Example:

```bash
docker pull nginx:1.27

docker image inspect nginx:1.27
```

For production deployments, a digest reference provides stronger artifact identity:

```text
nginx@sha256:...
```

# 🗁 Git Tag Versioning

Git tags identify specific commits and are commonly used to mark software releases.

### 🖆 Create a Release Tag

```bash
git tag v2.5.0
```

Push the tag:

```bash
git push origin v2.5.0
```

### 🖆 Create an Annotated Tag

Annotated tags contain metadata such as the tagger, date, and message.

```bash
git tag -a v2.5.0 -m "Release version 2.5.0"
```

Push it:

```bash
git push origin v2.5.0
```

### 🖆 List Tags

```bash
git tag
```

### 🖆 Inspect a Tag

```bash
git show v2.5.0
```

### 🖆 Delete a Local Tag

```bash
git tag -d v2.5.0
```

### 🖆 Delete a Remote Tag

```bash
git push origin --delete v2.5.0
```

Release tags should be protected through repository policies when they are used as authoritative production release identifiers.

# 🗁 Automated Version Management

Version numbers can be managed manually or generated through automated release workflows.

Automation can reduce human error and enforce consistent versioning policies.

### 🖆 Manual Version Management

Developers explicitly update version fields.

Example:

```json
{
  "version": "2.5.1"
}
```

Advantages:

* Simple.
* Easy to understand.
* Full control over version changes.

Disadvantages:

* Human error is possible.
* Version updates may be forgotten.
* Requires consistent team processes.

### 🖆 Automated Version Management

Release automation can determine the next version from commit metadata, release rules, or an explicit release decision.

Common tools include:

* semantic-release.
* Changesets.
* release-please.
* npm version.
* standard-version.

### 🖆 npm Version Commands

Patch release:

```bash
npm version patch
```

Minor release:

```bash
npm version minor
```

Major release:

```bash
npm version major
```

npm updates the package version and normally creates a Git commit and tag, subject to repository configuration.

### 🖆 Example: Automated Release Flow

```mermaid
flowchart TD
    A[Developer Commits] --> B[Pull Request]
    B --> C[Code Review]
    C --> D[Merge to Main]
    D --> E[Analyze Changes]
    E --> F[Determine Version]
    F --> G[Update Version]
    G --> H[Create Git Tag]
    H --> I[Build Artifact]
    I --> J[Publish Release]
```

# 🗁 Breaking Changes and Deprecation

A breaking change is a modification that causes existing consumers to stop working correctly without changes to their code or configuration.

Deprecation is the process of marking functionality as discouraged or scheduled for removal.

### 🖆 Deprecation Lifecycle

A typical deprecation lifecycle includes:

1. Identify functionality that should be replaced.
2. Introduce an alternative.
3. Mark the old functionality as deprecated.
4. Communicate migration requirements.
5. Provide a reasonable migration period.
6. Remove the old functionality in an appropriate breaking release.

### 🖆 Example: Deprecated API

Old endpoint:

```http
GET /api/v1/users
```

New endpoint:

```http
GET /api/v2/users
```

The old endpoint may remain available temporarily while consumers migrate.

### 🖆 Compatibility Strategy

Useful practices include:

* Maintaining backward-compatible APIs.
* Supporting multiple API versions when necessary.
* Publishing migration guides.
* Providing deprecation notices.
* Testing older clients.
* Communicating end-of-support dates.

# 🗁 Versioning Best Practices

### 🖆 Use a Consistent Convention

Choose a versioning strategy and apply it consistently across releases.

### 🖆 Follow Semantic Versioning for Public APIs

Use major, minor, and patch components according to compatibility changes.

### 🖆 Avoid Reusing Released Versions

Once a version has been published, do not silently replace its contents.

Publish a new version when changes are required.

### 🖆 Connect Versions to Source Control

Use Git tags and commit identifiers to maintain release traceability.

### 🖆 Use Immutable Build Artifacts

Promote the same tested artifact through environments.

### 🖆 Maintain Changelogs

Document features, fixes, breaking changes, and security updates.

### 🖆 Communicate Breaking Changes

Provide migration documentation and sufficient notice.

### 🖆 Avoid Ambiguous Tags

Do not depend exclusively on mutable tags such as `latest` for production deployments.

### 🖆 Automate Version Validation

Use CI/CD checks to ensure version metadata and release tags follow the project's rules.

### 🖆 Keep Versioning Independent from Deployment Frequency

A deployment does not always require a new public application version. Internal deployments may reuse the same immutable release artifact.

# 🗁 Practical Exercises

### 🖆 Exercise: Semantic Versioning

1. Create a sample application.
2. Set its initial version to `1.0.0`.
3. Add a backward-compatible feature.
4. Determine the next version.
5. Fix a bug.
6. Determine the next version.
7. Introduce a breaking API change.
8. Determine the next version.

### 🖆 Exercise: Git Release Tags

1. Create a Git repository.
2. Make several commits.
3. Create an annotated tag named `v1.0.0`.
4. Push the tag to GitHub.
5. Inspect the tag.
6. Create a `v1.1.0` tag.
7. Verify both tags in the remote repository.

### 🖆 Exercise: Docker Image Versioning

1. Build a Docker image.
2. Tag it with a semantic version.
3. Tag it with a Git commit identifier.
4. Push both tags to a registry.
5. Inspect the image digest.
6. Deploy the image using its digest.
7. Document the relationship between the source commit and artifact.

### 🖆 Exercise: API Versioning

1. Create an API with a `/api/v1` route.
2. Implement a second version with `/api/v2`.
3. Introduce a breaking response change.
4. Keep the old API available.
5. Test both API versions.
6. Document the migration process.
7. Define a deprecation policy for the old version.

# 🗁 Key Takeaways

* Software versioning identifies releases and tracks changes.
* Semantic Versioning uses `MAJOR.MINOR.PATCH`.
* Major versions indicate incompatible changes.
* Minor versions introduce backward-compatible functionality.
* Patch versions contain backward-compatible fixes.
* Pre-release identifiers support alpha, beta, and release candidate builds.
* Build metadata provides additional build information without changing SemVer precedence.
* Calendar and sequential versioning are alternatives for different release models.
* API versioning helps maintain compatibility for existing consumers.
* Docker tags and image digests identify deployable artifacts.
* Git tags connect releases to source code commits.
* Automated version management improves release consistency.
* Deprecation policies provide a controlled path for removing old functionality.
