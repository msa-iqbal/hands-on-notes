# Security Testing

Security testing is the process of evaluating software, applications, APIs, infrastructure, and systems to identify security weaknesses before they can be exploited.

Its primary objective is to verify that security controls work as intended and that vulnerabilities are identified, assessed, and addressed throughout the software development lifecycle.

Security testing helps identify:

* Authentication and authorization weaknesses.
* Injection vulnerabilities.
* Cross-site scripting (XSS).
* Cross-site request forgery (CSRF).
* Insecure configurations.
* Sensitive information exposure.
* Broken access controls.
* Dependency vulnerabilities.
* API security weaknesses.
* Business logic vulnerabilities.

Security testing should be integrated into development, code review, automated testing, deployment, and ongoing maintenance.

# 🗁 Security Testing Objectives

The main objectives include:

### 🖆 Identify Vulnerabilities

Discover weaknesses in application code, dependencies, infrastructure, and configurations.

### 🖆 Verify Security Controls

Confirm that authentication, authorization, encryption, validation, and access-control mechanisms work correctly.

### 🖆 Reduce Attack Surface

Identify unnecessary endpoints, exposed services, excessive permissions, and insecure application features.

### 🖆 Prevent Security Regressions

Detect when new code changes introduce vulnerabilities into previously secure functionality.

### 🖆 Validate Security Requirements

Verify that implemented security controls satisfy application requirements and relevant security standards.

# 🗁 Types of Security Testing

### 🖆 Static Application Security Testing

Static Application Security Testing (SAST) analyzes source code or compiled application artifacts without executing the application.

It identifies potentially vulnerable programming patterns.

Common findings include:

* Hardcoded credentials.
* SQL injection patterns.
* Unsafe deserialization.
* Insecure cryptographic usage.
* Weak input validation.
* Dangerous function calls.

Example:

```typescript
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

A static analyzer may identify the unsafe construction of a SQL query.

A safer implementation uses parameterized queries:

```typescript
const result = await db.query(
    "SELECT * FROM users WHERE email = $1",
    [email]
);
```

SAST is particularly useful during development and code review.

### 🖆 Dynamic Application Security Testing

Dynamic Application Security Testing (DAST) evaluates a running application by sending requests and analyzing its responses.

It does not require access to the application's source code.

DAST can identify:

* Reflected XSS.
* Authentication weaknesses.
* Insecure HTTP headers.
* Exposed endpoints.
* Some injection vulnerabilities.
* Server configuration issues.

Example workflow:

```mermaid
flowchart TD
    A[Running Application] --> B[Security Scanner]
    B --> C[Send Test Requests]
    C --> D[Analyze Responses]
    D --> E[Identify Potential Vulnerabilities]
    E --> F[Validate Findings]
    F --> G[Create Security Report]
```

DAST should be performed against authorized test environments.

### 🖆 Interactive Application Security Testing

Interactive Application Security Testing (IAST) combines aspects of static and dynamic testing.

It observes application behavior while the application executes tests or handles requests.

IAST tools may monitor:

* Data flow.
* User input.
* Database operations.
* Application execution paths.
* Security-sensitive functions.

IAST can help identify vulnerabilities in application execution contexts and provide more detailed information about their origin.

### 🖆 Software Composition Analysis

Software Composition Analysis (SCA) examines third-party dependencies and software components.

It identifies:

* Known vulnerable dependencies.
* Outdated packages.
* License-related concerns.
* Dependency version conflicts.
* Risky transitive dependencies.

Example:

```bash
npm audit
```

SCA is important because applications frequently depend on external libraries maintained by other developers.

### 🖆 Manual Security Testing

Manual testing involves security professionals or developers examining application behavior and testing security controls.

It is particularly useful for identifying vulnerabilities that automated scanners may miss.

Examples include:

* Business logic vulnerabilities.
* Complex authorization flaws.
* Multi-step authentication weaknesses.
* Tenant isolation failures.
* Insecure workflow transitions.

# 🗁 Security Testing Methodologies

### 🖆 Black-Box Testing

Black-box testing evaluates an application without access to its internal source code or implementation details.

The tester interacts with the application through its exposed interfaces.

Typical activities include:

* Endpoint discovery.
* Request manipulation.
* Authentication testing.
* Input fuzzing.
* Response analysis.

### 🖆 White-Box Testing

White-box testing evaluates an application with access to its internal implementation.

The tester may examine:

* Source code.
* Application architecture.
* Database queries.
* Authentication middleware.
* Authorization policies.
* Configuration files.

It provides deeper visibility into potential implementation weaknesses.

### 🖆 Gray-Box Testing

Gray-box testing combines black-box and white-box approaches.

The tester has partial knowledge of the system, such as API documentation, test credentials, architecture diagrams, or selected source code.

This approach is useful for realistic application security assessments.

# 🗁 Security Testing in the Software Development Lifecycle

Security testing should be performed throughout the software development lifecycle rather than only before production deployment.

```mermaid
flowchart TD
    A[Requirements] --> B[Threat Modeling]
    B --> C[Secure Design]
    C --> D[Development]
    D --> E[Code Review]
    E --> F[SAST and SCA]
    F --> G[Integration Testing]
    G --> H[DAST]
    H --> I[Security Assessment]
    I --> J[Deployment]
    J --> K[Continuous Monitoring]
    K --> D
```

### 🖆 Requirements Phase

Identify security requirements before implementation.

Examples:

* Authentication requirements.
* Authorization policies.
* Data classification.
* Encryption requirements.
* Audit logging requirements.

### 🖆 Design Phase

Review architecture and identify potential threats.

Use threat modeling to evaluate:

* Trust boundaries.
* Data flows.
* External dependencies.
* Privileged operations.
* Sensitive data storage.

### 🖆 Development Phase

Apply secure coding practices and automated security checks.

Examples:

* Input validation.
* Output encoding.
* Parameterized database queries.
* Secure session management.
* Safe error handling.

### 🖆 Testing Phase

Perform security-focused testing alongside functional testing.

Use SAST, DAST, SCA, integration testing, and manual assessment.

### 🖆 Deployment Phase

Verify production security configurations.

Check:

* TLS configuration.
* Secret management.
* Access permissions.
* Security headers.
* Network restrictions.
* Logging and monitoring.

### 🖆 Maintenance Phase

Continuously monitor application security.

Review vulnerability advisories, update dependencies, investigate incidents, and retest security controls after changes.

# 🗁 Authentication Security Testing

Authentication testing verifies that the application correctly identifies users and protects authentication mechanisms.

### 🖆 Password Authentication

Test whether:

* Weak passwords are rejected according to policy.
* Passwords are securely hashed.
* Login attempts are appropriately rate-limited.
* Authentication errors do not reveal whether an account exists unnecessarily.
* Password reset workflows are protected.
* Password changes invalidate relevant sessions when required.

### 🖆 Multi-Factor Authentication

Verify that:

* MFA challenges cannot be bypassed.
* Recovery mechanisms are protected.
* MFA secrets are not exposed.
* Authentication state is maintained correctly.
* Repeated verification attempts are controlled.

### 🖆 Session Management

Test whether:

* Session identifiers are generated securely.
* Sessions expire appropriately.
* Logout invalidates sessions.
* Session identifiers rotate after authentication or privilege changes where appropriate.
* Cookies use appropriate security attributes.
* Session fixation is prevented.

### 🖆 Token-Based Authentication

For JWT and other token-based systems, verify:

* Signature validation.
* Allowed signing algorithms.
* Issuer validation.
* Audience validation.
* Expiration validation.
* Token type and intended use.
* Revocation or session invalidation behavior where supported.

Do not assume that a structurally valid token is an authenticated or authorized token.

# 🗁 Authorization Security Testing

Authorization testing determines whether users can access only the resources and operations permitted by their privileges.

### 🖆 Role-Based Testing

Create test identities with different roles.

Example:

| User | Role | Expected Permission |
|---|---|---|
| User A | Customer | View own account |
| User B | Customer | View own account |
| User C | Administrator | Manage accounts |
| Service D | Service account | Access permitted API operations |

Verify that each identity receives only its authorized permissions.

### 🖆 Object-Level Authorization

Test whether users can access another user's resources by changing resource identifiers.

Example:

```http
GET /api/orders/order-1001
Authorization: Bearer <user-a-token>
```

Attempting to access an order belonging to another user should be denied unless the requester has an explicit permission.

### 🖆 Function-Level Authorization

Verify that ordinary users cannot access administrative operations.

Example:

```http
DELETE /api/admin/users/1001
Authorization: Bearer <ordinary-user-token>
```

The API should reject the request when the user lacks the required permission.

### 🖆 Tenant Isolation Testing

For multi-tenant applications, verify that one tenant cannot access another tenant's:

* Users.
* Orders.
* Documents.
* Reports.
* API credentials.
* Administrative settings.

Test tenant isolation at both the API and data-access layers.

# 🗁 Input Validation and Injection Testing

Input validation testing checks whether an application safely handles malformed, unexpected, or malicious input.

### 🖆 SQL Injection Testing

Verify that user-controlled values cannot alter database query structure.

Test:

* Search fields.
* Login forms.
* Filtering parameters.
* Sorting parameters.
* Resource identifiers.
* API request bodies.

Use controlled test inputs in an authorized environment.

The expected result is safe parameterized query handling rather than unexpected database behavior.

### 🖆 Cross-Site Scripting Testing

Test whether untrusted input is safely handled when displayed in browser interfaces.

Evaluate:

* Reflected input.
* Stored user-generated content.
* DOM-based rendering.
* Rich-text functionality.
* Error messages.

Verify context-appropriate output encoding and safe DOM manipulation.

### 🖆 Command Injection Testing

Review application features that invoke operating-system commands.

Verify that:

* User input is not directly concatenated into shell commands.
* APIs are preferred over shell execution.
* Arguments are passed safely.
* Input is validated against expected formats.
* Processes run with least privilege.

### 🖆 Path Traversal Testing

Review file access functionality.

Verify that:

* User-controlled paths cannot escape permitted directories.
* File identifiers are mapped to authorized storage objects.
* Symlink behavior is considered.
* File access permissions are enforced.
* Files are stored outside publicly accessible directories when appropriate.

# 🗁 API Security Testing

API security testing verifies that exposed endpoints enforce the application's security requirements.

Test:

* Authentication requirements.
* Authorization policies.
* Input validation.
* Request-size limits.
* Rate limiting.
* Pagination limits.
* Sensitive response fields.
* CORS configuration.
* Error handling.
* Webhook signature verification.

### 🖆 API Testing Example

Using curl:

```bash
curl -i \
  -H "Authorization: Bearer INVALID_TOKEN" \
  https://api.example.com/api/users/me
```

The API should reject the invalid credential without exposing internal implementation details.

Test authorization with multiple controlled accounts rather than relying only on unauthenticated requests.

# 🗁 Dependency Security Testing

Dependency testing identifies known vulnerabilities in third-party packages.

### 🖆 npm Audit

```bash
npm audit
```

Review the reported vulnerabilities, affected dependency paths, and available remediation guidance.

### 🖆 Detailed Dependency Information

```bash
npm ls --all
```

This displays the installed dependency tree.

### 🖆 Production Dependency Audit

```bash
npm audit --omit=dev
```

This focuses the audit on production dependencies.

### 🖆 Lockfile Management

Use dependency lockfiles to maintain reproducible installations.

For npm:

```bash
npm ci
```

This installs dependencies according to the lockfile and is appropriate for repeatable CI environments.

Do not blindly apply every automated fix. Review breaking changes, dependency compatibility, and the actual impact of each finding.

# 🗁 Security Testing Tools

Different tools support different security testing activities.

### 🖆 Static Analysis Tools

* <Entity value="Semgrep" category="software" disambig="Static analysis and code security scanning tool"/>
* <Entity value="CodeQL" category="software" disambig="Semantic code analysis engine"/>
* <Entity value="SonarQube" category="software" disambig="Code quality and security analysis platform"/>
* <Entity value="Clang Static Analyzer" category="software" disambig="Static analysis tool for C and C++"/>

### 🖆 Dynamic Testing Tools

* <Entity value="OWASP ZAP" category="software" disambig="Web application security testing proxy and scanner"/>
* <Entity value="Burp Suite" category="software" disambig="Web application security testing platform"/>
* <Entity value="Nuclei" category="software" disambig="Template-based vulnerability scanner"/>

### 🖆 Dependency Scanning Tools

* <Entity value="npm audit" category="software" disambig="npm dependency vulnerability auditing command"/>
* <Entity value="Snyk" category="software" disambig="Application and dependency security platform"/>
* <Entity value="OSV-Scanner" category="software" disambig="Open Source Vulnerability scanner"/>

### 🖆 Infrastructure and Container Testing

* <Entity value="Trivy" category="software" disambig="Container, filesystem, and infrastructure vulnerability scanner"/>
* <Entity value="Checkov" category="software" disambig="Infrastructure-as-code security scanner"/>
* <Entity value="OpenSCAP" category="software" disambig="Security compliance and configuration assessment framework"/>

Choose tools according to the technology stack, testing requirements, and risk profile.

# 🗁 Automated Security Testing in CI/CD

Security testing should be integrated into continuous integration and continuous delivery pipelines.

Example workflow:

```mermaid
flowchart TD
    A[Developer Pushes Code] --> B[Build Application]
    B --> C[Run Unit Tests]
    C --> D[Run SAST]
    D --> E[Run Dependency Scan]
    E --> F[Build Container]
    F --> G[Container Security Scan]
    G --> H[Deploy to Test Environment]
    H --> I[Run DAST]
    I --> J{Security Policy Passed?}
    J -->|Yes| K[Approve Deployment]
    J -->|No| L[Block or Review Deployment]
```

### 🖆 Example GitHub Actions Workflow

```yaml
name: Security Checks

on:
  push:
    branches:
      - main
  pull_request:
  schedule:
    - cron: "0 3 * * 1"

permissions:
  contents: read

jobs:
  dependency-audit:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Audit dependencies
        run: npm audit --audit-level=high
```

Pin third-party workflow actions to reviewed immutable commit SHAs in production workflows, and keep their versions updated through a controlled process.

### 🖆 Security Pipeline Best Practices

* Run security checks on pull requests.
* Scan direct and transitive dependencies.
* Protect CI/CD secrets.
* Restrict workflow permissions.
* Separate test and production credentials.
* Define vulnerability severity thresholds.
* Review and document accepted exceptions.
* Re-run scans after remediation.
* Avoid deploying when critical security requirements fail.

# 🗁 Vulnerability Assessment and Penetration Testing

### 🖆 Vulnerability Assessment

A vulnerability assessment identifies, categorizes, and prioritizes security weaknesses.

It generally produces:

* Vulnerability descriptions.
* Affected components.
* Severity ratings.
* Potential impact.
* Recommended remediation.

### 🖆 Penetration Testing

Penetration testing is an authorized security assessment that attempts to demonstrate how identified weaknesses could be exploited within a defined scope.

It may evaluate:

* Application security.
* API security.
* Authentication mechanisms.
* Authorization boundaries.
* Network exposure.
* Business logic.

### 🖆 Vulnerability Assessment vs Penetration Testing

| Area | Vulnerability Assessment | Penetration Testing |
|---|---|---|
| Primary Goal | Identify weaknesses | Validate exploitability and impact |
| Approach | Broad identification | Controlled exploitation |
| Output | Vulnerability report | Findings and attack-path evidence |
| Coverage | Often automated and broad | Focused and scenario-driven |
| Remediation | Prioritized recommendations | Risk-based recommendations |

Both activities are valuable and serve different purposes.

# 🗁 Security Findings and Risk Prioritization

Not every security finding has the same impact.

Prioritize findings using:

* Exploitability.
* Business impact.
* Data sensitivity.
* Exposure level.
* Required privileges.
* Attack complexity.
* Availability of mitigations.
* Whether exploitation is observed in the environment.

### 🖆 Common Severity Levels

| Severity | General Meaning |
|---|---|
| Critical | Severe impact with substantial exploitation potential |
| High | Significant security impact |
| Medium | Meaningful but more limited risk |
| Low | Limited impact |
| Informational | Security observation or improvement opportunity |

CVSS can help estimate technical severity, but business context should also influence remediation priority.

### 🖆 Vulnerability Remediation Lifecycle

```mermaid
flowchart TD
    A[Finding Identified] --> B[Validate Finding]
    B --> C[Assess Risk]
    C --> D[Assign Owner]
    D --> E[Implement Fix]
    E --> F[Retest]
    F --> G{Resolved?}
    G -->|Yes| H[Close Finding]
    G -->|No| E
```

Document accepted risks, compensating controls, ownership, and review dates when immediate remediation is not possible.

# 🗁 Security Regression Testing

Security regression testing verifies that previously fixed vulnerabilities do not reappear after application changes.

For example, if an API previously had an IDOR vulnerability, add automated tests that verify users cannot access resources owned by other users.

Example:

```typescript
describe("GET /api/orders/:id", () => {
    it("prevents access to another user's order", async () => {
        const response = await request(app)
            .get("/api/orders/order-owned-by-user-b")
            .set("Authorization", `Bearer ${userAToken}`);

        expect(response.status).toBe(403);
    });
});
```

Additional regression tests should cover:

* Authentication bypass.
* Privilege escalation.
* Input validation failures.
* SQL injection protections.
* Sensitive data exposure.
* CSRF protections.
* Tenant isolation.
* Rate-limit enforcement.

Security regression tests should validate actual application behavior, not merely the presence of middleware or configuration.

# 🗁 Security Testing Best Practices

* Integrate security testing into the development lifecycle.
* Combine automated and manual testing.
* Use SAST during development.
* Use DAST against authorized test environments.
* Scan dependencies continuously.
* Test authentication and authorization separately.
* Include negative and abuse-case test scenarios.
* Test business logic and tenant boundaries.
* Use realistic test data without exposing production secrets.
* Validate scanner findings before remediation.
* Prioritize findings according to risk.
* Retest vulnerabilities after fixes.
* Maintain security regression tests.
* Protect CI/CD credentials and permissions.
* Document findings, ownership, and remediation status.
* Repeat assessments after significant architectural or application changes.

# 🗁 Security Testing Review Checklist

* [ ] Security requirements are defined.
* [ ] Threat modeling is performed for important application changes.
* [ ] SAST is integrated into development.
* [ ] DAST is performed against authorized test environments.
* [ ] Dependencies are scanned for known vulnerabilities.
* [ ] Authentication mechanisms are tested.
* [ ] Authorization boundaries are tested.
* [ ] BOLA and BFLA scenarios are covered.
* [ ] Input validation and injection defenses are tested.
* [ ] API security controls are verified.
* [ ] Sensitive data exposure is evaluated.
* [ ] Infrastructure and deployment configurations are reviewed.
* [ ] Security findings are prioritized.
* [ ] Remediation is verified through retesting.
* [ ] Security regression tests are maintained.
* [ ] Security reports and exceptions are documented.

# 🗁 Conclusion

Security testing is an essential component of secure software development. It helps identify weaknesses, validate security controls, and prevent vulnerabilities from reaching production environments.

Combining SAST, DAST, IAST, dependency analysis, manual testing, and penetration testing provides broader security coverage than relying on any single approach.

A mature security testing process continuously evaluates application behavior, prioritizes findings based on risk, verifies remediation, and prevents previously discovered vulnerabilities from returning.
