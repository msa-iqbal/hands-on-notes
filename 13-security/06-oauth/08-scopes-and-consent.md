# OAuth 2.0 Scopes and Consent

**Scopes** and **Consent** are fundamental concepts in OAuth 2.0 authorization.

Scopes describe the permissions a client requests when accessing protected resources. Consent represents the resource owner's authorization for a client to access those resources, when consent is required by the authorization server's policy.

Together, they help establish what an application is allowed to access and under which conditions.

For example, an application might request permission to:

* Read a user's profile.
* Read email messages.
* Create or update calendar events.
* Access files.
* Read order information.
* Perform administrative operations.

A well-designed OAuth implementation requests only the permissions necessary for its functionality.

# 🗁 What Are OAuth Scopes?

A **scope** is a space-delimited, case-sensitive string representing a requested range of access.

The client includes scopes in an authorization request or, where supported, a token request.

Example:

```text
scope=profile email orders.read
```

This request asks for access represented by three scopes:

* `profile`
* `email`
* `orders.read`

The authorization server determines which requested scopes can be granted.

The resource server then enforces the permissions represented by the issued access token and its authorization policies.

# 🗁 How Scopes Work

The general process is:

1. The client determines which API operations it needs.
2. The client requests the corresponding scopes.
3. The authorization server evaluates the request.
4. The resource owner may be asked to approve the requested access.
5. The authorization server issues a token with the granted permissions.
6. The resource server checks the token and applies authorization policies.

```mermaid id="w4m7je"
sequenceDiagram
    participant C as OAuth Client
    participant U as Resource Owner
    participant AS as Authorization Server
    participant RS as Resource Server

    C->>AS: Request authorization with scopes
    AS->>U: Display consent if required
    U->>AS: Approve or deny
    AS-->>C: Return authorization response
    C->>AS: Exchange authorization code
    AS-->>C: Issue access token with granted scopes
    C->>RS: Request protected resource
    RS->>RS: Validate token and permissions
    RS-->>C: Return authorized response
```

# 🗁 Common Scope Naming Conventions

OAuth 2.0 does not prescribe a universal naming convention for application-specific scopes.

Common examples include:

| Scope | Intended permission |
|---|---|
| `profile` | Read profile information |
| `email` | Read email-related information |
| `openid` | Request OpenID Connect authentication |
| `users.read` | Read user records |
| `users.write` | Create or update user records |
| `orders.read` | Read order information |
| `orders.write` | Create or modify orders |
| `files.read` | Read files |
| `files.write` | Create or modify files |
| `admin` | Administrative access, if defined by the provider |

Scope names are provider-specific unless a standard defines their meaning.

For example, `profile` has a defined meaning in OpenID Connect, while `orders.read` is an application-defined scope.

# 🗁 Scope Syntax

RFC 6749 defines the syntax of scope values.

A scope request consists of one or more space-delimited scope tokens.

Example:

```text
scope=users.read orders.read inventory.read
```

When transmitted in a URL query string, spaces are commonly encoded as `%20` or `+`, depending on the encoding method.

Example authorization request:

```http
GET /authorize?
  response_type=code&
  client_id=web-client&
  redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback&
  scope=users.read%20orders.read&
  state=RANDOM_STATE_VALUE
Host: auth.example.com
```

Scope names are case-sensitive under the OAuth 2.0 specification.

# 🗁 Requested Scopes vs Granted Scopes

A client can request multiple scopes, but the authorization server may grant fewer permissions.

For example:

```text
Requested:
users.read users.write orders.read orders.delete

Granted:
users.read orders.read
```

The authorization server may limit permissions based on:

* User consent.
* Client registration.
* Organization policy.
* Resource-owner permissions.
* Application security policy.
* Administrative restrictions.
* Requested resource and audience.

The client must not assume that every requested scope has been granted.

The actual granted scope may be returned in the token response.

Example:

```json
{
  "access_token": "ACCESS_TOKEN_VALUE",
  "token_type": "Bearer",
  "expires_in": 900,
  "scope": "users.read orders.read"
}
```

# 🗁 Least Privilege Principle

The principle of least privilege means granting only the permissions necessary to perform a specific task.

An application that only displays orders should not request permission to delete orders.

Poor scope design:

```text
scope=admin
```

Better scope design:

```text
scope=orders.read
```

A useful permission model separates operations according to their security impact.

| Operation | Suggested scope |
|---|---|
| View orders | `orders.read` |
| Create orders | `orders.create` |
| Update orders | `orders.update` |
| Cancel orders | `orders.cancel` |
| Delete orders | `orders.delete` |

Fine-grained scopes make it easier to understand, review, and restrict application access.

# 🗁 What Is OAuth Consent?

**Consent** is the resource owner's authorization for a client to access protected resources, when the authorization server requires consent.

A consent screen commonly explains:

* Which application is requesting access.
* Which account is being accessed.
* What information the application wants.
* Which actions the application can perform.
* Whether the requested permissions are optional or required.

Example:

```text
Application: Order Management App

Requested permissions:

[ ] Read your profile
[ ] View your orders
[ ] Create new orders

Allow access?
```

A user may approve or deny the request according to the authorization server's consent policy.

Consent is not the same as authentication. Authentication establishes who the user is; consent concerns permission to grant access.

# 🗁 Consent Flow

```mermaid id="5t8j2v"
flowchart TD
    A[Client requests authorization] --> B[Authorization server evaluates request]
    B --> C{Consent required?}
    C -->|No| D[Apply existing authorization policy]
    C -->|Yes| E[Display consent screen]
    E --> F{User decision}
    F -->|Approve| G[Record consent or grant]
    F -->|Deny| H[Return authorization error]
    D --> I[Issue authorization response if allowed]
    G --> I
    H --> J[Client handles denial]
    I --> K[Client exchanges authorization code]
```

Consent may be skipped when the user has already granted equivalent permission, when the client is trusted under an administrative policy, or when the authorization server uses another applicable authorization mechanism.

# 🗁 Consent Types

**Explicit Consent**

The user is presented with the requested permissions and actively approves them.

Example:

```text
This application wants to:

- Read your profile.
- View your orders.

Allow or deny?
```

**Previously Granted Consent**

The authorization server remembers a previous grant and may not display the same consent screen again.

**Administrative Consent**

An organization administrator grants permission on behalf of users or an organization, depending on the provider's authorization model.

This is common in enterprise identity platforms.

**Policy-Based Consent**

The authorization server may automatically approve or deny requests according to configured trust and security policies.

The presence of an OAuth authorization response does not necessarily mean that the user saw an interactive consent screen.

# 🗁 Scope vs Role vs Permission

Scopes, roles, and permissions are related but represent different authorization concepts.

| Concept | Meaning | Example |
|---|---|---|
| Scope | Access requested or represented through OAuth | `orders.read` |
| Role | A named collection of permissions assigned to a subject | `manager` |
| Permission | A specific allowed operation | `read:order` |
| Policy | Rules determining whether an operation is permitted | A manager can approve orders below a defined limit |

Example:

A user may have the `manager` role, which includes the permission to approve orders.

An OAuth client may have the `orders.read` scope.

These concepts should not be treated as interchangeable.

A token containing `orders.read` does not automatically mean that the associated user can read every order in the system.

# 🗁 Scope vs Audience

Scopes describe the permissions or access requested, while the audience identifies the intended recipient of a token.

Example:

```json
{
  "aud": "https://api.example.com/orders",
  "scope": "orders.read"
}
```

Interpretation:

* `aud`: The token is intended for the orders API.
* `scope`: The token represents read access to orders.

Both restrictions are important.

A resource server should reject tokens that are not intended for it, even if they contain a familiar scope name.

# 🗁 Resource-Specific Scopes

A large application may expose multiple APIs.

For example:

```text
Identity API
    users.read
    users.update

Order API
    orders.read
    orders.create

Payment API
    payments.read
    payments.create

Inventory API
    inventory.read
    inventory.update
```

Separating scopes by resource helps prevent unnecessary access across services.

Where supported, request tokens for the specific resource or audience required by the operation.

Do not assume a scope granted for one API is valid for another API.

# 🗁 Incremental Authorization

**Incremental Authorization** means requesting additional permissions only when the user needs a feature that requires them.

Instead of requesting every possible permission during initial sign-in, an application can request additional scopes later.

Example:

Initial authorization:

```text
scope=profile email
```

When the user enables order management:

```text
scope=profile email orders.read orders.write
```

Benefits include:

* Smaller initial permission requests.
* More understandable consent screens.
* Better user trust.
* Reduced unnecessary access.
* Easier permission management.

The authorization server must support the applicable incremental authorization behavior. The client must also handle the possibility that additional consent is denied.

# 🗁 Offline Access

Some identity providers define an `offline_access` scope to request permission for continued access when the user is not actively interacting with the application.

In OpenID Connect, `offline_access` is a defined scope associated with requesting offline access and refresh-token issuance under specified conditions.

Example:

```text
scope=openid profile email offline_access
```

Important considerations:

* Provider support and consent requirements vary.
* A refresh token may still not be issued.
* Offline access must be justified by application functionality.
* Refresh tokens must be securely stored and managed.
* The authorization grant may be revoked.

Do not assume that requesting `offline_access` guarantees a refresh token.

# 🗁 Scope Enforcement at the Resource Server

The resource server must enforce authorization.

It should not rely solely on the fact that an authorization server issued the token.

A resource server commonly validates:

1. Token signature or introspection result, as applicable.
2. Issuer.
3. Audience.
4. Expiration and validity period.
5. Granted scopes or permissions.
6. Resource ownership and application-specific authorization rules.

Example:

```javascript
function requireScope(requiredScope) {
  return (req, res, next) => {
    const scopes = String(req.auth?.scope || "")
      .split(" ")
      .filter(Boolean);

    if (!scopes.includes(requiredScope)) {
      return res.status(403).json({
        error: "insufficient_scope",
      });
    }

    next();
  };
}
```

The middleware assumes that an earlier authentication layer has already validated the access token and populated `req.auth`.

# 🗁 Object-Level Authorization

A valid scope does not automatically authorize access to every object.

Suppose a token contains:

```text
orders.read
```

This may allow reading orders in general, but the application must still determine whether the subject can access a particular order.

Example:

```javascript
async function getOrder(req, res) {
  const order = await Order.findById(req.params.id);

  if (!order) {
    return res.status(404).json({
      error: "not_found",
    });
  }

  if (order.ownerId !== req.user.id) {
    return res.status(403).json({
      error: "forbidden",
    });
  }

  return res.json(order);
}
```

The example demonstrates ownership enforcement in addition to scope validation.

Depending on the application, access may instead be determined by organization membership, delegated relationships, resource policies, or administrative privileges.

# 🗁 Consent Persistence

Authorization servers may store consent records to avoid asking users repeatedly for the same permissions.

A conceptual consent record:

```json
{
  "user_id": "user-123",
  "client_id": "web-client",
  "scopes": [
    "profile",
    "orders.read"
  ],
  "granted_at": "2026-12-03T10:00:00Z",
  "revoked_at": null
}
```

A production system should also consider:

* The resource or audience associated with the grant.
* The authorization grant identifier.
* Whether the consent applies to one session or multiple sessions.
* Expiration and revocation policies.
* Organization and administrator policies.
* Audit history.

A consent record should not be treated as a permanent, unrestricted authorization.

# 🗁 Consent Revocation

Users and administrators should have a way to revoke previously granted access where applicable.

Revocation may occur through:

* An application access-management page.
* An identity provider's connected-applications page.
* An organization administrator.
* An OAuth token revocation endpoint.
* An identity provider's grant-management interface.

When a user revokes consent, the authorization server should invalidate the affected authorization grant according to its policy.

Applications should handle invalid or revoked refresh tokens and require authorization again when necessary.

Already-issued access tokens may remain valid until expiration unless the resource server supports immediate revocation checks or another invalidation mechanism.

# 🗁 Forcing Consent

Some authorization servers support a parameter that requests an interactive consent experience even when consent has already been recorded.

In OAuth 2.0, the authorization request parameter `prompt` is not defined by the base OAuth specification. It is commonly defined by OpenID Connect and adopted by some providers.

For example, OpenID Connect defines:

```text
prompt=consent
```

This requests that the authorization server prompt the user for consent.

Other values include:

* `none`: Do not display interactive authentication or consent UI.
* `login`: Request reauthentication.
* `select_account`: Request account selection.

These values are OpenID Connect behavior, not universal OAuth 2.0 parameters.

# 🗁 Handling Consent Denial

A user may deny the requested authorization.

The authorization server can redirect the client with an error response.

Example:

```http
HTTP/1.1 302 Found
Location: https://app.example.com/callback?error=access_denied&state=RANDOM_STATE_VALUE
```

The client should:

* Validate the returned `state`.
* Recognize `access_denied`.
* Avoid treating the denial as a successful login or authorization.
* Explain which optional feature requires the permission, when appropriate.
* Continue without the optional functionality if possible.
* Avoid repeatedly prompting the user without a meaningful reason.

# 🗁 Scope and Consent Security Best Practices

**Scope design**

* Follow the principle of least privilege.
* Use clear and specific scope names.
* Separate read and write operations.
* Avoid broad administrative scopes.
* Define scope semantics consistently.
* Restrict scopes to the intended resource servers.
* Review and remove unused scopes.

**Consent design**

* Explain requested permissions in understandable language.
* Identify the application requesting access.
* Avoid misleading or overly broad consent descriptions.
* Request additional scopes only when needed.
* Respect user and administrator decisions.
* Support consent revocation where applicable.
* Avoid interpreting consent as authentication.

**Resource server enforcement**

* Validate the access token.
* Verify issuer and audience.
* Check required scopes.
* Enforce object-level authorization.
* Apply organization and business rules.
* Handle expired and revoked authorization.
* Avoid trusting client-side permission checks.

# 🗁 Common Scope and Consent Mistakes

| Mistake | Problem | Better approach |
|---|---|---|
| Requesting every available scope | Excessive access | Request only necessary permissions |
| Treating scopes as roles | Confuses different authorization models | Keep scopes and roles conceptually separate |
| Treating consent as authentication | Consent does not establish identity | Use an authentication protocol such as OpenID Connect |
| Assuming requested scopes were granted | Client may receive fewer permissions | Check granted scopes |
| Ignoring audience | Tokens may be used against the wrong API | Validate audience |
| Relying only on scopes | Does not enforce object ownership | Apply resource-level authorization |
| Assuming `offline_access` guarantees a refresh token | Provider policies vary | Follow provider documentation |
| Assuming consent revocation instantly invalidates every access token | Existing tokens may remain valid | Use appropriate revocation and validation mechanisms |
| Repeatedly prompting after denial | Poor user experience | Handle denial and optional functionality gracefully |

# 🗁 Summary

OAuth 2.0 scopes describe the access a client requests, while consent represents approval for that access when required by authorization policy.

Scopes should be specific, limited, and enforced by resource servers. Consent screens should clearly communicate what an application wants to access and why.

A secure authorization architecture combines scopes with audience restrictions, resource-level authorization, user and administrator policies, and effective revocation mechanisms.

**Remember:** A scope is not a complete authorization decision. The resource server must still verify that the token is valid and that the requested operation is permitted for the specific resource.

# 🗁 References

* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
* [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
