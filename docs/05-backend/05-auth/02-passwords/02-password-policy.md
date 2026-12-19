# Password Policy

A password policy defines the rules and security requirements users must follow when creating and changing passwords.

A well-designed password policy helps protect user accounts against common attacks such as brute-force attacks, dictionary attacks, credential stuffing, and password guessing.

For backend applications, password policies should balance security, usability, and compatibility with modern authentication practices.

# 🗁 What Is a Password Policy?

A password policy is a collection of rules governing how passwords are created, stored, changed, and managed.

A typical password policy may define:

* Minimum password length.
* Maximum accepted password length.
* Accepted characters and Unicode support.
* Password blocklists.
* Password reuse restrictions.
* Password change requirements.
* Password reset requirements.
* Account protection mechanisms.

Example:

```text
Password Policy

Minimum Length: 15 characters
Maximum Length: 128 characters
Spaces: Allowed
Unicode: Supported
Common Passwords: Rejected
Compromised Passwords: Rejected
Mandatory Periodic Changes: Not required
Password Storage: Argon2id
```

These are example application settings, not universal requirements. The actual policy should reflect the application's risk, user population, and applicable security standards.

# 🗁 Why Password Policies Matter

Without a reasonable password policy, users may create predictable passwords.

Examples:

```text
123456
password
admin123
qwerty
companyname2026
```

These passwords are easy to guess and frequently appear in password dictionaries and credential breaches.

A password policy helps applications:

* Encourage stronger passwords.
* Reject commonly used passwords.
* Reduce password-guessing risk.
* Prevent excessively long inputs from exhausting resources.
* Support consistent password handling.
* Improve account security.

However, password complexity rules alone do not guarantee strong passwords.

# 🗁 Password Length

Password length is one of the most important factors affecting password strength.

Consider:

```text
Password A:
P@ss123

Password B:
correct-horse-battery-staple
```

A longer password or passphrase can provide a much larger search space than a short password.

Modern password policies should prioritize length rather than requiring arbitrary combinations of uppercase letters, lowercase letters, numbers, and symbols.

Recommended considerations:

* Set a reasonable minimum length.
* Allow long passwords and passphrases.
* Support spaces.
* Avoid unnecessarily restrictive character rules.
* Set a sufficiently high maximum length.
* Ensure the backend handles long inputs consistently.

For single-factor password authentication, current NIST guidance recommends a minimum of 15 characters. Applications using passwords as part of a multi-factor authentication process may have different minimum-length requirements under the applicable standard.

# 🗁 Minimum Password Length

The minimum length defines the smallest password a user can submit.

Example:

```javascript
const MIN_PASSWORD_LENGTH = 15;

function validateMinimumLength(password) {
  return password.length >= MIN_PASSWORD_LENGTH;
}

console.log(
  validateMinimumLength("short")
); // false
```

A minimum-length requirement should be enforced consistently during registration and password changes.

Avoid using arbitrary complexity requirements as a substitute for sufficient length.

# 🗁 Maximum Password Length

The maximum length prevents excessively large inputs from consuming unnecessary resources.

Example:

```javascript
const MAX_PASSWORD_LENGTH = 128;

function validateMaximumLength(password) {
  return password.length <= MAX_PASSWORD_LENGTH;
}
```

A maximum length should be generous enough to support long passphrases and password managers.

Important considerations:

* Do not silently truncate passwords.
* Use consistent length measurement.
* Account for Unicode characters.
* Ensure the hashing algorithm supports the accepted input size.
* Avoid accepting arbitrarily large request bodies.

JavaScript's `string.length` counts UTF-16 code units, not Unicode code points or grapheme clusters.

For a policy based on Unicode code points, use:

```javascript
function getCodePointLength(value) {
  return Array.from(value).length;
}

console.log(
  getCodePointLength("hello")
); // 5

console.log(
  getCodePointLength("😀")
); // 1
```

If the policy is defined in terms of UTF-8 bytes, measure the encoded byte length instead:

```javascript
function getUtf8ByteLength(value) {
  return Buffer.byteLength(value, "utf8");
}
```

Choose one consistent definition and document it.

# 🗁 Password Complexity Requirements

Traditional password policies often require a combination of character categories.

For example:

* At least one uppercase letter.
* At least one lowercase letter.
* At least one number.
* At least one special character.

A traditional validation rule might look like:

```javascript
const passwordRegex =
  /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^A-Za-z0-9]).{12,}$/;

function validatePassword(password) {
  return passwordRegex.test(password);
}
```

However, mandatory composition rules can encourage predictable password patterns.

For example:

```text
Password123!
Welcome2026!
Company@123
```

A user may satisfy every complexity requirement while still choosing an easily guessed password.

Modern password policies should generally:

* Prioritize password length.
* Reject common and compromised passwords.
* Allow different character combinations.
* Support spaces and passphrases.
* Avoid arbitrary mandatory character-category rules.

# 🗁 Common Password Blocklist

A password blocklist contains passwords that should not be accepted.

Examples include:

```text
password
123456789
qwerty123
admin123
welcome123
letmein
```

A blocklist helps prevent users from selecting commonly guessed passwords.

A backend application can maintain a list of prohibited passwords:

```javascript
const blockedPasswords = new Set([
  "password",
  "123456789",
  "qwerty123",
  "admin123",
  "welcome123"
]);

function isBlockedPassword(password) {
  return blockedPasswords.has(
    password.toLowerCase()
  );
}
```

For production systems, a simple hardcoded list is usually insufficient.

Use a maintained blocklist containing common, expected, and known-compromised passwords.

Do not log passwords when checking them against a blocklist.

# 🗁 Compromised Password Detection

A compromised password is a password known to have appeared in a data breach or leaked credential collection.

Even a long password may be unsafe if it has already been exposed.

Applications can check passwords against known-compromised-password datasets.

Possible approaches:

* Maintain a local compromised-password dataset.
* Use a reputable password-screening service.
* Use a privacy-preserving breach-checking mechanism.
* Update the dataset regularly.

For example, the Have I Been Pwned Pwned Passwords service supports a k-anonymity model.

In this model, the application sends only a partial hash prefix to retrieve matching hash suffixes rather than sending the plaintext password to the service.

The application then checks the full hash locally.

Do not send plaintext passwords to third-party services.

# 🗁 Password Spaces and Unicode

A password policy should define how spaces and Unicode characters are handled.

Examples:

```text
correct horse battery staple
```

```text
こんにちは世界
```

```text
mýSëcurëPässwörd
```

Restricting passwords to ASCII unnecessarily limits users' choices.

A modern application should consider:

* Supporting Unicode passwords.
* Allowing spaces.
* Supporting international keyboards.
* Avoiding unnecessary character restrictions.
* Handling Unicode consistently during registration and login.

Do not automatically trim passwords.

For example:

```javascript
const password = " securePassword ";
```

The leading and trailing spaces may be intentional parts of the password.

Calling `.trim()` during registration but not during login would create inconsistent authentication behavior.

# 🗁 Unicode Normalization

Unicode allows visually identical text to have different underlying character representations.

For example, an accented character may be represented as:

* A single precomposed character.
* A base character followed by a combining mark.

These representations can look identical but produce different byte sequences.

Unicode normalization can make equivalent representations consistent.

Example:

```javascript
const password = "café";

const normalized = password.normalize("NFC");
```

If an application chooses to normalize passwords, it must apply exactly the same normalization during registration, login, password changes, and verification.

Do not introduce normalization later without considering existing password hashes, because changing the input representation can prevent existing users from authenticating.

# 🗁 Password Reuse

Password reuse occurs when users use the same password across multiple accounts.

For example:

```text
Email Account: password123
Social Account: password123
Banking Account: password123
Application Account: password123
```

If one service is compromised, attackers may try the exposed credentials against other services.

This is called credential stuffing.

Recommended practices:

* Encourage unique passwords for every account.
* Support password managers.
* Reject recently used passwords when policy or risk requires it.
* Avoid unnecessarily frequent mandatory password changes.
* Support MFA.

Password reuse restrictions should be implemented carefully because storing previous passwords requires retaining additional password hashes.

Never store historical plaintext passwords.

# 🗁 Password History

Password history prevents users from immediately reusing recently used passwords.

A database may maintain a separate history table:

```text
password_history

id
user_id
password_hash
created_at
```

When a user changes their password, the application can compare the new password against recent historical hashes.

Conceptual example:

```javascript
async function canReusePassword(password, history) {
  for (const previousHash of history) {
    const matches = await argon2.verify(
      previousHash,
      password
    );

    if (matches) {
      return false;
    }
  }

  return true;
}
```

Password-history verification can be expensive because each comparison performs password hashing work.

If implementing password history:

* Limit how many historical hashes are retained.
* Use the same secure password-hashing practices.
* Protect historical hashes.
* Define retention and deletion rules.
* Consider the additional authentication workload.

Password history is not a replacement for rejecting compromised passwords.

# 🗁 Periodic Password Changes

Older security policies frequently required users to change passwords every 30, 60, or 90 days.

Modern guidance generally discourages mandatory periodic password changes when there is no evidence of compromise.

Frequent forced changes can encourage users to create predictable variations:

```text
Password2026!
Password2027!
Password2028!
```

Instead, require password changes when:

* A password is known or suspected to be compromised.
* An account recovery process requires a new credential.
* An administrator or security process identifies a specific risk.
* A security incident requires credential rotation.

Users should also be able to change their passwords whenever they choose.

# 🗁 Password Policy Validation

Password policies should be implemented in a reusable validation function or service.

Example:

```javascript
const passwordPolicy = {
  minLength: 15,
  maxLength: 128
};

function validatePassword(password) {
  const errors = [];

  if (typeof password !== "string") {
    return {
      valid: false,
      errors: ["Password must be a string"]
    };
  }

  const length = Array.from(password).length;

  if (length < passwordPolicy.minLength) {
    errors.push(
      `Password must contain at least ${passwordPolicy.minLength} characters`
    );
  }

  if (length > passwordPolicy.maxLength) {
    errors.push(
      `Password must not exceed ${passwordPolicy.maxLength} characters`
    );
  }

  return {
    valid: errors.length === 0,
    errors
  };
}
```

The validation function can be reused in registration and password-change workflows.

Additional checks, such as compromised-password screening, should be integrated into the same application-level policy.

# 🗁 Password Validation with Zod

Zod provides schema-based validation for JavaScript and TypeScript applications.

Install it:

```bash
npm install zod
```

Define a password schema:

```javascript
import { z } from "zod";

const passwordSchema = z
  .string()
  .min(15, "Password must contain at least 15 characters")
  .max(128, "Password must not exceed 128 characters");

const result = passwordSchema.safeParse(
  "myVeryLongSecurePassphrase"
);

if (!result.success) {
  console.log(result.error.issues);
}
```

Zod can validate basic password requirements at application boundaries.

Compromised-password checks and other asynchronous policy checks should be handled through appropriate application services.

# 🗁 Password Policy in Express

A registration endpoint can apply password validation before hashing.

Example:

```javascript
import express from "express";
import argon2 from "argon2";
import { z } from "zod";

const app = express();

app.use(express.json());

const passwordSchema = z
  .string()
  .min(15)
  .max(128);

app.post("/register", async (req, res, next) => {
  try {
    const { email, password } = req.body;

    const result = passwordSchema.safeParse(password);

    if (!result.success) {
      return res.status(400).json({
        message: "Password does not meet security requirements"
      });
    }

    const passwordHash = await argon2.hash(password, {
      type: argon2.argon2id,
      memoryCost: 65536,
      timeCost: 3,
      parallelism: 4
    });

    await userRepository.create({
      email,
      passwordHash
    });

    return res.status(201).json({
      message: "Account created successfully"
    });
  } catch (error) {
    next(error);
  }
});
```

This is a simplified example. A complete implementation should also validate the email, enforce database uniqueness, check compromised passwords, and handle request-size and authentication-abuse controls.

# 🗁 Password Policy Configuration

Avoid scattering password rules across controllers and services.

Centralize policy configuration so the application can maintain consistent behavior.

Example:

```javascript
export const passwordPolicy = {
  minLength: 15,
  maxLength: 128,
  allowSpaces: true,
  allowUnicode: true,
  rejectCommonPasswords: true,
  rejectCompromisedPasswords: true
};
```

A centralized configuration makes it easier to:

* Update policy requirements.
* Reuse validation logic.
* Maintain consistency.
* Write automated tests.
* Document security decisions.

The password policy should be enforced on the backend even when the frontend also performs validation.

# 🗁 Password Policy and Password Managers

Password managers help users create and store unique, strong passwords.

A good password policy should support their use.

Recommended practices:

* Allow long passwords.
* Support randomly generated passwords.
* Allow pasting into password fields.
* Avoid unnecessary composition rules.
* Avoid forced periodic changes.
* Do not require users to manually memorize complex patterns.

Blocking copy-and-paste or password-manager autofill makes secure password management harder.

# 🗁 Password Policy and Multi-Factor Authentication

A strong password is only one component of account security.

Multi-factor authentication (MFA) requires users to provide additional evidence of identity.

Examples:

* Authenticator application codes.
* Hardware security keys.
* Passkeys.
* Other supported authentication factors.

MFA provides additional protection when passwords are stolen, guessed, or reused.

Applications should offer phishing-resistant authentication methods where practical.

# 🗁 Password Policy Security Best Practices

* Prioritize password length over arbitrary complexity requirements.
* Use a reasonable minimum and maximum length.
* Support spaces and Unicode.
* Avoid silently truncating passwords.
* Reject commonly used and compromised passwords.
* Encourage password managers.
* Avoid unnecessary periodic password changes.
* Require password changes when compromise is suspected or confirmed.
* Apply consistent password handling during registration and login.
* Use secure password hashing such as Argon2id.
* Apply backend validation even when frontend validation exists.
* Protect password inputs from logging and analytics.
* Support MFA and stronger authentication methods.
* Apply rate limiting to authentication endpoints.
* Document policy requirements and test them regularly.

# 🗁 Common Password Policy Mistakes

| Mistake | Better Approach |
| --- | --- |
| Requiring many arbitrary character combinations | Prioritize length and compromised-password screening |
| Allowing only short passwords | Support long passphrases |
| Rejecting spaces | Allow spaces where supported |
| Rejecting all Unicode characters | Support international characters |
| Trimming passwords automatically | Preserve the exact password input |
| Silently truncating long passwords | Reject inputs exceeding the documented maximum |
| Forcing frequent password changes | Change passwords when compromise or risk justifies it |
| Blocking password managers | Support autofill and paste |
| Validating only in the frontend | Enforce policy on the backend |
| Accepting common passwords | Use a maintained blocklist |
| Ignoring credential stuffing | Use rate limiting and MFA |

# 🗁 Password Policy Testing

Test the policy with different password inputs.

**Length validation**

* Password shorter than the minimum is rejected.
* Password exactly at the minimum is accepted.
* Password exactly at the maximum is accepted.
* Password exceeding the maximum is rejected.

**Character handling**

* Passwords containing spaces are handled correctly.
* Unicode passwords are handled consistently.
* Leading and trailing spaces are preserved.
* Multibyte characters are counted according to the documented policy.

**Password screening**

* Common passwords are rejected.
* Known-compromised passwords are rejected.
* Acceptable unique passwords are allowed.

**Authentication consistency**

* Registration and login apply identical password transformations.
* Password changes follow the same policy.
* Existing passwords continue to verify after policy updates.
* Password values are never written to logs.

# 🗁 Key Takeaways

* A password policy defines how passwords are created and managed.
* Password length is generally more valuable than arbitrary complexity requirements.
* Long passphrases should be supported.
* Maximum length limits should prevent resource abuse without unnecessarily restricting users.
* Common and compromised passwords should be rejected.
* Unicode and spaces should be handled consistently.
* Passwords should not be silently trimmed or truncated.
* Mandatory periodic password changes are generally unnecessary without evidence of compromise.
* Password managers and MFA improve account security.
* Backend validation must enforce the policy regardless of frontend behavior.
* Password policy and password hashing work together to protect user accounts.
