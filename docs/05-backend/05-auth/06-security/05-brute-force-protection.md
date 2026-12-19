# Brute Force Protection

A brute force attack is a security attack in which an attacker repeatedly attempts different credentials, passwords, or authentication values until a valid combination is discovered.

Attackers commonly target:

* Login forms.
* Password reset endpoints.
* Multi-factor authentication (MFA) verification.
* One-time password (OTP) endpoints.
* API authentication endpoints.
* Account recovery mechanisms.
* Administrative interfaces.

For example, an attacker may repeatedly attempt to authenticate using different passwords:

```text
admin@example.com : password123
admin@example.com : admin123
admin@example.com : welcome123
admin@example.com : qwerty123
admin@example.com : ...
```

If the application allows unlimited attempts without appropriate protection, an attacker may eventually discover a valid password.

Brute force protection introduces controls that make repeated authentication attempts difficult, expensive, or detectable.

# 🗁 How Brute Force Attacks Work

Consider an application with a login endpoint:

```http
POST /api/auth/login
```

Request:

```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

An attacker can automate repeated requests:

```javascript
for (const password of passwords) {
  await fetch("https://api.example.com/api/auth/login", {
    method: "POST",

    headers: {
      "Content-Type": "application/json",
    },

    body: JSON.stringify({
      email: "user@example.com",
      password,
    }),
  });
}
```

The attacker continues until:

* A valid password is discovered.
* The account becomes temporarily locked.
* The source IP is rate-limited.
* The application detects suspicious activity.
* Another security control interrupts the attack.

The effectiveness of the attack depends on password strength, authentication controls, available computing resources, and the application's resistance to repeated attempts.

# 🗁 Types of Brute Force Attacks

**Simple Brute Force Attack**

The attacker systematically tries many possible passwords for a particular account.

Example:

```text
Password: aaaaaa
Password: aaaaab
Password: aaaaac
Password: aaaaad
```

This approach can require an enormous number of attempts when passwords are sufficiently long and unpredictable.

**Dictionary Attack**

The attacker uses a predefined collection of commonly used passwords.

Example:

```text
password
password123
admin123
welcome123
letmein
```

Dictionary attacks are effective against users who choose predictable passwords.

**Credential Stuffing**

The attacker uses username and password combinations obtained from previous data breaches.

The attacker attempts those credentials against other websites, relying on password reuse.

Example:

```text
Previously leaked:
user@example.com : example-password
```

The attacker tests the same combination on multiple services.

Credential stuffing is different from guessing passwords because the attacker already has candidate credentials.

**Password Spraying**

The attacker tries a small number of common passwords against many accounts.

Example:

```text
password123:
  user1@example.com
  user2@example.com
  user3@example.com

welcome123:
  user1@example.com
  user2@example.com
  user3@example.com
```

This approach attempts to avoid triggering account-specific lockout thresholds.

**Distributed Brute Force Attack**

The attacker distributes requests across multiple IP addresses, devices, or networks.

This makes IP-based rate limiting less effective because the requests do not originate from one identifiable source.

# 🗁 Why Brute Force Protection Is Important

Without sufficient protection, an authentication system may be vulnerable to:

* Unauthorized account access.
* Account takeover.
* Password guessing.
* Credential stuffing.
* Automated account discovery.
* OTP guessing.
* Authentication service resource exhaustion.
* Repeated password-reset abuse.
* Increased infrastructure costs.

Brute force protection helps preserve account security and authentication service availability.

# 🗁 Rate Limiting

Rate limiting restricts how many requests a client can make within a specified period.

For example:

```text
Maximum login attempts: 5
Time window: 15 minutes
```

Once the limit is reached, the application temporarily rejects additional requests.

Example response:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 900
Content-Type: application/json
```

```json
{
  "message": "Too many authentication attempts. Try again later."
}
```

Important rate-limiting concepts:

| Concept | Meaning |
| --- | --- |
| Limit | Maximum permitted requests |
| Window | Period during which requests are counted |
| Key | Identifier used to group requests |
| Block duration | Period during which additional requests are rejected |
| Retry-After | Indicates when another attempt may be made |

Rate limiting can be applied using different identifiers:

* IP address.
* Account identifier.
* Username.
* Email address.
* Device identifier.
* API key.
* Combination of several identifiers.

A strong authentication system generally needs multiple rate-limiting dimensions.

# 🗁 IP-Based Rate Limiting

IP-based rate limiting restricts repeated requests from a particular IP address.

Example:

```text
IP: 203.0.113.10

Maximum attempts: 10
Window: 15 minutes
```

After ten attempts, requests from that IP are temporarily restricted.

This is useful for limiting simple automated attacks.

However, IP-based protection has limitations:

* Attackers can use multiple IP addresses.
* Shared networks may cause legitimate users to share an IP.
* Mobile users may frequently change IP addresses.
* VPNs and proxies can distribute traffic.
* Reverse proxies can make every request appear to originate from the same address if client IP handling is incorrect.

IP-based rate limiting should be one layer of protection rather than the entire strategy.

# 🗁 Account-Based Rate Limiting

Account-based rate limiting tracks authentication attempts for a specific account.

Example:

```text
Account: user@example.com

Failed attempts: 5
Temporary restriction: 15 minutes
```

This makes password spraying and repeated attacks against one account more difficult.

However, account-based restrictions introduce a potential denial-of-service problem.

An attacker could intentionally submit incorrect passwords for a victim's account to prevent the legitimate user from logging in.

Therefore:

* Avoid indefinite account lockouts triggered by unauthenticated requests.
* Prefer temporary restrictions and progressive delays.
* Provide secure account recovery.
* Monitor suspicious activity.
* Combine account-based controls with IP and broader abuse detection.

# 🗁 Progressive Delays

Progressive delays increase the waiting time after repeated failed authentication attempts.

Example:

| Failed attempts | Delay |
| --- | --- |
| 1–2 | No additional delay |
| 3 | 2 seconds |
| 4 | 5 seconds |
| 5 | 10 seconds |
| 6 | 30 seconds |
| 7 | 60 seconds |

The delay makes automated guessing slower without necessarily permanently locking the account.

A simplified implementation:

```javascript
function calculateDelay(failedAttempts) {
  const baseDelay = 1000;
  const maximumDelay = 60_000;

  const delay =
    baseDelay * 2 ** Math.max(0, failedAttempts - 2);

  return Math.min(delay, maximumDelay);
}
```

This calculates a capped exponential delay.

In production, keep attempt counters in shared storage and avoid relying on in-memory state when multiple application instances are running.

Also consider adding jitter so that many clients do not retry simultaneously.

# 🗁 Account Lockout

Account lockout temporarily prevents additional login attempts after a configured number of failures.

Example policy:

```text
Failed attempts: 5
Lock duration: 15 minutes
```

The application records failed attempts and temporarily restricts authentication.

A simplified account state:

```json
{
  "userId": "user-123",
  "failedLoginAttempts": 5,
  "lockedUntil": "2026-11-22T10:15:00.000Z"
}
```

When a user attempts to log in, the application checks whether the account is currently restricted.

However, account lockout must be designed carefully.

Permanent or easily triggered lockouts can allow attackers to deny service to legitimate users.

Prefer:

* Temporary restrictions.
* Progressive delays.
* Secure account recovery.
* Risk-based authentication.
* Notifications about suspicious activity.
* Monitoring and administrative review for high-risk accounts.

# 🗁 Express Rate Limiting

Express applications can use the `express-rate-limit` package to implement request rate limiting.

Install it:

```bash
npm install express-rate-limit
```

Configure a login-specific limiter:

```javascript
import express from "express";
import { rateLimit } from "express-rate-limit";

const app = express();

app.use(express.json());

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,

  limit: 5,

  standardHeaders: "draft-8",

  legacyHeaders: false,

  message: {
    message: "Too many login attempts. Try again later.",
  },
});

app.post(
  "/api/auth/login",
  loginLimiter,
  async (req, res) => {
    // Authentication logic
    res.json({
      message: "Login endpoint",
    });
  }
);

app.listen(3000);
```

This example limits requests reaching the login endpoint.

The exact configuration options depend on the installed package version.

**Important:** A simple IP-based limiter does not provide complete account-level brute force protection. Add account-aware controls separately.

# 🗁 Rate Limiting by Account and IP

A stronger strategy combines several rate-limiting dimensions.

For example:

```text
Per IP:
  20 failed attempts per 15 minutes

Per account:
  5 failed attempts per 15 minutes

Global authentication:
  Monitor abnormal request volume
```

A simplified account key:

```javascript
function normalizeEmail(email) {
  return String(email ?? "")
    .trim()
    .toLowerCase();
}

function createAccountKey(req) {
  const email = normalizeEmail(req.body?.email);

  return `login-account:${email}`;
}
```

A production implementation should use a distributed counter store and an appropriate rate-limiting strategy.

Do not assume that a username or email is always a safe storage key. Normalize it consistently and consider privacy requirements when storing identifiers.

# 🗁 Redis-Based Distributed Rate Limiting

A single Node.js process can maintain counters in memory, but this becomes unreliable when the application runs across multiple instances.

Consider:

```text
                  Load Balancer
                       |
             +---------+---------+
             |         |         |
             v         v         v
          API 1     API 2     API 3
             |         |         |
             +---------+---------+
                       |
                       v
                     Redis
```

If each API instance maintains its own counter, an attacker may distribute requests across instances.

Redis provides shared state for rate limiting.

A simplified Redis counter example:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: process.env.REDIS_URL,
});

await redis.connect();

async function incrementAttempts(key) {
  const count = await redis.incr(key);

  if (count === 1) {
    await redis.expire(key, 900);
  }

  return count;
}
```

Usage:

```javascript
const attempts = await incrementAttempts(
  "login:ip:203.0.113.10"
);

if (attempts > 10) {
  return res.status(429).json({
    message: "Too many attempts",
  });
}
```

This is a basic fixed-window counter illustration.

For production use, improve the design:

* Use atomic operations for counter and expiration updates.
* Consider Lua scripts or a dedicated rate-limiting library.
* Use appropriate Redis expiration policies.
* Handle Redis failures deliberately.
* Avoid unbounded key creation.
* Use account and IP dimensions.
* Consider sliding-window or token-bucket algorithms.
* Apply appropriate key privacy and retention policies.

A shared store ensures that all application instances observe consistent rate-limiting state.

# 🗁 Rate-Limiting Algorithms

Different algorithms provide different traffic-control characteristics.

**Fixed Window Counter**

Counts requests within a fixed time interval.

Example:

```text
10 requests per minute
```

The counter resets when the next minute begins.

Advantages:

* Simple implementation.
* Low storage requirements.
* Efficient for many use cases.

Limitations:

* Requests can cluster around window boundaries.
* A client may send many requests immediately before and after a reset.

**Sliding Window Log**

Stores timestamps of requests and counts only those within the rolling time window.

Example:

```text
Current time: 10:15

Window: Previous 60 seconds

Count requests within:
10:14:00 - 10:15:00
```

Advantages:

* Accurate rolling-window enforcement.

Limitations:

* Requires more storage.
* Maintaining request timestamps can be expensive.

**Sliding Window Counter**

Combines the current and previous fixed windows using an approximation.

Advantages:

* Smoother behavior than a basic fixed window.
* Lower storage requirements than a complete request log.

Limitations:

* The result is approximate.

**Token Bucket**

A bucket contains tokens that replenish over time.

Each request consumes a token.

When no tokens remain, additional requests are rejected or delayed.

Advantages:

* Allows controlled bursts.
* Provides a predictable average request rate.

Limitations:

* Requires careful configuration of bucket capacity and refill rate.

# 🗁 CAPTCHA and Automated Abuse Detection

CAPTCHA systems help distinguish human interaction from automated traffic.

They may be introduced when suspicious behavior is detected.

Examples include:

* Repeated failed login attempts.
* Unusual request velocity.
* Suspicious device behavior.
* Repeated account creation.
* Abnormal authentication patterns.

CAPTCHA should be considered an additional layer, not a replacement for rate limiting.

Limitations include:

* Some automated systems can bypass CAPTCHA.
* CAPTCHA can create accessibility problems.
* Third-party CAPTCHA services introduce dependencies.
* Excessive challenges can frustrate legitimate users.

Use risk-based challenges rather than requiring CAPTCHA for every normal login.

# 🗁 Multi-Factor Authentication Protection

Multi-Factor Authentication (MFA) adds another authentication factor beyond the password.

Common methods include:

* Authenticator applications.
* Time-based One-Time Passwords (TOTP).
* Hardware security keys.
* Passkeys.
* Push-based authentication.

MFA makes password-only account compromise more difficult.

However, MFA verification endpoints can also be attacked.

An attacker may repeatedly guess OTP values or attempt to overwhelm authentication prompts.

Protect MFA endpoints with:

* Rate limiting.
* Short OTP validity periods.
* Attempt counters.
* One-time token consumption.
* Secure recovery mechanisms.
* Notifications for suspicious activity.
* Strong phishing-resistant authentication where practical.

# 🗁 OTP Brute Force Protection

A One-Time Password (OTP) is a temporary authentication value.

For example:

```text
OTP: 482913
```

If an OTP contains six decimal digits, there are one million possible values.

An attacker may attempt to guess the correct value before it expires.

A secure OTP implementation should:

* Use cryptographically secure random generation.
* Set a short validity period.
* Limit verification attempts.
* Invalidate successfully used OTPs.
* Bind OTPs to the correct account and authentication transaction.
* Prevent reuse.
* Avoid exposing OTP values through logs or error messages.

A simplified OTP record:

```json
{
  "userId": "user-123",
  "otpHash": "stored-hash-value",
  "expiresAt": "2026-11-22T10:05:00.000Z",
  "attempts": 0,
  "used": false
}
```

Do not store sensitive OTP values in plaintext when a suitable secure verification design is available.

# 🗁 Password Reset Rate Limiting

Password reset endpoints are common abuse targets.

An attacker may repeatedly request password reset emails for a victim's account.

This can cause:

* Email flooding.
* Service abuse.
* Account recovery disruption.
* Increased operational costs.
* User confusion.

Apply rate limiting to:

```http
POST /api/auth/forgot-password
```

And:

```http
POST /api/auth/reset-password
```

Consider separate limits for:

* IP addresses.
* Account identifiers.
* Email delivery.
* Password reset token verification.

Return generic responses for account lookup operations:

```json
{
  "message": "If an account exists, password reset instructions will be sent."
}
```

This reduces account enumeration through response differences.

# 🗁 Account Enumeration Protection

Account enumeration occurs when an attacker determines whether a particular account exists.

For example, an insecure login endpoint may return:

```json
{
  "message": "Email address does not exist."
}
```

For an existing account, it may return:

```json
{
  "message": "Incorrect password."
}
```

The different responses reveal account existence.

Prefer a generic authentication failure:

```json
{
  "message": "Invalid email or password."
}
```

Apply consistent response behavior to:

* Login.
* Password reset.
* Account recovery.
* OTP verification.
* Registration where appropriate.

Response timing can also reveal account existence.

Avoid unnecessarily large timing differences between existing and nonexistent accounts. For password verification, applications can use a dummy password hash when the account does not exist so that both paths perform comparable password-hashing work.

# 🗁 Password Hashing and Brute Force Resistance

Secure password hashing protects stored passwords if the database is compromised.

Recommended approaches include:

* Argon2id.
* bcrypt.
* scrypt.
* PBKDF2 with appropriate parameters.

Password hashing does not directly stop online brute force attacks.

Instead, it makes offline password cracking more expensive after attackers obtain password hashes.

For example, Argon2id uses configurable memory and computational costs.

A secure application should combine:

* Strong password hashing.
* Rate limiting.
* Multi-factor authentication.
* Password reuse prevention where appropriate.
* Secure password reset workflows.
* Monitoring and anomaly detection.

Never store passwords using plain SHA-256 or other fast general-purpose hashes without a password-hashing construction.

# 🗁 Reverse Proxy and Client IP Handling

Applications often run behind reverse proxies or load balancers.

Example:

```text
Browser
   |
   v
Reverse Proxy
   |
   v
Express API
```

The application may see the proxy's IP address instead of the original client's address.

Proxies commonly forward client information through headers such as:

```http
X-Forwarded-For: 203.0.113.10
```

Express can use proxy information when `trust proxy` is configured.

Example:

```javascript
app.set("trust proxy", 1);
```

The correct setting depends on the actual proxy topology.

Do not blindly trust arbitrary forwarded headers from untrusted clients.

Incorrect proxy configuration can cause:

* All users to share one rate-limit key.
* Attackers to spoof client IP addresses.
* Incorrect security logs.
* Rate-limit bypasses.

Trust only known proxy infrastructure and configure the correct number or identity of trusted proxy hops.

# 🗁 Device and Risk-Based Detection

Modern authentication systems may evaluate additional signals to identify suspicious behavior.

Examples:

* New device.
* Unusual geographic location.
* Abnormal login frequency.
* Unusual user-agent changes.
* Known malicious IP addresses.
* Impossible travel patterns.
* Repeated failed authentication.
* Unexpected changes in authentication behavior.

A risk-based authentication system can respond differently depending on the observed risk.

For example:

| Risk level | Possible response |
| --- | --- |
| Low | Allow normal authentication |
| Medium | Require additional verification |
| High | Temporarily restrict authentication and notify the user |
| Critical | Block the attempt and trigger security investigation |

These signals should not be treated as definitive proof of malicious activity.

IP location, user-agent strings, and device identifiers can be inaccurate or manipulated.

# 🗁 Security Logging and Monitoring

Brute force protection should include structured security logging.

Useful events include:

* Successful login.
* Failed login.
* Rate-limit rejection.
* Account restriction.
* Password reset request.
* OTP verification failure.
* MFA challenge failure.
* Suspicious device activity.
* Unusual authentication volume.

Example structured event:

```json
{
  "event": "authentication.failed",
  "accountId": "user-123",
  "sourceIp": "203.0.113.10",
  "timestamp": "2026-11-22T10:00:00.000Z",
  "reason": "invalid_credentials"
}
```

Avoid logging:

* Plaintext passwords.
* OTP values.
* Authentication tokens.
* Session cookies.
* Password reset tokens.
* Sensitive request bodies.

Monitoring should identify patterns such as:

* Many failures against one account.
* Many accounts targeted from one IP.
* One password attempted across many accounts.
* Repeated password reset requests.
* Distributed attempts from many IP addresses.
* Sudden increases in authentication traffic.

# 🗁 Distributed Brute Force Protection

Distributed attacks require more than IP-based rate limiting.

A stronger architecture combines several controls:

```text
Incoming Authentication Request
              |
              v
        IP Rate Limiter
              |
              v
      Account Rate Limiter
              |
              v
       Credential Check
              |
              v
       Risk Evaluation
              |
              v
       MFA Verification
              |
              v
      Security Event Logging
              |
              v
       Authentication Result
```

Additional protections may include:

* Global request limits.
* Account-level failure tracking.
* Network reputation signals.
* Device-level risk evaluation.
* Credential stuffing detection.
* Progressive delays.
* Adaptive MFA.
* Alerting and incident response.

No single signal should determine whether a request is legitimate.

# 🗁 Handling Rate-Limit Responses in the Frontend

The frontend should handle rate-limit responses appropriately.

Example:

```javascript
async function login(email, password) {
  const response = await fetch("/api/auth/login", {
    method: "POST",

    headers: {
      "Content-Type": "application/json",
    },

    body: JSON.stringify({
      email,
      password,
    }),
  });

  if (response.status === 429) {
    const retryAfter = response.headers.get("Retry-After");

    throw new Error(
      `Too many attempts. Try again later.`
    );
  }

  if (!response.ok) {
    throw new Error("Invalid email or password.");
  }

  return response.json();
}
```

The frontend should:

* Display clear but non-sensitive error messages.
* Respect retry timing.
* Avoid automatically retrying failed login attempts.
* Prevent repeated accidental form submissions.
* Preserve legitimate user workflows.

The backend remains responsible for enforcing rate limits. Frontend restrictions are not a security boundary.

# 🗁 Testing Brute Force Protection

Test authentication controls through automated integration tests and controlled security testing.

**Normal login**

Submit valid credentials.

Expected result:

```http
200 OK
```

**Invalid password**

Submit an incorrect password.

Expected result:

```http
401 Unauthorized
```

Use a generic error message.

**Repeated failures**

Submit requests until the configured rate limit is reached.

Expected result:

```http
429 Too Many Requests
```

**Rate-limit recovery**

Wait until the configured restriction expires.

Expected result:

Authentication attempts can proceed according to the configured policy.

**Account-specific restriction**

Repeatedly fail authentication against one account.

Verify that the account-level policy is enforced without creating an indefinite lockout.

**IP-based restriction**

Send repeated requests from one test IP.

Verify that the IP-level policy works.

**Distributed application**

Run multiple API instances and verify that rate-limit state is shared.

**OTP verification**

Test:

* Invalid OTP.
* Expired OTP.
* Reused OTP.
* Excessive attempts.
* Correct OTP.

**Password reset**

Verify that repeated reset requests are controlled and that account enumeration is prevented.

**Proxy configuration**

Verify that the application uses the correct client IP behind trusted reverse proxies.

# 🗁 Common Brute Force Protection Mistakes

* Limiting only by IP address.
* Using permanent account lockouts.
* Storing rate-limit counters only in process memory in a distributed deployment.
* Trusting arbitrary `X-Forwarded-For` headers.
* Applying limits only to the login endpoint.
* Forgetting password reset and OTP endpoints.
* Returning different messages for existing and nonexistent accounts.
* Logging passwords or authentication tokens.
* Using CAPTCHA as the only protection.
* Assuming MFA cannot be brute-forced.
* Allowing unlimited OTP verification attempts.
* Using weak password hashing.
* Failing to monitor distributed attacks.
* Returning unclear retry information.
* Automatically retrying authentication requests from the frontend.
* Treating rate limiting as a substitute for secure authentication design.

# 🗁 Brute Force Protection Best Practices

* Apply rate limiting to login and other sensitive authentication endpoints.
* Combine IP-based and account-based restrictions.
* Use distributed storage for shared rate-limit state.
* Consider progressive delays and temporary restrictions.
* Avoid easily abused permanent account lockouts.
* Protect password reset and account recovery workflows.
* Limit OTP verification attempts.
* Use MFA, preferably phishing-resistant methods where practical.
* Use secure password hashing algorithms.
* Prevent account enumeration.
* Validate reverse proxy configuration.
* Monitor authentication activity.
* Log security events without recording credentials.
* Use risk-based authentication for suspicious activity.
* Return appropriate `429 Too Many Requests` responses.
* Test rate limiting across multiple application instances.
* Establish alerting and incident response procedures.

# 🗁 Key Takeaways

* Brute force attacks repeatedly attempt credentials until authentication succeeds.
* Dictionary attacks use common password lists.
* Credential stuffing reuses previously compromised credentials.
* Password spraying targets many accounts with a small number of passwords.
* Distributed attacks make simple IP-based controls insufficient.
* Rate limiting controls repeated requests.
* Account-based restrictions must avoid creating denial-of-service opportunities.
* Redis can provide shared rate-limit state across application instances.
* MFA adds another authentication layer but also needs protection.
* OTP, password reset, and account recovery endpoints require abuse controls.
* Security logging and monitoring help detect attacks that bypass individual limits.
* Brute force protection works best as a layered security strategy.

# 🗁 Practical Exercises

* Create an Express login endpoint.
* Install and configure `express-rate-limit`.
* Limit login attempts by IP address.
* Implement account-based failed-attempt tracking.
* Add progressive delays after repeated failures.
* Create a temporary account restriction mechanism.
* Configure Redis to share counters between API instances.
* Protect password reset endpoints.
* Limit OTP verification attempts.
* Implement generic authentication error messages.
* Add structured logging for failed login attempts.
* Test rate-limit behavior with automated integration tests.
* Simulate multiple API instances and verify shared rate-limit enforcement.
* Test how trusted reverse proxy configuration affects client IP detection.

# 🗁 Further Reading

* [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
* [OWASP — Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
* [OWASP — Bot Management and Automated Threats](https://owasp.org/www-project-automated-threats-to-web-applications/)
* [Express Rate Limit](https://express-rate-limit.mintlify.app/)
* [Redis Documentation](https://redis.io/docs/latest/)
* [NIST — Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)
