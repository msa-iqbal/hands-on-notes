# NGINX Configuration

NGINX configuration defines how the web server handles incoming connections, processes HTTP requests, serves static resources, communicates with backend applications, and manages security and performance.

NGINX uses a hierarchical configuration structure composed of directives and contexts. Understanding this structure is essential for building maintainable web server configurations and deploying reliable production infrastructure.

This document covers configuration files, syntax, contexts, directives, request processing, configuration testing, and practical configuration patterns.

# 🗁 Learning Objectives

By completing this document, you will understand how to:

* Locate and inspect NGINX configuration files.
* Understand directives, parameters, and contexts.
* Work with the main configuration file.
* Configure worker processes and connection handling.
* Configure HTTP behavior.
* Understand server and location contexts.
* Include external configuration files.
* Apply configuration changes safely.
* Diagnose configuration syntax errors.
* Organize configurations for production environments.

# 🗁 NGINX Configuration Architecture

NGINX configuration is organized hierarchically.

The main configuration file commonly resides at:

```text
/etc/nginx/nginx.conf
```

A simplified configuration structure:

```mermaid
flowchart TD
    A["nginx.conf"] --> B["Main Context"]
    B --> C["events"]
    B --> D["http"]
    D --> E["server"]
    E --> F["location"]
    D --> G["upstream"]
    D --> H["Included Configuration Files"]
```

Each context controls a different part of NGINX behavior.

| Context | Responsibility |
|---|---|
| Main | Global process and runtime settings |
| Events | Connection processing |
| HTTP | HTTP protocol configuration |
| Server | Virtual server configuration |
| Location | Request URI handling |
| Upstream | Backend server groups |

Configuration directives must be placed in contexts where they are permitted.

# 🗁 Inspect the Main Configuration

Display the main configuration file:

```bash
sudo cat /etc/nginx/nginx.conf
```

Read it with a terminal pager:

```bash
sudo less /etc/nginx/nginx.conf
```

Display the complete effective configuration:

```bash
sudo nginx -T
```

The `nginx -T` command is especially useful because it prints the main configuration and included configuration files.

Find configuration files:

```bash
sudo find /etc/nginx -type f
```

Search for specific directives:

```bash
sudo grep -R "worker_processes" /etc/nginx
```

# 🗁 Configuration Syntax

NGINX configuration uses directives.

A directive generally consists of:

* A directive name.
* One or more parameters.
* A terminating semicolon.

Example:

```nginx
worker_processes auto;
```

A block directive contains nested directives inside braces:

```nginx
events {
    worker_connections 1024;
}
```

Important syntax rules:

| Rule | Description |
|---|---|
| Semicolon | Terminates ordinary directives |
| Braces | Define configuration blocks |
| Comments | Begin with `#` |
| Case | Directive names are generally lowercase |
| Parameters | Separated by whitespace |
| Quoting | Used when values contain spaces or special characters |

Comments:

```nginx
# Configure worker processes

worker_processes auto;
```

Multiple directives:

```nginx
worker_processes auto;
worker_rlimit_nofile 65535;
```

# 🗁 Main Context

The main context contains global configuration directives.

It is outside all other configuration blocks.

Example:

```nginx
user www-data;

worker_processes auto;

pid /run/nginx.pid;

error_log /var/log/nginx/error.log;

worker_rlimit_nofile 65535;
```

Important directives:

| Directive | Purpose |
|---|---|
| `user` | Defines worker process user and group |
| `worker_processes` | Controls the number of worker processes |
| `pid` | Specifies the PID file location |
| `error_log` | Configures the error log |
| `worker_rlimit_nofile` | Sets the worker file descriptor limit |

**worker_processes**

Controls the number of worker processes.

```nginx
worker_processes auto;
```

The `auto` value generally selects a worker count based on available CPU cores.

A fixed value is also possible:

```nginx
worker_processes 4;
```

**user**

Defines the operating system identity used by worker processes.

```nginx
user www-data;
```

The user name varies by distribution. Common examples include `www-data` and `nginx`.

# 🗁 Events Context

The `events` context configures connection processing.

Example:

```nginx
events {
    worker_connections 2048;
    multi_accept on;
}
```

Important directives:

| Directive | Purpose |
|---|---|
| `worker_connections` | Maximum simultaneous connections per worker |
| `use` | Selects an event processing mechanism |
| `multi_accept` | Controls accepting multiple new connections at once |
| `accept_mutex` | Controls serialized acceptance of new connections in applicable configurations |

**worker_connections**

Defines the maximum number of simultaneous connections that a worker process can open.

```nginx
events {
    worker_connections 1024;
}
```

The theoretical connection capacity can be approximated by:

$$
C = W \times N
$$

Where:

* \(C\) = Theoretical connection capacity.
* \(W\) = Number of worker processes.
* \(N\) = Worker connections per process.

For example:

```text
Worker processes: 4
Worker connections: 1024

Theoretical capacity: 4096 connections
```

This is not a guaranteed number of simultaneous client requests. File descriptor limits, upstream connections, memory, operating system limits, and connection usage patterns also affect capacity.

# 🗁 HTTP Context

The `http` context contains directives related to HTTP processing.

It commonly includes:

* MIME types.
* Default document types.
* Access logs.
* Compression.
* Virtual servers.
* Upstream groups.
* Request handling settings.

Example:

```nginx
http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    sendfile on;

    keepalive_timeout 65;

    server {
        listen 80;
        server_name example.com;

        location / {
            root /var/www/example;
            index index.html;
        }
    }
}
```

**MIME Types**

MIME types identify the content type of files served by NGINX.

```nginx
include /etc/nginx/mime.types;
```

Examples:

| File Extension | MIME Type |
|---|---|
| `.html` | `text/html` |
| `.css` | `text/css` |
| `.js` | `application/javascript` |
| `.json` | `application/json` |
| `.png` | `image/png` |
| `.svg` | `image/svg+xml` |

**Default Type**

Defines the default content type when a more specific mapping is unavailable.

```nginx
default_type application/octet-stream;
```

**Sendfile**

Enables the operating system's `sendfile()` mechanism for efficient file transmission.

```nginx
sendfile on;
```

**Keepalive Timeout**

Controls how long an idle persistent client connection remains open.

```nginx
keepalive_timeout 65;
```

# 🗁 Server Context

The `server` context defines a virtual server.

A server block can handle requests for a specific domain, hostname, or listening address.

Example:

```nginx
server {
    listen 80;

    server_name example.com www.example.com;

    root /var/www/example;

    index index.html;
}
```

Important directives:

| Directive | Purpose |
|---|---|
| `listen` | Defines the address and port |
| `server_name` | Defines hostnames matched by the server |
| `root` | Defines the document root |
| `index` | Defines default index files |
| `access_log` | Configures access logging |
| `error_log` | Configures error logging |

Multiple server blocks can coexist inside the HTTP context.

Their selection depends on the listening socket and request details, including the HTTP Host header and configured server names.

# 🗁 Location Context

The `location` context controls how NGINX handles requests matching a URI.

Example:

```nginx
server {
    listen 80;

    server_name example.com;

    root /var/www/example;

    location / {
        try_files $uri $uri/ =404;
    }

    location /images/ {
        root /var/www/assets;
    }
}
```

Common location matching types:

| Syntax | Matching Behavior |
|---|---|
| `location = /path` | Exact match |
| `location ^~ /path/` | Prefer matching prefix over regular expressions |
| `location /path/` | Prefix match |
| `location ~ pattern` | Case-sensitive regular expression |
| `location ~* pattern` | Case-insensitive regular expression |

Example:

```nginx
server {
    listen 80;

    server_name example.com;

    location = /health {
        return 200 "OK";
    }

    location /api/ {
        proxy_pass http://127.0.0.1:3000;
    }

    location / {
        root /var/www/frontend;
        try_files $uri $uri/ /index.html;
    }
}
```

NGINX follows specific location selection rules. Exact matches are checked first, followed by prefix selection and applicable regular-expression locations.

# 🗁 Upstream Context

The `upstream` context defines a group of backend servers.

It is commonly used with reverse proxying and load balancing.

Example:

```nginx
http {
    upstream backend {
        server 127.0.0.1:3000;
        server 127.0.0.1:3001;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
        }
    }
}
```

Important upstream features include:

* Multiple backend servers.
* Round-robin distribution.
* Weighted servers.
* Least-connections distribution.
* IP-based hashing.
* Backend connection management.

The default load-balancing method is round robin.

# 🗁 Include Directive

The `include` directive loads additional configuration files.

It helps organize large configurations into manageable files.

Example:

```nginx
http {
    include /etc/nginx/mime.types;

    include /etc/nginx/conf.d/*.conf;
}
```

Include a specific configuration:

```nginx
include /etc/nginx/custom.conf;
```

Include multiple files using a wildcard:

```nginx
include /etc/nginx/sites-enabled/*;
```

Common directory structures:

```text
/etc/nginx/
├── nginx.conf
├── conf.d/
│   ├── api.conf
│   └── frontend.conf
├── sites-available/
│   ├── example.com
│   └── api.example.com
└── sites-enabled/
    ├── example.com -> ../sites-available/example.com
    └── api.example.com -> ../sites-available/api.example.com
```

The `sites-available` and `sites-enabled` convention is commonly used by Debian-based packages but is not universal.

# 🗁 Root and Alias Directives

Both `root` and `alias` map request URIs to filesystem paths, but they behave differently.

**Root**

The request URI is appended to the configured root path.

```nginx
location /images/ {
    root /var/www;
}
```

A request for:

```text
/images/logo.png
```

Maps to:

```text
/var/www/images/logo.png
```

**Alias**

The matching location prefix is replaced by the configured alias path.

```nginx
location /images/ {
    alias /var/www/assets/;
}
```

A request for:

```text
/images/logo.png
```

Maps to:

```text
/var/www/assets/logo.png
```

Comparison:

| Directive | Behavior |
|---|---|
| `root` | Appends the URI to the root directory |
| `alias` | Replaces the matching location prefix |

Correct path handling is important when serving static assets from separate directories.

# 🗁 Index Directive

The `index` directive defines files that NGINX searches for when a directory is requested.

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

NGINX checks the configured index files in order.

The directive can also be used inside an appropriate location context.

# 🗁 Try Files Directive

The `try_files` directive checks whether requested files or directories exist.

Example:

```nginx
location / {
    try_files $uri $uri/ =404;
}
```

For a single-page application:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

This allows frontend routes such as:

```text
/dashboard
/profile
/settings
```

to fall back to `index.html` when no corresponding static file or directory exists.

The final `try_files` parameter can be a URI, a named location, or an error code.

# 🗁 Logging Configuration

NGINX supports access and error logs.

Example:

```nginx
http {
    access_log /var/log/nginx/access.log;

    error_log /var/log/nginx/error.log warn;
}
```

Configure separate logs for a server:

```nginx
server {
    listen 80;

    server_name example.com;

    access_log /var/log/nginx/example.access.log;

    error_log /var/log/nginx/example.error.log warn;
}
```

Common error log levels:

* `debug`
* `info`
* `notice`
* `warn`
* `error`
* `crit`
* `alert`
* `emerg`

The selected level determines which messages are recorded. More verbose levels can increase log volume.

# 🗁 Configuration Inheritance

Some directives can be inherited from parent contexts.

For example:

```nginx
http {
    access_log /var/log/nginx/access.log;

    server {
        listen 80;

        server_name example.com;

        location / {
            root /var/www/example;
        }
    }
}
```

The server and location contexts can inherit applicable settings from their parent contexts.

Inheritance behavior depends on the specific directive. Some directives are inherited, some are not, and some inheritance rules depend on whether a directive is defined in the child context.

Do not assume that every directive follows identical inheritance behavior.

# 🗁 Complete Example Configuration

The following example combines several common directives into a basic web server configuration.

```nginx
user www-data;

worker_processes auto;

pid /run/nginx.pid;

error_log /var/log/nginx/error.log warn;

events {
    worker_connections 2048;
}

http {
    include /etc/nginx/mime.types;

    default_type application/octet-stream;

    sendfile on;

    tcp_nopush on;

    keepalive_timeout 65;

    access_log /var/log/nginx/access.log;

    server {
        listen 80;

        server_name example.com www.example.com;

        root /var/www/example;

        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }

        location /api/ {
            proxy_pass http://127.0.0.1:3000;

            proxy_set_header Host $host;

            proxy_set_header X-Real-IP $remote_addr;

            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

This configuration:

* Starts worker processes automatically based on available CPUs.
* Configures connection handling.
* Loads MIME type definitions.
* Enables efficient static file transmission.
* Defines a virtual server.
* Serves frontend files from `/var/www/example`.
* Proxies API requests to a backend application.
* Forwards relevant client and protocol information.

The example assumes that the configured user, directories, and backend service exist on the host.

# 🗁 Test Configuration Syntax

Before applying configuration changes, validate the syntax.

```bash
sudo nginx -t
```

A successful validation generally reports:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Display the complete configuration:

```bash
sudo nginx -T
```

This helps identify:

* Invalid directives.
* Missing semicolons.
* Unmatched braces.
* Duplicate listening configurations.
* Missing included files.
* Incorrect file paths.
* Invalid directive contexts.

# 🗁 Apply Configuration Changes

After editing the configuration, test it:

```bash
sudo nginx -t
```

If validation succeeds, reload NGINX:

```bash
sudo systemctl reload nginx
```

A combined command:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

This prevents the reload from running when configuration validation fails.

For systems without systemd, NGINX can receive a reload signal:

```bash
sudo nginx -s reload
```

Graceful reload behavior allows existing worker processes to finish processing active connections while new workers begin handling requests with the updated configuration.

# 🗁 Configuration Backup and Recovery

Before making significant changes, create a backup.

```bash
sudo cp /etc/nginx/nginx.conf \
  /etc/nginx/nginx.conf.backup
```

Restore the backup:

```bash
sudo cp /etc/nginx/nginx.conf.backup \
  /etc/nginx/nginx.conf
```

Validate the restored configuration:

```bash
sudo nginx -t
```

Reload the service:

```bash
sudo systemctl reload nginx
```

For production infrastructure, maintain configuration files in version control and use a controlled deployment process rather than relying only on manual backups.

# 🗁 Configuration Best Practices

**Organization**

* Keep the main configuration readable.
* Separate virtual server configurations into individual files.
* Use meaningful file names.
* Avoid unnecessary duplication.
* Use consistent indentation and formatting.

**Reliability**

* Validate configuration before every reload.
* Keep a recoverable previous configuration.
* Test changes in a staging environment.
* Monitor logs after deployment.
* Use configuration management for repeatable deployments.

**Security**

* Restrict access to configuration files.
* Avoid exposing internal application ports unnecessarily.
* Use secure TLS settings.
* Set appropriate request and connection limits.
* Avoid unnecessary server information disclosure.

**Performance**

* Tune worker processes and connections according to workload.
* Enable efficient static file delivery.
* Configure appropriate keepalive behavior.
* Use caching where appropriate.
* Measure performance before changing tuning parameters.

# 🗁 Practical Exercises

**Exercise 1: Inspect Configuration**

Read `/etc/nginx/nginx.conf` and identify its main, events, and HTTP contexts.

**Exercise 2: Configure Worker Processes**

Set `worker_processes auto` and validate the configuration.

**Exercise 3: Configure a Website**

Create a server block that serves a website from `/var/www/example`.

**Exercise 4: Configure Static File Handling**

Use `root`, `index`, and `try_files` to serve static content.

**Exercise 5: Configure a Backend Proxy**

Create an `/api/` location that forwards requests to a local application on port `3000`.

**Exercise 6: Use Include Files**

Move a server block into a separate configuration file and include it from the main HTTP configuration.

**Exercise 7: Test and Reload**

Introduce a configuration change, validate it with `nginx -t`, and apply it using a graceful reload.

# 🗁 Key Takeaways

* NGINX uses a hierarchical configuration structure.
* Directives define server behavior.
* Contexts determine where directives can be placed.
* The main configuration file is commonly `/etc/nginx/nginx.conf`.
* The main, events, HTTP, server, location, and upstream contexts serve different purposes.
* The `include` directive separates configuration into reusable files.
* `root` and `alias` map URI paths to filesystem locations differently.
* `try_files` supports static file lookup and frontend routing.
* Configuration inheritance depends on individual directive rules.
* Always validate configuration before applying changes.
* Graceful reloads apply configuration changes without requiring a full service restart.
