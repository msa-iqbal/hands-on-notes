# NGINX Server Blocks

NGINX server blocks allow a single NGINX instance to host multiple websites, applications, or services using the same server infrastructure.

A server block defines how NGINX handles requests for a particular hostname, IP address, or listening port. It is commonly used for virtual hosting, allowing several domains to share one public IP address.

In NGINX, the `server` context performs the role commonly called a virtual host in other web servers.

This document covers server block configuration, hostname matching, default servers, document roots, location handling, multiple websites, and production configuration practices.

# 🗁 Learning Objectives

By completing this document, you will understand how to:

* Understand virtual hosting in NGINX.
* Create and configure server blocks.
* Configure domain names and listening ports.
* Host multiple websites on one server.
* Configure document roots and index files.
* Understand server name matching.
* Configure a default server.
* Use separate configuration files.
* Test server block configurations.
* Troubleshoot common virtual hosting problems.

# 🗁 What Is a Server Block?

A server block is a configuration section that defines how NGINX handles requests for a particular virtual server.

Example:

```nginx
server {
    listen 80;

    server_name example.com www.example.com;

    root /var/www/example;

    index index.html;
}
```

This configuration tells NGINX to:

* Listen for HTTP connections on port `80`.
* Match requests for `example.com` and `www.example.com`.
* Serve website files from `/var/www/example`.
* Use `index.html` as the default index file.

# 🗁 Virtual Hosting Architecture

Virtual hosting allows multiple websites to run on the same server.

For example:

* `example.com`
* `blog.example.com`
* `shop.example.com`

Each domain can have its own server block and document root.

```mermaid
flowchart TD
    A["Client Requests"] --> B["Public Server IP"]
    B --> C["NGINX :80 / :443"]
    C --> D{"Hostname"}
    D -->|"example.com"| E["Main Website"]
    D -->|"blog.example.com"| F["Blog Website"]
    D -->|"shop.example.com"| G["Shop Website"]
    E --> H["/var/www/example"]
    F --> I["/var/www/blog"]
    G --> J["/var/www/shop"]
```

NGINX selects the appropriate server configuration using the listening address, port, and request hostname.

# 🗁 Basic Server Block Structure

A server block is defined inside the `http` context.

```nginx
http {
    server {
        listen 80;

        server_name example.com;

        root /var/www/example;

        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

Important directives:

| Directive | Purpose |
|---|---|
| `listen` | Defines the listening address and port |
| `server_name` | Defines hostnames handled by the server |
| `root` | Defines the document root |
| `index` | Defines default index files |
| `location` | Defines URI-specific request handling |
| `access_log` | Configures the access log |
| `error_log` | Configures the error log |
| `return` | Returns an HTTP status or redirects a request |

# 🗁 Configure a Domain Name

The `server_name` directive specifies the hostnames that a server block handles.

Example:

```nginx
server {
    listen 80;

    server_name example.com;
}
```

Multiple hostnames can be configured:

```nginx
server {
    listen 80;

    server_name example.com www.example.com;
}
```

NGINX can also match subdomains individually:

```nginx
server {
    listen 80;

    server_name blog.example.com;
}
```

For a domain to be accessible publicly, its DNS records must resolve to the server's reachable IP address.

Common DNS records:

| Record | Example | Purpose |
|---|---|---|
| A | `example.com → 203.0.113.10` | Maps a hostname to an IPv4 address |
| AAAA | `example.com → 2001:db8::10` | Maps a hostname to an IPv6 address |
| CNAME | `www.example.com → example.com` | Creates a hostname alias |

The IP addresses above are documentation examples, not production server addresses.

# 🗁 Configure the Document Root

The `root` directive specifies the filesystem directory from which NGINX serves website files.

Example:

```nginx
server {
    listen 80;

    server_name example.com;

    root /var/www/example;

    index index.html;
}
```

Create the website directory:

```bash
sudo mkdir -p /var/www/example
```

Create a test page:

```bash
echo "<h1>Example Website</h1>" \
  | sudo tee /var/www/example/index.html
```

Set suitable directory permissions:

```bash
sudo chmod 755 /var/www/example
```

The NGINX worker process must have permission to access the directory and read the requested files.

# 🗁 Configure Index Files

The `index` directive specifies which files NGINX checks when a directory is requested.

Example:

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
http://example.com/
```

NGINX searches for the configured index files in order.

You can also configure a different index file for a particular location:

```nginx
location /admin/ {
    index index.php index.html;
}
```

The application must provide the corresponding files and any required processing support.

# 🗁 Configure Multiple Websites

A single NGINX instance can host multiple independent websites.

Assume the following websites:

| Website | Document Root |
|---|---|
| `example.com` | `/var/www/example` |
| `blog.example.com` | `/var/www/blog` |
| `shop.example.com` | `/var/www/shop` |

**Website 1: Main Website**

```nginx
server {
    listen 80;

    server_name example.com www.example.com;

    root /var/www/example;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Website 2: Blog Website**

```nginx
server {
    listen 80;

    server_name blog.example.com;

    root /var/www/blog;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Website 3: Shop Website**

```nginx
server {
    listen 80;

    server_name shop.example.com;

    root /var/www/shop;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

All three websites can share the same public IP address while serving different content.

# 🗁 Configure Separate Server Block Files

Keeping every website configuration in one large file becomes difficult to maintain.

A better approach is to organize server blocks into separate files.

Example directory structure:

```text
/etc/nginx/
├── nginx.conf
├── conf.d/
│   ├── example.conf
│   ├── blog.conf
│   └── shop.conf
├── sites-available/
│   ├── example.com
│   ├── blog.example.com
│   └── shop.example.com
└── sites-enabled/
    ├── example.com -> ../sites-available/example.com
    ├── blog.example.com -> ../sites-available/blog.example.com
    └── shop.example.com -> ../sites-available/shop.example.com
```

The exact directory structure depends on the distribution and package configuration.

# 🗁 Configure Sites Using sites-available and sites-enabled

On Debian-based systems, NGINX commonly uses two directories:

* `sites-available`: Stores available website configurations.
* `sites-enabled`: Contains configurations enabled for NGINX to load.

Create a configuration file:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

Add the server block:

```nginx
server {
    listen 80;

    server_name example.com www.example.com;

    root /var/www/example;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Enable the website:

```bash
sudo ln -s \
  /etc/nginx/sites-available/example.com \
  /etc/nginx/sites-enabled/example.com
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

To disable the website:

```bash
sudo rm /etc/nginx/sites-enabled/example.com
```

Validate and reload again:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Removing the symbolic link disables the site without deleting its original configuration file.

# 🗁 Configure the Default Server

A default server handles requests that do not match another server block for the selected listening address and port.

Example:

```nginx
server {
    listen 80 default_server;

    server_name _;

    root /var/www/default;

    index index.html;
}
```

The `default_server` parameter makes this server the default for that listening socket.

The underscore in `server_name _` is commonly used as a placeholder. It does not itself make the server the default server.

A default server can return a simple response instead of serving a website:

```nginx
server {
    listen 80 default_server;

    server_name _;

    return 444;
}
```

The NGINX-specific status code `444` closes the connection without sending an HTTP response.

Use an explicit default server when you want predictable handling of unmatched hostnames.

# 🗁 Server Name Matching

NGINX supports several types of server name matching.

**Exact Names**

```nginx
server_name example.com;
```

Matches the exact hostname.

**Wildcard Names**

```nginx
server_name *.example.com;
```

Matches supported subdomains under `example.com`.

**Wildcard Prefix**

```nginx
server_name mail.*;
```

Matches names beginning with `mail.`.

**Regular Expressions**

```nginx
server_name ~^www\d+\.example\.com$;
```

Matches hostnames according to the regular expression.

Regular-expression server names are case-sensitive unless the expression specifies otherwise.

NGINX applies a defined matching precedence:

1. Exact server names.
2. Longest wildcard beginning with `*`.
3. Longest wildcard ending with `*`.
4. First matching regular-expression server name in configuration order.

If no server name matches, NGINX uses the default server for the listening socket.

# 🗁 Configure Different Listening Ports

Different server blocks can listen on different ports.

Example:

```nginx
server {
    listen 80;

    server_name example.com;

    root /var/www/example;
}

server {
    listen 8080;

    server_name internal.example.com;

    root /var/www/internal;
}
```

The first server handles HTTP traffic on port `80`.

The second server handles HTTP traffic on port `8080`.

The firewall and network infrastructure must allow access to the required ports.

# 🗁 Configure Multiple IP Addresses

NGINX can listen on specific IP addresses.

Example:

```nginx
server {
    listen 192.0.2.10:80;

    server_name example.com;

    root /var/www/example;
}
```

Another server can listen on a different IP:

```nginx
server {
    listen 192.0.2.20:80;

    server_name example.net;

    root /var/www/example-net;
}
```

The IP addresses are documentation examples.

The configured addresses must exist on the server's network interfaces.

# 🗁 Configure Access and Error Logs

Each server block can use separate log files.

Example:

```nginx
server {
    listen 80;

    server_name example.com;

    root /var/www/example;

    access_log /var/log/nginx/example.access.log;

    error_log /var/log/nginx/example.error.log warn;
}
```

This makes it easier to investigate problems affecting individual websites.

View access logs:

```bash
sudo tail -f /var/log/nginx/example.access.log
```

View error logs:

```bash
sudo tail -f /var/log/nginx/example.error.log
```

# 🗁 Configure HTTP Redirects

A common deployment pattern redirects an alternative hostname to the preferred hostname.

Example:

```nginx
server {
    listen 80;

    server_name www.example.com;

    return 301 http://example.com$request_uri;
}
```

This redirects requests from `www.example.com` to `example.com` while preserving the requested URI and query string.

For HTTPS deployments, the redirect target should use the HTTPS scheme.

# 🗁 Configure a Static Website

A complete static website configuration:

```nginx
server {
    listen 80;

    server_name example.com www.example.com;

    root /var/www/example;

    index index.html index.htm;

    access_log /var/log/nginx/example.access.log;

    error_log /var/log/nginx/example.error.log warn;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~* \.(css|js|jpg|jpeg|png|gif|svg|ico)$ {
        expires 7d;
        access_log off;
    }
}
```

This configuration:

* Serves static files from `/var/www/example`.
* Supports common index files.
* Returns a 404 response when requested resources do not exist.
* Sets a browser expiration period for selected static assets.
* Uses separate access and error logs.

For production applications, cache expiration should match the application's asset versioning strategy.

# 🗁 Configure a Single Page Application

Frontend applications built with React, Vue, Angular, or similar frameworks commonly use client-side routing.

Example:

```nginx
server {
    listen 80;

    server_name app.example.com;

    root /var/www/app/dist;

    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

When a client requests a frontend route such as:

```text
/dashboard
/profile
/settings
```

NGINX serves `index.html` when no matching static file or directory exists.

The frontend router then interprets the requested route.

This configuration is appropriate for client-side routing, but API paths should be configured separately when the application uses a backend API.

# 🗁 Test Server Block Configuration

After creating or modifying server blocks, validate the complete configuration:

```bash
sudo nginx -t
```

Inspect all loaded configuration:

```bash
sudo nginx -T
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

Check active listening ports:

```bash
sudo ss -lntp | grep nginx
```

Check service status:

```bash
sudo systemctl status nginx
```

# 🗁 Test Virtual Hosts Locally

You can test server name matching without configuring public DNS.

Use `curl` with the Host header:

```bash
curl -H "Host: example.com" http://127.0.0.1
```

Test another website:

```bash
curl -H "Host: blog.example.com" http://127.0.0.1
```

Alternatively, use `curl --resolve`:

```bash
curl --resolve example.com:80:127.0.0.1 \
  http://example.com
```

This temporarily resolves the specified hostname to the given IP for that curl request.

It is useful for testing virtual hosts before public DNS records are updated.

# 🗁 Common Server Block Problems

**Default Website Appears Instead of the Expected Website**

Possible causes:

* Incorrect `server_name`.
* Missing DNS records.
* Server block not included.
* Configuration file not enabled.
* Another server block is selected.

Inspect the effective configuration:

```bash
sudo nginx -T
```

Test hostname matching:

```bash
curl -H "Host: example.com" http://127.0.0.1
```

**403 Forbidden**

Possible causes:

* Incorrect filesystem permissions.
* Missing index file.
* Directory listing is disabled.
* Security restrictions prevent access.

Inspect permissions:

```bash
namei -l /var/www/example
```

Check the error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

**404 Not Found**

Possible causes:

* Incorrect document root.
* Requested file does not exist.
* Incorrect `root` or `alias` configuration.
* URI handling rules are incorrect.

Check the requested file path and effective server configuration.

**Conflicting Default Server**

NGINX may report an error when multiple server blocks declare themselves as the default for the same listening socket.

Inspect the listening directives:

```bash
sudo nginx -T | grep -n "listen"
```

Ensure that each listening address and port has only one intended default server.

**Domain Does Not Resolve**

Check DNS resolution:

```bash
dig example.com
```

Or:

```bash
nslookup example.com
```

Confirm that the DNS record points to the correct server address.

# 🗁 Production Best Practices

* Use separate configuration files for independent websites.
* Keep document roots outside configuration directories.
* Use explicit server names.
* Configure a deliberate default server.
* Use separate access and error logs when operationally useful.
* Restrict filesystem permissions appropriately.
* Validate configuration before reloading.
* Use HTTPS for public websites.
* Avoid exposing unnecessary internal ports.
* Maintain configuration files in version control.
* Monitor server logs and response status codes.
* Document domain ownership and DNS dependencies.

# 🗁 Practical Exercises

**Exercise 1: Create a Website**

Create a server block for `example.com` and serve an HTML page from `/var/www/example`.

**Exercise 2: Host Multiple Websites**

Configure three server blocks:

* `example.com`
* `blog.example.com`
* `shop.example.com`

Use separate document roots for each website.

**Exercise 3: Configure a Default Server**

Create a default server that returns an HTTP 404 response for unmatched hostnames.

**Exercise 4: Configure Separate Logs**

Assign different access and error log files to each website.

**Exercise 5: Test Hostname Matching**

Use `curl -H "Host: hostname"` to verify that each server block returns the correct content.

**Exercise 6: Configure a SPA**

Configure a frontend website to fall back to `index.html` for client-side routes.

**Exercise 7: Configure a Redirect**

Redirect `www.example.com` to `example.com` while preserving the original request URI.

# 🗁 Key Takeaways

* Server blocks implement virtual hosting in NGINX.
* Multiple websites can share one server and public IP address.
* `server_name` defines the hostnames handled by a server.
* `listen` defines the listening address and port.
* `root` defines the website document root.
* `index` defines default index files.
* `sites-available` and `sites-enabled` are common Debian-based configuration conventions.
* `default_server` determines the default server for a listening socket.
* NGINX uses defined precedence rules to select matching server names.
* `curl` can test virtual hosts without public DNS configuration.
* Configuration must be validated before applying changes.
