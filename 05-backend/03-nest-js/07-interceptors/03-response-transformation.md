# NestJS Response Transformation

Response transformation is the process of modifying data returned by a controller before it is sent to the client.

In a backend application, controllers often return raw application data.

However, the API may need to:

* Standardize response structures.
* Hide internal database fields.
* Rename response properties.
* Wrap results in a consistent format.
* Transform dates and other values.
* Normalize nested objects.
* Provide pagination metadata.
* Ensure predictable API responses.

NestJS interceptors provide a convenient mechanism for transforming controller results without duplicating transformation logic across controllers.

# 🗁 Understanding Response Transformation

Consider a controller that returns a user:

```typescript
@Get(':id')
findOne() {
  return {
    id: 1,
    firstName: 'Alice',
    lastName: 'Smith',
    email: 'alice@example.com',
    passwordHash: 'internal-hash',
  };
}
```

The raw response contains an internal field that should not be exposed.

A response transformation layer can modify the result before it reaches the client.

For example:

```json
{
  "id": 1,
  "firstName": "Alice",
  "lastName": "Smith",
  "email": "alice@example.com"
}
```

The transformation layer can also wrap the response:

```json
{
  "success": true,
  "data": {
    "id": 1,
    "firstName": "Alice",
    "lastName": "Smith",
    "email": "alice@example.com"
  }
}
```

This creates a consistent response contract.

# 🗁 Understanding the Transformation Lifecycle

An interceptor can transform the Observable returned by a controller handler.

```text
Incoming Request
       |
       v
   Controller
       |
       | Returns Data
       v
  CallHandler
       |
       v
  Interceptor
       |
       | Transform Data
       v
  HTTP Response
       |
       v
     Client
```

The `map()` operator from RxJS is commonly used for response transformation.

# 🗁 Creating a Basic Response Interceptor

Create:

`common/interceptors/transform.interceptor.ts`

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';

import {
  map,
} from 'rxjs';

@Injectable()
export class TransformInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      map((data) => ({
        data,
      })),
    );
  }
}
```

The interceptor wraps every successful handler result inside a `data` property.

For example, if a controller returns:

```typescript
return {
  id: 1,
  name: 'Alice',
};
```

The client receives:

```json
{
  "data": {
    "id": 1,
    "name": "Alice"
  }
}
```

# 🗁 Understanding the RxJS map Operator

The RxJS `map()` operator transforms values emitted by an Observable.

Example:

```typescript
import {
  of,
  map,
} from 'rxjs';

of(10).pipe(
  map((value) => value * 2),
).subscribe((result) => {
  console.log(result);
});
```

Output:

```text
20
```

Inside an interceptor, `next.handle()` returns an Observable containing the controller's result.

Therefore:

```typescript
return next.handle().pipe(
  map((data) => {
    return {
      data,
    };
  }),
);
```

transforms the result before it is sent through the HTTP response pipeline.

# 🗁 Creating a Standard API Response Structure

Many APIs use a consistent response envelope.

A common structure:

```json
{
  "success": true,
  "message": "Request completed successfully",
  "data": {
    "id": 1,
    "name": "Alice"
  }
}
```

Create an interceptor:

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';

import {
  map,
} from 'rxjs';

@Injectable()
export class ApiResponseInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      map((data) => ({
        success: true,
        message: 'Request completed successfully',
        data,
      })),
    );
  }
}
```

Now every successful response processed by this interceptor follows the same structure.

Example controller:

```typescript
@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return [
      {
        id: 1,
        name: 'Alice',
      },
      {
        id: 2,
        name: 'Bob',
      },
    ];
  }
}
```

Transformed response:

```json
{
  "success": true,
  "message": "Request completed successfully",
  "data": [
    {
      "id": 1,
      "name": "Alice"
    },
    {
      "id": 2,
      "name": "Bob"
    }
  ]
}
```

# 🗁 Creating a Reusable Response Type

TypeScript interfaces can describe a standard response structure.

Create:

`common/interfaces/api-response.interface.ts`

```typescript
export interface ApiResponse<T> {
  success: boolean;
  message: string;
  data: T;
}
```

The generic type `T` represents the actual response data.

Examples:

```typescript
type UserResponse = ApiResponse<{
  id: number;
  name: string;
}>;

type UsersResponse = ApiResponse<
  Array<{
    id: number;
    name: string;
  }>
>;
```

This makes response contracts easier to maintain.

# 🗁 Creating a Generic Response Wrapper

A reusable helper can create standard response objects.

Create:

`common/utils/api-response.util.ts`

```typescript
import {
  ApiResponse,
} from '../interfaces/api-response.interface';

export function successResponse<T>(
  data: T,
  message = 'Request completed successfully',
): ApiResponse<T> {
  return {
    success: true,
    message,
    data,
  };
}
```

Use it inside a service or controller when an explicit response envelope is preferable:

```typescript
@Get(':id')
async findOne(
  @Param('id') id: string,
) {
  const user = await this.usersService.findOne(id);

  return successResponse(
    user,
    'User retrieved successfully',
  );
}
```

Avoid applying the same response wrapper both manually and through a global interceptor. Otherwise, responses can become unnecessarily nested.

# 🗁 Transforming Response Properties

An interceptor can rename or reshape response properties.

Suppose a controller returns:

```typescript
return {
  firstName: 'Alice',
  lastName: 'Smith',
};
```

The API may require a single `fullName` property.

Example:

```typescript
@Injectable()
export class UserTransformInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      map((user) => {
        if (!user) {
          return user;
        }

        const {
          firstName,
          lastName,
          ...rest
        } = user;

        return {
          ...rest,
          fullName: `${firstName} ${lastName}`,
        };
      }),
    );
  }
}
```

Transformed response:

```json
{
  "fullName": "Alice Smith"
}
```

This example assumes the handler returns a user object with the expected properties.

For large applications, prefer explicit response DTOs or serialization classes when the transformation rules are more complex.

# 🗁 Removing Sensitive Properties

Response transformation can also remove fields that should not be exposed.

Example:

```typescript
@Injectable()
export class UserTransformInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      map((user) => {
        if (!user) {
          return user;
        }

        const {
          passwordHash,
          resetToken,
          ...safeUser
        } = user;

        return safeUser;
      }),
    );
  }
}
```

This removes selected properties from the returned object.

However, sensitive data should preferably be excluded at the serialization or data-transfer boundary rather than relying exclusively on a generic interceptor.

An explicit response DTO is often easier to audit.

# 🗁 Using ClassSerializerInterceptor

NestJS provides `ClassSerializerInterceptor` for transforming class instances during serialization.

It integrates with the `class-transformer` package.

Install:

```bash
npm install class-transformer class-validator
```

Create a response class:

```typescript
import {
  Exclude,
  Expose,
} from 'class-transformer';

@Exclude()
export class UserResponseDto {
  @Expose()
  id: number;

  @Expose()
  firstName: string;

  @Expose()
  lastName: string;

  @Expose()
  email: string;

  passwordHash: string;
}
```

The `@Exclude()` decorator excludes properties by default.

The `@Expose()` decorator explicitly exposes selected properties.

Apply the serializer interceptor:

```typescript
import {
  ClassSerializerInterceptor,
  UseInterceptors,
} from '@nestjs/common';

import {
  Reflector,
} from '@nestjs/core';

@Controller('users')
@UseInterceptors(
  ClassSerializerInterceptor,
)
export class UsersController {
  @Get(':id')
  findOne() {
    return new UserResponseDto();
  }
}
```

The interceptor uses class-transformer metadata to determine which properties should be serialized.

# 🗁 Understanding Class Instances vs Plain Objects

An important detail is that `ClassSerializerInterceptor` is designed to serialize class instances using class-transformer metadata.

For example:

```typescript
const user = new UserResponseDto();

user.id = 1;
user.firstName = 'Alice';
user.lastName = 'Smith';
user.email = 'alice@example.com';
user.passwordHash = 'internal-hash';

return user;
```

This is a class instance, so its serialization decorators can be applied.

By contrast, a plain object:

```typescript
return {
  id: 1,
  email: 'alice@example.com',
  passwordHash: 'internal-hash',
};
```

does not automatically become an instance of `UserResponseDto`.

When working with plain objects, explicitly transform them into class instances when necessary.

Example:

```typescript
import {
  plainToInstance,
} from 'class-transformer';

const response = plainToInstance(
  UserResponseDto,
  user,
  {
    excludeExtraneousValues: true,
  },
);

return response;
```

This creates a class instance and includes only properties exposed by the DTO.

# 🗁 Transforming Arrays of Objects

Response transformations can also process arrays.

Example:

```typescript
@Injectable()
export class UsersTransformInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      map((users) =>
        users.map((user) => ({
          id: user.id,
          name: user.name,
          email: user.email,
        })),
      ),
    );
  }
}
```

Input:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "passwordHash": "secret"
  },
  {
    "id": 2,
    "name": "Bob",
    "email": "bob@example.com",
    "passwordHash": "secret"
  }
]
```

Output:

```json
[
  {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com"
  },
  {
    "id": 2,
    "name": "Bob",
    "email": "bob@example.com"
  }
]
```

The example assumes the handler returns an array. A reusable transformation should also handle `null`, `undefined`, and unexpected result shapes deliberately.

# 🗁 Transforming Paginated Responses

Pagination responses often contain both data and metadata.

Example:

```typescript
return {
  items: [
    {
      id: 1,
      name: 'Alice',
    },
  ],

  meta: {
    page: 1,
    limit: 10,
    total: 45,
  },
};
```

The API may return:

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Alice"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 45,
    "totalPages": 5
  }
}
```

A transformation interceptor can calculate additional metadata.

```typescript
@Injectable()
export class PaginationTransformInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      map((result) => {
        const {
          items,
          meta,
        } = result;

        return {
          success: true,

          data: items,

          meta: {
            ...meta,
            totalPages: Math.ceil(
              meta.total / meta.limit,
            ),
          },
        };
      }),
    );
  }
}
```

This example assumes the controller returns the specified pagination structure and `meta.limit` is greater than zero.

# 🗁 Handling Null and Undefined Responses

Not every controller returns an object.

A handler may return:

* `null`.
* `undefined`.
* A string.
* A number.
* An array.
* An object.

A generic response interceptor should account for these possibilities.

Example:

```typescript
@Injectable()
export class SafeTransformInterceptor
  implements NestInterceptor {

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    return next.handle().pipe(
      map((data) => {
        if (
          data === null ||
          data === undefined
        ) {
          return data;
        }

        return {
          data,
        };
      }),
    );
  }
}
```

Whether `null` and `undefined` should be wrapped depends on the API contract.

A response transformation layer should preserve intentional endpoint semantics.

# 🗁 Understanding Response Transformation vs Serialization

Response transformation and serialization are related but different concepts.

| Response Transformation | Serialization |
| --- | --- |
| Changes response structure or values | Converts objects into an output representation |
| Can wrap or reshape data | Can expose or exclude properties |
| Commonly uses RxJS `map()` | Commonly uses class-transformer |
| Can implement API envelopes | Can control class-instance properties |

For example:

A transformation interceptor can wrap a result:

```json
{
  "data": {
    "id": 1
  }
}
```

A serializer can exclude a sensitive property:

```json
{
  "id": 1
}
```

Both techniques can be combined when the application needs them.

# 🗁 Applying Response Transformation Globally

A response interceptor can be registered globally.

Use `APP_INTERCEPTOR`:

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  APP_INTERCEPTOR,
} from '@nestjs/core';

import {
  ApiResponseInterceptor,
} from './common/interceptors/api-response.interceptor';

@Module({
  providers: [
    {
      provide: APP_INTERCEPTOR,
      useClass: ApiResponseInterceptor,
    },
  ],
})
export class AppModule {}
```

Every successful handler result processed by this interceptor receives the standard response envelope.

A global transformation should be designed carefully because it affects all routes.

Consider endpoints that return files, streams, redirects, or other special response types before applying a universal response wrapper.

# 🗁 Avoiding Double Transformation

A common problem occurs when both the controller and interceptor transform the same response.

Example controller:

```typescript
@Get()
findAll() {
  return {
    data: this.usersService.findAll(),
  };
}
```

Global interceptor:

```typescript
return next.handle().pipe(
  map((data) => ({
    data,
  })),
);
```

Result:

```json
{
  "data": {
    "data": []
  }
}
```

This creates unnecessary nesting.

Choose one consistent approach:

* Controllers return raw application data and interceptors apply the response envelope.
* Controllers explicitly return the required response structure without a global wrapper.
* A response transformation layer uses metadata to selectively transform endpoints.

Avoid mixing these approaches without a clear contract.

# 🗁 Understanding Response Transformation Limitations

Interceptors are not suitable for every response type.

For example:

* File downloads may require direct response handling.
* Large streams should not be converted into ordinary objects.
* Server-Sent Events have their own streaming behavior.
* Manual response handling may bypass some normal serialization behavior.
* Special HTTP responses may require endpoint-specific handling.

Do not blindly wrap every response in a JSON object.

Design transformations according to the endpoint's response type.

# 🗁 Best Practices

* Define a consistent API response contract.
* Use generic response interfaces.
* Keep transformation logic reusable.
* Use `map()` for Observable response transformations.
* Prefer explicit DTOs for complex response structures.
* Use `ClassSerializerInterceptor` for class-based serialization.
* Exclude sensitive properties before data reaches the client.
* Handle arrays, `null`, and special response types deliberately.
* Avoid double transformation.
* Be careful when applying global response wrappers.
* Preserve pagination metadata.
* Do not transform large streams into ordinary JSON objects.
* Test response structures as part of API contract testing.

# 🗁 Key Takeaways

* Response transformation modifies controller results before they reach clients.
* NestJS interceptors provide a centralized transformation mechanism.
* RxJS `map()` is commonly used for transforming handler results.
* Standard response envelopes improve API consistency.
* Generic TypeScript interfaces describe response structures.
* `ClassSerializerInterceptor` works with class-transformer metadata.
* `@Exclude()` and `@Expose()` control class serialization.
* Plain objects may need to be converted into class instances.
* Pagination responses can be transformed while preserving metadata.
* Global response transformation requires careful consideration of special response types.

# 🗁 Practice Exercises

* Create a basic response transformation interceptor.
* Wrap controller results inside a `data` property.
* Build a standard API response envelope.
* Define a generic `ApiResponse<T>` interface.
* Create a reusable response helper.
* Rename response properties using an interceptor.
* Remove sensitive properties from response data.
* Implement `ClassSerializerInterceptor`.
* Create a response DTO using `@Exclude()` and `@Expose()`.
* Transform arrays of objects.
* Add pagination metadata to a response.
* Handle `null` and `undefined` responses.
* Register a response interceptor globally.
* Test special response types and prevent double transformation.

The objective is to build a consistent and maintainable API response architecture using NestJS interceptors, DTOs, and serialization.
