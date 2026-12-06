# OAuth 2.0 Roles

OAuth 2.0 defines four primary roles that work together to provide delegated authorization:

* Resource Owner
* Client
* Authorization Server
* Resource Server

Understanding these roles is essential for designing OAuth integrations, securing API access, and implementing authorization flows correctly.

Each role has a distinct responsibility. In some architectures, multiple roles may be operated by the same organization or infrastructure, but their protocol responsibilities remain conceptually separate.

# 🗁 The Four Primary OAuth 2.0 Roles

### 🖆 Resource Owner

The **Resource Owner** is the entity that has the authority to grant access to a protected resource.

In most user-delegated authorization scenarios, the resource owner is an end user.

Examples:

* A user who owns a cloud storage account.
* A customer who owns profile information.
* A developer who controls a source-code repository.
* An employee who manages organizational documents.

Responsibilities include:

* Controlling access to protected resources.
* Authenticating to the authorization server when required.
* Reviewing requested permissions.
* Granting or denying authorization.
* Revoking previously granted access where supported.

The resource owner does not need to share their primary credentials with the client application.

### 🖆 Client

The **Client** is the application requesting authorization to access protected resources.

Examples:

* A React frontend.
* A Node.js backend.
* A mobile application.
* A desktop application.
* A third-party reporting application.
* An automated integration.

Responsibilities include:

* Initiating authorization requests.
* Identifying itself to the authorization server when applicable.
* Requesting appropriate scopes.
* Receiving authorization responses.
* Exchanging authorization codes for tokens.
* Protecting access and refresh tokens.
* Sending access tokens to resource servers.

A client must not request permissions beyond what its functionality requires.

#### 🖆 Public Client

A public client cannot reliably protect confidential credentials.

Examples:

* Browser-based applications.
* Native mobile applications.
* Desktop applications distributed to end users.

A client secret embedded in JavaScript or a mobile application can be extracted. Therefore, it must not be treated as a confidential credential.

Public clients should use Authorization Code Flow with PKCE.

#### 🖆 Confidential Client

A confidential client can protect its credentials within a controlled environment.

Examples:

* Server-side web applications.
* Backend services.
* Protected enterprise integrations.

A confidential client may authenticate to the authorization server using an appropriate client authentication method.

Client authentication does not replace authorization. The authorization server must still evaluate the requested grant, scopes, and policies.

### 🖆 Authorization Server

The **Authorization Server** issues authorization credentials after processing authorization requests.

It is responsible for enforcing authorization policies and managing the authorization process.

Typical responsibilities include:

* Authenticating resource owners.
* Validating client applications.
* Validating redirect URIs.
* Processing authorization requests.
* Obtaining user consent when required.
* Issuing authorization codes.
* Exchanging valid grants for access tokens.
* Issuing refresh tokens when supported.
* Enforcing token expiration and revocation policies.

The authorization server commonly exposes two important endpoints.

**Authorization Endpoint**

The authorization endpoint handles authorization requests, typically through the user's browser.

Example:

```text
https://identity.example.com/authorize
```

**Token Endpoint**

The token endpoint processes token requests, such as exchanging an authorization code for access and refresh tokens.

Example:

```text
https://identity.example.com/token
```

These are illustrative endpoint URLs. Actual endpoint paths depend on the authorization server.

### 🖆 Resource Server

The **Resource Server** hosts protected resources and accepts access tokens.

Examples:

* User profile APIs.
* File storage APIs.
* Payment APIs.
* Repository APIs.
* Internal business services.

Responsibilities include:

* Receiving access tokens.
* Validating token authenticity and relevant claims.
* Checking token expiration.
* Verifying the intended audience.
* Enforcing scopes and permissions.
* Applying resource-level authorization.
* Returning protected resources only when access is permitted.

A valid token does not automatically grant access to every resource hosted by the server.

The resource server must evaluate the requested operation against the token's permissions and its own authorization policies.

# 🗁 OAuth 2.0 Roles Architecture

The following diagram illustrates how the four roles interact.

```mermaid
flowchart TD
    RO["Resource Owner"]
    C["OAuth 2.0 Client"]
    AS["Authorization Server"]
    RS["Resource Server"]
    PR["Protected Resources"]

    RO -->|"Authorizes access"| AS
    C -->|"Authorization request"| AS
    AS -->|"Authorization response / code"| C
    C -->|"Token request"| AS
    AS -->|"Access token"| C
    C -->|"Access token"| RS
    RS -->|"Validates token and permissions"| RS
    RS -->|"Authorized access"| PR
    PR -->|"Resource response"| RS
    RS -->|"Protected data"| C
```

# 🗁 Interaction Between OAuth 2.0 Roles

Consider a third-party application that wants to read a user's cloud storage files.

### 🖆 Step 1: Authorization Request

The client redirects the resource owner to the authorization server.

The request identifies:

* The client.
* The requested scopes.
* The redirect URI.
* The response type.
* The authorization request state.
* The PKCE challenge when PKCE is used.

### 🖆 Step 2: Resource Owner Authentication

The authorization server authenticates the resource owner using its supported authentication mechanisms.

The client does not receive the user's primary credentials.

### 🖆 Step 3: Consent and Authorization

The authorization server evaluates the request and obtains consent where required.

For example, the user may approve:

```text
files:read
```

The user may reject additional permissions such as:

```text
files:write
```

The exact consent behavior depends on the authorization server's policies and any existing authorization grants.

### 🖆 Step 4: Authorization Response

After successful authorization, the authorization server redirects the user-agent to the registered redirect URI.

In Authorization Code Flow, the response typically contains a short-lived authorization code and the original state value.

### 🖆 Step 5: Token Exchange

The client sends the authorization code to the token endpoint.

The authorization server validates the request and, when applicable, verifies client authentication and PKCE.

If successful, it issues an access token and may issue a refresh token.

### 🖆 Step 6: Protected Resource Request

The client sends the access token to the resource server.

A common request format is:

```http
GET /api/files HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN
```

The resource server validates the token and checks whether the requested operation is authorized.

### 🖆 Step 7: Resource Response

If authorization succeeds, the resource server returns the permitted data.

Otherwise, it rejects the request.

# 🗁 Authorization Server vs Resource Server

These two roles are often confused because they may belong to the same organization or product.

However, their responsibilities are different.

| Feature | Authorization Server | Resource Server |
|---|---|---|
| Primary responsibility | Issue authorization credentials | Protect resources |
| Handles authorization requests | Yes | No |
| Issues access tokens | Yes | No |
| Validates access tokens | May validate tokens in its own operations | Yes |
| Hosts protected APIs | Not necessarily | Yes |
| Enforces token permissions | Defines and grants authorization | Enforces access to resources |
| Typical endpoints | Authorization and token endpoints | Protected API endpoints |

A single platform may implement both roles, but the distinction remains important when designing distributed systems.

# 🗁 OAuth 2.0 Role Mapping in a Real Application

Consider a reporting application that integrates with a cloud storage provider.

| OAuth Role | Example |
|---|---|
| Resource Owner | User who owns the cloud storage account |
| Client | Reporting application |
| Authorization Server | Cloud provider's identity and authorization service |
| Resource Server | Cloud provider's storage API |

The reporting application requests permission to read selected files.

The authorization server processes the user's authorization and issues an access token.

The reporting application then presents that token to the storage API.

The storage API verifies the token and permits only the operations covered by the authorization.

# 🗁 OAuth 2.0 Roles in Microservices

OAuth 2.0 is also used in service-oriented architectures.

For example:

* An order service needs access to a payment API.
* A reporting service needs read access to an analytics API.
* A backend application needs access to a protected customer API.

In a machine-to-machine scenario, the client may be a backend service and the authorization server may issue a token using Client Credentials Flow.

```mermaid
flowchart TD
    ORDER["Order Service"]
    AS["Authorization Server"]
    PAYMENT["Payment API"]
    DATA["Protected Payment Operations"]

    ORDER -->|"Client authentication and token request"| AS
    AS -->|"Access token"| ORDER
    ORDER -->|"Bearer access token"| PAYMENT
    PAYMENT -->|"Validate token and permissions"| PAYMENT
    PAYMENT -->|"Authorized operation"| DATA
```

In this architecture:

* The order service is the OAuth client.
* The authorization server issues the token.
* The payment API is the resource server.
* The resource owner may be absent because the service is acting on its own behalf.

# 🗁 Common Mistakes When Understanding OAuth Roles

| Mistake | Correct Understanding |
|---|---|
| Treating the client as the resource owner | The client requests access; the resource owner controls the resource |
| Treating the authorization server as the API | The authorization server issues tokens; the resource server hosts protected resources |
| Assuming every client has a secret | Public clients cannot reliably protect secrets |
| Sending user passwords to the client | The resource owner authenticates with the authorization server |
| Treating access tokens as authorization policies | Tokens carry or reference authorization information; the resource server enforces access |
| Assuming a valid token permits every API operation | The token's scope, audience, and other permissions must be evaluated |
| Assuming OAuth always authenticates users | OAuth 2.0 provides delegated authorization; OpenID Connect provides standardized authentication |

# 🗁 Best Practices

* Define each OAuth role clearly in the application architecture.
* Register clients with the authorization server.
* Use exact registered redirect URIs.
* Classify clients as public or confidential correctly.
* Never embed confidential client credentials in browser code.
* Use Authorization Code Flow with PKCE for interactive public clients.
* Request only necessary scopes.
* Protect access tokens and refresh tokens.
* Validate tokens at resource servers.
* Validate issuer and audience where applicable.
* Enforce authorization at the resource server rather than relying on frontend controls.
* Keep authentication and authorization responsibilities distinct.
* Use maintained OAuth and OpenID Connect implementations.
* Apply least privilege to both user-delegated and machine-to-machine access.

# 🗁 Summary

OAuth 2.0 defines four primary roles:

* **Resource Owner:** Controls the protected resources and can authorize access.
* **Client:** Requests authorization and accesses protected resources.
* **Authorization Server:** Processes authorization requests and issues tokens.
* **Resource Server:** Hosts protected resources and enforces access permissions.

These roles form the foundation of OAuth 2.0 architecture.

Understanding their responsibilities makes it easier to select the correct authorization flow, protect tokens, integrate APIs, and design secure application boundaries.
