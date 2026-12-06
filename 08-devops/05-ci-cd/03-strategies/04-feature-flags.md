# Feature Flags

Feature flags, also called feature toggles, are a software development technique that allows developers to enable or disable application functionality without deploying a new application version.

A feature flag controls whether a particular feature is available at runtime.

Instead of permanently connecting feature availability to application deployment, developers can separate code deployment from feature release.

This makes it possible to deploy code safely, test functionality with selected users, gradually release new capabilities, and disable problematic features without immediately rolling back the entire application.

# 🗁 Understanding Feature Flags

### 🖆 What Are Feature Flags?

A feature flag is a conditional configuration that determines whether an application feature should be active.

Example:

```javascript
const featureEnabled = true;

if (featureEnabled) {
  console.log("New dashboard is enabled");
} else {
  console.log("Using the existing dashboard");
}
```

When `featureEnabled` is `true`, the new dashboard functionality is available.

When it is `false`, the application follows the alternative behavior.

### 🖆 Why Use Feature Flags?

Feature flags separate software deployment from feature release.

Benefits include:

* Gradual feature releases.
* Controlled user exposure.
* Quick feature disabling.
* Production testing.
* A/B testing.
* Reduced release risk.
* Easier experimentation.
* Independent feature management.

### 🖆 Feature Flag Architecture

```mermaid id="b2m7kv"
flowchart TD
    U["User Request"] --> A["Application"]
    A --> F["Feature Flag Evaluation"]
    F --> C{"Feature Enabled?"}
    C -->|Yes| N["New Feature"]
    C -->|No| O["Existing Behavior"]
    N --> R["Response"]
    O --> R
```

The application evaluates the flag before executing the corresponding feature logic.

# 🗁 Feature Flag Lifecycle

### 🖆 Define a Feature Flag

Create a uniquely named flag.

Example:

```text
new-dashboard
```

The flag should have a clear purpose and an intended removal or review date.

### 🖆 Implement Conditional Behavior

Add the flag evaluation to the application.

```javascript
if (featureFlags.newDashboard) {
  renderNewDashboard();
} else {
  renderLegacyDashboard();
}
```

### 🖆 Deploy the Application

Deploy the application containing both the new and existing behavior.

The new feature can remain disabled initially.

### 🖆 Enable for Selected Users

Enable the flag for internal users, testers, or a limited group.

### 🖆 Monitor the Feature

Observe:

* Application errors.
* Performance.
* User interactions.
* Business outcomes.
* Feature adoption.

### 🖆 Gradually Release

Increase the number of users who can access the feature.

### 🖆 Remove the Feature Flag

After the new implementation becomes permanent, remove the obsolete flag and unnecessary alternative code.

# 🗁 Types of Feature Flags

Different feature flags support different release and operational requirements.

### 🖆 Release Flags

Release flags control whether a new feature is available.

Example:

```javascript
const flags = {
  newCheckout: false
};

if (flags.newCheckout) {
  showNewCheckout();
} else {
  showOldCheckout();
}
```

A release flag allows the code to be deployed before the feature becomes publicly available.

### 🖆 Operational Flags

Operational flags control application behavior during runtime.

Examples:

* Disable expensive background processing.
* Enable a fallback service.
* Reduce optional processing.
* Disable a resource-intensive feature.

Operational flags are useful during incidents.

### 🖆 Experiment Flags

Experiment flags expose different application experiences to different user groups.

Example:

```text
Group A → Checkout Design A
Group B → Checkout Design B
```

The team can compare conversion rates and user behavior.

### 🖆 Permission Flags

Permission flags control access to specific capabilities.

Examples:

* Premium functionality.
* Enterprise features.
* Beta access.
* Internal administration tools.

Authorization must still be enforced on the server. A client-side feature flag is not a security boundary.

### 🖆 Kill Switches

A kill switch quickly disables a feature when it causes problems.

Example:

```javascript
if (flags.paymentProcessingEnabled) {
  processPayment();
} else {
  return {
    error: "Payment processing is temporarily unavailable"
  };
}
```

A kill switch is particularly useful for functionality that can affect critical business operations.

# 🗁 Feature Flag Strategies

### 🖆 Global Feature Toggle

A feature is enabled or disabled for every user.

```text
Feature: New Dashboard

Enabled: Yes
Users: Everyone
```

This is the simplest flag strategy.

### 🖆 User-Based Toggle

A feature is enabled for specific users.

```javascript
function isFeatureEnabled(user) {
  return user.id === "user-123";
}
```

This can support internal testing and controlled beta access.

### 🖆 Percentage-Based Rollout

A feature is enabled for a percentage of users.

Example:

```text
Stage 1:  5%
Stage 2: 10%
Stage 3: 25%
Stage 4: 50%
Stage 5: 100%
```

A stable user assignment is important so users do not randomly switch between experiences.

### 🖆 Role-Based Toggle

A feature is enabled according to a user's application role.

```javascript
function isFeatureEnabled(user) {
  return ["admin", "beta-tester"].includes(user.role);
}
```

The flag controls feature visibility, while backend authorization independently validates permissions.

### 🖆 Environment-Based Toggle

A feature can be enabled in development or staging but disabled in production.

```javascript
const flags = {
  experimentalEditor:
    process.env.NODE_ENV !== "production"
};
```

Environment-based configuration is useful for testing experimental functionality before release.

# 🗁 Feature Flags in JavaScript

Feature flags can be implemented using application configuration, environment variables, databases, or dedicated feature management services.

### 🖆 Basic Implementation

```javascript
const featureFlags = {
  newDashboard: true,
  darkMode: false,
  betaSearch: true
};

function renderDashboard() {
  if (featureFlags.newDashboard) {
    return "New Dashboard";
  }

  return "Legacy Dashboard";
}

console.log(renderDashboard());
```

### 🖆 Environment Variables

A simple application can use environment variables for feature configuration.

```env
FEATURE_NEW_DASHBOARD=true
FEATURE_BETA_SEARCH=false
```

Read the configuration:

```javascript
const featureFlags = {
  newDashboard:
    process.env.FEATURE_NEW_DASHBOARD === "true",

  betaSearch:
    process.env.FEATURE_BETA_SEARCH === "true"
};
```

Environment variables are suitable for simple deployment-level toggles.

They are not ideal for per-user targeting or dynamic updates without application configuration reloads.

### 🖆 Centralized Feature Flag Module

Instead of accessing environment variables throughout the application, create a centralized module.

```javascript
export const featureFlags = {
  newDashboard:
    process.env.FEATURE_NEW_DASHBOARD === "true",

  betaSearch:
    process.env.FEATURE_BETA_SEARCH === "true"
};
```

Use it in application code:

```javascript
import { featureFlags } from "./feature-flags.js";

if (featureFlags.newDashboard) {
  console.log("New dashboard enabled");
}
```

Centralization makes flags easier to manage, test, and eventually replace with a dedicated feature management service.

# 🗁 Feature Flags in Node.js

A Node.js backend can evaluate feature flags before executing application functionality.

### 🖆 Feature Flag Configuration

```javascript
const featureFlags = {
  newCheckout: process.env.NEW_CHECKOUT === "true",
  newSearch: process.env.NEW_SEARCH === "true"
};

export default featureFlags;
```

### 🖆 Express Route Example

```javascript
import express from "express";
import featureFlags from "./feature-flags.js";

const app = express();

app.get("/checkout", (req, res) => {
  if (featureFlags.newCheckout) {
    return res.json({
      checkout: "new"
    });
  }

  return res.json({
    checkout: "legacy"
  });
});

app.listen(3000);
```

### 🖆 Middleware-Based Feature Control

Feature flag evaluation can be encapsulated in middleware.

```javascript
function requireFeature(featureName) {
  return (req, res, next) => {
    if (!featureFlags[featureName]) {
      return res.status(404).json({
        message: "Feature not available"
      });
    }

    next();
  };
}
```

Apply middleware:

```javascript
app.get(
  "/api/new-search",
  requireFeature("newSearch"),
  (req, res) => {
    res.json({
      message: "New search endpoint"
    });
  }
);
```

The feature flag should be evaluated on the server for backend functionality. Sensitive operations must also use normal authentication and authorization checks.

# 🗁 Feature Flags in React

Feature flags can control which components or experiences are rendered.

### 🖆 Simple Feature Flag

```jsx
const featureFlags = {
  newDashboard: true
};

function Dashboard() {
  if (featureFlags.newDashboard) {
    return <NewDashboard />;
  }

  return <LegacyDashboard />;
}
```

### 🖆 Environment-Based Feature Flag

```env
VITE_NEW_DASHBOARD=true
```

Read it in a Vite application:

```javascript
export const featureFlags = {
  newDashboard:
    import.meta.env.VITE_NEW_DASHBOARD === "true"
};
```

Use it:

```jsx
import { featureFlags } from "./feature-flags";

function Dashboard() {
  return featureFlags.newDashboard
    ? <NewDashboard />
    : <LegacyDashboard />;
}
```

Environment variables exposed to browser applications are public configuration. They must never contain API secrets, credentials, or private server configuration.

### 🖆 Feature Flag with React Context

React Context can provide feature configuration to multiple components.

```jsx
import { createContext, useContext } from "react";

const FeatureFlagContext = createContext({});

export function FeatureFlagProvider({ children }) {
  const flags = {
    newDashboard: true,
    betaSearch: false
  };

  return (
    <FeatureFlagContext.Provider value={flags}>
      {children}
    </FeatureFlagContext.Provider>
  );
}

export function useFeatureFlag(name) {
  const flags = useContext(FeatureFlagContext);

  return Boolean(flags[name]);
}
```

Use the custom hook:

```jsx
function Dashboard() {
  const enabled = useFeatureFlag("newDashboard");

  return enabled
    ? <NewDashboard />
    : <LegacyDashboard />;
}
```

This example uses static configuration. A production implementation may load flag values from a remote provider and handle loading, errors, caching, and updates.

# 🗁 Feature Flags in CI/CD

Feature flags allow application code to be deployed without immediately enabling new functionality.

This separates the deployment pipeline from the feature release process.

### 🖆 Deployment Without Feature Activation

```mermaid id="g0xv98"
flowchart TD
    A["Developer Writes Feature"] --> B["Commit Code"]
    B --> C["CI Build and Tests"]
    C --> D["Deploy Application"]
    D --> E["Feature Remains Disabled"]
    E --> F["Validate in Production"]
    F --> G["Enable Feature Flag"]
    G --> H["Monitor User Impact"]
```

### 🖆 Example Release Process

1. Implement the new feature behind a flag.
2. Run unit and integration tests.
3. Deploy the application with the flag disabled.
4. Validate the deployment.
5. Enable the feature for internal users.
6. Monitor application behavior.
7. Increase user exposure.
8. Enable the feature for everyone.
9. Remove the temporary flag and obsolete code.

### 🖆 Feature Flags and Deployment Strategies

Feature flags complement other deployment strategies.

| Strategy | Relationship with Feature Flags |
|---|---|
| Blue-green | Enable a feature after switching environments |
| Canary | Enable a feature for selected canary users |
| Rolling deployment | Keep behavior consistent while instances update |
| Continuous deployment | Deploy frequently while controlling feature exposure |

Feature flags control functionality, while deployment strategies control how application versions reach production.

# 🗁 Feature Flags and A/B Testing

A/B testing compares different versions of a feature to understand their impact on users.

Feature flags can assign users to different experimental groups.

### 🖆 A/B Testing Example

```text
Experiment: Checkout Design

Group A:
50% of users
Old checkout

Group B:
50% of users
New checkout
```

### 🖆 User Assignment

```javascript
function getExperimentGroup(userId) {
  let hash = 0;

  for (const char of userId) {
    hash = (hash * 31 + char.charCodeAt(0)) >>> 0;
  }

  return hash % 2 === 0 ? "A" : "B";
}
```

Use the assignment:

```javascript
function getCheckoutVersion(userId) {
  const group = getExperimentGroup(userId);

  return group === "A"
    ? "legacy"
    : "new";
}
```

A deterministic assignment keeps a user in the same group across requests, assuming the assignment algorithm and user identifier remain stable.

### 🖆 Experiment Metrics

Measure relevant outcomes, such as:

* Conversion rate.
* Checkout completion.
* Revenue per user.
* User engagement.
* Error rate.
* Average task completion time.

A/B testing requires appropriate experiment design, representative samples, and statistical analysis. A simple 50/50 split does not automatically produce statistically valid conclusions.

# 🗁 Feature Flag Management Platforms

Dedicated feature management platforms provide centralized flag configuration, targeting, evaluation, and monitoring.

Examples include:

* <Entity value="LaunchDarkly" category="software" disambig="Feature management and feature flag platform"/>.
* <Entity value="Unleash" category="software" disambig="Open-source feature management platform"/>.
* <Entity value="Flagsmith" category="software" disambig="Feature flag and remote configuration platform"/>.
* <Entity value="ConfigCat" category="software" disambig="Feature flag management service"/>.
* <Entity value="OpenFeature" category="software" disambig="Vendor-neutral feature flag evaluation standard and ecosystem"/>.

### 🖆 Common Capabilities

Feature management platforms may provide:

* Centralized flag management.
* User and organization targeting.
* Percentage-based rollout.
* Environment-specific configuration.
* Remote configuration updates.
* Experimentation support.
* Audit logs.
* SDK integrations.
* Feature evaluation metrics.

### 🖆 Local vs Remote Feature Flags

| Local Configuration | Remote Management |
|---|---|
| Stored in application configuration | Managed by an external service |
| Usually requires deployment or reload | Can update dynamically |
| Simple to implement | Supports advanced targeting |
| Limited centralized control | Centralized management |
| Suitable for basic flags | Suitable for complex release management |

# 🗁 Feature Flag Security

Feature flags are configuration controls, not security mechanisms.

### 🖆 Never Trust Client-Side Flags

A browser user can inspect and modify client-side JavaScript.

Therefore, hiding an administrative button with a feature flag does not prevent direct API access.

Always enforce authorization on the server.

### 🖆 Protect Flag Management

Only authorized users should be able to modify production feature flags.

Use:

* Role-based access control.
* Strong authentication.
* Audit logging.
* Approval workflows.
* Environment-specific permissions.

### 🖆 Avoid Sensitive Configuration

Do not store secrets in feature flag values.

Examples of sensitive information include:

* API keys.
* Database credentials.
* Private tokens.
* Encryption keys.
* Passwords.

Use an appropriate secrets management system for sensitive values.

### 🖆 Define Safe Defaults

Applications should define predictable behavior when a feature flag provider is unavailable.

For example, a critical experimental feature may default to disabled.

The correct fallback depends on the feature's operational requirements.

# 🗁 Feature Flag Technical Challenges

### 🖆 Flag Proliferation

As an application grows, developers may create many flags and forget to remove obsolete ones.

This increases complexity and makes application behavior harder to understand.

### 🖆 Conditional Complexity

Multiple feature flags can produce complicated combinations.

Example:

```javascript
if (newCheckout && betaPayments && newPricing) {
  // New checkout behavior
}
```

Testing all combinations can become difficult.

### 🖆 Configuration Consistency

Different application instances may temporarily use different flag configurations.

This can create inconsistent behavior during deployments.

### 🖆 Provider Availability

A remote feature flag service may become unavailable.

Applications should use caching, sensible defaults, and appropriate timeout behavior.

### 🖆 Performance Overhead

Repeated remote flag evaluations can increase latency.

Use local SDK evaluation, caching, or batched configuration retrieval where supported.

### 🖆 Flag Lifecycle Management

Temporary flags can become permanent accidental dependencies.

Each flag should have an owner, purpose, creation date, and removal plan.

# 🗁 Feature Flag Best Practices

### 🖆 Use Meaningful Names

Choose descriptive flag names.

Good examples:

```text
new-checkout-flow
enable-beta-search
payment-provider-fallback
```

Avoid ambiguous names such as:

```text
flag1
test-feature
new-feature
```

### 🖆 Define Flag Ownership

Assign responsibility for reviewing and removing each flag.

### 🖆 Set Expiration or Review Dates

Temporary release flags should have planned removal dates.

### 🖆 Centralize Evaluation

Use a shared feature management module or SDK rather than scattering configuration logic throughout the application.

### 🖆 Test Both Flag States

Test the enabled and disabled behavior.

For important flags, test fallback behavior and provider failures as well.

### 🖆 Monitor Feature Impact

Track errors, latency, usage, and business outcomes after enabling a feature.

### 🖆 Separate Flags by Purpose

Do not use one flag for unrelated functionality.

### 🖆 Protect Critical Operations

Use server-side authorization and independent safety controls for sensitive operations.

### 🖆 Remove Obsolete Flags

Delete old flags and unused code paths after the feature becomes permanent.

# 🗁 Practical Exercises

### 🖆 Exercise: Basic Feature Flag

1. Create a Node.js application.
2. Define a feature flag configuration.
3. Implement a new feature behind a flag.
4. Disable the flag.
5. Verify the old behavior.
6. Enable the flag.
7. Verify the new behavior.

### 🖆 Exercise: Environment-Based Flags

1. Create development, staging, and production configurations.
2. Define a feature flag for each environment.
3. Enable the feature in development.
4. Test it in staging.
5. Keep it disabled in production.
6. Verify environment-specific behavior.

### 🖆 Exercise: React Feature Flags

1. Create a React application.
2. Implement a legacy dashboard.
3. Implement a new dashboard.
4. Create a feature flag context.
5. Switch between the dashboards.
6. Add a test for both states.
7. Verify that the application renders correctly.

### 🖆 Exercise: Percentage-Based Rollout

1. Create a stable user identifier.
2. Implement deterministic user assignment.
3. Assign users to stable and experimental groups.
4. Start with a small experimental group.
5. Measure feature performance.
6. Increase exposure.
7. Record experiment results.

### 🖆 Exercise: Kill Switch

1. Implement an optional application feature.
2. Add a runtime flag to control it.
3. Simulate a feature failure.
4. Disable the feature.
5. Verify that the application remains available.
6. Confirm that unrelated functionality continues working.

### 🖆 Exercise: Feature Flag Cleanup

1. Create several temporary flags.
2. Assign owners and review dates.
3. Enable selected features permanently.
4. Remove obsolete flags.
5. Delete unnecessary alternative code.
6. Run the complete test suite.

# 🗁 Key Takeaways

* Feature flags control application functionality independently of deployment.
* Release flags support controlled feature activation.
* Operational flags help manage application behavior during incidents.
* Experiment flags support A/B testing.
* Permission-related flags must not replace server-side authorization.
* Kill switches can disable problematic functionality quickly.
* Percentage-based rollout gradually exposes features to users.
* Feature flags complement canary, blue-green, and rolling deployments.
* Centralized management platforms support advanced targeting and remote updates.
* Safe defaults, caching, and monitoring improve reliability.
* Obsolete flags should be removed to prevent unnecessary application complexity.
