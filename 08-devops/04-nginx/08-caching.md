# Caching with Nginx

Caching is a technique that stores previously generated or retrieved responses so they can be reused instead of performing the same work repeatedly.

Nginx supports several caching mechanisms, including:

* Browser caching through HTTP response headers.
* Static file caching.
* Reverse proxy caching.
* FastCGI caching for PHP applications.
* Cache revalidation and expiration.
* Cache bypass and cache-control rules.

Proper caching reduces server workload, improves response times, decreases bandwidth consumption, and helps applications handle more concurrent requests.

# 🗁 Understanding Caching Fundamentals

### 🖆 What Is Caching?

Caching stores data temporarily so that subsequent requests can retrieve it more efficiently.

Without caching, every request might require the application server to perform database queries, execute business logic, or retrieve resources from storage.

With caching, previously generated responses can be reused.

```mermaid
flowchart TD
    A["Client Request"] --> B["Nginx"]
    B --> C{"Cache Hit?"}
    C -->|Yes| D["Return Cached Response"]
    C -->|No| E["Forward to Backend"]
    E --> F["Generate Response"]
    F --> G["Store Response in Cache"]
    G --> H["Return Response"]
```

### 🖆 Cache Hit and Cache Miss

A **cache hit** occurs when the requested resource is available in the cache and can be reused.

A **cache miss** occurs when the requested resource is unavailable or cannot be reused, requiring Nginx to obtain a fresh response.

| Term | Meaning |
|---|---|
| Cache hit | Response served from cache |
| Cache miss | Response fetched from the upstream |
| Cache expiration | Cached entry exceeds its freshness lifetime |
| Cache eviction | Cached entry removed to free resources |
| Cache revalidation | Cached response checked against the origin |
| Cache bypass | Request deliberately avoids using cached data |

### 🖆 Benefits of Caching

* Reduces application server workload.
* Improves response latency.
* Reduces database queries.
* Decreases network bandwidth consumption.
* Improves scalability.
* Helps absorb traffic spikes.
* Reduces repeated processing of identical requests.

### 🖆 Types of Nginx Caching

| Caching Type | Purpose |
|---|---|
| Browser caching | Stores resources in the client browser |
| Proxy caching | Stores responses from upstream HTTP servers |
| FastCGI caching | Stores responses from FastCGI applications |
| Static file caching | Controls caching of files served directly by Nginx |
| Microcaching | Stores dynamic responses for very short periods |

# 🗁 Browser Caching

### 🖆 Understanding Browser Caching

Browser caching stores resources on the client device.

When a browser requests a resource again, it may reuse its local copy rather than downloading the complete resource.

Nginx controls browser caching primarily through HTTP response headers.

### 🖆 The `expires` Directive

The `expires` directive sets the `Expires` and `Cache-Control` response headers.

```nginx
location ~* \.(css|js|png|jpg|jpeg|gif|svg|woff2)$ {
    expires 30d;
}
```

This configures matching resources to remain fresh for approximately 30 days.

Other examples:

```nginx
expires 1h;
expires 7d;
expires 30d;
expires 1y;
expires off;
```

### 🖆 The `Cache-Control` Header

You can explicitly configure browser caching:

```nginx
location /assets/ {
    add_header Cache-Control "public, max-age=2592000";
}
```

Common Cache-Control directives:

| Directive | Meaning |
|---|---|
| `public` | Shared caches may store the response |
| `private` | Response is intended for private caches |
| `no-cache` | Revalidate before reusing a stored response |
| `no-store` | Do not store the response |
| `max-age` | Maximum freshness lifetime in seconds |
| `s-maxage` | Freshness lifetime for shared caches |
| `immutable` | Resource is not expected to change during its freshness lifetime |
| `must-revalidate` | Revalidation is required after the response becomes stale |

### 🖆 Cache-Control Examples

Long-lived public assets:

```nginx
location /assets/ {
    expires 30d;
    add_header Cache-Control "public, max-age=2592000";
}
```

HTML documents requiring revalidation:

```nginx
location = /index.html {
    add_header Cache-Control "no-cache";
}
```

Sensitive responses:

```nginx
location /account/ {
    add_header Cache-Control "private, no-store";
}
```

Use a cache policy appropriate to the resource's sensitivity and update frequency.

### 🖆 Content-Hashed Assets

Frontend build tools often generate filenames containing content hashes.

Example:

```text
app.a81f92c3.js
styles.71bd35e1.css
logo.9e82a4d1.svg
```

These filenames change when their content changes.

They can therefore use long-lived immutable caching:

```nginx
location ~* \.[a-f0-9]{8,}\.(css|js)$ {
    expires 1y;
    add_header Cache-Control "public, max-age=31536000, immutable";
}
```

Do not use immutable caching for resources whose content can change without a corresponding filename change.

# 🗁 Reverse Proxy Caching

### 🖆 What Is Proxy Caching?

Proxy caching stores HTTP responses received from an upstream application server.

For example:

```text
Client
   |
   v
Nginx Reverse Proxy
   |
   +---- Cache Hit ----> Cached Response
   |
   +---- Cache Miss ---> Application Server
                              |
                              v
                         Generate Response
                              |
                              v
                         Store in Cache
```

Instead of forwarding every request to the backend, Nginx can return previously cached responses.

This is especially useful for:

* Public API responses.
* Product catalogs.
* News articles.
* Public website pages.
* Frequently requested read-only resources.

### 🖆 Define a Proxy Cache Zone

Use `proxy_cache_path` in the `http` context.

```nginx
http {
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=app_cache:100m
        max_size=10g
        inactive=60m
        use_temp_path=off;
}
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `/var/cache/nginx` | Cache storage directory |
| `levels=1:2` | Creates a hierarchy of cache directories |
| `keys_zone` | Defines shared memory metadata and its size |
| `max_size` | Approximate maximum cache size |
| `inactive` | Removes entries unused for the specified period |
| `use_temp_path=off` | Writes temporary cache files directly into the cache directory |

The `keys_zone` size controls shared-memory metadata capacity, not the disk cache size.

The cache directory must be writable by the Nginx worker processes.

### 🖆 Enable Proxy Caching

Define the upstream server and activate caching:

```nginx
http {
    proxy_cache_path /var/cache/nginx
        levels=1:2
        keys_zone=app_cache:100m
        max_size=10g
        inactive=60m
        use_temp_path=off;

    server {
        listen 80;
        server_name example.com;

        location / {
            proxy_pass http://127.0.0.1:3000;

            proxy_cache app_cache;
            proxy_cache_valid 200 10m;
            proxy_cache_valid 404 1m;
        }
    }
}
```

This configuration:

1. Creates a cache zone named `app_cache`.
2. Forwards requests to the application server.
3. Caches successful responses for 10 minutes.
4. Caches 404 responses for 1 minute.

### 🖆 Configure Cache Validity

The `proxy_cache_valid` directive defines how long responses with particular status codes remain cached.

```nginx
proxy_cache_valid 200 10m;
proxy_cache_valid 301 302 5m;
proxy_cache_valid 404 1m;
```

A default validity period can also be configured:

```nginx
proxy_cache_valid 10m;
```

When response headers provide caching instructions, those instructions may affect the caching decision. Nginx also respects relevant upstream cache-control headers unless configured to ignore them.

### 🖆 Configure the Cache Key

Nginx uses a cache key to identify cached responses.

A common cache key is:

```nginx
proxy_cache_key "$scheme$request_method$host$request_uri";
```

This includes:

* Request scheme.
* HTTP method.
* Hostname.
* Request URI and query string.

Requests with different cache keys are treated as different cache entries.

The cache key must account for every request attribute that can materially change the response, such as relevant query parameters, language, or content negotiation.

# 🗁 Cache Status and Debugging

### 🖆 Display Cache Status

The `$upstream_cache_status` variable indicates the cache result.

Possible values include:

| Status | Meaning |
|---|---|
| `MISS` | No usable cached response was found |
| `HIT` | Response was served from cache |
| `BYPASS` | Cache was bypassed |
| `EXPIRED` | Cached response expired |
| `STALE` | An expired response was served |
| `UPDATING` | A stale response was served while updating |
| `REVALIDATED` | Cached response was successfully revalidated |

Expose cache status in the response headers:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;
    proxy_cache_valid 200 10m;

    add_header X-Cache-Status $upstream_cache_status always;
}
```

Test it:

```bash
curl -I http://example.com/
```

Example response:

```text
HTTP/1.1 200 OK
X-Cache-Status: HIT
```

The first request may produce `MISS`, while subsequent requests may produce `HIT`.

### 🖆 Log Cache Status

You can include cache status in access logs:

```nginx
log_format cache_log
    '$remote_addr - $request '
    'status=$status '
    'cache=$upstream_cache_status '
    'upstream=$upstream_addr '
    'request_time=$request_time';

access_log /var/log/nginx/cache-access.log cache_log;
```

This helps identify cache effectiveness and backend request patterns.

# 🗁 Cache Bypass and Cache Control

### 🖆 Understanding Cache Bypass

Some requests should not use an existing cached response.

Examples include:

* Authenticated user requests.
* Account dashboards.
* Shopping cart operations.
* Requests with session cookies.
* Personalized API endpoints.

Use `proxy_cache_bypass` to prevent reading from the cache.

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;

    proxy_cache_bypass $http_authorization;
}
```

This bypasses cache lookup when an Authorization header is present.

### 🖆 Prevent Cache Storage

The `proxy_no_cache` directive prevents a response from being stored in the cache.

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;

    proxy_no_cache $http_authorization;
}
```

### 🖆 Bypass Both Reading and Writing

For protected endpoints, configure both directives:

```nginx
location /account/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache_bypass 1;
    proxy_no_cache 1;
}
```

This ensures the location does not read from or write to the configured proxy cache.

### 🖆 Bypass Cache for Session Cookies

An application may use a session cookie to identify authenticated users.

```nginx
map $http_cookie $skip_cache {
    default 0;
    ~*session 1;
}
```

Use the variable in a location:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;

    proxy_cache_bypass $skip_cache;
    proxy_no_cache $skip_cache;
}
```

The cookie-matching rule must reflect the application's actual cookie names. Do not assume that every cookie represents an authenticated session.

# 🗁 Stale Cache and Background Updates

### 🖆 Serving Stale Responses

A stale response is an expired cached response that may still be useful while Nginx obtains an updated version.

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;
    proxy_cache_valid 200 5m;

    proxy_cache_use_stale
        error
        timeout
        http_500
        http_502
        http_503
        http_504;
}
```

This allows Nginx to serve stale content under specified upstream failure conditions.

It can improve availability during temporary backend problems.

### 🖆 Background Cache Updating

Nginx can serve stale content while updating the cache in the background.

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;
    proxy_cache_valid 200 5m;

    proxy_cache_background_update on;
    proxy_cache_use_stale updating error timeout;
}
```

This is useful when frequently requested content can tolerate a short period of staleness.

### 🖆 Cache Locking

When many clients request the same uncached resource simultaneously, Nginx may otherwise send multiple identical requests to the backend.

The `proxy_cache_lock` directive helps prevent this cache stampede.

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;
    proxy_cache_valid 200 10m;

    proxy_cache_lock on;
    proxy_cache_lock_timeout 5s;
    proxy_cache_lock_age 5s;
}
```

With cache locking enabled, one request can populate the cache while other requests wait for the cached response or follow the configured timeout behavior.

# 🗁 FastCGI Caching

### 🖆 What Is FastCGI Caching?

FastCGI caching stores responses from FastCGI applications, commonly PHP-FPM.

Instead of executing the PHP application for every request, Nginx can return a previously cached response.

Typical architecture:

```text
Client
   |
   v
Nginx
   |
   +---- Cache Hit ----> Cached Response
   |
   +---- Cache Miss ---> PHP-FPM
                              |
                              v
                         Execute PHP
                              |
                              v
                         Return Response
```

### 🖆 Define a FastCGI Cache Zone

Define the cache zone in the `http` context:

```nginx
http {
    fastcgi_cache_path /var/cache/nginx/fastcgi
        levels=1:2
        keys_zone=php_cache:100m
        max_size=5g
        inactive=60m;
}
```

### 🖆 Enable FastCGI Caching

Example PHP location:

```nginx
location ~ \.php$ {
    include fastcgi_params;

    fastcgi_pass unix:/run/php/php-fpm.sock;

    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

    fastcgi_cache php_cache;
    fastcgi_cache_valid 200 10m;

    add_header X-FastCGI-Cache $upstream_cache_status always;
}
```

The PHP-FPM socket path must match the installed PHP-FPM version and configuration.

### 🖆 Exclude Authenticated Requests

Personalized PHP responses should not be shared between users.

```nginx
location ~ \.php$ {
    include fastcgi_params;

    fastcgi_pass unix:/run/php/php-fpm.sock;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

    fastcgi_cache php_cache;

    fastcgi_cache_bypass $http_authorization;
    fastcgi_no_cache $http_authorization;
}
```

For session-based applications, additional cookie-based bypass and storage rules are often necessary.

# 🗁 Cache Invalidation

### 🖆 What Is Cache Invalidation?

Cache invalidation removes or replaces stored data when the original resource changes.

For example, when an administrator updates a product description, the old cached response may no longer be correct.

Common invalidation strategies include:

* Time-based expiration.
* Versioned URLs.
* Content-hashed filenames.
* Cache purge operations.
* Cache-key changes.
* Application-specific cache management.

### 🖆 Time-Based Expiration

The simplest approach is to assign a validity period:

```nginx
proxy_cache_valid 200 5m;
```

After the configured period, Nginx obtains a fresh response when required.

### 🖆 Versioned Resource URLs

Instead of invalidating an existing static resource, publish a new version:

```text
/assets/app.v1.js
/assets/app.v2.js
```

The browser treats them as different resources.

This strategy is particularly effective for frontend assets.

### 🖆 Cache Purging

Nginx Open Source does not provide a built-in general-purpose HTTP cache purge mechanism equivalent to every commercial or third-party cache-purge solution.

Possible approaches include:

* Removing cache files through controlled operational procedures.
* Changing cache keys.
* Using a supported cache-purge module.
* Implementing an application-level invalidation strategy.

Do not expose an unrestricted cache purge endpoint. If a purge mechanism is installed, protect it with authentication and access restrictions.

# 🗁 Microcaching

### 🖆 What Is Microcaching?

Microcaching stores dynamic responses for very short periods, often between one and several seconds.

It can significantly reduce backend load when many users request the same resource simultaneously.

Example:

```nginx
location /api/public/ {
    proxy_pass http://127.0.0.1:3000;

    proxy_cache app_cache;
    proxy_cache_valid 200 2s;

    add_header X-Cache-Status $upstream_cache_status always;
}
```

A two-second cache lifetime can reduce repeated backend processing during traffic spikes.

Microcaching is useful for:

* Public news feeds.
* Product listings.
* Public dashboards.
* Frequently requested read-only API endpoints.

It is unsuitable for responses that must always reflect the latest state or contain user-specific information.

# 🗁 Cache Security and Best Practices

### 🖆 Avoid Caching Sensitive Responses

Do not accidentally cache responses containing:

* Authentication tokens.
* Private account information.
* Personal user data.
* Payment information.
* Session-specific content.
* Confidential API responses.

Use appropriate cache bypass and no-cache rules.

### 🖆 Understand Cache-Key Design

A cache key must distinguish requests that produce different responses.

For example, if an API response varies by language, a cache key that ignores the language may return the wrong content.

Example:

```nginx
proxy_cache_key "$scheme$host$request_uri";
```

For language-dependent responses, consider including a normalized language value in the cache key.

Do not add every request header indiscriminately. Excessive cache-key variation reduces cache efficiency.

### 🖆 Respect Upstream Cache Headers

Applications can send headers such as:

```text
Cache-Control: private
Cache-Control: no-store
Cache-Control: no-cache
Set-Cookie: session=...
Vary: Accept-Language
```

Nginx's proxy cache normally considers relevant upstream cache-control behavior, cookies, and other response metadata.

Avoid using `proxy_ignore_headers` to override these protections without understanding the implications.

### 🖆 Use Appropriate Cache Lifetimes

Different resource types need different policies.

| Resource | Example Cache Policy |
|---|---|
| Content-hashed JavaScript | 1 year, immutable |
| Content-hashed CSS | 1 year, immutable |
| Public images | Several days or weeks |
| Public API responses | Seconds to minutes |
| HTML entry points | Revalidate or short lifetime |
| Authenticated responses | Private or no-store |
| Session-specific responses | Bypass shared caching |

### 🖆 Monitor Cache Performance

Monitor:

* Cache hit ratio.
* Cache miss ratio.
* Backend request volume.
* Cache storage usage.
* Response latency.
* Cache expiration frequency.
* Upstream errors.
* Cache bypass frequency.

A high cache hit ratio is not automatically a sign of correctness. Cached content must also be fresh, correctly scoped, and safe to share.

# 🗁 Complete Reverse Proxy Cache Configuration

### 🖆 Production-Oriented Example

The following configuration demonstrates a public application endpoint with proxy caching and cache bypass for authenticated requests.

```nginx
http {
    proxy_cache_path /var/cache/nginx/app
        levels=1:2
        keys_zone=app_cache:100m
        max_size=10g
        inactive=60m
        use_temp_path=off;

    map $http_authorization $skip_authorized_cache {
        default 1;
        "" 0;
    }

    server {
        listen 80;
        server_name example.com;

        location /api/public/ {
            proxy_pass http://127.0.0.1:3000;

            proxy_cache app_cache;
            proxy_cache_key "$scheme$request_method$host$request_uri";

            proxy_cache_valid 200 5m;
            proxy_cache_valid 404 30s;

            proxy_cache_bypass $skip_authorized_cache;
            proxy_no_cache $skip_authorized_cache;

            proxy_cache_lock on;

            proxy_cache_use_stale
                error
                timeout
                http_500
                http_502
                http_503
                http_504;

            add_header X-Cache-Status $upstream_cache_status always;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /api/private/ {
            proxy_pass http://127.0.0.1:3000;

            proxy_cache_bypass 1;
            proxy_no_cache 1;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

This example assumes that the backend correctly distinguishes public and private endpoints. The authorization bypass rule is only one part of a complete cache-safety strategy; applications that use cookies or other identity mechanisms need corresponding rules.

# 🗁 Testing and Troubleshooting

### 🖆 Validate Configuration

Check Nginx configuration syntax:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

### 🖆 Test Cache Behavior

Send the same request multiple times:

```bash
curl -I http://example.com/api/public/products
```

Inspect the response:

```text
X-Cache-Status: MISS
```

Send it again:

```bash
curl -I http://example.com/api/public/products
```

A subsequent response may show:

```text
X-Cache-Status: HIT
```

Actual results depend on the response status, upstream headers, cache key, and configured cache rules.

### 🖆 Inspect Cache Storage

Check the cache directory:

```bash
sudo du -sh /var/cache/nginx
```

Inspect its contents:

```bash
sudo find /var/cache/nginx -type f | head
```

Check filesystem capacity:

```bash
df -h
```

### 🖆 Common Caching Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Cache always shows MISS | Response is not cacheable or cache key changes | Inspect upstream headers and cache key |
| Cache does not store responses | `proxy_no_cache` or upstream restrictions | Review cache eligibility rules |
| Users receive incorrect content | Cache key ignores response variation | Include relevant request dimensions |
| Old content remains visible | Cache validity is too long | Adjust expiration or invalidation strategy |
| Cache directory is inaccessible | Incorrect filesystem permissions | Correct directory ownership and permissions |
| Backend receives duplicate requests | Cache stampede | Enable `proxy_cache_lock` |
| Private data is exposed | Personalized response stored in shared cache | Bypass and disable caching for private endpoints |
| Cache storage grows unexpectedly | Large cache or insufficient eviction planning | Configure `max_size` and monitor storage |

# 🗁 Practical Exercises

### 🖆 Exercise: Configure Browser Caching

1. Create a static website with CSS, JavaScript, and image files.
2. Configure `expires` for static assets.
3. Add a Cache-Control header.
4. Inspect response headers using `curl -I`.
5. Verify browser caching behavior.

### 🖆 Exercise: Configure Reverse Proxy Caching

1. Run a backend application on port 3000.
2. Define a proxy cache zone.
3. Configure an Nginx reverse proxy.
4. Enable caching for successful responses.
5. Send repeated requests.
6. Inspect the `X-Cache-Status` header.

### 🖆 Exercise: Implement Cache Bypass

1. Create a public API endpoint.
2. Create a private API endpoint.
3. Enable caching for public responses.
4. Disable caching for private responses.
5. Test requests with and without an Authorization header.

### 🖆 Exercise: Implement Microcaching

1. Configure a public API endpoint.
2. Set a short cache lifetime of two seconds.
3. Send several requests in quick succession.
4. Observe cache hits and misses.
5. Compare backend request volume before and after caching.

### 🖆 Exercise: Monitor Cache Performance

1. Configure a custom access log format.
2. Include `$upstream_cache_status`.
3. Generate repeated requests.
4. Analyze cache hits, misses, and bypasses.
5. Evaluate whether the cache policy is appropriate.

# 🗁 Key Takeaways

* Caching stores reusable responses to improve performance.
* Browser caching is controlled through HTTP response headers.
* Proxy caching stores responses from upstream application servers.
* FastCGI caching stores responses from FastCGI applications.
* `proxy_cache_path` defines cache storage and metadata configuration.
* `proxy_cache` enables a configured cache zone.
* `proxy_cache_valid` controls response validity periods.
* `proxy_cache_bypass` prevents cache lookup.
* `proxy_no_cache` prevents response storage.
* `$upstream_cache_status` helps monitor cache behavior.
* Stale caching and background updates can improve availability.
* Cache locking helps reduce duplicate upstream requests.
* Cache keys must account for relevant response variation.
* Private and personalized content must not leak through shared caches.
* Cache policies should balance performance, freshness, and security.
