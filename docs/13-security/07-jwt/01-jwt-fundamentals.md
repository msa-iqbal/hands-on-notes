# JWT Fundamentals

JWT (JSON Web Token) is an open standard defined by RFC 7519 for representing claims between two parties in a compact, URL-safe format.

A JWT can carry information about a user, application, service, or another entity. Its contents can be protected using digital signatures, message authentication codes, or encryption, depending on the JWT format.

JWT is commonly used in authentication systems, API authorization, distributed applications, and identity-management architectures.

# 🗁 What Is JWT?

A JWT is a structured token containing claims represented in JSON.

A typical signed JWT looks like this:

```text
xxxxx.yyyyy.zzzzz
```

It consists of three Base64URL-encoded parts:

1. Header
2. Payload
3. Signature

The three parts are separated by periods (`.`).

A JWT can communicate claims such as:

* Who issued the token.
* Who the token represents.
* Which application or service should receive it.
* When the token expires.
* Which permissions are associated with it.

Example decoded header:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Example decoded payload:

```json
{
  "sub": "user-123",
  "name": "Muhammad",
  "role": "admin",
  "iat": 1796200000,
  "exp": 1796203600
}
```

These examples illustrate the format. Real tokens should contain only claims needed by the application and must be validated before use.

# 🗁 Why JWT Is Used

JWT is useful when applications need a portable representation of claims that can be validated by another component.

Common benefits include:

* Compact representation of claims.
* Standardized token format.
* URL-safe serialization.
* Cryptographic integrity protection through JWS.
* Confidentiality protection through JWE.
* Support for distributed verification.
* Interoperability across programming languages and platforms.
* Compatibility with OAuth 2.0 and OpenID Connect architectures.

JWT can reduce the need for repeated session lookups when using self-contained signed tokens, but it does not eliminate every server-side state requirement.

# 🗁 JWT Characteristics

**Compact**

JWT uses a compact serialized representation that is convenient for HTTP headers and other protocol messages.

**URL-Safe**

JWT uses Base64URL encoding, making its compact representation suitable for transmission in many web contexts.

**Claims-Based**

JWT carries claims represented as JSON values.

**Cryptographically Protectable**

JWT can use JWS for integrity and authenticity or JWE for confidentiality.

**Self-Contained**

A signed JWT can carry the information needed for local validation without requiring a database lookup for every request, provided the application trusts the issuer and has the necessary verification keys.

**Time-Bound**

JWT commonly includes time-related claims such as `iat`, `nbf`, and `exp`.

# 🗁 JWT Is a Token Format, Not an Authentication Protocol

JWT does not define a complete login or authentication process.

It defines how claims can be represented and serialized.

An application still needs to establish:

* How users authenticate.
* Who is permitted to issue tokens.
* How tokens are delivered to clients.
* How tokens are validated.
* How permissions are enforced.
* How tokens are expired, revoked, or replaced.

OAuth 2.0 and OpenID Connect provide broader protocol frameworks that can use JWT.

# 🗁 JWT and Its Related Standards

| Standard | Description |
|---|---|
| RFC 7519 | Defines JWT |
| RFC 7515 | Defines JSON Web Signature (JWS) |
| RFC 7516 | Defines JSON Web Encryption (JWE) |
| RFC 7517 | Defines JSON Web Key (JWK) |
| RFC 7518 | Defines JSON Web Algorithms (JWA) |
| RFC 8725 | Provides JWT Best Current Practices |
| RFC 9068 | Defines a JWT profile for OAuth 2.0 access tokens |

Understanding these standards helps distinguish the token format from the cryptographic mechanisms used to protect it.

# 🗁 JWT vs Traditional Server-Side Sessions

Traditional session authentication stores session information on the server and gives the client a session identifier.

JWT-based authentication can carry claims directly inside a signed token.

| Characteristic | JWT | Traditional session |
|---|---|---|
| Client identifier | JWT | Session ID |
| Authentication state | May be represented by token claims | Usually stored server-side |
| Validation | Cryptographic verification or introspection | Session lookup |
| Server-side storage | Not always required | Usually required |
| Revocation | Requires an explicit strategy | Usually straightforward |
| Distributed systems | Can simplify local verification | Requires shared session infrastructure |
| Payload visibility | Signed JWT payload is readable | Session data remains server-side |
| Authorization | Claims plus application checks | Session data plus application checks |

JWT is not inherently more secure or faster than session-based authentication. The appropriate design depends on application requirements, threat models, and operational constraints.

# 🗁 JWT Architecture

A typical JWT-based authentication architecture contains an identity or authentication service and one or more resource servers.

```mermaid
flowchart TD
    U[User] --> C[Client Application]
    C -->|Authentication Request| AS[Authentication Server]
    AS -->|Validate Credentials| DB[(User Database)]
    DB --> AS
    AS -->|Issue JWT| C
    C -->|Bearer Token| API[API Gateway]
    API -->|Forward Token| RS[Resource Server]
    RS -->|Validate Signature and Claims| V[JWT Validator]
    V -->|Valid| AUTH[Authorization Checks]
    V -->|Invalid| REJECT[Reject Request]
    AUTH -->|Allowed| DATA[(Protected Resources)]
    AUTH -->|Denied| FORBIDDEN[403 Forbidden]
```

The authentication server issues the token. The resource server validates it and applies its own authorization rules.

A resource server must not trust a token merely because it was received from a known client.

# 🗁 JWT and Stateless Authentication

A self-contained JWT can allow a resource server to validate claims locally using a trusted verification key.

For example, a resource server may validate:

* Signature.
* Issuer.
* Audience.
* Expiration.
* Not-before time.
* Required scopes.
* Application-specific claims.

This can reduce the need for a central session lookup on every request.

However, stateless validation introduces trade-offs.

**Advantages:**

* Reduced dependency on centralized session storage.
* Efficient local token validation.
* Easier distribution of verification across services.
* Useful for independently deployed resource servers.

**Limitations:**

* Immediate revocation is more difficult.
* Stolen tokens remain usable until they expire or are otherwise invalidated.
* Key rotation requires coordination.
* Claim changes are not automatically reflected in already issued tokens.
* Token size can increase with additional claims.

For applications requiring immediate revocation or frequently changing authorization state, consider opaque tokens with introspection, short-lived JWTs, or additional server-side controls.

# 🗁 Signed JWT vs Encrypted JWT

JWT supports different protection mechanisms.

**Signed JWT**

A signed JWT uses JWS to provide integrity protection and issuer authentication when the signature is validated against a trusted key.

Its payload is readable by anyone who obtains the token.

**Encrypted JWT**

An encrypted JWT uses JWE to protect confidentiality. Only an authorized recipient with the required decryption capability can access the protected contents.

| Feature | Signed JWT (JWS) | Encrypted JWT (JWE) |
|---|---|---|
| Integrity protection | Yes | Yes |
| Confidentiality | No | Yes |
| Payload visibility | Readable | Encrypted |
| Primary purpose | Integrity and authenticity | Confidentiality and integrity |
| Common use | API access tokens and ID tokens | Sensitive claims requiring encryption |

Some systems use nested JWTs, combining signing and encryption.

# 🗁 JWT Authentication Flow

A simplified login and API-request lifecycle:

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant AS as Authentication Server
    participant API as Resource Server

    U->>C: Enter Credentials
    C->>AS: Submit Authentication Request
    AS->>AS: Validate Credentials
    AS->>C: Issue Signed JWT
    C->>C: Store Token Securely
    C->>API: Request + Authorization Bearer Token
    API->>API: Verify Signature and Claims
    API->>API: Check Permissions
    API->>C: Protected Resource or Error
```

This is a simplified architecture. In an OAuth 2.0 or OIDC deployment, token issuance and validation follow the relevant protocol specifications.

# 🗁 Common JWT Use Cases

**Authentication**

An application can use a JWT to represent an authenticated identity after a trusted authentication process.

**API Authorization**

A resource server can use validated token claims and scopes as inputs to authorization decisions.

**Microservice Communication**

Services can exchange signed claims to establish service identity and permitted operations.

**Single Sign-On**

An OpenID Connect identity provider can issue ID tokens that participating clients validate.

**Machine-to-Machine Communication**

Services can use JWT-based client assertions or JWT access tokens when supported by the authorization server.

# 🗁 Important JWT Security Principles

* Never trust a JWT without validating it.
* Never assume that Base64URL encoding provides encryption.
* Never accept an unexpected signing algorithm.
* Validate issuer and audience.
* Check expiration and other applicable time claims.
* Use trusted keys from the expected issuer.
* Keep tokens out of URLs and application logs.
* Avoid storing long-lived tokens in insecure browser storage.
* Use short-lived access tokens where appropriate.
* Enforce authorization independently of token validity.
* Use maintained JWT libraries rather than writing cryptographic code manually.

# 🗁 Key Takeaways

* JWT is a standardized, compact format for representing claims.
* A typical signed JWT contains a header, payload, and signature.
* JWT does not automatically encrypt its payload.
* JWS provides signature-based integrity protection; JWE provides encryption.
* JWT is a token format, not a complete authentication protocol.
* OAuth 2.0 and OpenID Connect can use JWT in their architectures.
* JWT can support distributed validation, but revocation and authorization still require careful design.
* A valid token does not automatically grant permission to perform every operation.
