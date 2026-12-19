# Security Panel

The Security panel is a browser Developer Tools feature used to inspect the security properties of a website and its network connections.

It helps developers understand whether a website uses HTTPS correctly, identify certificate problems, inspect connection security, and investigate mixed-content issues.

The Security panel is particularly useful for debugging:

* HTTPS configuration.
* SSL/TLS certificate problems.
* Certificate expiration.
* Invalid certificate chains.
* Mixed content.
* Secure and insecure resources.
* Connection protocol information.
* Security-related navigation problems.

The panel is available in Chromium-based browsers, although its interface and capabilities may differ between browser versions.

# 🗁 Opening the Security Panel

To open the Security panel in Chrome:

* Open the website.
* Open Developer Tools.
* Select the **Security** tab.
* If the tab is not visible, open the DevTools overflow menu.
* Select **More tools → Security**.

The panel displays security information about the currently inspected page and its network connections.

# 🗁 Security Overview

The Security panel provides an overview of the security status of a website.

Common information includes:

* Whether the main page uses HTTPS.
* Certificate validity.
* Certificate issuer.
* Connection protocol.
* Key exchange information.
* Cipher information.
* Security problems affecting page resources.

A secure page generally uses HTTPS with a valid TLS connection.

However, HTTPS alone does not guarantee that an application is free from security vulnerabilities.

# 🗁 HTTPS Inspection

HTTPS protects communication between a browser and a server using TLS.

It provides:

* Encryption.
* Data integrity.
* Server authentication.

Example HTTPS URL:

```text
https://example.com
```

The Security panel helps verify whether the main document was delivered over a secure connection.

It can also display information about the negotiated connection protocol and cryptographic configuration.

# 🗁 SSL/TLS Certificate Inspection

A TLS certificate helps authenticate a server's identity.

The Security panel allows developers to inspect certificate information such as:

| Property | Description |
| --- | --- |
| Subject | Entity or domain identified by the certificate |
| Issuer | Certificate authority that issued the certificate |
| Valid From | Beginning of the certificate validity period |
| Valid To | End of the certificate validity period |
| Subject Alternative Name | Domains and identities covered by the certificate |
| Certificate Chain | Certificate relationships leading to a trusted authority |

A certificate must be valid for the requested hostname and accepted by the browser's trust system.

Common certificate problems include:

* Expired certificates.
* Hostname mismatches.
* Untrusted certificate authorities.
* Incomplete certificate chains.
* Invalid certificate signatures.

# 🗁 Connection Security

The browser negotiates a secure connection with the server using TLS.

The Security panel can display connection details such as:

* TLS protocol version.
* Key exchange mechanism.
* Cipher suite.
* Connection security information.

For example, a modern connection may use TLS 1.3 with an authenticated encryption cipher.

The exact negotiated configuration depends on the browser, server, and supported cryptographic algorithms.

# 🗁 Mixed Content

Mixed content occurs when an HTTPS page loads resources over an insecure HTTP connection.

Example:

```html
<img src="http://example.com/image.png" alt="Example image">
```

If this image is loaded by an HTTPS page, it introduces mixed content.

Mixed content is commonly categorized as:

* **Blockable mixed content:** Resources that browsers generally block because loading them over HTTP would create significant security risks.
* **Upgradable mixed content:** Certain resource types that browsers may automatically upgrade from HTTP to HTTPS.

Modern browsers enforce mixed-content restrictions to protect secure pages.

The Security panel can help identify resources that affect a page's security status.

# 🗁 Secure and Insecure Resources

A page may contain resources loaded from multiple origins.

For example:

```html
<script src="https://cdn.example.com/app.js"></script>

<img src="http://cdn.example.com/image.png" alt="Image">

<link
  rel="stylesheet"
  href="https://cdn.example.com/styles.css"
>
```

The JavaScript and stylesheet use HTTPS, while the image uses HTTP.

Inspecting resource security helps identify insecure dependencies and external resources that require attention.

# 🗁 Certificate Errors

Certificate errors occur when the browser cannot establish a trusted HTTPS connection.

Common browser certificate errors include:

| Error | Meaning |
| --- | --- |
| `ERR_CERT_DATE_INVALID` | Certificate validity dates are invalid |
| `ERR_CERT_COMMON_NAME_INVALID` | Certificate hostname does not match |
| `ERR_CERT_AUTHORITY_INVALID` | Certificate authority is not trusted |
| `ERR_CERT_REVOKED` | Certificate has been revoked |

Possible causes include:

* Incorrect server certificate configuration.
* Expired certificates.
* Incorrect system date and time.
* Missing intermediate certificates.
* Incorrect domain configuration.
* Untrusted development certificates.

The Security panel can help investigate certificate-related problems, while the browser's error page provides additional diagnostic information.

# 🗁 Security Panel and Network Panel

The Security and Network panels provide complementary information.

| Feature | Security Panel | Network Panel |
| --- | --- | --- |
| HTTPS status | Yes | Visible through request details |
| Certificate information | Detailed inspection | Available through connection details |
| TLS configuration | Security overview | Connection information |
| Request headers | Limited | Detailed inspection |
| Response headers | Limited | Detailed inspection |
| Request timing | No primary focus | Detailed inspection |
| Mixed-content investigation | Security overview | Request-level investigation |

Use the Security panel to understand connection security and the Network panel to investigate individual requests.

# 🗁 Practical Debugging Example

Suppose a website displays a security warning after deployment.

A useful debugging workflow:

* Open the deployed website.
* Open Developer Tools.
* Select the Security panel.
* Inspect the main page's security status.
* Check certificate validity.
* Verify the certificate hostname.
* Inspect the certificate issuer.
* Check for mixed-content resources.
* Open the Network panel to inspect affected requests.
* Correct the server certificate or insecure resource URLs.
* Reload the website and inspect the result again.

For example, if the website loads an image using HTTP, update the resource URL to HTTPS when the resource supports it.

```html
<img src="https://cdn.example.com/image.png" alt="Example image">
```

# 🗁 Best Practices

* Serve production websites over HTTPS.
* Use valid certificates issued by trusted certificate authorities.
* Configure certificate chains correctly.
* Monitor certificate expiration.
* Use modern TLS configurations.
* Avoid loading resources over insecure HTTP.
* Investigate mixed-content warnings.
* Use the Network panel for request-level debugging.
* Test security configuration after deployment.
* Remember that HTTPS protects transport communication but does not replace application security controls.

# 🗁 Key Takeaways

* The Security panel helps inspect website connection security.
* HTTPS uses TLS to protect communication.
* Certificates authenticate server identities.
* Certificate errors can prevent secure connections.
* Mixed content occurs when HTTPS pages load insecure HTTP resources.
* The Security panel provides connection-level security information.
* The Network panel complements it with detailed request inspection.
* A valid HTTPS connection is essential but does not guarantee complete application security.
