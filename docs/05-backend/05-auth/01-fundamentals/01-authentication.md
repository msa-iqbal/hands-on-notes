# Authentication

Authentication is the process of verifying the identity of a user, application, service, or system before granting access to protected resources.

In backend development, authentication answers a fundamental question:

**Who or what is making this request?**

For example, when a user logs into an application using an email address and password, the backend verifies the supplied credentials against the account's stored authentication data. If verification succeeds, the application establishes an authenticated context, usually through a session or token.

Authentication is a foundational part of application security. It works alongside authorization, which determines what an authenticated identity is allowed to do.

# 🗁 What Is Authentication?

Authentication is the process of proving that an identity belongs to the entity attempting to access a system.

An identity may represent:

* A human user.
* A backend service.
* A mobile application.
* A machine or device.
* An automated process.
* An external identity provider.

Consider a user logging into an application:

```text
User
  |
  | Email + Password
  v
Backend
  |
  | Verify Credentials
  v
Authentication Result
  |
  +---- Invalid ----> Reject Request
  |
  +---- Valid ------> Establish Authenticated Context
```

The backend does not simply trust the email address supplied by the user. It verifies evidence that the requester controls the account.

# 🗁 Goals of Authentication

Authentication provides several important security capabilities:

* **Identity verification:** Establishes which user or system is making a request.
* **Account protection:** Prevents unauthorized users from accessing another user's account.
* **Access control foundation:** Provides identity information that authorization systems can use.
* **Accountability:** Makes it possible to associate actions with authenticated identities.
* **Personalization:** Allows applications to retrieve user-specific information and preferences.
* **Security monitoring:** Helps detect suspicious login attempts and unusual account activity.

Authentication does not automatically determine whether a user can access a particular resource. That responsibility belongs to authorization.

# 🗁 Identification vs Authentication vs Authorization

These three concepts are related but have different responsibilities.

| Concept | Question | Example |
| --- | --- | --- |
| Identification | Who are you claiming to be? | Entering an email address |
| Authentication | Can you prove that identity? | Providing a valid password |
| Authorization | What are you allowed to do? | Checking whether you can delete a user |

Example:

A user enters:

```text
Email: user@example.com
Password: ********
```

The application performs the following operations:

* Identification: The user claims to be `user@example.com`.
* Authentication: The backend verifies the password.
* Authorization: The backend checks whether the authenticated user has permission to access the requested resource.

A successful login does not mean that the user has permission to perform every operation.

# 🗁 Authentication Lifecycle

A typical authentication lifecycle includes several stages.

**Registration**

The user creates an account and provides the required identity information and credentials.

The backend validates the information, checks account uniqueness where appropriate, securely hashes passwords, and stores the account.

**Credential verification**

The user submits credentials during login.

The backend verifies the submitted credentials against the stored authentication data.

**Authentication establishment**

After successful verification, the backend establishes an authenticated context.

Common approaches include:

* Server-side sessions.
* Signed access tokens.
* Opaque access tokens.

**Request authentication**

The client sends authentication information with subsequent requests.

The backend verifies the session or token and identifies the authenticated principal.

**Authorization**

The application checks whether the authenticated principal can perform the requested operation.

**Logout and revocation**

The application invalidates the session or revokes the relevant authentication credentials.

**Account recovery**

When users lose access to their credentials, the application provides a secure recovery process.

```text
Registration
     |
     v
Credential Storage
     |
     v
Login
     |
     v
Credential Verification
     |
     v
Session / Token Issuance
     |
     v
Authenticated Requests
     |
     v
Authorization Checks
     |
     v
Logout / Expiration / Revocation
```

# 🗁 Authentication Factors

An authentication factor is a category of evidence used to verify an identity.

The traditional categories are:

**Knowledge factor**

Something the user knows.

Examples:

* Password.
* PIN.
* Security passphrase.

**Possession factor**

Something the user possesses.

Examples:

* Hardware security key.
* Authenticator application.
* Registered mobile device.
* Cryptographic authentication device.

**Inherence factor**

Something the user physically or behaviorally is.

Examples:

* Fingerprint.
* Facial recognition.
* Iris recognition.
* Voice characteristics.

Authentication can use one or multiple factors.

# 🗁 Single-Factor Authentication

Single-factor authentication uses one category of authentication evidence.

Example:

```text
Email + Password
```

Both the email address and password are submitted, but the password is the authentication factor. The email address identifies the account.

Single-factor authentication is simple to implement but provides less protection if the credential is compromised.

# 🗁 Two-Factor Authentication and MFA

Two-factor authentication (2FA) requires two distinct authentication factors.

Multi-factor authentication (MFA) requires two or more distinct authentication factors.

Example:

```text
Password + Authenticator Application
```

* Password: Knowledge factor.
* Authenticator application: Possession factor.

Another example:

```text
Password + Hardware Security Key
```

Using two passwords does not constitute two-factor authentication because both belong to the same knowledge category.

Strong MFA should use independent factors so that compromising one factor does not automatically compromise the others.

# 🗁 Password-Based Authentication

Password-based authentication is one of the most common authentication mechanisms in web applications.

A typical login request contains:

```json
{
  "email": "user@example.com",
  "password": "user-secret-password"
}
```

The backend must never store the password in plaintext.

Instead, it stores a password hash produced by a password-hashing algorithm such as:

* Argon2id.
* bcrypt.

Password hashing is covered in detail in the dedicated password-hashing documentation.

A simplified login process looks like this:

```text
Client
  |
  | Email + Password
  v
Authentication Endpoint
  |
  | Find Account
  v
Stored Password Hash
  |
  | Verify Password
  v
Authentication Result
  |
  +---- Invalid ----> Reject Login
  |
  +---- Valid ------> Establish Session or Issue Token
```

The backend should also implement rate limiting, generic authentication errors, and protections against brute-force attacks and credential stuffing.

# 🗁 Secure Password Verification

Password verification should use a dedicated password-hashing library.

Example using Argon2:

```bash
npm install argon2
```

```javascript
import argon2 from "argon2";

async function verifyPassword(plainPassword, storedHash) {
  return argon2.verify(storedHash, plainPassword);
}
```

The stored password hash contains the parameters and salt information required by the library to verify the password.

Avoid using fast general-purpose hashes such as SHA-256 directly for password storage.

Password hashing, salting, work factors, and password storage policies are covered in the password documentation.

# 🗁 Login Flow

A secure login flow generally follows this sequence:

* Receive the login request over HTTPS.
* Validate the request structure and input types.
* Apply rate limiting and abuse protections.
* Look up the account using the supplied identifier.
* Verify the supplied password against the stored password hash.
* Check account status and any required additional authentication factors.
* Establish a session or issue authentication credentials.
* Record relevant security events.
* Return the appropriate response.

Example:

```javascript
import argon2 from "argon2";

async function login(email, password) {
  const user = await userRepository.findByEmail(email);

  if (!user) {
    throw new Error("Invalid email or password");
  }

  const passwordMatches = await argon2.verify(
    user.passwordHash,
    password
  );

  if (!passwordMatches) {
    throw new Error("Invalid email or password");
  }

  return {
    id: user.id,
    email: user.email
  };
}
```

This example illustrates credential verification only. A production login flow must also handle rate limiting, account status, MFA, session or token issuance, audit logging, and consistent error responses.

# 🗁 Preventing Account Enumeration

Account enumeration occurs when an attacker can determine whether an account exists by observing differences in authentication responses.

For example:

```text
Email does not exist.
```

versus:

```text
Password is incorrect.
```

These messages reveal whether an account is registered.

A safer response is:

```text
Invalid email or password.
```

The application should also avoid exposing account existence through noticeably different response behavior or timing.

Account enumeration can also occur through registration, password reset, and account recovery endpoints.

# 🗁 Session-Based Authentication

Session-based authentication maintains authentication state on the server.

After successful login:

* The server creates a session.
* The session is stored in a session store.
* The server generates a random session identifier.
* The client receives the identifier, commonly through a secure cookie.
* Subsequent requests include the session cookie.
* The server uses the identifier to retrieve and validate the session.

Example:

```text
Client
  |
  | Login Credentials
  v
Backend
  |
  | Verify Credentials
  v
Session Store
  |
  | Create Session
  v
Session ID
  |
  | Set-Cookie
  v
Client
  |
  | Subsequent Requests
  v
Backend
  |
  | Validate Session
  v
Authenticated User
```

A session identifier should be cryptographically random, unpredictable, and meaningless to the client.

The server should not trust identity information supplied directly by the client unless it has been authenticated through a trusted mechanism.

# 🗁 Session Cookies

A common approach is to store the session identifier in an HTTP cookie.

Example:

```http
Set-Cookie: sessionId=opaque-random-value; HttpOnly; Secure; SameSite=Lax; Path=/
```

Important cookie attributes:

| Attribute | Purpose |
| --- | --- |
| HttpOnly | Prevents JavaScript from reading the cookie |
| Secure | Sends the cookie only over HTTPS |
| SameSite | Controls cross-site cookie sending behavior |
| Path | Restricts the URL path where the cookie is sent |
| Max-Age | Defines the cookie lifetime |
| Expires | Defines an expiration date |

Cookie configuration must reflect the application's deployment and cross-origin requirements.

Session security and cookie configuration are covered in dedicated documentation.

# 🗁 Token-Based Authentication

Token-based authentication uses a credential presented by the client to prove that a request belongs to an authenticated context.

A common pattern is:

```http
Authorization: Bearer ACCESS_TOKEN
```

The backend validates the token and identifies the associated principal.

Tokens may be:

* Opaque tokens.
* Signed tokens such as JWTs.

A JWT is a token format, not a complete authentication system.

A secure token-based design must define:

* Token issuance.
* Token expiration.
* Token validation.
* Token storage and transmission.
* Refresh behavior.
* Revocation strategy.
* Authorization scope.

# 🗁 Access Tokens and Refresh Tokens

Many applications use two different token types.

**Access token**

An access token is presented to access protected resources.

It generally has a relatively short lifetime.

**Refresh token**

A refresh token is used to obtain a new access token without requiring the user to authenticate again.

Refresh tokens generally require stronger storage and lifecycle protections because they can maintain access for longer periods.

Example:

```text
User Login
    |
    v
Authentication Server
    |
    +----> Access Token
    |
    +----> Refresh Token
                 |
                 v
          Token Refresh
                 |
                 v
          New Access Token
```

Access-token and refresh-token implementation details are covered in the JWT documentation.

# 🗁 JWT Authentication Considerations

When validating a JWT, the backend should verify:

* Cryptographic signature.
* Allowed signing algorithm.
* Issuer (`iss`).
* Audience (`aud`).
* Expiration (`exp`).
* Not-before time (`nbf`), when used.
* Relevant application-specific claims.

The backend must not trust token contents merely because they can be decoded.

A signed JWT is not necessarily encrypted. Its payload is generally readable by anyone who possesses it.

JWT security and validation rules are covered in the dedicated JWT section.

# 🗁 API Key Authentication

API keys are commonly used to authenticate applications, integrations, and automated clients.

Example:

```http
X-API-Key: your-api-key
```

An API key can identify a client or grant access to specific API capabilities.

API keys should:

* Be generated using cryptographically secure randomness.
* Be transmitted over HTTPS.
* Be stored securely.
* Have appropriate scopes and permissions.
* Support rotation and revocation.
* Avoid unnecessary long-lived access.
* Be excluded from logs and error messages.

Where practical, store a hash of an API key rather than its plaintext value. During verification, hash the presented key and compare it securely with the stored representation.

API keys are not a replacement for user authentication when an application needs to establish an individual user's identity.

# 🗁 OAuth 2.0 and OpenID Connect

OAuth 2.0 and OpenID Connect are important standards used in modern authentication and authorization architectures.

They solve related but different problems.

**OAuth 2.0**

OAuth 2.0 is primarily an authorization framework. It allows a client application to obtain limited access to protected resources on behalf of a resource owner.

**OpenID Connect**

OpenID Connect (OIDC) is an identity layer built on top of OAuth 2.0.

It introduces standardized identity information and ID tokens to support user authentication.

Example:

```text
User
  |
  v
Application
  |
  v
Identity Provider
  |
  | Authenticate User
  v
ID Token + Access Token
  |
  v
Application
```

Do not treat an OAuth access token as an ID token. They have different purposes and validation requirements.

The complete OAuth 2.0 and OpenID Connect flows are covered in the dedicated OAuth documentation.

# 🗁 Multi-Factor Authentication Methods

Applications can support different MFA mechanisms.

**Time-Based One-Time Password (TOTP)**

TOTP generates short-lived numeric codes using a shared secret and the current time.

Authenticator applications commonly support this mechanism.

**Recovery codes**

Recovery codes provide an alternative way to regain account access when the primary MFA device is unavailable.

They should be generated securely, displayed carefully, and invalidated after use.

**Hardware security keys**

Hardware security keys provide possession-based authentication through cryptographic protocols.

**Passkeys and WebAuthn**

Passkeys use public-key cryptography and can provide phishing-resistant authentication.

WebAuthn is a web standard that allows websites to register and authenticate public-key credentials.

These methods are generally stronger against phishing than passwords and manually entered one-time codes.

# 🗁 Password Reset and Account Recovery

Account recovery is part of the authentication lifecycle.

A secure password-reset process should:

* Accept an account identifier.
* Return a generic response that does not reveal account existence.
* Generate a cryptographically secure random reset token.
* Associate the token with the account.
* Store a hash of the reset token.
* Set a short expiration period.
* Ensure the token can only be used once.
* Invalidate the token after successful password replacement.
* Notify the user about the password change.
* Consider invalidating existing sessions or refresh tokens.

Example reset flow:

```text
User Requests Password Reset
          |
          v
Generic Response
          |
          v
Generate Random Reset Token
          |
          v
Store Token Hash + Expiration
          |
          v
Send Reset Link
          |
          v
User Submits New Password
          |
          v
Validate Token
          |
          v
Update Password Hash
          |
          v
Invalidate Reset Token
```

Never use predictable identifiers, permanent reset links, or reusable reset tokens.

# 🗁 Logout and Credential Revocation

Logout behavior depends on the authentication mechanism.

For session-based authentication:

* Delete or invalidate the server-side session.
* Clear the session cookie.
* Reject subsequent requests using the invalidated session identifier.

For token-based authentication:

* Discard the access token on the client.
* Revoke or invalidate refresh tokens where supported.
* Use a revocation strategy for access tokens when immediate invalidation is required.

A stateless JWT may remain valid until expiration unless the system implements additional revocation mechanisms.

Clearing a token from the browser does not invalidate a copy already obtained by an attacker.

# 🗁 Authentication in Express

Authentication logic should be separated from route handlers and implemented through reusable services and middleware.

Example using Express and an authentication middleware:

```javascript
import express from "express";

const app = express();

app.use(express.json());

function authenticate(req, res, next) {
  const authorization = req.headers.authorization;

  if (!authorization?.startsWith("Bearer ")) {
    return res.status(401).json({
      message: "Authentication required"
    });
  }

  const token = authorization.slice(7);

  try {
    const user = verifyAccessToken(token);

    req.user = user;

    next();
  } catch {
    return res.status(401).json({
      message: "Invalid or expired credentials"
    });
  }
}

app.get("/profile", authenticate, (req, res) => {
  res.json({
    user: req.user
  });
});
```

`verifyAccessToken()` represents a trusted token-verification implementation. It must validate the signature, algorithm, issuer, audience, expiration, and required claims.

Do not replace it with simple token decoding.

The middleware establishes an authenticated user context. Authorization should still be performed before protected operations.

# 🗁 Authentication in NestJS

NestJS commonly implements authentication using guards and providers.

A guard can verify credentials and attach the authenticated user to the request.

Example:

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable,
  UnauthorizedException
} from "@nestjs/common";

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(
    private readonly authService: AuthService
  ) {}

  async canActivate(
    context: ExecutionContext
  ): Promise<boolean> {
    const request = context
      .switchToHttp()
      .getRequest();

    const authorization =
      request.headers.authorization;

    if (!authorization?.startsWith("Bearer ")) {
      throw new UnauthorizedException();
    }

    const token = authorization.slice(7);

    try {
      request.user =
        await this.authService.verifyAccessToken(token);

      return true;
    } catch {
      throw new UnauthorizedException();
    }
  }
}
```

The `AuthService` should use a trusted token-verification library or identity provider integration.

Apply the guard to protected controllers or routes:

```typescript
import {
  Controller,
  Get,
  Req,
  UseGuards
} from "@nestjs/common";

@Controller("profile")
@UseGuards(AuthGuard)
export class ProfileController {
  @Get()
  getProfile(@Req() request: any) {
    return request.user;
  }
}
```

In a production application, use appropriate request types rather than `any`, and keep authentication, authorization, and business logic separated.

# 🗁 Authentication Security Best Practices

**Protect credentials**

* Never store plaintext passwords.
* Use Argon2id or bcrypt for password hashing.
* Never expose passwords, tokens, or API keys in logs.
* Use secure secret management for signing keys and application secrets.

**Protect communication**

* Enforce HTTPS.
* Avoid transmitting credentials through URL query parameters.
* Use secure cookie configuration.
* Validate authentication credentials on the server.

**Protect login endpoints**

* Apply rate limiting.
* Detect brute-force attacks.
* Detect credential stuffing.
* Use generic authentication error messages.
* Consider breached-password detection.
* Monitor suspicious login patterns.

**Protect sessions and tokens**

* Use cryptographically secure random identifiers.
* Rotate sessions after authentication and privilege changes.
* Set appropriate expiration times.
* Implement refresh-token rotation where applicable.
* Revoke compromised credentials.
* Avoid storing sensitive authentication credentials in insecure browser storage.

**Protect sensitive operations**

Require reauthentication or additional verification for operations such as:

* Changing passwords.
* Changing email addresses.
* Disabling MFA.
* Modifying payment information.
* Performing high-risk administrative actions.

**Protect authentication workflows**

* Secure registration and account recovery.
* Prevent account enumeration.
* Invalidate reset tokens after use.
* Notify users about important account changes.
* Record security-relevant authentication events.

# 🗁 Authentication Testing

Authentication should be tested under both normal and adversarial conditions.

**Successful authentication**

* Valid credentials.
* Valid MFA verification.
* Valid session or access token.

**Failed authentication**

* Incorrect password.
* Unknown account.
* Missing credentials.
* Malformed token.
* Invalid token signature.
* Expired token.
* Revoked session.
* Disabled account.

**Security behavior**

* Repeated failed login attempts.
* Account enumeration attempts.
* Credential stuffing simulations.
* Session fixation attempts.
* Session expiration.
* Refresh-token reuse.
* Password-reset token reuse.
* Unauthorized access after logout.

**Integration behavior**

* Authentication middleware.
* NestJS authentication guards.
* Protected API endpoints.
* Authentication provider integration.
* Session or token revocation.
* MFA verification and recovery.

Tests should verify not only that valid users can authenticate but also that invalid or compromised credentials cannot establish an authenticated context.

# 🗁 Common Authentication Mistakes

| Mistake | Better Approach |
| --- | --- |
| Storing plaintext passwords | Use Argon2id or bcrypt |
| Using SHA-256 directly for passwords | Use a dedicated password-hashing algorithm |
| Returning different login errors for unknown users | Use generic authentication errors |
| Storing long-lived tokens insecurely | Use appropriate secure storage and token lifetimes |
| Trusting decoded JWT payloads | Verify signatures and required claims |
| Treating API keys as user identities | Use an appropriate user authentication mechanism |
| Ignoring logout and revocation | Define credential invalidation behavior |
| Using only passwords for sensitive accounts | Support MFA and phishing-resistant methods |
| Implementing cryptography manually | Use established security libraries |
| Confusing authentication with authorization | Enforce both independently |

# 🗁 Key Takeaways

* Authentication verifies the identity of a user, application, service, or system.
* Identification establishes the claimed identity; authentication verifies it.
* Authorization determines what an authenticated identity can access.
* Authentication can use knowledge, possession, and inherence factors.
* MFA combines distinct authentication factors.
* Passwords must be securely hashed using algorithms such as Argon2id or bcrypt.
* Session-based authentication maintains authentication state on the server.
* Token-based authentication uses credentials presented with requests.
* JWT is a token format, not a complete authentication system.
* OAuth 2.0 focuses on delegated authorization, while OpenID Connect adds an identity layer.
* Secure account recovery, logout, expiration, and revocation are essential parts of authentication.
* Authentication should be implemented using established libraries, secure defaults, and defense-in-depth practices.
