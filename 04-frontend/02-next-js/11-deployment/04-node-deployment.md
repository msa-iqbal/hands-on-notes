# Next.js Node.js Deployment

Node.js deployment is a method of hosting a Next.js application using a Node.js server in a production environment.

Unlike static export, which generates files that can be served without a Next.js runtime, Node.js deployment runs the Next.js application on a server.

This allows the application to support server-side functionality such as:

* Server Components.
* Dynamic rendering.
* Route Handlers.
* Server Actions.
* Authentication and authorization.
* Request-specific cookies and headers.
* Server-side data fetching.
* Cache revalidation.
* Middleware or Proxy, depending on the Next.js version.

Node.js deployment is suitable for applications that require a full Next.js server runtime.

# 🗁 Understanding Node.js Deployment Architecture

A typical Node.js deployment involves several components:

* Next.js application.
* Node.js runtime.
* Web server or reverse proxy.
* Database or external APIs.
* Process manager or container runtime.
* Domain and HTTPS configuration.

A simplified architecture:

```text
             Users
               |
               v
          Domain / DNS
               |
               v
          HTTPS / TLS
               |
               v
        Reverse Proxy
            Nginx
               |
               v
       Node.js Server
         Next.js App
               |
        +------+------+
        |             |
        v             v
     Database     External APIs
```

The reverse proxy receives incoming requests and forwards them to the Next.js application.

The Node.js server processes the request and returns the appropriate response.

# 🗁 Deployment Requirements

Before deploying a Next.js application, prepare the server environment.

Common requirements include:

* A supported Node.js version.
* npm, pnpm, Yarn, or another supported package manager.
* Application source code.
* A package lockfile.
* Production environment variables.
* Database access when required.
* Network access to required external services.
* A domain name when deploying a public website.
* HTTPS configuration for production traffic.

Check the installed Node.js version:

```bash
node --version
```

Check npm:

```bash
npm --version
```

Use a Node.js version supported by your installed Next.js release.

# 🗁 Preparing the Application

Before deployment, verify that the application works correctly.

Run the development server:

```bash
npm run dev
```

Validate the application:

* Check all routes.
* Test forms and interactions.
* Verify authentication.
* Test API endpoints.
* Check database connections.
* Inspect browser console errors.
* Confirm environment variables.

Run linting and type checking:

```bash
npm run lint
npx tsc --noEmit
```

Run automated tests if configured:

```bash
npm test
```

Finally, create a production build:

```bash
npm run build
```

A successful build confirms that Next.js can generate the production output.

# 🗁 Production Scripts

A typical Next.js project defines the following scripts in `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  }
}
```

Their purposes:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates the production build |
| `npm run start` | Starts the production Next.js server |
| `npm run lint` | Runs ESLint |

The `start` command requires a successful production build.

# 🗁 Deploying to a Linux Server

A common deployment target is a Linux VPS running Ubuntu or Debian.

The following example assumes:

* A Linux server is available.
* Node.js is installed.
* Git is installed.
* The application is deployed to `/var/www/my-next-app`.
* The application listens on port `3000`.

Clone the repository:

```bash
git clone https://github.com/username/my-next-app.git
```

Navigate into the project:

```bash
cd my-next-app
```

Install production dependencies:

```bash
npm ci
```

Configure environment variables:

```bash
nano .env.production
```

Example:

```env
DATABASE_URL=your-database-url
API_SECRET=your-private-api-secret
```

Create the production build:

```bash
npm run build
```

Start the production server:

```bash
npm run start
```

By default, Next.js listens on port `3000`.

You can test the application locally on the server:

```bash
curl http://localhost:3000
```

This verifies that the application is responding.

For a persistent production deployment, use a process manager or container runtime rather than relying on an interactive terminal session.

# 🗁 Configuring the Production Port

Next.js supports the `PORT` environment variable.

For example:

```bash
PORT=4000 npm run start
```

The server will listen on port `4000`.

On Windows PowerShell:

```powershell
$env:PORT = "4000"
npm run start
```

You can also configure the hostname:

```bash
HOSTNAME=0.0.0.0 PORT=3000 npm run start
```

Binding to `0.0.0.0` allows the server to accept connections through its network interfaces.

This is commonly required inside Docker containers.

# 🗁 Using PM2 as a Process Manager

PM2 is a process manager commonly used to run and monitor Node.js applications.

It provides:

* Background process management.
* Automatic restart after crashes.
* Process monitoring.
* Application logs.
* Startup integration.
* Cluster management.

Install PM2 globally:

```bash
npm install -g pm2
```

Build the Next.js application:

```bash
npm run build
```

Start the application:

```bash
pm2 start npm --name next-app -- start
```

Check running processes:

```bash
pm2 list
```

View logs:

```bash
pm2 logs next-app
```

Restart the application:

```bash
pm2 restart next-app
```

Stop the application:

```bash
pm2 stop next-app
```

Delete the process:

```bash
pm2 delete next-app
```

Save the process list:

```bash
pm2 save
```

Configure PM2 startup integration:

```bash
pm2 startup
```

Follow the command printed by PM2 to configure startup on your operating system.

PM2 is useful when you want to manage a Node.js application directly on a virtual private server.

# 🗁 Using a PM2 Ecosystem File

For more controlled configuration, define an ecosystem file.

Create `ecosystem.config.js`:

```javascript
module.exports = {
  apps: [
    {
      name: "next-app",
      script: "node_modules/next/dist/bin/next",
      args: "start",
      instances: 1,
      exec_mode: "fork",
      env_production: {
        NODE_ENV: "production",
        PORT: 3000
      }
    }
  ]
};
```

Start the application:

```bash
pm2 start ecosystem.config.js --env production
```

This centralizes the process configuration.

For applications using environment variables, ensure that the process manager receives the required runtime configuration securely.

# 🗁 Configuring Nginx as a Reverse Proxy

A reverse proxy sits between users and the Next.js application.

Nginx can:

* Accept public HTTP and HTTPS traffic.
* Forward requests to Next.js.
* Handle TLS termination.
* Serve static assets when configured appropriately.
* Apply request limits and security headers.
* Route traffic to different backend services.

Install Nginx on Ubuntu:

```bash
sudo apt update
sudo apt install nginx
```

Create a server configuration:

```bash
sudo nano /etc/nginx/sites-available/next-app
```

Example configuration:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

Enable the configuration:

```bash
sudo ln -s \
  /etc/nginx/sites-available/next-app \
  /etc/nginx/sites-enabled/
```

Test the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Now requests to the configured domain are forwarded to the Next.js application.

The application should listen on a private interface or otherwise be protected so users cannot bypass the reverse proxy and access the backend directly.

# 🗁 Configuring HTTPS

Production applications should use HTTPS to protect communication between users and the server.

A common approach on a Linux VPS is Let's Encrypt with Certbot.

Install Certbot and its Nginx integration:

```bash
sudo apt install certbot python3-certbot-nginx
```

Request a certificate:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Certbot can configure Nginx to use the certificate and enable HTTPS.

Test automatic renewal:

```bash
sudo certbot renew --dry-run
```

Before requesting a certificate:

* Point the domain to the server.
* Ensure the required ports are reachable.
* Configure the correct Nginx server name.
* Verify that DNS has propagated.

# 🗁 Standalone Deployment Output

Next.js supports standalone output for deployment environments that benefit from a smaller server artifact.

Configure `next.config.ts`:

```tsx
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
};

export default nextConfig;
```

Create the production build:

```bash
npm run build
```

Next.js generates:

```text
.next/
└── standalone/
    ├── server.js
    ├── package.json
    ├── node_modules/
    └── ...
```

The standalone directory contains the server output and traced dependencies needed to run the application.

However, static assets are not automatically copied into this directory.

Copy them when needed:

```bash
cp -r public .next/standalone/public
```

```bash
mkdir -p .next/standalone/.next
cp -r .next/static .next/standalone/.next/static
```

Run the standalone server:

```bash
cd .next/standalone
node server.js
```

Standalone output is especially useful for Docker deployments and streamlined server deployment packages.

# 🗁 Runtime Environment Variables

Node.js deployments can read server-side environment variables at runtime.

Example:

```env
DATABASE_URL=your-database-url
API_SECRET=your-private-secret
PORT=3000
NODE_ENV=production
```

Configure these variables through the deployment environment or a protected environment file.

Avoid committing production credentials to Git.

A critical distinction:

* Server-only variables can be read by server-side code at runtime when the code accesses them dynamically.
* `NEXT_PUBLIC_` variables are generally embedded into client bundles during the build.
* Values required during static generation must be available at build time.

For example:

```tsx
import "server-only";

export async function getPrivateConfiguration() {
  const secret = process.env.API_SECRET;

  if (!secret) {
    throw new Error("API_SECRET is missing");
  }

  return secret;
}
```

This server-side function reads the variable when executed.

# 🗁 Database Connectivity

A production Next.js application often communicates with a database.

Example using a database abstraction:

```tsx
// lib/products.ts

import "server-only";
import { db } from "@/lib/db";

export async function getProducts() {
  return db.product.findMany({
    where: {
      published: true
    }
  });
}
```

Before deployment, verify:

* The database is reachable from the server.
* The connection string is correct.
* The database user has appropriate permissions.
* Network access is configured.
* Connection pooling is appropriate for the deployment.
* Database migrations have been applied.
* Secrets are stored securely.

For serverless or horizontally scaled environments, pay particular attention to database connection limits and pooling.

# 🗁 Handling Application Updates

A basic manual deployment workflow involves:

```bash
git pull origin main
npm ci
npm run build
pm2 restart next-app
```

This approach works for simple deployments, but it has an important limitation: rebuilding the same application directory while the existing server is running can create an inconsistent deployment window.

For production systems, consider an atomic or release-based deployment strategy.

Example directory structure:

```text
/var/www/my-next-app/
├── current -> releases/20261120-120000
├── releases/
│   ├── 20261119-100000/
│   └── 20261120-120000/
└── shared/
    └── .env.production
```

A release-based workflow:

* Create a new release directory.
* Retrieve the application source.
* Install dependencies.
* Build the application.
* Link the shared environment configuration.
* Verify the new release.
* Update the `current` symlink.
* Restart or reload the application.
* Keep the previous release available for rollback.

This reduces deployment downtime and makes rollback easier.

When switching releases, preserve the expected application directory structure and configure the process manager to use the correct release path.

# 🗁 Health Checks and Monitoring

A production application should be monitored continuously.

Useful checks include:

* Application availability.
* Response time.
* HTTP error rates.
* Memory consumption.
* CPU usage.
* Process restarts.
* Database connectivity.
* External API availability.
* Disk space.

A simple health endpoint can be implemented using a Route Handler:

```tsx
// app/api/health/route.ts

import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({
    status: "ok",
    timestamp: new Date().toISOString()
  });
}
```

The endpoint can be checked with:

```bash
curl http://localhost:3000/api/health
```

For more advanced monitoring, use application performance monitoring, structured logging, and infrastructure monitoring tools.

Avoid exposing sensitive infrastructure details through public health endpoints.

# 🗁 Common Deployment Problems

**Application fails to start**

Possible causes:

* Missing environment variables.
* Invalid production build.
* Unsupported Node.js version.
* Incorrect process configuration.

**Nginx returns 502 Bad Gateway**

Possible causes:

* Next.js is not running.
* Incorrect proxy port.
* Application bound to the wrong interface.
* Firewall or network configuration problems.

**Environment variables are missing**

Possible causes:

* Incorrect environment file location.
* Variables not supplied to PM2 or the runtime.
* Build-time and runtime configuration confusion.

**Static assets return 404**

Possible causes:

* Incorrect deployment output.
* Missing `.next/static` assets.
* Incorrect reverse proxy configuration.
* Incorrect `basePath` or asset path configuration.

**Database connection fails**

Possible causes:

* Incorrect credentials.
* Network restrictions.
* Database unavailable.
* Connection limits exceeded.

**Application works locally but fails in production**

Possible causes:

* Different environment variables.
* Case-sensitive filesystem differences.
* Missing dependencies.
* Different Node.js versions.
* Incorrect production configuration.

# 🗁 Security Best Practices

* Keep Node.js and dependencies updated.
* Use HTTPS for public traffic.
* Keep secrets outside source control.
* Restrict access to the application port.
* Expose only necessary services.
* Use least-privilege database credentials.
* Configure appropriate firewall rules.
* Keep the reverse proxy and operating system updated.
* Avoid exposing detailed internal errors.
* Validate incoming requests.
* Monitor application logs.
* Apply security updates regularly.

# 🗁 Best Practices

* Use a supported Node.js version.
* Build the application before starting the production server.
* Use `npm ci` for reproducible dependency installation.
* Configure environment variables securely.
* Use PM2 or another appropriate process manager when deploying directly to a VPS.
* Use Nginx or another reverse proxy for public traffic when appropriate.
* Enable HTTPS.
* Consider standalone output for smaller deployment artifacts.
* Monitor application health and performance.
* Use release-based deployments for safer updates.
* Keep rollback capability.
* Test production builds before releasing them.

# 🗁 Practical Exercises

**Exercise: Deploy to a Linux VPS**

* Provision an Ubuntu server.
* Install a supported Node.js version.
* Clone a Next.js repository.
* Configure environment variables.
* Install dependencies.
* Build the application.
* Start it using `npm run start`.
* Verify access through the server's local interface.

**Exercise: Configure PM2**

* Install PM2.
* Start the Next.js application.
* Inspect running processes.
* View application logs.
* Configure automatic startup.
* Test process recovery after stopping the application.

**Exercise: Configure Nginx**

* Install Nginx.
* Create a reverse proxy configuration.
* Forward traffic to port `3000`.
* Test the configuration.
* Access the application through a domain.

**Exercise: Enable HTTPS**

* Configure DNS for a test domain.
* Install Certbot.
* Generate a Let's Encrypt certificate.
* Configure HTTPS.
* Verify certificate renewal.

**Exercise: Implement Standalone Output**

* Configure `output: "standalone"`.
* Build the application.
* Copy required static assets.
* Start `server.js`.
* Verify that the application works.

**Exercise: Implement Release-based Deployment**

* Create a releases directory.
* Deploy a new version into a separate release.
* Build the new release.
* Switch the current symlink.
* Restart the application.
* Test rollback to the previous release.

# 🗁 Key Takeaways

* Node.js deployment runs Next.js using a production server runtime.
* `next build` generates production output.
* `next start` starts the production Next.js server.
* A Linux VPS can host a Next.js application directly.
* PM2 can manage application processes.
* Nginx can act as a reverse proxy.
* HTTPS protects communication between users and the application.
* Standalone output creates a streamlined deployment artifact.
* Server-only environment variables can be provided at runtime.
* Production applications need database connectivity, monitoring, and security controls.
* Release-based deployment strategies make updates and rollbacks safer.
* Node.js deployment supports the full server capabilities required by many dynamic Next.js applications.
