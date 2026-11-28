# Access Tokens

An access token is a credential that allows a client to access protected resources on behalf of an authenticated user or another authorized entity.

In modern backend authentication systems, access tokens are commonly used to authorize API requests without requiring users to submit their passwords repeatedly.

JWT is one format used for access tokens, although access tokens can also be opaque random strings.

An access token should have a limited lifetime, clearly defined permissions, and a validation strategy appropriate for the application's security architecture.

# 🗁 What Is an Access Token?

An access token is a credential presented by a client when requesting access to a protected resource.

For example, after a user successfully logs in, the authentication service may issue an access token.

The client includes that token in subsequent API requests.

Example:

```http
GET /api/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN
```

The backend validates the token and determines whether the request is authorized.

An access token represents granted access. It does not necessarily represent every permission the user has in the entire application.

# 🗁 Why Access Tokens Are Used

Without access tokens, clients might need to submit their login credentials repeatedly.

Access tokens provide a way to establish and maintain authorized access after authentication.

Common purposes include:

* Accessing protected REST APIs.
* Accessing GraphQL endpoints.
* Communicating with backend services.
* Accessing resources in distributed systems.
* Delegating limited permissions to clients.
* Supporting OAuth 2.0 authorization flows.
* Identifying an authenticated principal during API requests.

Access tokens help separate the initial authentication process from subsequent resource access.

# 🗁 Access Token Authentication Flow

A typical access-token authentication flow looks like this:

```text
Client
  |
  | Email + Password
  v
Authentication Server
  |
  | Verify Credentials
  v
User Database
  |
  | Authentication Successful
  v
Issue Access Token
  |
  | Return Token
  v
Client
  |
  | Authorization: Bearer TOKEN
  v
Resource Server
  |
  | Validate Token
  v
Check Permissions
  |
  v
Return Protected Resource
```

The main steps are:

* The user submits authentication credentials.
* The authentication server verifies those credentials.
* The server issues an access token.
* The client stores the token according to its security architecture.
* The client includes the token in protected API requests.
* The resource server validates the token.
* The application checks the required permissions.
* The server returns the requested resource or rejects the request.

# 🗁 Access Token vs ID Token

Access tokens and ID tokens serve different purposes, especially in OAuth 2.0 and OpenID Connect systems.

| Feature | Access Token | ID Token |
| --- | --- | --- |
| Purpose | Authorize access to protected resources | Communicate authentication information |
| Intended recipient | Resource server | OpenID Connect client |
| Used for API authorization | Yes | No |
| Contains permissions | May contain scopes or authorization claims | Primarily identity and authentication claims |
| Specification | OAuth 2.0 framework and related profiles | OpenID Connect |
| Typical use | Calling protected APIs | Establishing user authentication information |

An ID token should not be substituted for an access token when calling a protected API.

The resource server should validate an access token according to its expected issuer, audience, token type, and authorization requirements.

# 🗁 Access Token vs Refresh Token

Access tokens and refresh tokens are both authentication-related credentials, but their responsibilities differ.

| Feature | Access Token | Refresh Token |
| --- | --- | --- |
| Purpose | Access protected resources | Obtain new access tokens |
| Lifetime | Usually short-lived | Usually longer-lived |
| Sent to resource APIs | Yes | No |
| Exposure risk | High | Very high |
| Validation | Resource server or authorization server | Authorization server |
| Revocation | Depends on token architecture | Commonly supported through server-side state |

An access token should not be used to obtain another access token unless the authorization protocol explicitly defines that behavior.

Refresh tokens should be sent only to the authorization server's token endpoint.

# 🗁 Types of Access Tokens

Access tokens can use different representations.

**JWT Access Token**

A JWT access token is a signed token containing claims.

Example:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "scope": "profile:read orders:read",
  "iat": 1795363200,
  "exp": 1795364100
}
```

The resource server can verify the token's signature and validate its claims.

Advantages:

* Can be verified without a database lookup for every request.
* Carries structured claims.
* Works well with distributed verification.
* Supports asymmetric public-key verification.

Disadvantages:

* Token revocation is more complicated.
* Claims can become outdated.
* Token size can increase.
* Every verifier needs a secure validation configuration.

**Opaque Access Token**

An opaque access token is a random string that does not expose its internal claims to the client.

Example:

```text
m3V8pQ2xL9nR7wK4aB6dF1sT5yZ0cH8j
```

The resource server generally needs to consult the authorization server or a trusted token store to determine whether the token is valid and what access it grants.

Advantages:

* Token contents are not directly readable.
* Centralized validation and revocation are straightforward.
* Internal authorization details remain on the server.

Disadvantages:

* Validation may require a network or database lookup.
* Authorization infrastructure must remain available.
* Additional infrastructure may be required for distributed systems.

Neither representation is universally superior. Select the appropriate design based on revocation, scalability, privacy, and operational requirements.

# 🗁 Access Token Claims

JWT access tokens can carry claims that help resource servers determine who is making a request and what access has been granted.

Example:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "scope": "profile:read orders:read",
  "iat": 1795363200,
  "exp": 1795364100,
  "jti": "token-unique-id"
}
```

Important claims:

| Claim | Purpose |
| --- | --- |
| `iss` | Identifies the token issuer |
| `sub` | Identifies the token subject |
| `aud` | Identifies the intended recipient |
| `scope` | Represents granted scopes when defined by the token profile |
| `iat` | Indicates when the token was issued |
| `exp` | Defines token expiration |
| `nbf` | Defines when the token becomes valid |
| `jti` | Provides a unique token identifier |

The meaning and validation requirements of access-token claims should follow the applicable protocol and token profile.

# 🗁 Access Token Scopes

A scope represents a specific category of access granted to a client.

Scopes are commonly used in OAuth 2.0 to limit what a client can do.

Example:

```text
profile:read
profile:write
orders:read
orders:create
orders:cancel
```

An access token might contain:

```json
{
  "sub": "user-123",
  "scope": "profile:read orders:read"
}
```

This token represents access to profile-reading and order-reading operations.

It does not automatically authorize profile updates or order cancellation.

A backend application should check the required scope before performing a protected operation.

# 🗁 Scope-Based Authorization

A simple scope-checking function can verify whether a token contains a required scope.

Example:

```javascript
function hasScope(tokenPayload, requiredScope) {
  const scopes = (tokenPayload.scope ?? "")
    .split(" ")
    .filter(Boolean);

  return scopes.includes(requiredScope);
}

const payload = {
  sub: "user-123",
  scope: "profile:read orders:read"
};

console.log(
  hasScope(payload, "profile:read")
); // true

console.log(
  hasScope(payload, "orders:cancel")
); // false
```

In production, scope validation should follow the application's token format and authorization policy.

A valid token does not automatically grant every operation.

# 🗁 Creating an Access Token with Node.js

The `jose` package provides functionality for creating and verifying signed JWTs.

Install it:

```bash
npm install jose
```

Example:

```javascript
import { SignJWT } from "jose";

const secret = new TextEncoder().encode(
  process.env.JWT_SECRET
);

async function createAccessToken(user) {
  return new SignJWT({
    scope: "profile:read orders:read"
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

Usage:

```javascript
const user = {
  id: "user-123"
};

const accessToken = await createAccessToken(user);

console.log(accessToken);
```

The example uses a 15-minute access-token lifetime.

Actual scopes should be derived from permissions granted to the client and user, not hardcoded indiscriminately.

# 🗁 Access Token Verification

A resource server must validate an access token before trusting its claims.

Example:

```javascript
import { jwtVerify } from "jose";

const secret = new TextEncoder().encode(
  process.env.JWT_SECRET
);

async function verifyAccessToken(token) {
  const { payload } = await jwtVerify(
    token,
    secret,
    {
      algorithms: ["HS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com"
    }
  );

  if (!payload.sub) {
    throw new Error("Missing subject claim");
  }

  if (!payload.exp) {
    throw new Error("Missing expiration claim");
  }

  return payload;
}
```

The verifier should explicitly configure:

* Allowed signing algorithms.
* Trusted issuer.
* Expected audience.
* Required claims.
* Expiration requirements.
* Any application-specific authorization rules.

Do not trust token claims before successful signature and claim validation.

# 🗁 Express Access Token Middleware

Authentication middleware can extract and verify an access token from an incoming request.

Example:

```javascript
import { jwtVerify } from "jose";

const secret = new TextEncoder().encode(
  process.env.JWT_SECRET
);

async function authenticateAccessToken(req, res, next) {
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

    if (!payload.sub || !payload.exp) {
      return res.status(401).json({
        message: "Invalid access token"
      });
    }

    req.user = {
      id: payload.sub,
      scope: payload.scope ?? ""
    };

    return next();
  } catch {
    return res.status(401).json({
      message: "Invalid or expired access token"
    });
  }
}
```

Use the middleware on protected routes:

```javascript
app.get(
  "/api/profile",
  authenticateAccessToken,
  (req, res) => {
    res.json({
      userId: req.user.id
    });
  }
);
```

Authentication middleware verifies the credential and establishes the request identity.

Authorization middleware should separately determine whether that identity has permission to perform the requested operation.

# 🗁 Scope Authorization Middleware

A reusable middleware can enforce required scopes.

Example:

```javascript
function requireScope(requiredScope) {
  return (req, res, next) => {
    const scopes = (req.user?.scope ?? "")
      .split(" ")
      .filter(Boolean);

    if (!scopes.includes(requiredScope)) {
      return res.status(403).json({
        message: "Insufficient permissions"
      });
    }

    return next();
  };
}
```

Usage:

```javascript
app.get(
  "/api/orders",
  authenticateAccessToken,
  requireScope("orders:read"),
  getOrders
);
```

The route requires both:

* A valid access token.
* The `orders:read` scope.

A missing or invalid token generally results in `401 Unauthorized`.

A valid authenticated request without the required permission generally results in `403 Forbidden`.

# 🗁 Access Token Lifetime

Access tokens should generally have a short lifetime.

A shorter lifetime limits the period during which a stolen token can be used.

Example:

```javascript
.setExpirationTime("15m")
```

Common illustrative access-token lifetimes include:

| Lifetime | Consideration |
| --- | --- |
| 5 minutes | Short exposure window, more frequent renewal |
| 15 minutes | Common practical starting point |
| 30 minutes | Less frequent renewal, longer exposure |
| 1 hour | Convenient but increases the exposure window |

These are examples, not universal requirements.

Choose a lifetime based on:

* Application sensitivity.
* Client type.
* Risk of token theft.
* Refresh-token design.
* User experience.
* Revocation requirements.

A shorter lifetime does not eliminate the need for secure token storage and transport.

# 🗁 Access Token Storage

Where a client stores an access token affects the application's security.

The correct approach depends on the client architecture.

**Browser Applications**

Browser applications commonly consider two approaches.

* In-memory storage.
* Secure, HttpOnly cookies.

In-memory storage reduces persistence across page reloads but may still be exposed if malicious JavaScript executes in the application.

Cookies can reduce direct JavaScript access when configured as HttpOnly, Secure, and with an appropriate SameSite policy.

However, cookie-based authentication introduces CSRF considerations.

**Mobile Applications**

Mobile applications should use operating-system-provided secure storage mechanisms where appropriate.

Examples include:

* iOS Keychain.
* Android Keystore-backed storage.

Avoid storing access tokens in ordinary plaintext files or insecure preferences.

**Backend Services**

Backend services should keep tokens in appropriately protected memory or secret-management infrastructure and restrict access to the credentials they need.

Never expose server-side access tokens to untrusted clients.

# 🗁 Access Tokens and Cookies

A browser application may receive an access token through a cookie.

Example:

```javascript
res.cookie("access_token", accessToken, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 15 * 60 * 1000
});
```

Important cookie attributes:

| Attribute | Purpose |
| --- | --- |
| `httpOnly` | Prevents ordinary JavaScript access to the cookie |
| `secure` | Restricts transmission to HTTPS |
| `sameSite` | Controls cross-site cookie sending behavior |
| `path` | Limits the cookie's URL path scope |
| `maxAge` | Defines cookie lifetime in milliseconds |

Cookie configuration should reflect the application's domain and cross-origin architecture.

If cookies authenticate state-changing requests, implement appropriate CSRF protection.

# 🗁 Access Token Revocation

A signed JWT remains cryptographically valid until its expiration unless the application implements additional revocation checks.

This creates a challenge when a user:

* Logs out.
* Changes their password.
* Loses access to their account.
* Has a token stolen.
* Has their permissions revoked.

Possible revocation strategies include:

**Short-Lived Access Tokens**

Use short expiration times to limit the impact of a compromised token.

**Token Denylist**

Maintain a server-side list of revoked token identifiers, commonly using `jti`.

The resource server checks the denylist during verification.

**Token Versioning**

Associate tokens with a user or session version and reject tokens containing outdated versions.

**Opaque Tokens**

Use centrally validated opaque tokens when immediate revocation is a primary requirement.

Each approach introduces different storage, latency, and availability trade-offs.

# 🗁 Access Token Key Rotation

JWT access tokens depend on signing keys.

Key rotation replaces an old signing key with a new one.

A safe rotation process may involve:

* Generate a new signing key.
* Publish the new verification key.
* Begin signing newly issued tokens with the new key.
* Continue verifying tokens signed with the previous key during a controlled transition.
* Retire the previous key after its tokens are no longer accepted.
* Remove compromised keys immediately when required.

The optional `kid` header identifies which key should be used for verification.

Example:

```javascript
const protectedHeader = {
  alg: "RS256",
  typ: "JWT",
  kid: "key-2026-02"
};
```

The verifier should resolve the key identifier only against a trusted key set.

Never use an untrusted `kid` value to construct arbitrary file paths or remote URLs.

# 🗁 Access Tokens in Distributed Systems

In a distributed architecture, an authentication service may issue access tokens that multiple resource servers verify.

Example:

```text
             Authentication Service
                      |
                      | Issues JWT
                      v
                 Client
                      |
          Authorization: Bearer TOKEN
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       User API    Order API   Payment API
          |           |           |
          +-----------+-----------+
                      |
              Validate Token
```

With asymmetric signing:

* The authentication service holds the private signing key.
* Resource servers receive trusted public keys.
* Each resource server verifies the signature independently.
* Each resource server validates its expected audience and authorization requirements.

This reduces the need to distribute a shared signing secret to every service.

A token intended for one service should not automatically be accepted by another service.

Use distinct audiences or appropriately scoped tokens for different resource servers.

# 🗁 Access Token and Authorization Freshness

JWT claims represent information captured when the token was issued.

For example, a token may contain:

```json
{
  "sub": "user-123",
  "role": "admin",
  "exp": 1795364100
}
```

If the user's role changes after issuance, the token may still contain the old role until it expires or is otherwise invalidated.

This is an authorization freshness problem.

Possible solutions:

* Use short-lived access tokens.
* Check current permissions from a database.
* Maintain token or user authorization versions.
* Revoke affected tokens.
* Use opaque tokens with centralized introspection.

For highly sensitive operations, consider checking current authorization state rather than relying exclusively on potentially stale token claims.

# 🗁 Access Token Security Best Practices

* Use short-lived access tokens.
* Protect tokens as bearer credentials.
* Transmit tokens only over HTTPS.
* Verify signatures on protected requests.
* Validate issuer and audience.
* Enforce expiration.
* Restrict allowed algorithms.
* Use trusted signing keys.
* Separate authentication and authorization.
* Grant only necessary scopes.
* Avoid placing sensitive information in JWT payloads.
* Define a revocation strategy.
* Rotate signing keys securely.
* Avoid logging complete access tokens.
* Prevent token leakage through URLs and analytics.
* Use secure client-side storage appropriate to the architecture.
* Validate current permissions when stale claims could create security problems.

# 🗁 Common Access Token Mistakes

| Mistake | Better Approach |
| --- | --- |
| Using long-lived access tokens | Prefer short-lived tokens |
| Treating JWT payloads as secret | Remember signed payloads are readable |
| Accepting tokens without signature verification | Verify every protected request |
| Ignoring the audience claim | Validate the intended recipient |
| Trusting stale role claims indefinitely | Define authorization freshness rules |
| Granting excessive scopes | Follow least privilege |
| Using access tokens as refresh tokens | Keep token responsibilities separate |
| Storing tokens insecurely | Use an architecture-appropriate secure storage strategy |
| Assuming logout invalidates every JWT | Implement revocation or short lifetimes |
| Sharing one signing secret with every service | Consider asymmetric signing |
| Logging bearer tokens | Redact credentials |
| Confusing ID tokens with access tokens | Validate and use each token for its intended purpose |

# 🗁 Access Token Testing

Access-token functionality should be tested at both the authentication and resource-server levels.

**Token Issuance**

* Valid authentication produces an access token.
* Required claims are included.
* The token has the expected audience.
* The token has an expiration time.
* The configured signing key is used.

**Token Verification**

* Valid tokens are accepted.
* Invalid signatures are rejected.
* Expired tokens are rejected.
* Tokens with an unexpected issuer are rejected.
* Tokens with an unexpected audience are rejected.
* Unsupported algorithms are rejected.
* Missing required claims are rejected.

**Authorization**

* Requests with required scopes are accepted.
* Requests without required scopes are rejected.
* Users cannot gain privileges by modifying token contents.
* Revoked tokens follow the configured revocation behavior.

**Operational Security**

* Tokens are not exposed in logs.
* Signing keys are not committed to source control.
* Key rotation works correctly.
* Authentication failures do not expose internal cryptographic details.

# 🗁 Key Takeaways

* An access token is a credential used to access protected resources.
* JWT is one possible access-token format; opaque tokens are another.
* Access tokens and ID tokens have different purposes.
* Access tokens should generally be short-lived.
* Bearer tokens must be protected because possession may grant access.
* JWT claims can represent identity, audience, expiration, and granted scopes.
* Resource servers must verify signatures and validate claims.
* Authentication and authorization must remain separate.
* Token revocation and key rotation should be part of the architecture.
* Access tokens should grant only the permissions required by the client.
* Secure token storage and HTTPS are essential.
* Current authorization state may need to be checked when token claims become stale.
