# Next.js Platform Deployment

Platform deployment is the process of hosting a Next.js application using a managed cloud hosting provider.

Instead of manually managing a Linux server, installing Node.js, configuring Nginx, and maintaining deployment infrastructure, a hosting platform manages much of this work.

Most managed platforms provide:

* Automated application builds.
* Git-based deployments.
* Environment variable management.
* Preview deployments.
* Custom domain configuration.
* Automatic HTTPS.
* CDN integration.
* Application monitoring.
* Deployment history and rollback capabilities.
* Automatic scaling, depending on the platform.

Platform deployment is useful when you want to focus on application development rather than server administration.

# 🗁 Understanding Platform Deployment

A typical platform deployment workflow looks like this:

```text
       Developer
           |
           v
      Git Repository
           |
           v
     Hosting Platform
           |
           v
      Install Packages
           |
           v
       Build Next.js
           |
           v
     Platform Adapter
           |
           v
      Deploy Output
           |
           v
     Production URL
           |
           v
         Users
```

The hosting platform connects to your repository, detects the framework, builds the application, and deploys the generated output.

The exact runtime and infrastructure depend on the selected provider.

# 🗁 Popular Next.js Hosting Platforms

Several platforms support Next.js applications.

**<u>Vercel</u>**

<text>Vercel is the platform created by the company behind Next.js. It provides native Next.js deployment integration and a streamlined development workflow.</text>

Common features:

* Automatic Next.js detection.
* Git-based deployments.
* Preview deployments.
* Serverless and managed compute.
* Global CDN.
* Automatic HTTPS.
* Environment variable management.
* Deployment rollback.

Website: <https://vercel.com>

**<u>Netlify</u>**

Netlify provides managed hosting for modern web applications, including Next.js through its platform integration and adapter ecosystem.

Common features:

* Git-based deployments.
* Deploy previews.
* Environment variables.
* CDN distribution.
* Server-side rendering support.
* Custom domains.

Website: <https://www.netlify.com>

**<u>Cloudflare</u>**

Cloudflare provides global infrastructure for deploying applications using its Workers platform.

Next.js applications can be deployed through the OpenNext Cloudflare adapter.

Common features:

* Global edge infrastructure.
* Cloudflare Workers.
* KV storage.
* R2 object storage.
* Custom domains.
* DNS and security services.

Website: <https://www.cloudflare.com>

**<u>AWS Amplify Hosting</u>**

AWS Amplify Hosting provides managed deployment integrated with the AWS ecosystem.

Common features:

* Git-based deployment.
* Build automation.
* Preview environments.
* Custom domains.
* AWS service integration.
* Managed hosting infrastructure.

Website: <https://aws.amazon.com/amplify/>

**<u>Render</u>**

Render supports deploying Next.js applications through Node.js services and other supported deployment approaches.

Common features:

* Git-based deployments.
* Managed Node.js services.
* Environment variables.
* Custom domains.
* HTTPS.
* Application logs.

Website: <https://render.com>

# 🗁 Choosing a Hosting Platform

Different platforms offer different deployment models, runtime environments, infrastructure controls, and pricing structures.

| Platform | Deployment approach | Common use case |
| --- | --- | --- |
| Vercel | Native Next.js integration | Full-stack Next.js applications |
| Netlify | Platform integration and adapters | Modern web applications |
| Cloudflare | Workers with OpenNext integration | Edge-oriented applications |
| AWS Amplify | Managed AWS hosting | AWS-integrated applications |
| Render | Managed services and Node.js | Applications requiring managed servers |

When choosing a platform, evaluate:

* Next.js feature compatibility.
* Node.js runtime support.
* Build limits.
* Server execution limits.
* Data transfer limits.
* Geographic deployment regions.
* CDN capabilities.
* Storage options.
* Database connectivity.
* Pricing.
* Vendor lock-in.
* Monitoring and support.

A platform should be selected based on the application's requirements rather than popularity alone.

# 🗁 Deploying Next.js to Vercel

Vercel provides a streamlined deployment experience for Next.js.

A common workflow uses a GitHub repository.

**Prepare the project**

Verify that the project builds successfully:

```bash
npm ci
npm run build
```

Commit and push the application to GitHub:

```bash
git add .
git commit -m "Prepare application for deployment"
git push origin main
```

**Import the repository**

* Visit <https://vercel.com>.
* Create an account or sign in.
* Open the Vercel dashboard.
* Select the option to add a new project.
* Connect your Git provider.
* Select the Next.js repository.

**Configure project settings**

Vercel usually detects Next.js automatically.

Review the following settings:

| Setting | Typical value |
| --- | --- |
| Framework preset | Next.js |
| Root directory | `./` |
| Build command | `next build` |
| Output directory | Platform default |
| Install command | Automatically detected |

Keep the platform's recommended output configuration unless the project requires a specific customization.

**Configure environment variables**

Open the project's environment variable settings.

Add the required variables:

```env
DATABASE_URL=your-database-url
API_SECRET=your-private-secret
NEXT_PUBLIC_APP_URL=https://example.com
```

Select the appropriate deployment environments:

* Production.
* Preview.
* Development.

Do not expose private credentials through `NEXT_PUBLIC_` variables.

**Deploy the application**

Start the deployment.

Vercel will generally:

* Clone the repository.
* Install dependencies.
* Build the application.
* Prepare the deployment output.
* Deploy the application.
* Generate a deployment URL.

After deployment, open the generated URL and test the application.

# 🗁 Deploying with the Vercel CLI

Vercel also provides a command-line interface.

Install the CLI:

```bash
npm install -g vercel
```

Authenticate:

```bash
vercel login
```

Navigate to the project directory:

```bash
cd my-next-app
```

Deploy a preview:

```bash
vercel
```

Deploy to production:

```bash
vercel --prod
```

View deployment information:

```bash
vercel inspect
```

The CLI is useful for automated workflows and deployments without manually importing a repository through the dashboard.

# 🗁 Git-Based Deployment Workflow

Most managed hosting platforms integrate directly with Git repositories.

A common workflow:

```text
           Developer
               |
               v
          Local Changes
               |
               v
           Git Commit
               |
               v
          Push to GitHub
               |
               v
        Hosting Integration
               |
        +------+------+
        |             |
        v             v
    Build Check   Preview Deploy
        |             |
        +------+------+
               |
               v
          Pull Request
               |
               v
        Review and Merge
               |
               v
       Production Deployment
```

For example:

```bash
git add .
git commit -m "Add product filtering"
git push origin feature/product-filtering
```

The hosting platform can create a preview deployment for the branch.

After the changes are reviewed and merged into the production branch, the platform can deploy the updated application.

The exact workflow depends on the provider's Git integration settings.

# 🗁 Preview Deployments

A preview deployment is a temporary deployment created to test changes before they reach production.

Preview deployments are commonly generated for:

* Feature branches.
* Pull requests.
* Merge requests.
* Non-production branches.

Example:

```text
Production:
https://my-app.example.com

Feature preview:
https://my-app-feature-filtering.example-host.app
```

Preview deployments allow developers and reviewers to inspect actual deployed behavior without modifying the production application.

They are useful for:

* UI reviews.
* Functional testing.
* Client demonstrations.
* Pull request validation.
* Regression testing.
* Product acceptance testing.

Be careful with preview environment variables and access controls. A preview deployment should not automatically receive unrestricted production credentials.

# 🗁 Production and Preview Environments

Managed hosting platforms usually allow environment variables to be configured separately for different deployment environments.

Example:

```env
# Development
DATABASE_URL=development-database-url

# Preview
DATABASE_URL=staging-database-url

# Production
DATABASE_URL=production-database-url
```

Each environment should use the appropriate infrastructure.

| Environment | Purpose |
| --- | --- |
| Development | Local development |
| Preview | Testing proposed changes |
| Staging | Production-like validation |
| Production | Live application |

Separating environments helps prevent accidental changes to production data.

# 🗁 Configuring Custom Domains

A hosting platform usually generates a default deployment URL.

For example:

```text
my-app.example-host.app
```

You can connect a custom domain:

```text
www.example.com
```

A typical process:

* Open the project dashboard.
* Navigate to domain settings.
* Add the custom domain.
* Verify domain ownership if required.
* Configure DNS records.
* Wait for DNS propagation.
* Verify HTTPS configuration.

Common DNS records include:

| Record | Purpose |
| --- | --- |
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Maps one hostname to another |
| TXT | Stores verification or configuration data |

The exact DNS records depend on the hosting provider.

Follow the provider's instructions instead of assuming that every platform uses the same records.

# 🗁 Environment Variable Management

Environment variables configure application behavior without hardcoding values into source code.

Example:

```env
DATABASE_URL=postgresql://...
AUTH_SECRET=your-private-secret
NEXT_PUBLIC_APP_URL=https://example.com
```

Important considerations:

* Keep private variables server-side.
* Never commit real credentials.
* Configure separate values for development, preview, and production.
* Understand which variables are required during the build.
* Rebuild the application when build-time configuration changes.
* Avoid exposing private API keys through browser bundles.

For example:

```tsx
import "server-only";

export function getDatabaseConfiguration() {
  const databaseUrl = process.env.DATABASE_URL;

  if (!databaseUrl) {
    throw new Error("DATABASE_URL is not configured");
  }

  return {
    databaseUrl
  };
}
```

This keeps the database configuration in server-side code.

# 🗁 Database and External Service Integration

A deployed Next.js application often depends on services outside the hosting platform.

Examples include:

* PostgreSQL.
* MySQL.
* MongoDB.
* Redis.
* Object storage.
* Authentication providers.
* Payment gateways.
* Email services.
* External REST or GraphQL APIs.

A simplified architecture:

```text
           Hosting Platform
                  |
                  v
             Next.js App
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Database    Redis    External API
       |
       v
   Persistent Data
```

Before deployment, verify:

* The database accepts connections from the deployment environment.
* Required network access is configured.
* Database credentials are correct.
* Connection pooling is appropriate.
* External API credentials are configured.
* Production callback URLs are correct.
* Storage permissions are configured.

Do not assume that a hosting platform provides a persistent local filesystem.

For user uploads and important files, prefer a suitable object storage service or persistent storage solution.

# 🗁 Platform Adapters and Runtime Compatibility

Different hosting platforms use different infrastructure to execute Next.js applications.

Some provide native Next.js integration, while others transform the Next.js build output using platform-specific adapters.

The Next.js Deployment Adapter API provides a public integration surface for platforms to customize deployment output.

An adapter can help translate a Next.js application into platform-specific infrastructure.

The platform runtime still matters.

For example:

* A Node.js runtime supports the standard Node.js server environment.
* An edge runtime may have a different API and execution model.
* A serverless platform may impose execution duration and resource limits.
* A platform adapter may have feature-specific compatibility limitations.

Before deployment, verify support for the features your application uses:

* Server Components.
* Server Actions.
* Route Handlers.
* Proxy.
* Streaming.
* Incremental Static Regeneration.
* Cache Components.
* Image Optimization.
* Runtime environment variables.

The standard Node.js and Docker deployment modes support all Next.js features when correctly configured. Other platform integrations should be evaluated against their current compatibility documentation.

# 🗁 Caching and Revalidation on Managed Platforms

Next.js applications can use caching and revalidation features to improve performance.

Examples include:

* Cached data.
* Cached route output.
* Static assets.
* Incremental Static Regeneration.
* Tag-based cache invalidation.
* CDN caching.

Managed platforms may provide additional caching infrastructure.

However, caching behavior can differ between providers.

In multi-instance deployments, separate instances may maintain independent caches unless the platform provides shared cache infrastructure or the application configures it.

This matters when:

* A user updates content.
* A Server Action invalidates cached data.
* A Route Handler triggers revalidation.
* Multiple instances serve the same application.
* Content must become consistent across regions.

Always understand how the hosting platform handles Next.js cache storage and invalidation.

# 🗁 Build and Deployment Settings

Managed hosting platforms usually allow build configuration.

Common settings include:

| Setting | Description |
| --- | --- |
| Root directory | Application directory |
| Install command | Installs project dependencies |
| Build command | Creates production output |
| Output configuration | Determines deployment artifacts |
| Node.js version | Selects the runtime version |
| Environment variables | Configures application behavior |
| Build cache | Reuses eligible build artifacts |

A typical build command:

```bash
npm run build
```

For reproducible builds, use the package manager and lockfile committed to the repository.

Avoid changing build commands without understanding the platform's framework integration.

# 🗁 Monitoring and Deployment Logs

Managed hosting platforms usually provide deployment logs and runtime logs.

Deployment logs help identify:

* Dependency installation failures.
* Build errors.
* TypeScript errors.
* Missing environment variables.
* Configuration problems.
* Framework compatibility issues.

Runtime logs help identify:

* Server exceptions.
* API failures.
* Database connectivity problems.
* Authentication errors.
* Unexpected request behavior.

Useful monitoring metrics include:

* Request volume.
* Response latency.
* HTTP error rates.
* Server execution duration.
* Memory consumption.
* Database performance.
* Core Web Vitals.

Use structured logging and avoid writing credentials or sensitive user data into logs.

# 🗁 Deployment Rollbacks

A rollback restores a previously successful deployment.

Managed platforms commonly preserve deployment history.

A typical rollback workflow:

* Open the deployment dashboard.
* Select a previously successful deployment.
* Review the deployment details.
* Choose the rollback or redeployment option.
* Verify the restored application.

A rollback does not automatically reverse database migrations or changes to external services.

Plan database schema changes carefully so application versions can coexist during deployment and rollback.

# 🗁 Common Platform Deployment Problems

**Build fails**

Possible causes:

* TypeScript errors.
* Missing dependencies.
* Incorrect build configuration.
* Unsupported Node.js version.
* Missing build-time environment variables.

**Application deploys but returns server errors**

Possible causes:

* Missing runtime environment variables.
* Database connection failures.
* Unsupported runtime APIs.
* Incorrect application configuration.

**Environment variables are not updated**

Possible causes:

* Variables were added to the wrong environment.
* A new deployment was not triggered.
* Build-time variables were changed without rebuilding.

**Custom domain does not work**

Possible causes:

* Incorrect DNS records.
* Domain ownership verification is incomplete.
* DNS propagation is still in progress.
* Domain configuration is incorrect.

**Application behaves differently in preview and production**

Possible causes:

* Different environment variables.
* Different database instances.
* Different deployment settings.
* Branch-specific configuration.
* External service callback URLs.

**Caching behaves inconsistently**

Possible causes:

* Different cache behavior across platform instances.
* Incorrect cache invalidation.
* Platform-specific caching limitations.
* CDN configuration differences.

# 🗁 Platform Deployment Best Practices

* Choose a platform based on application requirements.
* Verify Next.js feature compatibility.
* Use Git-based deployment workflows.
* Protect production environment variables.
* Separate preview and production environments.
* Use a dedicated production database.
* Configure custom domains correctly.
* Enable HTTPS.
* Review deployment logs after every release.
* Test preview deployments before merging.
* Monitor runtime performance.
* Keep rollback capability.
* Understand platform-specific execution and caching behavior.
* Avoid relying on ephemeral local storage for persistent user data.
* Review platform pricing and resource limits.

# 🗁 Practical Exercises

**Exercise: Deploy to Vercel**

* Create a GitHub repository.
* Push a Next.js application.
* Import the repository into Vercel.
* Review build settings.
* Configure environment variables.
* Deploy the application.
* Test the generated production URL.

**Exercise: Configure Preview Deployments**

* Create a feature branch.
* Push changes to GitHub.
* Open a pull request.
* Inspect the generated preview URL.
* Test the feature.
* Merge the pull request.
* Verify the production deployment.

**Exercise: Configure a Custom Domain**

* Add a custom domain to the hosting project.
* Configure DNS records.
* Verify domain ownership.
* Confirm HTTPS availability.
* Test both root and `www` hostnames if configured.

**Exercise: Configure Multiple Environments**

* Create development configuration.
* Create preview configuration.
* Create production configuration.
* Connect each environment to the appropriate database.
* Verify that secrets are isolated.

**Exercise: Test Deployment Rollback**

* Deploy an application version.
* Make a change and deploy a second version.
* Verify the new deployment.
* Roll back to the previous deployment.
* Confirm that the original application version works.

**Exercise: Compare Hosting Platforms**

* Review Vercel.
* Review Netlify.
* Review Cloudflare.
* Review AWS Amplify.
* Compare runtime support, pricing, caching, and deployment workflows.
* Select the most appropriate platform for a sample project.

# 🗁 Key Takeaways

* Managed platforms simplify Next.js deployment.
* Vercel provides native Next.js integration.
* Netlify, Cloudflare, AWS Amplify, and Render offer alternative hosting approaches.
* Git integration automates application builds and deployments.
* Preview deployments allow changes to be tested before production.
* Environment variables should be separated by deployment environment.
* Custom domains require correct DNS configuration.
* Platform adapters connect Next.js build output to platform-specific infrastructure.
* Runtime and feature compatibility must be verified.
* Caching behavior can vary across hosting providers.
* Deployment logs and monitoring help diagnose production problems.
* Rollback capabilities improve deployment reliability.
