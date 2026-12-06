# OAuth 2.0

OAuth 2.0 is an authorization framework that allows an application to obtain limited access to resources on behalf of a user or another application without requiring the application to receive the user's primary credentials.

It is widely used for:

* Third-party application authorization.
* API access delegation.
* Single sign-on integrations when combined with OpenID Connect.
* Service-to-service authorization.
* Access delegation to external applications.
* Secure access to protected resources.

This section covers OAuth 2.0 concepts, roles, authorization flows, PKCE, tokens, scopes, consent, OpenID Connect, and security best practices.

# 🗁 Learning Objectives

After completing this section, you should understand:

* What OAuth 2.0 is and what problems it solves.
* The difference between authentication and authorization.
* OAuth roles and their responsibilities.
* Authorization grants and common OAuth flows.
* Authorization Code Flow and PKCE.
* Client Credentials Flow for machine-to-machine communication.
* Access tokens and refresh tokens.
* Scopes, permissions, and user consent.
* OpenID Connect and ID tokens.
* OAuth security threats and mitigations.
* How to integrate OAuth securely into web applications and APIs.

# 🗁 OAuth 2.0 Learning Path

| Order | Topic | Description |
|---|---|---|
| 1 | OAuth Fundamentals | Understand OAuth 2.0 and delegated authorization |
| 2 | OAuth Roles | Learn the responsibilities of OAuth participants |
| 3 | OAuth Flows | Understand authorization grants and flows |
| 4 | Authorization Code | Learn the standard browser-based authorization flow |
| 5 | PKCE | Understand Proof Key for Code Exchange |
| 6 | Client Credentials | Implement machine-to-machine authorization |
| 7 | Refresh Tokens | Understand token renewal and lifecycle management |
| 8 | Scopes and Consent | Learn permission boundaries and user approval |
| 9 | OpenID Connect | Understand authentication built on OAuth 2.0 |
| 10 | OAuth Security Best Practices | Apply secure OAuth implementation practices |

# 🗁 OAuth Architecture

OAuth 2.0 separates the application requesting access from the service that authenticates the resource owner and issues authorization credentials.

```mermaid
flowchart TD
    U["Resource Owner"]
    C["OAuth Client"]
    AS["Authorization Server"]
    RS["Resource Server"]
    U -->|"Authorization and consent"| AS
    C -->|"Authorization request"| AS
    AS -->|"Access token"| C
    C -->|"Access token"| RS
    RS -->|"Protected resource"| C
```

# 🗁 Important Distinction: OAuth vs Authentication

OAuth 2.0 is primarily an **authorization framework**, not an authentication protocol.

| Concept | Purpose |
|---|---|
| Authentication | Determines who a user or system is |
| Authorization | Determines what an authenticated entity can access |
| OAuth 2.0 | Delegates limited access to protected resources |
| OpenID Connect | Adds an identity and authentication layer to OAuth 2.0 |

For user authentication, OpenID Connect is generally the appropriate protocol to use alongside OAuth 2.0.

# 🗁 Recommended Technologies

Common technologies used in OAuth implementations include:

* OAuth 2.0 Authorization Framework.
* OpenID Connect.
* PKCE.
* JSON Web Tokens (JWT), when selected as the token format.
* HTTPS and TLS.
* Authorization servers and identity providers.
* Secure client libraries and framework integrations.

OAuth access tokens do not have to be JWTs. They may also be opaque tokens whose meaning is maintained by the authorization server.

# 🗁 Practical Implementation Areas

The concepts in this section can be applied to:

* Node.js and Express applications.
* React and other browser-based applications.
* Mobile applications.
* REST APIs.
* Microservices.
* Enterprise identity providers.
* Third-party integrations.
* Machine-to-machine services.

The goal is to understand the protocol independently of any particular framework, then apply it using maintained libraries and trusted authorization servers.

# 🗁 Prerequisites

Before studying OAuth 2.0, it is helpful to understand:

* HTTP and HTTPS.
* Authentication and authorization.
* Cookies and sessions.
* Cryptographic signatures.
* Access tokens and refresh tokens.
* JSON and HTTP API communication.
* Basic TLS certificate validation.

# 🗁 Section Completion

By the end of this section, you should be able to design and evaluate OAuth-based authorization integrations, select appropriate flows for different application types, understand token lifecycles, and identify common OAuth security weaknesses.
