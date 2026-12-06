# Container Image Scanning

Container image scanning is the process of examining container images to identify security vulnerabilities, exposed secrets, misconfigurations, outdated software components, and other security risks.

Container images package application code, operating-system components, libraries, and runtime dependencies. A vulnerable component inside an image can introduce security weaknesses into every container created from that image.

Image scanning helps development and DevOps teams identify these risks before images are published or deployed.

# 🗁 Why Image Scanning Matters

Container images may contain:

* Vulnerable operating-system packages.
* Outdated application dependencies.
* Unpatched libraries.
* Exposed credentials.
* Insecure configuration files.
* Unnecessary software packages.
* Malicious executables.
* Incorrect file permissions.

Without scanning, these issues may reach production and become difficult to detect or remediate.

Image scanning provides early visibility into known vulnerabilities and helps enforce security requirements throughout the software delivery lifecycle.

# 🗁 Container Image Scanning Workflow

A typical image-scanning process includes:

1. Build a container image.
2. Identify the image operating system and packages.
3. Extract installed package information.
4. Compare components against vulnerability databases.
5. Evaluate vulnerability severity.
6. Generate a security report.
7. Apply remediation.
8. Rebuild and rescan the image.
9. Publish or deploy the approved image.

```mermaid id="v8m2qx"
flowchart TD
    A[Source Code] --> B[Build Container Image]
    B --> C[Image Scanner]
    C --> D[Identify Packages]
    D --> E[Match Vulnerability Databases]
    E --> F[Generate Findings]
    F --> G{Security Policy Passed?}
    G -->|No| H[Remediate Vulnerabilities]
    H --> B
    G -->|Yes| I[Publish Image]
    I --> J[Deploy Application]
```

# 🗁 Types of Image Scanning

Different scanning techniques identify different categories of security issues.

**Vulnerability Scanning**

Identifies known vulnerabilities in operating-system packages, application libraries, and dependencies.

**Secret Scanning**

Detects exposed credentials and sensitive information embedded in image layers.

Examples:

* API keys.
* Passwords.
* SSH private keys.
* Access tokens.
* Cloud credentials.

**Misconfiguration Scanning**

Identifies insecure container image configurations.

Examples:

* Running as root.
* Unnecessary exposed ports.
* Insecure file permissions.
* Missing security-related configuration.
* Inappropriate privilege settings.

**Malware Scanning**

Attempts to identify malicious files, executables, and suspicious software components.

**License Scanning**

Identifies software licenses included in application dependencies and packages.

License findings are primarily compliance and governance concerns rather than vulnerability findings.

# 🗁 Understanding Vulnerabilities

A vulnerability is a weakness in software or configuration that can potentially be exploited.

Common vulnerability categories include:

* Remote code execution.
* Privilege escalation.
* Authentication bypass.
* Information disclosure.
* Denial of service.
* Memory corruption.
* Path traversal.
* Cryptographic weaknesses.

Vulnerability scanners often use public vulnerability identifiers to associate affected software versions with known security issues.

# 🗁 CVE and CVSS

**CVE — Common Vulnerabilities and Exposures**

CVE provides standardized identifiers for publicly known vulnerabilities.

Example:

```text
CVE-2024-3094
```

A CVE identifier helps security teams reference a specific vulnerability consistently.

**CVSS — Common Vulnerability Scoring System**

CVSS provides a standardized method for evaluating vulnerability severity.

CVSS v3.1 severity categories:

| Score | Severity |
|---|---|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

CVSS v4.0 uses updated scoring and severity ranges. Scanner reports should identify the CVSS version associated with a score.

CVSS severity alone does not determine actual organizational risk. Exposure, exploit availability, application usage, and compensating controls also matter.

# 🗁 Vulnerability Databases

Image scanners compare discovered packages and versions against vulnerability intelligence sources.

Common sources include:

* National Vulnerability Database (NVD).
* OSV Database.
* GitHub Advisory Database.
* Distribution-specific security advisories.
* Vendor-maintained vulnerability feeds.
* Scanner-maintained vulnerability databases.

Different databases may contain different metadata, affected-version ranges, and fix information.

Keep scanner vulnerability databases updated to improve detection accuracy.

# 🗁 Common Container Image Scanning Tools

Several tools are widely used for container security scanning.

| Tool | Main Capabilities |
|---|---|
| Trivy | Vulnerabilities, misconfigurations, secrets, licenses |
| Grype | Vulnerability scanning |
| Docker Scout | Image analysis and vulnerability insights |
| Clair | Container image vulnerability analysis |
| Snyk Container | Container and dependency security |
| Anchore Enterprise | Image analysis and policy enforcement |
| Syft | Software inventory and SBOM generation |

Tool selection depends on requirements such as automation, registry integration, reporting, policy enforcement, and licensing.

# 🗁 Trivy Fundamentals

<text> </text>

<text weight="medium">Trivy</text> is an open-source security scanner that can analyze container images, filesystems, repositories, and other software artifacts.

It supports multiple security checks, including:

* Operating-system package vulnerabilities.
* Language-specific dependency vulnerabilities.
* Misconfigurations.
* Exposed secrets.
* Software licenses.
* Software Bill of Materials generation.

Trivy is commonly integrated into developer workflows and CI/CD pipelines.

# 🗁 Installing Trivy

On Ubuntu or Debian-based systems, install Trivy using its official package repository.

```bash
sudo apt-get install wget gnupg

wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" \
  | sudo tee /etc/apt/sources.list.d/trivy.list

sudo apt-get update

sudo apt-get install trivy
```

Verify the installation:

```bash
trivy --version
```

For other operating systems, use the official installation instructions.

# 🗁 Scanning Container Images with Trivy

Basic image scanning:

```bash
trivy image nginx:alpine
```

Trivy examines the image and reports detected vulnerabilities.

Scan a specific application image:

```bash
trivy image my-app:1.0
```

Scan an image from a registry:

```bash
trivy image docker.io/library/nginx:alpine
```

A scanner must be able to access the image. Depending on the environment, this may require registry authentication or access to a local container runtime.

# 🗁 Filtering Vulnerability Severity

Security reports can contain many findings.

Prioritize relevant severity levels when evaluating release requirements.

Scan for high and critical vulnerabilities:

```bash
trivy image \
  --severity HIGH,CRITICAL \
  nginx:alpine
```

Ignore unfixed vulnerabilities when performing a fix-focused review:

```bash
trivy image \
  --ignore-unfixed \
  nginx:alpine
```

Ignoring unfixed vulnerabilities changes what is displayed; it does not make the image secure.

Unfixed vulnerabilities should still be evaluated and documented.

# 🗁 Failing a Build on Vulnerabilities

A CI/CD pipeline can fail when vulnerabilities exceed an accepted threshold.

Example:

```bash
trivy image \
  --exit-code 1 \
  --severity HIGH,CRITICAL \
  my-app:1.0
```

The `--exit-code 1` option returns a non-zero exit code when matching findings are detected.

A non-zero result can stop subsequent pipeline stages.

This approach supports automated security gates, although teams should define policies that account for exploitability, fix availability, and accepted exceptions.

# 🗁 Trivy Filesystem Scanning

Trivy can scan a project directory for vulnerable dependencies, secrets, and misconfigurations.

Example:

```bash
trivy fs .
```

Scan a specific project directory:

```bash
trivy fs ./application
```

Scan for selected vulnerability severities:

```bash
trivy fs \
  --severity HIGH,CRITICAL \
  ./application
```

Filesystem scanning is useful before building an image because it can identify problems in the application source and dependency manifests.

# 🗁 Trivy Configuration Scanning

Trivy can inspect configuration files for insecure settings.

Example:

```bash
trivy config .
```

It can analyze supported infrastructure and configuration files, including relevant Dockerfiles and Kubernetes manifests.

Example Dockerfile:

```dockerfile
FROM ubuntu:latest

USER root

RUN apt-get update && apt-get install -y curl

CMD ["bash"]
```

Potential issues include:

* Mutable base-image tags.
* Root execution.
* Unnecessary packages.
* Missing security restrictions.

Configuration scanning should be combined with image vulnerability scanning because secure configuration does not guarantee that installed packages are free from vulnerabilities.

# 🗁 Trivy Secret Scanning

Trivy can identify sensitive values in supported files and image contents.

Example:

```bash
trivy image --scanners secret my-app:1.0
```

Filesystem secret scanning:

```bash
trivy fs --scanners secret .
```

Potential findings include:

* Private keys.
* API tokens.
* Passwords.
* Cloud credentials.

Secret detection depends on supported patterns and scanner configuration. Absence of findings does not prove that an artifact contains no secrets.

# 🗁 Scanning Docker Images in CI/CD

Image scanning should run automatically during the build process.

Example GitHub Actions workflow:

```yaml
name: Container Security Scan

on:
  push:
    branches:
      - main
  pull_request:

permissions:
  contents: read

jobs:
  security-scan:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Build image
        run: |
          docker build -t my-app:${{ github.sha }} .

      - name: Run Trivy
        uses: aquasecurity/trivy-action@FULL_40_CHARACTER_COMMIT_SHA
        with:
          image-ref: my-app:${{ github.sha }}
          format: table
          exit-code: '1'
          severity: HIGH,CRITICAL
```

Replace the action reference with a verified full commit SHA from the official action repository.

This workflow:

1. Checks out application source.
2. Builds a container image.
3. Scans the image.
4. Fails the job when matching high or critical findings are detected.

For a production workflow, also configure vulnerability database caching, controlled image publishing, artifact provenance, and appropriate exception management.

# 🗁 Grype Image Scanning

Grype is an open-source vulnerability scanner for container images and filesystems.

Basic image scan:

```bash
grype nginx:alpine
```

Scan a locally available image:

```bash
grype my-app:1.0
```

Filter results by severity:

```bash
grype my-app:1.0 --only-fixed
```

The `--only-fixed` option limits findings to vulnerabilities for which a fix is available.

Grype can also consume software inventories generated by Syft.

Example:

```bash
syft my-app:1.0 -o json > sbom.json

grype sbom:./sbom.json
```

This separates software inventory generation from vulnerability analysis.

# 🗁 Docker Scout

Docker Scout provides image analysis and vulnerability insights for container images.

Example commands:

```bash
docker scout version
```

Analyze an image:

```bash
docker scout quickview my-app:1.0
```

View detailed vulnerability information:

```bash
docker scout cves my-app:1.0
```

Docker Scout can help identify vulnerable packages and suggest remediation paths.

Its available features depend on the Docker Scout environment, authentication, and service configuration.

# 🗁 Clair Image Scanning

Clair is an open-source vulnerability analysis platform for container images.

It analyzes image contents and compares discovered components with vulnerability information.

A typical architecture includes:

```mermaid id="m8x4qz"
flowchart TD
    R[Container Registry] --> C[Clair Scanner]
    C --> P[Package Analysis]
    P --> V[Vulnerability Database]
    V --> A[Analysis Results]
    A --> D[Security Dashboard or API]
```

Clair can be integrated with supported registries and scanning workflows.

Unlike a simple local command-line scanner, Clair is commonly deployed as part of a centralized scanning service.

# 🗁 Image Scanning in Private Registries

Private registries store internal application images and should be included in security scanning processes.

Examples include:

* Docker Hub private repositories.
* Amazon Elastic Container Registry.
* Azure Container Registry.
* Google Artifact Registry.
* Harbor.
* GitHub Container Registry.

A secure registry-scanning workflow should:

1. Authenticate using a restricted identity.
2. Retrieve the target image.
3. Scan the image.
4. Record findings.
5. Apply security policies.
6. Restrict deployment of unapproved images.

Registry authentication credentials should be stored securely and scoped to the required repository permissions.

# 🗁 Continuous Image Scanning

Image scanning should not happen only during initial builds.

New vulnerabilities are discovered regularly, and previously safe images may become vulnerable as vulnerability intelligence changes.

Continuous scanning evaluates stored images against updated vulnerability information.

A typical process:

```mermaid id="c5n9vt"
flowchart TD
    A[Image Published] --> B[Registry Storage]
    B --> C[Initial Scan]
    C --> D[Store Scan Results]
    D --> E[Updated Vulnerability Database]
    E --> F[Rescan Existing Images]
    F --> G{New Risk Found?}
    G -->|Yes| H[Create Security Alert]
    H --> I[Remediate and Rebuild]
    I --> A
    G -->|No| J[Continue Monitoring]
```

Continuous scanning is especially important for images that remain deployed for long periods.

# 🗁 Vulnerability Prioritization

Not every scanner finding requires the same remediation urgency.

Prioritization should consider:

* CVSS severity.
* Exploit availability.
* Whether the vulnerability is actively exploited.
* Network exposure.
* Application functionality.
* Vulnerable component usage.
* Available patches.
* Compensating security controls.

Example:

| Finding | Context | Priority |
|---|---|---|
| Critical remote code execution | Internet-facing service | Immediate |
| High privilege escalation | Privileged workload | High |
| Medium library vulnerability | Component not exposed | Context-dependent |
| Low documentation package issue | Not included in runtime | Low |

A vulnerability in a package that is not installed in the final runtime image may have a different risk profile from a vulnerable package exposed through an internet-facing service.

# 🗁 Vulnerability Remediation

When a scanner identifies vulnerabilities, remediation may involve:

* Updating the base image.
* Upgrading vulnerable packages.
* Updating application dependencies.
* Replacing unsupported software.
* Removing unnecessary components.
* Changing insecure configuration.
* Applying vendor patches.
* Rebuilding the image.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

Using a maintained base image and installing production dependencies helps reduce unnecessary components.

However, selecting a newer image tag does not automatically guarantee that all vulnerabilities are fixed. Always scan the resulting image.

# 🗁 Image Scanning Exceptions

Sometimes a vulnerability cannot be immediately fixed.

Possible reasons include:

* No upstream patch exists.
* A dependency update breaks compatibility.
* The vulnerable component is required.
* A vendor has not released a supported update.
* The finding is a false positive.

Exception management should include:

* Vulnerability identifier.
* Affected image and component.
* Business justification.
* Risk assessment.
* Compensating controls.
* Responsible owner.
* Expiration date.
* Remediation plan.

Exceptions should be reviewed regularly and should never become permanent substitutes for remediation.

# 🗁 Software Bill of Materials Integration

An SBOM provides an inventory of packages and dependencies contained in an image.

Scanning tools can use SBOM information to identify known vulnerabilities.

Generate an SBOM using Syft:

```bash
syft my-app:1.0 -o cyclonedx-json > sbom.json
```

Generate an SPDX document:

```bash
syft my-app:1.0 -o spdx-json > sbom.spdx.json
```

SBOMs can be stored alongside release artifacts and used for future vulnerability analysis.

They improve visibility into the components included in an image but do not replace vulnerability scanning or provenance verification.

# 🗁 Image Scanning Reports

A useful image-scanning report should include:

* Image name.
* Image tag.
* Image digest.
* Scan timestamp.
* Scanner name and version.
* Operating-system information.
* Component inventory.
* Vulnerability identifiers.
* Severity.
* Installed version.
* Fixed version, when available.
* Misconfiguration findings.
* Secret findings.
* Policy evaluation result.

Structured reports can be exported for security dashboards and audit systems.

Example Trivy JSON output:

```bash
trivy image \
  --format json \
  --output image-scan.json \
  my-app:1.0
```

JSON output can be processed by automation systems for reporting and policy enforcement.

# 🗁 Image Scanning Best Practices

* Use trusted and maintained base images.
* Keep scanner databases updated.
* Scan images before publishing.
* Scan images before production deployment.
* Integrate scanning into CI/CD.
* Include operating-system and application dependencies.
* Perform secret and configuration scanning.
* Use SBOMs for component inventory.
* Evaluate findings using contextual risk.
* Fix vulnerabilities rather than merely suppressing reports.
* Maintain documented security exceptions.
* Rescan stored images regularly.
* Verify image identity using immutable digests.
* Restrict deployment of unapproved images.
* Retain scan results for audit and incident investigation.

# 🗁 Practical Image Scanning Checklist

**Scanner Setup**

* [ ] A supported image scanner is installed.
* [ ] Vulnerability databases are updated.
* [ ] Registry authentication is configured securely.
* [ ] Scan output is retained.

**Image Analysis**

* [ ] Base-image vulnerabilities are checked.
* [ ] Application dependencies are checked.
* [ ] Exposed secrets are detected.
* [ ] Image misconfigurations are evaluated.
* [ ] Unnecessary packages are identified.
* [ ] Image provenance and identity are verified.

**CI/CD Integration**

* [ ] Images are scanned during builds.
* [ ] Security thresholds are enforced.
* [ ] Failed scans block publishing when required.
* [ ] Approved images are traceable.
* [ ] Production deployments use verified images.

**Continuous Security**

* [ ] Stored images are rescanned.
* [ ] New vulnerability findings generate alerts.
* [ ] Critical findings have assigned owners.
* [ ] Exceptions have expiration dates.
* [ ] Remediation is tracked and verified.

# 🗁 Key Takeaways

* Container image scanning identifies vulnerabilities and other security risks in container images.
* Scanning can cover operating-system packages, application dependencies, secrets, misconfigurations, and licenses.
* CVE identifies known vulnerabilities, while CVSS provides a standardized severity score.
* Trivy, Grype, Docker Scout, and Clair are common image security tools.
* Scanning should be integrated into CI/CD pipelines.
* Security gates can prevent vulnerable images from being published or deployed.
* Private registries should participate in image-scanning processes.
* Continuous scanning detects newly discovered vulnerabilities in previously published images.
* SBOMs provide visibility into image components.
* Vulnerability prioritization should consider exploitability and operational context.
* Remediation requires updating dependencies, rebuilding images, and rescanning.
* Security exceptions should be documented, limited, and reviewed.
* Image scanning is an ongoing security process rather than a one-time build operation.
