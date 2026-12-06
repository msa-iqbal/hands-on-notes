# OAuth Fundamentals

**OAuth 2.0** is an authorization framework that enables an application to obtain limited access to protected resources on behalf of a resource owner or on its own behalf.

It allows users to authorize applications to access specific resources without sharing their primary account credentials with those applications.

For example, imagine a photo management application that needs permission to access selected photos from a user's cloud storage account.

Without OAuth, the application might ask the user for their cloud storage username and password. This would expose the user's credentials to another application.

With OAuth 2.0:

1. The application redirects the user to the cloud provider's authorization server.
2. The user authenticates directly with the provider.
3. The provider asks the user to approve the requested permissions.
4. The authorization server issues an authorization grant.
5. The application exchanges the grant for an access token.
6. The application uses the access token to access permitted resources.

The application receives delegated access without handling the user's primary password.

# 🗁 What Problem Does OAuth Solve?

Before OAuth-based delegation, third-party applications often relied on credential sharing.

This approach created several problems:

* Applications had to collect users' primary credentials.
* Users could not easily grant limited permissions.
* Revoking one application's access could require changing the account password.
* Applications might receive broader access than necessary.
* Credential storage increased the impact of application compromise.

OAuth addresses these problems through delegated authorization.

### 🖆 Without OAuth

```mermaid
flowchart TD
    U["User"] -->|"Shares username and password"| APP["Third-Party Application"]
    APP -->|"Uses user credentials"| API["Protected API"]
    API -->|"Returns account data"| APP
    APP -->|"Displays data"| U
```

The third-party application receives credentials that may provide access beyond the intended task.

### 🖆 With OAuth

```mermaid
flowchart TD
    U["User"] -->|"Requests integration"| APP["Third-Party Application"]
    APP -->|"Authorization request"| AS["Authorization Server"]
    U -->|"Authenticates and grants consent"| AS
    AS -->|"Issues access token"| APP
    APP -->|"Access token"| API["Protected API"]
    API -->|"Permitted resources"| APP
    APP --> U
```

The application receives a token with a defined authorization scope rather than the user's primary credentials.

# 🗁 OAuth 2.0 vs Authentication

One of the most important OAuth concepts is the distinction between authentication and authorization.

### 🖆 Authentication

Authentication answers:

**Who are you?**

Examples:

* Verifying a username and password.
* Validating a passkey.
* Verifying a multi-factor authentication challenge.
* Establishing an authenticated user session.

### 🖆 Authorization

Authorization answers:

**What are you allowed to access or perform?**

Examples:

* Reading a user's profile.
* Uploading files.
* Accessing a calendar.
* Managing a repository.
* Calling a protected API.

### 🖆 OAuth 2.0

OAuth 2.0 delegates authorization. It does not, by itself, define a standardized method for authenticating the resource owner to the client.

If an application needs standardized user authentication, it should use **OpenID Connect (OIDC)**, which extends OAuth 2.0.

| Feature | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Primary purpose | Authorization | Authentication |
| Delegated API access | Yes | Uses OAuth capabilities |
| Standard identity layer | No | Yes |
| ID token | Not defined by OAuth 2.0 | Yes |
| Access token | Yes | Yes |
| User identity information | Not standardized as an authentication assertion | Defined through ID token and UserInfo |

An access token is intended for accessing protected resources. It should not automatically be treated as proof of the user's identity.

# 🗁 OAuth 2.0 Core Concepts

### 🖆 Resource Owner

The **Resource Owner** is the entity that owns or controls the protected resources.

In a typical user-delegation scenario, the resource owner is the user.

Example:

A user owns a cloud storage account containing private documents.

### 🖆 Client

The **Client** is the application requesting authorization to access protected resources.

Examples:

* A React web application.
* A mobile application.
* A backend application.
* A third-party integration.
* An automated service.

The client may be classified as public or confidential.

**Public client:**

A client that cannot reliably protect credentials, such as a browser-based application or a native mobile application.

**Confidential client:**

A client capable of securely protecting credentials, such as a backend service operating in a controlled server environment.

A client secret embedded in browser JavaScript or a mobile application cannot be considered confidential.

### 🖆 Authorization Server

The **Authorization Server** is responsible for handling authorization requests and issuing authorization credentials.

Typical responsibilities include:

* Authenticating the resource owner.
* Obtaining consent where required.
* Validating authorization requests.
* Issuing authorization codes.
* Issuing access tokens.
* Issuing refresh tokens when supported.
* Enforcing authorization policies.

Examples include enterprise identity providers and dedicated OAuth authorization platforms.

### 🖆 Resource Server

The **Resource Server** hosts protected resources and accepts valid access tokens.

Examples:

* A user profile API.
* A cloud storage API.
* A payment API.
* A repository management API.

The resource server validates the presented access token and determines whether it grants access to the requested resource.

### 🖆 Scope

A **Scope** represents a requested category of access.

Examples:

```text
profile
email
files:read
files:write
calendar:read
```

The authorization server determines which requested scopes are permitted.

The resource server must enforce the resulting authorization boundaries.

### 🖆 Access Token

An **Access Token** is a credential used by a client to access protected resources.

It may be:

* A JWT.
* An opaque random token.
* Another token format supported by the authorization server and resource server.

Access tokens should be protected because anyone possessing a valid bearer token may be able to use it within its authorization and validity limits.

### 🖆 Refresh Token

A **Refresh Token** is a credential that can be exchanged for a new access token under the authorization server's policies.

It is generally used to obtain renewed access without requiring the resource owner to repeat the entire authorization process.

Refresh tokens require stronger protection because they can provide continued access over a longer period.

### 🖆 Authorization Code

An **Authorization Code** is a temporary credential issued by the authorization server after successful authorization.

The client exchanges this code for an access token through the token endpoint.

The authorization code is not the access token itself.

### 🖆 Redirect URI

A **Redirect URI** is the registered endpoint to which the authorization server sends the user after processing an authorization request.

The client must use an appropriately registered redirect URI.

Exact redirect URI validation helps prevent authorization codes and other authorization responses from being sent to unauthorized destinations.

# 🗁 OAuth 2.0 High-Level Workflow

The following diagram illustrates a typical Authorization Code Flow.

```mermaid
sequenceDiagram
    participant User
    participant Client
    participant AS as Authorization Server
    participant RS as Resource Server

    User->>Client: Start authorization
    Client->>AS: Authorization request
    AS->>User: Authenticate and request consent
    User->>AS: Approve requested access
    AS-->>Client: Redirect with authorization code
    Client->>AS: Exchange code for tokens
    AS-->>Client: Access token
    Client->>RS: Request protected resource
    RS->>RS: Validate access token and permissions
    RS-->>Client: Return authorized resource
```

The exact details depend on the selected OAuth flow and client type.

# 🗁 Public and Confidential Clients

OAuth clients differ in their ability to protect credentials.

### 🖆 Public Clients

Public clients cannot reliably keep a client secret confidential.

Examples:

* Single-page applications running in browsers.
* Native mobile applications.
* Desktop applications distributed to users.

A secret embedded in these applications can be extracted by users or attackers.

Public clients should use Authorization Code Flow with PKCE.

### 🖆 Confidential Clients

Confidential clients operate in environments where credentials can be protected.

Examples:

* Backend web applications.
* Server-side API integrations.
* Controlled machine-to-machine services.

Confidential clients may authenticate to the authorization server using an appropriate client authentication method.

A client secret should be stored securely on the server, not exposed to the browser.

### 🖆 Comparison

| Characteristic | Public Client | Confidential Client |
|---|---|---|
| Can protect a client secret | No | Yes, under suitable operational controls |
| Typical environment | Browser or mobile device | Protected backend |
| Client authentication | Cannot rely on a shared secret | May use a secret or stronger authentication |
| Recommended authorization flow | Authorization Code with PKCE | Authorization Code with PKCE or another suitable flow |
| Credential storage | Avoid embedded secrets | Secure server-side storage |

# 🗁 OAuth Authorization Grants

An **Authorization Grant** represents an authorization mechanism through which a client obtains an access token.

Common OAuth 2.0 grant types and related mechanisms include:

| Grant or mechanism | Typical purpose |
|---|---|
| Authorization Code | User-delegated authorization |
| Authorization Code with PKCE | Secure authorization for public and confidential clients |
| Client Credentials | Machine-to-machine authorization |
| Refresh Token | Renewing access tokens |
| Device Authorization | Authorization on devices with limited input capabilities |

The implicit grant and Resource Owner Password Credentials grant are legacy approaches that should not be used for new implementations.

The Authorization Code Flow with PKCE is the preferred approach for most interactive user authorization scenarios.

# 🗁 OAuth Tokens and Their Responsibilities

OAuth distinguishes between different credentials used during authorization.

| Credential | Purpose | Typical lifecycle |
|---|---|---|
| Authorization Code | Exchange authorization result for tokens | Short-lived and single-use |
| Access Token | Access protected resources | Relatively short-lived |
| Refresh Token | Obtain new access tokens | Longer-lived and policy-controlled |
| Client Credential | Authenticate a confidential client | Managed according to client authentication policy |

These credentials are not interchangeable.

For example, an authorization code should not be sent to a resource server as though it were an access token.

# 🗁 OAuth Security Boundaries

OAuth involves multiple systems, each with its own security responsibilities.

```mermaid
flowchart TD
    subgraph UserEnvironment["User Environment"]
        U["User"]
        B["Browser or Mobile Application"]
    end

    subgraph AuthorizationDomain["Authorization Domain"]
        AS["Authorization Server"]
        TOK["Token Endpoint"]
    end

    subgraph ApplicationDomain["Application Domain"]
        C["OAuth Client"]
    end

    subgraph ResourceDomain["Resource Domain"]
        RS["Resource Server"]
        DATA["Protected Resources"]
    end

    U --> B
    B --> C
    C --> AS
    AS --> TOK
    TOK --> C
    C --> RS
    RS --> DATA
```

Each boundary needs appropriate security controls.

**Client responsibilities:**

* Protect tokens.
* Validate authorization responses.
* Use secure redirect URIs.
* Use PKCE for authorization code flows.
* Request only necessary scopes.
* Protect refresh tokens.
* Validate token-related data where applicable.

**Authorization server responsibilities:**

* Authenticate resource owners.
* Enforce consent and authorization policies.
* Validate clients and redirect URIs.
* Issue tokens securely.
* Apply token expiration and revocation policies.

**Resource server responsibilities:**

* Validate access tokens.
* Enforce scopes and permissions.
* Validate token issuer and audience where applicable.
* Reject expired or otherwise invalid tokens.
* Apply resource-level authorization checks.

# 🗁 Common OAuth Use Cases

### 🖆 Third-Party Application Integration

A user authorizes an application to access selected data from an external provider.

Example:

A reporting application receives permission to read repository information without receiving the user's repository password.

### 🖆 Single Sign-On

Applications use an identity provider to establish user authentication.

For standardized authentication using OAuth-based infrastructure, OpenID Connect should be used.

### 🖆 API Authorization

An API gateway or backend service validates access tokens before allowing requests to protected endpoints.

### 🖆 Machine-to-Machine Communication

A backend service obtains an access token using its own client identity and uses that token to access another service.

This is commonly implemented using Client Credentials Flow.

### 🖆 Microservice Authorization

A service obtains or receives a token representing an authorized caller and presents it to another protected service.

The receiving service validates the token and independently enforces the required authorization policy.

# 🗁 OAuth 2.0 Best Practices at a Glance

* Use Authorization Code Flow with PKCE for interactive user authorization.
* Use Client Credentials Flow for appropriate machine-to-machine communication.
* Do not use the implicit grant for new implementations.
* Do not use the Resource Owner Password Credentials grant.
* Use HTTPS for authorization and token endpoints.
* Validate redirect URIs strictly.
* Use PKCE with the `S256` challenge method.
* Use the `state` parameter to protect authorization responses against request forgery and response correlation attacks.
* Request the minimum necessary scopes.
* Keep access tokens short-lived according to the application's risk requirements.
* Protect refresh tokens and apply rotation or sender-constraining where appropriate.
* Validate tokens at the resource server.
* Do not treat an access token as an ID token.
* Use OpenID Connect when user authentication is required.
* Never expose confidential client credentials in browser code.
* Use maintained OAuth and OIDC libraries instead of implementing protocol cryptography manually.

# 🗁 Practical Learning Sequence

Study the remaining files in this section in order:

1. `02-oauth-roles.md` — Understand each OAuth participant and its responsibilities.
2. `03-oauth-flows.md` — Compare authorization grants and flows.
3. `04-authorization-code.md` — Understand the Authorization Code Flow.
4. `05-pkce.md` — Learn how PKCE protects authorization codes.
5. `06-client-credentials.md` — Implement machine-to-machine authorization.
6. `07-refresh-tokens.md` — Understand token renewal and protection.
7. `08-scopes-and-consent.md` — Design permission boundaries and consent.
8. `09-openid-connect.md` — Understand authentication using OIDC.
9. `10-oauth-security-best-practices.md` — Apply security controls across OAuth implementations.

# 🗁 Summary

OAuth 2.0 provides a standardized framework for delegated authorization.

Its core components are the resource owner, client, authorization server, and resource server.

The framework allows applications to access protected resources using limited authorization credentials rather than collecting users' primary credentials.

Understanding the distinction between authentication and authorization, the responsibilities of each participant, the authorization grant types, and token security is essential before implementing OAuth in production applications.
