# Clickjacking

Clickjacking is a web security vulnerability in which an attacker tricks a user into interacting with a webpage element that is different from what the user believes they are interacting with.

The attacker typically embeds a legitimate website inside an invisible or disguised frame and positions it beneath deceptive interface elements.

When the user clicks what appears to be an ordinary button, link, or other interface element, the click may actually activate a control on the embedded website.

Clickjacking is also known as UI redressing because it manipulates the presentation of a user interface to deceive users.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand how clickjacking works.
* Identify common clickjacking techniques.
* Understand iframe-based UI redressing.
* Recognize the security risks of frame embedding.
* Configure `X-Frame-Options`.
* Implement Content Security Policy frame restrictions.
* Understand frame ancestors and nested frames.
* Test clickjacking protections.
* Apply additional protections to sensitive user actions.

# 🗁 Understanding Clickjacking

A browser normally allows websites to embed other websites using HTML frames.

For example, an attacker-controlled website may attempt to embed a legitimate application inside an iframe.

If the legitimate application allows framing, the attacker may position it beneath misleading interface elements.

The victim sees the attacker's interface but unknowingly interacts with the embedded application.

### 🖆 Normal Website Interaction

A user visits an application and interacts with its visible interface.

```mermaid
flowchart TD
    A["User Opens Application"] --> B["Application Displays Interface"]
    B --> C["User Selects a Control"]
    C --> D["Expected Application Action"]
```

### 🖆 Clickjacking Interaction

An attacker overlays a deceptive interface over an embedded application.

```mermaid
flowchart TD
    A["User Visits Malicious Website"] --> B["Hidden or Disguised iframe"]
    B --> C["Legitimate Application Loaded"]
    D["Deceptive Interface"] --> E["Misleading Click Target"]
    E --> F["User Clicks"]
    F --> G["Embedded Application Receives Interaction"]
    G --> H["Unintended Action"]
```

The central problem is the mismatch between the interface the user perceives and the interface that actually receives the interaction.

# 🗁 How Clickjacking Works

Clickjacking commonly involves several browser features:

* HTML iframes.
* CSS positioning.
* Layering and stacking contexts.
* Transparency.
* Overlay elements.
* User interaction events.

### 🖆 Iframe Embedding

An iframe allows one webpage to display another webpage inside its document.

Example:

```html
<iframe
  src="https://app.example.com/account"
  title="Embedded application"
  width="800"
  height="600">
</iframe>
```

If the embedded application does not restrict framing, another website may be able to display it.

Embedding alone is not necessarily a vulnerability. The risk arises when an attacker uses the embedded interface to deceive users into performing unintended actions.

### 🖆 Layering and Positioning

CSS can position elements above or below other elements.

For example:

```css
.overlay {
  position: absolute;
  inset: 0;
  z-index: 10;
}

.embedded-frame {
  position: absolute;
  inset: 0;
  z-index: 1;
}
```

The browser determines which element receives a pointer interaction based on its rendered hit-testing behavior.

An attacker may manipulate the visible presentation so that users misunderstand which interface element they are activating.

# 🗁 Common Clickjacking Techniques

### 🖆 Traditional Clickjacking

A legitimate website is embedded inside a malicious page.

The attacker disguises the embedded controls and attempts to trick the user into activating them.

### 🖆 Likejacking

A deceptive interface encourages users to click an embedded social interaction control.

The result may be an unintended like, follow, share, or other interaction.

### 🖆 Cursorjacking

The apparent cursor position or presentation is manipulated to mislead the user about where a click will occur.

Modern browser behavior and operating-system controls can limit some variations, but cursor deception remains a useful example of UI manipulation.

### 🖆 Nested Framing

A website may be embedded through multiple layers of frames.

A framing policy should be designed with the complete embedding architecture in mind rather than considering only the immediate parent.

### 🖆 Drag-and-Drop UI Redressing

A deceptive interface may attempt to manipulate drag-and-drop interactions.

Sensitive interfaces should validate the resulting operation and avoid relying solely on the apparent visual context.

# 🗁 Potential Impact

The impact of clickjacking depends on the application's functionality and the victim's authenticated session.

Potential consequences include:

* Unintended account setting changes.
* Unauthorized actions performed through an authenticated session.
* Accidental purchases or subscriptions.
* Unintended social interactions.
* Changes to security settings.
* Activation of sensitive application controls.

Clickjacking does not automatically allow an attacker to read the embedded website's content.

The browser's same-origin policy generally prevents an unrelated parent page from directly reading a cross-origin iframe's document.

However, the attacker may still be able to trick a user into interacting with the embedded interface.

# 🗁 Clickjacking vs Related Vulnerabilities

| Vulnerability | Main Mechanism | Primary Security Concern |
|---|---|---|
| Clickjacking | Deceptive interface and frame embedding | Unintended user interaction |
| CSRF | Forged authenticated requests | Unauthorized state-changing requests |
| XSS | Execution of injected scripts | Attacker-controlled script execution |
| Phishing | Deceptive communication or websites | Credential theft and user manipulation |
| UI Redressing | Manipulation of interface presentation | Misleading user interaction |

Clickjacking and CSRF can sometimes be combined, but they are not the same vulnerability.

CSRF protection does not automatically prevent clickjacking, and frame restrictions do not replace CSRF protection.

# 🗁 Frame Embedding Security

The most important browser-level defense against traditional clickjacking is controlling which websites are allowed to embed an application.

Two widely used HTTP security mechanisms are:

* `X-Frame-Options`
* Content Security Policy `frame-ancestors`

# 🗁 X-Frame-Options

`X-Frame-Options` is an HTTP response header that controls whether a browser may render a page inside a frame.

### 🖆 DENY

Prevents the page from being displayed in a frame.

```http
X-Frame-Options: DENY
```

Use this when the application should never be embedded.

### 🖆 SAMEORIGIN

Allows framing by pages from the same origin.

```http
X-Frame-Options: SAMEORIGIN
```

This is useful when an application needs same-origin embedding but should reject framing by unrelated websites.

### 🖆 ALLOW-FROM

The historical `ALLOW-FROM` directive attempted to allow specific origins.

It is obsolete and is not supported consistently by modern browsers.

Use Content Security Policy `frame-ancestors` for modern allowlist-based framing policies.

### 🖆 Important Considerations

* `X-Frame-Options` is enforced by browsers.
* It must be delivered as an HTTP response header.
* It should be configured consistently across relevant application pages.
* It does not replace other security controls.
* It does not provide the flexible origin allowlisting available through CSP.

# 🗁 Content Security Policy frame-ancestors

Content Security Policy (CSP) provides a more flexible mechanism for controlling which origins may embed a webpage.

The `frame-ancestors` directive specifies valid parent sources.

### 🖆 Block All Framing

```http
Content-Security-Policy: frame-ancestors 'none';
```

This prevents the page from being embedded in frames.

### 🖆 Allow Same-Origin Framing

```http
Content-Security-Policy: frame-ancestors 'self';
```

This permits embedding by pages from the same origin.

### 🖆 Allow Specific Trusted Origins

```http
Content-Security-Policy: frame-ancestors 'self' https://portal.example.com https://dashboard.example.com;
```

This allows the application to be framed by its own origin and the specified trusted origins.

### 🖆 Deny Untrusted Framing

Avoid using broad policies such as:

```http
Content-Security-Policy: frame-ancestors *;
```

A broad policy defeats the purpose of restricting which websites may embed the application.

### 🖆 Important CSP Rules

* `frame-ancestors` controls which parents may embed the protected document.
* It applies to all ancestor frames, not only the immediate parent.
* It must be delivered through an HTTP response header.
* It cannot be configured through a CSP `<meta>` element.
* It is distinct from `frame-src`, which controls the sources from which a page may load nested frames.

# 🗁 frame-ancestors vs frame-src

These directives solve different problems.

| Directive | Purpose |
|---|---|
| `frame-ancestors` | Controls which websites can embed the current page |
| `frame-src` | Controls which frame sources the current page may load |

Example:

```http
Content-Security-Policy: frame-src https://widgets.example.com; frame-ancestors 'self';
```

This policy allows the page to load frames from the specified widget origin while restricting who may embed the page itself.

# 🗁 Implementing Clickjacking Protection in Express.js

Express applications can configure security response headers through middleware.

The Helmet package provides maintained middleware for common HTTP security headers, including frame protection through its Content Security Policy configuration.

### 🖆 Install Helmet

```bash
npm install helmet
```

### 🖆 Configure Helmet

```javascript
import express from "express";
import helmet from "helmet";

const app = express();

app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        frameAncestors: ["'none'"]
      }
    }
  })
);

app.get("/", (req, res) => {
  res.send("Secure application");
});

app.listen(3000);
```

This example configures a policy that prevents the application from being embedded by any website.

### 🖆 Allow a Trusted Parent

If a business application intentionally needs to be embedded by a trusted portal, configure the allowed origins explicitly.

```javascript
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        frameAncestors: [
          "'self'",
          "https://portal.example.com"
        ]
      }
    }
  })
);
```

The trusted parent should be an explicitly approved origin.

Avoid allowing arbitrary external websites.

### 🖆 X-Frame-Options Configuration

For applications that do not require framing, Helmet also provides frameguard configuration.

```javascript
app.use(
  helmet({
    frameguard: {
      action: "deny"
    }
  })
);
```

For a modern application, CSP `frame-ancestors` is the preferred flexible mechanism.

When using both headers, ensure their policies are consistent. A restrictive `X-Frame-Options` header may prevent framing that CSP otherwise allows.

# 🗁 Implementing Clickjacking Protection in Nginx

Nginx can add security headers to HTTP responses.

### 🖆 Prevent All Framing

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;

    add_header Content-Security-Policy "frame-ancestors 'none'" always;
    add_header X-Frame-Options "DENY" always;

    location / {
        proxy_pass http://application;
    }
}
```

### 🖆 Allow Same-Origin Framing

```nginx
add_header Content-Security-Policy "frame-ancestors 'self'" always;
add_header X-Frame-Options "SAMEORIGIN" always;
```

Use the policy that matches the application's embedding requirements.

The `always` parameter ensures the header is also added to many non-success responses.

Verify the final headers at the browser-facing endpoint, especially when a reverse proxy, CDN, or application framework may also add security headers.

# 🗁 Protecting Sensitive User Actions

Frame restrictions are the primary defense against traditional iframe-based clickjacking, but sensitive operations should also have appropriate application-level protections.

### 🖆 Explicit User Confirmation

For high-impact operations, require a clear confirmation step.

Examples include:

* Changing account recovery information.
* Disabling multi-factor authentication.
* Deleting an account.
* Transferring funds.
* Changing privileged access.

Confirmation should explain the action and its consequences.

### 🖆 Reauthentication

Require recent authentication for particularly sensitive operations.

This reduces the impact of unintended interactions with a session that has been left open.

### 🖆 Transaction Confirmation

For important financial or administrative operations, display the exact operation details before execution.

The confirmation must be tied to the operation being authorized.

### 🖆 Server-Side Authorization

Always verify permissions on the server.

A visible or hidden interface control is not an authorization boundary.

The backend must independently validate:

* User identity.
* Resource ownership.
* Required permissions.
* Operation-specific business rules.
* Request authenticity.

# 🗁 SameSite Cookies and Clickjacking

Cookie attributes can provide additional protection in some browser interaction scenarios, but they are not a replacement for frame restrictions.

For example:

```http
Set-Cookie: session=opaque-session-value; Path=/; Secure; HttpOnly; SameSite=Lax
```

`SameSite` controls when browsers attach cookies to cross-site requests.

However, it should not be treated as a complete clickjacking defense.

A clickjacking attack may still cause an authenticated interaction depending on the browser context, cookie policy, application design, and request behavior.

Use `frame-ancestors` or `X-Frame-Options` to control embedding.

# 🗁 Frame Busting Scripts

Historically, websites used JavaScript frame-busting code to attempt to prevent their pages from being displayed inside iframes.

An example of an old pattern is:

```javascript
if (window.top !== window.self) {
  window.top.location = window.self.location;
}
```

This approach is not a reliable primary defense.

Reasons include:

* Browser restrictions on cross-origin frame navigation.
* Sandbox attributes.
* Script execution restrictions.
* Browser behavior differences.
* Race conditions and implementation weaknesses.

Use browser-enforced HTTP response headers instead.

# 🗁 Testing Clickjacking Protection

Clickjacking protection should be verified from the perspective of the actual browser-facing response.

### 🖆 Inspect HTTP Response Headers

Use `curl` to inspect a response:

```bash
curl -I https://app.example.com
```

Look for:

```http
Content-Security-Policy: frame-ancestors 'none'
X-Frame-Options: DENY
```

The exact headers depend on the application's framing requirements.

### 🖆 Browser Developer Tools

Inspect the Network panel and verify:

* The relevant page response contains the expected headers.
* No conflicting policies are present.
* Redirected responses and error pages have appropriate protection.
* The browser reports blocked framing when an unauthorized parent attempts embedding.

### 🖆 Authorized Framing Test

Create a separate test page on an origin that is not permitted by the application's policy.

Attempt to embed the protected page in an iframe.

The browser should block the framing operation according to the configured policy.

### 🖆 Testing Workflow

```mermaid
flowchart TD
    A["Identify Sensitive Application Pages"] --> B["Inspect Response Headers"]
    B --> C["Review CSP frame-ancestors"]
    C --> D["Review X-Frame-Options"]
    D --> E["Test Authorized Parent"]
    E --> F["Test Unauthorized Parent"]
    F --> G{"Does Browser Enforce Policy?"}
    G -->|Yes| H["Record Successful Protection"]
    G -->|No| I["Correct Header Configuration"]
    I --> B
```

# 🗁 Common Clickjacking Prevention Mistakes

### 🖆 Missing Frame Protection

A sensitive application page may be embeddable because the application does not configure framing restrictions.

Configure a suitable `frame-ancestors` policy.

### 🖆 Using an Obsolete Directive

`X-Frame-Options: ALLOW-FROM` is obsolete and unreliable.

Use CSP for origin-specific framing policies.

### 🖆 Confusing frame-src and frame-ancestors

These directives control different aspects of frame loading.

Use `frame-ancestors` to control who can embed your application.

### 🖆 Relying Only on JavaScript

Frame-busting scripts are not a dependable security boundary.

Use browser-enforced response headers.

### 🖆 Allowing Every Origin

A policy that permits arbitrary embedding exposes the application to framing by untrusted websites.

Allow only explicitly trusted origins.

### 🖆 Inconsistent Headers

A reverse proxy, CDN, and application framework may produce conflicting or duplicated security headers.

Review the final response received by the browser.

### 🖆 Protecting Only the Homepage

Sensitive application routes may have different response configurations.

Apply appropriate frame restrictions consistently to all relevant pages.

# 🗁 Clickjacking Security Checklist

* [ ] Identify pages containing sensitive user actions.
* [ ] Determine whether any page needs legitimate framing.
* [ ] Configure CSP `frame-ancestors`.
* [ ] Use `X-Frame-Options` where appropriate for compatibility.
* [ ] Avoid obsolete `ALLOW-FROM` directives.
* [ ] Restrict embedding to trusted origins.
* [ ] Verify all relevant response paths.
* [ ] Inspect headers after reverse proxies and CDNs.
* [ ] Protect sensitive actions with server-side authorization.
* [ ] Require confirmation or reauthentication where appropriate.
* [ ] Test framing restrictions in supported browsers.
* [ ] Add automated security-header checks.

# 🗁 Practical Exercises

### 🖆 Exercise: Protect an Express Application

Create a small Express.js application with a login page and account settings page.

Requirements:

* Install Helmet.
* Configure CSP `frame-ancestors`.
* Configure `X-Frame-Options` where appropriate.
* Inspect response headers.
* Verify that an unauthorized origin cannot embed the pages.

### 🖆 Exercise: Build a Trusted Embedding Policy

Create an application that must be embedded by a trusted company portal.

Requirements:

* Allow the application to be embedded by its own origin.
* Allow one explicitly trusted portal origin.
* Reject all other parent origins.
* Test the complete frame ancestry.
* Document the required policy.

### 🖆 Exercise: Security Header Audit

Inspect a test application and document:

* Pages missing frame protection.
* Conflicting framing policies.
* Missing security headers.
* Sensitive operations requiring confirmation.
* Reverse proxy header configuration.

### 🖆 Exercise: Automate Header Verification

Write an automated test that checks the response headers of important application routes.

Requirements:

* Verify the expected CSP policy.
* Verify the expected `X-Frame-Options` value.
* Detect missing headers.
* Detect conflicting configuration.
* Run the checks as part of CI.

# 🗁 Key Takeaways

* Clickjacking deceives users into interacting with unintended interface elements.
* Iframes are commonly used in clickjacking attacks.
* CSS layering and deceptive overlays can disguise the actual interaction target.
* `X-Frame-Options` provides basic frame restrictions.
* CSP `frame-ancestors` provides flexible control over permitted embedding origins.
* `frame-src` and `frame-ancestors` serve different purposes.
* JavaScript frame-busting scripts are not a reliable primary defense.
* Sensitive actions should have server-side authorization and appropriate confirmation.
* CSRF protection and clickjacking protection address different threats.
* Security headers must be verified on the actual browser-facing response.

# 🗁 Further Reading

* [OWASP Clickjacking Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html)
* [OWASP Clickjacking](https://owasp.org/www-community/attacks/Clickjacking)
* [MDN - X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options)
* [MDN - CSP frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors)
* [MDN - CSP frame-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-src)
* [Helmet Documentation](https://helmetjs.github.io/)
* [W3C - Content Security Policy](https://www.w3.org/TR/CSP3/)
