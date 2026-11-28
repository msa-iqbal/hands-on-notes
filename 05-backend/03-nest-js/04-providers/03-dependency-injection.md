# NestJS Dependency Injection

Dependency Injection (DI) is a design pattern that allows a class to receive the dependencies it needs from an external system instead of creating those dependencies itself.

NestJS uses Dependency Injection as a core mechanism for managing application components.

For example, consider an order management application:

```text
OrdersController
       |
       v
OrdersService
       |
       +------> UsersService
       |
       +------> PaymentsService
       |
       +------> NotificationsService
```

`OrdersService` depends on several other services.

Instead of manually creating those services, NestJS resolves and injects them through its dependency injection container.

This provides:

* Loose coupling.
* Reusable components.
* Easier testing.
* Centralized dependency management.
* Flexible implementations.
* Better application architecture.

Understanding dependency injection is essential for developing maintainable NestJS applications.

# 🗁 Understanding Dependencies

A dependency is an object or component that another class needs to perform its responsibilities.

For example:

```typescript
class UsersService {
  findAll() {
    return [];
  }
}

class OrdersService {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  findOrders() {
    const users = this.usersService.findAll();

    return users;
  }
}
```

Here, `OrdersService` depends on `UsersService`.

The dependency relationship is:

```text
OrdersService
      |
      v
UsersService
```

`OrdersService` cannot perform its `findOrders()` operation without access to `UsersService`.

This is a dependency relationship.

# 🗁 The Problem Without Dependency Injection

Without dependency injection, a class may create its dependencies directly.

Example:

```typescript
class UsersService {
  findAll() {
    return [];
  }
}

class OrdersService {
  private readonly usersService: UsersService;

  constructor() {
    this.usersService = new UsersService();
  }

  findOrders() {
    return this.usersService.findAll();
  }
}
```

This implementation works, but it introduces tight coupling.

`OrdersService` is responsible for creating `UsersService`.

This creates several problems:

* Replacing the dependency becomes difficult.
* Testing requires additional setup.
* Mocking dependencies becomes harder.
* Object creation is distributed across the application.
* Configuration and lifecycle management become more complicated.

As applications grow, manually managing dependencies becomes difficult.

# 🗁 Understanding Dependency Injection

Dependency Injection moves dependency creation and management outside the consuming class.

Instead of creating `UsersService` internally, `OrdersService` declares that it needs it.

Example:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  findAll() {
    return [];
  }
}
```

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class OrdersService {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  findOrders() {
    return this.usersService.findAll();
  }
}
```

Register both providers:

```typescript
import { Module } from '@nestjs/common';

@Module({
  providers: [
    UsersService,
    OrdersService,
  ],
})
export class AppModule {}
```

NestJS manages their creation and injects `UsersService` into `OrdersService`.

The consuming class declares its requirements without controlling how those dependencies are instantiated.

# 🗁 Understanding the Dependency Injection Container

The dependency injection container is responsible for managing registered providers and resolving their dependencies.

NestJS uses module metadata to understand which providers are available in each module context.

Consider:

```text
AppModule
   |
   +---- UsersService
   |
   +---- OrdersService
              |
              v
         UsersService
```

When NestJS initializes the application, it:

* Reads module metadata.
* Registers providers.
* Identifies constructor dependencies.
* Resolves dependency tokens.
* Creates provider instances according to their scopes.
* Injects the resolved dependencies.

The container also manages provider visibility through module imports and exports.

You generally interact with this container through NestJS decorators and module configuration rather than managing provider instances manually.

# 🗁 Constructor Injection

Constructor injection is the standard dependency injection approach in NestJS.

A dependency is declared as a constructor parameter.

Example:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class PaymentsService {
  processPayment(amount: number) {
    return {
      amount,
      status: 'completed',
    };
  }
}
```

Inject it into another service:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class OrdersService {
  constructor(
    private readonly paymentsService: PaymentsService,
  ) {}

  checkout() {
    return this.paymentsService.processPayment(100);
  }
}
```

NestJS uses the constructor parameter's type metadata to identify the dependency token in this class-based example.

Constructor injection is useful because dependencies are explicit and available when the class is constructed.

# 🗁 Understanding `private readonly`

You will frequently see this syntax in NestJS applications:

```typescript
constructor(
  private readonly usersService: UsersService,
) {}
```

It is a TypeScript parameter property.

It combines a constructor parameter with a class property declaration and assignment.

Equivalent code:

```typescript
export class OrdersService {
  private readonly usersService: UsersService;

  constructor(usersService: UsersService) {
    this.usersService = usersService;
  }
}
```

The `private` modifier restricts direct access to the property from outside the class.

The `readonly` modifier prevents reassignment after initialization.

It does not make the injected object itself immutable.

# 🗁 Understanding Injection Tokens

An injection token identifies a provider inside the dependency injection container.

NestJS supports several kinds of injection tokens:

* Class references.
* Strings.
* Symbols.

A class can act as an injection token:

```typescript
providers: [
  UsersService,
]
```

A string can also act as a token:

```typescript
providers: [
  {
    provide: 'APP_NAME',
    useValue: 'My Backend',
  },
]
```

A symbol can be used:

```typescript
export const APP_CONFIG = Symbol('APP_CONFIG');
```

Register the provider:

```typescript
providers: [
  {
    provide: APP_CONFIG,
    useValue: {
      name: 'My Backend',
      port: 3000,
    },
  },
]
```

The token must match the token used when injecting the provider.

# 🗁 Using `@Inject()`

The `@Inject()` decorator explicitly identifies the token that NestJS should resolve.

It is especially useful when injecting providers registered with string or symbol tokens.

Example:

```typescript
import {
  Inject,
  Injectable,
} from '@nestjs/common';

export const APP_NAME = Symbol('APP_NAME');

@Injectable()
export class AppService {
  constructor(
    @Inject(APP_NAME)
    private readonly appName: string,
  ) {}

  getAppName() {
    return this.appName;
  }
}
```

Register the provider:

```typescript
@Module({
  providers: [
    AppService,
    {
      provide: APP_NAME,
      useValue: 'My Backend',
    },
  ],
})
export class AppModule {}
```

Here:

* `APP_NAME` identifies the provider.
* `useValue` supplies its value.
* `@Inject(APP_NAME)` requests that value.

For normal class-based providers, NestJS can usually identify the dependency through constructor type metadata without explicitly using `@Inject()`.

# 🗁 Class-Based Dependency Injection

Class-based injection is the most common approach in NestJS.

Example:

```typescript
@Injectable()
export class EmailService {
  sendEmail(email: string) {
    return `Email sent to ${email}`;
  }
}
```

Inject the service:

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly emailService: EmailService,
  ) {}

  register(email: string) {
    return this.emailService.sendEmail(email);
  }
}
```

Register the providers:

```typescript
@Module({
  providers: [
    UsersService,
    EmailService,
  ],
})
export class UsersModule {}
```

NestJS resolves the class token `EmailService` and supplies its managed instance.

# 🗁 Dependency Injection with Custom Tokens

Sometimes an application needs to inject an implementation through an abstraction rather than a concrete class.

For example, a payment system may support different payment providers.

Define an abstraction:

```typescript
export interface PaymentGateway {
  charge(amount: number): Promise<void>;
}
```

Implement it:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class StripePaymentGateway implements PaymentGateway {
  async charge(amount: number) {
    console.log(`Charging ${amount} using Stripe`);
  }
}
```

Define a token:

```typescript
export const PAYMENT_GATEWAY = Symbol('PAYMENT_GATEWAY');
```

Register the implementation:

```typescript
@Module({
  providers: [
    {
      provide: PAYMENT_GATEWAY,
      useClass: StripePaymentGateway,
    },
  ],
})
export class PaymentsModule {}
```

Inject it:

```typescript
import {
  Inject,
  Injectable,
} from '@nestjs/common';

@Injectable()
export class OrdersService {
  constructor(
    @Inject(PAYMENT_GATEWAY)
    private readonly paymentGateway: PaymentGateway,
  ) {}

  async checkout() {
    await this.paymentGateway.charge(100);
  }
}
```

TypeScript interfaces are removed during compilation, so they cannot serve as runtime injection tokens.

That is why the example uses a symbol token.

This approach makes it easier to replace one implementation with another without changing the consuming service.

# 🗁 Dependency Injection Across Modules

NestJS modules define boundaries for provider visibility.

A provider registered in one module is not automatically available in another module.

Consider:

```text
UsersModule
   |
   +---- UsersService

OrdersModule
   |
   +---- OrdersService
```

Suppose `OrdersService` needs `UsersService`.

The users module must export its provider.

`users/users.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UsersService } from './users.service';

@Module({
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

The orders module must import the users module.

`orders/orders.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UsersModule } from '../users/users.module';
import { OrdersService } from './orders.service';

@Module({
  imports: [UsersModule],
  providers: [OrdersService],
})
export class OrdersModule {}
```

Now `OrdersService` can inject `UsersService`.

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  findUserOrders(userId: number) {
    return this.usersService.findOne(userId);
  }
}
```

The important relationship is:

```text
UsersModule
    |
    | exports UsersService
    |
    v
OrdersModule
    |
    | imports UsersModule
    |
    v
OrdersService
    |
    | injects
    v
UsersService
```

This makes dependencies explicit and preserves module boundaries.

# 🗁 Understanding Provider Scope and Dependency Injection

NestJS supports three common provider scopes.

| Scope | Behavior |
| --- | --- |
| `DEFAULT` | Shared provider instance |
| `REQUEST` | Instance associated with a request context |
| `TRANSIENT` | Separate instance for each consumer |

**Singleton scope**

This is the default.

```typescript
@Injectable()
export class UsersService {}
```

NestJS normally creates one shared instance within the relevant module context.

**Request scope**

```typescript
import {
  Injectable,
  Scope,
} from '@nestjs/common';

@Injectable({
  scope: Scope.REQUEST,
})
export class RequestContextService {}
```

The provider is associated with the current request context.

A request-scoped dependency can cause the scope to propagate to providers that depend on it.

**Transient scope**

```typescript
@Injectable({
  scope: Scope.TRANSIENT,
})
export class LoggerService {}
```

A new instance is created for each consumer that injects the transient provider.

Choose the scope based on actual lifecycle requirements. Singleton providers are generally the most efficient default.

# 🗁 Understanding Optional Dependencies

Sometimes a provider dependency is optional.

NestJS provides the `@Optional()` decorator for this purpose.

Example:

```typescript
import {
  Injectable,
  Optional,
} from '@nestjs/common';

@Injectable()
export class LoggerService {
  constructor(
    @Optional()
    private readonly optionalLogger?: CustomLoggerService,
  ) {}

  log(message: string) {
    if (this.optionalLogger) {
      this.optionalLogger.log(message);
      return;
    }

    console.log(message);
  }
}
```

If NestJS cannot resolve the optional dependency, it can provide `undefined` instead of failing dependency resolution.

The class should handle the missing dependency correctly.

Optional injection is useful for genuinely optional integrations, not as a replacement for proper provider registration.

# 🗁 Understanding Circular Dependencies

A circular dependency occurs when two or more providers depend on each other.

Example:

```text
UsersService
     |
     v
OrdersService
     |
     v
UsersService
```

Example:

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly ordersService: OrdersService,
  ) {}
}
```

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly usersService: UsersService,
  ) {}
}
```

This creates a circular dependency.

Circular dependencies can make application architecture harder to understand and maintain.

A common solution is to redesign the dependency relationship.

For example, extract shared functionality into a third provider:

```text
UsersService ----\
                  \
                   SharedService
                  /
OrdersService ---/
```

When a circular dependency is unavoidable, NestJS provides `forwardRef()`.

# 🗁 Using `forwardRef()`

The `forwardRef()` utility allows NestJS to resolve certain circular provider and module references.

Example:

```typescript
import {
  Injectable,
  Inject,
  forwardRef,
} from '@nestjs/common';

@Injectable()
export class UsersService {
  constructor(
    @Inject(forwardRef(() => OrdersService))
    private readonly ordersService: OrdersService,
  ) {}
}
```

The other side must also use a forward reference:

```typescript
@Injectable()
export class OrdersService {
  constructor(
    @Inject(forwardRef(() => UsersService))
    private readonly usersService: UsersService,
  ) {}
}
```

If the circular dependency crosses module boundaries, the module imports may also require `forwardRef()`.

Example:

```typescript
@Module({
  imports: [
    forwardRef(() => OrdersModule),
  ],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

`forwardRef()` is a mechanism for resolving certain circular references, not a general architecture strategy.

Whenever possible, redesign the dependency graph to avoid circular dependencies.

# 🗁 Understanding Factory-Based Injection

Factory providers allow dependencies to be created dynamically.

Example:

```typescript
export const DATABASE_OPTIONS = Symbol('DATABASE_OPTIONS');

@Module({
  providers: [
    {
      provide: DATABASE_OPTIONS,
      useFactory: (configService: ConfigService) => ({
        host: configService.get<string>('DB_HOST'),
        port: configService.get<number>('DB_PORT'),
      }),
      inject: [ConfigService],
    },
  ],
})
export class DatabaseModule {}
```

NestJS resolves `ConfigService` and passes it into the factory.

The factory then creates the database options object.

This pattern is useful for:

* Database connections.
* External API clients.
* Dynamic application configuration.
* Conditional implementations.
* Third-party library initialization.

Factory providers can also return Promises when initialization requires asynchronous work.

# 🗁 Understanding the Dependency Graph

A dependency graph describes how application components depend on one another.

Example:

```text
AppModule
   |
   +---- UsersModule
   |        |
   |        +---- UsersController
   |        |
   |        +---- UsersService
   |                 |
   |                 v
   |             UsersRepository
   |
   +---- OrdersModule
            |
            +---- OrdersController
            |
            +---- OrdersService
                     |
                     +---- UsersService
                     |
                     +---- PaymentsService
```

A well-designed dependency graph should have clear responsibilities and understandable relationships.

Good dependency design generally favors:

* Explicit dependencies.
* Small, cohesive providers.
* Stable abstractions.
* Minimal circular references.
* Clear module boundaries.

Avoid building a dependency graph where every provider depends on many unrelated providers.

# 🗁 Dependency Injection and SOLID Principles

Dependency Injection works particularly well with several SOLID principles.

**Single Responsibility Principle**

A class should have one primary reason to change.

Example:

* `UsersService` handles user-related application logic.
* `EmailService` handles email delivery.
* `PaymentsService` handles payment operations.

**Open/Closed Principle**

Components should be open for extension but closed for unnecessary modification.

An implementation can be replaced through an injection token without rewriting every consumer.

**Liskov Substitution Principle**

Alternative implementations should respect the contract expected by their consumers.

A replacement payment gateway should preserve the expected payment behavior.

**Interface Segregation Principle**

Consumers should depend on small, focused contracts instead of large interfaces containing unrelated methods.

**Dependency Inversion Principle**

High-level application logic should depend on abstractions rather than concrete infrastructure implementations.

For example, an order service can depend on a `PaymentGateway` abstraction instead of directly depending on a particular payment SDK.

Dependency Injection is a practical mechanism that helps implement these design principles, especially Dependency Inversion.

# 🗁 Testing with Dependency Injection

Dependency Injection makes it easier to test a class independently.

Example service:

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly paymentsService: PaymentsService,
  ) {}

  checkout(amount: number) {
    return this.paymentsService.charge(amount);
  }
}
```

In a unit test, replace `PaymentsService` with a mock provider.

```typescript
import { Test, TestingModule } from '@nestjs/testing';

describe('OrdersService', () => {
  let ordersService: OrdersService;

  const paymentsService = {
    charge: jest.fn().mockResolvedValue({
      status: 'completed',
    }),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        OrdersService,
        {
          provide: PaymentsService,
          useValue: paymentsService,
        },
      ],
    }).compile();

    ordersService = module.get<OrdersService>(OrdersService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  it('should complete checkout', async () => {
    const result = await ordersService.checkout(100);

    expect(result).toEqual({
      status: 'completed',
    });

    expect(paymentsService.charge).toHaveBeenCalledWith(100);
  });
});
```

The test replaces the real payment implementation with a controlled mock.

This allows the test to focus on the behavior of `OrdersService` without making actual payment requests.

# 🗁 Common Dependency Injection Mistakes

**Forgetting to register a provider**

NestJS cannot resolve a provider that is not registered in the relevant module context.

**Forgetting to export a provider**

A provider needed by another module must be exported from its owning module.

**Forgetting to import the module**

The consuming module must import the module that exports the required provider.

**Using the wrong injection token**

The token used during injection must match the registered provider token.

**Using interfaces as runtime tokens**

TypeScript interfaces do not exist at runtime. Use a class, string, or symbol token.

**Creating dependencies manually**

Manual instantiation bypasses NestJS's dependency injection container.

**Creating unnecessary circular dependencies**

Circular references often indicate unclear responsibilities or poor module boundaries.

**Using request scope unnecessarily**

Request-scoped providers introduce additional lifecycle complexity and can affect performance.

**Sharing mutable state through singleton providers**

Singleton services should not store request-specific mutable data in instance properties.

# 🗁 Best Practices

* Prefer constructor injection.
* Register providers in the appropriate module.
* Export only providers required by other modules.
* Use explicit injection tokens for abstract dependencies.
* Prefer symbols for custom tokens when appropriate.
* Depend on abstractions for replaceable infrastructure components.
* Keep the dependency graph understandable.
* Avoid unnecessary circular dependencies.
* Prefer singleton scope unless another lifecycle is required.
* Keep singleton providers stateless with respect to individual requests.
* Use factory providers for dynamic initialization.
* Replace external dependencies with mocks during unit testing.
* Keep module boundaries explicit.
* Avoid using the dependency injection container as a service locator throughout application code.

# 🗁 Key Takeaways

* Dependency Injection supplies a class with the dependencies it needs.
* NestJS manages dependencies through its dependency injection container.
* Constructor injection is the standard approach.
* `@Inject()` explicitly identifies a provider token.
* Class references, strings, and symbols can act as injection tokens.
* Modules control provider visibility through imports and exports.
* Provider scopes determine instance lifecycle behavior.
* `@Optional()` supports optional dependencies.
* `forwardRef()` can resolve certain circular dependency references.
* Factory providers support dynamic dependency creation.
* Dependency Injection supports loose coupling and the Dependency Inversion Principle.
* Mock providers make isolated unit testing easier.

# 🗁 Practice Exercises

* Create a `UsersService` provider.
* Create an `OrdersService` that depends on `UsersService`.
* Register both providers in a module.
* Inject a service into a controller.
* Create a custom symbol injection token.
* Register a value provider using `useValue`.
* Inject the custom token using `@Inject()`.
* Replace a concrete implementation with `useClass`.
* Create a factory provider using `useFactory`.
* Export a provider from one module.
* Import that module into another module.
* Implement an optional dependency using `@Optional()`.
* Create two providers with a circular dependency and resolve it using `forwardRef()`.
* Refactor the circular dependency into a shared provider.
* Write a unit test that replaces a dependency with a mock provider.
* Design a payment service that depends on a `PaymentGateway` abstraction rather than a specific payment provider.

The objective is to understand how NestJS resolves dependencies, manages provider instances, connects modules, and supports loosely coupled application architecture.
