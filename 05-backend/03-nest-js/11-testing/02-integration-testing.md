# NestJS Integration Testing

Integration testing verifies whether multiple application components work correctly together.

Unlike unit testing, which isolates individual components, integration testing focuses on interactions between components and their dependencies.

In NestJS, integration tests commonly verify interactions between:

* Controllers and services.
* Services and repositories.
* Providers and dependency injection.
* Application modules.
* Database integrations.
* Configuration providers.
* External service adapters.

For example, a unit test might verify that `UsersService.findAll()` returns an array when its repository is mocked.

An integration test can verify that the actual service and repository work together correctly with a test database.

Integration testing helps identify problems that isolated unit tests cannot detect.

# 🗁 Unit Testing vs Integration Testing

Both testing approaches are important, but they verify different levels of application behavior.

| Aspect | Unit Testing | Integration Testing |
| --- | --- | --- |
| Scope | Individual units | Multiple connected components |
| Dependencies | Usually mocked | Often real or partially mocked |
| Database | Usually excluded | May use a test database |
| Execution | Generally fast | Usually slower |
| Main purpose | Verify isolated behavior | Verify component interactions |
| Example | Test a service method | Test service and repository together |

A practical testing strategy uses unit tests for isolated business logic and integration tests for important interactions between components.

# 🗁 Understanding the NestJS Integration Testing Environment

NestJS provides `@nestjs/testing` for creating testing modules.

A testing module can instantiate multiple real providers and connect them through dependency injection.

Example:

```typescript
import {
  Test,
  TestingModule,
} from '@nestjs/testing';

describe('Users integration', () => {
  let module: TestingModule;

  beforeAll(async () => {
    module = await Test.createTestingModule({
      imports: [
        UsersModule,
      ],
    }).compile();
  });

  afterAll(async () => {
    await module.close();
  });

  it('should create the testing module', () => {
    expect(module).toBeDefined();
  });
});
```

This example loads the actual `UsersModule` and its configured providers.

The module is compiled once and closed after the tests.

# 🗁 Understanding the Integration Testing Scope

Integration testing does not necessarily mean testing the entire application.

You can choose the boundary based on what you need to verify.

Common integration testing scopes include:

* Service and repository integration.
* Controller and service integration.
* Database and repository integration.
* Module and provider integration.
* Configuration and service integration.
* Multiple modules working together.

The objective is to test meaningful interactions without introducing unnecessary infrastructure.

# 🗁 Creating a Testable Users Module

Consider a simple NestJS application structure:

```text
src/
├── users/
│   ├── users.controller.ts
│   ├── users.module.ts
│   ├── users.service.ts
│   └── users.repository.ts
└── app.module.ts
```

The service:

```typescript
import {
  Injectable,
} from '@nestjs/common';

@Injectable()
export class UsersService {
  constructor(
    private readonly usersRepository: UsersRepository,
  ) {}

  async findAll() {
    return this.usersRepository.findAll();
  }

  async findOne(id: number) {
    return this.usersRepository.findOne(id);
  }

  async create(data: CreateUserDto) {
    return this.usersRepository.create(data);
  }
}
```

The controller:

```typescript
import {
  Controller,
  Get,
  Post,
  Param,
  Body,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get(':id')
  findOne(
    @Param('id', ParseIntPipe) id: number,
  ) {
    return this.usersService.findOne(id);
  }

  @Post()
  create(
    @Body() data: CreateUserDto,
  ) {
    return this.usersService.create(data);
  }
}
```

The module:

```typescript
import {
  Module,
} from '@nestjs/common';

@Module({
  controllers: [
    UsersController,
  ],
  providers: [
    UsersService,
    UsersRepository,
  ],
})
export class UsersModule {}
```

This structure provides a boundary that can be tested through a NestJS testing module.

The repository implementation and DTO are application-specific. The examples below focus on the testing approach rather than a particular database library.

# 🗁 Testing Real Providers Together

A service and repository can be registered as real providers in a testing module.

```typescript
describe('Users integration', () => {
  let module: TestingModule;
  let service: UsersService;
  let repository: UsersRepository;

  beforeAll(async () => {
    module = await Test.createTestingModule({
      providers: [
        UsersService,
        UsersRepository,
      ],
    }).compile();

    service = module.get<UsersService>(
      UsersService,
    );

    repository = module.get<UsersRepository>(
      UsersRepository,
    );
  });

  afterAll(async () => {
    await module.close();
  });

  it('should resolve the service and repository', () => {
    expect(service).toBeDefined();
    expect(repository).toBeDefined();
  });
});
```

This verifies that NestJS can instantiate both providers and resolve their dependency relationship.

If the repository requires a database connection, that dependency must also be configured or replaced with an appropriate test implementation.

# 🗁 Testing a Controller and Service Together

A controller and its service can be tested together while external infrastructure remains mocked.

This is useful when the objective is to verify controller-to-service integration without testing the database.

```typescript
describe('UsersController integration', () => {
  let module: TestingModule;
  let controller: UsersController;

  const mockUsersRepository = {
    findAll: jest.fn(),
    findOne: jest.fn(),
    create: jest.fn(),
  };

  beforeAll(async () => {
    module = await Test.createTestingModule({
      controllers: [
        UsersController,
      ],
      providers: [
        UsersService,
        {
          provide: UsersRepository,
          useValue: mockUsersRepository,
        },
      ],
    }).compile();

    controller = module.get<UsersController>(
      UsersController,
    );
  });

  beforeEach(() => {
    jest.clearAllMocks();
  });

  afterAll(async () => {
    await module.close();
  });

  it('should return users through the service', async () => {
    const users = [
      {
        id: 1,
        name: 'Alice',
      },
    ];

    mockUsersRepository.findAll.mockResolvedValue(
      users,
    );

    const result = await controller.findAll();

    expect(result).toEqual(users);

    expect(
      mockUsersRepository.findAll,
    ).toHaveBeenCalledTimes(1);
  });
});
```

This verifies the interaction between the controller and real service while replacing the repository boundary.

It is an integration test of selected application components, not a full database integration test.

# 🗁 Testing with a Real Database

Database integration tests verify that application code works with an actual database engine.

They can identify problems involving:

* Database connections.
* SQL queries.
* ORM configuration.
* Entity mappings.
* Repository operations.
* Database constraints.
* Transactions.
* Migrations.
* Data types.
* Relationships.

A dedicated test database should be isolated from development and production databases.

A typical setup might look like:

```text
Application
    |
    v
UsersService
    |
    v
UsersRepository
    |
    v
Test Database
```

The test database contains temporary test data and is reset or cleaned between test runs.

# 🗁 Configuring a Test Database

A separate environment configuration can be used for integration tests.

Example `.env.test`:

```env
NODE_ENV=test

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=application_test
DATABASE_USER=test_user
DATABASE_PASSWORD=test_password
```

Load the appropriate configuration in the testing module.

For example, with `ConfigModule`:

```typescript
imports: [
  ConfigModule.forRoot({
    envFilePath: '.env.test',
    isGlobal: true,
  }),
]
```

The exact database configuration depends on the ORM or database driver used by the application.

Keep test credentials separate from production credentials.

# 🗁 Testing TypeORM Repository Integration

NestJS applications using TypeORM commonly register repositories through `TypeOrmModule`.

A simplified module might look like:

```typescript
@Module({
  imports: [
    TypeOrmModule.forFeature([
      User,
    ]),
  ],
  providers: [
    UsersService,
  ],
})
export class UsersModule {}
```

The service injects the repository:

```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private readonly usersRepository: Repository<User>,
  ) {}

  findAll() {
    return this.usersRepository.find();
  }

  findOne(id: number) {
    return this.usersRepository.findOneBy({
      id,
    });
  }

  create(data: Partial<User>) {
    const user = this.usersRepository.create(data);

    return this.usersRepository.save(user);
  }
}
```

An integration testing module can import the actual feature module and configure TypeORM to use a dedicated test database.

For example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    TypeOrmModule.forRoot({
      type: 'postgres',
      host: process.env.DATABASE_HOST,
      port: Number(process.env.DATABASE_PORT),
      username: process.env.DATABASE_USER,
      password: process.env.DATABASE_PASSWORD,
      database: process.env.DATABASE_NAME,
      entities: [
        User,
      ],
      synchronize: false,
    }),
    UsersModule,
  ],
}).compile();
```

This example assumes the test database schema has already been prepared.

For reliable integration testing, prefer applying real migrations to the test database instead of relying on automatic schema synchronization.

# 🗁 Testing Repository Operations

Once the testing module has been initialized, retrieve the service and test its database interactions.

```typescript
describe('Users database integration', () => {
  let module: TestingModule;
  let service: UsersService;

  beforeAll(async () => {
    module = await createDatabaseTestingModule();

    service = module.get<UsersService>(
      UsersService,
    );
  });

  afterAll(async () => {
    await module.close();
  });

  it('should create and retrieve a user', async () => {
    const created = await service.create({
      name: 'Alice',
      email: 'alice@example.com',
    });

    expect(created.id).toBeDefined();

    const retrieved = await service.findOne(
      created.id,
    );

    expect(retrieved).toMatchObject({
      id: created.id,
      name: 'Alice',
      email: 'alice@example.com',
    });
  });
});
```

`createDatabaseTestingModule()` represents a project-specific test setup helper. It should initialize the real test database, apply migrations, and import the required application module.

This example demonstrates the test scenario rather than a complete database configuration.

# 🗁 Managing Test Data

Integration tests often share a database, so test data must be controlled carefully.

Common strategies include:

* Creating test records before each test.
* Deleting test records after each test.
* Wrapping operations in transactions and rolling them back.
* Recreating an isolated database for a test suite.
* Using unique values to prevent collisions.

Example:

```typescript
beforeEach(async () => {
  await usersRepository.clear();
});
```

This example is suitable only when clearing the repository is safe and the test database contains no data that must be preserved.

For larger test suites, use targeted cleanup or transaction-based isolation.

Never run destructive cleanup against a shared or production database.

# 🗁 Understanding Database Transactions in Tests

Transactions can help keep integration tests independent.

A typical transaction-based test follows this pattern:

```text
Start transaction
      |
      v
Execute test operations
      |
      v
Verify results
      |
      v
Rollback transaction
```

Rollback removes changes made during the test.

However, transaction isolation requires care.

The application code and test assertions must operate through the correct transaction or database connection. Otherwise, operations may commit outside the transaction being rolled back.

Some applications use separate connections or background workers, which may require a different cleanup strategy.

# 🗁 Testing Database Constraints

Integration tests should verify important database constraints.

Examples include:

* Unique email addresses.
* Required columns.
* Foreign key relationships.
* Valid enum values.
* Check constraints.
* Referential integrity.

For example, a test can verify that creating two users with the same unique email produces the expected database error or application-level exception.

These tests help confirm that the actual database schema behaves as expected.

# 🗁 Testing Transactions

If a service performs multiple database operations inside a transaction, verify that the operations behave atomically.

Consider a transfer operation:

```text
Transfer funds
      |
      v
Debit source account
      |
      v
Credit destination account
      |
      v
Commit transaction
```

If the credit operation fails, the debit should be rolled back.

An integration test should verify both outcomes:

* Successful transfer updates both accounts.
* Failed transfer leaves both account balances unchanged.

This is particularly important for business operations that must maintain data consistency.

# 🗁 Testing External Service Integrations

Applications frequently integrate with external services such as:

* Payment gateways.
* Email providers.
* Cloud storage.
* Identity providers.
* Third-party APIs.

Integration tests should verify how application components interact with these services.

For predictable tests, use controlled test endpoints, sandbox environments, or local test servers.

Example:

```typescript
const mockPaymentGateway = {
  charge: jest.fn().mockResolvedValue({
    id: 'payment_123',
    status: 'success',
  }),
};
```

This verifies application integration with the payment gateway interface without making a real payment.

For testing the actual HTTP client and request serialization, use a local mock server or a provider-supported sandbox.

# 🗁 Testing with Test Containers

Testcontainers is a library that allows tests to run real infrastructure services in containers.

It can provide temporary instances of:

* PostgreSQL.
* MySQL.
* Redis.
* MongoDB.
* Kafka.
* RabbitMQ.

A PostgreSQL integration test can start a temporary database container and connect the application to it.

Example:

```typescript
import {
  PostgreSqlContainer,
} from '@testcontainers/postgresql';

describe('Database integration', () => {
  let container: Awaited<
    ReturnType<
      PostgreSqlContainer['start']
    >
  >;

  beforeAll(async () => {
    container = await new PostgreSqlContainer(
      'postgres:16-alpine',
    ).start();

    const connectionString =
      container.getConnectionUri();

    // Initialize the application's test database
    // using the connection string.
  });

  afterAll(async () => {
    await container.stop();
  });
});
```

This is an illustrative setup. A real test suite must also configure the application's database connection, apply migrations, and close database resources before stopping the container.

Testcontainers provides realistic integration environments without requiring a permanently running local database.

# 🗁 Testing Module Initialization

NestJS modules may contain complex dependency graphs.

Integration tests can verify that a module initializes correctly.

```typescript
describe('UsersModule integration', () => {
  let module: TestingModule;

  beforeAll(async () => {
    module = await Test.createTestingModule({
      imports: [
        UsersModule,
      ],
    }).compile();
  });

  afterAll(async () => {
    await module.close();
  });

  it('should initialize the module', () => {
    expect(module).toBeDefined();
  });

  it('should resolve UsersService', () => {
    const service = module.get<UsersService>(
      UsersService,
    );

    expect(service).toBeDefined();
  });

  it('should resolve UsersController', () => {
    const controller = module.get<UsersController>(
      UsersController,
    );

    expect(controller).toBeDefined();
  });
});
```

This can reveal missing providers, incorrect injection tokens, and module configuration problems.

# 🗁 Understanding TestingModule Overrides

Sometimes a module contains dependencies that should be replaced during integration testing.

NestJS provides methods for overriding providers and other components.

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    UsersModule,
  ],
})
  .overrideProvider(EmailService)
  .useValue({
    sendWelcomeEmail: jest.fn(),
  })
  .compile();
```

Common override methods include:

| Method | Purpose |
| --- | --- |
| `overrideProvider()` | Replaces a provider |
| `overrideGuard()` | Replaces a guard |
| `overrideInterceptor()` | Replaces an interceptor |
| `overrideFilter()` | Replaces an exception filter |
| `overridePipe()` | Replaces a pipe |

Overrides allow a test to preserve most of the actual module while replacing selected external or environment-dependent components.

# 🗁 Testing with Real Providers and Mocked Boundaries

Not every integration test needs every dependency to be real.

A practical approach is to use real application components while replacing expensive or unpredictable external boundaries.

Example:

```text
UsersController
      |
      v
UsersService
      |
      v
UsersRepository
      |
      v
Test Database

EmailService
      |
      v
Mock Provider
```

This verifies the important application flow while keeping external communication controlled.

Choose the boundary based on the behavior being verified.

# 🗁 Cleaning Up Test Resources

Integration tests can create resources that must be released.

Common resources include:

* Database connections.
* HTTP servers.
* Redis clients.
* Message queue connections.
* Timers.
* Worker processes.
* Temporary files.
* Container instances.

Use lifecycle hooks to clean up resources.

```typescript
afterAll(async () => {
  await module.close();
});
```

For standalone clients, close them explicitly:

```typescript
afterAll(async () => {
  await databaseClient.close();
  await redisClient.quit();
});
```

Use the cleanup method supported by each library.

Failing to clean up resources can cause tests to hang or interfere with subsequent test runs.

# 🗁 Running Integration Tests

NestJS projects commonly use Jest for integration tests as well.

A project can define separate scripts:

```json
{
  "scripts": {
    "test": "jest",
    "test:integration": "jest --config ./test/jest-integration.json",
    "test:cov": "jest --coverage"
  }
}
```

Example integration Jest configuration:

```json
{
  "moduleFileExtensions": [
    "js",
    "json",
    "ts"
  ],
  "rootDir": "..",
  "testRegex": ".*\\.integration-spec\\.ts$",
  "transform": {
    "^.+\\.(t|j)s$": "ts-jest"
  },
  "testEnvironment": "node"
}
```

Run integration tests:

```bash
npm run test:integration
```

The exact configuration depends on the project's existing Jest setup.

# 🗁 Understanding Integration Test Naming

Consistent naming makes test suites easier to organize.

Common conventions include:

```text
users.service.spec.ts
users.repository.integration-spec.ts
users.database.integration-spec.ts
users.e2e-spec.ts
```

The `.spec.ts` extension is commonly used for unit tests.

An `.integration-spec.ts` suffix is a project convention for integration tests.

NestJS does not require this particular naming convention. Configure Jest's `testRegex` or `testMatch` to match the project's chosen pattern.

# 🗁 Integration Testing Best Practices

* Use a dedicated test database.
* Keep test data isolated.
* Prefer real application providers when testing their interactions.
* Mock external services that are not part of the test boundary.
* Apply database migrations in test environments.
* Test important database constraints.
* Verify transaction behavior.
* Use deterministic test data.
* Clean up connections and resources.
* Avoid relying on test execution order.
* Keep integration tests focused.
* Use containers when realistic infrastructure is valuable.
* Separate unit, integration, and end-to-end test commands.
* Never run destructive test cleanup against production data.
* Avoid excessive mocking that removes the interaction you intend to test.

# 🗁 Common Integration Testing Mistakes

**Using the production database**

Integration tests should never depend on production data or credentials.

**Mocking every dependency**

If every dependency is mocked, the test may no longer verify meaningful integration behavior.

**Sharing mutable test data**

One test can modify data that another test expects to remain unchanged.

**Ignoring database migrations**

A test schema that differs from production can hide migration and mapping problems.

**Not closing connections**

Open connections can prevent Jest from exiting.

**Depending on test execution order**

Tests should remain independent and reproducible.

**Using uncontrolled external services**

Network calls to real third-party services can introduce delays, failures, and unpredictable results.

# 🗁 Key Takeaways

* Integration testing verifies interactions between connected application components.
* NestJS provides `@nestjs/testing` for creating testing modules.
* Integration tests can combine real providers with mocked external dependencies.
* Database integration tests verify real queries, mappings, constraints, and transactions.
* Dedicated test databases keep application data isolated.
* Migrations should be applied consistently in test environments.
* Testcontainers can provide realistic infrastructure for automated testing.
* Provider overrides allow selected dependencies to be replaced.
* Resource cleanup is essential for reliable integration tests.
* Integration tests complement unit tests rather than replacing them.

# 🗁 Practice Exercises

* Create an integration test for a NestJS feature module.
* Test a controller and service together.
* Test a service and repository using a dedicated database.
* Verify that a user can be created and retrieved.
* Test a unique email constraint.
* Verify foreign key relationships.
* Test database transaction rollback.
* Configure a separate `.env.test` file.
* Override an email provider while keeping the application service real.
* Use Testcontainers to start a PostgreSQL instance.
* Apply database migrations before running integration tests.
* Clean up test data after each test.
* Create a separate Jest configuration for integration tests.
* Run unit and integration tests independently.

The objective is to verify that NestJS components, infrastructure, and dependencies work together reliably under realistic conditions.
