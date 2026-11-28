# Cookies in Next.js

Cookies are small pieces of data stored by a web browser and sent automatically with matching HTTP requests.

They are commonly used to manage:

* User authentication.
* Session management.
* Remember-me functionality.
* User preferences.
* Shopping cart state.
* Security-related application state.

In Next.js, cookies are particularly important when building authentication systems, protected routes, and server-rendered applications.

Next.js provides cookie-management functionality through the `cookies()` API from `next/headers`.

# 🗁 Understanding HTTP Cookies

An HTTP cookie is a name-value pair stored by the browser.

A server can instruct the browser to store a cookie through the `Set-Cookie` response header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

The browser stores the cookie according to its attributes.

On subsequent matching requests, the browser sends the cookie through the `Cookie` request header.

Example:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: sessionId=abc123
```

The server can read the cookie and use its value to identify the associated session.

# 🗁 How Cookies Work

A typical cookie lifecycle follows this sequence:

```text
Browser
   |
   | 1. Sends login request
   v
Next.js Server
   |
   | 2. Validates credentials
   | 3. Creates session
   | 4. Sends Set-Cookie
   v
Browser
   |
   | 5. Stores cookie
   |
   | 6. Sends cookie with matching requests
   v
Next.js Server
   |
   | 7. Reads cookie
   | 8. Validates session
   v
Protected Resource
```

The important distinction is that the browser stores and sends cookies, while the server decides whether the cookie represents a valid authenticated session.

# 🗁 Understanding Set-Cookie and Cookie

These headers serve different purposes.

| Header | Direction | Purpose |
| --- | --- | --- |
| `Set-Cookie` | Server to browser | Instructs the browser to store or update a cookie |
| `Cookie` | Browser to server | Sends stored cookies to the server |

Example response:

```http
Set-Cookie: theme=dark; Path=/; SameSite=Lax
```

Example subsequent request:

```http
Cookie: theme=dark
```

The browser does not send cookie attributes such as `HttpOnly`, `Secure`, or `SameSite` back to the server.

Those attributes control how the browser handles the cookie.

# 🗁 Understanding Cookie Attributes

Cookie attributes determine the scope, security, and lifetime of a cookie.

| Attribute | Purpose |
| --- | --- |
| `Expires` | Defines an expiration date |
| `Max-Age` | Defines the cookie lifetime in seconds |
| `Domain` | Controls which domains receive the cookie |
| `Path` | Controls which URL paths receive the cookie |
| `Secure` | Sends the cookie only over secure HTTPS connections |
| `HttpOnly` | Prevents JavaScript from accessing the cookie |
| `SameSite` | Controls cross-site cookie behavior |
| `Partitioned` | Enables partitioned cookie storage where supported |

Example:

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

# 🗁 Understanding HttpOnly

The `HttpOnly` attribute prevents browser JavaScript from accessing a cookie through APIs such as `document.cookie`.

Example:

```http
Set-Cookie: session=abc123; HttpOnly; Path=/
```

This is particularly important for authentication cookies.

Without `HttpOnly`, JavaScript running in the page can potentially read the cookie.

Using `HttpOnly` reduces the risk of session-cookie theft through certain cross-site scripting attacks.

However, it does not prevent XSS itself or stop malicious scripts from making authenticated requests through the browser.

# 🗁 Understanding Secure

The `Secure` attribute instructs browsers to send a cookie only over secure connections.

Example:

```http
Set-Cookie: session=abc123; Secure
```

For production authentication cookies, HTTPS should be used and the `Secure` attribute should normally be enabled.

During local HTTP development, the cookie configuration may need to account for the local environment.

# 🗁 Understanding SameSite

The `SameSite` attribute controls whether a browser sends a cookie with cross-site requests.

There are three commonly used values.

| Value | Behavior |
| --- | --- |
| `Strict` | Restricts sending cookies with cross-site requests |
| `Lax` | Allows cookies in certain cross-site navigations, including qualifying top-level safe navigations |
| `None` | Allows cross-site cookie usage |

Example:

```http
Set-Cookie: session=abc123; SameSite=Lax
```

For `SameSite=None`, browsers require the cookie to also have the `Secure` attribute.

Example:

```http
Set-Cookie: session=abc123; SameSite=None; Secure
```

Choose the appropriate setting according to the application's authentication and navigation requirements.

`SameSite` is an important CSRF defense, but it should not be treated as a complete replacement for CSRF protection.

# 🗁 Understanding Cookie Expiration

Cookies can be temporary or persistent.

**Session cookies**

A cookie without an explicit `Expires` or `Max-Age` is generally treated as a session cookie. Its lifetime is managed by the browser's session behavior.

**Persistent cookies**

A persistent cookie includes an expiration value.

Example using `Max-Age`:

```http
Set-Cookie: theme=dark; Max-Age=86400; Path=/
```

This cookie has a lifetime of 24 hours.

Example using `Expires`:

```http
Set-Cookie: theme=dark; Expires=Wed, 25 Nov 2026 12:00:00 GMT; Path=/
```

When both are present, `Max-Age` takes precedence in standard cookie processing.

# 🗁 Using the cookies Function

Next.js provides the `cookies()` function through `next/headers`.

It allows server-side code to read incoming cookies and, in supported contexts, modify outgoing cookies.

In modern Next.js versions, `cookies()` is asynchronous.

Import it:

```tsx
import { cookies } from "next/headers";
```

Basic example:

```tsx
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();

  const theme = cookieStore.get("theme");

  return (
    <main>
      <h1>Cookie Information</h1>

      <p>Theme: {theme?.value ?? "Not configured"}</p>
    </main>
  );
}
```

The function returns a cookie store associated with the current request.

# 🗁 Reading Cookies

Use the `get()` method to retrieve a cookie.

Example:

```tsx
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  if (!session) {
    return <p>No session cookie found.</p>;
  }

  return <p>Session cookie exists.</p>;
}
```

A cookie returned by `get()` contains information such as:

* `name`
* `value`

You can also access its attributes when available through the cookie object.

For example:

```tsx
const cookie = cookieStore.get("theme");

console.log(cookie?.name);
console.log(cookie?.value);
```

# 🗁 Checking Whether a Cookie Exists

Use `has()` to check whether a cookie is present.

Example:

```tsx
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();

  const isLoggedIn = cookieStore.has("session");

  return (
    <main>
      {isLoggedIn ? (
        <p>A session cookie exists.</p>
      ) : (
        <p>No session cookie exists.</p>
      )}
    </main>
  );
}
```

Remember that cookie existence does not prove that a session is valid.

The server must validate the associated session before granting access.

# 🗁 Reading All Cookies

Use `getAll()` to retrieve all cookies or all cookies with a particular name.

Example:

```tsx
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();

  const allCookies = cookieStore.getAll();

  return (
    <pre>
      {JSON.stringify(allCookies, null, 2)}
    </pre>
  );
}
```

You can also filter by name:

```tsx
const themeCookies = cookieStore.getAll("theme");
```

Avoid exposing authentication cookie values in rendered HTML or API responses.

# 🗁 Setting Cookies

Cookies can be created or updated in contexts where Next.js allows response-cookie modification.

Common supported contexts include:

* Route Handlers.
* Server Actions.
* Server Functions executed as actions.

Example using a Route Handler:

```tsx
// app/api/preferences/route.ts

import { cookies } from "next/headers";

export async function POST() {
  const cookieStore = await cookies();

  cookieStore.set("theme", "dark", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24 * 30,
  });

  return Response.json({
    message: "Preference saved.",
  });
}
```

The browser receives a `Set-Cookie` response header and stores the cookie according to its attributes.

# 🗁 Cookie Configuration Options

The `cookies().set()` method accepts cookie options.

Example:

```tsx
cookieStore.set("session", "session-value", {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 60 * 60,
});
```

Common options:

| Option | Description |
| --- | --- |
| `httpOnly` | Restricts JavaScript access |
| `secure` | Requires secure transport |
| `sameSite` | Controls cross-site cookie behavior |
| `path` | Defines the URL path scope |
| `domain` | Defines the cookie domain |
| `maxAge` | Defines the lifetime in seconds |
| `expires` | Defines the expiration date |
| `priority` | Sets cookie priority where supported |
| `partitioned` | Enables partitioned cookie behavior where supported |

For authentication cookies, explicitly configure security-related attributes rather than relying on defaults.

# 🗁 Deleting Cookies

Use `delete()` to remove a cookie.

Example:

```tsx
import { cookies } from "next/headers";

export async function POST() {
  const cookieStore = await cookies();

  cookieStore.delete("session");

  return Response.json({
    message: "Session cookie deleted.",
  });
}
```

Cookie deletion works by sending an expired or otherwise invalidated cookie with matching scope.

The cookie's domain and path must match the cookie being removed.

If you created a cookie with a custom domain or path, account for those settings when deleting it.

# 🗁 Using the Response API to Set Cookies

You can also set cookies using the standard `Headers` API.

Example:

```tsx
export async function GET() {
  const headers = new Headers();

  headers.append(
    "Set-Cookie",
    "theme=dark; Path=/; SameSite=Lax; Max-Age=86400"
  );

  return new Response(
    JSON.stringify({
      message: "Cookie created.",
    }),
    {
      headers,
    }
  );
}
```

Using `append()` is important when setting multiple cookies.

Do not combine multiple `Set-Cookie` values into one comma-separated header. `Set-Cookie` has special handling and should remain separate header values.

For most Next.js application code, the `cookies()` API is more convenient and easier to maintain.

# 🗁 Using NextResponse for Cookies

Next.js provides `NextResponse` for creating and modifying responses.

It includes a cookie interface.

Example:

```tsx
import { NextResponse } from "next/server";

export async function GET() {
  const response = NextResponse.json({
    message: "Cookie created.",
  });

  response.cookies.set("theme", "dark", {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24,
  });

  return response;
}
```

You can also delete cookies:

```tsx
import { NextResponse } from "next/server";

export async function POST() {
  const response = NextResponse.json({
    message: "Logged out.",
  });

  response.cookies.delete("session");

  return response;
}
```

This approach is useful when working directly with Next.js response objects.

# 🗁 Cookies in Server Components

Server Components can read cookies using `cookies()`.

Example:

```tsx
// app/dashboard/page.tsx

import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  if (!session) {
    return <p>Please sign in.</p>;
  }

  return (
    <main>
      <h1>Dashboard</h1>
      <p>A session cookie was provided.</p>
    </main>
  );
}
```

Server Components are useful for reading request-specific information during rendering.

However, they cannot directly set or delete cookies because rendering a component does not provide the appropriate response-mutation context.

Use a Server Action or Route Handler when a cookie must be modified.

# 🗁 Cookies in Server Actions

Server Actions can set and delete cookies as part of a server-side mutation.

Example:

```tsx
// app/actions.ts

"use server";

import { cookies } from "next/headers";

export async function saveTheme(formData: FormData) {
  const theme = formData.get("theme");

  if (theme !== "light" && theme !== "dark") {
    throw new Error("Invalid theme.");
  }

  const cookieStore = await cookies();

  cookieStore.set("theme", theme, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24 * 30,
  });
}
```

A Server Component can use this action:

```tsx
import { saveTheme } from "./actions";

export default function SettingsPage() {
  return (
    <form action={saveTheme}>
      <select name="theme" defaultValue="light">
        <option value="light">Light</option>
        <option value="dark">Dark</option>
      </select>

      <button type="submit">
        Save Theme
      </button>
    </form>
  );
}
```

After a Server Action modifies cookies, Next.js can return updated UI and refresh relevant server-rendered content.

# 🗁 Cookies in Route Handlers

Route Handlers can read incoming cookies and set outgoing cookies.

Example:

```tsx
// app/api/session/route.ts

import { cookies } from "next/headers";

export async function GET() {
  const cookieStore = await cookies();

  const session = cookieStore.get("session");

  return Response.json({
    hasSession: Boolean(session),
  });
}
```

A Route Handler can also read cookies directly from the request:

```tsx
export async function GET(request: Request) {
  const cookieHeader = request.headers.get("cookie");

  return Response.json({
    cookieHeaderExists: Boolean(cookieHeader),
  });
}
```

The first approach provides structured cookie access through Next.js.

The second approach provides the raw Cookie header.

Prefer the cookie API for ordinary cookie operations.

# 🗁 Authentication with HTTP-Only Cookies

A common authentication architecture uses an HTTP-only session cookie.

The workflow is:

* User submits login credentials.
* Server validates the credentials.
* Server creates a session.
* Server stores the session in a database or another suitable session store.
* Server sends a session identifier through an HTTP-only cookie.
* Browser automatically sends the cookie with matching requests.
* Server validates the session before returning protected resources.

Example:

```tsx
// app/api/login/route.ts

import { cookies } from "next/headers";

export async function POST(request: Request) {
  const body = await request.json();

  const { email, password } = body;

  // Replace with real credential verification.
  const user = await authenticateUser(email, password);

  if (!user) {
    return Response.json(
      {
        message: "Invalid credentials.",
      },
      {
        status: 401,
      }
    );
  }

  // Replace with a securely generated, persisted session.
  const sessionId = await createSession(user.id);

  const cookieStore = await cookies();

  cookieStore.set("session", sessionId, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24 * 7,
  });

  return Response.json({
    message: "Login successful.",
  });
}
```

The `authenticateUser()` and `createSession()` functions represent application-specific authentication and session-storage logic.

A production implementation should generate unpredictable session identifiers, store sessions securely, enforce expiration, and support session revocation.

# 🗁 Validating a Session Cookie

Reading a session cookie is only the first step.

The server must validate the session against its authoritative session store.

Example:

```tsx
// app/api/profile/route.ts

import { cookies } from "next/headers";

export async function GET() {
  const cookieStore = await cookies();

  const sessionCookie = cookieStore.get("session");

  if (!sessionCookie) {
    return Response.json(
      {
        message: "Authentication required.",
      },
      {
        status: 401,
      }
    );
  }

  const session = await findValidSession(
    sessionCookie.value
  );

  if (!session) {
    return Response.json(
      {
        message: "Invalid or expired session.",
      },
      {
        status: 401,
      }
    );
  }

  return Response.json({
    userId: session.userId,
  });
}
```

`findValidSession()` represents the application's database or session-store lookup.

Never authorize a user merely because a cookie contains a particular user ID or a value that looks valid.

# 🗁 Understanding Cookies and JWT

Cookies and JSON Web Tokens (JWTs) are not competing technologies.

They solve different problems.

* A cookie is a browser storage and transport mechanism.
* A JWT is a token format containing claims and a cryptographic signature.

A JWT can be stored inside an HTTP-only cookie.

| Feature | Session Cookie | JWT in Cookie |
| --- | --- | --- |
| Stored value | Session identifier | Signed token |
| Server lookup | Usually required | May be avoidable for signature validation |
| Revocation | Usually straightforward through session storage | Requires additional design |
| Browser transport | Cookie | Cookie |
| Server validation | Session lookup | Signature and claim validation |

A JWT does not automatically provide secure authentication.

It must be validated correctly, including its signature, issuer, audience, expiration, and other relevant claims.

# 🗁 Understanding Cookie Security and CSRF

Cross-Site Request Forgery (CSRF) occurs when an attacker causes a user's browser to send an unwanted authenticated request to an application.

Cookies are automatically attached to matching requests, which makes cookie-based authentication relevant to CSRF protection.

Common defenses include:

* Appropriate `SameSite` settings.
* CSRF tokens for state-changing operations where needed.
* Origin or Referer validation where appropriate.
* Restricting state-changing operations to appropriate HTTP methods.
* Validating request content types and application-specific conditions.

For example, a state-changing operation should not be implemented as a `GET` request.

`SameSite=Lax` or `SameSite=Strict` can reduce CSRF exposure, but application architecture and cross-site requirements determine whether additional protections are necessary.

# 🗁 Understanding Cookies and CORS

Cookies and CORS interact when a frontend communicates with an API on another origin.

For a cross-origin browser request to include cookies, the client must explicitly enable credentials.

Example:

```tsx
const response = await fetch(
  "https://api.example.com/profile",
  {
    credentials: "include",
  }
);
```

The server must also configure CORS appropriately.

For credentialed cross-origin requests:

* `Access-Control-Allow-Credentials` must be `true`.
* `Access-Control-Allow-Origin` must specify the allowed origin rather than `*`.
* The cookie's `SameSite` and `Secure` attributes must permit the request.
* Browser third-party-cookie policies may also affect the result.

CORS permission alone does not guarantee that a browser will send or accept a cookie.

# 🗁 Cookie Scope: Domain and Path

The `Domain` and `Path` attributes determine where a cookie is sent.

**Domain**

A cookie without a `Domain` attribute is generally host-only and is sent only to the host that set it.

Example:

```http
Set-Cookie: session=abc123; Path=/
```

A cookie with a domain attribute can be shared with eligible subdomains:

```http
Set-Cookie: session=abc123; Domain=example.com; Path=/
```

**Path**

The `Path` attribute controls which URL paths receive the cookie.

Example:

```http
Set-Cookie: preference=dark; Path=/settings
```

This cookie is scoped to matching paths under `/settings`.

For authentication cookies, `Path=/` is commonly used so the session is available throughout the application.

# 🗁 Understanding Cookie Size and Limits

Cookies are designed for relatively small pieces of data.

Browsers enforce cookie size and storage limits. Exact limits vary by browser and implementation.

Avoid storing:

* Large JSON objects.
* Complete user profiles.
* Large application state.
* Sensitive information in readable cookie values.

Prefer storing a compact session identifier and retrieving the associated data from the server.

Remember that browsers send matching cookies with requests, increasing request-header size.

# 🗁 Cookie Best Practices

* Use `HttpOnly` for authentication cookies.
* Use `Secure` in production over HTTPS.
* Choose an appropriate `SameSite` policy.
* Use explicit cookie expiration.
* Set the narrowest practical cookie scope.
* Store session identifiers rather than complete user records.
* Validate sessions on the server.
* Support session expiration and revocation.
* Protect state-changing operations against CSRF.
* Never trust a cookie value without validation.
* Avoid exposing cookie values in application logs.
* Avoid storing sensitive data directly in browser-readable cookies.
* Use `cookies()` for structured Next.js cookie management.
* Set or delete cookies in Server Actions or Route Handlers.
* Do not attempt to modify cookies directly during Server Component rendering.

# 🗁 Practical Exercises

**Exercise: Read Cookies**

* Create a page that reads cookies using `cookies()`.
* Display whether a `theme` cookie exists.
* Display its value when present.
* Handle missing cookies.

**Exercise: Create a Preference Cookie**

* Create a Route Handler.
* Set a `theme` cookie.
* Configure its path and expiration.
* Verify it in browser developer tools.

**Exercise: Delete a Cookie**

* Create a Route Handler that deletes the `theme` cookie.
* Verify that the browser removes it.
* Test the deletion with the same cookie scope.

**Exercise: Build a Login Session**

* Create a login endpoint.
* Validate user credentials.
* Generate a session identifier.
* Store the session server-side.
* Set an HTTP-only session cookie.

**Exercise: Protect an API Endpoint**

* Read the session cookie.
* Validate it against the session store.
* Return user information only for valid sessions.
* Return `401 Unauthorized` for invalid sessions.

**Exercise: Build Logout**

* Create a logout endpoint.
* Revoke the server-side session.
* Delete the session cookie.
* Verify that protected endpoints reject the old session.

**Exercise: Cookie Security**

* Configure `HttpOnly`.
* Configure `Secure`.
* Configure `SameSite`.
* Test the application's authentication flow.
* Examine the resulting `Set-Cookie` header.

# 🗁 Key Takeaways

* Cookies are small pieces of data stored by browsers.
* `Set-Cookie` instructs browsers to store cookies.
* `Cookie` sends stored cookies to servers.
* `cookies()` from `next/headers` provides Next.js cookie management.
* Modern Next.js requires awaiting `cookies()`.
* Server Components can read cookies but cannot directly modify them.
* Server Actions and Route Handlers can set and delete cookies.
* `NextResponse` provides another way to manage response cookies.
* `HttpOnly` prevents JavaScript access to a cookie.
* `Secure` restricts cookie transmission to secure connections.
* `SameSite` controls cross-site cookie behavior.
* Authentication cookies should contain securely managed session identifiers.
* The server must validate sessions before granting access.
* Cookie-based authentication requires appropriate CSRF protection.
