# CI/CD Pipeline Security

CI/CD pipeline security is the practice of protecting automated software development, integration, testing, packaging, and deployment processes against unauthorized access, malicious modifications, credential theft, and supply-chain attacks.

A CI/CD pipeline has access to source code, build environments, deployment credentials, artifact repositories, and production infrastructure. Consequently, compromising a pipeline can give an attacker a direct path to the software supply chain and production systems.

Pipeline security ensures that every stage of software delivery operates with appropriate identity verification, access control, isolation, integrity validation, and auditing.

# 🗁 Understanding Pipeline Security

### 🖆 What Is CI/CD Pipeline Security?

CI/CD pipeline security involves protecting the infrastructure, configuration, identities, credentials, and execution processes used to build and deploy software.

Its main objectives are:

* Prevent unauthorized pipeline execution.
* Protect source code and build configurations.
* Secure CI/CD credentials.
* Isolate build environments.
* Prevent malicious dependency injection.
* Protect build artifacts.
* Restrict deployment permissions.
* Detect suspicious pipeline activity.
* Maintain software supply-chain integrity.

### 🖆 CI/CD Attack Surface

A pipeline contains multiple components that can become attack targets.

| Component | Potential Security Risk |
|---|---|
| Source repository | Unauthorized code modification |
| Workflow configuration | Malicious pipeline execution |
| Build runner | Execution environment compromise |
| Dependencies | Malicious or vulnerable packages |
| Secrets | Credential theft |
| Artifacts | Unauthorized modification |
| Container registry | Image substitution |
| Deployment credentials | Production compromise |
| Third-party actions | Supply-chain attacks |
| CI/CD platform | Account or administrative compromise |

### 🖆 Secure CI/CD Architecture

```mermaid
flowchart TD
    A["Developer"] --> B["Protected Source Repository"]
    B --> C["Authenticated CI/CD Workflow"]
    C --> D["Isolated Build Runner"]
    D --> E["Automated Testing"]
    E --> F["Security Scanning"]
    F --> G["Signed Artifact"]
    G --> H["Trusted Artifact Registry"]
    H --> I["Deployment Approval"]
    I --> J["Production Environment"]
    J --> K["Monitoring and Auditing"]
```

Every transition should enforce appropriate security controls.

# 🗁 Common CI/CD Security Threats

### 🖆 Pipeline Injection

Pipeline injection occurs when untrusted input is interpreted as executable commands or expressions.

For example, a workflow may use pull request metadata directly in a shell command.

Unsafe GitHub Actions example:

```yaml
name: Comment Handler

on:
  pull_request:
    types:
      - opened

jobs:
  process:
    runs-on: ubuntu-latest

    steps:
      - name: Process Title
        run: |
          echo "${{ github.event.pull_request.title }}"
```

If an attacker supplies shell syntax in the pull request title, the expression may become part of the executed shell script.

A safer approach is to pass untrusted values through environment variables and quote their use:

```yaml
name: Comment Handler

on:
  pull_request:
    types:
      - opened

jobs:
  process:
    runs-on: ubuntu-latest

    steps:
      - name: Process Title
        env:
          PR_TITLE: ${{ github.event.pull_request.title }}
        run: |
          printf '%s\n' "$PR_TITLE"
```

Environment variables reduce the risk of expression-based shell injection, but the value must still be treated as untrusted input.

### 🖆 Credential Theft

Pipeline jobs often have access to sensitive credentials.

An attacker who executes malicious code in a privileged workflow may attempt to:

* Read environment variables.
* Access credential files.
* Extract authentication tokens.
* Upload secrets to external servers.
* Use stolen credentials against production systems.

Mitigation:

* Restrict secret access.
* Use short-lived credentials.
* Apply least privilege.
* Avoid exposing secrets to untrusted workflows.
* Monitor credential usage.

### 🖆 Runner Compromise

A compromised runner can affect the jobs executed within its environment.

Potential consequences include:

* Credential extraction.
* Source code modification.
* Artifact manipulation.
* Unauthorized network communication.
* Persistence across jobs.

Use isolated, ephemeral runners for sensitive workflows.

### 🖆 Dependency and Action Compromise

A third-party dependency or CI/CD action may contain malicious code.

For example, a compromised GitHub Action could execute inside a workflow with access to repository credentials.

Mitigation:

* Use trusted actions.
* Pin actions to verified commit SHAs.
* Review third-party action source code.
* Monitor dependency vulnerabilities.
* Restrict workflow permissions.

### 🖆 Artifact Tampering

An attacker may modify an artifact after the build process but before deployment.

This can introduce malicious code without modifying the original source repository.

Mitigation:

* Generate artifact checksums.
* Sign release artifacts.
* Verify signatures before deployment.
* Use immutable artifact references.
* Restrict registry publishing permissions.

### 🖆 Unauthorized Deployment

An attacker with excessive deployment permissions may deploy malicious or unapproved software.

Mitigation:

* Protect production environments.
* Require approval for sensitive deployments.
* Restrict deployment branches.
* Use separate production credentials.
* Audit deployment activity.

# 🗁 Source Code Repository Security

### 🖆 Protect Important Branches

Protected branches prevent unauthorized modifications to important branches such as `main` and `production`.

Common protection requirements include:

* Pull requests instead of direct pushes.
* Required code reviews.
* Required status checks.
* Restricted push permissions.
* Restricted force pushes.
* Restricted branch deletion.

A production deployment should generally use code that has passed the repository's required review and validation process.

### 🖆 Require Pull Request Reviews

Code review helps detect:

* Suspicious workflow modifications.
* Hardcoded credentials.
* Unsafe shell commands.
* Dependency changes.
* Unauthorized deployment logic.
* Unexpected permission changes.

Changes to CI/CD configuration should receive particular attention because workflow files can influence the security of the entire delivery process.

### 🖆 CODEOWNERS

GitHub CODEOWNERS can automatically request reviews from designated owners.

Example:

```text
# CI/CD configuration owners
.github/workflows/ @devops-team

# Infrastructure owners
terraform/ @infrastructure-team

# Application security owners
security/ @security-team
```

Save the file as:

```text
.github/CODEOWNERS
```

Configure branch protection to require approval from code owners where appropriate.

# 🗁 GitHub Actions Security

### 🖆 Restrict Workflow Permissions

GitHub Actions supports explicit permission declarations.

Avoid granting every workflow broad repository permissions.

Example:

```yaml
name: Test Application

on:
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run Tests
        run: npm test
```

This workflow only requests read access to repository contents.

For workflows that publish packages or deploy applications, grant additional permissions only when required.

### 🖆 Pin Third-Party Actions

A mutable action reference such as:

```yaml
uses: actions/checkout@v4
```

can resolve to a newer commit within that release line.

For stronger supply-chain control, pin the action to a verified full commit SHA:

```yaml
uses: actions/checkout@FULL_VERIFIED_COMMIT_SHA
```

A full commit SHA identifies a specific action revision.

Keep pinned actions updated through a controlled dependency update process.

### 🖆 Avoid Untrusted Pull Request Execution

Pull request workflows may execute code contributed by external users.

The `pull_request` event generally provides a safer default security model for testing untrusted contributions because its token permissions and secret availability are restricted.

The `pull_request_target` event runs in the context of the base repository and can have access to elevated permissions and secrets.

Never combine privileged `pull_request_target` workflows with blindly checking out and executing untrusted pull request code.

### 🖆 Secure GitHub Actions Permissions

Example:

```yaml
name: Secure Build

on:
  push:
    branches:
      - main

permissions:
  contents: read
  packages: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@FULL_VERIFIED_COMMIT_SHA

      - name: Build Application
        run: npm ci && npm run build
```

The workflow receives only the permissions required to read repository content and publish packages.

Replace the illustrative action reference with an actual verified commit SHA.

# 🗁 Build Runner Security

### 🖆 What Is a Build Runner?

A build runner is an execution environment that processes CI/CD jobs.

It may execute:

* Shell commands.
* Build tools.
* Tests.
* Package managers.
* Container builds.
* Deployment scripts.
* Security scanners.

A runner can be hosted by a CI/CD provider or managed by an organization.

### 🖆 Hosted Runners

Hosted runners are provisioned and managed by the CI/CD platform.

Advantages:

* Less infrastructure maintenance.
* Convenient environment provisioning.
* Integration with the CI/CD platform.
* Support for ephemeral job environments.

Security considerations:

* Control which workflows can execute.
* Avoid unnecessary secret exposure.
* Restrict network access where possible.
* Use trusted workflow configurations.

### 🖆 Self-Hosted Runners

Self-hosted runners are managed by the organization.

Advantages:

* Greater infrastructure control.
* Custom operating systems and software.
* Private network connectivity.
* Specialized hardware access.

Risks:

* Persistent compromise.
* Inadequate patching.
* Credential exposure.
* Network access abuse.
* Cross-job contamination.

### 🖆 Ephemeral Runners

An ephemeral runner is created for a job or limited execution period and then destroyed.

```mermaid
flowchart TD
    A["Provision Runner"] --> B["Execute Job"]
    B --> C["Collect Approved Outputs"]
    C --> D["Destroy Runner"]
    D --> E["Provision Fresh Runner"]
```

Ephemeral runners reduce the possibility of one job affecting a future job through persistent filesystem modifications or compromised background processes.

### 🖆 Runner Isolation Best Practices

* Use separate runners for trusted and untrusted workloads.
* Prefer ephemeral runners for sensitive jobs.
* Avoid running jobs as privileged users.
* Keep runner software patched.
* Restrict unnecessary network access.
* Prevent untrusted jobs from accessing production networks.
* Remove temporary credentials after execution.
* Monitor runner activity.

# 🗁 CI/CD Secrets Security

### 🖆 Secret Management Principles

CI/CD systems commonly use credentials for source control, package publishing, cloud authentication, and deployment.

Follow these principles:

* Never commit credentials to source control.
* Use dedicated secret stores.
* Scope secrets to specific repositories and environments.
* Restrict secret access to authorized jobs.
* Prefer short-lived credentials.
* Rotate compromised credentials.
* Prevent secrets from appearing in logs.
* Audit secret access.

### 🖆 OIDC Authentication

OpenID Connect allows CI/CD workflows to authenticate with supported cloud providers without storing long-lived cloud access keys.

The pipeline obtains an identity token and exchanges it for temporary credentials.

```mermaid
sequenceDiagram
    participant Workflow
    participant Identity as Identity Provider
    participant Cloud as Cloud Provider

    Workflow->>Identity: Request Identity Token
    Identity-->>Workflow: Signed Token
    Workflow->>Cloud: Exchange Token
    Cloud->>Cloud: Validate Identity and Trust Policy
    Cloud-->>Workflow: Temporary Credentials
    Workflow->>Cloud: Perform Authorized Operation
```

Configure trust policies to restrict which repositories, branches, environments, and workflows can assume the deployment identity.

# 🗁 Artifact and Build Integrity

### 🖆 Build Integrity

Build integrity means ensuring that an artifact is produced by an authorized and trustworthy build process.

Controls include:

* Trusted source revisions.
* Controlled build environments.
* Dependency verification.
* Build provenance.
* Artifact checksums.
* Digital signatures.

### 🖆 Build Once, Deploy Many

Build the application once and promote the same artifact through development, staging, and production.

```mermaid
flowchart LR
    A["Source Revision"] --> B["Trusted Build"]
    B --> C["Artifact v1.0.0"]
    C --> D["Development"]
    D --> E["Staging"]
    E --> F["Production"]
```

Rebuilding independently for each environment can produce different outputs and weaken release traceability.

### 🖆 Artifact Verification

Before deployment:

1. Retrieve the expected artifact.
2. Verify its digest.
3. Verify its digital signature.
4. Inspect provenance where available.
5. Evaluate security policy requirements.
6. Deploy only after successful verification.

A deployment pipeline should reject artifacts that do not meet its trust requirements.

# 🗁 Network Security for CI/CD

### 🖆 Restrict Network Access

CI/CD jobs should only communicate with systems required to complete their tasks.

Examples include:

* Source repositories.
* Package registries.
* Artifact repositories.
* Cloud APIs.
* Deployment targets.

Unrestricted outbound network access can make it easier for malicious pipeline code to exfiltrate data.

### 🖆 Network Segmentation

Separate CI/CD infrastructure from production infrastructure.

Example:

```mermaid
flowchart TD
    A["Developer Network"] --> B["CI/CD Network"]
    B --> C["Build Environment"]
    C --> D["Artifact Registry"]
    D --> E["Controlled Deployment Gateway"]
    E --> F["Production Network"]
```

Build jobs should not automatically receive unrestricted access to production systems.

### 🖆 Secure Communication

Use encrypted connections for communication between:

* CI/CD platforms and repositories.
* Runners and package registries.
* Build systems and artifact repositories.
* Deployment systems and servers.

Validate TLS certificates and avoid disabling certificate verification to resolve connectivity problems.

# 🗁 Pipeline Policy Enforcement

### 🖆 What Is Policy Enforcement?

Policy enforcement applies predefined security requirements to pipeline execution.

A policy may determine whether a build, artifact, or deployment is allowed.

Examples:

* Block critical dependency vulnerabilities.
* Reject unsigned production artifacts.
* Require successful tests.
* Restrict deployment to protected branches.
* Require approval for production releases.
* Reject containers running with prohibited configurations.

### 🖆 Policy as Code

Policy as Code expresses security and compliance requirements in machine-readable rules.

Tools include:

* <Entity value="Open Policy Agent (OPA)" category="software" disambig="Open-source policy engine for policy-as-code decisions"/>.
* <Entity value="Conftest" category="software" disambig="Policy testing tool using Open Policy Agent"/>.
* <Entity value="Kyverno" category="software" disambig="Kubernetes policy engine"/>.
* <Entity value="Checkov" category="software" disambig="Infrastructure-as-code security and compliance scanner"/>.

Example OPA policy:

```rego
package cicd.security

deny contains message if {
    input.artifact.signature_verified == false
    message := "Unsigned artifacts are not permitted"
}
```

This illustrates a simple policy rule that rejects an artifact when its signature verification result is false.

The pipeline or policy enforcement system must evaluate the policy and block deployment when the rule is violated.

### 🖆 Security Gates

A security gate is a pipeline checkpoint that must be passed before execution can continue.

```mermaid
flowchart TD
    A["Build"] --> B["Unit Tests"]
    B --> C["Dependency Scan"]
    C --> D["Artifact Verification"]
    D --> E["Approval"]
    E --> F["Deploy"]
    C --> G{"Vulnerabilities Within Policy?"}
    G -->|No| H["Block Pipeline"]
    G -->|Yes| D
```

Security gates make security requirements enforceable rather than relying entirely on manual reviews.

# 🗁 Monitoring and Auditing

### 🖆 Pipeline Audit Logs

Audit logs provide records of security-relevant pipeline events.

Important events include:

* Workflow execution.
* User authentication.
* Permission changes.
* Secret access where auditable.
* Runner registration.
* Artifact publication.
* Deployment execution.
* Environment approval.
* Configuration changes.

### 🖆 Suspicious Pipeline Activity

Monitor for unusual behavior such as:

* Unexpected workflow modifications.
* Unauthorized deployment attempts.
* Unusual token usage.
* New or unexpected runners.
* Unexpected outbound network connections.
* Unapproved artifact publishing.
* Repeated authentication failures.

### 🖆 Incident Investigation

When suspicious activity is detected:

1. Identify the affected workflow.
2. Determine the execution time.
3. Inspect workflow logs.
4. Identify the responsible account or token.
5. Review modified files and artifacts.
6. Revoke compromised credentials.
7. Isolate affected runners.
8. Verify production systems.
9. Restore trusted artifacts.
10. Document the incident and corrective actions.

# 🗁 Secure CI/CD Pipeline Checklist

### 🖆 Source Control

* [ ] Protect production branches.
* [ ] Require pull request reviews.
* [ ] Require successful status checks.
* [ ] Restrict force pushes.
* [ ] Review workflow configuration changes.
* [ ] Configure CODEOWNERS for sensitive files.

### 🖆 Workflow Security

* [ ] Use explicit workflow permissions.
* [ ] Pin third-party actions to verified commit SHAs.
* [ ] Avoid executing untrusted input in shell commands.
* [ ] Restrict privileged pull request workflows.
* [ ] Review third-party workflow dependencies.
* [ ] Require appropriate deployment approvals.

### 🖆 Runner Security

* [ ] Use trusted runner environments.
* [ ] Prefer ephemeral runners for sensitive jobs.
* [ ] Separate trusted and untrusted workloads.
* [ ] Keep runner software updated.
* [ ] Restrict network access.
* [ ] Avoid unnecessary privileged execution.

### 🖆 Secrets and Identity

* [ ] Store credentials securely.
* [ ] Apply least privilege.
* [ ] Use short-lived credentials.
* [ ] Prefer OIDC for supported cloud authentication.
* [ ] Prevent secrets from appearing in logs.
* [ ] Rotate compromised credentials.

### 🖆 Artifact Security

* [ ] Scan dependencies.
* [ ] Scan container images.
* [ ] Generate SBOMs.
* [ ] Verify artifact checksums.
* [ ] Sign release artifacts.
* [ ] Verify signatures before deployment.
* [ ] Use immutable artifact references.
* [ ] Preserve build provenance.

### 🖆 Monitoring

* [ ] Enable audit logging.
* [ ] Monitor workflow configuration changes.
* [ ] Monitor deployment activity.
* [ ] Review runner activity.
* [ ] Investigate suspicious authentication.
* [ ] Maintain an incident response procedure.

# 🗁 Practical Exercises

### 🖆 Exercise: Restrict GitHub Actions Permissions

1. Create a GitHub repository.
2. Create a workflow that runs automated tests.
3. Set explicit workflow permissions.
4. Grant only read access to repository contents.
5. Run the workflow.
6. Inspect the workflow's token permissions.
7. Compare the results with a workflow using broader permissions.

### 🖆 Exercise: Secure Pull Request Workflows

1. Create a repository with a protected main branch.
2. Configure required pull request reviews.
3. Create a workflow triggered by `pull_request`.
4. Pass untrusted metadata through environment variables.
5. Avoid executing pull request content as shell commands.
6. Review the security behavior of `pull_request_target`.
7. Document the differences.

### 🖆 Exercise: Runner Isolation

1. Set up a test CI/CD runner.
2. Execute a simple build job.
3. Inspect the runner's filesystem.
4. Configure a disposable runner environment.
5. Execute another build.
6. Destroy the runner after completion.
7. Verify that the next job receives a clean environment.

### 🖆 Exercise: OIDC Cloud Authentication

1. Configure an OIDC identity provider.
2. Create a restricted cloud deployment role.
3. Configure a repository-specific trust policy.
4. Grant `id-token: write` to the required GitHub Actions workflow.
5. Exchange the identity token for temporary credentials.
6. Verify the authenticated cloud identity.
7. Confirm that no permanent cloud access keys are stored in repository secrets.

### 🖆 Exercise: Artifact Verification

1. Build a container image.
2. Generate its digest.
3. Sign the image using Cosign.
4. Verify the signature.
5. Create a deployment workflow.
6. Verify the image before deployment.
7. Reject an unsigned or incorrectly signed image.

### 🖆 Exercise: Pipeline Security Audit

1. Review an existing CI/CD workflow.
2. Identify excessive permissions.
3. Find hardcoded credentials or unsafe secret usage.
4. Inspect third-party action references.
5. Review runner configuration.
6. Evaluate artifact publishing permissions.
7. Create a remediation checklist.
8. Apply the improvements and rerun the pipeline.

# 🗁 Key Takeaways

* CI/CD pipelines are critical software supply-chain infrastructure and must be protected accordingly.
* Pipeline injection, credential theft, runner compromise, and artifact tampering are major threats.
* Protect source repositories through branch protection, reviews, and CODEOWNERS.
* Use explicit workflow permissions and pin third-party actions to verified commit SHAs.
* Avoid executing untrusted pull request code in privileged workflows.
* Prefer isolated and ephemeral runners for sensitive workloads.
* Protect secrets through least privilege, secure storage, and short-lived credentials.
* Use OIDC to avoid long-lived cloud credentials where supported.
* Verify artifact integrity, signatures, and provenance before deployment.
* Apply network segmentation and restrict unnecessary connectivity.
* Enforce security policies through automated pipeline gates.
* Maintain audit logs and incident response procedures.
