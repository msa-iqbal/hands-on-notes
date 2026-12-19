# NestJS Testing Module

The NestJS Testing Module is a testing utility provided by `@nestjs/testing` that allows developers to create isolated application environments for testing.

It provides a way to instantiate NestJS modules, resolve dependencies, replace providers, and configure application components without starting the complete production application.

The testing module is especially useful for:

* Unit testing services and providers.
* Testing controllers with mocked dependencies.
* Testing dependency injection.
* Overriding providers.
* Testing guards, pipes, and interceptors.
* Creating integration testing environments.
* Building E2E testing applications.

Understanding the testing module is essential for writing reliable tests in NestJS because it uses the same dependency-injection principles as the application itself.

# 🗁 Installing Testing Dependencies

NestJS projects generated with the CLI commonly include testing dependencies.

The primary packages are:

```bash
npm install --save-dev @nestjs/testing jest ts-jest @types/jest
```

For HTTP-based E2E testing, install Supertest:

```bash
npm install --save-dev supertest @types/supertest
```

The exact dependencies depend on the project's existing setup and package versions.

# 🗁 Understanding the Testing Module Architecture

A NestJS testing module creates a dedicated dependency-injection container.

Consider this structure:

```text
Test Suite
    |
    v
Test.createTestingModule()
    |
    v
TestingModule
    |
    +-------------------+
    |                   |
    v                   v
Controllers          Providers
    |                   |
    |                   v
    |               Dependencies
    |                   |
    +---------+---------+
              |
              v
        Compiled Module
              |
              v
       Resolved Instances
```

The testing module allows tests to retrieve instances of registered controllers and providers.

# 🗁 Understanding Test.createTestingModule()

`Test.createTestingModule()` creates a testing module using a module metadata object.

Example:

```typescript
import {
  Test,
} from '@nestjs/testing';

describe('UsersService', () => {
  it('should create a testing module', async () => {
    const module = await Test.createTestingModule({
      providers: [
        UsersService,
      ],
    }).compile();

    expect(module).toBeDefined();

    await module.close();
  });
});
```

The metadata structure is similar to the metadata used by the `@Module()` decorator.

It can contain:

* `imports`
* `controllers`
* `providers`
* `exports` when relevant to the module definition

The testing module uses this metadata to construct the testing dependency graph.

# 🗁 Understanding TestingModule

`TestingModule` represents the compiled testing module.

It provides methods for resolving dependencies and interacting with the testing container.

Common methods include:

| Method | Purpose |
| --- | --- |
| `get()` | Retrieves a static provider instance |
| `resolve()` | Resolves a provider from a dependency-injection context |
| `select()` | Selects a module from the module tree |
| `createNestApplication()` | Creates a NestJS application instance |
| `createNestMicroservice()` | Creates a NestJS microservice instance |
| `close()` | Closes the testing module and its resources |

Example:

```typescript
let module: TestingModule;

beforeAll(async () => {
  module = await Test.createTestingModule({
    providers: [
      UsersService,
    ],
  }).compile();
});

afterAll(async () => {
  await module.close();
});
```

Closing the testing module helps release resources created during testing.

# 🗁 Understanding compile()

The `.compile()` method asynchronously builds the testing module.

Example:

```typescript
const module = await Test.createTestingModule({
  providers: [
    UsersService,
    AuthService,
  ],
}).compile();
```

Compilation prepares the module's providers, controllers, and dependency relationships.

It can fail when required dependencies are missing or provider configuration is invalid.

Always await compilation before retrieving instances.

# 🗁 Understanding module.get()

The `get()` method retrieves a provider or controller instance from the compiled testing module.

Example:

```typescript
const usersService = module.get<UsersService>(
  UsersService,
);
```

It can also retrieve controllers:

```typescript
const usersController =
  module.get<UsersController>(
    UsersController,
  );
```

The token passed to `get()` must match the provider registration token.

For example:

```typescript
providers: [
  UsersService,
]
```

Can be retrieved using:

```typescript
module.get<UsersService>(
  UsersService,
);
```

For a custom injection token:

```typescript
providers: [
  {
    provide: 'APP_CONFIG',
    useValue: {
      port: 3000,
    },
  },
]
```

Retrieve it using:

```typescript
const config = module.get('APP_CONFIG');
```

# 🗁 Understanding module.resolve()

The `resolve()` method retrieves providers that use request-scoped or transient dependency-injection behavior.

Unlike ordinary singleton providers, these providers can have different instances depending on their injection context.

Example:

```typescript
const requestId = await module.resolve(
  RequestIdService,
);
```

For request-scoped providers, NestJS can create a distinct context using `ContextIdFactory`.

Example:

```typescript
import {
  ContextIdFactory,
} from '@nestjs/core';

const contextId = ContextIdFactory.create();

module.registerRequestByContextId(
  {
    headers: {},
  },
  contextId,
);

const service = await module.resolve(
  RequestScopedService,
  contextId,
);
```

This associates a simulated request object with the context before resolving the request-scoped provider.

Use `resolve()` when testing provider lifetimes rather than ordinary singleton dependencies.

# 🗁 Understanding module.select()

The `select()` method allows a test to select a specific module from the compiled module tree.

Example:

```typescript
const usersModule = module.select(
  UsersModule,
);

const usersService = usersModule.get(
  UsersService,
);
```

This is useful when testing applications containing multiple modules with complex dependency graphs.

It helps scope provider retrieval to a particular module.

# 🗁 Understanding createNestApplication()

The `createNestApplication()` method creates a NestJS HTTP application from the testing module.

Example:

```typescript
const moduleFixture = await Test.createTestingModule({
  imports: [
    AppModule,
  ],
}).compile();

const app = moduleFixture.createNestApplication();

await app.init();
```

This is commonly used for E2E testing.

The resulting application supports normal NestJS application configuration, including:

* Global pipes.
* Global guards.
* Global interceptors.
* Global filters.
* Middleware.
* Application prefixes.
* HTTP adapter configuration.

The application must be initialized before sending HTTP requests.

# 🗁 Understanding createNestMicroservice()

NestJS also supports microservice testing.

The testing module can create a microservice instance using `createNestMicroservice()`.

Example:

```typescript
const moduleFixture = await Test.createTestingModule({
  imports: [
    AppModule,
  ],
}).compile();

const microservice = moduleFixture.createNestMicroservice({
  transport: Transport.TCP,
});

await microservice.listen();
```

This is useful when testing message-based application behavior through a real NestJS microservice transport.

The transport and its configuration must match the intended test environment.

# 🗁 Understanding Provider Registration

Testing modules register dependencies through the same provider mechanisms used in NestJS applications.

Class provider:

```typescript
providers: [
  UsersService,
]
```

Equivalent explicit provider:

```typescript
providers: [
  {
    provide: UsersService,
    useClass: UsersService,
  },
]
```

Value provider:

```typescript
providers: [
  {
    provide: 'APP_CONFIG',
    useValue: {
      port: 3000,
      environment: 'test',
    },
  },
]
```

Factory provider:

```typescript
providers: [
  {
    provide: 'APP_CONFIG',
    useFactory: () => ({
      port: 3000,
      environment: 'test',
    }),
  },
]
```

Existing provider registrations can also be replaced through testing overrides.

# 🗁 Understanding useValue

`useValue` provides a predefined object or value.

It is commonly used for mocking dependencies.

Example:

```typescript
const mockUsersRepository = {
  findAll: jest.fn(),
  findOne: jest.fn(),
};

const module = await Test.createTestingModule({
  providers: [
    UsersService,
    {
      provide: UsersRepository,
      useValue: mockUsersRepository,
    },
  ],
}).compile();
```

The service receives the mock instead of the real repository.

This avoids database access during isolated tests.

# 🗁 Understanding useClass

`useClass` registers a class as the implementation of a provider token.

Example:

```typescript
class MockEmailService {
  sendWelcomeEmail() {
    return true;
  }
}

const module = await Test.createTestingModule({
  providers: [
    {
      provide: EmailService,
      useClass: MockEmailService,
    },
  ],
}).compile();
```

The testing module instantiates `MockEmailService` whenever the `EmailService` token is requested.

This is useful when a reusable mock class contains more behavior than a simple object literal.

# 🗁 Understanding useFactory

`useFactory` creates a provider using a factory function.

Example:

```typescript
const module = await Test.createTestingModule({
  providers: [
    {
      provide: 'APP_CONFIG',
      useFactory: () => ({
        port: 3000,
        environment: 'test',
      }),
    },
  ],
}).compile();
```

A factory can also inject other providers:

```typescript
providers: [
  {
    provide: 'APP_CONFIG',
    inject: [
      ConfigService,
    ],
    useFactory: (configService: ConfigService) => ({
      port: configService.get<number>('PORT'),
    }),
  },
]
```

This is useful for testing providers whose values depend on configuration or other dependencies.

# 🗁 Understanding Custom Injection Tokens

NestJS allows providers to use custom injection tokens.

Tokens can be strings, symbols, or class references.

Example:

```typescript
export const PAYMENT_GATEWAY = Symbol(
  'PAYMENT_GATEWAY',
);
```

A service can inject the token:

```typescript
@Injectable()
export class PaymentsService {
  constructor(
    @Inject(PAYMENT_GATEWAY)
    private readonly gateway: PaymentGateway,
  ) {}

  charge(amount: number) {
    return this.gateway.charge(amount);
  }
}
```

The testing module provides a mock using the same token:

```typescript
const mockPaymentGateway = {
  charge: jest.fn().mockResolvedValue({
    status: 'success',
  }),
};

const module = await Test.createTestingModule({
  providers: [
    PaymentsService,
    {
      provide: PAYMENT_GATEWAY,
      useValue: mockPaymentGateway,
    },
  ],
}).compile();
```

The injection token must match exactly.

# 🗁 Understanding overrideProvider()

`overrideProvider()` replaces an existing provider in the testing module.

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    UsersModule,
  ],
})
  .overrideProvider(UsersRepository)
  .useValue({
    findAll: jest.fn().mockResolvedValue([]),
  })
  .compile();
```

This is especially useful when importing a real application module but replacing its database repository.

The original provider registration remains part of the module metadata, but the testing module uses the replacement implementation.

# 🗁 Understanding Other Override Methods

NestJS supports overriding several application components.

| Method | Replaces |
| --- | --- |
| `overrideProvider()` | A provider |
| `overrideGuard()` | A guard |
| `overrideInterceptor()` | An interceptor |
| `overrideFilter()` | An exception filter |
| `overridePipe()` | A pipe |

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    AppModule,
  ],
})
  .overrideGuard(AuthGuard)
  .useValue({
    canActivate: jest.fn().mockReturnValue(true),
  })
  .compile();
```

This replaces the authentication guard for the test environment.

Use overrides selectively. If the purpose of a test is to verify authentication behavior, replacing the guard would defeat that purpose.

# 🗁 Understanding overrideModule()

`overrideModule()` allows a module in the testing module's import graph to be replaced.

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    AppModule,
  ],
})
  .overrideModule(ExternalServicesModule)
  .useModule(MockExternalServicesModule)
  .compile();
```

The replacement module should expose the providers required by the importing application.

This is useful when an application module imports an infrastructure module that should be replaced in the test environment.

# 🗁 Understanding Dependency Injection in Testing

The testing module uses NestJS dependency injection to construct application components.

Consider:

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly usersRepository: UsersRepository,
  ) {}
}
```

The testing module must provide both dependencies:

```typescript
const module = await Test.createTestingModule({
  providers: [
    UsersService,
    UsersRepository,
  ],
}).compile();
```

If `UsersRepository` has additional dependencies, those dependencies must also be registered or replaced.

For example:

```text
UsersService
    |
    v
UsersRepository
    |
    v
DatabaseConnection
```

A missing dependency can prevent compilation.

When this happens, inspect the provider graph and verify that every required injection token is registered.

# 🗁 Understanding Imported Modules

Instead of manually registering every provider, tests can import an existing feature module.

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    UsersModule,
  ],
}).compile();
```

This loads the module's configured providers, controllers, and imported modules.

Importing a feature module is useful for integration testing.

However, it may also initialize external infrastructure. Override or reconfigure dependencies when necessary.

# 🗁 Understanding Global Modules

Global modules expose exported providers throughout the application without requiring every consuming module to import them explicitly.

A testing module can import a global module in the same way as a regular application module.

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
    UsersModule,
  ],
}).compile();
```

This allows providers inside `UsersModule` to resolve globally available configuration dependencies.

# 🗁 Testing with ConfigModule

Applications frequently use `ConfigModule` and `ConfigService`.

A testing module can provide controlled configuration values.

Example:

```typescript
const mockConfigService = {
  get: jest.fn((key: string) => {
    const config = {
      'app.port': 3000,
      'app.environment': 'test',
    };

    return config[key];
  }),
};

const module = await Test.createTestingModule({
  providers: [
    AppService,
    {
      provide: ConfigService,
      useValue: mockConfigService,
    },
  ],
}).compile();
```

This allows tests to use predictable configuration without depending on external environment variables.

For applications that need the actual configuration-loading behavior, import and configure `ConfigModule` instead.

# 🗁 Understanding Application Configuration in Tests

An E2E testing application should reproduce relevant production configuration.

Example:

```typescript
const moduleFixture = await Test.createTestingModule({
  imports: [
    AppModule,
  ],
}).compile();

const app = moduleFixture.createNestApplication();

app.setGlobalPrefix('api');

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true,
  }),
);

await app.init();
```

For maintainability, extract reusable configuration into a function shared by production bootstrap and tests.

This prevents differences between the real application and its testing environment.

# 🗁 Understanding Request-Scoped Providers

NestJS supports different provider lifetimes:

* Singleton scope.
* Request scope.
* Transient scope.

A singleton provider is normally instantiated once per application container.

A request-scoped provider can have a separate instance for each request context.

A transient provider is instantiated separately for its consuming dependency.

When testing scoped providers, use `module.resolve()` and explicit context IDs where appropriate.

Example:

```typescript
const contextId = ContextIdFactory.create();

module.registerRequestByContextId(
  {
    headers: {
      'x-request-id': 'test-123',
    },
  },
  contextId,
);

const service = await module.resolve(
  RequestScopedService,
  contextId,
);
```

This allows the test to simulate a request context without starting an HTTP server.

# 🗁 Understanding Mocking at Different Levels

The testing module supports several approaches to dependency replacement.

| Approach | Best Use |
| --- | --- |
| `useValue` | Simple mocks and fixed values |
| `useClass` | Reusable mock implementations |
| `useFactory` | Dynamic or dependency-based values |
| `overrideProvider()` | Replacing an imported provider |
| `overrideGuard()` | Replacing authorization behavior |
| `overrideModule()` | Replacing an imported module |

Choose the simplest approach that preserves the behavior being tested.

# 🗁 TestingModule vs INestApplication

These two objects serve different purposes.

| Feature | TestingModule | INestApplication |
| --- | --- | --- |
| Main purpose | Dependency-injection testing | Application-level testing |
| Provider retrieval | Yes | Available through application APIs |
| Controller retrieval | Yes | Possible through module reference |
| HTTP requests | Not directly | Yes, through HTTP server |
| Application lifecycle | Module lifecycle | Application lifecycle |

A `TestingModule` can create an `INestApplication` when HTTP testing is required.

Example:

```typescript
const moduleFixture = await Test.createTestingModule({
  imports: [
    AppModule,
  ],
}).compile();

const app = moduleFixture.createNestApplication();

await app.init();
```

# 🗁 Understanding Module and Application Cleanup

Testing resources should be closed after execution.

For provider-only tests:

```typescript
afterAll(async () => {
  await module.close();
});
```

For HTTP application tests:

```typescript
afterAll(async () => {
  await app.close();
});
```

Closing the application also handles the application's module lifecycle.

Avoid leaving database connections, HTTP servers, timers, or message transport connections open.

# 🗁 A Complete Testing Module Example

Consider a service and a mocked repository.

Service:

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly usersRepository: UsersRepository,
  ) {}

  async findAll() {
    return this.usersRepository.findAll();
  }
}
```

Test:

```typescript
import {
  Test,
  TestingModule,
} from '@nestjs/testing';

describe('UsersService', () => {
  let module: TestingModule;
  let service: UsersService;

  const mockUsersRepository = {
    findAll: jest.fn(),
  };

  beforeAll(async () => {
    module = await Test.createTestingModule({
      providers: [
        UsersService,
        {
          provide: UsersRepository,
          useValue: mockUsersRepository,
        },
      ],
    }).compile();

    service = module.get<UsersService>(
      UsersService,
    );
  });

  beforeEach(() => {
    jest.clearAllMocks();
  });

  afterAll(async () => {
    await module.close();
  });

  it('should return users', async () => {
    const users = [
      {
        id: 1,
        name: 'Alice',
      },
      {
        id: 2,
        name: 'Bob',
      },
    ];

    mockUsersRepository.findAll.mockResolvedValue(
      users,
    );

    const result = await service.findAll();

    expect(result).toEqual(users);

    expect(
      mockUsersRepository.findAll,
    ).toHaveBeenCalledTimes(1);
  });
});
```

This example demonstrates the essential testing module workflow:

* Register the service.
* Replace the repository.
* Compile the testing module.
* Retrieve the service instance.
* Execute the test.
* Verify the result.
* Close the testing module.

# 🗁 Testing Module Best Practices

* Use `Test.createTestingModule()` to construct NestJS testing environments.
* Await `.compile()` before retrieving providers.
* Use `module.get()` for ordinary singleton providers.
* Use `module.resolve()` for scoped providers.
* Match injection tokens exactly.
* Mock external dependencies when testing isolated behavior.
* Import real feature modules when testing component integration.
* Override providers selectively.
* Reproduce relevant application configuration in E2E tests.
* Close testing modules and application instances.
* Keep mocks small and predictable.
* Avoid replacing components whose behavior is the subject of the test.
* Prefer reusable test setup helpers for complex testing environments.

# 🗁 Common Testing Module Mistakes

**Missing providers**

A service cannot be instantiated when one of its required dependencies is missing.

**Incorrect injection tokens**

The token used by the provider registration must match the token used by the consuming class.

**Forgetting to await compile()**

The testing module must be compiled before providers can be retrieved.

**Using get() for scoped providers**

Request-scoped and transient providers may require `resolve()`.

**Overriding too many providers**

Excessive mocking can prevent tests from verifying meaningful component interactions.

**Forgetting cleanup**

Unclosed resources can cause Jest to hang or interfere with other tests.

**Ignoring application configuration**

An E2E test may behave differently from production if global configuration is not reproduced.

# 🗁 Key Takeaways

* `@nestjs/testing` provides utilities for building NestJS testing environments.
* `Test.createTestingModule()` creates the testing module.
* `.compile()` builds the dependency-injection container.
* `TestingModule.get()` retrieves ordinary provider instances.
* `TestingModule.resolve()` resolves scoped providers.
* `createNestApplication()` creates an HTTP application for E2E testing.
* `useValue`, `useClass`, and `useFactory` register different provider implementations.
* Override methods replace providers, guards, interceptors, filters, pipes, or modules.
* Imported feature modules make integration testing easier.
* Correct cleanup prevents resource leaks.
* Testing modules provide the foundation for unit, integration, and E2E testing in NestJS.

# 🗁 Practice Exercises

* Create a testing module for a simple service.
* Register multiple providers.
* Retrieve a service using `module.get()`.
* Test a provider that depends on another provider.
* Replace a repository using `useValue`.
* Create a reusable mock class using `useClass`.
* Register a configuration provider using `useFactory`.
* Test a custom injection token.
* Override a provider from an imported module.
* Override a guard for an E2E test.
* Replace an external module using `overrideModule()`.
* Resolve a request-scoped provider.
* Create an HTTP application using `createNestApplication()`.
* Create a microservice testing instance.
* Implement reusable testing setup and cleanup helpers.

The objective is to understand how NestJS constructs testing environments and how to control dependency injection, provider replacement, and application initialization across different testing levels.
