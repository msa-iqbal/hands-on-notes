# Debugging Workflow

A debugging workflow is a structured sequence of activities used to investigate, diagnose, correct, and verify software defects.

Without a consistent workflow, developers often waste time making assumptions, changing unrelated code, and repeatedly investigating the same symptoms.

A systematic workflow makes debugging more predictable, efficient, and repeatable.

The central principle is to move from observation to evidence, from evidence to root cause, and from root cause to a verified correction.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Follow a structured debugging workflow.
* Identify and reproduce software defects.
* Collect relevant diagnostic information.
* Form and prioritize debugging hypotheses.
* Isolate the source of a problem.
* Investigate root causes systematically.
* Implement and verify corrections.
* Apply debugging workflows to frontend and backend systems.
* Document defects and debugging results.
* Prevent recurring problems through regression testing.

# 🗁 Overview of the Debugging Workflow

A typical debugging workflow contains these stages:

1. Identify the problem.
2. Understand expected behavior.
3. Reproduce the defect.
4. Collect diagnostic evidence.
5. Form hypotheses.
6. Isolate the affected component.
7. Identify the root cause.
8. Implement a correction.
9. Verify the correction.
10. Add regression protection.
11. Document the findings.

### 🖆 Workflow Diagram

```mermaid
flowchart TD
    A["Identify Problem"] --> B["Understand Expected Behavior"]
    B --> C["Reproduce Defect"]
    C --> D["Collect Diagnostic Evidence"]
    D --> E["Form Hypotheses"]
    E --> F["Isolate Affected Component"]
    F --> G{"Root Cause Identified?"}
    G -->|No| E
    G -->|Yes| H["Implement Correction"]
    H --> I["Run Tests"]
    I --> J{"Tests Pass?"}
    J -->|No| E
    J -->|Yes| K["Verify Original Scenario"]
    K --> L["Add Regression Tests"]
    L --> M["Document Findings"]
```

# 🗁 Identify the Problem

The first step is to understand exactly what is going wrong.

A vague problem description makes debugging difficult.

For example:

```text
The application is not working.
```

This description does not identify the affected feature, expected behavior, actual behavior, or reproduction conditions.

A better description:

```text
Problem:
The checkout API returns HTTP 500 when an order
contains more than 20 items.

Expected:
The API should process valid orders regardless of
whether they contain more than 20 items.

Actual:
The API returns HTTP 500 for orders containing 21
or more items.

Environment:
Node.js API running in the staging environment.
```

### 🖆 Define the Problem Clearly

Record:

* What operation failed?
* Which component is affected?
* What was expected?
* What actually happened?
* When did the problem start?
* Does it happen consistently?
* Which users or workflows are affected?
* What application version is running?

### 🖆 Distinguish Symptoms from Causes

A symptom is an observable indication of a problem.

A cause is the underlying reason the problem occurs.

Example:

| Observation | Classification |
|---|---|
| API returns HTTP 500 | Symptom |
| Database connection times out | Possible cause |
| Connection pool is exhausted | Potential root cause |

Do not assume the first visible error identifies the root cause.

# 🗁 Understand Expected Behavior

Before investigating an implementation, establish what the application should do.

Expected behavior may be defined by:

* Business requirements.
* Technical specifications.
* API contracts.
* User stories.
* Acceptance criteria.
* Existing tests.
* Documented system behavior.

### 🖆 Example: Discount Calculation

Requirement:

A customer receives a 10% discount when the order total is at least 1,000.

Expected behavior:

| Order total | Discount |
|---:|---:|
| 500 | 0 |
| 999 | 0 |
| 1,000 | 100 |
| 1,500 | 150 |

Implementation:

```typescript
function calculateDiscount(total: number): number {
  if (total > 1000) {
    return total * 0.1;
  }

  return 0;
}
```

The implementation incorrectly excludes an order total of exactly 1,000.

Correct implementation:

```typescript
function calculateDiscount(total: number): number {
  if (total >= 1000) {
    return total * 0.1;
  }

  return 0;
}
```

The debugging process should be guided by the actual requirement, not by assumptions about what the code was intended to do.

# 🗁 Reproduce the Defect

A reliable reproduction provides a controlled environment for investigation.

### 🖆 Record Reproduction Steps

A useful reproduction procedure includes:

* Initial application state.
* Input values.
* Required permissions.
* User actions or API requests.
* Relevant configuration.
* Expected output.
* Actual output.

Example:

```text
1. Authenticate as a standard customer.
2. Add 21 products to the cart.
3. Open the checkout page.
4. Submit the order.
5. Observe the API response.
```

### 🖆 Use a Minimal Reproduction

Remove unrelated components until the smallest possible scenario still produces the defect.

For example, if a pricing calculation fails, isolate the calculation function rather than repeatedly testing the entire application.

```typescript
function calculateTotal(
  price: number,
  quantity: number
): number {
  return price + quantity;
}

console.log(calculateTotal(100, 3));
```

Expected:

```text
300
```

Actual:

```text
103
```

The defect is now easy to reproduce and investigate.

### 🖆 When Reproduction Is Difficult

For intermittent defects, collect:

* Request IDs.
* Timestamps.
* User or session context where appropriate.
* Application version.
* Input characteristics.
* Concurrency information.
* Environment details.
* Logs and metrics.

Avoid assuming that a problem is resolved simply because it cannot be reproduced during one investigation session.

# 🗁 Collect Diagnostic Evidence

Diagnostic evidence helps explain what happened during execution.

### 🖆 Application Logs

Logs can reveal:

* Application errors.
* Request processing stages.
* Failed operations.
* Dependency failures.
* Unexpected input.
* Timing information.

Example:

```typescript
logger.info("Order processing started", {
  orderId: order.id
});

logger.error("Payment processing failed", {
  orderId: order.id,
  error
});
```

Use structured logging so that diagnostic information can be searched and correlated.

Do not log passwords, access tokens, payment credentials, or unnecessary personal information.

### 🖆 Stack Traces

Stack traces identify the sequence of function calls associated with an exception.

They can help locate:

* The failing function.
* The source file.
* The relevant line.
* The calling functions.
* The execution path.

Example:

```text
TypeError: Cannot read properties of undefined
    at getCustomerName (customer.ts:15)
    at createOrder (order.ts:42)
    at processRequest (server.ts:28)
```

Start with the original exception and inspect the call chain to understand how execution reached the failure.

### 🖆 Runtime State

Inspect:

* Function parameters.
* Local variables.
* Object properties.
* Application configuration.
* Database query results.
* Current execution path.

Unexpected state often provides the strongest clue about a defect.

### 🖆 System Metrics

For operational problems, collect:

* CPU usage.
* Memory consumption.
* Disk utilization.
* Network latency.
* Request throughput.
* Error rates.
* Database connection counts.
* Queue depth.

Metrics help distinguish application logic defects from infrastructure or resource problems.

# 🗁 Form Debugging Hypotheses

A hypothesis is a possible explanation that can be tested.

Suppose an application becomes slow when processing large orders.

Possible hypotheses:

| Hypothesis | Evidence to collect |
|---|---|
| Inefficient algorithm | CPU profile |
| Excessive database queries | Query logs |
| N+1 query problem | Query count per request |
| External API latency | Distributed traces |
| Memory pressure | Heap profile |
| Connection pool exhaustion | Connection metrics |

### 🖆 Prioritize Hypotheses

Prioritize based on:

* Supporting evidence.
* Likelihood.
* Impact.
* Cost of investigation.
* Ease of verification.

Avoid investigating every possible cause simultaneously.

### 🖆 Design Controlled Experiments

A controlled experiment changes one relevant condition while keeping others stable.

Example:

If a request is slow, compare:

* The same request with caching enabled.
* The same request with caching disabled.

Measure the results under comparable conditions.

The objective is to determine whether the change affects the observed problem.

# 🗁 Isolate the Affected Component

Large applications contain multiple layers and dependencies.

Isolation reduces the number of possible causes.

### 🖆 Frontend Debugging

A frontend request may follow this path:

```mermaid
flowchart TD
    A["User Interaction"] --> B["UI Component"]
    B --> C["State Management"]
    C --> D["API Client"]
    D --> E["HTTP Request"]
    E --> F["Backend API"]
```

Investigate each boundary:

* Did the event handler execute?
* Was the correct state generated?
* Was the request constructed correctly?
* Was the expected payload transmitted?
* Did the backend return the expected response?

### 🖆 Backend Debugging

A backend request may follow this path:

```mermaid
flowchart TD
    A["HTTP Request"] --> B["Middleware"]
    B --> C["Controller"]
    C --> D["Service"]
    D --> E["Repository"]
    E --> F["Database"]
    F --> G["Response"]
```

Check:

* Request validation.
* Authentication and authorization.
* Business logic.
* Repository behavior.
* Database queries.
* Response serialization.

### 🖆 Distributed System Debugging

A distributed operation may cross several services.

```mermaid
flowchart LR
    A["API Gateway"] --> B["Order Service"]
    B --> C["Inventory Service"]
    B --> D["Payment Service"]
    B --> E["Notification Service"]
    C --> F["Inventory Database"]
    D --> G["Payment Provider"]
```

Use correlation IDs and distributed traces to connect events from different services.

This helps determine where a request first deviated from its expected execution path.

# 🗁 Identify the Root Cause

After narrowing down the affected component, investigate the underlying defect.

### 🖆 Five Whys

Repeatedly ask why the problem occurred.

Example:

**Problem:** A background job processes the same invoice twice.

* Why? The job is executed more than once.
* Why? The queue redelivers a message after a timeout.
* Why? The worker takes longer than the visibility timeout.
* Why? The worker performs a slow external API request.
* Why? The external request has no suitable timeout and retry strategy.

Potential root cause: The worker's processing time and queue visibility configuration are not coordinated.

Possible corrections include:

* Configure appropriate request timeouts.
* Adjust queue visibility settings.
* Make invoice processing idempotent.
* Add monitoring for duplicate processing.

### 🖆 Root-Cause Categories

| Category | Examples |
|---|---|
| Code | Incorrect condition or calculation |
| Data | Invalid or inconsistent records |
| Configuration | Incorrect environment settings |
| Infrastructure | Resource exhaustion |
| Integration | Incompatible service contracts |
| Concurrency | Race conditions or deadlocks |
| Dependencies | Library or service defects |

A single incident may involve several contributing causes.

# 🗁 Implement the Correction

Once the root cause is understood, implement the smallest correction that addresses it.

### 🖆 Prefer Focused Changes

Avoid unrelated refactoring during defect correction.

For example:

Original:

```typescript
function isEligible(age: number): boolean {
  return age > 18;
}
```

Corrected:

```typescript
function isEligible(age: number): boolean {
  return age >= 18;
}
```

This focused change addresses the boundary-condition defect without unnecessarily restructuring unrelated code.

### 🖆 Preserve Existing Contracts

Verify that the correction does not unintentionally change:

* API request structures.
* API response structures.
* Database schemas.
* Event payloads.
* Function signatures.
* Authentication behavior.
* Transaction boundaries.

### 🖆 Add Appropriate Error Handling

Handle expected failure conditions explicitly.

```typescript
async function findCustomer(customerId: string) {
  const customer = await database.customers.findById(customerId);

  if (!customer) {
    throw new Error("Customer not found");
  }

  return customer;
}
```

Error handling should reflect the application's established error model and communicate failures appropriately.

# 🗁 Verify the Correction

A correction is not complete until the original problem has been verified.

### 🖆 Unit Tests

Test the smallest affected function or component.

```typescript
describe("isEligible", () => {
  it("rejects users below 18", () => {
    expect(isEligible(17)).toBe(false);
  });

  it("accepts users aged 18", () => {
    expect(isEligible(18)).toBe(true);
  });

  it("accepts users above 18", () => {
    expect(isEligible(25)).toBe(true);
  });
});
```

### 🖆 Integration Tests

Verify that affected components continue to interact correctly.

For example, test that an order service correctly communicates with the payment service.

### 🖆 Regression Tests

Add a test that reproduces the original defect.

The test should fail against the defective implementation and pass against the corrected implementation.

### 🖆 Run the Complete Test Suite

Example:

```bash
npm test
npx tsc --noEmit
npm run lint
```

Use the actual commands configured by the project.

# 🗁 Frontend Debugging Workflow

Frontend debugging requires understanding browser execution, component state, rendering, and network communication.

### 🖆 Inspect Browser Console

Look for:

* JavaScript exceptions.
* Failed resource loading.
* React or framework warnings.
* Undefined values.
* Promise rejections.
* Event-handler failures.

### 🖆 Inspect Network Requests

Use the browser Network panel to investigate:

* Request URL.
* HTTP method.
* Request headers.
* Request payload.
* Response status.
* Response body.
* Request duration.

### 🖆 Inspect Component State

For component-based applications, verify that:

* Initial state is correct.
* State updates occur as expected.
* Effects execute under the correct conditions.
* Dependencies are complete.
* Components receive correct props.

Example:

```typescript
function Counter() {
  const [count, setCount] = useState(0);

  function increment() {
    setCount((current) => current + 1);
  }

  return (
    <button onClick={increment}>
      Count: {count}
    </button>
  );
}
```

If the counter does not update, investigate the event handler, component rendering, and state update rather than immediately changing unrelated code.

# 🗁 Backend Debugging Workflow

Backend debugging requires examining requests, application logic, dependencies, and persistent data.

### 🖆 Inspect Incoming Requests

Verify:

* HTTP method.
* URL and route parameters.
* Headers.
* Authentication context.
* Request body.
* Query parameters.

### 🖆 Inspect Middleware

Middleware may modify requests or terminate execution.

Investigate:

* Authentication.
* Authorization.
* Validation.
* Rate limiting.
* Request parsing.
* Error handling.

### 🖆 Inspect Database Operations

Check:

* Generated SQL.
* Query parameters.
* Query execution time.
* Returned records.
* Transaction boundaries.
* Connection availability.

### 🖆 Inspect External Dependencies

For external services, examine:

* Endpoint configuration.
* Authentication.
* Request payload.
* Response status.
* Timeout behavior.
* Retry policy.
* Rate limits.

# 🗁 Document Debugging Results

Documentation preserves knowledge and prevents repeated investigation.

### 🖆 Bug Report Template

```markdown
# Bug Report

## Summary
Describe the problem.

## Environment
- Application version:
- Runtime:
- Operating system:
- Environment:

## Reproduction Steps
1.
2.
3.

## Expected Behavior
Describe the intended result.

## Actual Behavior
Describe the observed result.

## Evidence
- Logs:
- Stack trace:
- Metrics:
- Screenshots or request examples:

## Root Cause
Describe the underlying defect.

## Correction
Describe the implemented change.

## Verification
List tests and validation performed.

## Regression Prevention
Describe new tests or safeguards.
```

### 🖆 Debugging Notes

For complex defects, maintain a short investigation record containing:

* Hypotheses considered.
* Experiments performed.
* Results observed.
* Causes ruled out.
* Root cause.
* Final correction.

This is especially useful when several developers collaborate on an incident.

# 🗁 Common Workflow Mistakes

### 🖆 Starting Without a Clear Problem Statement

A vague problem leads to an unfocused investigation.

Define the expected and actual behavior first.

### 🖆 Skipping Reproduction

Changing code before reproducing a problem makes verification difficult.

Establish a reliable reproduction whenever possible.

### 🖆 Investigating Without Evidence

Assumptions are not proof.

Use logs, traces, tests, metrics, and runtime state.

### 🖆 Changing Multiple Variables Simultaneously

Multiple simultaneous changes make it difficult to understand which change influenced the result.

Use controlled experiments.

### 🖆 Ignoring Existing Tests

Existing tests may reveal expected behavior and protect important contracts.

Run relevant tests before and after changes.

### 🖆 Closing a Bug Without Regression Protection

A defect may return when future changes modify the same logic.

Add a test or another appropriate safeguard.

# 🗁 Practical Exercise

### 🖆 Exercise: Debug a Login Failure

Consider this function:

```typescript
interface User {
  email: string;
  password: string;
  active: boolean;
}

function authenticate(
  user: User,
  email: string,
  password: string
): boolean {
  if (!user.active) {
    return false;
  }

  return (
    user.email === email &&
    user.password === password
  );
}
```

Assume the login system incorrectly rejects valid users because stored email addresses may contain uppercase letters.

### 🖆 Investigation Tasks

1. Define the expected and actual behavior.
2. Create a reproducible test case.
3. Identify the failing comparison.
4. Determine whether email matching should be case-insensitive according to the application's authentication requirements.
5. Implement a focused correction.
6. Add regression tests.
7. Verify inactive accounts remain unable to authenticate.

### 🖆 Suggested Correction

```typescript
function authenticate(
  user: User,
  email: string,
  password: string
): boolean {
  if (!user.active) {
    return false;
  }

  return (
    user.email.trim().toLowerCase() ===
      email.trim().toLowerCase() &&
    user.password === password
  );
}
```

This example demonstrates the comparison logic only. A real authentication system must use securely stored password hashes and an appropriate password-verification mechanism.

### 🖆 Suggested Tests

```typescript
describe("authenticate", () => {
  const user = {
    email: "Alex@example.com",
    password: "test-password",
    active: true
  };

  it("accepts case-insensitive email matching", () => {
    expect(
      authenticate(user, "alex@example.com", "test-password")
    ).toBe(true);
  });

  it("rejects incorrect passwords", () => {
    expect(
      authenticate(user, "alex@example.com", "wrong-password")
    ).toBe(false);
  });

  it("rejects inactive accounts", () => {
    expect(
      authenticate(
        { ...user, active: false },
        "alex@example.com",
        "test-password"
      )
    ).toBe(false);
  });
});
```

# 🗁 Debugging Workflow Checklist

### 🖆 Investigation

* [ ] Define the problem clearly.
* [ ] Identify expected behavior.
* [ ] Record actual behavior.
* [ ] Determine the affected environment.
* [ ] Reproduce the defect.
* [ ] Create a minimal reproduction when practical.

### 🖆 Diagnosis

* [ ] Collect logs and stack traces.
* [ ] Inspect runtime state.
* [ ] Review relevant metrics.
* [ ] Form testable hypotheses.
* [ ] Isolate the affected component.
* [ ] Identify the root cause.

### 🖆 Correction

* [ ] Implement a focused correction.
* [ ] Preserve existing contracts.
* [ ] Handle relevant error conditions.
* [ ] Avoid unrelated changes.
* [ ] Review the code diff.

### 🖆 Verification

* [ ] Run unit tests.
* [ ] Run integration tests where appropriate.
* [ ] Add regression tests.
* [ ] Verify the original reproduction.
* [ ] Run relevant static checks.
* [ ] Document the result.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a debugging workflow?
2. Why should a problem statement include expected and actual behavior?
3. What is a minimal reproduction?
4. What types of evidence are useful during debugging?
5. How does hypothesis-driven debugging work?
6. Why is component isolation important?
7. What is the purpose of root-cause analysis?
8. Why should a correction be focused?
9. What is the difference between unit and integration verification?
10. Why should regression tests reproduce the original defect?
11. How can correlation IDs help debug distributed applications?
12. What information should a debugging report contain?

### 🖆 Answers

1. A structured sequence of activities used to investigate, correct, and verify software defects.
2. It establishes the difference between intended and observed behavior.
3. A small scenario that reproduces the defect with minimal unrelated components.
4. Logs, stack traces, metrics, runtime state, request data, and test results.
5. By proposing possible causes and testing them through controlled experiments.
6. It narrows the investigation and reduces the number of possible causes.
7. To identify and correct the underlying reason a defect occurs.
8. Focused changes reduce unintended side effects and make verification easier.
9. Unit tests verify individual components; integration tests verify interactions between components.
10. They protect against the same defect returning.
11. They connect related requests and operations across services.
12. Problem summary, environment, reproduction steps, expected and actual behavior, evidence, root cause, correction, and verification results.

# 🗁 Key Takeaways

* A structured debugging workflow makes investigations repeatable.
* Begin with a clear problem statement.
* Establish expected behavior before changing code.
* Reproduce defects and isolate their execution path.
* Collect evidence before forming conclusions.
* Use hypotheses and controlled experiments.
* Identify root causes instead of hiding symptoms.
* Apply focused corrections.
* Verify changes through appropriate automated tests.
* Document findings and add regression protection.

A professional debugging workflow is a disciplined feedback loop: observe, reproduce, investigate, correct, verify, and learn.
