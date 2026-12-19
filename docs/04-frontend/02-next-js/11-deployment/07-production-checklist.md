# Next.js Production Checklist

A production checklist is a structured set of tasks used to verify that a Next.js application is ready for real users.

An application that works correctly in development is not automatically ready for production.

Production environments introduce additional requirements involving:

* Application stability.
* Security.
* Performance.
* Environment configuration.
* Database reliability.
* Authentication and authorization.
* Caching.
* Monitoring.
* Deployment.
* Recovery and maintenance.

A production checklist helps identify problems before they affect users.

This document provides a practical checklist for preparing, deploying, and maintaining a Next.js application.

# 🗁 Project Configuration

Before deployment, review the application configuration.

**Project structure**

* Keep application code organized.
* Separate reusable components from feature-specific components.
* Keep server-only utilities separate from client-side code.
* Avoid unnecessary dependencies.
* Remove unused files and packages.
* Keep configuration files consistent.

**Next.js configuration**

Review `next.config.ts`:

```tsx
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  poweredByHeader: false,
};

export default nextConfig;
```

Review the configuration for:

* Image optimization.
* Redirects.
* Rewrites.
* Security-related headers.
* Cache behavior.
* Output mode.
* Experimental features.
* External package configuration.

Do not add configuration options without understanding their behavior.

**Package configuration**

Verify that `package.json` contains the correct scripts:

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

Keep the package manager lockfile committed to the repository.

# 🗁 Production Build Verification

A production build verifies that the application can be compiled for deployment.

Install dependencies consistently:

```bash
npm ci
```

Run linting:

```bash
npm run lint
```

Run TypeScript checks:

```bash
npx tsc --noEmit
```

Run tests:

```bash
npm test
```

Create the production build:

```bash
npm run build
```

Inspect the build output and investigate:

* Compilation errors.
* Type errors.
* Missing modules.
* Incorrect imports.
* Unexpected route behavior.
* Large JavaScript bundles.
* Build-time environment variable problems.
* Unexpected static or dynamic rendering behavior.

Do not deploy an application with unresolved build errors.

# 🗁 Environment Variables

Environment variables must be configured correctly before production deployment.

Example:

```env
DATABASE_URL=your-production-database-url
AUTH_SECRET=your-production-auth-secret
API_SECRET=your-private-api-secret
NEXT_PUBLIC_APP_URL=https://example.com
```

Checklist:

* [ ] All required environment variables are configured.
* [ ] Production credentials are different from development credentials.
* [ ] Private secrets are not committed to Git.
* [ ] Private secrets are not exposed through browser code.
* [ ] `NEXT_PUBLIC_` variables contain only public values.
* [ ] Build-time variables are available during the build.
* [ ] Runtime variables are available to the production server.
* [ ] Environment-specific configuration is correct.
* [ ] Missing variables fail clearly rather than silently.

Validate required environment variables during application initialization.

Example:

```tsx
// lib/env.ts

import "server-only";

function requiredEnv(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(`Missing environment variable: ${name}`);
  }

  return value;
}

export const env = {
  databaseUrl: requiredEnv("DATABASE_URL"),
  authSecret: requiredEnv("AUTH_SECRET"),
};
```

Import this module only from server-side code.

# 🗁 Authentication and Authorization

Authentication and authorization are critical production concerns.

Authentication verifies a user's identity.

Authorization determines what the authenticated user is allowed to do.

Checklist:

* [ ] Authentication is implemented correctly.
* [ ] Passwords are securely hashed when password authentication is used.
* [ ] Sessions are generated and validated securely.
* [ ] Session expiration is configured.
* [ ] Logout invalidates the appropriate session.
* [ ] Sensitive cookies use appropriate security attributes.
* [ ] Protected pages verify access on the server.
* [ ] Protected API endpoints enforce authorization.
* [ ] Administrative operations require appropriate permissions.
* [ ] Role and ownership checks are enforced.
* [ ] Authentication secrets are stored securely.

Never rely exclusively on client-side route protection.

For example, hiding an administrative button does not prevent an unauthorized user from calling the underlying API endpoint directly.

Every sensitive server-side operation must enforce its own authorization requirements.

# 🗁 Security Configuration

Review the application for common security weaknesses.

**HTTP security**

* [ ] HTTPS is enabled.
* [ ] HTTP traffic redirects to HTTPS where appropriate.
* [ ] Security headers are configured.
* [ ] Cookies use appropriate security attributes.
* [ ] Sensitive responses use suitable cache policies.

**Application security**

* [ ] User input is validated on the server.
* [ ] Database queries use safe parameterization.
* [ ] Authentication and authorization are enforced.
* [ ] File uploads are validated.
* [ ] Sensitive information is not returned in API responses.
* [ ] Error messages do not expose internal implementation details.
* [ ] External API requests validate their responses.
* [ ] Rate limiting is applied to sensitive endpoints where appropriate.

**Dependency security**

* [ ] Dependencies are reviewed.
* [ ] Vulnerabilities are investigated.
* [ ] Unused packages are removed.
* [ ] Dependencies are updated through controlled changes.
* [ ] Lockfiles are maintained.

Check dependency vulnerabilities:

```bash
npm audit
```

Review the reported vulnerabilities and apply appropriate updates.

Do not blindly force dependency upgrades without evaluating compatibility.

# 🗁 HTTP Security Headers

Security headers instruct browsers how to handle application resources.

Common headers include:

| Header | Purpose |
| --- | --- |
| `Strict-Transport-Security` | Enforces HTTPS for future requests |
| `X-Content-Type-Options` | Prevents MIME-type sniffing |
| `Referrer-Policy` | Controls referrer information |
| `X-Frame-Options` | Restricts framing behavior |
| `Content-Security-Policy` | Controls permitted resource sources |
| `Permissions-Policy` | Restricts selected browser features |

Example Next.js configuration:

```tsx
import type { NextConfig } from "next";

const securityHeaders = [
  {
    key: "X-Content-Type-Options",
    value: "nosniff",
  },
  {
    key: "Referrer-Policy",
    value: "strict-origin-when-cross-origin",
  },
  {
    key: "X-Frame-Options",
    value: "SAMEORIGIN",
  },
];

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: securityHeaders,
      },
    ];
  },
};

export default nextConfig;
```

A Content Security Policy should be designed according to the application's scripts, styles, images, fonts, and external services.

Avoid applying a restrictive policy without testing it, because legitimate application resources may stop working.

# 🗁 Database Readiness

A production application must use a reliable database configuration.

Checklist:

* [ ] Production database is configured.
* [ ] Database credentials are correct.
* [ ] Network access is restricted appropriately.
* [ ] Database connections are managed efficiently.
* [ ] Connection pooling is configured where needed.
* [ ] Required migrations are applied.
* [ ] Database indexes are reviewed.
* [ ] Backups are configured.
* [ ] Restore procedures are tested.
* [ ] Database permissions follow least privilege.

Database migrations should be planned carefully.

A safe migration strategy should account for application versions that may run simultaneously during deployment.

For example, when renaming a database column:

* Add the new column.
* Update application code to support both columns.
* Migrate existing data.
* Verify the new implementation.
* Remove the old column in a later deployment.

This avoids breaking the currently running application during a transition.

# 🗁 Data Fetching and Error Handling

Review all data-fetching operations.

Checklist:

* [ ] Server-side requests handle failures.
* [ ] Loading states are implemented.
* [ ] Error states are implemented.
* [ ] Empty states are handled.
* [ ] Data validation is performed.
* [ ] Request timeouts are considered.
* [ ] External API failures are handled.
* [ ] Sensitive responses are not accidentally cached.
* [ ] Cache behavior is intentional.
* [ ] Revalidation works as expected.

Use appropriate error handling:

```tsx
export async function getProducts() {
  const response = await fetch(
    `${process.env.API_URL}/products`,
    {
      cache: "no-store",
    }
  );

  if (!response.ok) {
    throw new Error("Failed to fetch products");
  }

  return response.json();
}
```

The example uses `cache: "no-store"` because it assumes fresh data is required for each request.

For data that can be cached, select an appropriate caching and revalidation strategy instead.

# 🗁 Caching and Revalidation

Incorrect caching can cause stale data or expose information that should remain private.

Checklist:

* [ ] Public data is cached appropriately.
* [ ] Personalized data is isolated between users.
* [ ] Sensitive responses are not publicly cached.
* [ ] Cache invalidation is implemented.
* [ ] Tag-based revalidation is tested.
* [ ] Path-based revalidation is tested.
* [ ] CDN caching is configured appropriately.
* [ ] Multi-instance cache consistency is understood.

Example:

```tsx
await fetch("https://api.example.com/products", {
  next: {
    revalidate: 300,
    tags: ["products"],
  },
});
```

This requests time-based revalidation after the specified interval.

For tag-based invalidation:

```tsx
import { revalidateTag } from "next/cache";

export async function refreshProducts() {
  revalidateTag("products", "max");
}
```

The `"max"` profile uses stale-while-revalidate behavior.

For immediate expiration in a Server Action, `updateTag()` may be more appropriate.

Choose the invalidation strategy according to the consistency requirements of the application.

# 🗁 Performance Optimization

A production application should provide responsive user experiences.

Checklist:

* [ ] Large dependencies are reviewed.
* [ ] Unnecessary Client Components are avoided.
* [ ] Client Component boundaries are intentional.
* [ ] Images are optimized.
* [ ] Fonts are optimized.
* [ ] Code splitting is configured where beneficial.
* [ ] Heavy components are loaded when needed.
* [ ] Rendering performance is measured.
* [ ] Unnecessary re-renders are investigated.
* [ ] Caching is used appropriately.
* [ ] Third-party scripts are reviewed.

Use the Next.js Image component for image optimization where appropriate:

```tsx
import Image from "next/image";

export default function ProductImage() {
  return (
    <Image
      src="/products/product-1.jpg"
      alt="Product image"
      width={600}
      height={400}
    />
  );
}
```

Verify that image optimization works correctly in the production hosting environment.

# 🗁 Core Web Vitals

Core Web Vitals are metrics used to evaluate important aspects of user experience.

The main metrics are:

| Metric | Measures | Good threshold |
| --- | --- | --- |
| LCP | Largest Contentful Paint | ≤ 2.5 seconds |
| INP | Interaction to Next Paint | ≤ 200 milliseconds |
| CLS | Cumulative Layout Shift | ≤ 0.1 |

These thresholds represent the recommended good-performance ranges at the 75th percentile of page visits.

**LCP**

Measures how quickly the largest visible content element renders.

Improve LCP through:

* Optimized images.
* Fast server responses.
* Efficient critical resource loading.
* Reduced render-blocking resources.

**INP**

Measures responsiveness to user interactions.

Improve INP through:

* Reducing long JavaScript tasks.
* Avoiding unnecessary main-thread work.
* Optimizing event handlers.
* Limiting expensive rendering operations.

**CLS**

Measures unexpected layout shifts.

Improve CLS through:

* Defining image dimensions.
* Reserving space for dynamic content.
* Avoiding unexpected layout changes.
* Loading fonts carefully.

Measure real user performance instead of relying exclusively on local development results.

# 🗁 Accessibility

Accessibility ensures that people with different abilities can use the application.

Checklist:

* [ ] Semantic HTML is used.
* [ ] Images have meaningful alternative text.
* [ ] Form fields have accessible labels.
* [ ] Keyboard navigation works.
* [ ] Focus indicators are visible.
* [ ] Buttons and links have meaningful names.
* [ ] Dialogs manage focus appropriately.
* [ ] Color contrast is sufficient.
* [ ] Error messages are accessible.
* [ ] Dynamic updates are communicated appropriately.
* [ ] Reduced-motion preferences are respected where relevant.

Test the application using keyboard navigation and assistive technologies.

Accessibility should be integrated into development rather than treated as a final cosmetic task.

# 🗁 Responsive Design and Browser Compatibility

Verify that the application works across common screen sizes and browsers.

Checklist:

* [ ] Mobile layouts work correctly.
* [ ] Tablet layouts work correctly.
* [ ] Desktop layouts work correctly.
* [ ] Navigation is usable on small screens.
* [ ] Forms are usable on touch devices.
* [ ] Images scale correctly.
* [ ] Text does not overflow.
* [ ] Important content remains accessible.
* [ ] Supported browsers are tested.
* [ ] Browser-specific issues are investigated.

Test actual devices when possible, especially for critical user workflows.

# 🗁 Testing Strategy

A production application should have a testing strategy that covers multiple levels.

**Unit testing**

Tests individual functions and utilities.

Examples:

* Validation functions.
* Formatting utilities.
* Data transformation functions.
* Business logic.

**Component testing**

Tests individual React components.

Examples:

* Form validation messages.
* Button interactions.
* Conditional rendering.
* Loading states.

**Integration testing**

Tests how different parts of the application work together.

Examples:

* API and database integration.
* Authentication workflows.
* Form submission.
* Server Action behavior.

**End-to-end testing**

Tests complete user journeys.

Examples:

* User registration.
* Login and logout.
* Product search.
* Checkout.
* Administrative operations.

Checklist:

* [ ] Important business logic has unit tests.
* [ ] Critical components have tests.
* [ ] API integrations are tested.
* [ ] Authentication workflows are tested.
* [ ] Critical user journeys have E2E coverage.
* [ ] Production build is tested.
* [ ] Tests run in CI before production deployment.

# 🗁 Deployment Configuration

Verify the deployment environment before releasing the application.

Checklist:

* [ ] Production build succeeds.
* [ ] Correct Node.js version is selected.
* [ ] Required environment variables are configured.
* [ ] Application start command is correct.
* [ ] Port and hostname configuration are correct.
* [ ] Domain is configured.
* [ ] HTTPS is enabled.
* [ ] Reverse proxy is configured where needed.
* [ ] Health checks are available.
* [ ] Deployment logs are accessible.
* [ ] Rollback procedure is documented.

For Docker deployments:

* [ ] Dockerfile builds successfully.
* [ ] Multi-stage builds are configured where appropriate.
* [ ] `.dockerignore` excludes unnecessary files.
* [ ] Containers run as non-root users.
* [ ] Runtime secrets are supplied securely.
* [ ] Persistent storage is configured where required.
* [ ] Image versions are tracked.

# 🗁 CI/CD Pipeline

Continuous Integration and Continuous Deployment automate the process of validating and releasing application changes.

A typical pipeline:

```text
       Code Changes
            |
            v
       Git Push
            |
            v
       CI Pipeline
            |
     +------+------+
     |             |
     v             v
   Lint          Tests
     |             |
     +------+------+
            |
            v
      Type Checking
            |
            v
      Production Build
            |
            v
      Preview Deploy
            |
            v
       Code Review
            |
            v
      Production Deploy
            |
            v
        Monitoring
```

Checklist:

* [ ] CI runs on pull requests.
* [ ] Linting is automated.
* [ ] Type checking is automated.
* [ ] Tests are automated.
* [ ] Production builds are verified.
* [ ] Deployment secrets are protected.
* [ ] Preview deployments are available where appropriate.
* [ ] Production deployment requires appropriate approval.
* [ ] Deployment failures are reported.
* [ ] Rollback procedures are available.

# 🗁 Monitoring and Logging

Production monitoring helps identify problems that may not appear during development.

Checklist:

* [ ] Application errors are monitored.
* [ ] Server logs are accessible.
* [ ] Request failures are tracked.
* [ ] Response times are measured.
* [ ] Database performance is monitored.
* [ ] Resource usage is monitored.
* [ ] Deployment failures are tracked.
* [ ] Critical alerts are configured.
* [ ] Logs avoid sensitive information.
* [ ] Health checks are monitored.

A simple health endpoint:

```tsx
// app/api/health/route.ts

import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({
    status: "ok",
    timestamp: new Date().toISOString(),
  });
}
```

A health endpoint can help verify that the application is responding.

For more advanced environments, implement separate readiness and liveness checks when the infrastructure requires them.

# 🗁 Backup and Recovery

A production application needs a recovery strategy.

Checklist:

* [ ] Database backups are configured.
* [ ] Backup retention is defined.
* [ ] Backup restoration is tested.
* [ ] Important uploaded files are backed up.
* [ ] Deployment artifacts can be recovered.
* [ ] Previous application versions are available.
* [ ] Recovery responsibilities are documented.
* [ ] Recovery objectives are defined.

Two important concepts:

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

For example, an RPO of one hour means the organization aims to lose no more than one hour of data.

**Recovery Time Objective (RTO)**

The maximum acceptable time required to restore the service after an incident.

For example, an RTO of two hours means the service should be restored within two hours.

Define these objectives according to the application's business requirements.

# 🗁 Final Production Checklist

Use this checklist before releasing a Next.js application.

**Application**

* [ ] Project structure is clean.
* [ ] Production configuration is reviewed.
* [ ] No unresolved build errors remain.
* [ ] No unnecessary dependencies remain.
* [ ] Routes and layouts work correctly.

**Environment**

* [ ] Production environment variables are configured.
* [ ] Secrets are protected.
* [ ] Database connections work.
* [ ] External services are configured.

**Security**

* [ ] Authentication works correctly.
* [ ] Authorization is enforced server-side.
* [ ] Sensitive endpoints are protected.
* [ ] Input validation is implemented.
* [ ] HTTPS is enabled.
* [ ] Security headers are reviewed.
* [ ] Dependencies are checked for vulnerabilities.

**Performance**

* [ ] Images are optimized.
* [ ] Fonts are optimized.
* [ ] JavaScript bundles are reviewed.
* [ ] Caching behavior is intentional.
* [ ] Core Web Vitals are measured.
* [ ] Responsive layouts are tested.

**Quality**

* [ ] Unit tests pass.
* [ ] Component tests pass.
* [ ] Integration tests pass.
* [ ] Critical E2E tests pass.
* [ ] Accessibility is reviewed.
* [ ] Browser compatibility is tested.

**Deployment**

* [ ] Production build succeeds.
* [ ] Domain configuration is correct.
* [ ] HTTPS works.
* [ ] Health checks work.
* [ ] Deployment logs are accessible.
* [ ] Rollback is possible.

**Operations**

* [ ] Monitoring is configured.
* [ ] Error reporting is configured.
* [ ] Database backups are enabled.
* [ ] Recovery procedures are documented.
* [ ] Alerts are configured.

# 🗁 Common Production Mistakes

**Exposing private environment variables**

Using `NEXT_PUBLIC_` for private credentials can expose them in browser bundles.

**Relying only on client-side authorization**

Hiding protected UI does not prevent unauthorized server requests.

**Using development configuration in production**

Development settings may have different performance, security, and caching behavior.

**Ignoring cache behavior**

Incorrect caching can expose personalized data or serve stale content.

**Deploying without testing**

A successful deployment does not guarantee that every user workflow works correctly.

**Ignoring database backups**

A running application without a recovery strategy is vulnerable to permanent data loss.

**Assuming local files are persistent**

Some hosting platforms use ephemeral filesystems. Important uploads should use appropriate persistent storage.

**Ignoring monitoring**

Without monitoring, production problems may remain undetected until users report them.

# 🗁 Practical Exercises

**Exercise: Production Readiness Audit**

* Review an existing Next.js project.
* Run linting and type checks.
* Build the application.
* Review environment variables.
* Inspect authentication and authorization.
* Identify security and performance issues.
* Document the required fixes.

**Exercise: Security Audit**

* Review API endpoints.
* Test protected routes.
* Verify server-side authorization.
* Inspect browser bundles.
* Check security headers.
* Review dependency vulnerabilities.

**Exercise: Performance Audit**

* Run Lighthouse.
* Measure LCP, INP, and CLS.
* Inspect JavaScript bundles.
* Review image optimization.
* Identify slow requests.
* Improve the most important bottlenecks.

**Exercise: Production Deployment Audit**

* Deploy to a staging environment.
* Configure production-like environment variables.
* Test database connectivity.
* Verify custom domain configuration.
* Test HTTPS.
* Inspect logs.
* Test the rollback procedure.

**Exercise: Recovery Planning**

* Define an RPO.
* Define an RTO.
* Configure database backups.
* Restore a backup in a test environment.
* Document the recovery procedure.

# 🗁 Key Takeaways

* Production readiness requires more than a successful build.
* Environment variables and secrets must be managed securely.
* Authentication and authorization must be enforced server-side.
* Database migrations, backups, and recovery plans are essential.
* Caching must be designed around data consistency and privacy.
* Performance should be measured using real user metrics.
* Accessibility and responsive behavior must be tested.
* Automated testing and CI/CD reduce deployment risk.
* Monitoring and logging help detect production issues.
* Rollback and recovery strategies improve application reliability.
* A structured production checklist helps teams release applications confidently.
