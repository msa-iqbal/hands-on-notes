# NestJS Unit Testing

Unit testing is a software testing technique that verifies individual units of application code independently.

A unit is typically a small, isolated piece of functionality, such as:

* A service method.
* A utility function.
* A validation function.
* A business rule.
* A provider method.
* A class responsible for a specific operation.

In NestJS, unit tests commonly focus on services and providers.

NestJS uses Jest as its default testing framework when generating projects with the Nest CLI.

Unit testing helps developers verify application behavior, detect regressions, and maintain confidence when changing code.

# 🗁 Why Unit Testing Matters

Consider a user service that retrieves users by ID.

```typescript
@Injectable()
export class UsersService {
  findOne(id: number) {
    return {
      id,
      name: 'Muhammad',
    };
  }
}
```

A unit test can verify that the method returns the expected user.

Without tests, developers must repeatedly verify behavior manually.

Unit testing provides several benefits:

* Detects bugs early.
* Verifies business logic.
* Prevents regressions.
* Makes refactoring safer.
* Documents expected behavior.
* Encourages modular architecture.
* Reduces dependence on manual testing.
* Helps identify edge cases.

# 🗁 Understanding the Unit Testing Environment

NestJS commonly uses the following testing tools:

| Tool | Responsibility |
| --- | --- |
| Jest | Test runner and assertion framework |
| `@nestjs/testing` | NestJS testing utilities |
| `TestingModule` | Creates a testing dependency-injection container |
| `Test.createTestingModule()` | Builds a testing module |
| `jest.fn()` | Creates mock functions |
| `jest.spyOn()` | Observes or replaces existing methods |
| `expect()` | Defines test assertions |

The Nest CLI generates a testing setup that includes Jest configuration.

# 🗁 Understanding the Default Test Structure

A typical NestJS project includes test files alongside application source files.

```text
src/
├── users/
│   ├── users.controller.ts
│   ├── users.controller.spec.ts
│   ├── users.service.ts
│   └── users.service.spec.ts
├── app.module.ts
└── main.ts

test/
├── app.e2e-spec.ts
└── jest-e2e.json
```

The `.spec.ts` extension is commonly used for unit test files.

The `test/` directory is commonly used for end-to-end tests.

# 🗁 Understanding a Basic Jest Test

A Jest test typically contains:

* `describe()` to group related tests.
* `it()` or `test()` to define an individual test.
* `expect()` to verify the result.

Example:

```typescript
describe('Math operations', () => {
  it('should add two numbers', () => {
    const result = 10 + 20;

    expect(result).toBe(30);
  });
});
```

The test verifies that adding 10 and 20 produces 30.

# 🗁 Understanding Test Lifecycle

A test lifecycle describes the operations performed before, during, and after tests.

Jest provides lifecycle functions:

| Function | Purpose |
| --- | --- |
| `beforeAll()` | Runs once before all tests in a scope |
| `beforeEach()` | Runs before each test |
| `afterEach()` | Runs after each test |
| `afterAll()` | Runs once after all tests in a scope |

Example:

```typescript
describe('UsersService', () => {
  beforeAll(() => {
    // One-time setup
  });

  beforeEach(() => {
    // Setup before every test
  });

  afterEach(() => {
    // Cleanup after every test
  });

  afterAll(() => {
    // One-time cleanup
  });

  it('should execute a test', () => {
    expect(true).toBe(true);
  });
});
```

Lifecycle hooks are useful for creating test instances, resetting mocks, and cleaning up resources.

# 🗁 Understanding the Arrange-Act-Assert Pattern

Arrange-Act-Assert (AAA) is a common structure for writing readable tests.

* Arrange: Prepare the test data and dependencies.
* Act: Execute the method being tested.
* Assert: Verify the result.

Example:

```typescript
it('should return a user', () => {
  // Arrange
  const userId = 10;

  const service = new UsersService();

  // Act
  const result = service.findOne(userId);

  // Assert
  expect(result).toEqual({
    id: 10,
    name: 'Muhammad',
  });
});
```

This structure makes tests easier to understand and maintain.

# 🗁 Understanding NestJS TestingModule

NestJS provides `Test.createTestingModule()` to create an isolated dependency-injection container for testing.

Example:

```typescript
import {
  Test,
  TestingModule,
} from '@nestjs/testing';

describe('UsersService', () => {
  let service: UsersService;

  beforeEach(async () => {
    const module: TestingModule =
      await Test.createTestingModule({
        providers: [
          UsersService,
        ],
      }).compile();

    service = module.get<UsersService>(
      UsersService,
    );
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });
});
```

The testing module creates the service through NestJS dependency injection.

This is preferable to manually constructing providers when the class depends on other NestJS-managed components.

# 🗁 Writing Your First Service Unit Test

Consider this service:

`users.service.ts`

```typescript
import {
  Injectable,
} from '@nestjs/common';

@Injectable()
export class UsersService {
  private readonly users = [
    {
      id: 1,
      name: 'Alice',
    },
    {
      id: 2,
      name: 'Bob',
    },
  ];

  findAll() {
    return this.users;
  }

  findOne(id: number) {
    return this.users.find(
      (user) => user.id === id,
    );
  }
}
```

Create:

`users.service.spec.ts`

```typescript
import {
  Test,
  TestingModule,
} from '@nestjs/testing';

import {
  UsersService,
} from './users.service';

describe('UsersService', () => {
  let service: UsersService;

  beforeEach(async () => {
    const module: TestingModule =
      await Test.createTestingModule({
        providers: [
          UsersService,
        ],
      }).compile();

    service = module.get<UsersService>(
      UsersService,
    );
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  it('should return all users', () => {
    const result = service.findAll();

    expect(result).toHaveLength(2);
  });

  it('should return a user by ID', () => {
    const result = service.findOne(1);

    expect(result).toEqual({
      id: 1,
      name: 'Alice',
    });
  });

  it('should return undefined for an unknown ID', () => {
    const result = service.findOne(100);

    expect(result).toBeUndefined();
  });
});
```

This test verifies:

* The service can be instantiated.
* All users are returned.
* A user can be found by ID.
* An unknown ID returns `undefined`.

# 🗁 Understanding Jest Matchers

Jest provides matchers for checking different types of values.

| Matcher | Purpose |
| --- | --- |
| `toBe()` | Checks strict equality |
| `toEqual()` | Checks deep equality |
| `toStrictEqual()` | Checks deep equality with stricter structural rules |
| `toBeDefined()` | Checks that a value is not `undefined` |
| `toBeUndefined()` | Checks that a value is `undefined` |
| `toBeNull()` | Checks for `null` |
| `toBeTruthy()` | Checks whether a value is truthy |
| `toBeFalsy()` | Checks whether a value is falsy |
| `toHaveLength()` | Checks collection or string length |
| `toContain()` | Checks whether a collection contains a value |
| `toThrow()` | Checks whether a function throws |
| `toHaveBeenCalled()` | Checks whether a mock function was called |
| `toHaveBeenCalledWith()` | Checks the arguments passed to a mock |
| `toHaveBeenCalledTimes()` | Checks the number of calls |

Example:

```typescript
expect(10 + 5).toBe(15);

expect({
  id: 1,
}).toEqual({
  id: 1,
});

expect([1, 2, 3]).toContain(2);

expect('NestJS').toHaveLength(6);
```

Choose matchers that communicate the expected behavior clearly.

# 🗁 Understanding Dependency Isolation

A unit test should focus on the unit being tested.

Consider a service that depends on a repository.

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly usersRepository: UsersRepository,
  ) {}

  findAll() {
    return this.usersRepository.findAll();
  }
}
```

Testing this service against a real database would introduce an external dependency.

Instead, replace the repository with a mock.

This allows the test to focus on the behavior of `UsersService`.

# 🗁 Understanding Mock Functions

Jest provides `jest.fn()` to create mock functions.

Example:

```typescript
const mockFunction = jest.fn();

mockFunction();

expect(mockFunction).toHaveBeenCalled();
```

Mock functions can also return values:

```typescript
const mockFunction = jest.fn()
  .mockReturnValue('Hello');

expect(mockFunction()).toBe('Hello');
```

They can return promises:

```typescript
const mockFunction = jest.fn()
  .mockResolvedValue({
    id: 1,
    name: 'Alice',
  });
```

Mock functions allow developers to control dependencies during testing.

# 🗁 Mocking a Repository Provider

Consider a service that depends on a repository.

```typescript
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
}
```

Create a test using a mocked repository:

```typescript
import {
  Test,
  TestingModule,
} from '@nestjs/testing';

describe('UsersService', () => {
  let service: UsersService;

  const mockUsersRepository = {
    findAll: jest.fn(),
    findOne: jest.fn(),
  };

  beforeEach(async () => {
    jest.clearAllMocks();

    const module: TestingModule =
      await Test.createTestingModule({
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

  it('should return all users', async () => {
    const users = [
      {
        id: 1,
        name: 'Alice',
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

  it('should return a user by ID', async () => {
    const user = {
      id: 1,
      name: 'Alice',
    };

    mockUsersRepository.findOne.mockResolvedValue(
      user,
    );

    const result = await service.findOne(1);

    expect(result).toEqual(user);

    expect(
      mockUsersRepository.findOne,
    ).toHaveBeenCalledWith(1);
  });
});
```

The repository is replaced with a controlled mock implementation.

No database connection is required.

# 🗁 Understanding Provider Tokens

NestJS providers can be registered using different injection tokens.

For example:

```typescript
providers: [
  {
    provide: 'USERS_REPOSITORY',
    useValue: mockUsersRepository,
  },
]
```

If the service injects the same token:

```typescript
constructor(
  @Inject('USERS_REPOSITORY')
  private readonly usersRepository: UsersRepository,
) {}
```

The testing module must provide the matching token:

```typescript
{
  provide: 'USERS_REPOSITORY',
  useValue: mockUsersRepository,
}
```

The token must match exactly.

For class-based providers, use the class itself as the token.

# 🗁 Understanding jest.spyOn()

`jest.spyOn()` creates a spy around an existing method.

Example:

```typescript
const service = new UsersService();

const spy = jest.spyOn(
  service,
  'findAll',
);

service.findAll();

expect(spy).toHaveBeenCalled();
```

A spy can also replace the method's implementation.

```typescript
jest.spyOn(
  service,
  'findAll',
).mockReturnValue([]);
```

Use spies when you need to observe or temporarily replace an existing method.

Restore or reset spies appropriately between tests to prevent test interference.

# 🗁 Testing Asynchronous Methods

Many NestJS services perform asynchronous operations.

Use `async` and `await` when testing promises.

Example:

```typescript
it('should return a user', async () => {
  const result = await service.findOne(1);

  expect(result).toEqual({
    id: 1,
    name: 'Alice',
  });
});
```

For rejected promises:

```typescript
it('should reject when the user is missing', async () => {
  await expect(
    service.findOne(999),
  ).rejects.toThrow();
});
```

Jest also provides `.resolves`:

```typescript
await expect(
  service.findOne(1),
).resolves.toEqual({
  id: 1,
  name: 'Alice',
});
```

Always return or await asynchronous assertions.

Otherwise, Jest may finish the test before the promise settles.

# 🗁 Testing Service Exceptions

NestJS services commonly throw HTTP exceptions.

Example service:

```typescript
import {
  Injectable,
  NotFoundException,
} from '@nestjs/common';

@Injectable()
export class UsersService {
  async findOne(id: number) {
    const user = await this.repository.findOne(id);

    if (!user) {
      throw new NotFoundException(
        'User not found',
      );
    }

    return user;
  }
}
```

Test the exception:

```typescript
it('should throw NotFoundException', async () => {
  mockUsersRepository.findOne.mockResolvedValue(
    null,
  );

  await expect(
    service.findOne(999),
  ).rejects.toThrow(NotFoundException);
});
```

You can also verify the exception message:

```typescript
await expect(
  service.findOne(999),
).rejects.toThrow('User not found');
```

Testing exception behavior ensures that business rules are enforced correctly.

# 🗁 Testing Controllers

Controllers handle HTTP requests and delegate application logic to services.

A controller unit test should focus on controller behavior rather than the actual service implementation.

Example:

```typescript
@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }
}
```

Test:

```typescript
describe('UsersController', () => {
  let controller: UsersController;

  const mockUsersService = {
    findAll: jest.fn(),
  };

  beforeEach(async () => {
    jest.clearAllMocks();

    const module = await Test.createTestingModule({
      controllers: [
        UsersController,
      ],
      providers: [
        {
          provide: UsersService,
          useValue: mockUsersService,
        },
      ],
    }).compile();

    controller = module.get<UsersController>(
      UsersController,
    );
  });

  it('should return users from the service', () => {
    const users = [
      {
        id: 1,
        name: 'Alice',
      },
    ];

    mockUsersService.findAll.mockReturnValue(
      users,
    );

    const result = controller.findAll();

    expect(result).toEqual(users);

    expect(
      mockUsersService.findAll,
    ).toHaveBeenCalledTimes(1);
  });
});
```

The service is mocked, so the controller test does not depend on database or business logic implementation.

# 🗁 Testing Pipes

Pipes validate or transform incoming values.

Example:

```typescript
@Injectable()
export class ParsePositiveIntPipe
  implements PipeTransform {

  transform(value: string): number {
    const parsedValue = Number(value);

    if (
      !Number.isInteger(parsedValue) ||
      parsedValue <= 0
    ) {
      throw new BadRequestException(
        'Value must be a positive integer',
      );
    }

    return parsedValue;
  }
}
```

Test:

```typescript
describe('ParsePositiveIntPipe', () => {
  let pipe: ParsePositiveIntPipe;

  beforeEach(() => {
    pipe = new ParsePositiveIntPipe();
  });

  it('should transform a valid integer', () => {
    expect(
      pipe.transform('10'),
    ).toBe(10);
  });

  it('should reject an invalid integer', () => {
    expect(() => {
      pipe.transform('abc');
    }).toThrow(BadRequestException);
  });

  it('should reject zero', () => {
    expect(() => {
      pipe.transform('0');
    }).toThrow(BadRequestException);
  });
});
```

Testing pipes independently helps verify validation and transformation rules.

# 🗁 Testing Guards

Guards determine whether a request can continue to the route handler.

They commonly depend on:

* Execution context.
* Authentication information.
* User roles.
* Permissions.
* External authorization services.

Example:

```typescript
@Injectable()
export class AdminGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean {
    const request = context
      .switchToHttp()
      .getRequest();

    return request.user?.role === 'admin';
  }
}
```

A guard test can use a mocked execution context.

```typescript
describe('AdminGuard', () => {
  let guard: AdminGuard;

  beforeEach(() => {
    guard = new AdminGuard();
  });

  it('should allow an administrator', () => {
    const context = {
      switchToHttp: () => ({
        getRequest: () => ({
          user: {
            role: 'admin',
          },
        }),
      }),
    } as ExecutionContext;

    expect(
      guard.canActivate(context),
    ).toBe(true);
  });

  it('should reject a regular user', () => {
    const context = {
      switchToHttp: () => ({
        getRequest: () => ({
          user: {
            role: 'user',
          },
        }),
      }),
    } as ExecutionContext;

    expect(
      guard.canActivate(context),
    ).toBe(false);
  });
});
```

This verifies authorization behavior without starting an HTTP server.

# 🗁 Testing Interceptors

Interceptors can transform responses, handle errors, or measure execution time.

A unit test can verify their observable behavior.

For example, an interceptor that transforms returned data can be tested using a mocked execution context and call handler.

Important areas to test include:

* Whether the handler is invoked.
* Whether the response is transformed correctly.
* Whether errors are propagated or handled as intended.
* Whether observable streams complete correctly.

Use RxJS utilities such as `of()` when creating simple test observables.

# 🗁 Testing Exception Filters

Exception filters control how exceptions are converted into HTTP responses.

Their tests should verify:

* The correct exception is handled.
* The expected HTTP status is returned.
* The response body has the correct structure.
* Sensitive internal details are not exposed.

Because exception filters interact with the HTTP adapter, mock the required HTTP context or use integration tests when the actual adapter behavior matters.

# 🗁 Testing Middleware

Middleware processes requests before they reach controllers.

A unit test can verify that middleware calls `next()` when processing succeeds.

Example:

```typescript
describe('LoggerMiddleware', () => {
  let middleware: LoggerMiddleware;

  beforeEach(() => {
    middleware = new LoggerMiddleware();
  });

  it('should call next()', () => {
    const req = {
      method: 'GET',
      originalUrl: '/users',
    } as Request;

    const res = {} as Response;

    const next = jest.fn();

    middleware.use(req, res, next);

    expect(next).toHaveBeenCalledTimes(1);
  });
});
```

Additional tests should verify that middleware handles invalid requests and errors correctly.

# 🗁 Testing Configuration-Dependent Providers

Providers that inject `ConfigService` should be tested using mocked configuration.

Example:

```typescript
const mockConfigService = {
  get: jest.fn((key: string) => {
    const values: Record<string, unknown> = {
      'app.port': 3000,
      'app.environment': 'test',
    };

    return values[key];
  }),
};
```

Register the mock:

```typescript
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

This avoids depending on the developer's local environment variables.

# 🗁 Understanding Mock Reset Methods

Jest provides several methods for managing mock state.

| Method | Behavior |
| --- | --- |
| `mockClear()` | Clears call history |
| `mockReset()` | Clears call history and mock implementation |
| `mockRestore()` | Restores the original implementation of a spy |
| `jest.clearAllMocks()` | Clears call history for all mocks |
| `jest.resetAllMocks()` | Resets all mocks |
| `jest.restoreAllMocks()` | Restores spies created with `jest.spyOn()` |

Use the appropriate method based on the test requirements.

For example:

```typescript
beforeEach(() => {
  jest.clearAllMocks();
});
```

This prevents previous test call history from affecting later assertions.

# 🗁 Testing Error Scenarios

A reliable test suite should cover both successful and unsuccessful execution paths.

For a user service, consider:

| Scenario | Expected behavior |
| --- | --- |
| Valid user ID | Return user |
| Unknown user ID | Throw NotFoundException |
| Repository failure | Propagate or handle error |
| Invalid input | Reject invalid request |
| Missing dependency configuration | Fail during initialization or access |

Testing only successful execution leaves important behavior unverified.

# 🗁 Understanding Test Coverage

Test coverage measures which parts of the source code are executed during testing.

Jest can generate coverage reports:

```bash
npm run test:cov
```

Coverage commonly includes:

* Statements.
* Branches.
* Functions.
* Lines.

Example configuration:

```json
{
  "collectCoverageFrom": [
    "src/**/*.ts",
    "!src/main.ts",
    "!src/**/*.module.ts"
  ],
  "coverageThreshold": {
    "global": {
      "branches": 70,
      "functions": 80,
      "lines": 80,
      "statements": 80
    }
  }
}
```

Coverage thresholds can help maintain minimum testing expectations.

However, high coverage does not automatically mean that tests are effective.

A test can execute a line without verifying meaningful behavior.

Prioritize important business rules, edge cases, and failure scenarios.

# 🗁 Running Unit Tests

NestJS projects commonly provide these scripts:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:debug": "node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand"
  }
}
```

Run all unit tests:

```bash
npm run test
```

Run tests in watch mode:

```bash
npm run test:watch
```

Generate coverage:

```bash
npm run test:cov
```

Run a specific test file:

```bash
npm run test -- users.service.spec.ts
```

Run tests matching a name:

```bash
npm run test -- -t "should return a user"
```

Use the scripts configured in the project because exact command options may vary with the Jest setup.

# 🗁 Unit Testing Best Practices

* Test one behavior at a time.
* Use descriptive test names.
* Follow Arrange-Act-Assert.
* Keep unit tests isolated.
* Mock external dependencies.
* Avoid connecting to real databases in ordinary unit tests.
* Test successful and failure scenarios.
* Test edge cases.
* Use `async` and `await` for asynchronous operations.
* Always await asynchronous assertions.
* Keep test data predictable.
* Reset mocks between tests when necessary.
* Avoid testing private implementation details.
* Prefer behavior-focused assertions.
* Keep tests independent of execution order.
* Use coverage reports as guidance rather than the only quality metric.

# 🗁 Key Takeaways

* Unit testing verifies individual application units independently.
* NestJS commonly uses Jest and `@nestjs/testing`.
* `Test.createTestingModule()` creates a testing dependency-injection container.
* Services and providers are common unit testing targets.
* Mock functions isolate external dependencies.
* `jest.spyOn()` observes or replaces existing methods.
* Asynchronous tests must await promises.
* Controllers, pipes, guards, interceptors, middleware, and filters can also be tested independently.
* Mock configuration and repositories to avoid unnecessary external dependencies.
* Coverage measures execution, not test quality.
* Good unit tests verify behavior, edge cases, and failure scenarios.

# 🗁 Practice Exercises

* Create a unit test for a simple service.
* Test a service method that returns multiple records.
* Test a method that retrieves a record by ID.
* Test behavior when a record does not exist.
* Create a mocked repository provider.
* Verify that repository methods receive the correct arguments.
* Test asynchronous service methods.
* Test rejected promises.
* Test a controller using a mocked service.
* Test a custom validation pipe.
* Test an authentication guard.
* Test middleware execution.
* Test a configuration-dependent provider.
* Generate a Jest coverage report.
* Add a coverage threshold.
* Write tests for both success and failure scenarios.

The objective is to develop reliable, isolated unit tests that verify NestJS application behavior and make future changes safer.
