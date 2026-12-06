# OpenID Connect (OIDC)

**OpenID Connect (OIDC)** is an identity and authentication layer built on top of OAuth 2.0.

OAuth 2.0 provides delegated authorization, allowing applications to obtain permission to access protected resources.

OpenID Connect extends this framework with standardized authentication, enabling applications to verify a user's identity and obtain information about the authenticated user.

OIDC is commonly used for:

* User login and authentication.
* Single Sign-On (SSO).
* Social login.
* Enterprise identity federation.
* Authentication across multiple applications.
* Identity integration between web, mobile, and backend systems.

# 🗁 OAuth 2.0 vs OpenID Connect

OAuth 2.0 and OpenID Connect are related, but they solve different problems.

| Feature | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Primary purpose | Authorization | Authentication |
| Main question | What can this client access? | Who is the authenticated user? |
| Access token | Yes | Yes, through OAuth |
| ID token | No | Yes |
| User identity claims | Not standardized by OAuth alone | Standardized ID token claims |
| UserInfo endpoint | Not defined by core OAuth | Defined |
| Discovery | Not defined by core OAuth | Standardized discovery |
| Common use | API authorization | Login and identity |

OAuth 2.0 alone should not be treated as a complete user-authentication protocol.

OpenID Connect provides the identity layer required for standardized authentication.

# 🗁 OpenID Connect Architecture

OIDC uses the OAuth 2.0 architecture and introduces additional identity-related components.

| Component | Responsibility |
|---|---|
| End User | Person whose identity is being verified |
| Relying Party (RP) | Application that uses OpenID Connect for authentication |
| OpenID Provider (OP) | Identity provider that authenticates users and issues ID tokens |
| Authorization Endpoint | Handles authorization and authentication requests |
| Token Endpoint | Issues tokens |
| UserInfo Endpoint | Returns claims about the authenticated user |
| Discovery Endpoint | Publishes provider configuration |
| JWKS Endpoint | Publishes public keys used to verify signed tokens |

The relying party is also an OAuth client.

# 🗁 OpenID Connect Authentication Flow

The most commonly recommended interactive OIDC flow for modern applications is Authorization Code Flow with PKCE.

The application redirects the user to the OpenID Provider, which authenticates the user and returns an authorization code.

The client exchanges that code for an ID token and usually an access token.

```mermaid id="c8n3mh"
sequenceDiagram
    participant U as End User
    participant RP as Relying Party
    participant OP as OpenID Provider
    participant API as Resource Server

    U->>RP: Start login
    RP->>RP: Generate state, nonce and PKCE values
    RP->>OP: Authorization request
    OP->>U: Authenticate user
    U->>OP: Submit authentication
    OP->>RP: Redirect with authorization code and state
    RP->>RP: Validate state
    RP->>OP: Exchange code with PKCE verifier
    OP-->>RP: ID token and access token
    RP->>RP: Validate ID token and nonce
    RP-->>U: Establish application session
    RP->>API: API request with access token
    API-->>RP: Protected resource
```

# 🗁 The `openid` Scope

OpenID Connect is activated by requesting the `openid` scope.

Example:

```text id="7am3qs"
scope=openid profile email
```

Common OIDC scopes include:

| Scope | Purpose |
|---|---|
| `openid` | Indicates an OpenID Connect authentication request |
| `profile` | Requests standard profile claims |
| `email` | Requests email-related claims |
| `address` | Requests address-related claims |
| `phone` | Requests phone-related claims |
| `offline_access` | Requests offline access under applicable provider policies |

Without the `openid` scope, an authorization request is not an OpenID Connect authentication request.

# 🗁 ID Token

An **ID Token** is a security token issued by an OpenID Provider that communicates authentication information about an end user to a relying party.

It is usually represented as a signed JSON Web Token (JWT).

Example:

```json id="wq6ksc"
{
  "iss": "https://identity.example.com",
  "sub": "248289761001",
  "aud": "web-client",
  "exp": 1893456000,
  "iat": 1893452400,
  "nonce": "RANDOM_NONCE_VALUE",
  "email": "user@example.com",
  "email_verified": true
}
```

The values are illustrative.

An ID token contains claims that the relying party validates before establishing an authenticated application session.

# 🗁 ID Token vs Access Token

These tokens have different audiences and purposes.

| Characteristic | ID Token | Access Token |
|---|---|---|
| Purpose | Communicates authentication information | Authorizes access to protected resources |
| Intended recipient | Relying party / OIDC client | Resource server |
| Main information | User authentication claims | Access permissions and token context |
| Typical format | JWT | JWT or opaque token |
| Validation | Performed by the relying party | Performed by the resource server |
| Used for API authorization | No | Yes |

Never use an access token as a substitute for an ID token to authenticate a user.

Likewise, do not send an ID token to an API as an access token.

# 🗁 Standard ID Token Claims

OpenID Connect defines several standard claims.

| Claim | Description |
|---|---|
| `iss` | Issuer identifier of the OpenID Provider |
| `sub` | Subject identifier for the end user |
| `aud` | Intended audience, normally including the client ID |
| `exp` | Expiration time |
| `iat` | Time at which the token was issued |
| `auth_time` | Time when the end user authentication occurred |
| `nonce` | Value used to associate the token with the authentication request |
| `acr` | Authentication Context Class Reference |
| `amr` | Authentication Methods References |
| `azp` | Authorized party |
| `at_hash` | Access-token hash claim, when applicable |
| `c_hash` | Authorization-code hash claim, when applicable |

Claims may be optional or conditional depending on the flow and applicable specification requirements.

# 🗁 Issuer Claim

The `iss` claim identifies the OpenID Provider that issued the ID token.

Example:

```json id="39ktbp"
{
  "iss": "https://identity.example.com"
}
```

The relying party must verify that the issuer exactly matches the expected issuer identifier obtained from trusted provider configuration.

An unexpected issuer can indicate an invalid token or an issuer-confusion attack.

# 🗁 Subject Claim

The `sub` claim identifies the authenticated end user within the issuer's namespace.

Example:

```json id="3pr8jw"
{
  "iss": "https://identity.example.com",
  "sub": "user-123456"
}
```

The combination of `iss` and `sub` is the stable identity reference for an OIDC subject.

Do not assume that email addresses, usernames, or display names are unique or immutable identifiers.

Different OpenID Providers may assign different subject identifiers to the same person.

# 🗁 Audience Claim

The `aud` claim identifies the intended recipient of the ID token.

Example:

```json id="9lv8ea"
{
  "aud": "web-client"
}
```

The relying party must verify that its registered client ID is included in the audience.

When the audience contains multiple values, OIDC validation rules may require checking the `azp` claim.

# 🗁 Authorized Party Claim

The `azp` claim identifies the authorized party to which the ID token was issued.

It is particularly relevant when an ID token has multiple audience values.

The relying party must apply the OIDC validation requirements for `azp` rather than assuming that the `aud` claim alone is sufficient.

# 🗁 Nonce Parameter

The `nonce` parameter is a value generated by the client and included in the authentication request.

The OpenID Provider includes the nonce in the resulting ID token when the request contains it.

The relying party validates that the returned value matches the original request.

Example authorization request:

```http id="bn2gxp"
GET /authorize?
  response_type=code&
  client_id=web-client&
  scope=openid%20profile&
  redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback&
  state=RANDOM_STATE_VALUE&
  nonce=RANDOM_NONCE_VALUE
Host: identity.example.com
```

Example ID token claim:

```json id="am4kn7"
{
  "nonce": "RANDOM_NONCE_VALUE"
}
```

The nonce helps bind the ID token to the authentication request and mitigates replay attacks.

# 🗁 State vs Nonce

Both parameters use random values, but they serve different purposes.

| Parameter | Protocol | Purpose |
|---|---|---|
| `state` | OAuth 2.0 | Correlates authorization request and response; mitigates CSRF |
| `nonce` | OpenID Connect | Associates the ID token with the authentication request and mitigates replay |

Important distinctions:

* `state` is returned through the authorization response.
* `nonce` is returned as a claim in the ID token.
* They should be generated independently.
* Both should be validated when used.
* Neither should be replaced by the other.

# 🗁 ID Token Validation

ID token validation is a critical part of OIDC authentication.

The relying party should validate:

1. The JWT signature using trusted provider keys.
2. The expected signing algorithm.
3. The `iss` claim.
4. The `aud` claim.
5. The `azp` claim when applicable.
6. The `exp` claim.
7. The `iat` claim and applicable time constraints.
8. The `nonce` claim when a nonce was sent.
9. Any flow-specific claims required by the OIDC specification.

The client must obtain trusted signing keys from the configured OpenID Provider, not from an arbitrary URL supplied by an untrusted token.

# 🗁 JWT Signature Verification

An ID token is commonly signed using an asymmetric signing algorithm.

For example:

```text id="5m4f7x"
Header:
{
  "alg": "RS256",
  "kid": "key-2026-01",
  "typ": "JWT"
}
```

The `kid` identifies the signing key in the provider's published JSON Web Key Set (JWKS).

The relying party retrieves the appropriate public key and verifies the signature.

A valid signature proves that the token was signed by the corresponding private key, but it does not by itself establish that the token is valid for the current client or authentication transaction.

Issuer, audience, expiration, nonce, and other required checks must also succeed.

# 🗁 OpenID Provider Discovery

OIDC Discovery allows applications to obtain provider configuration from a standardized metadata endpoint.

The common discovery URL is:

```text id="7s5brc"
https://identity.example.com/.well-known/openid-configuration
```

Example response:

```json id="8rdx0g"
{
  "issuer": "https://identity.example.com",
  "authorization_endpoint": "https://identity.example.com/authorize",
  "token_endpoint": "https://identity.example.com/token",
  "userinfo_endpoint": "https://identity.example.com/userinfo",
  "jwks_uri": "https://identity.example.com/.well-known/jwks.json",
  "response_types_supported": [
    "code"
  ],
  "subject_types_supported": [
    "public"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256"
  ]
}
```

The actual metadata contains additional properties.

Applications should use trusted issuer configuration and validate that the metadata issuer matches the expected issuer identifier.

# 🗁 JWKS Endpoint

**JWKS (JSON Web Key Set)** is a JSON structure containing public keys used by relying parties and resource servers to verify signed tokens.

Example endpoint:

```text id="u4k3jx"
https://identity.example.com/.well-known/jwks.json
```

Example response:

```json id="q1ns4p"
{
  "keys": [
    {
      "kty": "RSA",
      "use": "sig",
      "kid": "key-2026-01",
      "alg": "RS256",
      "n": "PUBLIC_KEY_MODULUS",
      "e": "AQAB"
    }
  ]
}
```

The relying party should:

* Retrieve keys from the trusted provider's `jwks_uri`.
* Select the key matching the token's `kid`.
* Verify the signature with an approved algorithm.
* Cache keys appropriately.
* Refresh keys when an unknown key identifier is encountered.
* Handle signing-key rotation.

Never trust a public key merely because its location is supplied by an unverified JWT header.

# 🗁 UserInfo Endpoint

The UserInfo endpoint is a protected resource that returns claims about the authenticated end user.

The client calls it using an access token.

Example:

```http id="5p2yfw"
GET /userinfo HTTP/1.1
Host: identity.example.com
Authorization: Bearer ACCESS_TOKEN_VALUE
```

Example response:

```json id="4g8lrr"
{
  "sub": "user-123456",
  "name": "Alex Morgan",
  "email": "alex@example.com",
  "email_verified": true,
  "picture": "https://identity.example.com/profiles/user-123456.jpg"
}
```

The UserInfo response's `sub` value must exactly match the `sub` claim in the ID token before the relying party combines the returned information with that authenticated identity.

The available claims depend on the granted scopes and provider policy.

# 🗁 ID Token vs UserInfo Response

| Characteristic | ID Token | UserInfo |
|---|---|---|
| Purpose | Authentication assertion | Additional user claims |
| Delivery | Token endpoint or applicable OIDC response | UserInfo endpoint |
| Format | Signed JWT | JSON response |
| Authentication | Validated by relying party | Access token presented to endpoint |
| Subject | Contains `sub` | Contains `sub` |
| Typical use | Establish identity | Retrieve additional profile information |

The ID token establishes the authentication context. UserInfo provides additional identity claims.

# 🗁 Authentication Methods

OIDC can support several authentication methods depending on the OpenID Provider.

Common examples include:

* Username and password.
* Multi-factor authentication.
* Passkeys and WebAuthn.
* Hardware security keys.
* Enterprise identity federation.
* External identity providers.

The relying party should use the appropriate OIDC claims and provider policies to understand the authentication context.

For example, `auth_time`, `acr`, and `amr` may provide information about authentication timing, assurance context, and authentication methods.

Do not assume that the existence of an ID token guarantees a particular authentication strength.

# 🗁 Single Sign-On (SSO)

OpenID Connect can support Single Sign-On across multiple applications that trust the same OpenID Provider.

The user authenticates with the identity provider, and other relying parties may use the existing provider session to complete authentication without asking the user to enter credentials again.

```mermaid id="9c87pm"
flowchart TD
    U[User] --> OP[OpenID Provider]
    OP --> A[Application A]
    OP --> B[Application B]
    OP --> C[Application C]
    A -->|Valid ID token| SA[Application A Session]
    B -->|Valid ID token| SB[Application B Session]
    C -->|Valid ID token| SC[Application C Session]
```

Each application must independently validate the authentication response and establish its own local session.

SSO does not mean that applications should share session cookies or blindly trust one another's tokens.

# 🗁 Social Login

Social login allows users to authenticate using an identity provider operated by another organization.

Examples include identity providers from major consumer and enterprise platforms.

The application acts as an OIDC relying party and receives an ID token after successful authentication.

A social-login implementation should:

* Validate the ID token.
* Identify users using the issuer and subject.
* Handle account linking carefully.
* Avoid trusting unverified email addresses.
* Apply its own application authorization policies.
* Manage local application sessions securely.

An external identity provider's authentication does not automatically authorize access to every feature in the application.

# 🗁 Account Linking

Account linking connects an external identity to an existing application account.

For example, a user might link an enterprise identity to an account originally created using a local password.

A safe linking process should:

1. Authenticate the user to the existing application account.
2. Initiate a separate OIDC authentication request.
3. Validate the returned ID token.
4. Identify the external account using `iss` and `sub`.
5. Check whether the external identity is already linked to another account.
6. Require confirmation where appropriate.
7. Store the identity association securely.

Do not link accounts solely because two identity providers return the same email address.

# 🗁 OpenID Connect Authorization Code Flow with PKCE

For modern interactive applications, Authorization Code Flow with PKCE is a strong default.

The flow includes:

* `response_type=code`
* `scope=openid`
* `state`
* `nonce`
* `code_challenge`
* `code_challenge_method=S256`
* `code_verifier` at the token endpoint

Example authorization request:

```http id="2mkkv7"
GET /authorize?
  response_type=code&
  client_id=web-client&
  redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback&
  scope=openid%20profile%20email&
  state=RANDOM_STATE_VALUE&
  nonce=RANDOM_NONCE_VALUE&
  code_challenge=GENERATED_CHALLENGE&
  code_challenge_method=S256
Host: identity.example.com
```

After validating the authorization response, the client exchanges the code and verifier at the token endpoint.

The authorization server returns the ID token and access token according to the provider's implementation.

# 🗁 Node.js ID Token Validation Example

The following example uses the `jose` library to verify a signed ID token against trusted OpenID Provider metadata.

It assumes that the application has securely obtained and validated the provider configuration.

```javascript id="9m4trw"
import {
  createRemoteJWKSet,
  jwtVerify,
} from "jose";

const issuer = "https://identity.example.com";
const clientId = "web-client";

const jwks = createRemoteJWKSet(
  new URL(`${issuer}/.well-known/jwks.json`)
);

async function validateIdToken(idToken, expectedNonce) {
  const { payload, protectedHeader } = await jwtVerify(
    idToken,
    jwks,
    {
      issuer,
      audience: clientId,
      algorithms: ["RS256"],
    }
  );

  if (!payload.sub) {
    throw new Error("ID token is missing the subject claim");
  }

  if (!payload.nonce || payload.nonce !== expectedNonce) {
    throw new Error("Invalid ID token nonce");
  }

  if (protectedHeader.typ && protectedHeader.typ !== "JWT") {
    throw new Error("Unexpected token type");
  }

  return {
    issuer: payload.iss,
    subject: payload.sub,
    audience: payload.aud,
    issuedAt: payload.iat,
    expiresAt: payload.exp,
  };
}
```

This is an illustrative validation component, not a complete OIDC implementation.

Production validation must also account for the complete OIDC Core requirements, including the applicable `azp`, time, hash, and flow-specific checks. Use a maintained OpenID Connect client library to handle the protocol and its validation rules.

# 🗁 OpenID Connect Security Best Practices

**Authentication**

* Use Authorization Code Flow with PKCE for modern interactive clients.
* Use `S256` for PKCE.
* Generate and validate `state`.
* Generate and validate `nonce`.
* Use exact redirect URI matching.
* Require HTTPS.
* Avoid deprecated or insecure authentication flows.

**ID token validation**

* Verify the signature.
* Trust only configured issuer metadata and keys.
* Validate `iss`.
* Validate `aud`.
* Validate `azp` when applicable.
* Validate `exp` and applicable time constraints.
* Validate `nonce` when sent.
* Apply flow-specific hash claim requirements.
* Never use an ID token as an API access token.

**Identity management**

* Identify users using the `iss` and `sub` combination.
* Avoid relying on email as a permanent identifier.
* Validate UserInfo subject consistency.
* Handle account linking carefully.
* Apply local authorization independently.
* Protect application sessions.

**Operational security**

* Cache provider metadata and signing keys appropriately.
* Support key rotation.
* Monitor authentication failures.
* Protect tokens and credentials from logs.
* Use maintained OIDC libraries.
* Test the complete authentication flow.

# 🗁 Common OpenID Connect Mistakes

| Mistake | Consequence | Correct approach |
|---|---|---|
| Using OAuth alone for login | Authentication semantics are missing | Use OpenID Connect |
| Treating an access token as an ID token | Wrong token purpose and validation | Validate the ID token |
| Skipping signature verification | Forged tokens may be accepted | Verify with trusted JWKS |
| Ignoring the issuer | Tokens from an unexpected provider may be accepted | Validate `iss` |
| Ignoring the audience | Token may be intended for another client | Validate `aud` and `azp` when applicable |
| Skipping nonce validation | Replay protections are weakened | Validate the original nonce |
| Using email as the permanent identity key | Account collisions or identity changes | Use `iss` and `sub` |
| Trusting unverified UserInfo data | Claims may be associated with the wrong identity | Verify matching `sub` |
| Treating SSO as shared application sessions | Incorrect session boundaries | Maintain independent application sessions |
| Assuming an ID token grants API access | Authentication is confused with authorization | Use access tokens for resource access |

# 🗁 Summary

OpenID Connect extends OAuth 2.0 with standardized user authentication and identity information.

Its central component is the ID token, which communicates authentication claims to a relying party.

OIDC also defines discovery, JWKS, UserInfo, standard scopes, and validation requirements that make identity integration more consistent across applications.

**Remember:** OAuth 2.0 answers what a client can access. OpenID Connect answers who authenticated. An ID token proves an authentication context to the client; an access token authorizes access to a resource server.

# 🗁 References

* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
* [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
* [OpenID Connect Session Management 1.0](https://openid.net/specs/openid-connect-session-1_0.html)
* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
