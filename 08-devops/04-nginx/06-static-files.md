# Serving Static Files with Nginx

Nginx is widely used to serve static assets such as HTML, CSS, JavaScript, images, fonts, documents, and downloadable files. Its event-driven architecture makes it efficient at handling many concurrent requests with relatively low resource consumption.

This guide covers static file serving, document roots, URI-to-filesystem mapping, directory indexes, MIME types, access controls, caching, and common configuration patterns.

# 🗁 Static File Serving Fundamentals

# 🗁 What Are Static Files?

Static files are resources delivered to clients without being dynamically generated for each request.

Common examples include:

* HTML documents
* CSS stylesheets
* JavaScript bundles
* Images and icons
* Web fonts
* PDF documents
* Downloadable archives
* Videos and other media assets

Unlike dynamically generated responses, static files are generally read from disk and returned directly by Nginx.

# 🗁 How Nginx Serves Static Files

A typical request follows this process:

1. A client sends an HTTP request.
2. Nginx selects the appropriate `server` block.
3. Nginx matches the request URI against a `location` block.
4. Nginx maps the URI to a filesystem path.
5. Nginx checks whether the requested file exists and is accessible.
6. Nginx returns the file with an appropriate HTTP response.

```mermaid
flowchart TD
    A["Client Request"] --> B["Nginx Server Block"]
    B --> C["Location Matching"]
    C --> D["URI to Filesystem Mapping"]
    D --> E{"File Exists and Accessible?"}
    E -->|Yes| F["Read Static File"]
    E -->|No| G["Return Error Response"]
    F --> H["HTTP Response"]
    G --> H
    H --> I["Client"]
```

# 🗁 Document Root and File Mapping

# 🗁 Understanding the `root` Directive

The `root` directive defines the filesystem directory from which Nginx serves files.

Example:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;
    index index.html;
}
```

For a request:

```text
GET /about.html
```

Nginx constructs the filesystem path by appending the request URI to the configured root:

```text
/var/www/example/about.html
```

The general mapping is:

```text
filesystem_path = root + request_uri
```

# 🗁 Understanding the `root` Directive in Locations

A location-specific `root` overrides the inherited root for requests handled by that location.

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;

    location /images/ {
        root /var/www/assets;
    }
}
```

A request for:

```text
/images/logo.png
```

maps to:

```text
/var/www/assets/images/logo.png
```

Notice that Nginx appends the complete URI to the root directory.

# 🗁 Understanding the `alias` Directive

The `alias` directive replaces the matched location prefix with a specified filesystem directory.

```nginx
server {
    listen 80;
    server_name example.com;

    location /images/ {
        alias /var/www/assets/;
    }
}
```

A request for:

```text
/images/logo.png
```

maps to:

```text
/var/www/assets/logo.png
```

Unlike `root`, `alias` does not append the entire original URI.

# 🗁 `root` vs `alias`

| Feature | `root` | `alias` |
|---|---|---|
| Mapping behavior | Appends URI | Replaces matched prefix |
| Typical use | Website document root | Dedicated asset directories |
| URI handling | Full URI is appended | Location prefix is removed |
| Trailing slash | Depends on path | Important for directory locations |

Use `root` for ordinary website document roots. Use `alias` when a URL prefix should map directly to a different filesystem directory.

# 🗁 Directory Indexes

# 🗁 The `index` Directive

The `index` directive defines which files Nginx should look for when a request targets a directory.

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;
    index index.html index.htm;
}
```

When a client requests:

```text
GET /
```

Nginx searches for the configured index files in order.

For example:

```text
/var/www/example/index.html
/var/www/example/index.htm
```

The first available matching index file is served.

# 🗁 Location-Specific Index Files

Different locations can use different index files.

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;
    index index.html;

    location /admin/ {
        index admin.html;
    }
}
```

A request for `/admin/` can serve:

```text
/var/www/example/admin/admin.html
```

# 🗁 Directory Listing

Nginx does not expose directory contents by default.

The `autoindex` directive enables directory listings:

```nginx
location /downloads/ {
    root /var/www;
    autoindex on;
}
```

A request for `/downloads/` can display the directory contents.

Available settings include:

```nginx
autoindex on;
autoindex_exact_size off;
autoindex_localtime on;
```

* `autoindex on`: Enables directory listings.
* `autoindex_exact_size off`: Displays file sizes in a human-readable format.
* `autoindex_localtime on`: Displays modification times using the local server timezone.

Directory listings should only be enabled when intentionally exposing directory contents.

# 🗁 MIME Types and Content Types

# 🗁 What Are MIME Types?

MIME types identify the format of a resource returned by an HTTP server.

Examples:

| File Extension | MIME Type |
|---|---|
| `.html` | `text/html` |
| `.css` | `text/css` |
| `.js` | `application/javascript` |
| `.json` | `application/json` |
| `.png` | `image/png` |
| `.jpg` | `image/jpeg` |
| `.svg` | `image/svg+xml` |
| `.pdf` | `application/pdf` |
| `.woff2` | `font/woff2` |

Correct MIME types help browsers interpret and process resources properly.

# 🗁 The `types` Directive

Nginx uses the `types` directive to map file extensions to MIME types.

A common configuration is:

```nginx
http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
}
```

The `mime.types` file contains mappings for common file extensions.

# 🗁 Custom MIME Types

You can define additional MIME types when required:

```nginx
http {
    types {
        application/wasm wasm;
        application/manifest+json webmanifest;
    }
}
```

Avoid replacing the standard MIME type mappings unnecessarily.

# 🗁 Static File Caching

# 🗁 Why Cache Static Files?

Browsers can cache static resources locally to reduce repeated downloads.

Benefits include:

* Faster page loading.
* Reduced bandwidth consumption.
* Lower server workload.
* Better performance for returning visitors.
* Reduced latency for frequently requested assets.

Nginx can control browser caching through HTTP response headers.

# 🗁 The `expires` Directive

The `expires` directive configures the `Expires` and `Cache-Control` response headers.

```nginx
location ~* \.(css|js|png|jpg|jpeg|gif|svg|woff2)$ {
    expires 30d;
}
```

This instructs clients to cache matching resources for approximately 30 days.

Other examples:

```nginx
expires 1h;
expires 7d;
expires 30d;
expires off;
```

# 🗁 Cache-Control Headers

You can explicitly configure cache-control behavior:

```nginx
location ~* \.(css|js|png|jpg|jpeg|svg)$ {
    add_header Cache-Control "public, max-age=2592000";
}
```

Common directives include:

| Directive | Meaning |
|---|---|
| `public` | Shared caches may store the response |
| `private` | Response is intended for private caches |
| `no-cache` | Revalidate before using a stored response |
| `no-store` | Do not store the response |
| `max-age` | Maximum freshness lifetime in seconds |
| `immutable` | Resource is not expected to change during its freshness lifetime |

# 🗁 Immutable Asset Caching

Modern frontend build systems often generate filenames containing content hashes.

Examples:

```text
app.a81f92c3.js
styles.71bd35e1.css
logo.9e82a4d1.svg
```

Because the filename changes when the content changes, these assets can use long-lived caching:

```nginx
location ~* \.[a-f0-9]{8,}\.(css|js)$ {
    expires 1y;
    add_header Cache-Control "public, max-age=31536000, immutable";
}
```

Do not apply immutable caching to files whose content can change without a corresponding filename change.

# 🗁 HTML Caching Strategy

HTML documents frequently reference the latest application assets, so they often need shorter caching periods or revalidation.

```nginx
location = /index.html {
    expires -1;
    add_header Cache-Control "no-cache";
}
```

This allows browsers to store the response but requires revalidation before reuse.

For sensitive or highly dynamic content, consider `no-store` instead.

# 🗁 File Access and Restrictions

# 🗁 Restricting File Extensions

You can deny access to specific file types:

```nginx
location ~* \.(env|ini|log|sql|bak)$ {
    deny all;
}
```

This can help prevent accidental exposure of configuration files, logs, database dumps, and backups.

However, sensitive files should also be stored outside publicly accessible document roots.

# 🗁 Blocking Hidden Files

Hidden files commonly begin with a dot, such as `.env` and `.git`.

A common restriction is:

```nginx
location ~ /\. {
    deny all;
}
```

This prevents requests for paths containing hidden-file components.

If a specific hidden resource must be publicly accessible, define an appropriate exception before applying the broader restriction.

# 🗁 Protecting Private Directories

You can restrict access to specific directories:

```nginx
location /private/ {
    deny all;
}
```

For HTTP basic authentication, Nginx can use:

```nginx
location /admin/ {
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

The password file can be generated with tools such as `htpasswd`.

# 🗁 Limiting Allowed HTTP Methods

Static resources generally require only `GET` and `HEAD`.

```nginx
location /assets/ {
    limit_except GET HEAD {
        deny all;
    }
}
```

This prevents other HTTP methods from accessing the protected location.

# 🗁 Serving Static Files from Separate Directories

# 🗁 Organizing Static Assets

A practical website directory structure might look like:

```text
/var/www/example/
├── index.html
├── about.html
├── assets/
│   ├── css/
│   │   └── app.css
│   ├── js/
│   │   └── app.js
│   ├── images/
│   │   └── logo.png
│   └── fonts/
│       └── app.woff2
└── downloads/
    └── guide.pdf
```

The corresponding Nginx configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/example;
    index index.html;

    location /assets/ {
        try_files $uri =404;
    }

    location /downloads/ {
        try_files $uri =404;
    }
}
```

# 🗁 Using `try_files`

The `try_files` directive checks whether a requested file or directory exists.

```nginx
location / {
    try_files $uri $uri/ =404;
}
```

Nginx checks:

1. The exact requested file.
2. The requested directory.
3. Returns HTTP 404 if neither exists.

This is particularly useful for static websites.

For a single-page application, a different fallback is commonly required:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

This allows frontend routes such as `/dashboard` or `/users/42` to load the application's entry point when no corresponding static file exists.

Do not apply the SPA fallback indiscriminately to asset directories. Missing JavaScript or image files should generally return 404 rather than HTML.

# 🗁 Complete Static Website Configuration

# 🗁 Production-Oriented Example

The following configuration demonstrates a static website with asset caching, file restrictions, and SPA fallback support.

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/example;
    index index.html;

    # Main application routes
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Content-hashed frontend assets
    location ~* \.[a-f0-9]{8,}\.(css|js)$ {
        try_files $uri =404;

        expires 1y;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # Other static assets
    location ~* \.(png|jpg|jpeg|gif|svg|ico|woff|woff2|ttf|pdf)$ {
        try_files $uri =404;

        expires 30d;
        add_header Cache-Control "public, max-age=2592000";
    }

    # Prevent access to hidden files
    location ~ /\. {
        deny all;
    }

    # Block sensitive file extensions
    location ~* \.(env|ini|log|sql|bak)$ {
        deny all;
    }
}
```

Before using this configuration, ensure that the document root contains the intended files and that the Nginx worker process has the necessary filesystem permissions.

# 🗁 Testing and Troubleshooting

# 🗁 Validate Configuration

Check the configuration syntax:

```bash
sudo nginx -t
```

Reload Nginx after successful validation:

```bash
sudo systemctl reload nginx
```

# 🗁 Test Static File Responses

Use `curl` to inspect HTTP response headers:

```bash
curl -I http://example.com/
```

Request a specific asset:

```bash
curl -I http://example.com/assets/css/app.css
```

Display the response body:

```bash
curl http://example.com/
```

# 🗁 Common Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| 403 Forbidden | Filesystem permissions or directory restrictions | Check permissions and Nginx access rules |
| 404 Not Found | Incorrect document root or missing file | Verify URI-to-filesystem mapping |
| Wrong MIME type | Missing or incorrect MIME mapping | Include `mime.types` |
| Directory listing exposed | `autoindex` enabled | Disable directory indexing |
| Old CSS or JavaScript | Browser cache contains stale assets | Use content-hashed filenames |
| SPA routes return 404 | Missing fallback configuration | Configure `try_files` with `/index.html` |
| Assets return HTML | SPA fallback intercepts missing assets | Add dedicated asset locations with `try_files $uri =404` |

# 🗁 Check Nginx Logs

Inspect access and error logs:

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

For systemd-based systems:

```bash
sudo journalctl -u nginx -f
```

# 🗁 Check Filesystem Permissions

Inspect the directory and file permissions:

```bash
ls -ld /var/www/example
ls -l /var/www/example
```

The Nginx worker process needs permission to traverse parent directories and read the requested files.

A typical permission setup for public static files is:

```bash
sudo find /var/www/example -type d -exec chmod 755 {} \;
sudo find /var/www/example -type f -exec chmod 644 {} \;
```

Apply ownership and permissions according to the deployment model rather than changing them blindly.

# 🗁 Practical Exercises

# 🗁 Exercise: Deploy a Static Website

1. Create a directory named `/var/www/demo`.
2. Create an `index.html` file.
3. Add a CSS stylesheet and an image.
4. Configure an Nginx server block.
5. Set the document root to `/var/www/demo`.
6. Configure the index file.
7. Test the website through a browser or `curl`.

# 🗁 Exercise: Configure Asset Caching

1. Create an `assets` directory.
2. Add CSS, JavaScript, and image files.
3. Configure caching for static assets.
4. Use `curl -I` to inspect response headers.
5. Verify the `Cache-Control` and `Expires` headers.

# 🗁 Exercise: Configure a Single-Page Application

1. Deploy a frontend application with an `index.html` entry point.
2. Configure `try_files` to fall back to `/index.html`.
3. Test a frontend route such as `/dashboard`.
4. Request a nonexistent JavaScript file.
5. Verify that the missing asset returns HTTP 404 instead of the HTML application.

# 🗁 Exercise: Secure Static Files

1. Create a hidden file such as `.env`.
2. Add a location rule to block hidden files.
3. Create a backup file with a `.bak` extension.
4. Configure a rule to deny access to backup files.
5. Test both paths using `curl`.

# 🗁 Key Takeaways

* Nginx serves static files directly from the filesystem.
* The `root` directive appends the request URI to a filesystem directory.
* The `alias` directive replaces the matched location prefix.
* The `index` directive defines default directory index files.
* The `autoindex` directive controls directory listings.
* MIME types determine how browsers interpret returned resources.
* Cache headers reduce repeated downloads and improve performance.
* Content-hashed assets are suitable for long-lived immutable caching.
* `try_files` handles file existence checks and application fallbacks.
* Filesystem permissions and access restrictions are essential for secure static file delivery.
* `curl`, `nginx -t`, and Nginx logs are useful troubleshooting tools.
