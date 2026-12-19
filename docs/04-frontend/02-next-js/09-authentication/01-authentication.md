# Authentication in Next.js

Authentication is the process of verifying the identity of a user or system.

In a web application, authentication determines who is making a request. It commonly involves credentials, identity providers, sessions, and authentication tokens.

Next.js provides the building blocks for implementing authentication, but it does not prescribe a single authentication solution.

You can integrate authentication libraries, external identity providers, or a custom authentication system depending on your application's requirements.

# 🗁 Authentication Fundamentals

Authentication answers the question:

**Who are you?**

A typical authentication flow involves:

* User registration.
* Credential submission.
* Identity verification.
* Session creation.
* Session validation.
* Logout and session termination.

For example, consider a dashboard application.

```text
User
  |
  v
Login Page
  |
  v
Submit Credentials
  |
  v
Authentication Server
  |
  v
Verify Identity
  |
  v
Create Session
  |
  v
Set Session Cookie
  |
  v
Access Dashboard
```

After successful authentication, the application can recognize the user across subsequent requests.

# 🗁 Authentication vs Authorization

Authentication and authorization are related but different concepts.

| Concept | Purpose | Example |
| --- | --- | --- |
| Authentication | Verifies identity | Logging in with email and password |
| Authorization | Determines permissions | Checking whether a user can access an admin page |

Authentication establishes the user's identity.

Authorization determines what that authenticated user is allowed to do.

For example:

```text
User logs in
     |
     v
Authentication
     |
     v
Identity verified
     |
     v
Authorization
     |
     v
Check user permissions
     |
     v
Allow or deny access
```

Both are essential for securing an application.

# 🗁 Authentication Methods

Web applications commonly use several authentication methods.

**Email and password**

The user provides an email address and password.

The server verifies the credentials and establishes a session.

**OAuth 2.0**

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to resources on behalf of a user.

It is commonly used in delegated authorization flows.

**OpenID Connect (OIDC)**

OpenID Connect is an identity layer built on OAuth 2.0.

It provides an authentication protocol and standardized identity information through ID tokens.

**Magic links**

The user receives a one-time login link through email.

Following the link verifies control of the associated email account.

**Passkeys**

Passkeys use public-key cryptography and authenticators such as device biometrics, security keys, or device PINs.

They provide passwordless authentication and can support phishing-resistant authentication.

**Multi-factor authentication (MFA)**

MFA requires multiple authentication factors.

Common factors include:

* Something the user knows, such as a password.
* Something the user has, such as an authenticator device.
* Something the user is, such as a biometric characteristic.

# 🗁 Authentication Architecture in Next.js

Next.js applications commonly use the following architecture:

```text
Browser
   |
   v
Next.js Application
   |
   v
Authentication Layer
   |
   +--------------------+
   |                    |
   v                    v
Session Management   Identity Provider
   |                    |
   v                    v
Database             OAuth / OIDC
   |
   v
User Records
```

The authentication layer is responsible for:

* Verifying credentials or identity-provider responses.
* Creating and validating sessions.
* Managing authentication cookies.
* Providing authenticated user information.
* Integrating with authorization logic.

The application can implement these responsibilities itself or delegate them to an authentication library or identity provider.

# 🗁 Authentication Libraries

Using an established authentication library is generally preferable to implementing a complete authentication protocol from scratch.

Common options include:

| Solution | Description |
| --- | --- |
| Auth.js | Authentication framework with Next.js integration |
| Better Auth | TypeScript authentication framework |
| Clerk | Managed authentication and user management |
| Supabase Auth | Authentication integrated with Supabase |
| Firebase Authentication | Authentication service from Firebase |
| Auth0 | Managed identity and access management |
| Keycloak | Open-source identity and access management |

The appropriate choice depends on:

* Authentication methods required.
* Database integration.
* Session management requirements.
* Multi-factor authentication.
* Social login providers.
* Deployment architecture.
* Operational complexity.
* Pricing and vendor requirements.

For current Next.js integration details, follow the documentation for the selected library.

# 🗁 Installing an Authentication Library

As an example, Auth.js provides authentication functionality for Next.js applications.

Install the package:

```bash
npm install next-auth
```

For a modern Auth.js setup, you generally configure authentication in a root-level `auth.ts` file and expose the necessary route handlers through the App Router.

The exact configuration depends on the providers and session strategy you choose.

**Example project structure:**

```text
my-next-app/
├── app/
│   ├── api/
│   │   └── auth/
│   │       └── [...nextauth]/
│   │           └── route.ts
│   ├── dashboard/
│   │   └── page.tsx
│   ├── login/
│   │   └── page.tsx
│   └── layout.tsx
├── auth.ts
├── .env.local
└── package.json
```

# 🗁 Configuring Auth.js

The following example demonstrates a basic GitHub OAuth provider configuration.

Install the required provider package if it is not already included in your selected Auth.js setup:

```bash
npm install next-auth
```

**auth.ts:**

```ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [GitHub],
});
```

Configure the GitHub OAuth application and provide the required credentials through environment variables.

**.env.local:**

```env
AUTH_SECRET=your-generated-secret
AUTH_GITHUB_ID=your-github-client-id
AUTH_GITHUB_SECRET=your-github-client-secret
```

Generate a strong secret rather than using the example placeholder.

**app/api/auth/[...nextauth]/route.ts:**

```ts
import { handlers } from "@/auth";

export const { GET, POST } = handlers;
```

This route exposes the authentication endpoints managed by Auth.js.

The provider configuration, callback URLs, and environment variables must match the OAuth application configuration.

# 🗁 Creating a Login Page

A login page allows users to initiate an authentication flow.

With Auth.js, you can invoke the configured provider using its `signIn` helper.

**app/login/page.tsx:**

```tsx
import { signIn } from "@/auth";

export default function LoginPage() {
  return (
    <main>
      <h1>Login</h1>

      <form
        action={async () => {
          "use server";

          await signIn("github", {
            redirectTo: "/dashboard",
          });
        }}
      >
        <button type="submit">
          Continue with GitHub
        </button>
      </form>
    </main>
  );
}
```

The Server Function invokes the configured GitHub provider.

After successful authentication, the user is redirected to the requested destination.

# 🗁 Reading the Authenticated User

Once authentication is configured, server-side code can retrieve the current session.

**app/dashboard/page.tsx:**

```tsx
import { auth } from "@/auth";

export default async function DashboardPage() {
  const session = await auth();

  if (!session?.user) {
    return <p>Please sign in to continue.</p>;
  }

  return (
    <main>
      <h1>Dashboard</h1>

      <p>
        Welcome, {session.user.name ?? "User"}
      </p>

      <p>{session.user.email}</p>
    </main>
  );
}
```

This example reads the session on the server.

However, displaying a message is not a replacement for authorization. Sensitive data and protected operations must only be executed after validating access.

# 🗁 Protecting Pages with Authentication

A protected page should require a valid authenticated session.

A common pattern is to redirect unauthenticated users to the login page.

```tsx
import { auth } from "@/auth";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const session = await auth();

  if (!session?.user) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Welcome to your dashboard</h1>
    </main>
  );
}
```

The `redirect()` function terminates the current rendering flow and redirects the user.

This is useful for protecting server-rendered pages.

Authentication checks should also be performed in Server Actions, Route Handlers, and other server-side operations that access protected resources.

Protecting only the page is insufficient because users may call backend endpoints directly.

# 🗁 Authentication with Server Components

Server Components are useful for authentication because they can access server-side session information without exposing private credentials to the browser.

For example:

```tsx
import { auth } from "@/auth";

export default async function UserProfile() {
  const session = await auth();

  if (!session?.user) {
    return null;
  }

  return (
    <section>
      <h2>Profile</h2>
      <p>{session.user.name}</p>
      <p>{session.user.email}</p>
    </section>
  );
}
```

Advantages include:

* Server-side session access.
* Reduced need to expose authentication logic to the client.
* Direct integration with protected data queries.
* Easier enforcement of server-side access rules.

Avoid passing sensitive session information to Client Components unnecessarily.

# 🗁 Authentication with Client Components

Client Components are useful when the interface needs interactive authentication behavior.

For example:

* Opening a login dialog.
* Displaying authentication status.
* Switching between login and logout buttons.
* Managing client-side form interactions.

However, client-side authentication state must not be treated as the security boundary.

A browser can modify client-side state, so the server must independently verify the user's identity and permissions.

# 🗁 Logout

Logout terminates or invalidates the user's authenticated session.

With Auth.js, you can use its `signOut` helper.

**app/logout/page.tsx:**

```tsx
import { signOut } from "@/auth";

export default function LogoutPage() {
  return (
    <form
      action={async () => {
        "use server";

        await signOut({
          redirectTo: "/login",
        });
      }}
    >
      <button type="submit">
        Sign Out
      </button>
    </form>
  );
}
```

The library handles the session sign-out flow and redirects the user.

The actual invalidation behavior depends on the configured session strategy.

# 🗁 Environment Variables for Authentication

Authentication often requires sensitive configuration values.

Examples include:

```env
AUTH_SECRET=your-secret
AUTH_GITHUB_ID=your-client-id
AUTH_GITHUB_SECRET=your-client-secret
DATABASE_URL=your-database-connection-string
```

Keep private credentials in server-side environment variables.

Do not expose secrets using the `NEXT_PUBLIC_` prefix.

For example:

```env
# Server-side only
AUTH_SECRET=secret-value

# Exposed to browser JavaScript
NEXT_PUBLIC_APP_NAME=My Application
```

Only values intended to be public should use `NEXT_PUBLIC_`.

# 🗁 Session-Based Authentication

In session-based authentication, the server creates a session after verifying a user's identity.

A typical flow:

```text
User submits credentials
        |
        v
Server verifies credentials
        |
        v
Server creates session
        |
        v
Session stored in database
        |
        v
Session identifier sent in cookie
        |
        v
Browser sends cookie with requests
        |
        v
Server validates session
```

The session identifier acts as a reference to server-managed session data.

Advantages:

* Centralized session management.
* Easy session revocation.
* Server-side control over session expiration.
* Suitable for applications requiring persistent login state.

# 🗁 JWT-Based Authentication

JSON Web Tokens (JWTs) are compact tokens containing claims that can be digitally signed.

A JWT commonly contains:

* Header.
* Payload.
* Signature.

Example JWT structure:

```text
xxxxx.yyyyy.zzzzz
```

A simplified payload might look like:

```json
{
  "sub": "user-123",
  "role": "user",
  "iat": 1795000000,
  "exp": 1795003600
}
```

The token can carry identity and authorization-related claims.

A signed JWT is not automatically encrypted. Its payload can generally be decoded by anyone who obtains it.

Therefore, never place passwords, secrets, or confidential information inside an ordinary signed JWT.

JWT-based authentication and database-backed sessions have different trade-offs. The correct choice depends on revocation requirements, application architecture, and security needs.

# 🗁 Authentication Security Best Practices

Authentication is a security-sensitive part of an application.

Follow these practices:

* Use HTTPS in production.
* Use established authentication libraries and identity providers.
* Store passwords using a modern password-hashing algorithm such as Argon2id.
* Never store plain-text passwords.
* Use secure session cookies.
* Enable appropriate session expiration.
* Rotate or revoke sessions when necessary.
* Implement rate limiting for login and recovery endpoints.
* Use MFA for sensitive applications.
* Validate OAuth callback and redirect destinations.
* Protect account recovery workflows.
* Avoid exposing private credentials to Client Components.
* Verify identity and permissions on every protected server operation.
* Avoid logging passwords, access tokens, or session identifiers.

For cookie-based authentication, commonly important attributes include:

| Attribute | Purpose |
| --- | --- |
| `HttpOnly` | Prevents JavaScript access to the cookie |
| `Secure` | Restricts cookie transmission to secure connections |
| `SameSite` | Controls cross-site cookie sending |
| `Path` | Limits the cookie's URL path scope |
| `Max-Age` | Controls cookie lifetime |

Cookie configuration should be selected according to the application's authentication flow and security requirements.

# 🗁 Authentication Architecture Best Practices

For a scalable Next.js application, separate authentication responsibilities from business logic.

A possible structure:

```text
src/
├── app/
│   ├── login/
│   │   └── page.tsx
│   ├── dashboard/
│   │   └── page.tsx
│   └── api/
│       └── auth/
│           └── [...nextauth]/
│               └── route.ts
├── lib/
│   └── auth.ts
├── services/
│   └── user-service.ts
└── components/
    └── auth/
        ├── LoginForm.tsx
        └── LogoutButton.tsx
```

Responsibilities:

* `app/`: Pages and route handlers.
* `lib/`: Shared authentication configuration and utilities.
* `services/`: User-related business operations.
* `components/auth/`: Authentication interface components.

For larger systems, authentication, authorization, session management, and user management can be separated into dedicated modules.

# 🗁 Practical Exercises

**Exercise: Configure OAuth authentication**

* Create a Next.js project.
* Install Auth.js.
* Configure a GitHub OAuth application.
* Add the required environment variables.
* Implement the authentication route handler.
* Create a login page.
* Verify successful sign-in.

**Exercise: Build a protected dashboard**

* Create a dashboard route.
* Retrieve the authenticated session on the server.
* Redirect unauthenticated users.
* Display the current user's profile information.

**Exercise: Implement logout**

* Add a logout action.
* Terminate the session.
* Redirect users to the login page.
* Verify that protected pages require authentication again.

**Exercise: Compare authentication strategies**

Research and compare:

* Session-based authentication.
* JWT-based authentication.
* OAuth 2.0.
* OpenID Connect.
* Passkey authentication.

Identify the advantages and limitations of each approach.

# 🗁 Key Takeaways

* Authentication verifies a user's identity.
* Authorization determines what an authenticated user can access.
* Next.js supports authentication through libraries, identity providers, and custom implementations.
* Auth.js is one option for integrating authentication into Next.js.
* Server Components can retrieve session information on the server.
* Protected pages and server operations must validate authentication independently.
* Session-based and JWT-based authentication have different architectural trade-offs.
* Environment variables should protect private credentials.
* Authentication security requires secure session handling, password storage, and appropriate validation.
