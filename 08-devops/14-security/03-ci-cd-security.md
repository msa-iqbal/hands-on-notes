# CI/CD Security

CI/CD security protects continuous integration and continuous delivery or deployment pipelines from unauthorized access, malicious code, compromised dependencies, credential theft, and software supply-chain attacks.

CI/CD pipelines automate critical software delivery operations, including:

* Source-code retrieval.
* Dependency installation.
* Compilation and building.
* Automated testing.
* Security scanning.
* Artifact creation.
* Artifact publishing.
* Deployment to infrastructure.

Because pipelines can access source code, credentials, registries, cloud services, and production environments, compromising a pipeline can provide attackers with a direct path into an organization's software supply chain.

# 🗁 CI/CD Security Objectives

A secure CI/CD pipeline should provide:

**Confidentiality**

Protect credentials, tokens, private source code, and sensitive configuration.

**Integrity**

Ensure that source code, build processes, dependencies, and deployment artifacts cannot be modified without authorization.

**Availability**

Ensure that pipelines and their supporting services remain available and recoverable.

**Authenticity**

Verify the identity of users, automation systems, dependencies, and published artifacts.

**Traceability**

Maintain reliable records of pipeline execution, approvals, artifact creation, and deployments.

# 🗁 CI/CD Pipeline Attack Surface

A CI/CD environment contains multiple components that can become attack targets.

Common attack surfaces include:

* Source-code repositories.
* Pull requests and merge requests.
* Webhooks.
* CI/CD runners.
* Pipeline configuration files.
* Build scripts.
* Dependency repositories.
* Package registries.
* Container registries.
* Deployment credentials.
* Artifact storage.
* Cloud APIs.
* Third-party pipeline integrations.

```mermaid id="w9k3fp"
flowchart TD
    D[Developer] --> G[Source Repository]
    G --> P[Pipeline Configuration]
    P --> R[CI/CD Runner]
    R --> DEP[Dependency Sources]
    R --> B[Build Process]
    B --> T[Testing and Security Scanning]
    T --> A[Artifact Registry]
    A --> CD[Deployment Pipeline]
    CD --> C[Cloud Infrastructure]
    CD --> PROD[Production Environment]
    X[Attacker] -.-> G
    X -.-> R
    X -.-> DEP
    X -.-> A
    X -.-> CD
```

Each component should have appropriate authentication, authorization, validation, monitoring, and isolation.

# 🗁 Common CI/CD Security Threats

**Pipeline Injection**

An attacker modifies pipeline configuration or build scripts to execute unauthorized commands.

**Credential Theft**

An attacker obtains pipeline secrets, cloud credentials, registry passwords, or access tokens.

**Malicious Pull Requests**

Untrusted contributions execute malicious code during automated builds or tests.

**Dependency Confusion**

An attacker publishes a malicious package with a name or version that causes a build system to select the attacker's package instead of the intended internal dependency.

**Dependency Substitution**

A legitimate dependency is replaced with a compromised version.

**Runner Compromise**

An attacker compromises a build runner and uses its permissions to access other systems.

**Artifact Tampering**

An attacker modifies a build artifact before it is published or deployed.

**Unauthorized Deployment**

An attacker triggers a deployment without the required authorization or approval.

**Build Cache Poisoning**

An attacker influences cached build outputs so later builds consume malicious or incorrect results.

**Supply-Chain Compromise**

An attacker compromises an upstream component, tool, dependency, or service used during software delivery.

# 🗁 Secure Source Code Repositories

Source repositories are the starting point of most CI/CD pipelines.

Repository security practices include:

* Require strong authentication.
* Enable multi-factor authentication.
* Restrict repository permissions.
* Protect important branches.
* Require pull requests for protected branches.
* Require code reviews.
* Require status checks before merging.
* Restrict force pushes.
* Audit repository access.
* Enable secret scanning.
* Review third-party application permissions.

Protected branches help prevent unauthorized modifications to production-bound code.

A typical branch protection policy may require:

| Control | Purpose |
|---|---|
| Pull request | Review changes before merging |
| Required reviews | Obtain independent approval |
| Status checks | Require successful automated tests |
| Signed commits | Verify commit authenticity |
| Restricted pushes | Limit direct modifications |
| Force-push restrictions | Preserve branch history |
| Conversation resolution | Require review feedback to be addressed |

Branch protection should be enforced on the branches that control releases and production deployments.

# 🗁 Pull Request Security

Pull requests introduce code from contributors into a shared repository.

Automated workflows that execute pull-request code must be treated as potentially untrusted.

Risks include:

* Malicious build scripts.
* Modified dependency manifests.
* Unexpected test commands.
* Secret exfiltration.
* Unauthorized access to deployment systems.

Important practices:

* Avoid exposing production secrets to untrusted pull requests.
* Use isolated runners for untrusted code.
* Restrict workflow permissions.
* Review modifications to pipeline configuration.
* Avoid executing untrusted code in privileged deployment contexts.
* Validate external contributions before merging.

For GitHub Actions, workflows triggered by `pull_request` generally have restricted access to repository secrets, while `pull_request_target` executes in the context of the base repository and can have access to elevated privileges.

Never execute untrusted pull-request code in a privileged `pull_request_target` workflow without carefully separating trusted operations from untrusted code execution.

# 🗁 CI/CD Runner Security

A runner is the execution environment that processes pipeline jobs.

Examples include:

* GitHub-hosted runners.
* GitLab runners.
* Jenkins agents.
* Self-hosted build machines.
* Kubernetes-based CI workers.

Runner security practices include:

* Use isolated execution environments.
* Avoid sharing sensitive state between unrelated jobs.
* Restrict runner network access.
* Keep runner software updated.
* Limit runner permissions.
* Destroy temporary execution environments after use.
* Monitor runner activity.
* Restrict access to runner administration.
* Avoid running untrusted jobs on privileged self-hosted runners.

**Ephemeral Runners**

Ephemeral runners are created for a job or short-lived execution period and then destroyed.

They reduce the possibility of persistent compromise between pipeline executions.

```mermaid id="q8m4dz"
flowchart TD
    A[Pipeline Job Requested] --> B[Create Temporary Runner]
    B --> C[Execute Job]
    C --> D[Collect Approved Artifacts]
    D --> E[Destroy Runner]
    E --> F[Runner Environment Cleaned]
```

Self-hosted runners require particular attention because they may have access to internal networks, cloud credentials, and organizational infrastructure.

# 🗁 Pipeline Permissions

Pipeline jobs should receive only the permissions needed to complete their tasks.

Avoid granting every workflow administrative access to repositories, cloud environments, or deployment systems.

For GitHub Actions, use explicit workflow permissions.

Example:

```yaml
name: Secure CI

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
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Build application
        run: npm run build
```

The workflow receives read-only repository content permission rather than broad default permissions.

When a job needs additional permissions, grant them at the narrowest possible scope.

```yaml
jobs:
  publish:
    permissions:
      contents: read
      packages: write

    runs-on: ubuntu-latest

    steps:
      - name: Publish package
        run: echo "Publish approved package"
```

The example illustrates permission scope; an actual publishing workflow must also authenticate to its registry securely.

# 🗁 Secure Pipeline Configuration

Pipeline configuration is executable infrastructure and should be treated as security-sensitive code.

Security practices include:

* Store pipeline definitions in version control.
* Require reviews for pipeline changes.
* Restrict write access to workflow files.
* Avoid hardcoded credentials.
* Pin third-party actions and plugins.
* Validate user-controlled parameters.
* Restrict job permissions.
* Separate build and deployment jobs.
* Require approval for sensitive environments.
* Review shell commands for injection risks.

Avoid constructing shell commands directly from untrusted input.

For example, this pattern is risky:

```yaml
- name: Process input
  run: echo "${{ github.event.pull_request.title }}"
```

The expression inserts event-controlled content directly into a shell command.

A safer approach is to pass untrusted values through environment variables and quote them appropriately:

```yaml
- name: Process input
  env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: |
    printf '%s\n' "$PR_TITLE"
```

The environment-variable approach reduces shell-expression injection risks, but commands that interpret the value must still validate it according to their requirements.

# 🗁 Third-Party Action Security

CI/CD systems frequently depend on third-party actions, plugins, and reusable components.

A compromised or malicious action can access the permissions and data available to its execution context.

Security practices include:

* Prefer trusted and maintained actions.
* Review action source code.
* Restrict action permissions.
* Pin actions to full commit SHAs.
* Monitor upstream security advisories.
* Update pinned versions through a controlled process.
* Avoid unnecessary actions.
* Restrict secrets available to individual jobs.

Example:

```yaml
steps:
  - name: Checkout source
    uses: actions/checkout@FULL_40_CHARACTER_COMMIT_SHA
```

A full commit SHA provides an immutable reference to a specific action revision.

A version tag such as `@v4` is easier to maintain, but the tag can potentially move to another commit.

Use verified commit SHAs when strict supply-chain integrity is required.

# 🗁 Secrets Management in CI/CD

CI/CD systems often require access to sensitive values.

Examples:

* Registry credentials.
* Cloud access tokens.
* SSH private keys.
* Deployment passwords.
* Signing keys.
* Database credentials.
* API tokens.

Best practices include:

* Store secrets in dedicated secret-management systems.
* Use platform-provided secret stores appropriately.
* Limit secret access to authorized jobs.
* Avoid exposing secrets to untrusted pull requests.
* Rotate credentials regularly.
* Use short-lived credentials where possible.
* Never print secrets in pipeline logs.
* Avoid placing secrets in command-line arguments when they may be exposed.
* Separate development, staging, and production credentials.

Example using GitHub Actions:

```yaml
steps:
  - name: Deploy application
    env:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
    run: ./deploy.sh
```

The deployment script should read the token from the environment without printing it or exposing it in diagnostic output.

Secret masking is a useful protection, but it is not a substitute for preventing secrets from entering logs or untrusted execution environments.

# 🗁 Short-Lived Credentials and Workload Identity

Long-lived credentials increase the consequences of accidental exposure.

Modern CI/CD systems can use workload identity federation to obtain temporary credentials.

The general process is:

1. The pipeline establishes its identity with an identity provider.
2. The cloud provider validates the identity token.
3. The cloud provider evaluates the trust policy.
4. Temporary credentials are issued.
5. The pipeline uses those credentials for authorized operations.
6. Credentials expire automatically.

```mermaid id="j5f9qx"
sequenceDiagram
    participant P as CI Pipeline
    participant I as Identity Provider
    participant C as Cloud Provider
    P->>I: Request Identity Token
    I-->>P: Signed Identity Token
    P->>C: Exchange Token
    C->>C: Validate Trust Policy
    C-->>P: Temporary Credentials
    P->>C: Perform Authorized Operation
```

Benefits include:

* Reduced dependence on long-lived secrets.
* Shorter credential exposure windows.
* Better identity-based access control.
* Improved auditability.
* Easier credential lifecycle management.

Workload identity should be restricted by repository, branch, workflow, environment, and other relevant identity claims.

# 🗁 Build Environment Isolation

Build environments should be isolated from production infrastructure and unrelated workloads.

Important controls include:

* Separate build and deployment environments.
* Use temporary workspaces.
* Restrict network access.
* Limit filesystem permissions.
* Prevent access to host runtime sockets.
* Restrict access to internal services.
* Use controlled dependency sources.
* Clean up build outputs and temporary files.
* Avoid running untrusted jobs on privileged infrastructure.

Isolation reduces the impact of malicious code executing during builds or tests.

# 🗁 Dependency Security

Dependencies introduce external code into applications and build environments.

A secure dependency-management process should include:

* Dependency inventory.
* Vulnerability scanning.
* Version pinning.
* Lockfile validation.
* Trusted package registries.
* Automated update reviews.
* License checks where required.
* Dependency provenance verification.

Common software composition analysis tools include:

* Dependabot.
* Renovate.
* Snyk.
* OWASP Dependency-Check.
* Trivy.

Example:

```bash
npm audit
```

For a more controlled dependency installation:

```bash
npm ci
```

`npm ci` installs dependencies from the lockfile and fails when the package manifest and lockfile are inconsistent.

It improves build reproducibility, but it does not independently guarantee that dependencies are trustworthy or vulnerability-free.

# 🗁 Build Integrity and Reproducibility

Build integrity ensures that generated artifacts correspond to the intended source code and build process.

Reproducible builds aim to produce equivalent outputs when the same source and controlled build inputs are used.

Important practices include:

* Pin toolchain versions.
* Lock dependency versions.
* Control build environments.
* Use trusted build infrastructure.
* Record source revisions.
* Record build parameters.
* Preserve build logs.
* Verify artifact checksums.
* Generate provenance attestations.

A software build should be traceable to:

* Source repository.
* Commit identifier.
* Dependency versions.
* Build toolchain.
* Pipeline execution.
* Artifact digest.

# 🗁 Artifact Security

Build artifacts may include:

* Executable binaries.
* Container images.
* Application packages.
* Libraries.
* Deployment bundles.
* Infrastructure packages.

Artifact security practices include:

* Store artifacts in controlled registries.
* Restrict publishing permissions.
* Verify artifact checksums.
* Sign important artifacts.
* Scan artifacts before release.
* Preserve provenance metadata.
* Prevent unauthorized replacement.
* Define retention and cleanup policies.

Example checksum generation:

```bash
sha256sum application.tar.gz
```

Checksum verification:

```bash
sha256sum --check application.tar.gz.sha256
```

A checksum helps detect unexpected changes when compared against a trusted reference. It does not establish publisher authenticity unless the checksum itself is obtained through a trusted channel or authenticated mechanism.

# 🗁 Software Supply Chain Security

Software supply-chain security protects the complete process through which software is developed, built, distributed, and deployed.

A software supply chain includes:

* Source code.
* Dependencies.
* Build tools.
* CI/CD systems.
* Artifacts.
* Registries.
* Deployment systems.
* Infrastructure.

```mermaid id="t8z2mn"
flowchart LR
    S[Source Code] --> D[Dependencies]
    D --> B[Build System]
    B --> A[Artifacts]
    A --> R[Registry]
    R --> P[Production]
    S -. Security Controls .-> V[Verification]
    D -. Security Controls .-> V
    B -. Security Controls .-> V
    A -. Security Controls .-> V
    R -. Security Controls .-> V
    V --> P
```

Supply-chain security focuses on provenance, authenticity, integrity, dependency trust, and controlled distribution.

# 🗁 Software Bill of Materials

A Software Bill of Materials (SBOM) is a structured inventory of software components and dependencies.

It helps organizations understand what is included in an application or artifact.

An SBOM may contain:

* Component names.
* Component versions.
* Package identifiers.
* Supplier information.
* Dependency relationships.
* License information.
* Component hashes.

Common SBOM formats include:

* SPDX.
* CycloneDX.

SBOM generation can be integrated into CI/CD pipelines.

Example using Syft:

```bash
syft my-app:1.0 -o cyclonedx-json > sbom.json
```

SBOMs support vulnerability analysis, dependency transparency, compliance activities, and incident response.

An SBOM is an inventory, not a security certification. Its usefulness depends on accuracy, completeness, and maintenance.

# 🗁 Build Provenance and Attestations

Build provenance records information about how an artifact was produced.

It can describe:

* Source repository.
* Source revision.
* Build platform.
* Build process.
* Build parameters.
* Dependencies.
* Artifact identity.

Attestations provide verifiable statements about software artifacts.

The SLSA framework defines levels and requirements for improving software supply-chain security.

A provenance attestation can help a deployment system verify that an artifact originated from an approved build process.

```mermaid id="m2x7vc"
flowchart TD
    S[Approved Source Revision] --> B[Controlled Build]
    B --> A[Artifact]
    B --> P[Provenance Generation]
    A --> V[Artifact Verification]
    P --> V
    V --> D{Policy Satisfied?}
    D -->|Yes| R[Deploy]
    D -->|No| X[Reject]
```

Provenance is especially useful when organizations need to verify not only what artifact they are deploying, but also how it was created.

# 🗁 Deployment Security

Deployment operations frequently have access to production infrastructure and sensitive resources.

Security practices include:

* Separate deployment permissions from build permissions.
* Use environment-specific credentials.
* Restrict production deployment identities.
* Require approvals for sensitive releases.
* Verify artifacts before deployment.
* Use protected deployment environments.
* Record deployment activity.
* Support controlled rollback.
* Monitor deployment outcomes.

Production deployment credentials should not be available to every pipeline job.

A build job generally needs permission to produce and publish artifacts, while a deployment job needs permission to release approved artifacts into a specific environment.

# 🗁 Environment Protection

Development, staging, and production environments should have clearly separated access policies.

| Environment | Typical Access |
|---|---|
| Development | Developers and CI systems |
| Testing | Development and QA teams |
| Staging | Authorized release teams |
| Production | Restricted deployment identities and operators |

Important controls include:

* Separate cloud accounts or projects where appropriate.
* Environment-specific secret stores.
* Network segmentation.
* Different IAM roles.
* Restricted production access.
* Approval requirements.
* Deployment audit records.

Production credentials should never be reused casually across development and testing environments.

# 🗁 Deployment Approval Controls

Sensitive deployments may require manual or policy-based approval.

Approval policies can consider:

* Deployment target.
* Artifact provenance.
* Security scan results.
* Change-management requirements.
* Release authorization.
* Risk classification.

A typical deployment workflow:

```mermaid id="z9m4qw"
flowchart TD
    A[Build Artifact] --> B[Security Validation]
    B --> C{Validation Passed?}
    C -->|No| X[Reject Release]
    C -->|Yes| D[Request Production Approval]
    D --> E{Authorized?}
    E -->|No| X
    E -->|Yes| F[Deploy]
    F --> G[Post-Deployment Verification]
```

Approval mechanisms should not be bypassable through alternative workflows or unrestricted deployment credentials.

# 🗁 CI/CD Security Gates

Security gates prevent pipeline progression when defined security requirements are not satisfied.

Examples include:

* Failed unit tests.
* Critical dependency vulnerabilities.
* Container image vulnerabilities.
* Exposed secrets.
* Invalid infrastructure configurations.
* Missing required approvals.
* Invalid artifact signatures.
* Missing provenance attestations.

Example pipeline logic:

```mermaid id="x4w8pk"
flowchart TD
    A[Source Commit] --> B[Secret Scanning]
    B --> C[Dependency Scanning]
    C --> D[Build]
    D --> E[Unit Tests]
    E --> F[Container Scanning]
    F --> G[Artifact Verification]
    G --> H{All Gates Passed?}
    H -->|No| X[Fail Pipeline]
    H -->|Yes| I[Publish Artifact]
    I --> J[Deployment Approval]
    J --> K[Deploy]
```

Security gates should be risk-based.

For example, a critical exploitable vulnerability may block a release, while a low-risk informational finding may be recorded for later review.

# 🗁 CI/CD Audit Logging

Audit logs provide visibility into pipeline activity and help investigate security incidents.

Important events include:

* Workflow creation and modification.
* Pipeline execution.
* Repository access.
* Permission changes.
* Secret access events where supported.
* Runner creation and registration.
* Artifact publication.
* Deployment approval.
* Production deployment.
* Failed authorization attempts.

Audit logs should be:

* Centralized where appropriate.
* Protected against unauthorized modification.
* Retained according to organizational requirements.
* Accessible to authorized investigators.
* Correlated with deployment and application events.

Avoid logging secrets, private keys, access tokens, or sensitive application data.

# 🗁 CI/CD Incident Response

A compromised pipeline requires a coordinated response.

Typical actions include:

1. Stop or isolate affected pipeline executions.
2. Disable compromised accounts or runner credentials.
3. Revoke exposed tokens and credentials.
4. Identify affected repositories and artifacts.
5. Investigate pipeline logs and build provenance.
6. Rebuild artifacts using trusted infrastructure.
7. Verify artifact integrity.
8. Redeploy trusted releases if necessary.
9. Review permissions and pipeline configuration.
10. Document findings and improve controls.

```mermaid id="n7k3dv"
flowchart TD
    A[Security Alert] --> B[Assess Incident]
    B --> C[Contain Pipeline]
    C --> D[Revoke Credentials]
    D --> E[Investigate Artifacts and Logs]
    E --> F[Rebuild Trusted Artifacts]
    F --> G[Validate and Recover]
    G --> H[Post-Incident Review]
```

The response should preserve relevant evidence while preventing further unauthorized access or deployments.

# 🗁 CI/CD Security Metrics

Useful measurements include:

* Percentage of workflows using restricted permissions.
* Percentage of dependencies scanned.
* Percentage of images scanned.
* Number of exposed secrets detected.
* Number of untrusted runner executions.
* Percentage of production deployments with approval.
* Percentage of artifacts with verified provenance.
* Number of critical pipeline vulnerabilities.
* Mean time to remediate security findings.
* Number of unauthorized deployment attempts.

Metrics should help identify control weaknesses and measure improvements over time.

# 🗁 CI/CD Security Best Practices

* Protect source repositories and release branches.
* Require reviews for pipeline configuration changes.
* Treat pull-request code as untrusted.
* Use isolated and preferably ephemeral runners.
* Restrict pipeline permissions.
* Pin third-party actions to verified commit SHAs.
* Store secrets in dedicated secret-management systems.
* Prefer short-lived credentials and workload identity.
* Separate build and deployment permissions.
* Scan application dependencies.
* Generate and maintain SBOMs.
* Verify artifact signatures and provenance.
* Protect artifact registries.
* Require production deployment approvals.
* Maintain comprehensive audit logs.
* Prepare incident-response procedures.
* Continuously review pipeline security policies.

# 🗁 Practical CI/CD Security Checklist

**Source Repository**

* [ ] Multi-factor authentication is enabled.
* [ ] Branch protection is configured.
* [ ] Pull requests require appropriate reviews.
* [ ] Pipeline configuration changes are reviewed.
* [ ] Secret scanning is enabled.

**Pipeline Execution**

* [ ] Job permissions follow least privilege.
* [ ] Untrusted contributions cannot access production secrets.
* [ ] Runners are isolated.
* [ ] Runner software is maintained.
* [ ] Third-party actions are reviewed and pinned.
* [ ] Shell commands safely handle untrusted input.

**Credentials and Dependencies**

* [ ] Secrets are stored securely.
* [ ] Credentials are rotated.
* [ ] Short-lived credentials are preferred.
* [ ] Dependencies are scanned.
* [ ] Lockfiles are maintained.
* [ ] Dependency sources are trusted.

**Build and Artifact Security**

* [ ] Build environments are controlled.
* [ ] Artifacts are traceable to source revisions.
* [ ] Images and packages are scanned.
* [ ] SBOMs are generated where required.
* [ ] Artifact integrity is verified.
* [ ] Signatures and provenance are checked.

**Deployment and Operations**

* [ ] Build and deployment permissions are separated.
* [ ] Production environments are protected.
* [ ] Deployment approvals are enforced.
* [ ] Deployment events are audited.
* [ ] Incident-response procedures are documented.

# 🗁 Key Takeaways

* CI/CD pipelines are high-value security targets because they connect source code to production infrastructure.
* Repository, runner, dependency, artifact, and deployment security must be addressed together.
* Untrusted pull-request code must not receive privileged execution contexts.
* Pipeline jobs should use least-privilege permissions.
* Ephemeral runners reduce persistent compromise risks.
* Third-party actions and plugins must be reviewed and pinned.
* Short-lived credentials and workload identity reduce long-lived secret exposure.
* Dependency scanning and lockfiles improve dependency management.
* Build integrity depends on controlled and traceable build processes.
* SBOMs provide software component transparency.
* Provenance and artifact signatures support software authenticity and integrity.
* Security gates enforce release requirements.
* Production deployments should use restricted identities and approval controls.
* Audit logging and incident response are essential for pipeline security.
* CI/CD security is a continuous engineering responsibility.
