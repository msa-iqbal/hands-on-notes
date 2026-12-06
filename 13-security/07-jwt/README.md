# JWT (JSON Web Token)

JWT (JSON Web Token) is an open standard for representing claims between two parties in a compact, URL-safe format.

JWT is commonly used in authentication and authorization systems to transmit information about users, clients, and permissions.

It is widely used in:

* Stateless authentication.
* API authorization.
* Single sign-on (SSO).
* Microservice communication.
* Identity and access management.
* Secure information exchange.

JWT is defined by RFC 7519 and is part of the broader JSON Web Token (JWT) family of standards.

# 🗁 Learning Objectives

After completing this section, you should understand:

* What JWT is and how it works.
* The structure of a JWT.
* JWT claims and their purposes.
* JWT signing and verification.
* Access tokens and refresh tokens.
* Token expiration and revocation.
* Secure token storage.
* Common JWT security risks.
* JWT implementation best practices.

# 🗁 JWT Standards and Related Specifications

JWT belongs to a collection of related specifications.

| Specification | Purpose |
|---|---|
| RFC 7519 | JSON Web Token |
| RFC 7515 | JSON Web Signature (JWS) |
| RFC 7516 | JSON Web Encryption (JWE) |
| RFC 7517 | JSON Web Key (JWK) |
| RFC 7518 | JSON Web Algorithms (JWA) |
| RFC 7638 | JSON Web Key (JWK) Thumbprint |
| RFC 8725 | JSON Web Token Best Current Practices |
| RFC 9068 | JWT Profile for OAuth 2.0 Access Tokens |

JWT itself defines a claims representation. JWS and JWE define ways to protect JWT contents.

# 🗁 JWT in Authentication Architecture

A typical JWT-based authentication system involves a client, an authentication server, and a protected API.

```mermaid
flowchart TD
    U[User] --> C[Client Application]
    C -->|Login Credentials| AS[Authentication Server]
    AS -->|Validate Credentials| DB[(User Database)]
    DB --> AS
    AS -->|Issue Signed JWT| C
    C -->|JWT in Authorization Header| API[Protected API]
    API -->|Verify JWT| V[Token Validation]
    V -->|Valid| R[Authorize Request]
    V -->|Invalid| E[Reject Request]
    R --> D[(Protected Resources)]
```

The authentication server issues a token after successful authentication. The client sends that token with subsequent requests.

The API validates the token before processing protected operations.

# 🗁 JWT and Session-Based Authentication

JWT authentication is often compared with traditional session-based authentication.

| Feature | JWT-based authentication | Session-based authentication |
|---|---|---|
| Client credential | Token | Session identifier |
| Server-side session state | Often unnecessary | Usually required |
| Validation | Cryptographic or introspection-based | Session lookup |
| Revocation | Requires additional strategy | Usually straightforward |
| Scalability | Can simplify distributed validation | Requires shared session storage or affinity |
| Client storage | Token storage | Session cookie |
| Payload | Can contain claims | Session data remains server-side |
| Immediate invalidation | More complex for self-contained tokens | Usually easier |

JWT does not automatically make an application stateless, scalable, or more secure.

The architecture still needs to address revocation, authorization, storage, and session lifecycle management.

# 🗁 Important JWT Concepts

**Token:** A compact representation of claims or protected information.

**Claim:** A statement about a subject or another entity, such as a user identifier, issuer, or expiration time.

**Header:** Metadata describing the token type and cryptographic algorithm.

**Payload:** The JSON object containing claims.

**Signature:** A cryptographic value used to verify token integrity and authenticity.

**Issuer:** The entity that creates and issues the token.

**Subject:** The entity the token describes, often a user or service.

**Audience:** The intended recipient of the token.

**Expiration:** The time after which a token must no longer be accepted.

**Signing key:** The cryptographic key used to create or verify a token signature.

# 🗁 JWT Is Not Encryption by Default

A common misconception is that JWT contents are automatically encrypted.

A typical signed JWT is a JWS Compact Serialization. Its header and payload are Base64URL-encoded, not encrypted.

Anyone who obtains the token can decode its payload.

For example, the following information should not be placed in an ordinary signed JWT:

* Passwords.
* Password hashes.
* Private keys.
* API secrets.
* Sensitive personal information.
* Confidential business data.

A signed JWT protects integrity and provides authenticity when correctly validated. It does not provide confidentiality.

Use JWE when confidentiality is required and the complete encryption architecture is appropriate.

# 🗁 JWT vs OAuth 2.0 vs OpenID Connect

These technologies are related but serve different purposes.

| Technology | Primary responsibility |
|---|---|
| JWT | Token and claims representation |
| OAuth 2.0 | Delegated authorization |
| OpenID Connect | Authentication and identity |
| JWS | Digital signatures and integrity protection |
| JWE | Encryption and confidentiality |

OAuth 2.0 access tokens can be JWTs or opaque strings. OAuth does not require JWT.

OpenID Connect commonly uses JWT-formatted ID tokens to communicate authentication information.

# 🗁 Common JWT Use Cases

**API Authentication**

Clients present tokens to APIs to establish an authenticated identity.

**API Authorization**

Tokens can carry scopes or permissions that help APIs determine whether a request is allowed.

**Single Sign-On**

Identity providers issue tokens that participating applications validate according to the relevant identity protocol.

**Microservice Communication**

Services can exchange signed tokens containing identity and authorization claims.

**Machine-to-Machine Authentication**

Services can use JWT-based client assertions or JWT access tokens where supported by the authorization architecture.

# 🗁 JWT Authentication Lifecycle

```mermaid
flowchart TD
    A[User Login] --> B[Validate Credentials]
    B -->|Invalid| C[Reject Login]
    B -->|Valid| D[Create Claims]
    D --> E[Sign JWT]
    E --> F[Return Token]
    F --> G[Client Stores Token]
    G --> H[Client Sends API Request]
    H --> I[API Validates JWT]
    I -->|Valid| J[Check Authorization]
    I -->|Invalid| K[Reject Request]
    J -->|Allowed| L[Return Protected Data]
    J -->|Denied| M[Return Forbidden]
```

Authentication establishes who the principal is. Authorization determines what that principal may do.

A valid JWT does not automatically authorize every operation.
