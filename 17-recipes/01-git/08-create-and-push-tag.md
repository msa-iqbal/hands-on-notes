# Create and Push Git Tags

Git tags are references that identify specific points in a repository's history. They are commonly used to mark software releases, version milestones, production deployments, and important project states.

Unlike branches, tags are generally intended to remain fixed at the commit they identify. This makes them useful for tracking released versions such as `v1.0.0`, `v2.1.0`, or `v3.0.0`.

This recipe explains how to create, inspect, manage, push, fetch, and delete Git tags, including annotated tags, lightweight tags, and release-versioning workflows.

# 🗁 Understand Git Tags

A Git tag is a reference to a specific Git object, usually a commit.

For example:

```text
A --- B --- C --- D --- E
              ^
            v1.0.0
```

The tag `v1.0.0` identifies commit `C`, even when the branch continues to receive new commits.

Tags are commonly used for:

* Marking software releases.
* Identifying production deployment versions.
* Maintaining release history.
* Referencing stable application versions.
* Creating reproducible release points.
* Connecting source-code versions with published packages.

# 🗁 Understand Lightweight and Annotated Tags

Git supports two primary tag types.

**Lightweight tags**

A lightweight tag is a simple reference to a commit.

Create one with:

```bash
git tag v1.0.0
```

It stores only the tag reference and does not create a separate annotated tag object.

Lightweight tags are useful for temporary or private references.

**Annotated tags**

An annotated tag is a separate Git object containing metadata such as:

* Tag name.
* Tagging user.
* Tagging date.
* Tag message.
* Optional cryptographic signature.

Create one with:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

Annotated tags are generally recommended for published releases because they provide release metadata and can be signed.

# 🗁 Inspect Existing Tags

List all tags:

```bash
git tag
```

List tags matching a pattern:

```bash
git tag -l "v1.*"
```

List tags in sorted order:

```bash
git tag --sort=version:refname
```

List tags in descending version order:

```bash
git tag --sort=-version:refname
```

Display tag details:

```bash
git show v1.0.0
```

Inspect the commit referenced by a tag:

```bash
git rev-parse v1.0.0
```

Display the commit associated with a tag:

```bash
git log -1 --oneline v1.0.0
```

# 🗁 Create a Lightweight Tag

A lightweight tag points directly to the current commit.

First, inspect the current branch and commit:

```bash
git status
git log -1 --oneline
```

Create the tag:

```bash
git tag v1.0.0
```

Verify it:

```bash
git tag --list
git show v1.0.0
```

The tag points to the commit checked out when the command was executed.

# 🗁 Create an Annotated Tag

Create an annotated tag with a message:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

Inspect the tag:

```bash
git show v1.0.0
```

Display the tag object:

```bash
git cat-file -p v1.0.0
```

Example annotated tag metadata:

```text
object 4a7b2c1...
type commit
tag v1.0.0
tagger Developer <developer@example.com> ...

Release version 1.0.0
```

The tag object records the referenced object, tag name, tagger information, and message.

# 🗁 Tag a Specific Commit

Tags do not have to point to the current commit.

Find the commit:

```bash
git log --oneline
```

Example:

```text
a81c2d4 Add payment reporting
b72d3e5 Fix authentication issue
c63e4f6 Update API validation
d54f5a7 Initial application setup
```

Create an annotated tag for a specific commit:

```bash
git tag -a v1.0.0 b72d3e5 -m "Release version 1.0.0"
```

Verify the target:

```bash
git show v1.0.0
```

This is useful when preparing a release from a previously completed commit.

# 🗁 Create a Signed Tag

Git can create cryptographically signed annotated tags using GPG or supported signing configurations.

Create a signed tag:

```bash
git tag -s v1.0.0 -m "Signed release version 1.0.0"
```

Verify the signature:

```bash
git tag -v v1.0.0
```

Signing requires an appropriately configured signing key and Git signing environment.

To configure GPG signing globally:

```bash
git config --global user.signingkey YOUR_GPG_KEY_ID
git config --global gpg.program gpg
```

Enable automatic signing of annotated tags:

```bash
git config --global tag.gpgSign true
```

The signing key must be available to the user running Git.

# 🗁 Understand Semantic Versioning

Many software projects use Semantic Versioning to name releases.

The standard format is:

```text
MAJOR.MINOR.PATCH
```

For example:

```text
v2.4.1
```

Each component has a specific meaning:

| Component | Meaning | Example |
|---|---|---|
| MAJOR | Incompatible API changes | `v2.0.0` |
| MINOR | Backward-compatible functionality | `v2.4.0` |
| PATCH | Backward-compatible bug fixes | `v2.4.1` |

Typical version progression:

```text
v1.0.0
v1.0.1
v1.1.0
v1.2.0
v2.0.0
```

Pre-release versions can include identifiers:

```text
v2.0.0-alpha.1
v2.0.0-beta.1
v2.0.0-rc.1
```

Build metadata can also be included:

```text
v2.0.0+build.25
```

Build metadata does not affect Semantic Versioning precedence.

Git itself does not enforce Semantic Versioning. It is a versioning convention adopted by the project.

# 🗁 Push a Single Tag to Remote

Creating a tag locally does not automatically publish it to the remote repository.

Push one tag:

```bash
git push origin v1.0.0
```

This publishes the specified tag to `origin`.

Verify the remote tag:

```bash
git ls-remote --tags origin
```

You can also inspect the remote repository's tag list through its hosting platform.

# 🗁 Push All Local Tags

To publish all local tags:

```bash
git push origin --tags
```

This pushes tags that are not already present on the remote.

Be careful when using this command in repositories containing temporary, experimental, or private tags.

For controlled release workflows, pushing a specific tag is often preferable.

# 🗁 Push Tags with Git Push Follow Tags

Git supports pushing annotated tags associated with commits being pushed.

For example:

```bash
git push --follow-tags origin main
```

This pushes the current branch and annotated tags reachable from the commits being pushed, when those tags are not already present on the remote.

Unlike `--tags`, `--follow-tags` does not push every local tag. It is useful when publishing a branch together with its relevant annotated release tags.

# 🗁 Fetch Tags from Remote

Fetch tags from the remote repository:

```bash
git fetch origin --tags
```

List the available tags:

```bash
git tag
```

Fetch all remote branches and tags:

```bash
git fetch origin --prune --prune-tags
```

Use pruning options carefully. They can remove local references that no longer exist on the remote.

To inspect remote tags without fetching them:

```bash
git ls-remote --tags origin
```

# 🗁 Checkout a Tag

To inspect the code at a particular tag:

```bash
git checkout v1.0.0
```

This usually places Git in a detached HEAD state because a tag is not a branch.

You can inspect the tagged version, run tests, or investigate historical behavior.

Check the state:

```bash
git status
```

Git may report:

```text
HEAD detached at v1.0.0
```

Avoid making ordinary development commits in detached HEAD unless you intentionally plan to preserve them with a branch or another reference.

# 🗁 Create a Branch from a Tag

To continue development from a tagged version, create a branch:

```bash
git switch -c hotfix/v1.0.1 v1.0.0
```

This creates a new branch starting at the tagged commit.

Alternatively:

```bash
git checkout -b hotfix/v1.0.1 v1.0.0
```

Verify the branch:

```bash
git branch --show-current
git log -1 --oneline
```

This is useful for preparing maintenance releases from an older version.

# 🗁 Rename a Tag

Git does not provide a direct tag-rename command.

Rename a local tag by creating a new tag at the same commit and deleting the old one.

Inspect the existing tag:

```bash
git rev-parse v1.0.0
```

Create the replacement tag:

```bash
git tag v1.0.1 v1.0.0
```

For an annotated tag, recreate the annotated tag if you need to preserve the tag type and message:

```bash
git tag -a v1.0.1 v1.0.0 -m "Release version 1.0.1"
```

Delete the old local tag:

```bash
git tag -d v1.0.0
```

Verify the new tag:

```bash
git show v1.0.1
```

Renaming a published tag also requires updating the remote repository. Coordinate with collaborators because changing published tags can disrupt release references.

# 🗁 Delete a Local Tag

Delete a local tag:

```bash
git tag -d v1.0.0
```

Verify its removal:

```bash
git tag --list
```

Deleting a local tag does not delete the corresponding remote tag.

# 🗁 Delete a Remote Tag

Delete a tag from the remote repository:

```bash
git push origin --delete v1.0.0
```

An alternative syntax is:

```bash
git push origin :refs/tags/v1.0.0
```

Verify the remote tag list:

```bash
git ls-remote --tags origin
```

Remote tag deletion affects everyone using that repository. Coordinate with collaborators before removing a published release tag.

# 🗁 Replace an Existing Tag

By default, Git refuses to create a tag if the name already exists.

If a tag must be moved to another commit, use the force option deliberately.

Delete and recreate the local tag:

```bash
git tag -d v1.0.0
git tag -a v1.0.0 -m "Updated release version 1.0.0"
```

Alternatively, force-update the local tag:

```bash
git tag -fa v1.0.0 -m "Updated release version 1.0.0"
```

Update the remote tag:

```bash
git push --force origin v1.0.0
```

Moving an existing published tag is generally discouraged because users may already depend on the original commit.

For important releases, prefer creating a new version rather than rewriting an existing release tag.

# 🗁 Configure Git Tag Sorting

Git can sort tags using version-aware ordering.

Sort tags by version:

```bash
git tag --sort=version:refname
```

Sort in reverse version order:

```bash
git tag --sort=-version:refname
```

Set version-aware sorting globally:

```bash
git config --global tag.sort version:refname
```

Now listing tags uses the configured sort order:

```bash
git tag
```

This is useful when a project has many releases.

# 🗁 Automate Release Tag Creation

A simple release workflow can use a shell script.

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

VERSION="${1:?Usage: ./release.sh v1.0.0}"

if git rev-parse -q --verify "refs/tags/${VERSION}" >/dev/null; then
    echo "Error: Tag ${VERSION} already exists."
    exit 1
fi

if [ -n "$(git status --porcelain)" ]; then
    echo "Error: Working tree is not clean."
    exit 1
fi

git tag -a "${VERSION}" -m "Release ${VERSION}"

git push origin "${VERSION}"

echo "Successfully published ${VERSION}"
```

Save the script as:

```text
scripts/release.sh
```

Make it executable:

```bash
chmod +x scripts/release.sh
```

Run it:

```bash
./scripts/release.sh v1.0.0
```

This example checks for an existing local tag and uncommitted changes before creating and pushing the release tag.

A production release process should also validate the version format, ensure the intended branch and commit are selected, run automated tests, and verify remote permissions.

# 🗁 Example Release Workflow

A typical release process might look like this:

```mermaid
flowchart TD
    A["Complete development"] --> B["Run tests and quality checks"]
    B --> C{"All checks pass?"}
    C -->|No| D["Fix issues"]
    D --> B
    C -->|Yes| E["Review release commit"]
    E --> F["Create annotated tag"]
    F --> G["Verify tag and commit"]
    G --> H["Push tag to remote"]
    H --> I["Build and publish release"]
    I --> J["Verify published release"]
```

A practical command sequence:

```bash
git switch main
git pull --ff-only origin main

npm test
npm run build

git log -1 --oneline

git tag -a v1.0.0 -m "Release version 1.0.0"

git show v1.0.0

git push origin v1.0.0
```

The test and build commands depend on the project's tooling and scripts.

# 🗁 Git Tags in CI/CD Pipelines

Tags are commonly used to trigger release pipelines.

For example, a GitHub Actions workflow can run when a version tag is pushed:

```yaml
name: Release

on:
  push:
    tags:
      - "v*"

jobs:
  release:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build
```

The workflow runs when a pushed tag matches the `v*` pattern.

The `fetch-depth: 0` setting retrieves full Git history and tags, which can be important for release tools that inspect repository history.

A production pipeline can extend this workflow to publish packages, build container images, create release notes, and deploy the tagged version.

Pin third-party GitHub Actions to verified commit SHAs when stronger supply-chain reproducibility is required.

# 🗁 Troubleshoot Common Tag Problems

| Problem | Cause | Solution |
|---|---|---|
| Tag is missing on remote | Tag was created locally but not pushed | Run `git push origin <tag>` |
| Tag already exists | The name is already used locally | Choose another version or deliberately replace it |
| Remote tag is missing locally | Tags have not been fetched | Run `git fetch origin --tags` |
| Wrong commit was tagged | Tag was created from an unintended HEAD | Inspect the tag and recreate it if appropriate |
| Tag points to an unexpected commit | Existing tag was moved or recreated | Compare the tag object and commit history |
| Checkout reports detached HEAD | A tag was checked out directly | Create a branch from the tag if development is required |
| Tag signature verification fails | Missing key, invalid signature, or trust issue | Inspect the signing key and signature details |
| Version tags appear out of order | Lexicographic sorting is being used | Use `--sort=version:refname` |
| Remote rejects tag deletion | Insufficient permission or repository policy | Check remote permissions and protection rules |
| CI/CD pipeline does not start | Tag pattern or workflow trigger does not match | Inspect workflow filters and pushed tag name |

# 🗁 Useful Git Tag Commands

| Command | Description |
|---|---|
| `git tag` | List local tags |
| `git tag -l "v1.*"` | Filter tags by pattern |
| `git tag -a v1.0.0 -m "Release"` | Create an annotated tag |
| `git tag v1.0.0` | Create a lightweight tag |
| `git tag -s v1.0.0 -m "Release"` | Create a signed tag |
| `git show v1.0.0` | Inspect a tag |
| `git rev-parse v1.0.0` | Resolve a tag to its object ID |
| `git tag --sort=version:refname` | Sort tags by version |
| `git push origin v1.0.0` | Push one tag |
| `git push origin --tags` | Push all local tags |
| `git push --follow-tags origin main` | Push branch and relevant annotated tags |
| `git fetch origin --tags` | Fetch remote tags |
| `git ls-remote --tags origin` | List remote tags |
| `git checkout v1.0.0` | Check out a tag |
| `git switch -c hotfix v1.0.0` | Create a branch from a tag |
| `git tag -d v1.0.0` | Delete a local tag |
| `git push origin --delete v1.0.0` | Delete a remote tag |
| `git tag -v v1.0.0` | Verify a signed tag |

# 🗁 Best Practices

* Prefer annotated tags for published software releases.
* Use Semantic Versioning when it fits the project's release policy.
* Create release tags only after tests and quality checks pass.
* Tag the exact commit intended for release.
* Verify the tag before pushing it.
* Push individual release tags when controlled publishing is required.
* Use signed tags when release authenticity and integrity are important.
* Avoid moving or deleting published release tags.
* Coordinate remote tag changes with collaborators.
* Keep release automation reproducible and auditable.
* Use consistent tag naming conventions across the repository.
* Ensure CI/CD workflows correctly handle tag-triggered builds.

# 🗁 Practical Checklist

Before creating a release tag:

* [ ] Switch to the intended release branch.
* [ ] Update the branch from its remote.
* [ ] Verify the working tree is clean.
* [ ] Run tests and build checks.
* [ ] Inspect the target commit.
* [ ] Confirm the version number.
* [ ] Check that the tag does not already exist.

When publishing:

* [ ] Create an annotated tag.
* [ ] Verify the tag message and target commit.
* [ ] Push the intended tag to the remote.
* [ ] Confirm that the remote tag exists.
* [ ] Verify that the release pipeline runs successfully.

After publishing:

* [ ] Confirm the release artifact or package.
* [ ] Verify deployment uses the intended version.
* [ ] Keep release notes and version history consistent.
* [ ] Avoid rewriting the published tag.

# 🗁 Summary

Git tags provide stable references to important commits, especially software releases.

The essential workflow is:

1. Identify the intended release commit.
2. Create an annotated tag.
3. Inspect and verify the tag.
4. Push the tag to the remote repository.
5. Use the tag in release and deployment workflows.

For example:

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
git show v1.0.0
git push origin v1.0.0
```

A consistent tagging strategy makes software releases easier to identify, reproduce, automate, and maintain.
