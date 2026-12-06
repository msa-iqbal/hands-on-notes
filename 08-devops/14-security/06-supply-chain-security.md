# Software Supply Chain Security

Software supply chain security is the practice of protecting every component, process, tool, and system involved in developing, building, distributing, and deploying software.

A modern application rarely consists entirely of code written by one development team. It depends on third-party libraries, container images, build tools, CI/CD platforms, package registries, infrastructure providers, and deployment systems.

Every dependency and integration introduces potential security risks.

Software supply chain security ensures that software components come from trusted sources, are built through controlled processes, and can be verified throughout their lifecycle.

# 🗁 What Is a Software Supply Chain?

A software supply chain includes all the elements involved in producing and delivering software.

Common components include:

* Application source code.
* Third-party libraries and packages.
* Open-source dependencies.
* Container base images.
* Build systems and compilers.
* CI/CD pipelines.
* Artifact repositories.
* Container registries.
* Deployment infrastructure.
* Software signing and verification systems.

A typical software supply chain follows this process:

```mermaid
flowchart TD
    A[Source Code] --> B[Dependencies]
    B --> C[Build Environment]
    C --> D[Build Process]
    D --> E[Software Artifacts]
    E --> F[Artifact Registry]
    F --> G[Deployment Pipeline]
    G --> H[Production Environment]
    I[Security Verification] -.-> A
    I -.-> B
    I -.-> C
    I -.-> D
    I -.-> E
    I -.-> F
    I -.-> G
```

Security controls should protect every stage rather than focusing only on the final application.

# 🗁 Why Supply Chain Security Matters

An application may contain secure source code but still become vulnerable through a compromised dependency or build environment.

For example:

* A malicious package may be introduced into a dependency tree.
* An attacker may compromise a package maintainer account.
* A container base image may contain known vulnerabilities.
* A CI/CD pipeline may expose deployment credentials.
* A compromised build server may inject malicious code.
* An artifact registry may distribute modified binaries.
* An unverified deployment artifact may replace an approved release.

These attacks can compromise applications without directly exploiting the application's original source code.

# 🗁 Common Software Supply Chain Threats

**Dependency Confusion**

An attacker publishes a malicious package using a name that causes a build system to select the attacker's package instead of the intended internal package.

**Typosquatting**

An attacker publishes a malicious package with a name similar to a legitimate dependency.

Example:

```text
express
expres
exppress
```

**Dependency Hijacking**

An attacker gains control of a legitimate package or its publishing account and distributes malicious versions.

**Compromised Build Environment**

An attacker compromises a build server, runner, or build tool to modify software during compilation or packaging.

**Artifact Tampering**

An attacker modifies a binary, container image, or package after it has been built.

**Malicious Maintainer Activity**

A trusted dependency maintainer intentionally or unintentionally introduces malicious code into a release.

**Credential Compromise**

An attacker steals repository tokens, registry credentials, signing keys, or CI/CD secrets to manipulate software delivery.

# 🗁 Software Supply Chain Attack Lifecycle

A supply chain attack can target multiple stages.

```mermaid
flowchart TD
    A[Identify Target] --> B[Compromise Dependency or Tool]
    B --> C[Introduce Malicious Component]
    C --> D[Trigger Software Build]
    D --> E[Produce Compromised Artifact]
    E --> F[Publish Artifact]
    F --> G[Deploy to Environment]
    G --> H[Execute Malicious Activity]
```

Defenses should prevent unauthorized modifications, detect suspicious changes, and verify artifact integrity before deployment.

# 🗁 Dependency Security

Dependencies are external packages and libraries used by an application.

They may be direct or transitive.

**Direct Dependencies**

Packages explicitly declared by the application.

Example:

```json
{
  "dependencies": {
    "express": "^5.1.0",
    "dotenv": "^16.4.7"
  }
}
```

**Transitive Dependencies**

Packages installed because another dependency requires them.

For example:

```mermaid
flowchart TD
    A[Application] --> B[Express]
    A --> C[Dotenv]
    B --> D[Router Package]
    B --> E[Utility Package]
    E --> F[Transitive Dependency]
```

A vulnerability in a transitive dependency can affect the application even when developers never directly import that package.

# 🗁 Dependency Lockfiles

Lockfiles record the resolved versions of dependencies and often include integrity information.

Examples:

| Ecosystem | Lockfile |
|---|---|
| npm | `package-lock.json` |
| Yarn | `yarn.lock` |
| pnpm | `pnpm-lock.yaml` |
| Python Poetry | `poetry.lock` |
| Composer | `composer.lock` |
| Bundler | `Gemfile.lock` |

For npm projects:

```bash
npm install
```

Install dependencies using the lockfile in a reproducible CI environment:

```bash
npm ci
```

`npm ci` installs dependencies according to the lockfile and fails when the lockfile and package manifest are inconsistent.

Lockfiles improve reproducibility, but they do not guarantee that dependencies are trustworthy or vulnerability-free.

# 🗁 Dependency Vulnerability Scanning

Dependency scanning identifies known vulnerabilities in application packages.

For npm:

```bash
npm audit
```

Generate a machine-readable report:

```bash
npm audit --json > audit-report.json
```

Inspect dependency information:

```bash
npm ls --all
```

For Python projects using pip:

```bash
pip list
```

Dependency scanners should run during development and CI/CD execution.

Common tools include:

* npm audit.
* Dependabot.
* Renovate.
* Snyk.
* OWASP Dependency-Check.
* Trivy.
* Grype.

# 🗁 Dependency Pinning and Version Management

Uncontrolled dependency updates can introduce unexpected changes.

Version management helps maintain predictable builds.

For example:

```json
{
  "dependencies": {
    "express": "5.1.0"
  }
}
```

This specifies an exact version rather than allowing a range.

However, exact version pinning alone does not provide complete protection. Teams must also verify package integrity, monitor vulnerabilities, and update dependencies when security fixes become available.

Use controlled dependency-update workflows with automated tests and review.

# 🗁 Software Bill of Materials

A Software Bill of Materials (SBOM) is a structured inventory of software components included in an application or artifact.

It can contain:

* Component names.
* Component versions.
* Package identifiers.
* Dependency relationships.
* Suppliers.
* Licenses.
* Integrity hashes.
* Vulnerability-related metadata.

SBOMs help organizations understand what software is included in a release.

Common SBOM formats include:

**CycloneDX**

A specification designed for software component inventories and supply chain risk information.

**SPDX**

A standard for communicating software package, license, and provenance information.

# 🗁 Generating an SBOM with Syft

Syft is an open-source tool for generating software inventories.

Generate an SBOM for a directory:

```bash
syft dir:. -o cyclonedx-json > sbom.json
```

Generate an SBOM for a container image:

```bash
syft my-app:1.0 -o cyclonedx-json > image-sbom.json
```

Generate SPDX JSON:

```bash
syft my-app:1.0 -o spdx-json > image-sbom.spdx.json
```

An SBOM should be associated with the exact software artifact it describes.

# 🗁 SBOM-Based Vulnerability Analysis

An SBOM can be analyzed by vulnerability scanners.

Example using Grype:

```bash
grype sbom:./sbom.json
```

This allows vulnerability analysis to be performed using a previously generated software inventory.

A useful workflow is:

```mermaid
flowchart TD
    A[Application Source] --> B[Build Artifact]
    B --> C[Generate SBOM]
    C --> D[Store SBOM]
    D --> E[Vulnerability Analysis]
    E --> F[Security Findings]
    F --> G[Remediation]
```

SBOM generation and vulnerability scanning are complementary activities.

An SBOM identifies components; vulnerability analysis determines whether known security issues affect those components.

# 🗁 Artifact Integrity

Artifact integrity ensures that software has not been modified unexpectedly during storage or distribution.

Cryptographic hashes help verify artifact contents.

Generate a SHA-256 hash:

```bash
sha256sum application.tar.gz
```

Verify an artifact:

```bash
sha256sum -c checksums.txt
```

Example checksum file:

```text
a1b2c3d4...  application.tar.gz
```

The checksum must come from a trusted source. An attacker who can replace both an artifact and its checksum can defeat this verification method.

For stronger assurance, use signed attestations or signatures whose verification keys are independently trusted.

# 🗁 Software Artifact Signing

Artifact signing uses cryptographic signatures to establish authenticity and integrity.

A digital signature can help verify:

* Which identity signed an artifact.
* Whether the artifact has been modified.
* Whether the signature corresponds to a trusted key.

Signing does not automatically establish that the source code or build process was safe. It establishes a verifiable relationship between the signed artifact and the signing identity.

Common signing technologies include:

* Cosign.
* Sigstore.
* GPG.
* Notation.

# 🗁 Signing Container Images with Cosign

Cosign is a signing and verification tool associated with the Sigstore project.

Sign an image using a key pair:

```bash
cosign generate-key-pair
```

Sign an image:

```bash
cosign sign --key cosign.key registry.example.com/my-app:v1.0
```

Verify the signature:

```bash
cosign verify \
  --key cosign.pub \
  registry.example.com/my-app:v1.0
```

The verification process checks that the signature matches the referenced artifact and trusted public key.

Protect private signing keys carefully. In production, keyless signing or managed signing infrastructure may be preferable depending on the trust model.

# 🗁 Artifact Provenance

Artifact provenance describes how, where, and from what inputs a software artifact was produced.

It can record:

* Source repository.
* Source revision.
* Build system.
* Build workflow.
* Build parameters.
* Dependency information.
* Builder identity.
* Artifact digest.

Provenance helps consumers evaluate whether an artifact was produced by an expected build process.

# 🗁 Build Attestations

An attestation is a verifiable statement about an artifact.

A build provenance attestation can describe the relationship between source code, build instructions, and the resulting artifact.

A simplified relationship:

```mermaid
flowchart TD
    A[Source Repository] --> B[Trusted Build System]
    C[Build Configuration] --> B
    D[Dependencies] --> B
    B --> E[Software Artifact]
    B --> F[Build Provenance]
    E --> G[Artifact Verification]
    F --> G
    G --> H[Deployment Decision]
```

An attestation is useful only when its issuer, contents, and verification policy are trusted.

# 🗁 SLSA Framework

SLSA stands for Supply-chain Levels for Software Artifacts.

It is a security framework designed to improve the integrity of software artifacts and their production processes.

SLSA provides requirements and guidance for strengthening software build systems and provenance.

Its major areas include:

* Source integrity.
* Build integrity.
* Provenance generation.
* Build platform security.
* Artifact verification.

SLSA levels represent increasing assurance requirements. The specific requirements depend on the version of the SLSA specification.

Teams should evaluate the applicable specification rather than assuming that a single label guarantees complete supply chain security.

# 🗁 Trusted Build Systems

A build system transforms source code and dependencies into distributable software artifacts.

Examples include:

* GitHub Actions.
* GitLab CI/CD.
* Jenkins.
* Buildkite.
* Tekton.
* Google Cloud Build.

A trusted build environment should provide:

* Restricted permissions.
* Isolated execution.
* Controlled dependencies.
* Protected credentials.
* Traceable build logs.
* Reproducible build inputs.
* Verified output artifacts.
* Secure runner management.

Build systems should be treated as critical security infrastructure because compromising them can affect every artifact they produce.

# 🗁 Reproducible Builds

A reproducible build is a build process where the same source code, dependencies, and build environment produce equivalent outputs.

Reproducibility helps detect unexpected modifications in the build process.

A simplified workflow:

```mermaid
flowchart TD
    A[Source Revision] --> B[Build Environment A]
    A --> C[Build Environment B]
    D[Locked Dependencies] --> B
    D --> C
    B --> E[Artifact A]
    C --> F[Artifact B]
    E --> G[Compare Outputs]
    F --> G
    G --> H{Equivalent?}
    H -->|Yes| I[Reproducibility Confirmed]
    H -->|No| J[Investigate Differences]
```

Not every application can produce byte-for-byte identical artifacts without additional work. Build timestamps, random identifiers, generated metadata, and environment differences can affect output.

# 🗁 Secure CI/CD Supply Chain

CI/CD systems are attractive targets because they can access source code, dependencies, secrets, and deployment infrastructure.

A secure pipeline should enforce:

* Least-privilege permissions.
* Protected branches.
* Reviewed workflow changes.
* Trusted build actions.
* Pinned third-party actions.
* Restricted secrets access.
* Isolated build runners.
* Dependency scanning.
* Artifact signing.
* Provenance generation.
* Deployment verification.

Third-party pipeline actions should be referenced using verified immutable commit SHAs where practical.

Example GitHub Actions workflow:

```yaml
name: Secure Software Build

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
        uses: actions/checkout@FULL_40_CHARACTER_COMMIT_SHA

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Scan dependencies
        run: npm audit

      - name: Build application
        run: npm run build
```

Replace placeholder action references with verified full commit SHAs.

For production use, extend the workflow with artifact generation, SBOM creation, signing, provenance, and deployment verification.

# 🗁 Secure Container Image Supply Chain

Container images should be obtained from trusted registries and verified before deployment.

Recommended controls include:

* Use trusted base images.
* Pin base images by digest when reproducibility is required.
* Scan images for vulnerabilities.
* Generate SBOMs.
* Sign images.
* Verify signatures before deployment.
* Validate provenance.
* Restrict registry publishing permissions.
* Avoid unnecessary packages.
* Rebuild images when security updates are released.

Example image reference:

```dockerfile
FROM node:22-alpine@sha256:REPLACE_WITH_VERIFIED_DIGEST
```

The digest must be obtained from a trusted registry and verified for the intended image.

# 🗁 Supply Chain Security Policy

Organizations should define policies that determine which artifacts are allowed to enter production.

A policy may require:

* Approved source repositories.
* Trusted build identities.
* Successful security scans.
* Approved dependency versions.
* Valid artifact signatures.
* Verified provenance.
* Required SBOM metadata.
* No prohibited critical vulnerabilities.
* Authorized deployment approval.

Example policy decision:

```mermaid
flowchart TD
    A[Candidate Artifact] --> B[Verify Signature]
    B --> C[Verify Provenance]
    C --> D[Evaluate Vulnerabilities]
    D --> E[Check SBOM]
    E --> F{Policy Passed?}
    F -->|Yes| G[Allow Deployment]
    F -->|No| H[Reject or Quarantine]
```

Policy enforcement should be automated where possible and produce auditable decisions.

# 🗁 Supply Chain Monitoring and Incident Response

Supply chain security continues after deployment.

Organizations should monitor:

* Newly disclosed dependency vulnerabilities.
* Compromised package versions.
* Suspicious package releases.
* Registry access.
* Artifact modifications.
* Signing-key usage.
* Build-system changes.
* Unauthorized pipeline executions.
* Dependency ownership changes.

When a supply chain incident occurs:

1. Identify affected applications and artifacts.
2. Determine the compromised component or process.
3. Identify affected versions and deployments.
4. Block or quarantine affected artifacts.
5. Revoke compromised credentials and signing keys.
6. Rebuild from trusted source revisions.
7. Verify replacement artifacts.
8. Deploy corrected versions.
9. Review logs and determine the incident scope.
10. Update security controls to prevent recurrence.

SBOMs, provenance records, artifact digests, and build logs can significantly accelerate incident investigation.

# 🗁 Supply Chain Security Best Practices

* Maintain an inventory of software components.
* Generate SBOMs for released artifacts.
* Use trusted package registries.
* Verify dependency integrity.
* Maintain dependency lockfiles.
* Monitor dependency vulnerabilities.
* Pin critical build dependencies.
* Restrict build-system permissions.
* Protect CI/CD credentials.
* Use isolated and controlled build environments.
* Sign release artifacts.
* Verify signatures before deployment.
* Generate and validate build provenance.
* Use reproducible builds where practical.
* Monitor registries and dependency sources.
* Maintain a documented supply chain security policy.
* Rebuild and redistribute artifacts when compromised components are discovered.

# 🗁 Practical Supply Chain Security Checklist

**Source and Dependencies**

* [ ] Source repositories are protected.
* [ ] Dependencies come from trusted sources.
* [ ] Lockfiles are maintained.
* [ ] Dependency vulnerabilities are scanned.
* [ ] Package integrity is verified.

**Build Security**

* [ ] Build runners are controlled.
* [ ] CI/CD permissions follow least privilege.
* [ ] Third-party actions are pinned and reviewed.
* [ ] Secrets are protected.
* [ ] Build logs are retained.
* [ ] Build provenance is generated where required.

**Artifact Security**

* [ ] SBOMs are generated.
* [ ] Artifacts are signed.
* [ ] Signatures are verified.
* [ ] Artifact digests are recorded.
* [ ] Registry permissions are restricted.
* [ ] Deployment policies validate artifact trust.

**Monitoring and Response**

* [ ] Dependency vulnerabilities are monitored.
* [ ] Suspicious package changes are investigated.
* [ ] Signing keys are protected and rotated.
* [ ] Build-system activity is monitored.
* [ ] Incident response procedures are documented.

# 🗁 Key Takeaways

* Software supply chain security protects the complete software production and delivery process.
* Dependencies, build tools, CI/CD systems, registries, and deployment environments are all potential attack surfaces.
* Dependency confusion, typosquatting, hijacking, and artifact tampering are common supply chain threats.
* Lockfiles improve dependency reproducibility but do not independently establish trust.
* SBOMs provide inventories of software components.
* Syft can generate SBOMs, while Grype can analyze them for known vulnerabilities.
* Cryptographic signatures help establish artifact integrity and authenticity.
* Cosign supports container image signing and verification.
* Provenance describes how an artifact was produced.
* SLSA provides a framework for improving software artifact integrity.
* Reproducible builds help detect unexpected build differences.
* CI/CD systems must use restricted permissions and trusted build processes.
* Deployment systems should verify artifact signatures, provenance, and security policies.
* Continuous monitoring and incident response are essential for maintaining software supply chain security.
