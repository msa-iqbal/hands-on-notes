# Web Security

Web security focuses on protecting websites, web applications, APIs, and their underlying infrastructure against unauthorized access, data theft, manipulation, service disruption, and other cyber threats.

Modern web applications communicate through browsers, servers, APIs, databases, authentication providers, and third-party services. Each component introduces potential security risks.

A secure web application must protect both its individual components and the communication between them.

# 🗁 What Is Web Security?

Web security is the practice of identifying, preventing, detecting, and mitigating vulnerabilities that affect web-based systems.

It includes several security disciplines:

* Application security.
* Network security.
* Authentication and authorization.
* Session management.
* Data protection.
* API security.
* Browser security.
* Secure software development.
* Security monitoring.
* Incident response.

# 🗁 Why Web Security Matters

Web applications frequently handle sensitive information and business-critical operations.

Examples include:

* User credentials.
* Personal information.
* Financial transactions.
* Customer records.
* Business documents.
* Authentication tokens.
* Administrative operations.
* Internal APIs.

A successful attack may result in:

* Unauthorized access.
* Data breaches.
* Account takeover.
* Financial loss.
* Data manipulation.
* Service disruption.
* Regulatory penalties.
* Reputational damage.

# 🗁 Web Application Architecture

A typical web application contains multiple components that require security controls.

```mermaid
flowchart TD
    A["User / Browser"] --> B["DNS and HTTPS"]
    B --> C["Reverse Proxy / WAF"]
    C --> D["Web Server"]
    D --> E["Application Layer"]
    E --> F["Authentication and Authorization"]
    E --> G["Business Logic"]
    G --> H["Database"]
    G --> I["External APIs"]
    E --> J["Cache / Session Store"]
    E --> K["Logging and Monitoring"]
```

Each component introduces different security responsibilities.

| Component | Security Responsibility |
|---|---|
| Browser | Secure handling of client-side data |
| DNS | Reliable domain resolution and DNS security |
| HTTPS | Protect communication in transit |
| Reverse Proxy | Traffic filtering and request handling |
| Web Server | Secure server configuration |
| Application | Secure business logic and input handling |
| Authentication | Verify user identity |
| Authorization | Enforce access permissions |
| Database | Protect stored information |
| External APIs | Secure third-party communication |
| Session Store | Protect authenticated session state |
| Monitoring | Detect suspicious activities |

# 🗁 Common Web Security Threats

Web applications face numerous security threats.

### 🖆 SQL Injection

SQL injection occurs when untrusted input is incorporated into SQL statements in a way that changes the intended query.

Potential consequences:

* Unauthorized data access.
* Data modification.
* Data deletion.
* Authentication bypass.
* Exposure of sensitive records.

Primary defenses:

* Parameterized queries.
* Safe database abstractions.
* Restricted database permissions.
* Input validation.
* Security testing.

### 🖆 Cross-Site Scripting

Cross-Site Scripting (XSS) occurs when attacker-controlled content is executed as script in another user's browser.

Potential consequences:

* Unauthorized actions in a victim's browser.
* Sensitive information exposure.
* Account compromise.
* Malicious page manipulation.

Primary defenses:

* Context-aware output encoding.
* Safe DOM APIs.
* HTML sanitization when HTML is required.
* Content Security Policy.
* Secure cookie configuration.

### 🖆 Cross-Site Request Forgery

Cross-Site Request Forgery (CSRF) tricks an authenticated browser into sending an unintended request to a website.

Primary defenses:

* CSRF tokens.
* Appropriate `SameSite` cookie settings.
* Origin validation where appropriate.
* Reauthentication for sensitive operations.

### 🖆 Server-Side Request Forgery

Server-Side Request Forgery (SSRF) occurs when an application makes requests to attacker-controlled or unauthorized destinations.

Primary defenses:

* Destination allowlists.
* URL and IP address validation.
* Network egress restrictions.
* Blocking access to sensitive internal services.
* Redirect validation.

### 🖆 Broken Access Control

Broken access control occurs when an application fails to enforce the correct permissions for a requested resource or operation.

Examples:

* Customers accessing another customer's orders.
* Ordinary users accessing administrator functions.
* Users modifying resources they do not own.

Primary defenses:

* Server-side authorization.
* Object-level permission checks.
* Role-based or attribute-based access control.
* Deny-by-default policies.
* Authorization testing.

### 🖆 Security Misconfiguration

Security misconfiguration occurs when application, server, cloud, or infrastructure settings introduce unnecessary security weaknesses.

Examples:

* Default credentials.
* Debug mode enabled in production.
* Unnecessary open ports.
* Publicly accessible storage.
* Missing security headers.
* Excessive service permissions.

Primary defenses:

* Secure configuration baselines.
* Automated configuration checks.
* Regular security reviews.
* Removal of unnecessary services.
* Infrastructure hardening.

### 🖆 Vulnerable and Outdated Components

Applications often depend on third-party packages, frameworks, and services.

An outdated dependency may contain publicly known vulnerabilities.

Primary defenses:

* Dependency inventory.
* Vulnerability scanning.
* Timely patching.
* Software composition analysis.
* Removal of unused dependencies.

# 🗁 Web Security Fundamentals

Several fundamental principles guide secure web application development.

### 🖆 Confidentiality

Sensitive information should only be accessible to authorized users and systems.

Examples:

* Encrypt sensitive communication.
* Restrict access to private records.
* Avoid exposing credentials.
* Protect authentication tokens.

### 🖆 Integrity

Information and operations should not be modified without authorization.

Examples:

* Validate transaction permissions.
* Use database constraints.
* Apply authenticated integrity mechanisms.
* Record sensitive administrative changes.

### 🖆 Availability

Applications should remain accessible to legitimate users.

Examples:

* Rate limiting.
* DDoS protection.
* Redundant infrastructure.
* Resource limits.
* Backup and recovery.

### 🖆 Authentication

Authentication establishes the identity of a user or system.

Examples:

* Password authentication.
* Multi-factor authentication.
* Passkeys.
* OAuth-based identity integration.
* Client certificates.

### 🖆 Authorization

Authorization determines which actions an authenticated identity may perform.

Examples:

* Role-based permissions.
* Resource ownership checks.
* Administrative access restrictions.
* Tenant isolation.

# 🗁 HTTP and HTTPS Security

HTTP is the application protocol commonly used for web communication.

HTTPS is HTTP protected by TLS.

HTTPS helps provide:

* Confidentiality of communication.
* Integrity protection for transmitted data.
* Authentication of the server through certificate validation.

Best practices:

* Enforce HTTPS.
* Use modern TLS configurations.
* Redirect HTTP requests to HTTPS.
* Configure HSTS appropriately.
* Avoid mixed content.
* Protect cookies with the `Secure` attribute.
* Validate certificates correctly.

Example Nginx configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com;

    ssl_certificate /etc/ssl/certs/example.crt;
    ssl_certificate_key /etc/ssl/private/example.key;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

This is an illustrative reverse-proxy configuration. Production deployments must also configure trusted proxy handling, certificate lifecycle management, and an appropriate TLS policy.

# 🗁 Browser Security

Browsers execute application code and handle authentication state, cookies, and user data.

Important browser security mechanisms include:

* Same-Origin Policy.
* Cross-Origin Resource Sharing.
* Content Security Policy.
* Cookie security attributes.
* Subresource Integrity.
* Mixed-content restrictions.
* Secure DOM APIs.

### 🖆 Same-Origin Policy

The Same-Origin Policy restricts how documents and scripts from one origin interact with resources from another origin.

An origin consists of:

* Scheme.
* Host.
* Port.

For example:

| URL | Origin |
|---|---|
| `https://example.com` | `https://example.com:443` |
| `https://example.com:8443` | `https://example.com:8443` |
| `http://example.com` | `http://example.com:80` |
| `https://api.example.com` | `https://api.example.com:443` |

Different schemes, hosts, or ports represent different origins.

### 🖆 Cross-Origin Resource Sharing

CORS is a browser-enforced mechanism that allows servers to specify which origins may access certain cross-origin responses.

Example Express configuration:

```typescript
import express from "express";
import cors from "cors";

const app = express();

app.use(
  cors({
    origin: [
      "https://app.example.com",
    ],
    methods: [
      "GET",
      "POST",
      "PUT",
      "DELETE",
    ],
    credentials: true,
  }),
);
```

When credentials are enabled, the server must specify an explicit allowed origin rather than `*`.

CORS is not an authentication or authorization mechanism. Non-browser clients are not restricted by browser CORS enforcement.

# 🗁 HTTP Security Headers

Security headers allow servers to communicate security policies to browsers.

Common headers include:

| Header | Purpose |
|---|---|
| Content-Security-Policy | Restricts permitted content sources |
| Strict-Transport-Security | Enforces HTTPS for supporting browsers |
| X-Content-Type-Options | Prevents MIME-type sniffing |
| Referrer-Policy | Controls referrer information |
| Permissions-Policy | Restricts access to selected browser features |
| frame-ancestors | Controls which sites can embed a page |

Example:

```http
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Strict-Transport-Security: max-age=31536000
```

The HSTS header should only be delivered over HTTPS. Add `includeSubDomains` or `preload` only after verifying that the policy is appropriate for every affected subdomain.

CSP should be designed around the application's actual resource requirements. A restrictive policy should be tested before production deployment.

# 🗁 Authentication and Session Security

Authentication and session management protect access to user accounts and application resources.

Best practices:

* Use secure authentication protocols.
* Support MFA for sensitive accounts.
* Hash passwords using dedicated password-hashing algorithms.
* Generate unpredictable session identifiers.
* Use secure cookie attributes.
* Regenerate session identifiers after authentication.
* Expire inactive sessions.
* Invalidate sessions during logout.
* Protect password reset operations.
* Monitor suspicious authentication activity.

Example session cookie:

```typescript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 30 * 60 * 1000,
});
```

The application must also validate the session on the server and apply appropriate expiration and invalidation policies.

# 🗁 API Security

APIs expose business functionality and frequently process sensitive information.

Best practices:

* Require authentication for protected resources.
* Enforce object-level authorization.
* Validate every request.
* Use HTTPS.
* Apply rate limits.
* Restrict request sizes.
* Protect API keys and access tokens.
* Avoid exposing internal errors.
* Monitor unusual API activity.
* Apply appropriate CORS policies.
* Use secure API versioning practices.

# 🗁 Database Security

Databases store information that is often valuable to attackers.

Best practices:

* Use parameterized queries.
* Apply least-privilege database permissions.
* Restrict database network access.
* Encrypt sensitive data where appropriate.
* Protect database credentials.
* Enable appropriate auditing.
* Maintain tested backups.
* Apply security patches.
* Separate application and administrative database accounts.

# 🗁 File and Upload Security

File upload functionality can introduce risks such as malicious content, unauthorized file access, and resource exhaustion.

Best practices:

* Define an allowlist of permitted file formats.
* Validate file signatures and content.
* Enforce file size limits.
* Generate server-side filenames.
* Prevent directory traversal.
* Store uploads outside executable application directories.
* Restrict download access.
* Scan files where appropriate.
* Apply safe content-disposition headers.

# 🗁 Web Application Security Lifecycle

Web security should be incorporated into the complete application lifecycle.

```mermaid id="g8z2vm"
flowchart TD
    A["Planning"] --> B["Security Requirements"]
    B --> C["Threat Modeling"]
    C --> D["Secure Design"]
    D --> E["Secure Development"]
    E --> F["Code Review"]
    F --> G["Security Testing"]
    G --> H["Secure Deployment"]
    H --> I["Monitoring"]
    I --> J["Patch and Maintenance"]
    J --> C
```

Each stage should have defined security responsibilities and verification activities.

# 🗁 Security Testing Methods

Common methods used to evaluate web application security include:

| Method | Purpose |
|---|---|
| SAST | Analyze source code for potential vulnerabilities |
| DAST | Test running applications |
| SCA | Identify vulnerable dependencies |
| Penetration Testing | Evaluate exploitable weaknesses |
| Configuration Review | Identify insecure configurations |
| Fuzz Testing | Discover unexpected behavior through varied inputs |
| Security Code Review | Identify insecure implementation patterns |

Useful tools:

* OWASP ZAP.
* Burp Suite.
* Semgrep.
* SonarQube.
* CodeQL.
* npm audit.
* OSV-Scanner.

# 🗁 Practical Exercises

Build a secure Express application with authentication and a PostgreSQL database.

Complete the following tasks:

1. Configure HTTPS in the deployment environment.
2. Configure security-related HTTP headers.
3. Implement secure authentication.
4. Implement role-based authorization.
5. Add server-side input validation.
6. Use parameterized SQL queries.
7. Configure secure session cookies.
8. Implement CSRF protection where applicable.
9. Configure restrictive CORS policies.
10. Add API rate limiting.
11. Validate uploaded files.
12. Implement centralized security logging.
13. Scan third-party dependencies.
14. Perform security testing.
15. Document identified vulnerabilities and remediation steps.

# 🗁 Key Takeaways

* Web security protects applications, APIs, infrastructure, and data.
* Every application component introduces security responsibilities.
* Authentication and authorization must be implemented separately.
* HTTPS protects communication but does not make an application completely secure.
* Browser security mechanisms help protect users and application resources.
* Input validation, output encoding, and parameterized queries reduce common vulnerabilities.
* APIs and file uploads require dedicated security controls.
* Security testing should be integrated into the development lifecycle.
* Continuous monitoring and maintenance are necessary for long-term protection.

# 🗁 Further Reading

* [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
* [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
* [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)
* [MDN Web Security](https://developer.mozilla.org/en-US/docs/Web/Security)
* [Mozilla Web Security Guidelines](https://infosec.mozilla.org/guidelines/web_security)
* [NIST Secure Software Development Framework](https://csrc.nist.gov/pubs/sp/800/218/final)
