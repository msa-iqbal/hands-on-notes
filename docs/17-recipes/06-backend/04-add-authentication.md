# Add Authentication to a NestJS API

Authentication verifies the identity of a user before allowing access to protected application resources.

NestJS supports authentication through guards, Passport strategies, middleware, and custom providers.

This recipe implements session-based authentication using:

* **Passport:** Authentication middleware.
* **Passport Local Strategy:** Validates username and password credentials.
* **HTTP sessions:** Maintains authenticated user state across requests.
* **Session cookies:** Allow browsers to identify an authenticated session.
* **bcrypt:** Hashes passwords before storage.
* **NestJS guards:** Protect endpoints that require authentication.

The implementation provides:

* User registration.
* Password hashing.
* Login using email and password.
* Session creation and persistence.
* Protected API endpoints.
* Current authenticated user information.
* Logout and session destruction.

### 🖆 Authentication vs Authorization

Authentication and authorization solve different problems.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verifies identity | Is this user John? |
| Authorization | Determines permissions | Can John delete this resource? |

Authentication should happen before authorization decisions that depend on the authenticated identity.

### 🖆 Session-Based Authentication

In session-based authentication, the server maintains authentication state.

After successful login:

1. The user submits credentials.
2. The server verifies the credentials.
3. The server creates an authenticated session.
4. The browser receives a session cookie.
5. The browser sends the cookie with subsequent requests.
6. The server retrieves the session and identifies the user.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as NestJS API
    participant P as Passport
    participant S as Session Store

    B->>A: POST /api/auth/login
    A->>P: Validate credentials
    P->>A: Authenticated user
    A->>S: Store user identity
    S-->>A: Session created
    A-->>B: Set-Cookie: session ID
    B->>A: GET /api/auth/me + Cookie
    A->>S: Retrieve session
    S-->>A: User identity
    A-->>B: Authenticated user
```

The browser stores the session identifier, while the server maintains the corresponding session data.

# 🗁 Prerequisites

The following tools and knowledge are required:

| Requirement | Purpose |
|---|---|
| Node.js 20+ | JavaScript runtime |
| NestJS | Backend framework |
| TypeScript | Application language |
| npm | Package management |
| Passport | Authentication middleware |
| bcrypt | Password hashing |
| HTTP client | API testing |

A working NestJS application is assumed.

Install the authentication dependencies:

```bash
npm install @nestjs/passport passport passport-local express-session bcrypt
```

Install TypeScript definitions:

```bash
npm install -D @types/passport-local @types/express-session @types/bcrypt
```

The application should already have its basic NestJS configuration and feature-module structure.

# 🗁 Understand the Authentication Architecture

NestJS authentication commonly uses a Passport strategy and a guard.

### 🖆 Passport

Passport is an authentication middleware framework for Node.js.

It supports different authentication strategies, including:

* Local username/password authentication.
* JSON Web Token authentication.
* OAuth authentication.
* OpenID Connect integrations through compatible strategies.

A Passport strategy defines how credentials are verified.

### 🖆 Local Strategy

The Local Strategy authenticates users using credentials supplied in a request body.

By default, `passport-local` expects:

```json
{
  "username": "john@example.com",
  "password": "password"
}
```

It can be configured to use `email` instead of `username`.

### 🖆 Authentication Guard

A guard determines whether a request is allowed to continue.

NestJS Passport integration provides guards that invoke the configured authentication strategy.

For example:

```typescript
@UseGuards(AuthGuard('local'))
```

The guard executes the Local Strategy before the controller method.

### 🖆 Session Management

Passport supports session serialization and deserialization.

Serialization stores a compact user identifier in the session.

Deserialization retrieves the corresponding user during subsequent requests.

This avoids storing the complete user object in the session.

# 🗁 Organize the Authentication Module

Use a feature-oriented structure:

```text
src/
├── auth/
│   ├── guards/
│   │   └── local-auth.guard.ts
│   ├── strategies/
│   │   └── local.strategy.ts
│   ├── auth.controller.ts
│   ├── auth.module.ts
│   ├── auth.service.ts
│   └── session.serializer.ts
├── users/
│   ├── dto/
│   │   └── create-user.dto.ts
│   ├── users.controller.ts
│   ├── users.module.ts
│   └── users.service.ts
├── app.module.ts
└── main.ts
```

Responsibilities:

| Component | Responsibility |
|---|---|
| `AuthController` | Login, logout, and current-user endpoints |
| `AuthService` | Authentication and credential verification |
| `LocalStrategy` | Passport Local Strategy implementation |
| `LocalAuthGuard` | Executes local authentication |
| `SessionSerializer` | Stores and restores authenticated user identity |
| `UsersService` | User registration and lookup |
| `UsersModule` | User-related dependencies |

# 🗁 Implement User Management

Authentication depends on a user service that can register users and retrieve their credentials.

This recipe uses an in-memory store to demonstrate the authentication flow. Replace it with a persistent database in a real application.

### 🖆 Define the User Model

Create:

`src/users/user.interface.ts`

```typescript
export interface User {
  id: string;
  name: string;
  email: string;
  passwordHash: string;
}
```

Store a password hash rather than the original password.

### 🖆 Create the Registration DTO

Create:

`src/users/dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
  MinLength,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

The DTO validates the incoming registration request.

The password is accepted as plain text only during the registration request. It must be hashed before persistence.

### 🖆 Implement the Users Service

Create:

`src/users/users.service.ts`

```typescript
import {
  ConflictException,
  Injectable,
} from '@nestjs/common';

import { randomUUID } from 'node:crypto';
import * as bcrypt from 'bcrypt';

import { CreateUserDto } from './dto/create-user.dto';
import { User } from './user.interface';

@Injectable()
export class UsersService {
  private readonly users: User[] = [];

  async create(createUserDto: CreateUserDto) {
    const existingUser = await this.findByEmail(
      createUserDto.email,
    );

    if (existingUser) {
      throw new ConflictException(
        'Email address is already registered',
      );
    }

    const passwordHash = await bcrypt.hash(
      createUserDto.password,
      12,
    );

    const user: User = {
      id: randomUUID(),
      name: createUserDto.name,
      email: createUserDto.email.toLowerCase(),
      passwordHash,
    };

    this.users.push(user);

    return this.toPublicUser(user);
  }

  async findByEmail(email: string) {
    return this.users.find(
      (user) =>
        user.email === email.toLowerCase(),
    );
  }

  async findById(id: string) {
    return this.users.find(
      (user) => user.id === id,
    );
  }

  private toPublicUser(user: User) {
    const { passwordHash, ...publicUser } = user;

    return publicUser;
  }
}
```

Important implementation details:

* `bcrypt.hash()` creates a password hash.
* The salt is generated automatically by bcrypt.
* The cost factor `12` controls the computational work required for hashing.
* Email addresses are normalized to lowercase.
* Duplicate email addresses are rejected.
* Password hashes are never included in public user responses.

For production applications, enforce email uniqueness through a database constraint as well as application-level validation.

### 🖆 Register the Users Module

Create:

`src/users/users.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UsersService } from './users.service';

@Module({
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

Exporting `UsersService` allows the authentication module to inject it.

# 🗁 Implement the Authentication Service

The authentication service verifies submitted credentials.

Create:

`src/auth/auth.service.ts`

```typescript
import { Injectable } from '@nestjs/common';
import * as bcrypt from 'bcrypt';

import { UsersService } from '../users/users.service';

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  async validateUser(
    email: string,
    password: string,
  ) {
    const user = await this.usersService.findByEmail(
      email,
    );

    if (!user) {
      return null;
    }

    const passwordMatches = await bcrypt.compare(
      password,
      user.passwordHash,
    );

    if (!passwordMatches) {
      return null;
    }

    const { passwordHash, ...authenticatedUser } = user;

    return authenticatedUser;
  }
}
```

The service performs two checks:

1. Retrieve the user using the submitted email.
2. Compare the submitted password with the stored password hash.

The service returns `null` when authentication fails.

It never returns the password hash to the authentication strategy.

# 🗁 Configure the Passport Local Strategy

The Local Strategy connects Passport to the authentication service.

Create:

`src/auth/strategies/local.strategy.ts`

```typescript
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy } from 'passport-local';

import { AuthService } from '../auth.service';

@Injectable()
export class LocalStrategy extends PassportStrategy(
  Strategy,
  'local',
) {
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
        'Invalid email or password',
      );
    }

    return user;
  }
}
```

The `usernameField` option tells Passport to read the email address from the `email` request property.

Without this configuration, Passport Local Strategy expects a property named `username`.

When validation succeeds, Passport attaches the returned user to the request.

When validation fails, the strategy raises an unauthorized exception.

# 🗁 Create the Local Authentication Guard

Create:

`src/auth/guards/local-auth.guard.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class LocalAuthGuard extends AuthGuard('local') {}
```

The guard executes the Local Strategy.

It can be applied to the login endpoint:

```typescript
@UseGuards(LocalAuthGuard)
```

The controller method executes only after successful authentication.

# 🗁 Implement Session Serialization

Passport sessions require serialization and deserialization.

Serialization determines what information is stored in the session.

Deserialization reconstructs the authenticated user from that information.

Create:

`src/auth/session.serializer.ts`

```typescript
import { Injectable } from '@nestjs/common';
import { PassportSerializer } from '@nestjs/passport';

import { UsersService } from '../users/users.service';

@Injectable()
export class SessionSerializer extends PassportSerializer {
  constructor(
    private readonly usersService: UsersService,
  ) {
    super();
  }

  serializeUser(
    user: { id: string },
    done: (error: Error | null, id?: string) => void,
  ) {
    done(null, user.id);
  }

  async deserializeUser(
    id: string,
    done: (error: Error | null, user?: unknown) => void,
  ) {
    try {
      const user = await this.usersService.findById(id);

      if (!user) {
        return done(null, false);
      }

      const { passwordHash, ...publicUser } = user;

      return done(null, publicUser);
    } catch (error) {
      return done(error as Error);
    }
  }
}
```

The session stores only the user's ID.

On subsequent requests, Passport retrieves the user through `UsersService`.

This keeps the session data small and avoids storing password hashes in the session.

# 🗁 Configure the Authentication Module

Create:

`src/auth/auth.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { PassportModule } from '@nestjs/passport';

import { UsersModule } from '../users/users.module';

import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { LocalStrategy } from './strategies/local.strategy';
import { LocalAuthGuard } from './guards/local-auth.guard';
import { SessionSerializer } from './session.serializer';

@Module({
  imports: [
    UsersModule,
    PassportModule.register({
      session: true,
    }),
  ],
  controllers: [AuthController],
  providers: [
    AuthService,
    LocalStrategy,
    LocalAuthGuard,
    SessionSerializer,
  ],
  exports: [AuthService],
})
export class AuthModule {}
```

`PassportModule.register({ session: true })` enables Passport session support.

The module registers:

* The authentication service.
* The Local Strategy.
* The local authentication guard.
* The session serializer.

# 🗁 Configure Express Sessions

Session middleware must be registered before Passport initializes its session support.

Update:

`src/main.ts`

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import * as session from 'express-session';
import * as passport from 'passport';

import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api');

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  app.use(
    session({
      name: 'sessionId',
      secret: process.env.SESSION_SECRET ?? 'development-only-secret',
      resave: false,
      saveUninitialized: false,
      cookie: {
        httpOnly: true,
        secure: process.env.NODE_ENV === 'production',
        sameSite: 'lax',
        maxAge: 1000 * 60 * 60 * 24,
      },
    }),
  );

  app.use(passport.initialize());
  app.use(passport.session());

  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

Middleware registration order matters:

```mermaid
flowchart TD
    A[Incoming Request] --> B[Express Session Middleware]
    B --> C[Passport Initialize]
    C --> D[Passport Session]
    D --> E[NestJS Guards]
    E --> F[Controller]
    F --> G[Response]
```

The session middleware creates or retrieves the session before Passport attempts to restore an authenticated user.

### 🖆 Session Configuration Options

| Option | Purpose |
|---|---|
| `name` | Session cookie name |
| `secret` | Signs the session identifier cookie |
| `resave` | Controls whether unchanged sessions are saved again |
| `saveUninitialized` | Prevents unnecessary empty sessions |
| `httpOnly` | Prevents JavaScript access to the cookie |
| `secure` | Sends the cookie only over HTTPS |
| `sameSite` | Controls cross-site cookie behavior |
| `maxAge` | Defines cookie lifetime |

The example uses the default Express session MemoryStore.

MemoryStore is suitable only for local development and testing. It is not designed for production because it does not provide durable, shared session storage and can cause memory growth.

For production, configure a persistent session store such as Redis or a database-backed store.

### 🖆 Configure a Session Secret

Do not use a hardcoded fallback secret in production.

Add the following to `.env`:

```env
NODE_ENV=development
PORT=3000
SESSION_SECRET=replace-with-a-long-random-secret
```

Generate a strong random value:

```bash
openssl rand -base64 48
```

Store the generated value in a secure environment variable or secret manager.

# 🗁 Implement Authentication Endpoints

The authentication controller provides registration, login, logout, and current-user endpoints.

Create:

`src/auth/auth.controller.ts`

```typescript
import {
  Body,
  Controller,
  Get,
  Post,
  Req,
  Res,
  UnauthorizedException,
  UseGuards,
} from '@nestjs/common';

import { Request, Response } from 'express';

import { UsersService } from '../users/users.service';
import { CreateUserDto } from '../users/dto/create-user.dto';

import { AuthService } from './auth.service';
import { LocalAuthGuard } from './guards/local-auth.guard';

@Controller('auth')
export class AuthController {
  constructor(
    private readonly authService: AuthService,
    private readonly usersService: UsersService,
  ) {}

  @Post('register')
  register(@Body() createUserDto: CreateUserDto) {
    return this.usersService.create(createUserDto);
  }

  @UseGuards(LocalAuthGuard)
  @Post('login')
  async login(
    @Req() request: Request,
    @Res({ passthrough: true }) response: Response,
  ) {
    await new Promise<void>((resolve, reject) => {
      request.logIn(
        request.user!,
        (error) => {
          if (error) {
            reject(error);
          } else {
            resolve();
          }
        },
      );
    });

    return {
      message: 'Login successful',
      user: request.user,
    };
  }

  @Get('me')
  getProfile(@Req() request: Request) {
    if (!request.isAuthenticated?.()) {
      throw new UnauthorizedException();
    }

    return request.user;
  }

  @Post('logout')
  async logout(
    @Req() request: Request,
    @Res({ passthrough: true }) response: Response,
  ) {
    await new Promise<void>((resolve, reject) => {
      request.logOut((error) => {
        if (error) {
          reject(error);
        } else {
          resolve();
        }
      });
    });

    await new Promise<void>((resolve, reject) => {
      request.session.destroy((error) => {
        if (error) {
          reject(error);
        } else {
          resolve();
        }
      });
    });

    response.clearCookie('sessionId');

    return {
      message: 'Logout successful',
    };
  }
}
```

The `request.logIn()` method is provided by Passport's session integration.

It establishes the authenticated session and invokes the configured serializer.

The logout endpoint:

1. Removes the authenticated user from the Passport session.
2. Destroys the server-side session.
3. Clears the browser's session cookie.

The controller uses `@Res({ passthrough: true })` to modify the response while allowing NestJS to handle the returned response body.

The unused `AuthService` injection can be omitted if it is not needed elsewhere in the controller.

### 🖆 Add TypeScript Request Typing

Depending on the installed Express and Passport type definitions, `request.user`, `request.logIn()`, and `request.isAuthenticated()` may require Passport's type augmentation.

If TypeScript reports missing properties, create:

`src/types/express.d.ts`

```typescript
import 'express';
import 'express-session';

declare global {
  namespace Express {
    interface User {
      id: string;
      name: string;
      email: string;
    }
  }
}

export {};
```

Ensure the TypeScript compiler includes the `src` directory and its declaration files.

Passport's Express type definitions provide the authentication methods and request properties. Avoid manually redefining methods that are already supplied by those definitions.

# 🗁 Register the Authentication Module

Update:

`src/app.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UsersModule } from './users/users.module';
import { AuthModule } from './auth/auth.module';

@Module({
  imports: [
    UsersModule,
    AuthModule,
  ],
})
export class AppModule {}
```

The authentication module imports `UsersModule` to access the user service.

# 🗁 Protect Application Endpoints

Session authentication can be applied to individual routes or entire controllers.

### 🖆 Create a Session Authentication Guard

Create:

`src/auth/guards/session-auth.guard.ts`

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';

import { Request } from 'express';

@Injectable()
export class SessionAuthGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const request = context
      .switchToHttp()
      .getRequest<Request>();

    if (!request.isAuthenticated?.()) {
      throw new UnauthorizedException(
        'Authentication required',
      );
    }

    return true;
  }
}
```

The guard checks whether Passport has restored an authenticated user from the session.

Register it in `AuthModule`:

```typescript
providers: [
  AuthService,
  LocalStrategy,
  LocalAuthGuard,
  SessionSerializer,
  SessionAuthGuard,
],
```

### 🖆 Apply the Guard to a Controller

Example:

`src/users/users.controller.ts`

```typescript
import {
  Controller,
  Get,
  Req,
  UseGuards,
} from '@nestjs/common';

import { Request } from 'express';

import { SessionAuthGuard } from '../auth/guards/session-auth.guard';

@Controller('users')
@UseGuards(SessionAuthGuard)
export class UsersController {
  @Get('profile')
  getProfile(@Req() request: Request) {
    return request.user;
  }
}
```

The endpoint now requires an authenticated session:

```text
GET /api/users/profile
```

Requests without a valid authenticated session receive HTTP 401.

# 🗁 Understand the Complete Login Flow

```mermaid
flowchart TD
    A[Client Submits Email and Password] --> B[POST /api/auth/login]
    B --> C[LocalAuthGuard]
    C --> D[Local Strategy]
    D --> E[AuthService]
    E --> F[Find User]
    F --> G[Compare Password Hash]
    G --> H{Credentials Valid?}
    H -->|No| I[Return HTTP 401]
    H -->|Yes| J[Return Authenticated User]
    J --> K[Passport Login]
    K --> L[Serialize User ID]
    L --> M[Create Session]
    M --> N[Set Session Cookie]
    N --> O[Return Login Success]
```

# 🗁 Test the Authentication API

Start the application:

```bash
npm run start:dev
```

The following examples use `curl` with a cookie jar to preserve the session between requests.

### 🖆 Register a User

```bash
curl -i -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

Expected behavior:

* A user is created.
* The password is hashed.
* The response does not contain the password hash.
* Duplicate email addresses are rejected.

### 🖆 Login

```bash
curl -i -c cookies.txt \
  -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

The `-c cookies.txt` option stores cookies received from the server.

A successful login should return a session cookie.

### 🖆 Access the Current User

```bash
curl -i -b cookies.txt \
  http://localhost:3000/api/auth/me
```

The server should return the authenticated user's public information.

### 🖆 Access a Protected Endpoint

```bash
curl -i -b cookies.txt \
  http://localhost:3000/api/users/profile
```

The request should succeed while the session is valid.

Try the same request without a cookie:

```bash
curl -i http://localhost:3000/api/users/profile
```

The server should return HTTP 401.

### 🖆 Logout

```bash
curl -i -b cookies.txt \
  -X POST http://localhost:3000/api/auth/logout
```

The server destroys the session and clears the session cookie.

Attempt to access the protected endpoint again:

```bash
curl -i -b cookies.txt \
  http://localhost:3000/api/users/profile
```

The request should now be rejected.

### 🖆 Test Invalid Credentials

```bash
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "WrongPassword123"
  }'
```

Expected response:

```text
HTTP/1.1 401 Unauthorized
```

Use the same generic authentication error for unknown email addresses and incorrect passwords. This avoids revealing whether an account exists.

# 🗁 Session Security Best Practices

Session-based authentication requires careful cookie and session management.

### 🖆 Use HTTPS

Production applications should use HTTPS.

Set the session cookie's `secure` option to `true` when HTTPS is enabled.

If the application is behind a trusted reverse proxy, configure Express proxy trust appropriately so secure-cookie handling works correctly.

### 🖆 Use HttpOnly Cookies

Set:

```typescript
httpOnly: true
```

This prevents client-side JavaScript from reading the session cookie.

It reduces exposure to cookie theft through certain cross-site scripting scenarios, although it does not eliminate the risk of XSS.

### 🖆 Configure SameSite

A common configuration is:

```typescript
sameSite: 'lax'
```

For applications requiring cross-site cookie usage, `SameSite=None` generally requires `Secure` and should be combined with appropriate CSRF protection.

Choose the setting according to the frontend and backend deployment architecture.

### 🖆 Prevent Session Fixation

Regenerate the session identifier after successful authentication.

This ensures that an attacker cannot force a victim to authenticate using a previously known session identifier.

With Express sessions, regeneration can be performed through the session API:

```typescript
await new Promise<void>((resolve, reject) => {
  request.session.regenerate((error) => {
    if (error) {
      reject(error);
    } else {
      resolve();
    }
  });
});
```

Perform regeneration before establishing the authenticated Passport session, then complete login using `request.logIn()`.

### 🖆 Use a Persistent Session Store

Do not use the default MemoryStore in production.

Suitable choices include:

* Redis-backed session stores.
* Database-backed session stores.
* Managed session storage services.

A shared session store is particularly important when multiple API instances run behind a load balancer.

### 🖆 Implement CSRF Protection

Cookie-based authentication is susceptible to Cross-Site Request Forgery because browsers automatically attach eligible cookies to requests.

Use appropriate CSRF defenses:

* SameSite cookie settings.
* CSRF tokens for state-changing requests.
* Origin and Referer validation where appropriate.
* Restrictive CORS configuration.

CORS alone is not a complete CSRF defense.

### 🖆 Implement Session Expiration

Set an appropriate cookie lifetime and server-side session expiration.

Consider:

* Idle timeout.
* Absolute session lifetime.
* Session invalidation after password changes.
* Session invalidation after account suspension.
* Session revocation across devices.

Cookie expiration alone does not guarantee that a server-side session has been destroyed.

### 🖆 Rate Limit Login Attempts

Protect authentication endpoints against brute-force attacks.

Apply rate limiting to login and registration routes.

Consider progressive delays, account-level monitoring, and suspicious-login detection.

Avoid permanent account lockout policies that allow attackers to deny service to legitimate users.

### 🖆 Use Strong Password Hashing

Use a password-hashing algorithm designed for password storage.

Suitable options include:

* Argon2id.
* bcrypt.
* scrypt.

Do not use plain SHA-256 or MD5 for password storage.

# 🗁 Session Authentication vs JWT Authentication

Both approaches can authenticate users, but their state-management models differ.

| Feature | Session Authentication | JWT Authentication |
|---|---|---|
| Authentication state | Server-side session | Token-based |
| Client credential | Session cookie | Usually bearer token |
| Server-side storage | Usually required | Not required for basic verification |
| Logout | Destroy or invalidate session | Expire or revoke token strategy |
| Revocation | Straightforward with session store | Requires additional revocation mechanisms |
| Horizontal scaling | Requires shared session storage | Token verification can be stateless |
| CSRF considerations | Important with cookies | Depends on token storage and transport |
| Token expiration | Session and cookie expiration | Token expiration claim |

Neither approach is universally superior.

Choose according to the application architecture, deployment model, security requirements, and client type.

# 🗁 Common Problems and Solutions

### 🖆 Passport Strategy Not Found

Error:

```text
Unknown authentication strategy "local"
```

Check that:

* `LocalStrategy` is registered in `AuthModule`.
* The strategy extends `PassportStrategy`.
* The strategy name matches `AuthGuard('local')`.
* The module containing the strategy is imported.

### 🖆 Session Is Not Persisted

Possible causes:

* Session middleware is not registered.
* Passport session middleware is missing.
* Middleware registration order is incorrect.
* Cookies are blocked by browser policy.
* Cookie settings do not match the deployment protocol.
* The session store is not shared between application instances.

Verify that `express-session` runs before `passport.session()`.

### 🖆 Request User Is Undefined

Check that:

* Passport initialization is enabled.
* Passport session support is enabled.
* Session serialization is registered.
* Session deserialization returns a valid user.
* The client sends the session cookie.
* The request is reaching the same shared session store.

### 🖆 Login Returns Unauthorized

Check that:

* The email address exists.
* The password was hashed during registration.
* The stored hash is not corrupted.
* The login request uses `email` and `password`.
* The Local Strategy uses `usernameField: 'email'`.

### 🖆 Cookie Is Not Stored

Check:

* Browser cookie settings.
* HTTPS requirements for secure cookies.
* SameSite configuration.
* CORS and credential settings.
* The frontend's credentials configuration.

When using `fetch` from a frontend on a different origin, include:

```typescript
await fetch('http://localhost:3000/api/auth/login', {
  method: 'POST',
  credentials: 'include',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    email: 'john@example.com',
    password: 'SecurePass123',
  }),
});
```

The NestJS application must also configure CORS with the appropriate frontend origin and `credentials: true`.

# 🗁 Recommended Production Improvements

Before deploying this implementation, address the following:

* Replace in-memory user storage with a persistent database.
* Add database-level unique constraints for email addresses.
* Use a production session store such as Redis.
* Use a secure secret manager for session secrets.
* Regenerate session IDs after authentication.
* Configure HTTPS and secure cookies.
* Add CSRF protection.
* Implement rate limiting.
* Use robust password hashing and password policy controls.
* Add account verification and password-reset workflows.
* Invalidate sessions after sensitive account changes.
* Add automated authentication and authorization tests.
* Implement structured security logging.
* Avoid logging credentials, cookies, and session identifiers.

# 🗁 Completion Checklist

* [ ] Authentication dependencies installed.
* [ ] User model defined.
* [ ] Registration DTO implemented.
* [ ] Password hashing configured.
* [ ] User service implemented.
* [ ] Passport Local Strategy configured.
* [ ] Local authentication guard implemented.
* [ ] Session serializer implemented.
* [ ] Express session middleware configured.
* [ ] Passport session support enabled.
* [ ] Authentication module registered.
* [ ] Registration endpoint implemented.
* [ ] Login endpoint implemented.
* [ ] Current-user endpoint implemented.
* [ ] Logout endpoint implemented.
* [ ] Protected endpoint tested.
* [ ] Invalid credentials tested.
* [ ] Session persistence tested.
* [ ] Production session-store strategy selected.
* [ ] Cookie and CSRF security reviewed.

# 🗁 Official Documentation

* [NestJS Authentication](https://docs.nestjs.com/security/authentication)
* [NestJS Guards](https://docs.nestjs.com/guards)
* [NestJS Configuration](https://docs.nestjs.com/techniques/configuration)
* [Passport.js Documentation](https://www.passportjs.org/)
* [Passport Local Strategy](https://www.passportjs.org/packages/passport-local/)
* [Express Session](https://github.com/expressjs/session)
* [bcrypt npm Package](https://www.npmjs.com/package/bcrypt)
* [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
* [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
