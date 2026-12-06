# Threats and Vulnerabilities

Threats and vulnerabilities are fundamental concepts in cybersecurity and risk management.

A security threat represents a potential cause of harm to an information system, while a vulnerability is a weakness that could be exploited by a threat.

Understanding the relationship between threats, vulnerabilities, exploits, and risks helps software engineers identify security weaknesses and design appropriate defensive mechanisms.

Every application, network, database, and infrastructure environment has potential vulnerabilities. The objective of security engineering is to identify and reduce these weaknesses before they can be exploited.

# 🗁 What Is a Security Threat?

A security threat is any potential event, action, or circumstance that could negatively affect the confidentiality, integrity, or availability of an asset.

Threats may originate from malicious actors, human mistakes, technical failures, or environmental events.

### 🖆 Examples of Security Threats

* An attacker attempting to steal user credentials.
* Malware attempting to compromise a server.
* An employee accidentally exposing confidential information.
* A ransomware attack preventing access to business data.
* A hardware failure disrupting an application.
* An attacker attempting to manipulate financial transactions.
* A denial-of-service attack overwhelming an API.

### 🖆 Threat Categories

| Category | Description | Example |
|---|---|---|
| Malicious Threat | Intentional harmful activity | Credential theft |
| Accidental Threat | Unintentional human activity | Accidental data deletion |
| Environmental Threat | Natural or environmental events | Flooding or fire |
| Technical Threat | Hardware or software failures | Server malfunction |
| Operational Threat | Failures in processes or administration | Incorrect access configuration |

# 🗁 What Is a Vulnerability?

A vulnerability is a weakness in software, hardware, configuration, architecture, or operational procedures that could be exploited and cause harm.

Vulnerabilities may exist in application code, dependencies, authentication mechanisms, infrastructure, and organizational processes.

### 🖆 Examples of Vulnerabilities

* Weak password requirements.
* Missing authorization checks.
* SQL injection weaknesses.
* Cross-site scripting vulnerabilities.
* Outdated software dependencies.
* Exposed API credentials.
* Insecure server configurations.
* Missing security patches.
* Improper file upload validation.
* Excessive user permissions.

### 🖆 Vulnerability Categories

| Category | Description | Example |
|---|---|---|
| Software Vulnerability | Weakness in application code | SQL injection |
| Configuration Vulnerability | Incorrect system configuration | Publicly exposed database |
| Authentication Vulnerability | Weakness in identity verification | Weak password policy |
| Authorization Vulnerability | Incorrect access control | Broken object-level authorization |
| Network Vulnerability | Weakness in network protection | Unnecessary exposed services |
| Dependency Vulnerability | Weakness in third-party software | Vulnerable npm package |
| Human Vulnerability | Weakness caused by human behavior | Phishing susceptibility |
| Physical Vulnerability | Weakness in physical protection | Unrestricted server-room access |

# 🗁 Threat vs Vulnerability

Threats and vulnerabilities are related but represent different concepts.

| Aspect | Threat | Vulnerability |
|---|---|---|
| Meaning | Potential cause of harm | Existing weakness |
| Nature | Potential event or actor | Weakness or deficiency |
| Example | Attacker attempts SQL injection | Application builds SQL queries using unsafe string concatenation |
| Relationship | May exploit a vulnerability | May be exploited by a threat |
| Security Response | Prevent, detect, or respond to threats | Identify, prioritize, and remediate weaknesses |

### 🖆 Practical Example

Consider an application with an insecure login endpoint.

* **Asset:** User account information.
* **Threat:** An attacker attempts to gain unauthorized access.
* **Vulnerability:** The application does not enforce adequate authentication controls.
* **Exploit:** The attacker uses the weakness to bypass authentication.
* **Impact:** Unauthorized access to user accounts.

# 🗁 What Is an Exploit?

An exploit is a technique, method, or piece of code used to take advantage of a vulnerability.

An exploit may allow an attacker to:

* Access restricted information.
* Execute unauthorized commands.
* Modify database records.
* Escalate privileges.
* Disrupt application services.
* Execute malicious code.

### 🖆 Example

An application constructs database queries using untrusted input:

```typescript
const query = `
  SELECT * FROM users
  WHERE email = '${email}'
`;
```

This approach is vulnerable to SQL injection because user input is directly incorporated into SQL syntax.

A safer implementation uses parameterized queries:

```typescript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [email],
);
```

The first implementation demonstrates a vulnerability. The second separates SQL instructions from user-provided values.

# 🗁 Threat, Vulnerability, Exploit, and Risk Relationship

These concepts describe different stages of a potential security incident.

```mermaid id="r4m8pk"
flowchart TD
    A["Asset"] --> B["Vulnerability"]
    C["Threat"] --> D["Exploit Attempt"]
    B --> D
    D --> E{"Successful Exploitation?"}
    E -->|Yes| F["Security Impact"]
    E -->|No| G["Attack Prevented or Failed"]
    F --> H["Business Risk"]
```

A threat may attempt to exploit a vulnerability. If successful, the exploitation can produce an impact that contributes to business risk.

Not every vulnerability will be exploited, and not every attack attempt will succeed.

# 🗁 What Is a Security Risk?

Security risk represents the potential for loss or harm when a threat exploits a vulnerability and affects an asset.

Risk assessment considers factors such as:

* Likelihood of exploitation.
* Severity of the vulnerability.
* Value and sensitivity of the affected asset.
* Potential business impact.
* Existing security controls.
* Exposure and accessibility.

A simplified conceptual model is:

\[
\text{Risk} = \text{Likelihood} \times \text{Impact}
\]

This is a simplified model rather than a universal risk calculation. Actual risk assessments may use qualitative, quantitative, or hybrid methods.

### 🖆 Example Risk Assessment

| Scenario | Likelihood | Impact | Risk Level |
|---|---|---|---|
| Weak password policy | High | High | Critical |
| Publicly exposed database | High | Critical | Critical |
| Missing security header | Medium | Low | Low |
| Outdated server software | High | High | Critical |
| Insecure error messages | Medium | Medium | Medium |

These ratings are illustrative. Actual risk levels depend on the system's exposure, environment, and business requirements.

# 🗁 Types of Threat Actors

A threat actor is an individual, group, or organization capable of conducting activities that may harm a system or its assets.

| Threat Actor | Description |
|---|---|
| Cybercriminals | Conduct attacks for financial gain. |
| Nation-State Groups | Conduct cyber operations for political, military, or strategic objectives. |
| Hacktivists | Conduct attacks to promote ideological or political causes. |
| Insiders | Employees, contractors, or trusted individuals who misuse legitimate access. |
| Competitors | May attempt to obtain confidential business information. |
| Opportunistic Attackers | Exploit exposed systems without necessarily targeting a specific organization. |
| Automated Bots | Perform automated scanning, credential attacks, and exploitation attempts. |

Threat actors differ in motivation, resources, capabilities, and access.

# 🗁 Common Types of Cyber Threats

### 🖆 Malware

Malware is malicious software designed to compromise, damage, disrupt, or gain unauthorized access to systems.

Common malware categories include:

* Viruses.
* Worms.
* Trojans.
* Ransomware.
* Spyware.
* Rootkits.
* Keyloggers.

### 🖆 Phishing

Phishing is a social engineering technique that attempts to deceive users into revealing sensitive information or performing unsafe actions.

Common examples include:

* Fake login pages.
* Fraudulent password reset messages.
* Impersonation emails.
* Malicious links.
* Fake payment notifications.

### 🖆 Denial of Service

A Denial-of-Service (DoS) attack attempts to make a system or service unavailable by exhausting resources or disrupting normal operations.

A Distributed Denial-of-Service (DDoS) attack uses multiple sources to generate disruptive traffic.

### 🖆 Man-in-the-Middle Attack

A Man-in-the-Middle (MitM) attack occurs when an attacker intercepts or manipulates communication between two parties.

Proper TLS configuration and certificate validation help protect network communication.

### 🖆 Credential Attacks

Credential attacks attempt to obtain or misuse authentication information.

Examples include:

* Brute-force attacks.
* Password spraying.
* Credential stuffing.
* Phishing.
* Password reuse exploitation.

### 🖆 Injection Attacks

Injection vulnerabilities occur when untrusted input is interpreted as part of an unintended command or query.

Examples include:

* SQL injection.
* Command injection.
* LDAP injection.
* NoSQL injection.

# 🗁 Common Vulnerability Types in Web Applications

Web applications frequently contain vulnerabilities caused by insecure input handling, missing authorization checks, weak authentication, and incorrect configuration.

| Vulnerability | Description |
|---|---|
| SQL Injection | Untrusted input modifies database query behavior. |
| Cross-Site Scripting | Malicious scripts execute in another user's browser. |
| Cross-Site Request Forgery | A user's authenticated browser is induced to perform an unintended action. |
| Server-Side Request Forgery | An attacker manipulates server-side requests to access unintended resources. |
| Broken Access Control | Users access resources or operations beyond their permissions. |
| Insecure Deserialization | Untrusted serialized data is processed unsafely. |
| Path Traversal | File paths are manipulated to access unintended files. |
| Command Injection | Untrusted input influences operating system command execution. |
| Security Misconfiguration | Incorrect settings expose systems or sensitive resources. |
| Sensitive Data Exposure | Confidential information is inadequately protected. |

These vulnerabilities are explored individually in the Web Security section.

# 🗁 Attack Surface

An attack surface is the collection of points through which an attacker could potentially interact with or compromise a system.

A larger attack surface generally introduces more opportunities for security weaknesses.

### 🖆 Common Attack Surface Components

* Public API endpoints.
* Login and registration forms.
* Administrative interfaces.
* File upload functionality.
* Network ports and services.
* Third-party integrations.
* Cloud storage buckets.
* Database connections.
* Authentication mechanisms.
* Exposed management interfaces.

### 🖆 Example Application Attack Surface

```mermaid id="z2c7hf"
flowchart TD
    A["Web Application"] --> B["Public API"]
    A --> C["Authentication"]
    A --> D["File Upload"]
    A --> E["Admin Dashboard"]
    A --> F["Third-Party Integrations"]
    A --> G["Database"]
    A --> H["Background Workers"]

    B --> I["Request Validation"]
    C --> J["Credential Protection"]
    D --> K["File Validation"]
    E --> L["Access Control"]
    F --> M["Integration Security"]
    G --> N["Database Security"]
    H --> O["Job Authorization"]
```

Each exposed component should be evaluated for security weaknesses.

### 🖆 Attack Surface Reduction

* Remove unused endpoints.
* Disable unnecessary services.
* Restrict administrative interfaces.
* Minimize exposed network ports.
* Remove unused dependencies.
* Apply strict access controls.
* Avoid exposing internal infrastructure details.
* Limit unnecessary third-party integrations.

# 🗁 Vulnerability Lifecycle

Security vulnerabilities are managed through a continuous process.

```mermaid id="m6z4xa"
flowchart TD
    A["Identify Vulnerability"] --> B["Analyze and Validate"]
    B --> C["Assess Severity and Risk"]
    C --> D["Prioritize Remediation"]
    D --> E["Develop Security Fix"]
    E --> F["Test the Fix"]
    F --> G["Deploy Patch"]
    G --> H["Verify Remediation"]
    H --> I["Continuous Monitoring"]
```

The process typically includes:

1. **Identification:** Discover potential weaknesses through code review, scanning, testing, or reports.
2. **Validation:** Confirm whether the reported weakness is genuine.
3. **Assessment:** Determine severity, exposure, and potential impact.
4. **Prioritization:** Decide which vulnerabilities require immediate attention.
5. **Remediation:** Fix the vulnerable implementation or configuration.
6. **Testing:** Verify that the fix works and does not introduce regressions.
7. **Deployment:** Apply the correction to the affected environment.
8. **Verification:** Confirm that the vulnerability is no longer present.
9. **Monitoring:** Continue monitoring for related security issues.

# 🗁 Vulnerability Severity and CVSS

The Common Vulnerability Scoring System (CVSS) is a standardized framework for communicating the severity of software vulnerabilities.

CVSS version 4.0 evaluates vulnerabilities using several metric groups:

* Base Metrics.
* Threat Metrics.
* Environmental Metrics.
* Supplemental Metrics.

The CVSS base score ranges from 0.0 to 10.0.

| Severity | CVSS Score |
|---|---:|
| None | 0.0 |
| Low | 0.1–3.9 |
| Medium | 4.0–6.9 |
| High | 7.0–8.9 |
| Critical | 9.0–10.0 |

A CVSS score describes vulnerability severity, not the complete business risk of an affected system.

For example, a high-severity vulnerability in an isolated test environment may represent less immediate business risk than a medium-severity vulnerability affecting a critical public-facing service.

# 🗁 Common Vulnerability Databases

Security engineers use public vulnerability databases to research known weaknesses in software and infrastructure.

| Resource | Purpose |
|---|---|
| [CVE](https://www.cve.org/) | Identifies publicly disclosed cybersecurity vulnerabilities. |
| [NVD](https://nvd.nist.gov/) | Provides vulnerability information and analysis, including CVSS data. |
| [CWE](https://cwe.mitre.org/) | Categorizes common software and hardware weaknesses. |
| [CPE](https://nvd.nist.gov/products/cpe) | Provides standardized naming for IT products. |
| [OSV](https://osv.dev/) | Provides vulnerability information for open-source software ecosystems. |
| [GitHub Advisory Database](https://github.com/advisories) | Provides security advisories for software dependencies. |

# 🗁 Practical Example: An Insecure REST API

Consider a user management API that provides access to user profiles.

An endpoint receives a user ID:

```http
GET /api/users/102
```

Suppose the application checks only whether the requester is authenticated and does not verify resource ownership.

An attacker may change the identifier and attempt to retrieve another user's information.

### 🖆 Security Analysis

| Element | Description |
|---|---|
| Asset | User profile information |
| Threat Actor | Unauthorized user |
| Threat | Attempt to access another user's profile |
| Vulnerability | Missing object-level authorization |
| Attack Vector | Manipulating the user ID in the request |
| Exploit | Sending requests for other users' identifiers |
| Impact | Unauthorized disclosure of personal information |
| Security Control | Server-side object-level authorization |

### 🖆 Secure Implementation

```typescript
interface AuthenticatedUser {
  id: string;
  role: "admin" | "user";
}

interface UserRecord {
  id: string;
  name: string;
  email: string;
}

function canReadUser(
  requester: AuthenticatedUser,
  target: UserRecord,
): boolean {
  return (
    requester.role === "admin" ||
    requester.id === target.id
  );
}
```

This example demonstrates a basic authorization policy. In a real application, the policy must be enforced by the server on every relevant request.

# 🗁 Practical Exercises

Use a sample Express.js application with PostgreSQL.

Complete the following exercises:

1. Identify five valuable assets in the application.
2. List potential threats against each asset.
3. Identify vulnerabilities that could be exploited.
4. Explain the difference between a threat, vulnerability, exploit, and risk using one scenario.
5. Identify the application's public and internal attack surfaces.
6. Research a real vulnerability using the CVE database.
7. Examine its corresponding CWE classification where available.
8. Evaluate its severity using CVSS information.
9. Create a vulnerability remediation plan.
10. Implement an authorization check to prevent unauthorized access to user records.

# 🗁 Key Takeaways

* A threat is a potential cause of harm to a system or asset.
* A vulnerability is a weakness that may be exploited.
* An exploit is a technique used to take advantage of a vulnerability.
* Risk represents the potential loss or harm resulting from security threats.
* Threat actors have different motivations, capabilities, and resources.
* Attack surfaces represent the points through which systems can be attacked.
* Vulnerability management requires continuous identification, assessment, remediation, and monitoring.
* CVSS helps communicate vulnerability severity, but business risk requires additional context.
* Reducing the attack surface and applying appropriate security controls help protect applications and infrastructure.

# 🗁 Further Reading

* [NIST SP 800-30: Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
* [NIST National Vulnerability Database](https://nvd.nist.gov/)
* [MITRE CVE](https://www.cve.org/)
* [MITRE CWE](https://cwe.mitre.org/)
* [FIRST CVSS](https://www.first.org/cvss/)
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [MITRE ATT&CK](https://attack.mitre.org/)
