# JWT Claims

JWT claims are statements represented as name-value pairs inside a JSON Web Token payload.

They communicate information about a subject, the token issuer, the intended recipient, token validity, or application-specific attributes.

Claims are a fundamental part of JWT because they define what information a token carries and how a receiving application should interpret it.

# 🗁 What Is a JWT Claim?

A claim is a piece of information associated with a JWT.

For example:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "role": "admin",
  "iat": 1796200000,
  "exp": 1796203600
}
```

This payload contains several claims:

* `iss`: Identifies the token issuer.
* `sub`: Identifies the token subject.
* `aud`: Identifies the intended recipient.
* `role`: Represents an application-specific role.
* `iat`: Indicates when the token was issued.
* `exp`: Indicates when the token expires.

A claim does not become trustworthy merely because it appears in a JWT. The receiving application must validate the token and its claims before relying on them.

# 🗁 JWT Claim Categories

JWT claims are commonly divided into three categories:

1. Registered Claims
2. Public Claims
3. Private Claims

```mermaid
flowchart TD
    A[JWT Payload Claims] --> B[Registered Claims]
    A --> C[Public Claims]
    A --> D[Private Claims]

    B --> B1[Standard Registered Names]
    C --> C1[Collision-Resistant Names]
    D --> D1[Application-Specific Names]
```

# 🗁 Registered Claims

Registered claims are standardized claim names defined by RFC 7519.

They provide commonly understood information about a token.

The registered claims are:

| Claim | Full Name | Purpose |
|---|---|---|
| `iss` | Issuer | Identifies the entity that issued the token |
| `sub` | Subject | Identifies the principal represented by the token |
| `aud` | Audience | Identifies the intended recipient |
| `exp` | Expiration Time | Specifies when the token must no longer be accepted |
| `nbf` | Not Before | Specifies when the token may begin to be accepted |
| `iat` | Issued At | Indicates when the token was issued |
| `jti` | JWT ID | Provides a unique identifier for the token |

These claims are optional in the general JWT specification. Their requirements depend on the protocol, token profile, and application.

# 🗁 Issuer (`iss`)

The `iss` claim identifies the principal that issued the JWT.

Example:

```json
{
  "iss": "https://auth.example.com"
}
```

The resource server should validate the issuer against a trusted, configured issuer identifier.

Security considerations:

* Trust only explicitly configured issuers.
* Use the expected issuer for the relevant application or tenant.
* Reject unexpected issuer values.
* Do not trust an issuer simply because its value appears in a token.
* Use the issuer's trusted metadata and key-distribution mechanism.

# 🗁 Subject (`sub`)

The `sub` claim identifies the principal that is the subject of the JWT.

Example:

```json
{
  "sub": "user-123"
}
```

The subject may represent:

* A human user.
* A service account.
* A machine identity.
* Another entity defined by the token profile.

The meaning of `sub` depends on the issuer and its identity model.

Security considerations:

* Treat subject identifiers as identifiers, not proof of authentication by themselves.
* Validate the token issuer before trusting the subject.
* Do not assume subject identifiers are globally unique across different issuers.
* Avoid using mutable attributes such as email addresses as permanent identity keys when stable subject identifiers are available.

# 🗁 Audience (`aud`)

The `aud` claim identifies the intended recipients of the JWT.

Example:

```json
{
  "aud": "https://api.example.com"
}
```

A JWT can contain one audience or multiple audiences.

Example with multiple audiences:

```json
{
  "aud": [
    "https://api.example.com",
    "https://reports.example.com"
  ]
}
```

The resource server must verify that its own expected identifier is included in the audience.

Audience validation prevents a token issued for one service from being accepted by an unrelated service.

For example:

* An API access token intended for `orders-api` should not automatically be accepted by `payments-api`.
* An ID token intended for a web client should not be treated as an API access token.

# 🗁 Expiration Time (`exp`)

The `exp` claim specifies the time after which a JWT must no longer be accepted.

Example:

```json
{
  "exp": 1796203600
}
```

JWT NumericDate values represent the number of seconds since the Unix epoch.

The resource server must reject an expired token, allowing only a small, explicitly configured clock-skew tolerance where necessary.

Security considerations:

* Use appropriate token lifetimes.
* Synchronize server clocks.
* Avoid excessive clock-skew allowances.
* Reject tokens after expiration.
* Do not assume expiration alone provides immediate revocation.

# 🗁 Not Before (`nbf`)

The `nbf` claim specifies the earliest time at which a JWT may be accepted.

Example:

```json
{
  "nbf": 1796200000
}
```

A token with a future `nbf` value must not be accepted before that time.

This claim is useful when tokens should become valid at a particular point in time.

# 🗁 Issued At (`iat`)

The `iat` claim indicates when the JWT was issued.

Example:

```json
{
  "iat": 1796200000
}
```

It can help applications determine:

* Token age.
* Whether a token was issued before a security event.
* Whether a token exceeds an application-defined maximum age.

`iat` does not independently prove that a token is valid or that its issuer is trusted.

# 🗁 JWT ID (`jti`)

The `jti` claim provides a unique identifier for a JWT.

Example:

```json
{
  "jti": "a4f9c3e8-7b21-4d62-9f10-82d1a5c7b901"
}
```

It can support:

* Token revocation lists.
* Replay detection.
* Audit correlation.
* Token tracking.
* Security incident investigation.

A `jti` value does not automatically prevent replay. The application must maintain and enforce the necessary state.

For example, a system may maintain a denylist of revoked token identifiers until their corresponding tokens expire.

# 🗁 Public Claims

Public claims are claims with names designed to avoid collisions.

They can use names registered in the IANA JWT Claims Registry or collision-resistant names, such as URI-based identifiers controlled by the defining organization.

Example:

```json
{
  "https://example.com/claims/department": "engineering",
  "https://example.com/claims/employee_id": "EMP-1024"
}
```

Public claims are useful when multiple applications or organizations need to exchange JWTs without ambiguity about claim meanings.

# 🗁 Private Claims

Private claims are custom claim names agreed upon by the parties exchanging the JWT.

Example:

```json
{
  "role": "admin",
  "department": "engineering",
  "account_status": "active"
}
```

Private claims are useful for application-specific information.

However, names such as `role`, `department`, and `permissions` may conflict with claims defined by other systems.

Use collision-resistant names when interoperability is important.

# 🗁 Custom Claims Design

Custom claims should have clear semantics and stable definitions.

For example:

```json
{
  "sub": "user-123",
  "https://example.com/claims/roles": [
    "editor",
    "reviewer"
  ],
  "https://example.com/claims/tenant_id": "tenant-456"
}
```

Recommended practices:

* Use consistent naming conventions.
* Document the meaning and data type of each claim.
* Avoid ambiguous names.
* Avoid placing unnecessary personal information in tokens.
* Keep token payloads compact.
* Do not put confidential information in ordinary signed JWTs.
* Treat all claims as untrusted until the token has been validated.

# 🗁 Time-Based Claims and Token Validity

The `iat`, `nbf`, and `exp` claims work together to describe the token's time boundaries.

```mermaid
flowchart LR
    A[Issued At: iat] --> B[Not Before: nbf]
    B --> C[Valid Period]
    C --> D[Expiration: exp]
    D --> E[Token Rejected]
```

Consider this example:

```json
{
  "iat": 1796200000,
  "nbf": 1796200000,
  "exp": 1796203600
}
```

The token is issued and becomes valid at the same time. It expires one hour later.

An application must validate the relevant time claims according to its token profile and clock-skew policy.

# 🗁 JWT Claims Validation

A resource server must validate claims after cryptographic verification.

A typical validation process includes:

1. Verify the token signature or use the configured opaque-token validation mechanism.
2. Validate the expected issuer.
3. Validate the intended audience.
4. Check the expiration time.
5. Check the not-before time when present.
6. Validate required claims for the token profile.
7. Enforce token type and algorithm requirements.
8. Evaluate scopes, roles, and application-specific authorization rules.

```mermaid
flowchart TD
    A[Receive JWT] --> B[Verify Cryptographic Protection]
    B -->|Invalid| X[Reject Token]
    B -->|Valid| C[Validate Issuer]
    C -->|Invalid| X
    C -->|Valid| D[Validate Audience]
    D -->|Invalid| X
    D -->|Valid| E[Validate Time Claims]
    E -->|Invalid| X
    E -->|Valid| F[Validate Required Claims]
    F -->|Invalid| X
    F -->|Valid| G[Apply Authorization Rules]
    G --> H[Accept or Deny Operation]
```

# 🗁 Claims Are Not Authorization by Themselves

A JWT may contain a claim such as:

```json
{
  "role": "admin"
}
```

However, the application must still determine whether the authenticated principal is authorized to perform the requested operation.

For example:

* Is the role valid for this application?
* Is the role permitted to access this resource?
* Does the user belong to the correct tenant?
* Does the user own the requested record?
* Is the permission still valid under current application policy?

A valid JWT does not automatically grant unrestricted access.

# 🗁 JWT Claims vs OAuth 2.0 Scopes

JWT claims and OAuth scopes are related but different concepts.

| JWT claims | OAuth scopes |
|---|---|
| Carry statements about an entity or token | Represent delegated permissions |
| Defined by JWT profiles or application agreements | Defined by authorization-server and API policies |
| May contain identity, timing, or authorization information | Describe what access is requested or granted |
| Examples: `sub`, `iss`, `role` | Examples: `orders:read`, `profile:read` |

A JWT-based OAuth access token may contain a `scope` claim, but applications must follow the applicable access-token profile.

For example:

```json
{
  "sub": "user-123",
  "aud": "https://api.example.com",
  "scope": "orders:read orders:write",
  "exp": 1796203600
}
```

The resource server should validate the token and enforce the granted permissions.

# 🗁 Common Claim Validation Mistakes

| Mistake | Correct approach |
|---|---|
| Trusting `sub` without validating the issuer | Validate the complete token and expected issuer |
| Ignoring `aud` | Verify the intended recipient |
| Accepting expired tokens | Enforce `exp` |
| Treating `iat` as proof of validity | Validate signature and all required claims |
| Assuming `jti` prevents replay automatically | Implement server-side replay or revocation controls |
| Trusting custom `role` claims without policy checks | Enforce application authorization |
| Accepting arbitrary custom claims | Define and validate an explicit claim schema |
| Assuming every JWT has all registered claims | Follow the applicable token profile |

# 🗁 Best Practices for JWT Claims

* Use registered claims where their standardized meanings fit.
* Validate `iss`, `aud`, and time claims.
* Use stable subject identifiers.
* Use collision-resistant names for interoperable custom claims.
* Keep payloads small.
* Avoid sensitive information in readable JWT payloads.
* Do not trust claims before validating the token.
* Define required claims for each token type.
* Apply authorization independently of token validity.
* Follow the JWT profile used by the issuing system.

# 🗁 Key Takeaways

* Claims are name-value pairs stored in a JWT payload.
* JWT defines registered, public, and private claim categories.
* `iss` identifies the issuer.
* `sub` identifies the subject.
* `aud` identifies the intended recipient.
* `exp` and `nbf` define token validity boundaries.
* `iat` records token issuance time.
* `jti` provides a unique token identifier but does not independently prevent replay.
* Custom claims should have documented and unambiguous meanings.
* Claims must be validated before being trusted.
* Token validity and application authorization are separate security decisions.

# 🗁 References

* [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
* [IANA — JSON Web Token Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml)
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
* [RFC 9068 — JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
