# Authorization Policy Patterns

Authorization policies define the rules that determine whether an authenticated identity can perform an operation on a resource.

As backend applications grow, authorization becomes more complex than checking whether a user has a particular role or permission.

A user might be allowed to update an order only when:

* The user has the required permission.
* The order belongs to the user's organization.
* The order is still in a modifiable state.
* The user is assigned to the order.
* The operation satisfies additional business rules.

These conditions are authorization policies.

A well-designed policy system centralizes access decisions, separates authorization from business logic, and makes security rules easier to test and maintain.

# 🗁 Authorization vs Permissions vs Policies

These concepts are related but have different responsibilities.

| Concept | Responsibility | Example |
| --- | --- | --- |
| Role | Groups responsibilities | `manager` |
| Permission | Defines an allowed capability | `orders:update` |
| Policy | Defines the conditions under which access is allowed | A manager can update orders in their organization |
| Authorization | Evaluates whether an operation is permitted | Allow or deny the request |

Example:

```text
User: Alice
Role: Manager
Permission: orders:update

Policy:
- Alice belongs to the order's organization.
- The order is not completed.
- Alice has the required permission.

Decision: Allow or Deny
```

A permission describes what a user may do.

A policy determines whether that permission applies in a particular context.

# 🗁 Core Authorization Components

A policy-based authorization system commonly evaluates several inputs.

**Subject**

The identity requesting access.

```javascript
const subject = {
  id: "user-123",
  roles: ["manager"],
  permissions: ["orders:update"],
  organizationId: "org-456"
};
```

**Resource**

The object being accessed.

```javascript
const resource = {
  id: "order-789",
  organizationId: "org-456",
  status: "pending",
  assignedTo: "user-123"
};
```

**Action**

The operation being requested.

```text
read
create
update
delete
approve
cancel
```

**Context**

Additional information relevant to the authorization decision.

```javascript
const context = {
  currentTime: new Date(),
  requestIp: "192.0.2.10",
  environment: "production"
};
```

**Policy Decision**

The result of evaluating the subject, resource, action, and context.

```text
ALLOW
DENY
```

The basic authorization model is:

```text
             Subject
                |
                |
Resource -------+------- Action
                |
                |
              Context
                |
                v
        Policy Evaluation
                |
          +-----+-----+
          |           |
        ALLOW        DENY
          |           |
          v           v
       Continue     Reject
```

# 🗁 Role-Based Access Control (RBAC)

RBAC grants permissions through assigned roles.

For example:

```text
Admin
  |
  +-- users:read
  +-- users:create
  +-- users:update
  +-- users:delete

Manager
  |
  +-- orders:read
  +-- orders:update

Customer
  |
  +-- orders:read:own
```

The application evaluates the user's roles or derived permissions.

Example:

```javascript
const rolePermissions = {
  admin: [
    "users:read",
    "users:create",
    "users:update",
    "users:delete"
  ],

  manager: [
    "orders:read",
    "orders:update"
  ],

  customer: [
    "orders:read:own"
  ]
};

function hasPermission(user, permission) {
  return (user.roles ?? []).some(role =>
    rolePermissions[role]?.includes(permission)
  );
}
```

RBAC works well when access requirements are primarily determined by organizational responsibilities.

However, role membership alone may not be sufficient for applications with complex resource-level rules.

# 🗁 Attribute-Based Access Control (ABAC)

Attribute-Based Access Control evaluates attributes associated with the subject, resource, action, and environment.

Unlike basic RBAC, ABAC can make authorization decisions using contextual conditions.

Example policy:

```text
Allow order update when:

- User department is "sales".
- Order department is "sales".
- Order status is "pending".
- User is assigned to the order.
```

Example:

```javascript
function canUpdateOrder(user, order) {
  return (
    user.department === order.department &&
    order.status === "pending" &&
    order.assignedTo === user.id
  );
}
```

ABAC is useful when authorization depends on dynamic attributes rather than only predefined roles.

Common attributes include:

| Attribute Category | Examples |
| --- | --- |
| Subject | User ID, department, organization, clearance |
| Resource | Owner ID, organization ID, status, classification |
| Action | Read, update, delete, approve |
| Environment | Time, IP address, device, location |

ABAC provides flexibility but requires careful policy design and attribute management.

# 🗁 Relationship-Based Access Control (ReBAC)

Relationship-Based Access Control evaluates relationships between users and resources.

It is particularly useful for applications where access depends on ownership, membership, sharing, or organizational relationships.

Examples:

* A user can edit their own document.
* A team member can access team resources.
* A project administrator can manage project members.
* A document collaborator can view a shared document.
* A manager can access resources belonging to their department.

Example relationship data:

```text
user:alice
  |
  | owner
  v
document:123

user:bob
  |
  | editor
  v
document:123

user:charlie
  |
  | viewer
  v
document:123
```

A simplified implementation:

```javascript
const documentPermissions = {
  "document-123": {
    owner: ["user-alice"],
    editor: ["user-bob"],
    viewer: ["user-charlie"]
  }
};

function canReadDocument(userId, documentId) {
  const relationships = documentPermissions[documentId];

  if (!relationships) {
    return false;
  }

  return (
    relationships.owner.includes(userId) ||
    relationships.editor.includes(userId) ||
    relationships.viewer.includes(userId)
  );
}
```

ReBAC is useful for collaboration platforms, document management systems, project-management applications, and multi-tenant SaaS products.

For larger systems, relationship data can be managed by a dedicated authorization service.

# 🗁 Combining RBAC, ABAC, and ReBAC

Production applications frequently combine multiple authorization models.

For example, an e-commerce management system might use:

* RBAC to determine whether a user is a manager.
* ABAC to verify that the order belongs to the user's organization.
* ReBAC to verify that the user is assigned to the order.

A combined policy:

```javascript
function canUpdateOrder(user, order) {
  const hasPermission =
    user.permissions?.includes("orders:update");

  const sameOrganization =
    user.organizationId === order.organizationId;

  const isAssigned =
    order.assignedTo === user.id;

  const isEditable =
    order.status === "pending";

  return (
    hasPermission &&
    sameOrganization &&
    isAssigned &&
    isEditable
  );
}
```

This combines role-derived permissions, resource attributes, and relationships.

The resulting policy is more expressive than a simple role check.

# 🗁 Policy-Based Access Control (PBAC)

Policy-Based Access Control uses explicitly defined policies to determine whether access should be allowed.

A policy may evaluate:

* User permissions.
* User attributes.
* Resource ownership.
* Resource classification.
* Organization membership.
* Environmental conditions.
* Business rules.

Example:

```text
Policy: Update Order

ALLOW when:
- User has orders:update.
- User belongs to the order's organization.
- Order status is pending.

DENY otherwise.
```

PBAC is a broad policy-oriented approach rather than a single universally standardized authorization algorithm.

RBAC, ABAC, and ReBAC can all be used as inputs to a policy-based architecture.

# 🗁 Centralized Policy Functions

A common design is to define authorization rules in dedicated policy functions.

Instead of writing authorization conditions inside every controller, create reusable policies.

Example:

```javascript
export const orderPolicies = {
  canRead(user, order) {
    if (!user || !order) {
      return false;
    }

    return (
      user.permissions?.includes("orders:read:any") ||
      (
        user.permissions?.includes("orders:read") &&
        order.userId === user.id
      )
    );
  },

  canUpdate(user, order) {
    if (!user || !order) {
      return false;
    }

    return (
      user.permissions?.includes("orders:update") &&
      user.organizationId === order.organizationId &&
      order.status === "pending"
    );
  }
};
```

A controller can use the policy:

```javascript
const order = await findOrderById(req.params.id);

if (!order) {
  return res.status(404).json({
    message: "Order not found"
  });
}

if (!orderPolicies.canUpdate(req.user, order)) {
  return res.status(403).json({
    message: "You cannot update this order"
  });
}

const updatedOrder = await updateOrder(order.id, req.body);

res.json(updatedOrder);
```

This design separates authorization decisions from HTTP request handling.

The policy can also be tested independently.

# 🗁 Policy Modules and Project Structure

A larger application should organize policies according to business domains.

Example:

```text
src/
├── auth/
│   ├── authentication/
│   ├── authorization/
│   │   ├── permissions/
│   │   ├── roles/
│   │   └── policies/
│   │       ├── user.policy.js
│   │       ├── order.policy.js
│   │       ├── product.policy.js
│   │       └── report.policy.js
│   └── guards/
│
├── modules/
│   ├── users/
│   ├── orders/
│   ├── products/
│   └── reports/
│
└── common/
    ├── decorators/
    ├── middleware/
    └── exceptions/
```

For a modular monolith, policies can live inside their respective domain modules when they depend heavily on domain-specific business rules.

The important principle is that authorization logic should have a clear owner and should not be duplicated across unrelated controllers.

# 🗁 Policy Evaluation Strategies

A policy engine needs a consistent way to combine multiple authorization rules.

Common strategies include:

**Deny by Default**

Access is denied unless an explicit policy allows it.

```javascript
function authorize(user, resource, action) {
  const policy = policies[action];

  if (!policy) {
    return false;
  }

  return policy(user, resource);
}
```

This is a fundamental security principle.

Unknown actions, missing policies, and incomplete authorization data should not automatically grant access.

**Allow if Any Policy Allows**

Access is granted when at least one applicable policy returns `ALLOW`.

This is useful when multiple independent grants can provide access.

However, explicit deny rules and security boundaries must be handled carefully.

**Require All Policies to Allow**

Access is granted only when every required policy returns `ALLOW`.

```javascript
function evaluateAllPolicies(...results) {
  return results.every(result => result === true);
}
```

This is useful when several conditions must all be satisfied.

**Explicit Deny Takes Precedence**

Some policy systems give explicit deny decisions priority over allow decisions.

For example:

```text
Policy A: ALLOW user to read document
Policy B: DENY access to confidential document

Final Decision: DENY
```

The application should document its policy-combination algorithm and apply it consistently.

# 🗁 Policy Enforcement Points

A Policy Enforcement Point (PEP) is the part of a system that enforces an authorization decision.

Examples include:

* Express middleware.
* NestJS guards.
* API gateways.
* Service-layer authorization checks.
* Database row-level security.
* Backend-for-frontend request handlers.

A PEP intercepts an operation and ensures the required authorization decision is enforced.

Example:

```text
Incoming Request
       |
       v
Authentication
       |
       v
Policy Enforcement Point
       |
       | Ask for Authorization Decision
       v
Policy Decision Point
       |
       +------ ALLOW ------> Continue
       |
       +------ DENY -------> Reject
```

# 🗁 Policy Decision Points

A Policy Decision Point (PDP) evaluates policies and returns an authorization decision.

A PDP can be:

* A local authorization service.
* A shared application module.
* A dedicated authorization server.
* An external policy engine.

For example:

```javascript
async function authorize({
  subject,
  resource,
  action,
  context
}) {
  if (!subject || !resource || !action) {
    return {
      decision: "DENY",
      reason: "Missing authorization input"
    };
  }

  if (action === "update" && resource.type === "order") {
    const allowed =
      subject.permissions.includes("orders:update") &&
      subject.organizationId === resource.organizationId &&
      resource.status === "pending";

    return {
      decision: allowed ? "ALLOW" : "DENY",
      reason: allowed
        ? "Order update policy satisfied"
        : "Order update policy failed"
    };
  }

  return {
    decision: "DENY",
    reason: "No matching policy"
  };
}
```

The PEP consumes the decision:

```javascript
const result = await authorize({
  subject: req.user,
  resource: order,
  action: "update",
  context: {
    requestId: req.id
  }
});

if (result.decision !== "ALLOW") {
  return res.status(403).json({
    message: "Access denied"
  });
}
```

The example illustrates the architecture. Production systems should use validated inputs, consistent decision types, structured policy definitions, and suitable error handling.

# 🗁 Policy Enforcement in NestJS

NestJS guards can serve as policy enforcement points.

A reusable authorization service can evaluate application policies.

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class AuthorizationService {
  canUpdateOrder(user: any, order: any): boolean {
    return (
      user?.permissions?.includes("orders:update") &&
      user.organizationId === order.organizationId &&
      order.status === "pending"
    );
  }
}
```

A guard can use the service:

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable
} from "@nestjs/common";

@Injectable()
export class OrderUpdateGuard implements CanActivate {
  constructor(
    private readonly authorization: AuthorizationService
  ) {}

  async canActivate(
    context: ExecutionContext
  ): Promise<boolean> {
    const request = context.switchToHttp().getRequest();

    const user = request.user;
    const order = await findOrderById(request.params.id);

    if (!order) {
      return false;
    }

    request.order = order;

    return this.authorization.canUpdateOrder(user, order);
  }
}
```

Apply the guard:

```typescript
import {
  Controller,
  Patch,
  Req,
  UseGuards
} from "@nestjs/common";

@Controller("orders")
export class OrdersController {
  @Patch(":id")
  @UseGuards(OrderUpdateGuard)
  update(@Req() request: any) {
    return updateOrder(
      request.order.id,
      request.body
    );
  }
}
```

This example assumes the authentication layer has already populated `request.user`.

In a production implementation, use typed request objects, inject the order repository instead of calling an unscoped global function, and return a suitable not-found response rather than silently treating every missing resource as an authorization failure.

# 🗁 External Policy Engines

Large applications may benefit from a dedicated policy engine.

A policy engine separates authorization decisions from application business code.

Examples include:

* **<Entity value="Open Policy Agent (OPA)" category="software" disambig="Policy engine for authorization and policy evaluation"/>:** Uses declarative policies written in Rego.
* **<Entity value="Casbin" category="software" disambig="Authorization library supporting RBAC, ABAC, and other models"/>:** Supports multiple authorization models.
* **<Entity value="Cerbos" category="software" disambig="Policy-based authorization system"/>:** Provides centralized authorization policies.
* **<Entity value="SpiceDB" category="software" disambig="Relationship-based authorization database"/>:** Evaluates relationship-based permissions.
* **<Entity value="OpenFGA" category="software" disambig="Relationship-based authorization system"/>:** Models and evaluates relationships between users and resources.

These tools solve different authorization problems.

| Tool | Main Approach | Common Use |
| --- | --- | --- |
| OPA | General policy evaluation | Centralized policy decisions |
| Casbin | RBAC, ABAC, and related models | Application authorization |
| Cerbos | Policy-based authorization | Fine-grained access control |
| SpiceDB | Relationship-based authorization | Complex sharing and resource relationships |
| OpenFGA | Relationship-based authorization | Fine-grained permissions at scale |

Choose a policy engine based on the complexity of the access model, operational requirements, consistency needs, and development experience.

# 🗁 Open Policy Agent (OPA)

OPA is a general-purpose policy engine that separates policy evaluation from application code.

It accepts structured input and evaluates policies written in Rego.

Example input:

```json
{
  "subject": {
    "id": "user-123",
    "permissions": ["orders:update"],
    "organization_id": "org-456"
  },
  "resource": {
    "type": "order",
    "organization_id": "org-456",
    "status": "pending"
  },
  "action": "update"
}
```

Example Rego policy:

```rego
package authorization

default allow := false

allow if {
    input.action == "update"
    input.resource.type == "order"
    "orders:update" in input.subject.permissions
    input.subject.organization_id == input.resource.organization_id
    input.resource.status == "pending"
}
```

The policy returns `true` only when all required conditions are satisfied.

The application sends authorization input to OPA and enforces the resulting decision.

Conceptually:

```text
Node.js API
    |
    | Authorization Input
    v
Open Policy Agent
    |
    | Evaluate Rego Policy
    v
Authorization Decision
    |
    +---- ALLOW
    |
    +---- DENY
```

OPA can be deployed as a local sidecar, a service, or an embedded policy engine depending on the architecture.

# 🗁 Authorization Policies and Multi-Tenancy

Multi-tenant applications must enforce tenant boundaries consistently.

A tenant is an organization, company, workspace, or customer environment sharing the same application infrastructure.

Example:

```text
Organization A
  |
  +-- User Alice
  +-- Order A-100
  +-- Order A-101

Organization B
  |
  +-- User Bob
  +-- Order B-100
  +-- Order B-101
```

Alice should not access Organization B's orders merely by changing a URL parameter.

A basic policy:

```javascript
function canAccessOrder(user, order) {
  return (
    user.organizationId === order.organizationId
  );
}
```

However, authorization should ideally be enforced at multiple layers.

For example, scope the database query itself:

```javascript
async function findOrderForUser(user, orderId) {
  return db.order.findFirst({
    where: {
      id: orderId,
      organizationId: user.organizationId
    }
  });
}
```

This example uses a Prisma-style query.

Filtering at the data-access layer reduces the risk of accidentally retrieving another tenant's resource.

For highly sensitive multi-tenant systems, consider database row-level security and additional tenant-isolation controls.

# 🗁 Policy Versioning and Change Management

Authorization policies evolve as business requirements change.

For example:

```text
Policy v1:
Managers can update all organization orders.

Policy v2:
Managers can update pending organization orders.

Policy v3:
Managers can update pending orders assigned to their team.
```

Policy changes should be treated as security-sensitive changes.

Recommended practices:

* Keep policy definitions in version control.
* Review policy changes through code review.
* Write tests for each policy.
* Document the expected behavior.
* Maintain a clear deployment strategy.
* Record important authorization configuration changes.
* Plan how policy changes affect cached decisions.
* Test backward compatibility where required.

For external policy engines, use their supported policy versioning and deployment mechanisms.

# 🗁 Authorization Decision Logging

Authorization decision logs help investigate denied requests and identify unexpected access.

Example:

```json
{
  "decision": "DENY",
  "subjectId": "user-123",
  "resourceType": "order",
  "resourceId": "order-789",
  "action": "update",
  "policy": "order-update-policy",
  "reason": "Organization mismatch",
  "timestamp": "2026-11-22T10:00:00Z"
}
```

Useful information includes:

* Subject identifier.
* Resource type and identifier.
* Requested action.
* Authorization decision.
* Policy identifier.
* Decision reason.
* Request correlation ID.
* Timestamp.

Do not log passwords, access tokens, refresh tokens, or unnecessary sensitive personal information.

Avoid exposing detailed internal policy reasoning to clients when it could reveal sensitive application structure.

# 🗁 Authorization Policy Testing

Policy testing should cover successful access, denied access, boundary conditions, and unexpected input.

Example test cases:

| Scenario | Expected Decision |
| --- | --- |
| Manager updates pending order in own organization | Allow |
| Manager updates completed order | Deny |
| Manager updates another organization's order | Deny |
| User lacks `orders:update` | Deny |
| User is not assigned to a restricted order | Deny |
| Missing subject | Deny |
| Missing resource | Deny |
| Unknown action | Deny |

Example Jest test:

```javascript
describe("Order update policy", () => {
  const user = {
    id: "user-123",
    organizationId: "org-456",
    permissions: ["orders:update"]
  };

  it("allows updating a pending order in the same organization", () => {
    const order = {
      organizationId: "org-456",
      status: "pending"
    };

    expect(
      canUpdateOrder(user, order)
    ).toBe(true);
  });

  it("denies updating an order from another organization", () => {
    const order = {
      organizationId: "org-999",
      status: "pending"
    };

    expect(
      canUpdateOrder(user, order)
    ).toBe(false);
  });

  it("denies updating a completed order", () => {
    const order = {
      organizationId: "org-456",
      status: "completed"
    };

    expect(
      canUpdateOrder(user, order)
    ).toBe(false);
  });
});
```

Policy tests should be independent of HTTP controllers wherever possible.

This makes authorization logic easier to verify and reduces the chance of inconsistent enforcement.

# 🗁 Authorization Policy Best Practices

* Deny access by default.
* Centralize reusable authorization policies.
* Separate authentication, permissions, and policy evaluation.
* Use RBAC for organizational responsibilities.
* Use ABAC for attribute-dependent decisions.
* Use ReBAC for ownership and relationship-dependent decisions.
* Combine authorization models when necessary.
* Enforce policies at trusted backend boundaries.
* Scope database queries to the authorized tenant or resource.
* Keep authorization decisions consistent across application services.
* Avoid duplicating policy conditions in controllers.
* Version and review security-sensitive policy changes.
* Log authorization decisions without exposing secrets.
* Test both allowed and denied scenarios.
* Define policy caching and invalidation behavior.
* Fail closed when policy evaluation fails or required information is unavailable.

# 🗁 Common Authorization Policy Mistakes

| Mistake | Problem | Better Approach |
| --- | --- | --- |
| Putting all authorization logic in controllers | Duplicated and inconsistent rules | Use centralized policy services |
| Checking only roles | Cannot express complex resource conditions | Combine roles with permissions and policies |
| Trusting frontend access restrictions | Users can bypass client-side controls | Enforce authorization on the backend |
| Ignoring tenant boundaries | Cross-tenant data exposure | Enforce tenant-scoped queries and policies |
| Allowing unknown actions | May accidentally grant access | Deny by default |
| Using inconsistent policy-combination rules | Unexpected authorization results | Document and test evaluation semantics |
| Caching decisions indefinitely | Stale access decisions | Implement explicit invalidation |
| Logging sensitive credentials | Security and privacy exposure | Log decision metadata only |
| Changing policies without tests | Unintended privilege escalation or denial | Version policies and test changes |

# 🗁 Key Takeaways

* Authorization policies define the conditions under which access is granted or denied.
* Permissions represent capabilities, while policies evaluate whether those capabilities apply in a particular context.
* RBAC grants permissions through roles.
* ABAC evaluates subject, resource, action, and environmental attributes.
* ReBAC evaluates relationships between users and resources.
* PBAC organizes authorization around explicit policy rules.
* Production applications commonly combine multiple authorization models.
* Policy Decision Points evaluate policies, while Policy Enforcement Points enforce decisions.
* Centralized policy services reduce duplication and improve testability.
* External policy engines such as OPA, Casbin, Cerbos, SpiceDB, and OpenFGA can support more advanced authorization architectures.
* Multi-tenant systems must enforce tenant boundaries at both authorization and data-access layers.
* Policy changes should be versioned, reviewed, logged, and tested.
* Deny-by-default behavior and least privilege are essential security principles.
