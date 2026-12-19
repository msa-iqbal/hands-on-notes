# Engineering Best Practices

Software engineering best practices are established principles, techniques, and workflows that help developers build software that is reliable, maintainable, secure, scalable, and efficient.

They provide a consistent foundation for making engineering decisions throughout the software development lifecycle.

Good engineering is not simply about writing code that works. It is about building systems that continue working correctly as requirements, teams, infrastructure, and technology evolve.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* Core software engineering principles.
* How to maintain code quality and consistency.
* Best practices for architecture and system design.
* Dependency and configuration management.
* Security and performance considerations.
* Testing, documentation, and code review practices.
* Deployment, monitoring, and operational excellence.
* How to establish an engineering culture.

# 🗁 Core Engineering Principles

### 🖆 Keep It Simple

Simplicity reduces unnecessary complexity and makes systems easier to understand.

Prefer straightforward solutions over complicated abstractions when both satisfy the requirements.

Example of unnecessary complexity:

```typescript
function getIsEligible(value: boolean): boolean {
  if (value === true) {
    return true;
  }

  return false;
}
```

Simpler implementation:

```typescript
function getIsEligible(value: boolean): boolean {
  return value;
}
```

Simplicity does not mean ignoring necessary complexity. It means avoiding complexity that provides no meaningful benefit.

### 🖆 Don't Repeat Yourself (DRY)

DRY encourages developers to maintain a single authoritative representation of knowledge.

Repeated business rules can become inconsistent when requirements change.

Instead of:

```typescript
function calculateOrderTax(amount: number): number {
  return amount * 0.15;
}

function calculateInvoiceTax(amount: number): number {
  return amount * 0.15;
}
```

Use:

```typescript
function calculateTax(amount: number): number {
  return amount * 0.15;
}

function calculateOrderTax(amount: number): number {
  return calculateTax(amount);
}

function calculateInvoiceTax(amount: number): number {
  return calculateTax(amount);
}
```

Avoid excessive abstraction, however. Two similar code fragments are not necessarily duplicates if they represent independent business concepts.

### 🖆 You Aren't Gonna Need It (YAGNI)

YAGNI means implementing functionality when it is actually required rather than speculatively building features for hypothetical future requirements.

Avoid:

* Unnecessary configuration options.
* Premature plugin architectures.
* Unused abstractions.
* Overly generic frameworks.
* Features without a validated requirement.

Implement the simplest solution that satisfies current requirements while keeping reasonable extension points.

### 🖆 Separation of Concerns

Each component should have a clearly defined responsibility.

For example:

```mermaid
flowchart TD
    A["HTTP Request"] --> B["Controller"]
    B --> C["Application Service"]
    C --> D["Repository"]
    D --> E["Database"]

    C --> F["Business Rules"]
```

* Controller handles HTTP communication.
* Application service coordinates use cases.
* Business logic enforces domain rules.
* Repository manages persistence.

This separation makes components easier to test, maintain, and replace.

### 🖆 Principle of Least Surprise

A component should behave in a way that users and developers reasonably expect.

Examples:

* A function named `getUser()` should not unexpectedly delete records.
* A read-only endpoint should not modify business data.
* A configuration option should have a documented meaning.
* Errors should communicate what actually failed.

Predictable behavior reduces integration errors.

# 🗁 Code Quality Practices

### 🖆 Write Readable Code

Readable code reduces the time required to understand and modify a system.

Use:

* Meaningful variable names.
* Small, focused functions.
* Consistent formatting.
* Clear control flow.
* Explicit types.
* Appropriate comments.
* Consistent error handling.

Example:

```typescript
interface Order {
  total: number;
  status: "pending" | "paid" | "cancelled";
}

function canProcessOrder(order: Order): boolean {
  return order.status === "pending" && order.total > 0;
}
```

### 🖆 Follow Consistent Naming Conventions

Use consistent naming across the codebase.

| Element | Example |
|---|---|
| Variables | `userName` |
| Functions | `calculateTotal()` |
| Classes | `UserService` |
| Interfaces | `PaymentProvider` |
| Constants | `MAX_RETRIES` |
| Files | `user-service.ts` |
| Database tables | `users` |
| Database columns | `created_at` |

Follow the conventions of the language, framework, and existing project.

### 🖆 Keep Functions Focused

A function should perform one coherent operation.

Avoid functions that validate input, access databases, send emails, and format HTTP responses simultaneously.

Prefer:

```typescript
async function createUser(
  input: CreateUserInput
): Promise<User> {
  const validatedInput = validateUser(input);
  const user = await userRepository.create(validatedInput);

  await notificationService.sendWelcomeEmail(user);

  return user;
}
```

Each delegated operation should have a well-defined responsibility.

### 🖆 Avoid Premature Optimization

Optimize based on evidence rather than assumptions.

A practical process:

1. Establish a performance baseline.
2. Identify the bottleneck.
3. Profile the relevant code.
4. Apply a targeted optimization.
5. Measure the result.
6. Verify that correctness is preserved.

Optimization without measurement can increase complexity without improving performance.

# 🗁 Architecture and Design Practices

### 🖆 Choose Architecture Based on Requirements

Architecture should match the problem being solved.

Common architectural styles include:

* Monolithic architecture.
* Modular monolith.
* Layered architecture.
* Hexagonal architecture.
* Clean architecture.
* Microservices architecture.
* Event-driven architecture.

A modular monolith can be an excellent starting point when a distributed system is not yet justified.

### 🖆 Establish Clear Boundaries

Separate business capabilities into meaningful modules.

Example:

```text
src/
├── modules/
│   ├── users/
│   │   ├── user.controller.ts
│   │   ├── user.service.ts
│   │   ├── user.repository.ts
│   │   └── user.types.ts
│   ├── orders/
│   │   ├── order.controller.ts
│   │   ├── order.service.ts
│   │   ├── order.repository.ts
│   │   └── order.types.ts
│   └── payments/
│       ├── payment.controller.ts
│       ├── payment.service.ts
│       └── payment.types.ts
├── shared/
├── infrastructure/
└── main.ts
```

Modules should expose intentional interfaces rather than allowing unrestricted access to internal implementation details.

### 🖆 Depend on Abstractions

High-level business logic should not be tightly coupled to infrastructure implementations.

Example:

```typescript
interface PaymentGateway {
  charge(amount: number): Promise<void>;
}

class CheckoutService {
  constructor(
    private readonly paymentGateway: PaymentGateway
  ) {}

  async checkout(amount: number): Promise<void> {
    await this.paymentGateway.charge(amount);
  }
}
```

The payment implementation can change without requiring the checkout service to understand provider-specific details.

### 🖆 Avoid Overengineering

Overengineering introduces complexity that exceeds actual requirements.

Common examples:

* Creating abstractions for one simple operation without a clear need.
* Introducing microservices for a small application.
* Building a custom framework when an established library is sufficient.
* Creating unnecessary inheritance hierarchies.
* Supporting hypothetical use cases without evidence.

Choose designs based on measurable requirements and expected change.

# 🗁 Testing and Verification Practices

### 🖆 Build a Testing Strategy

Use multiple testing levels to verify different system properties.

```mermaid
flowchart TD
    A["Testing Strategy"] --> B["Static Analysis"]
    A --> C["Unit Tests"]
    A --> D["Integration Tests"]
    A --> E["End-to-End Tests"]
    A --> F["Performance and Security Tests"]
```

Each testing type addresses different failure modes.

### 🖆 Test Business Rules

Prioritize tests around important business behavior.

Example:

```typescript
import { describe, expect, it } from "vitest";

function calculateDiscount(
  amount: number,
  percentage: number
): number {
  if (amount < 0 || percentage < 0 || percentage > 100) {
    throw new Error("Invalid discount");
  }

  return amount * (percentage / 100);
}

describe("calculateDiscount", () => {
  it("calculates the expected discount", () => {
    expect(calculateDiscount(1000, 10)).toBe(100);
  });

  it("rejects an invalid percentage", () => {
    expect(() => calculateDiscount(1000, 150))
      .toThrow("Invalid discount");
  });
});
```

### 🖆 Automate Quality Checks

Run automated checks during development and continuous integration.

Typical checks:

* Type checking.
* Linting.
* Formatting.
* Unit tests.
* Integration tests.
* Dependency vulnerability checks.
* Build verification.

Example:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "format:check": "prettier --check .",
    "test": "vitest run",
    "build": "tsc"
  }
}
```

The exact commands depend on the project's toolchain.

# 🗁 Security Engineering Practices

### 🖆 Apply Secure Defaults

Systems should be secure without requiring users to discover and enable every important security setting.

Examples:

* Deny access by default.
* Require authentication for protected resources.
* Use HTTPS in production.
* Disable debug interfaces in production.
* Restrict database permissions.
* Keep sensitive values out of source control.

### 🖆 Validate All Untrusted Input

Never assume that data received from a browser, API client, file, queue, or external service is valid.

Example using Zod:

```typescript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  age: z.number().int().min(18).optional(),
});

function validateCreateUser(input: unknown) {
  return createUserSchema.parse(input);
}
```

Validation should occur at system boundaries.

### 🖆 Enforce Authorization

Authentication establishes identity. Authorization determines what that identity is allowed to do.

Do not rely only on frontend restrictions.

```typescript
function canUpdateOrder(
  currentUserId: number,
  orderOwnerId: number,
  isAdmin: boolean
): boolean {
  return isAdmin || currentUserId === orderOwnerId;
}
```

In production, authorization should be enforced through a centralized and consistently applied policy appropriate to the application.

### 🖆 Manage Secrets Securely

Avoid committing secrets into repositories.

Use:

* Environment variables for suitable deployment configurations.
* Secret managers.
* Managed identity mechanisms.
* Key rotation.
* Restricted access policies.

Example:

```typescript
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is not configured");
}
```

Never log the complete connection string if it contains credentials.

### 🖆 Keep Dependencies Secure

* Monitor vulnerability advisories.
* Update dependencies regularly.
* Remove unused packages.
* Review package maintainers and provenance.
* Pin or constrain versions appropriately.
* Generate and review software bills of materials where required.
* Use automated dependency scanning.

# 🗁 Performance and Scalability Practices

### 🖆 Measure Before Optimizing

Track meaningful performance indicators:

* Response time.
* Throughput.
* CPU utilization.
* Memory consumption.
* Database query duration.
* Error rate.
* Queue processing time.

Use profiling and observability tools to locate bottlenecks.

### 🖆 Optimize Database Access

Avoid unnecessary queries and inefficient access patterns.

For example, avoid repeatedly loading related records inside a loop:

```typescript
for (const order of orders) {
  const user = await userRepository.findById(order.userId);
  console.log(user?.name);
}
```

This can produce an N+1 query problem.

Prefer a bulk operation:

```typescript
const userIds = [...new Set(orders.map(order => order.userId))];

const users = await userRepository.findManyByIds(userIds);

const usersById = new Map(
  users.map(user => [user.id, user])
);

for (const order of orders) {
  console.log(usersById.get(order.userId)?.name);
}
```

### 🖆 Use Caching Appropriately

Caching can reduce repeated computation and expensive data access.

Potential caching targets:

* Frequently requested reference data.
* Expensive computations.
* Public API responses.
* Static assets.
* Read-heavy database queries.

Define:

* Cache keys.
* Expiration policies.
* Invalidation behavior.
* Consistency expectations.
* Memory limits.

Caching should not be introduced without considering stale-data behavior.

### 🖆 Design for Controlled Scalability

Consider:

* Horizontal and vertical scaling.
* Stateless application instances.
* Database connection limits.
* Background processing.
* Queue-based workloads.
* Load balancing.
* Backpressure.
* Resource limits.

Scalability is about handling growth without unacceptable degradation, not simply adding more servers.

# 🗁 Reliability and Resilience Practices

### 🖆 Handle Failures Explicitly

Distributed systems experience network failures, timeouts, unavailable dependencies, and partial failures.

Use:

* Timeouts.
* Controlled retries.
* Exponential backoff.
* Circuit breakers.
* Fallback behavior.
* Graceful degradation.

Avoid retrying non-idempotent operations blindly.

### 🖆 Design Idempotent Operations

An operation is idempotent when repeating it produces the same intended result as performing it once.

For example, setting an account's status to `active` can be idempotent.

Creating a payment repeatedly is not necessarily idempotent.

Use idempotency keys when appropriate:

```http
POST /api/payments
Idempotency-Key: payment-request-123
```

The server should ensure repeated requests with the same key do not create duplicate payments.

### 🖆 Plan for Recovery

Reliable systems need recovery strategies.

Prepare:

* Database backups.
* Restore procedures.
* Disaster recovery plans.
* Recovery Point Objectives (RPO).
* Recovery Time Objectives (RTO).
* Incident response procedures.
* Tested rollback mechanisms.

A backup is useful only when restoration has been tested.

# 🗁 Dependency and Configuration Management

### 🖆 Keep Dependencies Controlled

* Prefer maintained dependencies.
* Avoid unnecessary package duplication.
* Use lockfiles.
* Review dependency updates.
* Understand transitive dependencies.
* Remove unused libraries.
* Plan upgrades regularly.

### 🖆 Separate Configuration from Code

Use environment-specific configuration instead of hardcoding infrastructure details.

Example:

```typescript
interface AppConfig {
  port: number;
  databaseUrl: string;
  logLevel: string;
}

function loadConfig(): AppConfig {
  const databaseUrl = process.env.DATABASE_URL;

  if (!databaseUrl) {
    throw new Error("DATABASE_URL is required");
  }

  return {
    port: Number(process.env.PORT ?? 3000),
    databaseUrl,
    logLevel: process.env.LOG_LEVEL ?? "info",
  };
}
```

Validate configuration at application startup so configuration errors are detected early.

### 🖆 Make Configuration Observable

Log safe configuration information such as:

* Application environment.
* Application version.
* Enabled feature flags.
* Service configuration profile.

Never expose passwords, access tokens, private keys, or other secrets.

# 🗁 Collaboration and Code Review Practices

### 🖆 Use Version Control Consistently

* Commit small, meaningful changes.
* Write descriptive commit messages.
* Use feature branches when appropriate.
* Protect important branches.
* Review pull requests.
* Tag releases.
* Keep the main branch buildable.

### 🖆 Keep Pull Requests Focused

A good pull request should:

* Solve a clearly defined problem.
* Explain the motivation.
* Include relevant tests.
* Identify breaking changes.
* Document important design decisions.
* Avoid unrelated refactoring.

Small pull requests are generally easier to review and validate.

### 🖆 Give Constructive Review Feedback

Focus on:

* Correctness.
* Security.
* Maintainability.
* Performance.
* Architecture.
* Test coverage.
* Compatibility.

Explain why a change matters rather than simply demanding a different implementation.

### 🖆 Share Engineering Knowledge

Encourage:

* Technical discussions.
* Architecture decision records.
* Internal documentation.
* Pair programming.
* Knowledge-sharing sessions.
* Incident reviews.
* Mentoring.

Engineering quality depends on team practices as much as individual coding ability.

# 🗁 Documentation and Knowledge Management

### 🖆 Maintain Useful Documentation

Document information that helps developers and operators understand the system.

Important documentation includes:

* README files.
* Installation guides.
* Development setup.
* Architecture diagrams.
* API references.
* Database schemas.
* Deployment procedures.
* Troubleshooting guides.
* Operational runbooks.

### 🖆 Record Architecture Decisions

Architecture Decision Records (ADRs) preserve important design decisions and their reasoning.

A useful ADR contains:

```markdown
# Use PostgreSQL for Primary Persistence

## Status

Accepted

## Context

The application requires relational data,
transaction support, and strong consistency.

## Decision

Use PostgreSQL as the primary database.

## Consequences

- SQL-based data modeling.
- Transaction support.
- Operational backup requirements.
- Database migration management.
```

ADRs make historical engineering decisions easier to understand.

# 🗁 CI/CD and Deployment Practices

### 🖆 Automate the Delivery Pipeline

A typical pipeline:

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["Continuous Integration"]
    B --> C["Install Dependencies"]
    C --> D["Lint and Type Check"]
    D --> E["Run Tests"]
    E --> F["Build Application"]
    F --> G["Security and Quality Checks"]
    G --> H["Deploy to Staging"]
    H --> I["Smoke Tests"]
    I --> J["Production Deployment"]
    J --> K["Monitoring"]
```

A production pipeline should fail safely when critical validation steps fail.

### 🖆 Use Environment Promotion

Promote the same verified artifact through environments whenever possible.

Typical environments:

* Development.
* Testing.
* Staging.
* Production.

Avoid building unrelated artifacts independently for each environment when reproducibility is important.

### 🖆 Deploy Incrementally

Use suitable release strategies:

* Rolling deployments.
* Blue-green deployments.
* Canary releases.
* Feature-flagged releases.

Choose a strategy based on system architecture, traffic patterns, risk, and recovery requirements.

### 🖆 Prepare Rollback Procedures

Before deploying a risky change, define:

* What constitutes failure.
* How the previous version will be restored.
* Whether database changes are reversible.
* How queued messages will be handled.
* How user data will be protected.
* Who is responsible for the rollback decision.

Not every database migration can be safely reversed. Forward-fix and recovery strategies may be necessary.

# 🗁 Observability and Operational Excellence

### 🖆 Use Structured Logging

Prefer structured logs over inconsistent free-form messages.

```typescript
const logger = {
  info(message: string, metadata: Record<string, unknown>) {
    console.log(JSON.stringify({
      level: "info",
      message,
      timestamp: new Date().toISOString(),
      ...metadata,
    }));
  },
};

logger.info("User created", {
  userId: 101,
  operation: "create-user",
});
```

Production logging should avoid exposing sensitive data.

### 🖆 Monitor the Four Golden Signals

Four commonly used monitoring signals are:

| Signal | Meaning |
|---|---|
| Latency | Time required to process requests |
| Traffic | Demand placed on the system |
| Errors | Failed or unsuccessful requests |
| Saturation | How close resources are to capacity |

These signals help identify operational problems.

### 🖆 Use Distributed Tracing

Distributed tracing follows a request across multiple services.

```mermaid
flowchart LR
    A["API Gateway"] --> B["User Service"]
    B --> C["Order Service"]
    C --> D["Payment Service"]
    D --> E["Database"]
```

A trace can reveal where time is spent and where failures occur.

Use consistent trace and correlation identifiers across service boundaries.

### 🖆 Conduct Blameless Incident Reviews

After significant incidents:

1. Establish the timeline.
2. Identify contributing technical and organizational factors.
3. Understand how detection and response worked.
4. Document the impact.
5. Define corrective actions.
6. Assign owners.
7. Track improvements to completion.

The objective is to improve systems and processes rather than assign personal blame.

# 🗁 Engineering Workflow

### 🖆 Recommended Development Lifecycle

```mermaid
flowchart TD
    A["Understand Requirements"] --> B["Design the Solution"]
    B --> C["Break Work into Tasks"]
    C --> D["Implement Code"]
    D --> E["Write and Run Tests"]
    E --> F["Review Code"]
    F --> G["Integrate Changes"]
    G --> H["Deploy"]
    H --> I["Monitor"]
    I --> J["Collect Feedback"]
    J --> A
```

### 🖆 Before Implementation

* Understand the problem.
* Identify stakeholders and consumers.
* Clarify acceptance criteria.
* Review existing architecture.
* Identify security implications.
* Identify compatibility risks.
* Define a testing strategy.

### 🖆 During Implementation

* Keep changes focused.
* Follow established conventions.
* Use meaningful names.
* Handle errors explicitly.
* Validate untrusted input.
* Write tests.
* Update documentation.
* Avoid unnecessary dependencies.

### 🖆 Before Release

* Run automated checks.
* Review migrations.
* Check configuration.
* Review security changes.
* Validate compatibility.
* Prepare release notes.
* Confirm deployment and rollback procedures.

### 🖆 After Release

* Monitor service health.
* Review error rates.
* Validate critical workflows.
* Check background jobs.
* Review performance.
* Collect feedback.
* Record lessons learned.

# 🗁 Engineering Quality Checklist

### 🖆 Code Quality

* [ ] Code follows project conventions.
* [ ] Names communicate intent.
* [ ] Functions have focused responsibilities.
* [ ] Duplication is controlled.
* [ ] Complex logic is understandable.
* [ ] Dead code is removed.

### 🖆 Architecture

* [ ] Responsibilities are clearly separated.
* [ ] Module boundaries are intentional.
* [ ] Dependencies are appropriately managed.
* [ ] Abstractions solve real problems.
* [ ] Design decisions are documented.

### 🖆 Testing

* [ ] Important business rules are tested.
* [ ] Integration boundaries are tested.
* [ ] Error conditions are covered.
* [ ] Critical workflows have end-to-end tests.
* [ ] Automated quality checks pass.

### 🖆 Security

* [ ] Input is validated.
* [ ] Authorization is enforced.
* [ ] Secrets are protected.
* [ ] Dependencies are reviewed.
* [ ] Sensitive information is not exposed in logs.

### 🖆 Operations

* [ ] Logging is structured.
* [ ] Important metrics are available.
* [ ] Health checks are implemented.
* [ ] Backups and recovery are tested.
* [ ] Deployment procedures are documented.
* [ ] Rollback or recovery strategies are prepared.

### 🖆 Maintainability

* [ ] README files are current.
* [ ] Important APIs are documented.
* [ ] Configuration is validated.
* [ ] Compatibility requirements are understood.
* [ ] Dependencies are maintained.
* [ ] Technical debt is tracked.

# 🗁 Common Engineering Anti-Patterns

### 🖆 Big Ball of Mud

A system with unclear boundaries and highly interconnected components.

**Improvement:** Introduce modular boundaries and gradually separate responsibilities.

### 🖆 God Object

A class or module that owns too many unrelated responsibilities.

**Improvement:** Extract cohesive components with explicit interfaces.

### 🖆 Shotgun Surgery

A single change requires modifications across many unrelated files.

**Improvement:** Review dependency direction and improve encapsulation.

### 🖆 Premature Microservices

Splitting a system into distributed services before the organizational and technical benefits justify the operational cost.

**Improvement:** Start with well-separated modules and extract services when there is a concrete reason.

### 🖆 Happy-Path-Only Development

Code handles successful requests but ignores failures, invalid input, and unexpected states.

**Improvement:** Design and test error paths as part of normal implementation.

### 🖆 Configuration Sprawl

A system accumulates undocumented, inconsistent configuration settings.

**Improvement:** Centralize configuration, validate it, and document supported options.

### 🖆 Uncontrolled Technical Debt

Temporary shortcuts become permanent without ownership or prioritization.

**Improvement:** Track debt, assess its impact, and allocate time for meaningful remediation.

# 🗁 Continuous Engineering Improvement

### 🖆 Establish Engineering Standards

Define standards for:

* Code formatting.
* Naming conventions.
* Branch management.
* Commit messages.
* Pull requests.
* Testing.
* Security.
* Documentation.
* Deployment.
* Incident management.

Standards should be documented, practical, and consistently applied.

### 🖆 Measure Engineering Effectiveness

Useful metrics include:

* Deployment frequency.
* Lead time for changes.
* Change failure rate.
* Mean time to recovery.
* Build duration.
* Test reliability.
* Defect trends.
* Service availability.

Use metrics to identify system-level improvements rather than to encourage individual performance gaming.

### 🖆 Improve Through Feedback

Engineering practices should evolve through:

* Production incidents.
* Customer feedback.
* Code reviews.
* Security assessments.
* Performance investigations.
* Architecture reviews.
* Retrospectives.

Review standards periodically and remove practices that no longer provide value.

# 🗁 Practical Engineering Exercise

### 🖆 Scenario: Improve an Existing Application

You inherit an application with the following problems:

* Controllers contain business logic.
* Database queries are duplicated.
* No automated tests exist.
* Configuration is hardcoded.
* Errors are returned inconsistently.
* Dependencies have not been updated.
* Production logs contain insufficient context.
* Deployment requires manual steps.

Create an improvement plan.

Your plan should include:

1. Identifying the highest-risk problems.
2. Establishing module boundaries.
3. Extracting business logic into services.
4. Centralizing database access.
5. Adding automated tests.
6. Introducing configuration validation.
7. Standardizing error handling.
8. Reviewing dependency security.
9. Improving structured logging and monitoring.
10. Automating the deployment pipeline.

Prioritize improvements by risk, impact, and implementation effort.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of YAGNI?
2. How does separation of concerns improve maintainability?
3. Why should optimization be based on measurement?
4. What is the difference between authentication and authorization?
5. Why should configuration be validated at startup?
6. What problem does the N+1 query pattern create?
7. Why are idempotency keys useful in distributed systems?
8. What are the four golden signals of monitoring?
9. Why should architecture decisions be documented?
10. Why is a rollback strategy important?
11. What is the difference between a modular monolith and microservices?
12. Why should engineering metrics be used carefully?

### 🖆 Answers

1. It prevents implementing functionality before it is actually needed.
2. It isolates responsibilities and reduces unnecessary coupling.
3. Measurement identifies real bottlenecks and verifies that changes improve performance.
4. Authentication establishes identity; authorization determines permitted actions.
5. It detects missing or invalid configuration before the application processes requests.
6. It generates excessive database queries when related data is fetched repeatedly.
7. They help prevent duplicate processing when clients retry requests.
8. Latency, traffic, errors, and saturation.
9. They preserve the reasoning behind important technical choices.
10. It provides a controlled recovery path when a deployment introduces failures.
11. A modular monolith is one deployable application with internal module boundaries; microservices are independently deployable services communicating across boundaries.
12. Poorly chosen metrics can encourage gaming and hide actual engineering problems.

# 🗁 Final Engineering Principles

* Build for correctness before optimizing for speed.
* Prefer simplicity without sacrificing necessary design.
* Keep responsibilities and module boundaries clear.
* Treat testing as part of implementation.
* Secure every system boundary.
* Measure performance and reliability.
* Design for failures and recovery.
* Maintain compatibility deliberately.
* Automate repeatable engineering workflows.
* Document decisions and operational knowledge.
* Review code constructively.
* Improve engineering practices continuously.
