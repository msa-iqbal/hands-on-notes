# GitHub Actions Events

GitHub Actions events determine when workflows execute and what repository activities trigger automation.

An event represents an activity occurring in GitHub, such as pushing commits, creating pull requests, publishing releases, or modifying issues.

Understanding events is essential for designing reliable CI/CD pipelines, automating repository management, and controlling when workflows run.

# 🗁 Event Fundamentals

### 🖆 What Is an Event?

An event is an activity that occurs within GitHub or an external system and can trigger a workflow.

Examples include:

* A developer pushes commits.
* A pull request is opened.
* An issue is created.
* A release is published.
* A user manually starts a workflow.
* A scheduled execution time is reached.
* Another workflow completes.

Example:

```yaml
name: Push Event Workflow

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Display Event
        run: echo "A push event triggered this workflow"
```

When a push occurs on `main`, GitHub evaluates the event configuration and starts the workflow if the conditions match.

### 🖆 Event Configuration Structure

The `on` property defines the events that trigger a workflow.

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

A workflow can subscribe to multiple events.

Each event can have its own configuration, including:

* Activity types.
* Branch filters.
* Tag filters.
* Path filters.
* Input parameters.
* Event-specific conditions.

### 🖆 Event Payload

An event payload contains information about the activity that triggered a workflow.

For example, a `push` event payload can contain:

* Repository information.
* Sender information.
* Branch reference.
* Commit information.
* Added files.
* Modified files.
* Removed files.

The payload is accessible through the `github.event` context.

```yaml
name: Push Information

on:
  push:

jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Display Event Details
        run: |
          echo "Event: ${{ github.event_name }}"
          echo "Repository: ${{ github.repository }}"
          echo "Ref: ${{ github.ref }}"
          echo "Commit: ${{ github.sha }}"
```

The exact payload structure depends on the event type.

# 🗁 Common GitHub Actions Events

### 🖆 Push Event

The `push` event occurs when commits are pushed to a repository.

```yaml
name: Push Workflow

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build Application
        run: echo "Building after push"
```

You can restrict the event to specific branches:

```yaml
on:
  push:
    branches:
      - main
      - development
```

You can also filter by tags:

```yaml
on:
  push:
    tags:
      - 'v*'
```

Typical use cases:

* Running automated tests.
* Building applications.
* Checking code quality.
* Publishing packages.
* Triggering deployment pipelines.

### 🖆 Pull Request Event

The `pull_request` event occurs when pull request activity takes place.

```yaml
name: Pull Request CI

on:
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run Tests
        run: npm test
```

Common activity types include:

| Activity type | Description |
|---|---|
| `opened` | Pull request created |
| `synchronize` | New commits pushed to the pull request |
| `reopened` | Pull request reopened |
| `edited` | Title or description changed |
| `closed` | Pull request closed |
| `ready_for_review` | Draft marked ready for review |
| `converted_to_draft` | Pull request converted to draft |
| `labeled` | Label added |
| `unlabeled` | Label removed |

Configure specific activity types:

```yaml
on:
  pull_request:
    types:
      - opened
      - synchronize
      - reopened
```

The default activity types are not identical for every event. Explicitly define `types` when precise control is required.

### 🖆 Pull Request Target Event

The `pull_request_target` event runs in the context of the base repository rather than the pull request's merge commit.

```yaml
name: Pull Request Metadata

on:
  pull_request_target:
    types:
      - opened
      - labeled

permissions:
  pull-requests: read

jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Display Pull Request
        run: echo "Pull request metadata event"
```

Important characteristics:

* Uses the base repository's workflow context.
* Can access base-repository secrets and token permissions according to configuration.
* Is useful for trusted automation involving pull request metadata.
* Requires careful handling of untrusted pull request content.

Do not check out or execute untrusted pull request code with privileged credentials in this event. Treat titles, descriptions, branch names, and other contributor-controlled data as untrusted input.

### 🖆 Workflow Dispatch Event

The `workflow_dispatch` event allows a workflow to be started manually.

```yaml
name: Manual Workflow

on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest

    steps:
      - name: Execute Task
        run: echo "Manually triggered workflow"
```

It can accept input parameters:

```yaml
name: Manual Deployment

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Deployment environment
        required: true
        type: choice
        options:
          - staging
          - production

      version:
        description: Application version
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deployment Information
        run: |
          echo "Environment: ${{ inputs.environment }}"
          echo "Version: ${{ inputs.version }}"
```

Manual workflows can be started through the GitHub Actions interface or GitHub API.

The workflow file must exist on the repository's default branch for the manual dispatch event to be available.

### 🖆 Schedule Event

The `schedule` event runs workflows according to a cron expression.

```yaml
name: Scheduled Workflow

on:
  schedule:
    - cron: '0 2 * * *'

jobs:
  maintenance:
    runs-on: ubuntu-latest

    steps:
      - name: Maintenance
        run: echo "Running scheduled maintenance"
```

This example schedules execution daily at 02:00 UTC.

Scheduled workflows:

* Use UTC.
* Run from the latest commit on the default branch.
* Can experience execution delays during high system load.
* May be disabled in inactive public repositories under GitHub's inactivity policy.

### 🖆 Release Event

The `release` event is triggered by release activity.

```yaml
name: Release Workflow

on:
  release:
    types:
      - published

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - name: Publish Package
        run: echo "Publishing release"
```

Common release activity types include:

* `published`
* `created`
* `edited`
* `deleted`
* `prereleased`
* `released`

Use the `published` activity type when automation should run after a release becomes available.

### 🖆 Issues Event

The `issues` event occurs when repository issues are created or modified.

```yaml
name: Issue Automation

on:
  issues:
    types:
      - opened
      - edited
      - closed

jobs:
  manage:
    runs-on: ubuntu-latest

    steps:
      - name: Display Issue Activity
        run: |
          echo "Issue event: ${{ github.event.action }}"
          echo "Issue number: ${{ github.event.issue.number }}"
```

Typical use cases:

* Automatically labeling issues.
* Sending notifications.
* Managing issue lifecycles.
* Creating automated reports.

### 🖆 Issue Comment Event

The `issue_comment` event occurs when a comment is created, edited, or deleted on an issue or pull request.

```yaml
name: Comment Automation

on:
  issue_comment:
    types:
      - created

jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Display Comment
        run: |
          echo "Comment created"
          echo "Issue number: ${{ github.event.issue.number }}"
```

This event is useful for command-based automation, such as responding to comments containing specific commands.

Validate comment authors and command input before allowing privileged operations.

### 🖆 Fork Event

The `fork` event occurs when a repository is forked.

```yaml
name: Fork Notification

on:
  fork:

jobs:
  notify:
    runs-on: ubuntu-latest

    steps:
      - name: Display Fork Event
        run: echo "Repository was forked"
```

This event can support repository analytics and community automation.

### 🖆 Workflow Run Event

The `workflow_run` event triggers a workflow when another workflow completes.

```yaml
name: Post CI Processing

on:
  workflow_run:
    workflows:
      - Application CI
    types:
      - completed

jobs:
  report:
    runs-on: ubuntu-latest

    steps:
      - name: Report Completion
        run: echo "Application CI completed"
```

You can inspect the previous workflow result:

```yaml
jobs:
  report:
    if: ${{ github.event.workflow_run.conclusion == 'success' }}
    runs-on: ubuntu-latest

    steps:
      - name: Success Notification
        run: echo "Previous workflow succeeded"
```

The `workflow_run` event is useful for:

* Post-build reporting.
* Deployment coordination.
* Notifications.
* Processing artifacts from another workflow.

Workflows triggered by `workflow_run` can have access to elevated privileges relative to workflows triggered by untrusted pull requests. Validate artifacts and other data produced by the upstream workflow before processing them.

### 🖆 Workflow Call Event

The `workflow_call` event allows a workflow to be called by another workflow.

```yaml
name: Reusable Workflow

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build
        run: echo "Reusable workflow executed"
```

Unlike `workflow_dispatch`, this event is intended for workflow-to-workflow reuse rather than manual execution.

### 🖆 Repository Dispatch Event

The `repository_dispatch` event allows an external system to trigger a workflow through the GitHub API.

Workflow:

```yaml
name: External Automation

on:
  repository_dispatch:
    types:
      - application-deployed

jobs:
  notify:
    runs-on: ubuntu-latest

    steps:
      - name: Display Dispatch Information
        run: |
          echo "Event: ${{ github.event.action }}"
          echo "Version: ${{ github.event.client_payload.version }}"
```

An external system can send an event using the GitHub REST API.

Example request body:

```json
{
  "event_type": "application-deployed",
  "client_payload": {
    "version": "2.0.0",
    "environment": "production"
  }
}
```

The API request must be authenticated and use a token with the required repository permissions.

The workflow file must exist on the default branch for this event to be processed.

### 🖆 Delete Event

The `delete` event occurs when a Git branch or tag is deleted.

```yaml
name: Delete Event

on:
  delete:

jobs:
  cleanup:
    runs-on: ubuntu-latest

    steps:
      - name: Display Deleted Reference
        run: |
          echo "Deleted reference: ${{ github.event.ref }}"
          echo "Reference type: ${{ github.event.ref_type }}"
```

The event payload identifies the deleted reference and whether it was a branch or tag.

### 🖆 Create Event

The `create` event occurs when a Git branch or tag is created.

```yaml
name: Create Event

on:
  create:

jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Display Created Reference
        run: |
          echo "Reference: ${{ github.event.ref }}"
          echo "Type: ${{ github.event.ref_type }}"
```

Use this event for branch initialization, tagging automation, and repository management.

# 🗁 Event Activity Types

### 🖆 What Are Activity Types?

Some GitHub events have multiple activity types.

The `types` property allows a workflow to listen only for selected activities.

Example:

```yaml
on:
  pull_request:
    types:
      - opened
      - reopened
      - synchronize
```

This workflow responds only to the specified pull request activities.

### 🖆 Multiple Activity Types

```yaml
on:
  issues:
    types:
      - opened
      - labeled
      - assigned
      - closed

  pull_request:
    types:
      - opened
      - synchronize
      - reopened
```

Different events can have independent activity-type configurations.

### 🖆 Understanding Event Actions

The `github.event.action` context property provides the activity type that triggered the workflow when the event payload includes an action.

Example:

```yaml
on:
  issues:
    types:
      - opened
      - closed

jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Display Action
        run: echo "${{ github.event.action }}"
```

Possible output:

```text
opened
```

or:

```text
closed
```

The exact values depend on the event.

# 🗁 Event Filters

### 🖆 Branch Filters

Branch filters determine which branches can trigger a workflow.

```yaml
on:
  push:
    branches:
      - main
      - development
      - 'release/**'
```

This matches:

```text
main
development
release/1.0
release/2.0
```

### 🖆 Branch Ignore Filters

```yaml
on:
  push:
    branches-ignore:
      - experimental
      - 'archive/**'
```

This excludes the specified branches.

Use either `branches` or `branches-ignore` for a particular event configuration, not both.

### 🖆 Tag Filters

```yaml
on:
  push:
    tags:
      - 'v*'
      - 'release-*'
```

Tag filters can target version tags and release identifiers.

### 🖆 Path Filters

```yaml
on:
  push:
    paths:
      - 'backend/**'
      - 'shared/**'
      - 'package.json'
```

The workflow runs when matching files are changed.

### 🖆 Path Ignore Filters

```yaml
on:
  push:
    paths-ignore:
      - 'docs/**'
      - '*.md'
```

This prevents workflow execution when all changed files match the ignored paths.

### 🖆 Combining Filters

```yaml
on:
  push:
    branches:
      - main
    paths:
      - 'backend/**'
      - 'shared/**'
```

Both the branch and path filters must match.

When both branch and path filters are configured, GitHub evaluates them together.

### 🖆 Glob Pattern Matching

GitHub Actions supports glob patterns in branch, tag, and path filters.

Common patterns:

| Pattern | Meaning |
|---|---|
| `*` | Matches characters except `/` |
| `**` | Matches across directory levels |
| `?` | Matches one character |
| `+` | Matches one or more occurrences |
| `!` | Excludes a matching pattern in supported ordered pattern lists |

Examples:

```yaml
on:
  push:
    branches:
      - 'feature/*'
      - 'release/**'
```

A pattern such as `feature/*` matches `feature/login`, while `release/**` can match nested release branches.

### 🖆 Negative Patterns

Negative patterns can exclude matching branches or paths.

```yaml
on:
  push:
    branches:
      - 'release/**'
      - '!release/experimental/**'
```

Order matters when using positive and negative patterns.

A later positive pattern can include a path or branch excluded by an earlier negative pattern.

# 🗁 Event Context and Payloads

### 🖆 GitHub Event Context

The `github.event` context exposes the payload associated with the triggering event.

```yaml
jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Inspect Event
        env:
          EVENT_NAME: ${{ github.event_name }}
          ACTOR: ${{ github.actor }}
          REF: ${{ github.ref }}
          SHA: ${{ github.sha }}

        run: |
          echo "Event: $EVENT_NAME"
          echo "Actor: $ACTOR"
          echo "Ref: $REF"
          echo "Commit: $SHA"
```

Passing expression values through environment variables is often easier to maintain than inserting untrusted values directly into shell command strings.

### 🖆 Event Name

The `github.event_name` property identifies the event that triggered the workflow.

```yaml
run: echo "${{ github.event_name }}"
```

Examples:

```text
push
pull_request
workflow_dispatch
schedule
release
```

### 🖆 Event Action

The `github.event.action` property identifies the specific activity for events that provide an action field.

```yaml
run: echo "${{ github.event.action }}"
```

Examples include:

```text
opened
closed
synchronize
published
```

### 🖆 Event Payload File

GitHub provides the event payload as JSON through the `GITHUB_EVENT_PATH` environment variable.

Example:

```yaml
steps:
  - name: Inspect Event Payload
    run: |
      cat "$GITHUB_EVENT_PATH"
```

You can parse the payload using Python:

```yaml
steps:
  - name: Read Event Payload
    run: |
      python -c "
      import json
      import os

      with open(os.environ['GITHUB_EVENT_PATH']) as file:
          event = json.load(file)

      print(json.dumps(event, indent=2))
      "
```

Avoid printing payloads indiscriminately when they may contain sensitive or untrusted information.

# 🗁 Event-Based Conditions

### 🖆 Conditional Job Execution

A job can execute only for a specific event.

```yaml
jobs:
  deploy:
    if: github.event_name == 'push'
    runs-on: ubuntu-latest

    steps:
      - name: Deploy
        run: echo "Deploying application"
```

### 🖆 Branch-Based Conditions

```yaml
jobs:
  production:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest

    steps:
      - name: Production Deployment
        run: echo "Deploying production"
```

### 🖆 Event-Based Step Conditions

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Pull Request Validation
        if: github.event_name == 'pull_request'
        run: npm run validate

      - name: Main Branch Deployment
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: echo "Deploying main branch"
```

### 🖆 Combining Event Conditions

```yaml
if: |
  github.event_name == 'push' &&
  github.ref == 'refs/heads/main'
```

Multiple conditions can be combined using:

* `&&` for logical AND.
* `||` for logical OR.
* `!` for logical NOT.
* `==` for equality.
* `!=` for inequality.

# 🗁 Event Execution Behavior

### 🖆 Default Branch Behavior

Different events have different requirements concerning the branch containing the workflow file.

For example:

* `workflow_dispatch` requires the workflow file to exist on the default branch to be manually available.
* `repository_dispatch` requires the workflow file to exist on the default branch.
* `schedule` runs the workflow from the default branch.
* `push` uses the branch associated with the push event.

Always account for the event's branch and workflow-file behavior when designing automation.

### 🖆 Pull Request Merge Ref

For a typical `pull_request` workflow, GitHub uses a synthetic merge reference.

```text
refs/pull/123/merge
```

This allows CI to test the proposed pull request changes together with the current base branch.

The head branch can be accessed through:

```yaml
${{ github.head_ref }}
```

The base branch can be accessed through:

```yaml
${{ github.base_ref }}
```

For example:

```yaml
jobs:
  inspect:
    runs-on: ubuntu-latest

    steps:
      - name: Display Branches
        run: |
          echo "Source: ${{ github.head_ref }}"
          echo "Target: ${{ github.base_ref }}"
```

### 🖆 Fork Pull Request Behavior

Workflows triggered by pull requests from forks have restricted access to repository secrets and token permissions in typical configurations.

This protects the repository from untrusted code submitted by external contributors.

Avoid assuming that secrets or write permissions are available in fork-triggered workflows.

### 🖆 Merge Queue Event

The `merge_group` event supports GitHub merge queues.

```yaml
name: Merge Queue CI

on:
  merge_group:
    types:
      - checks_requested

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run Tests
        run: npm test
```

This event allows required CI checks to run against merge-group commits before changes enter the target branch.

# 🗁 Complete Event-Based CI/CD Workflow

### 🖆 Multi-Event Pipeline

Create:

```text
.github/workflows/event-pipeline.yml
```

```yaml
name: Event-Based CI/CD

on:
  push:
    branches:
      - main
      - development

  pull_request:
    branches:
      - main
    types:
      - opened
      - synchronize
      - reopened

  workflow_dispatch:
    inputs:
      deploy:
        description: Deploy after successful validation
        required: true
        type: boolean
        default: false

permissions:
  contents: read

jobs:
  validate:
    name: Validate Application
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build

  deploy:
    name: Deploy Application

    needs: validate

    if: |
      github.event_name == 'push' &&
      github.ref == 'refs/heads/main'

    runs-on: ubuntu-latest

    environment: production

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy
        run: echo "Deploying production application"
```

This workflow:

1. Runs validation after pushes to `main` or `development`.
2. Runs validation for selected pull request activities targeting `main`.
3. Supports manual execution.
4. Builds and tests the application.
5. Deploys only after a successful validation on `main`.
6. Uses a production environment for deployment controls.

The example demonstrates event-based deployment conditions. The manual input is defined for future deployment customization; it does not currently enable deployment by itself.

# 🗁 Troubleshooting Events

### 🖆 Workflow Does Not Trigger

Check:

* Whether the event is configured correctly.
* Whether the workflow file exists in `.github/workflows/`.
* Whether branch filters match.
* Whether path filters match.
* Whether the event activity type is included.
* Whether the event has default-branch requirements.
* Whether repository or organization policies restrict execution.

### 🖆 Pull Request Workflow Does Not Run

Check:

* Whether the pull request targets the configured branch.
* Whether the required activity type occurred.
* Whether the workflow exists on the relevant branch.
* Whether fork-related restrictions apply.
* Whether the workflow was disabled.

### 🖆 Scheduled Workflow Does Not Run

Check:

* Whether the cron expression is valid.
* Whether the workflow exists on the default branch.
* Whether the schedule has been disabled due to repository inactivity.
* Whether execution is delayed by GitHub load.

### 🖆 Manual Workflow Is Missing

Check:

* Whether `workflow_dispatch` is configured.
* Whether the workflow file exists on the default branch.
* Whether the user has permission to run workflows.
* Whether the workflow is enabled.

### 🖆 Event Payload Values Are Missing

Check:

* Whether the selected event provides the expected property.
* Whether the payload path is correct.
* Whether the activity type includes that information.
* Whether the property is nested differently for the selected event.

Use the event payload file to inspect the actual JSON structure.

# 🗁 Practical Exercises

### 🖆 Exercise: Push Event

1. Create a workflow using `push`.
2. Restrict it to `main`.
3. Push a commit to `main`.
4. Push a commit to another branch.
5. Compare execution behavior.

### 🖆 Exercise: Pull Request Event

1. Configure `pull_request`.
2. Listen for `opened` and `synchronize`.
3. Create a pull request.
4. Push another commit to the pull request.
5. Inspect the event action.

### 🖆 Exercise: Scheduled Workflow

1. Create a workflow using `schedule`.
2. Configure a cron expression.
3. Commit the workflow to the default branch.
4. Inspect scheduled executions.

### 🖆 Exercise: Manual Workflow

1. Create a workflow using `workflow_dispatch`.
2. Add an environment input.
3. Add a version input.
4. Start the workflow manually.
5. Inspect the input values.

### 🖆 Exercise: Repository Dispatch

1. Configure `repository_dispatch`.
2. Define an event type.
3. Add a `client_payload` object.
4. Send an authenticated API request.
5. Read the payload inside the workflow.

### 🖆 Exercise: Event-Based Deployment

1. Create a validation workflow.
2. Configure push and pull request triggers.
3. Add a deployment job.
4. Restrict deployment to pushes on `main`.
5. Test the workflow with multiple event types.

# 🗁 Key Takeaways

* Events determine when GitHub Actions workflows execute.
* Event payloads provide information about the triggering activity.
* `push` and `pull_request` are fundamental CI triggers.
* `workflow_dispatch` supports manual execution and user inputs.
* `schedule` supports cron-based automation.
* `release`, `issues`, and `issue_comment` support repository automation.
* `workflow_run` allows automation after another workflow completes.
* `workflow_call` enables reusable workflows.
* `repository_dispatch` integrates external systems.
* Activity types restrict which event actions trigger a workflow.
* Branch, tag, and path filters control event matching.
* Event contexts and conditions enable dynamic workflow behavior.
* Privileged events require careful handling of untrusted input and permissions.
