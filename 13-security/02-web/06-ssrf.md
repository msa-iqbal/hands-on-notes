# Server-Side Request Forgery (SSRF)

Server-Side Request Forgery (SSRF) is a web security vulnerability that occurs when an attacker manipulates a server-side application into making HTTP or other network requests to unintended destinations.

An SSRF vulnerability allows an attacker to abuse the application's network access and the server's trust relationships.

Depending on the application's architecture and network permissions, SSRF may expose:

* Internal services that are not publicly accessible.
* Cloud instance metadata endpoints.
* Internal administrative interfaces.
* Private network resources.
* Sensitive information returned by internal APIs.
* Services accessible only from the application server.

SSRF is particularly important in cloud environments and distributed systems because application servers often have access to internal infrastructure that external users cannot directly reach.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand how SSRF works.
* Identify application features that make server-side requests.
* Distinguish basic and blind SSRF.
* Understand internal network and cloud metadata risks.
* Implement strict URL validation.
* Apply network-level egress restrictions.
* Prevent DNS rebinding and redirect-based bypasses.
* Test SSRF defenses safely.

# 🗁 Understanding SSRF

Many applications need to retrieve resources from external URLs.

Common examples include:

* Importing images from URLs.
* Generating link previews.
* Fetching remote documents.
* Webhook integrations.
* PDF generation.
* URL-based file imports.
* External API integrations.
* Website availability checks.

These features accept or process a URL and then make a request from the backend.

If the application does not properly validate the destination, an attacker may influence the server into requesting unintended resources.

### 🖆 Normal Request Flow

A user asks the application to retrieve an image from a trusted external website.

```mermaid
sequenceDiagram
    participant U as User
    participant A as Application
    participant E as External Website

    U->>A: Submit approved image URL
    A->>E: Fetch image
    E-->>A: Return image data
    A-->>U: Return image or processing result
```

### 🖆 SSRF Request Flow

An attacker supplies a URL that points to an unintended destination.

The application makes the request using its own network permissions.

```mermaid
sequenceDiagram
    participant X as Attacker
    participant A as Vulnerable Application
    participant I as Internal Service

    X->>A: Submit manipulated URL
    A->>A: Insufficient destination validation
    A->>I: Server-side request
    I-->>A: Return response
    A-->>X: Response or observable side effect
```

The critical security issue is that the request originates from the application server rather than directly from the attacker's browser.

# 🗁 Common SSRF Entry Points

SSRF can occur anywhere an application accepts a destination or indirectly determines where a server-side request should be sent.

### 🖆 URL Import Features

Applications may allow users to import content from a remote URL.

Examples:

* Import an image.
* Download a document.
* Retrieve a remote CSV file.
* Import product information.
* Fetch website content.

### 🖆 Link Preview Generators

A link preview feature may retrieve a URL to extract:

* Page title.
* Description.
* Open Graph metadata.
* Preview images.
* Canonical URLs.

If destinations are not restricted, this feature may become an SSRF entry point.

### 🖆 Webhook Integrations

Applications that allow users to configure webhook destinations make outbound requests to user-supplied URLs.

These features require strict destination controls and network restrictions.

### 🖆 PDF and Screenshot Generation

A server-side browser or rendering engine may load URLs to generate PDFs or screenshots.

The renderer can potentially access resources available to the server's network environment.

### 🖆 Image Processing Services

An application may download remote images before resizing, converting, or compressing them.

The URL retrieval component must enforce destination restrictions.

### 🖆 External API Integrations

Applications may allow configurable API endpoints for integrations.

A destination controlled by an untrusted user must not be treated as a trusted API endpoint.

# 🗁 SSRF Types

SSRF vulnerabilities are commonly discussed in terms of how the application exposes the result of the server-side request.

# 🗁 Basic SSRF

Basic SSRF occurs when the application returns information from the server-side request to the user.

For example, a URL-fetching feature might return:

* HTTP response status.
* Response headers.
* Retrieved content.
* Error messages.
* Redirect information.

This direct feedback can reveal whether a destination is reachable and what it returns.

### 🖆 Basic SSRF Flow

```mermaid
flowchart TD
    A["User Supplies URL"] --> B["Application Fetches URL"]
    B --> C["Target Returns Response"]
    C --> D["Application Processes Response"]
    D --> E["Information Returned to User"]
```

# 🗁 Blind SSRF

Blind SSRF occurs when the application makes an unintended server-side request but does not directly return the response content to the attacker.

The attacker may only observe indirect evidence that the request occurred.

Possible indicators include:

* An external callback received by a controlled testing endpoint.
* Changes in application behavior.
* Delayed responses.
* Errors caused by downstream processing.
* Observable side effects in an authorized test environment.

### 🖆 Blind SSRF Flow

```mermaid
flowchart TD
    A["User Supplies URL"] --> B["Application Makes Request"]
    B --> C["Unintended Destination Receives Request"]
    C --> D["Application Does Not Return Response"]
    D --> E["Indirect Evidence May Be Observable"]
```

Blind SSRF can still be serious because the request itself may trigger an internal operation or reach a sensitive service.

# 🗁 SSRF and Internal Network Access

Application servers frequently communicate with internal services.

Examples include:

* Database administration interfaces.
* Internal REST APIs.
* Service discovery systems.
* Monitoring endpoints.
* Message brokers.
* Cache services.
* Container management interfaces.
* Cloud metadata services.

These services may rely on network isolation rather than strong authentication.

An SSRF vulnerability can undermine that isolation by using the application server as a network intermediary.

### 🖆 Network Trust Boundaries

```mermaid
flowchart TB
    subgraph External["External Network"]
        U["External User"]
        A["Attacker-Controlled Website"]
    end

    subgraph App["Application Network"]
        W["Web Application"]
        P["Internal API"]
        C["Cache Service"]
        M["Monitoring Service"]
    end

    subgraph Cloud["Cloud Infrastructure"]
        MD["Metadata Service"]
        DB["Managed Database"]
    end

    U --> W
    W --> P
    W --> C
    W --> M
    W --> MD
    W --> DB
    A -.->|"Manipulated URL"| W
```

The diagram illustrates why server-side URL retrieval must be restricted: the application may have access to resources that the external user cannot reach directly.

# 🗁 Cloud Metadata Services

Cloud environments may expose instance metadata services that provide information about the running compute instance.

Depending on the cloud platform and configuration, metadata services may expose:

* Instance identifiers.
* Network configuration.
* Instance attributes.
* Temporary credentials.
* Role or identity information.
* Configuration metadata.

If a vulnerable application can access a metadata service and expose its response, sensitive infrastructure information may be compromised.

### 🖆 Metadata Service Protection

Cloud providers offer different mechanisms for protecting metadata access.

Examples include:

* Requiring a metadata access token.
* Restricting metadata service access.
* Using workload identity mechanisms.
* Applying least-privilege permissions.
* Restricting application egress traffic.
* Avoiding unnecessary access to metadata endpoints.

For Amazon EC2, Instance Metadata Service Version 2 (IMDSv2) requires a token-based interaction and provides additional protection against certain SSRF scenarios.

However, IMDSv2 does not replace application-level SSRF prevention or network security controls.

# 🗁 SSRF vs CSRF

SSRF and CSRF are different vulnerabilities.

| Characteristic | SSRF | CSRF |
|---|---|---|
| Full Name | Server-Side Request Forgery | Cross-Site Request Forgery |
| Request Origin | Application server | Victim's browser |
| Main Target | Server-accessible resources | Authenticated user actions |
| Primary Weakness | Untrusted control over server-side destinations | Missing protection for authenticated state-changing requests |
| Typical Impact | Internal resource access | Unauthorized application actions |
| Main Defense | Destination validation and egress controls | CSRF tokens, SameSite cookies, origin validation |

The distinction is important: SSRF abuses the server's network access, while CSRF abuses the browser's authenticated request behavior.

# 🗁 URL Validation and SSRF Prevention

URL validation is one of the first defenses against SSRF.

However, checking only whether a URL is syntactically valid is insufficient.

A valid URL may still point to an unauthorized destination.

### 🖆 Use an Allowlist

Prefer an explicit allowlist of trusted destinations.

For example, an image import feature may only need to retrieve files from a known media service.

A strict policy should define:

* Allowed schemes.
* Allowed hostnames.
* Allowed ports.
* Allowed paths, where practical.
* Permitted response content types.
* Maximum response size.
* Connection and response timeouts.

### 🖆 Avoid Arbitrary URL Fetching

Instead of allowing users to provide any URL, consider accepting a resource identifier.

For example:

```json
{
  "imageId": "product-image-123"
}
```

The application resolves the identifier to a previously approved resource.

This reduces the amount of attacker-controlled destination information.

# 🗁 Secure URL Validation in Node.js

Node.js provides the WHATWG `URL` API for parsing and inspecting URLs.

Parsing is not the same as establishing that a destination is safe.

### 🖆 Example: Basic Allowlist Validation

```javascript
const allowedHosts = new Set([
  "images.example.com",
  "cdn.example.com"
]);

function validateRemoteUrl(input) {
  let url;

  try {
    url = new URL(input);
  } catch {
    throw new Error("Invalid URL");
  }

  if (url.protocol !== "https:") {
    throw new Error("Only HTTPS URLs are allowed");
  }

  if (!allowedHosts.has(url.hostname.toLowerCase())) {
    throw new Error("Destination is not allowed");
  }

  if (url.username || url.password) {
    throw new Error("URL credentials are not allowed");
  }

  if (url.port && url.port !== "443") {
    throw new Error("Port is not allowed");
  }

  return url;
}
```

This example demonstrates basic policy enforcement. It is not a complete SSRF defense by itself.

A secure implementation must also validate the actual resolved destination and control redirects and network connections.

### 🖆 Why Hostname Validation Alone Is Not Enough

A hostname can resolve to different IP addresses over time.

A hostname that initially resolves to a public address might later resolve to an internal address.

Other problems include:

* DNS rebinding.
* Multiple DNS records.
* IPv4 and IPv6 address handling.
* Redirects to unauthorized destinations.
* Alternative IP address representations.
* Proxy behavior.
* Changes in DNS resolution between validation and connection.

The destination used by the actual network connection must remain within the application's approved policy.

# 🗁 IP Address Restrictions

Applications that fetch remote URLs should prevent access to destinations that are not explicitly authorized.

Depending on the architecture, restricted destinations commonly include:

* Loopback addresses.
* Private IPv4 networks.
* IPv6 loopback addresses.
* IPv6 unique local addresses.
* Link-local addresses.
* Internal service ranges.
* Cloud metadata endpoints.
* Other organization-specific restricted networks.

Do not rely on a small collection of string comparisons.

Use a maintained IP address parsing library that correctly handles IPv4, IPv6, mapped addresses, and special-purpose address ranges.

### 🖆 Important Consideration

A public hostname may resolve to a private address.

Therefore, destination policy should be applied to the resolved IP address, not just the original hostname.

If a destination resolves to multiple addresses, evaluate all of them according to the security policy.

# 🗁 DNS Rebinding

DNS rebinding is a technique that can undermine naive hostname-based security checks.

An application may validate a hostname when it resolves to a public IP address.

Later, the hostname may resolve to a restricted internal address.

If the application performs a new DNS lookup when connecting, the actual destination may differ from the validated destination.

### 🖆 DNS Rebinding Flow

```mermaid
flowchart TD
    A["Application Receives Hostname"] --> B["Initial DNS Resolution"]
    B --> C["Public IP Address"]
    C --> D["Application Validates Hostname"]
    D --> E["Later DNS Resolution"]
    E --> F["Restricted Internal IP"]
    F --> G["Potential SSRF"]
```

### 🖆 Prevention

* Resolve hostnames using a controlled resolver.
* Validate every resolved address.
* Reject prohibited IP ranges.
* Bind the validated address to the actual connection where possible.
* Avoid independent validation and connection-time DNS lookups.
* Revalidate every redirect destination.
* Apply outbound network restrictions.

The goal is to ensure that the address validated by the application is the address actually contacted.

# 🗁 Redirect-Based SSRF

An application may validate the initial URL but follow an HTTP redirect to an unauthorized destination.

For example, an approved external service might respond with a redirect to another host.

If the HTTP client automatically follows redirects without revalidation, the application may contact a restricted destination.

### 🖆 Redirect Flow

```mermaid
flowchart TD
    A["Application Validates Initial URL"] --> B["Requests Approved Host"]
    B --> C["Host Returns Redirect"]
    C --> D["HTTP Client Follows Redirect"]
    D --> E["Unauthorized Destination"]
    E --> F["Potential SSRF"]
```

### 🖆 Prevention

* Disable automatic redirects where practical.
* If redirects are required, validate every redirect target.
* Limit the number of redirects.
* Restrict allowed redirect destinations.
* Reapply IP address restrictions after each resolution.
* Enforce connection and response timeouts.

Never assume that validating the first URL validates every subsequent destination.

# 🗁 Safe Server-Side HTTP Requests

A secure URL-fetching service should enforce several controls before and during network access.

### 🖆 Request Policy

* Accept only approved URL schemes.
* Restrict destination hostnames.
* Validate resolved IP addresses.
* Prevent access to internal networks.
* Revalidate redirect destinations.
* Disable unnecessary redirect behavior.
* Limit response sizes.
* Set connection and response timeouts.
* Restrict content types.
* Avoid returning raw internal error details.

### 🖆 Example: Controlled Fetching

The following is an illustrative example using Node.js `fetch` with redirects disabled.

```javascript
async function fetchRemoteResource(input) {
  const url = validateRemoteUrl(input);

  const response = await fetch(url, {
    method: "GET",
    redirect: "error",
    signal: AbortSignal.timeout(5000),
    headers: {
      Accept: "image/*"
    }
  });

  if (!response.ok) {
    throw new Error("Remote resource request failed");
  }

  const contentType = response.headers.get("content-type") ?? "";

  if (!contentType.startsWith("image/")) {
    throw new Error("Unsupported resource type");
  }

  return response;
}
```

This example provides basic URL, redirect, timeout, and content-type controls.

It is not production-complete SSRF protection because DNS resolution and connection binding must also be controlled, and response body size must be limited while reading the stream.

### 🖆 Response Size Limits

Do not blindly download an unlimited response body.

A remote server could return a very large file and exhaust application memory or storage.

Use a streaming response handler that:

1. Reads data incrementally.
2. Tracks the total number of bytes.
3. Stops when the configured maximum is exceeded.
4. Aborts the request.
5. Cleans up partial resources.

# 🗁 Network-Level SSRF Protection

Application-level validation should be combined with network-level restrictions.

This creates defense in depth.

### 🖆 Egress Filtering

Egress filtering controls which destinations an application server can contact.

For example, an image-processing service may only need access to a specific external media provider.

Its network policy should prevent access to unrelated internal services.

### 🖆 Network Segmentation

Separate application components according to their responsibilities and required access.

An image-fetching service should not automatically have unrestricted access to:

* Database administration networks.
* Container orchestration control planes.
* Internal monitoring systems.
* Cloud management interfaces.

### 🖆 Dedicated Fetching Service

A dedicated URL-fetching service can isolate remote retrieval from the main application.

Its permissions should be narrowly scoped.

```mermaid
flowchart TD
    A["Main Application"] --> B["URL Fetching Service"]
    B --> C["URL Policy Validation"]
    C --> D["DNS and IP Validation"]
    D --> E["Egress Firewall"]
    E --> F["Approved External Services"]

    E -.->|"Blocked"| G["Internal Networks"]
    E -.->|"Blocked"| H["Metadata Services"]
```

This design reduces the impact of a compromised URL-fetching feature.

# 🗁 SSRF Protection in Cloud Environments

Cloud environments require additional attention because application workloads may have access to infrastructure services.

### 🖆 Least-Privilege IAM

Grant each application workload only the permissions required for its function.

Avoid broad permissions that expose unnecessary infrastructure resources.

### 🖆 Metadata Service Protection

Where supported:

* Require stronger metadata access mechanisms.
* Restrict metadata access to trusted workloads.
* Avoid exposing metadata responses through application endpoints.
* Use short-lived workload credentials.
* Monitor unusual metadata access.

### 🖆 Private Network Restrictions

Apply security groups, network policies, firewall rules, and routing controls to prevent application workloads from reaching unnecessary internal destinations.

### 🖆 Service Identity

Prefer explicit service identity and authenticated service-to-service communication instead of relying only on network location as a trust mechanism.

# 🗁 SSRF in Common Application Architectures

### 🖆 Microservices

A service may be able to reach other internal services through service discovery or private network connectivity.

Untrusted URL fetching can therefore create a path into internal microservice infrastructure.

### 🖆 Kubernetes

A workload may have access to cluster networking, internal service addresses, or control-plane-related resources.

Use network policies and workload-level permissions to restrict unnecessary access.

### 🖆 Serverless Applications

Serverless functions may have network access determined by their execution environment and VPC configuration.

SSRF can abuse that access even when the application itself does not expose an internal network interface publicly.

### 🖆 Webhook Systems

Webhook systems intentionally make outbound requests to configured destinations.

They should enforce:

* Destination allowlists where possible.
* URL and DNS validation.
* Redirect restrictions.
* Egress filtering.
* Request timeouts.
* Response limits.
* Authentication and signing for webhook delivery.

# 🗁 SSRF Testing and Detection

SSRF testing should only be performed on systems you own or are authorized to assess.

Use controlled test endpoints and avoid accessing production metadata services or internal systems without explicit authorization.

### 🖆 Identify Potential Entry Points

Search the codebase for:

* `fetch()`
* `axios`
* `http.request()`
* `https.request()`
* URL import functions.
* Webhook delivery logic.
* Headless browser navigation.
* Image and document download utilities.

### 🖆 Review URL Handling

Inspect:

* URL parsing.
* Scheme validation.
* Hostname allowlists.
* DNS resolution.
* IP range checks.
* Redirect handling.
* Proxy configuration.
* Timeout settings.
* Response size restrictions.

### 🖆 Automated Security Testing

| Tool | Purpose |
|---|---|
| OWASP ZAP | Web application security testing |
| Burp Suite | Request inspection and SSRF testing |
| Semgrep | Static code analysis |
| CodeQL | Source-code security analysis |
| Controlled callback service | Detect blind outbound requests |
| Network firewall logs | Identify unexpected outbound connections |

### 🖆 SSRF Testing Workflow

```mermaid
flowchart TD
    A["Define Authorized Scope"] --> B["Identify URL-Based Features"]
    B --> C["Trace Server-Side Request Logic"]
    C --> D["Review Validation and DNS Handling"]
    D --> E["Review Redirect Behavior"]
    E --> F["Test With Controlled Destinations"]
    F --> G{"Unexpected Request Possible?"}
    G -->|Yes| H["Document SSRF Risk"]
    G -->|No| I["Record Test Results"]
    H --> J["Apply Application and Network Controls"]
    J --> K["Retest"]
```

# 🗁 Common SSRF Prevention Mistakes

### 🖆 Checking Only the URL Format

A syntactically valid URL can still point to a prohibited destination.

Validate the destination and network address, not just the URL structure.

### 🖆 Blocking Only One Internal Address

Internal services may be reachable through multiple IPv4 and IPv6 addresses.

Use comprehensive address classification and network-level controls.

### 🖆 Validating Only the Hostname

DNS resolution can change the destination.

Validate the resolved IP addresses and ensure the connection uses an approved address.

### 🖆 Allowing Automatic Redirects

Redirects may lead to unauthorized destinations.

Disable redirects or validate every redirect target.

### 🖆 Returning Internal Error Messages

Detailed network errors may disclose internal hostnames, IP addresses, service information, or infrastructure details.

Return generic external errors and keep diagnostic details in protected logs.

### 🖆 Relying Only on Application Validation

Application validation can contain implementation mistakes.

Combine it with firewall rules, network segmentation, and least-privilege service permissions.

### 🖆 Ignoring Blind SSRF

A request does not need to return its response body to create a security impact.

Monitor unexpected outbound connections and indirect request behavior.

# 🗁 Secure SSRF Architecture

A secure remote-resource retrieval architecture should validate the destination and enforce network restrictions before connecting.

```mermaid
flowchart TD
    A["User Request"] --> B["Backend Input Validation"]
    B --> C["URL Parsing"]
    C --> D["Scheme and Host Allowlist"]
    D --> E["Controlled DNS Resolution"]
    E --> F["Resolved IP Validation"]
    F --> G["Connection to Validated Address"]
    G --> H["Restricted Egress Network"]
    H --> I["Approved Remote Resource"]

    J["Redirect Validation"] -.-> G
    K["Timeout and Size Limits"] -.-> H
    L["Content-Type Validation"] -.-> I
    M["Security Logging"] -.-> B
```

The architecture should ensure that validation and the actual network connection cannot be separated by an uncontrolled DNS lookup or redirect.

# 🗁 SSRF Incident Response

If SSRF is discovered in a production application, investigate both the vulnerable feature and the infrastructure resources reachable from the affected workload.

### 🖆 Immediate Investigation

* Identify the vulnerable URL-processing feature.
* Determine which destinations were accessible.
* Review outbound network logs.
* Inspect application request logs.
* Identify unusual connections to internal services.
* Determine whether metadata or temporary credentials may have been exposed.
* Identify potentially affected cloud workloads.

### 🖆 Remediation

* Restrict accepted destinations.
* Validate DNS resolution and IP addresses.
* Disable or validate redirects.
* Enforce network egress restrictions.
* Remove unnecessary workload permissions.
* Restrict metadata service access.
* Add request timeouts and response limits.
* Review other URL-fetching features.

### 🖆 Recovery

* Deploy the corrected implementation.
* Rotate credentials if exposure is suspected.
* Revoke compromised temporary credentials where applicable.
* Review affected infrastructure resources.
* Monitor outbound traffic.
* Add regression tests.
* Document the incident and remediation.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a URL Preview Service

Create an Express.js endpoint that accepts a URL and retrieves basic page metadata.

Requirements:

* Accept only HTTPS URLs.
* Use an explicit hostname allowlist.
* Reject prohibited IP ranges.
* Validate DNS resolution.
* Prevent uncontrolled redirects.
* Set request timeouts.
* Limit response size.
* Restrict accepted content types.
* Return safe error messages.

### 🖆 Exercise: Implement SSRF URL Validation

Build a reusable URL validation module.

Requirements:

* Parse URLs using the standard URL API.
* Restrict schemes.
* Validate hostnames.
* Reject embedded credentials.
* Validate ports.
* Resolve DNS records.
* Inspect IPv4 and IPv6 addresses.
* Handle multiple DNS results.
* Prevent DNS rebinding between validation and connection.

### 🖆 Exercise: Implement Egress Restrictions

Deploy a test application in an isolated environment.

Requirements:

* Allow access to an approved external endpoint.
* Deny unnecessary internal destinations.
* Record denied connection attempts.
* Verify that application-level validation and network restrictions work together.

### 🖆 Exercise: Review a Webhook System

Build a webhook delivery service.

Requirements:

* Validate configured destinations.
* Restrict redirect behavior.
* Enforce timeouts.
* Limit response handling.
* Apply egress controls.
* Sign outgoing webhook payloads.
* Log delivery failures without exposing sensitive data.

# 🗁 Key Takeaways

* SSRF occurs when an attacker influences server-side network requests.
* URL imports, link previews, webhooks, and document processing are common entry points.
* Basic SSRF may expose the response, while blind SSRF may only produce indirect evidence.
* Internal services and cloud metadata endpoints can increase SSRF impact.
* URL syntax validation alone is insufficient.
* Validate schemes, hostnames, ports, DNS results, and IP addresses.
* Prevent DNS rebinding and redirect-based bypasses.
* Restrict outbound network access through egress filtering.
* Apply least-privilege permissions to application workloads.
* Use timeouts, response size limits, and content-type restrictions.
* Combine application-level and network-level protections.

# 🗁 Further Reading

* [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
* [OWASP Server-Side Request Forgery](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)
* [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
* [PortSwigger – Server-Side Request Forgery](https://portswigger.net/web-security/ssrf)
* [Node.js URL API](https://nodejs.org/api/url.html)
* [Node.js Fetch API](https://nodejs.org/api/globals.html#fetch)
* [AWS – Instance Metadata Service Version 2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
* [Google Cloud – Metadata Server](https://cloud.google.com/compute/docs/metadata/overview)
