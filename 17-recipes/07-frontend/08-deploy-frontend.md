# Deploy Frontend

Frontend deployment is the process of publishing a web application's production build to a hosting environment so users can access it through a public URL or domain.

A typical frontend deployment workflow includes:

* Preparing the application for production.
* Configuring environment variables.
* Installing dependencies.
* Generating an optimized production build.
* Hosting static assets.
* Configuring routing and fallback behavior.
* Connecting a custom domain.
* Enabling HTTPS.
* Configuring caching and compression.
* Monitoring deployment and application errors.

This recipe demonstrates how to build and deploy a React application using several common hosting approaches.

# 🗁 Prerequisites

* A working React frontend project.
* Node.js and npm installed.
* Basic understanding of Git and GitHub.
* A production build configuration.
* Access to a hosting provider or web server.

# 🗁 Understand the Frontend Deployment Architecture

A frontend application is commonly compiled into static assets consisting of HTML, CSS, JavaScript, images, fonts, and other resources.

The hosting server delivers these files to the browser.

```mermaid
flowchart TD
    A["Developer"] --> B["Git Repository"]
    B --> C["Build Pipeline"]
    C --> D["Production Build"]
    D --> E["Hosting Platform or Web Server"]
    E --> F["CDN / Edge Network"]
    F --> G["User Browser"]
    G --> H["Frontend Application"]
    H --> I["Backend API"]
```

# 🗁 Prepare the React Application

Before deployment, verify that the application works correctly in development.

Run the project:

```bash
npm run dev
```

For Create React App projects:

```bash
npm start
```

Check the following:

* All routes work correctly.
* API requests use the correct backend URL.
* Environment variables are configured.
* No development-only configuration is required.
* Images, fonts, and other static assets load correctly.
* The browser console contains no unexpected errors.
* The application works at different screen sizes.

# 🗁 Identify the Build Tool

Different React project generators use different build tools.

| Build tool | Production build command | Default output directory |
|---|---|---|
| Vite | `npm run build` | `dist/` |
| Create React App | `npm run build` | `build/` |
| Next.js | `npm run build` | `.next/` |

Check `package.json` to identify the configured scripts.

Example Vite scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

# 🗁 Configure Production Environment Variables

Frontend applications often need environment-specific configuration.

For example:

* Development API URL.
* Production API URL.
* Public application URL.
* Public analytics configuration.
* Feature flags.

For Vite, environment variables exposed to browser code must use the `VITE_` prefix.

Create `.env.development`:

```env
VITE_API_URL=http://localhost:5000/api
```

Create `.env.production`:

```env
VITE_API_URL=https://api.example.com/api
```

Access the variable in application code:

```javascript
const API_URL = import.meta.env.VITE_API_URL;

export default API_URL;
```

For Create React App, use the `REACT_APP_` prefix:

```env
REACT_APP_API_URL=https://api.example.com/api
```

Access it using:

```javascript
const API_URL = process.env.REACT_APP_API_URL;
```

Important considerations:

* Frontend environment variables are embedded into client-side assets during the build.
* Never store database passwords, private API keys, access tokens, or other secrets in frontend environment variables.
* Configure production variables in the hosting platform when appropriate.
* Rebuild the application after changing build-time environment variables.
* Do not commit sensitive environment files to Git.

# 🗁 Create a Production Build

For a Vite application:

```bash
npm install
npm run build
```

The generated files are placed in:

```text
dist/
├── index.html
└── assets/
    ├── index-xxxxx.js
    └── index-xxxxx.css
```

For Create React App:

```bash
npm install
npm run build
```

The output is generated inside `build/`.

# 🗁 Preview the Production Build

Testing the production build locally helps identify deployment-related problems.

For Vite:

```bash
npm run preview
```

The preview server serves the generated production build.

For other build tools, use their supported production preview or local static server.

Verify:

* Application startup.
* Asset loading.
* Client-side routing.
* API connectivity.
* Environment configuration.
* Browser console errors.

The preview server is intended for local verification, not production hosting.

# 🗁 Deploy to a Static Hosting Platform

Static hosting platforms can serve the generated HTML, CSS, and JavaScript files without requiring a dedicated application server.

Common options include:

* Vercel.
* Netlify.
* Cloudflare Pages.
* GitHub Pages.
* Amazon S3 with CloudFront.

The general deployment process is:

```mermaid
flowchart TD
    A["Push Code to Git Repository"] --> B["Hosting Platform Detects Changes"]
    B --> C["Install Dependencies"]
    C --> D["Run Production Build"]
    D --> E["Generate Static Assets"]
    E --> F["Publish Build Directory"]
    F --> G["Assign Deployment URL"]
    G --> H["Application Available"]
```

# 🗁 Deploy Using Vercel

<Vercel> is a hosting platform that supports frontend frameworks and automated deployments from Git repositories.</Vercel>

Deployment steps:

1. Push the frontend project to GitHub.
2. Sign in to the Vercel dashboard.
3. Import the Git repository.
4. Select the project framework.
5. Configure the build command.
6. Configure the output directory.
7. Add production environment variables.
8. Deploy the application.

Typical Vite configuration:

| Setting | Value |
|---|---|
| Framework preset | Vite |
| Install command | `npm install` |
| Build command | `npm run build` |
| Output directory | `dist` |

After deployment, Vercel provides a public deployment URL.

Useful references:

* [Vercel Documentation](https://vercel.com/docs)
* [Vite Deployment Guide](https://vite.dev/guide/static-deploy.html)

# 🗁 Deploy Using Netlify

<Netlify> is a platform for deploying static websites and frontend applications.</Netlify>

Deployment steps:

1. Push the project to a Git repository.
2. Sign in to Netlify.
3. Select Add new project.
4. Import the Git repository.
5. Configure the build settings.
6. Add environment variables.
7. Deploy the application.

Typical Vite settings:

```text
Build command: npm run build
Publish directory: dist
```

Create a `netlify.toml` file when you want deployment configuration stored in the repository.

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

The redirect allows a single-page application to serve its entry point for client-side routes.

Reference:

* [Netlify Documentation](https://docs.netlify.com/)

# 🗁 Deploy Using GitHub Pages

GitHub Pages can host static frontend applications directly from a GitHub repository.

For Vite, install the deployment package:

```bash
npm install --save-dev gh-pages
```

Configure the base path in `vite.config.js`.

For a repository named `my-frontend`:

```javascript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/my-frontend/",
});
```

Update `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "deploy": "npm run build && gh-pages -d dist"
  }
}
```

Deploy:

```bash
npm run deploy
```

Then configure GitHub Pages in the repository settings if required by the selected publishing configuration.

Important considerations:

* The `base` path must match the repository deployment path.
* GitHub Pages serves static files.
* Client-side routing requires additional handling for deep links.
* Private backend credentials must never be included in the frontend build.

Reference:

* [GitHub Pages Documentation](https://docs.github.com/en/pages)

# 🗁 Deploy to a Linux Server with Nginx

A Linux server with Nginx provides direct control over static file hosting, routing, compression, caching, and TLS configuration.

Assume:

* Ubuntu server.
* Nginx installed.
* React application built with Vite.
* Domain: `app.example.com`.
* Production output directory: `dist/`.

Install Nginx if necessary:

```bash
sudo apt update
sudo apt install nginx -y
```

Create the application directory:

```bash
sudo mkdir -p /var/www/my-frontend
```

Build the application:

```bash
npm install
npm run build
```

Copy the generated files:

```bash
sudo cp -r dist/. /var/www/my-frontend/
```

Set appropriate ownership and permissions:

```bash
sudo chown -R www-data:www-data /var/www/my-frontend
sudo find /var/www/my-frontend -type d -exec chmod 755 {} \;
sudo find /var/www/my-frontend -type f -exec chmod 644 {} \;
```

Create an Nginx configuration:

```bash
sudo nano /etc/nginx/sites-available/my-frontend
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name app.example.com;

    root /var/www/my-frontend;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

Enable the configuration:

```bash
sudo ln -s \
  /etc/nginx/sites-available/my-frontend \
  /etc/nginx/sites-enabled/my-frontend
```

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

The application should now be accessible through the configured domain after DNS points to the server.

# 🗁 Understand SPA Routing

Single-page applications commonly use client-side routing.

For example:

```text
/
├── /login
├── /register
├── /dashboard
└── /settings
```

When a user navigates through the React application, the client-side router handles these routes.

However, directly requesting:

```text
https://app.example.com/dashboard
```

causes the web server to look for a physical `/dashboard` file or directory.

If it does not exist, the server may return `404 Not Found`.

Configure the server to return `index.html` for application routes.

Nginx:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Netlify:

```text
/* /index.html 200
```

Vercel can use a `vercel.json` rewrite configuration when required:

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/"
    }
  ]
}
```

Apply SPA fallback rules only to frontend routes. API routes and static assets should be handled separately.

# 🗁 Configure API Connectivity

A deployed frontend usually communicates with a separate backend API.

Example production API configuration:

```env
VITE_API_URL=https://api.example.com/api
```

Configure an Axios client:

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});

export default api;
```

Use it in application code:

```javascript
import api from "./services/api";

async function getUsers() {
  const response = await api.get("/users");

  return response.data;
}
```

The backend must permit requests from the frontend's production origin when cross-origin requests are used.

For example, the backend may need to allow:

```text
https://app.example.com
```

Configure CORS deliberately. Do not use unrestricted origins with credentialed requests.

# 🗁 Configure Custom Domains

Most hosting platforms provide a default deployment domain.

A custom domain makes the application accessible through an address such as:

```text
https://app.example.com
```

Typical configuration steps:

1. Register or use an existing domain.
2. Open the hosting provider's domain settings.
3. Add the custom domain.
4. Configure the required DNS records.
5. Wait for DNS propagation.
6. Verify domain ownership if required.
7. Enable HTTPS.
8. Test the application using the custom domain.

Common DNS record types:

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Maps one hostname to another hostname |
| TXT | Stores verification and configuration information |

Use the exact DNS values provided by the hosting platform or server administrator.

# 🗁 Enable HTTPS

HTTPS encrypts communication between the browser and hosting server.

For a self-managed Nginx server, Certbot can automate certificate installation and renewal.

Install Certbot:

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
```

Request and configure a certificate:

```bash
sudo certbot --nginx -d app.example.com
```

Verify automatic renewal:

```bash
sudo certbot renew --dry-run
```

For managed hosting platforms, HTTPS certificates are often provisioned automatically after domain verification.

Reference:

* [Certbot Documentation](https://certbot.eff.org/)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)

# 🗁 Optimize Static Asset Delivery

Production frontend performance depends heavily on how static assets are delivered.

Common optimization techniques:

* Minify JavaScript and CSS.
* Compress responses with Brotli or gzip.
* Use content-hashed asset filenames.
* Enable browser caching.
* Use a CDN for geographically distributed delivery.
* Optimize images and use modern image formats.
* Lazy-load images and non-critical resources.
* Split application bundles where appropriate.
* Avoid loading unnecessary dependencies.

Example Nginx compression configuration:

```nginx
gzip on;
gzip_vary on;
gzip_min_length 1024;

gzip_types
    text/plain
    text/css
    application/javascript
    application/json
    application/xml
    image/svg+xml;
```

Do not apply long-lived immutable caching to `index.html` unless the deployment strategy specifically supports it. HTML should generally be revalidated so users receive updated asset references.

# 🗁 Configure Deployment Caching

A common production caching strategy is:

| Resource | Suggested caching behavior |
|---|---|
| `index.html` | Revalidate frequently or use short-lived caching |
| Hashed JavaScript files | Long-lived immutable caching |
| Hashed CSS files | Long-lived immutable caching |
| Images with versioned names | Long-lived caching |
| API responses | Based on application and data requirements |

Example Nginx configuration:

```nginx
location = /index.html {
    add_header Cache-Control "no-cache";
}

location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

Content-hashed filenames allow browsers to cache static assets for long periods without accidentally using outdated versions after a new deployment.

# 🗁 Automate Deployment with GitHub Actions

Continuous deployment automatically builds and publishes the frontend when changes are pushed to a selected branch.

A basic CI workflow can verify that the application builds successfully.

Create:

```text
.github/workflows/frontend-ci.yml
```

Add:

```yaml
name: Frontend CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
        env:
          VITE_API_URL: ${{ vars.VITE_API_URL }}
```

This workflow verifies the production build. It does not independently publish the application.

To implement continuous deployment, add a deployment step using the hosting provider's supported integration or deployment action.

Store deployment credentials in GitHub Actions secrets, not in source code.

# 🗁 Understand CI and CD

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["GitHub Actions"]
    B --> C["Install Dependencies"]
    C --> D["Run Tests"]
    D --> E{"Tests Pass?"}
    E -->|No| F["Fail Workflow"]
    E -->|Yes| G["Build Production Assets"]
    G --> H["Deploy to Hosting"]
    H --> I["Verify Deployment"]
    I --> J["Application Published"]
```

Continuous integration verifies changes through automated checks.

Continuous deployment publishes validated changes to the target hosting environment.

# 🗁 Verify the Deployment

After publishing, perform a deployment verification.

Check the following:

* The public URL loads successfully.
* HTTPS works correctly.
* The homepage renders.
* Client-side routes load directly.
* JavaScript and CSS assets return successful responses.
* Images and fonts load correctly.
* API requests reach the production backend.
* CORS configuration is correct.
* Environment variables contain the expected public configuration.
* No sensitive information is exposed in browser assets.
* Browser console errors are resolved.
* Mobile and desktop layouts work correctly.
* The hosting platform reports a successful deployment.

Useful browser tools:

* Chrome DevTools Network panel.
* Chrome DevTools Console.
* Lighthouse.
* Browser performance tools.

# 🗁 Troubleshooting

**The application displays a blank page**

Check the browser console, production asset URLs, build output, and environment configuration.

**The application returns 404 for nested routes**

Configure the hosting platform to return `index.html` for client-side application routes.

**API requests fail after deployment**

Verify the production API URL, backend availability, CORS policy, and HTTPS configuration.

**Environment variables are undefined**

Check the required prefix, hosting platform configuration, and whether the application was rebuilt after changing variables.

**CSS and JavaScript files return 404**

Verify the build output directory, asset paths, and Vite `base` configuration.

**The browser displays an old version**

Check browser caching, CDN caching, and whether the latest deployment completed successfully.

**HTTPS certificate is invalid**

Verify domain DNS records, certificate provisioning, certificate expiration, and hostname matching.

**GitHub Pages deployment shows missing assets**

Check the Vite `base` configuration and ensure it matches the repository deployment path.

# 🗁 Deployment Best Practices

* Use a separate production configuration.
* Keep secrets on the backend or in protected hosting configuration.
* Build and test before deployment.
* Use automated CI checks.
* Prefer immutable, content-hashed static assets.
* Configure SPA routing correctly.
* Use HTTPS everywhere.
* Configure CORS with explicit trusted origins.
* Use a CDN when appropriate.
* Apply appropriate caching policies.
* Monitor frontend errors and availability.
* Keep dependencies updated.
* Use deployment previews for reviewing changes.
* Maintain a rollback strategy.
* Verify the application after every production deployment.

# 🗁 Verification Checklist

* [ ] Application runs correctly in development.
* [ ] Production environment variables are configured.
* [ ] No secrets are included in frontend assets.
* [ ] Production build completes successfully.
* [ ] Production build has been tested locally.
* [ ] Hosting provider is configured correctly.
* [ ] Build command and output directory are correct.
* [ ] Static assets load successfully.
* [ ] Client-side routing works.
* [ ] Backend API connectivity works.
* [ ] CORS is configured correctly.
* [ ] Custom domain resolves correctly.
* [ ] HTTPS is enabled.
* [ ] Caching and compression are configured.
* [ ] CI checks complete successfully.
* [ ] Deployment is verified in a browser.
* [ ] Rollback procedure is documented.

# 🗁 Useful References

* [React Documentation](https://react.dev/)
* [Vite Static Deployment](https://vite.dev/guide/static-deploy.html)
* [Vercel Documentation](https://vercel.com/docs)
* [Netlify Documentation](https://docs.netlify.com/)
* [GitHub Pages Documentation](https://docs.github.com/en/pages)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
