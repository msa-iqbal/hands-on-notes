# Changelogs

A changelog is a document that records notable changes made to a software project across its versions.

It helps developers, users, maintainers, and stakeholders understand how software evolves over time.

A changelog typically records:

* New features.
* Improvements.
* Bug fixes.
* Breaking changes.
* Security updates.
* Deprecated functionality.
* Removed features.
* Dependency updates.

Changelogs are particularly important for libraries, frameworks, APIs, applications, and other software that releases multiple versions.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose of changelogs.
* Distinguish changelogs from commit histories and release notes.
* Follow the Keep a Changelog convention.
* Apply Semantic Versioning.
* Organize changes into meaningful categories.
* Write clear and useful changelog entries.
* Document breaking changes and deprecations.
* Maintain changelogs during development and releases.
* Automate changelog generation where appropriate.

# 🗁 What Is a Changelog?

### 🖆 Definition

A changelog is a human-readable record of notable changes introduced in a project over time.

It provides a summarized history of changes organized by version or release.

A common filename is:

```text
CHANGELOG.md
```

Other possible filenames include:

```text
CHANGES.md
HISTORY.md
RELEASES.md
```

`CHANGELOG.md` is a widely recognized convention.

### 🖆 Example

```markdown
# Changelog

## [2.1.0] - 2026-11-20

### 🖆 Added

- Added support for passwordless authentication.
- Added a new reporting endpoint.

### 🖆 Changed

- Improved API response validation.

### 🖆 Fixed

- Fixed an issue with expired access tokens.

## [2.0.0] - 2026-10-15

### 🖆 Changed

- Replaced the legacy authentication interface.

### 🖆 Removed

- Removed deprecated login endpoints.
```

This format allows readers to identify changes without inspecting every commit.

# 🗁 Why Changelogs Matter

### 🖆 User Awareness

Users can understand what changed between software versions.

They can identify new functionality, bug fixes, and removed features.

### 🖆 Upgrade Planning

Changelogs help users evaluate whether an upgrade requires code changes or configuration updates.

### 🖆 Developer Collaboration

A changelog provides a shared record of significant project changes.

### 🖆 Release Management

Release managers can use changelogs to prepare release announcements and communicate changes.

### 🖆 Troubleshooting

When a problem appears after an upgrade, a changelog helps identify potentially relevant changes.

### 🖆 Compatibility Management

Breaking changes, deprecations, and migration requirements can be communicated before users upgrade.

### 🖆 Project Transparency

A well-maintained changelog makes the evolution of a project visible and understandable.

# 🗁 Changelog vs. Commit History vs. Release Notes

These documents serve related but different purposes.

| Document | Primary Purpose | Audience |
|---|---|---|
| Changelog | Record notable changes over versions | Users and developers |
| Commit history | Record individual source-control changes | Developers |
| Release notes | Explain a particular release and its impact | Users and stakeholders |

### 🖆 Commit History

Commit history records individual changes made through version control.

Example:

```text
feat: add password reset endpoint
fix: handle expired refresh tokens
refactor: simplify authentication middleware
test: add password reset integration tests
```

These entries are useful for developers but may contain implementation details that are not meaningful to end users.

### 🖆 Changelog

A changelog summarizes important changes.

Example:

```markdown
### 🖆 Added

- Added password reset functionality.

### 🖆 Fixed

- Fixed refresh token expiration handling.
```

### 🖆 Release Notes

Release notes provide additional context about a particular release.

They may include:

* Release highlights.
* Upgrade instructions.
* Known issues.
* Migration requirements.
* Important announcements.
* Links to detailed documentation.

A changelog can serve as the source for release notes, but the two do not need to contain identical information.

# 🗁 Changelog Formats

### 🖆 Keep a Changelog

Keep a Changelog is a widely used convention for maintaining human-readable changelogs.

It recommends organizing entries into categories such as:

* Added.
* Changed.
* Deprecated.
* Removed.
* Fixed.
* Security.

The convention encourages documenting changes that matter to users rather than copying every commit message.

### 🖆 Example Structure

```markdown
# Changelog

All notable changes to this project are documented here.

The format follows Keep a Changelog.
The project adheres to Semantic Versioning.

## [Unreleased]

### 🖆 Added

### 🖆 Changed

### 🖆 Deprecated

### 🖆 Removed

### 🖆 Fixed

### 🖆 Security

## [1.0.0] - 2026-01-01

### 🖆 Added

- Initial stable release.
```

### 🖆 Custom Changelog Formats

Some projects use different categories or structures.

For example:

```markdown
## Version 3.2.0

### 🖆 Features

### 🖆 Improvements

### 🖆 Bug Fixes

### 🖆 Security

### 🖆 Migration Notes
```

The format matters less than consistency, accuracy, and readability.

# 🗁 Keep a Changelog Categories

### 🖆 Added

Use this category for newly introduced features and capabilities.

Example:

```markdown
### 🖆 Added

- Added support for OAuth 2.0 authentication.
- Added CSV export for reports.
- Added a health-check endpoint.
```

### 🖆 Changed

Use this category for changes to existing functionality that are not necessarily breaking.

Example:

```markdown
### 🖆 Changed

- Improved database query performance.
- Updated the default pagination limit.
- Changed the dashboard layout.
```

If a change breaks compatibility, clearly identify it as breaking.

### 🖆 Deprecated

Use this category for functionality that is still available but scheduled for removal.

Example:

```markdown
### 🖆 Deprecated

- Deprecated the legacy authentication endpoint.
  Use `/api/v2/auth/login` instead.
```

Include the replacement and expected removal timeline when known.

### 🖆 Removed

Use this category for functionality removed from the project.

Example:

```markdown
### 🖆 Removed

- Removed the deprecated `/api/v1/auth/login` endpoint.
- Removed support for Node.js 18.
```

### 🖆 Fixed

Use this category for bug fixes.

Example:

```markdown
### 🖆 Fixed

- Fixed incorrect pagination when a page contains no results.
- Fixed duplicate email notifications during retries.
```

### 🖆 Security

Use this category for security-related changes.

Example:

```markdown
### 🖆 Security

- Updated the authentication dependency to address a security vulnerability.
- Enforced stricter validation for uploaded files.
```

Do not expose exploit details, secret values, or sensitive vulnerability information before coordinated disclosure is appropriate.

# 🗁 Semantic Versioning

### 🖆 What Is Semantic Versioning?

Semantic Versioning, commonly called SemVer, is a versioning convention that communicates the compatibility impact of software changes.

A standard version follows this format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.1
```

Where:

* MAJOR: incompatible API changes.
* MINOR: backward-compatible functionality additions.
* PATCH: backward-compatible bug fixes.

### 🖆 Major Version

Increase the major version when introducing incompatible changes to the public API.

Example:

```text
1.8.5 → 2.0.0
```

Typical reasons include:

* Removing public methods.
* Changing required parameters.
* Changing response structures incompatibly.
* Removing supported configuration options.
* Changing behavior in a way that breaks existing consumers.

### 🖆 Minor Version

Increase the minor version when adding backward-compatible functionality.

Example:

```text
2.3.1 → 2.4.0
```

Typical reasons include:

* Adding new API endpoints.
* Adding optional configuration.
* Introducing new public methods.
* Adding new features without breaking existing behavior.

### 🖆 Patch Version

Increase the patch version for backward-compatible fixes.

Example:

```text
2.4.1 → 2.4.2
```

Typical reasons include:

* Fixing bugs.
* Correcting validation.
* Improving internal implementation.
* Fixing non-breaking performance problems.

### 🖆 Version Comparison

| Previous Version | New Version | Change Type |
|---|---|---|
| 1.2.3 | 2.0.0 | Major |
| 1.2.3 | 1.3.0 | Minor |
| 1.2.3 | 1.2.4 | Patch |

### 🖆 Pre-release Versions

Semantic Versioning also supports pre-release identifiers.

Examples:

```text
2.0.0-alpha.1
2.0.0-beta.1
2.0.0-rc.1
```

These indicate versions that precede the final release.

### 🖆 Build Metadata

Build metadata can be appended using a plus sign.

Example:

```text
2.0.0+build.125
```

Build metadata does not affect SemVer precedence.

# 🗁 Writing Good Changelog Entries

### 🖆 Describe the Impact

Explain what changed from the perspective of the user or developer.

Weak entry:

```markdown
- Updated authentication service.
```

Better entry:

```markdown
- Added refresh token rotation to improve session security.
```

### 🖆 Be Specific

Avoid vague descriptions.

Weak:

```markdown
- Fixed several bugs.
```

Better:

```markdown
- Fixed an issue where expired access tokens were accepted by the profile endpoint.
```

### 🖆 Use Clear Language

Write short, direct sentences.

Avoid unnecessary internal implementation details unless they help users understand the change.

### 🖆 Mention Affected Areas

Identify the affected functionality when useful.

Example:

```markdown
- Fixed incorrect tax calculations in the order checkout process.
```

### 🖆 Link Relevant Issues and Pull Requests

References help readers investigate a change.

Example:

```markdown
- Fixed duplicate notification delivery ([#142](https://github.com/example/project/issues/142)).
```

Use real project references rather than placeholder issue numbers in published changelogs.

### 🖆 Avoid Duplicate Entries

Each change should appear once in the appropriate category.

### 🖆 Keep Entries User-Focused

The changelog should describe meaningful outcomes, not reproduce the entire commit history.

# 🗁 Documenting Breaking Changes

### 🖆 What Is a Breaking Change?

A breaking change is a modification that can cause existing users or integrations to stop working without adaptation.

Examples:

* Removing an API endpoint.
* Changing a required parameter.
* Changing a public function signature.
* Changing an incompatible response structure.
* Removing a configuration option.
* Increasing the minimum supported runtime version.

### 🖆 Example

```markdown
## [3.0.0] - 2026-11-20

### 🖆 Breaking Changes

- Removed the legacy `/api/v1/users` endpoint.
  Use `/api/v2/users` instead.

- Changed the authentication configuration.
  The `secret` option is now required.
```

### 🖆 Include Migration Instructions

A breaking change should explain how users can adapt.

Example:

```markdown
### 🖆 Migration Guide

Previous configuration:

```typescript
createClient({
  token: "example"
});
```

New configuration:

```typescript id="1zsk1k"
createClient({
  accessToken: "example"
});
```

```

### 🖆 Document Compatibility

Explain relevant compatibility changes, including:

- Supported runtime versions.
- Database schema changes.
- Configuration changes.
- API version changes.
- Dependency requirements.

# 🗁 Documenting Deprecations

### 🖆 What Is Deprecation?

Deprecation indicates that a feature remains available but should no longer be used for new development.

It may be removed in a future release.

### 🖆 Deprecation Example

```markdown
## [2.5.0] - 2026-11-20

### 🖆 Deprecated

- Deprecated `legacyLogin()`.
  Use `authenticate()` instead.

  The deprecated function remains available during the
  2.x release series.
```

### 🖆 Good Deprecation Communication

Document:

* Deprecated functionality.
* Recommended replacement.
* Reason for deprecation.
* Expected removal version or timeline, if known.
* Migration instructions.

Deprecation should give users a reasonable opportunity to migrate.

# 🗁 Unreleased Changes

### 🖆 What Is an Unreleased Section?

An Unreleased section records notable changes that have not yet been included in a published version.

It provides a working area for changes accumulated during development.

Example:

```markdown
# Changelog

## [Unreleased]

### 🖆 Added

- Added bulk task export.

### 🖆 Changed

- Improved API request validation.

### 🖆 Fixed

- Fixed incorrect task sorting.
```

### 🖆 Why Use It?

It helps teams:

* Collect changes during development.
* Prepare release documentation.
* Identify missing changelog entries.
* Review changes before publishing a version.

### 🖆 Releasing Unreleased Changes

When preparing a release:

1. Review all changes.
2. Remove entries that are no longer relevant.
3. Verify compatibility impact.
4. Add the release version.
5. Add the release date.
6. Create a new Unreleased section.

# 🗁 Changelog Maintenance Workflow

### 🖆 Development Workflow

Developers identify notable changes and update the Unreleased section.

The update may be included in the same pull request as the code change.

### 🖆 Review Workflow

Reviewers verify that the changelog entry:

* Describes the actual change.
* Uses the correct category.
* Explains breaking changes.
* Includes migration information where necessary.
* Does not disclose sensitive information.

### 🖆 Release Workflow

Release managers review the Unreleased section and prepare the versioned entry.

### 🖆 Workflow Diagram

```mermaid
flowchart TD
    A["Developer makes a change"] --> B["Determine whether it is noteworthy"]
    B --> C{"User-visible or operationally significant?"}
    C -->|"No"| D["No changelog entry required"]
    C -->|"Yes"| E["Add entry to Unreleased"]
    E --> F["Review and merge changes"]
    F --> G["Prepare release"]
    G --> H["Verify changelog entries"]
    H --> I["Assign version and release date"]
    I --> J["Publish release"]
    J --> K["Start new Unreleased section"]
```

# 🗁 Changelog Automation

### 🖆 Why Automate Changelogs?

Automation can reduce repetitive work and improve consistency.

However, generated changelogs still need meaningful descriptions and review.

### 🖆 Conventional Commits

Conventional Commits defines a structured commit message format.

Example:

```text
<type>[optional scope]: <description>
```

Common types include:

* `feat`: New feature.
* `fix`: Bug fix.
* `docs`: Documentation changes.
* `refactor`: Code restructuring.
* `test`: Testing changes.
* `build`: Build system changes.
* `ci`: Continuous integration changes.
* `perf`: Performance improvements.
* `chore`: Maintenance tasks.

### 🖆 Examples

```text
feat(auth): add password reset endpoint

fix(api): handle missing pagination parameters

docs(readme): improve installation instructions

refactor(order): simplify order validation
```

### 🖆 Breaking Change Indicator

A breaking change can be identified using an exclamation mark:

```text
feat(api)!: replace legacy authentication endpoint
```

It can also be described in a footer:

```text
feat(api): change user response structure

BREAKING CHANGE: The user response now returns
profile information inside a nested object.
```

### 🖆 Automated Changelog Tools

Common tools include:

* Conventional Changelog.
* Release Please.
* semantic-release.
* Changesets.
* GitHub Releases.

Choose a tool based on the project's language, release process, and repository workflow.

### 🖆 Manual Review Is Still Important

Automated tools can classify commits and generate release entries, but commit messages do not always explain user impact.

Review generated changelogs before publishing them.

# 🗁 Changelog for Different Project Types

### 🖆 Backend Applications

Document:

* API changes.
* Authentication changes.
* Database migrations.
* Configuration changes.
* Dependency updates.
* Performance improvements.
* Security fixes.

### 🖆 Frontend Applications

Document:

* UI changes.
* New features.
* Browser compatibility.
* Accessibility improvements.
* Removed components.
* Configuration changes.

### 🖆 Libraries and Packages

Document:

* Public API changes.
* New exported functions.
* Deprecated methods.
* Dependency compatibility.
* Runtime support.
* Breaking changes.

### 🖆 Infrastructure Projects

Document:

* Infrastructure changes.
* Deployment changes.
* Environment configuration.
* Database infrastructure.
* Security policy updates.
* Monitoring changes.

### 🖆 Internal Applications

Internal changelogs can focus on changes relevant to developers, support teams, and operations staff.

They should still distinguish important user-visible changes from internal maintenance.

# 🗁 Changelog Best Practices

### 🖆 Maintain a Consistent Format

Use the same headings, categories, and version format throughout the project.

### 🖆 Organize by Version

Each published version should have a clear version number and release date.

### 🖆 Focus on Notable Changes

Do not include every commit or formatting adjustment.

### 🖆 Explain Breaking Changes

Clearly identify incompatible changes and provide migration guidance.

### 🖆 Include Relevant References

Link to issues, pull requests, migration guides, and detailed documentation.

### 🖆 Keep Entries Concise

Use short descriptions that communicate the impact of each change.

### 🖆 Review Before Release

Verify that entries are accurate and complete before publishing.

### 🖆 Preserve Historical Entries

Avoid rewriting historical release information without a clear reason.

### 🖆 Keep Security Information Appropriate

Coordinate sensitive vulnerability disclosures instead of publishing exploitable details prematurely.

### 🖆 Make the Changelog Discoverable

Link it from the root README and release documentation.

# 🗁 Common Changelog Mistakes

### 🖆 Recording Every Commit

A changelog becomes a long, noisy list of internal implementation details.

**Improvement:** Record notable changes that matter to users or maintainers.

### 🖆 Vague Descriptions

Entries such as "improvements" and "bug fixes" provide little value.

**Improvement:** Explain what changed and which behavior was affected.

### 🖆 Missing Breaking Changes

Users upgrade without realizing that existing integrations may stop working.

**Improvement:** Identify incompatible changes clearly and provide migration instructions.

### 🖆 Incorrect Version Numbers

The selected version does not reflect the compatibility impact.

**Improvement:** Follow Semantic Versioning where applicable.

### 🖆 Missing Release Dates

Readers cannot easily determine when a version was published.

**Improvement:** Add release dates using a consistent format.

### 🖆 Outdated Unreleased Section

Changes are published without being transferred into a versioned release entry.

**Improvement:** Include changelog review in the release process.

### 🖆 Duplicate Entries

The same change appears multiple times.

**Improvement:** Consolidate related entries during release preparation.

### 🖆 No Migration Guidance

Breaking changes are described without explaining how to adapt.

**Improvement:** Link to a migration guide or include concise upgrade steps.

# 🗁 Practical Project: Maintain a Changelog

### 🖆 Project Scenario

You maintain a Task Management API.

The project currently has version `1.4.0`.

The development team introduces these changes:

* Adds bulk task export.
* Fixes incorrect pagination.
* Improves database query performance.
* Deprecates the legacy authentication endpoint.
* Removes an unsupported configuration option in the next major release.
* Adds support for a newer Node.js runtime.

### 🖆 Documentation Tasks

**Create a Changelog**

Create a root-level `CHANGELOG.md`.

**Add Unreleased Changes**

Place current changes into appropriate categories.

**Classify Changes**

Determine which changes are additions, modifications, fixes, and deprecations.

**Identify Breaking Changes**

Decide whether removing the configuration option requires a major version increase.

**Write Migration Instructions**

Explain how users should replace the deprecated authentication endpoint.

**Prepare a Release**

Choose an appropriate version number based on compatibility impact.

**Review the Changelog**

Ensure that every entry is clear, accurate, and relevant.

### 🖆 Suggested Changelog Structure

```markdown
# Changelog

All notable changes to this project are documented here.

## [Unreleased]

### 🖆 Added

- Added bulk task export.

### 🖆 Changed

- Improved database query performance.
- Added support for a newer Node.js runtime.

### 🖆 Deprecated

- Deprecated the legacy authentication endpoint.

### 🖆 Fixed

- Fixed incorrect pagination.

## [1.4.0] - 2026-11-01

### 🖆 Added

- Introduced task filtering and sorting.
```

The version and date above are illustrative. Determine the actual release version and date from the project's release history.

# 🗁 Changelog Review Checklist

### 🖆 Content

* [ ] Notable changes are documented.
* [ ] Entries are concise and specific.
* [ ] Changes use appropriate categories.
* [ ] Duplicate entries are removed.
* [ ] User impact is explained.

### 🖆 Versioning

* [ ] Version numbers follow the project's versioning policy.
* [ ] Breaking changes are identified.
* [ ] Release dates are correct.
* [ ] Pre-release versions are clearly identified when applicable.

### 🖆 Compatibility

* [ ] Deprecated functionality is documented.
* [ ] Removed functionality is identified.
* [ ] Migration instructions are included where necessary.
* [ ] Runtime and dependency compatibility changes are documented.

### 🖆 Maintenance

* [ ] Unreleased changes are reviewed.
* [ ] Historical entries are preserved.
* [ ] References point to valid issues or pull requests.
* [ ] Security information is appropriate.
* [ ] Changelog is linked from the README.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a changelog?
2. How does a changelog differ from a commit history?
3. What is the difference between a changelog and release notes?
4. What does the Keep a Changelog convention recommend?
5. What types of changes belong under the Added category?
6. When should a change be documented as Deprecated?
7. What is a breaking change?
8. What information should accompany a breaking change?
9. What does MAJOR.MINOR.PATCH represent?
10. When should a patch version be increased?
11. What is the purpose of an Unreleased section?
12. What are Conventional Commits?
13. How can automated changelog tools improve release workflows?
14. Why should generated changelogs be reviewed?
15. Why is it important to preserve historical changelog entries?

### 🖆 Practical Exercises

**Exercise: Analyze an Existing Changelog**

Choose an open-source project and review its changelog.

Identify its versioning convention, categories, and breaking-change documentation.

**Exercise: Write Changelog Entries**

Given a list of feature additions, fixes, and improvements, create meaningful changelog entries.

**Exercise: Document a Breaking Change**

Choose an API modification that breaks compatibility.

Write a changelog entry and a migration guide.

**Exercise: Apply Semantic Versioning**

Given several software changes, determine whether each requires a major, minor, or patch version increase.

Explain your reasoning.

**Exercise: Automate Changelog Generation**

Configure a Conventional Commits workflow using an appropriate release automation tool.

Generate a draft changelog and review its accuracy.

# 🗁 Key Takeaways

* A changelog records notable changes across software versions.
* It helps users and developers understand how a project evolves.
* Keep a Changelog provides a consistent structure for documenting changes.
* Semantic Versioning communicates compatibility impact through major, minor, and patch versions.
* Changelog entries should be concise, specific, and user-focused.
* Breaking changes require clear explanations and migration guidance.
* Deprecation gives users an opportunity to transition before removal.
* An Unreleased section collects changes before publication.
* Conventional Commits and release automation can simplify changelog generation.
* Generated entries should be reviewed before release.
* A maintained changelog improves transparency, upgrade planning, troubleshooting, and release management.
