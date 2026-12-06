# Replace Complex Logic

Replacing complex logic is a refactoring technique that transforms difficult-to-understand implementations into simpler, more expressive structures while preserving their existing behavior.

Complex logic often develops when business rules, calculations, conditions, data transformations, and multiple responsibilities accumulate inside a single function or module.

The objective is to reduce cognitive complexity, make the implementation easier to test, and expose the intent behind the code.

Rather than merely shortening code, this refactoring focuses on choosing better abstractions and expressing operations at the appropriate level of detail.

### 🖆 Learning Objectives

By the end of this document, you will understand how to:

* Identify complex and difficult-to-maintain logic.
* Break complicated operations into smaller functions.
* Replace deeply nested expressions with simpler structures.
* Use lookup tables and decision strategies.
* Simplify complex calculations.
* Introduce domain-specific abstractions.
* Separate business rules from implementation details.
* Preserve behavior during complex refactoring.
* Test and verify refactored implementations.

# 🗁 Understanding Complex Logic

Complex logic occurs when code requires significant mental effort to understand, modify, or verify.

Consider:

```typescript
function calculateFinalPrice(
  price: number,
  customerType: string,
  quantity: number,
  isHoliday: boolean
): number {
  let discount = 0;

  if (customerType === "premium") {
    if (quantity >= 10) {
      discount = 0.2;
    } else {
      discount = 0.1;
    }
  } else if (customerType === "regular") {
    if (quantity >= 20) {
      discount = 0.1;
    }
  }

  if (isHoliday) {
    discount += 0.05;
  }

  return price * quantity * (1 - discount);
}
```

The function combines several responsibilities:

* Customer classification.
* Quantity-based discount selection.
* Holiday discount calculation.
* Final price calculation.

A clearer design separates these responsibilities.

```typescript
function getCustomerDiscount(
  customerType: string,
  quantity: number
): number {
  if (customerType === "premium") {
    return quantity >= 10 ? 0.2 : 0.1;
  }

  if (customerType === "regular" && quantity >= 20) {
    return 0.1;
  }

  return 0;
}

function getHolidayDiscount(isHoliday: boolean): number {
  return isHoliday ? 0.05 : 0;
}

function calculateFinalPrice(
  price: number,
  customerType: string,
  quantity: number,
  isHoliday: boolean
): number {
  const customerDiscount = getCustomerDiscount(
    customerType,
    quantity
  );

  const holidayDiscount = getHolidayDiscount(isHoliday);

  const totalDiscount = customerDiscount + holidayDiscount;

  return price * quantity * (1 - totalDiscount);
}
```

The implementation now separates the discount rules from the final calculation.

This example preserves the original arithmetic, including additive discounts. Whether that discount policy is correct is a separate business decision and should not be changed during a behavior-preserving refactoring.

### 🖆 Signs of Complex Logic

Look for:

* Functions performing several unrelated operations.
* Long conditional chains.
* Deeply nested loops and conditions.
* Repeated calculations.
* Large expressions with unclear intermediate values.
* Multiple responsibilities in one function.
* Complicated state transitions.
* Excessive Boolean flags.
* Business rules mixed with infrastructure code.
* Logic that is difficult to test independently.

# 🗁 Break Large Operations into Smaller Functions

A function should have a clear responsibility and a manageable level of complexity.

### 🖆 Before Refactoring

```typescript
function generateInvoice(order: Order) {
  const subtotal = order.items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );

  let discount = 0;

  if (order.customer.membership === "premium") {
    discount = subtotal * 0.1;
  }

  const discountedTotal = subtotal - discount;
  const tax = discountedTotal * 0.15;
  const finalTotal = discountedTotal + tax;

  return {
    invoiceId: crypto.randomUUID(),
    subtotal,
    discount,
    tax,
    finalTotal
  };
}
```

### 🖆 After Refactoring

```typescript
function calculateSubtotal(order: Order): number {
  return order.items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}

function calculateDiscount(
  subtotal: number,
  membership: string
): number {
  return membership === "premium"
    ? subtotal * 0.1
    : 0;
}

function calculateTax(amount: number): number {
  return amount * 0.15;
}

function generateInvoice(order: Order) {
  const subtotal = calculateSubtotal(order);

  const discount = calculateDiscount(
    subtotal,
    order.customer.membership
  );

  const discountedTotal = subtotal - discount;
  const tax = calculateTax(discountedTotal);
  const finalTotal = discountedTotal + tax;

  return {
    invoiceId: crypto.randomUUID(),
    subtotal,
    discount,
    tax,
    finalTotal
  };
}
```

Each extracted function represents a meaningful operation.

### 🖆 Benefits of Smaller Functions

* Individual operations are easier to understand.
* Business calculations can be tested independently.
* Changes affect smaller areas of the codebase.
* Reusable operations become easier to identify.
* The main function communicates the overall workflow.

Avoid creating excessively small functions that merely rename trivial expressions without improving clarity.

# 🗁 Replace Complex Conditional Chains

Long conditional chains often indicate that decision-making logic should be separated from the operation being performed.

### 🖆 Before Refactoring

```typescript
function calculateShipping(
  country: string,
  weight: number
): number {
  if (country === "US") {
    if (weight <= 1) return 10;
    if (weight <= 5) return 20;
    return 40;
  }

  if (country === "UK") {
    if (weight <= 1) return 15;
    if (weight <= 5) return 25;
    return 45;
  }

  if (country === "BD") {
    if (weight <= 1) return 5;
    if (weight <= 5) return 12;
    return 25;
  }

  return 50;
}
```

### 🖆 After Refactoring with Lookup Configuration

```typescript
interface ShippingRates {
  light: number;
  medium: number;
  heavy: number;
}

const SHIPPING_RATES: Record<string, ShippingRates> = {
  US: {
    light: 10,
    medium: 20,
    heavy: 40
  },
  UK: {
    light: 15,
    medium: 25,
    heavy: 45
  },
  BD: {
    light: 5,
    medium: 12,
    heavy: 25
  }
};

function getWeightCategory(weight: number): keyof ShippingRates {
  if (weight <= 1) return "light";
  if (weight <= 5) return "medium";

  return "heavy";
}

function calculateShipping(
  country: string,
  weight: number
): number {
  const rates = SHIPPING_RATES[country];

  if (!rates) {
    return 50;
  }

  const category = getWeightCategory(weight);

  return rates[category];
}
```

The country-specific configuration is separated from weight classification and price selection.

This makes the implementation easier to extend when additional countries are introduced.

# 🗁 Replace Repeated Calculations

Complex expressions become difficult to understand when the same calculation is repeated.

Extract intermediate values with meaningful names.

### 🖆 Before Refactoring

```typescript
function calculateLoanPayment(
  principal: number,
  annualRate: number,
  years: number
): number {
  return (
    principal *
    (annualRate / 12) *
    Math.pow(1 + annualRate / 12, years * 12)
  ) /
    (
      Math.pow(1 + annualRate / 12, years * 12) - 1
    );
}
```

### 🖆 After Refactoring

```typescript
function calculateMonthlyInterestRate(
  annualRate: number
): number {
  return annualRate / 12;
}

function calculateTotalPayments(years: number): number {
  return years * 12;
}

function calculateLoanPayment(
  principal: number,
  annualRate: number,
  years: number
): number {
  const monthlyRate = calculateMonthlyInterestRate(annualRate);
  const totalPayments = calculateTotalPayments(years);

  const compoundFactor = Math.pow(
    1 + monthlyRate,
    totalPayments
  );

  return (
    principal *
    monthlyRate *
    compoundFactor
  ) / (compoundFactor - 1);
}
```

The refactored version exposes the intermediate calculations.

For a production financial calculation, also define the supported interest-rate representation, zero-interest behavior, rounding policy, and input constraints. Those concerns should be addressed explicitly rather than silently changing the original calculation.

# 🗁 Replace Magic Numbers with Named Constants

Unexplained numeric values make business logic difficult to interpret.

### 🖆 Before Refactoring

```typescript
function calculateSalary(
  baseSalary: number,
  experience: number
): number {
  if (experience >= 5) {
    return baseSalary * 1.2;
  }

  if (experience >= 2) {
    return baseSalary * 1.1;
  }

  return baseSalary;
}
```

### 🖆 After Refactoring

```typescript
const SENIOR_EXPERIENCE_YEARS = 5;
const MID_LEVEL_EXPERIENCE_YEARS = 2;

const SENIOR_SALARY_MULTIPLIER = 1.2;
const MID_LEVEL_SALARY_MULTIPLIER = 1.1;

function calculateSalary(
  baseSalary: number,
  experience: number
): number {
  if (experience >= SENIOR_EXPERIENCE_YEARS) {
    return baseSalary * SENIOR_SALARY_MULTIPLIER;
  }

  if (experience >= MID_LEVEL_EXPERIENCE_YEARS) {
    return baseSalary * MID_LEVEL_SALARY_MULTIPLIER;
  }

  return baseSalary;
}
```

The constants communicate the meaning of the thresholds and multipliers.

# 🗁 Replace Complex Data Transformations

Data transformations can become difficult to understand when filtering, mapping, sorting, and aggregating are combined into one expression.

### 🖆 Before Refactoring

```typescript
function getActiveCustomerEmails(customers: Customer[]): string[] {
  return customers
    .filter((customer) =>
      customer.isActive &&
      customer.email &&
      customer.emailVerified
    )
    .map((customer) => customer.email.trim().toLowerCase())
    .filter((email) => email.length > 0)
    .sort();
}
```

### 🖆 After Refactoring

```typescript
function isEligibleCustomer(customer: Customer): boolean {
  return (
    customer.isActive &&
    Boolean(customer.email) &&
    customer.emailVerified
  );
}

function normalizeEmail(email: string): string {
  return email.trim().toLowerCase();
}

function getActiveCustomerEmails(
  customers: Customer[]
): string[] {
  const eligibleCustomers = customers.filter(
    isEligibleCustomer
  );

  const normalizedEmails = eligibleCustomers
    .map((customer) => normalizeEmail(customer.email));

  const nonEmptyEmails = normalizedEmails.filter(
    (email) => email.length > 0
  );

  return nonEmptyEmails.sort();
}
```

Each transformation has a clear purpose.

The original filter order is preserved. The initial eligibility check still evaluates the raw email's truthiness, while the later filter removes emails that become empty after normalization.

# 🗁 Use Domain-Specific Types

Primitive values can make complex business logic difficult to understand.

For example, passing several strings and numbers to a function may obscure their meaning.

### 🖆 Before Refactoring

```typescript
function calculateDiscount(
  price: number,
  customerType: string,
  discountCode: string,
  isActive: boolean
): number {
  // Discount rules.
  return 0;
}
```

### 🖆 After Refactoring

```typescript
type CustomerType = "regular" | "premium" | "vip";

interface DiscountRequest {
  price: number;
  customerType: CustomerType;
  discountCode?: string;
  isActive: boolean;
}

function calculateDiscount(
  request: DiscountRequest
): number {
  // Discount rules.
  return 0;
}
```

The function now receives a meaningful domain object.

### 🖆 Benefits of Domain-Specific Types

* Improve parameter readability.
* Reduce invalid input combinations.
* Make business concepts explicit.
* Support better type checking.
* Simplify function signatures.

# 🗁 Replace Complex Logic with a Strategy

When an operation supports multiple algorithms, a strategy abstraction can separate the algorithm from the calling code.

### 🖆 Before Refactoring

```typescript
function calculateDeliveryCost(
  method: string,
  distance: number
): number {
  if (method === "standard") {
    return distance * 5;
  }

  if (method === "express") {
    return distance * 10;
  }

  if (method === "overnight") {
    return distance * 20;
  }

  throw new Error("Unsupported delivery method");
}
```

### 🖆 After Refactoring

```typescript
interface DeliveryStrategy {
  calculate(distance: number): number;
}

class StandardDelivery implements DeliveryStrategy {
  calculate(distance: number): number {
    return distance * 5;
  }
}

class ExpressDelivery implements DeliveryStrategy {
  calculate(distance: number): number {
    return distance * 10;
  }
}

class OvernightDelivery implements DeliveryStrategy {
  calculate(distance: number): number {
    return distance * 20;
  }
}

function calculateDeliveryCost(
  strategy: DeliveryStrategy,
  distance: number
): number {
  return strategy.calculate(distance);
}
```

Usage:

```typescript
const delivery = new ExpressDelivery();

const cost = calculateDeliveryCost(delivery, 20);
```

This approach is useful when delivery algorithms have different rules or are expected to grow independently.

For a small fixed mapping, a lookup object may be simpler than introducing multiple classes.

# 🗁 Separate Business Logic from Infrastructure

Complex logic often becomes difficult to maintain when business rules are mixed with database access, HTTP handling, logging, and external service calls.

### 🖆 Before Refactoring

```typescript
async function createOrder(req: Request, res: Response) {
  const user = await database.users.findById(req.body.userId);

  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  if (!user.isActive) {
    return res.status(403).json({
      message: "Inactive user"
    });
  }

  const total = req.body.items.reduce(
    (sum: number, item: any) =>
      sum + item.price * item.quantity,
    0
  );

  const order = await database.orders.create({
    userId: user.id,
    total
  });

  return res.status(201).json(order);
}
```

The controller handles request processing, business validation, calculation, database operations, and HTTP responses.

### 🖆 After Refactoring

```typescript
interface CreateOrderInput {
  userId: string;
  items: Array<{
    price: number;
    quantity: number;
  }>;
}

class OrderService {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly orderRepository: OrderRepository
  ) {}

  async createOrder(input: CreateOrderInput) {
    const user = await this.userRepository.findById(
      input.userId
    );

    if (!user) {
      throw new Error("User not found");
    }

    if (!user.isActive) {
      throw new Error("Inactive user");
    }

    const total = input.items.reduce(
      (sum, item) => sum + item.price * item.quantity,
      0
    );

    return this.orderRepository.create({
      userId: user.id,
      total
    });
  }
}
```

The controller becomes smaller:

```typescript
async function createOrder(req: Request, res: Response) {
  try {
    const order = await orderService.createOrder(req.body);

    return res.status(201).json(order);
  } catch (error) {
    // Delegate to centralized error handling.
    throw error;
  }
}
```

The service owns the order creation workflow, while repositories handle persistence.

In a real Express application, asynchronous error propagation and centralized error middleware should follow the framework version and project conventions.

# 🗁 Reduce Cognitive Complexity

Cognitive complexity describes how difficult code is to understand based on its control flow and structure.

It increases when developers encounter:

* Nested conditions.
* Nested loops.
* Multiple decision branches.
* Complex Boolean expressions.
* Unclear control flow.
* Interdependent state changes.

### 🖆 Before Refactoring

```typescript
function validateOrder(order: Order): boolean {
  if (order) {
    if (order.items.length > 0) {
      if (order.customer) {
        if (order.customer.isActive) {
          if (order.total > 0) {
            return true;
          }
        }
      }
    }
  }

  return false;
}
```

### 🖆 After Refactoring

```typescript
function validateOrder(order: Order | null): boolean {
  if (!order) return false;
  if (order.items.length === 0) return false;
  if (!order.customer) return false;
  if (!order.customer.isActive) return false;
  if (order.total <= 0) return false;

  return true;
}
```

The guard clauses reduce nesting and make each validation rule explicit.

### 🖆 Cognitive Complexity Versus Cyclomatic Complexity

These metrics describe different aspects of complexity.

| Metric | Focus |
|---|---|
| Cyclomatic complexity | Number of independent execution paths |
| Cognitive complexity | Mental effort required to understand control flow |

A refactoring may improve readability without substantially changing the number of execution paths.

Use complexity metrics as indicators, not as absolute measures of code quality.

# 🗁 Preserve Behavior During Complex Refactoring

Complex refactoring can unintentionally alter business rules.

Consider:

```typescript
function calculateDiscount(
  price: number,
  isPremium: boolean,
  isHoliday: boolean
): number {
  let discount = 0;

  if (isPremium) {
    discount += price * 0.1;
  }

  if (isHoliday) {
    discount += price * 0.05;
  }

  return discount;
}
```

Both discounts are calculated independently and added together.

A seemingly simpler implementation:

```typescript
function calculateDiscount(
  price: number,
  isPremium: boolean,
  isHoliday: boolean
): number {
  if (isPremium || isHoliday) {
    return price * 0.1;
  }

  return 0;
}
```

is not equivalent. It changes the business calculation.

### 🖆 Refactoring Principles

* Preserve the original conditions.
* Preserve execution order where it matters.
* Preserve side effects.
* Preserve exception behavior.
* Preserve output structure.
* Preserve rounding and numerical precision.
* Preserve transaction boundaries.
* Preserve API and database contracts.

If a business rule itself needs correction, treat that as a separate change.

# 🗁 Testing Complex Logic

Testing is essential when replacing complex implementations.

### 🖆 Unit Tests

Test individual extracted functions independently.

```typescript
describe("calculateCustomerDiscount", () => {
  it("returns premium discount for large orders", () => {
    expect(
      calculateCustomerDiscount("premium", 10)
    ).toBe(0.2);
  });

  it("returns regular discount for large orders", () => {
    expect(
      calculateCustomerDiscount("regular", 20)
    ).toBe(0.1);
  });

  it("returns zero for unsupported customer types", () => {
    expect(
      calculateCustomerDiscount("guest", 5)
    ).toBe(0);
  });
});
```

### 🖆 Boundary Tests

Test values around important thresholds:

* Quantity just below the discount threshold.
* Quantity exactly at the threshold.
* Quantity above the threshold.
* Zero price.
* Negative values if accepted by the domain.
* Empty collections.
* Missing entities.

### 🖆 Regression Tests

Ensure that the refactored implementation produces the same expected results as the original implementation.

For high-risk calculations, consider:

* Characterization tests.
* Golden-master tests.
* Property-based tests.
* Integration tests.
* Differential testing between old and new implementations.

# 🗁 Refactoring Workflow

### 🖆 Recommended Process

1. Identify the complex implementation.
2. Understand its responsibilities and business rules.
3. Identify independent calculations and decisions.
4. Select suitable refactoring techniques.
5. Extract functions, types, or strategies where appropriate.
6. Separate business logic from infrastructure.
7. Refactor incrementally.
8. Run tests after each meaningful change.
9. Review the final implementation for clarity.
10. Commit the completed refactoring.

### 🖆 Workflow Diagram

```mermaid
flowchart TD
    A["Identify complex logic"] --> B["Understand existing behavior"]
    B --> C["Identify responsibilities and dependencies"]
    C --> D{"Choose refactoring approach"}
    D --> E["Extract smaller functions"]
    D --> F["Simplify decisions"]
    D --> G["Introduce domain types"]
    D --> H["Apply strategy or composition"]
    E --> I["Integrate simplified implementation"]
    F --> I
    G --> I
    H --> I
    I --> J["Run tests and static checks"]
    J --> K{"Behavior preserved?"}
    K -->|No| L["Investigate differences"]
    L --> I
    K -->|Yes| M["Review and commit"]
```

### 🖆 Git Workflow

Create a focused branch:

```bash
git status
git switch -c refactor/simplify-complex-logic
```

Inspect changes:

```bash
git diff
```

Run verification:

```bash
npx tsc --noEmit
npm run lint
npm test
```

Commit:

```bash
git add .
git commit -m "refactor: simplify complex business logic"
```

# 🗁 Common Mistakes

### 🖆 Refactoring Too Much at Once

Changing many responsibilities simultaneously makes it difficult to identify the source of regressions.

Refactor one logical area at a time.

### 🖆 Creating Too Many Abstractions

Extracting every expression into a separate function can make code fragmented and harder to navigate.

Only introduce abstractions that communicate meaningful responsibilities.

### 🖆 Optimizing for Fewer Lines

Compact code is not necessarily easier to understand.

Prioritize readability, correctness, and maintainability.

### 🖆 Changing Business Rules During Refactoring

A refactoring should preserve behavior.

If business requirements need to change, separate the functional modification from the structural improvement.

### 🖆 Ignoring Performance Characteristics

A new abstraction or transformation may introduce unnecessary allocations, repeated database calls, or additional computation.

Verify performance when the refactored code is performance-sensitive.

### 🖆 Ignoring Error Handling

Moving logic into another function may accidentally change exception propagation, logging, cleanup, or transaction handling.

Review failure paths as carefully as successful paths.

# 🗁 Practical Exercise

### 🖆 Exercise: Refactor a Complex Order Calculator

Consider the following implementation:

```typescript
interface OrderItem {
  price: number;
  quantity: number;
}

interface Customer {
  membership: "basic" | "premium" | "vip";
  isActive: boolean;
}

interface Order {
  items: OrderItem[];
  customer: Customer;
  isHoliday: boolean;
}

function calculateOrderTotal(order: Order): number {
  let subtotal = 0;

  for (const item of order.items) {
    subtotal += item.price * item.quantity;
  }

  let discount = 0;

  if (order.customer.isActive) {
    if (order.customer.membership === "premium") {
      if (subtotal >= 1000) {
        discount = subtotal * 0.15;
      } else {
        discount = subtotal * 0.1;
      }
    } else if (order.customer.membership === "vip") {
      discount = subtotal * 0.2;
    }
  }

  if (order.isHoliday) {
    discount += subtotal * 0.05;
  }

  const discountedTotal = subtotal - discount;
  const tax = discountedTotal * 0.15;

  return discountedTotal + tax;
}
```

### 🖆 Requirements

* Extract subtotal calculation.
* Extract membership discount calculation.
* Extract holiday discount calculation.
* Extract tax calculation.
* Use meaningful constants.
* Preserve the original discount rules.
* Preserve additive discount behavior.
* Preserve the original tax calculation order.
* Write tests for each extracted function.

### 🖆 Suggested Solution

```typescript
const PREMIUM_DISCOUNT_RATE = 0.1;
const PREMIUM_LARGE_ORDER_RATE = 0.15;
const VIP_DISCOUNT_RATE = 0.2;
const HOLIDAY_DISCOUNT_RATE = 0.05;
const TAX_RATE = 0.15;
const LARGE_ORDER_THRESHOLD = 1000;

function calculateSubtotal(items: OrderItem[]): number {
  return items.reduce(
    (total, item) => total + item.price * item.quantity,
    0
  );
}

function calculateMembershipDiscount(
  subtotal: number,
  customer: Customer
): number {
  if (!customer.isActive) {
    return 0;
  }

  if (customer.membership === "premium") {
    return subtotal * (
      subtotal >= LARGE_ORDER_THRESHOLD
        ? PREMIUM_LARGE_ORDER_RATE
        : PREMIUM_DISCOUNT_RATE
    );
  }

  if (customer.membership === "vip") {
    return subtotal * VIP_DISCOUNT_RATE;
  }

  return 0;
}

function calculateHolidayDiscount(subtotal: number): number {
  return subtotal * HOLIDAY_DISCOUNT_RATE;
}

function calculateTax(amount: number): number {
  return amount * TAX_RATE;
}

function calculateOrderTotal(order: Order): number {
  const subtotal = calculateSubtotal(order.items);

  const membershipDiscount = calculateMembershipDiscount(
    subtotal,
    order.customer
  );

  const holidayDiscount = order.isHoliday
    ? calculateHolidayDiscount(subtotal)
    : 0;

  const totalDiscount = membershipDiscount + holidayDiscount;
  const discountedTotal = subtotal - totalDiscount;
  const tax = calculateTax(discountedTotal);

  return discountedTotal + tax;
}
```

The resulting implementation separates the calculations into smaller, testable operations while preserving the original rules.

# 🗁 Best Practices Checklist

### 🖆 Before Refactoring

* [ ] Identify complex functions and expressions.
* [ ] Understand existing business rules.
* [ ] Identify independent responsibilities.
* [ ] Inspect dependencies and side effects.
* [ ] Review existing tests.
* [ ] Identify performance-sensitive operations.

### 🖆 During Refactoring

* [ ] Extract meaningful functions.
* [ ] Replace magic numbers with named constants.
* [ ] Simplify conditional chains.
* [ ] Use domain-specific types.
* [ ] Separate business logic from infrastructure.
* [ ] Use strategies for genuinely different algorithms.
* [ ] Avoid unnecessary abstractions.
* [ ] Preserve existing behavior.

### 🖆 After Refactoring

* [ ] Run unit tests.
* [ ] Run integration tests.
* [ ] Verify boundary conditions.
* [ ] Check error handling.
* [ ] Run linting and type checks.
* [ ] Review performance where relevant.
* [ ] Inspect the complete diff.
* [ ] Confirm that behavior remains unchanged.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is complex logic in software development?
2. Why should large functions be broken into smaller functions?
3. How can lookup tables simplify conditional chains?
4. Why are named constants better than magic numbers?
5. How can domain-specific types improve complex function signatures?
6. When is the Strategy pattern appropriate?
7. What is cognitive complexity?
8. How is cognitive complexity different from cyclomatic complexity?
9. Why should business logic be separated from infrastructure?
10. How can characterization tests help during complex refactoring?

### 🖆 Answers

1. Logic that requires substantial mental effort to understand, modify, or verify.
2. Smaller functions isolate responsibilities and make operations easier to test and maintain.
3. They separate fixed mappings from decision-making code.
4. They communicate meaning and provide one authoritative location for important values.
5. They make business concepts explicit and reduce ambiguous primitive parameters.
6. When several interchangeable algorithms or behaviors need to be supported independently.
7. A measure of the mental effort required to understand code.
8. Cyclomatic complexity focuses on independent execution paths, while cognitive complexity focuses on understandability.
9. It prevents business rules from becoming tightly coupled to HTTP, databases, and external services.
10. They capture existing behavior before refactoring so the new implementation can be compared against it.

# 🗁 Key Takeaways

* Complex logic increases cognitive effort and maintenance costs.
* Break large operations into cohesive functions.
* Replace complicated conditional chains with clearer structures.
* Use named constants and domain-specific types.
* Separate business rules from infrastructure concerns.
* Apply strategies and composition when they provide real design benefits.
* Avoid unnecessary abstractions.
* Preserve calculations, side effects, and error behavior.
* Use automated tests to verify behavioral equivalence.
* Refactor incrementally and review every meaningful change.

The purpose of replacing complex logic is to make the implementation communicate its intent clearly while preserving the behavior that existing users and systems depend on.
