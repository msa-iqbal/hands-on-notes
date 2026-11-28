# JWT Basics

JSON Web Token (JWT) is an open standard for representing information between parties as a JSON-based token.

JWT is commonly used in backend authentication and authorization systems to transmit claims about a user or another subject.

A backend application can issue a JWT after successful authentication. The client can then present the token when accessing protected API endpoints.

JWT is widely used in stateless authentication architectures, distributed systems, microservices, and API security.

# 🗁 What Is JWT?

JWT stands for JSON Web Token.

It is defined by RFC 7519 and provides a compact, URL-safe format for representing claims.

A JWT typically contains:

* Header: Describes the token type and cryptographic algorithm.
* Payload: Contains claims or information about the subject.
* Signature: Protects the integrity and authenticity of the token.

A typical JWT looks like this:

```text
xxxxx.yyyyy.zzzzz
```

The three sections are separated by periods:

```text
HEADER.PAYLOAD.SIGNATURE
```

Example:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiJ1c2VyLTEyMyIsInJvbGUiOiJhZG1pbiJ9
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

The actual token is a single continuous string. The line breaks above are only for readability.

# 🗁 Why JWT Is Used

Traditional session-based authentication usually requires the server to maintain session state.

JWT provides another approach in which the server can validate a signed token without looking up a session record for every request.

Common use cases include:

* API authentication.
* User identity propagation.
* Authorization claims.
* Microservice communication.
* Single-page application authentication.
* Mobile application authentication.
* Distributed backend systems.

JWT is particularly useful when multiple services need to verify information issued by a trusted authentication service.

However, JWT is not automatically more secure or scalable than session-based authentication. Its suitability depends on the application's architecture and revocation requirements.

# 🗁 JWT Structure

A signed JWT consists of three Base64URL-encoded sections.

```text
HEADER.PAYLOAD.SIGNATURE
```

<escape>```text
┌──────────────────────────────────────────────┐
│                    JWT                       │
├──────────────────────────────────────────────┤
│ Header                                       │
│ Algorithm and token type                    │
├──────────────────────────────────────────────┤
│ Payload                                      │
│ Claims and token information                 │
├──────────────────────────────────────────────┤
│ Signature                                    │
│ Integrity and authenticity protection       │
└──────────────────────────────────────────────┘

```</escape>

Each section has a specific purpose.

# 🗁 JWT Header

The header contains metadata describing the token.

Example:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Common header fields:

| Field | Meaning |
|---|---|
| `alg` | Cryptographic algorithm used for signing |
| `typ` | Token type |
| `kid` | Optional key identifier |

The `alg` field identifies the signing algorithm.

For example:

* HS256: HMAC using SHA-256.
* HS384: HMAC using SHA-384.
* HS512: HMAC using SHA-512.
* RS256: RSA signature using SHA-256.
* ES256: ECDSA signature using SHA-256.
* EdDSA: EdDSA signature algorithm.

The application must explicitly configure and allow its expected algorithms rather than blindly trusting an algorithm supplied by an untrusted token.

# 🗁 JWT Payload

The payload contains claims.

A claim is a statement about a subject, an entity, or additional token metadata.

Example:

```json
{
  "sub": "user-123",
  "name": "John Doe",
  "role": "admin",
  "iat": 1795363200,
  "exp": 1795366800
}
```

Possible information includes:

* User identifier.
* Issuer.
* Audience.
* Expiration time.
* Issued-at time.
* Roles or permissions.
* Application-specific metadata.

JWT payloads are Base64URL-encoded, not encrypted by default.

Anyone who obtains a normal signed JWT can decode and read its payload.

Therefore, never place passwords, private keys, payment information, or other sensitive secrets in a standard signed JWT.

# 🗁 JWT Signature

The signature protects the integrity of a signed JWT.

It allows a verifier to determine whether the token was signed by a trusted key and whether its protected contents have been modified.

For an HMAC-signed JWT, the conceptual process is:

```text
Encoded Header
       +
Encoded Payload
       +
Secret Key
       |
       v
HMAC-SHA-256
       |
       v
Signature
```

The signature is created over the encoded header and payload.

If an attacker modifies the payload without possessing the signing key, signature verification should fail.

A signature does not encrypt the payload.

# 🗁 Base64URL Encoding

JWT uses Base64URL encoding to represent its components safely in URLs and HTTP headers.

Base64URL is based on Base64 but uses URL-safe characters.

| Standard Base64 | Base64URL |
| --- | --- |
| `+` | `-` |
| `/` | `_` |
| Padding `=` | Usually omitted |

Example:

```javascript
const value = {
  sub: "user-123",
  role: "admin"
};

const encoded = Buffer
  .from(JSON.stringify(value))
  .toString("base64url");

console.log(encoded);
```

Decoding:

```javascript
const decoded = Buffer
  .from(encoded, "base64url")
  .toString("utf8");

console.log(JSON.parse(decoded));
```

Base64URL encoding is not encryption.

It only changes how data is represented.

# 🗁 JWT vs Encryption

A common misunderstanding is that JWT payloads are encrypted.

A typical signed JWT provides integrity and authenticity protection, not confidentiality.

| Feature | Signed JWT (JWS) | Encrypted JWT (JWE) |
| --- | --- | --- |
| Purpose | Integrity and authenticity | Confidentiality |
| Payload readable by token holder | Yes | Not without decryption |
| Cryptographic operation | Digital signature or MAC | Encryption |
| Common use | Access tokens | Sensitive token content when encryption is required |

JWT supports different token representations:

* JWS: JSON Web Signature.
* JWE: JSON Web Encryption.

Most commonly encountered API bearer tokens are signed JWS tokens.

Do not assume that every JWT is encrypted.

# 🗁 JWT Claims

JWT claims describe information carried by the token.

Claims are generally divided into three categories.

**Registered Claims**

These are standardized claim names defined by JWT specifications.

Common registered claims include:

| Claim | Meaning |
| --- | --- |
| `iss` | Issuer |
| `sub` | Subject |
| `aud` | Audience |
| `exp` | Expiration time |
| `nbf` | Not before |
| `iat` | Issued at |
| `jti` | JWT identifier |

**Public Claims**

Public claims use names that are registered or otherwise designed to avoid collisions.

They can communicate information between different systems.

**Private Claims**

Private claims are application-specific claims agreed upon by the issuer and consumer.

Example:

```json
{
  "sub": "user-123",
  "role": "editor",
  "tenantId": "tenant-456"
}
```

Private claims should have clear ownership and documented semantics.

Do not place unnecessary user data or sensitive information in JWT payloads.

# 🗁 Important JWT Registered Claims

**Issuer (`iss`)**

Identifies the system that issued the token.

Example:

```json
{
  "iss": "https://auth.example.com"
}
```

The receiving application should verify that the issuer matches a trusted identity provider.

**Subject (`sub`)**

Identifies the subject of the token, commonly a user.

Example:

```json
{
  "sub": "user-123"
}
```

The subject should use a stable identifier rather than relying on a mutable display name.

**Audience (`aud`)**

Identifies the intended recipient of the token.

Example:

```json
{
  "aud": "https://api.example.com"
}
```

The receiving service should verify that the token was issued for it.

This prevents a token intended for one service from being accepted by an unrelated service.

**Expiration (`exp`)**

Defines when the token expires.

Example:

```json
{
  "exp": 1795366800
}
```

The value is a NumericDate representing seconds since the Unix epoch.

A token should not be accepted after its expiration time, subject to the verifier's configured clock-skew policy.

**Not Before (`nbf`)**

Defines the time before which the token must not be accepted.

Example:

```json
{
  "nbf": 1795363200
}
```

**Issued At (`iat`)**

Indicates when the token was issued.

Example:

```json
{
  "iat": 1795363200
}
```

**JWT ID (`jti`)**

Provides a unique identifier for a token.

Example:

```json
{
  "jti": "a7f3d8c1-9b42-4e21-8f67-123456789abc"
}
```

A `jti` can support token tracking, replay detection, or revocation when combined with server-side state.

# 🗁 JWT Signing Algorithms

JWT supports different cryptographic signing algorithms.

Two common categories are symmetric and asymmetric algorithms.

**Symmetric Signing**

Symmetric signing uses the same secret key for signing and verification.

Example:

```text
Authentication Service
       |
       | Shared Secret
       v
    Sign JWT
       |
       v
      Token
       |
       v
     API Service
       |
       | Same Shared Secret
       v
  Verify JWT
```

Common HMAC algorithms:

* HS256.
* HS384.
* HS512.

Advantages:

* Simple implementation.
* Efficient signing and verification.
* Suitable for systems where trusted services can securely share a secret.

Disadvantages:

* Every verifier that possesses the secret can also issue valid tokens.
* Secret distribution becomes more difficult as the number of services increases.
* Compromise of the shared secret affects every service using it.

**Asymmetric Signing**

Asymmetric signing uses a private key and a corresponding public key.

The private key signs tokens, while the public key verifies them.

```text
Authentication Service
       |
       | Private Key
       v
    Sign JWT
       |
       v
      Token
       |
       v
     API Service
       |
       | Public Key
       v
  Verify JWT
```

Common algorithms:

* RS256.
* ES256.
* EdDSA.

Advantages:

* Verification services do not need the private signing key.
* Public keys can be distributed to multiple services.
* Centralized signing is easier to separate from distributed verification.

Disadvantages:

* Key management is more complex.
* Key rotation requires coordination.
* Cryptographic implementation and configuration require care.

Asymmetric signing is often useful when multiple backend services need to verify tokens issued by a centralized authentication service.

# 🗁 JWT vs Session-Based Authentication

JWT and session-based authentication are different approaches to managing authenticated requests.

| Feature | JWT Authentication | Session-Based Authentication |
| --- | --- | --- |
| Authentication state | Often carried in a signed token | Stored on the server |
| Server-side session lookup | Not necessarily required | Usually required |
| Revocation | Requires an additional strategy for immediate revocation | Can invalidate server-side sessions |
| Client storage | Depends on architecture | Commonly uses a session cookie |
| Distributed verification | Convenient with shared verification keys | Requires shared session storage or routing |
| Token size | Can become large | Usually a compact session identifier |
| Immediate logout | Requires revocation or short token lifetime | Usually straightforward |

JWT does not eliminate server-side state in every architecture.

For example, refresh-token records, revocation lists, token versions, and authorization lookups may still require persistent storage.

Choose the approach based on application requirements rather than assuming JWT is always superior.

# 🗁 JWT Authentication Flow

A typical JWT authentication flow works as follows:

```text
Client
  |
  | Email + Password
  v
Authentication API
  |
  | Verify Credentials
  v
User Database
  |
  | Valid User
  v
Generate Signed JWT
  |
  | Return Token
  v
Client
  |
  | Authorization: Bearer TOKEN
  v
Protected API
  |
  | Verify Signature and Claims
  v
Access Granted or Rejected
```

The main steps:

* The user submits login credentials.
* The backend verifies the credentials.
* The authentication service creates a signed token.
* The client receives the token.
* The client sends the token with protected requests.
* The backend verifies the signature and relevant claims.
* The backend applies authorization rules.
* The request is allowed or rejected.

# 🗁 JWT Bearer Authentication

The HTTP Authorization header commonly carries JWT access tokens using the Bearer authentication scheme.

Example:

```http
GET /api/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOi...
```

The server extracts the token and verifies it.

Bearer tokens should be treated as secrets because anyone who possesses a valid token may be able to use it.

Use HTTPS for token transmission.

# 🗁 Installing JWT Libraries in Node.js

A Node.js backend can use a maintained JWT library.

One modern option is `jose`.

Install it:

```bash
npm install jose
```

Import the required functions:

```javascript
import {
  SignJWT,
  jwtVerify
} from "jose";
```

The library supports signing, verification, and other JOSE standards.

JOSE is a family of standards covering JSON-based cryptographic formats and operations, including JWS and JWE.

# 🗁 Creating a JWT with Node.js

The following example creates a signed JWT using an HMAC secret.

```javascript
import { SignJWT } from "jose";

const secret = new TextEncoder().encode(
  process.env.JWT_SECRET
);

async function createAccessToken(user) {
  return new SignJWT({
    role: user.role
  })
    .setProtectedHeader({
      alg: "HS256",
      typ: "JWT"
    })
    .setSubject(user.id)
    .setIssuer("https://auth.example.com")
    .setAudience("https://api.example.com")
    .setIssuedAt()
    .setExpirationTime("15m")
    .sign(secret);
}
```

Example usage:

```javascript
const user = {
  id: "user-123",
  role: "admin"
};

const token = await createAccessToken(user);

console.log(token);
```

The example uses a 15-minute expiration period.

Production configuration should load a high-entropy secret from a secure secret-management system and fail startup if the required secret is missing or invalid.

# 🗁 Verifying a JWT with Node.js

JWT verification should validate both the signature and the relevant claims.

Example:

```javascript
import { jwtVerify } from "jose";

const secret = new TextEncoder().encode(
  process.env.JWT_SECRET
);

async function verifyAccessToken(token) {
  const { payload, protectedHeader } = await jwtVerify(
    token,
    secret,
    {
      algorithms: ["HS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com"
    }
  );

  return {
    payload,
    protectedHeader
  };
}
```

The verifier should explicitly restrict the allowed algorithms.

It should also validate the expected issuer and audience.

The library validates standard time-based claims such as `exp` and `nbf` when present.

If the application requires an expiration claim, it should enforce its presence as part of its token policy.

# 🗁 JWT Authentication Middleware in Express

Authentication middleware verifies a token before allowing access to a protected route.

Example:

```javascript
import { jwtVerify } from "jose";

const secret = new TextEncoder().encode(
  process.env.JWT_SECRET
);

async function authenticateToken(req, res, next) {
  try {
    const authorization = req.headers.authorization;

    if (!authorization?.startsWith("Bearer ")) {
      return res.status(401).json({
        message: "Authentication required"
      });
    }

    const token = authorization.slice(7);

    const { payload } = await jwtVerify(
      token,
      secret,
      {
        algorithms: ["HS256"],
        issuer: "https://auth.example.com",
        audience: "https://api.example.com"
      }
    );

    req.user = {
      id: payload.sub,
      role: payload.role
    };

    return next();
  } catch {
    return res.status(401).json({
      message: "Invalid or expired token"
    });
  }
}
```

Use the middleware on protected routes:

```javascript
app.get(
  "/api/profile",
  authenticateToken,
  (req, res) => {
    res.json({
      userId: req.user.id,
      role: req.user.role
    });
  }
);
```

Authentication middleware establishes the identity represented by the token.

It does not automatically establish that the user has permission to perform every requested action.

Authorization should be handled separately.

# 🗁 JWT Authentication vs Authorization

Authentication and authorization are different security operations.

**Authentication**

Determines who the requester is.

Example:

```text
Is this request associated with user-123?
```

**Authorization**

Determines what the authenticated requester can do.

Example:

```text
Can user-123 delete this resource?
```

A JWT may carry role or permission claims, but the backend must still enforce authorization rules.

Never assume that receiving a valid JWT automatically grants administrator privileges.

# 🗁 JWT Expiration

JWT expiration limits how long a token can be used.

Example:

```javascript
.setExpirationTime("15m")
```

A short-lived access token reduces the time window during which a stolen token remains usable.

Expiration is important because a typical signed JWT remains valid until its expiration unless the application implements additional revocation mechanisms.

A token with an expiration claim must be rejected after that time.

# 🗁 JWT Key Management

The security of JWT depends heavily on signing-key protection.

For symmetric signing:

* Generate a high-entropy secret.
* Store it in a secret manager or equivalent secure storage.
* Never commit it to source control.
* Never expose it to frontend code.
* Restrict access to trusted backend services.
* Plan key rotation.

For asymmetric signing:

* Keep the private key restricted to trusted signing services.
* Distribute public keys securely.
* Support key rotation.
* Identify keys using a `kid` header when multiple keys are active.
* Reject unknown or untrusted keys.

Example environment configuration:

```env
JWT_SECRET=replace_with_a_secure_random_secret
```

This is an illustrative environment variable. Use a securely generated secret in actual deployments.

Do not use weak secrets such as:

```text
secret
password
123456
myjwtsecret
```

# 🗁 JWT Security Best Practices

* Use a maintained JWT library.
* Restrict accepted signing algorithms.
* Verify the signature on every protected request.
* Validate issuer and audience.
* Enforce expiration.
* Validate required claims.
* Use HTTPS.
* Protect signing keys.
* Keep access tokens short-lived.
* Avoid storing sensitive information in the payload.
* Do not trust unverified token claims.
* Separate authentication from authorization.
* Plan for key rotation.
* Define a token revocation strategy.
* Avoid logging complete tokens.
* Prevent tokens from leaking through URLs, analytics, and browser history.
* Use an appropriate client-side token storage strategy.

# 🗁 Common JWT Mistakes

| Mistake | Better Approach |
| --- | --- |
| Assuming JWT payloads are encrypted | Treat signed JWT payloads as readable |
| Using weak signing secrets | Use securely generated high-entropy keys |
| Accepting arbitrary algorithms | Explicitly allow approved algorithms |
| Ignoring expiration | Validate `exp` |
| Ignoring issuer | Validate `iss` |
| Ignoring audience | Validate `aud` |
| Trusting decoded but unverified claims | Verify the token before using claims |
| Putting passwords in the payload | Never include secrets |
| Using access tokens indefinitely | Use short-lived access tokens |
| Assuming JWT provides immediate logout | Implement an appropriate revocation strategy |
| Treating authentication as authorization | Enforce permissions separately |
| Logging complete tokens | Redact bearer credentials |

# 🗁 JWT Testing

JWT implementations should include unit and integration tests.

**Token generation**

* A valid user can receive a token.
* The expected claims are present.
* The token contains the configured algorithm.
* The expiration time is correct.
* The token is signed with the expected key.

**Token verification**

* Valid tokens are accepted.
* Modified tokens are rejected.
* Invalid signatures are rejected.
* Expired tokens are rejected.
* Tokens with an unexpected issuer are rejected.
* Tokens with an unexpected audience are rejected.
* Unsupported algorithms are rejected.
* Missing required claims are rejected.

**Authentication middleware**

* Requests with valid tokens are accepted.
* Requests without tokens are rejected.
* Malformed bearer tokens are rejected.
* Invalid tokens do not reach protected route handlers.
* Authentication failures do not expose internal cryptographic details.

**Authorization**

* Users cannot access resources outside their permissions.
* User-supplied role changes do not grant privileges.
* Administrative endpoints enforce their authorization rules.

# 🗁 Key Takeaways

* JWT is an open standard for representing claims in a JSON-based token format.
* A signed JWT commonly consists of a header, payload, and signature.
* JWT payloads are Base64URL-encoded, not encrypted by default.
* The signature protects token integrity and authenticity.
* Registered claims include `iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, and `jti`.
* JWT supports symmetric and asymmetric signing.
* Access tokens are commonly transmitted using the Bearer authorization scheme.
* Backend services must verify signatures and validate relevant claims.
* Authentication and authorization are separate responsibilities.
* Signing keys must be securely generated, stored, and rotated.
* JWT expiration and revocation must be part of the authentication design.
* JWT is an architectural choice, not an automatic replacement for session-based authentication.
