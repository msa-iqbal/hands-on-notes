# NestJS Authentication Guards

Authentication is the process of verifying the identity of a user or system.

In backend applications, authentication determines whether a request comes from a legitimate, identified user.

For example, consider an API endpoint:

```http
GET /users/profile
```

The endpoint should only return profile information to an authenticated user.

A typical authentication process looks like this:

```text
Client
  |
  | 1. Sends credentials
  v
Backend Authentication
  |
  | 2. Verifies credentials
  v
Identity Verification
  |
  | 3. Establishes authenticated identity
  v
Authentication Guard
  |
  | 4. Allows or denies access
  v
Controller Handler
```

NestJS guards provide a mechanism for enforcing authentication before a controller handler executes.

Authentication guards commonly work with:

* JWT access tokens.
* Session-based authentication.
* Passport strategies.
* API keys.
* OAuth-based identity systems.
* Custom authentication services.

# 🗁 Authentication vs Authorization

Authentication and authorization are related but different concepts.

| Authentication | Authorization |
| --- | --- |
| Verifies identity | Determines permissions |
| Answers: Who are you? | Answers: What can you access? |
| Validates credentials | Checks roles and permissions |
| Usually happens first | Follows successful authentication |
| Example: JWT verification | Example: administrator access |

Consider an application with three users:

* Alice is an administrator.
* Bob is a regular user.
* Charlie is not authenticated.

Authentication identifies Alice and Bob.

Authorization determines whether Alice or Bob can perform a particular operation.

Charlie cannot access protected endpoints because the request has not been authenticated.

# 🗁 Authentication Guard Responsibilities

An authentication guard is responsible for determining whether a request has a valid authenticated identity.

Its responsibilities commonly include:

* Extracting credentials from the request.
* Invoking an authentication mechanism.
* Verifying credentials.
* Establishing the authenticated user identity.
* Attaching the authenticated user to the request when appropriate.
* Rejecting unauthenticated requests.

A guard should not blindly trust credentials supplied by the client.

The authentication mechanism must verify them before granting access.

# 🗁 Understanding Passport

Passport is a popular authentication middleware for Node.js.

It provides a strategy-based authentication architecture.

Instead of implementing every authentication mechanism manually, applications can use existing Passport strategies.

Examples include:

* Local authentication.
* JWT authentication.
* Google OAuth authentication.
* GitHub OAuth authentication.
* Other Passport-compatible strategies.

NestJS provides `@nestjs/passport` to integrate Passport into its authentication architecture.

Install the packages:

```bash
npm install @nestjs/passport passport
```

For JWT authentication, also install:

```bash
npm install passport-jwt
```

For applications using TypeScript, install the corresponding type definitions when needed:

```bash
npm install -D @types/passport-jwt
```

# 🗁 Understanding the Passport Authentication Flow

A Passport-based authentication flow generally works like this:

```text
Incoming HTTP Request
         |
         v
   AuthGuard
         |
         v
  Passport Strategy
         |
         v
 Extract Credentials
         |
         v
  Verify Credentials
         |
         +----> Invalid
         |         |
         |         v
         |    HTTP 401
         |
         v
  Validate Identity
         |
         v
  Attach User to Request
         |
         v
 Controller Handler
```

The Passport strategy performs authentication.

The guard connects that strategy to the NestJS request lifecycle.

# 🗁 Creating an Authentication Module

A typical authentication module can organize authentication-related components.

Example structure:

```text
src/
├── auth/
│   ├── auth.module.ts
│   ├── auth.service.ts
│   ├── auth.controller.ts
│   ├── auth.guard.ts
│   ├── strategies/
│   │   ├── local.strategy.ts
│   │   └── jwt.strategy.ts
│   └── dto/
│       └── login.dto.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.service.ts
│   └── users.controller.ts
│
├── app.module.ts
└── main.ts
```

Responsibilities:

| Component | Responsibility |
| --- | --- |
| AuthModule | Groups authentication functionality |
| AuthService | Verifies credentials and manages authentication operations |
| AuthController | Exposes login and authentication endpoints |
| AuthGuard | Protects endpoints |
| LocalStrategy | Authenticates username and password |
| JwtStrategy | Verifies JWT access tokens |
| LoginDto | Validates login input |

# 🗁 Implementing JWT Authentication

JSON Web Tokens are commonly used to authenticate API requests.

A JWT contains claims encoded in a signed token.

A typical JWT authentication flow:

```text
Client
  |
  | POST /auth/login
  | Email + Password
  v
AuthController
  |
  v
AuthService
  |
  | Verify Password
  v
User Repository
  |
  | Valid User
  v
JWT Signing
  |
  | Access Token
  v
Client
  |
  | Authorization: Bearer <token>
  v
JWT Authentication Guard
  |
  v
JWT Strategy
  |
  | Verify Signature and Claims
  v
Attach Authenticated User
  |
  v
Protected Controller
```

The client sends the access token with subsequent protected requests.

The backend verifies the token before allowing access.

# 🗁 Installing JWT Dependencies

Install the required packages:

```bash
npm install @nestjs/jwt @nestjs/passport passport passport-jwt
```

Install TypeScript definitions:

```bash
npm install -D @types/passport-jwt
```

These packages provide:

| Package | Responsibility |
| --- | --- |
| `@nestjs/jwt` | NestJS JWT utilities |
| `@nestjs/passport` | Passport integration |
| `passport` | Authentication framework |
| `passport-jwt` | JWT authentication strategy |
| `@types/passport-jwt` | TypeScript definitions |

# 🗁 Configuring JWT Authentication

Create an authentication module.

```typescript
import { Module } from '@nestjs/common';

import { PassportModule } from '@nestjs/passport';
import { JwtModule } from '@nestjs/jwt';

import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';
import { JwtStrategy } from './strategies/jwt.strategy';

@Module({
  imports: [
    PassportModule.register({
      defaultStrategy: 'jwt',
    }),

    JwtModule.register({
      secret: process.env.JWT_ACCESS_SECRET,
      signOptions: {
        expiresIn: '15m',
      },
    }),
  ],

  controllers: [
    AuthController,
  ],

  providers: [
    AuthService,
    JwtStrategy,
  ],

  exports: [
    AuthService,
    JwtModule,
    PassportModule,
  ],
})
export class AuthModule {}
```

The JWT secret should come from secure environment configuration.

Do not hardcode production secrets in source code.

For larger applications, use NestJS configuration management rather than accessing environment variables throughout the application.

# 🗁 Creating the JWT Strategy

The JWT strategy extracts and verifies the token.

Create:

`auth/strategies/jwt.strategy.ts`

```typescript
import {
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';

import { PassportStrategy } from '@nestjs/passport';

import {
  ExtractJwt,
  Strategy,
} from 'passport-jwt';

import { ConfigService } from '@nestjs/config';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(
    configService: ConfigService,
  ) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),

      ignoreExpiration: false,

      secretOrKey: configService.getOrThrow<string>(
        'JWT_ACCESS_SECRET',
      ),
    });
  }

  async validate(payload: {
    sub: number;
    email: string;
  }) {
    if (!payload.sub) {
      throw new UnauthorizedException();
    }

    return {
      id: payload.sub,
      email: payload.email,
    };
  }
}
```

The strategy performs several operations:

* Extracts the token from the authorization header.
* Verifies the token signature.
* Checks token expiration.
* Validates the decoded payload through the `validate()` method.
* Returns the authenticated user object.

Passport attaches the returned object to `request.user`.

For this example, `ConfigService` requires the application to register and import `ConfigModule`.

Example:

```typescript
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),

    AuthModule,
  ],
})
export class AppModule {}
```

# 🗁 Understanding JWT Payload

A JWT payload contains claims describing the token.

Example:

```json
{
  "sub": 42,
  "email": "alice@example.com",
  "iat": 1795276800,
  "exp": 1795277700
}
```

Common claims include:

| Claim | Meaning |
| --- | --- |
| `sub` | Subject identifier |
| `iss` | Token issuer |
| `aud` | Intended audience |
| `exp` | Expiration timestamp |
| `iat` | Issued-at timestamp |
| `nbf` | Not-before timestamp |
| `jti` | Unique token identifier |

The payload is encoded, not encrypted, in an ordinary signed JWT.

Do not put passwords, secrets, or sensitive personal information in a JWT payload.

The `sub` claim is commonly used to identify the authenticated user.

# 🗁 Creating the JWT Authentication Guard

NestJS provides `AuthGuard()` through `@nestjs/passport`.

Create a guard:

```typescript
import {
  Injectable,
} from '@nestjs/common';

import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

This guard activates the Passport strategy named `jwt`.

The guard delegates credential extraction and verification to the configured JWT strategy.

# 🗁 Protecting Routes with JwtAuthGuard

Apply the guard to a controller:

```typescript
import {
  Controller,
  Get,
  UseGuards,
  Req,
} from '@nestjs/common';

import { Request } from 'express';

import { JwtAuthGuard } from './auth.guard';

@Controller('users')
export class UsersController {
  @UseGuards(JwtAuthGuard)
  @Get('profile')
  getProfile(@Req() request: Request) {
    return request.user;
  }
}
```

A valid token is required to access:

```http
GET /users/profile
```

Send the token through the authorization header:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

If authentication succeeds, the strategy's returned user object becomes available through `request.user`.

If authentication fails, Passport rejects the request.

# 🗁 Applying Authentication Globally

Many applications protect most endpoints by default.

Instead of adding `@UseGuards(JwtAuthGuard)` to every controller, register the guard globally.

Use `APP_GUARD`:

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  APP_GUARD,
} from '@nestjs/core';

@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AppModule {}
```

The global guard applies to all routes unless a route is explicitly marked as public.

This approach reduces duplicated authentication decorators.

# 🗁 Creating a Public Route Decorator

Some endpoints should remain publicly accessible.

Examples:

* Login.
* Registration.
* Public product listings.
* Public health checks.

Create a decorator:

```typescript
import {
  SetMetadata,
} from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';

export const Public = () =>
  SetMetadata(IS_PUBLIC_KEY, true);
```

Apply it to public endpoints:

```typescript
@Controller('auth')
export class AuthController {
  @Public()
  @Post('login')
  login() {
    return {
      message: 'Login endpoint',
    };
  }
}
```

The global authentication guard needs to read this metadata and skip authentication when the route is public.

# 🗁 Implementing a Global JWT Guard with Public Routes

Create a guard that extends Passport's authentication guard.

```typescript
import {
  Injectable,
  ExecutionContext,
} from '@nestjs/common';

import {
  AuthGuard,
} from '@nestjs/passport';

import {
  Reflector,
} from '@nestjs/core';

import { IS_PUBLIC_KEY } from './public.decorator';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(
    private readonly reflector: Reflector,
  ) {
    super();
  }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(
      IS_PUBLIC_KEY,
      [
        context.getHandler(),
        context.getClass(),
      ],
    );

    if (isPublic) {
      return true;
    }

    return super.canActivate(context);
  }
}
```

Register it globally:

```typescript
@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AppModule {}
```

Now public routes bypass JWT authentication, while other routes require a valid token.

# 🗁 Implementing Login with AuthService

Authentication usually begins with a login endpoint.

The service verifies user credentials and creates an access token.

Example:

```typescript
import {
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';

import {
  JwtService,
} from '@nestjs/jwt';

import {
  UsersService,
} from '../users/users.service';

import * as bcrypt from 'bcrypt';

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {}

  async login(
    email: string,
    password: string,
  ) {
    const user = await this.usersService.findByEmail(email);

    if (!user) {
      throw new UnauthorizedException(
        'Invalid credentials',
      );
    }

    const passwordMatches = await bcrypt.compare(
      password,
      user.passwordHash,
    );

    if (!passwordMatches) {
      throw new UnauthorizedException(
        'Invalid credentials',
      );
    }

    const payload = {
      sub: user.id,
      email: user.email,
    };

    return {
      accessToken: await this.jwtService.signAsync(payload),
    };
  }
}
```

The example assumes:

* `UsersService` retrieves users from a database.
* Passwords are stored as secure password hashes.
* `passwordHash` contains a hash generated by an appropriate password-hashing algorithm.
* The JWT module is configured with the access-token signing secret.

The same generic error message is used for unknown accounts and incorrect passwords to avoid revealing whether an account exists.

# 🗁 Creating a Login DTO

Validate login input before processing credentials.

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
} from 'class-validator';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

Use it in the controller:

```typescript
import {
  Body,
  Controller,
  Post,
} from '@nestjs/common';

import { AuthService } from './auth.service';
import { LoginDto } from './dto/login.dto';

@Controller('auth')
export class AuthController {
  constructor(
    private readonly authService: AuthService,
  ) {}

  @Public()
  @Post('login')
  login(@Body() loginDto: LoginDto) {
    return this.authService.login(
      loginDto.email,
      loginDto.password,
    );
  }
}
```

The global `ValidationPipe` should be configured to validate the DTO.

# 🗁 Accessing the Authenticated User

After successful authentication, Passport attaches the user returned by the strategy's `validate()` method to `request.user`.

A controller can access it through `@Req()`:

```typescript
@Get('profile')
@UseGuards(JwtAuthGuard)
getProfile(@Req() request: Request) {
  return request.user;
}
```

For a cleaner controller API, create a custom parameter decorator.

Example:

```typescript
import {
  createParamDecorator,
  ExecutionContext,
} from '@nestjs/common';

export const CurrentUser = createParamDecorator(
  (
    data: string | undefined,
    context: ExecutionContext,
  ) => {
    const request = context
      .switchToHttp()
      .getRequest();

    const user = request.user;

    return data ? user?.[data] : user;
  },
);
```

Use it:

```typescript
@Get('profile')
getProfile(
  @CurrentUser() user: AuthenticatedUser,
) {
  return user;
}
```

You can also request a specific property:

```typescript
@Get('email')
getEmail(
  @CurrentUser('email') email: string,
) {
  return {
    email,
  };
}
```

Define an explicit authenticated-user type for reliable TypeScript typing.

# 🗁 Authentication with Local Strategy

JWT authentication verifies an already-issued token.

Local authentication commonly verifies credentials such as email and password.

Install Passport's local strategy:

```bash
npm install passport-local
npm install -D @types/passport-local
```

Create a local strategy:

```typescript
import {
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';

import {
  PassportStrategy,
} from '@nestjs/passport';

import {
  Strategy,
} from 'passport-local';

import {
  AuthService,
} from '../auth.service';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(
    private readonly authService: AuthService,
  ) {
    super({
      usernameField: 'email',
    });
  }

  async validate(
    email: string,
    password: string,
  ) {
    const user = await this.authService.validateUser(
      email,
      password,
    );

    if (!user) {
      throw new UnauthorizedException(
        'Invalid credentials',
      );
    }

    return user;
  }
}
```

The local strategy uses `email` instead of Passport's default `username` field.

Create the corresponding guard:

```typescript
import {
  Injectable,
} from '@nestjs/common';

import {
  AuthGuard,
} from '@nestjs/passport';

@Injectable()
export class LocalAuthGuard extends AuthGuard('local') {}
```

Apply it to the login endpoint:

```typescript
@Public()
@UseGuards(LocalAuthGuard)
@Post('login')
login(@Req() request: Request) {
  return this.authService.createAccessToken(
    request.user,
  );
}
```

The local strategy verifies credentials and attaches the authenticated user to the request.

The controller can then issue an access token.

# 🗁 Separating Local and JWT Authentication

Local authentication and JWT authentication have different responsibilities.

| Local Strategy | JWT Strategy |
| --- | --- |
| Processes login credentials | Processes access tokens |
| Usually used during login | Used for protected requests |
| Verifies email and password | Verifies token signature and claims |
| Establishes an authenticated identity | Restores the identity from a token |
| Does not automatically create a JWT | Does not verify the user's password |

A common architecture uses both strategies:

```text
Login Request
     |
     v
LocalAuthGuard
     |
     v
LocalStrategy
     |
     v
Verify Email and Password
     |
     v
Create Access Token
     |
     v
Client Receives Token
     |
     v
Protected Request
     |
     v
JwtAuthGuard
     |
     v
JwtStrategy
     |
     v
Controller Handler
```

# 🗁 Authentication Guard with Sessions

Not every application uses JWT authentication.

Session-based authentication is another common approach.

A session-based authentication flow typically works as follows:

```text
Client
  |
  | Login Credentials
  v
Backend
  |
  | Verify Credentials
  v
Create Server-side Session
  |
  | Set Session Cookie
  v
Client Browser
  |
  | Sends Session Cookie
  v
Backend Session Store
  |
  | Validate Session
  v
Authenticated Request
```

A session authentication guard can check whether a valid authenticated user has been attached to the request by session middleware.

Example:

```typescript
@Injectable()
export class SessionAuthGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean {
    const request = context
      .switchToHttp()
      .getRequest();

    if (!request.isAuthenticated?.()) {
      throw new UnauthorizedException(
        'Authentication required',
      );
    }

    return true;
  }
}
```

This example assumes Passport session support and session middleware have already been configured.

The guard does not create or validate the session itself. It checks the authenticated state established by the session authentication system.

# 🗁 Authentication Errors

Authentication guards should return meaningful HTTP errors.

| Situation | Typical response |
| --- | --- |
| Missing credentials | `401 Unauthorized` |
| Invalid access token | `401 Unauthorized` |
| Expired access token | `401 Unauthorized` |
| Invalid session | `401 Unauthorized` |
| Authenticated user lacks permission | `403 Forbidden` |

Authentication errors should not expose sensitive implementation details.

For example, avoid returning information about signing secrets, password hashes, or internal token-verification failures.

# 🗁 Authentication Guard Testing

Authentication guards should be tested under multiple conditions.

Important test cases include:

* Requests without an authorization header.
* Requests with malformed tokens.
* Requests with invalid signatures.
* Requests with expired tokens.
* Requests with valid tokens.
* Requests containing unexpected token claims.
* Requests to public endpoints.
* Requests with authenticated user information.

A JWT guard can be tested through HTTP integration tests by sending requests with valid and invalid tokens.

For unit tests, mock Passport behavior or the relevant strategy dependencies rather than relying on real external authentication services.

# 🗁 Common Authentication Guard Mistakes

**Trusting decoded JWT payloads without signature verification**

A JWT payload is not trustworthy until its signature and required claims have been verified.

**Storing sensitive information in JWT payloads**

Ordinary signed JWTs are readable by anyone who possesses the token.

**Using the same secret for unrelated environments**

Development, staging, and production should use appropriately separated secrets.

**Accepting expired tokens**

Configure expiration verification and reject expired credentials.

**Confusing authentication and authorization**

A valid token proves an authenticated identity. It does not automatically grant access to every resource.

**Returning different login errors for unknown users and incorrect passwords**

This can reveal whether an account exists.

**Putting authentication logic inside controllers**

Keep credential verification in services and strategies.

**Using long-lived access tokens without a token lifecycle design**

Access-token expiration and refresh mechanisms should be designed together.

**Trusting client-provided user IDs**

The authenticated identity should come from verified credentials, not arbitrary request-body values.

**Ignoring public routes**

Applications using global authentication guards need a clear public-route mechanism.

# 🗁 Best Practices

* Use established authentication strategies where appropriate.
* Separate local credential verification from JWT verification.
* Use Passport integration when it simplifies the authentication architecture.
* Store secrets in secure environment configuration or a secrets manager.
* Use short-lived access tokens.
* Verify token signatures, expiration, issuer, and audience as appropriate.
* Keep sensitive information out of token payloads.
* Attach only the necessary authenticated user information to the request.
* Use generic login failure messages.
* Keep password verification inside an authentication service.
* Define explicit public routes.
* Distinguish authentication failures from authorization failures.
* Test valid, invalid, expired, and malformed credentials.
* Design refresh-token rotation and revocation separately from access-token validation.
* Use HTTPS for transmitting authentication credentials.

# 🗁 Key Takeaways

* Authentication verifies the identity of a requester.
* NestJS guards enforce authentication before controller execution.
* Passport provides a strategy-based authentication architecture.
* `@nestjs/passport` integrates Passport with NestJS.
* `AuthGuard('jwt')` activates the configured JWT strategy.
* JWT strategies extract and verify access tokens.
* The strategy's `validate()` method supplies the authenticated user.
* Passport makes the returned user available through `request.user`.
* Local strategies commonly authenticate email and password credentials.
* Session-based authentication can also use guards.
* `APP_GUARD` allows global authentication enforcement.
* Public-route decorators and `Reflector` support public endpoints.
* Authentication does not replace authorization.

# 🗁 Practice Exercises

* Install Passport and NestJS Passport integration.
* Configure a JWT authentication strategy.
* Create a `JwtAuthGuard`.
* Protect a user profile endpoint.
* Create a login DTO with email and password validation.
* Implement credential verification through an authentication service.
* Generate an access token after successful login.
* Create a custom `CurrentUser` decorator.
* Register a global JWT authentication guard.
* Create a `Public` decorator for unauthenticated endpoints.
* Configure `Reflector` to skip authentication on public routes.
* Implement a Passport local strategy.
* Compare local, JWT, and session authentication.
* Test missing, invalid, expired, and valid access tokens.
* Design an authentication module with separate strategies, services, and guards.

The objective is to build a reusable authentication architecture in NestJS using guards, Passport strategies, JWT verification, and authenticated request identities.
