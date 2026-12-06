# Deploy a Static Website

A static website consists of files that can be served directly to visitors without executing application code on the web server. Typical static assets include HTML, CSS, JavaScript, images, fonts, and downloadable documents.

Static websites are commonly built using plain HTML and CSS, frontend frameworks such as React and Vue, or static site generators such as Astro, Hugo, and Eleventy.

This guide explains how to build, deploy, configure, secure, and maintain a static website on an Ubuntu server using Nginx. It also covers production build workflows, DNS, HTTPS, caching, automated deployment, rollback, and troubleshooting.

# 🗁 Objectives

By completing this guide, you will know how to:

* Understand static website deployment architecture.
* Prepare a Linux server.
* Build a production-ready static website.
* Configure Nginx to serve static files.
* Deploy files using SSH and `rsync`.
* Configure domain DNS.
* Enable HTTPS with Let's Encrypt.
* Configure caching and compression.
* Handle client-side routing for single-page applications.
* Automate deployment with CI/CD.
* Perform atomic releases and rollback.
* Monitor and troubleshoot a deployed website.

# 🗁 Static Website Architecture

A typical static website deployment works as follows:

```mermaid
flowchart TD
    DEV[Developer] --> BUILD[Build Process]
    BUILD --> ART[Static Build Output]
    ART --> DEP[Deployment Process]
    DEP --> SERVER[Web Server]
    USER[Website Visitor] --> DNS[Domain DNS]
    DNS --> CDN[Optional CDN]
    CDN --> SERVER
    SERVER --> HTML[HTML Files]
    SERVER --> CSS[CSS and JavaScript]
    SERVER --> IMG[Images and Fonts]
```

The build process generates static files. The deployment process transfers those files to a web server. Nginx then responds to browser requests by serving the requested files.

A static website does not require a Node.js or Python application process running in production unless the website also depends on a separate backend API.

# 🗁 Deployment Options

Static websites can be hosted using several approaches.

| Hosting option | Typical use case |
|---|---|
| Nginx on Ubuntu | Self-managed VPS or dedicated server |
| Apache HTTP Server | Traditional Linux web hosting |
| GitHub Pages | Static sites hosted from Git repositories |
| Cloudflare Pages | Static sites with CDN distribution |
| Netlify | Static websites and frontend deployment workflows |
| Vercel | Frontend applications and static output |
| Amazon S3 with CloudFront | Object storage with global CDN |
| Azure Static Web Apps | Static frontend applications |
| Google Cloud Storage | Static assets and website hosting |

This guide focuses on Nginx on Ubuntu because it provides direct control over the server, web configuration, TLS, and deployment process.

# 🗁 Prerequisites

You need:

* An Ubuntu Linux server.
* SSH access to the server.
* A domain name, if the website will be publicly accessible.
* A static website or frontend project.
* A production build process that generates static files.
* Basic knowledge of Linux commands, DNS, and web servers.

Example deployment values:

| Setting | Example |
|---|---|
| Server OS | Ubuntu 24.04 LTS |
| Domain | `example.com` |
| Alternative domain | `www.example.com` |
| Server IP | `203.0.113.10` |
| Web server | Nginx |
| Deployment user | `deploy` |
| Deployment directory | `/var/www/example.com` |
| Build output | `dist/` |
| Release directory | `/var/www/example.com/releases/` |

Replace these values with your actual server, domain, and project configuration.

# 🗁 Prepare the Static Website

A basic static website might have this structure:

```text
my-website/
├── index.html
├── about.html
├── contact.html
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── main.js
│   └── images/
│       └── logo.png
└── favicon.ico
```

The browser requests `index.html` and then loads the associated stylesheets, JavaScript files, images, and fonts.

For a plain HTML website, the project directory can be deployed directly.

For a frontend framework, generate the production build first.

# 🗁 Build a Plain HTML Website

Create a project directory:

```bash
mkdir my-website
cd my-website
```

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="A simple static website.">
    <title>My Static Website</title>
    <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
    <header>
        <h1>Welcome to My Website</h1>
        <nav>
            <a href="/">Home</a>
            <a href="/about.html">About</a>
        </nav>
    </header>

    <main>
        <h2>Static Website Deployment</h2>
        <p>This website is served directly by Nginx.</p>
    </main>

    <script src="/assets/js/main.js" defer></script>
</body>
</html>
```

Create the CSS directory:

```bash
mkdir -p assets/css assets/js
```

Create `assets/css/style.css`:

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 2rem;
    font-family: Arial, sans-serif;
    line-height: 1.6;
    color: #222;
    background: #f5f5f5;
}

header,
main {
    max-width: 900px;
    margin: 0 auto;
}

nav {
    display: flex;
    gap: 1rem;
}

a {
    color: #0759b8;
}
```

Create `assets/js/main.js`:

```javascript
console.log("Static website loaded.");
```

The website can now be deployed without a frontend build step.

# 🗁 Build a React or Vite Website

For a React application created with Vite, the production build normally generates a `dist/` directory.

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Create the production build:

```bash
npm run build
```

Inspect the output:

```bash
ls -lah dist/
```

The output might look like:

```text
dist/
├── index.html
├── assets/
│   ├── index-a1b2c3.js
│   └── index-d4e5f6.css
└── vite.svg
```

Preview the production build locally:

```bash
npm run preview
```

The preview server is intended for local verification, not as a replacement for a production web server.

Deploy the contents of `dist/`, not the entire development project.

# 🗁 Configure the Build Base Path

A static frontend can be deployed at a domain root or under a subdirectory.

For a website served from:

```text
https://example.com/
```

the default root base path is generally appropriate.

For a website served from:

```text
https://example.com/portal/
```

the build configuration must generate asset URLs that include `/portal/`.

For Vite, configure the base path in `vite.config.js`:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/portal/"
});
```

Build again:

```bash
npm run build
```

If the base path is incorrect, the HTML may load while CSS and JavaScript assets return 404 errors.

# 🗁 Build a Next.js Static Export

Next.js can generate static HTML and assets when the application is compatible with static export.

Configure `next.config.js`:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "export"
};

module.exports = nextConfig;
```

Build the application:

```bash
npm run build
```

The static output is generated in the `out/` directory.

Example:

```text
out/
├── index.html
├── about.html
├── 404.html
└── _next/
    └── static/
```

Deploy the contents of `out/`.

Static export has limitations. Features requiring a running Next.js server, such as server-side rendering, runtime API routes, and certain dynamic server capabilities, are not available as part of a plain static export. Review the framework's static export documentation before selecting this deployment model.

# 🗁 Build with Other Static Site Generators

Many static site generators produce a directory of deployable files.

| Tool | Typical build command | Common output |
|---|---|---|
| Vite | `npm run build` | `dist/` |
| Astro | `npm run build` | `dist/` |
| Hugo | `hugo` | `public/` |
| Eleventy | `npx @11ty/eleventy` | `_site/` |
| Next.js static export | `npm run build` | `out/` |

Always check the framework configuration and build output. Do not assume every project uses `dist/`.

# 🗁 Test the Production Build Locally

Before deploying, inspect the generated files:

```bash
find dist -maxdepth 3 -type f
```

Check the main HTML file:

```bash
test -f dist/index.html && echo "Build output exists"
```

Search for incorrect local development URLs:

```bash
grep -R "localhost:5173" dist/ || true
```

Check that referenced assets exist.

For a Vite project, you can preview the build:

```bash
npm run preview -- --host 127.0.0.1
```

Open the preview URL in a browser and verify:

* The homepage renders correctly.
* CSS and JavaScript load successfully.
* Images and fonts are available.
* Navigation works.
* Forms behave as expected.
* There are no unexpected browser console errors.
* API requests use the correct production backend URL.

A successful build does not automatically mean the website is ready for production.

# 🗁 Prepare the Ubuntu Server

Connect to the server:

```bash
ssh deploy@203.0.113.10
```

Update the package index:

```bash
sudo apt update
```

Upgrade installed packages:

```bash
sudo apt upgrade -y
```

Install basic utilities:

```bash
sudo apt install -y \
  curl \
  rsync \
  git \
  ufw
```

Check the operating system:

```bash
cat /etc/os-release
```

Check available disk space:

```bash
df -h
```

# 🗁 Install Nginx

Install Nginx:

```bash
sudo apt install -y nginx
```

Enable and start the service:

```bash
sudo systemctl enable --now nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Check the installed version:

```bash
nginx -v
```

Test the server locally:

```bash
curl -I http://localhost
```

If the server is reachable from your browser, opening its public IP address should display the default Nginx page.

# 🗁 Configure the Firewall

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

Check the firewall:

```bash
sudo ufw status verbose
```

If your hosting provider has a separate cloud firewall or security group, allow the required ports there as well.

# 🗁 Configure DNS

Your domain must resolve to the public IP address of the server.

At your DNS provider, configure records similar to these:

| Type | Name | Value |
|---|---|---|
| A | `@` | `203.0.113.10` |
| A | `www` | `203.0.113.10` |

Alternatively, configure `www` as a CNAME pointing to the root domain if supported by your DNS provider.

Verify the DNS records:

```bash
dig example.com
```

Check the `www` record:

```bash
dig www.example.com
```

Check the address records:

```bash
dig +short example.com
dig +short www.example.com
```

DNS propagation depends on TTL values, resolver caches, and provider behavior.

Do not request a publicly trusted TLS certificate until the domain resolves correctly and the required validation method can reach the server.

# 🗁 Create the Website Directory

Create the document root:

```bash
sudo mkdir -p /var/www/example.com
```

Set ownership:

```bash
sudo chown -R deploy:www-data /var/www/example.com
```

Set directory permissions:

```bash
sudo find /var/www/example.com -type d -exec chmod 755 {} \;
```

Set file permissions:

```bash
sudo find /var/www/example.com -type f -exec chmod 644 {} \;
```

The Nginx worker process must have permission to read the website files and traverse their parent directories.

Avoid making the document root writable by every system user.

# 🗁 Upload the Static Website

From your local development machine, copy the build output to the server:

```bash
rsync -avz --delete \
  dist/ \
  deploy@203.0.113.10:/var/www/example.com/
```

Replace `dist/` with the actual build output directory.

The trailing slash on `dist/` means that its contents are copied into the destination directory.

The `--delete` option removes destination files that no longer exist in the source. Use it carefully because it can delete files stored in the target directory.

For an initial deployment, inspect the destination and confirm that it contains no unrelated files before using `--delete`.

Verify the uploaded files:

```bash
ssh deploy@203.0.113.10 \
  "find /var/www/example.com -maxdepth 2 -type f"
```

# 🗁 Configure an Nginx Server Block

Create a site configuration:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location = /404.html {
        internal;
    }

    error_page 404 /404.html;

    location ~* \.(css|js|jpg|jpeg|png|gif|svg|ico|webp|woff|woff2)$ {
        expires 7d;
        add_header Cache-Control "public";
        try_files $uri =404;
    }
}
```

This configuration:

* Defines the domain names served by the website.
* Sets the website document root.
* Uses `index.html` as the default document.
* Serves existing files and directories.
* Returns a 404 response for missing resources.
* Applies a basic cache policy to static assets.

For a production website, use a more deliberate cache policy, especially when the build system generates content-hashed filenames.

# 🗁 Enable the Nginx Site

Create a symbolic link:

```bash
sudo ln -s \
  /etc/nginx/sites-available/example.com \
  /etc/nginx/sites-enabled/example.com
```

Remove the default site if it is not required:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Validate the configuration:

```bash
sudo nginx -t
```

If the configuration test succeeds, reload Nginx:

```bash
sudo systemctl reload nginx
```

Check the service:

```bash
sudo systemctl status nginx
```

Test the website locally:

```bash
curl -I -H "Host: example.com" http://127.0.0.1
```

Test the public domain:

```bash
curl -I http://example.com
```

# 🗁 Configure Single-Page Application Routing

React, Vue, and other single-page applications often use client-side routing.

A browser may request a route such as:

```text
https://example.com/dashboard
```

The web server may interpret `/dashboard` as a physical file or directory. If it does not exist, Nginx returns a 404 response even though the frontend router knows how to display the page.

For an SPA, use a fallback to `index.html`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Now, unknown paths are served through the frontend application, which can resolve the route.

However, avoid using this fallback indiscriminately for all files. Missing JavaScript, CSS, images, and other assets should return 404 responses rather than the application's HTML document.

A more controlled configuration separates known asset paths:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    root /var/www/example.com;
    index index.html;

    location /assets/ {
        try_files $uri =404;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

This example assumes the build system places content-hashed assets under `/assets/`.

# 🗁 Configure a Custom 404 Page

Create a custom `404.html` in the website build output.

Example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Not Found</title>
</head>
<body>
    <main>
        <h1>404 - Page Not Found</h1>
        <p>The requested page could not be found.</p>
        <a href="/">Return to homepage</a>
    </main>
</body>
</html>
```

Configure Nginx:

```nginx
error_page 404 /404.html;

location = /404.html {
    internal;
}
```

The `internal` directive prevents direct external requests to that location while allowing Nginx to use it for error handling.

For a static multi-page site, a missing URL should return an actual HTTP 404 status rather than silently returning the homepage.

For an SPA, client-side routing may render a not-found page after the server fallback. If search engines or clients require a true HTTP 404 status for unknown routes, use prerendered routes or a server-side routing solution that can return the appropriate status.

# 🗁 Configure Compression

Compression reduces the amount of data transferred to browsers.

Nginx supports Gzip compression.

Open the Nginx configuration:

```bash
sudo nano /etc/nginx/nginx.conf
```

Inside the `http` block, configure:

```nginx
gzip on;
gzip_vary on;
gzip_proxied any;
gzip_comp_level 5;
gzip_min_length 1024;

gzip_types
    text/plain
    text/css
    text/xml
    application/json
    application/javascript
    application/xml
    application/rss+xml
    image/svg+xml;
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Test compression:

```bash
curl -I \
  -H "Accept-Encoding: gzip" \
  https://example.com/
```

Check for a response header such as:

```text
Content-Encoding: gzip
```

Compression is especially useful for HTML, CSS, JavaScript, JSON, and SVG files.

Avoid compressing already compressed image formats unnecessarily.

# 🗁 Configure Browser Caching

Browser caching reduces repeated downloads and improves page load performance.

Static build systems often generate content-hashed filenames such as:

```text
assets/index-a1b2c3.js
assets/index-d4e5f6.css
```

Because the filename changes when the content changes, these files can be cached for a long time.

A typical Nginx configuration:

```nginx
location /assets/ {
    try_files $uri =404;

    expires 1y;

    add_header Cache-Control "public, max-age=31536000, immutable";
}
```

For HTML documents, use a shorter caching policy:

```nginx
location = /index.html {
    add_header Cache-Control "no-cache";
}
```

This allows the browser to revalidate the HTML document and discover updated asset references.

Do not apply long-lived immutable caching to filenames that are reused for changing content.

A good strategy is:

| Resource | Suggested policy |
|---|---|
| Hashed JavaScript | Long-lived immutable |
| Hashed CSS | Long-lived immutable |
| HTML documents | Revalidate frequently |
| Unhashed images | Short or moderate cache |
| Fonts with versioned names | Long-lived immutable |
| API responses | Application-specific |

# 🗁 Configure HTTPS with Let's Encrypt

Install Certbot and its Nginx integration:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Make sure the domain points to the server and that HTTP traffic can reach it.

Request a certificate:

```bash
sudo certbot --nginx \
  -d example.com \
  -d www.example.com
```

Follow the prompts to complete certificate issuance.

Verify HTTPS:

```bash
curl -I https://example.com
```

Check certificate details:

```bash
sudo certbot certificates
```

Test automatic renewal:

```bash
sudo certbot renew --dry-run
```

Check the renewal timer:

```bash
systemctl list-timers | grep certbot
```

Certbot can configure Nginx to redirect HTTP traffic to HTTPS.

Verify that both the root domain and the `www` domain work correctly after certificate installation.

# 🗁 Configure Security Headers

Security headers help browsers apply additional protections.

Inside the HTTPS server block, consider:

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header X-Frame-Options "SAMEORIGIN" always;
```

A Content Security Policy can further restrict which resources the browser is allowed to load:

```nginx
add_header Content-Security-Policy "default-src 'self'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'; script-src 'self'; font-src 'self' data:; connect-src 'self' https://api.example.com; object-src 'none'; base-uri 'self'; frame-ancestors 'self'" always;
```

Adapt the policy to the application's actual requirements.

A strict Content Security Policy can break applications that depend on inline scripts, external fonts, third-party analytics, payment gateways, or external APIs. Test it before enabling it in production.

Only enable `Strict-Transport-Security` after HTTPS is working correctly across the relevant domain and subdomains. HSTS can make browsers enforce HTTPS for the configured period.

# 🗁 Configure a Production Nginx Server Block

A consolidated example for a static single-page application:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    return 301 https://example.com$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    return 301 https://example.com$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name example.com;

    root /var/www/example.com;
    index index.html;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header X-Frame-Options "SAMEORIGIN" always;

    location = /index.html {
        add_header Cache-Control "no-cache";
        try_files $uri =404;
    }

    location /assets/ {
        try_files $uri =404;
        expires 1y;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

This configuration is an example for an SPA using hashed assets in `/assets/`. Adjust it for multi-page websites, asset directories, and application requirements.

Certbot may generate or modify parts of the HTTPS configuration. Review the resulting configuration rather than blindly replacing it.

Validate and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

# 🗁 Deploy Using Versioned Release Directories

A direct deployment into the live document root can expose partially uploaded files.

A safer approach is to deploy each build into a separate release directory and then switch a symbolic link.

Example directory structure:

```text
/var/www/example.com/
├── current -> releases/20261205-120000/
├── releases/
│   ├── 20261204-090000/
│   └── 20261205-120000/
└── shared/
```

Create the directories:

```bash
sudo mkdir -p \
  /var/www/example.com/releases \
  /var/www/example.com/shared
```

Set ownership:

```bash
sudo chown -R deploy:www-data /var/www/example.com
```

Create a release identifier on the deployment machine:

```bash
RELEASE_ID="$(date +%Y%m%d-%H%M%S)"
```

Create the release directory on the server:

```bash
ssh deploy@203.0.113.10 \
  "mkdir -p /var/www/example.com/releases/$RELEASE_ID"
```

Upload the build output:

```bash
rsync -avz --delete \
  dist/ \
  "deploy@203.0.113.10:/var/www/example.com/releases/$RELEASE_ID/"
```

After verifying the uploaded files, activate the release:

```bash
ssh deploy@203.0.113.10 \
  "ln -sfn /var/www/example.com/releases/$RELEASE_ID /var/www/example.com/current"
```

Configure Nginx to use the symbolic link:

```nginx
root /var/www/example.com/current;
```

Validate and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

When using a symbolic link as the document root, ensure that the Nginx worker process can traverse the parent directories and read the target files.

The link switch is effectively atomic on the same filesystem when performed with a suitable replacement operation. It does not guarantee that every browser request will use the same release during the transition, but it avoids exposing an incomplete upload as the live website.

# 🗁 Automate Deployment with a Shell Script

A shell script can standardize the deployment process.

Create `deploy-static.sh` on your local machine:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

PROJECT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

BUILD_DIR="${PROJECT_DIR}/dist"
SERVER="deploy@203.0.113.10"
WEB_ROOT="/var/www/example.com"
RELEASE_ID="$(date +%Y%m%d-%H%M%S)"
RELEASE_DIR="${WEB_ROOT}/releases/${RELEASE_ID}"

if [ ! -f "${BUILD_DIR}/index.html" ]; then
    echo "Build output not found: ${BUILD_DIR}/index.html"
    exit 1
fi

echo "Creating production build..."
cd "$PROJECT_DIR"
npm run build

if [ ! -f "${BUILD_DIR}/index.html" ]; then
    echo "Build failed: index.html is missing."
    exit 1
fi

echo "Creating release directory..."
ssh "$SERVER" "mkdir -p '$RELEASE_DIR'"

echo "Uploading static files..."
rsync -avz --delete \
    "${BUILD_DIR}/" \
    "${SERVER}:${RELEASE_DIR}/"

echo "Activating release..."
ssh "$SERVER" "
    test -f '$RELEASE_DIR/index.html' &&
    ln -sfn '$RELEASE_DIR' '${WEB_ROOT}/current'
"

echo "Deployment completed: ${RELEASE_ID}"
```

Make it executable:

```bash
chmod +x deploy-static.sh
```

Run it:

```bash
./deploy-static.sh
```

This example assumes the local project uses `dist/` and that the deployment account has permission to create release directories and update the `current` link.

For production, add:

* A deployment lock.
* A release verification step.
* HTTP smoke tests.
* Retention of a defined number of previous releases.
* Rollback automation.
* Notifications and deployment logs.

# 🗁 Roll Back a Static Website

Versioned release directories make rollback straightforward.

List available releases:

```bash
ls -lah /var/www/example.com/releases/
```

Suppose the previous release is:

```text
/var/www/example.com/releases/20261204-090000/
```

Switch the `current` link:

```bash
sudo ln -sfn \
  /var/www/example.com/releases/20261204-090000 \
  /var/www/example.com/current
```

Validate Nginx:

```bash
sudo nginx -t
```

Reload if the configuration has changed:

```bash
sudo systemctl reload nginx
```

Test the website:

```bash
curl -I https://example.com
```

A document-root symlink change does not normally require an Nginx reload because Nginx resolves the path when serving requests. Reloading is useful if you also changed the Nginx configuration.

Keep previous releases for a defined retention period. Do not delete the active release.

# 🗁 Automate Deployment with GitHub Actions

A CI/CD pipeline can build the website and deploy the generated output over SSH.

Create the workflow:

```text
.github/workflows/deploy.yml
```

Example workflow:

```yaml
name: Deploy Static Website

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build website
        run: npm run build

      - name: Configure SSH
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}
          DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh

          printf '%s\n' "$DEPLOY_KEY" > ~/.ssh/deploy_key
          chmod 600 ~/.ssh/deploy_key

          ssh-keyscan -H "$DEPLOY_HOST" >> ~/.ssh/known_hosts

      - name: Deploy website
        env:
          DEPLOY_HOST: ${{ secrets.DEPLOY_HOST }}
          DEPLOY_USER: ${{ secrets.DEPLOY_USER }}
        run: |
          rsync -avz --delete \
            -e "ssh -i ~/.ssh/deploy_key" \
            dist/ \
            "${DEPLOY_USER}@${DEPLOY_HOST}:/var/www/example.com/"
```

Configure these GitHub repository secrets:

| Secret | Purpose |
|---|---|
| `DEPLOY_KEY` | Private SSH deployment key |
| `DEPLOY_HOST` | Server hostname or IP |
| `DEPLOY_USER` | Deployment username |

This basic workflow deploys directly into the document root. For production, prefer a versioned release directory and an activation step similar to the previous sections.

Important security practices:

* Use a dedicated deployment account.
* Restrict the SSH key to the deployment task where practical.
* Verify the server host key rather than blindly trusting an unverified key.
* Keep secrets out of workflow output.
* Pin third-party GitHub Actions to reviewed commit SHAs for stronger supply-chain control.
* Restrict deployment permissions to trusted branches and environments.
* Add tests and build verification before deployment.

# 🗁 Configure a CDN

A Content Delivery Network distributes static assets across geographically distributed edge locations.

Typical CDN benefits include:

* Lower latency for visitors far from the origin server.
* Reduced load on the origin.
* Edge caching of static assets.
* TLS termination at the CDN edge.
* Traffic filtering and additional security controls.

A typical architecture:

```mermaid
flowchart TD
    U[Website Visitors] --> EDGE[CDN Edge Network]
    EDGE -->|Cache Hit| RESP[Cached Static Content]
    EDGE -->|Cache Miss| ORIGIN[Nginx Origin Server]
    ORIGIN --> FILES[Website Files]
    FILES --> EDGE
    EDGE --> RESP
```

When using a CDN:

* Configure the origin hostname correctly.
* Use HTTPS between visitors and the CDN.
* Prefer HTTPS between the CDN and origin.
* Configure cache policies for HTML and hashed assets separately.
* Purge or invalidate cached HTML after deployments when required.
* Restrict origin access where supported.
* Preserve correct host and forwarding headers when needed.

A CDN does not replace origin-server security, backups, or deployment controls.

# 🗁 Configure a Static Website on Object Storage

For a website that does not require a traditional server, object storage with a CDN can be an alternative.

A typical deployment process is:

```mermaid
flowchart TD
    DEV[Developer] --> BUILD[Build Static Website]
    BUILD --> FILES[HTML CSS JS Assets]
    FILES --> STORAGE[Object Storage Bucket]
    STORAGE --> CDN[CDN]
    USER[Website Visitor] --> CDN
    CDN --> STORAGE
```

Common examples include:

* Amazon S3 with CloudFront.
* Google Cloud Storage with Cloud CDN.
* Azure Storage Static Website hosting.
* Cloudflare Pages.

The general process is:

* Build the static website.
* Create an object storage bucket or static hosting resource.
* Upload the build output.
* Configure the default index document.
* Configure error handling for SPA routing if needed.
* Connect a CDN.
* Configure the domain and TLS.
* Apply appropriate cache-control metadata.
* Restrict administrative access to the storage resource.

The exact commands and access policies depend on the cloud provider.

# 🗁 Verify the Deployment

Check the HTTP response:

```bash
curl -I https://example.com
```

Check the homepage content:

```bash
curl -fsS https://example.com/ | head
```

Check a static asset:

```bash
curl -I https://example.com/assets/index-a1b2c3.js
```

Check the TLS certificate:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Check DNS resolution:

```bash
dig +short example.com
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

Check Nginx access logs:

```bash
sudo tail -n 100 /var/log/nginx/access.log
```

Check Nginx error logs:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Verify the website in a browser:

* Homepage loads correctly.
* Internal navigation works.
* Deep links work after refreshing the page.
* CSS, JavaScript, fonts, and images load.
* HTTPS is valid.
* HTTP redirects to HTTPS if configured.
* The root and `www` domains behave as intended.
* Browser console has no unexpected errors.
* No unintended source maps or development files are exposed.

# 🗁 Troubleshoot Common Problems

### 🖆 Nginx Returns 403 Forbidden

Check directory permissions:

```bash
namei -l /var/www/example.com
```

Check ownership:

```bash
ls -lah /var/www/example.com
```

Verify that Nginx can read the website files and traverse the parent directories.

Also confirm that the document root contains an index file or that directory listing behavior is configured as intended.

### 🖆 Nginx Returns 404 Not Found

Check the document root:

```bash
sudo nginx -T | grep -n "root "
```

Verify the file exists:

```bash
ls -lah /var/www/example.com/index.html
```

Check the requested URL and the configured `try_files` directive.

For SPA routes, ensure that the Nginx fallback points to `index.html`.

### 🖆 CSS or JavaScript Files Return 404

Check the generated HTML for asset paths.

Inspect the build directory:

```bash
find dist -maxdepth 3 -type f
```

Common causes:

* Incorrect frontend base path.
* Incorrect Nginx document root.
* Build output copied into the wrong directory.
* Asset paths reference a different deployment prefix.
* Nginx location rules do not match the build output.

For Vite applications, review the `base` option in `vite.config.js`.

### 🖆 React Router Refresh Returns 404

Configure the SPA fallback:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Validate and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Make sure static asset paths are handled separately so missing assets do not return the HTML application shell.

### 🖆 Website Shows an Old Version

Possible causes:

* Browser cache.
* CDN cache.
* Reverse proxy cache.
* HTML cached for too long.
* Deployment uploaded to the wrong directory.

Check response headers:

```bash
curl -I https://example.com
```

Use appropriate cache-control headers and invalidate CDN caches when necessary.

### 🖆 HTTPS Certificate Cannot Be Issued

Check DNS:

```bash
dig +short example.com
```

Check HTTP reachability:

```bash
curl -I http://example.com
```

Verify that:

* DNS points to the correct server.
* Port 80 is reachable for HTTP-01 validation.
* Nginx is running.
* The domain is configured in the correct server block.
* No proxy or firewall rule blocks certificate validation.

Review Certbot logs:

```bash
sudo tail -n 100 /var/log/letsencrypt/letsencrypt.log
```

### 🖆 Nginx Configuration Test Fails

Run:

```bash
sudo nginx -t
```

Inspect the reported file and line number.

Common problems include:

* Missing semicolons.
* Incorrect braces.
* Duplicate or conflicting server names.
* Invalid certificate paths.
* Incorrect directive placement.

Do not reload Nginx until the configuration test succeeds.

### 🖆 Website Deployment Fails

Check SSH connectivity:

```bash
ssh deploy@203.0.113.10
```

Check remote directory permissions:

```bash
ls -ld /var/www/example.com
```

Check local build output:

```bash
test -f dist/index.html
```

Run `rsync` with verbose output:

```bash
rsync -avz --itemize-changes dist/ \
  deploy@203.0.113.10:/var/www/example.com/
```

Verify that the deployment account has the required write permissions.

# 🗁 Performance Optimization

Static websites can be highly efficient when their assets and delivery configuration are optimized.

Recommended practices:

* Minify JavaScript and CSS during the build.
* Compress text-based responses.
* Use content-hashed asset filenames.
* Cache immutable assets for long periods.
* Revalidate HTML documents.
* Optimize images and use modern formats such as WebP or AVIF where appropriate.
* Use responsive image sizes.
* Load noncritical images lazily.
* Minimize unnecessary third-party scripts.
* Use a CDN when geographically distributed delivery is important.
* Monitor page performance using browser developer tools and performance testing services.

Avoid adding aggressive caching without considering how new releases invalidate old resources.

# 🗁 Production Security Best Practices

**Server security**

* Keep Ubuntu and Nginx updated.
* Restrict SSH access.
* Use SSH keys.
* Enable firewall rules for required services only.
* Restrict write access to the web root.
* Avoid running deployment commands as root unnecessarily.

**Website security**

* Use HTTPS.
* Configure appropriate security headers.
* Apply a suitable Content Security Policy.
* Avoid publishing `.env`, credentials, private keys, or build secrets.
* Avoid exposing development configuration and unnecessary source maps.
* Validate third-party scripts and external dependencies.

**Deployment security**

* Use a dedicated deployment account.
* Use restricted SSH credentials.
* Protect CI/CD secrets.
* Deploy only from trusted branches.
* Keep versioned releases.
* Verify deployment output.
* Maintain a rollback procedure.

**Operational security**

* Monitor Nginx logs.
* Monitor certificate expiration.
* Maintain backups of configuration and required content.
* Test restoration and rollback.
* Track deployment versions.
* Review access and error logs regularly.

# 🗁 Clean Up Old Releases

Versioned releases consume disk space over time.

List releases:

```bash
ls -lah /var/www/example.com/releases/
```

Identify the active release:

```bash
readlink -f /var/www/example.com/current
```

Remove only releases that are no longer needed.

For example, after confirming that the active and rollback releases are retained:

```bash
sudo rm -rf /var/www/example.com/releases/OLD_RELEASE_ID
```

Never delete the active release or the only known-good rollback release.

A production cleanup script should explicitly protect the active release and retain a defined number of recent releases.

# 🗁 Useful Nginx and Deployment Commands

| Task | Command |
|---|---|
| Check Nginx version | `nginx -v` |
| Test Nginx configuration | `sudo nginx -t` |
| Reload Nginx | `sudo systemctl reload nginx` |
| Restart Nginx | `sudo systemctl restart nginx` |
| Check Nginx status | `sudo systemctl status nginx` |
| View Nginx access log | `sudo tail -f /var/log/nginx/access.log` |
| View Nginx error log | `sudo tail -f /var/log/nginx/error.log` |
| Inspect full Nginx configuration | `sudo nginx -T` |
| Check DNS | `dig example.com` |
| Check HTTP response | `curl -I https://example.com` |
| Upload files | `rsync -avz dist/ user@host:/path/` |
| List website files | `find /var/www/example.com -type f` |
| Check disk usage | `df -h` |
| Check directory size | `du -sh /var/www/example.com` |
| Check certificate | `sudo certbot certificates` |
| Test certificate renewal | `sudo certbot renew --dry-run` |

# 🗁 Deployment Checklist

Use this checklist before and after deploying a static website.

* [ ] Website source code is ready.
* [ ] Production dependencies are installed.
* [ ] Production build completes successfully.
* [ ] Build output directory is verified.
* [ ] Local production preview works.
* [ ] Server is updated and accessible.
* [ ] Nginx is installed and running.
* [ ] Firewall allows required traffic.
* [ ] Domain DNS points to the correct server.
* [ ] Website directory permissions are correct.
* [ ] Static files are uploaded successfully.
* [ ] Nginx server block is configured.
* [ ] SPA routing is configured if required.
* [ ] Custom 404 handling is configured.
* [ ] Compression is enabled where appropriate.
* [ ] Cache-control policies are configured.
* [ ] HTTPS certificate is installed.
* [ ] HTTP redirects to HTTPS if required.
* [ ] Security headers are reviewed.
* [ ] Website is tested from an external network.
* [ ] CI/CD deployment is tested if configured.
* [ ] Previous releases are retained for rollback.
* [ ] Nginx logs and certificate renewal are monitored.

# 🗁 Official Documentation

* [Nginx Documentation](https://nginx.org/en/docs/)
* [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
* [Nginx Core Module](https://nginx.org/en/docs/http/ngx_http_core_module.html)
* [Nginx Gzip Module](https://nginx.org/en/docs/http/ngx_http_gzip_module.html)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
* [Certbot Documentation](https://eff-certbot.readthedocs.io/)
* [Vite Build Guide](https://vite.dev/guide/build.html)
* [Next.js Static Exports](https://nextjs.org/docs/app/guides/static-exports)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [rsync Manual](https://download.samba.org/pub/rsync/rsync.1)

# 🗁 Summary

Deploying a static website involves generating production-ready files, transferring them to a hosting environment, configuring a web server, and making the website securely accessible through a domain.

Nginx provides an efficient way to serve static content on an Ubuntu server. Versioned releases, controlled cache policies, HTTPS, automated deployment, and rollback procedures make the deployment process more reliable.

For larger websites or globally distributed audiences, object storage and CDN-based hosting can provide additional scalability and delivery performance.
