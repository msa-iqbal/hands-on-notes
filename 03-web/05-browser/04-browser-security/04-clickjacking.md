# Clickjacking

**Clickjacking** is a web security attack in which an attacker tricks a user into clicking or interacting with something different from what they believe they are interacting with.

The attacker typically places a legitimate website inside a hidden or transparent iframe and overlays it with deceptive content.

When the user clicks an apparently harmless button, the click may actually activate a hidden control on another website.

Clickjacking is also known as **UI Redressing** because it manipulates the user interface to disguise the real target of an interaction.

# 🗁 How Clickjacking Works

Consider a user who is logged in to a social media website.

An attacker creates a malicious webpage containing:

* A visible button labeled "Play Video".
* A transparent iframe containing the social media website.
* A hidden button positioned directly beneath the visible button.

When the user clicks "Play Video", the browser may deliver the click to the hidden button inside the iframe.

The hidden action might:

* Change account settings.
* Publish a post.
* Authorize an application.
* Delete information.
* Perform another authenticated action.

The attacker exploits the user's existing authenticated browser session.

# 🗁 Basic Clickjacking Architecture

A typical clickjacking page contains two layers:

**Visible layer**

The content the user believes they are interacting with.

**Target layer**

The legitimate website embedded inside an iframe.

Conceptually:

```text
Attacker Website
│
├── Visible Layer
│   └── "Play Video" Button
│
└── Transparent Layer
    └── Iframe: Legitimate Website
        └── Hidden Account Action
```

The attacker aligns the visible interface with the target interface so that the user's click reaches the unintended control.

# 🗁 Example of a Clickjacking Attack

Consider this simplified HTML:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Clickjacking Demo</title>

  <style>
    .container {
      position: relative;
      width: 400px;
      height: 300px;
    }

    .fake-button {
      position: absolute;
      top: 100px;
      left: 100px;
      z-index: 2;
    }

    iframe {
      position: absolute;
      top: 0;
      left: 0;
      width: 400px;
      height: 300px;
      opacity: 0.01;
      z-index: 1;
    }
  </style>
</head>
<body>
  <div class="container">
    <button class="fake-button">
      Play Video
    </button>

    <iframe src="https://target.example.com"></iframe>
  </div>
</body>
</html>
```

This example demonstrates how an iframe can be positioned beneath deceptive interface elements.

A real attack requires precise alignment between the visible interface and the target control. Whether the browser allows the iframe to load depends on the target website's framing policy.

# 🗁 Why Clickjacking Is Dangerous

Clickjacking can exploit the trust users place in websites where they are already authenticated.

Potential consequences include:

* Unauthorized account changes.
* Unintended financial transactions.
* Unauthorized application permissions.
* Accidental publication of private information.
* Unwanted purchases or subscriptions.
* Changes to security settings.
* Abuse of administrative interfaces.

The impact depends on the actions available to the authenticated user and the protections implemented by the target application.

# 🗁 Clickjacking and Iframes

Iframes are commonly used to embed external websites.

Example:

```html
<iframe
  src="https://example.com"
  title="External website"
></iframe>
```

By default, a website may be embedded by another website unless the target site restricts framing.

This creates an opportunity for clickjacking attacks when sensitive controls can be embedded and manipulated through interface overlays.

The Same-Origin Policy does not automatically prevent clickjacking.

It restricts cross-origin access to iframe contents, but it does not prevent a user from clicking visible or hidden controls inside an embedded page.

# 🗁 X-Frame-Options Header

`X-Frame-Options` is an HTTP response header that controls whether a browser may render a page inside a frame.

It is a widely supported legacy clickjacking defense.

It has three commonly recognized values.

**DENY**

Prevents the page from being displayed inside frames.

```http
X-Frame-Options: DENY
```

The page cannot be embedded, regardless of the embedding website's origin.

**SAMEORIGIN**

Allows framing only by pages from the same origin.

```http
X-Frame-Options: SAMEORIGIN
```

A page from another origin cannot embed the protected page.

**ALLOW-FROM**

An older value intended to allow a specific origin:

```http
X-Frame-Options: ALLOW-FROM https://trusted.example.com
```

This value is obsolete and not supported consistently by modern browsers.

Use CSP `frame-ancestors` for more flexible framing policies.

# 🗁 Content Security Policy frame-ancestors

The modern and more flexible defense against clickjacking is the CSP `frame-ancestors` directive.

It specifies which origins are allowed to embed the protected page.

**Block all framing**

```http
Content-Security-Policy: frame-ancestors 'none'
```

This prevents the page from being embedded in frames.

**Allow same-origin framing**

```http
Content-Security-Policy: frame-ancestors 'self'
```

Only pages from the same origin can embed the protected page.

**Allow specific trusted origins**

```http
Content-Security-Policy: frame-ancestors 'self' https://portal.example.com
```

This allows embedding by the same origin and the specified portal.

Unlike `frame-src`, which controls what a page can embed, `frame-ancestors` controls which pages can embed the current document.

`frame-ancestors` must be delivered through an HTTP response header. It is not supported through a CSP meta element.

# 🗁 X-Frame-Options vs frame-ancestors

| Feature | X-Frame-Options | CSP frame-ancestors |
| --- | --- | --- |
| Purpose | Restrict framing | Restrict framing |
| `DENY` equivalent | `DENY` | `'none'` |
| Same-origin restriction | `SAMEORIGIN` | `'self'` |
| Multiple trusted origins | Limited | Supported |
| Modern recommendation | Legacy compatibility | Preferred |
| HTTP response header | Yes | Yes |
| Meta element support | No | No |

For modern applications, prefer `frame-ancestors`.

You may also configure `X-Frame-Options` for compatibility with older browsers.

# 🗁 Configuring Clickjacking Protection with Express.js

A Node.js application using Express can configure security headers through middleware.

Install Helmet:

```bash
npm install helmet
```

Configure the application:

```javascript
import express from "express";
import helmet from "helmet";

const app = express();

app.use(
  helmet({
    frameguard: {
      action: "deny",
    },
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        frameAncestors: ["'none'"],
      },
    },
  })
);

app.get("/", (req, res) => {
  res.send("<h1>Protected Application</h1>");
});

app.listen(3000);
```

This configuration:

* Sets `X-Frame-Options: DENY`.
* Sets CSP `frame-ancestors 'none'`.
* Prevents other websites from embedding the application.

If the application needs to be embedded by a trusted portal, configure an appropriate `frame-ancestors` policy instead.

# 🗁 Configuring Clickjacking Protection with Nginx

Nginx can add security headers to HTTP responses.

Example:

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    add_header X-Frame-Options "DENY" always;

    add_header Content-Security-Policy
        "frame-ancestors 'none'"
        always;

    location / {
        proxy_pass http://backend;
    }
}
```

For an application that allows same-origin framing:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;

add_header Content-Security-Policy
    "frame-ancestors 'self'"
    always;
```

The `always` parameter ensures that Nginx adds the header to responses regardless of response status.

Avoid configuring conflicting security headers in both the application and reverse proxy.

# 🗁 JavaScript Frame-Busting Techniques

Historically, websites used JavaScript to detect whether they were loaded inside an iframe.

Example:

```javascript
if (window.top !== window.self) {
  window.top.location = window.self.location;
}
```

This attempts to navigate the top-level window to the current page.

However, JavaScript frame-busting is not a reliable primary defense.

Reasons include:

* Browser restrictions on cross-origin navigation.
* Sandbox restrictions.
* JavaScript being disabled.
* Various frame-busting bypass techniques.
* Race conditions and browser-specific behavior.

Use server-enforced HTTP security headers instead.

# 🗁 Iframe Sandbox Attribute

The `sandbox` attribute restricts the capabilities of an embedded document.

Example:

```html
<iframe
  src="https://external.example.com"
  title="External content"
  sandbox
></iframe>
```

A sandboxed iframe receives restrictions on features such as:

* Script execution.
* Form submission.
* Navigation.
* Popup creation.
* Origin privileges.

Individual permissions can be selectively enabled:

```html
<iframe
  src="https://external.example.com"
  title="External content"
  sandbox="allow-scripts allow-forms"
></iframe>
```

The sandbox attribute is useful when embedding untrusted content.

However, it is not a replacement for the target website's own clickjacking protection.

# 🗁 Clickjacking vs CSRF

Clickjacking and Cross-Site Request Forgery (CSRF) are different attack techniques.

| Feature | Clickjacking | CSRF |
| --- | --- | --- |
| Main technique | Deceptive interface | Forged cross-site request |
| User interaction | Usually involves misleading clicks | May require little or no interaction |
| Typical mechanism | Hidden or overlaid iframe | Cross-site request |
| Primary target | User interface actions | Authenticated server operations |
| Main defenses | CSP `frame-ancestors`, X-Frame-Options | CSRF tokens, SameSite cookies, request validation |

Both attacks can exploit authenticated browser sessions.

A comprehensive application security strategy should defend against both.

# 🗁 Clickjacking vs XSS

Clickjacking and Cross-Site Scripting (XSS) are also different.

**Clickjacking**

Tricks users into interacting with a legitimate interface in an unintended way.

**XSS**

Injects and executes malicious scripts in the context of a trusted website.

| Feature | Clickjacking | XSS |
| --- | --- | --- |
| Attack method | UI manipulation | Script injection |
| Requires script execution in target page | No | Yes |
| Common technique | Transparent iframe | Injected JavaScript |
| Main defense | Framing restrictions | Output encoding, safe DOM APIs, CSP |

CSP can help defend against both, but different CSP directives and additional security controls are needed.

# 🗁 Testing Clickjacking Protection

You can test whether your website permits framing by creating a separate test page.

Example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Iframe Security Test</title>
</head>
<body>
  <h1>Iframe Test</h1>

  <iframe
    src="https://your-website.example"
    width="800"
    height="600"
    title="Framing test"
  ></iframe>
</body>
</html>
```

Open the test page in a browser.

If the target website uses:

```http
X-Frame-Options: DENY
```

or:

```http
Content-Security-Policy: frame-ancestors 'none'
```

the browser should block the embedding.

You can also inspect the target website's HTTP response headers through browser Developer Tools.

Check:

* `X-Frame-Options`
* `Content-Security-Policy`
* `frame-ancestors`

# 🗁 Common Clickjacking Misconceptions

**Same-Origin Policy prevents clickjacking.**

Incorrect. SOP restricts cross-origin document access but does not prevent users from clicking controls inside embedded pages.

**CORS prevents clickjacking.**

Incorrect. CORS controls cross-origin response access, not whether a website can be embedded.

**Hiding an iframe with CSS always prevents attacks.**

Incorrect. Attackers can manipulate positioning, opacity, stacking order, and other presentation properties.

**JavaScript frame-busting is sufficient.**

Incorrect. It can be bypassed and should not replace server-side framing restrictions.

**X-Frame-Options and CSP frame-ancestors are identical.**

They serve similar purposes, but CSP `frame-ancestors` provides more flexible origin-based control.

# 🗁 Best Practices

* Set CSP `frame-ancestors 'none'` when the application does not need embedding.
* Use `frame-ancestors 'self'` when only same-origin embedding is required.
* Explicitly allow trusted embedding origins when necessary.
* Configure `X-Frame-Options` for legacy browser compatibility.
* Apply security headers consistently across application routes.
* Use iframe sandboxing for untrusted embedded content.
* Avoid relying on JavaScript frame-busting.
* Protect state-changing operations against CSRF.
* Review embedded third-party content.
* Test security headers using browser Developer Tools.
* Ensure reverse proxies do not remove or overwrite security headers unexpectedly.

# 🗁 Related Topics

* Same-Origin Policy (SOP)
* Cross-Origin Resource Sharing (CORS)
* Content Security Policy (CSP)
* Secure Contexts
* Iframes
* Cross-Site Request Forgery (CSRF)
* Cross-Site Scripting (XSS)
* HTTP Security Headers
