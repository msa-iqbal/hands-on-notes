# JWT Structure

A JSON Web Token (JWT) is a compact representation of claims that can be transmitted between parties.

A common signed JWT uses the JWS Compact Serialization format, consisting of three Base64URL-encoded components:

1. JOSE Header
2. Payload
3. Signature

These components are separated by periods (`.`).

# 🗁 Standard JWT Format

The general structure of a signed JWT is:

```text
header.payload.signature
```

Example:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyLTEyMyIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTc5NjIwMDAwMCwiZXhwIjoxNzk2MjAzNjAwfQ.signature
```

The token consists of:

| Component | Purpose |
|---|---|
| Header | Describes the token type and cryptographic processing parameters |
| Payload | Contains claims represented as JSON |
| Signature | Protects the integrity and authenticity of the signed content |

The signature shown in this example is illustrative, not a valid cryptographic signature.

# 🗁 JWT Structure Diagram

```mermaid
flowchart TD
    JWT[JSON Web Token]
    JWT --> H[Header]
    JWT --> P[Payload]
    JWT --> S[Signature]

    H --> H1[Algorithm]
    H --> H2[Token Type]
    H --> H3[Optional JOSE Parameters]

    P --> P1[Registered Claims]
    P --> P2[Public Claims]
    P --> P3[Private Claims]

    S --> S1[Cryptographic Integrity]
    S --> S2[Issuer Authentication]
```

# 🗁 Header

The header is a JSON object containing metadata about the cryptographic operation and token.

A typical signed JWT header:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

The header is Base64URL-encoded before being included in the token.

**Common header parameters:**

| Parameter | Description |
|---|---|
| `alg` | Identifies the cryptographic algorithm |
| `typ` | Identifies the media type or token type |
| `kid` | Identifies the key used for cryptographic processing |
| `cty` | Identifies the content type of a nested JWT |
| `crit` | Identifies critical extension parameters that must be understood |

Not every JWT header contains every parameter.

# 🗁 Algorithm (`alg`)

The `alg` parameter identifies the algorithm used to secure the JWT.

Common JWS algorithms include:

| Algorithm | Description |
|---|---|
| `HS256` | HMAC using SHA-256 |
| `HS384` | HMAC using SHA-384 |
| `HS512` | HMAC using SHA-512 |
| `RS256` | RSASSA-PKCS1-v1_5 using SHA-256 |
| `PS256` | RSASSA-PSS using SHA-256 |
| `ES256` | ECDSA using P-256 and SHA-256 |
| `EdDSA` | Edwards-curve Digital Signature Algorithm |

The algorithm must be explicitly allowed by the application.

Never blindly trust the `alg` value supplied by an untrusted token.

The `none` algorithm represents an unsecured JWS and should not be accepted for ordinary authenticated or authorization tokens.

# 🗁 Token Type (`typ`)

The `typ` parameter identifies the media type of the JWT or the type of token being represented.

Example:

```json
{
  "alg": "RS256",
  "typ": "JWT"
}
```

Some token profiles define more specific type values.

For example, the JWT Profile for OAuth 2.0 Access Tokens defined by RFC 9068 uses:

```json
{
  "typ": "at+jwt"
}
```

Token type validation can help prevent one kind of JWT from being incorrectly accepted in a context intended for another kind.

# 🗁 Key Identifier (`kid`)

The `kid` parameter identifies a particular key when an issuer has multiple keys.

Example:

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "key-2026-01"
}
```

A resource server can use this identifier to select the appropriate trusted public key from the issuer's configured JWKS.

Security considerations:

* Resolve keys only from trusted key sources.
* Do not use `kid` as a filesystem path or arbitrary database query.
* Do not fetch arbitrary URLs based on untrusted header parameters.
* Reject unknown or ambiguous keys.
* Support controlled key rotation.

# 🗁 Payload

The payload contains the claims represented by the JWT.

A claim is a statement about an entity, usually the token's subject, or another piece of information associated with the token.

Example:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "exp": 1796203600,
  "iat": 1796200000,
  "role": "admin"
}
```

This payload contains:

* Issuer.
* Subject.
* Audience.
* Expiration time.
* Issued-at time.
* An application-specific role claim.

The payload is Base64URL-encoded in a normal signed JWT. Encoding does not make its contents confidential.

# 🗁 Types of JWT Claims

JWT claims are commonly grouped into three categories.

**Registered Claims**

Standard claim names defined by the JWT specification.

Examples:

* `iss`
* `sub`
* `aud`
* `exp`
* `nbf`
* `iat`
* `jti`

**Public Claims**

Claims with names that are intended to be collision-resistant, such as names registered in the IANA JSON Web Token Claims Registry or names defined using collision-resistant namespaces.

Example:

```json
{
  "https://example.com/claims/department": "engineering"
}
```

**Private Claims**

Application-specific claim names agreed upon by the parties exchanging the token.

Example:

```json
{
  "role": "admin",
  "department": "engineering"
}
```

Private claim names can collide with claims defined by other systems. Use collision-resistant names when interoperability matters.

# 🗁 Registered Claims Overview

| Claim | Meaning |
|---|---|
| `iss` | Issuer: the entity that issued the token |
| `sub` | Subject: the principal represented by the token |
| `aud` | Audience: intended recipient or recipients |
| `exp` | Expiration time |
| `nbf` | Not-before time |
| `iat` | Issued-at time |
| `jti` | Unique token identifier |

These claims are standardized, but not all are mandatory in every JWT.

Their presence and validation requirements depend on the applicable token profile and application security policy.

# 🗁 Signature

The signature protects the integrity of the signed content and allows a verifier to establish that the token was created by an entity holding the appropriate signing key.

For a typical JWS Compact Serialization, the signing input is:

```text
BASE64URL(UTF8(JWS Protected Header))
.
BASE64URL(JWS Payload)
```

Conceptually:

```text
signature = Sign(signing_input, key)
```

For HMAC algorithms, the operation uses a shared secret. For asymmetric algorithms, the issuer signs with a private key and verifiers use the corresponding public key.

A signed JWT has this structure:

```text
header.payload.signature
```

If the header or payload is modified after signing, signature verification should fail.

# 🗁 How JWT Signature Verification Works

```mermaid
sequenceDiagram
    participant I as Token Issuer
    participant C as Client
    participant R as Resource Server

    I->>I: Create Header and Payload
    I->>I: Encode Header and Payload
    I->>I: Generate Signature
    I->>C: Return Signed JWT
    C->>R: Send JWT
    R->>R: Parse Token
    R->>R: Select Trusted Verification Key
    R->>R: Verify Signature
    R->>R: Validate Claims
    R->>C: Accept or Reject Request
```

Signature verification is only one part of JWT validation. The resource server must also validate issuer, audience, expiration, token type, and applicable authorization claims.

# 🗁 Base64URL Encoding

JWT uses Base64URL encoding rather than ordinary Base64 encoding.

Base64URL differs in three important ways:

| Standard Base64 | Base64URL |
|---|---|
| `+` | `-` |
| `/` | `_` |
| May use `=` padding | Padding is omitted in JWT compact serialization |

Base64URL makes encoded data suitable for URL-safe transmission.

It does not provide encryption, confidentiality, or integrity protection.

Anyone who obtains a signed JWT can decode its header and payload.

# 🗁 JWT Encoding Example

The following JavaScript example demonstrates Base64URL encoding of a JSON object.

```javascript
function base64UrlEncode(value) {
  return Buffer.from(JSON.stringify(value))
    .toString("base64")
    .replace(/=/g, "")
    .replace(/\+/g, "-")
    .replace(/\//g, "_");
}

const header = {
  alg: "HS256",
  typ: "JWT"
};

const payload = {
  sub: "user-123",
  role: "admin"
};

console.log(base64UrlEncode(header));
console.log(base64UrlEncode(payload));
```

This example only demonstrates encoding. It does not create a valid signed JWT.

Use a maintained JWT library for actual token generation and verification.

# 🗁 JWT Compact Serialization

JWS Compact Serialization contains three Base64URL-encoded components:

```text
BASE64URL(header).BASE64URL(payload).BASE64URL(signature)
```

JWE Compact Serialization contains five components:

```text
protected-header.
encrypted-key.
initialization-vector.
ciphertext.
authentication-tag
```

The five JWE components are separated by four periods.

This distinction matters because not every JWT has the familiar three-part structure.

# 🗁 Nested JWT

A nested JWT is a JWT whose contents are another JWT.

For example, an issuer may sign a JWT and then encrypt the signed result.

The process can provide both integrity protection and confidentiality.

```mermaid
flowchart TD
    A[Claims JSON] --> B[Create Inner JWT]
    B --> C[Sign with JWS]
    C --> D[Encrypt Signed JWT with JWE]
    D --> E[Transmit Nested JWT]
    E --> F[Decrypt with Recipient Key]
    F --> G[Verify Inner JWS]
    G --> H[Validate Claims]
```

The relevant JOSE header may use `cty` to indicate that the encrypted content is a JWT.

# 🗁 JWT Structure Security Considerations

* Never treat Base64URL encoding as encryption.
* Do not include passwords, private keys, or confidential secrets in ordinary signed JWT payloads.
* Enforce an explicit algorithm allowlist.
* Reject unsupported critical header parameters.
* Use trusted keys and validate key selection.
* Validate issuer, audience, and expiration.
* Apply the expected token profile and type checks.
* Reject malformed tokens and unexpected serialization formats.
* Limit token size to reduce resource-exhaustion risks.
* Use maintained cryptographic libraries.

# 🗁 Key Takeaways

* A common signed JWT consists of a header, payload, and signature.
* The header describes cryptographic processing parameters.
* The payload contains claims.
* The signature protects integrity and supports issuer authentication.
* JWT uses Base64URL encoding, not encryption by default.
* Registered, public, and private claims serve different purposes.
* `kid` helps select a trusted key but must not control arbitrary key retrieval.
* JWS and JWE use different compact serialization structures.
* Nested JWTs can combine signing and encryption.
* Signature verification alone is not sufficient to validate a JWT.
