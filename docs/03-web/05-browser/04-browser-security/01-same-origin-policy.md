# Same-Origin Policy

The **Same-Origin Policy (SOP)** is a fundamental browser security mechanism that restricts how documents and scripts loaded from one origin can interact with resources from another origin.

Its primary purpose is to prevent malicious websites from accessing sensitive information belonging to other websites through a user's browser session.

For example, imagine a user is logged in to an online banking website:

* The user opens their banking website in one browser tab.
* They open an untrusted website in another tab.
* The untrusted website attempts to access banking information using JavaScript.

The Same-Origin Policy prevents the untrusted website from freely reading sensitive information from the banking website.

# 🗁 What Is an Origin?

An **origin** is defined by three components:

* Scheme (protocol)
* Host (domain)
* Port

Two URLs have the same origin only when all three components match.

Consider these URLs:

```text
https://example.com:443/page
```

Its origin consists of:

```text
Scheme: https
Host:   example.com
Port:   443
```

The path, query string, and fragment are not part of the origin.

# 🗁 Same-Origin Examples

Consider the following base URL:

```text
https://example.com/page
```

The following URLs have the same origin:

```text
https://example.com/about
https://example.com/products
https://example.com/page?id=10
https://example.com/page#section
```

The following URLs have different origins:

```text
http://example.com/page
https://api.example.com/page
https://example.com:8080/page
https://another-example.com/page
```

Why?

* Different protocol: `http` and `https`.
* Different host: `example.com` and `api.example.com`.
* Different port: `443` and `8080`.
* Different domain: `example.com` and `another-example.com`.

Even subdomains are considered different origins.

# 🗁 Default Ports

HTTP and HTTPS have standard default ports:

| Scheme | Default Port |
| --- | ---: |
| HTTP | 80 |
| HTTPS | 443 |

These URLs represent the same origin:

```text
https://example.com
https://example.com:443
```

These URLs also represent the same origin:

```text
http://example.com
http://example.com:80
```

An explicitly specified default port does not create a different origin.

# 🗁 How Same-Origin Policy Works

Browsers enforce the Same-Origin Policy when scripts attempt to interact with documents and resources from different origins.

For example:

```text
https://app.example.com
https://api.example.com
```

These are different origins because their hosts are different.

If JavaScript running on `app.example.com` tries to read a resource from `api.example.com`, the browser applies the relevant cross-origin security rules.

The result depends on the resource and API involved.

For example:

* JavaScript cannot freely inspect another origin's DOM.
* JavaScript cannot freely read cross-origin responses through `fetch()`.
* Cross-origin images can generally be displayed, but reading their pixel data through a canvas is restricted unless appropriate CORS permission is provided.
* Cross-origin navigation and form submissions are generally allowed.

SOP is not a universal restriction on sending requests or loading resources. It primarily controls access to cross-origin data.

# 🗁 What Does SOP Restrict?

The policy restricts several types of cross-origin interactions.

**Cross-origin DOM access**

A script cannot freely inspect or modify another origin's document.

Example:

```javascript
const iframe = document.querySelector("iframe");

const frameDocument = iframe.contentDocument;

// Access may be blocked if the iframe has a different origin.
console.log(frameDocument.body);
```

If the iframe loads a different origin, accessing its document is restricted.

**Cross-origin Fetch response access**

JavaScript cannot freely read responses from another origin.

```javascript
fetch("https://api.example.com/users")
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.error(error));
```

If the API does not grant the required CORS permission, the browser prevents JavaScript from accessing the response.

**Cross-origin storage access**

Web storage is isolated by origin.

For example:

```javascript
// Running on https://app.example.com
localStorage.setItem("token", "example-token");
```

A different origin cannot directly access that origin's `localStorage`.

# 🗁 What Does SOP Allow?

SOP does not prevent every interaction between different origins.

Commonly permitted interactions include:

| Interaction | Allowed? |
| --- | --- |
| Navigate to another website | Yes |
| Load an image from another origin | Yes |
| Load a stylesheet from another origin | Generally yes |
| Load a classic script from another origin | Generally yes |
| Submit a form to another origin | Generally yes |
| Embed a cross-origin iframe | Generally yes, subject to embedding restrictions |
| Read another origin's iframe DOM | No |
| Read a cross-origin Fetch response without permission | No |
| Access another origin's local storage | No |

The distinction between loading a resource and reading its contents is important.

A browser may allow a resource to load while preventing JavaScript from inspecting its data.

# 🗁 Same-Origin Policy and Iframes

An iframe creates a separate browsing context.

Example:

```html
<iframe
  src="https://example.com"
  title="Example website"
></iframe>
```

If the parent page and iframe have the same origin, the parent can generally access the iframe's document.

```javascript
const iframe = document.querySelector("iframe");

console.log(iframe.contentDocument.title);
```

If the iframe loads a different origin, direct DOM access is restricted.

```javascript
const iframe = document.querySelector("iframe");

try {
  console.log(iframe.contentDocument.body);
} catch (error) {
  console.error("Cross-origin access is restricted.");
}
```

The browser enforces this restriction to prevent one website from inspecting another website's private page content.

# 🗁 Cross-Origin Communication with postMessage()

Although SOP restricts direct cross-origin DOM access, different windows and frames can communicate using the `postMessage()` API.

This is a controlled communication mechanism.

**Parent page:**

```javascript
const iframe = document.querySelector("iframe");

iframe.contentWindow.postMessage(
  {
    type: "GREETING",
    message: "Hello from the parent page",
  },
  "https://example.com"
);
```

**Iframe page:**

```javascript
window.addEventListener("message", (event) => {
  if (event.origin !== "https://app.example.com") {
    return;
  }

  console.log(event.data);
});
```

Important security practices:

* Specify the expected target origin instead of using `"*"`.
* Validate `event.origin` on the receiving side.
* Validate the structure and meaning of `event.data`.
* Do not trust messages merely because they came from an iframe.

`postMessage()` provides controlled cross-origin communication without removing SOP protections.

# 🗁 Same-Origin Policy and Fetch API

The Fetch API uses CORS to determine whether JavaScript can access cross-origin responses.

Consider this request:

```javascript
fetch("https://api.example.com/products")
  .then((response) => response.json())
  .then((products) => {
    console.log(products);
  });
```

If the API allows the requesting origin, it can return a response header such as:

```http
Access-Control-Allow-Origin: https://app.example.com
```

The browser checks the response headers before exposing the response to JavaScript.

Without the required permission, the browser reports a CORS error and JavaScript cannot read the response.

CORS is a mechanism that allows servers to grant controlled cross-origin access while maintaining browser security boundaries.

# 🗁 Same-Origin Policy and Cookies

Cookies have different rules from `localStorage`.

A cookie's scope is determined by attributes such as:

* Domain
* Path
* Secure
* HttpOnly
* SameSite

For example:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

Cookies are not isolated using the exact same origin definition as `localStorage`.

A cookie configured for a parent domain may be available to eligible subdomains, depending on its Domain attribute.

However:

* JavaScript cannot read an `HttpOnly` cookie.
* `Secure` cookies are restricted to secure connections.
* `SameSite` controls when cookies are included in cross-site requests.
* Cookie rules and SOP are related but separate security mechanisms.

# 🗁 Same-Origin Policy and the Same-Site Concept

**Same-origin** and **same-site** are different concepts.

An origin includes:

```text
Scheme + Host + Port
```

A site is generally determined using the scheme and registrable domain, with browser cookie policies applying their own site calculations.

For example:

```text
https://app.example.com
https://api.example.com
```

These URLs are:

* Cross-origin because their hosts differ.
* Generally same-site because they share the same scheme and registrable domain.

Another example:

```text
https://example.com
http://example.com
```

These URLs are cross-origin and schemefully cross-site.

This distinction matters when working with cookies, CSRF protection, CORS, and cross-origin application architectures.

# 🗁 Why Same-Origin Policy Matters

SOP protects users against unauthorized cross-origin data access.

Without these restrictions, a malicious website could potentially:

* Read private information from another website.
* Inspect authenticated pages.
* Access sensitive API responses.
* Read information stored in another origin's browser storage.
* Interact with embedded pages in unauthorized ways.

SOP is especially important because browsers commonly store authentication information and maintain sessions across websites.

# 🗁 Common Misconceptions

**SOP blocks all cross-origin requests.**

Incorrect. Browsers permit many cross-origin requests and resource loads. SOP primarily restricts access to cross-origin data.

**Different subdomains have the same origin.**

Incorrect. `app.example.com` and `api.example.com` are different origins.

**CORS disables SOP.**

Incorrect. CORS provides a controlled mechanism for servers to grant cross-origin access within the browser's security model.

**CORS is enforced by the server.**

The server sends permission headers, but the browser enforces whether JavaScript can access the response.

**Same-origin means same domain.**

Incorrect. The scheme, host, and port must all match.

**SOP prevents CSRF attacks completely.**

Incorrect. SOP does not prevent all cross-origin requests. CSRF defenses require additional protections, such as appropriate SameSite cookie settings, CSRF tokens, and request validation.

# 🗁 Practical Example: Application and API on Different Origins

Consider a frontend and backend:

```text
Frontend: https://app.example.com
Backend:  https://api.example.com
```

The frontend sends a request:

```javascript
const response = await fetch(
  "https://api.example.com/users"
);

const users = await response.json();

console.log(users);
```

Because the frontend and backend have different origins, the backend must grant the appropriate CORS permission.

Example backend response:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Content-Type: application/json
```

For requests using credentials:

```javascript
fetch("https://api.example.com/profile", {
  credentials: "include",
});
```

The server must also return compatible headers:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

A wildcard origin (`*`) cannot be used with credentialed CORS responses.

The server must also configure cookies appropriately if cross-site cookie transmission is required.

# 🗁 Best Practices

* Keep sensitive applications isolated by origin where appropriate.
* Avoid exposing sensitive data through cross-origin endpoints.
* Configure CORS with explicit trusted origins.
* Validate origins when using `postMessage()`.
* Use `HttpOnly` and `Secure` attributes for sensitive session cookies.
* Apply appropriate `SameSite` cookie settings.
* Implement CSRF protection for state-changing authenticated requests.
* Avoid using wildcard CORS permissions unnecessarily.
* Treat all cross-origin input as untrusted.
* Use HTTPS consistently across application environments.

# 🗁 Related Topics

* Cross-Origin Resource Sharing (CORS)
* Content Security Policy (CSP)
* Clickjacking
* Secure Contexts
* Cookies
* Fetch API
* Web Storage API
* Cross-Site Request Forgery (CSRF)
* Cross-Site Scripting (XSS)
* `window.postMessage()`
