# API Keys

API keys are credentials used by applications, services, and developers to identify or authenticate requests to an API. They are commonly used for third-party integrations, cloud services, payment gateways, mapping platforms, analytics systems, and internal service communication.

An API key usually consists of a generated string associated with an application, project, account, or service identity. The receiving API uses the key to identify the caller and may apply access policies, usage limits, billing rules, or permissions.

Although API keys are convenient, they are sensitive credentials when possession of the key grants access to protected resources. Exposed keys can enable unauthorized API consumption, data access, financial abuse, and service disruption.

This document explains API key architecture, secure generation, storage, transmission, authorization, rotation, monitoring, and practical implementation.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What API keys are and how they work.
* Different API key types and use cases.
* API key authentication architecture.
* Secure API key generation.
* API key storage and transmission.
* API key hashing and verification.
* Scope, permissions, and usage restrictions.
* API key rotation, expiration, and revocation.
* Rate limiting and abuse prevention.
* Secure API key implementation in Node.js and Express.
* Common API key vulnerabilities and security best practices.

# 🗁 What Is an API Key?

An API key is a credential issued to a client or application to identify itself when accessing an API.

Example:

```text
STRIPE_SECRET_KEY=your_stripe_secret_key
```

An API key may contain:

* A public or recognizable prefix.
* A random credential component.
* An environment identifier.
* Optional metadata or version information.

The exact format depends on the API provider.

A key is generally treated as a bearer credential when possession alone is sufficient to authenticate a request.

# 🗁 How API Key Authentication Works

A typical API key authentication process involves:

1. A client requests an API key.
2. The API provider generates a unique credential.
3. The credential is associated with an identity or application.
4. The client stores the key securely.
5. The client includes the key in an API request.
6. The server identifies and verifies the key.
7. The server checks its permissions and status.
8. The server applies rate limits and access policies.
9. The server processes or rejects the request.

```mermaid id="7a0r3j"
sequenceDiagram
    participant C as Client
    participant A as API Server
    participant D as Credential Database

    C->>A: API Request with Key
    A->>D: Find Key by Identifier
    D-->>A: Stored Credential Record
    A->>A: Verify Credential
    A->>A: Check Status and Permissions
    A->>A: Apply Rate Limits
    A-->>C: API Response
```

The server must verify the credential before granting access to protected resources.

# 🗁 API Key vs API Token vs Access Token

These terms are related but not interchangeable.

| Credential | Meaning | Common use |
|---|---|---|
| API key | Application or project credential | Identifying API clients |
| API token | General term for an API credential | API authentication |
| OAuth access token | Authorization credential issued through OAuth | Delegated resource access |
| JWT access token | Access token represented as a JWT | Distributed API authorization |
| Personal access token | User-associated API credential | Developer integrations |
| Service credential | Workload identity credential | Machine-to-machine access |

An API key is not automatically an OAuth token or JWT.

API keys generally do not provide delegated authorization semantics, user consent, or standardized OAuth scopes unless the provider implements additional mechanisms.

# 🗁 Common Types of API Keys

**Public API keys**

Public keys are designed to be used in client-side environments where users can inspect the credential.

Examples:

* Browser-based map integrations.
* Public analytics identifiers.
* Client-side service initialization.

A public key should have strict restrictions and must not grant privileged access.

**Secret API keys**

Secret API keys authenticate trusted server-side applications.

Examples:

* Payment-provider secret keys.
* Private cloud-service credentials.
* Backend integration keys.

These keys must never be embedded in browser-delivered JavaScript.

**Read-only API keys**

These keys allow retrieval of data without modification.

**Read-write API keys**

These keys allow reading and modifying resources.

**Restricted API keys**

These keys are limited by resource, operation, IP address, environment, or service.

**Personal access tokens**

These credentials are associated with a developer or user account and may provide access to APIs and repositories.

# 🗁 API Key Authentication Architecture

A production API key system should separate credential generation, storage, verification, authorization, and auditing.

```mermaid id="k7h0sy"
flowchart TD
    A[Client Application] --> B[API Gateway]
    B --> C[API Key Authentication]
    C --> D[Credential Lookup]
    D --> E[Key Verification]
    E --> F[Status and Expiration Check]
    F --> G[Permission Evaluation]
    G --> H[Rate Limiting]
    H --> I[Protected API]
    C --> J[Security Audit Logs]
    G --> J
    H --> J
```

An API gateway can enforce common authentication and rate-limiting rules before requests reach individual services.

# 🗁 Generate API Keys Securely

API keys should be generated using a cryptographically secure random-number generator.

Do not generate credentials using:

* Sequential numbers.
* Timestamps.
* Usernames.
* Predictable identifiers.
* Ordinary pseudorandom generators.
* Short or easily guessed strings.

Node.js provides the `crypto` module.

Example:

```typescript
import { randomBytes } from "node:crypto";

export function generateApiKey(): string {
  return randomBytes(32).toString("base64url");
}

const apiKey = generateApiKey();
```

This produces 32 random bytes, equivalent to 256 bits of entropy before encoding.

A generated key should be unique and unpredictable.

# 🗁 Use API Key Prefixes

A recognizable prefix can help identify the credential type and environment.

Examples:

```text
ak_live_...
ak_test_...
ak_readonly_...
```

Prefixes are useful for:

* Identifying production and test credentials.
* Detecting credential types.
* Supporting secret-scanning tools.
* Improving operational troubleshooting.
* Locating credentials in storage.

A prefix is not a security mechanism by itself. The secret portion must still contain sufficient randomness.

# 🗁 Store API Keys Securely

Avoid storing raw API keys in databases when the application only needs to verify them.

A common approach is to store a cryptographic hash of each key.

For example:

```typescript
import {
  createHash,
  randomBytes,
} from "node:crypto";

function generateApiKey(): string {
  return `ak_live_${randomBytes(32).toString("base64url")}`;
}

function hashApiKey(key: string): string {
  return createHash("sha256")
    .update(key, "utf8")
    .digest("hex");
}
```

When a client submits a key, the server hashes the submitted value and compares it with the stored hash.

Because a properly generated API key has high entropy, a cryptographic hash such as SHA-256 is generally suitable for verification. Password-specific algorithms such as Argon2 are designed for low-entropy human passwords and have different performance characteristics.

# 🗁 Design an API Key Database Schema

A practical API key table might contain:

| Column | Type | Purpose |
|---|---|---|
| `id` | UUID | Internal record identifier |
| `name` | VARCHAR | Human-readable key name |
| `prefix` | VARCHAR | Lookup identifier |
| `key_hash` | VARCHAR | Cryptographic hash |
| `owner_id` | UUID | User or application owner |
| `scopes` | JSONB | Allowed permissions |
| `status` | VARCHAR | Active, revoked, or disabled |
| `expires_at` | TIMESTAMP | Expiration time |
| `last_used_at` | TIMESTAMP | Last successful use |
| `created_at` | TIMESTAMP | Creation timestamp |
| `revoked_at` | TIMESTAMP | Revocation timestamp |

Example PostgreSQL table:

```sql
CREATE TABLE api_keys (
    id UUID PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    prefix VARCHAR(32) NOT NULL UNIQUE,
    key_hash CHAR(64) NOT NULL UNIQUE,
    owner_id UUID NOT NULL,
    scopes JSONB NOT NULL DEFAULT '[]',
    status VARCHAR(20) NOT NULL DEFAULT 'active',
    expires_at TIMESTAMPTZ,
    last_used_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at TIMESTAMPTZ,

    CONSTRAINT api_keys_status_check
        CHECK (
            status IN (
                'active',
                'revoked',
                'disabled'
            )
        )
);
```

Use appropriate foreign keys and indexes based on the application's ownership model and query patterns.

# 🗁 Verify API Keys Securely

A verification process should:

1. Validate the request format.
2. Extract the submitted credential.
3. Identify the corresponding key record.
4. Compute the submitted key's hash.
5. Compare the hash with the stored hash.
6. Check the key's status.
7. Check expiration.
8. Evaluate permissions.
9. Apply rate limits.
10. Record relevant security events.

Example:

```typescript
import { createHash } from "node:crypto";

function hashApiKey(key: string): string {
  return createHash("sha256")
    .update(key, "utf8")
    .digest("hex");
}

function verifyApiKey(
  submittedKey: string,
  storedHash: string
): boolean {
  return hashApiKey(submittedKey) === storedHash;
}
```

For a higher-assurance implementation, use constant-time comparison of fixed-length hash values.

```typescript
import {
  createHash,
  timingSafeEqual,
} from "node:crypto";

function verifyApiKey(
  submittedKey: string,
  storedHash: string
): boolean {
  const submittedHash = createHash("sha256")
    .update(submittedKey, "utf8")
    .digest();

  const expectedHash = Buffer.from(
    storedHash,
    "hex"
  );

  if (expectedHash.length !== submittedHash.length) {
    return false;
  }

  return timingSafeEqual(
    submittedHash,
    expectedHash
  );
}
```

The stored hash must be validated as a correctly encoded fixed-length value before comparison.

# 🗁 Use a Separate Lookup Identifier

Hashing the complete API key means the server cannot directly search for a record using its hash unless it hashes the submitted key first.

A recognizable prefix or separate public identifier simplifies lookup.

Example credential:

```text
ak_live_7f3d91a2.X7bV9pQm2NwK4cR8sT1uY6aZ
```

The components are:

* `ak_live`: Credential type and environment.
* `7f3d91a2`: Public lookup identifier.
* Remaining value: Secret random component.

The server can:

1. Extract the public identifier.
2. Retrieve the matching record.
3. Hash the complete submitted credential.
4. Compare it with the stored hash.
5. Validate the credential's status and permissions.

The public identifier does not need to be secret.

# 🗁 Transmit API Keys Securely

Always use HTTPS when sending API keys.

A common approach is a dedicated request header:

```http
GET /v1/products HTTP/1.1
Host: api.example.com
Authorization: Bearer ak_live_example_secret
```

Another possible approach is a provider-specific header:

```http
GET /v1/products HTTP/1.1
Host: api.example.com
X-API-Key: ak_live_example_secret
```

Prefer a documented authentication scheme and avoid sending credentials through multiple competing mechanisms.

Never place secret API keys in URL query parameters.

URLs can be exposed through:

* Browser history.
* Reverse-proxy logs.
* Web server access logs.
* Analytics systems.
* Monitoring platforms.
* Referrer information.

# 🗁 Apply Least Privilege

An API key should grant only the permissions required by its intended purpose.

For example:

| API key | Permissions |
|---|---|
| Reporting integration | `reports:read` |
| Inventory synchronization | `inventory:read`, `inventory:write` |
| Billing integration | `invoices:read`, `payments:create` |
| Monitoring service | `metrics:read` |
| Administrative integration | Explicitly approved administrative operations |

Avoid creating unrestricted keys for ordinary integrations.

A compromised read-only key should not be capable of deleting resources or modifying account settings.

# 🗁 Restrict API Keys by Context

Additional restrictions can reduce the impact of stolen credentials.

Common restrictions include:

**IP allowlisting**

Allow requests only from approved source addresses.

**Environment restrictions**

Separate test and production credentials.

**Resource restrictions**

Restrict access to specific API resources.

**Operation restrictions**

Limit permitted HTTP methods or operations.

**Expiration**

Require credentials to expire after a defined period.

**Usage limits**

Limit request frequency or consumption.

**Owner restrictions**

Associate credentials with a specific user, service, or application.

These controls should be enforced by trusted server-side infrastructure.

# 🗁 Implement API Key Authentication in Express

A middleware can authenticate requests using an API key.

The following example assumes:

* API keys are stored as SHA-256 hashes.
* A public prefix identifies the database record.
* A database repository performs the credential lookup.
* The repository returns the stored hash, status, expiration, and scopes.

```typescript
// middleware/apiKeyAuth.ts

import type {
  Request,
  Response,
  NextFunction,
} from "express";

import {
  createHash,
  timingSafeEqual,
} from "node:crypto";

interface ApiKeyRecord {
  id: string;
  keyHash: string;
  status: string;
  expiresAt: Date | null;
  scopes: string[];
}

interface ApiKeyRepository {
  findByPrefix(
    prefix: string
  ): Promise<ApiKeyRecord | null>;
}

export function createApiKeyAuth(
  repository: ApiKeyRepository
) {
  return async function apiKeyAuth(
    req: Request,
    res: Response,
    next: NextFunction
  ): Promise<void> {
    const submittedKey =
      req.header("X-API-Key");

    if (!submittedKey) {
      res.status(401).json({
        error: "unauthorized",
      });
      return;
    }

    const [prefix, secret] =
      submittedKey.split(".");

    if (
      !prefix ||
      !secret ||
      submittedKey.split(".").length !== 2
    ) {
      res.status(401).json({
        error: "invalid_api_key",
      });
      return;
    }

    try {
      const record =
        await repository.findByPrefix(prefix);

      if (!record || record.status !== "active") {
        res.status(401).json({
          error: "invalid_api_key",
        });
        return;
      }

      if (
        record.expiresAt &&
        record.expiresAt.getTime() <= Date.now()
      ) {
        res.status(401).json({
          error: "expired_api_key",
        });
        return;
      }

      const submittedHash = createHash("sha256")
        .update(submittedKey, "utf8")
        .digest();

      const expectedHash = Buffer.from(
        record.keyHash,
        "hex"
      );

      if (
        expectedHash.length !== submittedHash.length ||
        !timingSafeEqual(
          submittedHash,
          expectedHash
        )
      ) {
        res.status(401).json({
          error: "invalid_api_key",
        });
        return;
      }

      res.locals.apiKey = {
        id: record.id,
        scopes: record.scopes,
      };

      next();
    } catch {
      res.status(503).json({
        error: "authentication_unavailable",
      });
    }
  };
}
```

In a real implementation, validate the prefix and secret formats before database access, and ensure the generated credential format is consistent with the parser.

Also consider normalizing externally visible error responses to reduce credential-enumeration signals.

# 🗁 Implement Scope-Based API Key Authorization

Authentication establishes which API key is being used. Authorization determines which operations it can perform.

Example middleware:

```typescript
import type {
  Request,
  Response,
  NextFunction,
} from "express";

interface ApiKeyContext {
  id: string;
  scopes: string[];
}

export function requireApiKeyScope(
  requiredScope: string
) {
  return (
    req: Request,
    res: Response,
    next: NextFunction
  ): void => {
    const apiKey = res.locals.apiKey as
      | ApiKeyContext
      | undefined;

    if (!apiKey) {
      res.status(401).json({
        error: "unauthorized",
      });
      return;
    }

    if (
      !apiKey.scopes.includes(requiredScope)
    ) {
      res.status(403).json({
        error: "insufficient_permissions",
      });
      return;
    }

    next();
  };
}
```

Use the middleware on protected routes:

```typescript
app.get(
  "/api/reports",
  apiKeyAuth,
  requireApiKeyScope("reports:read"),
  getReports
);
```

Resource ownership and tenant boundaries must still be enforced independently.

# 🗁 Apply Rate Limiting

API keys can be abused to generate excessive traffic or consume paid resources.

Rate limiting helps control request volume.

Common strategies include:

* Requests per minute.
* Requests per hour.
* Daily request quotas.
* Concurrent request limits.
* Resource-specific limits.
* Cost-based usage limits.

Example using `express-rate-limit`:

```bash
npm install express-rate-limit
```

```typescript
import rateLimit from "express-rate-limit";

const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.use("/api", apiLimiter);
```

A production API should generally use a distributed rate-limiting store when multiple application instances share the same quotas.

Consider limiting by API key identity rather than relying exclusively on source IP addresses.

# 🗁 Rotate API Keys

API keys should be rotated according to their sensitivity, usage, and organizational policy.

A safe rotation process:

```mermaid id="s5d4kn"
flowchart TD
    A[Generate New API Key] --> B[Store New Key Securely]
    B --> C[Deliver to Authorized Client]
    C --> D[Client Starts Using New Key]
    D --> E[Verify Successful Requests]
    E --> F[Revoke Old Key]
    F --> G[Audit Rotation]
```

Where possible, support overlapping credentials during migration.

For example:

1. Generate a replacement key.
2. Keep the old key temporarily active.
3. Deliver the replacement securely.
4. Confirm successful use of the new key.
5. Revoke the old key.
6. Record the rotation event.

If a key is suspected to be compromised, revoke it immediately rather than waiting for a normal rotation window.

# 🗁 Expiration and Revocation

Every API key should have a defined lifecycle.

A key may become invalid because:

* It expires.
* Its owner revokes it.
* The associated application is decommissioned.
* The account is suspended.
* The credential is compromised.
* Its permissions are withdrawn.

A revocation process should invalidate the credential at the authoritative verification layer.

Deleting the key from a developer's local environment does not revoke the server-side credential.

# 🗁 Public API Keys in Browser Applications

Some API providers intentionally support public client-side keys.

Examples include browser mapping services and public analytics integrations.

These keys must be restricted to the intended use case.

Recommended controls:

* Restrict allowed domains or origins where supported.
* Restrict API products and operations.
* Apply usage quotas.
* Monitor unexpected consumption.
* Use separate keys for separate applications.
* Never attach privileged backend permissions.
* Rotate exposed keys when necessary.

A browser-exposed key must be considered public, regardless of whether its name contains `SECRET`, `PRIVATE`, or another misleading label.

# 🗁 API Key Security in Microservices

Microservice architectures often require service-to-service authentication.

Avoid sharing one universal API key across every service.

Instead, use individual service identities and credentials.

```mermaid id="f3x1pa"
flowchart TD
    A[API Gateway] --> B[Inventory Service]
    A --> C[Billing Service]
    A --> D[Notification Service]

    B --> E[Inventory Credential]
    C --> F[Billing Credential]
    D --> G[Notification Credential]

    E --> H[Secrets Manager]
    F --> H
    G --> H
```

Where possible, prefer workload identity and short-lived credentials over long-lived shared API keys.

For higher-security service communication, consider mutual TLS or an OAuth 2.0 client-credentials architecture.

# 🗁 API Key Auditing and Monitoring

Track API key usage without logging the credential itself.

Useful audit fields include:

| Field | Purpose |
|---|---|
| API key ID | Identify the credential |
| Owner ID | Identify the responsible user or service |
| Timestamp | Record request time |
| Source IP | Investigate request origin |
| Endpoint | Identify accessed resource |
| HTTP method | Identify operation |
| Response status | Track request outcome |
| Request count | Measure consumption |
| User agent | Support operational investigation |

Monitor:

* Unexpected geographic usage.
* Sudden increases in request volume.
* Repeated invalid-key requests.
* Access to unusual endpoints.
* Expired credentials still being used.
* Requests outside approved IP ranges.
* Unusual usage outside normal operating periods.

Never log the complete API key in application logs or analytics systems.

# 🗁 Common API Key Vulnerabilities

| Vulnerability | Impact | Mitigation |
|---|---|---|
| Hardcoded API keys | Source-code exposure | Use a secrets manager |
| Public frontend exposure | Unauthorized API consumption | Restrict public keys and keep privileged keys server-side |
| Weak key generation | Credential guessing | Use cryptographically secure randomness |
| Raw key storage | Database compromise exposes credentials | Store hashes |
| Missing authorization checks | Excessive access | Apply least privilege and scopes |
| Missing rate limits | Resource abuse | Enforce quotas |
| No expiration | Long-term credential exposure | Define credential lifetimes |
| No revocation | Compromised keys remain active | Implement centralized revocation |
| URL-based key transmission | Log and history exposure | Use secure request headers |
| Shared keys across services | Poor isolation | Use unique service credentials |

# 🗁 API Key Management Checklist

**Generation and storage**

* [ ] Generate keys with a cryptographically secure random generator.
* [ ] Use sufficiently long random credentials.
* [ ] Use recognizable non-secret prefixes where useful.
* [ ] Store hashes instead of raw keys when verification is sufficient.
* [ ] Display newly generated secret keys only through an authorized delivery process.
* [ ] Never commit production keys to source control.

**Authentication and authorization**

* [ ] Require HTTPS.
* [ ] Use a documented authentication header.
* [ ] Verify keys against authoritative records.
* [ ] Check expiration and revocation status.
* [ ] Apply least-privilege permissions.
* [ ] Enforce resource ownership and tenant isolation.
* [ ] Apply rate limits and quotas.

**Lifecycle and monitoring**

* [ ] Assign an owner to every key.
* [ ] Separate test and production keys.
* [ ] Support rotation.
* [ ] Implement immediate revocation.
* [ ] Monitor usage and suspicious activity.
* [ ] Avoid logging complete credentials.
* [ ] Remove unused keys.
* [ ] Audit administrative changes.

# 🗁 Summary

API keys provide a simple way to identify and authenticate applications accessing APIs.

However, their security depends on how they are generated, stored, transmitted, verified, authorized, rotated, and monitored.

A secure API key implementation should use cryptographically strong credentials, hashed storage, HTTPS, least-privilege permissions, rate limiting, centralized revocation, and comprehensive auditing.

For systems requiring delegated user authorization, advanced identity federation, or short-lived credentials, OAuth 2.0 and workload identity mechanisms may be more appropriate than static API keys.

# 🗁 References

* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [OWASP API Security Top 10](https://owasp.org/API-Security/)
* [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
* [Node.js Crypto Documentation](https://nodejs.org/api/crypto.html)
* [Express Rate Limit Documentation](https://express-rate-limit.mintlify.app/)
* [RFC 6749 — OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [NIST SP 800-57 — Recommendation for Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
