# Cookies in Next.js

Cookies are small pieces of data stored by web browsers and associated with a website.

They allow servers and browsers to exchange information across multiple HTTP requests.

In Next.js applications, cookies are commonly used for:

* Authentication and session management.
* User preferences.
* Theme selection.
* Language preferences.
* Shopping cart identifiers.
* Tracking application state.
* Maintaining temporary user information.

Next.js provides built-in cookie management through the `cookies()` API from `next/headers`.

Understanding cookies is essential for building secure authentication systems and managing user-specific application behavior.

# 🗁 What Are HTTP Cookies?

HTTP is a stateless protocol. Each request is independent unless the application uses mechanisms to maintain state.

Cookies allow a server to store a small amount of information in the browser and receive it again with subsequent requests.

For example, a server can send this response header:

```http
Set-Cookie: theme=dark; Path=/; SameSite=Lax
```

The browser stores the cookie and sends it with applicable future requests:

```http
Cookie: theme=dark
```

This allows the server to recognize the stored preference.

# 🗁 How Cookies Work

The cookie lifecycle generally follows this process:

```text
Browser sends request
        |
        v
Server processes request
        |
        v
Server sends Set-Cookie header
        |
        v
Browser stores cookie
        |
        v
Browser sends future requests
        |
        v
Server receives Cookie header
        |
        v
Server reads cookie value
```

The two important HTTP headers are:

| Header | Direction | Purpose |
| --- | --- | --- |
| `Set-Cookie` | Server to browser | Creates or updates a cookie |
| `Cookie` | Browser to server | Sends stored cookies |

Cookies are automatically included in matching requests according to their domain, path, security, and SameSite rules.

# 🗁 Cookie Structure

A cookie consists of a name and value, along with optional attributes.

Example:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

Breakdown:

| Part | Description |
| --- | --- |
| `session_id` | Cookie name |
| `abc123` | Cookie value |
| `HttpOnly` | Prevents JavaScript access |
| `Secure` | Restricts transmission to secure connections |
| `SameSite=Lax` | Controls cross-site sending |
| `Path=/` | Applies to the entire site path |
| `Max-Age=3600` | Cookie lifetime in seconds |

The cookie value should not contain sensitive information unless it is protected through an appropriate authentication design.

# 🗁 Types of Cookies

Cookies can be categorized according to their lifetime and purpose.

**Session cookies**

Session cookies do not specify a persistent expiration time.

Browsers generally remove them when the browsing session ends, although browser session restoration can affect this behavior.

Example:

```http
Set-Cookie: temporary=abc123; Path=/
```

**Persistent cookies**

Persistent cookies have an expiration date or maximum lifetime.

Example:

```http
Set-Cookie: remember_me=true; Max-Age=604800; Path=/
```

This cookie has a maximum lifetime of seven days.

**First-party cookies**

First-party cookies are associated with the website the user is visiting.

They are commonly used for authentication, preferences, and application state.

**Third-party cookies**

Third-party cookies are associated with a domain different from the website currently being visited.

They have historically been used for advertising and cross-site tracking. Modern browsers increasingly restrict their availability.

# 🗁 Cookie Attributes

Understanding cookie attributes is important for security and correct application behavior.

**HttpOnly**

Prevents JavaScript from accessing a cookie through `document.cookie`.

```http
Set-Cookie: session_id=abc123; HttpOnly
```

This reduces exposure to certain forms of cookie theft through injected JavaScript.

However, it does not prevent every form of session compromise.

**Secure**

Restricts cookie transmission to secure HTTPS connections.

```http
Set-Cookie: session_id=abc123; Secure
```

Production authentication cookies should generally use this attribute.

**SameSite**

Controls whether a cookie is sent with cross-site requests.

Common values:

| Value | Behavior |
| --- | --- |
| `Strict` | Restricts sending in cross-site contexts |
| `Lax` | Allows certain top-level cross-site navigations |
| `None` | Allows cross-site sending when other requirements are satisfied |

Example:

```http
Set-Cookie: session_id=abc123; SameSite=Lax
```

When using `SameSite=None`, browsers require the `Secure` attribute.

**Path**

Controls which URL paths receive the cookie.

```http
Set-Cookie: preference=dark; Path=/
```

The root path makes the cookie available across the site's paths.

**Domain**

Controls the domain scope of the cookie.

```http
Set-Cookie: preference=dark; Domain=example.com
```

A domain-scoped cookie may be available to matching subdomains.

Avoid setting a broad domain unless sharing the cookie across subdomains is necessary.

**Max-Age**

Specifies the cookie's lifetime in seconds.

```http
Set-Cookie: preference=dark; Max-Age=86400
```

This cookie can remain valid for 24 hours.

**Expires**

Specifies an absolute expiration date.

```http
Set-Cookie: preference=dark; Expires=Wed, 25 Nov 2026 12:00:00 GMT
```

`Max-Age` takes precedence over `Expires` when both are present.

# 🗁 The cookies() API in Next.js

Next.js provides the `cookies()` API through:

```ts
import { cookies } from "next/headers";
```

In modern Next.js versions, `cookies()` is asynchronous.

You must use `await` before accessing the cookie store.

```ts
const cookieStore = await cookies();
```

The cookie store provides methods for reading, setting, and deleting cookies.

| Method | Purpose |
| --- | --- |
| `get()` | Reads one cookie |
| `getAll()` | Reads matching cookies |
| `has()` | Checks whether a cookie exists |
| `set()` | Creates or updates a cookie |
| `delete()` | Deletes a cookie |
| `toString()` | Serializes the cookie header representation |

# 🗁 Reading Cookies in Server Components

Server Components can read incoming request cookies.

Example:

```tsx
import { cookies } from "next/headers";

export default async function ProfilePage() {
  const cookieStore = await cookies();

  const theme = cookieStore.get("theme")?.value;

  return (
    <main>
      <h1>Profile</h1>

      <p>Theme: {theme ?? "default"}</p>
    </main>
  );
}
```

The `get()` method returns a cookie object containing properties such as its name and value.

If the cookie does not exist, the result is `undefined`.

**Reading all cookies:**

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

Avoid displaying sensitive cookie values in application interfaces or logs.

# 🗁 Checking Whether a Cookie Exists

Use `has()` when you only need to check for the presence of a cookie.

```tsx
import { cookies } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();

  const hasTheme = cookieStore.has("theme");

  return (
    <main>
      <p>
        Theme preference exists: {String(hasTheme)}
      </p>
    </main>
  );
}
```

A cookie's existence does not prove that its contents are valid or that a user is authenticated.

# 🗁 Setting Cookies in Server Actions

Server Actions can set cookies using the `cookies()` API.

Cookie mutations must happen in an appropriate server-side mutation context, such as a Server Action or Route Handler.

Example:

```ts
"use server";

import { cookies } from "next/headers";

export async function setTheme(theme: "light" | "dark") {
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

This stores the user's theme preference for 30 days.

Because the cookie is HttpOnly, browser JavaScript cannot read it directly. The server can read it during subsequent requests.

# 🗁 Deleting Cookies

Use `delete()` to remove a cookie.

```ts
"use server";

import { cookies } from "next/headers";

export async function deleteTheme() {
  const cookieStore = await cookies();

  cookieStore.delete("theme");
}
```

You can also use `set()` with an expired lifetime:

```ts
"use server";

import { cookies } from "next/headers";

export async function clearPreference() {
  const cookieStore = await cookies();

  cookieStore.set("theme", "", {
    path: "/",
    maxAge: 0,
  });
}
```

The cookie's domain and path must match the cookie you intend to remove.

Deleting a browser cookie does not automatically delete associated database records or revoke server-side sessions.

# 🗁 Cookies in Route Handlers

Route Handlers can read and modify cookies using `cookies()`.

Example:

```ts
import { cookies } from "next/headers";
import { NextResponse } from "next/server";

export async function GET() {
  const cookieStore = await cookies();

  const theme = cookieStore.get("theme")?.value;

  return NextResponse.json({
    theme: theme ?? "default",
  });
}
```

**Setting a cookie:**

```ts
import { NextResponse } from "next/server";

export async function POST() {
  const response = NextResponse.json({
    message: "Cookie created",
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

**Deleting a cookie:**

```ts
import { NextResponse } from "next/server";

export async function DELETE() {
  const response = NextResponse.json({
    message: "Cookie deleted",
  });

  response.cookies.delete("theme");

  return response;
}
```

The `NextResponse` cookie methods provide a convenient way to manage response cookies.

# 🗁 Cookies in Client Components

Client Components can interact with cookies through browser APIs when those cookies are accessible to JavaScript.

For example, a non-HttpOnly preference cookie can be read using `document.cookie`.

```tsx
"use client";

export default function ThemeInfo() {
  function readTheme() {
    const theme = document.cookie
      .split("; ")
      .find((item) => item.startsWith("theme="))
      ?.split("=")[1];

    alert(theme ?? "default");
  }

  return (
    <button onClick={readTheme}>
      Read Theme
    </button>
  );
}
```

This only works for cookies that are accessible to JavaScript.

An HttpOnly cookie cannot be read through `document.cookie`.

For authentication cookies, prefer server-side access instead of exposing session identifiers to browser JavaScript.

# 🗁 Using Cookies for Theme Preferences

Cookies can store user preferences such as light and dark themes.

A Server Component can read the preference and render the appropriate theme.

```tsx
import { cookies } from "next/headers";

export default async function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  const cookieStore = await cookies();

  const theme = cookieStore.get("theme")?.value;

  const selectedTheme =
    theme === "dark" ? "dark" : "light";

  return (
    <html lang="en" data-theme={selectedTheme}>
      <body>{children}</body>
    </html>
  );
}
```

Global CSS can use the theme attribute:

```css
:root {
  --background: #ffffff;
  --foreground: #111827;
}

[data-theme="dark"] {
  --background: #111827;
  --foreground: #ffffff;
}

body {
  background: var(--background);
  color: var(--foreground);
}
```

This example demonstrates server-rendered theme selection. Interactive theme switching requires a separate Client Component or another mechanism that updates the preference.

# 🗁 Cookies and Authentication

Cookies are frequently used to transport session identifiers.

A typical authentication flow looks like this:

```text
User submits credentials
        |
        v
Server verifies identity
        |
        v
Server creates session
        |
        v
Server stores session record
        |
        v
Server sets session cookie
        |
        v
Browser stores cookie
        |
        v
Browser sends cookie with requests
        |
        v
Server validates session
        |
        v
Authenticated user
```

Example authentication cookie:

```http
Set-Cookie: session_id=secure-random-value; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
```

The cookie should contain an opaque, unpredictable session identifier rather than passwords or unnecessary user information.

The server must validate the identifier against the session store or use another established session-validation mechanism.

# 🗁 Cookies and Dynamic Rendering

Reading cookies in a Server Component makes the route dependent on incoming request data.

This means the route cannot be treated as purely static in the same way as a page whose output does not depend on request-specific information.

For example:

```tsx
import { cookies } from "next/headers";

export default async function DashboardPage() {
  const cookieStore = await cookies();

  const userPreference =
    cookieStore.get("dashboard-view")?.value;

  return (
    <main>
      <h1>Dashboard</h1>

      <p>
        View: {userPreference ?? "default"}
      </p>
    </main>
  );
}
```

The output depends on the request cookie.

In modern Next.js, cookie access is a request-time API. Its interaction with caching and Cache Components depends on the rendering and caching model configured for the application.

Do not assume that request-specific cookie data can be safely shared through a public cache.

# 🗁 Cookies and Middleware / Proxy

Proxy can inspect cookies before a request reaches the destination route.

For example:

```ts
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const sessionId = request.cookies.get("session_id")?.value;

  if (
    !sessionId &&
    request.nextUrl.pathname.startsWith("/dashboard")
  ) {
    return NextResponse.redirect(
      new URL("/login", request.url)
    );
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

This example checks whether a cookie exists and redirects requests without one.

It does not verify the session's authenticity, expiration, or permissions.

Use Proxy for early request filtering, then perform authoritative session validation and authorization in protected server-side operations.

# 🗁 Cookie Security Best Practices

Cookies can contain sensitive authentication information, so their configuration is important.

Follow these practices:

* Use `HttpOnly` for authentication cookies.
* Use `Secure` in production.
* Choose an appropriate `SameSite` policy.
* Set reasonable expiration periods.
* Avoid unnecessarily broad cookie domains.
* Use HTTPS throughout production authentication flows.
* Never store passwords in cookies.
* Avoid storing confidential information in ordinary cookie values.
* Validate session identifiers on the server.
* Rotate session identifiers after authentication.
* Delete or revoke sessions during logout.
* Protect state-changing requests against CSRF.
* Avoid exposing authentication cookie values through logs or debugging output.

**CSRF protection**

SameSite cookies provide useful CSRF mitigation, but they are not a universal replacement for request validation.

For sensitive state-changing operations, consider:

* CSRF tokens.
* Origin validation.
* Referer validation where appropriate.
* Appropriate SameSite configuration.
* Restricting accepted content types and request methods.

**Cookie prefixes**

Browsers support special cookie prefixes that impose additional restrictions.

For example:

```http
Set-Cookie: __Host-session=abc123; Secure; HttpOnly; Path=/; SameSite=Lax
```

The `__Host-` prefix requires:

* The `Secure` attribute.
* `Path=/`.
* No `Domain` attribute.

This helps prevent certain cookie-domain and path-related attacks.

# 🗁 Cookies vs Local Storage vs Session Storage

Browsers provide several mechanisms for storing client-side information.

| Feature | Cookies | Local Storage | Session Storage |
| --- | --- | --- | --- |
| Storage location | Browser cookie store | Browser storage | Browser storage |
| Automatically sent with HTTP requests | Yes, when applicable | No | No |
| Typical lifetime | Session or configured expiration | Persistent | Usually tab-scoped |
| JavaScript access | Depends on HttpOnly | Yes | Yes |
| Storage capacity | Relatively small | Larger | Larger |
| Common use | Sessions and preferences | Client-side preferences | Temporary tab state |

**Cookies** are useful when information must accompany HTTP requests.

**Local Storage** is useful for persistent client-side data that does not need to be sent automatically with every request.

**Session Storage** is useful for temporary state associated with a browser tab.

Do not store sensitive authentication credentials or session identifiers in JavaScript-accessible storage without a carefully evaluated security design.

# 🗁 Common Cookie Problems

**Cookie not being set**

Possible causes:

* Invalid cookie attributes.
* Incorrect domain or path.
* Missing `Secure` in a context requiring it.
* Cookie mutation attempted in an unsupported rendering context.
* Browser restrictions.

**Cookie not being sent**

Possible causes:

* Domain mismatch.
* Path mismatch.
* Secure cookie used over HTTP.
* SameSite restrictions.
* Cross-origin credentials configuration.

**Cookie not accessible in JavaScript**

The cookie may have the `HttpOnly` attribute.

This is expected behavior for protected authentication cookies.

**Cookie not being deleted**

Possible causes:

* Incorrect path.
* Incorrect domain.
* Cookie name mismatch.
* Different cookie scope from the original cookie.

**Unexpected stale cookie values**

Possible causes:

* Browser caching or application behavior.
* Multiple cookies with the same name and different paths.
* An outdated deployment or session value.
* Incorrect cookie replacement logic.

# 🗁 Practical Exercises

**Exercise: Read and display a cookie**

* Create a Server Component.
* Read a cookie using `cookies()`.
* Display its value.
* Handle the missing-cookie case.

**Exercise: Create a preference cookie**

* Build a Server Action.
* Store a theme preference.
* Configure its expiration.
* Set appropriate cookie attributes.
* Read the preference in the root layout.

**Exercise: Implement cookie deletion**

* Create a Server Action.
* Delete a preference cookie.
* Verify that it is no longer returned by the cookie store.

**Exercise: Create a protected session cookie**

* Generate a secure session identifier.
* Store the session in a database.
* Set an HttpOnly cookie.
* Validate the session on the server.
* Implement complete logout.

**Exercise: Test cookie security**

Use browser developer tools to inspect:

* Cookie names and values.
* HttpOnly status.
* Secure status.
* SameSite settings.
* Domain and path.
* Expiration time.

Verify that authentication cookies cannot be read through `document.cookie`.

# 🗁 Key Takeaways

* Cookies allow browsers and servers to maintain information across HTTP requests.
* `Set-Cookie` creates or updates cookies, while `Cookie` sends them with subsequent requests.
* Next.js provides the asynchronous `cookies()` API through `next/headers`.
* Server Components can read cookies.
* Server Actions and Route Handlers can set and delete cookies.
* HttpOnly cookies cannot be accessed through browser JavaScript.
* Secure and SameSite attributes help protect cookie transmission.
* Authentication cookies commonly store opaque session identifiers.
* Cookie access can make a route request-dependent.
* Cookies, Local Storage, and Session Storage serve different purposes.
* Secure cookie configuration is an important part of authentication architecture.
