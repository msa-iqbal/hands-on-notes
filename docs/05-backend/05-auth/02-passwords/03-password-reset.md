# Password Reset

Password reset is an authentication feature that allows users to regain access to their accounts when they forget their passwords or need to replace compromised credentials.

A secure password reset system verifies that the person requesting the reset controls an authorized recovery channel, such as a registered email address or phone number.

The application then issues a temporary, single-use reset token that allows the user to create a new password.

Password reset is a security-sensitive workflow because an attacker who can exploit it may gain complete control over another user's account.

# 🗁 What Is Password Reset?

Password reset allows an authenticated or unauthenticated user to replace an existing password through a controlled recovery process.

A typical password reset workflow looks like this:

```text
User Requests Password Reset
          |
          v
Submit Registered Email
          |
          v
Generate Secure Reset Token
          |
          v
Store Token Hash and Expiration
          |
          v
Send Reset Link
          |
          v
User Opens Reset Link
          |
          v
Validate Reset Token
          |
          v
Submit New Password
          |
          v
Validate Password Policy
          |
          v
Hash New Password
          |
          v
Update User Password
          |
          v
Invalidate Reset Token
          |
          v
Password Reset Complete
```

The user should never receive the original password because the application must not store plaintext passwords.

# 🗁 Why Password Reset Is Important

Users may lose access to their accounts for several reasons:

* Forgotten passwords.
* Lost access to password managers.
* Suspected credential compromise.
* Security incidents.
* Required credential replacement.
* Administrative recovery processes.

A secure password reset mechanism provides account recovery without weakening authentication security.

It should ensure that only someone who controls an authorized recovery channel can replace the account password.

# 🗁 Password Reset vs Password Change

Password reset and password change are related but different operations.

| Feature | Password Reset | Password Change |
| --- | --- | --- |
| Typical situation | User forgot their password | User wants to update an existing password |
| Existing password required | Usually no | Usually yes |
| Authentication | Usually unauthenticated recovery flow | Usually authenticated session |
| Verification | Recovery token or another recovery factor | Current password or reauthentication |
| Main purpose | Restore account access | Update an existing credential |
| Security mechanism | Single-use, expiring recovery token | Authenticated and authorized request |

A password reset should not automatically be treated as proof of a fully authenticated session.

After recovery, the application should apply its normal authentication and session-management rules.

# 🗁 Password Reset Token

A password reset token is a temporary, unpredictable secret that authorizes a password reset operation.

The application generates the token using a cryptographically secure random number generator.

Example:

```javascript
import { randomBytes } from "node:crypto";

const token = randomBytes(32).toString("hex");

console.log(token);
```

The generated token contains 32 random bytes, represented as 64 hexadecimal characters.

A reset token should have these properties:

* Cryptographically unpredictable.
* Sufficiently long.
* Associated with one user.
* Short-lived.
* Single-use.
* Invalidated after successful use.
* Protected from unauthorized access.

Never generate reset tokens using `Math.random()`.

# 🗁 Why Reset Tokens Must Be Random

Predictable reset tokens can allow attackers to guess another user's recovery token.

Weak examples include:

```text
user123-reset
123456
username-timestamp
email-address-2026
```

These values are predictable and should never be used as recovery tokens.

Use Node.js cryptographic randomness:

```javascript
import { randomBytes } from "node:crypto";

function generateResetToken() {
  return randomBytes(32).toString("base64url");
}
```

The `base64url` encoding produces a URL-friendly representation.

# 🗁 Reset Token Hashing

A reset token is a bearer secret: anyone who possesses a valid token may be able to reset the associated account's password.

Therefore, the application should avoid storing the original reset token in the database.

Instead, store a cryptographic hash of the token.

Example:

```javascript
import { createHash, randomBytes } from "node:crypto";

function generateResetToken() {
  return randomBytes(32).toString("base64url");
}

function hashResetToken(token) {
  return createHash("sha256")
    .update(token)
    .digest("hex");
}

const token = generateResetToken();

const tokenHash = hashResetToken(token);
```

Store `tokenHash` in the database and send the original `token` to the user.

When the user submits the token, hash it again and compare the result with the stored hash.

A fast cryptographic hash such as SHA-256 is appropriate for a high-entropy random reset token. Unlike human-selected passwords, a properly generated 256-bit token cannot feasibly be guessed through ordinary password dictionaries.

# 🗁 Reset Token Expiration

A reset token should remain valid only for a limited period.

Example:

```javascript
const expiresAt = new Date(
  Date.now() + 15 * 60 * 1000
);
```

This example sets an expiration time of 15 minutes.

The exact lifetime should reflect the application's security requirements and recovery experience.

A reset token must be rejected when:

* It has expired.
* It has already been used.
* It does not match the stored token hash.
* It has been revoked.
* Its associated account no longer exists or is no longer eligible for recovery.

Expiration must be checked on the backend, not only in the frontend.

# 🗁 Password Reset Database Structure

A dedicated reset-token table is useful when an application needs to track token expiration, consumption, and revocation.

Example:

```sql
CREATE TABLE password_reset_tokens (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    token_hash VARCHAR(64) NOT NULL UNIQUE,
    expires_at TIMESTAMP NOT NULL,
    used_at TIMESTAMP NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A user table may contain:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    password_changed_at TIMESTAMP NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Important fields:

| Field | Purpose |
| --- | --- |
| `user_id` | Identifies the account |
| `token_hash` | Stores the hashed reset token |
| `expires_at` | Defines token expiration |
| `used_at` | Records successful consumption |
| `created_at` | Records token creation |
| `password_changed_at` | Tracks the most recent password update |

The foreign key and indexes should be designed according to the database and application requirements.

# 🗁 Requesting a Password Reset

The user submits the email address associated with the account.

Example request:

```http
POST /auth/forgot-password
Content-Type: application/json
```

Request body:

```json
{
  "email": "user@example.com"
}
```

The backend should:

* Validate the email input.
* Apply rate limiting.
* Find the account if it exists.
* Generate a secure reset token.
* Hash the token.
* Store the token hash and expiration.
* Send a reset link through the registered recovery channel.
* Return a generic response.

Example response:

```json
{
  "message": "If an account exists for this email, password reset instructions will be sent."
}
```

The response should be the same whether the email address exists or not.

This helps prevent account enumeration.

# 🗁 Preventing Account Enumeration

Account enumeration occurs when an attacker discovers which email addresses are registered in an application.

An insecure implementation may respond differently:

```json
{
  "message": "User not found"
}
```

This reveals that the email address is not registered.

A safer response is:

```json
{
  "message": "If an account exists for this email, password reset instructions will be sent."
}
```

Additional considerations:

* Use consistent response status codes.
* Avoid obvious timing differences between existing and nonexistent accounts.
* Apply rate limits by IP address and account identifier.
* Avoid exposing internal account information.
* Monitor unusual recovery activity.

The application should not disclose whether a particular account exists.

# 🗁 Generating a Password Reset Link

A reset link contains the original token.

Example:

```text
https://example.com/reset-password?token=RANDOM_RESET_TOKEN
```

The frontend extracts the token and submits it with the new password.

Example URL construction:

```javascript
function createResetLink(token) {
  const url = new URL(
    "/reset-password",
    "https://example.com"
  );

  url.searchParams.set("token", token);

  return url.toString();
}
```

Use a trusted, configured application origin rather than constructing recovery URLs from an untrusted request `Host` header.

The reset page should use HTTPS.

# 🗁 Sending Reset Emails

A password reset email should contain the recovery link and concise instructions.

Example:

```text
Subject: Reset Your Password

Hello,

We received a request to reset your password.

Use the following link to choose a new password:

https://example.com/reset-password?token=YOUR_TOKEN

This link expires after the configured validity period
and can only be used once.

If you did not request this change, you can ignore
this email.

Thank you.
```

Email security considerations:

* Send the email only to the registered address.
* Use HTTPS links.
* Keep the token confidential.
* Avoid including the user's existing password.
* Do not send reset tokens to application logs.
* Avoid including unnecessary personal information.
* Never send a new password by email.
* Use a trusted email delivery provider.

The email service should receive the original token only as necessary to deliver the recovery message.

# 🗁 Reset Token Verification

When the user opens the reset page and submits the token, the backend must validate it.

The verification process should check:

* Whether the token exists.
* Whether the token hash matches.
* Whether it has expired.
* Whether it has already been consumed.
* Whether the associated account is still eligible.

Example:

```javascript
import { createHash } from "node:crypto";

function hashResetToken(token) {
  return createHash("sha256")
    .update(token)
    .digest("hex");
}

async function findValidResetToken(token) {
  const tokenHash = hashResetToken(token);

  const record = await resetTokenRepository.findByHash(
    tokenHash
  );

  if (!record) {
    return null;
  }

  if (record.usedAt) {
    return null;
  }

  if (record.expiresAt <= new Date()) {
    return null;
  }

  return record;
}
```

This example demonstrates validation logic. A production implementation must perform token validation and consumption atomically with the password update.

# 🗁 Submitting a New Password

After the reset token is verified, the user submits a new password.

Example request:

```http
POST /auth/reset-password
Content-Type: application/json
```

Request body:

```json
{
  "token": "RANDOM_RESET_TOKEN",
  "password": "myNewSecurePassword123"
}
```

The backend should:

* Validate request input.
* Verify the reset token.
* Check token expiration and usage.
* Apply the password policy.
* Hash the new password using the configured password-hashing algorithm.
* Update the user's password.
* Mark the reset token as consumed.
* Revoke other outstanding reset tokens.
* Apply the application's session-revocation policy.
* Notify the user about the successful password change.

# 🗁 Updating the Password

Use a password-hashing algorithm such as Argon2id to generate the new password hash.

Example:

```javascript
import argon2 from "argon2";

async function hashNewPassword(password) {
  return argon2.hash(password, {
    type: argon2.argon2id,
    memoryCost: 65536,
    timeCost: 3,
    parallelism: 4
  });
}
```

Store the resulting hash in the user's `password_hash` field.

Never store the new plaintext password.

# 🗁 Atomic Password Reset

Password reset involves multiple related database operations.

For example:

* Update the password hash.
* Mark the reset token as used.
* Revoke other active reset tokens.
* Update the password-change timestamp.

These operations should be performed within a database transaction.

Conceptual example:

```javascript
async function completePasswordReset(tokenRecord, passwordHash) {
  await database.transaction(async (transaction) => {
    await transaction.users.update({
      id: tokenRecord.userId,
      data: {
        passwordHash,
        passwordChangedAt: new Date()
      }
    });

    await transaction.passwordResetTokens.update({
      id: tokenRecord.id,
      data: {
        usedAt: new Date()
      }
    });

    await transaction.passwordResetTokens.revokeOthers({
      userId: tokenRecord.userId,
      exceptId: tokenRecord.id
    });
  });
}
```

This is illustrative repository pseudocode. The actual implementation depends on the database and ORM.

A critical requirement is that token validation and consumption must be protected against concurrent requests.

Two simultaneous requests using the same reset token must not both succeed.

A robust implementation uses an atomic conditional update, row locking, or an equivalent transaction-safe mechanism.

For example, a token-consumption operation can require:

```sql
UPDATE password_reset_tokens
SET used_at = CURRENT_TIMESTAMP
WHERE token_hash = $1
  AND used_at IS NULL
  AND expires_at > CURRENT_TIMESTAMP
RETURNING user_id;
```

The application should continue only if exactly one valid row was consumed, and the password update must be part of the same transaction.

# 🗁 Complete Password Reset Service

The following example demonstrates the main operations using Node.js, Argon2id, and repository abstractions.

```javascript
import {
  createHash,
  randomBytes
} from "node:crypto";

import argon2 from "argon2";

function generateResetToken() {
  return randomBytes(32).toString("base64url");
}

function hashResetToken(token) {
  return createHash("sha256")
    .update(token)
    .digest("hex");
}

async function requestPasswordReset(email) {
  const user = await userRepository.findByEmail(email);

  // Keep the external response identical for existing
  // and nonexistent accounts.
  if (!user) {
    return;
  }

  const token = generateResetToken();
  const tokenHash = hashResetToken(token);

  const expiresAt = new Date(
    Date.now() + 15 * 60 * 1000
  );

  await resetTokenRepository.create({
    userId: user.id,
    tokenHash,
    expiresAt
  });

  const resetUrl = new URL(
    "/reset-password",
    process.env.FRONTEND_URL
  );

  resetUrl.searchParams.set("token", token);

  await emailService.sendPasswordReset({
    email: user.email,
    resetUrl: resetUrl.toString()
  });
}

async function resetPassword(token, newPassword) {
  const tokenHash = hashResetToken(token);

  const passwordHash = await argon2.hash(newPassword, {
    type: argon2.argon2id,
    memoryCost: 65536,
    timeCost: 3,
    parallelism: 4
  });

  return database.transaction(async (transaction) => {
    const tokenRecord =
      await transaction.passwordResetTokens.consumeIfValid(
        tokenHash
      );

    if (!tokenRecord) {
      throw new Error("Invalid or expired reset token");
    }

    await transaction.users.update({
      id: tokenRecord.userId,
      data: {
        passwordHash,
        passwordChangedAt: new Date()
      }
    });

    await transaction.passwordResetTokens.revokeOthers({
      userId: tokenRecord.userId,
      exceptId: tokenRecord.id
    });

    await transaction.sessions.revokeAllForUser(
      tokenRecord.userId
    );

    return true;
  });
}
```

The repository methods in this example are application abstractions, not built-in Node.js or database APIs.

The transaction must ensure that token consumption, password update, and session revocation are handled consistently. If session revocation occurs in a separate system, use a reliable post-commit mechanism such as an outbox event.

The password policy must also be validated before hashing the new password.

# 🗁 Password Reset API Endpoints

A typical password recovery API may expose:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/auth/forgot-password` | Request a reset link |
| POST | `/auth/reset-password` | Set a new password using a valid token |
| POST | `/auth/change-password` | Change password for an authenticated user |

The exact route design depends on the application's API conventions.

Keep password reset and authenticated password change as separate operations because their authorization requirements differ.

# 🗁 Password Reset and Session Management

Changing a password does not automatically invalidate existing sessions unless the application explicitly implements that behavior.

Consider the following scenario:

* A user's password is compromised.
* The user resets the password.
* An attacker still has a valid session token.
* The attacker continues accessing the account.

To reduce this risk, password reset should generally trigger a session-revocation policy.

Possible approaches:

**Revoke all sessions**

Invalidate all active sessions for the account.

**Increment a token version**

Store a token version on the user record and compare it during authentication.

Example:

```javascript
const user = {
  id: "user-123",
  tokenVersion: 3
};
```

When the password is reset:

```javascript
await userRepository.update(user.id, {
  tokenVersion: user.tokenVersion + 1
});
```

Tokens issued with the previous version can then be rejected by the application.

**Use session versioning or revocation records**

Maintain server-side session state or a revocation mechanism that allows active credentials to be invalidated.

The correct approach depends on whether the application uses server-side sessions, JWTs, refresh tokens, or another authentication mechanism.

# 🗁 Password Reset Security

Password reset endpoints are attractive targets because they provide an alternative route into user accounts.

Important protections include:

**Token Security**

* Use cryptographically secure random tokens.
* Store only token hashes.
* Set a short expiration period.
* Make tokens single-use.
* Revoke previous outstanding tokens when appropriate.
* Prevent concurrent token reuse.

**Request Security**

* Apply rate limiting.
* Use generic responses.
* Validate all request data.
* Prevent account enumeration.
* Avoid logging tokens and passwords.
* Restrict request-body size.

**Link Security**

* Use HTTPS.
* Use a trusted application origin.
* Avoid open redirects.
* Prevent reset tokens from leaking through analytics and third-party resources.
* Configure the reset page with an appropriate restrictive Content Security Policy and a `Referrer-Policy` such as `no-referrer`.

**Password Security**

* Enforce the current password policy.
* Hash the new password with an appropriate password-hashing algorithm.
* Never email plaintext passwords.
* Do not automatically authenticate the user unless the application's security design explicitly supports it.

# 🗁 Reset Token Leakage

Reset tokens should be treated as credentials.

They can accidentally leak through:

* Application logs.
* Browser history.
* Analytics systems.
* Third-party scripts.
* Referrer headers.
* Email security scanners.
* Monitoring and error-reporting systems.

Recommended mitigations:

* Do not log full reset URLs.
* Avoid loading unnecessary third-party resources on reset pages.
* Set a restrictive referrer policy.
* Use HTTPS everywhere.
* Redact token parameters from request logging.
* Remove the token from the visible URL after it has been securely captured, where practical.
* Consume the token promptly and invalidate it after successful use.

A reset token in a URL is convenient for email-based recovery, but its exposure must be carefully controlled.

# 🗁 Password Reset Rate Limiting

Attackers may abuse password reset endpoints to:

* Send large volumes of recovery emails.
* Enumerate user accounts.
* Consume application resources.
* Harass users through repeated recovery messages.

Apply rate limits to:

* Reset requests by IP address.
* Reset requests by normalized account identifier.
* Token verification attempts.
* Password reset completion attempts.

Example conceptual policy:

```javascript
const resetRateLimit = {
  windowMs: 15 * 60 * 1000,
  maxRequests: 5
};
```

This example is illustrative. Production limits should be based on the application's traffic and abuse model.

Distributed applications should use a shared rate-limit store rather than relying only on in-memory counters.

# 🗁 Password Reset Notifications

After a successful password reset, notify the account owner through a registered recovery channel.

Example:

```text
Subject: Your Password Has Been Changed

Hello,

The password for your account has been changed successfully.

If you made this change, no further action is required.

If you did not make this change, contact our support team
immediately.

Thank you.
```

The notification should not contain:

* The new password.
* The previous password.
* The reset token.
* Sensitive authentication information.

A notification is useful because it can alert the legitimate account owner to an unexpected recovery event.

# 🗁 Password Reset Failure Handling

The application should handle recovery failures without exposing sensitive internal details.

Possible failures:

| Situation | Expected Behavior |
| --- | --- |
| Unknown email address | Return generic request response |
| Invalid token | Reject reset |
| Expired token | Reject reset |
| Already-used token | Reject reset |
| Invalid new password | Return password-policy validation error |
| Database failure | Roll back transaction |
| Email delivery failure | Record and handle delivery failure safely |
| Concurrent token reuse | Allow only one successful operation |

Avoid revealing whether a token belongs to a particular user.

For email delivery failures, consider retry mechanisms and operational monitoring without exposing the original token in logs.

# 🗁 Password Reset Testing

Password reset requires unit, integration, and security-focused testing.

**Token generation**

* Tokens are generated using cryptographically secure randomness.
* Tokens have sufficient entropy.
* Different requests generate different tokens.
* Stored token values are hashes rather than plaintext.

**Token validation**

* Valid tokens are accepted.
* Invalid tokens are rejected.
* Expired tokens are rejected.
* Used tokens are rejected.
* Revoked tokens are rejected.

**Password update**

* Valid new passwords are accepted.
* Invalid passwords are rejected.
* The stored password is a hash.
* The original password no longer authenticates.
* The new password authenticates successfully.

**Concurrency**

* Two simultaneous requests cannot consume the same token successfully.
* A failed database transaction does not leave inconsistent state.
* Token consumption and password update are atomic.

**Security**

* Unknown email addresses receive generic responses.
* Rate limits are enforced.
* Reset tokens do not appear in logs.
* Existing sessions follow the configured revocation policy.
* Recovery notifications are delivered appropriately.

# 🗁 Common Password Reset Mistakes

| Mistake | Better Approach |
| --- | --- |
| Generating predictable tokens | Use cryptographically secure randomness |
| Using `Math.random()` | Use `node:crypto` |
| Storing plaintext reset tokens | Store token hashes |
| Allowing tokens to remain valid indefinitely | Enforce expiration |
| Reusing tokens | Make tokens single-use |
| Updating passwords without token verification | Verify authorization first |
| Allowing concurrent token consumption | Use atomic database operations |
| Revealing whether an email exists | Return generic responses |
| Sending passwords through email | Send temporary reset links |
| Logging reset tokens | Redact sensitive values |
| Ignoring active sessions | Apply a session-revocation policy |
| Accepting passwords without validation | Enforce the password policy |
| Trusting frontend token validation | Validate tokens on the backend |

# 🗁 Key Takeaways

* Password reset provides a secure account recovery mechanism.
* Reset tokens should be generated using cryptographically secure randomness.
* Store only a hash of the reset token.
* A high-entropy random token can safely use a fast cryptographic hash such as SHA-256 for storage.
* Reset tokens must expire and be single-use.
* Account enumeration should be prevented through generic responses.
* New passwords must follow the application's password policy.
* Store the new password using Argon2id or another appropriate password-hashing algorithm.
* Token consumption and password updates should be atomic.
* Password reset should trigger an appropriate session-revocation policy.
* Never expose reset tokens or passwords through logs, analytics, or third-party resources.
* Notify users when their passwords have been changed.
