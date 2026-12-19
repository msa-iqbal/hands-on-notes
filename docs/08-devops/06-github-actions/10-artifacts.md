# GitHub Actions Artifacts

GitHub Actions Artifacts allow workflows to preserve and share files produced during workflow execution.

Artifacts are commonly used to store:

* Compiled application builds.
* Test reports.
* Code coverage reports.
* Deployment packages.
* Debugging logs.
* Generated documentation.
* Release binaries.

Artifacts make it possible to transfer files between jobs and retain important outputs after a workflow finishes.

# 🗁 Artifact Fundamentals

### 🖆 What Is a Workflow Artifact?

A workflow artifact is a collection of files uploaded during a GitHub Actions workflow run.

For example, a Node.js application may generate a `dist/` directory after running its build command.

```text
project/
│
├── src/
├── public/
├── package.json
│
└── dist/
    ├── index.html
    ├── assets/
    └── manifest.json
```

The workflow can upload `dist/` as an artifact.

Other jobs can download and use the same build output.

### 🖆 Why Use Artifacts?

Artifacts provide several benefits:

* Preserve generated files after jobs finish.
* Share build outputs between jobs.
* Avoid rebuilding the same application.
* Transfer test results between pipeline stages.
* Store debugging information.
* Distribute release packages.
* Support deployment workflows.

### 🖆 Artifact Workflow

```mermaid
flowchart TD
    A["Workflow Trigger"] --> B["Build Job"]
    B --> C["Generate Files"]
    C --> D["Upload Artifact"]
    D --> E["Test Job"]
    D --> F["Deployment Job"]
    E --> G["Download Artifact"]
    F --> H["Download Artifact"]
    G --> I["Run Validation"]
    H --> J["Deploy Application"]
```

Multiple jobs can consume the same uploaded artifact.

# 🗁 Uploading Artifacts

### 🖆 Upload Artifact Action

GitHub provides the official `actions/upload-artifact` action.

Current major version:

```yaml
uses: actions/upload-artifact@v4
```

Basic example:

```yaml
name: Build Application

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Build Application
        run: npm run build

      - name: Upload Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/
```

The action uploads the contents of `dist/` and associates them with the artifact name `application-build`.

### 🖆 Artifact Name

The `name` input identifies an artifact.

```yaml
- name: Upload Artifact
  uses: actions/upload-artifact@v4
  with:
    name: frontend-build
    path: dist/
```

Descriptive artifact names make workflows easier to maintain.

Examples:

```text
frontend-build
backend-build
test-results
coverage-report
release-package
```

### 🖆 Artifact Path

The `path` input specifies which files or directories should be uploaded.

Upload a directory:

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: build
    path: dist/
```

Upload a single file:

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: test-report
    path: reports/test-results.xml
```

Upload multiple paths:

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: application-files
    path: |
      dist/
      package.json
      README.md
```

Upload files using a pattern:

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: log-files
    path: logs/**/*.log
```

### 🖆 Hidden Files

Hidden files are excluded by default in current versions of `actions/upload-artifact`.

To include hidden files explicitly:

```yaml
- name: Upload Configuration
  uses: actions/upload-artifact@v4
  with:
    name: configuration-files
    path: config/
    include-hidden-files: true
```

Use this option carefully. Hidden files may contain credentials, local configuration, or other sensitive information.

### 🖆 Missing Files

The `if-no-files-found` input controls what happens when no matching files are found.

```yaml
- name: Upload Build
  uses: actions/upload-artifact@v4
  with:
    name: build
    path: dist/
    if-no-files-found: error
```

Supported values:

| Value | Behavior |
|---|---|
| `warn` | Display a warning |
| `error` | Fail the action |
| `ignore` | Continue without a warning |

For required deployment packages, `error` is generally the appropriate choice.

### 🖆 Compression Level

Artifacts are compressed before upload.

The `compression-level` input controls compression from `0` to `9`.

```yaml
- name: Upload Build
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: dist/
    compression-level: 6
```

Typical considerations:

* Lower compression can improve upload speed for files that are already compressed.
* Higher compression can reduce transfer size for compressible files.
* Compression increases processing time.

For ZIP archives, images, videos, and other already-compressed files, a lower compression level may be more efficient.

### 🖆 Artifact Retention

Artifacts are retained for a configurable period.

```yaml
- name: Upload Artifact
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: dist/
    retention-days: 14
```

The retention period must comply with repository or organization limits.

The default retention period is determined by GitHub settings.

# 🗁 Downloading Artifacts

### 🖆 Download Artifact Action

GitHub provides the official `actions/download-artifact` action.

Current major version:

```yaml
uses: actions/download-artifact@v4
```

Basic example:

```yaml
- name: Download Artifact
  uses: actions/download-artifact@v4
  with:
    name: application-build
    path: ./downloaded-build
```

The artifact contents are downloaded into `./downloaded-build`.

### 🖆 Downloading All Artifacts

To download all artifacts from the current workflow run:

```yaml
- name: Download All Artifacts
  uses: actions/download-artifact@v4
  with:
    path: ./artifacts
```

Each artifact is extracted into its own directory.

Example:

```text
artifacts/
│
├── frontend-build/
│   └── index.html
│
├── backend-build/
│   └── server.js
│
└── test-results/
    └── report.xml
```

### 🖆 Downloading a Specific Artifact

Use the `name` input to select a particular artifact.

```yaml
- name: Download Frontend Build
  uses: actions/download-artifact@v4
  with:
    name: frontend-build
    path: ./frontend
```

### 🖆 Downloading Artifacts from Another Workflow Run

Artifacts can also be downloaded from another workflow run.

This requires an appropriate token and the relevant workflow run ID.

```yaml
- name: Download Previous Build
  uses: actions/download-artifact@v4
  with:
    name: application-build
    path: ./build
    github-token: ${{ secrets.GITHUB_TOKEN }}
    repository: ${{ github.repository }}
    run-id: 123456789
```

The token must have sufficient access to retrieve the artifact from the specified repository and workflow run.

For private repositories, permissions must be configured appropriately.

# 🗁 Sharing Artifacts Between Jobs

### 🖆 Why Share Artifacts?

Each GitHub Actions job normally runs in a separate runner environment.

Files created in one job are not automatically available in another job.

Artifacts provide a mechanism for transferring files between jobs.

### 🖆 Build and Deploy Jobs

```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Build Application
        run: npm run build

      - name: Upload Build
        uses: actions/upload-artifact@v4
        with:
          name: application-build
          path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Download Build
        uses: actions/download-artifact@v4
        with:
          name: application-build
          path: dist/

      - name: Deploy Application
        run: ./scripts/deploy.sh
```

The `needs` property ensures that the build job completes successfully before deployment starts.

The deployment job downloads the artifact instead of rebuilding the application.

### 🖆 Sharing Artifacts Across Multiple Jobs

```mermaid
flowchart TD
    A["Build Job"] --> B["Upload Frontend"]
    A --> C["Upload Backend"]
    B --> D["Frontend Test Job"]
    B --> E["Frontend Deploy Job"]
    C --> F["Backend Test Job"]
    C --> G["Backend Deploy Job"]
```

Different jobs can download the artifacts they require.

# 🗁 Artifact Metadata and Outputs

### 🖆 Upload Artifact ID

The upload action exposes outputs that can be used by later workflow steps.

Important outputs include:

* `artifact-id`
* `artifact-url`
* `artifact-digest`

Example:

```yaml
- name: Upload Build
  id: upload
  uses: actions/upload-artifact@v4
  with:
    name: application-build
    path: dist/

- name: Display Artifact Information
  run: |
    echo "Artifact ID: ${{ steps.upload.outputs.artifact-id }}"
    echo "Artifact URL: ${{ steps.upload.outputs.artifact-url }}"
    echo "Artifact Digest: ${{ steps.upload.outputs.artifact-digest }}"
```

The artifact URL requires appropriate access to view or download the artifact.

### 🖆 Artifact Digest

The artifact digest is a SHA-256 digest associated with the uploaded artifact.

It can help verify artifact integrity when comparing expected and retrieved content.

However, a digest alone does not establish the authenticity of an artifact. A trusted source and secure verification process are also required.

# 🗁 Artifact Patterns

### 🖆 Build Artifacts

Build artifacts contain compiled application files.

Examples:

```text
dist/
build/
out/
target/
```

Example:

```yaml
- name: Upload Build
  uses: actions/upload-artifact@v4
  with:
    name: production-build
    path: dist/
```

### 🖆 Test Artifacts

Test artifacts preserve test output.

```yaml
- name: Run Tests
  run: npm test -- --reporter=junit --outputFile=reports/results.xml

- name: Upload Test Results
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: test-results
    path: reports/
```

The `always()` expression allows the upload step to run even when earlier steps fail, subject to workflow cancellation behavior.

### 🖆 Coverage Artifacts

Coverage reports help teams evaluate code quality.

```yaml
- name: Run Coverage
  run: npm run test:coverage

- name: Upload Coverage Report
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: coverage-report
    path: coverage/
```

### 🖆 Debugging Artifacts

Debugging artifacts can include:

* Application logs.
* Test failure reports.
* Crash dumps.
* Diagnostic output.
* Generated configuration snapshots.

Example:

```yaml
- name: Upload Debug Logs
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: debugging-logs
    path: logs/
    retention-days: 7
```

Do not upload credentials or sensitive environment data as debugging artifacts.

# 🗁 Artifacts vs Caching

### 🖆 Artifact Fundamentals

Artifacts and caches serve different purposes.

Artifacts preserve generated files for later retrieval.

Caches accelerate future workflow executions by reusing reusable dependencies or intermediate data.

### 🖆 Comparison

| Feature | Artifacts | Cache |
|---|---|---|
| Main purpose | Preserve and share outputs | Improve execution speed |
| Typical content | Builds, reports, packages | Dependencies, tool data |
| Retrieval | Explicit download | Automatic cache lookup |
| Lifecycle | Retention period | Eviction and cache policies |
| Job sharing | Yes | Yes, through cache keys |
| Versioning | Artifact per workflow run | Cache keys and restore keys |
| Main action | `upload-artifact` | `actions/cache` |

### 🖆 When to Use Artifacts

Use artifacts when you need to:

* Pass build files between jobs.
* Preserve test reports.
* Download release packages.
* Inspect generated files.
* Share outputs from a workflow run.

### 🖆 When to Use Caches

Use caches when you need to:

* Reuse npm dependencies.
* Reuse package manager downloads.
* Speed up repeated builds.
* Avoid downloading unchanged dependencies.

Example cache configuration:

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

# 🗁 Artifact Security

### 🖆 Avoid Sensitive Files

Never upload files containing:

* Private keys.
* Passwords.
* Access tokens.
* Production credentials.
* Unredacted environment files.
* Sensitive user data.

Artifacts can be accessible to people with sufficient repository or workflow access.

### 🖆 Restrict Artifact Access

Use appropriate repository permissions and token scopes.

For private repositories, ensure that only authorized users and workflows can retrieve artifacts.

### 🖆 Verify Downloaded Artifacts

When artifacts are used in deployment pipelines:

1. Retrieve the expected artifact.
2. Verify its integrity.
3. Validate its origin.
4. Use trusted deployment workflows.
5. Avoid executing untrusted artifact contents.

### 🖆 Avoid Untrusted Workflow Artifacts

A workflow triggered by an untrusted pull request should not automatically produce artifacts that privileged deployment workflows execute.

Separate untrusted validation workflows from privileged deployment workflows.

### 🖆 Use Immutable Artifact Names

With `actions/upload-artifact@v4`, uploaded artifacts are immutable within a workflow run.

If an artifact with the same name has already been uploaded, a second upload using that name will fail unless the existing artifact is explicitly deleted first.

Prefer unique artifact names when multiple jobs upload separate outputs.

Example:

```yaml
- name: Upload Test Results
  uses: actions/upload-artifact@v4
  with:
    name: test-results-${{ matrix.node-version }}
    path: reports/
```

# 🗁 Troubleshooting Artifacts

### 🖆 Artifact Not Found

Possible causes:

* Upload step failed.
* Incorrect artifact name.
* Download job started before the upload job completed.
* Artifact belongs to a different workflow run.
* Artifact expired.
* Artifact was deleted.

Check the upload step logs and workflow dependencies.

### 🖆 No Files Found

Possible causes:

* Incorrect path.
* Build command did not generate files.
* Working directory is incorrect.
* Files are excluded by the upload pattern.
* Hidden files were not included.

Verify the output directory before uploading:

```yaml
- name: Inspect Build Directory
  run: |
    pwd
    ls -la
    find dist -maxdepth 3 -type f
```

### 🖆 Downloaded Directory Is Empty

Possible causes:

* Incorrect artifact name.
* Artifact contains no expected files.
* Incorrect download destination.
* Wrong workflow run ID.

Inspect the artifact contents and download action logs.

### 🖆 Artifact Upload Fails

Possible causes:

* Duplicate artifact name.
* File access errors.
* Invalid path.
* Upload size or service limitations.
* Runner interruption.

Check the action logs and artifact naming strategy.

### 🖆 Artifact Expired

Artifacts are automatically removed after their configured retention period.

If an artifact is required for a longer period, consider publishing it to a dedicated package or release storage system.

# 🗁 Practical Exercises

### 🖆 Exercise: Upload a Build Artifact

1. Create a Node.js application.
2. Configure a GitHub Actions workflow.
3. Build the application.
4. Upload the `dist/` directory.
5. Open the workflow run.
6. Download the generated artifact.
7. Inspect its contents.

### 🖆 Exercise: Share Artifacts Between Jobs

1. Create a build job.
2. Generate application files.
3. Upload the build artifact.
4. Create a separate deployment job.
5. Add `needs: build`.
6. Download the artifact.
7. Verify that deployment uses the downloaded files.

### 🖆 Exercise: Upload Test Reports

1. Configure automated tests.
2. Generate a test report.
3. Upload the report as an artifact.
4. Run a failing test.
5. Verify that the report is uploaded using `if: always()`.

### 🖆 Exercise: Artifact Retention

1. Upload an artifact.
2. Configure a retention period.
3. Inspect its metadata.
4. Compare artifact retention settings.
5. Identify an appropriate retention period for build outputs and diagnostic logs.

### 🖆 Exercise: Multi-Environment Deployment

1. Build the application once.
2. Upload the build artifact.
3. Download it in the development deployment job.
4. Reuse it in the staging job.
5. Reuse it in the production job.
6. Verify that all environments receive the same build output.

# 🗁 Key Takeaways

* Artifacts preserve files generated by workflow runs.
* `actions/upload-artifact` uploads files and directories.
* `actions/download-artifact` retrieves uploaded artifacts.
* Artifacts allow separate jobs to share build outputs.
* The `needs` property controls job execution dependencies.
* Artifacts can contain builds, reports, packages, and diagnostic logs.
* Retention periods control how long artifacts remain available.
* Artifact metadata includes an ID, URL, and digest.
* Artifacts and caches have different purposes.
* Artifact security requires careful access control and sensitive-file handling.
* Reusing the same build artifact across deployment stages improves release consistency.
