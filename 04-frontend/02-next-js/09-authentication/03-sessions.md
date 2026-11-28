# Sessions in Next.js

A session is a mechanism that allows an application to maintain a user's authenticated state across multiple HTTP requests.

HTTP is a stateless protocol. Each request is independent, meaning the server does not automatically remember previous requests from the same user.

Sessions solve this problem by providing a way to associate multiple requests with an authenticated user.

In a Next.js application, sessions are commonly used for:

* Maintaining login state.
* Identifying authenticated users.
* Protecting application routes.
* Managing user-specific data.
* Enforcing authorization rules.
* Supporting logout and session expiration.

# 🗁 Understanding HTTP Statelessness

HTTP does not automatically maintain user identity between requests.

Consider a typical login flow:

```text
Request 1:
User submits login credentials
        |
        v
Server verifies credentials
        |
        v
Login successful

Request 2:
User requests dashboard
        |
        v
Server receives a new request
        |
        v
How does the server identify the user?
```

Without an authentication mechanism, the server has no built-in knowledge that the second request belongs to the previously authenticated user.

Sessions provide continuity by associating requests with a previously established authentication state.

# 🗁 What Is a Session?

A session represents an authenticated interaction between a user and an application.

In a traditional server-side session architecture, the server stores session information and gives the browser a session identifier.

For example:

```text
Browser Cookie:
session_id=abc123
```

The browser automatically sends the cookie with applicable requests.

The server uses the identifier to retrieve the associated session.

**Session architecture:**

```text
Browser
   |
   | Login credentials
   v
Next.js Server
   |
   | Verify identity
   v
Session Store
   |
   | Create session
   v
Session ID
   |
   | Set HttpOnly Cookie
   v
Browser
   |
   | Subsequent requests
   v
Next.js Server
   |
   | Validate session ID
   v
Authenticated User
```

The session identifier should be unpredictable and treated as a sensitive credential.

# 🗁 Server-Side Sessions

In server-side session management, session data is stored on the server or in an external session store.

The browser stores only a session identifier.

**Example session record:**

```json
{
  "id": "session_abc123",
  "userId": "user_123",
  "createdAt": "2026-11-20T10:00:00.000Z",
  "expiresAt": "2026-11-21T10:00:00.000Z"
}
```

A session store may use:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.
* Another persistent or distributed storage system.

**Advantages:**

* Sessions can be revoked centrally.
* Session data remains under server control.
* Individual sessions can be tracked.
* Administrators can terminate sessions.
* Sensitive session information does not need to be stored in the browser.

**Disadvantages:**

* Requires session storage infrastructure.
* Session lookups can introduce database or cache overhead.
* Distributed applications need shared session storage or another coordination mechanism.

Server-side sessions are particularly useful for applications requiring centralized session management.

# 🗁 Cookie-Based Sessions

A cookie-based session stores session-related information in a browser cookie.

There are two important designs:

* A cookie containing an opaque session identifier.
* A cookie containing a cryptographically protected session payload.

The first design is commonly used with server-side sessions.

The second design can support stateless session validation when the application securely signs or encrypts the payload.

These approaches have different security and operational characteristics.

# 🗁 Understanding Session Cookies

Cookies are browser-managed storage mechanisms that allow servers to associate information with subsequent HTTP requests.

A server can set a cookie using an HTTP response header:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

Important cookie attributes:

| Attribute | Purpose |
| --- | --- |
| `HttpOnly` | Prevents JavaScript from reading the cookie |
| `Secure` | Sends the cookie only over secure connections |
| `SameSite` | Controls cross-site cookie transmission |
| `Path` | Controls the URL path scope |
| `Domain` | Controls the cookie's domain scope |
| `Max-Age` | Defines the cookie lifetime |
| `Expires` | Specifies an expiration date |

For authentication cookies, a common starting configuration is:

```ts
{
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",
  sameSite: "lax",
  path: "/",
}
```

The correct `SameSite` setting depends on the authentication flow. Cross-site authentication integrations may require additional configuration.

# 🗁 Reading and Setting Cookies in Next.js

The App Router provides the `cookies()` API from `next/headers`.

In modern Next.js versions, `cookies()` is asynchronous and must be awaited.

**Reading cookies:**

```tsx
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();

  const sessionId = cookieStore.get("session_id");

  return (
    <main>
      <p>
        Session:
        {sessionId?.value ?? "Not available"}
      </p>
    </main>
  );
}
```

This example demonstrates reading a cookie. It does not validate the session or establish authentication.

**Setting cookies in a Server Action:**

```ts
"use server";

import { cookies } from "next/headers";

export async function createSessionCookie(
  sessionId: string
) {
  const cookieStore = await cookies();

  cookieStore.set("session_id", sessionId, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24,
  });
}
```

The example assumes `sessionId` has already been securely generated and the session record has been created in a trusted session store.

Do not expose this action as an unrestricted way for users to choose their own session identifiers.

**Deleting cookies:**

```ts
"use server";

import { cookies } from "next/headers";

export async function clearSessionCookie() {
  const cookieStore = await cookies();

  cookieStore.delete("session_id");
}
```

Deleting a cookie removes the browser's cookie, but it does not automatically revoke a corresponding server-side session.

For a complete logout, invalidate the session in the session store as well.

# 🗁 Creating a Server-Side Session

A basic session implementation requires:

* A session storage mechanism.
* A secure session identifier.
* Session expiration.
* Cookie management.
* Session validation.
* Session invalidation.

A conceptual session model:

```ts
export type Session = {
  id: string;
  userId: string;
  expiresAt: Date;
};
```

Generate a cryptographically secure session identifier:

```ts
import { randomBytes } from "node:crypto";

export function generateSessionId() {
  return randomBytes(32).toString("hex");
}
```

This generates a 256-bit random value.

For a production application, use a well-maintained session-management library or carefully implement all necessary security and lifecycle behavior.

# 🗁 Session Storage with PostgreSQL

PostgreSQL can store persistent session records.

Example database table:

```sql
CREATE TABLE sessions (
    id TEXT PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id)
        ON DELETE CASCADE,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX sessions_user_id_idx
ON sessions(user_id);

CREATE INDEX sessions_expires_at_idx
ON sessions(expires_at);
```

The session identifier is stored in the database, while the browser receives the same identifier in an HttpOnly cookie.

**Creating a session conceptually:**

```ts
const sessionId = generateSessionId();

await db.session.create({
  data: {
    id: sessionId,
    userId: user.id,
    expiresAt: new Date(
      Date.now() + 24 * 60 * 60 * 1000
    ),
  },
});
```

**Validating a session:**

```ts
const session = await db.session.findUnique({
  where: {
    id: sessionId,
  },
  include: {
    user: true,
  },
});

if (!session || session.expiresAt <= new Date()) {
  return null;
}

return session.user;
```

The database client and schema depend on your ORM or database access layer.

In production, expired sessions should also be cleaned up periodically.

# 🗁 Creating a Reusable Session Utility

Centralizing session management makes authentication easier to maintain.

A possible project structure:

```text
src/
├── app/
│   ├── login/
│   │   └── page.tsx
│   └── dashboard/
│       └── page.tsx
├── lib/
│   ├── db.ts
│   └── session.ts
└── types/
    └── auth.ts
```

**src/lib/session.ts:**

```ts
import "server-only";

import { cookies } from "next/headers";
import { db } from "@/lib/db";

export async function getSession() {
  const cookieStore = await cookies();

  const sessionId = cookieStore.get("session_id")?.value;

  if (!sessionId) {
    return null;
  }

  const session = await db.session.findUnique({
    where: {
      id: sessionId,
    },
    include: {
      user: true,
    },
  });

  if (!session) {
    return null;
  }

  if (session.expiresAt <= new Date()) {
    return null;
  }

  return {
    id: session.id,
    user: session.user,
    expiresAt: session.expiresAt,
  };
}
```

Now server-side application code can reuse the session utility.

For example:

```tsx
import { getSession } from "@/lib/session";
import { redirect } from "next/navigation";

export default async function DashboardPage() {
  const session = await getSession();

  if (!session) {
    redirect("/login");
  }

  return (
    <main>
      <h1>Dashboard</h1>
      <p>Welcome, {session.user.name}</p>
    </main>
  );
}
```

This is an illustrative implementation. A complete production session system must also handle session creation, logout, renewal, concurrent requests, and invalid-session cleanup.

# 🗁 Session Expiration

Sessions should not remain valid indefinitely.

Session expiration limits how long an authenticated session can be used.

Two common approaches are:

**Absolute expiration**

A session expires after a fixed period, regardless of user activity.

Example:

```text
Login:       09:00
Expiration:  21:00
```

The session becomes invalid at 21:00.

**Idle expiration**

A session expires after a period of inactivity.

Example:

```text
Last activity:  09:00
Idle timeout:   30 minutes
Expiration:     09:30
```

If the user performs another valid action before expiration, the idle timeout may be extended.

Some applications combine both approaches:

```text
Absolute lifetime: 7 days
Idle timeout:      30 minutes
```

This provides a maximum session lifetime while also limiting inactive sessions.

# 🗁 Session Renewal and Rotation

Session renewal extends a valid session's lifetime.

Session rotation replaces an existing session identifier with a new one.

Rotation is especially important after security-sensitive events, including:

* Successful login.
* Privilege changes.
* Password changes.
* Account recovery.
* Other identity or security transitions.

Rotating identifiers after authentication helps prevent session fixation.

**Conceptual rotation flow:**

```text
Existing Session
      |
      v
Verify User
      |
      v
Invalidate Old Session
      |
      v
Generate New Session ID
      |
      v
Create New Session
      |
      v
Set New Cookie
```

When implementing rotation, make the server-side changes carefully so that old identifiers cannot remain usable unintentionally.

# 🗁 Session Invalidation and Logout

Session invalidation makes a session unusable.

A complete logout should generally:

* Identify the current session.
* Delete or revoke its server-side record.
* Remove the session cookie.
* Redirect the user to an appropriate page.

Example:

```ts
"use server";

import { cookies } from "next/headers";
import { db } from "@/lib/db";
import { redirect } from "next/navigation";

export async function logout() {
  const cookieStore = await cookies();

  const sessionId = cookieStore.get("session_id")?.value;

  if (sessionId) {
    await db.session.deleteMany({
      where: {
        id: sessionId,
      },
    });
  }

  cookieStore.delete("session_id");

  redirect("/login");
}
```

This example assumes the database session model is configured and that the action is called from an appropriate authenticated logout flow.

Deleting the server-side session is important because an old copied cookie should no longer grant access.

# 🗁 Session-Based Authentication vs JWT Authentication

Sessions and JWTs are two commonly used approaches for maintaining authentication state.

| Feature | Server-side sessions | JWT |
| --- | --- | --- |
| State storage | Server-side store | Token contains claims |
| Browser storage | Usually cookie | Cookie or another client storage mechanism |
| Revocation | Centralized and immediate after invalidation | Requires additional mechanisms or short expiration |
| Server lookup | Usually required | May be unnecessary for signature validation |
| Payload visibility | Session data stays server-side | Signed payload is readable |
| Scaling | Requires shared session infrastructure | Can simplify distributed verification |
| Best use | Centralized session management | Distributed token-based systems |

A JWT is not automatically more secure or more scalable than a session.

The appropriate approach depends on your infrastructure, revocation requirements, and security model.

# 🗁 Sessions with Auth.js

Authentication libraries such as Auth.js provide session management features.

They can manage session cookies and expose session information to application code.

A simplified Auth.js configuration:

```ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [GitHub],

  session: {
    strategy: "database",
  },
});
```

The database strategy requires a compatible configured adapter and database integration.

Auth.js also supports JWT-based sessions.

The selected strategy affects where session state is stored and how it is validated.

**Reading the session:**

```tsx
import { auth } from "@/auth";

export default async function ProfilePage() {
  const session = await auth();

  if (!session?.user) {
    return <p>Not authenticated</p>;
  }

  return (
    <main>
      <h1>Profile</h1>
      <p>{session.user.email}</p>
    </main>
  );
}
```

Using an authentication library avoids having to implement every session-management detail manually.

# 🗁 Session Security Best Practices

Session identifiers are credentials. Anyone who obtains a valid identifier may be able to impersonate the associated user.

Follow these practices:

* Generate identifiers using cryptographically secure randomness.
* Use HTTPS in production.
* Store session identifiers in HttpOnly cookies.
* Configure Secure and SameSite appropriately.
* Set reasonable session expiration.
* Rotate sessions after authentication and sensitive account changes.
* Invalidate server-side sessions during logout.
* Avoid storing sensitive session data in browser-accessible storage.
* Never log raw session identifiers.
* Validate session expiration on the server.
* Implement session cleanup.
* Consider concurrent-session management.
* Protect cookie-authenticated state-changing requests against CSRF.
* Revoke sessions after account compromise or password changes when appropriate.

For sensitive applications, provide users with a way to view and revoke their active sessions.

# 🗁 Common Session Management Problems

**Session fixation**

An attacker attempts to make a user authenticate using a session identifier already known to the attacker.

Mitigation: rotate the session identifier after authentication and other security-sensitive transitions.

**Session hijacking**

An attacker obtains a valid session identifier and impersonates the user.

Mitigation: HTTPS, secure cookie attributes, session rotation, and monitoring.

**Stolen or persistent sessions**

An old session remains valid longer than necessary.

Mitigation: reasonable expiration, server-side revocation, and session cleanup.

**CSRF (Cross-Site Request Forgery)**

A malicious website attempts to cause a browser to send an authenticated request to another website.

Mitigation: appropriate SameSite cookie settings, CSRF tokens where required, and Origin or Referer validation for sensitive state-changing operations.

**Distributed session inconsistency**

Different application instances cannot access the same session state.

Mitigation: use shared session storage such as PostgreSQL or Redis instead of relying on instance-local memory.

# 🗁 Practical Exercises

**Exercise: Build a session table**

* Create a `sessions` table in PostgreSQL.
* Associate each session with a user.
* Add expiration timestamps.
* Add indexes for session lookup and cleanup.

**Exercise: Implement session creation**

* Generate a secure session identifier.
* Store the session in PostgreSQL.
* Set an HttpOnly cookie.
* Verify that the browser receives the cookie.

**Exercise: Implement session validation**

* Read the session cookie.
* Retrieve the session record.
* Check expiration.
* Return the associated user.
* Reject invalid sessions.

**Exercise: Implement logout**

* Retrieve the current session.
* Revoke it in the database.
* Delete the browser cookie.
* Verify that the old session can no longer authenticate requests.

**Exercise: Implement session management**

* Add absolute expiration.
* Add idle expiration.
* Rotate identifiers after login.
* Allow users to view active sessions.
* Add a mechanism to revoke individual sessions.

# 🗁 Key Takeaways

* Sessions maintain authentication state across HTTP requests.
* Server-side sessions store session information outside the browser.
* Cookies commonly transport session identifiers.
* Next.js provides the asynchronous `cookies()` API for cookie management.
* PostgreSQL and Redis can be used as session stores.
* Session identifiers should be cryptographically secure and protected.
* Logout should invalidate server-side state and remove the browser cookie.
* Session rotation helps protect against session fixation.
* Session expiration limits the lifetime of authenticated access.
* Authentication libraries can simplify session lifecycle management.
