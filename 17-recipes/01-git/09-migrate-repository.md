# Migrate a Git Repository

Migrating a Git repository means transferring a project's source code, commit history, branches, tags, and relevant repository configuration from one hosting location or Git server to another.

Repository migration is commonly required when:

* Moving from GitHub to GitLab or another hosting platform.
* Transferring a repository between organizations or user accounts.
* Moving from a self-hosted Git server to a cloud-based service.
* Changing the repository's remote URL.
* Consolidating multiple repositories under one organization.
* Replacing an outdated Git server.
* Moving a project to a new server while preserving its history.

This recipe explains how to migrate Git repositories safely using Git commands, mirrors, bundles, and remote configuration.

# 🗁 Understand What Repository Migration Includes

A Git repository contains more than the latest source-code files.

A complete migration may need to preserve:

| Component | Description |
|---|---|
| Working tree | Current checked-out project files |
| Commit history | All reachable historical commits |
| Branches | Development and release branches |
| Tags | Release and version references |
| Remote references | References fetched from remote repositories |
| Git objects | Commits, trees, blobs, and annotated tags |
| Repository configuration | Local Git settings and remote definitions |
| Git LFS objects | Large files stored through Git Large File Storage |
| Submodules | References to separately maintained repositories |

A normal clone and push can transfer the main development history, branches, and tags, but it does not automatically migrate every hosting-platform feature or every item stored outside Git.

For example, issues, pull requests, merge requests, release attachments, branch protection rules, webhooks, access permissions, CI/CD variables, and project settings may require separate migration steps.

# 🗁 Inspect the Existing Repository

Before migration, inspect the repository.

Check the current directory:

```bash
pwd
```

Check the working-tree status:

```bash
git status
```

Display the current branch:

```bash
git branch --show-current
```

List local branches:

```bash
git branch
```

List remote-tracking branches:

```bash
git branch -r
```

List all branches:

```bash
git branch -a
```

List tags:

```bash
git tag --list
```

Inspect configured remotes:

```bash
git remote -v
```

Review recent history:

```bash
git log --oneline --graph --decorate --all -20
```

Check repository size:

```bash
du -sh .git
```

Check Git object statistics:

```bash
git count-objects -vH
```

These commands help establish the repository's current state and identify what needs to be preserved.

# 🗁 Prepare the Repository Before Migration

A clean working tree is recommended before migration.

Check for modified or untracked files:

```bash
git status --short
```

If required changes are not committed, commit them:

```bash
git add .
git commit -m "Prepare repository for migration"
```

Alternatively, preserve uncommitted changes separately if they should not become part of the repository history.

Check for ignored files:

```bash
git status --ignored --short
```

Review `.gitignore` to understand which files are intentionally excluded.

Do not assume that ignored configuration files, local environment files, build artifacts, or credentials will be transferred by Git.

Create an independent backup before performing a production migration.

# 🗁 Understand the Repository Migration Methods

There are several ways to migrate a Git repository.

| Method | Preserves | Typical use |
|---|---|---|
| Normal clone and push | Reachable branches and tags, subject to push configuration | Standard platform migration |
| Mirror clone and mirror push | Broad repository references and Git objects | Full Git repository transfer |
| Git bundle | Selected refs and reachable history | Offline or restricted-network transfer |
| Remote URL update | Existing local repository and its history | Changing the hosting location |
| Server-side import | Depends on the hosting platform | Platform-to-platform migration |

Choose a method according to the migration requirements.

For a complete Git-level migration, a mirror clone and mirror push are often the most straightforward approach.

# 🗁 Create a New Repository on the Destination

Before transferring the repository, create an empty destination repository on the new hosting platform or Git server.

For example, the source repository might be:

```text
https://github.com/old-org/project.git
```

The destination repository might be:

```text
https://gitlab.com/new-org/project.git
```

The destination should normally be empty.

Avoid initializing it with a README, license, or `.gitignore` when performing a mirror push. The destination should not contain unrelated commits that could conflict with the source references.

Record the destination URL:

```bash
DESTINATION_URL="https://gitlab.com/new-org/project.git"
```

Use the actual repository URL and ensure that the account has permission to push to it.

# 🗁 Migrate a Repository Using Normal Clone and Push

For a straightforward migration, clone the source repository, add the destination remote, and push the branches and tags.

Clone the source:

```bash
git clone https://github.com/old-org/project.git
```

Enter the repository:

```bash
cd project
```

Inspect the remotes:

```bash
git remote -v
```

The default remote is normally named `origin`.

Add the destination:

```bash
git remote add destination https://gitlab.com/new-org/project.git
```

Push all local branches:

```bash
git push destination --all
```

Push all local tags:

```bash
git push destination --tags
```

Verify the destination references:

```bash
git ls-remote destination
```

This method is suitable for many standard migrations.

However, `git push --all` pushes local branches, not every possible Git reference. It also does not transfer hosting-platform metadata or Git LFS objects automatically.

# 🗁 Migrate a Repository Using Git Mirror

A mirror migration is useful when the objective is to transfer the repository's Git references and history as comprehensively as possible.

A mirror clone creates a bare repository and configures it to mirror the source repository.

Clone the source as a mirror:

```bash
git clone --mirror https://github.com/old-org/project.git
```

This creates a directory such as:

```text
project.git/
```

Enter the mirror repository:

```bash
cd project.git
```

Inspect the repository configuration:

```bash
git remote -v
```

Change the mirror's destination URL:

```bash
git remote set-url origin https://gitlab.com/new-org/project.git
```

Push the mirror:

```bash
git push --mirror
```

The mirror push updates the destination references to match the local mirror.

Verify the destination:

```bash
git ls-remote origin
```

A mirror push can overwrite or delete destination references that are not present in the source mirror. Use it only when the destination is intended to become an exact Git-reference mirror of the source.

# 🗁 Understand Clone Versus Mirror

A normal clone and a mirror clone have different purposes.

**Normal clone:**

```bash
git clone https://github.com/old-org/project.git
```

It creates a working repository with a checked-out branch and remote-tracking references.

**Mirror clone:**

```bash
git clone --mirror https://github.com/old-org/project.git
```

It creates a bare repository configured to mirror the source references.

A mirror repository does not provide a normal checked-out working tree.

Use a normal clone when you need to continue development locally.

Use a mirror clone when you need to transfer repository references and history.

# 🗁 Migrate Between GitHub and GitLab

A common migration is moving a repository from GitHub to GitLab.

For example:

```text
Source:
https://github.com/old-org/project.git

Destination:
https://gitlab.com/new-org/project.git
```

Create an empty repository in the destination GitLab group or account.

Mirror-clone the GitHub repository:

```bash
git clone --mirror https://github.com/old-org/project.git
```

Enter the mirror:

```bash
cd project.git
```

Update the remote:

```bash
git remote set-url origin https://gitlab.com/new-org/project.git
```

Push the mirror:

```bash
git push --mirror
```

Verify the destination:

```bash
git ls-remote origin
```

After the Git transfer, review platform-specific migration requirements.

Examples include:

* Issues and issue comments.
* Pull requests and review discussions.
* Releases and release attachments.
* Branch protection rules.
* Repository permissions and teams.
* Webhooks and integrations.
* CI/CD pipelines and variables.
* Deployment environments.
* Repository settings and default branch.

These items are not Git objects and should not be assumed to migrate through `git push --mirror`.

# 🗁 Change the Remote URL of an Existing Local Repository

Sometimes the repository does not need to be copied to a new directory. Only the remote hosting location changes.

Inspect the current remote:

```bash
git remote -v
```

Change the `origin` URL:

```bash
git remote set-url origin https://gitlab.com/new-org/project.git
```

Verify the updated URL:

```bash
git remote -v
```

Test connectivity:

```bash
git ls-remote origin
```

Push the current branch:

```bash
git push -u origin main
```

If the repository has multiple branches and tags to publish:

```bash
git push origin --all
git push origin --tags
```

This approach is useful when the local repository already contains the history and references needed for migration.

# 🗁 Migrate Using a Git Bundle

A Git bundle packages Git objects and references into a single file.

It is useful when:

* The source and destination networks are disconnected.
* The migration must happen offline.
* Direct access between Git servers is unavailable.
* A portable Git backup is required.

Create a bundle containing all references:

```bash
git bundle create project.bundle --all
```

Verify the bundle:

```bash
git bundle verify project.bundle
```

Inspect the available references:

```bash
git bundle list-heads project.bundle
```

Transfer `project.bundle` to the destination environment using an approved file-transfer method.

Clone from the bundle:

```bash
git clone project.bundle project
```

Enter the repository:

```bash
cd project
```

Add the destination remote:

```bash
git remote add origin https://gitlab.com/new-org/project.git
```

Push branches and tags:

```bash
git push origin --all
git push origin --tags
```

Verify the destination:

```bash
git ls-remote origin
```

A bundle contains Git objects and references included by the bundle command. It does not contain working-tree files that were never committed or hosting-platform metadata.

# 🗁 Migrate a Bare Repository

A bare repository contains Git database data without a checked-out working tree.

It is commonly used on Git servers.

Create a bare clone:

```bash
git clone --bare https://github.com/old-org/project.git
```

Enter the bare repository:

```bash
cd project.git
```

Inspect its configuration:

```bash
git config --local --list
```

Push to the destination:

```bash
git push --mirror https://gitlab.com/new-org/project.git
```

A bare clone is useful when the destination should receive repository references without requiring a working directory.

# 🗁 Migrate Git Large File Storage Objects

Git LFS stores large file contents outside the ordinary Git object database.

A repository can contain Git LFS pointer files while the actual large-file content is stored on an LFS server.

Therefore, transferring Git commits and tags alone may not transfer the actual LFS objects.

Check whether the repository uses Git LFS:

```bash
git lfs ls-files
```

Inspect LFS configuration:

```bash
git lfs env
```

For a normal clone, fetch the LFS objects:

```bash
git lfs fetch --all origin
```

Push the LFS objects to the destination:

```bash
git lfs push --all destination
```

For a mirror migration, use the corresponding mirror remote:

```bash
git lfs fetch --all origin
git lfs push --all origin
```

Run these commands in the repository with the appropriate source and destination remote configuration.

Verify that the destination LFS server contains the required objects by cloning the destination and checking out relevant branches or tags.

A successful Git mirror push does not by itself prove that all LFS content has been transferred.

# 🗁 Migrate Git Submodules

Git submodules reference other Git repositories at specific commits.

A superproject stores the submodule path and commit reference, while the submodule repository maintains its own history.

Inspect submodules:

```bash
git submodule status
```

Inspect the `.gitmodules` file:

```bash
cat .gitmodules
```

Example:

```ini
[submodule "shared-library"]
    path = libraries/shared-library
    url = https://github.com/old-org/shared-library.git
```

If the submodule repositories are also moving, migrate each one separately.

Update the submodule URL in `.gitmodules`:

```bash
git config -f .gitmodules submodule.shared-library.url https://gitlab.com/new-org/shared-library.git
```

Synchronize the local submodule configuration:

```bash
git submodule sync --recursive
```

Initialize and update submodules:

```bash
git submodule update --init --recursive
```

Commit the updated `.gitmodules` file in the superproject:

```bash
git add .gitmodules
git commit -m "Update submodule repository URLs"
```

The new submodule repository must contain the commit referenced by the superproject. Otherwise, submodule checkout can fail.

# 🗁 Migrate Repository Access and Authentication

Repository migration often changes the authentication mechanism or destination permissions.

Git supports common transport methods such as HTTPS and SSH.

**HTTPS example:**

```bash
git clone https://gitlab.com/new-org/project.git
```

**SSH example:**

```bash
git clone git@gitlab.com:new-org/project.git
```

Test SSH connectivity:

```bash
ssh -T git@gitlab.com
```

The exact SSH response depends on the hosting provider.

Inspect the configured remote:

```bash
git remote get-url origin
```

For automation, use appropriately scoped credentials or deploy keys.

Avoid embedding access tokens directly in remote URLs, shell history, scripts, or committed configuration files.

# 🗁 Migrate Repository Branches and Default Branch

Git transfers branch references, but the hosting platform maintains a separate default-branch setting.

For example, a repository may contain:

```text
main
develop
release/1.x
feature/payment
```

List local branches:

```bash
git branch
```

List remote branches:

```bash
git branch -r
```

List remote references:

```bash
git ls-remote --heads origin
```

After migration, verify that the destination contains the expected branches.

Set the local default branch name when necessary:

```bash
git branch -M main
```

The hosting platform's default branch must also be configured in its repository settings.

Do not assume that pushing `main` automatically changes the destination's default branch.

# 🗁 Verify Repository Migration

A migration should be verified before developers begin using the destination as the primary repository.

Inspect destination references:

```bash
git ls-remote --heads origin
git ls-remote --tags origin
```

Clone the destination into a separate directory:

```bash
git clone https://gitlab.com/new-org/project.git project-verify
```

Enter the verification clone:

```bash
cd project-verify
```

Inspect branches:

```bash
git branch -a
```

Inspect tags:

```bash
git tag --list
```

Inspect recent history:

```bash
git log --oneline --graph --decorate --all -20
```

Verify an important historical commit:

```bash
git show <commit-hash>
```

Verify a release tag:

```bash
git show v1.0.0
```

Check the project files:

```bash
ls -la
```

For projects using Git LFS:

```bash
git lfs pull
git lfs ls-files
```

For projects using submodules:

```bash
git submodule update --init --recursive
```

Run the project's tests and build process after cloning the destination.

# 🗁 Compare Source and Destination References

For a more controlled migration, compare references between the source and destination.

Inspect source references:

```bash
git ls-remote https://github.com/old-org/project.git
```

Inspect destination references:

```bash
git ls-remote https://gitlab.com/new-org/project.git
```

Compare the output to identify missing or unexpected references.

For local repository comparisons, fetch the relevant references and inspect branch tips:

```bash
git log --oneline --decorate --all
```

A successful push command alone is not sufficient verification. Confirm that important branches, tags, commits, LFS objects, and submodule dependencies are accessible from the destination.

# 🗁 Update Existing Developer Clones

After migration, developers who already have local clones should update their remote URLs.

Inspect the current remote:

```bash
git remote -v
```

Update `origin`:

```bash
git remote set-url origin https://gitlab.com/new-org/project.git
```

Verify:

```bash
git remote -v
```

Fetch the new remote:

```bash
git fetch origin --prune
```

Check branches:

```bash
git branch -a
```

If the destination uses a different default branch, developers may need to update their local branch configuration.

For example:

```bash
git branch --set-upstream-to=origin/main main
```

This sets the local `main` branch to track `origin/main`.

Developers should verify their local changes before pulling or rebasing against the new remote.

# 🗁 Automate Repository Migration

A simple Bash script can automate a mirror migration.

Example:

```bash
#!/usr/bin/env bash

set -euo pipefail

SOURCE_URL="${1:?Usage: ./migrate.sh SOURCE_URL DESTINATION_URL}"
DESTINATION_URL="${2:?Usage: ./migrate.sh SOURCE_URL DESTINATION_URL}"

REPOSITORY_NAME="repository-migration.git"

if [ -e "$REPOSITORY_NAME" ]; then
    echo "Error: $REPOSITORY_NAME already exists."
    exit 1
fi

echo "Cloning source repository..."
git clone --mirror "$SOURCE_URL" "$REPOSITORY_NAME"

cd "$REPOSITORY_NAME"

echo "Configuring destination..."
git remote set-url origin "$DESTINATION_URL"

echo "Pushing repository references..."
git push --mirror

echo "Migration push completed."

echo "Destination references:"
git ls-remote origin
```

Save it as:

```text
scripts/migrate-repository.sh
```

Make it executable:

```bash
chmod +x scripts/migrate-repository.sh
```

Run it:

```bash
./scripts/migrate-repository.sh \
  https://github.com/old-org/project.git \
  https://gitlab.com/new-org/project.git
```

This script performs a basic Git mirror migration.

It does not migrate Git LFS objects, submodule repositories, hosting-platform metadata, permissions, CI/CD secrets, or other external services. Those components must be handled separately.

# 🗁 Common Migration Problems and Solutions

| Problem | Possible cause | Solution |
|---|---|---|
| Authentication failed | Invalid credentials or missing access | Configure valid HTTPS credentials or SSH access |
| Permission denied during push | Destination account lacks write access | Grant the required repository permissions |
| Destination repository is not empty | It was initialized with an unrelated commit | Use an empty destination or plan an explicit history integration |
| Some branches are missing | Only the current branch was pushed | Push all required branches or use a mirror migration |
| Tags are missing | Tags were not pushed or fetched | Use `git push --tags` or mirror migration |
| LFS files cannot be downloaded | LFS objects were not transferred | Fetch and push all required LFS objects |
| Submodule checkout fails | Submodule URL or referenced commit is unavailable | Migrate the submodule and update its URL |
| Default branch is incorrect | Destination hosting settings differ | Configure the destination default branch |
| Mirror push deletes destination references | Source mirror does not contain those references | Review destination state before using `git push --mirror` |
| Repository history appears incomplete | Shallow clone or missing references | Perform a complete clone and verify history |
| CI/CD pipeline fails | Secrets, variables, or integrations were not migrated | Reconfigure platform-specific pipeline settings |
| Developers cannot push after migration | Local remote URLs or permissions are outdated | Update remotes and access permissions |

# 🗁 Rollback and Recovery Planning

A migration should include a rollback plan, particularly when the repository is used by an active development team.

Before migration:

* Preserve the original repository.
* Create an independent backup.
* Record source and destination URLs.
* Record branch and tag references.
* Document repository permissions and integrations.
* Identify Git LFS and submodule dependencies.
* Agree on a migration freeze or final synchronization window.

If verification fails, avoid immediately deleting the source repository.

A safe recovery process is:

1. Stop new development activity on the destination.
2. Identify missing commits, branches, tags, or external objects.
3. Compare source and destination references.
4. Correct the migration or restore the destination from the source.
5. Re-verify the repository.
6. Communicate the final repository location to developers.

Keeping the original repository available until the destination is verified reduces the risk of losing access to important project history.

# 🗁 Best Practices

* Create an independent backup before migration.
* Prefer an empty destination repository for mirror migrations.
* Use `git clone --mirror` when complete Git-reference transfer is required.
* Use `git push --mirror` carefully because it can delete destination references.
* Preserve Git LFS objects separately.
* Migrate submodule repositories when necessary.
* Reconfigure authentication and access permissions.
* Verify branches, tags, commit history, and repository contents.
* Reconfigure hosting-platform features separately.
* Test CI/CD pipelines after migration.
* Coordinate the migration window with the development team.
* Keep the source repository available until migration verification is complete.
* Communicate the new remote URL and migration completion to all contributors.

# 🗁 Practical Checklist

Before migration:

* [ ] Inspect the source repository.
* [ ] Check working-tree status.
* [ ] Record branches and tags.
* [ ] Identify Git LFS usage.
* [ ] Identify submodules.
* [ ] Create an independent backup.
* [ ] Create an empty destination repository.
* [ ] Verify destination write access.

During migration:

* [ ] Select the appropriate migration method.
* [ ] Transfer branches and tags.
* [ ] Transfer Git LFS objects.
* [ ] Migrate required submodule repositories.
* [ ] Update submodule URLs where necessary.
* [ ] Preserve the original source repository.

After migration:

* [ ] Verify destination branches.
* [ ] Verify destination tags.
* [ ] Inspect important commit history.
* [ ] Test a fresh clone.
* [ ] Verify LFS downloads.
* [ ] Verify submodule initialization.
* [ ] Run tests and build checks.
* [ ] Configure the default branch.
* [ ] Reconfigure permissions and CI/CD.
* [ ] Update developer remote URLs.
* [ ] Communicate the new repository location.

# 🗁 Summary

A Git repository migration transfers project history and references from one repository location to another.

The standard migration process is:

1. Inspect and back up the source repository.
2. Create an empty destination repository.
3. Clone the source using the appropriate method.
4. Push branches, tags, and required Git references.
5. Transfer Git LFS objects and migrate submodules when necessary.
6. Verify the destination repository.
7. Update developer clones and hosting-platform configuration.

For a Git-reference mirror migration, the essential commands are:

```bash
git clone --mirror https://github.com/old-org/project.git

cd project.git

git remote set-url origin https://gitlab.com/new-org/project.git

git push --mirror
```

A successful migration preserves the required repository history, makes all necessary project dependencies accessible, and provides developers with a verified destination for continued work.
