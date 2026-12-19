# NestJS Custom Providers

NestJS provides a flexible dependency injection system that allows applications to register providers in different ways.

So far, we have primarily used class-based providers:

```typescript
@Injectable()
export class UsersService {
  findAll() {
    return [];
  }
}
```

```typescript
@Module({
  providers: [UsersService],
})
export class UsersModule {}
```

However, real-world applications often need more than simple class registration.

For example:

* Injecting configuration values.
* Registering third-party library instances.
* Choosing implementations dynamically.
* Creating database connections.
* Sharing existing provider instances.
* Registering reusable infrastructure components.
* Mocking dependencies during testing.

NestJS supports custom providers to handle these requirements.

Custom providers allow developers to control how a dependency is registered and resolved.

# 🗁 What Is a Custom Provider?

A custom provider is an explicit provider definition that tells NestJS how to supply a dependency.

A custom provider generally contains:

* `provide` — the injection token.
* A strategy such as `useClass`, `useValue`, `useFactory`, or `useExisting`.

Example:

```typescript
@Module({
  providers: [
    {
      provide: 'APP_NAME',
      useValue: 'My Backend',
    },
  ],
})
export class AppModule {}
```

Here:

* `'APP_NAME'` is the injection token.
* `useValue` defines the value supplied by NestJS.

Inject the provider:

```typescript
@Injectable()
export class AppService {
  constructor(
    @Inject('APP_NAME')
    private readonly appName: string,
  ) {}

  getAppName() {
    return this.appName;
  }
}
```

Custom providers are useful whenever the dependency cannot be represented by a simple class registration.

# 🗁 Understanding Provider Tokens

Every provider is identified by an injection token.

NestJS supports:

* Class references.
* String tokens.
* Symbol tokens.

Class token:

```typescript
providers: [
  UsersService,
]
```

String token:

```typescript
providers: [
  {
    provide: 'APP_NAME',
    useValue: 'My Backend',
  },
]
```

Symbol token:

```typescript
export const APP_CONFIG = Symbol('APP_CONFIG');
```

Register the symbol token:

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

Inject it:

```typescript
constructor(
  @Inject(APP_CONFIG)
  private readonly config: AppConfig,
) {}
```

For larger applications, define custom tokens in a dedicated file.

Example:

```text
src/
└── common/
    └── constants/
        └── injection-tokens.ts
```

```typescript
export const APP_CONFIG = Symbol('APP_CONFIG');
export const PAYMENT_GATEWAY = Symbol('PAYMENT_GATEWAY');
export const CACHE_CLIENT = Symbol('CACHE_CLIENT');
export const DATABASE_CONNECTION = Symbol('DATABASE_CONNECTION');
```

Centralized tokens reduce duplication and prevent accidental token mismatches.

# 🗁 Using `useValue`

The `useValue` strategy registers a fixed value or an already-created object.

It is useful for:

* Application constants.
* Configuration objects.
* Feature flags.
* Third-party instances.
* Mock implementations.
* Test dependencies.

Example:

```typescript
export const APP_CONFIG = Symbol('APP_CONFIG');

interface AppConfig {
  name: string;
  environment: string;
  port: number;
}

@Module({
  providers: [
    {
      provide: APP_CONFIG,
      useValue: {
        name: 'My Backend',
        environment: 'development',
        port: 3000,
      } satisfies AppConfig,
    },
  ],
})
export class AppModule {}
```

Inject the value:

```typescript
@Injectable()
export class AppService {
  constructor(
    @Inject(APP_CONFIG)
    private readonly config: AppConfig,
  ) {}

  getConfiguration() {
    return this.config;
  }
}
```

The `satisfies` operator checks that the object conforms to the interface without changing its inferred type.

`useValue` does not automatically create a new instance each time the provider is injected. It supplies the registered value.

# 🗁 Registering Third-Party Instances

Custom providers are useful when integrating external libraries.

For example, suppose an application uses a third-party SDK.

Create a token:

```typescript
export const PAYMENT_CLIENT = Symbol('PAYMENT_CLIENT');
```

Register an SDK instance:

```typescript
@Module({
  providers: [
    {
      provide: PAYMENT_CLIENT,
      useValue: new PaymentSDK({
        apiKey: process.env.PAYMENT_API_KEY,
      }),
    },
  ],
})
export class PaymentsModule {}
```

Inject it:

```typescript
@Injectable()
export class PaymentsService {
  constructor(
    @Inject(PAYMENT_CLIENT)
    private readonly paymentClient: PaymentSDK,
  ) {}

  async charge(amount: number) {
    return this.paymentClient.charge({
      amount,
    });
  }
}
```

This separates external library initialization from application logic.

For SDKs that require asynchronous initialization, prefer an asynchronous factory provider.

# 🗁 Using `useClass`

The `useClass` strategy tells NestJS which class should implement a provider token.

It is useful when an application needs interchangeable implementations.

Example:

```typescript
export abstract class NotificationService {
  abstract send(message: string): Promise<void>;
}
```

Create an implementation:

```typescript
@Injectable()
export class EmailNotificationService
  implements NotificationService {
  async send(message: string) {
    console.log(`Email: ${message}`);
  }
}
```

Register the implementation:

```typescript
@Module({
  providers: [
    {
      provide: NotificationService,
      useClass: EmailNotificationService,
    },
  ],
})
export class NotificationsModule {}
```

Inject the abstraction:

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly notificationService: NotificationService,
  ) {}

  async createOrder() {
    await this.notificationService.send('Order created');
  }
}
```

The consuming service depends on the abstraction rather than a specific notification implementation.

The module can change the implementation without requiring changes to `OrdersService`.

# 🗁 Choosing an Implementation Dynamically

Sometimes the application needs to select an implementation based on configuration.

For example:

```typescript
const notificationProvider =
  process.env.NOTIFICATION_PROVIDER === 'sms'
    ? SmsNotificationService
    : EmailNotificationService;
```

Register the selected implementation:

```typescript
@Module({
  providers: [
    {
      provide: NotificationService,
      useClass: notificationProvider,
    },
  ],
})
export class NotificationsModule {}
```

This example assumes both implementations satisfy the same abstraction.

For production systems, validate configuration values explicitly and fail during startup if an unsupported provider is selected.

# 🗁 Using `useFactory`

The `useFactory` strategy creates a provider through a factory function.

It is particularly useful when a dependency requires runtime configuration or initialization logic.

Example:

```typescript
export const DATABASE_OPTIONS = Symbol('DATABASE_OPTIONS');

@Module({
  providers: [
    {
      provide: DATABASE_OPTIONS,
      useFactory: () => ({
        host: process.env.DB_HOST,
        port: Number(process.env.DB_PORT ?? 5432),
        database: process.env.DB_NAME,
      }),
    },
  ],
})
export class DatabaseModule {}
```

Inject the generated configuration:

```typescript
@Injectable()
export class DatabaseService {
  constructor(
    @Inject(DATABASE_OPTIONS)
    private readonly options: DatabaseOptions,
  ) {}

  getOptions() {
    return this.options;
  }
}
```

A factory provider allows the application to construct dependencies according to runtime conditions.

For production applications, validate environment variables before using them. Avoid silently accepting invalid numeric values or missing required settings.

# 🗁 Injecting Dependencies into Factory Providers

A factory provider can receive other providers as dependencies.

Use the `inject` property.

Example:

```typescript
@Module({
  providers: [
    DatabaseOptionsFactory,
    {
      provide: DATABASE_OPTIONS,
      useFactory: (configService: ConfigService) => ({
        host: configService.getOrThrow<string>('DB_HOST'),
        port: configService.get<number>('DB_PORT', 5432),
        database: configService.getOrThrow<string>('DB_NAME'),
      }),
      inject: [ConfigService],
    },
  ],
})
export class DatabaseModule {}
```

NestJS resolves the provider listed in `inject` and passes it to the factory function.

The order of the dependencies in `inject` determines the order of the factory arguments.

Multiple dependencies are supported:

```typescript
{
  provide: APP_OPTIONS,
  useFactory: (
    configService: ConfigService,
    logger: LoggerService,
  ) => {
    logger.log('Creating application options');

    return {
      environment: configService.get('NODE_ENV'),
    };
  },
  inject: [
    ConfigService,
    LoggerService,
  ],
}
```

This is useful when provider creation depends on several application services.

# 🗁 Asynchronous Factory Providers

Some dependencies require asynchronous initialization.

Examples include:

* Database connections.
* External API clients.
* Cloud SDK initialization.
* Message broker connections.
* Cryptographic key loading.

A factory provider can return a Promise.

Example:

```typescript
export const DATABASE_CONNECTION = Symbol('DATABASE_CONNECTION');

@Module({
  providers: [
    {
      provide: DATABASE_CONNECTION,
      useFactory: async (configService: ConfigService) => {
        const connection = await createDatabaseConnection({
          host: configService.getOrThrow<string>('DB_HOST'),
          port: configService.get<number>('DB_PORT', 5432),
        });

        return connection;
      },
      inject: [ConfigService],
    },
  ],
  exports: [DATABASE_CONNECTION],
})
export class DatabaseModule {}
```

NestJS waits for the asynchronous factory to resolve before completing the resolution of providers that depend on it.

This is useful when application startup depends on successfully establishing an external resource.

Make sure resources created by factories have an appropriate cleanup strategy, such as a provider implementing `OnApplicationShutdown`.

# 🗁 Using `useExisting`

The `useExisting` strategy creates an alias for an existing provider.

It allows the same provider instance to be accessed through another injection token.

Example:

```typescript
@Injectable()
export class LoggerService {
  log(message: string) {
    console.log(message);
  }
}
```

Register the alias:

```typescript
@Module({
  providers: [
    LoggerService,
    {
      provide: 'APP_LOGGER',
      useExisting: LoggerService,
    },
  ],
  exports: ['APP_LOGGER'],
})
export class LoggerModule {}
```

Inject the alias:

```typescript
@Injectable()
export class UsersService {
  constructor(
    @Inject('APP_LOGGER')
    private readonly logger: LoggerService,
  ) {}

  findAll() {
    this.logger.log('Fetching users');

    return [];
  }
}
```

`useExisting` reuses the existing provider rather than creating another instance.

This is especially useful when an application exposes a provider through multiple tokens.

# 🗁 Comparing Custom Provider Strategies

| Strategy | Purpose | Typical use case |
| --- | --- | --- |
| `useClass` | Selects a class implementation | Payment or notification implementation |
| `useValue` | Supplies an existing value | Configuration or SDK instance |
| `useFactory` | Creates a value dynamically | Database connection |
| `useExisting` | Aliases an existing provider | Shared logger |

Example:

```typescript
@Module({
  providers: [
    {
      provide: 'APP_NAME',
      useValue: 'My Backend',
    },
    {
      provide: NotificationService,
      useClass: EmailNotificationService,
    },
    {
      provide: DATABASE_OPTIONS,
      useFactory: (config: ConfigService) => ({
        host: config.getOrThrow('DB_HOST'),
      }),
      inject: [ConfigService],
    },
    LoggerService,
    {
      provide: 'APP_LOGGER',
      useExisting: LoggerService,
    },
  ],
})
export class AppModule {}
```

Choose the strategy that best describes how the dependency should be supplied.

# 🗁 Creating a Custom Database Provider

A database connection is a practical example of a custom provider.

Suppose the application needs to create a PostgreSQL connection during startup.

Define the token:

```typescript
export const DATABASE_CONNECTION = Symbol('DATABASE_CONNECTION');
```

Register the connection:

```typescript
@Module({
  providers: [
    {
      provide: DATABASE_CONNECTION,
      useFactory: async (configService: ConfigService) => {
        const pool = new Pool({
          host: configService.getOrThrow<string>('DB_HOST'),
          port: configService.get<number>('DB_PORT', 5432),
          database: configService.getOrThrow<string>('DB_NAME'),
          user: configService.getOrThrow<string>('DB_USER'),
          password: configService.getOrThrow<string>('DB_PASSWORD'),
        });

        await pool.query('SELECT 1');

        return pool;
      },
      inject: [ConfigService],
    },
    DatabaseService,
  ],
  exports: [
    DATABASE_CONNECTION,
    DatabaseService,
  ],
})
export class DatabaseModule {}
```

The example uses the PostgreSQL `pg` package's `Pool` class.

Inject the connection into a service:

```typescript
@Injectable()
export class DatabaseService {
  constructor(
    @Inject(DATABASE_CONNECTION)
    private readonly pool: Pool,
  ) {}

  async query<T>(
    sql: string,
    values: unknown[] = [],
  ) {
    return this.pool.query<T>(sql, values);
  }
}
```

This approach provides a centrally managed connection pool.

In a production application, add appropriate connection cleanup, error handling, configuration validation, and database-specific lifecycle management.

For many applications, an established NestJS database integration package or ORM may provide a more complete solution.

# 🗁 Creating a Custom Cache Provider

Custom providers can also register cache clients.

Example:

```typescript
export const CACHE_CLIENT = Symbol('CACHE_CLIENT');
```

Register a Redis client:

```typescript
@Module({
  providers: [
    {
      provide: CACHE_CLIENT,
      useFactory: async (configService: ConfigService) => {
        const client = createClient({
          url: configService.getOrThrow<string>('REDIS_URL'),
        });

        await client.connect();

        return client;
      },
      inject: [ConfigService],
    },
  ],
  exports: [CACHE_CLIENT],
})
export class CacheModule {}
```

Inject it:

```typescript
@Injectable()
export class UsersCacheService {
  constructor(
    @Inject(CACHE_CLIENT)
    private readonly redis: RedisClientType,
  ) {}

  async getUser(id: number) {
    return this.redis.get(`users:${id}`);
  }
}
```

The exact client types depend on the Redis package version.

A complete implementation should also close the Redis connection during application shutdown.

# 🗁 Custom Providers and Environment Configuration

Custom providers are frequently used with `ConfigService`.

The NestJS configuration package provides a centralized way to access application configuration.

Install it:

```bash
npm install @nestjs/config
```

Register configuration globally:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

Now a factory provider can use `ConfigService`:

```typescript
{
  provide: APP_CONFIG,
  useFactory: (configService: ConfigService) => ({
    environment: configService.get<string>('NODE_ENV', 'development'),
    port: configService.get<number>('PORT', 3000),
  }),
  inject: [ConfigService],
}
```

This separates application configuration from the implementation details of individual providers.

For stronger guarantees, validate configuration values during application startup.

# 🗁 Custom Providers in Testing

Custom providers make dependency replacement straightforward during tests.

Suppose a service depends on a payment gateway:

```typescript
export const PAYMENT_GATEWAY = Symbol('PAYMENT_GATEWAY');

@Injectable()
export class OrdersService {
  constructor(
    @Inject(PAYMENT_GATEWAY)
    private readonly paymentGateway: PaymentGateway,
  ) {}

  async checkout(amount: number) {
    return this.paymentGateway.charge(amount);
  }
}
```

A test can provide a mock implementation:

```typescript
describe('OrdersService', () => {
  let ordersService: OrdersService;

  const paymentGatewayMock = {
    charge: jest.fn().mockResolvedValue({
      status: 'completed',
    }),
  };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        OrdersService,
        {
          provide: PAYMENT_GATEWAY,
          useValue: paymentGatewayMock,
        },
      ],
    }).compile();

    ordersService = module.get<OrdersService>(OrdersService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  it('should process a checkout', async () => {
    const result = await ordersService.checkout(100);

    expect(result).toEqual({
      status: 'completed',
    });

    expect(paymentGatewayMock.charge).toHaveBeenCalledWith(100);
  });
});
```

The test does not need a real payment gateway.

This makes unit tests faster, isolated, and predictable.

# 🗁 Overriding Providers in Tests

NestJS testing utilities also support overriding providers.

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [PaymentsModule],
})
  .overrideProvider(PAYMENT_GATEWAY)
  .useValue({
    charge: jest.fn().mockResolvedValue({
      status: 'completed',
    }),
  })
  .compile();
```

This is useful when testing an existing module while replacing one of its dependencies.

The override must use the same injection token as the original provider.

# 🗁 Understanding Provider Registration Options

Custom provider definitions can also specify additional options.

For example:

```typescript
{
  provide: APP_CONFIG,
  useValue: {
    environment: 'development',
  },
}
```

The `provide` property identifies the token, while the strategy property determines how NestJS supplies the dependency.

Provider scope can also be configured where appropriate:

```typescript
{
  provide: RequestContextService,
  useClass: RequestContextService,
  scope: Scope.REQUEST,
}
```

For normal class providers, scope can instead be declared through the `@Injectable()` decorator.

Avoid adding provider options without understanding their lifecycle implications.

# 🗁 Common Custom Provider Mistakes

**Using inconsistent tokens**

The token in `@Inject()` must match the registered token.

**Using an interface as a token**

TypeScript interfaces disappear at runtime. Use a class, string, or symbol instead.

**Using `useValue` for asynchronous initialization**

If initialization requires awaiting an operation, use `useFactory` with an asynchronous function.

**Creating duplicate instances unnecessarily**

Use `useExisting` when multiple tokens should refer to the same existing provider.

**Forgetting module exports**

A custom provider must be exported if another module needs to inject it.

**Forgetting module imports**

The consuming module must import the module that exports the provider.

**Ignoring resource cleanup**

Database pools, Redis clients, and other long-lived connections should be closed during application shutdown.

**Trusting invalid environment configuration**

Validate configuration before using it to create external resources.

**Overusing custom providers**

Simple class-based registration is sufficient for many services. Use custom strategies when they solve an actual dependency management requirement.

# 🗁 Best Practices

* Prefer descriptive and consistent injection tokens.
* Use symbols for custom tokens when appropriate.
* Centralize reusable tokens in dedicated files.
* Use `useValue` for fixed values and existing instances.
* Use `useClass` for interchangeable implementations.
* Use `useFactory` for dynamic or asynchronous initialization.
* Use `useExisting` when creating aliases for existing providers.
* Inject dependencies into factories through the `inject` array.
* Validate configuration before initializing infrastructure.
* Export only providers that other modules need.
* Manage external resource cleanup explicitly.
* Override external dependencies in unit tests.
* Avoid unnecessary custom providers when ordinary class registration is sufficient.

# 🗁 Key Takeaways

* Custom providers control how NestJS supplies dependencies.
* Every provider is identified by an injection token.
* Class, string, and symbol tokens are supported.
* `useValue` supplies a predefined value or object.
* `useClass` selects a class implementation.
* `useFactory` creates dependencies dynamically.
* `useExisting` creates an alias for an existing provider.
* Factory providers can inject other dependencies.
* Asynchronous factories support initialization of external resources.
* Custom providers are useful for database, cache, configuration, and SDK integrations.
* Testing utilities can replace providers with mocks.
* External resources need an appropriate shutdown strategy.

# 🗁 Practice Exercises

* Register an application name using `useValue`.
* Create a symbol token for application configuration.
* Inject a custom configuration object into a service.
* Register an email implementation using `useClass`.
* Create a notification abstraction with email and SMS implementations.
* Select an implementation based on validated environment configuration.
* Create a database options provider using `useFactory`.
* Inject `ConfigService` into a factory provider.
* Create an asynchronous factory that initializes a database connection.
* Create a Redis client provider.
* Register a logger alias using `useExisting`.
* Export a custom provider from a module.
* Import the module into another module and inject the provider.
* Replace a payment gateway with a mock in a unit test.
* Override an existing provider using `overrideProvider()`.
* Implement graceful cleanup for a custom database or cache provider.

The objective is to understand how custom providers give NestJS applications control over dependency registration, initialization, implementation selection, resource management, and testing.
