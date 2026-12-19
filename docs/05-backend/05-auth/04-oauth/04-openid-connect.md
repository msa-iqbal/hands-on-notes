# OpenID Connect (OIDC)

OpenID Connect (OIDC) is an identity layer built on top of OAuth 2.0.

It allows applications to authenticate users and obtain standardized information about their identities.

OAuth 2.0 primarily addresses authorization: granting applications access to protected resources.

OpenID Connect extends this framework with authentication capabilities.

It introduces the **ID Token**, a security token containing claims about the authentication event and the authenticated user.

OIDC is widely used for:

* User login and authentication.
* Single Sign-On (SSO).
* Social login.
* Enterprise identity management.
* Authentication across multiple applications.
* Integration with identity providers.

Popular identity providers that support OpenID Connect include Google, Microsoft Entra ID, Auth0, Keycloak, and Okta.

# 🗁 OAuth 2.0 vs OpenID Connect

OAuth 2.0 and OpenID Connect are closely related but serve different purposes.

| Feature | OAuth 2.0 | OpenID Connect |
| --- | --- | --- |
| Primary purpose | Authorization | Authentication and identity |
| Main credential | Access Token | ID Token |
| User identity | Not standardized by core OAuth | Standardized through ID Token claims and UserInfo |
| User information | Provider-specific or API-specific | Standardized identity claims |
| Authentication protocol | Not defined by core OAuth | Defined by OIDC |
| SSO support | Not provided by itself | Supports federated authentication and SSO |

Consider an application that allows users to sign in through an external identity provider.

OAuth 2.0 can provide an access token for accessing protected APIs.

However, the application also needs a standardized way to establish the user's authenticated identity.

OpenID Connect provides this through the ID Token and its validation rules.

# 🗁 OpenID Connect Architecture

OIDC uses the OAuth 2.0 architecture and introduces additional identity-related functionality.

Its main participants are:

* **End User:** The person authenticating.
* **Relying Party (RP):** The application that relies on the identity provider for authentication.
* **OpenID Provider (OP):** The identity provider that authenticates users and issues ID Tokens.

An OpenID Provider also implements the relevant OAuth authorization-server functionality.

The relying party is generally an OAuth client.

Architecture:

```text
             End User
                 |
                 | Initiates Login
                 v
          Relying Party
           Application
                 |
                 | OIDC Authorization Request
                 v
          OpenID Provider
                 |
                 | Authenticate User
                 | Apply Authentication Policy
                 v
             End User
                 |
                 | Authentication
                 v
          OpenID Provider
                 |
                 | Authorization Code
                 v
          Relying Party
                 |
                 | Token Exchange
                 v
          OpenID Provider
                 |
                 | ID Token
                 | Access Token
                 | Optional Refresh Token
                 v
          Relying Party
                 |
                 | Validate ID Token
                 v
          Authenticated Session
```

# 🗁 OpenID Connect Endpoints

An OpenID Provider exposes endpoints for authentication and identity-related operations.

| Endpoint | Responsibility |
| --- | --- |
| Authorization Endpoint | Initiates authentication and authorization |
| Token Endpoint | Exchanges authorization codes for tokens |
| UserInfo Endpoint | Returns claims about the authenticated user |
| JWKS URI | Publishes public keys used to verify signed tokens |
| Discovery Endpoint | Publishes OpenID Provider configuration |
| Revocation Endpoint | Supports token revocation when implemented |
| Introspection Endpoint | Supports token introspection when implemented |

The exact endpoints depend on the provider's configuration.

# 🗁 OpenID Connect Discovery

OpenID Connect Discovery allows an application to discover an identity provider's configuration automatically.

The standard discovery document is commonly available at:

```text
https://identity-provider.example.com/.well-known/openid-configuration
```

Example:

```json
{
  "issuer": "https://identity-provider.example.com",
  "authorization_endpoint": "https://identity-provider.example.com/authorize",
  "token_endpoint": "https://identity-provider.example.com/token",
  "userinfo_endpoint": "https://identity-provider.example.com/userinfo",
  "jwks_uri": "https://identity-provider.example.com/.well-known/jwks.json",
  "response_types_supported": [
    "code"
  ],
  "subject_types_supported": [
    "public"
  ],
  "id_token_signing_alg_values_supported": [
    "RS256"
  ],
  "scopes_supported": [
    "openid",
    "profile",
    "email"
  ]
}
```

Applications use this metadata to discover the provider's supported endpoints and capabilities.

The discovery document must be retrieved from a trusted issuer.

The application's configured issuer and the metadata's issuer value must match according to the protocol requirements.

# 🗁 OpenID Connect Authorization Code Flow

OIDC commonly uses the OAuth 2.0 Authorization Code Flow with PKCE.

The major difference is that the authorization request includes the `openid` scope.

Example authorization request:

```http
GET /authorize?
  response_type=code&
  client_id=web-client-123&
  redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback&
  scope=openid%20profile%20email&
  state=RANDOM_STATE&
  nonce=RANDOM_NONCE&
  code_challenge=PKCE_CHALLENGE&
  code_challenge_method=S256 HTTP/1.1

Host: identity-provider.example.com
```

The `openid` scope identifies the request as an OpenID Connect authentication request.

After successful authentication, the provider redirects the user to the registered callback with an authorization code.

The client exchanges the code at the token endpoint.

The response may include:

```json
{
  "access_token": "ACCESS_TOKEN_VALUE",
  "token_type": "Bearer",
  "expires_in": 900,
  "id_token": "SIGNED_ID_TOKEN",
  "refresh_token": "REFRESH_TOKEN_VALUE"
}
```

The client validates the ID Token before treating the user as authenticated.

# 🗁 ID Token

An ID Token is a JSON Web Token (JWT) that contains claims about an authentication event.

It communicates identity information from the OpenID Provider to the relying party.

Example decoded payload:

```json
{
  "iss": "https://identity-provider.example.com",
  "sub": "user-123",
  "aud": "web-client-123",
  "exp": 1795364100,
  "iat": 1795363200,
  "auth_time": 1795363100,
  "nonce": "RANDOM_NONCE",
  "email": "user@example.com",
  "email_verified": true,
  "name": "Example User"
}
```

Important claims:

| Claim | Description |
| --- | --- |
| `iss` | Issuer that created the token |
| `sub` | Subject identifier of the authenticated user |
| `aud` | Intended audience, normally including the client ID |
| `exp` | Token expiration time |
| `iat` | Time the token was issued |
| `auth_time` | Time the user authentication occurred |
| `nonce` | Value associated with the original authentication request |
| `email` | User's email address, when provided |
| `email_verified` | Whether the provider asserts that the email is verified |
| `name` | User's display name, when provided |

The `sub` claim is the primary stable identifier for the user within an issuer's namespace.

Applications should generally identify external users using the combination of `iss` and `sub`, rather than relying on email addresses.

Email addresses can change and may not be unique across identity providers.

# 🗁 ID Token vs Access Token

An ID Token and an Access Token are different credentials.

| Feature | ID Token | Access Token |
| --- | --- | --- |
| Purpose | Communicates authentication information | Grants access to protected resources |
| Intended recipient | Relying party | Resource server |
| Main content | Identity and authentication claims | Authorization information or token reference |
| Validation | OIDC ID Token validation rules | Access-token validation rules |
| Typical format | JWT | JWT or opaque token |
| Used for API authorization | No | Yes |

An ID Token should not be sent to an API as a substitute for an access token.

Likewise, an access token should not automatically be treated as proof of user authentication by the client.

# 🗁 ID Token Validation

The relying party must validate an ID Token before accepting it.

Decoding a JWT is not sufficient.

The application must verify its cryptographic signature and validate its claims.

Important validation steps:

**Signature Validation**

Verify the signature using a trusted key published through the provider's JWKS endpoint.

**Issuer Validation**

The `iss` claim must match the expected issuer.

**Audience Validation**

The `aud` claim must identify the client application.

**Expiration Validation**

The current time must be before the token's `exp` value, allowing only appropriate clock-skew tolerance.

**Issued-at Validation**

Validate the `iat` claim according to the application's token policy and OIDC requirements.

**Nonce Validation**

If the authentication request included a nonce, verify that the ID Token contains the matching value.

**Additional Claim Validation**

Depending on the response and client configuration, validate:

* `azp` when applicable.
* `auth_time` when `max_age` was requested.
* Authentication context claims when required.
* Hash-related claims when applicable to the response type.

The client must follow the complete OIDC validation rules, not just a subset of these checks.

# 🗁 Nonce Parameter

The `nonce` parameter is an OpenID Connect security mechanism.

It associates an ID Token with the authentication request that initiated the transaction.

The client generates an unpredictable nonce:

```javascript
import { randomBytes } from "node:crypto";

const nonce = randomBytes(32).toString("base64url");
```

The nonce is included in the authorization request:

```text
scope=openid profile email
nonce=RANDOM_NONCE
```

The OpenID Provider includes it in the resulting ID Token.

The client validates the returned value against the original nonce.

```javascript
if (idTokenNonce !== storedNonce) {
  throw new Error("Invalid OIDC nonce");
}
```

The nonce should be stored securely and associated with the corresponding authentication transaction.

The `state` and `nonce` parameters have different purposes:

| Parameter | Purpose |
| --- | --- |
| `state` | Correlates authorization requests and responses |
| `nonce` | Binds the ID Token to the authentication request |

Both should be generated using cryptographically secure randomness.

# 🗁 UserInfo Endpoint

The UserInfo endpoint returns additional claims about the authenticated user.

The client calls it using an access token.

Example:

```http
GET /userinfo HTTP/1.1
Host: identity-provider.example.com
Authorization: Bearer ACCESS_TOKEN_VALUE
```

Example response:

```json
{
  "sub": "user-123",
  "name": "Example User",
  "given_name": "Example",
  "family_name": "User",
  "email": "user@example.com",
  "email_verified": true,
  "picture": "https://images.example.com/profile.jpg"
}
```

The `openid` scope is required for an OIDC UserInfo request.

Additional scopes control which optional claims the provider may return.

Common scopes:

| Scope | Typical Information |
| --- | --- |
| `openid` | Establishes an OIDC authentication request |
| `profile` | Profile-related claims |
| `email` | Email-related claims |
| `address` | Address-related claims |
| `phone` | Phone-number-related claims |
| `offline_access` | Requests offline access, often involving refresh tokens |

The exact claims returned depend on the provider, granted permissions, and applicable policies.

The UserInfo response's `sub` must match the subject of the validated ID Token before the client combines the information.

# 🗁 JSON Web Key Set (JWKS)

A JSON Web Key Set (JWKS) is a document containing public keys used to verify signed tokens.

An OpenID Provider publishes its JWKS endpoint through discovery metadata.

Example:

```text
https://identity-provider.example.com/.well-known/jwks.json
```

Example response:

```json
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

Important fields:

| Field | Purpose |
| --- | --- |
| `kty` | Cryptographic key type |
| `use` | Intended key usage |
| `kid` | Identifies a particular key |
| `alg` | Associated signing algorithm |
| `n` | RSA modulus |
| `e` | RSA public exponent |

The `kid` header in a signed JWT helps the validator select the appropriate public key.

Applications should cache JWKS data appropriately and refresh it when a trusted provider rotates signing keys.

Never trust arbitrary keys supplied by an untrusted token header.

# 🗁 Single Sign-On (SSO)

Single Sign-On allows users to authenticate once and access multiple applications without independently entering credentials for every application.

OIDC supports federated authentication between applications and identity providers.

Example:

```text
                 User
                  |
                  | Login
                  v
             Identity Provider
                  |
          Authenticated Session
                  |
          +-------+-------+
          |       |       |
          v       v       v
        App A   App B   App C
          |       |       |
          +-------+-------+
                  |
             Shared Identity
```

Each application independently establishes its own application session after validating the identity provider's authentication response.

The identity provider's session and the application's local session are separate.

Logging out of one application does not automatically terminate every other application session unless a suitable logout mechanism is implemented.

# 🗁 OpenID Connect Logout

OpenID Connect supports several logout-related mechanisms.

**RP-Initiated Logout**

The relying party redirects the user to the provider's logout endpoint.

The endpoint is commonly discovered through the provider's metadata.

The request may include:

* `id_token_hint`
* `post_logout_redirect_uri`
* `state`

Example:

```text
https://identity-provider.example.com/logout
  ?id_token_hint=SIGNED_ID_TOKEN
  &post_logout_redirect_uri=https%3A%2F%2Fapp.example.com%2Flogged-out
  &state=LOGOUT_STATE
```

The provider processes the logout request according to its implementation and supported specifications.

**Front-Channel Logout**

The identity provider notifies relying parties through browser-based communication.

This mechanism can be affected by browser privacy restrictions and third-party cookie policies.

**Back-Channel Logout**

The identity provider sends logout notifications directly to relying parties through a server-to-server mechanism.

Applications can use these notifications to invalidate associated local sessions.

Logout implementations should validate logout messages and identify the correct local sessions before invalidation.

# 🗁 Authentication Context and Claims

OIDC provides standardized claims that describe authentication and user identity.

Some useful claims include:

| Claim | Description |
| --- | --- |
| `auth_time` | Time of user authentication |
| `acr` | Authentication context class reference |
| `amr` | Authentication methods used |
| `azp` | Authorized party |
| `sid` | Session identifier, when supported |

These claims can help applications enforce authentication policies.

For example, a sensitive operation may require recent authentication or a stronger authentication method.

The application should not assume that a particular claim value has the same meaning across every provider without understanding its documented semantics.

# 🗁 OIDC Authentication with Node.js

The `openid-client` package provides functionality for OpenID Connect discovery, authorization, token exchange, and token validation.

Install it:

```bash
npm install openid-client
```

Example:

```javascript
import * as client from "openid-client";

const config = await client.discovery(
  new URL("https://identity-provider.example.com"),
  process.env.OIDC_CLIENT_ID,
  process.env.OIDC_CLIENT_SECRET
);
```

The library discovers the provider configuration.

A modern authorization request can use PKCE and nonce:

```javascript
import { randomBytes } from "node:crypto";

const codeVerifier = client.randomPKCECodeVerifier();

const codeChallenge =
  await client.calculatePKCECodeChallenge(codeVerifier);

const state = randomBytes(32).toString("base64url");
const nonce = randomBytes(32).toString("base64url");

const authorizationUrl = client.buildAuthorizationUrl(
  config,
  {
    redirect_uri: "https://app.example.com/auth/callback",
    response_type: "code",
    scope: "openid profile email",
    code_challenge: codeChallenge,
    code_challenge_method: "S256",
    state,
    nonce
  }
);
```

Redirect the browser to the generated URL.

After the callback, process the authorization response:

```javascript
const currentUrl = new URL(
  "https://app.example.com/auth/callback?code=AUTHORIZATION_CODE&state=RETURNED_STATE"
);

const tokens = await client.authorizationCodeGrant(
  config,
  currentUrl,
  {
    pkceCodeVerifier: storedCodeVerifier,
    expectedState: storedState,
    expectedNonce: storedNonce
  }
);

const claims = tokens.claims();

console.log({
  subject: claims.sub,
  issuer: claims.iss,
  email: claims.email,
  name: claims.name
});
```

This example assumes that the application has securely retrieved the verifier, state, and nonce from the original transaction.

The library performs protocol-level callback processing and ID Token validation according to its configuration and supported implementation.

In production:

* Validate the provider's issuer.
* Use the provider's trusted discovery metadata.
* Protect client credentials.
* Store tokens securely.
* Establish an application session after successful authentication.
* Avoid logging complete token responses.
* Use stable identity identifiers.
* Handle token expiration and logout appropriately.

# 🗁 Mapping External Identities to Local Users

Applications commonly maintain their own user database while using an external provider for authentication.

A typical identity record might contain:

```json
{
  "id": "local-user-456",
  "provider": "https://identity-provider.example.com",
  "providerSubject": "user-123",
  "email": "user@example.com",
  "displayName": "Example User"
}
```

A robust identity mapping uses:

```text
issuer + subject
```

For example:

```javascript
const externalIdentity = {
  issuer: claims.iss,
  subject: claims.sub
};
```

The application searches for an existing linked identity using both values.

Do not automatically link accounts solely because two providers return the same email address.

Email ownership and verification policies differ between providers.

Account linking should require a deliberate and verified process.

# 🗁 OIDC Security Best Practices

* Use Authorization Code Flow with PKCE.
* Require HTTPS.
* Validate the ID Token signature.
* Validate issuer and audience.
* Validate token expiration.
* Validate nonce when included in the authentication request.
* Validate state.
* Trust only configured identity providers.
* Use trusted discovery metadata and JWKS endpoints.
* Support signing-key rotation.
* Use exact redirect URI registration.
* Protect client credentials.
* Avoid exposing access tokens and refresh tokens.
* Use secure application sessions.
* Protect cookies with appropriate attributes.
* Avoid account linking based only on email addresses.
* Implement logout according to the application's session requirements.
* Follow current OIDC and OAuth security specifications.

# 🗁 Common OIDC Mistakes

| Mistake | Correct Approach |
| --- | --- |
| Using an access token as an ID Token | Validate the actual ID Token |
| Decoding JWT without verifying its signature | Perform complete cryptographic and claim validation |
| Ignoring the issuer | Verify `iss` against the trusted provider |
| Ignoring the audience | Verify `aud` identifies the client |
| Skipping nonce validation | Validate the original authentication transaction |
| Treating email as a permanent identity | Use issuer and subject |
| Trusting arbitrary JWKS URLs | Use trusted discovery metadata |
| Assuming provider logout clears local sessions | Explicitly manage local application sessions |
| Exposing tokens to browser scripts unnecessarily | Consider secure server-side token storage |
| Automatically linking accounts by email | Require verified account-linking procedures |

# 🗁 OAuth 2.0 and OIDC Testing Checklist

**Authorization**

* [ ] Verify that the authorization request contains the `openid` scope.
* [ ] Verify PKCE challenge generation.
* [ ] Verify state validation.
* [ ] Verify nonce generation.
* [ ] Test successful authentication.
* [ ] Test denied authentication.
* [ ] Test invalid redirect URIs.

**ID Token Validation**

* [ ] Verify the token signature.
* [ ] Verify the issuer.
* [ ] Verify the audience.
* [ ] Verify expiration.
* [ ] Verify nonce.
* [ ] Test an invalid signature.
* [ ] Test an expired token.
* [ ] Test an incorrect issuer.
* [ ] Test an incorrect audience.

**Identity Management**

* [ ] Identify users using issuer and subject.
* [ ] Handle missing optional claims.
* [ ] Handle changed email addresses.
* [ ] Test account linking.
* [ ] Test multiple identity providers.
* [ ] Test local session expiration.

**Session and Logout**

* [ ] Test local logout.
* [ ] Test provider logout where supported.
* [ ] Invalidate local sessions appropriately.
* [ ] Protect session cookies.
* [ ] Test expired and revoked credentials.

# 🗁 Key Takeaways

* OpenID Connect is an identity layer built on OAuth 2.0.
* OAuth 2.0 handles delegated authorization; OIDC adds standardized authentication.
* An OpenID Provider authenticates users and issues ID Tokens.
* A Relying Party depends on the provider to establish user identity.
* The `openid` scope identifies an OIDC authentication request.
* ID Tokens contain authentication and identity claims.
* Access Tokens grant access to protected resources.
* ID Tokens must be cryptographically verified and their claims validated.
* The `nonce` parameter binds an ID Token to an authentication request.
* The `state` parameter correlates authorization requests and responses.
* Discovery metadata and JWKS support provider configuration and token verification.
* The combination of issuer and subject provides a reliable external identity key.
* OIDC supports federated authentication and SSO.
* Secure session management remains the responsibility of each relying application.
